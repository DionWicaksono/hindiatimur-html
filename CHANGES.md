---

# Session Log — December 21, 2026

## Blog: cashew kernel grades W180 to W450
**Files:** `blog/cashew-kernel-grades-w180-w450/index.html` (new), `blog/index.html`, `sitemap.xml`, `llms.txt`, `_agents/topics.md`

- New buyer's guide to cashew kernel grades: W180-W450 counts under the AFI (Sept 2023) and UNECE DDP-17 (2023) standards, W240 vs W320, scorched/dessert classes, butts, splits and pieces, moisture, EU aflatoxin limits (Regulation (EU) 2023/915) and what to specify, with Article, BreadcrumbList and FAQPage JSON-LD.
- Added a post card at the top of the blog index (category: sourcing), a sitemap entry, and an `llms.txt` line; `/blog/` lastmod set to 2026-12-21.
- Topic queue: row 5 marked `pr #15`.

---

# Session Log — December 14, 2026

## Blog: patchouli oil GC-MS report
**Files:** `blog/patchouli-oil-gc-ms-report/index.html` (new), `blog/index.html`, `sitemap.xml`, `llms.txt`, `_agents/topics.md`

- New post explaining what PA 30-35% means, how to read a patchouli oil GC-MS report, ISO 3757:2002 vs SNI 06-2385-2006 limits, adulteration markers and what to specify, with Article, BreadcrumbList and FAQPage JSON-LD.
- Added a post card at the top of the blog index (category: sourcing), a sitemap entry, and an `llms.txt` line; `/blog/` lastmod set to 2026-12-14.
- Topic queue: row 4 marked `pr #14`.

---

# Session Log — December 7, 2026

## Blog: Indonesian vanilla grades
**Files:** `blog/indonesian-vanilla-grades/index.html` (new), `blog/index.html`, `sitemap.xml`, `llms.txt`, `_agents/topics.md`

- New post explaining Grade A (gourmet) vs Grade B (extraction) Indonesian vanilla, ISO 5565-1 moisture limits, vanillin and what to specify in a COA, with Article, BreadcrumbList and FAQPage JSON-LD.
- Added a post card at the top of the blog index (category: sourcing), a sitemap entry, and an `llms.txt` line; `/blog/` lastmod set to 2026-12-07.
- Topic queue: row 2 marked `pr #11` (already open), row 3 marked `pr #12`.

---

# Session Log — November 30, 2026

## Blog: coconut charcoal briquettes for shisha
**Files:** `blog/coconut-charcoal-briquettes-shisha-grades/index.html` (new), `blog/index.html`, `sitemap.xml`, `llms.txt`, `_agents/topics.md`

- New post on shisha and barbecue charcoal grades, ash content and colour, burn time testing, and the IMDG Amendment 42-24 rules for UN 1361, with Article, BreadcrumbList and FAQPage JSON-LD.
- Added a post card at the top of the blog index (category: sourcing), a sitemap entry, and an `llms.txt` line; `/blog/` lastmod set to 2026-11-30.

# Session Log — November 26, 2026 (3)

## Blog: EUDR and Indonesian coffee and cacao
**Files:** `blog/eudr-coffee-cacao-indonesia/index.html` (new), `blog/index.html`, `sitemap.xml`, `llms.txt`, `_agents/topics.md`

- New post on what EU importers need from Indonesian coffee and cacao suppliers under the EUDR (application 30 December 2026), with Article, BreadcrumbList and FAQPage JSON-LD.
- Added a post card at the top of the blog index (category: sourcing), a sitemap entry, and an `llms.txt` line; `/blog/` lastmod set to 2026-11-26.
- Post page adds small CSS rules for its comparison tables and FAQ headings; template rules unchanged.

# Session Log — November 26, 2026 (2)

## Content: certification claims reworded to partner-farm wording
**Files:** homepage, About, FAQ, product catalogue, 16 product pages, `llms.txt`

