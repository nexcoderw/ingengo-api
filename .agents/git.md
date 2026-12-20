# Git Workflow

## Purpose and scope

These rules apply to every change, including documentation, agent instructions, urgent
fixes and follow-up commits. Read this file before editing and check it again before
handoff. The developer performs every Git write and opens, updates and merges PRs.
Every change to the base branch must go through a PR. Never push directly to the base,
force push, bypass checks or approve your own change.

## Mandatory requirements

Agents use read-only Git commands only. At task completion, provide one commit per changed file with
one exact `git add <file>` and `git commit` pair. Order dependencies before importers, tests, and linked
documentation. Commit all `.agents/` files as one uninterrupted group. Use
`type(scope): imperative summary`, lowercase, no period, at most 72 characters. Valid types are
`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, and `perf`.

## Forbidden practices

No agent-run add, commit, push, pull, merge, rebase, reset, restore, checkout, stash, tag, cherry-pick,
clean, or other Git writes. Keep secrets, generated build output, and unmatched lockfiles out of
commits.

## Working directory

Use the existing Ingengo checkout. Start each command sequence from the Ingengo
workspace with `cd api`. Never create or suggest a second project, clone or worktree
for routine branch preparation. Preserve unrelated edits in place and switch branches
only when safe. If Git blocks the switch, stop and report the conflicting paths.

## Correct example

```bash
cd api
git add -- AGENTS.md
git diff --cached --name-only
git diff --cached --check
git commit -m "docs(agents): update agent instructions"
```

Before committing, verify the staged scope contains exactly the intended file and the staged diff
passes the whitespace check. Stop on unexpected staged paths or unrelated hunks.
Never discard or unstage someone else's work. Never hand-edit a lockfile.

## Common mistakes

Bundling several files in one commit, staging a lockfile that the human did not regenerate with
the repository’s package manager, or committing `.env` credentials.

## Review checklist

- Every file has one dependency-ordered message and command pair.
- Package and human-generated lockfile commits are consecutive.
- Confirm the commit excludes secrets, generated build output, ignored files, and unrelated changes.

## Branch and pull request workflow

- Every new implementation, fix, redesign, refactor or documentation task uses a fresh,
  short-lived branch from an updated `main`, unless the user explicitly specifies another
  base. Name it `type/short-description`, such as `feat/organization-registration`,
  `fix/sidebar-highlight`, `style/organization-cards` or `docs/pr-handoff-rules`.
- Before editing, report the affected repository, inspected current branch, proposed task
  branch, PR base and focused scope. If the current branch is `main` or belongs to another
  task, identify the mismatch and provide safe human branch-preparation commands. Keep the
  task separate before committing; do not add unrelated work to an existing PR.
- The human creates and switches branches under the existing Git execution rules. This
  policy does not authorize agent-run Git writes. Inspect local changes and unpushed commits
  before suggesting a switch. Never assume `origin/main` is current without a fetch, or
  discard work to prepare a branch.
- Continue corrections and review feedback for an open PR on its existing branch. After
  that PR is merged or abandoned, start a fresh branch for the next task. Do not recycle a
  merged branch for a new PR.
- One PR delivers one coherent, reviewable outcome and may contain multiple files and
  commits. Preserve the one-file-per-commit handoff; it does not require one PR per file.
  Keep required styles, dependencies, tests and verified security repairs with their feature.
- A task spanning repositories needs a separate branch and PR in each repository. State
  the dependency and merge order, and link related PRs when their actual URLs are available.
  A dependent or stacked PR may use another base only when that relationship is explicit.

## Required PR information at every task handoff

Every response completing file changes MUST include the following directly in the
conversation, even for a draft or an existing PR. Include the per-file commands with
their working directory. Never substitute a script, generated report or link.

1. Repository, inspected current branch, proposed task/head branch and target/base branch.
2. A copy/paste PR title and Markdown description following the
   [PR template](../.github/pull_request_template.md). Explain the problem, outcome,
   limitations, security and privacy impact, verification and rollout. Mark inapplicable
   sections with a reason. Never include private data, credentials or raw logs.
3. Actual checks executed and their outcomes; clearly mark unexecuted checks as not run.
   Include exact human verification commands and relevant manual checks. Documentation-only
   work does not require invented application tests.
4. Related PRs, prerequisites and merge order, or explicitly state that there are none.
5. Readiness: `DRAFT` while required checks, self-review or dependencies are pending. Use
   `READY FOR REVIEW` only when the stated verification requirements are satisfied. Never infer that
   CI passed or a PR was approved from local source inspection.
6. Provide safe human branch preparation and per-file commits. Immediately below
   `git push` in the same shell block, always include a runnable GitHub CLI command
   with the actual PR title and full Markdown description in `--title` and `--body`.
   For new PRs use `gh pr create` with explicit repository, base, head and `--draft`
   while checks are pending. For an existing PR use `gh pr edit` with its verified
   number or branch, repository, title and body. Never create a duplicate PR.
   Quote the body literally to prevent shell expansion. Links alone are insufficient.

### Example ending for a new PR

Run from the same `api` directory after verification. Replace the example branch,
title and body with the actual task details and include all applicable template sections.

```bash
git push -u origin docs/pr-handoff-rules
gh pr create --repo nexcoderw/ingengo-api --base main --head docs/pr-handoff-rules --draft \
  --title 'docs(git): require complete pr commands' \
  --body '## What changed
Require a PR command after each push in Ingengo API handoffs.

## Security and privacy
Documentation only. No customer data or credentials involved.

## Verification
Diff review and CI pending.

## Rollout
Confirm deployment readiness before merging to main. No dependencies.'
```

Report PR metadata as proposed until the PR exists. Include a PR number, URL, check result
or merge result only when it has actually been observed. Do not generate command scripts.

## Mandatory review and merge gates

- Before requesting review, inspect the complete base-to-head diff and commit list.
  Confirm one intended file per commit, applicable security rules, synthetic evidence
  and all required checks for the latest revision. Missing evidence or unresolved
  security concerns keep the PR in draft. Recheck affected gates after every update.
- `READY FOR REVIEW` only requests independent review. Merge requires independent
  approval of the final changes, repository approvals, resolved feedback, passing
  required checks and completed manual verification. Never assume approval from silence.
- Confirm the actual base, merge policy and release effects before recommending a merge.
  A PR does not authorize publishing, deployment or migrations. A push to API `main` can
  trigger production deployment even for docs. Confirm rollout readiness before merging.
