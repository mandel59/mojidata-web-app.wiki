# Mojidata Web App Wiki

Operational and development documentation for [mojidata-web-app](https://github.com/mandel59/mojidata-web-app).

| Page | Use it for |
| --- | --- |
| [Architecture](Architecture) | Runtime boundaries, Cloudflare resources, bindings, and source ownership |
| [Development](Development) | Installation, dependency compatibility, and local checks |
| [Cloudflare Deployment](Cloudflare-Deployment) | Staging, production promotion, and rollback |
| [SPA Assets](SPA-Assets) | Immutable data releases, manifests, licenses, and browser caching |
| [Glyph Rendering](Glyph-Rendering) | Jigmo/IPAMJM shards and the Unicode 18.0 glyph substitution |
| [Crawl SPA](Crawl-SPA) | Static crawler frontend and crawler redirects |
| [Operations](Operations) | Smoke checks, cache handling, troubleshooting, and analytics |

## Documentation scope

This reorganization was reviewed against app revision `49b8e857` on 2026-09-17.
The dependency update and removal of Vercel Analytics/Speed Insights are source changes; their production rollout was not verified during this documentation update.

The checked-in [Cloudflare guide](https://github.com/mandel59/mojidata-web-app/blob/main/docs/cloudflare.md), scripts, and Wrangler configurations should change alongside the code. Use this wiki to navigate the workflows; use the configuration in the exact revision being deployed for resource IDs and environment values. Source links identify the relevant files; `main` can lag the reviewed revision, and links to staging configuration and the release build helper are pinned to an existing commit. Active D1 databases and deployed Worker versions require a separate deployment-time check.

The existing [Cloudflare Deployment](Cloudflare-Deployment) URL is retained. Its former architecture, asset, glyph, crawler, and troubleshooting sections now have dedicated pages listed above.
