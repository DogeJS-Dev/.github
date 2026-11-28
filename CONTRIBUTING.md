# Contributing to DogeJS

Thank you for helping. DogeJS is an independent community project (MIT licence, not affiliated with the Dogecoin Foundation). This code can handle people's money, so the bar for changes is: small, tested, and explained.

By contributing you agree that your work is released under the MIT licence of the repository you contribute to.

This guide applies to every repository of the DogeJS organization. A repository may add rules of its own in its README.

## Workflow

1. Open an issue first for anything larger than a typo or a small fix, so the idea can be discussed before you spend time on it.
2. Fork the repository and make a branch from `main`.
3. Install and build as described in that repository's README: `npm install`, `npm run build`.
4. Make the change together with its tests and documentation (see below).
5. Run the build, typecheck and tests of the repository (`npm run build`, `npm run typecheck`, `npm test`). The CI workflow runs them on Node 20 and 22. If the change alters a public behaviour, say which other DogeJS repositories depend on this one (see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)).
6. Open a pull request using the template. Keep it to one topic. Say what you ran.

The maintainers develop in one combined workspace and publish each project from it as a repository of its own. An accepted pull request is applied there and appears in the repository with the next release.

Commit messages: a short imperative first line ("Fix fee rounding for dust outputs"), then a paragraph on why, if it is not obvious.

## Coding standards (what the repository actually does)

There is no linter or formatter configured. Match the surrounding code. `.editorconfig` sets UTF-8, LF line endings, two-space indentation and a final newline.

- **TypeScript, strict.** The repository's `tsconfig.base.json` turns on `strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`, `noUnusedLocals` and `noUnusedParameters`. The repository must typecheck cleanly with `npm run typecheck`.
- **ESM only**, named exports only (no default exports), and relative imports written with the `.js` extension (`import { x } from './x.js'`).
- **Style:** single quotes, semicolons, two spaces, trailing commas in multi-line literals, `const` by default, `#private` fields for secrets.
- **Money is integer koinu, always.** Amounts are `bigint` numbers of koinu (1 DOGE = 100,000,000 koinu). Never use `number` or floating point for an amount, a fee or a balance, not even "just for display": use `formatDoge` and `parseDoge` from `@dogejs/core`. Amounts that cross a JSON boundary travel as decimal strings. A pull request that introduces floating-point money will not be merged.
- **Protocol constants come from Dogecoin Core.** A version byte, a limit, a fee rule or a script rule is copied from the Dogecoin Core source with a `file:line` citation in a comment, not from memory or from Bitcoin.
- **Errors:** throw the package's typed error (`DogeError` in core, `BackendError` in backends, and so on) with a stable `code`, not a bare `Error` with free text.
- **Secrets:** never log, print, serialise or put on a command line a private key, seed or password. Keep every existing safety default (testnet default, dry run default, mainnet confirmation, fee guards, `requirePrevTx`). Do not weaken a guard to make something easier.
- **No runtime surprises in libraries:** library entry points must not touch `window`, `document` or the network when imported; browser elements register themselves only from their own `element` entry.
- **Static only:** no server code, no default endpoint in libraries, no analytics, and no new third-party request without a maintainer's agreement. See the README of the repository.
- **Writing:** short direct sentences, plain words, active voice. No emoji. Keep warnings honest: say what has and has not been tested.

## Tests

- Every behaviour change comes with tests. Every bug fix comes with a test that fails without the fix.
- Tests use [vitest](https://vitest.dev/) and live in each package's `test/` folder as `*.test.ts`. Run them with `npm test`.
- Prefer official vectors (Dogecoin Core test data, BIP reference vectors) over vectors produced by the code under test. Say where a vector comes from.
- Generate throwaway keys at test time. Never commit a key, seed or password that is, or looks like, a real one.
- No test may need the real network. Use the mocks, simulators and fake peers already in the repository.
- All existing tests must pass. Do not delete or loosen a test to make a change pass; explain in the pull request if a test was wrong.
- The numbers in the READMEs (test counts, sizes) are checked by hand; update them when you change them.

## Dependencies

**No new dependencies.** DogeJS ships small, auditable bundles. A pull request that adds a runtime dependency to any package will be declined unless a maintainer has agreed to it in an issue first, with the reason, the size cost and the licence. The same goes for new dev dependencies and for upgrading an existing one. Exact versions are used for the cryptography libraries, and DogeJS repositories depend on each other through exact git tags. Do not run `npm update`.

## Documentation

Update the repository's `README.md` (it follows one order: what it does, try it, screenshots, install, how it works, works with, status, contributing, licence), its reference in `docs/` and its `CHANGELOG.md`. A quick example in a README must be code that you ran. Keep the Status section plain and accurate: do not overstate, do not dramatise.

## Adding a project

New projects start as a proposal in an issue. A new repository follows the shape of the existing ones: README (logo, one-sentence description, screenshots, Install, How it works, Status), LICENSE (MIT), CHANGELOG, `package.json` with `repository`, `homepage` and `bugs` of its own, a CI workflow that builds, typechecks and tests on Node 20 and 22, and a SECURITY.md that points to the organization policy. Depend on other DogeJS repositories through a git tag (for example `github:DogeJS-Dev/core#v0.4.1`) until the packages are on npm.

## Releasing

Nothing has been published to npm yet. Releases are made by the maintainers; contributors do not need to bump versions unless a maintainer asks. A release is a version in `package.json` and a git tag `v<version>`; other DogeJS repositories depend on those tags.

## Security problems

Do not open a public issue for a vulnerability. Follow [SECURITY.md](SECURITY.md).
