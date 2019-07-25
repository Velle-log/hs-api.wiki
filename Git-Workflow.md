## General
1. Follow branch naming convention: `hotfix/foo`, `feature/bar`, `release/yyyy.mm.dd`, `bug/gub`.
1. Add descriptive messages when merging PRs. Here is a good starting point: [Commit Message Guidelines](https://chris.beams.io/posts/git-commit/).
1. Clean up merged branches.


## Feature Development/Fixing Bugs
1. Fork develop to `feature/foo` or `bug/gub`.
1. PR against `dev`.
1. Review.
1. Squash + Merge.


## Hotfix
1. Fork master to `hotfix/foo`.
1. PR against master.
1. Review.
1. Squash + Merge to master.
1. Merging master:
    1. If release branch exists, then merge `master` -> `release/yyyy.mm.dd`.
    1. Else merge `master` -> `dev`.


## Release
1. Fork develop to `release/yyyy.mm.dd` when feature development for the current cycle is complete.
1. Review the release branch (regression step).
1. Fixing bugs identified in step 2:
    1. small fixes can be made straight to release branch.
    1. fork the release branch, PR and squash+merge to release branch.
1. After final review, the release branch is merged to master with `--no-ff`. Add release notes in the merge commit message.
1. Build master, bump version.
1. Merge `master` -> `dev`.