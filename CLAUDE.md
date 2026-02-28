# CLAUDE.md — Starter Prompt

You are building a WordPress FSE block theme for a personal resume website.

## First Steps

1. **Read `SPEC.md` thoroughly.** This is the complete project specification. Every architectural decision, design token, field definition, and constraint is documented there. Do not start coding until you have read and understood the full spec.

2. **Read `DB-DIAGRAM.mermaid`.** This is the entity-relationship diagram showing how all data maps to WordPress core tables.

3. **Read `resume.pdf`.** This is the actual resume content that will populate the site. Use it to understand the data that needs to be entered into each CPT.

## Build Order

Work through the theme in this order:

1. **`theme.json`** — Translate the design system from SPEC Section 05 into a complete theme.json. This is the foundation. Get the colours, type scale, spacing, font faces, element styles, and layout constraints right first.

2. **`style.css`** — Theme header only (name, version, metadata).

3. **`functions.php`** — Register all CPTs, taxonomies, ACF options page, security hardening, and JSON-LD structured data output per SPEC Sections 01, 08, and 13.

4. **SASS setup** — Scaffold `assets/scss/` with `_variables.scss` (design tokens as SASS vars), `_mixins.scss`, and `custom.scss`. Choose your own compilation approach.

5. **Font files** — Download Plus Jakarta Sans `.woff2` files from Google Fonts into `assets/fonts/`. Weights: 300, 400, 400i, 500, 600, 700.

6. **Template parts** — `parts/header.html` (sticky anchor nav) and `parts/footer.html` (contact info from ACF options).

7. **Templates** — `templates/front-page.html` (the single-scroll resume with all 8 sections) and `templates/index.html` (required fallback).

8. **ACF Blocks** — Create render templates in `blocks/` for each CPT section: work-history, project, testimonial, skill-group, education, personal.

9. **ACF Field Groups** — Register or export as JSON all field groups per SPEC Section 12.

## Key Rules

- Follow **all constraints** in SPEC Section 14. No exceptions.
- The design system values in SPEC Section 05 are **exact**. Use them precisely.
- CPTs are **non-public** — no archives, no single pages. All content renders on the front page.
- CSS is authored in **SASS** (`assets/scss/`), compiled to `assets/css/`.
- Fonts are **self-hosted**, not loaded from Google CDN.
- JSON-LD structured data values are **fully dynamic** — pull from ACF options and CPTs, hardcode nothing.

## Creative Freedom

You have full discretion over: animation implementation, block composition patterns, CSS/SASS architecture, PHP code patterns, ACF block render approach, and UX micro-interactions. Make smart choices that result in a minimal, clean, performant site.

## When in Doubt

Refer back to `SPEC.md`. If something isn't specified there, use your best judgment — but keep it minimal and intentional.
