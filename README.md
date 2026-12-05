# Brush and Chop

Four small image tools in one page. No build step, no server code.

- **Brush**: repaints a photo in thick oil strokes.
- **Chop**: rebuilds a photo as a grid of overlapping camera frames, like a wall of cameras. With several photos, each column comes from the next one.
- **Zine**: lays out a printable zine, 8 pages from one sheet with one cut, or a stapled booklet up to 32 pages. Photos, text, page and text colours per page, saved as a print-ready PDF (A3, A4, A5, B5, letter, tabloid).
- **Bubble**: turns a photo into a grid of matte, shaded beads that run into each other, with presets and a white or dark ground.
- **Archive**: everything you pin, two per row, as minimal scanned cut-outs.

The archive is kept in your browser (IndexedDB). It stays on the device and browser you used.

## Put it online with GitHub Pages

1. Create a new repository and upload all files in this folder (`index.html`, `bg.jpg`, `pink.jpg`, `zine.jpg`, `sample.jpg`, `brush.jpg`, `chop.jpg`, `bubble.jpg`, `bubblebg.jpg`, `.nojekyll`).
2. Go to **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. After a minute the site is live at `https://<your-name>.github.io/<repo>/`.

## Controls

Every control is labelled in plain words. Brush has four presets (1–4) and a painted edge, Chop has a white or black grid, Zine has four presets for the whole booklet. Ctrl+Z undoes, Ctrl+Shift+Z redoes. **Archive** under a piece pins it to the archive as a scanned cut-out.
