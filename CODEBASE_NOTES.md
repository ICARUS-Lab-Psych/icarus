# Codebase Notes: ICARUS Lab Website

## Overview
- Static site built with Jekyll and the Lab Website Template.
- Content is mostly Markdown with Liquid includes, backed by YAML data files.
- GitHub Actions build and deploy to GitHub Pages; a separate pipeline refreshes citations.

## Project Layout
- `_config.yaml`: Site metadata, collections, default layouts, and plugin config.
- `_layouts/`: Page wrappers for default pages, member pages, and blog posts.
- `_includes/`: Reusable UI components (cards, citations, search, tags, header/footer).
- `_styles/`: SCSS partials and theme variables; auto-included via Liquid.
- `_scripts/`: Vanilla JS for search, tags, tooltips, anchors, and dark mode.
- `_data/`: Structured content for projects, citations, sources, and member roles.
- `_members/`: Collection for lab member profile pages.
- `_posts/`: Collection for blog posts/news entries.
- `blog/`, `projects/`, `research/`, `team/`, `contact/`: Top-level pages.
- `_cite/`: Python tooling to generate `_data/citations.yaml`.
- `.github/workflows/`: Build, preview, and automation workflows.
- `.docker/`: Local dev container to run Jekyll and citation refresh in watch mode.

## Jekyll Structure and Rendering Flow
- `default.html` is the base HTML shell and includes `head`, `header`, `content`, `footer`.
- `content.html` splits pages into sections using `<!-- section break -->` markers and
  allows section-specific background images and dark-mode flags.
- `member.html` composes a two-column layout with portrait and links on the left and
  Markdown content on the right; it also links to member-related searches.
- `post.html` adds post meta, tags, and navigation for `_posts` entries.

## UI Components (Liquid Includes)
- `list.html` is the main data-driven renderer; it pulls from `site.data` or collections
  and then renders a chosen component per item (cards, portraits, citations, excerpts).
- `card.html` renders projects/news items with optional tags and GitHub topic tags.
- `portrait.html` renders member tiles and resolves role icons via `_data/types.yaml`.
- `citation.html` renders bibliographic items and supports a "rich" view with images
  and buttons.
- `search-box.html`, `search-info.html`, and `tags.html` wire up the page-level search.
- `header.html` and `footer.html` use `_config.yaml` to set background imagery and
  social link buttons.

## Data and Collections
- `_members/` entries define `name`, `image`, `role`, and `links`; each is rendered
  as its own page and also in the team list.
- `_data/projects.yaml` powers the "News" page cards and supports `group` labels and
  tags.
- `_data/citations.yaml` is generated; the UI expects `title`, `authors`, `publisher`,
  `date`, `link`, `id`, and optional `image/tags/buttons`.
- `_data/orcid.yaml`, `_data/sources.yaml`, and related files are inputs to the
  citations pipeline.

## Client-Side Behavior (JS)
- `search.js` filters cards/citations/post excerpts by terms, phrases, and tags;
  it also updates the URL query string and highlights matches.
- `fetch-tags.js` pulls GitHub repository topics for tag rows marked with `data-repo`,
  then triggers a `tagsfetched` event used by other scripts.
- `tooltip.js` uses Tippy.js to show tooltips for any `data-tooltip` elements.
- `anchors.js` adds deep links to headings and offsets scrolling for the fixed header.
- `dark-mode.js` persists a light/dark toggle via `localStorage`.
- `site-search.js` performs a Google site search using the current domain.

## Styling System
- Theme variables are defined in `_styles/-theme.scss`; fonts are loaded dynamically
  using the `google_fonts` Liquid filter.
- Each component has its own SCSS partial; `styles.html` auto-includes all SCSS/CSS
  files in `_styles`.
- Dark mode is driven by the `data-dark` attribute on the root and section wrappers.

## Custom Liquid Filters (Ruby)
- `_plugins/array.rb`: List utilities (trim, filter blanks, carve long lists).
- `_plugins/file.rb`: File existence and file content helpers (used for inline SVG).
- `_plugins/hash.rb`: Hash defaults and key extraction.
- `_plugins/misc.rb`: Nil fallback, data filtering, and Google Fonts URL generation.
- `_plugins/regex.rb`: Regex scan/replace helpers used by `content.html`.

## Citations Pipeline
- `_cite/cite.py` aggregates sources from `_data/*` and runs Manubot to normalize
  citations into `_data/citations.yaml`.
- `_cite/plugins/*.py` fetch sources from ORCID, PubMed, Google Scholar, or static
  sources; results are merged by ID.
- `_cite/util.py` handles caching, data IO, and Manubot integration.

## Build and Deployment
- GitHub Actions builds the site with Jekyll and publishes to `gh-pages`.
- `update-citations.yaml` runs the citations pipeline and commits changes when
  `_data/citations.yaml` updates.
- `update-url.yaml` keeps `README.md` aligned with the Pages URL.
- `build-preview.yaml` and other workflow files support previews and scheduled tasks.

## Local Development
- `.docker/` provides a container that runs `jekyll serve` with live reload and
  re-runs the citations script on `_data` changes.
- Ruby dependencies are defined in `Gemfile`; Python deps in `_cite/requirements.txt`.
