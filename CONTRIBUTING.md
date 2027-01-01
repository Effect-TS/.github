# Contributing

This project adheres to the Contributor Covenant [code of conduct](./CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [contact@effectul.co](mailto:contact@effectul.co).

## AI-assisted triage and review

Issues and pull requests in Effect-TS repositories are triaged and reviewed with
the help of AI agents. Agents may label, comment on, and ask follow-up questions
about issues and pull requests. Every merge and every close is approved by a
maintainer.

Pull requests will be modified by AI agents to keep quality high. Expect commits
pushed to your branch (review fixes, tests, changesets, formatting), rebases, or
a follow-up pull request that builds on your work. You stay credited as an
author. Please leave "Allow edits by maintainers" enabled so changes can be made
on your branch.

## Issues

We prefer issues over pull requests where possible.
If you report an issue that is then addressed by the Effect team, you will get special attribution in the release notes!

Make sure you are running the latest version of Effect before filing an bug fix issue.
The bug you are experiencing may already have been fixed.

Please try to include as much information as possible including a small reproduction.

## Pull Requests

We welcome contributions via pull requests! Here are some guidelines to help you get started:

1. Fork the repository and clone it to your local machine.
2. Create a new branch for your changes: `git checkout -b my-new-feature`
3. Install dependencies: `pnpm install` (`pnpm@8.x`)
4. Make your changes and add tests if applicable.
5. Run the tests: `pnpm test`
6. Create a changeset for your changes: before committing your changes, create a changeset to document the modifications. This helps in tracking and communicating the changes effectively. To create a changeset, run the following command: `pnpm changeset`.
7. Commit your changes: after creating the changeset, commit your changes with a descriptive commit message: `git commit -am 'Add some feature'`.
8. Push your changes to your fork: `git push origin my-new-feature`.
9. Open a pull request against our `main` branch.

## Pull Request Guidelines

- Please make sure your changes are consistent with the project's existing style and conventions.
- Please write clear commit messages and include a summary of your changes in the pull request description.
- Please make sure all tests pass and add new tests as necessary.
- If your change requires documentation, please update the relevant documentation.
- Please be patient! We will do our best to review your pull request as soon as possible.

## Nix Users

If you are an existing Nix user, repositories that contain a `devenv.nix` file can configure your environment for local development with [devenv](https://devenv.sh):

1. [Install devenv](https://devenv.sh/getting-started/).
2. Run `devenv shell` in the repository to enter the environment.

To activate the environment automatically when you enter the repository, add the [devenv shell hook](https://devenv.sh/auto-activation/) to your shell configuration (for zsh, `eval "$(devenv hook zsh)"` in `~/.zshrc`), then trust the repository once with `devenv allow`.

Repositories that still contain a `.envrc` file use `direnv` instead. To benefit of this, make sure to enable `direnv`:

- [With Home Manager](https://nix-community.github.io/home-manager/options.xhtml#opt-programs.direnv.enable)
- [With NixOS](https://search.nixos.org/options?channel=23.11&show=programs.direnv.enable&from=0&size=50&sort=relevance&type=packages&query=direnv)
