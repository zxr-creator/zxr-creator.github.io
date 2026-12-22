# zxr-creator.github.io

Personal site of Xinrui Zhong: https://zxr-creator.github.io/

Plain HTML/CSS/JS. There is no build step and no Jekyll (`.nojekyll`).

```
index.html             all content (edit text here)
assets/css/style.css   design tokens at the top (colors, fonts); light only, ignores the OS dark mode
assets/css/project.css layout for the ongoing-project pages
assets/js/main.js      paper filters, live GitHub stars, figure "plates"
assets/figures/        project overview figures: .pptx sources and the .png renders the pages use
blog/                  blog post and ongoing-project pages
assets/favicon.svg
Xinrui_Zhong_CV.pdf    public CV (email only); rebuild from the private CV source, never add phone/address
```

## Common edits

- **Add a paper:** copy one `<li class="pub">` block in `index.html`. Set `data-tags` (`first`, `ml`, `sys`, `rsi`) for the filter chips, and `data-glyph` to one of the plate patterns in `main.js` (`risa`, `vortex`, `serverbench`, `compressionbench`, `sparsp`, `r2dllm`, `genserve`, `qrmark`), or add a new pattern.
- **Venue badges:** `badge--accept` (solid, accepted), `badge--review` (outlined, under review), plain `badge` (arXiv).
- **Ongoing project:** copy one `<article class="proj">` block in the `#ongoing` section and give it a page in `blog/`.
- **Re-render a project figure:** `soffice --headless --convert-to pdf assets/figures/NAME.pptx`, then `pdftoppm -png -r 200 NAME.pdf NAME` and keep only the PNG (PDFs are git-ignored).
- **Open-source card with live stars:** add `data-repo="owner/name"` on the `<article class="repo">` (public repos only).

## Preview locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
