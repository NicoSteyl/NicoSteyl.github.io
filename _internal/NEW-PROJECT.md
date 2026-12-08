# Adding a product's documentation

This repo is the documentation hub for every product published by Metatek Group (Pty) Ltd.
It publishes to GitHub Pages from the `main` branch with Jekyll — no build step and no
local toolchain, so a page can be corrected minutes after it is noticed.

## Layout

```
_config.yml           Jekyll config (theme: minima, permalink: pretty)
README.md             hub page, links every product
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
5. Copy the nav line from an existing page and keep it at the top of every page in the
   product.
6. Add the product to the table in the root `README.md`.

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
