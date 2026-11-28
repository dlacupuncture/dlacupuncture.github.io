# DLacupuncture

Website for Dragon Legend Oriental Medicine LLC (Fort Myers, FL).

Plain static site: `index.html` + `styles.css` + images in `assets/img/`. No build step, no JavaScript.

## Deploy (GitHub Pages)

1. Push this folder to a repo named `DLacupuncture`.
2. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Site will be at `https://<your-username>.github.io/DLacupuncture/`.

## Editing

- Practitioner bio: `#about` section of `index.html`.
- Map: inline SVG in the `#visit` section of `index.html`, traced from Google Maps around the clinic; road labels are plain `<text>` elements.
- Images: originals in `assets/photo/`, compressed WebP versions used by the page in `assets/img/`.
