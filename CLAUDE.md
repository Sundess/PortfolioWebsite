# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static, single-page personal portfolio (ML Engineer / NLP researcher). Plain HTML, CSS and vanilla JS: no build step, package manager, linter, tests, or third-party JS/CSS libraries (only Google Fonts).

Deployed via GitHub Pages straight from `master` to the custom domain in `CNAME` (`www.sandeshshrestha115.com.np`). Pushing to `master` publishes. Don't delete or rename `CNAME`.

`my_docs/` holds the owner's private source documents (CV). It is git-ignored: never commit it, link to it, or copy files from it into the site.

## Running locally

```
python -m http.server 8000
```

## Architecture

- `index.html` holds all content. Sections (`#top` hero, `#about`, `#research`, `#experience`, `#education` incl. certifications, `#skills`, `#contact`) are plain `<section>` elements; nav links in the header point at their IDs. Adding a section means adding a nav link too.
- `assets/css/style.css`: the only stylesheet. Colors are CSS custom properties on `:root`, with dark values duplicated under `@media (prefers-color-scheme: dark)` (guarded by `:root:not([data-theme="light"])`) and under `:root[data-theme="dark"]` — change both dark blocks together.
- `assets/js/main.js`: theme toggle (persists to localStorage), mobile nav, active-nav highlighting and `.reveal` scroll animations via IntersectionObserver. An inline script in `<head>` applies the saved theme and the `js` class before paint; `.reveal` elements are hidden only when `html.js` is present.
- Public contact info is email (`sandeshshrestha.work@gmail.com`), LinkedIn, GitHub and city only. Don't add the phone number.
