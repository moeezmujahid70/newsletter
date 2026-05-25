# Newsletter Build Spec — Cultures In Action

## June 2026 Issue

---

## 1\. WHAT YOU ARE BUILDING

A single self-contained HTML email newsletter for deployment in **Mailjet**. One `.html` file. Table-based layout. Inline CSS only. No JavaScript. No external stylesheets.

**Max width:** 600px centered on a warm off-white background.

**Build approach:** Full rebuild from scratch. The primary visual reference is `pdf_reference.pdf` (the client-approved PDF). All design decisions — layout, spacing, section dividers, image placement, type hierarchy — must match that PDF. The color palette, content, and component specs below are derived from it and take precedence where the PDF is ambiguous.

---

---

## 3\. COLOR PALETTE

| Token | Hex | Used For |
| :---- | :---- | :---- |
| Teal primary | `#2d7a6c` | Top bar, date bar, section labels, TOC borders, dividers |
| Off-white bg | `#f5f2ec` | Email body background |
| Outer bg | `#ddd9d0` | Outer wrapper background |
| Dark text | `#1a1714` | Headings, body copy |
| Muted text | `#4a4540` | Secondary body, TOC descriptions |
| Rust/orange | `#c84a26` | CTA button, "Continue Reading" links, underline accents |
| Gold | `#c9a227` | Price ($199) in CTA section |
| Warm section bg | `#f0ede6` | Money-back guarantee row, alternating section tint |
| Dark CTA bg | `#2a2520` | What If section \+ CTA block background |
| White | `#ffffff` | Text on dark backgrounds |

---

## 4\. TYPOGRAPHY

- **Font stack:** `Georgia, 'Times New Roman', serif` for all body and headings  
- **Label font:** `Arial, Helvetica, sans-serif` for ALL caps labels and metadata only  
- **NO italic** (`font-style:italic`) anywhere in the file — zero exceptions  
- **Line height:** 1.7 for body paragraphs, 1.1 for large headings  
- **Letter spacing:** 2-3px on uppercase labels only

---

## 5\. SECTION ORDER (top to bottom)

1\.  Top bar

2\.  Masthead / Logo

3\.  Date bar

4\.  Table of Contents (3 columns)

5\.  Welcome intro

6\.  ── MY FOCUS ── (What If section — dark background)

7\.  ── CROSS-POLLINATION ── (Cave paintings — truncated)

8\.  ── A GOOD READ ── (Forbes article — truncated)

9\.  ── STORY FROM THE FIELD ── (placeholder)

10\. CTA block (dark background)

11\. Money-back guarantee

12\. See You Next Month sign-off

13\. Share / Invite a Colleague button

14\. Footer links \+ unsubscribe

---

## 6\. SECTION SPECS

### 6.1 Top Bar

- Background: `#2d7a6c`  
- Text: `FOR CULTURE LEADERS` — white, 10px, letter-spacing 3px, uppercase, Arial

### 6.2 Masthead

- `Cultures:` in teal `#2d7a6c`, bold — `In Action` in dark `#1a1714`, normal weight  
- Font size: 32px Georgia  
- Tagline below: `Where Culture Operating Systems Come Alive` — 11px Arial, uppercase, letter-spacing 2px, color `#4a4540`

### 6.3 Date Bar

- Full-width bar inside padding: background `#2d7a6c`  
- Text: `Jerry Wagner · June 2026` — white, 10px Arial, uppercase, letter-spacing 3px

### 6.4 Table of Contents

- 3 equal columns, separated by `1px solid #d6d0c4` vertical dividers  
- Top border: `2px solid #2d7a6c`  
- Each cell: label in teal uppercase 8px Arial, description in 11px Georgia dark  
- Labels: `A Good Read` / `Cross-Pollination` / `My Focus`

### 6.5 Welcome Intro

- Copy (exact):  
    
  Once a month, you'll get an email from me with this content:  
    
  A Good Read — An article worth your time. Cross-Pollination — Culture connections not found elsewhere. My Focus — What I'm thinking about and working on.  
    
  Sending this to you each month is fun for me. I hope it feeds both your practical mind and your creative curiosity.  
    
  Jerry Wagner

### 6.6 MY FOCUS — What If Section

- Section label row at top: teal bg `#2d7a6c`, white text `MY FOCUS`, 9px Arial uppercase  
- Dark background `#2a2520` for the entire What If block  
- Match the layout visible in `pdf_reference.pdf` exactly for this section  
- **Rebuild this section from scratch** — do not reference any prior HTML file

**Full content to render:**

Header:

