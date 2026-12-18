# Alyssia Gaston — Portfolio Source

**A static portfolio exploring software, AI, robotics, and interactive web experiences.**

[Portfolio website](https://alyssia-gaston.netlify.app/) · [GitHub](https://github.com/alyssig) · [LinkedIn](https://www.linkedin.com/in/alyssia-gaston-857138375/)

## About this repository

This repository contains a single-page HTML, CSS, and JavaScript portfolio with section routing, project and experience displays, particle graphics, and a canvas-based mini-game.

The source currently includes an earlier interactive portfolio design. It has not been verified as the source of the latest live monochromatic site. The live site and this repository may differ.

## Structure

- `index.html` — page structure, navigation, static content, and game interface.
- `style.css` — layout, typography, responsive styling, and visual themes.
- `script.js` — routing, project and experience data, particle rendering, carousel behavior, and mini-game logic.
- `assets/` — portraits and project imagery.
- `01_ratings_matrix.ipynb` — a separate ratings-analysis notebook, not required to serve the site.

## Run locally

Open `index.html` directly in a browser, or serve the repository with Python:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000/`. No Node.js installation or build step is required. The page loads fonts from Google Fonts.

## Edit content

- Update project, hardware, and experience data in `script.js`.
- Update static copy, navigation labels, and metadata in `index.html`.
- Adjust layout and appearance in `style.css`.
- Keep referenced image filenames synchronized with `assets/`.

Before publishing, verify project stages, links, image attribution, and any quantified experience claims against current evidence.

## Deployment

The static files can be deployed to Netlify through a manual folder upload or a connected Git repository. Preserve relative asset paths and verify the deployed page after publishing.

This documentation update does not change site source files or trigger a deliberate redesign.

Built by **Alyssia (Gabrielle) Gaston**, Computer Science student at the University of South Carolina.
