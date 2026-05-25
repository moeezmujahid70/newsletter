# Implementation Plan — Cultures In Action Newsletter HTML

## Context

Jerry Wagner (Cultures in Action) needs a single self-contained HTML email newsletter for Mailjet deployment. The design has been fully approved through a visual brainstorming session. This plan converts the approved design spec into the final `cultures_in_action_june2026.html` file.

Design spec: `/Users/moeezmujahid/Projects/newsletter/docs/superpowers/specs/2026-05-25-newsletter-email-design.md`
Assets: `cave_image.jpg`, `cq_logo.png` (both in `/Users/moeezmujahid/Projects/newsletter/`)

---

## Approach

Single-pass build: write the complete HTML file top to bottom, then run validation. Approach A (approved by client).

---

## Pre-Build Steps

1. **Base64-encode both images** using bash:
   ```bash
   base64 -i cave_image.jpg | tr -d '\n'   # → CAVE_B64
   base64 -i cq_logo.png | tr -d '\n'      # → LOGO_B64
   ```
   Store values in variables; embed in `src="data:image/jpeg;base64,CAVE_B64"` and `src="data:image/png;base64,LOGO_B64"`

---

## Build Order (top to bottom, per spec section order)

### Step 1 — HTML Shell
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Cultures In Action — June 2026</title>
  <style>
    /* Media queries only */
    @media only screen and (max-width: 600px) {
      .email-wrapper { width: 100% !important; }
      .content-padding { padding-left: 24px !important; padding-right: 24px !important; }
      .cave-col { display: none !important; }  /* hide image col on mobile */
      .cta-logo-col { display: none !important; }
      .toc-cell { display: block !important; width: 100% !important; }
      .outcome-card { display: block !important; width: 100% !important; }
    }
  </style>
</head>
<body style="margin:0;padding:0;background:#d6d2c8;font-family:Georgia,'Times New Roman',serif;">
  <!-- outer wrapper table 100% width, inner table max 600px centered -->
</body>
</html>
```

### Step 2 — Outer Wrapper Table
- `<table width="100%" role="presentation" style="background:#d6d2c8;">`
- Inner: `<table class="email-wrapper" width="600" role="presentation" align="center" style="max-width:600px;background:#ffffff;">`

### Step 3 — Section 1: Top Bar
- Single-cell row, `background:#2d7a6c`
- `FOR CULTURE LEADERS` — inline style: `color:#fff;font-family:Arial,Helvetica,sans-serif;font-size:10px;letter-spacing:3px;text-transform:uppercase;`

### Step 4 — Section 2: Masthead
- Two-column table (no role, use layout table with role="presentation")
- TD 1: `<img>` cq_logo.png base64, width="64" height="64" style="display:block;"
- TD 2: `Cultures:` span teal bold + ` In Action` dark normal + tagline div below

### Step 5 — Section 3: Date Bar
- Same pattern as top bar, text: `Jerry Wagner · June 2026`

### Step 6 — Section 4: TOC + Welcome intro
- Welcome intro line above TOC in same white-bg cell
- TOC: 3-column table, `border-top:3px solid #2d7a6c` on wrapper
- Each TD: `border-top:3px solid #c9a227` gold, `border-right:1px solid #ddd9d0`
- Column order: **My Focus | Cross-Pollination | A Good Read**
- Labels: teal 9px Arial uppercase bold; Descriptions: 11px Georgia muted, `font-style:normal`

### Step 7 — Section 5: Welcome Body
- White bg, 56px side padding (desktop), 1.75 line height
- Full copy per spec 6.5, ends with `Jerry Wagner`

### Step 8 — Section 6: MY FOCUS — What If
- Section label bar row: teal bg, white `── MY FOCUS ──`
- Full-width teal `#2d7a6c` background cell, 56px side padding
- `WHAT IF?` heading: Arial 20px 800 weight gold `#c9a227`, letter-spacing 4px
- Intro paragraph in muted `#b8d8d2`
- Separator border `1px solid rgba(255,255,255,0.15)` after intro
- **5 question blocks** each as:
  - Bold white question header `<p>`
  - For each quote: `<table role="presentation">` single-cell with `background:rgba(255,255,255,0.1);border-left:3px solid #c9a227`
  - Separator `1px solid rgba(255,255,255,0.1)` between blocks
  - **No numbers, no roman numerals**

### Step 9 — Section 7: CROSS-POLLINATION
- Section label bar: `── CROSS-POLLINATION ──`
- Two-column table `role="presentation"`:
  - TD 1 (cave image): `width="240"` — `<img>` cave_image.jpg base64, `width="240"`, `alt="Cave paintings"`, `display:block`, `border="0"`
  - TD 2 (text): `padding:24px 24px 24px 20px`
    - Article title: 17px bold Georgia
    - First para: `<table>` cell with `background:#fdf5e0;border-left:3px solid #c9a227` highlight block
    - Arrow `→` in teal
    - Second para
    - Questions line (teal `#2d7a6c`, `font-style:normal`)
    - Pull-quote: `<table>` cell with `background:#fdf5e0;border-left:3px solid #c9a227`
    - Body para
    - `Continue Reading →` link: rust `#c84a26`, `href="#CAVE_ARTICLE_URL"`, TODO comment above

