# dduell.github.io/website

Personal academic website, built with [Quarto](https://quarto.org) and published to GitHub Pages by `.github/workflows/publish.yml` on every push to `main`.

## Layout

| Path | Purpose |
|---|---|
| `index.qmd`, `research.qmd`, `cv.qmd`, `teaching.qmd`, `data.qmd`, `contact.qmd` | Pages |
| `content/publications.yml` | **Single source** for all publications. Feeds Home (recent), Research and Data. |
| `content/courses.yml` | Course list for Teaching |
| `_templates/*.ejs` | How the lists above are rendered |
| `files/cv/`, `files/syllabi/` | CV PDF and link-stripped syllabi |
| `styles/` | Shared CSS and per-layout themes |

## Content rules

- No published/copyrighted readings, exams, answer keys or student evaluations.
- Replication data lives on Harvard Dataverse; add its DOI as `dataverse:` in `publications.yml`. Large data files are not stored in git.

## Working locally

```sh
quarto preview                      # live preview (default layout)
quarto render --profile minimal     # try another layout: classic | minimal | modern
```

## One-time setup

In the repository's **Settings → Pages**, set *Source* to **GitHub Actions**.
