# minrl

Serverless URL shortener running on Cloudflare Workers and KV. Mint custom slugs or random short links with instant QR codes, live directory listing, and one-click delete.

**Live demo:** [labs.anaskhan.me/minrl](https://labs.anaskhan.me/minrl)

![minrl banner](banner.png)

## Features

- Custom slugs or auto-generated short paths stored in Cloudflare KV
- Sub-millisecond global `302` redirects at the Cloudflare edge
- Instant in-browser QR code generation for every shortened link
- Live directory of active links with search and copy
- Secret-protected link creation and deletion

## Architecture

- **Frontend:** [Pico CSS](https://picocss.com) v2.1.1 (~10 KB gzipped, semantic HTML with zero build step or CSS bloat)
- **Edge runtime:** Cloudflare Workers / Pages Functions (`worker.js`)
- **Storage:** Cloudflare Workers KV namespace (`kv`)
- **API routes:**
  - `POST /api/redirects` — create a short link (`path`, `url`, `secretCode`)
  - `DELETE /api/redirects` — remove a short link (`path`, `secretCode`)
  - `GET /<slug>` — `302` redirect to the destination URL

## Self-hosting

1. Create a Cloudflare Workers KV namespace and bind it as `kv`.
2. Set `SECRET_CODE` as a Worker secret.
3. Deploy `worker.js` with Wrangler:
   ```bash
   wrangler deploy
   ```

## Links

- Live app: https://labs.anaskhan.me/minrl
- More experiments: https://labs.anaskhan.me
- Portfolio: https://anaskhan.me
