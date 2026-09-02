This is a single-owner project. Contributions should prioritize code clarity and simplicity over flexibility - the maintainer needs to read, understand, and modify every line.

## Before you start

### Start with an issue

Raise an issue and let it be discussed before writing code. Every PR is reviewed by one person, and reviewing properly - reading the diff, checking it against the rest of the codebase, testing it - takes real time whether or not the change is ultimately wanted. Unsolicited PRs, however well built, usually get closed: not because the code is bad, but because the idea was never agreed or duplicates work already underway. An issue costs you an afternoon and the maintainer a few minutes; a rejected PR costs you a weekend and the maintainer an evening.

The issue should answer four questions.

**Who benefits, and what can they do afterwards that they can't do today?** Name a real person - the host, a guest in the room, whoever maintains the code. "Improves security" and "more maintainable" aren't answers on their own. Not every improvement is worth making: code that works but serves no practical need still costs time to review, maintain and understand.

**What is it costing them now?** A bug users hit, a feature that was requested, friction that's actually slowing the project down. Concrete, not theoretical.

**Does it already exist?** This project spans Python backend, Jinja templates and client-side JavaScript, so the same concern - cleaning a song title, querying an API, checking a permission - may already be handled in a different layer. Search the codebase, and check open PRs. New code should consolidate or extend what exists, not sit alongside it.

**What is the plan?** Roughly what changes and by how much, so the shape can be agreed before anyone writes code.

### Keep the scope to one issue

PRs are squash-merged, so unrelated changes lose their context in release notes. If you spot something worth improving outside your PR's scope, open a separate issue rather than bundling it in.

## Setting up

The Pikaraoke project utilizes `uv` for dependency management and local development.

- Install uv: [uv](https://github.com/astral-sh/uv)
- Git clone this repo

From the pikaraoke directory:

```
# Install all dependencies and run pikaraoke from the local codebase
uv run pikaraoke
```

## Writing the change

### Code expectations

- Only modify what's needed for the task at hand
- Solve the problem as directly as possible - prefer straightforward code over clever or generic solutions
- Don't refactor nearby code "while you're in the area"
- Don't add error handling, abstractions, or configurability beyond what the change requires
- Apply the rule of three: don't extract a helper or abstraction until a pattern appears three times
- Delete dead code - don't comment it out
- Don't leave debug prints, TODOs, or commented-out code in your PR
- If your change is security-related, read `pikaraoke/lib/auth.py` and `pikaraoke/lib/admin_auth.py` first. Authorization is already default-closed: every route is refused unless marked `@public`. Extend that model rather than adding a second one alongside it.

### Style

- PEP 8, Black (100 char line length), isort, pycln
- Type hints required, using modern syntax (`str | None`). Python 3.10+ is the minimum, so `from __future__ import annotations` is not needed in new code.
- Concise docstrings for public APIs - explain "why", not "how"
- Pre-commit will catch most formatting issues automatically

## Before you push

### Pre-commit checks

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

### Tests

All tests must pass before submitting a PR:

```
uv run pytest
```

If your change affects behavior, add or update tests to cover it. Mock external I/O and subprocess calls - don't rely on network access or file system side effects in tests.

### Commit messages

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

Only the types above are valid. Anything else - `security:`, `hotfix:`, `update:` - is rejected. Commitlint runs in CI only, so pre-commit won't warn you locally.

## Opening the PR

Link the issue the PR implements. The description should carry:

- One line on who benefits and what changes for them.
- One bullet per change, saying what moved and why.
- A test plan: a short checklist of what you actually ran, specific to this change.

On the test plan - a copied or generic checklist is worse than none. Ticking "no functional regression" without having run anything tells a reviewer nothing, and costs you the benefit of the doubt on everything else in the PR. "Set an admin password, confirmed the control still worked; retried in a private window with no session, confirmed it was refused" is worth more than any number of ticks.

Upon approval, PRs will be squashed into a single commit, which will include a proper commitlint message. PRs will be squashed and merged to master for the next release.

## Release process

For the maintainer.

### Release checklist

Before proceeding with a release, consider:

- [ ] Do translations need updating?
- [ ] Do you need to bump the minimum yt-dlp version?
- [ ] Are there dependabot updates that should be included?

When the master branch is deemed ready, the admin will fire off a release from the `Actions tab > release-please > Run workflow`. This creates a release PR with the changelist. Review it, then merge. Then run the same workflow again, and Github actions will handle all the releasing to PyPi, docker, and creating a new release page summary in Github.
