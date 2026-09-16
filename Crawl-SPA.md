# Crawl SPA

> Source review: 2026-09-17, app revision `49b8e857`. This documents the reviewed code and configuration, not confirmation that this revision is deployed.

## Purpose and implementation

The static crawler frontend is a separate Cloudflare Pages project, `mojidata-crawl`, with the configured endpoint `https://mojidata-crawl.pages.dev/`. It reuses React views and CSS from the app but replaces Next.js navigation, glyph images, and the API adapter with crawl-specific implementations.

It uses SQL.js in a browser Worker with `sql-wasm.wasm`, `moji.db`, and FTS4 `idsfind.db`. This differs from the main app's SQLite Wasm/OPFS path. Glyphs use text fallback, and navigation uses the History API, avoiding app SVG and RSC requests.

Output goes to `dist/crawl-spa`. JavaScript, CSS, and Worker bundles have content-hashed filenames with immutable caching. Canonical URLs point to `https://mojidata.ryusei.dev/...`, with `noindex, follow` response headers.

## Build, verify, and deploy

For production, choose a verified [immutable asset release](SPA-Assets). Set crawl-specific values explicitly if the shell may contain older overrides:

```sh
export MOJIDATA_SPA_ASSET_RELEASE='<verified-release-id>'
export MOJIDATA_CRAWL_SPA_ASSET_BASE_URL="https://mojidata-spa-assets.mandel59.workers.dev/releases/$MOJIDATA_SPA_ASSET_RELEASE"
export MOJIDATA_CRAWL_SPA_ASSET_VERSION="$MOJIDATA_SPA_ASSET_RELEASE"
npm run crawl-spa:build
npm run crawl-spa:verify
npm run crawl-spa:deploy:asset-worker
```

The deployment helper requires the release ID and deploys to the `mojidata-crawl` Pages project using branch `cloudflare`. Verify any crawl-specific per-asset URL overrides before building. The plain `crawl-spa:deploy` command does not itself enforce release selection; use the release-aware helper for this workflow.

Verify the deployed endpoint, optionally including Firefox cache reuse:

```sh
MOJIDATA_CRAWL_SPA_VERIFY_BASE_URL='https://mojidata-crawl.pages.dev' \
MOJIDATA_CRAWL_SPA_VERIFY_FIREFOX_CACHE='1' \
node 'scripts/verify-crawl-spa.mjs'
```

## Crawler redirects

The Cloudflare Single Redirect rule is the primary redirect so matching crawlers avoid an app Worker invocation. The app middleware has a narrow fallback. Common SEO/research crawler families are redirected; Googlebot, Bingbot, and Google-InspectionTool remain on the canonical server-rendered path.

```sh
npm run crawl-spa:redirect:dry-run
npm run crawl-spa:redirect:apply
```

The script can use `CLOUDFLARE_API_TOKEN`. Reading or updating the rule requires suitable Rulesets permissions; Wrangler OAuth alone may not provide them. Single Redirects require the source hostname to be proxied through Cloudflare.

The middleware fallback can be disabled with `CRAWL_SPA_REDIRECT_DISABLE='1'`, or pointed at a test crawl origin using `CRAWL_SPA_REDIRECT_BASE_URL`. These variables do not change the independent Cloudflare rule.

After a redirect change:

```sh
curl -I -A 'Mozilla/5.0 (compatible; SemrushBot/7~bl; +http://www.semrush.com/bot.html)' \
  'https://mojidata.ryusei.dev/idsfind'
curl -I -A 'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)' \
  'https://mojidata.ryusei.dev/mojidata/%E5%90%8D'
```

The first request should redirect to the crawl SPA. The Googlebot request should remain on the canonical app. A redirect executed before OpenNext should not include `x-opennext`; check this when confirming that the Cloudflare rule, rather than only the middleware fallback, handled the request.

Sources: [crawl source](https://github.com/mandel59/mojidata-web-app/tree/main/crawl-spa), [build script](https://github.com/mandel59/mojidata-web-app/blob/main/scripts/build-crawl-spa.mjs), [redirect script](https://github.com/mandel59/mojidata-web-app/blob/main/scripts/configure-crawl-bot-redirect.mjs).