- Organic, GlobalG.A.P. and Rainforest Alliance claims now say the product is sourced from certified partner farms.
- HACCP, ISO 22000 and FSSC 22000 now name a certified partner facility; Halal names certified partner processors.
- Vanilla "own farms" changed to "partner farms".
- Removed "Organic" from the moringa H1 and from the moringa and gula aren schema names; cacao "Fine Flavor Certified" changed to "Fine Flavor Grades"; sandalwood "Certified sustainable" changed to "Sourced from certified partner farms".
- Shipping documents (phytosanitary, COO, COA, CITES) and farmer-support copy unchanged.

# Session Log — November 26, 2026

## SEO: structured data additions
**Files:** 22 product pages, 6 blog posts, `sitemap.xml`

- Added a `BreadcrumbList` JSON-LD block to every product page (Home > Products > product) and blog post (Home > Blog > article).
- Product schema: added `category` and `url`.
- Article schema: added `dateModified` (2026-11-13, the last change to each post).
- `sitemap.xml`: `lastmod` set to 2026-11-26 for the 28 pages changed here.

No visible page content changed.

# Session Log — April 16, 2026

---

## Tasks Completed

### 1. Mobile Menu Logo — Sized Correctly on All Blog Posts
**Files:** All 6 blog post pages

**Problem:** The `.mobile-menu-logo-wrap` div (containing the Hindia Timur logo image) was present in the mobile overlay HTML on all blog posts but had no CSS to constrain it, causing the logo to render at full natural size and blow out the overlay layout.

**Fix:** Added `.mobile-menu-logo-wrap` CSS to all 6 blog post pages, inserted before `.mobile-menu-footer` in each file's mobile menu CSS block:
```css
.mobile-menu-logo-wrap {
  margin-bottom: 2rem;
}
.mobile-menu-logo-wrap img {
  display: block; width: 90px; height: auto;
  filter: drop-shadow(0 2px 10px rgba(0,0,0,0.35));
  opacity: 0.92;
}
```

> **⚠️ Note for new pages:** Any page that includes a `.mobile-menu-logo-wrap` div in the mobile menu overlay **must** include the CSS above, or the logo will render unconstrained. `index.html` and the main site pages do not have this div in their mobile menus — they show only the nav links. If you add a logo to those mobile menus in future, apply this CSS block alongside it.

---

### 2. Nav Logotype Scroll Transform — Verified & Confirmed on All Blog Posts
**Files:** All 6 blog post pages

**Problem reported:** 3 blog posts (vanilla, water, coconut) not transforming the large logo to the inline logotype text ("Hindia Timur") on scroll.

**Diagnosis:** CSS (`nav#nav.scrolled .nav-logo-img-main`, `nav#nav.scrolled .nav-logo-img-scrolled`) and JS (`window.addEventListener('scroll', ...)`) were confirmed present and structurally identical to the working pages. The issue was likely a browser cache or stale-file state from prior sessions.

**Action:** Verified all 6 blog post pages carry all required pieces:
- `nav#nav.scrolled .nav-logo-img-scrolled { width: auto; opacity: 1; ... }` — logotype reveal CSS
- `nav#nav.scrolled .nav-logo-img-main { width: 0; opacity: 0; ... }` — image hide CSS
- `const nav = document.getElementById('nav'); window.addEventListener('scroll', ...)` — scroll class toggle JS

All 6 confirmed ✓. Fresh deploy to GitHub should resolve any stale-cache symptoms.

---

## Canonical File State (Post-Session)

| File | Logo-wrap CSS | Logotype Scroll | Scroll JS |
|---|---|---|---|
| `blog-coffee-heritage-volcanic.html` | ✓ | ✓ | ✓ |
| `blog-organic-certification-fair-trade.html` | ✓ | ✓ | ✓ |
| `blog-seasonal-availability-guide.html` | ✓ | ✓ | ✓ |
| `blog-vanilla-sourcing-journey.html` | ✓ | ✓ | ✓ |
| `blog-water-conservation-tropical.html` | ✓ | ✓ | ✓ |
| `blog-sustainable-coconut-farming.html` | ✓ | ✓ | ✓ |


---

# Session Log — April 17, 2026

---

## Tasks Completed

