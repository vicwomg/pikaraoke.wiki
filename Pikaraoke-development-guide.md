## Developing pikaraoke

The Pikaraoke project utilizes Poetry for dependency management and local development.

- Install poetry: [Poetry](https://python-poetry.org/docs/#installation)
- Git clone this repo

From the pikaraoke directory:

```sh
# install dependencies
poetry config virtualenvs.in-project true # necessary for vscode to pick up the .venv dir properly
poetry install
```

```sh
# Run pikaraoke from the local codebase
poetry run pikaraoke
```

## Running pre-commit checks

Commits that do not meet the code quality requirements will be rejected by CI and slow down the PR process. 

Before committing, run code-quality check on your codebase with:
`poetry run pre-commit run --config code_quality/.pre-commit-config.yaml --all-files`

This should auto-fix where it can. 

You can also configure the project to always run the pre-commit hooks with:
`pre-commit install --config code_quality/.pre-commit-config.yaml`

## Commitlint

Commit messages must follow the commitlint format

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

This guide by [arunkumarvallal](https://arunkumarvallal.medium.com/become-a-pro-at-commit-messages-using-commitlint-56dab86333b3) is a good guideline for how to write good commitlint messages

## Guidelines

- Please keep your PRs focused on a **single issue**. Large PRs are take a long time to review. Furthermore, PRs will be squashed on merge, so if they contain a bunch of unrelated work the context for that will be lost in the release notes.

## PRs / Release process

Upon approval, PRs will be squashed into a single commit, which will include a proper commitlint message. PRs will be squashed and merged to master for the next release.

Before proceeding, consider the release checklist:
- Do translations need updating?
- Do you need to bump the minimum yt-dlp version?
- Are there are dependabot updates that should be included?

When the master branch is deemed ready, the admin will fire off a release from the `Actions tab > release-please > Run workflow`. This creates a release PR with the changelist. Review it, then merge. THen run the same workflow again, and Github actions will handle all the releasing to PyPi, docker, and creating a new release page summary in Github.
