# Test Coverage Analysis

## Current State

**Test coverage: 0%.** The project has no test files, no test framework, no test configuration, and no coverage tooling. There is no `package.json` in the project root (only a lockfile in `node_modules/`).

---

## Codebase Summary

| Category | Files | Description |
|----------|-------|-------------|
| HTML pages | 14 | Static pages exported from Webflow |
| CSS | 3 | `normalize.css`, `components.css`, `snappyai.css` |
| JavaScript | 1 | `js/snappyai.js` (204 KB, bundled/minified Webflow runtime) |
| Inline JS | ~2 | Custom scripts in `boilerplate.html` (form submission + GSAP animation) |
| Dependencies | express + 68 transitive | Used to serve the static site |

---

## Recommended Testing Areas (Priority Order)

### 1. Form Submission Logic (High Priority)

**File:** `boilerplate.html` (lines 1101–1144)

The inline JavaScript handles email signup form submission via `fetch()` to a Xano API endpoint. This is the most critical user-facing logic in the codebase.

**What to test:**
- Form data is correctly serialized with `source` field appended
- Successful submission triggers GSAP animation and redirect
- Failed submission shows an alert to the user
- Email validation (relying on browser `required` + `type="email"`)

**Suggested approach:** Extract the form logic into a standalone JS module, then test with Jest + jsdom or Playwright for E2E.

---

### 2. HTML Structure & Link Integrity (High Priority)

**Files:** All 14 HTML pages

With 14 pages and many cross-links, broken links and missing assets are a real risk, especially after Webflow exports.

**What to test:**
- All internal links (`href="*.html"`) resolve to existing files
- All image `src` and `srcset` paths point to files in `images/`
- No broken anchor links
- Required meta tags are present on every page (viewport, charset, title)
- All pages load the correct CSS and JS files

**Suggested approach:** Use a link checker like `html-validate`, `broken-link-checker`, or a custom Node script.

---

### 3. Responsive Design / Cross-Browser (Medium Priority)

**Files:** `css/snappyai.css`, `css/components.css`, all HTML pages

The site has mobile-specific elements (e.g., `.hero-header-mobile` vs `.hero-header-text`) indicating responsive breakpoints that could break.

**What to test:**
- Pages render correctly at mobile, tablet, and desktop breakpoints
- Mobile navigation menu opens/closes properly
- Images are appropriately sized per viewport
- No horizontal overflow on mobile

**Suggested approach:** Playwright or Cypress visual regression tests with viewport presets.

---

### 4. SEO & Accessibility (Medium Priority)

**Files:** All HTML pages

**What to test:**
- Every page has a unique `<title>` and `meta description`
- All images have `alt` attributes (several `alt=""` found — empty alts)
- Heading hierarchy is correct (no skipped levels)
- Color contrast meets WCAG AA
- Forms have proper labels and ARIA attributes
- Keyboard navigation works

**Suggested approach:** `pa11y`, `axe-core`, or Lighthouse CI in a test pipeline.

---

### 5. Performance & Asset Loading (Lower Priority)

**What to test:**
- Page load times stay under threshold (Lighthouse performance score)
- Third-party scripts (Webfont, GSAP, Senja widget, Calendly) load without blocking render
- Images use appropriate formats and are optimally sized
- CSS/JS files are cached appropriately

**Suggested approach:** Lighthouse CI or `web-vitals` integration tests.

---

### 6. Content & Legal Compliance (Lower Priority)

**Files:** `privacy.html`, `terms.html`

**What to test:**
- Privacy policy and terms pages exist and are reachable from all pages
- Footer links are consistent across pages
- Cookie consent mechanism works (if applicable)

**Suggested approach:** Simple smoke tests or snapshot tests.

---

## Getting Started: Recommended Setup

```bash
# 1. Create a package.json
npm init -y

# 2. Install testing tools
npm install --save-dev jest playwright @playwright/test html-validate

# 3. Add test scripts to package.json
# "test": "jest",
# "test:e2e": "playwright test",
# "test:links": "html-validate *.html"
```

### Suggested Directory Structure

```
snappywebsite/
├── tests/
│   ├── unit/
│   │   └── form-submission.test.js    # Extracted form logic tests
│   ├── integration/
│   │   └── link-checker.test.js       # HTML link & asset validation
│   ├── e2e/
│   │   ├── navigation.spec.js         # Cross-page navigation
│   │   ├── form.spec.js               # Form submission E2E
│   │   └── responsive.spec.js         # Viewport/responsive tests
│   └── accessibility/
│       └── a11y.test.js               # Accessibility audits
├── package.json
├── jest.config.js
└── playwright.config.js
```

## Summary

The highest-impact improvements are:
1. **Extract and unit-test the form submission logic** — it's the only custom JS and handles real user data
2. **Add link/asset integrity checks** — prevents broken pages after Webflow re-exports
3. **Add E2E responsive tests** — catches layout issues across breakpoints

These three areas would take the project from 0% to meaningful coverage of the most important user-facing behavior.
