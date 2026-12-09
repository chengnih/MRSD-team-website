# CMU MRSD Team Website

Project website for Ego2WholeBody, CMU MRSD Team H. The site follows the MRSD website structure, with one page per section.

## Structure

- `index.html` — System Summary: hero, problem description, and use case
- `system-design.html` — System Design
- `system-implementation.html` — System Implementation
- `system-performance.html` — System Performance
- `project-management.html` — Project Management
- `media.html` — Media (photos, videos, poster)
- `team.html` — Team: technical areas and member profiles
- `documents.html` — Documents (link to the shared Google Drive lab workbook)
- `styles.css` — responsive visual system and component styles
- `script.js` — mobile navigation and member-card reveal
- `assets/` — hero photo, sponsor logos, report figures, and team photos
- `.nojekyll` — serves the static files directly on GitHub Pages

Every page carries the same header navigation and footer. When adding or renaming a page, update the navigation in all eight HTML files and mark the current page's link with `class="active" aria-current="page"`.

## Updating profiles

Member content is in the `#members` section of `team.html`, ordered alphabetically by last name. Each profile is an `<article class="member-card">` containing the member's photo, background, strengths, experience, project interests, and available links. Omit missing fields rather than guessing.

To add a public profile photo, place an optimized JPG or WebP in `assets/team/` and replace the member's initials block with:

```html
<img class="member-photo" src="assets/team/member-name.jpg" alt="Member Name" loading="lazy">
```

Use a portrait image of at least 600 px on its shortest side and keep files below roughly 300 KB when practical.

## Local testing

From the repository root:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Test at narrow and wide viewport sizes, navigate by keyboard, and verify every external link before publishing.

## GitHub Pages

Pages deploys directly from the `main` branch and repository root. The production URL is:

https://chengnih.github.io/MRSD-team-website/

All local references are relative (`styles.css`, `script.js`, `assets/...`) so the site works beneath the `/MRSD-team-website/` project path. Avoid root-relative paths beginning with `/`, which point at the account-level domain root and commonly break project Pages sites.
