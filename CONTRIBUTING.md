# Contributing

This repository holds what the MSL Armory products share, such as templates, scripts, workflows and docs. It has no product code. To report a bug in a product or to change one, go to its repository, linked from the [README](README.md).

Everyone who takes part follows the [code of conduct](CODE_OF_CONDUCT.md).

## Report a problem or make a request

Open an [issue](https://github.com/msl-armory/msl-armory/issues). For a problem, name the file or workflow, what you expected and what happened. Questions are welcome as issues too.

Report a security flaw through [SECURITY.md](SECURITY.md), never in a public issue.

## Propose a change

For anything larger than a small fix, open an issue first, so we can agree on the change before you make it. A change here can affect every product. Then send a pull request against `main`. Write its title in the imperative and say what changes, such as "Add an issue template for docs".

## What a pull request needs

The `issue` check must pass: the description has a `Fixes` line, as described below.

Other repositories call the workflow in `.github/workflows/dependabot-lock-refresh.yml`. If you change it, say in the pull request how you tested it.

## Link the issue

Each pull request's description needs a line that names the issue it fixes, so that GitHub closes the issue on merge:

```text
Fixes #123
```

Write `Fixes N/A` if there is no issue. The `issue` check enforces this. The commit-msg hook asks for the same line in each commit message. Turn the hooks on once per clone:

```sh
git config core.hooksPath .githooks
```

## What belongs here

- Only what the products share. A product's own docs and scripts belong in its repository.
- Never commit a key, a token or a password.
