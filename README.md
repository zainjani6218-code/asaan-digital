# Asaan Digital Tools V12 – Multi-Page Edition

This package restructures the supplied V12 source into a lightweight homepage and 24 dedicated, crawlable tool pages while retaining the V12 visual design and tool implementations.

## Main files
- `index.html` – homepage and tool directory
- `tools/` – 24 individual tool pages, each with its own title, description, canonical URL, structured data and server-rendered SEO copy
- `assets/css/site.css` – shared visual system
- `assets/css/hero-image.css` – embedded Founder/Hero photograph, loaded only on Home and About
- `assets/js/home.js` – smaller homepage runtime
- `assets/js/app.js` – full tool runtime, loaded on tool pages
- `about.html`, `contact.html`, `faq.html`, `privacy.html`, `terms.html`
- `favicon.svg`, `googlee2f3d6f2f1bfcd4e.html`, `sitemap.xml`, `robots.txt`
- `BUILD_QA_REPORT.txt` – build checks and unverified live tests

## Performance changes
- The homepage no longer loads QR, PDF, DOCX or OCR libraries.
- Tool dependencies are loaded only on the page that needs them.
- The homepage has a smaller runtime than individual tool pages.
- The large embedded hero photograph is separated from the CSS used by tool pages.

## Deployment
Upload the package contents to the repository root, preserving the `tools/` and `assets/` folders. Do not delete existing repository files that are not included in this package unless their replacement is present. Then test the live HTTPS site, Firebase sign-in, every tool, and the sitemap before considering the release production-ready.

## Important limitations
- Firebase project configuration is carried forward from V12. Live email/password and Google sign-in have not been authenticated in this build environment.
- Firestore security rules are not published or changed by this package.
- Premium checkout and subscription activation are not enabled.
- Background removal/changing may download a large AI model on first use.
- A sitemap does not guarantee indexing or ranking.
