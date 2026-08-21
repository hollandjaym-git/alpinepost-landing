# alpinepost-landing

The apex marketing hub for **alpinepost.app** — the umbrella landing page that
introduces the Alpine Post ecosystem and links out to each app.

Static site (single `index.html` + inline SVG + two photos), deployed to
**Cloudflare Pages**. No build step. This is deliberately separate from any app
repo — it's an ecosystem asset.

## Structure

| Path | Purpose |
|------|---------|
| `index.html` | The full page (nav, hero, apps grid, philosophy, CTA, footer) |
| `assets/hero.webp` | Hero background — mountain trail + "JOURNEY" signpost |
| `assets/valley.webp` | Quote-card background — sunset valley (no signpost) |
| `assets/icons/*.jpg` | The five app icons (options, fitness, gktw, peptides, future) — shown as background-image zoomed to 118% to crop the white margin baked into the source jpgs |
| `assets/main.js` | Footer year + mobile nav toggle (kept external for a strict CSP) |
| `_headers` | Security headers / CSP for Cloudflare Pages |
| `wrangler.jsonc` | Cloudflare Pages project config (`alpinepost-landing`) |

## App links

| Card | Target |
|------|--------|
| Options Trading | https://options.alpinepost.app |
| Fitness | https://fitness.alpinepost.app |
| GKTW | https://options.alpinepost.app/gktw (until GKTW is extracted to its own subdomain) |
| Peptides | https://peptides.alpinepost.app |
| Future Projects | in-page anchor (coming soon) |

## Local preview

Any static server, e.g.:

```bash
npx wrangler pages dev .
```

## Deploy

```bash
npx wrangler pages deploy .
```

Then bind the custom domain **apex `alpinepost.app`** to this Pages project, and
point the apex DNS record at Pages. The `*.alpinepost.app` subdomains stay routed
to the droplet (shared front-caddy) — unchanged.

> After apex is live on Pages, remove the old apex→options redirect from the
> shared front-caddy `alpinepost.app` block, and retire the legacy
> `sfoptionsdesk-landing` Pages project.
