# Contributing to michijs

Thanks for your interest in contributing! This guide applies to every
repository of the [michijs](https://github.com/michijs) organization unless a
repository has its own `CONTRIBUTING.md`. Many repositories also have an
`AGENTS.md` with repository-specific details (architecture, scripts,
conventions): read it before starting, it takes precedence over this guide.

- Questions and ideas: [GitHub Discussions](https://github.com/orgs/michijs/discussions).
- Bugs and feature requests: open an issue using the templates.
- Security vulnerabilities: never in public issues, follow the
  [security policy](./SECURITY.md).

For anything bigger than a small fix, open an issue or discussion first so we
can agree on the approach before you invest time in it.

## Setting up your environment

### Bun

All projects use [Bun](https://bun.sh) as package manager, runtime, test
runner, formatter, linter and type checker. Install a recent version (1.5 or
newer, which includes `bun fmt`, `bun lint` and `bun check`):

```bash
curl -fsSL https://bun.sh/install | bash
```

### Installing dependencies

```bash
bun i
```

Public `@michijs/*` packages (`@michijs/michijs`, `@michijs/dev-server`,
`@michijs/shared-configs`...) are published to npm, so public repositories
need no extra setup.

#### Private packages (organization members)

Some packages are only published to
GitHub Packages, which requires a token even to install them. Only private
repositories depend on them. If you have access:

1. Create a [personal access token (classic)](https://github.com/settings/tokens)
   with the `read:packages` scope.
2. Add the `@michijs` scope to your **user-level** `~/.npmrc` (Bun reads it
   too), replacing `your_github_token`:

   ```ini
   @michijs:registry=https://npm.pkg.github.com
   //npm.pkg.github.com/:_authToken=your_github_token
   ```

Never commit an `.npmrc` or paste your token into a repository, a config file
or an issue.

## Workflow

1. Fork the repository (or create a branch if you are a member).
2. Branch from `develop`. `develop` publishes beta versions and deploys to the
   test environment; `master` publishes stable versions and deploys to
   production. Pull requests go to `develop`.
3. Make your changes, with tests (see below).
4. Run the checks listed in [Before opening a pull request](#before-opening-a-pull-request).
5. Open a pull request and fill in the template.

## Stack

Unless a project already uses something else:

- **Language**: TypeScript.
- **Frontend**: [`@michijs/michijs`](https://github.com/michijs/michijs),
  `@michijs/material-design` and
  [`@michijs/dev-server`](https://github.com/michijs/dev-server).
- **Backend and scripts**: Bun.
- **Shared types**: frontend and backend share the same types (e.g. a `shared/`
  package).
- **Cloudflare**: the Cloudflare CLI (`cf`, run with Node), never Wrangler.
  Secrets are never part of the config.

### Dependencies and external assets

- Do not add dependencies outside the `@michijs` scope (or not already in the
  project) without discussing it in an issue first.
- Do not reference styles, scripts, fonts, images or other assets hosted
  outside michijs.com (CDNs, Google Fonts, etc.) without discussing it first.

## Architecture

- Use hexagonal architecture: `domain/` (entities, ports, use-cases),
  `shared/` and `infrastructure/` (adapters). See the
  [michijs architecture](https://github.com/michijs/michijs/blob/master/ARQUITECTURE.md)
  for a reference, adapted to each project.
- `domain` never imports from `infrastructure`. Cross-layer imports use path
  aliases; imports within the same layer are relative.
- Keep business logic and state decoupled from the UI: components only render
  and dispatch user intents; logic lives in use-cases and state in stores or
  services consumed through ports.
- Whenever possible, move data processing, caching and network logic to a
  Service Worker (or a Web Worker for heavy computation), keeping the UI
  functional while it is not active yet.

## Code style

- All code, comments, commits and documentation are written in **English**.
- One responsibility per file (one component, hook, use-case, adapter or helper
  group). About 150 lines is the maximum, tests included: split files instead
  of letting them grow.
- Do not use `any`.
- Apply design patterns when they reduce complexity; avoid over-engineering.
- Formatting and lint rules come from
  [`@michijs/shared-configs`](https://github.com/michijs/shared-configs):
  2 spaces, 80 columns, double quotes, semicolons and trailing commas. Do not
  add other formatters or linters (Biome, Prettier, ESLint...), and do not
  disable rules or add ignore comments to get around them.

### michijs apps

- Load anything not needed for the first render (dialogs, sheets, viewers,
  settings...) lazily with `AsyncComponent`, keeping its open/closed state in a
  separate module.
- Set element properties declaratively with the JSX `_` attribute
  (`<video _={{ muted: true }} />`), not imperatively after rendering.

### UI behavior

- Popups, popovers, menus and context menus toggle: clicking the element that
  opened one while it is open closes it, and clicking elsewhere closes it too.
- Dialog actions: the confirming action first and the dismissive one
  (Cancel / Close) last: `Save` · `Cancel`.

## Package scripts

The CI runs these `package.json` scripts by their exact name, so keep the names
and never repurpose them:

| Script          | Purpose                                                                 |
| --------------- | ----------------------------------------------------------------------- |
| `generate`      | Regenerates committed code or assets (types, schemas, icons...).        |
| `build`         | Builds the deployable app into `./build` (it gets deployed).            |
| `dist`          | Builds the publishable package into `./dist`.                           |
| `e2e`           | End-to-end tests.                                                       |
| `build-desktop` | Builds and packages the desktop app into `./build-desktop`.             |

There are no `fmt`, `lint` or `test` scripts: the CI runs `bun fmt`, `bun lint`
and `bun test` directly. It installs with `bun i --ignore-scripts`, so do not
rely on `preinstall` / `postinstall`.

## Testing

- Unit tests run with `bun test` and must be self-sufficient (build what they
  need, no extra environment variables). Follow the file naming of each
  repository (`*.test.ts` or `*.spec.ts`).
- End-to-end tests use `bun test` with `Bun.WebView` (no Playwright or
  Puppeteer), live in `*.e2e.ts` files and run with `bun run e2e`.
- Add or update tests for every feature and bug fix, including Service Worker
  behavior (first load, offline, update) when relevant.
- E2E tests also cover what users see: take screenshots of the screens and
  states you touch (light/dark, languages, empty/error/offline states, long
  lists), review them, and turn every visual defect you find into an assertion.

## Before opening a pull request

Run, on the whole project:

```bash
bun --config=node_modules/@michijs/shared-configs/bunfig.toml fmt --check
bun --config=node_modules/@michijs/shared-configs/bunfig.toml lint
bun check --no-script
bun test
bun run e2e        # when the project has it
```

Fix every error **and warning** your changes introduce. If you changed
`package.json` scripts or build/tooling config, make sure all of the above
still pass.

## Pull requests

- Keep pull requests focused: one feature or fix per pull request.
- Describe what changes and why, and add screenshots or videos for visible
  changes.
- Update the documentation and the changelog when relevant.

### AI-generated code and slop

You may use AI tools, but you are fully responsible for the code you submit:
review, understand and test it as if you had written it yourself, and be ready
to explain any line of it.

**Any contribution suspected of being slop will be rejected without a detailed
review.** This includes, for example:

- Code you cannot explain or that does not do what the pull request claims.
- Unrequested rewrites, renames or reformatting, unrelated changes or
  generated files with no purpose.
- Invented APIs, options or dependencies, dead code, needless abstractions or
  duplicated logic.
- Comments that restate the code, placeholder or `TODO` code, and tests that
  do not test anything meaningful.
- Pull request descriptions, issues or comments that are generic, inaccurate or
  clearly not written with the change in mind.

The same applies to issues, security reports and discussions.

## License

By contributing, you agree that your contributions are licensed under the
license of the repository you contribute to.
