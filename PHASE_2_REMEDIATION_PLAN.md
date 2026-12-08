# ARC Associates - Phase 2 Remediation Plan

**Plan date:** 2026-12-08
**Scope:** Read-only planning only
**Source report:** [WEBSITE_COMPLETE_AUDIT_REPORT.md](C:/Users/lovel/Desktop/ARC-Associates/WEBSITE_COMPLETE_AUDIT_REPORT.md)

This document defines implementation planning only. No website source file, asset, package, configuration, dependency, or database is changed by this plan.

## 1. Scope and Constraints

The following verified issues are addressed:

1. SEC-01: Public admin portal without authentication
2. SEC-02: Unsafe dynamic HTML rendering in review content
3. SEC-03: Unsafe project/admin metadata rendering
4. SEC-04: External links missing `noopener noreferrer`
5. SEC-05: Contact form without server-side validation
6. UX-02: Invalid nested WhatsApp button inside an anchor
7. F-02: Misleading Google review verification
8. UX-01: Missing homepage H1

The existing website is a static, framework-free HTML/CSS/ES6 application. It has no server, package manifest, build system, database, authentication, or environment configuration. Planning therefore distinguishes frontend-only fixes from fixes that require backend infrastructure or external account configuration.

## 2. SEC-01 - Public Admin Portal Without Authentication

### Exact existing implementation

- Public route switch: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:264)
- Public route rendering: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2012)
- Public admin link in footer: [index.html](C:/Users/lovel/Desktop/ARC-Associates/index.html:219)
- Admin UI and metadata form: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2014) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2164)
- Upload initialization and publish/delete behavior: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2165) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2269)
- Browser-only storage implementation: [js/admin.js](C:/Users/lovel/Desktop/ARC-Associates/js/admin.js:94) through [js/admin.js](C:/Users/lovel/Desktop/ARC-Associates/js/admin.js:159)

### Dependency and interaction trace

`ARC_APP` accepts `#admin` in `renderView()`, and `renderAdminPortal()` reads from `ARC_ADMIN.customPhotos`. Publishing calls `ARC_ADMIN.addPhoto()`, which writes base64 data to `localStorage`, dispatches `arc:photos-updated`, and lets project/service views merge browser-local photos through `getAllProjects()`.

The footer also exposes the route, making discovery immediate.

### Safest fix

The frontend must not treat hiding the footer link or checking a password in JavaScript as authentication. The safe implementation requires both:

1. Remove or disable the public `#admin` route until an authenticated backend exists.
2. Move the photo manager behind server-side authentication and authorization.
3. Keep portfolio reads public but require an authenticated role for create, update, delete, and reset operations.
4. Store uploaded images in server/object storage rather than base64 `localStorage`.
5. Keep an allowlist of MIME types and extensions and enforce server-side size limits.
6. Add CSRF protection, secure session cookies or a vetted token flow, and logout support.
7. Add audit logging for uploads and deletions.

The existing client-side optimizer can remain as a UX enhancement after server authorization is established, but it must not be the trust boundary.

### Backend requirement

Backend required. The current static architecture cannot authenticate users or authorize mutations securely.

Recommended infrastructure choices require a separate implementation decision:

- Static hosting plus serverless functions, authenticated provider, and object storage
- Full backend with session authentication and database
- Existing CMS or identity provider, if the hosting environment supports one

No package or provider should be added during planning.

### Potential risks and regressions

- Existing locally uploaded photos will not appear on other devices or after backend migration.
- An immediate hard removal could break browser users who know the old route.
- Authentication redirects may interact with the hash router.
- Object storage URLs or CORS configuration could break project/service images.
- Delete/reset actions may remove published content if authorization is incomplete.
- Session expiry could leave the uploader in an inconsistent state.

Mitigation:

- Keep existing static project data during migration.
- Import existing browser-local custom photos into a reviewed server migration or document them as local-only.
- Render a clear signed-out or access-denied view instead of falling back to home.
- Preserve the existing public project gallery even when upload APIs fail.
- Use server-side ownership checks and no unsafe fallback to anonymous publishing.

### Testing plan

