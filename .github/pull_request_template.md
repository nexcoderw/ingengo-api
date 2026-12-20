<!-- Follow .agents/git.md for every PR. Explain any N/A. Leave pending items unchecked. -->

## What changed

Explain the problem, outcome, limitations and related issue.

## Security and privacy

Describe affected permissions, account isolation, sensitive data and failure handling.
Use synthetic examples only. Never paste credentials, customer data or raw logs.

## Verification

List commands, manual checks, results and pending work for this revision.
Include relevant ownership, validation, replay and migration checks.

## API, data and rollout

Describe routes, migrations, compatibility and recovery. A push to main can deploy.
Link related PRs and specify prerequisites and merge order.

## Review checklist

- [ ] I checked the base, full diff and commit list for one outcome and one file per commit.
- [ ] I reviewed the applicable rules and excluded secrets, private data and unrelated changes.
- [ ] Required checks and manual verification passed for this revision and dependencies are satisfied.

Keep this PR in draft until all three items hold. Before merge, obtain independent approval,
resolve feedback and confirm required checks and rollout readiness.
