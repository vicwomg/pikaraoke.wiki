# Pikaraoke development guide

## Developing pikaraoke

The Pikaraoke project utilizes `uv` for dependency management and local development.

- Install uv: [uv](https://github.com/astral-sh/uv)
- Git clone this repo

From the pikaraoke directory:

```
# Install all dependencies and run pikaraoke from the local codebase
uv run pikaraoke
```

## Running pre-commit checks

Commits that do not meet the code quality requirements will be rejected by CI and slow down the PR process.

Before committing, run code-quality checks with:

```
uv run pre-commit run --config code_quality/.pre-commit-config.yaml --all-files
```

This should auto-fix where it can.

You can also configure the project to always run the pre-commit hooks with:

```
pre-commit install --config code_quality/.pre-commit-config.yaml
```

## Tests

All tests must pass before submitting a PR:

```
uv run pytest
```

If your change affects behavior, add or update tests to cover it. Mock external I/O and subprocess calls - don't rely on network access or file system side effects in tests.

## Commitlint

Commit messages must follow the commitlint format. This guide by [arunkumarvallal](https://arunkumarvallal.medium.com/become-a-pro-at-commit-messages-using-commitlint-56dab86333b3) is a good guideline for how to write good commitlint messages.

At a minimum, this is `<type>: <description>`

Examples:

```
build: update npm dependency
ci: add circleci configuration file
docs: fix typo in foo.md and bar.md
perf: optimize database query for faster response times
feat: allow provided config object to extend other configs
fix: resolve issue with incorrect data rendering
refactor: reorganize code structure for better readability
style: format code according to Prettier standards
test: add unit tests for user authentication
```

## Guidelines

This is a single-owner project. Contributions should prioritize code clarity and simplicity over flexibility - the maintainer needs to read, understand, and modify every line.

### PR scope

Keep PRs focused on a **single issue**. PRs are squash-merged, so unrelated changes lose their context in release notes. If you spot something worth improving outside your PR's scope, open a separate issue rather than bundling it in.

### Understand before you build

Not every improvement is worth making. Before starting work, consider whether the change addresses an actual need - a bug users hit, a feature that was requested, or a maintainability problem that's causing real friction. Code that works but serves no practical need still costs time to review, maintain, and understand.

When a change is warranted, search the codebase for existing implementations of similar logic before writing new code. This project spans Python backend, Jinja templates, and client-side JavaScript - the same concern (e.g. cleaning a song title, querying an API) may already be handled in a different layer. New code should consolidate or extend what exists, not duplicate it.

### Code expectations

- Only modify what's needed for the task at hand
- Solve the problem as directly as possible - prefer straightforward code over clever or generic solutions
- Don't refactor nearby code "while you're in the area"
- Don't add error handling, abstractions, or configurability beyond what the change requires
- Apply the rule of three: don't extract a helper or abstraction until a pattern appears three times
- Delete dead code - don't comment it out
- Don't leave debug prints, TODOs, or commented-out code in your PR

### Style

- PEP 8, Black (100 char line length), isort, pycln
- Type hints: `from __future__ import annotations`, modern syntax (`str | None`)
- Concise docstrings for public APIs - explain "why", not "how"
- Pre-commit will catch most formatting issues automatically

## PRs / Release process

Upon approval, PRs will be squashed into a single commit, which will include a proper commitlint message. PRs will be squashed and merged to master for the next release.

### Release checklist

Before proceeding with a release, consider:

- [ ] Do translations need updating?
- [ ] Do you need to bump the minimum yt-dlp version?
- [ ] Are there dependabot updates that should be included?

When the master branch is deemed ready, the admin will fire off a release from the `Actions tab > release-please > Run workflow`. This creates a release PR with the changelist. Review it, then merge. Then run the same workflow again, and Github actions will handle all the releasing to PyPi, docker, and creating a new release page summary in Github.
