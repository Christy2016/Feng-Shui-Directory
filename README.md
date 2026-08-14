# The Celestial Registry — Feng Shui Directory

A static, single-page directory of researched Feng Shui practitioners in
Singapore, Thailand & Taiwan. No build step, no dependencies — it's one
`index.html` file plus a `vercel.json` for headers/routing.

⚠️ **Before going live:** this is a research prototype. Review the
in-page disclaimer and Credits section, and confirm every contact
detail directly with each practitioner before publishing.

---

## Deploy in 2 minutes (no git required)

1. Go to **[vercel.com](https://vercel.com)** and sign up / log in (you can use your GitHub account to sign in — this does not require you to have pushed any code yet).
2. On your Vercel dashboard, click **Add New → Project**.
3. Choose **"Deploy without Git" / drag-and-drop** (Vercel shows a drop zone) and drag this whole unzipped folder in — or upload the zip.
4. Vercel auto-detects it as a static site. Click **Deploy**. You'll get a live `*.vercel.app` URL in under a minute.

This is the fastest path if you just want it live today.

---

## Deploy via GitHub (recommended for future edits)

### Step 1 — Push this folder to a new GitHub repo

**Option A: GitHub website (no terminal needed)**
1. Unzip this project on your computer.
2. Go to [github.com/new](https://github.com/new), name the repo (e.g. `feng-shui-directory`), keep it **Public** or **Private** — either works with Vercel — and click **Create repository**.
3. On the next page, click **"uploading an existing file"**, drag in `index.html`, `vercel.json`, `.gitignore`, and this `README.md`, then **Commit changes**.

**Option B: Command line (if you have git installed)**
```bash
cd fengshui-directory-app
git init
git add .
git commit -m "Initial commit — Feng Shui directory"
git branch -M main
git remote add origin https://github.com/<your-username>/feng-shui-directory.git
git push -u origin main
```

### Step 2 — Import into Vercel
1. In Vercel, click **Add New → Project**.
2. Choose **Import Git Repository**, connect your GitHub account if you haven't, and select the `feng-shui-directory` repo.
3. Framework Preset: leave as **Other** (no build command needed — it's static HTML).
4. Click **Deploy**.

Vercel will auto-redeploy every time you push a new commit to `main`.

### Step 3 — (Optional) Add a custom domain
In the Vercel project → **Settings → Domains**, add your own domain and follow the DNS instructions shown.

---

## Project structure
```
.
├── index.html      # the entire site (HTML/CSS/JS, no external build needed)
├── vercel.json     # static hosting config (security headers, clean URLs)
├── .gitignore
└── README.md
```

## Editing content later
All practitioner data lives in the `MASTERS` array near the bottom of
`index.html` (inside the `<script>` tag). Each entry has `name`,
`country`, `practice`, `specialty`, `bio`, `price` / `priceVerified`,
contact fields, and `sourceLabel` / `sourceUrl`. Edit the array, commit,
and push — Vercel redeploys automatically.
