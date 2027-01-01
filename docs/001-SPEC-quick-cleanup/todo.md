# 001 Tasks: Quick cleanup

Plan: [plan.md](plan.md). Tick only after verifying.

- [x] 1. Remove `@cv` alias from `tsconfig.json` (commit `1f358df`)
- [x] 2. Remove `src/cv.json` (commit `5614daa`)
- [x] 3. Check `KeyboardManager.astro` import; adjust only if needed (commit `9d297a0`)
- [x] 4. Install Node 26 locally and confirm `node --version` (v26.15.1, pinned via `.node-version` in `afddd3b`)
- [-] 5. Add `.nvmrc` with `26` (skipped: dropped per user, `.node-version` used instead)
- [x] 6. Set `engines` in `package.json` to Node `>=26`, remove `npm` entry (commit `9413e0e`)
- [x] 7. Set `node-version: 26` in `.github/workflows/deploy.yml` (commit `d412c6b`)
- [x] 8. Run `pnpm build` on Node 26; confirm zero errors and both locale pages built (exit 0 on v26.15.1)
- [x] 9. Run the grep check for `cv.json` and `@cv` (only hits left: `AGENTS.md`, uncommitted, and README's content paths)
- [x] 10. Rewrite `README.md` per spec (no personal data) (commit `b732de5`)
- [ ] 11. Update `docs/SPEC.md` status for 001 to `implemented` after push and green deploy

Out of plan, needed for task 8: `src/content.config.ts` optional sections (commit `6255688`).
