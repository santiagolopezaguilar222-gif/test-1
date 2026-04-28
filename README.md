# Flashr — Smart Flashcard PWA

A fully offline-capable, installable flashcard app with spaced repetition, CSV import, and mixed content support.

## Features
- 🃏 **Flip mode** — classic flashcard review with Hard / OK / Easy rating
- ✏️ **Quiz mode** — type-in answers + multiple choice (auto-selects based on deck size)
- 🧠 **Spaced repetition (SM-2)** — harder cards surface more often
- 📊 **Stats & activity heatmap** — streak tracking, accuracy, per-deck mastery
- 📄 **CSV import** — bulk-import thousands of cards instantly
- 🔤 **Mixed content** — Markdown, code blocks, LaTeX math, images
- 📱 **PWA** — installs on iOS and Android home screen, works offline

## CSV Format

```
front,back,tag
What is mitosis?,Cell division producing two identical daughter cells,biology
¿Cómo te llamas?,What is your name?,spanish
```

- First row is auto-detected as a header and skipped if it starts with "front" or "question"
- The `tag` column is optional
- Quoted fields with commas are supported: `"Caesar, Julius",Roman general`

## Deployment to GitHub Pages (free hosting)

1. Create a free account at [github.com](https://github.com)
2. Click **New repository** — name it `flashr` (or anything you like)
3. Set it to **Public**, click **Create repository**
4. Click **uploading an existing file** link
5. Drag and drop all 3 files: `index.html`, `manifest.json`, `sw.js`
6. Click **Commit changes**
7. Go to **Settings → Pages → Source** → select `main` branch → Save
8. Your app is live at `https://yourusername.github.io/flashr/` in ~1 minute

## Install on your phone

**iPhone/iPad (Safari only):**
1. Open the URL in Safari
2. Tap the Share button (box with arrow)
3. Scroll down → **Add to Home Screen**
4. Tap Add

**Android (Chrome):**
1. Open the URL in Chrome
2. Tap the 3-dot menu → **Add to Home screen**
3. Tap Add

## Icons (optional)

For a proper app icon, add two PNG files to your repository:
- `icon-192.png` — 192×192 pixels
- `icon-512.png` — 512×512 pixels

Without them, the browser will use a default icon. You can generate them free at [realfavicongenerator.net](https://realfavicongenerator.net).

## Data storage

All data is stored in your browser's `localStorage` — it never leaves your device. Data persists across sessions and survives browser restarts. It will be cleared if you clear your browser's site data.

For backup, use the CSV export (coming soon) or manually copy your data from DevTools → Application → Local Storage.
