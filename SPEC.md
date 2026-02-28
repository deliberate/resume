# Resume Site — Project Spec

**Michael Bailey · WordPress Single-Site · thisisdeliberate.co.uk**

Draft v0.2 · February 2026 · Living document

---

## 01 · Database Architecture ✅

All content maps to WordPress core tables — `wp_posts`, `wp_postmeta`, `wp_terms`, and `wp_options`. No custom tables. ACF Pro provides the field layer. A Mermaid ER diagram exists in `DB-DIAGRAM.mermaid`.

| Post Type | Stores | Key Meta Fields |
|---|---|---|
| work_history | Each job / role | company_name, location, job_title, start_date, end_date, achievements (repeater) |
| project | Standout projects | client_name, description, collaborators (repeater), related_job → work_history |
| testimonial | Quotes & references | quote, author_name, author_role, related_job → work_history |
| skill | Individual skills | description, sort_order, proficiency. Taxonomy: skill_category |
| education | Degrees & courses | institution, location, degree, start_date, end_date, achievements (repeater) |

**Taxonomies:** `skill_category` (hierarchical — Key Skills, Soft Skills, Technical → sub-categories) and `project_type` (flat — Freelance, Agency, Enterprise).

**ACF Options Page:** Global fields for `full_name`, `phone`, `email`, `address_street`, `address_locality`, `address_region`, `address_postcode`, `address_country`, `job_title`, `tagline`, `resume_pdf` — stored in `wp_options`.

**Relationships:** `project` and `testimonial` link back to `work_history` via ACF Post Object fields.

---

## 02 · Theme Approach ✅

Full Site Editing (block-based) using a custom block theme. No classic PHP templates.

**Approach:** Custom FSE Block Theme. Gives full control via the Site Editor while staying aligned with WordPress's direction. Template hierarchy is defined in HTML template files. ACF blocks bridge the gap between custom fields and the block editor for CPT content.

**Key Components:** `theme.json` defines typography, colours, spacing, and layout constraints. Block patterns handle repeatable section layouts. ACF Blocks render CPT data within the block editor. Template parts manage header, footer, and the single scrolling page structure.

---

## 03 · Content Strategy ✅

Single long-scroll page. All resume content presented in a continuous vertical flow with a fixed/sticky navigation allowing anchor jumps to each section.

1. **Hero / Intro** — Name, tagline, work preferences, contact CTA, PDF download
2. **Skills** — Key, soft, and technical skills — grouped by skill_category taxonomy
3. **Work History** — Timeline of roles — each entry pulls achievements and related testimonials
4. **Projects** — Standout projects with collaborators, linked to parent roles
5. **Testimonials** — Dedicated section collecting all quotes — or interspersed within Work History
6. **Education** — Degree, achievements, notable results
7. **Personal** — Interests, hobbies — humanises the page, shows personality
8. **Contact / Footer** — Email, phone, address — pulled from ACF Options. No social links per preference.

---

## 04 · Design Direction ✅

Minimal and clean. Generous whitespace, restrained colour, strong typography hierarchy. The design should feel confident and unhurried — letting the content breathe.

- **Aesthetic:** Minimal & Clean. Editorial restraint. Nothing decorative without purpose.
- **Layout:** Single Column, Centred. Max-width ~780px content, ~960px wide. Generous vertical rhythm.
- **Typography:** Plus Jakarta Sans (Google Fonts). Weights: 300, 400, 500, 600, 700. Defined in theme.json.
- **Colour Palette:** Warm — Terracotta Accent. Cream base + warm greys + terracotta/rust accent. See Section 05.
- **Motion:** Subtle. Scroll-triggered fade-ins. No flashy transitions.
- **Navigation:** Sticky Anchor Nav. Minimal bar with section links. Smooth scroll.

---

## 05 · Design System ✅

The exact values that will be defined in `theme.json`. These are non-negotiable.

### Colour Palette

| Token | Hex | Name |
|---|---|---|
| `--ink` | `#2c2825` | Ink |
| `--ink-light` | `#4a4540` | Ink Light |
| `--mid` | `#7a7168` | Mid |
| `--subtle` | `#a89f94` | Subtle |
| `--border` | `#e3ded6` | Border |
| `--cream` | `#f8f5f0` | Cream |
| `--warm-white` | `#fdfcfa` | Warm White |
| `--surface` | `#ffffff` | Surface |
| `--terracotta` | `#c2593b` | Terracotta |
| `--terracotta-hover` | `#a94b30` | Terracotta Hover |
| `--terracotta-light` | `#d4755a` | Terracotta Light |
| `--terracotta-muted` | `#e8c4b8` | Terracotta Muted |
| `--terracotta-bg` | `#faf0ec` | Terracotta Background |
| `--green` | `#3a7d54` | Green |

### Type Scale — Plus Jakarta Sans

