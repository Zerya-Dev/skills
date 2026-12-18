---
name: wghc-git-conventions
description: Format commits, branches, pull requests and issues according to WGHC (Wikipop's GitHub Conventions). Use before writing a commit message, splitting work into commits, naming a branch, or opening a pull request or issue in a repository that adopts WGHC.
---

# WGHC

Repo conventions (CONTRIBUTING, PR template, existing history) win; otherwise:

- Commit: `type(scope): imperative subject (#issue)`. Scope is a module or area name; scope and issue are optional.
- Types: feat, fix, docs, perf, refactor, test, revert, chore. CI, deps, style and release are scopes: `fix(ci)`, `chore(deps)`.
- One commit per complete change: a new feature or module lands whole, with its tests, migrations and config.
- Branch: `type/short-description` or `type/scope/short-description`.
- PR title: `type(scope): imperative subject`, no issue number.
- PR body: `Resolves #n` (`Refs #n` to keep it open, `Depends on #n` when stacked), a sentence or two on what and why, then the changes as bullets.
- No test or build results in the PR.
- Issue: type matching the commit type, only labels the repo has.
