# Cultures In Action Newsletter — Project Instructions

## What This Project Is

Single self-contained HTML email newsletter for Jerry Wagner (Cultures in Action), deployed via Mailjet.
Output file: `cultures_in_action_june2026.html`

## Key Files

| File | Purpose |
|---|---|
| `cultures_in_action_june2026.html` | Final deliverable — the Mailjet email |
| `docs/superpowers/specs/2026-05-25-newsletter-email-design.md` | **Approved design spec — source of truth** |
| `docs/superpowers/specs/implementation-plan.md` | Step-by-step build plan |
| `newsletter_build_spec.md` | Original build spec (design spec overrides on conflicts) |
| `cave_image.jpg` | Cave painting image (base64 embedded in HTML) |
| `cq_logo.png` | Culture Quest logo (base64 embedded in HTML, used twice) |

## Email HTML Rules (Non-Negotiable)

- **Inline CSS only** — no external stylesheets; `<style>` block for media queries only
- **Table-based layout** — `role="presentation"` on all layout `<table>` elements
- **Zero `font-style:italic`** — add `font-style:normal` explicitly on all elements
- **No `border-radius` on buttons** — Outlook incompatible
- **VML fallback** required on the CTA "Get Started" button (`v:roundrect`, `arcsize="0%"`)
- All `<a>` tags must have explicit `href` and `target="_blank"` (except mailto)
- Images: `alt` text, `display:block`, explicit `width`, `border="0"`
- Both images must be base64 embedded in `src` attributes

## Typography

- Body/headings: `Georgia, 'Times New Roman', serif`
- Labels/metadata/buttons: `Arial, Helvetica, sans-serif`
- Letter-spacing only on uppercase labels (2–3px)

## Confirmed Color Palette

| Token | Hex | Used For |
|---|---|---|
| Teal primary | `#2d7a6c` | Top bar, date bar, section label bars, What If bg, CTA bg, Footer bg, Invite button |
| Off-white body | `#ffffff` | Masthead, TOC, Welcome, Cross-Poll article, Signoff |
| Warm bg | `#faf8f4` | A Good Read section bg, Invite bg |
| Warm tint | `#f0ede6` | Story from Field, Money-back guarantee |
| Dark text | `#1a1714` | Headings, body copy |
| Muted text | `#4a4540` | Secondary copy, TOC descriptions |
| Gold | `#c9a227` | TOC top accents, WHAT IF? heading, quote card borders, CTA heading, price, Get Started button, footer links |
| Rust | `#c84a26` | Continue Reading → links |
| Highlight bg | `#fdf5e0` | Cave article first-para block, pull-quote box |
| Outer bg | `#d6d2c8` | Email body background (behind wrapper) |

**`#2a2520` dark charcoal is NOT used anywhere.** All sections that might seem "dark" use teal `#2d7a6c`.

## Price

Always `$199`. Never `$119`. The docx source files contain `$119` — ignore that value.

## 6 Required TODO Comments

Every rebuild must preserve these exactly:
1. `<!-- TODO: REPLACE image src with hosted URL before Mailjet upload -->`
2. `<!-- TODO: REPLACE #CAVE_ARTICLE_URL with the full article URL -->`
3. `<!-- TODO: REPLACE #FORBES_ARTICLE_URL with the Forbes article URL -->`
4. `<!-- TODO: REPLACE #SIGNUP_URL with the newsletter signup page URL -->`
5. `<!-- TODO: REPLACE unsubscribe href with Mailjet merge tag {{unsubscribe_link}} -->`
6. `<!-- TODO: Story from the Field — insert content here -->`

## Section Order (14 sections)

1. Top Bar
2. Masthead (two-column: logo left, title right)
3. Date Bar
4. Table of Contents (order: **My Focus | Cross-Pollination | A Good Read**)
5. Welcome Intro
6. MY FOCUS — What If (teal bg, 5 question blocks, no numbering on quotes)
7. CROSS-POLLINATION (two-column: cave image left ~240px, article text right)
8. A GOOD READ (dark left border, 3 outcome cards)
9. STORY FROM THE FIELD (placeholder)
10. CTA Block (two-column: logo left, content right; teal bg, gold Get Started button)
11. Money-Back Guarantee
12. See You Next Month
13. Invite a Colleague
14. Footer (teal bg, gold links)

## Building the File

When regenerating `cultures_in_action_june2026.html`:

```bash
# Base64 encode images first
base64 -i cave_image.jpg | tr -d '\n' > /tmp/cave_b64.txt
base64 -i cq_logo.png | tr -d '\n' > /tmp/logo_b64.txt
```

Then write the HTML using template + string replacement (not f-strings, to avoid escaping CSS braces).

## Validation Checklist (run after every build)

```bash
grep -c "font-style:italic" cultures_in_action_june2026.html   # must be 0
grep -c '\$119' cultures_in_action_june2026.html               # must be 0
grep -c 'TODO' cultures_in_action_june2026.html                # must be 6
grep -c 'v:roundrect' cultures_in_action_june2026.html         # must be >= 1
grep -c 'data:image/jpeg;base64' cultures_in_action_june2026.html  # must be 1
grep -c 'data:image/png;base64' cultures_in_action_june2026.html   # must be 2
grep -c 'border-radius' cultures_in_action_june2026.html       # only badge circle allowed
```
