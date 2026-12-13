# CVtoGit academic template

This repository is your academic website. It is a Jekyll site that works on GitHub Pages with no build step, and it reads everything from one file: `_data/resume.json`. The site keeps working whether or not CVtoGit is still running. If the CVtoGit editor ever closes, nothing here changes: you keep editing `_data/resume.json` as described below.

## Edit your site by hand (no CVtoGit needed)

1. In this repository on GitHub, open `_data/resume.json`.
2. Click the pencil icon (**Edit this file**).
3. Change the text between the quotation marks. Keep the punctuation (quotes, commas, brackets) exactly as it is.
4. Click **Commit changes**. GitHub rebuilds the site; the update is live in about a minute (refresh with Ctrl+Shift+R).

If the site stops updating after an edit, the file probably has a typo, usually a missing comma or quotation mark. Paste the file into a JSON validator (search for "JSON validator") to find the line, or open the **Actions** tab to see the build error. You can always restore an earlier version from the file's **History**.

## What is in `_data/resume.json`

* `basics`: name, label, affiliation, email, location, summary, `image` (photo path), `cvUrl` (link to your CV PDF) and `profiles` (links such as Google Scholar, SSRN, ORCID).
* `research`: `interests`, one `featured` paper (for example a job market paper) and a list of `papers`, each with title, status, venue, year, coauthors, abstract and links.
* `education`, `teaching`, `awards`, `talks`, `references`: lists. Copy an existing entry, paste it after a comma and edit it to add another.
* `extra`: your own sections, for anything your CV has that the lists above do not cover (for example Professional experience, Service or Languages). Each one looks like `{"id": "x1", "title": "Languages", "items": [{"title": "English (native)", "detail": "", "date": ""}]}`: `title` is the section heading, and every item has a main line (`title`), an optional second line (`detail`) and an optional `date`. Give each section an id of the form `x1`, `x2`, ... and add that id to `sectionOrder` to place it on the page.
* `meta.cvtogit`: settings for the site (below).

## Settings (`meta.cvtogit`)

* **Design:** set `theme` to `classic`, `ivory`, `sidebar`, `signal` or `market`. The content never changes when you switch.
* **Sections:** `sectionOrder` sets the order, and `hiddenSections` hides sections (for example `["references"]`).
* **Link style:** `linkStyle` set to `"icons"` shows your CV, email and profile links as round icons instead of text buttons (hover to see the name). Leave it out for buttons. Icons exist for Google Scholar, SSRN, ORCID, LinkedIn, GitHub, X, ResearchGate, Bluesky, YouTube, Pinterest and Academia.edu; other links get a generic link icon.
* **Email:** `showEmail` (`true` or `false`) shows or hides your email link.
* **Palette:** optional. Add `"palette": "ocean"` to `meta.cvtogit` to recolour the whole design. Palettes: `ocean`, `plum`, `ember`, `forest`, `graphite` (Classic has no `forest`; Ivory still renders `ember` if a site already uses it, but it is no longer offered because it is too close to Ivory's own colour). Leave it out for the design's original colours.
* **Links:** every link in your data (CV, profiles, paper links) is shown only if it starts with `http://`, `https://` or `mailto:`, or is a plain path inside your site such as `files/cv.pdf`. Anything else (for example `tel:` or `javascript:`) is left out of the page.
* **Sharing, search and print:** the page carries the tags that give a link preview (name, title, photo) when shared, and basic structured data for search engines. The photo is used in the preview only if it is a jpg, png, webp or gif file. Printing the page (Ctrl+P) gives a plain black-on-white CV with the abstracts open and the web addresses written out after the links. A "Skip to content" link appears for keyboard users.
* **Footer link:** `showBadge` shows or hides the small "Built with CVtoGit" link. It is on by default and we would appreciate you keeping it.

## Photo and CV file

* **Language:** optional. Add `"lang": "es"` to `meta.cvtogit` to set the language of the fixed words on your site (section titles, buttons, the footer). Supported: `en` (English, the default), `es`, `pt`, `fr`, `de`, `it`. Your own text is always shown exactly as you wrote it.
* **Photo:** upload an image to `assets/` (**Add file** > **Upload files**) and set `basics.image` to its path, for example `assets/photo.jpg`. Square or portrait, at least 600 px wide. Leave it empty for no photo.
* **CV PDF:** upload your PDF to a `files/` folder and set `basics.cvUrl` to `files/cv.pdf` (or your file name). The same works for paper links, for example `files/paper.pdf`.

## Your own domain

GitHub Pages supports custom domains. In this repository open **Settings** > **Pages** and enter your domain under **Custom domain**.

## Other files

`index.html` and `assets/` hold the page structure and designs. You do not need to touch them. Each design is one small file in `assets/css/themes/`.
