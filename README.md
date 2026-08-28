# Random Hub — GitHub Pages Deployment

Velaris Update 1.6 · Production-ready static build.

## What's in here

```
/
├── index.html    ← The entire app. Self-contained, zero build step.
├── 404.html      ← SPA redirect shim for GitHub Pages routing
├── .nojekyll     ← Tells GitHub Pages to skip Jekyll processing
└── README.md
```

## Deploy to GitHub Pages in 4 steps

### 1. Create a new GitHub repository
- Go to github.com → New repository
- Name it anything (e.g. `random-hub` or `landing`)
- Set it to **Public** (required for free GitHub Pages)
- Do **not** initialize with a README (you'll push your own)

### 2. Push these files

```bash
# In this folder:
git init
git add .
git commit -m "Initial deploy — Random Hub v1.6"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 3. Enable GitHub Pages
- Go to your repo → **Settings** → **Pages**
- Under "Source", select **Deploy from a branch**
- Branch: `main` / Folder: `/ (root)`
- Hit **Save**

### 4. Visit your site
GitHub will give you a URL like:
```
https://YOUR_USERNAME.github.io/YOUR_REPO/
```
Or if you're using a custom domain (e.g. `landing.pages.dev`), add it in the **Custom domain** field in the Pages settings.

---

## Custom domain setup (landing.pages.dev or any domain)

1. In **Settings → Pages → Custom domain**, enter your domain
2. At your DNS provider, add a CNAME record:
   ```
   CNAME  www   YOUR_USERNAME.github.io
   ```
   Or for an apex domain, four A records pointing to GitHub's IPs:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
3. Check "Enforce HTTPS" once DNS propagates (~10 min)

---

## No build step required

This is a **pure HTML/JS** app — React and Tailwind load from CDN. Nothing to install, nothing to compile. Copy the files in, push, done.

---

## To update proxy/game links

Edit `index.html` — find the `ALL_ITEMS` array near the top of the `<script>` block and add, remove, or edit entries. Commit and push.
