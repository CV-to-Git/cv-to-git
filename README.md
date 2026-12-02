# CVtoGit academic template

A Jekyll site (no build step, works on GitHub Pages) that reads everything from `_data/resume.json`.

**Change the design:** set `meta.cvtogit.theme` in `_data/resume.json` to one of `classic`, `ivory`, `sidebar`, `signal`, `market`.
**Photo:** put an image in `assets/` and set `basics.image` to its path (square or portrait, at least 600 px wide). If empty, no photo is shown.
**Sections:** `meta.cvtogit.sectionOrder` sets the order, `hiddenSections` hides sections, `showEmail` and `showBadge` toggle the email link and the footer.

Each design is one small file in `assets/css/themes/`. The HTML is shared, so content never changes when you switch.
