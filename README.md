# Dear Diary — PWA

A personal diary app with AI reflections. Installable on your phone like a real app.

---

## Deploy to GitHub Pages (5 minutes)

### Step 1 — Push to your repo
Push all files from this folder into your `ClaudProject` repository on GitHub.

Make sure the repo root contains:
```
index.html
manifest.json
sw.js
sw.js
icon-192.png
icon-512.png
README.md
```

### Step 2 — Enable GitHub Pages
1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Branch: `main` | Folder: `/ (root)`
5. Click **Save**

Wait ~1 minute. Your diary will be live at:
```
https://minhazrluis.github.io/ClaudProject/
```

### Step 3 — Install on your phone
1. Open the link above in **Chrome** on your Android phone
2. Tap the **three-dot menu (⋮)** at the top right
3. Tap **"Add to Home screen"**
4. Tap **Add**

Done. The diary icon will appear on your home screen like any other app. ✦

---

## Features
- Write diary entries with mood tags
- AI reflection after every entry (Claude)
- Entries saved locally on your phone (localStorage)
- Works offline after first load
- Fullscreen app experience, no browser UI