| Token | Size | Weight | Usage |
|---|---|---|---|
| `--text-2xl` | 36px / 2.25rem | 700 | Hero name |
| `--text-xl` | 28px / 1.75rem | 700 | Section headings |
| `--text-lg` | 21.6px / 1.35rem | 600 | Job titles, subsections |
| `--text-md` | 18px / 1.125rem | 400 | Lead paragraphs, taglines |
| `--text-base` | 16px / 1rem | 400 | Body text |
| `--text-sm` | 13.6px / 0.85rem | 400 | Meta, captions, company names |
| `--text-xs` | 12px / 0.75rem | 600 | Section labels, dates, tags (uppercase, letter-spaced) |

### Spacing Scale

| Token | Size | Usage |
|---|---|---|
| `--space-xs` | 8px | Tag gaps, label-to-value |
| `--space-sm` | 16px | Inline pairs, tight spacing |
| `--space-md` | 24px | Between paragraphs, meta elements |
| `--space-lg` | 40px | Between heading and content, between entries |
| `--space-xl` | 64px | General section spacing |
| `--space-2xl` | 96px | Between major scroll sections |
| `--space-3xl` | 128px | Maximum breathing room |

### Layout

- Content width: `780px`
- Wide width: `960px`

### Border Radius

- `--radius-sm`: 4px
- `--radius-md`: 8px
- `--radius-lg`: 12px
- `--radius-full`: 9999px

---

## 06 · Plugin Stack ✅

**Required:** Advanced Custom Fields Pro. Powers the entire data architecture — CPT meta fields, repeaters, post object relationships, options pages, and ACF Blocks.

**Deferred:** SEO plugin, contact form plugin, caching plugin. Not needed at launch.

---

## 07 · Performance & SEO ✅

**Target:** Good enough — fast but not obsessive. Self-hosted fonts (subset), optimised images (WebP via theme or host), minimal JS, clean markup from FSE blocks.

**SEO Baseline:** No SEO plugin on day one. Title tags and meta descriptions via theme.json and template-level meta tags. JSON-LD structured data for Person / Occupation schema (see Section 13). Sitemap via WordPress core (built-in since 5.5).

---

## 08 · Security ✅

Minimal — host-level protection. No security plugin. Rely on managed host's firewall, WAF, and malware scanning. At the theme level: disable XML-RPC, disable file editing in wp-admin, strong admin password, keep core and ACF Pro updated.

---

## 09 · Deployment & Workflow ✅

**Version Control:** Git (GitHub or GitLab). Theme code, ACF JSON exports, and custom functionality tracked in Git. The repo is the single source of truth.

**CI/CD:** GitHub Actions or GitLab CI. Push to main triggers deploy to production. Optional staging branch. Pipeline can include WPCS linting and PHPStan checks.

**Local Development:** Local by WP Engine.

---

## 10 · Maintenance ✅

Host-managed. Automated daily backups, one-click restores, WordPress core auto-updates, and uptime monitoring provided by the host. ACF Pro updates handled manually.

---

## 11 · Build Spec: Theme Structure ✅

```
resume/
├── style.css                  # Theme header (name, version, etc.)
├── theme.json                 # Design tokens — see Section 05
├── functions.php              # CPTs, taxonomies, ACF options, security
├── templates/
│   ├── front-page.html        # Single-scroll resume (primary template)
│   └── index.html             # Fallback (required by WP)
├── parts/
│   ├── header.html            # Sticky anchor navigation
│   └── footer.html            # Contact info + copyright
├── patterns/                  # Optional: reusable block patterns
├── blocks/                    # ACF Block render templates
│   ├── work-history/
│   ├── project/
│   ├── testimonial/
│   ├── skill-group/
│   ├── education/
│   └── personal/
├── assets/
│   ├── fonts/                 # Plus Jakarta Sans .woff2 files
│   ├── scss/                  # SASS source files
│   │   ├── _variables.scss    # Design tokens as SASS vars
│   │   ├── _mixins.scss
│   │   └── custom.scss        # Main entry point → compiles to css/
│   └── css/
│       └── custom.css         # Compiled output (do not edit directly)
└── acf-json/                  # ACF field group JSON exports
```

**Fonts:** Download Plus Jakarta Sans `.woff2` from Google Fonts. Self-host in `assets/fonts/`. Weights: 300, 400, 400i, 500, 600, 700.

**SASS:** CSS is authored in SCSS in `assets/scss/` and compiled to `assets/css/`. Design system tokens from Section 05 should be defined as SASS variables in `_variables.scss`. Compilation approach (npm script, Webpack, Gulp, etc.) is at the coder's discretion.

**Local dev:** Local by WP Engine.

---

## 12 · Build Spec: ACF Field Groups ✅

### Work History Fields
Location: `work_history` CPT

| Field | Type | Notes |
|---|---|---|
| `company_name` | Text | Required |
| `location` | Text | e.g. "Sweden", "Brighton, UK" |
| `job_title` | Text | Required |
| `start_date` | Date | Required. Display format: Month Year |
| `end_date` | Date | Null = "Present" |
| `sort_order` | Number | For manual ordering if needed |
| `achievements` | Repeater | |
| └ `achievement` | Textarea | Single achievement per row |

### Project Fields
Location: `project` CPT

