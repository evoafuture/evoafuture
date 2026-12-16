# EvoAFuture Foundation Website

Static site for EvoAFuture Foundation, served by GitHub Pages at https://www.evoafuture.org. There is no build step.

## Pages

- `index.html`, `about.html`, `programs.html`, `events.html`, `donate.html`, `contact.html`, `privacy.html`, `404.html`
- `event_past/`: one page per past event
- `css/styles.css`, `js/script.js`, `img/`

The header and footer are repeated in every page. If the address, EIN or navigation changes, update all of them (and the JSON-LD block in `index.html`).

## Adding an event

1. Add photos to `img/<YYYYMMDD>/`. Use real photos of the event, as JPEGs about 1600px wide.
2. Copy a page in `event_past/` and edit it.
3. Add a card to `events.html` and `index.html`, and the URL to `sitemap.xml`.

## Preview

Run `python3 -m http.server` and open http://localhost:8000. Do not open the HTML files directly: YouTube videos show "Error 153" unless the page comes from a web server.
