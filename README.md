# Townes J Brown-Tomas — Recruiter Landing Page

A lightweight, mobile-first static HTML/CSS landing page for a professional profile. It is designed to remain portable and can be hosted free with GitHub Pages.

## Publish or update with GitHub Pages

1. Open your repository: `https://github.com/townesbrownt/townesbrownt.github.io` (create it first if it does not exist; the repository name must be exactly `townesbrownt.github.io`).
2. Open the repository and choose **Add file → Upload files**.
3. Upload the updated `index.html` from this folder. If GitHub asks whether to replace the existing file, confirm the change.
4. Enter a commit message such as `Update mobile-first recruiter landing page` and select **Commit changes**.
5. If Pages is not configured yet: open **Settings → Pages**, choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then save.
6. Visit `https://townesbrownt.github.io/`. It may take a few minutes for the update to appear; refresh after deployment completes.

## Files to upload

- `index.html` (the page; the font is embedded, so there are no external assets)
- `townes-brown-tomas.vcf` (the "Save contact" button)
- `Townes-Brown-Tomas-Resume.pdf` (your resume; the filename must match exactly). To update it later, upload a new PDF with the same name.

## Design notes

- The hero is a CSS-drawn wafer in SiO2 interference colors; the same colors mark each project.
- The QR code in the hero is inline SVG pointing to `https://townesbrownt.github.io/` and shows on screens 860px wide and up.

- Single-file HTML and CSS: no build tools, JavaScript framework, subscription, or external assets required.
- Responsive layout: the project column and profile sidebar stack on narrow screens; buttons and links have touch-friendly sizing.
- Accessible structure: semantic sections, visible keyboard focus, and reduced-motion support.
- The cleanroom entry accurately describes thin-film characterization, process proposal development, and instructor-guided fabrication exposure.

## Before sharing publicly

- Verify the email address and all external links.
- Add a resume link only after uploading the current PDF to a stable public URL (or add the PDF to the repository and link it locally).
- Do not add an unverified Handshake profile URL.
- Keep a local backup of the site and resume. GitHub Pages is free for public repositories, but no provider can guarantee permanent service.
