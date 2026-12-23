# Martin Kropp — Academic Homepage

Source of <https://www.kropp.ch>, a lightweight [Jekyll](https://jekyllrb.com/) site hosted on GitHub Pages. It uses its own small layout and stylesheet, no external theme.

## Structure

| Path | Content |
|---|---|
| `index.md` | Homepage |
| `pages/` | All other pages; each sets its web address with `permalink` |
| `_bibliography/papers.bib` | Source of the publication list |
| `scripts/build_bibliography.py` | Generates the publication list from `papers.bib` |
| `_layouts/default.html`, `assets/css/site.css` | Layout and styling |
| `redirects/` | Keeps old addresses such as `/publications1` working |

## Adding a publication

Add a BibTeX entry to `_bibliography/papers.bib`. Publications are grouped by year; within a year they appear in the order of the file.

For papers that are not yet published, add a note such as `note={Accepted, to appear}`. A note is shown on the page only if it contains "accepted", "to appear" or "in press". Remove it once the paper is published.

The introductory text of the page is in `pages/publications.md`.

## Local preview

One-time setup (requires Ruby and Python):

```
gem install jekyll webrick
python -m pip install -r requirements-bibliography.txt
```

Build the publication list and start the preview at <http://localhost:4000>:

```
python scripts/build_bibliography.py
jekyll serve
```

Run the Python script again after changing `papers.bib`. The files it generates are ignored by Git.

## Deployment

Every push to `main` builds and deploys the site through GitHub Actions (`.github/workflows/pages.yml`).

## Licensing

Site content © Martin Kropp, unless otherwise indicated. Third-party publications, images and documents retain their own rights. No blanket open licence is granted to academic content.
