# Nayan Chellani · Ink portfolio

A fountain pen writes the opening title on canvas, then follows an SVG path through my work as you scroll. Scroll up to rewind, drag on the opening page to sketch, or dip the pen into the bottle to change ink.

## Run

Open `index.html` directly in a modern browser. No build or local server is required. Google Fonts and Fontshare supply the typefaces over the network. The browser uses fallback fonts when offline.

## Update a project

Edit `WORK` at the beginning of the script in `index.html`. Each project has a short animated illustration and a matching still image for reduced motion. Keep the same base filename for the GIF and PNG in `assets/work/`.

## Resume

Replace `assets/Nayan_Chellani_Resume.pdf` to update the download. When opening the site directly from disk, some browsers display the PDF in a viewer instead of downloading it.

## Artwork

The pen PNG is already oriented 35° from vertical. The nib and bottle coordinates in `assets/props/points.json` are in natural image pixels. Keep the inline copy in sync when updating the artwork so the file works without a server.

The site respects reduced motion preferences.
