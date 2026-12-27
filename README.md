# kagent-workflows

Reusable GitHub Actions that call the `ubique-agent-*` kagent agents on the
schlieren cluster (`https://kagent.schlieren.ubique.ch`, A2A JSON-RPC). The
agents and their prompts live cluster-side; this public repo holds only the
workflow YAML, and repos opt in with a caller workflow file. Agent naming:
`ubique-agent-<role>` (e.g. `ubique-agent-code-reviewer`, later
`ubique-agent-security-reviewer`); the GitHub check reads
`<caller job name> / <reusable job name>`, e.g. `ubique-agent / code-review`.

## pr-review.yml

Reviews pull requests with the `kagent/ubique-agent-code-reviewer` agent and answers comments
on the PR. The agent reads the repo and posts its findings via its own GitHub
MCP credentials — the workflow only fires the A2A call, so it needs no GitHub
permissions.

### Participating repo

```yaml
# .github/workflows/ubique-agent-code-review.yml
name: ubique-agent code-review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review]
  issue_comment:
    types: [created]

permissions:
  contents: read
  id-token: write

concurrency:
  group: ubique-agent-code-review-${{ github.event.pull_request.number || github.event.issue.number }}
  cancel-in-progress: true

jobs:
  pr-review:            # job id must differ from the callee's (`review`)
    name: ubique-agent  # check reads "ubique-agent / code-review"
    if: >-
      (github.event_name == 'pull_request' &&
      github.event.pull_request.draft == false) ||
      (github.event_name == 'issue_comment' &&
      github.event.issue.pull_request != null &&
      github.event.comment.user.type != 'Bot' &&
      contains(github.event.comment.body, '@ubique-agent'))
    uses: UbiqueInnovation/kagent-workflows/.github/workflows/pr-review.yml@main
```

### Auth

No secrets: the call is authenticated with the GitHub-issued OIDC ID token
(`permissions: id-token: write` on the caller). The gateway verifies the token
signature against GitHub's JWKS (`/agents/kagent` route) and the IP allowlist
is the network boundary, so the workflow must run on the in-cluster
`k8s-runner-small` pool; GitHub-hosted runners are not allowlisted. The
controller takes its identity from `sub`
(`repo:<org>/<repo>:…`), which doubles as the session identity.

### Session continuity

kagent creates a session only for a message **without** `contextId` and dedups
sessions by message id. The workflow therefore sends an idempotent **anchor**
message (fixed id `pr-<n>-session`) first, reads the server-assigned
`contextId` from its response, and sends the real review into that session —
so every run and every follow-up comment continues the same conversation.

### Behaviour

- `pull_request` opened/synchronize/ready_for_review → full review, posted as
  inline comments + one summary with a risk verdict (shadow mode first: no
  gating, no auto-merge).
- Comment containing `@ubique-agent` → the agent re-reads the PR thread
  (prior findings carry a `<!-- pr-review -->` marker) and follows up.

Inputs: `agent` (default `kagent/ubique-agent-code-reviewer`) and `a2a_url`
(default the schlieren endpoint). The trigger phrase lives in each caller's
`if:` — the callee does not consume it.