1. Anonymous request to `#admin` or its new protected route must not expose management controls.
2. Anonymous API requests for upload/delete/reset must fail with an authorization response.
3. Non-admin authenticated users must not have mutation access.
4. Admin login, route access, logout, and session expiry must work.
5. Upload valid JPG/PNG/WebP images and reject oversized, corrupted, and disallowed files.
6. Verify image metadata, category, title, and location save and display.
7. Verify delete/removal updates public projects without stale `localStorage` content.
8. Test direct route navigation and browser refresh under authentication.
9. Test mobile and desktop navigation before and after route protection.
10. Verify no credentials or secrets appear in browser JavaScript or network logs.

## 3. SEC-02 - Unsafe Dynamic HTML Rendering in Review Content

### Exact existing implementation

- Review card template: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1630) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1668)
- Reviews view and duplicated marquee: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1701) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1762)
- Review modal: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1765) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1798)
- Review submission: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1800) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1818)
- Static review data: [js/data.js](C:/Users/lovel/Desktop/ARC-Associates/js/data.js:363) through [js/data.js](C:/Users/lovel/Desktop/ARC-Associates/js/data.js:444)

Affected values include author name, role/location, date, rating, review text, and the first-character avatar.

### Dependency and interaction trace

`submitNewReview()` puts user text into `window.ARC_DATA.reviews`, then `renderReviews()` sends it into `generateReviewCardHtml()`. The function builds a complete string and the route uses `innerHTML`, meaning all review fields enter HTML parsing context. The same card generator is used on the home page at [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:654) and reviews page at [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1743) and [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1758).

### Safest fix

Implement a reusable escaping/text-safety layer and prefer DOM construction for user-controlled values:

1. Escape all review author, role, date, and text values before HTML-template interpolation.
2. Strictly validate rating to an integer allowlist of supported values.
3. Set text via `textContent` or DOM APIs rather than interpolating text as markup.
4. Validate maximum lengths for name, role/location, and review text.
5. Strip or reject control characters and unsupported markup.
6. Keep the review-card layout unchanged.
7. Do not mark browser-created submissions as “Verified.”
8. If review persistence is not backend-backed, clearly label submitted feedback as “Pending local moderation” or an in-browser demo rather than public verified feedback.

For a complete fix, the backend should additionally store and moderate review submissions. Frontend escaping is necessary but not sufficient against manipulated server data or compromised storage.

### Backend requirement

Frontend-only safe rendering is possible as an immediate fix. A production review submission system requires backend moderation/storage.

Integration with Google is also external-account dependent. The frontend cannot truthfully label static entries or locally submitted entries as live Google reviews.

### Potential risks and regressions

- HTML entities could display literally if over-escaped.
- A name or role containing quotation marks/apostrophes could break strings.
- Rating type coercion could hide invalid values.
- Replacing template rendering could remove existing icon markup or CSS classes.
- Rendering by DOM APIs could reduce marquee performance if implemented inefficiently.
- Home and review pages may diverge if they do not use the same helper.

Mitigation:

- One shared review card function for both pages.
- Add focused tests for `<script>`, quotes, apostrophes, ampersands, and Unicode.
- Preserve existing card classes and stars.
- Keep static trusted entries from the data file separate from user-entered entries.

### Testing plan

1. Submit a review containing `<script>alert(1)</script>` and verify no script runs.
2. Test `<img onerror=...>`, `<svg onload=...>`, and HTML tags.
3. Test quotes, apostrophes, apostrophe in location, Unicode, and ampersands.
4. Verify no markup appears in the resulting text.
5. Verify home marquee, review marquee, and review grid all remain identical and functional.
6. Verify rating only accepts 4 or 5 if those are the supported values.
7. Verify maxlength and required fields.
8. Refresh/re-render the page and confirm no malicious text is persisted or executed.

## 4. SEC-03 - Unsafe Project and Admin Metadata Rendering

### Exact existing implementation

