# pratz2005.github.io

Personal academic website of Pratham Mehra, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme.

## Deploy (first time)

1. Create a **public** GitHub repo named exactly `Pratz2005.github.io`.
2. Push this folder to its `main` branch.
3. Go to **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions**, and save.
4. Wait for the **Deploy site** action to finish (Actions tab). It creates a `gh-pages` branch.
5. Go to **Settings → Pages**, set **Source: Deploy from a branch**, branch **gh-pages**, folder **/ (root)**, and save.
6. After a minute the site is live at https://pratz2005.github.io

## Placeholders to fill in

- **CV PDF:** add your CV as `assets/pdf/Pratham_Mehra_CV.pdf` (linked from the CV page and the social icons).
- **FYP paper:** edit the entry in `_bibliography/papers.bib` (title, authors, venue, year; add `arxiv = {...}`, `pdf = {...}` or `code = {...}` fields when ready).
- **Continuous batching repo:** uncomment the `github:` line in `_projects/3_continuous_batching.md`.

## Where things live

| What | File |
| --- | --- |
| Home page bio | `_pages/about.md` |
| News items | `_news/*.md` |
| Projects | `_projects/*.md` |
| Publications | `_bibliography/papers.bib` |
| CV page content | `_data/cv.yml` |
| Music page | `_pages/music.md` (photos in `assets/img/music/`) |
| Social links | `_data/socials.yml` |
| Site settings | `_config.yml` |

## Run locally (optional)

```bash
bundle install
bundle exec jekyll serve
```
Then open http://localhost:4000
