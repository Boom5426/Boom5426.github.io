# Li Bo 李波 · [Academic Homepage](https://boom5426.github.io/)

Source for <https://boom5426.github.io>. Built with Jekyll and served by GitHub Pages.

## Editing

The site has an English page and a Chinese page that share their data-heavy sections:

| File | What it controls |
| :--- | :--- |
| [`_pages/about.md`](_pages/about.md) | English page (`/`): intro, education, honors, patents and service |
| [`_pages/zh.md`](_pages/zh.md) | Chinese page (`/zh/`): the same sections, translated |
| [`_data/news.yml`](_data/news.yml) | News for both pages: the first four bilingual entries are visible, older ones are folded |
| [`_includes/publications.md`](_includes/publications.md) | Selected publications for both pages (Chinese labels and summaries via `lang="zh"`) |
| [`_includes/software.md`](_includes/software.md) | Software table for both pages |
| [`_data/bibtex.yml`](_data/bibtex.yml) | BibTeX behind each paper's copy button, keyed by the button's `data-key` |
| [`_config.yml`](_config.yml) | Site title, SEO description, sidebar profile (`bio`/`bio_zh`, `location`/`location_zh`), social links |

Other things worth knowing:

- [`_data/navigation.yml`](_data/navigation.yml): the top nav (`main` for English, `main_zh` for Chinese).
  Section headings set their anchor explicitly, e.g. `## ...News {#news}`, so renaming a heading
  does not break the nav. Each page keeps one `<h1>`, the visible research heading.
- Icons are inline SVG: `{% include icon.html name="envelope" %}` reads
  [`_data/icons.yml`](_data/icons.yml) (Font Awesome Free 5 paths). No icon font is loaded; to add an
  icon, copy its `viewBox` and path from the Font Awesome SVG named in that file's header.
- [`assets/js/site.js`](assets/js/site.js): all page behaviour, no jQuery (overflow nav menu, image
  lightbox, new-tab external links, collapsible author lists on phones, BibTeX copy).
- [`files/CV_Bo_Li.pdf`](files/): English CV. [Chinese CV](files/CV_Li_Bo_zh.pdf) is served separately. Update both PDFs together with the figures in `_includes/scholar-stats.html` and the data snapshots.
- [`images/`](images/): teaser images for the publication entries.
- [`assets/css/homepage.css`](assets/css/homepage.css): hero, publication cards, icons, lightbox,
  and their dark and mobile styles. Loaded after `main.css`, so it overrides it.

## GitHub star counts

The Software table renders plain text from [`_data/github_stars.json`](_data/github_stars.json).
It shows the snapshot date and links each count to GitHub for the live number. Visitors do not
load badge images or make GitHub API requests. The page no longer loads the visitor globe.

Refresh the snapshot before publishing (Python 3 standard library only):

```bash
python3 scripts/refresh_github_stars.py
```

An optional `GITHUB_TOKEN` increases the API rate limit. A failed request leaves the entire
previous snapshot intact. Commit the refreshed JSON with the website changes: the standard
GitHub Pages build uses this committed snapshot rather than running the refresh script.
For local builds, `bash scripts/build_site.sh` refreshes the counts and runs Jekyll, falling back
to the previous snapshot if the network is unavailable.

## Google Scholar citation count
The introductory section reads the citation count and h-index from a committed snapshot,
[`_data/scholar_stats.json`](_data/scholar_stats.json), with a link to the profile. Google Scholar
blocks requests from GitHub Actions runners, so refresh it from your own machine before publishing:

```bash
python3 scripts/refresh_scholar_stats.py
```

A failed or blocked request leaves the previous snapshot intact. `bash scripts/build_site.sh`
runs this refresh too. The profile id is set at the top of the script.

## Research and publications

The shared publications include shows three research questions and links to related work.
The diagram uses the matching CV figure in each language, exported as 1200 and 2400 px WebP files under `images/cv-research-*`. The expandable bibliography contains the eight selected works and three earlier cell localization papers. Keep the paper links,
author lists, publication status and BibTeX entries in sync across both languages.

## Dark mode

The page follows the reader's system setting through `@media (prefers-color-scheme: dark)` blocks at
the end of [`assets/css/main.scss`](assets/css/main.scss) and
[`assets/css/homepage.css`](assets/css/homepage.css). They only override colors. Any new component
needs its dark colors added there; the institution logo strip, for example, keeps a light
card behind it because the logos are drawn for a white page.

## Local preview

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

Requires Ruby with development headers (`ruby-dev` / `ruby-devel`); the `github-pages` gem needs
them to build native extensions.

## Credits

Template adapted from
<a href="https://github.com/RayeRen/acad-homepage.github.io" target="_blank" rel="noopener">Yi Ren</a>.


---

## Additional MITNC-1.0 Scope

A supplemental [MITNC-1.0 grant](LICENSE-MITNC) applies only to original material authored and owned by Bo Li (GitHub: `Boom5426`) that is not already governed by a prior license or grant. It does not relicense upstream or third-party content, coauthor/community contributions, datasets, papers, figures, or images. Existing license files, notices, and previously granted permissions remain in effect; this notice does not revoke them.
