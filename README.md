# Ayan Sayani — personal academic website

A simple, fully static site for GitHub Pages. No React, Quarto, npm, or build process required.

## Pages

- `index.html` — homepage and short introduction
- `research.html` — selected research and projects
- `cv.html` — complete online curriculum vitae, with a print / Save as PDF button
- `ayan_sayani_cv.pdf` — ready-to-download, three-page printable CV
- `assets/style.css` — design, typography, and mobile/print layout
- `assets/network-art.svg` — original decorative network graphic
- `papers/vendor-competition-norms-pilot.pdf` — linked research brief
- `papers/ipv-norms-poster.pdf` — IPV norms research poster
- `assets/ayan-headshot.jpg` — academic headshot

## Publish on GitHub Pages

1. Sign in to GitHub. Create a **public repository** with the exact name `YOURUSERNAME.github.io` (replace `YOURUSERNAME` with your GitHub username).
2. Download and unzip the provided site ZIP. Upload the **contents** of the unzipped folder to the repository's root (not the ZIP itself and not a nested parent folder).
3. Commit the files to the repository's `main` branch.
4. Under **Settings → Pages**, choose **Deploy from a branch**, `main`, `/ (root)`, and Save.
5. Visit `https://YOURUSERNAME.github.io/` once GitHub Pages has published the site.

For a project repository with a different name, the site also works under `https://YOURUSERNAME.github.io/REPO/` because all internal links are relative.

## Edit your site

Open the relevant HTML file on GitHub and click the pencil icon to edit it. There is no code build step. Adjust colors and fonts in `assets/style.css`.

- Update research titles and summaries in `research.html`.
- Update dates, appointments, and education in `cv.html`.
- The **Print / Save as PDF** button on your CV page uses the browser's print dialog and generates a printable CV. The included `ayan_sayani_cv.pdf` is a static snapshot; **regenerate it after editing your CV**, or remove the PDF download link if you prefer the always-current print button.
- To update the portrait, replace `assets/ayan-headshot.jpg` and adjust its aspect ratio in `assets/style.css` if needed.

## Before publishing

Please review each entry, date, organization, and status. This is a public site and includes your university email address, but intentionally omits your phone number, GPA, unpublished private data, and any claim of peer-reviewed publications. The project summaries are intentionally concise and conservatively worded.

The design is an original academic-style template inspired by clean faculty websites, not a copy of another scholar's code or visual assets.
