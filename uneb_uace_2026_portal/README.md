# UNEB UACE 2026 Candidate Support Portal — Prototype

## Files
- `index.html` — home page
- `timetable.html` — illustrative timetable
- `helpdesk.html` — enquiry form
- `exam-rules.html` — additional information page
- `styles.css` — shared stylesheet

## Run locally
Open `index.html` in a web browser. All pages are static and share `styles.css`.

## Important prototype limitations
1. The timetable entries are fictional examples for demonstrating HTML tables. They are NOT an official UNEB timetable. Replace them with verified UNEB data before publication.
2. The contact email and telephone are placeholders. Confirm and insert authorised contact details before publication.
3. The Help Desk form currently demonstrates browser-side validation only. It does not deliver messages. Configure a secure server-side form endpoint, spam protection, privacy notice and data-retention process before public use.
4. The index-number pattern is documented in an HTML comment in `helpdesk.html`: `U` + six digits + `/` + three digits (example `U123456/001`). Confirm the real current UNEB format before production.

## Free deployment using GitHub Pages
1. Create or sign in to a GitHub account at https://github.com/.
2. Select **New repository**, name it `uneb-uace-2026-portal`, and choose **Public**.
3. Upload all six project files (the five HTML/CSS files plus this README) to the repository's root folder; commit the changes.
4. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment to complete. The live address will normally be `https://YOUR-USERNAME.github.io/uneb-uace-2026-portal/`.
7. Open the URL and test all four pages and the navigation links.

The live URL cannot be known until you create the repository under your own GitHub username. Capture your own screenshots at each stage: (a) GitHub sign-up/account creation confirmation, (b) signed-in dashboard, (c) new repository form, (d) repository containing uploaded files, (e) Pages settings showing branch/folder, (f) deployment success/environment page, and (g) the live site in a browser. Do not include passwords, recovery codes or other private account information in screenshots.

## Platform choice (under 150 words)
GitHub Pages is suitable for this prototype because it offers free static website hosting, works directly with HTML and CSS files, and can publish a site from a repository without managing a server. Version control also makes it easier to track changes, restore earlier versions and collaborate with other developers. It is appropriate for a small information portal that does not yet require a database or server-side processing. However, the current enquiry form needs a secure backend or approved form-processing service before it can receive real submissions. The timetable and contact details must also be verified by UNEB before public release.

## Two SLA items for paid hosting
1. **Availability commitment:** specify a monthly uptime target (for example, 99.9%), measurement method, planned maintenance windows and service credits for missed targets.
2. **Support and incident response:** define severity levels, response and restoration targets, escalation contacts, and communication requirements for outages or security incidents.
