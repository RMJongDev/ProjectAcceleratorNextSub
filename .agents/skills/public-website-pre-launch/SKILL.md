---
name: public-website-pre-launch
description: Audit and prepare a public-facing website for launch across search visibility, conversion, accessibility, analytics, privacy, performance, reliability, and mobile UX. Use before launching or relaunching a public marketing, content, local-business, or lead-generation website, or when asked for a pre-launch checklist, SEO launch check, launch-readiness review, or go-live audit. Do not use for private/internal applications without public pages.
---

# Public Website Pre-launch

Make the production candidate findable, usable, measurable, trustworthy, and safe to launch. Evaluate every applicable check below and do not call the website launch-ready while a launch blocker remains unresolved.

## Operating rules

- Inspect the actual production candidate and configured production domain whenever access is available. Do not infer a pass from source code alone when runtime verification is possible.
- For audit-only requests, report findings without making changes. For implementation requests, fix in-scope issues and verify the result.
- Never create external accounts, properties, DNS records, consent configurations, or deployments without authorization. Record those items as blocked with a clear owner and next action.
- Treat every check as `PASS`, `FAIL`, `BLOCKED`, or `N/A`. `N/A` requires a short reason; missing access is `BLOCKED`, not `PASS`.
- Support each `PASS` or `FAIL` with concise evidence such as a tested URL, response code, screenshot, report result, or observed behavior.
- Separate universal checks from conditional features. A map, phone CTA, email capture, FAQ, thank-you page, or local schema is required only when it supports the site's real audience and conversion path.
- Use current primary documentation when thresholds, platform behavior, privacy requirements, or search-engine features may have changed. Do not promise rankings or rich-result eligibility.

## Severity and launch decision

- `BLOCKER`: The site must not launch with this issue. Examples include accidental `noindex`, a broken primary conversion path, unavailable core pages, invalid HTTPS, exposed secrets, analytics firing contrary to the configured consent choice, or unusable mobile navigation.
- `MAJOR`: Fix before launch unless the owner explicitly accepts and records the risk. Examples include missing titles, serious accessibility failures, wrong canonicals, broken internal links, or poor performance on a key landing page.
- `MINOR`: May follow shortly after launch when it does not undermine findability, trust, measurement, accessibility, or the main journey.

Report a final decision as `GO`, `CONDITIONAL GO`, or `NO-GO`, followed by unresolved blockers, owners, and the exact retest needed.

## 1. Scope and page purpose

- [ ] Confirm the production domain, canonical domain variant, supported languages, target locations, intended launch date, and responsible owner.
- [ ] Inventory all public routes, important assets, forms, integrations, and redirects.
- [ ] Identify the primary audience, search intent, page purpose, and desired conversion for each important page.
- [ ] Give every key marketing or landing page a clear primary CTA; place it early enough that users understand the next step without unnecessary scrolling.
- [ ] Confirm that claims, offers, response-time promises, testimonials, reviews, cases, team details, and contact information are accurate and approved.
- [ ] Remove placeholder copy, test content, dead navigation items, unused components, draft pages, and lorem ipsum.

## 2. Content, navigation, and conversion

- [ ] Give every indexable page a unique, concise, descriptive `<title>` and useful meta description.
- [ ] Use one clear page topic, a meaningful main heading, and a logical heading hierarchy.
- [ ] Use descriptive URLs and link text; avoid opaque IDs or vague links such as “click here” where a clearer label fits.
- [ ] Add useful internal links between related pages and ensure every important page is reachable through crawlable links.
- [ ] Verify the header, mobile menu, breadcrumbs where useful, footer, logo-to-home link, and all primary and secondary CTAs.
- [ ] Check that the copyright year and company details are current and consistent.
- [ ] Include genuine trust evidence where relevant: case studies, customer results, reviews, team photography, credentials, process, guarantees, or a support/response-time commitment that can be honored.
- [ ] Add FAQs only when they answer real customer questions. Do not add filler or assume FAQ structured data will produce a rich result.
- [ ] For lead-generation sites, confirm an appropriate capture path such as a contact form, booking action, phone/email CTA, or email signup. Do not force email capture when it does not serve the site goal.

## 3. Crawlability, indexing, and search appearance

