# Glyph Rendering

> Source review: 2026-09-17, app revision `49b8e857`. This documents the reviewed code and configuration, not confirmation that this revision is deployed.

## Production and local rendering

The production SVG routes use precomputed path shards through the `GLYPH_FONT_ASSETS` binding to private R2 bucket `mojidata-glyph-font-assets`. Ordinary local development uses bundled fonts instead of empty local R2 bindings. The shard path avoids parsing large TTF files for each production glyph request.

```text
glyph-paths/v1/jigmo/<prefix>.json.gz
glyph-paths/v1/ipamjm/<prefix>.json.gz
```

The prefix is the first three characters of the normalized glyph name. For example, `u6f22` is in `jigmo/u6f.json.gz` and `u3402` is in `ipamjm/u34.json.gz` under `glyph-paths/v1/`.

## Unicode 18.0 temporary substitution

Jigmo does not yet contain U+2B81E in the bundled index. The app temporarily resolves `u2b81e` to `u6b25` before either the R2 shard lookup or the local font lookup. It substitutes the rendered glyph, not the queried character's database identity.

For this alias, R2 reads `glyph-paths/v1/jigmo/u6b.json.gz`; no new `u2b81e` shard entry is required. Deploying the app change is sufficient if the existing U+6B25 shard is present. When the bundled Jigmo font and index gain U+2B81E, remove the temporary alias, regenerate affected assets, and revise the equality test to check the native glyph instead.

## Regenerate and upload

Regenerate shards when bundled fonts, indexes, render parameters, or generated path format change:

```sh
npm run cf:generate-glyph-path-shards
npm run cf:upload-glyph-path-shards -- --bucket 'mojidata-glyph-font-assets'
```

The output directory is `.glyph-path-shards`. Review generator output for counts and compressed sizes rather than relying on the old wiki's fixed totals. The uploader defaults to sequential requests because concurrent Wrangler OAuth refreshes can fail.

OpenType.js is now 2.0.0 in the reviewed dependency update. Rendering-library updates should trigger validation of generated paths and local SVG output; they do not automatically rewrite existing R2 shards.

## Verify

The focused API test verifies Jigmo/IPAMJM SVG responses and equality of the U+2B81E substitute and U+6B25 output:

```sh
npm run test:e2e:target -- -- 'tests/e2e/mojidata.spec.ts' \
  --project=chromium --grep 'glyph SVG APIs'
```

After deploying the alias, compare the two API responses as described in [Operations](Operations#smoke-checks). A code-only SVG fix usually does not require deleting glyph shards. If successful SVG output changes, account for client/CDN caching of previous `200` responses.

Sources: [Jigmo renderer](https://github.com/mandel59/mojidata-web-app/blob/main/src/glyphwiki/renderJigumoFont.ts), [font renderer](https://github.com/mandel59/mojidata-web-app/blob/main/src/glyphwiki/renderFontGlyph.ts), [shard generator](https://github.com/mandel59/mojidata-web-app/blob/main/scripts/generate-glyph-path-shards.mjs).
