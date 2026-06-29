# Listful — public site (privacy + support)

Static pages for the App Store's required **Privacy Policy URL** and
**Support URL**. These contain no app source — safe to host in a public repo
while the app repo stays private.

Files: `index.html`, `privacy.html`, `support.html`.

## Publish via GitHub Pages (free, public repo)

1. Create a **new public** repo on GitHub, e.g. `listful-site`
   (empty — no README needed).
2. Copy the three `.html` files from this folder into it and push:
   ```bash
   cd store/site
   git init
   git add index.html privacy.html support.html
   git commit -m "Listful site: privacy + support"
   git branch -M main
   git remote add origin git@github.com:Aion21/listful-site.git
   git push -u origin main
   ```
3. On GitHub: repo **Settings → Pages** → Source = `Deploy from a branch`,
   Branch = `main`, folder = `/ (root)` → Save.
4. After a minute the site is live at:
   - `https://aion21.github.io/listful-site/privacy.html`  ← Privacy Policy URL
   - `https://aion21.github.io/listful-site/support.html`   ← Support URL
   - `https://aion21.github.io/listful-site/`               ← landing

## Where to enter the URLs in App Store Connect
- **App Information → Privacy Policy URL** → the `privacy.html` link
- **App Information → Support URL** (and Version → Support URL) → `support.html`

## Updating later
Edit the HTML, commit, push — Pages redeploys automatically. Keep the privacy
text in sync with `docs/privacy_policy.md` in the app repo.
