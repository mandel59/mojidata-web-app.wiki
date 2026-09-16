# Operations

> Source review: 2026-09-17, app revision `49b8e857`. This documents the reviewed code and configuration, not confirmation that this revision is deployed.

## Smoke checks

Use the target endpoint and release from the deployment record. These examples are commands to run after deployment, not a record that production has passed them.

```sh
export MOJIDATA_VERIFY_APP='https://mojidata.ryusei.dev'
export MOJIDATA_SPA_ASSET_RELEASE='<deployed-release-id>'

curl -fI "$MOJIDATA_VERIFY_APP/search"
curl -fI "$MOJIDATA_VERIFY_APP/ja-JP/mojidata/%E6%BC%A2?executionMode=server-data"
curl -fI "$MOJIDATA_VERIFY_APP/api/glyphwiki/svg/u6f22"
curl -fI "$MOJIDATA_VERIFY_APP/api/ipamjm/svg/u3402"
curl -fsS 'https://mojidata-api-d1.mandel59.workers.dev/api/v1/mojidata?char=%E6%BC%A2&select=char&select=UCS'

curl -fI -H 'Accept-Encoding: br' \
  "https://mojidata-spa-assets.mandel59.workers.dev/releases/$MOJIDATA_SPA_ASSET_RELEASE/assets/moji.db"
curl -fI -H 'Origin: https://mojidata.ryusei.dev' \
  "https://pub-71ea5f978f41419c8fbd653a44326929.r2.dev/releases/$MOJIDATA_SPA_ASSET_RELEASE/assets/moji.db"
curl -fsS \
  "https://pub-71ea5f978f41419c8fbd653a44326929.r2.dev/releases/$MOJIDATA_SPA_ASSET_RELEASE/manifest.json"
```

Expect app/SVG responses to succeed, API JSON for `漢` to include `U+6F22`, a `307` asset redirect to the same release's `.br` object for a Brotli-capable non-WebKit client, and appropriate R2 CORS headers. Check all database/Wasm assets and the five notices in the manifest before release promotion. For staging, change the app and API endpoints to their staging counterparts.

After deploying the temporary Unicode 18.0 alias, compare actual SVG bodies:

```sh
curl -fsS "$MOJIDATA_VERIFY_APP/api/glyphwiki/svg/u2b81e" -o '/tmp/mojidata-u2b81e.svg'
curl -fsS "$MOJIDATA_VERIFY_APP/api/glyphwiki/svg/u6b25" -o '/tmp/mojidata-u6b25.svg'
cmp '/tmp/mojidata-u2b81e.svg' '/tmp/mojidata-u6b25.svg'
```

For browser checks against a remote preview, pass the exact asset base baked into that preview:

```sh
PLAYWRIGHT_TEST_SPA_ASSET_BASE_URL='https://mojidata-spa-assets.mandel59.workers.dev/releases/<release-id>' \
npm run test:e2e:target -- \
  --base-url 'https://<preview-host>' \
  -- 'tests/e2e/spa.spec.ts' --project=chromium \
  --grep 'search-spa renders results in browser|mojidata-spa renders character data in browser'
```

See [Crawl SPA](Crawl-SPA) for crawler redirect and deployed crawler-browser checks.

## Cache handling

| Storage | Effect of an app-only deployment |
| --- | --- |
| OpenNext cache R2 bucket | Old entries remain; builds normally use a different build-ID namespace |
| Glyph shard R2 bucket | Unchanged unless shards are explicitly regenerated/uploaded |
| SPA asset R2 bucket | Unchanged; select an existing release or upload a new immutable release |
| D1 API data | Unchanged; managed by the separate API deployment workflow |

The app's OpenNext cache key contains:

```text
<NEXT_INC_CACHE_R2_PREFIX>/<OPEN_NEXT_BUILD_ID>/<sha256>.cache
```

Use the configured prefix for the deployed revision. The reviewed production config uses `mojidata-web-app-r20260507-unihan-views`, while staging uses `mojidata-web-app-staging` in the same bucket. The older wiki example `mojidata-web-app/<build-id>/` was not the current configured prefix.

`npm run cf:clean-cache` removes only local generated `.next/cache/fetch-cache` and `.open-next/cache`. It runs before the Cloudflare build to avoid uploading accumulated old responses. If a deployment unexpectedly attempts to populate tens of thousands of cache entries, inspect these local caches before proceeding. Historical entry counts are diagnostic context, not a fixed expected count for every build.

Old derived OpenNext namespaces can be retired after confirming they are unused. Coordinate cleanup with active and rollback versions. Glyph shards and SPA releases are source assets, not disposable caches; do not purge them as part of routine cache cleanup. Keep old SPA releases for rollback and existing browser sessions.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Release helper says `Set MOJIDATA_SPA_ASSET_RELEASE` | Select a verified release ID; also clear or correct stale base/version/per-asset overrides |
| New app still shows old browser data | Inspect release paths in the built bundle and requests, then Cache API/OPFS versioning; changing only `v` is insufficient |
| Missing notices or assets | Check the selected release manifest on the public R2 origin and the upload inputs |
| SVG errors / CPU-limit errors | Check `GLYPH_FONT_ASSETS`, required path shard objects, and renderer code; avoid replacing shard lookup with production TTF parsing |
| Wrangler `Invalid access token [code: 9109]` | Renew authentication with `npx wrangler login` |
| Redirect Rulesets permission error | Use a token with the required Rulesets permissions |
| Standalone type check lacks `PageProps` / `LayoutProps` | Run `npx next typegen` first |
| Next.js middleware deprecation warning | The reviewed source still uses `middleware.ts`; validate OpenNext compatibility before migrating to `proxy.ts` |

## Analytics and privacy

Vercel Web Analytics and Vercel Speed Insights were removed from dependencies and the root layout in app revision `49b8e857`. The old enable/disable environment flags no longer control an integration in this source revision.

Cloudflare Web Analytics is not injected by the reviewed app code. Platform-side settings and the currently deployed app must be checked separately. Update the privacy policy and deployment documentation before introducing a new analytics integration.

Sources: [cache cleanup](https://github.com/mandel59/mojidata-web-app/blob/main/scripts/clean-cloudflare-build-cache.mjs), [deployment guide](https://github.com/mandel59/mojidata-web-app/blob/main/docs/cloudflare.md), [root layout](https://github.com/mandel59/mojidata-web-app/blob/main/src/app/%5Blang%5D/layout.tsx).
