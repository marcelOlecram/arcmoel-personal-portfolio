# 001 Plan: Quick cleanup

Source: [spec.md](spec.md)

## Approach

Three independent changes, done in this order so each step can be verified with `pnpm build` before the next:

1. **Legacy CV data first.** It is the only change that touches code. Remove the `@cv` alias and the `src/cv.json` file, and point `KeyboardManager.astro` at the content collection (or leave its import path untouched if it's only used in commented-out code; decide while reading the file). Build to confirm.
2. **Node version.** Add `.nvmrc` (26), set `engines.node` in `package.json` (`>=26`) and drop `engines.npm`. Set `node-version: 26` on the `withastro/action@v3` step in `deploy.yml`, uncommenting that line. Build locally on Node 26 to confirm.
3. **README.** Rewrite with the personal-data-free content from the spec. No code impact, so it goes last.

## Risks

- **Node 26 on the runner**: if the action rejects `26` as a version string, fall back to the explicit `26.15.1`. Confirmed only by the post-push deploy run.
- **`KeyboardManager.astro` import**: it's commented out in both pages, so removing `src/cv.json` won't break the build, but the file itself would still have a dead import. Spec says no palette change, so only adjust the import line if needed, nothing else.
- **Local Node**: machine currently runs Node 24.20.0. Building on 26 requires installing it first (e.g. via nvm/fnm); this is a local environment step, not a repo change.

## Verification

- `pnpm build` passes on Node 26.
- `grep -rn "cv.json\|@cv" --exclude-dir=node_modules --exclude-dir=dist` shows no references to the removed file, except AGENTS.md's historical notes, which are updated separately.
- Manual check: `README.md` has no name, contact, address, phone, or profile links.
- After push: deploy workflow green on `master`.
