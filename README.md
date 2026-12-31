# PHALINX — Information Website 8.0 | Editorial Studio Redesign

## Design update
Full visual rebuild inspired by modern product-studio sites (Ramotion-style): white canvas, oversized tight grotesk headlines (Inter Tight), large rounded photo cards, a scrolling keyword marquee, numbered principle stats, a dark services list with image thumbnails, soft-grey pricing cards with a dark featured tier, hover-flip process cards, and a dark footer with an oversized wordmark. The peach Phalinx monogram is kept as the accent color. Sections fade up on scroll (disabled for reduced-motion users).

## Light / dark mode
The site follows the visitor's system setting. A sun/moon button in the header switches modes, and the choice is remembered in that browser (`localStorage` key `phalinx-theme`). Colors live as CSS variables at the top of `styles.css`: the light values in `:root`, the dark values in the `[data-theme="dark"]` block and its matching `prefers-color-scheme` block. Change both dark blocks together.

## Photography
Section imagery is hotlinked from Unsplash (images.unsplash.com) under the Unsplash License. The hero photo is the exception: it is self-hosted in `assets/img/` (WebP, 640–2000 px) so the first screen loads faster on phones. Every photo has a `srcset`, so phones download a small version and desktops a large one. If any photo fails to load, its frame falls back to a neutral tone. To swap a photo, change its photo ID in the `src`, `srcset` (and, for the hero, the `<link rel="preload">` in `<head>`).

## Performance, SEO and accessibility
- Fonts (Inter Tight, Inter) are self-hosted in `assets/fonts/` under the SIL Open Font License; the two above-the-fold weights are preloaded.
- `netlify.toml` caches fonts for a year and images for a week, and sets security headers.
- `robots.txt`, `sitemap.xml`, a branded `404.html`, an Apple touch icon and schema.org business data (JSON-LD in `index.html`) are included. Update `<lastmod>` in `sitemap.xml` after big content changes.
- Text colors meet WCAG AA contrast in both themes. Keep `--muted` for small text and `--muted-display` for the grey half of large headings.
- Lighthouse (Nov 30, 2026): mobile 95 / 100 / 100 / 100, desktop 100 / 100 / 100 / 100 (performance / accessibility / best practices / SEO).

## Services (proposed launch prices)
- Brand Foundations — from $850
- Website Launch — from $1,850
- Brand + Web Sprint — from $2,500
- A phased-engagement route with proposed $200 phase-two credit (terms and scope subject to confirmation), plus smaller custom-scope inquiries.

## Inquiry interactions
All links to the inquiry experience launch the same modal form, EXCEPT the header “Start a Conversation” link, which scrolls down to the on-page inquiry section. Package buttons preselect their service. The modal keeps user-entered content when closed and reopened, and supports Escape, close button, outside click, and mobile scrolling.

## Payments
The page illustrates paying in full or 50%/25%/25% at project milestones. Payments are taken by Stripe invoices sent after a proposal is signed (one invoice for pay-in-full, or one per milestone); there is no checkout on the site, and it does not offer a loan or subscription. Before launch, enable card and US bank account (ACH) payments for invoices in Stripe settings. A payment preference field is included in the form.

## Deployment
Production domain: **https://phalinx.space** (canonical and social-preview URLs point here). The `main` branch deploys to production on Netlify.

This is a static site ready to configure and deploy using Netlify Forms. It is **not live** and the inquiry form is **not yet receiving clients**. Before publishing, approve pricing, service scope, phase-two credit, payment terms, privacy and legal policies. Deploy the extracted folder, configure form submission notifications, then run a real end-to-end test.

## Files
`index.html`, `styles.css`, `main.js`, `thank-you.html`, `netlify.toml`, `favicon.png`, `assets/`.
