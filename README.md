# Rice Hopper Monitor

A minimalist starter UI for a field-scouting app: a scan toggle plus a pest
detection history list. Plain HTML/CSS/JS, no build step, no dependencies.

## Preview

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Structure

```
.
├── index.html          # markup
├── assets/
│   ├── style.css        # design tokens + layout
│   └── app.js            # scan toggle + pest history rendering
└── README.md
```

## Features

- **Scan toggle** — tap the button to switch between "Not scanning" and
  "Scanning" states.
- **Pest history** — a list of scouting records with color-coded status
  badges (High, Medium, Scouting, Treated). Data lives in `assets/app.js`
  as a plain array — swap it for a fetch call to your API whenever you're
  ready to wire up real data.

## Deploying to GitHub Pages

1. Push this repo to GitHub.
2. In the repo settings, go to **Pages**.
3. Set the source branch to `main` and the folder to `/ (root)`.
4. Your site will be live at `https://<username>.github.io/<repo-name>/`.

## Customizing

All colors and spacing live as CSS custom properties at the top of
`assets/style.css` — change `--bg-danger`, `--text-success`, etc. to match
your palette.
