---
name: gl-issues
description: "Fetch GitLab issues, select candidates, spawn background fix agents, open MRs, and optionally process MR review comments. Self-hosted gitlab.gotzendorfer.at."
user-invocable: true
metadata:
  openclaw:
    requires: { bins: ["git", "glab", "jq"] }
    primaryEnv: GITLAB_TOKEN
    install:
      - { id: brew, kind: brew, formula: glab, bins: ["glab"], label: "Install GitLab CLI (brew)" }
      - { id: apt, kind: apt, package: glab, bins: ["glab"], label: "Install GitLab CLI (apt)" }
---

# gl-issues

Use for GitLab issue-to-MR automation against self-hosted `gitlab.gotzendorfer.at`. Prefer `glab` CLI; fall back to `glab api` only when a high-level command lacks the needed field.

Companion to `skills/gitlab/SKILL.md` — that skill handles single-op reads/writes, this one orchestrates batch triage and parallel fix agents.

## CRITICAL SAFETY RULES

These are Sven invariants. Violations stop execution and ask operator.

1. Approval-gate: every write needs Bernhard ✅ in Discord `#ops` before execution. Override only with `--yes` on operator-initiated invocation.
2. Never close Epic, `priority::critical`, or `kind::epic`. Hard block — no proposal, no approval path. Print the manual `glab` command for operator.
3. Never merge MR, force-push, push to `main` or protected branches. Hard block. Manual command only.
4. Never delete issues, branches, or MRs. Manual command only.
5. Never change project settings, visibility, members, protected branch rules, or CI variables. Manual command only.
6. Confidence threshold: per-issue worker stops at `< 7/10` and reports back. No partial fixes pushed.
7. Audit trail: after every successful write, post one line to `DISCORD_WEBHOOK_OPS`. If unset (ref agents/sven#58), log warn and continue — write is the action of record.

## Arguments

- positional `group/project`: required (no infer; cron mode runs against explicit list).
- `--label <label>`: filter.
- `--limit <n>`: default 10.
- `--milestone <title>`: filter.
- `--assignee <username|@me>`: filter.
- `--state opened|closed|all`: default opened.
- `--watch`: poll issues + MR reviews.
- `--interval <minutes>`: default 5.
- `--dry-run`: list only.
- `--yes`: skip approval-gate for operator-initiated invocation only. Never set in cron.
- `--reviews-only`: skip issue fixing; handle MR review threads.
- `--cron`: spawn and exit; implies `--yes` only for read+spawn, never for force-push or merge.
- `--model <id>`: pass to workers when supported.
- `--notify-channel <id>`: optional final notification target (Discord channel id).

## Phase 1: resolve project + auth

```bash
if [ -z "${GITLAB_TOKEN:-}" ]; then
  CONFIG_PATH="${OPENCLAW_CONFIG_PATH:-${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/openclaw.json}"
  GITLAB_TOKEN=$(jq -r '.skills.entries["gl-issues"].apiKey // empty' "$CONFIG_PATH" 2>/dev/null || true)
  if [ -n "$GITLAB_TOKEN" ]; then export GITLAB_TOKEN; fi
fi
export GITLAB_HOST="${GITLAB_HOST:-gitlab.gotzendorfer.at}"
glab auth status 2>&1 | head -5
```

If `glab auth status` fails and `GITLAB_TOKEN` is missing, stop and ask for GitLab auth/config. Never prompt interactively in cron mode — exit with actionable error.

```bash
PROJECT_PATH_ENC=$(printf '%s' "$PROJECT" | jq -sRr @uri)   # agents/sven -> agents%2Fsven
glab api "projects/$PROJECT_PATH_ENC" --jq '.path_with_namespace, .default_branch, .visibility'
```

Derived:

- `SOURCE_PROJECT`: e.g. `agents/sven`.
- `BASE_BRANCH`: project `default_branch`, override only if operator says.
- `PUSH_REMOTE`: always `origin`. No fork mode for self-hosted gotzendorfer setup.

Stop on dirty worktree unless operator confirms workers may ignore uncommitted changes.

Verify read access only:

```bash
glab api "projects/$PROJECT_PATH_ENC/issues?per_page=1" --jq '.[0].iid // "none"'
git ls-remote --exit-code origin HEAD
```

## Phase 2: fetch issues

```bash
glab issue list -R "$SOURCE_PROJECT" \
  --state opened --per-page 10 \
  --output json \
  | jq '.[] | {iid, title, labels, web_url, description, assignees, milestone}'
```

Add `--label`, `--milestone`, `--assignee`, `--state`, `--per-page` from arguments. `glab issue list` excludes MRs.

If none found: report no matches. If `--dry-run`: show compact list and stop.

## Phase 3: avoid duplicate work

For each candidate, skip if any of these match:

```bash
glab mr list -R "$SOURCE_PROJECT" --search "#$IID" --state opened --output json \
  | jq '.[] | {iid, web_url, title, source_branch}'
glab mr list -R "$SOURCE_PROJECT" --source-branch "fix/issue-$IID" --state opened --output json \
  | jq '.[] | {iid, web_url}'
glab api "projects/$PROJECT_PATH_ENC/repository/branches/fix%2Fissue-$IID" --jq '.name' 2>/dev/null
```

Skip candidates with an open MR, existing branch, or active local claim.

Claim file:

```text
${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/gl-issues-<group>-<project>.json
```

Expire claims older than 2 hours. Create parent directory before writing.

## Phase 4: approval gate

Unless `--yes` (operator-initiated) or `--cron` (read+spawn only, never for write actions on its own), the orchestrator posts a proposal to Discord and waits.

Proposal format:

```text
🔍 Bulk triage proposal — <group/project>, <filter-summary> (<N> issues)
- #<iid>: <title> — proposed action: <spawn-worker | close | relabel | no-op>
- ...
React ✅ to apply ALL, ❌ to cancel ALL, ❓ to discuss specific item.
```

Approval rules:

- Bulk size ≤5: emoji reaction OK on the proposal message.
- Bulk size >5: require `/sven approve <proposal-id>` slash-command. Reaction-bombing risk is too high above 5.
- Timeout: 5 min, then auto-cancel with `⌛ Proposal expired — re-issue if still desired.`
- Max one pending approval per channel/thread. A newer proposal in the same thread cancels the older one with `🔁 Superseded by newer proposal`.

Hard-block detection runs before any proposal is posted. If the request would touch an Epic, `priority::critical`, force-push, or merge, the orchestrator refuses and prints the manual `glab` command. No proposal.

## Phase 5: spawn workers

After approval (or under `--yes`), launch up to 8 background workers. Do not block on each worker when `--cron`.

Before each spawn, write a claim for `<group/project>#<iid>` with the current ISO timestamp. After a worker reports MR or failure, remove or update the claim. This prevents watch/cron overlap before a branch or MR exists.

Worker prompt must include:

- issue URL, title, body, labels.
- `SOURCE_PROJECT`, `BASE_BRANCH`, `PUSH_REMOTE`.
- target branch `fix/issue-<iid>`.
- confidence threshold: `< 7/10` → stop, report back, no commit.
- required proof and MR body.
- notification route.

Worker instructions:

```text
Use glab and git. Do not handwave.
Checkout/create fix/issue-<iid> from BASE_BRANCH.
Read AGENTS.md / CLAUDE.md in the worktree before editing.
Implement minimal fix; do not refactor adjacent code.
Run relevant tests; do not lower thresholds to make them pass.
If confidence < 7/10 at any point: stop, do not commit, report reason.
Commit with conventional message: `<type>(<scope>): <description> (#<iid>)`.
Push to PUSH_REMOTE — never force, never to main.
Open MR against SOURCE_PROJECT BASE_BRANCH, target branch as remote head.
MR body: Summary + Verification + `Closes #<iid>`.
Report MR URL or failure reason.
Send completion/failure to notify-channel if route provided.
```

Use `coding-agent` launch rules when available. Model chain follows agent defaults (Grok 4.3 → DeepSeek V4 Pro → Gemini 2.x for Sven; falls back to agent runtime defaults elsewhere).

## Phase 6: collect

Poll workers with `process` or task registry. Report:

- issue iid + title.
- status: MR opened, skipped, failed, low-confidence-stop, timed out.
- MR URL or reason.

Notify channel only with final compact summary. Audit-trail line per successful write:

```bash
if [ -n "$DISCORD_WEBHOOK_OPS" ]; then
  curl -fsS -X POST "$DISCORD_WEBHOOK_OPS" \
    -H "Content-Type: application/json" \
    -d "{\"content\":\"[#15 audit] $(date -u +%FT%TZ) $ACTOR bulk-triaged $SOURCE_PROJECT ($N actions: $SUMMARY)\"}" \
    > /dev/null || echo "warn: audit-trail post failed (best-effort)"
fi
```

If `DISCORD_WEBHOOK_OPS` is unset, log warn and continue. Never block a successful write because the audit POST failed.

## Reviews-only / watch reviews

Discover open MRs created by this workflow:

```bash
glab mr list -R "$SOURCE_PROJECT" --state opened --output json \
  | jq '[.[] | select(.source_branch | startswith("fix/issue-"))]'
```

Fetch MR review threads + comments:

```bash
glab mr view "$IID" -R "$SOURCE_PROJECT" --output json --comments
glab api "projects/$PROJECT_PATH_ENC/merge_requests/$IID/discussions" --paginate
glab api "projects/$PROJECT_PATH_ENC/merge_requests/$IID/notes" --paginate
```

Only process `fix/issue-*` MRs created by this workflow unless operator explicitly named MR iids. Group actionable notes by MR. Ignore praise, status, duplicates, and already-addressed notes. Spawn one worker per selected MR.

Review worker instructions:

```text
Checkout MR branch.
Read all actionable review notes and inline discussions.
Patch minimal changes.
Run relevant tests.
Commit and push normally; never force-push unless operator explicitly authorizes.
Reply to addressed notes with fix + commit/file reference using glab api PUT discussions/<id>/notes/<note_id>.
Resolve discussion via glab api PUT .../discussions/<id> with {"resolved": true} after operator approves.
Report notes addressed/skipped and proof.
```

## Watch mode

Loop:

1. Fetch issues.
2. Spawn eligible issue workers (after approval-gate or `--yes`).
3. Process actionable MR review threads.
4. Sleep `--interval`.
5. Stop on signal or operator say-stop.

Keep cumulative summary small. Reset every 24h.

## When NOT to use

- Single create-issue, single comment, single relabel: use `skills/gitlab/SKILL.md` instead.
- Closing Epic or `priority::critical`: never. Manual `glab` command for operator.
- Merging MR: never. Manual `glab mr merge` for operator.
- Force-pushing or pushing to `main`/protected branch: never.
- Bulk close >5 issues with no approval message: never.
- Repository settings, visibility, members, CI variables, branch protection rules: out of scope.

## State files

```text
${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/gl-issues-<group>-<project>.json   — active claims
${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/state/vcs-actions.jsonl            — append-only audit log per write
```

Audit log line:

```json
{"ts":"2026-05-22T10:23:08Z","actor":"Bernhard","verb":"bulk-triaged","target":"agents/sven","summary":"3 spawned, 1 closed, 1 relabel","skill":"gl-issues"}
```

Chmod 600 on the audit log. No rotation by the skill — operator rotates manually if it grows.

## Cross-refs

- `skills/gitlab/SKILL.md` — single-op GitLab CLI wrapper.
- `skills/gh-issues/SKILL.md` — GitHub.com analog.
- `skills/github/SKILL.md` — single-op GitHub CLI wrapper.
