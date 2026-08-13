# hankki

Landing page for **hankki** — AI gaming companions.

Static site. No build step. Deployed via GitHub Pages from the repo root.

## Local dev

Open `index.html` directly, or serve the folder:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Editing

All copy lives in `index.html`. Design tokens (colors, radii, fonts) live at the top of `css/styles.css` under `:root`. Change one variable, the site changes.

## Deploy

Push to `main`. GitHub Pages serves the repo root.
