# Sansa — In Loving Memory

A static memorial webpage for Sansa (18 Oct 2016 – 15 Jun 2026).

## Adding photos

1. Create a `photos/` folder in this repo.
2. Add your images (any name, any format).
3. In `index.html`, find the gallery section and replace each placeholder `<div class="gallery-cell">` block with:
   ```html
   <div class="gallery-cell"><img src="photos/your-file.jpg" alt="Sansa" /></div>
   ```
4. For the hero circle photo, add a file named exactly `photos/sansa.jpg` — it loads automatically.

## Hosting on GitHub Pages

1. Push this repo to GitHub (public or private with Pages enabled).
2. Go to **Settings → Pages**.
3. Set **Source** to `Deploy from a branch`, select `main`, folder `/ (root)`.
4. Save — the site will be live at `https://<your-username>.github.io/sansa-adieu/` within a minute.