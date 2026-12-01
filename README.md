# inistory.github.io

Personal academic website of Jungin Kim, built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme.

## What to edit

- `_pages/about.md` — main page: affiliation, bio, research interests, academic service, contact links, and English CV/portfolio downloads
- `_pages/publications.md` — complete publication list, grouped by year
- `_data/publications.yml` — publication details, paper/code links, and `selected: true` for the main page
- `_data/news.yml` — dated announcements, shown newest first between research interests and publications
- `_pages/projects.md` and `_data/projects.yml` — project summaries, hidden from navigation
- `_pages/cv.md` — background page, hidden from navigation
- `_config.yml` — site title and description
- `assets/img/jungin.jpg` — profile photo
- `assets/pdf/` — CV and portfolio PDFs

## Adding news

Add an entry to `_data/news.yml`, using `YYYY-MM` for the month and Markdown for links or emphasis:

```yaml
- date: "2026-03"
  text: >-
    🎉 [STONE](https://aclanthology.org/2026.findings-eacl.207/)
    has been published in **Findings of EACL 2026**.
```

The homepage shows the five most recent entries. Adjust `announcements.limit` in `_pages/about.md` to change this number, or set `announcements.enabled` to `false` to hide the section.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages.

## Local preview

```bash
docker compose up
```

Then open http://localhost:8080.
