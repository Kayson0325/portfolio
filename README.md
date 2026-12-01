# portfolio

My portfolio page: a single static page built from a Figma design and served by a Cloudflare Worker using Workers static assets.

Live: https://kayson-portfolio.workers-practice.workers.dev
Design: https://www.figma.com/design/toCdAm1dPL6eIcRQh7QDON/Piggyway-portfolio

## What is in it

- Header with a wordmark and three anchor links
- Hero with a headline, one paragraph and a primary button
- Skills, grouped into Languages, Frontend and Infrastructure
- Three project cards, each linking to a public repository
- Footer with contact links

The layout follows the Figma file: 1440 px desktop with three columns of cards, and 390 px mobile with a single column and stacked skill groups. Colours come from the same tokens as the design: hero background `#ECE5FC`, accent `#3D1D85`, surface `#FFFFFF`, border `#DBD4E7`, divider `#DCD5E7`.

## Run locally

```bash
bun install
bunx wrangler dev
```

`wrangler dev` serves `public/` at http://localhost:8787. Because the Worker has no script, the files are served straight from the asset layer, which is exactly what production does.

## Deploy

Manual:

```bash
bunx wrangler deploy
```

Automatic: `.github/workflows/deploy.yml` deploys on every push to `main` and on manual dispatch, using `cloudflare/wrangler-action@v4`. It needs two repository secrets:

| Secret | Where to get it |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | Dashboard, My Profile, API Tokens, from the Edit Cloudflare Workers template |
| `CLOUDFLARE_ACCOUNT_ID` | Dashboard, Workers and Pages, right sidebar |

Without `CLOUDFLARE_API_TOKEN` the workflow still succeeds but skips the deploy and prints a notice, so a green run never implies a deployment that did not happen. No token or account value is stored in the repository.

## Notes

- The page has no build step. `public/` is the deployable output, which keeps the pipeline to checkout, install and `wrangler deploy`.
- A fresh Worker answers on HTTP immediately but can fail TLS with `sslv3 alert handshake failure` for a few minutes until its certificate is issued.