### Step 10 — Section 8: A GOOD READ
- Section label bar: `── A GOOD READ ──`
- Outer cell: `background:#faf8f4;border-left:4px solid #1a1714;padding:28px 40px`
- Sub-label: Forbes, 9px Arial muted uppercase
- Article title: 19px bold Georgia
- Body paragraph
- Toxic subcultures paragraph (smaller, muted)
- "THE 3 OUTCOMES" label: teal 9px Arial, `border-top:1px solid #e0dbd0`, padding-top 14px
- 3-column outcome cards table: each `<td>` white bg, `border:1px solid #e0dbd0`, padding 12px
  - Frictionless Collaboration / Heightened Retention / Faster Decision-Making
- `Continue Reading →` link: rust, `href="#FORBES_ARTICLE_URL"`, TODO comment above

### Step 11 — Section 9: STORY FROM THE FIELD
- Section label bar: `── STORY FROM THE FIELD ──`
- `background:#f0ede6`, TODO comment + placeholder `<p>`

### Step 12 — Section 10: CTA Block
- Two-column table `role="presentation"`, full teal `#2d7a6c` background:
  - TD 1 (`width="130"`): `cq_logo.png` base64, 88×88px, centered, `alt="Culture Quest"`
  - TD 2 (content, text-align:center):
    - Eyebrow: `STOP ASKING "WHAT IF?"` — bold white, 9px Arial, uppercase, letter-spacing 2px
    - Heading: `Culture Quest Is Ready to Go.` — gold `#c9a227`, bold Georgia 24px
    - Body copy: muted `#b8d8d2` 13px
    - Price table cell: `background:rgba(0,0,0,0.25)`, `$199` in gold 52px bold + sub-label white bold 13px
    - Bold line: white bold 13px
    - **VML button** (Get Started →) — see VML pattern below
    - Links line: gold color, live hrefs, `target="_blank"`
    - Contact note: `Name · Email · Company · City · State · Message` — muted 10px + TODO comment

#### VML Button Pattern (Get Started →)
```html
<!-- [if mso]>
<v:roundrect xmlns:v="urn:schemas-microsoft-com:vml"
  href="https://www.culturequestsoftware.net"
  style="height:50px;v-text-anchor:middle;width:200px;"
  arcsize="0%" fillcolor="#c9a227" strokecolor="#c9a227">
  <w:anchorlock/>
  <center style="color:#1a1714;font-family:Arial,sans-serif;font-size:14px;font-weight:bold;">GET STARTED →</center>
</v:roundrect>
<![endif]-->
<!--[if !mso]><!-->
<a href="https://www.culturequestsoftware.net" target="_blank"
   style="background:#c9a227;color:#1a1714;font-family:Arial,Helvetica,sans-serif;
          font-size:14px;font-weight:800;letter-spacing:1px;text-transform:uppercase;
          padding:16px 36px;text-decoration:none;display:inline-block;">
  GET STARTED →
</a>
<!--<![endif]-->
```

### Step 13 — Section 11: Money-Back Guarantee
- `background:#f0ede6`, `border-top:1px solid #e2ddd1`
- Two-column table: dashed circle LEFT | text RIGHT
- Circle: `<td width="110">` — inline `<table>` 90×90px, `border:2px dashed #4a9e8e`, `border-radius:50%` (CSS only, not button — OK for non-Outlook elements), stacked text: MONEY-BACK / 100% / GUARANTEE all teal `#4a9e8e`
- Text TD: `We're that confident.` bold + body copy with `$199`

### Step 14 — Section 12: See You Next Month
- White bg, 56px padding
- Full copy per spec 6.12
- Signature line: `Gerald (Jerry) Wagner, PhD — Cultures in Action` — 12px muted

### Step 15 — Section 13: Invite a Colleague
- `background:#faf8f4`, centered, 56px padding
- Label: `KNOW SOMEONE WHO'D FIND THIS USEFUL?` — teal 9px Arial uppercase
- Copy line
- Teal button: `INVITE A COLLEAGUE` — `background:#2d7a6c`, white, no border-radius, **no VML needed** (secondary button)
- Full mailto href per spec 6.13: `mailto:?subject=...&body=...#SIGNUP_URL` + TODO comment

### Step 16 — Section 14: Footer
- `background:#2d7a6c`
- Links: `www.culturesinaction.com` · `www.culturequestsoftware.net` — gold `#c9a227`, live hrefs, `target="_blank"`
- Unsubscribe line: muted, `href="#"` + TODO comment `<!-- TODO: REPLACE WITH MAILJET MERGE TAGS -->`

---

## Post-Build Validation

Run through this checklist before declaring done:

1. `grep -c "font-style:italic" cultures_in_action_june2026.html` → must be **0**
2. `grep -c "\$119" cultures_in_action_june2026.html` → must be **0**
3. Count TODO comments → must be **6**
4. Confirm `v:roundrect` present (VML fallback) → must be **1**
5. Confirm `data:image/jpeg;base64,` present (cave image) → must be **1**
6. Confirm `data:image/png;base64,` present (logo) → must be **2** (masthead + CTA)
7. All 14 section label bars present
8. No `<a>` without `href`
9. All layout `<table>` elements have `role="presentation"`
10. No `border-radius` on button elements

---

## Output

Single file: `/Users/moeezmujahid/Projects/newsletter/cultures_in_action_june2026.html`

Post-build output checklist (to print after writing file):
```
✅ Sections present: [list all 14]
✅ Italic instances: 0
✅ Numbered/roman numeral instances in What If: 0
✅ Placeholder TODO comments: 6
✅ Base64 images embedded: 2 (cave + logo ×2)
✅ VML button fallback: present
✅ All $199 — no $119 remaining
```
