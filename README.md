# Random GPS Generator — Tablet App

This is a small installable web app (PWA) that generates 3 random GPS
coordinates. It's set up so it can be installed on iOS and Android tablets
and run full-screen like a native app, with basic offline support.

## Files
- `index.html` — the app itself
- `manifest.json` — tells the browser this is an installable app (name, icon, colors)
- `service-worker.js` — caches the app so it still opens without an internet connection
- `icons/` — app icons used on the home screen

## 1. Host it on the web
Any static HTTPS host works. The simplest option is GitHub Pages:

1. Create a new GitHub repo (e.g. `gps-generator`).
2. Upload all files in this folder, **keeping the folder structure** (the `icons` folder must stay alongside `index.html`).
3. In the repo, go to **Settings → Pages**, set the source to the `main` branch, root folder.
4. GitHub will give you a URL like `https://yourusername.github.io/gps-generator/`.

> Note: PWAs require HTTPS (except on `localhost`) for the service worker and
> install prompt to work — GitHub Pages serves HTTPS automatically.

## 2. Install on an iPad (iOS)
1. Open the GitHub Pages URL in **Safari** (must be Safari, not Chrome).
2. Tap the **Share** icon (square with an arrow).
3. Tap **Add to Home Screen**.
4. It will appear as an icon on the home screen and open full-screen, no browser bar.

## 3. Install on an Android tablet
1. Open the URL in **Chrome**.
2. Tap the **menu (⋮)** in the top right.
3. Tap **Add to Home screen** / **Install app** (Chrome may also show an automatic install banner).
4. It installs like a normal app icon and opens full-screen.

## Notes
- No changes were made to your original app logic — the coordinate generation is untouched.
- The app works offline after the first load, since the service worker caches all files.
- If you update `index.html` later, bump the `CACHE_NAME` version string in `service-worker.js` (e.g. `v1` → `v2`) so tablets pick up the new version instead of serving the old cached copy.
