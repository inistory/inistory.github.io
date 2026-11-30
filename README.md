# inistory.github.io

Personal academic website of Jungin Kim, built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme.

## What to edit

- `_pages/about.md` — main page: affiliation, bio, research interests, academic service, contact links, and English CV/portfolio downloads
- `_pages/publications.md` — complete publication list, grouped by year
- `_data/publications.yml` — publication details, paper/code links, and `selected: true` for the main page
- `_pages/projects.md` and `_data/projects.yml` — project summaries, hidden from navigation
- `_pages/cv.md` — background page, hidden from navigation
- `_config.yml` — site title and description
- `assets/img/jungin.jpg` — profile photo
- `assets/pdf/` — CV and portfolio PDFs

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages.

## Local preview

```bash
docker compose up
```

Then open http://localhost:8080.
