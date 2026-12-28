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

| Project | Contribution PR base | Evidence for the owner |
| --- | --- | --- |
| UI, including UI with a data pipeline | `dev` | Staging URL, browser and accessibility results, plus any data checks |
| API, data service or package | `dev` | Validation results for the artifact, including contract, integrity or package checks as applicable |
| Configuration only | `main` | Reviewable diff, checks, impact and recovery steps |

Configuration-only projects use owner-approved pull requests directly into `main`. Only the owner may squash-merge them. They have no development release candidate.

### Deployed projects

This is the proposed release process. Hold the release and notify the owner if a required control is missing or a check fails. Never promote a partial batch.

1. Once the full batch lands by squash into `dev`, verify the final commit. The candidate workflow packages the payload as `candidate.tar.gz` with a separate `candidate.json`. Check the repository, `refs/heads/dev`, commit, archive SHA-256, gate, run ID and attempt against the trusted run and downloaded bytes.
2. For a UI, open a `dev` → `staging` review PR. After review, the authorized process fast-forwards `staging` to the exact candidate SHA and deploys the same artifact to staging. Record the staging checks. For an API, data service or package, validate the artifact directly. Both paths require independent evidence that the gate passed.
3. After the gate passes, verify that `dev` still points to the candidate, `staging` matches it for UI projects and `main` is its ancestor. Open a `dev` → `main` review PR from the same repository with that evidence. Never use the GitHub merge button for either release review. If the branches diverge, stop and refer the history to the owner. Never force-push, back-merge or rebase to make a promotion possible.
4. Only the owner authorizes a production fast-forward. The planned YubiKey approval binds the candidate, current `main`, production destination and evidence digest to a single-use request valid for at most 15 minutes. A normal commit signature cannot substitute for this approval. A changed commit, artifact, run, evidence or base requires fresh review and authorization.
5. Where automated deployment is enabled, verify that production received the approved artifact unchanged. Record the deployed revision, digest and smoke-test results. If deployment fails, stop further releases and notify the owner.

For rollback, propose a forward revert through the same review path. A deployed revert needs a new tested candidate and fresh owner authorization. Keep configuration reverts on the owner-reviewed `main` path. Never reset shared history.
