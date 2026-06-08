# New Author Education — Web Prototype

A responsive, swipeable onboarding carousel built from the **New Author Education**
Figma file ([node 194-33](https://www.figma.com/design/NWWQGA8kNCZAhOspU6sjeg/New-Author-Education?node-id=194-33)).
Plain HTML/CSS/JS in a single file — no build step, no dependencies. Works in any
mobile or desktop browser (Android + iOS).

## Features

- **4-card "Quick Tips" carousel** with native horizontal swipe + scroll-snap.
- **Active-card scaling** — the centered card is full size (288×449); neighbours
  scale down to 266×417 and peek on the side. Scaling tracks the swipe continuously.
- **Live affordance dots** that follow the active card; tap a dot or use arrow keys.
- **Active-aware typography** — the active card's title is 16px, inactive cards 14px.
- **Full-width, responsive layout** — fills the device width edge-to-edge and scales
  the card to fit shorter viewports so the CTA is never cropped.
- Faithful to the Figma design tokens (colors, fonts, spacing) and mock status bar.

## Project structure

```
.
├── index.html              ← all the code (HTML + CSS + JS in one file)
├── assets/
│   ├── illustration-1.png  ← Tip 1 — "Don't wait for the perfect idea…"
│   ├── illustration-2.png  ← Tip 2 — "Readers on Pratilipi enjoy stories…"
│   ├── illustration-3.png  ← Tip 3 — "Publish 3 or more parts…"
│   └── illustration-4.png  ← Tip 4 — "We are here to help…"
├── .claude/launch.json     ← local dev-server config (optional)
└── README.md
```

## Running locally

From inside this folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### View on your phone (same Wi-Fi)

Find your computer's IP, then open `http://<your-ip>:8000` on the phone (use the IP,
NOT `localhost`). On macOS, get the IP with:

```bash
ipconfig getifaddr en0
```

## Editing

Open `index.html` in any editor. Use Find (Ctrl/Cmd+F) to jump to a section:

| To change…                 | Search for          |
|----------------------------|---------------------|
| Colors / fonts / radii     | `:root {`           |
| Card size & responsiveness | `--card-w`          |
| Card / button styles       | `.card {` / `.btn {`|
| Caption (title) styles     | `.card__caption`    |
| Swipe / scaling / dots     | `<script>`          |

To **swap an illustration**, replace the matching `assets/illustration-N.png`
(keep the same filename) or update the `src` in `index.html`.

After any edit: **save and refresh the browser.** No rebuild needed.

## Hosting it publicly (free, static)

Any static host works — there's nothing to build:

- **GitHub Pages** — Settings → Pages → deploy from the branch root.
  URL: `https://<user>.github.io/<repo>/`.
- **Netlify Drop** — drag this folder onto https://app.netlify.com/drop.
- **Cloudflare Pages / Vercel** — framework preset = "None / static".
