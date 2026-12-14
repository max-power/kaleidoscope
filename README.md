# Kaleidoscope

A generator for retro interlocking patterns. Draw one element, tile it, pick a theme, and export the result.

**Live:** https://kevin.melchert.xyz/kaleidoscope/

The whole app is a single file, [`index.html`](index.html), with plain HTML, CSS and JavaScript. There is no build step and no dependencies.

## Using it

- **Shape editor.** Click to add points, drag to reshape, double-click a point to remove it. The mode switch under the drawing area picks the symmetry: 4-fold, mirror or free. The row below it holds the starting shapes (squircle, circle, octagon, pillow, star, diamond, triangle) and a random-shape button. A smoothing slider rounds the corners.
- **Layout.** Sliders for cell size, aspect, row and column shift, scale, rotation, and a second set for alternate tiles (scale, rotation, mirror). Each section has a dice button that randomises just that section.
- **Theme.** A background and shape colour shown as one pair, with a swap button, a dice on the Theme title that mixes completely random colours, and a Presets row (twelve presets) with its own dice that picks one of the preset pairs. The dashed **+** chip in the second row saves the current pair as your own theme (up to 24, kept in your browser's local storage); hover a saved theme and click its **×** to remove it. The preset-dice also draws from your saved themes.
- **Preview.** The flat pattern, or the pattern shown on a poster, on a book cover, or as an alpha mask over a background image (pick or drop an image). The corner button fills the browser window with the preview; Esc leaves it.
- **History.** The ‹ and › buttons at the left of the code field step back and forward through your patterns, and so do ⌘Z and ⇧⌘Z (Ctrl+Z and Ctrl+Y on Windows and Linux) and the browser's own Back and Forward. One step is one interaction: a click on Random, a theme or a preset, a whole slider or shape drag, or a run of arrow-key nudges. Every step is a browser history entry, so the page address always holds the current code. Reloading keeps your pattern, and the address bar is a share link. The step trail lives in the browser tab, so it's gone when you close it.
- **Keyboard.** ⌘S saves the pattern to the library, or removes it again when it's already saved, and ⌘↵ generates a random pattern (Ctrl+S and Ctrl+Enter on Windows and Linux). Both also work while the code field has focus. The button tooltips show them.
- **The grid.** The page is built on square 64px cells with 16px gutters, and every box covers whole cells. Press ⌥G (Alt+G) to show them. Library thumbnails are 2×2 cells. On wide windows the preview sits left of 12 cells of controls and the page height snaps to whole cells. On medium windows the preview moves on top, and below 800px everything stacks in one column. The controls adapt to the width they get, not only to the window, so the code bar wraps into two rows when it gets narrow.
- **Library.** Save patterns with the bookmark button, click the bookmark again to remove one. Open the library from the top-left switch to browse, reorder by dragging, or delete. Hovering a thumbnail previews it. The library is stored in your browser's local storage.
- **Export.** The download menu has a format switch (PNG or SVG) and then what to export:
  - **Seamless tile** is the smallest rectangle that repeats exactly for the current grid, shifts and alternate tiles. Place copies side by side, or use it as a repeating background, and the joins don't show. A row or column shift of a/b cells only lines up again after b rows or columns, and alternate tiles need an even count, so round shifts like 0, .25 and .5 give small tiles and odd ones like .35 give long, narrow tiles. The PNG is rendered at up to 8× (at most 4096 px on its longer side). If a combination would need an enormous tile, the button says "No tile".
  - **Phone** (390 × 844 pt, 1170 × 2532 px), **Tablet** (1024 × 1366 pt, 2048 × 2732 px) and **Desktop** (1920 × 1080 pt, 3840 × 2160 px) fill that screen with the pattern, laid out as it would look in a window of that size.
  - **A0 to A6** fill a DIN A sheet in portrait, at 300 dpi (less for the biggest sizes, so no side passes 8192 px). Hover a size to see its pixels and dpi. As an SVG, an A size has its real size in millimetres.

  Files are named `kaleidoscope-{code}` plus what was exported, for example `kaleidoscope-{code}-tile.png` or `kaleidoscope-{code}-a4.svg`.

## Pattern codes

Every pattern is described by a short code made of capital letters and digits, such as `OAZMKYBGEG31M2WVEEH0A`. It updates as you edit, and pasting a code into the field restores the whole pattern: shape, layout and colours. Codes are URL-safe.

## Sharing

The share button copies the code, copies a link, or opens your mail or messages app with a link. A link is the page address with the code after a `#`, for example `https://kevin.melchert.xyz/kaleidoscope/#OAZMKYBGEG31M2WVEEH0A`. Opening one loads that pattern. Because the address follows your edits, you can also just copy it from the address bar.

## Running locally

Open `index.html` in a browser. Nothing else is needed. The page loads two fonts from Google Fonts (JetBrains Mono and Oi), and falls back to system fonts without a connection.

## Deploying

The site is served with GitHub Pages from the `main` branch root. Pushing to `main` updates it within a minute or so.
