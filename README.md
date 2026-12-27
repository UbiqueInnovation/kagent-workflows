# kagent-workflows

Reusable GitHub Actions that call the kagent agents on the schlieren cluster
(`https://kagent.schlieren.ubique.ch`, A2A JSON-RPC). Private: the agents and
their prompts live cluster-side; repos only opt in with a workflow file.

## pr-review.yml

Reviews pull requests with the `kagent/pr-reviewer` agent and answers comments
on the PR. The agent reads the repo and posts its findings via its own GitHub
MCP credentials — the workflow only fires the A2A call, so it needs no GitHub
permissions.

### Participating repo

```yaml
# .github/workflows/kagent-review.yml
name: kagent review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review]
  issue_comment:
    types: [created]

permissions:
  id-token: write

jobs:
  review:
    if: >-
      github.event_name == 'pull_request' ||
      (github.event.issue.pull_request && contains(github.event.comment.body, '@ubique-agent'))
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

Inputs: `agent` (default `kagent/pr-reviewer`), `trigger_phrase`
(default `@ubique-agent`), `a2a_url` (default the schlieren endpoint).
