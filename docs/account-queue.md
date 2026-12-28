# Personal account release queue

**Proposal only.** This document defines a review process for participating CristianNichifor repositories. It activates no labels, branches, automation or permissions.

## Integration into dev

- Mark a reviewable PR targeting `dev` with `queue:ready`. Use `queue:hold` to pause it. A hold always wins.
- Optionally group related PRs in one repository with `batch:<slug>`. Select up to five PRs at a time. Keep a named batch together. If it exceeds five, ask the maintainer to split it explicitly.
- Record the batch order, PR numbers, head SHAs and starting `dev` SHA. Process one PR at a time. Before each squash, recheck eligibility, approvals and required checks on the proposed result against the current `dev`. Retest after every base or head change. Never rely on a passing run for an earlier combination.
- Stop on failure, conflict or hold. Earlier squashes remain on `dev`, but block the entire release until the batch finishes or the maintainer resolves it with reviewed corrective changes. Never promote a partial batch.

## Release review

Verify the final `dev` commit and record its immutable artifact digest and run identity. A review PR records evidence. Do not use the GitHub merge button to promote it.

| Project | Review path |
| --- | --- |
| UI, including mixed UI and data | Open `dev` → `staging`. After review, the authorized process fast-forwards `staging` to the exact candidate SHA. Deploy that artifact to staging. Only after staging passes and `staging` still equals `dev`, open `dev` → `main`. |
| API, data service or package | Validate the candidate and then open `dev` → `main`. |
| Configuration only | `.github`, `dotfiles`, `repo-template` and `iso-3166-2.json` have no `dev` queue. Submit a PR directly to `main` for owner approval and squash. |

The production source check requires the same repository's `dev` branch. Attach the staging or validation evidence to that review. If the candidate changes, repeat the relevant checks. Earlier guidance describing staging solely as an environment predates this proposed UI branch review.

Only the owner can authorize the external production fast-forward with a dedicated YubiKey signature. Verify the current `main` is an ancestor of the candidate. Bind authorization to the exact base, candidate, artifact, evidence and production destination. Stop on divergence, stale evidence or invalid authorization. After promotion, verify the automatic deployment used the approved artifact unchanged. Recover through a reviewed forward revert and fresh authorization.
