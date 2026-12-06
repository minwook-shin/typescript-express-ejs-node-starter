# Modern TypeScript + Express + EJS + HTMX Starter (2026.12)

A lightweight, type-safe server-side rendering starter using ESM, Zod, and HTMX.

> **2026.12 update:** Removed unused dependencies and the unconfigured ESLint setup, added integrity checks to pinned CDN assets, and escaped user input in HTMX responses.

## Requirements

- Node.js 26.14.0 LTS (or a later 26.x release; see `.nvmrc`)
- pnpm 12.26.0

Install pnpm with `npm install --global pnpm@12.26.0`.

## Install and run

Install the exact dependency versions from the lockfile:

```sh
pnpm install --frozen-lockfile --ignore-scripts
```

Start the development server with TypeScript watch mode:

```sh
pnpm dev
```

For production, compile and run the server:

```sh
pnpm build
pnpm start
```

Open `http://localhost:3000`. Use `pnpm test` to run Vitest and `pnpm format` to format files.

## Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Run the server with `tsx --watch` |
| `pnpm build` | Compile TypeScript into `dist/` |
| `pnpm start` | Run the compiled server |
| `pnpm test` | Run tests with Vitest |
| `pnpm format` | Format files with Prettier |

TypeScript source lives in `src/`, EJS templates in `views/`, and compiled output in `dist/`. The GitHub Actions workflow runs tests and builds on Node.js 26 LTS before deploying the static site.

This starter was inspired by Sahat's [Hackathon Starter](https://github.com/sahat/hackathon-starter).
