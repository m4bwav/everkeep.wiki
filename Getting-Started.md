New to this? Do these in order, skipping any you already have.

1. Python 3.10 or later. Skip if `python --version` prints 3.10 or later; otherwise see [Install Python](Install-Python).
2. The GitHub CLI, signed in. Skip if `gh auth status` shows you logged in; otherwise see [Install GitHub CLI](Install-GitHub-CLI).
3. everkeep itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```sh
git clone https://github.com/m4bwav/everkeep
claude plugin marketplace add ./everkeep
claude plugin install everkeep@everkeep
```

Other agents that read Agent Skills (`SKILL.md`): link or copy `skills/everkeep` into their skills folder.

## A first run

Check that everkeep sees your GitHub account:

```sh
python everkeep/skills/everkeep/scripts/keep.py providers
```

The table lists `github`, your account and its capabilities. Then, inside one of your repositories, plan a pull request triage (nothing changes without `--apply`):

```sh
python everkeep/skills/everkeep/scripts/keep.py prs --plan plan.json
```

Or ask the agent: "triage my PRs".
