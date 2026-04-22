# Newspaper PDF Maker

A free, mobile-friendly Progressive Web App that converts newspaper images into organized PDFs — with priority-based sorting, exactly like the original Python script.

## Features
- Works entirely in the browser — **no server, no uploads, no cost**
- Handles 100–200 images at once
- Same sorting logic as the Python script:
  - Group 1: images with `;` in filename (sorted by priority)
  - Group 2: images without `;` in filename (sorted by priority)
- Black header bar + yellow filename text on each PDF page
- A4 or Letter page size
- Saves priority settings between sessions
- Works on Android mobile (add to home screen for app-like experience)

## How to Deploy (Free, 5 minutes)

### GitHub Pages

1. Create a free account at [github.com](https://github.com)
2. Click **New repository** → name it `news-pdf` (or anything you like)
3. Set it to **Public**
4. Upload `index.html` (rename `newspaper-pdf-maker.html` to `index.html`)
5. Go to **Settings → Pages → Source** → select `main` branch → Save
6. Your app will be live at: `https://YOUR-USERNAME.github.io/news-pdf`

That's it! Share this URL with anyone. It works forever for free.

### Add to Home Screen (Android)
1. Open the URL in Chrome
2. Tap the 3-dot menu → **Add to Home Screen**
3. It will look and feel like a native app

## How to Use

1. **Set priority order** — drag to reorder newspaper names, or type new ones
2. **Select images** — tap the upload area, select all your newspaper photos
3. **Check sort order** — expand the preview to verify the page sequence
4. **Generate PDF** — tap the button, wait, and it downloads automatically

## Filename Convention

To put images in Group 1 (processed first), include a `;` in the filename.
- `Dainik Bhaskar; page1.jpg` → Group 1
- `Rajasthan Patrika page1.jpg` → Group 2

Priority matching is substring-based — if the filename contains the priority keyword, it matches.

## Local Development

Just open `index.html` in any browser. No build step needed.
