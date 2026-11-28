# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Static, single-page portfolio/landing site for Aindev (Guillaume Gemelas, web developer and drone videographer in the Ain, France), styled after the Netflix home screen. Deployed on Netlify at https://aindev-web.fr/. The site, its copy, and its code comments are in French (`<html lang="fr">`); keep new user-facing text in French.

## Commands

- No build, lint, or test tooling exists: no `package.json`, no `netlify.toml`, no test files. Do not look for or invent npm scripts.
- To preview locally, serve the folder with any static server from the repo root (for example `python3 -m http.server`) and open `index.html`.
- The contact form relies on Netlify Forms, so submissions only work on the deployed site, not in a local preview.

## Architecture

Three source files do all the work:

- **`index.html`** holds the whole page and all content. Sections are stacked in this order: a profile gate (`#profile-gate`, a "who's watching" screen) and loader (`#nf-loader-gate`), then a hero (`#billboard-top`), then Netflix-style rows (`#row-web`, `#row-prestations`, `#row-drone`, `#row-guides`, `#row-reviews`), then the contact form (`#contact-section`). Project cards, services, and reviews are hard-coded HTML cards, and their details are stored in `data-*` attributes (`data-title`, `data-desc`, `data-client`, `data-tech`, `data-cat`, `data-video`, `data-cover`, `data-link`, `data-index`, `data-target`) that `app.js` reads when a card is opened. Adding or editing a project therefore means editing both the card markup and its `data-*` values, not a data file.
- **`app.js`** is one plain-script file (loaded with `defer`) with no modules, no framework, and no dependencies. It is split into numbered sections marked by `// N.` banner comments:
  1. A universal video embed builder that routes numeric or Vimeo sources to a Vimeo player and everything else to a YouTube embed.
  2. Carousels and the profile selector (`selectProfile` copies the chosen avatar into the loader, form, drawer, and header).
  3. Modals: project and service details (`openProjectModalFromDOM`, `openServiceModalFromDOM`, `openModalDetails`) and the episode list.
  4. The drone episodes player modal, separate from the generic modal.
  5. The top nav: a sliding "pill" indicator, scroll-spy over `scrollableSections`, and the scroll lock.
  6. The mobile "Explorer" menu.
  7. The client review modal.
  8. Smooth scrolling to anchors (with an iOS Safari workaround).
  9. The contact form: it POSTs URL-encoded data to `/` and shows a toast.
- **`style.css`** defines the theme as CSS custom properties in `:root` (`--aindev-blue`, `--aindev-cyan`, `--nf-black`, `--nf-dark`, `--nf-card`, `--nf-gray`, `--nf-white`, `--font-main`). It is organized into commented blocks, and responsive rules sit at the bottom, with breakpoints at 960px, 768px, and 580px.

Behaviour that spans files: the modals in `app.js` are filled from the `data-*` attributes on the cards in `index.html`, and the nav scroll-spy depends on the section IDs in `index.html` matching the `scrollableSections` list in `app.js`. Renaming a section ID or a `data-*` attribute requires updating both files.

## Guides (SEO articles)

- `/guides/` holds standalone article pages. They reuse `../style.css` (the `.guide-*` block at the end of it) and do not load `app.js`. Start new articles from `guides/_template.html`, replace every `{{PLACEHOLDER}}`, and keep the CTA block that links to `../index.html#contact-section`.
- The home page lists them in the `#row-guides` carousel, using real `<a href="/guides/...">` cards (not the modal cards). `#row-guides` is listed in `scrollableSections` in `app.js` (between `#row-drone` and `#row-reviews`) and has a "Guides" link in both the desktop and mobile menus.
- For each new article: add a card to `#track-guides` and a `<url>` entry to `sitemap.xml`. Never add `_template.html` to the sitemap.
- `body` sets `user-select: none` globally; `.guide-article` re-enables text selection, so keep that class on the reading area.

## Deployment and forms

- The contact form is a Netlify Form: `data-netlify="true"`, a `name="contact-aindev"` attribute, a hidden `form-name` field, and a honeypot field (`bot-field`). Netlify only detects a form if it is present in the static HTML, so keep those attributes when editing the form.
- `_headers` (Netlify header rules) is present at the root. It is not covered in this document because its contents were not checked.
- SEO metadata is duplicated by hand: the canonical URL, Open Graph tags, and JSON-LD block in `index.html`, plus `sitemap.xml` and `robots.txt`. If the domain or a page URL changes, update all of them together.
- Some images are duplicated in several formats (`.png`, `.jpg`, `.webp`, and `-mac` variants). Check which file is referenced before deleting any of them.
