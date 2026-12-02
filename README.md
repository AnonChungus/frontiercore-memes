# Frontier Core meme library (static site)
Open `index.html` through any web server (`python3 -m http.server`) or host the folder on GitHub Pages.
- `media/` full resolution originals (used by modal and Copy), `thumbs/` ~520px JPG thumbnails, `clips/` local mp4 per clip (X embed is the fallback).
- Data is inline in `index.html`. Rebuild with `/workspace/memes-work/site/build_site.py` after changing `/workspace/memes/index.json`.
- Only external dependency: X `widgets.js`, loaded lazily when "Show X post" is pressed.