- [ ] Serve the canonical production domain over valid HTTPS and permanently redirect alternate domain/protocol variants to it without chains or loops.
- [ ] Confirm that production pages intended for search return `200`, are anonymously accessible, and are not blocked by authentication, `robots.txt`, `noindex`, or an `X-Robots-Tag`.
- [ ] Keep previews and staging environments out of search through authentication where practical or deliberate indexing controls. Verify that staging controls are not present on production.
- [ ] Provide a valid `robots.txt` at the site root and reference the sitemap. Do not use `robots.txt` as the only method for removing a URL from an index.
- [ ] Generate a current XML sitemap containing only absolute, canonical, indexable `200` URLs. Exclude redirects, errors, duplicates, private routes, and `noindex` pages.
- [ ] Add a correct self-referencing canonical to each indexable page and keep canonicals, redirects, internal links, and the sitemap consistent.
- [ ] Submit or hand off submission of the sitemap to Google Search Console and Bing Webmaster Tools. Verify ownership, processing status, and errors when authorized access exists.
- [ ] Use Search Console URL Inspection on the homepage and representative key pages after deployment; verify rendered content and selected canonical.
- [ ] Return correct status codes: `200` for live pages, permanent redirects for moved URLs, and genuine `404` or `410` responses for missing or intentionally removed URLs.
- [ ] Provide a helpful custom 404 page with navigation or search, while preserving the real `404` response code.
- [ ] Create and test a redirect map when replacing an existing site or changing URLs. Avoid redirecting unrelated removed pages to the homepage.
- [ ] Set the document language. For multilingual sites, provide equivalent-language navigation and valid reciprocal `hreflang` annotations.
- [ ] Ensure important content and links are present in crawlable rendered HTML and that required CSS, JavaScript, and images are accessible to search crawlers.
- [ ] Add structured data only when it accurately represents visible content. Select the most specific relevant types and validate the deployed markup.
- [ ] Add a favicon and complete Open Graph/social metadata with an absolute, publicly accessible social-share image; test representative share previews.
- [ ] Use clear entity names, authorship, dates, sources, and organization/contact details where relevant so conventional and AI-powered search systems can interpret the content. Do not require experimental files or unsupported ranking claims.

## 4. Local discoverability when applicable

- [ ] Claim or verify the Google Business Profile when the business is eligible and authorized.
- [ ] Keep business name, address or service area, phone number, opening hours, and website consistent across the site and business profiles.
- [ ] Add directions, a map or location context only when visitors need them; do not expose a private address.
- [ ] Make phone numbers and email addresses actionable on suitable devices and give links accessible names.
- [ ] Add accurate `LocalBusiness` structured data using the most specific valid subtype and validate it against the live page.
- [ ] Check location pages for unique, useful local content rather than duplicated city-name substitutions.

## 5. Performance and media

- [ ] Test representative pages on mobile and desktop using production-like conditions. Record the tool, URL, date, and results.
- [ ] Target good Core Web Vitals at the 75th percentile when field data exists: LCP at or below 2.5 seconds, INP at or below 200 milliseconds, and CLS at or below 0.1. Before field data exists, use lab results as an early warning rather than proof of field performance.
- [ ] Compress images and serve appropriate modern formats without visibly damaging quality.
- [ ] Use responsive image sizes, meaningful dimensions or aspect ratios, and prevent oversized downloads.
- [ ] Lazy-load offscreen media where suitable, but do not lazy-load the likely LCP/hero image.
- [ ] Prevent layout shifts by reserving space for images, embeds, banners, and dynamic content.
- [ ] Optimize font loading and remove unnecessary font weights, scripts, trackers, libraries, and unused assets.
- [ ] Verify caching and compression for static assets and avoid render-blocking third-party code where practical.

## 6. Mobile UX and accessibility

- [ ] Test important journeys at common narrow and wide viewports and on at least one real touch device when available.
- [ ] Eliminate horizontal scrolling and clipped, overlapping, or off-canvas content.
- [ ] Provide a working mobile menu with correct open/close behavior, focus handling, labels, and scroll behavior.
- [ ] Ensure sticky CTAs or banners do not obscure content, controls, focus, consent choices, or browser UI.
- [ ] Support zoom and responsive text without loss of content or functionality.
- [ ] Provide meaningful alternative text for informative images and empty alt text for decorative images.
- [ ] Verify semantic landmarks, heading order, keyboard operation, visible focus, adequate contrast, logical focus order, and sufficiently large targets.
- [ ] Give every form control an associated label and provide instructions that do not depend only on color or placeholder text.
- [ ] Announce success and error feedback accessibly, move focus when needed, identify the affected fields, and preserve valid user input after errors.
- [ ] Check automated accessibility results and manually test keyboard-only navigation; automated checks alone are insufficient.

## 7. Forms, contact paths, and email capture

