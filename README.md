# MEGA Changelog

Public changelog published with GitHub Pages at https://megaapp977.github.io/changelog/ in Spanish, Portuguese and English.

## Add an entry

Create the same entry in each language folder, sharing one `ref` so the language switcher links the translations:

- `es/_posts/YYYY-MM-DD-slug.md`
- `pt/_posts/YYYY-MM-DD-slug.md`
- `en/_posts/YYYY-MM-DD-slug.md`

```markdown
---
title: Entry title
ref: short-unique-id
tags: [new]        # new, improvement, fix
---
Entry body in Markdown. Images go in `assets/` and are referenced as `{{ '/assets/name.png' | relative_url }}`.
```

Push to `main`; GitHub Pages rebuilds the site in one or two minutes.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

UI strings for each language live in `_data/i18n.yml`.
