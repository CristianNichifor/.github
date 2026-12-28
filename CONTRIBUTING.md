# Contributing

Choose a bounded issue and read the repository's README and AGENTS instructions. Explain the intended behavior and acceptance criteria before a large change. A useful issue includes reproduction steps or an example, expected results, constraints, affected area and a verification command.

Use the project's documented locked install and check commands. Ordinary tests should use synthetic fixtures without maintainer accounts. Keep live-service checks separate and report which checks were not run.

AI-assisted contributions are welcome. Contributors remain responsible for understanding their changes, checking sources, running relevant tests and responding to review. Do not submit generated bulk changes without reviewing them.

## Contribution workflow

- Work from the remote default branch in a separate checkout. With the maintainer's `wt` tool, run `git fetch origin` then `wt new chore/<task> origin/<default-branch>`; it creates `<repo>/.worktrees/chore/<task>`. Contributors without `wt` can use a separate clone and feature branch. Never modify another task's working tree.
- Use Conventional Commits: imperative lower-case subject, at most 72 characters, no trailing full stop, one change per commit. Explain why in the body only when needed; link issues with `Refs: #N` or `Closes: #N`.
- Open a PR against the repository’s default branch with the problem, resulting behavior, verification command/results and any limitations. Agents never merge PRs, push directly to protected branches, deploy, or publish releases.
- A required check or administrator-only branch rule is not an agent permission boundary: administrator credentials can bypass rules. Keep publication credentials out of ordinary development.
- Tasks need an observable acceptance criterion, affected area, constraints and a verification command. Use synthetic fixtures; do not include credentials or personal data in issues, logs or tests.

For UI changes, include screenshots of affected states. For data or calculation changes, include source provenance and a representative input/output example. Changes to generated files must include the source and regeneration command.

## Release handoff

The owner decides when to release. Contributors describe how to verify and undo a change. Leave credentials, signing material and private logs out of the pull request.

| Project | Pull request base | Evidence for the owner |
| --- | --- | --- |
| UI, including UI with a data pipeline | `dev` | Staging URL, browser and accessibility results, plus any data checks |
| API, data service or package | `dev` | Validation results for the artifact, including contract, integrity or package checks as applicable |
| Configuration only | `main` | Reviewable diff, checks, impact and recovery steps |

Configuration-only projects use owner-approved pull requests directly into `main`. Only the owner may squash-merge them. They have no development release candidate.

### Deployed projects

The steps below describe the target release process. Projects are adopting it individually. Report any missing controls or failed checks to the owner and hold the release. A green build alone cannot authorize production.

1. After required checks pass and a change lands by squash into `dev`, identify the exact tested commit. The candidate workflow packages the payload as `candidate.tar.gz` with a separate `candidate.json`. Check the repository, `refs/heads/dev`, commit, archive SHA-256, gate, run ID and attempt against the trusted run and downloaded bytes.
2. Collect independent evidence for that same artifact. A UI uses a staging environment, never a staging branch. An API, data service or package uses validation. The gate named in the candidate record describes the required step. It does not record a pass.
3. Check that the candidate is still the tip of `dev` and that the current `main` is its ancestor. If they diverge, stop and refer the history to the owner. Never force-push, back-merge, rebase or create a promotion merge commit.
4. Only the owner authorizes a production fast-forward. The planned YubiKey approval binds the candidate, current `main`, production destination and evidence digest to a single-use request valid for at most 15 minutes. A normal commit signature cannot substitute for this approval. A changed commit, artifact, run, evidence or base requires fresh review and authorization.
5. Where automated deployment is enabled, verify that production received the approved artifact unchanged. Record the deployed revision, digest and smoke-test results. If deployment fails, stop further releases and notify the owner.

For rollback, propose a forward revert through the same review path. A deployed revert needs a new tested candidate and fresh owner authorization. Keep configuration reverts on the owner-reviewed `main` path. Never reset shared history.