| Field | Type | Notes |
|---|---|---|
| `client_name` | Text | Required |
| `description` | WYSIWYG | |
| `related_job` | Post Object | → work_history. Required |
| `collaborators` | Repeater | |
| ├ `name` | Text | |
| └ `role` | Text | |

### Testimonial Fields
Location: `testimonial` CPT

| Field | Type | Notes |
|---|---|---|
| `quote` | Textarea | Required. The testimonial text |
| `author_name` | Text | Required |
| `author_role` | Text | e.g. "CEO, Pragmatic Web" |
| `related_job` | Post Object | → work_history. Optional |

### Skill Fields
Location: `skill` CPT · Taxonomy: `skill_category`

| Field | Type | Notes |
|---|---|---|
| `description` | Textarea | Optional elaboration |
| `sort_order` | Number | For ordering within category |
| `proficiency` | Select | Options: Expert, Advanced, Intermediate. Optional |

### Education Fields
Location: `education` CPT

| Field | Type | Notes |
|---|---|---|
| `institution` | Text | Required |
| `location` | Text | |
| `degree` | Text | |
| `start_date` | Date | |
| `end_date` | Date | |
| `achievements` | Repeater | |
| └ `achievement` | Textarea | |

### Site Settings (Options Page)
Location: ACF Options Page → "Site Settings"

| Field | Type | Notes |
|---|---|---|
| `full_name` | Text | |
| `phone` | Text | |
| `email` | Email | |
| `address_street` | Text | e.g. "Calle Estacion, 5" |
| `address_locality` | Text | e.g. "Órgiva" |
| `address_region` | Text | e.g. "Granada" |
| `address_postcode` | Text | e.g. "18400" |
| `address_country` | Text | ISO 3166-1 alpha-2. e.g. "ES" |
| `job_title` | Text | Used in JSON-LD and optionally in hero |
| `tagline` | Text | Used in hero section |
| `resume_pdf` | File | PDF upload for download button |

### Personal Interests (Page-Level Fields)
Location: Front Page only

| Field | Type | Notes |
|---|---|---|
| `interests` | Repeater | |
| ├ `title` | Text | e.g. "Music & Guitar" |
| ├ `icon` | Image | Optional. Small icon or emoji |
| └ `description` | Textarea | |

---

## 13 · Build Spec: Structured Data ✅

JSON-LD must be output in the `<head>` of the front page only. All values are dynamic — nothing hardcoded.

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "{{ options.full_name }}",
  "url": "{{ home_url }}",
  "email": "{{ options.email }}",
  "telephone": "{{ options.phone }}",
  "jobTitle": "{{ options.job_title }}",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "{{ options.address_street }}",
    "addressLocality": "{{ options.address_locality }}",
    "addressRegion": "{{ options.address_region }}",
    "postalCode": "{{ options.address_postcode }}",
    "addressCountry": "{{ options.address_country }}"
  },
  "worksFor": {
    "@type": "Organization",
    "name": "{{ latest work_history.company_name }}"
  },
  "knowsAbout": [ "{{ all skill.post_title }}" ],
  "alumniOf": {
    "@type": "CollegeOrUniversity",
    "name": "{{ education.institution }}"
  }
}
```

**Placeholder key:**
- `{{ options.* }}` — ACF Site Settings options page
- `{{ latest work_history.* }}` — most recent work_history CPT entry
- `{{ all skill.post_title }}` — aggregate all skill post titles into array
- `{{ education.* }}` — first education CPT entry

---

## 14 · Build Spec: Constraints ✅

Non-negotiable rules. Everything not listed here is at the coder's creative and technical discretion.

### Must NOT

- 🚫 **No classic PHP templates.** FSE block theme only. All templates use HTML block markup in `templates/` and `parts/`.
- 🚫 **No additional plugins beyond ACF Pro.** No SEO, caching, security, or contact form plugins at launch.
- 🚫 **No social media links or integrations.** No LinkedIn, Twitter/X, or any social platform links anywhere.
- 🚫 **No external CSS or JS frameworks.** No Bootstrap, Tailwind, Alpine, or jQuery beyond WP core.
- 🚫 **No Google Fonts CDN.** Self-host from `assets/fonts/` via `theme.json` font face declarations.
- 🚫 **No custom database tables.** All data in WP core tables via CPTs, postmeta, and options.

### Must DO

- ✅ **CPTs must be non-public.** `'public' => false, 'show_ui' => true, 'show_in_rest' => true`. No front-end archives or single pages — all content renders on front page only.
- ✅ **Disable XML-RPC.** Filter `xmlrpc_enabled` to return false.
- ✅ **Disable file editing.** Define `DISALLOW_FILE_EDIT` as true.
- ✅ **Smooth scroll with offset.** Anchor navigation must account for sticky header height.
- ✅ **Design system values are exact.** All colours, font sizes, and spacing from Section 05 must be used as specified. No approximations.

### Creative Freedom

🎨 Animation approach, block composition, CSS architecture, PHP patterns, ACF block render strategy, SASS file organisation, and any UX micro-interactions are entirely at the coder's discretion — as long as the result is minimal, clean, and performant.

---

## Still to Cover

- Hosting & Environment
