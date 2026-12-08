# Adding another product's documentation

This repo is the single documentation hub for every Metatek product. It publishes to
GitHub Pages from the `main` branch with Jekyll — no build step, no dependencies, nothing
that can lapse over a payment.

## Layout

```
MetatekDocs/
├── _config.yml           Jekyll config (theme: minima, permalink: pretty)
├── README.md             hub page, lists every product
├── _internal/            never published (Jekyll drops anything prefixed with _)
└── <product>/            one folder per product, self-contained
    ├── index.md          product landing page
    ├── <page>.md         one page per topic
    └── assets/           images and downloads for that product only
```

## Adding a product

1. Create `<product>/` with an `index.md` and an `assets/` folder. Use lowercase folder
   names with no separators — the folder name **is** the URL.
2. Give every page front matter with `layout: default`, a `title`, and an explicit
   `permalink`:

   ```yaml
   ---
   layout: default
   title: Installation
   permalink: /metapath/installation/
   ---
   ```

   The trailing slash matters: `permalink: pretty` writes `index.html` inside that
   directory, so the URL stays clean.
3. Link between pages with **site-absolute** paths — `/metapath/installation/`, never
   `installation.md`. A `.md` link 404s on the published site because Jekyll converts
   every `.md` into HTML. This is the one convention worth remembering.
4. Reference images with `{{ "/<product>/assets/<file>" | relative_url }}`.
5. Copy the nav line from an existing page and keep it at the top of every page in the
   product.
6. Add the product to the table in the root `README.md`.

## Naming map (URL → file)

| URL | File |
|---|---|
| `/` | `README.md` |
| `/metapath/` | `metapath/index.md` |
| `/metapath/installation/` | `metapath/installation.md` |

## What must never appear here

These docs are the buyer-facing surface. Never copy in:

- Internal handoff or architecture notes
- Anything describing how a product was developed, or any predecessor product it was
  modelled on
- Provenance discussion of any kind — including the words "clean room"
- File paths from a development machine

Keep that material in the project's `_reference/` folder. It is not published and not
shipped.

## Publishing

Push to `main`. GitHub Pages serves it a minute later. No credentials, no billing, no
server of our own.
