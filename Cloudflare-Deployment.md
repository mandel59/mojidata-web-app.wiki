# Cloudflare Deployment

Last verified: 2026-05-01

This page describes the Cloudflare deployment path for `mojidata-web-app`.

## Architecture

`mojidata-web-app` runs as a Cloudflare Worker built by OpenNext for Cloudflare.
The app does not open local SQLite databases in the Worker request path.
Server-side Mojidata requests are forwarded to a separate D1-backed API Worker deployed from the `mojidata` repository.

| Component | Cloudflare resource | Purpose |
| --- | --- | --- |
| Web app Worker | `mojidata-web-app` | Next.js/OpenNext Worker for SSR, routing, and static assets |
| D1 API Worker | `mojidata-api-d1` | Hono API backed by Cloudflare D1 |
| D1 database | `mojidata-api-d1-mojidata` | Mojidata tables |
| D1 database | `mojidata-api-d1-idsfind` | IDS find/search tables |
| R2 bucket | `mojidata-web-app-opennext-cache` | OpenNext incremental cache |
| R2 bucket | `mojidata-spa-assets` | Public SPA database assets |
| R2 bucket | `mojidata-glyph-font-assets` | Private SVG glyph path shards |
| SPA asset Worker | `mojidata-spa-assets` | Redirects browser SPA assets to Brotli or raw R2 objects |

## Cloudflare Dashboard Items

These are the names to look up in the Cloudflare dashboard when checking
deployments, storage, and production routing for the current deployment shape.

| Dashboard area | Item name | Defined in | Purpose |
| --- | --- | --- | --- |
| Workers & Pages / Workers | `mojidata-web-app` | `wrangler.jsonc` | Main Next.js/OpenNext Worker for `mojidata.ryusei.dev` |
| Workers & Pages / Workers | `mojidata-spa-assets` | `wrangler.spa-assets.jsonc` | Redirect Worker for browser SQLite/Wasm assets |
| Workers & Pages / Pages | `mojidata-crawl` | `package.json` `crawl-spa:deploy` | Static crawl SPA for non-major crawlers |
| Workers & Pages / Workers | `mojidata-api-d1` | `mojidata` repository | D1-backed Mojidata API Worker |
| R2 | `mojidata-web-app-opennext-cache` | `wrangler.jsonc` | OpenNext incremental cache |
| R2 | `mojidata-spa-assets` | Upload scripts and asset Worker config | Public SPA database and SQL.js assets |
| R2 | `mojidata-glyph-font-assets` | `wrangler.jsonc` | Precomputed glyph path shards for SVG routes |
| D1 | `mojidata-api-d1-mojidata` | `mojidata` repository | Mojidata tables for the API Worker |
| D1 | `mojidata-api-d1-idsfind` | `mojidata` repository | IDS find/search tables for the API Worker |
| Websites / DNS or Workers custom domains | `mojidata.ryusei.dev` | `wrangler.jsonc` route config | Production custom domain for the main Worker |

Current public endpoints:

| Endpoint | URL |
| --- | --- |
| Web app Worker | `https://mojidata-web-app.mandel59.workers.dev` |
| D1 API Worker | `https://mojidata-api-d1.mandel59.workers.dev` |
| SPA asset Worker | `https://mojidata-spa-assets.mandel59.workers.dev` |
| R2 SPA assets | `https://pub-71ea5f978f41419c8fbd653a44326929.r2.dev/assets/` |

## Web App Configuration

The Cloudflare Worker config lives in `mojidata-web-app/wrangler.jsonc`.

Required bindings:

| Binding | Value | Notes |
| --- | --- | --- |
| `ASSETS` | `.open-next/assets` | OpenNext static assets |
| `WORKER_SELF_REFERENCE` | `mojidata-web-app` | Required by OpenNext cache/revalidation internals |
| `NEXT_INC_CACHE_R2_BUCKET` | `mojidata-web-app-opennext-cache` | Private R2 bucket for incremental cache |
| `GLYPH_FONT_ASSETS` | `mojidata-glyph-font-assets` | Private R2 bucket for precomputed glyph path shards |
| `MOJIDATA_API_BASE_URL` | `https://mojidata-api-d1.mandel59.workers.dev/` | Server-side API base URL |
| `NEXT_INC_CACHE_R2_PREFIX` | `mojidata-web-app` | Prefix for OpenNext cache objects |

