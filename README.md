# Personal Portfolio

A personal portfolio site, built with [Astro](https://astro.build) and available in English and Spanish.

## Requirements

- Node.js 26 (see `.node-version`)
- pnpm

## Commands

| Command        | Action                                   |
| :------------- | :--------------------------------------- |
| `pnpm install` | Install dependencies                     |
| `pnpm dev`     | Start the dev server at `localhost:4321` |
| `pnpm build`   | Type-check and build to `./dist/`        |
| `pnpm preview` | Preview the build locally                |

## Content

Page content is stored in the content collection, one file per language:

- `src/content/cv/en/cv.json`
- `src/content/cv/es/cv.json`

The schema is defined in `src/content.config.ts`.

## Deployment

Pushing to `master` triggers a GitHub Actions workflow that builds the site and deploys it to GitHub Pages.