- Home project card template: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:309) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:320)
- Home inline project ID use: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:309)
- Project coverflow cards: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:947) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:952)
- Project gallery rendering: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1358) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1383)
- Project modal: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1393) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1426)
- Service image modal: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1428) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1444)
- Service gallery title/tag interpolation: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1256)
- Admin list rendering: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2152) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2159)
- Admin delete inline ID interpolation: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2158)
- Admin photo creation: [js/admin.js](C:/Users/lovel/Desktop/ARC-Associates/js/admin.js:128) through [js/admin.js](C:/Users/lovel/Desktop/ARC-Associates/js/admin.js:147)
- Project merges and storage: [js/admin.js](C:/Users/lovel/Desktop/ARC-Associates/js/admin.js:123) and [js/admin.js](C:/Users/lovel/Desktop/ARC-Associates/js/admin.js:102)

Affected values include project ID, title, category, location, area, year, description, features, service title, image URL, and image tags.

### Safest fix

Add one shared boundary for external/browser-controlled data:

1. Sanitize/escape text used in `innerHTML`.
2. Construct project cards, modals, and admin cards with DOM APIs wherever text or attributes are user-controlled.
3. Validate project IDs against an allowlist of generated safe IDs instead of embedding raw IDs in JavaScript strings.
4. Replace inline `onclick` project/delete handlers with event delegation and a data attribute containing the safe ID.
5. Validate image URLs: permit only `data:image/(png|jpeg|webp)` for locally optimized uploads and approved HTTPS origins for remote projects.
6. Reject `javascript:`, protocol-relative, `file:`, and non-image values.
7. Enforce title, location, area, description, and feature length limits.
8. Sanitize stored `localStorage` before merging custom photos until localStorage is replaced by backend storage.

This is frontend hardening and defense against malformed or manipulated browser state. Production security requires backend allowlists and authorization if uploaded projects become globally published.

### Backend requirement

Immediate rendering hardening is frontend-only. Server validation and authenticated publishing remain backend requirements for a real public portfolio portal.

### Potential risks and regressions

- Project IDs containing quotes or punctuation can break inline strings.
- Replacing inline handlers may affect coverflow and gallery click behavior.
- Strictly filtering image protocols could exclude a legitimate existing Unsplash URL or future CDN.
- Base64 image size and URL length could exceed storage limits.
- Escaping text inside static trusted data could render entities incorrectly.
- Removing custom projects could unexpectedly change the visible gallery.

Mitigation:

- Preserve static project data and existing Unsplash/approved CDN domains.
- Use allowlists, not broad regexes.
- Migrate custom project state with clear compatibility handling.
- Add tests before replacing the inline handler pattern.

### Testing plan

1. Submit project metadata containing `<script>`, `<img onerror>`, quotes, apostrophes, ampersands, and Unicode.
2. Verify text is rendered literally and no attribute or script is created.
3. Inject malformed IDs and image URLs into localStorage and confirm the app ignores or sanitizes them.
4. Verify delete controls target only the selected project.
5. Verify project cards, coverflow, service gallery, project modal, and admin card share consistent text.
6. Verify a valid JPEG/PNG/WebP data URL renders.
7. Verify unsupported protocols do not render.
8. Test 360, 390, 768, 1024, 1440, and 1920 px layouts after rendering changes.

## 5. SEC-04 - External Links Missing `noopener noreferrer`

### Exact existing implementation

All dynamic and static `target="_blank"` occurrences:

- [index.html](C:/Users/lovel/Desktop/ARC-Associates/index.html:166)
- [index.html](C:/Users/lovel/Desktop/ARC-Associates/index.html:241)
- [index.html](C:/Users/lovel/Desktop/ARC-Associates/index.html:254)
- [index.html](C:/Users/lovel/Desktop/ARC-Associates/index.html:264)
- [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:671)
- [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:835)
- [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1193)
- [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1237)
- [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1417)
- [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1439)

The review and contact WhatsApp handoffs also open a new page through `window.open()` in [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2005).

### Safest fix

Add `rel="noopener noreferrer"` to every external anchor that uses `_blank`.

For `window.open()` calls, use:

1. `const popup = window.open('', '_blank', 'noopener,noreferrer')`, where supported.
2. Or keep `window.open(url, '_blank')` and perform a `noopener`-safe feature string.
3. Prefer opening in the existing context if no UX requirement exists for a separate tab.

No design, copy, or URL target should change.

### Backend requirement

