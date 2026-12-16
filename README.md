# Gender Data Technical Notes

Quarto website + PDF, published to GitHub Pages. Same setup as the WDI
indicator-selection note. Each `.qmd` file becomes a web page and a
downloadable PDF; every push to `main` re-renders and redeploys.

Target site: https://ifc-gender-data-hub.github.io/technical-notes/

## One-time local setup

1. Install Quarto: https://quarto.org/docs/get-started/
2. Install the PDF engine: `quarto install tinytex`
3. Preview the site locally: `quarto preview`

## First publish

Create an empty repository named `technical-notes` under the
`ifc-gender-data-hub` organization on GitHub. Then, from this folder:

```bash
git init
git add .
git commit -m "Initial Quarto site"
git branch -M main
git remote add origin https://github.com/ifc-gender-data-hub/technical-notes.git
git push -u origin main
```

Do the first deploy once, which creates the `gh-pages` branch and configures
Pages:

```bash
quarto publish gh-pages
```

After that, the GitHub Action in `.github/workflows/publish.yml` handles every
later push automatically. In the repo's **Settings > Pages**, confirm the
source is **Deploy from a branch**, branch **gh-pages**.

Live at: https://ifc-gender-data-hub.github.io/technical-notes/

## Using a different repo name

If you name the repo something other than `technical-notes`, update `site-url`
and `repo-url` in `_quarto.yml` and the remote URL above to match.

## Add another note

Create a new `.qmd` file, add it to the `sidebar` contents in `_quarto.yml`,
commit, and push. It gets its own page and its own PDF.
