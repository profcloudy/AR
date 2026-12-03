# GridLens AR

A static website that shows a 3D power plant and lets visitors place it in their room with AR (iPhone and Android). Hosted free on GitHub Pages. Scan a QR code that points to the site URL to open it.

## Publish
1. Create a **public** repo and upload everything in this folder (keep the `models` folder).
2. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
3. Your site: `https://YOUR-NAME.github.io/REPO-NAME/`
4. Paste that URL into any QR code generator.

## Use your own model
Put these in the `models/` folder:
- `plant.glb` (Android and web)
- `plant.usdz` (iPhone AR Quick Look)

Until `models/plant.glb` exists, the site shows a sample model. Keep files under ~10 MB.

## Edit hotspots
Open `index.html` and edit the `HOTSPOTS` list. Get positions by clicking your model at https://modelviewer.dev/editor/.

## Notes
- AR needs HTTPS (GitHub Pages provides it) and an ARCore-capable Android phone or any recent iPhone.
- Android's Scene Viewer hides custom hotspots once you are in AR.
