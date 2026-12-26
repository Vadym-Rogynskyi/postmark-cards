# Postmark

Make a vintage-style postcard with a drawn landscape, a stamp and a real postmark, write the back, flip it and save it.

**Live site:** https://vadym-rogynskyi.github.io/postmark-cards/

![Screenshot of Postmark](cover.jpg)

## What it does

- Procedural landscapes in eight places and four times of day
- Handwriting that fits itself to the card
- Custom stamp and dated circular postmark
- Three-dimensional flip between front and back
- Saves both sides as one image

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
