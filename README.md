# Bhavana B portfolio

Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Run locally
Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

then visit http://localhost:8000.

## Palettes
The round swatches at the bottom-left switch between five colour schemes (cream and terracotta, sky and cobalt, forest and gold, paper and orange, midnight and peach). The choice is remembered in the browser. The default is `midnight`; to change it, edit `data-palette` on the `<html>` tag in `index.html`. Palette values are at the top of `css/styles.css`.

## Files
- `index.html`: all content (edit text here)
- `css/styles.css`: colours and type are tokens at the top (`:root`)
- `js/main.js`: theme toggle, mobile menu, scroll reveal, toolchain tabs
- `assets/photo.jpg`: portrait
- `assets/Bhavana_B_Resume.pdf`: resume download

## Publish on GitHub Pages
1. Create a repository, for example `portfolio`, and push the contents of this folder to its root.
2. In the repository go to Settings, Pages, and choose the `main` branch, root folder.
3. The site appears at `https://<your-username>.github.io/portfolio/`.

## To do before publishing
- Add your GitHub profile link in the Contact section (look for the `GitHub:` comment in `index.html`).
- The resume PDF contains your phone number. Replace `assets/Bhavana_B_Resume.pdf` with a version without it if you do not want it public.
