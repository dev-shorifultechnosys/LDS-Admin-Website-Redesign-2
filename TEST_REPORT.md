# LDS Admin acceptance test notes

Automated local checks included in this package:

- HTML files contain exactly one `<h1>` per page.
- Internal static links and referenced CSS/JS/image assets resolve inside the package.
- Hero images include width/height, AVIF/WebP sources, and PNG fallback.
- Contact form posts to `/api/contact`.
- Login CTAs point to `https://main.ldsadmin.cz`.
- Czech and English pages include canonical and hreflang pairs.
- `robots.txt`, `sitemap.xml`, `DATA_LAYER.md`, `README.md`, and `web.config` are included.
- Client-provided logo assets are integrated as `assets/img/logo-mark.png` and `assets/img/logo.png`, with the LDS Admin wordmark updated to the website brand blue color.

Notes on browser acceptance:

- The package is built with clean HTML, CSS and JavaScript and targets the latest Chrome, Edge, Firefox, Safari, mobile Chrome and mobile Safari.
- In this offline delivery environment, a full live cross-browser acceptance run cannot be completed because network/browser automation is restricted.
- No known static defects remain in the packaged files after automated validation.

Manual production checks still required after deployment:

- Replace `GTM-XXXXXXX` and verify GTM/GA4/Google Ads in Tag Assistant.
- Verify `/api/contact` email delivery end-to-end on staging/production.
- Run PageSpeed Insights against the live URL.
- Run Rich Results Test and Search Console inspection.
- Test latest Chrome, Edge, Firefox, Safari, mobile Chrome, and mobile Safari on real devices or BrowserStack.
