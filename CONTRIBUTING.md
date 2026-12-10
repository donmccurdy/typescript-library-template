# Contributing

## AI Policy

Contributors may use LLM-based tools, however:

- A human must be in the loop when opening PRs and issues.
- Bug reports and fixes must be identified and requested by a human.
- Communication with project maintainers, including PR descriptions and comments, must be written by a human.

I have limited time to review PRs and issues; I prefer to prioritize that time toward the needs of humans using the project, and not burnishing the GitHub resume of an AI tool. Disinterested automation scanning for bugs and filing PRs will be considered spam. If I suspect these rules have been broken, your issue or PR will be closed.

## Quickstart

After cloning the repository, install project dependencies. If you haven't worked with Yarn v2+ before, you will need to enable [Corepack](https://yarnpkg.com/corepack) first.

```bash
# First-time Yarn v2+ setup.
corepack enable

# Install dependencies.
yarn install
```

To build and test all code, run:

```bash
# Build
yarn build

# Test
yarn test
```

## Pull requests

Before adding new features or packages to the repository, please open an issue on GitHub to discuss
your proposal. Some features may not fit the current scope of the project, or may be more than I am
able to maintain long-term. Changes including test coverage are strongly preferred. If you're not
sure how to fix an issue, contributing a failing unit test for the issue can be very helpful!

## Testing

Unit tests use [`node:test`](https://nodejs.org/api/test.html).

```bash
# run all tests
yarn test

# run one test, watching for source file changes to re-run
node --test --watch src/path/to/file.test.ts
```

To use a debugger and step through tests using Chrome Developer Tools, add a `debugger;` statement to the body of the test, then run:

```bash
node --test --inspect-brk src/path/to/file.test.ts
```

## Releasing

> NOTE: Only the maintainer can create new releases.

To create a release, first increment the package version.

```bash
yarn version [ patch | minor | major | X.Y.Z ]
```

Reauthenticate with `yarn npm login`, and then publish to npm and push to GitHub:

```bash
# stable release
yarn release

# alpha release
yarn prerelease
```
