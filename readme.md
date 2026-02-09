# iTunes RSS Explorer

Small static web app to browse Apple iTunes RSS feeds (top songs, albums, etc.) by genre.

## Run locally

Any static file server works.

- Python: `python3 -m http.server 3000`
- Then open: `http://localhost:3000/`

## Project layout

- `index.html`: entry page
- `js/components/index.jsx`: React UI that fetches the RSS JSON feeds
- `assets/apple_genres.json`: genre list used for filtering