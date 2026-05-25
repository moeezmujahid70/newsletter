# Design Spec — Cultures In Action Newsletter, June 2026

**Approved:** 2026-05-25  
**Output file:** `cultures_in_action_june2026.html`  
**Deployment:** Mailjet (single self-contained HTML file)

---

## Visual Reference

- Primary: `pdf_reference.pdf` (client-approved visual)
- Live reference: https://s6oyo.mjt.lu/nl3/CcZat2fVUTDaOmvDRIh-Jg?hl=en (design language)
- Client annotations: provided as images (Images 2–4)
- **Spec wins over PDF on all conflicts**

---

## Confirmed Color Palette

| Token | Hex | Used For |
|---|---|---|
| Teal primary | `#2d7a6c` | Top bar, date bar, section label bars, TOC borders, What If bg, CTA bg, Footer bg, Invite button |
| Off-white body | `#ffffff` | Masthead, TOC, Welcome, Cross-Poll article, Signoff, Invite bg |
| Warm bg | `#faf8f4` | A Good Read section bg |
| Warm tint | `#f0ede6` | Story from Field, Money-back guarantee |
| Dark text | `#1a1714` | Headings, body copy, A Good Read left border |
| Muted text | `#4a4540` | Secondary copy, TOC descriptions |
| Gold | `#c9a227` | TOC top accents, WHAT IF? heading, quote card borders, CTA heading, price, Get Started button, footer links |
| Rust | `#c84a26` | Continue Reading → links |
| Highlight bg | `#fdf5e0` | Cave article first-para block, pull-quote box |
| Dark box | `rgba(0,0,0,0.25)` on teal | Price `$199` container in CTA |
| Badge teal | `#4a9e8e` | Money-back dashed circle |
| Outer bg | `#d6d2c8` | Email body background (behind wrapper) |

**Removed from original spec:** `#2a2520` dark charcoal — replaced everywhere with `#2d7a6c` teal.

---

## Typography

- **Body/headings:** `Georgia, 'Times New Roman', serif`
- **Labels/metadata/buttons:** `Arial, Helvetica, sans-serif`
- **Zero `font-style:italic`** anywhere — use `font-style:normal` explicitly on all elements
- Line height: 1.7 body, 1.1 large headings
- Letter spacing: 2–3px on uppercase labels only

---

## Section Order & Layout Specs (14 sections)

### 1. Top Bar
- Full-width teal `#2d7a6c` bar
- Text: `FOR CULTURE LEADERS` — white, 10px Arial, uppercase, letter-spacing 3px, centered

### 2. Masthead
- White background
- **Two-column table:** `cq_logo.png` (64×64px) LEFT | title text RIGHT
- Title: `Cultures:` teal bold 30px Georgia + ` In Action` dark normal weight
- Tagline: `Where Culture Operating Systems Come Alive` — 9px Arial, uppercase, letter-spacing 2.5px, muted `#4a4540`

### 3. Date Bar
- Full-width teal bar
- Text: `Jerry Wagner · June 2026` — white, 10px Arial, uppercase, letter-spacing 3px

### 4. Table of Contents
- Intro line above TOC row: `Once a month, you'll get an email from me with this content:`
- **3 equal columns** in order: **My Focus | Cross-Pollination | A Good Read**
- Each column: `3px solid #c9a227` gold top border (not teal)
- Column dividers: `1px solid #ddd9d0`
- Label: teal `#2d7a6c`, 9px Arial, uppercase, letter-spacing 2px, bold
- Description: 11px Georgia, muted `#4a4540`, `font-style:normal`

### 5. Welcome Intro
- White background
- Full copy per spec 6.5
- Ends with `Jerry Wagner`

### 6. MY FOCUS — What If (teal bg)
- Section label bar: teal, white `── MY FOCUS ──`
- Teal `#2d7a6c` background for entire block
- `WHAT IF?` heading: Arial, 20px, 800 weight, letter-spacing 4px, uppercase, gold `#c9a227`
- Intro paragraph: muted `#b8d8d2`
- **5 question blocks** — bold white question header, then quote cards:
  - Each quote card: `background: rgba(255,255,255,0.1)`, `border-left: 3px solid #c9a227`, padding 9px 13px, text `#e8f4f1`
  - **Zero numbering or roman numerals on quotes**

### 7. CROSS-POLLINATION (two-column layout)
- Section label bar: teal, white `── CROSS-POLLINATION ──`
- **Two-column table:** `cave_image.jpg` (~240px wide) LEFT | article text RIGHT
- Image: base64 embedded, `display:block`, `alt="Cave paintings at Lascaux"`
- Article title: 17px Georgia bold, dark
- First paragraph: gold highlight block (`background:#fdf5e0`, `border-left:3px solid #c9a227`)
- Arrow separator: `→` in teal between first para and second para
- Second para: regular body text
- Italic questions line (use `font-style:normal` + teal color for visual distinction, NO italic): `Who are we? What do we believe? What do we fear? What do we celebrate?`
- Pull-quote box: `background:#fdf5e0`, `border-left:3px solid #c9a227`, italic-look via Georgia normal: *"The mistake many organizations make is painting animals they have never actually hunted."*
- More body text, then `Continue Reading →` rust link