WHAT IF? Imagine a workplace culture where everyone knows the rules — and believes in them. How would you answer these "What if's?" See how others might answer.

Five question blocks (bold question header, then quote responses as plain unlabeled items — no numbers, no roman numerals):

**What if you knew exactly how decisions are made?**

- "I'd stop wondering if the rules apply to everyone — or just to me."  
- "I'd finally have something to point to when things don't add up."  
- "I wouldn't have to waste time playing political guessing games."  
- "We'd stop losing momentum to endless committees and shifting goalposts."

**What if you knew exactly how people were expected to treat each other?**

- "I'd know this isn't just a nice-sounding value on a wall."  
- "I'd feel safer speaking up — because I'd know what's expected of everyone."  
- "It means boundaries are clear, and toxic behavior can't just be ignored or hidden."  
- "I wouldn't have to brace myself before walking into difficult meetings."  
- "We could handle disagreements directly and productively without the passive-aggressive fallout."  
- "I'd stop dreading the conversations I've been putting off for months."

**What if you helped shape the decision making and behavioral standards?**

- "I'd believe the culture is real — not just something management wrote."  
- "I'd actually bother to give feedback, because I'd know it goes somewhere."  
- "I'd feel like a true co-owner of the environment."  
- "I'd stop assuming nothing will change — because I'd be part of changing it."

**What if all of that lived in one place called a Culture Operating System?**

- "It would cut out the fluff and give us a single source of truth for how we actually operate day-to-day."  
- "It makes culture something you can actually point to, update, and use — not just talk about."

**What if a small group in your team could build it in 4 hours of their meeting time (no external consultants) and $199 expense?**

- "I'd want to know why we haven't done it already."  
- "I'd show it to colleagues and friends and tell them they must take a look."  
- "I'd realize great culture doesn't have to be slow, painful, or expensive to build."

### 6.7 CROSS-POLLINATION — Cave Paintings

- Section label: `CROSS-POLLINATION` — teal uppercase label, same style as other section labels  
    
- Full-width cave image (`cave_image.jpg`) — 600px wide, no padding, flush edge to edge within the content column  
    
- Article title: `What 17,000-Year-Old Paintings Can Teach Us About Building Something That Lasts`  
    
- Show ONLY these two paragraphs then truncate:  
    
  Long before companies had core values or team-building retreats, there were people huddled around a fire, pressing pigment into stone.  
    
  The cave painters of Lascaux, Altamira, and Chauvet weren't decorating. They were answering the most urgent questions any group must answer together: Who are we? What do we believe? What do we fear? What do we celebrate?  
    
- Then: `Continue Reading →` — rust color `#c84a26`, href=`#CAVE_ARTICLE_URL` (placeholder with comment)

### 6.8 A GOOD READ — Forbes Article

- Section label: `A GOOD READ` — teal uppercase label  
    
- Sub-label: `Forbes Human Resources Council` — 9px Arial, muted color `#4a4540`  
    
- Article title: `Do You Have a Culture Operating System? 10 Steps and 3 Outcomes`  
    
- Show ONLY this paragraph then truncate:  
    
  Corporate culture can no longer be a nebulous concept defined by ping-pong tables and vague mission statements. Forward-thinking organizations are now architecting a deliberate Culture Operating System — a defined set of behaviors, rituals, and feedback loops that dictate how a company functions at its core.  
    
- Then: `Continue Reading →` — rust color `#c84a26`, href=`#FORBES_ARTICLE_URL` (placeholder with comment)

### 6.9 STORY FROM THE FIELD

- Section label: `STORY FROM THE FIELD` — teal uppercase label  
    
- Full-width tinted block background `#f0ede6`  
    
- Content: placeholder only  
    
  \<\!-- STORY FROM THE FIELD — Content to be provided by client \--\>  
    
  \<p style="color:\#4a4540; font-style:normal;"\>\[Content coming — insert story here\]\</p\>

### 6.10 CTA Block

- Background: `#2a2520` (same dark as What If)  
- Heading: `Stop Asking "What If?"` — white, bold Georgia, 28px  
- Subheading: `Culture Quest Is Ready to Go.` — white, bold Georgia, 22px (per client PPTX: bold white)  
- Supporting copy: `Culture Quest is the platform for teams to build Culture Operating Systems. It's not a concept. It's the real McCoy waiting for your move.` — muted `#d6cebd`, 15px  
- Price line: `$199` — **gold `#c9a227`**, bold, 58px (dominant, per client confirmation $199 is correct)  
- Price sub-label: `includes the software, facilitator guide, and online help.` — white, bold, 15px (per client PPTX: bold)  
- Second line: `Build your Culture Operating System in 4 hours on your schedule with your team. No consultants.` — white, bold, 15px  
- CTA Button: `Get Started →` — background `#c84a26`, white text, bold, no border-radius, padding 20px 36px, link to `https://www.culturequestsoftware.net`  
- Links below button: `www.culturesinaction.com` and `www.culturequestsoftware.net` — both live, white with rust underline, target="\_blank"

