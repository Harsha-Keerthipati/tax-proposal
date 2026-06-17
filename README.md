# Tax Practice Proposal Website

A one-page website I (Harsha) built to share a proposal with Babai about modernizing his California tax consulting practice. It's a **pitch**, not the product — it explains the tools I'd build, how they bring in new clients, what it costs to run (~$15–23/month), and ends with a low-pressure "let's talk" call to action.

It's a single static `index.html` file. No backend, no build step, no dependencies that cost money.

---

## It's already a git repo and pushed to GitHub

This folder is a git repository and has been pushed to your GitHub account. To make it **live on the web**, you just need to turn on GitHub Pages once.

### Turn on GitHub Pages (one time, ~2 minutes)
1. Go to the repository on github.com → **Settings**
2. In the left sidebar, click **Pages**
3. Under **Source**, choose **Deploy from a branch**
4. Branch: **main**, Folder: **/ (root)** → click **Save**
5. Wait ~1–2 minutes, then refresh the page

Your live URL will appear at the top of that Pages screen. It looks like:

```
https://<your-github-username>.github.io/tax-proposal/
```

Send that link to Babai. That's it — he opens it in any browser, on phone or computer.

> If Pages was already enabled for you, the link is live now — just confirm it on the Settings → Pages screen.

---

## To update the site later

Edit `index.html`, then from this folder run:

```bash
git add index.html
git commit -m "Update proposal"
git push
```

Changes go live in about a minute. (Or edit `index.html` directly on github.com with the pencil icon and commit.)

---

## To take the site down

Settings → Pages → set Source to **None** → Save. The repo stays; the public page goes away.

---

## What's in here

| File | What it is |
|---|---|
| `index.html` | The entire website — all HTML, CSS, and JavaScript in one file |
| `README.md` | This file |

**Tech:** Tailwind CSS (via CDN), Inter font (Google Fonts), vanilla JavaScript for the nav, counters, scroll animations, FAQ accordion, and modals. Nothing to install.
