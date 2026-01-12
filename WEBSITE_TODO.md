# Website Revamp TODO (Comprehensive)

## 1) Accurate Content (Core Narrative)
- Rewrite `index.md` to reflect current research themes, methods, and impact.
- Confirm and update lab name, subtitle, and description in `_config.yaml`.
- Replace placeholder copy and imagery on `contact/index.md` with real contact info and location.
- Audit `team/index.md` and `_members/*.md` for current roles, bios, photos, and links.

## 2) Publications That Auto-Update (ORCID + Google Scholar)
- Decide the authoritative identifier for each person (ORCID strongly preferred).
- Populate `_data/orcid.yaml` with each lab member’s ORCID.
- Add `_data/sources.yaml` entries for missing items that ORCID doesn’t return.
- (Optional) Add `_data/google-scholar.yaml` entries for members without ORCID.
- Run `_cite/cite.py` and verify `_data/citations.yaml` generates correctly.
- Update `research/index.md` to highlight key publications and confirm rendering.
- Ensure the GitHub Actions workflow `update-citations.yaml` is enabled and scheduled.

## 3) Collaborations and Projects
- Refresh `_data/projects.yaml` with active projects and collaborations (titles, people, links).
- Decide how collaborations should surface: new page, homepage section, or project cards.
- Add collaborator tags or a “partners” section (institutions, labs, funders).
- Ensure each project lists an owner, status, and updated description.

## 4) News/Blog and Announcements
- Audit `blog/index.md` and `_posts/` to remove stale items or convert to current news.
- Establish a simple posting workflow for announcements (e.g., monthly update).

## 5) Visuals and Branding
- Replace placeholder images (`images/photo.jpg`, old header/footer backgrounds).
- Add/refresh lab logo (`images/logo.svg` preferred for header).
- Standardize portrait sizes/aspect ratios and update missing photos.

## 6) Navigation + Information Architecture
- Confirm nav order/labels and page titles for `team/`, `blog/`, `research/`, `projects/`, `contact/`.
- Align tooltips and section headings with updated terminology.

## 7) Validation and Cleanup
- Remove obsolete pages, drafts, and unused assets.
- Check for broken links across members, projects, citations, and social buttons.
- Verify search and tag filtering still work after content updates.

## 8) Optional Enhancements (If Time)
- Add a “Collaborations” page with partner highlights and joint projects.
- Add a “Join the Lab” section (open roles, how to apply, supervision info).
- Add funding/affiliations section (grants, institutions, collaborators).
