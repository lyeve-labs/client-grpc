# Contributing to `@lyeve-labs/client-grpc`

## Quick start

```bash
git clone https://github.com/lyeve-labs/client-grpc.git
cd client-grpc
pnpm install
pnpm test         # verify everything works
```

You'll need:

- **Node 26.15.1**, the version `mise.toml` pins
- **pnpm 11.25.0** (the `packageManager` field pins it)

pnpm is the only package manager for working on this repository. The published
package still supports Node 24 or newer, installed with any package manager.

## Repository layout

```
src/
  index.ts           # public API
tests/               # vitest test suite
```

## Coding conventions

- TypeScript everywhere. No plain `.js` files.
- One export entry point via `src/index.ts`. Don't deep-import internals.
- Tests live in `tests/`, named `*.test.ts`.
- Run `pnpm format` before committing. `pnpm format:check` fails on a file
  prettier would change.

## Verifying changes

Before pushing:

```bash
pnpm check          # type-check
pnpm test           # vitest
pnpm format:check   # prettier
pnpm build          # ensure tsup + publint pass
```

GitHub Actions is off for this repository, so a maintainer runs the same set
before a PR merges.

## Branches

Two permanent branches. Both take merge commits only, never a squash or a
rebase merge.

- **`dev`** is integration and always deployable to staging. Every change starts
  here: branch off `dev`, open a PR back into `dev`.
- **`main`** is production and carries the release tags.

Branch names are `<type>/<slug>`, where type is one of `feat` `fix` `hotfix`
`chore` `docs` `refactor` `perf` `test` `ci`. Rebase onto `dev` rather than
merging `dev` into your branch. Only a hotfix branches off `main`, and it must
be merged back into `dev` afterwards.

One logical change per branch.

## Commits

We use Conventional Commits:

- `feat: add X method`
- `fix: handle null response in Y`
- `chore: bump dependencies`
- `docs: update README example`

One logical change per commit. Tidy a noisy branch before review, because
the PR lands as a merge commit with every commit on it.

## Releases

Maintainers cut releases:

1. A release PR carries `dev` into `main`. It moves the changelog section out of
   `[Unreleased]` and bumps the version in `package.json`.
2. The merge commit on `main` gets an annotated `v<version>` tag.
3. A maintainer publishes the package to npm from that tag by hand.

## Questions

Open an issue. The form offers a bug report and a feature request, and either
one reaches the maintainers.
