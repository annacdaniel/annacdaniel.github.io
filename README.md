# annacdaniel.github.io

Personal website of Anna Daniel, built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) and hosted on GitHub Pages.
Every push to `main` rebuilds and publishes the site automatically (see `.github/workflows/deploy.yml`).

## Where to edit things

| What | File |
| --- | --- |
| Name, site description, favicon | `_config.yml` (top section) |
| About page bio, photo caption | `_pages/about.md`; photo is `assets/img/prof_pic.jpg` |
| Email, LinkedIn, GitHub, ORCID icons | `_data/socials.yml` |
| CV | `_data/cv.yml` (the "Render a CV" action also builds a PDF from it) |
| Publications | `_bibliography/papers.bib` (add `selected={true}` to feature a paper on the About page) |
| Projects | one Markdown file per project in `_projects/` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` |
| News items on the About page | `_news/` |
| Contact page (and optional Formspree form) | `_pages/contact.md` |
| Colours (light and dark mode) | `_sass/_themes.scss` |
| "Work in progress" banner (turn off with `wip_banner.enabled: false`) | `_config.yml`; banner is `_includes/wip_banner.liquid` |

Search the repo for `TODO` and `Placeholder` to find everything that still needs your content.

## Adding a slide deck to a project

1. Export your slides as a PDF and save it in `assets/pdf/slides/`.
2. In the project's Markdown file add:

```liquid
{% include pdf_slides.liquid file="assets/pdf/slides/my-talk.pdf" title="My talk" %}
```

Readers can click through slides, use arrow keys, swipe on a phone, go fullscreen, or download the PDF.
The viewer lives in `_includes/pdf_slides.liquid` and uses PDF.js (stored in `assets/js/pdfjs/`).

## Spam protection

`protect_email: true` in `_config.yml` means your email address never appears as plain text in the HTML,
so scraping bots can't harvest it. Visitors click it to copy it instead.

## Previewing locally (optional)

```bash
bundle install
bundle exec jekyll serve   # then open http://localhost:4000
```

The template's own documentation is in `docs/` (see `docs/CUSTOMIZE.md`).
