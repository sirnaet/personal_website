# Sanaet Memusi portfolio

A static portfolio site. No build step: `public/` is deployed as it is.

```
portfolio-site/
  firebase.json        Firebase Hosting config (serves ./public)
  public/
    index.html         All content and structure
    styles.css         Design tokens (top of file) and layout
```

## Before you deploy

Search `public/index.html` for `[` and replace the placeholders:

- `[YOUR EMAIL ADDRESS]` (a `mailto:` link works well: `<a href="mailto:you@example.com">you@example.com</a>`)
- `[YOUR LINKEDIN URL]`

Optional but worth doing:

- Add a 1200x630 `public/og-image.png`. Link previews on WhatsApp, LinkedIn and X use it.
- Check the Fedha Smart description against what the app actually does.
- Add screenshots to each project (an `<img>` inside each `.card`, with `alt` text).

## Preview locally

```bash
cd public
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy to Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase use sanaetmemusi-f7434    # your existing project
firebase deploy --only hosting
```

If your existing site is a Vite or React project, deploy this from a separate folder, or replace the contents of its hosting `public` directory. Keep a copy of the old site first.

## Changing the look

Colours and fonts are CSS variables at the top of `public/styles.css`. Change `--accent` and `--navy` to retheme the whole page.
