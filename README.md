# Lunar Landing Zone Explorer

This folder contains a ready-to-push static site for the Rover Mission student demo.

## Files
- `index.html` – single-page site (hero, map layer toggles, resources drop-downs, vote form)
- `images/` – assets referenced by the page (terrain, minerals, combined layers, animated path, background map)

## How to publish to the GitHub repo
1. Create/ensure the remote exists: `https://github.com/LozElise/Lunar-Landing-Zone-Explorer.git`.
2. From this folder, initialize a repo and push:
   ```bash
   git init
   git add .
   git commit -m "Add Lunar Landing Zone Explorer static site"
   git branch -M main
   git remote add origin https://github.com/LozElise/Lunar-Landing-Zone-Explorer.git
   git push -u origin main
   ```
3. Enable GitHub Pages (Settings → Pages) on the `main` branch, root folder. The site will be available at:
   `https://LozElise.github.io/Lunar-Landing-Zone-Explorer/` (default entrypoint is `index.html`).

## Notes
- All styling and JS are inside `index.html`; no build step required.
- The submit/vote button is front-end only; wire it to a form backend or Google Form if desired.
- Add more NASA imagery by dropping files into `images/` and updating the layer buttons in `index.html`.
