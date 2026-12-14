# Archive & Analysis — Think-Tank Site

A static GitHub Pages collection of primary-source dossiers and articles.

## Structure

- `index.html` — Homepage listing all published dossiers and articles.
- `articles/falklands/index.html` — The Falklands Dossier (`v1.0`), served at `/articles/falklands/`.
- `assets/css/dossier.css` & `assets/js/dossier.js` — Shared archival styling and UI scripts.
- `.nojekyll` — Ensures GitHub Pages serves static HTML directly.

## Adding New Articles

Create `articles/<slug>/index.html` linking to `../../assets/css/dossier.css` and `../../assets/js/dossier.js`, then add a card for it in `index.html`.