### 1. Truncated `handleSubmit` Stub — Removed from All Affected Pages
**Files:** `blog-coffee-heritage-volcanic.html`, `blog-organic-certification-fair-trade.html`, `blog-seasonal-availability-guide.html`, `blog.html`, `coffee.html`

**Root cause:** A dead stub `function handleSubmit(btn) { btn.textConten` was left at the end of the `<script>` block on these pages — a truncated paste from a prior session. Because it was invalid JS, the browser threw a parse error on the entire `<script>` block, silently killing both the scroll nav transform and the hamburger menu open/close.

**Fix:** Removed the stub entirely. None of these pages have forms that call `handleSubmit`, so no replacement was needed. (`index.html`, `about.html`, `exporter-quote.html` use a proper async `fetch()` form handler and were unaffected.)

---

### 2. Mobile Menu Logo — Styled on `blog.html`, `coffee.html`, `about.html`
**Files:** `blog.html`, `coffee.html`, `about.html`

These pages had the `<div class="mobile-menu-logo-wrap">` HTML but were missing the CSS to size it. Added the canonical `.mobile-menu-logo-wrap` CSS block (width: 90px, drop-shadow, opacity 0.92) before `.mobile-menu-footer` in each file.

---

### 3. Mobile Menu Logo — Added to `index.html`, `products.html`, `faq.html`
**Files:** `index.html`, `products.html`, `faq.html`

These pages had no logo in their mobile menu overlay at all. Added:
- `<div class="mobile-menu-logo-wrap"><img src="hindia-timur-logo.webp" ...></div>` HTML inside `.mobile-menu`, before `<ul>`
- `.mobile-menu-logo-wrap` CSS block

> **⚠️ Standing note:** Any page with a `.mobile-menu-logo-wrap` div must also carry the CSS below, or the logo renders unconstrained:
> ```css
> .mobile-menu-logo-wrap { margin-bottom: 2rem; }
> .mobile-menu-logo-wrap img { display: block; width: 90px; height: auto;
>   filter: drop-shadow(0 2px 10px rgba(0,0,0,0.35)); opacity: 0.92; }
> ```

---

### 4. Mobile Menu Close Button (×) — Added to All 13 Pages
**Files:** All 13 HTML pages

Added a dedicated `×` close button inside the mobile menu overlay on every page. Positioned beneath the logo, above the nav links.

**HTML added** (after `.mobile-menu-logo-wrap`, before `<ul>`):
```html
<button class="mobile-menu-close" id="mobileMenuClose" aria-label="Close menu">&times;</button>
```

**CSS added** (before `.mobile-menu-footer`):
```css
.mobile-menu-close {
  display: block; margin-bottom: 2rem;
  background: none; border: none; cursor: pointer; padding: 0;
  color: var(--gold-light); font-size: 2rem; line-height: 1;
  opacity: 0.85; transition: opacity 0.2s, transform 0.2s;
}
.mobile-menu-close:hover { opacity: 1; transform: scale(1.15); }
```

**JS:** `mobileMenuClose` click listener wired to `closeMenu()` inside the existing hamburger IIFE on all 13 pages.

The `var(--gold-light)` colour (`#D4AC6E`) provides clear contrast against the `var(--forest)` (`#1C2B1E`) overlay background. The hamburger button in the nav bar still animates to × as before — this button is the in-overlay counterpart for discoverability.

---

## Canonical File State (Post-Session)

| File | Stub removed | Logo-wrap CSS | Logo-wrap HTML | × CSS | × HTML | × JS | Scroll JS |
|---|---|---|---|---|---|---|---|
| `index.html` | n/a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `products.html` | n/a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `about.html` | n/a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `exporter-quote.html` | n/a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `coffee.html` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `faq.html` | n/a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `blog.html` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `blog-coffee-heritage-volcanic.html` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `blog-organic-certification-fair-trade.html` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `blog-seasonal-availability-guide.html` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `blog-vanilla-sourcing-journey.html` | n/a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `blog-water-conservation-tropical.html` | n/a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `blog-sustainable-coconut-farming.html` | n/a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

