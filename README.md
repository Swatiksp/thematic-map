# Thematic map: SpecTrim interviews

One self-contained page (`index.html`): plain HTML, CSS and JavaScript, no build step and no dependencies.
The data (6 participants, 252 quotes, 62 codes) is inlined as the `D` object in the script.
Fonts (IBM Plex, Newsreader) load from Google Fonts, so it needs an internet connection; it falls back to system fonts without one.
Light and dark mode follow the system setting.

## Run locally
Open `index.html`, or run `python3 -m http.server` here and visit http://localhost:8000.

## Deploy
- GitHub Pages: push to a repo, then Settings > Pages > Deploy from a branch > `main` / root.
- Netlify or Vercel: import the repo, no build command, publish directory is the root.