### 6.11 Money-Back Guarantee

- Background: `#f0ede6`, top border `1px solid #e2ddd1`  
- Layout: dashed circle badge LEFT \+ text RIGHT (two-column table)  
- Badge: 86x86px circle, `2px dashed #4a9e8e` border, contains stacked text: `MONEY-BACK` / `100%` / `GUARANTEE` — all teal `#4a9e8e`  
- Heading: `We're that confident.` — bold Georgia, 16px, dark  
- Body: `If your team completes the process and isn't completely satisfied, the full $199 is refunded. No hoops, no questions.` — 14px Georgia, muted

### 6.12 See You Next Month

- Warm background `#f5f2ec`, generous padding  
    
- Copy (exact):  
    
  Thank you so much for taking a few moments out of your busy schedule to look at this inaugural note. I hope you read something that might help in your work and something that piqued your interest. I look forward to connecting with you in your inbox again next month\!  
    
- Signature: `Gerald (Jerry) Wagner, PhD — Cultures in Action` — smaller, muted

### 6.13 Share / Invite a Colleague

- Section label: `KNOW SOMEONE WHO'D FIND THIS USEFUL?` — teal uppercase label, 9px Arial  
- Short line: `Click below and we'll do the rest — your email app opens with everything pre-filled.` — 14px Georgia  
- Button: `Invite a Colleague` — styled same as CTA button but background `#2d7a6c` (teal), white text  
- The full mailto href (use exactly as-is, just replace `yournewsletter.com` with `#SIGNUP_URL` placeholder):

mailto:?subject=A%20newsletter%20worth%20your%20inbox%20space\&body=Hey\!%20I've%20been%20following%20this%20newsletter%20for%20a%20while%20and%20always%20find%20something%20worth%20thinking%20about.%20It's%20one%20I%20look%20forward%20to%20getting%20and%20think%20you%20might%20also.%20I%20don't%20forward%20things%20often%2C%20but%20this%20one%20is%20genuinely%20worth%20it.%20Give%20it%20a%20look%3A%20%23SIGNUP\_URL

### 6.14 Footer

- Background: `#2a2520`  
- Links: `www.culturesinaction.com` · `www.culturequestsoftware.net` — white, rust underline, live hrefs  
- Unsubscribe line: `Unsubscribe · Update Preferences` — muted, `href="#"` placeholders with comment `<!-- REPLACE WITH MAILJET MERGE TAGS -->`

---

## 7\. GLOBAL TECHNICAL REQUIREMENTS

- `<!DOCTYPE html>` \+ proper `<html lang="en">`, `<head>`, `<body>` tags  
- `<meta charset="UTF-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1.0">`  
- **Inline CSS only** — Mailjet strips `<style>` blocks (keep a minimal `<style>` block for media queries only, since Mailjet preserves those)  
- **Table-based layout** — `<table role="presentation">` for all layout tables  
- No JavaScript anywhere  
- All `<a>` tags have explicit `href` and `target="_blank"` (except mailto)  
- No `border-radius` on buttons — Outlook does not support it  
- VML fallback for the CTA button (copy the VML pattern from `WhatIf_Email_FINAL.html`)  
- `font-style:italic` — ZERO instances anywhere in the file  
- Horizontal padding on content: 56px left/right on desktop, 24px on mobile via media query  
- Image tags: `alt` text on every image, `display:block`, explicit `width` and `border=0`

---

## 8\. PLACEHOLDERS — Flag These Clearly in the HTML

Add an HTML comment above each placeholder so Jerry can find them easily:

\<\!-- TODO: REPLACE \#CAVE\_ARTICLE\_URL with the full article URL \--\>

\<\!-- TODO: REPLACE \#FORBES\_ARTICLE\_URL with the Forbes article URL \--\>

\<\!-- TODO: REPLACE \#SIGNUP\_URL with the newsletter signup page URL \--\>

\<\!-- TODO: REPLACE unsubscribe href with Mailjet merge tag {{unsubscribe\_link}} \--\>

\<\!-- TODO: REPLACE image src with hosted URL before Mailjet upload \--\>

\<\!-- TODO: Story from the Field — insert content here \--\>

---

