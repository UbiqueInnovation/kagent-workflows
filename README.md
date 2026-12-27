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

jobs:
  review:
    if: >-
      github.event_name == 'pull_request' ||
      (github.event.issue.pull_request && contains(github.event.comment.body, '@kagent-review'))
    uses: UbiqueInnovation/kagent-workflows/.github/workflows/pr-review.yml@main
    secrets:
      KAGENT_ENTRA_TENANT: ${{ vars.KAGENT_ENTRA_TENANT }}
      KAGENT_ENTRA_CLIENT_ID: ${{ secrets.KAGENT_ENTRA_CLIENT_ID }}
      KAGENT_ENTRA_CLIENT_SECRET: ${{ secrets.KAGENT_ENTRA_CLIENT_SECRET }}
```

### Required secrets (org or repo level)

- `KAGENT_ENTRA_TENANT` / `KAGENT_ENTRA_CLIENT_ID` / `KAGENT_ENTRA_CLIENT_SECRET`:
  Entra ID app registration for machine callers. The kagent controller runs in
  `trusted-proxy` mode behind the gateway OIDC filter, so every A2A call needs
  a bearer token from the same tenant.

### Behaviour

- `pull_request` opened/synchronize/ready_for_review → full review, posted as
  inline comments + one summary with a risk verdict (shadow mode first: no
  gating, no auto-merge).
- Comment containing `@kagent-review` → the agent re-reads the PR thread
  (prior findings carry a `<!-- pr-review -->` marker) and follows up.

Runs on the org's in-cluster `k8s-runner` label (the gateway IP allowlist covers the
runners' tailnet egress; GitHub-hosted runners are not allowlisted).

Inputs: `agent` (default `kagent/pr-reviewer`), `trigger_phrase`
(default `@kagent-review`), `a2a_url` (default the schlieren endpoint).
