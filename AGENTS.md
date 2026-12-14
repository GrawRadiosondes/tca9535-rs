# AGENTS.md

## Git

Push mode: main

The repo ruleset `main` requires the CI checks (Build, Test, Check formatting, Clippy) on the
default branch, so GitHub auto-merge has something to wait for and Renovate's automerge PRs merge
once green. A direct push to `master` therefore only goes through the organization admin bypass
(GitHub prints a bypass notice). If a push is rejected for missing status checks, the pushing
account lacks that bypass: stop and ask.
