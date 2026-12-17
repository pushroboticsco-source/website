# Push Robotics website

Static one-page site for **Push Robotics**, published on GitHub Pages at <https://pushroboticsco-source.github.io/website/>.

No build step and no JavaScript frameworks: plain HTML and CSS.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The page: hero, What we're building, Why robotics, Contact, footer |
| `styles.css` | Styles (orange `#FF6A13`, black `#0A0A0A`, white) |
| `assets/logo-badge.png` | Logo badge, 512×512 PNG with transparent corners (hero) |
| `assets/logo-badge-256.png` | Smaller badge for the header, footer and favicon |
| `assets/favicon.ico` | Favicon (16/32/48 px) |
| `assets/apple-touch-icon.png` | 180×180 home-screen icon |
| `assets/og-image.png` | 1200×630 social preview image used by the Open Graph / Twitter tags |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (skip Jekyll processing) |

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish on GitHub Pages

1. Push these files to the root of the `pushroboticsco-source/website` repository (`main` branch).
2. In the repo, go to **Settings → Pages** and set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The site goes live at <https://pushroboticsco-source.github.io/website/> within a few minutes.

## Editing

- Contact email: `mailto:pushroboticsco@gmail.com` in `index.html` (hero "Get in touch" and the Contact section).
- No phone number is listed yet; add one to the Contact section when available.
- Fonts: Space Grotesk (headings) and Inter (body) from Google Fonts, with system sans-serif fallbacks.
