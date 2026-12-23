# Nayan Chellani · Ink portfolio

A fountain pen writes the opening title on canvas, then follows an SVG path through my work as you scroll. Scroll up to rewind, drag on the opening page to sketch, or dip the pen into the bottle to change ink.

## Run

Open `index.html` directly in a modern browser. No build or local server is required. Google Fonts and Fontshare supply the typefaces over the network. The browser uses fallback fonts when offline.

## Update a project

Edit `WORK` at the beginning of the script in `index.html`. Each card links to a real repository. The four illustrations are previews. To replace one, add a 960 × 600 screenshot under `assets/work/`, change the corresponding `image` path and set `demo` to `false`.

## Artwork

The pen PNG is already oriented 35° from vertical. The nib and bottle coordinates in `assets/props/points.json` are in natural image pixels. Keep the inline copy in sync when updating the artwork so the file works without a server.

The site respects reduced motion preferences.
