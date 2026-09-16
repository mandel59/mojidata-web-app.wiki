# SPA Assets

> Source review: 2026-09-17, app revision `49b8e857`. This documents the reviewed code and configuration, not confirmation that this revision is deployed.

## Asset sets

The main browser SPA uses SQLite Wasm/OPFS when available and has a SQL.js fallback. The crawl SPA uses the SQL.js path. A release must carry the assets required by both.

| Asset | Purpose |
| --- | --- |
| `sqlite3.wasm` | Main SQLite Wasm runtime |
| `sql-wasm.wasm` | SQL.js runtime for fallback and crawl SPA |
| `moji.db` | Character information |
| `idsfind-fts5.db` | FTS5 IDS/search database for SQLite Wasm |
| `idsfind.db` | FTS4 IDS/search database for SQL.js |

Each release also includes five notice/source files: `mojidata-LICENSE.md`, `mojidata-SOURCES.txt`, `unicode-LICENSE.txt`, `cmap-resources-LICENSE.txt`, and `idsdb-LICENSE.md`.

## Immutable object layout

The production bucket is `mojidata-spa-assets`. Object keys have no leading slash:

```text
releases/<release-id>/manifest.json
releases/<release-id>/assets/moji.db
releases/<release-id>/assets/moji.db.br
releases/<release-id>/assets/moji.db.gz
releases/<release-id>/assets/sqlite3.wasm
releases/<release-id>/assets/idsfind-fts5.db
releases/<release-id>/assets/mojidata-LICENSE.md
```

The same layout carries the other Wasm, database, and notice files and their generated compression variants. `manifest.json` records asset byte lengths, SHA-256 digests, and notice keys. Use it for the selected release's sizes; the old wiki's database and compressed-size estimates are not current measurements.

## Prepare and upload a data release

Choose an unused release ID and verified input files. The notice files and source inventory must correspond to those databases.

```sh
export MOJIDATA_SPA_ASSET_RELEASE='<new-release-id>'
npm run cf:upload-spa-assets -- \
  --bucket 'mojidata-spa-assets' \
  --mojidata-db '/path/to/verified/moji.db' \
  --idsfind-db '/path/to/verified/idsfind.db' \
  --idsfind-fts5-db '/path/to/verified/idsfind-fts5.db' \
  --mojidata-package-dir '/path/to/verified/mojidata-package' \
  --idsdb-package-dir '/path/to/verified/idsdb-package' \
  --dry-run
```

The command regenerates local assets in `dist/spa-assets` and writes `manifest.json` without contacting R2 in dry-run mode. Review the manifest, data provenance, and all five notice files. Then repeat the same command with the same inputs and release ID, omitting only `--dry-run`, to upload.

Package-based defaults are useful for local development. For a data release, explicitly supply all three database paths and both package directories so the release does not depend on incidental contents of `node_modules`. `--dir` / `MOJIDATA_SPA_ASSETS_DIR` selects an alternate asset directory; it does not remove the preparation step.

An existing release manifest is rejected by default. Do not use `--force` for routine releases; create a new ID. Production legacy `/assets/*` uploads are rejected even with `--legacy-stable`, which is only for non-production legacy buckets.

## Asset Worker and CORS

The asset Worker is configured by `wrangler.spa-assets.jsonc` and redirects to the R2 origin configured there. Deploy it when its code or configuration changes:

```sh
npm run cf:asset-worker:dry-run
npm run cf:asset-worker:deploy
```

The R2 CORS definition is checked in at `cloudflare/r2-spa-assets-cors.json`:

```sh
npx wrangler r2 bucket cors set 'mojidata-spa-assets' \
  --file 'cloudflare/r2-spa-assets-cors.json' --force
```

A typical browser URL is:

```text
https://mojidata-spa-assets.mandel59.workers.dev/releases/<release-id>/assets/moji.db
```

The Worker returns `307` to the matching public R2 `.br` object when the browser advertises Brotli. Safari/WebKit database requests use raw objects because large compressed database responses have been fragile in browser testing. Responses vary on `Accept-Encoding`, and database redirects also vary on `User-Agent`.

| URL family | Redirect cache policy |
| --- | --- |
| `/releases/<release-id>/assets/*` | `public, max-age=31536000, immutable` |
| Legacy `/assets/*` | `public, max-age=300, must-revalidate` |

Legacy URLs remain for old deployments and browser sessions, not as the normal data-update path. The asset Worker routes known asset/notice filenames; fetch `manifest.json` from the R2 origin, not from the asset Worker.

Do not stream precompressed R2 binding bodies as if setting `Content-Encoding` alone guarantees decoded browser bytes. This project redirects to the public R2 object because that path was verified to decode correctly.

## Cache and rollout consequences

Changing the release path isolates HTTP caches, cached redirects, R2 objects, the browser Cache API, and OPFS materialized database versions. `NEXT_PUBLIC_SPA_ASSET_VERSION` remains an additional version signal, not a substitute for release paths.

Upload and verify the new release before building/promoting the app or crawl SPA that references it. Preserve previous releases for rollback and existing sessions. App deployment alone does not update browser database assets or the separate D1 API.

Sources: [upload script](https://github.com/mandel59/mojidata-web-app/blob/main/scripts/upload-spa-assets-to-r2.mjs), [asset preparation](https://github.com/mandel59/mojidata-web-app/blob/main/scripts/copy-spa-assets.mjs), [asset Worker](https://github.com/mandel59/mojidata-web-app/blob/main/cloudflare/spa-asset-worker.ts). Next: [Cloudflare Deployment](Cloudflare-Deployment).
