# Adding a product's documentation

This repo is the documentation hub for every product published by Metatek Group (Pty) Ltd.
It publishes to GitHub Pages from the `main` branch with Jekyll — no build step and no
local toolchain, so a page can be corrected minutes after it is noticed.

## Layout

```
_config.yml           Jekyll config (theme: minima, permalink: pretty, product nav)
README.md             hub page, links every product
_includes/            repo overrides of minima's head, header and footer
assets/css/docs.css   styles for that chrome, and nothing else
<product>/            one folder per product, self-contained
├── index.md          product landing page
├── <topic>.md        one page per topic
└── assets/           images and downloads for that product only
```

Use a lowercase folder name with no separators — the folder name **is** the URL segment.

## Conventions

1. Create `<product>/` with an `index.md` and an `assets/` folder.
2. Give every page front matter with `layout: default`, a `title`, and an explicit
   `permalink` ending in a slash:

   ```yaml
   ---
   layout: default
   title: Installation
   permalink: /metapath/installation/
   ---
   ```

   The trailing slash matters: `permalink: pretty` writes `index.html` inside that
   directory, which is what keeps the URL clean.
3. Link between pages with **site-absolute** paths — `/metapath/installation/`, never
   `installation.md`. Jekyll converts every `.md` into HTML and does not serve the source
   file, so a `.md` link 404s on the published site. This is the one convention most worth
   remembering.
4. Reference images with `{{ "/<product>/assets/<file>" | relative_url }}`.
5. Register the product once in `_config.yml`, under `products:`: the tab label and a
   `nav:` list of its sections in reading order. The header builds both rows from that
   list — the product tabs, then the sections of the product being read — so pages carry
   no navigation of their own. Adding a page without adding it to `nav:` leaves it
   unreachable from the header.
6. Add the product to the table in the root `README.md` too, so the hub page lists it.
7. Never change or drop a `permalink`, and do not rename a product folder. These URLs are
   printed in the shipped software, in store listings and in support replies, so the
   permalink is a contract rather than a detail. If a page genuinely has to move, leave a
   stub at the old path that points at the new one (GitHub Pages supports
   `jekyll-redirect-from`, or write the stub by hand with the old `permalink`).

## Site chrome

The header and footer are repo-level overrides of minima's includes, not theme settings —
`_config.yml` cannot express them:

| File | What it does |
|---|---|
| `_includes/head.html` | minima's head, plus `assets/css/docs.css` |
| `_includes/header.html` | brand block, product tabs, and the section row of the current product |
| `_includes/footer.html` | product links plus the company registration line |
| `assets/css/docs.css` | the styling for all of the above, and the offset headings need under a sticky header |

minima 2.5.1 is what GitHub Pages builds with, and it has no `custom-head.html` hook —
which is why `head.html` is copied here instead of patched. Keep its `{%- seo -%}` and
`{%- feed_meta -%}` lines when editing it.

The site is served from the repository's user site, so paths are site-absolute with no
baseurl; `relative_url` keeps that working if it ever moves to a project page.

## Where the content comes from

Write from the product's own shipped surface — public headers, declared properties,
`DisplayName`s and editor button labels — not from internal design notes. Documentation
that describes what the buyer actually sees stays accurate across releases; documentation
copied from working notes drifts, usually by naming buttons that do not exist.

## Naming map (URL → file)

| URL | File |
|---|---|
| `/` | `README.md` |
| `/metapath/` | `metapath/index.md` |
| `/metapath/installation/` | `metapath/installation.md` |

## Scope

Everything in this repository is public and buyer-facing. Working notes, design
documentation and build logs belong in the product's own project folder, not here.

## Publishing

Push to `main`; GitHub Pages serves the result about a minute later. Check every page and
each asset with a status sweep rather than a single request — the CDN can miss on a cold
first hit even when the build succeeded.