### 8. A GOOD READ (dark left border)
- Section label bar: teal, white `── A GOOD READ ──`
- Background `#faf8f4`, `border-left:4px solid #1a1714`
- Sub-label: `Forbes Human Resources Council` — 9px Arial, muted, uppercase
- Article title: 19px Georgia bold
- One body paragraph
- Second shorter paragraph about toxic subcultures
- **THE 3 OUTCOMES** section: teal label, `1px solid` top border, then 3 white cards side by side:
  - Frictionless Collaboration
  - Heightened Retention
  - Faster Decision-Making
- `Continue Reading →` rust link

### 9. STORY FROM THE FIELD
- Section label bar: teal, white `── STORY FROM THE FIELD ──`
- Background `#f0ede6`
- Placeholder content with TODO comment

### 10. CTA Block (two-column)
- **Two-column table:** `cq_logo.png` (88×88px) LEFT column (~130px wide) | content RIGHT
- Teal `#2d7a6c` full background
- Eyebrow: `STOP ASKING "WHAT IF?"` — bold white, 9px Arial, uppercase, letter-spacing 2px
- Heading: `Culture Quest Is Ready to Go.` — **gold `#c9a227`**, bold Georgia, 24px
- Body copy: muted `#b8d8d2`, 13px
- Price container: dark box `rgba(0,0,0,0.25)` padding, contains:
  - `$199` — gold, 52px, bold
  - `includes the software, facilitator guide, and online help.` — white bold 13px
- Bold line: `Build your Culture Operating System in 4 hours on your schedule with your team. No consultants.` — white bold 13px
- CTA Button: `GET STARTED →` — background `#c9a227`, dark text `#1a1714`, bold Arial, NO border-radius, **VML fallback**
- Links: `www.culturesinaction.com` · `www.culturequestsoftware.net` — gold, target="_blank"
- Contact note below links: `Name · Email · Company · City · State · Message` — muted small text, TODO comment for form link

### 11. Money-Back Guarantee
- Background `#f0ede6`, top border `1px solid #e2ddd1`
- Two-column: dashed circle badge LEFT | text RIGHT
- Badge: 90×90px, `2px dashed #4a9e8e`, text: MONEY-BACK / 100% / GUARANTEE all teal `#4a9e8e`
- Heading: `We're that confident.` bold Georgia 15px
- Body: `...full $199 is refunded. No hoops, no questions.` — 13px, muted

### 12. See You Next Month
- White background, generous padding
- Full copy per spec 6.12
- Signature: `Gerald (Jerry) Wagner, PhD — Cultures in Action` — 12px, muted

### 13. Share / Invite a Colleague
- Background `#faf8f4`, centered
- Label: `KNOW SOMEONE WHO'D FIND THIS USEFUL?` — teal, 9px Arial, uppercase
- Copy line, then teal `#2d7a6c` button `INVITE A COLLEAGUE`
- Full mailto href per spec 6.13 with `#SIGNUP_URL` placeholder

### 14. Footer
- Teal `#2d7a6c` background
- Links: `www.culturesinaction.com` · `www.culturequestsoftware.net` — gold color, live hrefs, target="_blank"
- Unsubscribe: muted, `href="#"` with Mailjet merge tag TODO comment

---

## Technical Requirements

- `<!DOCTYPE html>`, `<html lang="en">`, UTF-8, viewport meta
- **Inline CSS only** — one `<style>` block for media queries only
- **Table-based layout** with `role="presentation"` on all layout tables
- Horizontal padding: 56px desktop, 24px mobile (media query)
- All `<a>` tags: explicit `href` + `target="_blank"` (except mailto)
- `font-style:italic` — ZERO instances
- No `border-radius` on buttons — Outlook incompatible
- **VML fallback** on CTA Get Started button (standard v:roundrect pattern)
- Images: `alt` text, `display:block`, explicit `width`, `border="0"`
- `cave_image.jpg` — base64 embedded in img src
- `cq_logo.png` — base64 embedded in img src (used in masthead AND CTA)

---

## TODO Placeholders (6 required)

1. `<!-- TODO: REPLACE #CAVE_ARTICLE_URL with the full article URL -->`
2. `<!-- TODO: REPLACE #FORBES_ARTICLE_URL with the Forbes article URL -->`
3. `<!-- TODO: REPLACE #SIGNUP_URL with the newsletter signup page URL -->`
4. `<!-- TODO: REPLACE unsubscribe href with Mailjet merge tag {{unsubscribe_link}} -->`
5. `<!-- TODO: REPLACE image src with hosted URL before Mailjet upload -->`
6. `<!-- TODO: Story from the Field — insert content here -->`

---

## Validation Checklist

- [ ] All 14 sections present in correct order
- [ ] Zero `font-style:italic` in entire file
- [ ] Zero numbering/roman numerals on What If quote blocks
- [ ] All 6 TODO placeholder comments present
- [ ] Both images base64 embedded (cave_image.jpg + cq_logo.png)
- [ ] VML button fallback present on Get Started button
- [ ] All `$199` — zero `$119` remaining
- [ ] All `<a>` tags have explicit `href`
- [ ] All layout tables have `role="presentation"`
- [ ] No `border-radius` on any button
