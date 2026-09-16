# Cloudflare Deployment

> Source review: 2026-09-17, app revision `49b8e857`. This documents the reviewed code and configuration, not confirmation that this revision is deployed.

This page retains the original wiki URL and now focuses on app deployment. See [Architecture](Architecture), [SPA Assets](SPA-Assets), [Glyph Rendering](Glyph-Rendering), [Crawl SPA](Crawl-SPA), and [Operations](Operations) for the former supporting sections.

## Prerequisites

Run commands from the `mojidata-web-app` repository. Install with `npm ci`, check the target Wrangler configuration, and confirm authentication:

```sh
npx wrangler whoami
```

The separate D1 API Worker must already be available for the target environment. Check its data release independently. Updating npm dependencies or uploading browser databases does not migrate D1.

For a data update, complete [SPA Assets](SPA-Assets), including manifest and notice verification, before deploying a client bundle that references the release. For a code-only update, reuse the existing verified release ID. Update glyph shards only when required by [Glyph Rendering](Glyph-Rendering).

## Build-time asset selection

Select the immutable asset release explicitly:

```sh
export MOJIDATA_SPA_ASSET_RELEASE='<verified-release-id>'
export NEXT_PUBLIC_SPA_ASSET_BASE_URL="https://mojidata-spa-assets.mandel59.workers.dev/releases/$MOJIDATA_SPA_ASSET_RELEASE"
export NEXT_PUBLIC_SPA_ASSET_VERSION="$MOJIDATA_SPA_ASSET_RELEASE"
npm run cf:build:asset-worker
```

The release ID is required by `cf:build:asset-worker`. The helper only supplies defaults for `NEXT_PUBLIC_SPA_ASSET_BASE_URL` and `NEXT_PUBLIC_SPA_ASSET_VERSION`, so stale exported values can override its defaults; set them deliberately as above. Check any `NEXT_PUBLIC_SPA_*_URL` per-asset overrides as well.

Use the release root, not the `/assets/` directory, as the base. The client appends asset paths. Release IDs belong in the path; a `v` query parameter alone does not isolate all browser, redirect, R2, Cache API, and OPFS caches.

`cf:build` cleans generated caches, sets `MOJIDATA_SKIP_SPA_ASSETS=1`, and temporarily stashes any legacy `public/assets` directory during OpenNext bundling. Large local data assets remain outside `.open-next/assets`. The resulting Worker is `.open-next/worker.js`.

## Staging

After building with the intended release URLs, deploy with the dedicated configuration:

```sh
node 'node_modules/wrangler/bin/wrangler.js' deploy --config 'wrangler.staging.jsonc'
```

This selects `mojidata-web-app-staging`, its own service self-reference and cache prefix, and the staging D1 API endpoint. The configuration has no production custom-domain route or direct production D1 binding. R2 asset and glyph buckets are shared; select the intended immutable release and avoid overwriting shared objects.

Run [smoke checks](Operations#smoke-checks) against the staging endpoint before production promotion. Staging validates the build, but it does not itself promote the production Worker.

## Production upload and promotion

Check `wrangler.jsonc`, especially the API target, routes, and cache prefix. Rebuild if any browser asset URL differs from the staging build.

```sh
npm run cf:upload
```

Record the Worker version ID from the upload together with the asset release ID, API data release, and application revision. Promote the uploaded version:

```sh
npx wrangler versions deploy '<VERSION_ID>@100%' --message 'Describe the deployment' -y
npx wrangler deployments status
```

Run [Operations](Operations) smoke checks against production after promotion. `npm run cf:deploy` is the combined OpenNext upload/deploy alternative when separate promotion is unnecessary. `npm run cf:deploy:asset-worker` also builds first and requires the same release environment.

Use OpenNext's production upload/deploy handling rather than direct `wrangler deploy '.open-next/worker.js' --no-bundle`; generated modules need the adapter's packaging and module handling.

## Rollback

Keep the previous app version and its immutable asset release throughout the rollback window. Roll back traffic to the recorded app version without rewriting R2 assets. If the API data changed too, use the separate API repository's cutover/rollback procedure to restore a compatible API data release.

Do not delete old release assets immediately after promotion: old browser sessions and rollback versions can still reference them.

## Configuration changes

Run `npm run cf:typegen` after changing `wrangler.jsonc`. Check actual deployed bindings before D1 or routing changes; configuration files and this wiki do not establish live deployment state.

Sources: [checked-in deployment guide](https://github.com/mandel59/mojidata-web-app/blob/main/docs/cloudflare.md), [release build helper](https://github.com/mandel59/mojidata-web-app/blob/9a56a8675142f1c9fc9797acede6a4add18b1d3b/scripts/run-cloudflare-asset-release-build.mjs), [production config](https://github.com/mandel59/mojidata-web-app/blob/main/wrangler.jsonc), [staging config](https://github.com/mandel59/mojidata-web-app/blob/9a56a8675142f1c9fc9797acede6a4add18b1d3b/wrangler.staging.jsonc).
