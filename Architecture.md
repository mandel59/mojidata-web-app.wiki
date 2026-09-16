# Architecture

> Source review: 2026-09-17, app revision `49b8e857`. This documents the reviewed code and configuration, not confirmation that this revision is deployed.

## Runtime boundaries

The public site is `https://mojidata.ryusei.dev/`. The app Worker is built with OpenNext for Cloudflare.

| Execution path | Data source |
| --- | --- |
| Server-side Mojidata requests in Cloudflare | Separate D1-backed API Worker, selected by `MOJIDATA_API_BASE_URL` |
| Local Node server with no API override | `@mandel59/mojidata-api/node`, using its SQL.js backend |
| Main app browser SPA | SQLite Wasm with OPFS when available; SQL.js fallback |
| Static crawl SPA | SQL.js in a browser Worker using R2-published data |
| Glyph SVG API | Precomputed Jigmo/IPAMJM path shards in R2; bundled fonts in ordinary local development |

The browser SPA and crawl SPA are separate implementations. Do not describe all browser execution as SQL.js-only. The main browser assets include `sqlite3.wasm` and FTS5 `idsfind-fts5.db`, as well as fallback `sql-wasm.wasm` and FTS4 `idsfind.db`.

Canonical paths can select different execution modes through middleware. A canonical URL alone does not prove that a response used server-side data; use `executionMode=server-data` for an explicit server-path smoke check.

## Cloudflare dashboard resources

These names come from the reviewed repository configuration. They are lookup references, not a live inventory.

| Dashboard area | Resource | Source / purpose |
| --- | --- | --- |
| Workers | `mojidata-web-app` | `wrangler.jsonc`; production Next.js/OpenNext app |
| Workers | `mojidata-web-app-staging` | `wrangler.staging.jsonc`; isolated app staging configuration |
| Workers | `mojidata-spa-assets` | `wrangler.spa-assets.jsonc`; browser asset negotiation |
| Pages | `mojidata-crawl` | `package.json`; static crawler frontend |
| Workers | `mojidata-api-d1` / `mojidata-api-d1-staging` | API targets; maintained in the separate `mojidata` repository |
| R2 | `mojidata-web-app-opennext-cache` | Derived OpenNext incremental cache |
| R2 | `mojidata-spa-assets` | Immutable database, Wasm, and notice releases |
| R2 | `mojidata-glyph-font-assets` | Private precomputed glyph paths |
| D1 | Release-specific Mojidata and IDS databases | Resolve active bindings from the API deployment configuration |
| Custom domain | `mojidata.ryusei.dev` | Production app route in `wrangler.jsonc` |

Use the production custom domain for normal traffic. Worker endpoints under `mandel59.workers.dev` are useful for preview and diagnostics. The configured public R2 origin is `https://pub-71ea5f978f41419c8fbd653a44326929.r2.dev`; browser data URLs normally go through the asset Worker and contain a release path.

## App bindings and environments

| Binding or variable | Production configuration | Staging configuration |
| --- | --- | --- |
| `ASSETS` | `.open-next/assets` | `.open-next/assets` |
| `WORKER_SELF_REFERENCE` | `mojidata-web-app` | `mojidata-web-app-staging` |
| `NEXT_INC_CACHE_R2_BUCKET` | `mojidata-web-app-opennext-cache` | Same bucket, separate prefix |
| `GLYPH_FONT_ASSETS` | `mojidata-glyph-font-assets` | Same bucket |
| `MOJIDATA_API_BASE_URL` | `https://mojidata-api-d1.mandel59.workers.dev/` | `https://mojidata-api-d1-staging.mandel59.workers.dev/` |
| `NEXT_INC_CACHE_R2_PREFIX` | `mojidata-web-app-r20260507-unihan-views` | `mojidata-web-app-staging` |
| Production custom-domain routes | Present | Absent |
| Direct D1 bindings in app config | `MOJIDATA_DB`, `IDSFIND_DB` | Absent |

The production app config still declares D1 bindings, but the reviewed server API adapter forwards requests to the separate API when `MOJIDATA_API_BASE_URL` is set. The old wiki's fixed D1 database names and UUIDs are not an authoritative list of active databases. Check the API Worker's configuration and active deployment before an import or cutover; copying the app's declared bindings is not proof of the API's active bindings.

## Source and package ownership

The D1 API Worker is maintained in [mandel59/mojidata](https://github.com/mandel59/mojidata), under `packages/mojidata-api-d1-worker`. Follow that repository's current instructions for D1 import, type generation, validation, deployment, and smoke checks.

This web app consumes published npm packages, including `@mandel59/mojidata`, `@mandel59/idsdb-fts5`, and the API packages. Updating their sources in another checkout does not update this app's installed dependencies or deployed R2 assets. A web-only source change needs no npm publication, but an upstream package change intended for this app needs an available package version and a lockfile update. The D1 Worker itself is deployed separately.

Sources: [production config](https://github.com/mandel59/mojidata-web-app/blob/main/wrangler.jsonc), [staging config](https://github.com/mandel59/mojidata-web-app/blob/9a56a8675142f1c9fc9797acede6a4add18b1d3b/wrangler.staging.jsonc), [server adapter](https://github.com/mandel59/mojidata-web-app/blob/main/src/server/mojidataApiApp.ts), [package manifest](https://github.com/mandel59/mojidata-web-app/blob/main/package.json).