Not required.

### Potential risks and regressions

- `noreferrer` may remove referrer attribution for analytics.
- WhatsApp or mobile/browser behavior may differ for popups opened using `noopener`.
- Automatic click-opening can be blocked by some browsers if not initiated by a direct user action.
- Existing browser window-name behavior could change.

Mitigation:

- Apply only to true external links and preserve direct user-triggered WhatsApp actions.
- Keep contact actions in direct form submission events.
- Test desktop and mobile browser behavior.

### Testing plan

1. Automated search confirms every `_blank` link has `rel="noopener noreferrer"`.
2. Open one footer, CTA, modal, and floating WhatsApp link and inspect the DOM.
3. Verify no original page navigation or opener access occurs.
4. Verify WhatsApp links still open.
5. Verify `window.open()` contact handoff still opens with an independent context.
6. Test keyboard activation and mobile browser behavior.

## 6. SEC-05 - Contact Form Without Server-Side Validation

### Exact existing implementation

- Contact form markup: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1944) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1985)
- Submit handler: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1995) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2006)
- Static company and contact values: [js/data.js](C:/Users/lovel/Desktop/ARC-Associates/js/data.js:6) through [js/data.js](C:/Users/lovel/Desktop/ARC-Associates/js/data.js:25)
- WhatsApp external recipient: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:2005)

### Dependency and interaction trace

The form currently performs browser-native required-field validation, reads five values, constructs a WhatsApp URL, opens WhatsApp, and alerts the user. It does not send an HTTP request or receive server confirmation.

The user data is also embedded in a URL. This may be logged by browser history or third-party tools and does not provide reliable server receipt.

### Safest fix

Keep the WhatsApp option as a fallback, but add a server-side enquiry workflow:

1. Submit data with `fetch()` to a dedicated server endpoint.
2. Validate name, phone, email, service, location, and message on the server.
3. Normalize and bound all values.
4. Require consent or a clearly visible privacy notice.
5. Return a stable success/error response and show success/error UI.
6. Store leads securely or send them through an approved CRM/email provider.
7. Add rate limiting and spam controls.
8. Add CAPTCHA or proof-of-work challenge only if spam measurement shows need.
9. Keep the WhatsApp link optional and prefilled only after server acceptance or as an explicit fallback.
10. Avoid placing personal enquiry data in URL parameters on success.

No secrets or provider credentials should be added to the frontend.

### Backend requirement

Backend required for reliable receipt and server-side validation. A third-party form service could be used temporarily, but it must still provide validation, privacy controls, spam protection, and server-side delivery/retention.

### Potential risks and regressions

- Invalid API response or outage could block WhatsApp fallback.
- CAPTCHA could reduce conversion and require account configuration.
- Indian phone formatting may be rejected if validation is too narrow.
- Changing the form to a fetch submission may trigger CORS/CSP issues.
- Users could lose their text if a network request fails.
- Duplicate submissions are possible on repeated clicks.
- Real enquiry data would become subject to retention/privacy requirements.

Mitigation:

- Validate phone as a normalized 10–15 digit allowlist with optional country code.
- Preserve values after errors.
- Disable submit while pending and use an idempotency key.
- Retain explicit WhatsApp fallback.
- Add retry-safe response handling.
- Add clear loading, success, and error states without changing the design substantially.

### Testing plan

1. Submit valid desktop and mobile input and verify server receipt.
2. Submit missing required fields, invalid email, invalid phone, blank service, and oversized text.
3. Verify server rejects values even when browser validation is bypassed.
4. Verify payload length and character limits.
5. Verify rate-limit and duplicate submission behavior.
6. Verify consent/privacy copy is present.
7. Test network failure, timeout, backend 500, and malformed response.
8. Verify the existing form values and layout remain stable on error.
9. Verify no sensitive fields are logged or exposed in browser URLs.
10. Test at 360, 390, 768, 1024, 1440, and 1920 px.

## 7. UX-02 - Invalid Nested WhatsApp Button

### Exact existing implementation