The web app uses `MOJIDATA_API_BASE_URL` to decide whether to call the remote API Worker.
If the variable is set, `src/server/mojidataApiApp.ts` forwards requests with `fetch()`.
If it is not set, local Node development can still fall back to `@mandel59/mojidata-api/node.js`.

## R2 SVG Glyph Shards

SVG glyph routes use precomputed path data from R2.
The Worker does not fetch SVG images from `glyphwiki.org` and does not parse large TTF files in the production request path.

Private R2 bucket:

```text
mojidata-glyph-font-assets
```

Object key layout:

```text
glyph-paths/v1/jigmo/<prefix>.json.gz
glyph-paths/v1/ipamjm/<prefix>.json.gz
```

`<prefix>` is the first three characters of the glyph name.
For example:

```text
glyph-paths/v1/jigmo/u6f.json.gz    # contains u6f22
glyph-paths/v1/ipamjm/u34.json.gz   # contains u3402
```

Generate shards locally:

```sh
npm run cf:generate-glyph-path-shards
```

Upload shards to R2:

```sh
npm run cf:upload-glyph-path-shards
```

Current generated size is about 116 MiB:

- Jigmo: 185 shards, 155,421 glyphs, about 81 MiB compressed.
- IPAMJM: 141 shards, 66,055 glyphs, about 33 MiB compressed.

Wrangler OAuth can fail if many `wrangler r2 object put` processes refresh the token concurrently.
The upload script defaults to sequential uploads for reliability.

## D1 API Worker

The D1 API Worker lives in the `mojidata` repository.

Relevant config:

- `packages/mojidata-api-d1-worker/wrangler.jsonc`
- `packages/mojidata-api-d1-worker/cloudflare-env.d.ts`

Current default D1 bindings:

| Binding | Database | Database ID |
| --- | --- | --- |
| `MOJIDATA_DB` | `mojidata-api-d1-mojidata` | `7db8cd1a-c166-4192-a90e-0c1e782a1654` |
| `IDSFIND_DB` | `mojidata-api-d1-idsfind` | `095f48e1-4a92-481f-83c8-ef71a35ac98f` |

Recommended validation and deploy commands:

```sh
cd /path/to/mojidata
corepack yarn mojidata-api:d1:typegen
corepack yarn mojidata-api:d1:check
corepack yarn mojidata-api:d1:deploy
corepack yarn mojidata-api:d1:smoke
```

## R2 SPA Assets

The SPA mode uses large SQL.js assets from R2 instead of bundling them into the Worker assets.

Public R2 bucket:

```text
mojidata-spa-assets
```

Public URL prefix:

```text
https://pub-71ea5f978f41419c8fbd653a44326929.r2.dev/assets/
```

The object keys include the `assets/` prefix:

```text
assets/sql-wasm.wasm
assets/moji.db
assets/idsfind.db
assets/sql-wasm.wasm.br
assets/moji.db.br
assets/idsfind.db.br
assets/sql-wasm.wasm.gz
assets/moji.db.gz
assets/idsfind.db.gz
```

The CORS config is stored at:

```text
cloudflare/r2-spa-assets-cors.json
```

Apply CORS:

```sh
npx wrangler r2 bucket cors set mojidata-spa-assets --file 'cloudflare/r2-spa-assets-cors.json' --force
```

Upload SPA assets:

```sh
npm run cf:upload-spa-assets -- --bucket mojidata-spa-assets
```

The upload command regenerates the local asset directory at `dist/spa-assets`
before uploading. Use `--dir <path>` or `MOJIDATA_SPA_ASSETS_DIR` only when
uploading a prebuilt alternate directory.

Deploy the SPA asset Worker:

```sh
npm run cf:asset-worker:dry-run
npm run cf:asset-worker:deploy
```

Cloudflare production builds should route all browser SQLite/Wasm assets through
the asset Worker:

```sh
npm run cf:build:asset-worker
```

The underlying `cf:build` wrapper temporarily stashes any legacy `public/assets`
directory during the OpenNext build, then restores it afterward. This keeps
local SQLite/Wasm development assets out of `.open-next/assets`. Local
Next.js development can still serve `/assets/<name>` from `dist/spa-assets`
through the app route.

This script bakes these URLs into the OpenNext client bundle:

