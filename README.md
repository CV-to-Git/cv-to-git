# cvtogit academic template

A fast, text-first academic website for GitHub Pages. All content lives in one file: `_data/resume.json`.

## Publish it
1. Create a repo from this template (or fork it).
2. Settings > Pages > Deploy from branch > `main` / root.
3. Edit `_data/resume.json` and commit. The site rebuilds in about a minute.

## What you can change in resume.json
- `basics`: name, label, affiliation, summary, email, `cvUrl`, profile links.
- `research.featured`: your job market paper or flagship paper (title, abstract, links).
- `research.papers`: other papers. `status` is free text (Published, Under review, Working paper, Work in progress).
- `education`, `teaching`, `awards`, `talks`, `references`.
- `meta.cvtogit.sectionOrder`: order of sections on the page.
- `meta.cvtogit.hiddenSections`: sections that exist in the data but are not shown (references are hidden by default).
- `meta.cvtogit.showEmail`: show or hide the email link.
- `meta.cvtogit.showBadge`: show or hide the "Built with cvtogit" footer.

Empty sections are not rendered. To add a CV PDF, put it in `assets/` and set `cvUrl` to `assets/cv.pdf`.

## Notes
- All text is HTML-escaped when rendered.
- No external fonts, scripts or trackers.
