# Vavix Block

Vavix Block is a privacy-focused content blocker for Chrome. It blocks ads, trackers and cookie banners, removes ad-blocker detection walls, and collects no data — all filtering happens on your device.

This repository hosts the **website**, served via GitHub Pages: **<https://vavix.soonx.net>**

Extension source code: **<https://github.com/ahmetziyac/vavix-block>** (GPL-3.0)

## Repository layout

| File | Purpose |
| --- | --- |
| `index.html` | Landing page with an interactive demo |
| `style.css` | Shared stylesheet (light + dark themes) |
| `privacy.html` | Privacy policy |
| `img/` | Logo and icons |
| `CNAME` | Custom domain (`vavix.soonx.net`) for GitHub Pages |
| `robots.txt` | Allow all crawlers |

No build step — everything is plain HTML, CSS and a few lines of vanilla JS. To preview locally, open `index.html` in a browser.

## Accessibility

The site targets WCAG 2.1 AA:

- Skip link, semantic landmarks, sequential headings
- Keyboard-operable demo switch (`role="switch"`) with visible focus rings
- Live region (`aria-live`) announces blocked items
- `prefers-reduced-motion` respected
- Contrast verified in both light and dark themes
- Lighthouse Accessibility score: 100 (mobile)
