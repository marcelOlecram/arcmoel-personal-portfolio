# 001 SPEC: Quick cleanup

Status: approved (plan next)

## Objective

Remove stale and misleading project artifacts so the repo reflects the current Astro 7 + pnpm setup. Covers three small, independent fixes. Goal: a new contributor (or future you) can read the README, run the site, and know which CV data file is authoritative.

Target users: the site owner (editing CV content) and any developer reading the repo.

## Requirements

1. **README**: replace the stock Astro "basics" template with a short README that:
   - States that this is a personal portfolio project (bilingual, `en` + `es`).
   - Contains no personal data: no name, contact details, address, phone, or profile links. The live URL is also left out.
   - Lists setup and commands using pnpm: `pnpm install`, `pnpm dev`, `pnpm build`, `pnpm preview`.
   - Says where CV content lives and which file to edit (`src/content/cv/{en,es}/cv.json`), without including any of its content.
   - Notes that pushing to `master` triggers the GitHub Pages deploy.
2. **Legacy CV data**: resolve the two-source problem for `src/cv.json`.
   - Currently referenced by: `tsconfig.json` alias `@cv` (points to `./cv.json`, which does not exist at root), and `src/components/KeyboardManager.astro` (imports `basics` from `../cv.json`).
   - Remove `src/cv.json` and the `@cv` alias. Update any consumer to read from the content collection instead.
3. **Node version**: the deploy workflow (`.github/workflows/deploy.yml`) builds with the `withastro/action@v3` default, Node 20. Astro 7.5.8 declares `engines.node >= 22.23.4`.
   - Pin the deploy workflow to the newest Node LTS, **Node 26** (26.15.x at time of writing).
   - Pin the same version for local development (`.nvmrc`, and `engines` in `package.json`).
   - Remove the `npm` entry from `engines`, since the repo is pnpm-only.

**Not changed by this spec:** the command palette. `KeyboardManager` stays commented out in `src/pages/index.astro` and `src/pages/es/index.astro`, and `ninja-keys` stays in `package.json`. Keep-or-remove is deferred to a future spec.

## Commands

- Install: `pnpm install`
- Verify: `pnpm build` (runs `astro check` then `astro build`). This is the only verification step; no tests or lint exist.

## Project Structure (touched files)

- `README.md` (rewrite)
- `src/cv.json` (remove)
- `tsconfig.json` (remove `@cv` alias)
- `src/components/KeyboardManager.astro` (only if it must change to drop the `../cv.json` import; its content is otherwise unchanged)
- `package.json` (`engines`)
- `.github/workflows/deploy.yml` (Node version)
- `.nvmrc` (new)

## Code Style

Follow existing style in each file. No new tooling is introduced by this spec (linting is in spec 004).

## Testing Strategy

- `pnpm build` passes with zero errors on Node 26.
- Built output still contains both `/index.html` and `/es/index.html`, with CV content rendered from the content collection.
- `grep` for `src/cv.json`, `@cv`, and `../cv.json` returns no hits.
- README contains no personal data (manual check against `src/content/cv/*`).
- Deploy workflow runs green on `master` after the change (verified after push).

## Boundaries

- **Always**: keep both locales building; keep `pnpm-lock.yaml` as the only lockfile.
- **Ask first**: deleting any file outside the list above; changing CV content itself.
- **Never**: add features, restyle sections, or touch the data in `src/content/cv/*` beyond what the build needs. Other suggestions belong in their own specs.

## Out of Scope (Deferred)

- Command palette (`KeyboardManager`, `ninja-keys`): future spec.
- Lint/format tooling and dependency bot config: spec 004 (Quality and maintenance).
- Discoverability, content features, and nice-to-have items: specs 002, 003, 005.

## Decisions

- README audience: short project statement only, no personal data.
- Command palette: keep commented out, no change.
- Node: newest LTS, 26.
