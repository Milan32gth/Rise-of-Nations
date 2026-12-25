# Rise of Nations

A browser-based 2D grand-strategy game. The first playable version includes a world map, a 1936 Germany campaign, five autonomous AI nations, real-time simulation (pause / 1x / 2x), diplomacy, economy, research, unit recruitment and movement.

## Run locally
Open the repository through GitHub Pages, or serve this folder with any static web server. The game loads its local map data from `countries.json`, so keep that file next to `index.html`.

## GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/deploy.yml` deploys the game after pushes to `main`.
4. The site address will be `https://milan32gth.github.io/Rise-of-Nations/`.

## Firebase Cloud Save
Local save games work immediately in the browser. To enable cloud saves:
1. In Firebase project `rise-of-nations-dd71d`, create a Cloud Firestore database.
2. In **Authentication → Sign-in method**, enable **Anonymous**.
3. Publish the contents of `firestore.rules` in Firestore → Rules.
4. In the game, open **Einstellungen** and press **Firebase verbinden und Spielstand sichern**.

Cloud save uses anonymous Firebase Authentication. No password or personal profile is needed. Browser-local save remains available even when Firebase is not configured.

## Current version notes
- The world-map geometry is a simplified Natural Earth 1:110m administrative-country dataset. It uses modern simplified borders rather than a fully reconstructed 1936 political map.
- Combat and AI behavior are intentionally simplified for this first playable build. AI powers manage resources, choose targets, declare wars and resolve operations automatically.
- The campaign can be played without signing in. The save is stored in the browser's local storage.

## Data attribution
Country outlines are derived from Natural Earth, 1:110m Admin 0 Countries: https://www.naturalearthdata.com/