```text
https://mojidata-spa-assets.mandel59.workers.dev/assets/sql-wasm.wasm
https://mojidata-spa-assets.mandel59.workers.dev/assets/moji.db
https://mojidata-spa-assets.mandel59.workers.dev/assets/idsfind.db
```

The asset Worker is a lightweight negotiation layer. It returns a long-lived 307
redirect to either the Brotli R2 object or the raw R2 object:

```text
/assets/sql-wasm.wasm -> /assets/sql-wasm.wasm.br  # when Accept-Encoding includes br
/assets/moji.db       -> /assets/moji.db.br        # when Accept-Encoding includes br
/assets/idsfind.db    -> /assets/idsfind.db.br     # when Accept-Encoding includes br
```

For Safari/WebKit user agents, DB assets are redirected to raw R2 objects because
large `application/octet-stream` responses with `Content-Encoding` have been
fragile in WebKit testing.

Do not serve precompressed `.br` objects by streaming an R2 binding body from the
Worker with `Content-Encoding: br`. Browser testing showed that this exposes
compressed bytes to `fetch().arrayBuffer()`. Direct public R2 `.br` responses
decode correctly, so the Worker redirects instead of acting as the byte-serving
origin.

The raw `moji.db` object is about 92.8 MiB, which can exceed Firefox's default
disk cache entry size. The current Brotli `moji.db.br` object is about 26.1 MiB,
and Firefox has been verified to reuse it from HTTP cache after the redirect.

## OpenNext Cache Handling

OpenNext uploads `.open-next/cache` into the `mojidata-web-app-opennext-cache` R2 bucket.
The `cf:build` script intentionally removes stale generated caches first:

```sh
npm run cf:clean-cache
```

This deletes only generated paths:

```text
.next/cache/fetch-cache
.open-next/cache
```

Reason: local `.next/cache/fetch-cache` can accumulate old GlyphWiki/IPAMJM SVG and API responses.
Before this cleanup existed, OpenNext attempted to populate about 51,852 R2 cache entries.
After a clean build, the expected initial cache count is small, around 10 entries.

If `opennextjs-cloudflare upload` or `deploy` tries to populate tens of thousands of entries, stop and check for stale `.next/cache/fetch-cache`.

### R2 cache behavior after deploy

Deploying a new Worker version does not purge or rewrite existing R2 objects.
Each R2 bucket has a different freshness model:

| R2 bucket | What happens after a code-only deploy |
| --- | --- |
| `mojidata-web-app-opennext-cache` | Old OpenNext cache objects remain in R2. New builds normally use a new `OPEN_NEXT_BUILD_ID`, so the deployed Worker reads and writes a different key prefix. |
| `mojidata-glyph-font-assets` | Glyph path shards are unchanged. Rebuild and upload them only when the bundled glyph fonts or generated shard format changes. |
| `mojidata-spa-assets` | SPA database assets are unchanged. Upload them only when `moji.db`, `idsfind.db`, or `sql-wasm.wasm` changes. |

OpenNext incremental cache keys include:

```text
<NEXT_INC_CACHE_R2_PREFIX>/<OPEN_NEXT_BUILD_ID>/<sha256>.cache
```

For the current production config, the prefix starts with:

```text
mojidata-web-app/<build-id>/
```

This means a normal rebuild/deploy switches to a new cache namespace instead of
mutating the old one. The old namespace can be deleted later to reclaim R2
storage after the deployment is verified. It is safe to delete old objects under
`mojidata-web-app-opennext-cache/mojidata-web-app/<old-build-id>/` because they
are derived cache data and can be regenerated.

Do not treat `mojidata-glyph-font-assets` or `mojidata-spa-assets` as disposable
cache buckets. They hold source assets used by production requests. Deleting
them can break SVG rendering or SPA mode until the assets are uploaded again.

For SVG 500 fixes, an R2 purge is usually not required. The failed response is
not the glyph shard data itself; deploying the fixed Worker code is enough as
long as the required glyph shard objects exist in `mojidata-glyph-font-assets`.
If the actual SVG output changes for already-successful glyphs, remember that
clients may still hold cached `200` SVG responses according to the response
`Cache-Control` headers.

## Crawl SPA

Non-major crawlers can be redirected to a static client-side crawl SPA instead
of the OpenNext Worker. This keeps crawlers on cache-friendly browser assets and
avoids repeated SSR/RSC/API requests while still exposing the same public
character/search data.

