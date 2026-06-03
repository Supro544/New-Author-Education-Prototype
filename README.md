# Start Writing on Pratilipi — Web Prototype

A responsive, swipeable onboarding carousel (the "Default State" screen from the
**New Author Education** Figma file). Plain HTML/CSS/JS — no build step, no dependencies.

## Project structure

```
author-education-prototype/
├── index.html          ← all the code (HTML + CSS + JS in one file)
├── assets/
│   └── img/
│       ├── image1.jpg   ← "flying on a book" illustration
│       ├── image2.jpg   ← reader illustration
│       ├── image3.jpg   ← milestone-flag illustration
│       └── image4.jpg   ← community illustration
└── README.md
```

## Editing

Open `index.html` in any editor. Use Find (Ctrl/Cmd+F) to jump to a section:

| To change…              | Search for                  |
|-------------------------|-----------------------------|
| Colors / fonts / radii  | `:root {`                   |
| Card or button styles   | `.card {` / `.cta {`        |
| Slide text              | the headline, e.g. `Don’t wait for the` |
| Header title / subtitle | `Start Writing on Pratilipi`|
| Button label            | `>Start Writing<`           |
| Swipe / dots behavior   | `<script>`                  |

To **swap an illustration**: replace the matching file in `assets/img/`
(keep the same filename), or change the `src="assets/img/imageN.jpg"` in `index.html`.
Recommended image size: ~640px wide, JPEG, < 100KB each.

After any edit: **save the file and refresh the browser.** No rebuild needed.

## Running locally

From inside this folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### View on your phone (same Wi-Fi)
Find your computer's IP, then on the phone open `http://<your-ip>:8000`
(use the IP, NOT `localhost`). On macOS get the IP with:

```bash
ipconfig getifaddr en0
```

## Hosting it publicly (free, no build step)

Any static host works. Easiest options:

- **Netlify Drop** — go to https://app.netlify.com/drop and drag this whole folder
  in. Instant public URL. (Update by dragging again.)
- **Cloudflare Pages / Vercel** — connect a Git repo or upload the folder; framework
  preset = "None / static".
- **GitHub Pages** — push this folder to a repo, then Settings → Pages → deploy from
  the branch root. URL: `https://<user>.github.io/<repo>/`.
- **Quick temporary public link** (for testing on cellular) — install
  [ngrok](https://ngrok.com) or `cloudflared`, run the local server above, then
  `ngrok http 8000`.

Because everything is static, there's nothing to configure — the host just serves
`index.html` and the images.
```
