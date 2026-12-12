# Ocarina (web app)

A 12-hole chromatic ocarina you can play with multitouch. Works in any modern
browser and installs to the home screen like an app (PWA).

* 12 tone holes using the standard 12-hole fingering chart (A4-F6 on an alto)
* Bass / Alto / Soprano ranges
* Air button: Toggle, Hold, Blow (microphone) or Space (keyboard)
* Edit Layout: drag any hole or the Air button anywhere, resize the holes
* Fingering guide, saved layout, works offline once loaded

## Put it on GitHub Pages

1. On github.com, create a new **public** repository (for example `ocarina`).
2. Upload **all the files in this folder** to the root of the repository
   (`index.html`, `manifest.webmanifest`, `sw.js`, and the four `.png` icons).
   On GitHub: **Add file -> Upload files**, drop the files in, then **Commit changes**.
3. Open **Settings -> Pages**. Under **Build and deployment**, set
   **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
4. After a minute or two your app is live at
   `https://YOUR-USERNAME.github.io/ocarina/`

## Add it to your home screen

* **iPhone / iPad (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
* **Android (Chrome):** open the link, tap the menu, then **Install app** / **Add to Home screen**.

Open it from the home-screen icon for a full-screen app with no browser bars.

## Notes

* Use landscape. Everything is movable in **Edit Layout** if your screen is small.
* **Blow mode** asks for microphone permission (the page must be on `https`,
  which GitHub Pages is). Headphones stop the speaker from setting it off.
  Use the sensitivity slider and the meter in Settings to tune it.
* **Space mode** works with any connected keyboard.
* On iPhone, if you hear nothing, check the silent switch / ringer is not muted.
* To publish changes later, edit the files on GitHub and change `CACHE = 'ocarina-v1'`
  in `sw.js` to `'ocarina-v2'` (and so on) so devices download the new version.