Cloudflare Pages project:

```text
mojidata-crawl
```

Current endpoint:

```text
https://mojidata-crawl.pages.dev
```

Build and verify locally:

```sh
npm run crawl-spa:build
npm run crawl-spa:verify
```

Deploy with all SQLite/Wasm assets routed through `mojidata-spa-assets`:

```sh
npm run crawl-spa:deploy:asset-worker
```

Verify the deployed crawl SPA, including Firefox reuse of the cached Brotli
`moji.db` response:

```sh
MOJIDATA_CRAWL_SPA_VERIFY_BASE_URL='https://mojidata-crawl.pages.dev' \
MOJIDATA_CRAWL_SPA_VERIFY_FIREFOX_CACHE='1' \
node scripts/verify-crawl-spa.mjs
```

The crawl SPA reuses the production React view components and CSS modules. It
replaces only the Next.js router/link APIs, SVG glyph image components, and
browser API adapter with crawl-specific shims. Its canonical URLs point back to
`https://mojidata.ryusei.dev/...`, and it sets `X-Robots-Tag: noindex, follow`.

## Recommended Web Deploy Flow

Use this flow from the `mojidata-web-app` repository.

1. Confirm Wrangler login.

```sh
npx wrangler whoami
```

2. Build OpenNext output with SPA asset Worker URLs baked into the client bundle.

```sh
npm run cf:build:asset-worker
```

3. Upload a new Worker version.

```sh
npm run cf:upload
```

4. Promote the uploaded version to production traffic.

Replace `<VERSION_ID>` with the ID printed by `cf:upload`.

```sh
npx wrangler versions deploy '<VERSION_ID>@100%' --message 'Describe the deployment' -y
```

5. Confirm deployment status.

```sh
npx wrangler deployments status
```

Avoid direct `wrangler deploy '.open-next/worker.js' --no-bundle` unless Wrangler module rules are configured.
The generated OpenNext Worker imports additional modules such as `cloudflare/images.js`; direct deployment without OpenNext's upload handling can fail validation.

## Smoke Checks

Run these after deploy.

```sh
curl -I 'https://mojidata-web-app.mandel59.workers.dev/search'
curl -I 'https://mojidata-web-app.mandel59.workers.dev/ja-JP/mojidata/%E6%BC%A2?executionMode=server-data'
curl -I 'https://mojidata-web-app.mandel59.workers.dev/api/glyphwiki/svg/u6f22'
curl -I 'https://mojidata-web-app.mandel59.workers.dev/api/ipamjm/svg/u3402'
curl -sS 'https://mojidata-api-d1.mandel59.workers.dev/api/v1/mojidata?char=%E6%BC%A2&select=char&select=UCS'
curl -I -H 'Origin: https://mojidata-web-app.mandel59.workers.dev' 'https://pub-71ea5f978f41419c8fbd653a44326929.r2.dev/assets/moji.db'
curl -I -H 'Accept-Encoding: br' 'https://mojidata-spa-assets.mandel59.workers.dev/assets/moji.db'
npm run lint
```

Expected results:

- Web app pages return `HTTP 200`.
- SVG glyph routes return `HTTP 200` and do not produce Cloudflare `1102` CPU limit errors.
- D1 API returns JSON including `U+6F22` for `漢`.
- R2 asset responses include `Access-Control-Allow-Origin: *` when an `Origin` header is sent.
- SPA asset Worker responses return `HTTP 307` to `.br` R2 objects for modern browsers.
- `npm run lint` may show warnings in generated `worker-configuration.d.ts`, but should have no errors.

## npm Release Requirement

No npm release is required for the current Cloudflare deployment path.
Both repositories are deployed from workspace source.

Only publish additional npm packages when external consumers need to install them from npm.
As of this deployment path, `@mandel59/mojidata-api-d1` and `@mandel59/idsdb-fts5` are not required to be published for production deployment.

## Known Notes

- `middleware.ts` still emits a Next.js deprecation warning. Do not rename it to `proxy.ts` until OpenNext Cloudflare support is confirmed in this repository.
- Wrangler OAuth tokens can expire. If Cloudflare API calls fail with `Invalid access token [code: 9109]`, run `npx wrangler login`.
- R2 SPA assets are served under `/assets/`; checking the R2 root path such as `/moji.db` will return 404.
