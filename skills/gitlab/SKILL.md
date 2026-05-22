---
name: gitlab
description: "glab CLI for self-hosted gitlab.gotzendorfer.at issues, MRs, CI/pipeline logs, comments, notes, releases, projects, and glab api queries."
metadata:
  openclaw:
    emoji: "🦊"
    requires: { bins: ["glab"] }
    primaryEnv: GITLAB_TOKEN
    install:
      - { id: brew, kind: brew, formula: glab, bins: ["glab"], label: "Install GitLab CLI (brew)" }
      - { id: apt, kind: apt, package: glab, bins: ["glab"], label: "Install GitLab CLI (apt)" }
---

# GitLab

Use `glab` for self-hosted `gitlab.gotzendorfer.at`. Use `git` for local commits/branches/push/pull. Use code-reading tools for deep reviews. Use `skills/gl-issues/SKILL.md` for batch triage with parallel fix agents.

## CRITICAL SAFETY RULES

These are Sven invariants. Read before any write.

1. Approval-gate: every write needs Bernhard ✅ in Discord `#ops` before execution. Post a one-line proposal, wait for reaction, then execute. Timeout 5 min → auto-cancel.
2. Hard block — never propose, print manual command instead:
   - Merge any MR (`glab mr merge`).
   - Push to `main` or protected branch.
   - Force-push (`git push --force` / `--force-with-lease`).
   - Close Epic, `priority::critical`, or `kind::epic` issue.
   - Delete issue, branch, MR, tag, or release.
   - Change project settings, visibility, members, protected branch rules, CI variables, or webhooks.
3. Audit trail: after every successful write, post one line to `DISCORD_WEBHOOK_OPS`. If unset (ref agents/sven#58), log warn and continue.

## Auth

```bash
export GITLAB_HOST="${GITLAB_HOST:-gitlab.gotzendorfer.at}"
glab auth status 2>&1 | head -5
glab auth login --hostname gitlab.gotzendorfer.at --token "$GITLAB_TOKEN"
```

Gateway HOME can differ from operator HOME. Token is read from `GITLAB_TOKEN` env or `skills.entries.gitlab.apiKey` in `~/.openclaw/openclaw.json`. The gateway service needs `EnvironmentFile=` pointing at `~/.openclaw/.env` for headless calls.

Project paths use `<group>/<project>` (e.g. `agents/sven`). API endpoints need URL-encoded paths (`%2F` for `/`).

## Issues

```bash
glab issue list -R agents/sven --state opened --output json | jq '.[] | {iid, title, labels, web_url}'
glab issue view 42 -R agents/sven --output json
glab issue create -R agents/sven --title "Bug: ..." --description "$(cat /tmp/issue.md)"
glab issue note 42 -R agents/sven --message "$(cat /tmp/comment.md)"
glab issue close 42 -R agents/sven --message "Fixed in <commit-sha>"
glab issue reopen 42 -R agents/sven
glab issue update 42 -R agents/sven --label "priority::medium" --unlabel "priority::high"
```

URLs work directly: `glab issue view https://gitlab.gotzendorfer.at/agents/sven/-/issues/42`.

State string: `opened`, `closed`, `all` (GitLab quirk — not `open`).

ID field is `iid` (project-scoped, what users see as `#42`), not `id` (global). Use `iid` everywhere.

## MRs

```bash
glab mr list -R agents/sven --output json | jq '.[] | {iid, title, state, author, web_url}'
glab mr view 17 -R agents/sven --output json
glab mr diff 17 -R agents/sven
glab mr checks 17 -R agents/sven
glab mr create -R agents/sven --title "feat: title" --description-file /tmp/mr.md \
  --source-branch fix/issue-42 --target-branch main
glab mr note 17 -R agents/sven --message "$(cat /tmp/note.md)"
```

Never `glab mr merge`. Operator runs that manually. Print the command for them:

```text
glab mr view 17 -R agents/sven
glab mr merge 17 -R agents/sven --remove-source-branch
```

URLs work: `glab mr view https://gitlab.gotzendorfer.at/agents/sven/-/merge_requests/17`.

## Pipelines / CI

```bash
glab ci list -R agents/sven --output json | jq '.[] | {id, status, ref, web_url}'
glab ci view <pipeline-id> -R agents/sven
glab ci status -R agents/sven --branch main
glab ci trace <job-id> -R agents/sven
glab ci retry <pipeline-id> -R agents/sven   # only on operator approval
```

## API

```bash
glab api "projects/agents%2Fsven" --jq '.path_with_namespace, .default_branch'
glab api "projects/agents%2Fsven/merge_requests/17" --jq '.title, .state, .author.username'
glab api "projects/agents%2Fsven/labels" --jq '.[].name'
glab api "projects/agents%2Fsven/issues?state=opened&per_page=100" --paginate \
  --jq '.[] | {iid, title}'
```

Use `--output json` + `jq` for structured output. Use `--description-file` / `--message-file` for issue bodies, comments, MR descriptions that contain backticks, shell snippets, or env names.

## Approval-gate write pattern

Every write call follows this shape:

```bash
# 1. Propose
PROPOSAL_ID=$(date +%s%N | sha256sum | cut -c1-8)
curl -fsS -X POST "$DISCORD_WEBHOOK_OPS" -H "Content-Type: application/json" -d @- <<EOF
{"content":"📝 Proposed action (id: $PROPOSAL_ID): close agents/sven#$IID with message \"$MSG\"\nReact ✅ to confirm, ❌ to cancel. Timeout 5 min."}
EOF

# 2. Wait for reaction (poll Discord API every ~5s up to 5 min)
#    Implementation lives in skills/discord/SKILL.md helpers; this skill calls into it.

# 3. On ✅: execute
glab issue close "$IID" -R agents/sven --message "$MSG"

# 4. Audit
if [ -n "$DISCORD_WEBHOOK_OPS" ]; then
  curl -fsS -X POST "$DISCORD_WEBHOOK_OPS" -H "Content-Type: application/json" \
    -d "{\"content\":\"[#15 audit] $(date -u +%FT%TZ) Bernhard closed agents/sven#$IID → $URL\"}" \
    > /dev/null || echo "warn: audit-trail post failed (best-effort)"
fi
```

Write-action verbs: `created`, `closed`, `reopened`, `commented`, `relabeled`, `assigned`, `mr-created`.

## When NOT to use

- Batch operations across many issues with parallel agents: use `skills/gl-issues/SKILL.md` instead — this skill is single-op, no concurrency.
- Merging MRs to `main` or any protected branch: never. Manual command for operator.
- Force-pushing: never. Print the command, do not execute.
- Closing Epic / `priority::critical` / `kind::epic`: never. Print the command.
- Deleting issues, branches, MRs, tags, releases: never. Print the command.
- Changing repo settings, visibility, members, branch protection, CI variables, webhooks: never.

## Cross-refs

- `skills/gl-issues/SKILL.md` — bulk triage orchestrator with parallel fix agents.
- `skills/github/SKILL.md` — github.com analog of this skill.
- `skills/gh-issues/SKILL.md` — github.com bulk triage analog.
- `skills/discord/SKILL.md` — channel-posting and reaction-polling helpers used by the approval-gate.
