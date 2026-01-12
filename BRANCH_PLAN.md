# Branch Plan + Checklists

This plan breaks the revamp into focused branches that merge sequentially.

## `revamp-1-core-content`
Goal: Accurate content and people info.

Checklist
- Update lab name/subtitle/description in `_config.yaml`.
- Rewrite the lab overview in `index.md`.
- Replace placeholder content in `contact/index.md` (address, email, map link, images).
- Audit `team/index.md` for accurate copy and section structure.
- Update `_members/*.md` bios, roles, photos, and links.

Step-by-step
1) Gather authoritative content (lab name/subtitle/description, homepage narrative, contact details, roster, bios, links, photos).
2) Update `_config.yaml` with the confirmed lab name/subtitle/description.
3) Rewrite the homepage narrative in `index.md` while preserving the existing section/feature include structure.
4) Replace placeholder content in `contact/index.md` (real address, email, map link, and images); remove or replace lorem ipsum columns.
5) Audit `team/index.md` intro copy and whether the "Temporary members" section should remain; adjust structure as needed.
6) Update `_members/*.md` and `_temp.members/*.md` entries: roles, bios, links (email/ORCID/Google Scholar), and image filenames.
7) Remove unused or empty member stubs (e.g., `_members/new-file/john-doe.md`) if they are not needed.
8) Consistency pass: confirm role labels match list filters, images exist, and bios reflect current status.

Deliverables
- Updated homepage narrative.
- Accurate contact and team pages.
- Member profiles current and complete.

## `revamp-2-publications-pipeline`
Goal: Auto-updating publications tied to ORCID/Google Scholar.

Checklist
- Populate `_data/orcid.yaml` with each member’s ORCID.
- Add missing publications to `_data/sources.yaml` (manual fallback).
- Add `_data/google-scholar.yaml` entries if needed.
- Run `_cite/cite.py` and confirm `_data/citations.yaml` updates.
- Update `research/index.md` highlight(s) and ensure rendering works.
- Confirm `.github/workflows/update-citations.yaml` is enabled/scheduled.

Deliverables
- Citations auto-generate from ORCID/Google Scholar.
- Research page shows updated highlights and citations.

## `revamp-3-collab-projects`
Goal: Current collaborations and projects.

Checklist
- Replace project entries in `_data/projects.yaml` with active projects.
- Add collaborator names/institutions to project subtitles/descriptions.
- Decide placement: projects page only vs homepage section.
- Update `projects/index.md` copy and sections if needed.
- Add tags for collaborations (e.g., "collaboration", "partner-lab").

Deliverables
- Projects list reflects current work and collaborations.
- Collaboration visibility is clear and consistent.

## `revamp-4-news-posts`
Goal: Clean and current announcements/news.

Checklist
- Audit `_posts/*` for stale content; remove or update.
- Ensure `blog/index.md` title/intro matches intended use (news vs blog).
- Create a baseline post template (optional) for future updates.

Deliverables
- News/posts section reflects current activity or is intentionally minimal.

## `revamp-5-visuals-branding`
Goal: Replace placeholders and unify imagery.

Checklist
- Replace header/footer backgrounds in `_config.yaml`.
- Add/refresh `images/logo.svg` and any page-specific hero images.
- Replace placeholder `images/photo.jpg` in cards and projects.
- Standardize member portrait sizes and update missing photos.

Deliverables
- Updated branding visuals and consistent imagery.

## `revamp-6-nav-ia`
Goal: Navigation and page labels match new content.

Checklist
- Confirm nav order, titles, and tooltips in page front matter.
- Align page headings and section titles to updated terminology.
- Verify links in header/footer still make sense.

Deliverables
- Navigation reflects updated structure and naming.

## `revamp-7-cleanup`
Goal: Final cleanup and validation.

Checklist
- Remove obsolete pages, drafts, and unused assets.
- Check for broken links in members/projects/citations/socials.
- Verify search and tag filtering after content updates.

Deliverables
- Clean, consistent site with no stale artifacts.

## `revamp-8-enhancements` (Optional)
Goal: Extra improvements if time allows.

Checklist
- Add a “Collaborations” page or section.
- Add a “Join the Lab” section with roles/how to apply.
- Add funding/affiliations section (grants, institutions, collaborators).

Deliverables
- Expanded site content where useful.

## Merge Order
`revamp-1-core-content` → `revamp-2-publications-pipeline` → `revamp-3-collab-projects`
→ `revamp-4-news-posts` → `revamp-5-visuals-branding` → `revamp-6-nav-ia`
→ `revamp-7-cleanup` → `revamp-8-enhancements`
