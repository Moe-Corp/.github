# Contributing to Moe Corp projects

Thank you for wanting to help. Bug reports, ideas and pull requests are all welcome.

| You have | Where it goes |
|---|---|
| A bug | An issue, using the bug report form |
| A concrete feature proposal | An issue, using the feature request form |
| An idea that is not concrete yet, or a design question | The repository's **Discussions**, category *Ideas* |
| A question about using a project | The repository's **Discussions**, category *Q&A*. See [SUPPORT.md](SUPPORT.md) |
| A fix or a feature you want to write | A pull request. Read the section below first |
| A security vulnerability | Never a public issue. See [SECURITY.md](SECURITY.md) |

## Pull requests

**Open an issue first for anything that is not trivial.** A typo, a broken link or a small,
obvious bug fix can go straight to a pull request. A new feature, a change in behavior or a
refactor needs an issue where the approach is agreed before you write the code. That way no one
spends a weekend on a pull request that cannot be merged.

**The wire protocol is not open for changes yet.** MLWP, the format the SDKs send to the server,
can still change before v1, and those changes are made by the maintainer. Pull requests that change
it will be closed until v1 is frozen. Proposals are welcome in Discussions.

A pull request is ready for review when:

1. **The title follows [Conventional Commits](https://www.conventionalcommits.org)**: `feat:`,
   `fix:`, `docs:`, `refactor:`, `test:`, `chore:`... Pull requests are squash-merged, so the title
   becomes the commit message, and release-please builds the version and the changelog from it.
2. **It links the issue it resolves** with `Closes #123`, when there is one.
3. **Tests cover the change**, or the description says why none are needed.
4. **CI passes.** The workflows of a pull request from outside the organization wait for a
   maintainer's approval before they run.
5. **Docs are updated** if behavior changed.

Each repository's README explains how to install, build and test it.

Keep a pull request to one change. Two unrelated fixes are two pull requests.

### Licensing of contributions

There is no CLA to sign. By opening a pull request you license your contribution under the license
of the repository you contribute to, as the
[GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#6-contributions-under-repository-license)
provide: Apache-2.0 for the SDKs, AGPL-3.0 for the server. You keep the copyright of what you write.

The licenses cover the code, not the MoeLog name. See [TRADEMARK.md](TRADEMARK.md).

## Writing a good bug report

A bug that can be reproduced gets fixed. One that cannot will wait. Include:

1. **Versions**: the package or image version, the runtime (Node or Bun, and its version) and the
   operating system.
2. **The smallest code that reproduces it.** Strip away everything that is not needed to trigger
   the bug. A repository or a single file is ideal.
3. **What you expected, and what happened instead.** Paste errors and logs as text, not as
   screenshots.
4. **Whether it happens every time**, or only sometimes and under what conditions.

Before opening one, search the existing issues, including closed ones.

## Code of conduct

Everyone taking part in Moe Corp spaces follows the [Code of Conduct](CODE_OF_CONDUCT.md).
