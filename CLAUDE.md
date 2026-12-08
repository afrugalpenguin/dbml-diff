# CLAUDE.md

Guidance for Claude when working in this repository.

## What this is

`dbml-diff` is a small, published npm CLI and library (Apache-2.0, homepage dbml-diff.dev) that structurally diffs two DBML schema files and emits the result as text, JSON, annotated DBML (renders as a visual diff in dbdiagram.io), a dbdiagram.io embed URL or iframe, D2 source, a locally rendered SVG, or a T-SQL migration (`--migrate`). Keep it small and focused: open an issue before anything bigger than a fix.

Plain CommonJS JavaScript (`'use strict'`, `require`), no build step. Node >= 22 (`engines`); CI tests on Node 22 and 24.

## Layout

- `lib/parse.js` - DBML text > internal model (via the pinned `@dbml/core`)
- `lib/diff.js` - compares two models; `changeCounts()` is the single source of truth for "did anything change, and how much"
- `lib/emit.js` - every output format (text, json, dbml, d2, migration)
- `lib/render.js` - D2 > SVG via the optional peer dependency `@terrastruct/d2` (lazy loaded)
- `lib/embed.js` - dbdiagram.io embed URL / iframe building (Base64 or `pako:` deflate)
- `lib/index.js` - public API exports; `lib/index.d.ts` - hand-written TypeScript declarations
- `bin/dbml-diff.js` - CLI: arg parsing, `USAGE` text, exit codes
- `__tests__/` - Jest tests, fixtures in `__tests__/fixtures/`, snapshots in `__tests__/__snapshots__/`
- `typecheck/` - `check.ts` plus committed `emitJson` output that tsc checks the declarations against
- `scripts/` - `build-cli-docs.js` (docs/cli.md from `--help`), `build-type-fixtures.js`, `build-roadmap.js` (GitHub Pages roadmap from `roadmap`-labelled issues)
- `docs/` - api, cli, design, migration, stability, visual-diff (shipped in the npm package)

The data flow is `parse > diff > emit`. Most features follow that grain: extend the model, teach the diff, render it.

## Commands

```powershell
npm ci
npm test                    # jest, then tsc -p tsconfig.types.json
npx jest __tests__/diff.test.js
npx jest -u                 # update snapshots (only for intentional output changes)
npm run docs:cli            # regenerate docs/cli.md after changing USAGE in bin/
npm run types:fixtures      # regenerate typecheck/*.json after changing diff() output
node bin/dbml-diff.js a.dbml b.dbml --format json
```

Run `npm test` and show the output before claiming anything is done.

## Design rules (see docs/design.md)

- Match by name, never by position. Enum values and TableGroup members compare as sets. Type comparison is case-insensitive.
- Renames are reported only as candidates, and only in the unambiguous case (exactly one removed and one added column in a table with an identical signature). Never apply a rename silently.
- FKs compare by canonical signature (FK side > parent side). A single moved target is `retargeted`; anything ambiguous goes to `unresolved` verbatim.
- Every count (emitter section guards, stderr summary, exit code) goes through `changeCounts()`. A new change category must be added there, not counted ad hoc.
- Output formats are views over the same `diff()` result and add nothing to it. Diagram logic stays in the dependency-free D2 emitter; `render.js` only renders.
- `--migrate` is T-SQL only. DROP and heuristic RENAME statements must stay commented out (a straight run of the output is non-destructive). Risky statements carry an inline `-- NOTE`.
- `@dbml/core` and `pako` are pinned to exact versions on purpose. Upgrading the parser is a deliberate, changelogged change.

## Public API and semver

The package is post-1.0 and follows semver; `docs/stability.md` defines the contract. Covered: CLI flags and their meaning, exit codes (`0` identical, `1` differences, `2` error), stdout/stderr split (output to stdout or `-o`, summary and warnings to stderr), the `diff()` return shape, exported function signatures and the exported TypeScript types. Not covered: text output wording, stderr summary wording, `columnsChanged[].changes` phrases, dbml/d2/svg layout, exact migration SQL.

Anything that removes or narrows covered surface is a major. Adding optional fields or new formats is a minor.

Drift guards that will fail the suite:

- `__tests__/docs.test.js` asserts `lib/index.js` exports exactly the list in `PUBLIC_API`, and that `docs/cli.md` matches live `--help`. Adding an export means updating that list, `docs/api.md`, `docs/stability.md` and `index.d.ts` together.
- `__tests__/types.test.js` asserts `typecheck/*.json` matches live `emitJson` output. When `diff()` output changes on purpose: `npm run types:fixtures`, then `npm test`; if tsc fails, update `lib/index.d.ts` and the JSDoc typedefs in `diff.js` / `parse.js`. A new result variant needs the `types-a.dbml` / `types-b.dbml` fixture pair extended so it is exercised.
- Snapshot tests in `emit.test.js`: after an intentional emitter change run `npx jest -u` and review the snapshot diff, do not accept blindly.

## Workflow

- Start from a GitHub issue (labels: `bug`, `enhancement`, `documentation`, `question`). Create one if none exists.
- Branch off `main` with a `feature/`, `fix/`, `chore/` or `docs/` prefix. Never commit directly to `main`.
- Write the failing test first where it makes sense.
- One PR per change, body includes `Closes #N`. Merge only when CI is green.
- Add an entry under `## [Unreleased]` in `CHANGELOG.md` (Keep a Changelog style, with the PR or issue number) for any user-visible change.

## Commits

- Conventional Commits: `type(scope): description`, scope required, subject <= 72 chars. Types: feat, fix, docs, refactor, test, chore, build, ci, perf, style. Common scopes: `diff`, `emit`, `cli`, `types`, `embed`, `render`, `readme`, `deps`, `release`.
- A global commit-msg hook enforces the format.
- Plain ASCII in commits, docs and code: no emojis, no arrows; use `-` and `>`.
- Keep branch, commit and PR names generic; never leak private or internal context.

## Releasing

1. Branch `chore/release-X.Y.Z`; bump `version` in `package.json` (and `package-lock.json`); move `[Unreleased]` entries into a dated `## [X.Y.Z]` section.
2. Commit as `chore(release): X.Y.Z`, PR, merge.
3. Tag `vX.Y.Z` on `main` and push the tag. `.github/workflows/publish.yml` checks the tag matches `package.json`, runs tests, publishes to npm with provenance (OIDC, no token), and creates the GitHub Release from the CHANGELOG section.

Do not tag or publish unless asked.

## Never commit

- `testdata/` - private, real schema data (gitignored). Fine to use locally for manual checks; never copy its contents into fixtures, tests, docs, issues or PRs.
- `_site/` (build output), `future.md` (local notes via `.git/info/exclude`), `.claude/settings.local.json`, `Screenshot*.png`, `*.tgz`.

Line endings are normalised to LF by `.gitattributes`.