- Floating wrapper markup: [index.html](C:/Users/lovel/Desktop/ARC-Associates/index.html:252) through [index.html](C:/Users/lovel/Desktop/ARC-Associates/index.html:267)
- Speech bubble styles: [styles/main.css](C:/Users/lovel/Desktop/ARC-Associates/styles/main.css:2721) through [styles/main.css](C:/Users/lovel/Desktop/ARC-Associates/styles/main.css:2838)
- Mobile bubble styles: [styles/main.css](C:/Users/lovel/Desktop/ARC-Associates/styles/main.css:3519) through [styles/main.css](C:/Users/lovel/Desktop/ARC-Associates/styles/main.css:3543)
- Close handler: [index.html](C:/Users/lovel/Desktop/ARC-Associates/index.html:260)

The close `<button>` is nested inside an `<a>` and also calls `preventDefault()` and `stopPropagation()`.

### Safest fix

Restructure the floating component while preserving appearance:

1. Make the speech bubble a sibling or wrapper `div`.
2. Put the WhatsApp `a` around the visual bubble text only.
3. Place the close `button` as a sibling inside the wrapper.
4. Keep pointer behavior, hover styles, z-index, and mobile dimensions equivalent.
5. Move the close handler to a named event listener or current inline handler after valid HTML is established.
6. Add an explicit `aria-label` to close and `aria-label` to the WhatsApp controls.

No backend is required.

### Potential risks and regressions

- Changing the outer element could alter `::after` positioning or flex sizing.
- Floating bubble may overlap the circular WhatsApp button if dimensions change.
- The close control may become a click target for the bubble link if DOM nesting is incorrect.
- Inline close logic can still prevent or trigger navigation if scope is not separated.
- Mobile styling and home-hero visibility behavior could shift.

Mitigation:

- Preserve the `.whatsapp-speech-bubble` and `.floating-whatsapp-btn` classes.
- Keep wrapper flex structure and mobile max widths.
- Test close, chat, hover, keyboard, and touch interactions.

### Testing plan

1. Validate HTML nesting with an HTML validator or DOM parser.
2. Click the bubble text and verify WhatsApp opens.
3. Click close and verify only the bubble disappears.
4. Verify close does not open WhatsApp.
5. Verify keyboard tab order reaches chat and close controls independently.
6. Press Enter and Escape behavior only where relevant.
7. Test 360, 390, 768, 1024, 1440, and 1920 px.
8. Verify the component remains hidden on the initial home hero and appears after the hero, matching current behavior.

## 8. F-02 - Misleading Google Review Verification

### Exact existing implementation

- Static reviews: [js/data.js](C:/Users/lovel/Desktop/ARC-Associates/js/data.js:363) through [js/data.js](C:/Users/lovel/Desktop/ARC-Associates/js/data.js:444)
- Reviews view copy and “Live Running Feed”: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1703) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1745)
- Google-style and verified labels: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1652) and [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1664)
- Local review submission modal: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1765) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1798)
- Browser-only submission: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1800) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:1818)
- Home page duplicate review marquee: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:651) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:656)

### Safest fix

Choose and implement one of these explicitly:

1. **Preferred:** Replace “Write a Google Review” with a link to the real Google review URL for the verified business profile.
2. Rename static testimonials to “ARC Client Testimonials” and remove Google, live-feed, and verified badges unless each entry is confirmed by a verifiable source.
3. Keep the local form only as a private feedback form or clearly labeled pending testimonial submission.
4. If Google integration is required, retrieve only approved Google Places/Business API data and surface it exactly as the provider permits.

The safest first implementation is to remove browser-created “verified” badges and use a real external Google review link. This preserves design and removes misleading claims without requiring backend development.

### Backend requirement

No backend is required for an external Google review link or relabeled static testimonials.

Backend is required if feedback is accepted and moderated through the website. Live Google API integration requires API configuration and possibly Google provider account/setup.

### Potential risks and regressions

- A Google review link can be wrong if the business Place ID/URL is not available.
- Removing “verified” labels may reduce perceived trust, but they should not be false.
- Static reviews may have legitimate sources but lack audit evidence in code.
- A real Google API integration can have quotas, approval, billing, or review coverage limitations.
- Browser-only submitted testimonials could persist only until refresh if relabeled incorrectly.

Mitigation:

