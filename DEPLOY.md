# Getting a live, shareable URL (GitHub → Vercel)

This produces a public URL like `https://hourly-yourname.vercel.app` you can share with anyone.
Total time: ~3–5 minutes. You need a GitHub account and a Vercel account (free; sign into
Vercel with your GitHub login).

---

## Fastest path: deploy straight to Vercel (no terminal)

1. Unzip `hourly-app.zip` somewhere on your computer.
2. Go to https://vercel.com and log in (choose "Continue with GitHub").
3. Click **Add New… → Project**.
4. Choose **Deploy a template / Import** — or drag-and-drop:
   - Easiest: install the Vercel CLI and run it from the folder (see below), OR
   - Use GitHub import (recommended, gives you auto-redeploys) — see next section.
5. Vercel detects **Vite** automatically. Leave defaults:
   - Build command: `npm run build`
   - Output directory: `dist`
6. Click **Deploy**. In ~30–60s you get your live URL.

---

## Recommended: GitHub + Vercel (auto-redeploys on every change)

### 1. Put the code on GitHub
Option A — GitHub website (no terminal):
1. Go to https://github.com/new, name it `hourly-app`, keep it Public, click **Create repository**.
2. On the repo page click **uploading an existing file**.
3. Unzip `hourly-app.zip` and drag in ALL files/folders EXCEPT `node_modules`
   (`index.html`, `package.json`, `vite.config.js`, `README.md`, `DEPLOY.md`, `.gitignore`, and the `src/` folder).
4. Click **Commit changes**.

Option B — terminal (if you use git):
```bash
cd hourly-app
git init
git add .
git commit -m "Hourly productivity dashboard"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hourly-app.git
git push -u origin main
```

### 2. Connect Vercel
1. Go to https://vercel.com → **Add New… → Project**.
2. **Import** your `hourly-app` GitHub repo.
3. Framework preset should auto-fill as **Vite** (Build: `npm run build`, Output: `dist`).
4. Click **Deploy**.
5. When it finishes, click **Visit** — that's your public, shareable URL.

From now on, any push to GitHub auto-deploys a new version.

---

## Even faster: Vercel CLI
```bash
cd hourly-app
npm install -g vercel
vercel            # first run: log in, accept defaults → gives a preview URL
vercel --prod     # promotes it to your production URL
```

---

### Notes
- Data in the app is per-browser-session (in-memory) — great for personal daily use.
  If you want logs to persist across visits or sync across devices, that's a follow-up
  (localStorage for a single device, or a small backend for multi-device).
- The build was verified locally and compiles cleanly (Vite 5, ~167 kB gzipped JS).
