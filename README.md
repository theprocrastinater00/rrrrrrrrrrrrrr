# The Procrastinater — Portfolio

A retro Desi cinema-poster themed portfolio. Plain HTML/CSS/JS, no build step — deploys straight to GitHub Pages.

## 1. Push it to GitHub

```bash
cd portfolio
git init
git add .
git commit -m "init: retro desi portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Then: repo **Settings → Pages → Source → Deploy from branch → main / (root)**.
Your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO/`.

## 2. Add your real projects

Open `index.html`, find the `<!-- EDIT ME: Project N -->` comments inside
the `#projects` section. For each ticket card, update:
- the `href` — link to the GitHub repo (or live demo)
- the `<h3>` title
- the description `<p>`

Add or remove `.ticket` blocks freely — the CSS grid handles any number of them.

## 3. Make the Instagram feed actually auto-update

This is the one piece that needs a real account connection — no widget can
pull your posts without you authorizing it once.

**Recommended: [Behold.so](https://behold.so)** (free tier covers a personal feed)

1. Sign up at behold.so and connect `@theprocrastinater0`.
2. Create a feed, copy the embed snippet (looks like `<div behold-id="...">`).
3. In `index.html`, find the `#behold-feed` div and:
   - replace the placeholder `<!-- <div behold-id="YOUR_BEHOLD_ID_HERE"></div> -->`
     with your real snippet (uncommented)
   - delete or keep the `.insta-mock` placeholder grid below it (it's only
     shown so the section never looks broken — remove it once the real
     widget is in)
4. Uncomment the script tag right after: `<script async src="https://w.behold.so/widget.js"></script>`

Once connected, Behold refreshes automatically whenever you post — nothing
to redeploy.

**Alternative: SnapWidget** (snapwidget.com) works the same way if you'd
rather use that.

**Harder path, full control:** Instagram's own Graph API lets you fetch
posts directly, but requires a Business/Creator account, a Meta Developer
App, and a long-lived access token you refresh periodically (e.g. via a
scheduled GitHub Action). Only worth it if you want to fully own the pipeline
instead of using a widget — ask if you want that version scaffolded instead.

## 4. Customize

- Colors/fonts: all in `style.css` under the `:root` variables at the top.
- Bio text: `#about` section in `index.html`.
- Footer links (GitHub/email): bottom of `index.html`.

## File structure

```
portfolio/
├── index.html   — all page content, sections marked with EDIT ME comments
├── style.css    — retro Desi poster theme (colors, type, layout)
├── script.js    — tiny footer-year script
└── README.md    — this file
```
