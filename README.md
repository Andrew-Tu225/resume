# Andrew Tu — Resume

LaTeX resume compiled automatically by GitHub Actions and published to GitHub Pages.

## Live PDF

After the first successful deploy:

- **Site:** https://andrew-tu225.github.io/resume/
- **PDF:** https://andrew-tu225.github.io/resume/Andrew_Tu_Resume.pdf

## Edit & publish

1. Edit `resume.tex`
2. Push to `main`
3. GitHub Actions rebuilds the PDF and updates the Pages URL (usually 1–2 minutes)

## Local build (optional)

```bash
latexmk -pdf resume.tex
```

Requires a TeX distribution with `fontawesome5` (TeX Live / MiKTeX).

## One-time GitHub Pages setup

In the repo on GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
