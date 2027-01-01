# AGENTS.md

## Project

Astro 7.x personal portfolio / CV site, deployed to GitHub Pages at `https://marcelOlecram.github.io/arcmoel-personal-portfolio/`.

## Documentation layout (mandatory)

```
docs/
  ###-SPEC-<name>/           one folder per spec (module or delta), e.g. 004-SPEC-mute-toggles/
    spec.md                  the spec
    plan.md                  implementation plan, created when the spec is planned
    todo.md                  task checklist, created with the plan
```

- **Every new Markdown file goes inside `docs/`.** No `.md` files at the repo root
  except `AGENTS.md` (and `CLAUDE.md` if one is added), because agent tools only find those at the root.
- **New spec:**
  - Create `docs/###-SPEC-<name>/spec.md`.
  - `###` is the next free three-digit number, zero-padded and never reused or renumbered.
  - `<name>` is the kebab-case module id or change slug.
  - Add the new spec to the map in `docs/SPEC.md`.
- **Planning a spec:** write its `plan.md` and `todo.md` **in that spec's folder**. There is no
  shared `tasks/` directory. This overrides any skill default that says `tasks/plan.md` / `tasks/todo.md`.
- Other docs (ADRs, notes, research) also go under `docs/`, e.g. `docs/adr/0001-<title>.md`.

## Spec workflow

- **Do only what the spec says.** If something isn't in the module's Requirements, it's out of
  scope. Put new ideas in that spec's "Out of Scope (Deferred)" section. Don't implement them.
- **Workflow is gated:** Spec → Plan → Tasks → Implement, and the user approves each step
  before the next one starts. Don't write a plan and code in the same turn.
- **Spec changes:** if a design decision changes, update the spec first, then the code. If a
  module has already shipped, write a delta spec in a new numbered folder
  (`docs/###-SPEC-<change-slug>/spec.md`) instead of editing the original. After the change
  ships, fold it back into the original spec and set the delta's status to `Status: implemented`.

## Commands

```sh
pnpm install         # install deps (pnpm only; pnpm-lock.yaml is the lockfile)
pnpm dev             # dev server at localhost:4321
pnpm build           # astro check && astro build (typecheck runs first)
pnpm preview         # preview built site locally
```

There are **no test, lint, or formatter** scripts configured. `pnpm build` is the only verification step — it runs `astro check` (TypeScript) before the build.

## i18n

Two locales: `en` (default), `es`. Configured in `astro.config.mjs` under `i18n`.

- Pages: `src/pages/index.astro` (en), `src/pages/es/index.astro` (es)
- CV data: `src/content/cv/en/cv.json`, `src/content/cv/es/cv.json`

The content collection `cv` is loaded via `getEntry('cv', '${locale}/cv')` in pages.

## Path Aliases (tsconfig.json)

- `@cv` → `./cv.json` (root-level JSON Resume data)
- `@/*` → `src/*`

## Data Architecture

There are **two separate CV data sources**:

1. `src/cv.json` — root-level JSON Resume file (legacy/reference data)
2. `src/content/cv/{en,es}/cv.json` — localized content collection data used by pages at runtime

If editing CV content, prefer the content collection files under `src/content/cv/`. The Zod schema enforcing the shape is in `src/content.config.ts`.

## Build & Deploy

- Push to `master` branch triggers GitHub Actions → deploys to GitHub Pages
- Uses `withastro/action@v3` (auto-detects pnpm from the lockfile and Node 20)
- Site base path: `/arcmoel-personal-portfolio` (set in `astro.config.mjs`)

## Structure

- `src/components/sections/` — page section components (Hero, About, Skills, Experience, Education, Projects)
- `src/layouts/Layout.astro` — single global layout with global styles and print media support
- `src/icons/` — SVG icons consumed by `astro-icon` integration
- `ninja-keys` dependency is installed (command palette component)
- `KeyboardManager` component exists but is **currently commented out** in `src/pages/index.astro`
