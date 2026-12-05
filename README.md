# Group website

Static website for the group of Emmanuelle Bignon at the LPCT (Université de Lorraine & CNRS, Nancy).
Built with [al-folio](https://github.com/alshedivat/al-folio) and Jekyll, served by GitHub Pages.

## Publishing a change

Every push to `main` rebuilds the site and publishes it in about two minutes.

**From the browser, no tools needed**

1. Open the repository on GitHub.
2. Open the file you want to change and click the pencil icon.
3. Commit the change to `main`.

**From your computer**

```bash
cd ~/Magnolia-AI/opencode_cc_mem/projects/PAREPAIR/website
git pull                      # take the latest version first
# ... edit files ...
git add -A
git commit -m "what you changed"
git push
```

Then open the repository on GitHub and click the **Actions** tab. The run named "Deploy site" must show a green tick. A red cross means the build failed; open the run and read the first error.

**Check before pushing, optional**

```bash
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
bundle exec jekyll build
```

A local build that fails will also fail on GitHub.

## Editing the site

All content is Markdown. You can edit the files directly on GitHub in the browser: open the file, click the pencil icon, commit. The site rebuilds automatically in about two minutes.

| What you want to change | File |
|---|---|
| Site title, description, footer | `_config.yml` |
| Home page text and banner | `_pages/about.md`, `assets/img/banner.jpg` |
| Research themes | `_pages/research.md` |
| Team members | `_pages/people.md` |
| Open positions | `_pages/openings.md` |
| Publications | `_bibliography/papers.bib` |
| News items | `_news/YYYY-MM-DD-title.md` |
| Email, ORCID, GitHub links | `_data/socials.yml` |
| Photos | `assets/img/people/` |

The banner is added by `_layouts/about.liquid`, a local copy of the theme layout with one extra block. If you update al-folio, diff this file against the gem version.

## Adding a publication

Add a BibTeX entry to `_bibliography/papers.bib`. The publications page regenerates itself.
To highlight a paper on the home page, add `selected = {true}` to the entry.

## Adding a news item

Create a file in `_news/` named `YYYY-MM-DD-short-title.md`:

```markdown
---
layout: post
date: 2026-12-05 09:00:00+0100
inline: true
related_posts: false
---

One or two sentences about the news.
```

`inline: true` also shows the item on the home page.

## Preview locally

Requires Ruby 3.3 and ImageMagick (`brew install ruby@3.3 imagemagick`).

```bash
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000/>. The site rebuilds on save.

## Deployment

`.github/workflows/deploy.yml` builds the site and pushes it to the `gh-pages` branch on every push to `main`.
In the repository settings, set Pages to deploy from the `gh-pages` branch.

## Photo credits

The portrait placeholders in `assets/img/` are generated images. Replace them with real photos, and check that each person agrees to appear on the site.

The banner is composed from the group's own figures in the ICR seminar deck: the DNA ribbon from the chromatin-compaction figure, and the nucleosome render. Rebuild it with `runs/2026-12-05_banner_figures/compose_banner.py` if you change the artwork.
