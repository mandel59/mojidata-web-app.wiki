# Development

> Source review: 2026-09-17, app revision `49b8e857`. This documents the reviewed code and configuration, not confirmation that this revision is deployed.

## Install and run

Use the lockfile to reproduce dependencies:

```sh
npm ci
npm run dev
```

Open `http://localhost:3000/search`. `predev` prepares SQLite/Wasm assets in `dist/spa-assets`; the app serves them through `/assets/<name>` locally. Ordinary local development does not require an R2 upload. With no `MOJIDATA_API_BASE_URL`, the server uses the local `@mandel59/mojidata-api/node` backend.

The dependency update was validated using Node.js 24.13.0. This is the tested environment, not a new project engine constraint.

## Dependency compatibility

The reviewed manifest requests Mojidata 1.9.0, mojidata-api 3.0.0, Next.js 16.3.5, React 19.3.0, OpenType.js 2.0.0, and OpenNext Cloudflare 1.20.6 with compatible version ranges. Consult `package-lock.json` for resolved versions rather than treating this list as a promise about later installs.

- `@typescript/native` aliases TypeScript 7.0.2 and supplies `tsc`.
- `typescript` aliases the official `@typescript/typescript6` compatibility package, providing the JavaScript compiler API for ESLint, Storybook, and other tools. `npx tsc` checks with TypeScript 7; tools resolving `typescript` directly use the compatibility package.
- ESLint remains on 9.39.5 because the React, accessibility, and import plugins used by `eslint-config-next` do not support ESLint 10 in the reviewed dependency set. Recheck their peer dependencies before upgrading.
- OpenType.js 2 has different ESM exports. The app renderer uses a namespace import; the Node shard-generation script uses the package's CommonJS-compatible default import.

See [Microsoft's TypeScript side-by-side setup](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6.0).

## Validation

Generate Next.js route types before a standalone type check in a fresh checkout:

```sh
npx next typegen
npx tsc --noEmit --incremental false
npm run lint
npm run test:release-assets
npm run build
npm run build-storybook
npm run crawl-spa:build
```

Run focused browser checks with the repository wrapper:

```sh
npx playwright install chromium
npm run test:e2e:target -- -- 'tests/e2e/spa.spec.ts' 'tests/e2e/mojidata.spec.ts' \
  --project=chromium --workers=2 \
  --grep 'renders|paging|moji_joho display mode toggles|glyph SVG APIs|resets results'
```

The dependency update passed these focused Chromium checks (11 tests including setup), lint, type checks, release-asset tests, and the app, Storybook, crawl SPA, and OpenNext builds. These are local validation results, not production smoke results.

Run commands that start Playwright-managed servers sequentially. `npm run verify:ui:sequential` is available for the established UI suite. If an environment stalls while probing an unused localhost port, start `npm run dev -- --port 3310` first and use the wrapper against that server; stop the server afterward. The default local configuration permits server reuse outside CI.

For a Cloudflare build, first select an existing immutable asset release as described in [Cloudflare Deployment](Cloudflare-Deployment). A generic successful `cf:build` is not proof that the intended production release URLs were selected.

Sources: [README](https://github.com/mandel59/mojidata-web-app/blob/main/README.md), [package manifest](https://github.com/mandel59/mojidata-web-app/blob/main/package.json), [tests](https://github.com/mandel59/mojidata-web-app/tree/main/tests/e2e).
