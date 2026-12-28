# bcox.dev

Personal website for Brandon Cox, built with [Blood](https://github.com/anomalyco/blood) (`v0.0.23`) and vendored [`anomalyco/blood-web`](https://github.com/anomalyco/blood-web) (`3f1b2592314d`), deployed to **Cloudflare Workers Static Assets**.

## Architecture
- **Zero custom JavaScript:** `/` is a `blood-web` Tier 1 page (light/dark toggle and copy-email handled natively by `blood-dom.min.js`; 0 B WASM), and `/404.html` is Tier 0 (0 B JS, 0 B WASM).
- **Zero external runtime requests:** Latin WOFF2 fonts (`Inter`, `Newsreader Italic`, `IBM Plex Mono`) are self-hosted in `site/public/fonts/`.
- **Generated static output (`dist/`):** `index.html`, `404.html`, BLAKE3-hashed `/assets/*`, `sitemap.xml`, `robots.txt`, `llms.txt`, `site.webmanifest`, and Cloudflare `_headers`.

## Local Build & Preview

Requires Blood `v0.0.23`, Clang 16+, and Bun (for local preview / Wrangler).

```sh
blood check --all-errors
blood test
blood build site.main -o target/site-build
./target/site-build

# Local preview
bun js/serve.mjs dist 4173
```

## Deploy to Cloudflare

```sh
./target/site-build
bunx wrangler deploy
```
