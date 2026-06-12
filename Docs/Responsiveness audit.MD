# Responsiveness Audit — Mzansi Eats

**File audited:** `responsive-audit-page.html`  
**Tested at:** 375px (mobile) · 768px (tablet) · 1280px (desktop)  
**Tool:** Chrome DevTools device toolbar  
**Auditor:** Ricardo-ngozo  
**Date:** June 2026

---

## Issue 1 — Hero image fixed width causes horizontal overflow

**Location:** `.hero img`

**Original CSS:**
```css
.hero img { width: 1200px; height: 400px; object-fit: cover; }
```

**Problem:**  
The image is set to a fixed `1200px` width. On any screen narrower than 1200px — including all mobile and tablet sizes — the image overflows the viewport and creates a horizontal scrollbar. The rest of the page content is not affected, so the layout breaks only in the hero section, creating a jarring experience.

**Breakpoints affected:** 375px ✗ · 768px ✗ · 1280px ✓

**Before (375px):**  
![Hero image overflowing horizontally at 375px](./issue1-hero-before.png)

**Fix applied:**
```css
.hero img {
  width: 100%;
  height: 400px;
  object-fit: cover;
  display: block;
}

@media (max-width: 480px) {
  .hero img { height: 220px; }
}
```

**After (375px):**  
![Hero image fitting correctly at 375px](./issue1-hero-after.png)

---

## Issue 2 — Card grid uses fixed pixel columns

**Location:** `.card-grid`

**Original CSS:**
```css
.card-grid { display: grid; grid-template-columns: repeat(4, 250px); gap: 24px; }
```

**Problem:**  
Four fixed 250px columns total at least 1000px + gaps. On a 375px mobile screen, only one card is partially visible and the rest overflow off-screen. On a 768px tablet, the grid is still too wide. There is no wrapping or responsive fallback at all.

**Breakpoints affected:** 375px ✗ · 768px ✗ · 1280px ✓

**Before (375px):**  
![Card grid overflowing off-screen at 375px](./issue2-grid-before.png)

**Fix applied:**
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 24px;
}

@media (max-width: 480px) {
  .card-grid { grid-template-columns: 1fr; }
}

@media (min-width: 481px) and (max-width: 900px) {
  .card-grid { grid-template-columns: repeat(2, 1fr); }
}
```

**After (375px):**  
![Card grid showing single column at 375px](./issue2-grid-after.png)

---

## Issue 3 — Contact section uses a fixed 800px container

**Location:** `.contact-inner`

**Original CSS:**
```css
.contact-inner { width: 800px; margin: 0 auto; }
```

**Problem:**  
The inner container is hard-locked at 800px. On screens narrower than 800px (all mobile, and most tablet), the container overflows the viewport. The outer `.contact` section has `padding: 40px` on both sides but the inner div still ignores the viewport width entirely.

**Breakpoints affected:** 375px ✗ · 768px ✗ · 1280px ✓

**Before (375px):**  
![Contact container overflowing at 375px](./issue3-contact-before.png)

**Fix applied:**
```css
.contact-inner {
  max-width: 800px;
  width: 100%;
  margin: 0 auto;
  box-sizing: border-box;
}
```

**After (375px):**  
![Contact container fitting correctly at 375px](./issue3-contact-after.png)

---

## Issue 4 — Contact form grid always renders as 2 columns

**Location:** `.contact-grid`

**Original CSS:**
```css
.contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 32px; }
```

**Problem:**  
The contact section splits into two equal columns: the form on the left, contact details on the right. On a 375px mobile screen, each column is roughly 130px wide (after padding). The form inputs, labels, and button all become unusably cramped and the text truncates or wraps awkwardly.

**Breakpoints affected:** 375px ✗ · 768px ✗ · 1280px ✓

**Before (375px):**  
![Contact form squished into 2 tiny columns at 375px](./issue4-form-before.png)

**Fix applied:**
```css
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 32px;
}

@media (max-width: 900px) {
  .contact-grid { grid-template-columns: 1fr; }
}
```

**After (375px):**  
![Contact form stacked into single column at 375px](./issue4-form-after.png)

---

## Issue 5 — Header nav overflows on mobile

**Location:** `header` + `nav`

**Original CSS:**
```css
header { display: flex; justify-content: space-between; align-items: center; padding: 16px 40px; }
nav { display: flex; gap: 20px; }
```

**Problem:**  
The header places the logo `h1` and `nav` in a single flex row with no wrapping. On a 375px screen, the four nav links ("Home", "Menu", "Track order", "Contact") plus the "Mzansi Eats" heading do not fit in one row. The nav links either overflow off-screen or squish to unreadable sizes.

**Breakpoints affected:** 375px ✗ · 768px ~ · 1280px ✓

**Before (375px):**  
![Nav links overflowing or squished at 375px](./issue5-nav-before.png)

**Fix applied:**
```css
header {
  flex-wrap: wrap;
  gap: 12px;
}
nav { flex-wrap: wrap; }

@media (max-width: 480px) {
  header { padding: 12px 16px; }
  header h1 { font-size: 1.3rem; }
}
```

**After (375px):**  
![Nav links wrapping correctly at 375px](./issue5-nav-after.png)

---

## Issue 6 — Footer text overflows on mobile

**Location:** `footer`

**Original CSS:**
```css
footer { display: flex; justify-content: space-between; padding: 24px 40px; font-size: 13px; }
```

**Problem:**  
The footer contains two `<span>` elements placed side-by-side. On a 375px screen, "© 2025 Mzansi Eats (Pty) Ltd" and "Delivery available in Cape Town, Johannesburg & Durban" together exceed the available width, causing one or both to overflow or get cut off.

**Breakpoints affected:** 375px ✗ · 768px ~ · 1280px ✓

**Before (375px):**  
![Footer text overflowing at 375px](./issue6-footer-before.png)

**Fix applied:**
```css
footer {
  flex-wrap: wrap;
  gap: 8px;
}

@media (max-width: 480px) {
  footer {
    flex-direction: column;
    padding: 16px;
  }
}
```

**After (375px):**  
![Footer text stacking correctly at 375px](./issue6-footer-after.png)

---

## Summary

| # | Issue | Element | 375px | 768px | 1280px | Fix |
|---|---|---|---|---|---|---|
| 1 | Hero image fixed 1200px width | `.hero img` | ✗ | ✗ | ✓ | `width: 100%` |
| 2 | Card grid fixed 4×250px columns | `.card-grid` | ✗ | ✗ | ✓ | `auto-fit minmax` + media queries |
| 3 | Contact container fixed 800px | `.contact-inner` | ✗ | ✗ | ✓ | `max-width` + `width: 100%` |
| 4 | Contact form always 2 columns | `.contact-grid` | ✗ | ✗ | ✓ | Stack to 1 column below 900px |
| 5 | Header nav overflows | `header` + `nav` | ✗ | ~ | ✓ | `flex-wrap: wrap` |
| 6 | Footer text overflows | `footer` | ✗ | ~ | ✓ | `flex-wrap` + `flex-direction: column` |

**Legend:** ✓ = passes · ~ = partial issue · ✗ = fails

---

## Key CSS concepts applied

- `width: 100%` vs fixed pixel widths for fluid images
- `max-width` + `width: 100%` pattern for containers
- `grid-template-columns: repeat(auto-fit, minmax(..., 1fr))` for intrinsically responsive grids
- `flex-wrap: wrap` to prevent flex row overflow
- `@media` queries at 480px and 900px breakpoints to adjust layout per screen size
- `box-sizing: border-box` to include padding in width calculations