- Obtain and validate the exact Google business profile URL before implementation.
- Add explicit source labels: Google, website testimonial, or pending user feedback.
- Keep no “Verified” badge for local submissions.
- If backend moderation is deferred, do not present new feedback as public.

### Testing plan

1. Verify “Write a Google Review” opens the exact intended business profile.
2. Verify no local form appears if the action is changed to an external link.
3. Verify static cards do not claim Google verification unless individually confirmed.
4. Replace/remove “Live Running Feed” copy and verify design remains stable.
5. If backend moderation is later added, test pending, approved, and rejected states.
6. Verify existing reviews render unchanged where they are legitimate testimonials.
7. Search rendered text and source for misleading “Google,” “Live,” and “Verified” claims.
8. Test at 360 px and desktop widths.

## 9. UX-01 - Missing Homepage H1

### Exact existing implementation

- Home render: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:281)
- Home `<section class="hero-section">`: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:325)
- Hero media wrapper: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:327)
- Hero media and scroll indicator: [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:329) through [js/app.js](C:/Users/lovel/Desktop/ARC-Associates/js/app.js:338)
- Home hero CSS: [styles/main.css](C:/Users/lovel/Desktop/ARC-Associates/styles/main.css:4058) through [styles/main.css](C:/Users/lovel/Desktop/ARC-Associates/styles/main.css:4209)
- Mobile hero rules: [styles/main.css](C:/Users/lovel/Desktop/ARC-Associates/styles/main.css:4184) through [styles/main.css](C:/Users/lovel/Desktop/ARC-Associates/styles/main.css:4196)

### Safest fix

Add one hidden or visibly styled H1 to the existing home hero without replacing or restyling the video/image experience:

1. Add `<h1>` as the first readable semantic heading in `hero-section`.
2. Use the company, primary service, and location in the title, such as “Construction, Renovation and Interior Services in Cuddalore.”
3. Keep it visually available if the design can support copy, or use an accessible-only H1 if the cinematic design must remain unchanged.
4. Do not add a second H1 in the subsequent page sections.
5. Preserve existing media layering, scroll indicator, and overlay z-index.
6. If visible copy is added, place it above media/overlay in a separate hero content layer with a mobile-safe layout.

### Backend requirement

Not required.

### Potential risks and regressions

- A visible H1 could cover or obscure the full-screen hero media.
- A visually hidden H1 remains accessible but does not improve visible communication.
- Incorrect z-index could place text underneath the media overlay.
- Long text could wrap badly at 360 px.
- Multiple H1 elements could be introduced later or during route rerenders.

Mitigation:

- Choose one explicit H1 in `renderHome()`.
- Use existing CSS variables and clamp typography if visible.
- Test with full-page, 360 px, and 1920 px screenshots.
- Keep media as `aria-hidden`.
- Verify no route-specific H1 remains in the home body.

### Testing plan

1. Navigate to `#home` and verify exactly one H1.
2. Verify H1 text is visible or correctly exposed to assistive technology.
3. Verify all other routes retain their existing H1 structure.
4. Verify no H1 exists in the hero media wrapper or duplicate from hidden templates.
5. Test 360, 390, 768, 1024, 1440, and 1920 px.
6. Run DOM heading-order checks.
7. Verify search and social metadata remain unchanged.
8. Check keyboard and screen reader access to the page title.

## 10. Cross-Issue Dependencies

| Issue | Frontend | Backend | External configuration |
|---|---|---|---|
| SEC-01 | Route guard/UI changes | Authentication, authorization, API, storage | Identity provider and hosting decision |
| SEC-02 | Safe rendering and validation | Optional moderation API | None |
| SEC-03 | Safe rendering and storage validation | Required for public publishing | Object storage/CDN, if backend added |
| SEC-04 | Add rel attributes | No | None |
| SEC-05 | Submit UI and error states | Endpoint, validation, anti-spam | Email/CRM provider, CAPTCHA if needed |
| UX-02 | HTML/CSS restructuring | No | None |
| F-02 | Label/link/UI change | Optional moderation or Google API | Google Business profile URL/API |
| UX-01 | Hero markup/CSS | No | None |

