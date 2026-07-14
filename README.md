# Sabuj Golder — Portfolio

Live personal portfolio site. Single-file (`index.html`), no build step, hosts free on GitHub Pages.

---

## Option A — Project site (recommended, simplest)

URL will be: `https://sabujgolder2323-cmd.github.io/portfolio/`

Run these from inside this `portfolio/` folder:

```bash
git init
git add .
git commit -m "Add portfolio site"
git branch -M main
git remote add origin https://github.com/sabujgolder2323-cmd/portfolio.git
git push -u origin main
```

Then on GitHub:
1. Create the empty repo first at https://github.com/new — name it `portfolio`, set to **Public**, do NOT initialize with a README (you're pushing one).
2. After pushing, go to the repo → **Settings → Pages**.
3. Source: **Deploy from a branch** → branch **main** → folder **/ (root)** → Save.
4. Wait ~1 min → visit `https://sabujgolder2323-cmd.github.io/portfolio/`.

---

## Option B — User site (cleaner root URL)

URL will be: `https://sabujgolder2323-cmd.github.io`

The repo name must EXACTLY match your username:

```bash
git init
git add .
git commit -m "Add portfolio site"
git branch -M main
git remote add origin https://github.com/sabujgolder2323-cmd/sabujgolder2323-cmd.github.io.git
git push -u origin main
```

1. Create the empty repo first: name it exactly `sabujgolder2323-cmd.github.io`, **Public**, no README.
2. **Settings → Pages** → branch **main** → **/ (root)** → Save.
3. Visit `https://sabujgolder2323-cmd.github.io`.

---

## Authentication note (Claude Code / CLI)

HTTPS pushes need a Personal Access Token (not your password):
- Create one at https://github.com/settings/tokens → **Fine-grained token** → grant `Contents: Read and write` on the repo.
- When git prompts for a password, paste the token.

Or use the GitHub CLI, which handles auth and repo creation in one step:

```bash
gh auth login
gh repo create portfolio --public --source=. --remote=origin --push
```

---

## Custom domain (optional)
Add a `CNAME` file containing your domain (e.g. `sabujgolder.com`), then point the domain's
DNS to GitHub Pages per GitHub's docs.

## Editing
Everything lives in `index.html` — content, styles, script. Update stats, experience, or
certifications directly in the HTML.
