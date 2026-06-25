# How to push this landing page to GitHub

The repo is already committed. Because of how this assistant's sandbox mounts your
folder, the final `git push` has to run from **your own Terminal** (where your GitHub
login lives). Two ways to do it — pick one.

---

## Option A — simplest: run git in this folder (recommended)
All the files, the `README.md`, and the `.gitignore` are already here.

1. Create a new **empty** repo on GitHub (no README), e.g. `beyond-contact-napping-landing`.
   Copy its URL, e.g. `https://github.com/yourname/beyond-contact-napping-landing.git`.

2. Open Terminal and run:

```bash
cd "/Users/almeidajose/Documents/M/myMBAboard/B/Beyond Their Dreams/Landing Page"
rm -rf .git                          # clears a partial repo left by the sandbox
git init
git add -A
git commit -m "Initial commit: Beyond Contact Napping landing page"
git branch -M main
git remote add origin https://github.com/yourname/beyond-contact-napping-landing.git
git push -u origin main
```

That's it. The `.gitignore` keeps the 12 MB source course deck out of the repo.

---

## Option B — use the prepared bundle (keeps the commit I already made)
I exported the committed repo as `beyond-contact-napping-landing.bundle` (in your
outputs). Use it if you want the exact commit and history I created:

```bash
git clone beyond-contact-napping-landing.bundle beyond-contact-napping-landing
cd beyond-contact-napping-landing
git remote set-url origin https://github.com/yourname/beyond-contact-napping-landing.git
git push -u origin main
```

---

## What's in the repo
`index.html`, `assets/`, `Fonts/`, `Logos/`, `guide-assets/`, the build guides, and the
meeting minutes. Excluded: the large source course `.pptx`, OS junk, and a build artifact.

> Tip: if you'd rather host the page itself (not just store it), enable **GitHub Pages**
> on the repo (Settings → Pages → deploy from `main`) and `index.html` will be live on the web.