## 11. Recommended Implementation Order

### Phase 2A - Immediate Low-Risk Frontend Remediation

1. SEC-04: Add `noopener noreferrer` to all external `_blank` links.
2. UX-02: Replace nested button/anchor markup.
3. UX-01: Add exactly one semantic homepage H1.
4. F-02: Remove false “Verified/Live Google” presentation or link to a verified Google profile.
5. SEC-02: Escape, validate, and DOM-render review data.

These changes do not require backend infrastructure and do not alter the core design.

### Phase 2B - Rendering and Input Boundary

6. SEC-03: Add shared text/URL validation and DOM-safe project/admin rendering.
7. Replace unsafe inline project/delete handler patterns.
8. Run malicious-string and malformed-storage tests.

### Phase 2C - Backend Security

9. SEC-01: Remove or protect `#admin` and implement authenticated server APIs.
10. SEC-05: Implement server-side contact receipt, validation, rate limiting, and privacy notice.
11. If retained, migrate user review submission to moderated backend storage.

These steps should not begin until the hosting and authentication approach is approved.

### Recommended merge boundaries

- Security-only HTML/CSS changes should be tested together.
- Review rendering and project rendering should share one escaping utility if one is introduced.
- Contact backend and admin backend should be separate API modules.
- The existing static data and public gallery should remain the fallback during migration.

## 12. Required Dependencies

No dependency is required for the immediate frontend fixes.

The implementation should avoid adding dependencies until code and testing requirements are known.

Potential future dependencies should be decided after backend selection:

- Authentication library/provider
- Server framework or serverless runtime
- Database or content store
- Object storage SDK
- Secure upload library
- HTML escaping or sanitizer library, only if not using DOM APIs
- CAPTCHA provider, only if spam testing indicates need
- Automated browser testing tool
- HTML/DOM validation tool

The safest frontend implementation can use standard DOM APIs and no third-party library.

## 13. Regression Checklist

Before implementation approval, each future change should preserve:

- Existing route behavior and hash links.
- Existing 360, 390, 768, 1024, 1440, and 1920 px layouts.
- Existing service/project/review data.
- Existing WhatsApp recipient numbers and prepared messages.
- Existing modal open/close behavior.
- Existing carousel, coverflow, and marquee behavior.
- Existing home hero media and scroll controls.
- Existing static footer and navigation content.
- Existing static project gallery if a backend is unavailable.

## 14. Testing and Validation Strategy

### Static validation

- JavaScript syntax check for changed files.
- HTML parser/validator for nested interactive elements.
- Search for `_blank` links and unsafe `target` usage.
- Search for raw dynamic values inserted into `innerHTML`.
- Search for “Verified” or “Live Google” review claims.
- Confirm exactly one H1 on home.
- Confirm no secrets are added to frontend source.

### Browser testing

- Load every route.
- Open all project and image modals.
- Open and submit review form with safe and malicious text.
- Open mobile menu and close via route and Escape.
- Test external WhatsApp/telephone/email links without submitting real forms or messages.
- Check horizontal overflow at all required widths.
- Check modal overflow and close controls on mobile.
- Capture before/after desktop and mobile screenshots for visual comparison.

### Backend testing

- Anonymous, normal-user, and admin authorization cases.
- Invalid upload MIME types and file sizes.
- Invalid or bypassed contact form payloads.
- Rate limiting and duplicate submissions.
- Network failure and retry behavior.
- Session expiry and logout.
- CORS and secure cookie behavior.

## 15. Go/No-Go Approval Requirements

Before implementation begins, approval should cover:

1. Whether the admin portal should be removed immediately or retained behind authentication.
2. The selected authentication/provider and hosting architecture.
3. Whether a real Google review URL or Google API is available.
4. Whether reviews are static testimonials, Google reviews, or moderated website feedback.
5. Whether contact submissions should use WhatsApp, email/CRM, or both.
6. Whether current browser-stored custom projects must be migrated or can be reset.
7. Whether any design text can be changed while the design layout remains unchanged.

No implementation is recommended until these decisions are confirmed.

---

**Implementation status:** Planning only. No source-code, asset, dependency, configuration, database, or package changes were made.
