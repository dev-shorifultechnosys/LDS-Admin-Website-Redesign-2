# LDS Admin — Production-ready static website package

This package contains a clean static website for LDS Admin built with plain HTML, CSS and JavaScript. It uses the six supplied illustrations as page-specific hero visuals.

## Pages

- `index.html` — Czech Platform/Home page
- `features.html` — Czech Features page
- `gis.html` — Czech GIS page
- `integrations.html` — Czech Integrations page
- `audience.html` — Czech Who it is for page
- `contact.html` — Czech Contact page
- `privacy.html`, `terms.html`, `404.html`
- `en/` — English versions of all public and legal pages

## Technical coverage

- Clean HTML/CSS/JavaScript, no framework
- Responsive desktop/tablet/mobile layout
- AVIF/WebP/PNG image sets with explicit width/height
- `/` and `/en/` bilingual URL strategy
- Header language switcher with localStorage persistence and current hash preservation
- Login CTA points to `https://main.ldsadmin.cz`
- Contact form posts JSON to `/api/contact`
- Semantic HTML with exactly one H1 per page
- Canonical, hreflang, Open Graph and Twitter Card metadata
- JSON-LD Organization, WebSite, WebPage, SoftwareApplication, BreadcrumbList, and FAQPage on homepage
- `sitemap.xml` with language alternates
- `robots.txt` referencing sitemap
- Custom 404 page
- GTM placeholder with Consent Mode v2 default denied
- dataLayer events for CTA clicks, form submit, language switch, email click, phone click readiness, scroll milestones and consent update
- IIS `web.config` included

## Before production

1. Replace `GTM-XXXXXXX` with the real Google Tag Manager container ID in all HTML files.
2. Confirm the final `/api/contact` payload and authentication requirements with the existing API.
3. Review GDPR/privacy and terms pages with the client/legal owner.
4. Deploy to staging and run PageSpeed Insights, Rich Results Test, Search Console inspection and Tag Assistant.
5. Submit `sitemap.xml` after domain verification.

## Local preview

Open `index.html` directly in a browser, or serve the folder through a local static server:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080/`.

When opened from `file://`, the contact form simulates a success state so local preview does not fail without the API.


## Brand assets

- `assets/img/logo-mark.png` uses the client-provided LDS Admin icon.
- `assets/img/logo.png` uses the client-provided LDS Admin wordmark/logo.
- HTML pages reference the PNG logo assets directly for consistent branding across header, footer and favicon.

- The LDS Admin wordmark text next to the logo mark has been updated to the brand blue color for better visual consistency.
