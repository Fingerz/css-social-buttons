# kais.ar — Kaisar's World

A simple, static one-page personal site for Kaisar. Hosted on Cloudflare Pages.

## Structure

```
index.html      — the site (single page)
styles.css      — styling and animations
_headers        — Cloudflare Pages security headers
_redirects      — www redirect rule
photos/         — drop images here for the gallery (create this folder)
```

## Deploying to Cloudflare Pages

1. **Connect repo** — In the Cloudflare dashboard, go to **Workers & Pages > Create > Pages > Connect to Git** and select this repository.
2. **Build settings** — No build command needed. Set the **Build output directory** to `/` (the repo root).
3. **Deploy** — Cloudflare will deploy automatically on each push to the main branch.

### Custom domain (kais.ar)

1. In Cloudflare Pages project settings, go to **Custom domains > Set up a custom domain**.
2. Enter `kais.ar` and follow the prompts.
3. Transfer DNS management to Cloudflare (from 101domains) or add the required CNAME/A records at your current registrar pointing to your Cloudflare Pages project (`<project>.pages.dev`).

## Updating Content

### Adding photos

1. Create a `photos/` folder in the repo root.
2. Add your images (JPG/PNG/WebP).
3. In `index.html`, replace the placeholder `<div>` blocks in the gallery section with `<img>` tags:
   ```html
   <div class="gallery-item">
     <img src="photos/wally.jpg" alt="Wally the tortoise" loading="lazy">
   </div>
   ```

### Changing the Apple Music playlist

In `index.html`, find the `<iframe>` in the music section and replace the `src` URL with your playlist's embed URL:
```
https://embed.music.apple.com/us/playlist/YOUR-PLAYLIST/pl.YOUR-PLAYLIST-ID
```

### Updating interests

Edit the interest cards in the `interests-section` of `index.html`. Each card is a simple `<div>` with an icon, title, and description.

## Security

- **Pure static site** — no server, no database, no forms, no user input = zero attack surface.
- **Security headers** — CSP, X-Frame-Options, and other hardening headers are set via `_headers`.
- **Cloudflare** — provides DDoS protection, HTTPS, and edge caching out of the box.