- [ ] Test every form with valid, invalid, empty, duplicate, slow, and server-error submissions.
- [ ] Provide clear loading, success, and error states. Use a thank-you page only when it improves the journey or measurement; otherwise use an accessible confirmed success state.
- [ ] Confirm that messages reach the intended recipient and that reply-to details, sender identity, spam controls, rate limits, and email authentication/deliverability are appropriate.
- [ ] Prevent accidental double submissions and do not lose user-entered data after a recoverable validation error.
- [ ] Collect only necessary information and show the relevant privacy context at the point of collection.
- [ ] For marketing signups, capture and retain consent as required for the audience and jurisdiction; keep operational contact requests distinct from marketing permission.
- [ ] Test clickable telephone and email links, including their displayed values, protocols, accessible names, and analytics events when applicable.

## 8. Analytics, consent, and privacy

- [ ] Configure the approved GA4 property once and verify the correct production measurement ID. Detect duplicate tags or duplicate page-view events.
- [ ] Define and test meaningful key events/conversions for the actual site goals instead of treating installation alone as complete.
- [ ] Verify analytics in the live environment using real-time/debug tooling and confirm that each important action fires exactly once with no sensitive form data.
- [ ] Implement the agreed consent mechanism and verify both accept and reject paths. Analytics, advertising, and marketing tags must respect the configured choice and applicable requirements.
- [ ] Provide approved privacy and cookie information appropriate to the actual data collection and vendors. Flag legal review when required; do not invent legal assurances.
- [ ] Verify retention, internal-traffic handling, cross-domain measurement, referral exclusions, and advertising features only when the project uses them.
- [ ] Record ownership and handover details for GA4, Search Console, Bing Webmaster Tools, tag management, consent management, and other external services without exposing credentials.

## 9. Reliability, security, and browser QA

- [ ] Crawl the site to find broken internal/external links, missing images, redirect chains, orphaned important pages, and inconsistent canonicals.
- [ ] Test every navigation item, footer link, logo, button, CTA, download, modal, and third-party embed.
- [ ] Check representative pages in supported browsers and verify there are no relevant console errors, failed requests, mixed-content warnings, or hydration/rendering failures.
- [ ] Confirm that error pages and public responses do not reveal secrets, stack traces, debug information, internal paths, or unnecessary technology/version headers.
- [ ] Apply and verify appropriate HTTP security headers without breaking required functionality.
- [ ] Confirm forms and dynamic endpoints have server-side validation and reasonable abuse/spam protection.
- [ ] Check DNS, HTTPS certificate coverage, production environment variables, third-party domain allowlists, and failure behavior for critical integrations.
- [ ] Ensure preview/test accounts, sample records, unused navigation, feature flags, and development tooling are not exposed in production.

## 10. Final live verification and handover

- [ ] Re-run the critical journey on the deployed canonical domain after the final release.
- [ ] Verify the homepage, key landing pages, forms, redirects, `robots.txt`, sitemap, canonicals, structured data, social image, favicon, 404 response, analytics, and consent on production.
- [ ] Confirm Search Console and Bing ownership/submission tasks, analytics access, form recipients, and operational owners.
- [ ] Record accepted risks and deferred `MAJOR` or `MINOR` items with an owner and due date.
- [ ] Define the first post-launch check for indexing, sitemap errors, crawl errors, Core Web Vitals field data, analytics/conversions, form delivery, broken links, and uptime.

## Required report format

Return a compact checklist table:

| Severity | Category | Check | Status | Evidence | Owner / next action |
|---|---|---|---|---|---|

Then provide:

1. Launch decision: `GO`, `CONDITIONAL GO`, or `NO-GO`.
2. Launch blockers, if any.
3. Accepted risks and deferred work.
4. External handoff items requiring an authorized account owner.
5. Exact retest steps and the first post-launch monitoring moment.

## Primary references

Use the latest official versions when verification requires current behavior:

- Google Search Essentials and SEO Starter Guide: <https://developers.google.com/search/docs/fundamentals/seo-starter-guide>
- Google sitemap guidance: <https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap>
- Google canonical guidance: <https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls>
- Google structured-data documentation: <https://developers.google.com/search/docs/appearance/structured-data/search-gallery>
- Core Web Vitals: <https://web.dev/articles/vitals>
- WCAG 2.2: <https://www.w3.org/TR/WCAG22/>
- Google Analytics consent guidance: <https://support.google.com/analytics/answer/10000067>
- Bing Webmaster guidance: <https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a>
