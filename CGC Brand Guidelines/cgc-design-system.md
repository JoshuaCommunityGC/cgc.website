# Community Golf Club — Design System Specification

**Version:** 1.0  
**Last updated:** April 14, 2026  
**Slogan:** Golf for the People

---

## 1. Color Palette

### Primary Colors

| Name    | Hex       | RGB              | Usage                                  |
|---------|-----------|------------------|----------------------------------------|
| Navy    | `#18375D` | `rgb(24,55,93)`  | Primary brand, headings, dark surfaces |
| Sky     | `#8DB3E2` | `rgb(141,179,226)` | Accents, links, info states, highlights |
| White   | `#FFFFFF` | `rgb(255,255,255)` | Backgrounds, text on dark surfaces     |
| Green   | `#29B554` | `rgb(41,181,84)` | CTAs, success states, active indicators |
| Forest  | `#0B3217` | `rgb(11,50,23)`  | Text on green backgrounds, deep accents |

### Navy Tint Scale

| Stop | Value                       | Token              | Usage                    |
|------|-----------------------------|---------------------|--------------------------|
| 5%   | `rgba(24,55,93, 0.05)`     | `--cgc-navy-05`     | Subtle backgrounds       |
| 10%  | `rgba(24,55,93, 0.1)`      | `--cgc-navy-10`     | Borders, dividers        |
| 20%  | `rgba(24,55,93, 0.2)`      | `--cgc-navy-20`     | Input borders, heavier dividers |
| 50%  | `rgba(24,55,93, 0.5)`      | `--cgc-navy-50`     | Placeholder text, muted labels |
| 70%  | `rgba(24,55,93, 0.7)`      | `--cgc-navy-70`     | Secondary body text      |
| 90%  | `rgba(24,55,93, 0.9)`      | `--cgc-navy-90`     | Near-black text          |
| 100% | `#18375D`                   | `--cgc-navy`        | Full navy                |

### Green Tint Scale

| Stop | Value                       | Token              | Usage                    |
|------|-----------------------------|---------------------|--------------------------|
| 10%  | `rgba(41,181,84, 0.1)`     | `--cgc-green-10`    | Success backgrounds      |
| 20%  | `rgba(41,181,84, 0.2)`     | `--cgc-green-20`    | Success borders          |
| 90%  | `rgba(41,181,84, 0.9)`     | `--cgc-green-90`    | Hover on green buttons   |
| 100% | `#29B554`                   | `--cgc-green`       | Full green               |

### Sky Tint Scale

| Stop | Value                       | Token              | Usage                    |
|------|-----------------------------|---------------------|--------------------------|
| 15%  | `rgba(141,179,226, 0.15)`  | `--cgc-sky-15`      | Info backgrounds, surface cards |
| 30%  | `rgba(141,179,226, 0.3)`   | `--cgc-sky-30`      | Focus rings              |
| 100% | `#8DB3E2`                   | `--cgc-sky`         | Full sky                 |

### Semantic Colors

| Role    | Hex       | Usage              |
|---------|-----------|---------------------|
| Success | `#29B554` | Confirmations, available status |
| Warning | `#E6A817` | Cautions, limited availability  |
| Error   | `#D84040` | Errors, sold out, destructive   |
| Info    | `#8DB3E2` | Informational, tips, reminders  |

---

## 2. Typography

### Font Stack

| Role     | Family              | Fallback                     | Google Fonts / Source         |
|----------|---------------------|------------------------------|-------------------------------|
| Headings | `Montserrat`        | `sans-serif`                 | google fonts or fontsource     |
| Body     | `Source Sans 3`     | `sans-serif`                 | google fonts or fontsource     |
| Mono     | `JetBrains Mono`    | `monospace`                  | google fonts or fontsource     |

### Type Scale

| Level     | Font             | Weight | Size  | Line Height | Letter Spacing | Usage                |
|-----------|------------------|--------|-------|-------------|----------------|----------------------|
| Display   | Montserrat       | 700    | 40px  | 1.1         | -0.02em        | Hero headlines       |
| H1        | Montserrat       | 700    | 32px  | 1.2         | -0.01em        | Page titles          |
| H2        | Montserrat       | 600    | 24px  | 1.3         | 0              | Section headings     |
| H3        | Montserrat       | 600    | 20px  | 1.4         | 0              | Card headings        |
| H4        | Montserrat       | 600    | 16px  | 1.5         | 0.01em         | Sub-headings         |
| Body      | Source Sans 3    | 400    | 16px  | 1.6         | 0              | Paragraphs           |
| Body Bold | Source Sans 3    | 600    | 16px  | 1.6         | 0              | Emphasized body      |
| Small     | Source Sans 3    | 400    | 14px  | 1.5         | 0              | Captions, helper text |
| Overline  | Montserrat       | 600    | 12px  | 1.4         | 0.1em          | Labels (uppercase)   |
| Code      | JetBrains Mono   | 400    | 14px  | 1.5         | 0              | Code, tokens, data   |

### Text Colors

| Token               | Value                       | Usage                     |
|----------------------|-----------------------------|---------------------------|
| `--text-primary`     | `#18375D`                   | Headings, primary body    |
| `--text-secondary`   | `rgba(24,55,93, 0.7)`      | Secondary body, captions  |
| `--text-muted`       | `rgba(24,55,93, 0.5)`      | Placeholders, hints       |
| `--text-inverse`     | `#FFFFFF`                   | Text on dark backgrounds  |
| `--text-on-green`    | `#0B3217`                   | Text on green fills       |

---

## 3. Spacing

### Scale (base: 4px)

| Token   | Value | Usage                        |
|---------|-------|------------------------------|
| `--sp-1`  | 4px   | Tight internal gaps          |
| `--sp-2`  | 8px   | Icon gaps, badge padding     |
| `--sp-3`  | 12px  | Row gaps, grid gaps          |
| `--sp-4`  | 16px  | Card internal padding, sections |
| `--sp-5`  | 20px  | Card padding default         |
| `--sp-6`  | 24px  | Nav link gaps, large internal |
| `--sp-8`  | 32px  | Section spacing              |
| `--sp-10` | 40px  | CTA block padding            |
| `--sp-12` | 48px  | Page section gaps            |
| `--sp-16` | 64px  | Major page sections          |

---

## 4. Border Radius

| Token       | Value    | Usage                          |
|-------------|----------|--------------------------------|
| `--r-xs`    | 4px      | Small elements, code blocks    |
| `--r-sm`    | 6px      | Tags, small inputs             |
| `--r-md`    | 8px      | Buttons, inputs, toasts, badges |
| `--r-lg`    | 12px     | Cards, modals, dropdowns       |
| `--r-xl`    | 16px     | CTA blocks, large containers   |
| `--r-full`  | 9999px   | Pills, avatars, circular       |

---

## 5. Borders & Dividers

| Element         | Value                                     |
|-----------------|-------------------------------------------|
| Default border  | `0.5px solid rgba(24,55,93, 0.1)`         |
| Hover border    | `0.5px solid rgba(24,55,93, 0.2)`         |
| Input border    | `1.5px solid rgba(24,55,93, 0.2)`         |
| Focus border    | `1.5px solid #8DB3E2`                     |
| Error border    | `1.5px solid #D84040`                     |
| Featured border | `2px solid #29B554`                       |
| Divider         | `0.5px solid rgba(24,55,93, 0.1)`         |
| Accent divider  | `0.5px` with `3px left border #29B554`    |

---

## 6. Shadows

| Level     | Value                                | Usage              |
|-----------|--------------------------------------|---------------------|
| None      | `none`                               | Default cards       |
| Elevated  | `0 2px 8px rgba(24,55,93, 0.08)`    | Elevated cards, dropdowns |
| Focus     | `0 0 0 3px rgba(141,179,226, 0.3)`  | Input focus ring    |

---

## 7. Components

### 7.1 Buttons

| Variant    | Background   | Text Color  | Border                        | Radius   | Padding (default) |
|------------|-------------|-------------|-------------------------------|----------|--------------------|
| Primary    | `#18375D`   | `#FFFFFF`   | none                          | `--r-md` | 12px 24px          |
| Secondary  | transparent | `#18375D`   | `1.5px solid #18375D`         | `--r-md` | 12px 24px          |
| Green      | `#29B554`   | `#FFFFFF`   | none                          | `--r-md` | 12px 24px          |
| Ghost      | transparent | `#18375D`   | none                          | `--r-md` | 12px 24px          |
| Icon       | navy 10%    | `#18375D`   | none                          | 50%      | 0 (40x40)          |
| Disabled   | any variant | —           | —                             | —        | opacity: 0.4       |

**Sizes:**

| Size    | Padding      | Font Size |
|---------|-------------|-----------|
| Small   | 8px 16px    | 13px      |
| Default | 12px 24px   | 15px      |
| Large   | 16px 32px   | 17px      |

**Modifiers:** Append `btn-pill` class for `border-radius: 9999px`.

**States:** Hover → lighten/darken 8%. Active → `transform: scale(0.98)`. Disabled → `opacity: 0.4; pointer-events: none`.

**Font:** Source Sans 3, weight 600.

### 7.2 Inputs

| State      | Border                              | Shadow                                  |
|------------|-------------------------------------|------------------------------------------|
| Default    | `1.5px solid rgba(24,55,93, 0.2)`  | none                                     |
| Hover      | `1.5px solid rgba(24,55,93, 0.35)` | none                                     |
| Focused    | `1.5px solid #8DB3E2`              | `0 0 0 3px rgba(141,179,226, 0.3)`      |
| Error      | `1.5px solid #D84040`              | none                                     |
| Disabled   | `1.5px solid rgba(24,55,93, 0.1)`  | none; `opacity: 0.4; bg: navy 5%`       |

**Specs:** Height 40px (36px content + border), padding 10px 14px, font Source Sans 3 400 15px, border-radius `--r-md`, background white, placeholder color navy 50%.

**Label:** Source Sans 3, 14px, weight 600, color navy, margin-bottom 4px.

**Error text:** 12px, `#D84040`, margin-top 4px.

### 7.3 Cards

| Variant   | Background     | Border                       | Shadow                             | Radius   | Padding   |
|-----------|---------------|------------------------------|-------------------------------------|----------|-----------|
| Default   | `#FFFFFF`     | `0.5px solid navy-10`        | none                                | `--r-lg` | 20px      |
| Elevated  | `#FFFFFF`     | `0.5px solid navy-10`        | `0 2px 8px rgba(24,55,93,0.08)`    | `--r-lg` | 20px      |
| Accent    | `#FFFFFF`     | `0.5px` + `3px left #29B554` | none                                | 0 on left, `--r-lg` on right | 20px |
| Dark      | `#18375D`     | none                         | none                                | `--r-lg` | 20px      |
| Surface   | sky 15%       | none                         | none                                | `--r-lg` | 20px      |
| Featured  | `#FFFFFF`     | `2px solid #29B554`          | none                                | `--r-lg` | 20px      |

### 7.4 Badges

| Variant  | Background   | Text Color  | Specs                              |
|----------|-------------|-------------|-------------------------------------|
| Navy     | `#18375D`   | `#FFFFFF`   | 12px, 600 weight, 3px 10px padding |
| Green    | `#29B554`   | `#FFFFFF`   | border-radius: 9999px              |
| Sky      | `#8DB3E2`   | `#18375D`   |                                     |
| Error    | `#D84040`   | `#FFFFFF`   |                                     |
| Warning  | `#E6A817`   | `#5C4200`   |                                     |
| Muted    | navy 10%    | `#18375D`   |                                     |

### 7.5 Tags

Specs: font 12px / 500, padding 4px 10px, border-radius `--r-sm`, border `0.5px solid navy-10`, color navy 70%.

Semantic variants use tinted backgrounds: green-10 + forest text for "available", sky-15 + navy text for info, navy-05 + navy for neutral.

### 7.6 Avatars

| Size  | Dimensions | Font Size | Usage              |
|-------|-----------|-----------|---------------------|
| XS    | 24x24px   | 11px      | Inline mentions     |
| SM    | 32x32px   | 13px      | Lists, stacks       |
| MD    | 40x40px   | 14px      | Cards, profiles     |
| LG    | 48x48px   | 16px      | Headers, detail views |
| XL    | 64x64px   | 20px      | Profile pages       |

**Specs:** `border-radius: 50%`, `font-family: Montserrat`, `font-weight: 600`, `color: white`, `background: navy` (default). Variants: green, sky (with navy text), forest.

**Stack overlap:** `margin-left: -8px` with `border: 2px solid white` on each avatar. Overflow badge uses navy-10 bg with navy text.

### 7.7 Navigation Bar

**Dark variant:**
- Height: 56px
- Background: `#18375D`
- Border-radius: `--r-lg`
- Padding: 0 20px
- Logo: Montserrat 700, 15px, white
- Links: Source Sans 3, 14px; active = white 500, inactive = white 60%
- CTA button: green, pill, small

**Light variant:**
- Background: white
- Border: `0.5px solid navy-10`
- Active link: navy, `border-bottom: 2px solid #29B554`
- Inactive: navy 50%
- CTA button: primary navy, pill, small

### 7.8 Links

| Variant     | Color      | Decoration                             |
|-------------|-----------|----------------------------------------|
| Default     | `#18375D` | underline, `text-underline-offset: 3px` |
| Green       | `#29B554` | underline, `text-underline-offset: 3px` |
| Sky         | `#8DB3E2` | underline, `text-underline-offset: 3px` |
| Small muted | navy 50%  | underline, font-size 13px              |

### 7.9 Dividers

| Type           | Spec                                                    |
|----------------|---------------------------------------------------------|
| Default        | `height: 0.5px; background: navy-10`                   |
| Heavy          | `height: 0.5px; background: navy-20`                   |
| Labeled        | Flex row with text centered between two 0.5px lines     |
| Accent         | `0.5px` line with `border-left: 3px solid #29B554`     |

---

## 8. Themed Components (Vibes)

### 8.1 Progress Bars

- Track: `height: 6px; background: navy-10; border-radius: 9999px`
- Fill: same height, rounded, color by context (navy default, green for positive, `#D84040` for critical, sky for info)
- Large variant: `height: 10px`
- Label row: flex space-between, 13px, name left (navy), percentage right (navy 50%)

### 8.2 Status Indicators

**Dot style:** 8px circle + 14px text label, flex align-items center, gap 8px.

| Status       | Dot Color  |
|-------------|-----------|
| Available    | `#29B554` |
| Limited      | `#E6A817` |
| Sold out     | `#D84040` |
| Unavailable  | navy 20%  |

**Pill style:** Dot (6px) + text in a rounded container with tinted background. Padding 6px 12px, border-radius `--r-md`, font-size 13px, font-weight 500.

### 8.3 Toasts / Alerts

- Layout: flex, align-items center, gap 10px
- Padding: 12px 16px
- Border-radius: `--r-md`
- Border-left: 3px solid (contextual color)
- Icon: 16x16 SVG, stroke = contextual color
- Font: 14px

| Type    | Background             | Border     | Text Color |
|---------|------------------------|-----------|-------------|
| Success | green 10%              | `#29B554` | `#0B3217`   |
| Error   | `rgba(216,64,64,0.08)` | `#D84040` | `#8B2020`   |
| Warning | `rgba(230,168,23,0.08)`| `#E6A817` | `#5C4200`   |
| Info    | sky 15%                | `#8DB3E2` | `#18375D`   |

### 8.4 Stat Counters

- Layout: centered text in a rounded surface
- Background: navy-05 (default), green-10, sky-15, or navy (dark)
- Padding: 20px
- Border-radius: `--r-lg`
- Value: Montserrat 700, 32px
- Label: Source Sans 3 400, 13px, navy 50% (or white 60% on dark)
- Grid: `repeat(4, 1fr)`, gap 16px

### 8.5 CTA Blocks

- Background: `#18375D`
- Border-radius: `--r-xl`
- Padding: 40px
- Text-align: center
- Decorative circles: sky 8% and green 6% opacity, positioned absolute, overflow hidden
- Overline: Montserrat 600, 12px, 0.12em tracking, uppercase, sky color
- Headline: Montserrat 700, 32px, white
- Subtext: Source Sans 3, 16px, white 65%, max-width 400px centered
- Buttons: flex row centered, gap 12px

### 8.6 Pricing Cards

Three-column grid (`repeat(3, 1fr)`, gap 16px).

| Tier      | Card Style                                | CTA Button             |
|-----------|------------------------------------------|------------------------|
| Starter   | Default card, centered                   | Secondary, pill, full-width |
| All-access| Featured card (2px green border)         | Green, pill, full-width    |
| Family    | Dark card (navy bg)                      | White bg, navy text, pill  |

Pricing value: Montserrat 700, 36px. Unit suffix: 16px, weight 400, navy 50%.

Feature list: 14px, flex column, gap 8px. Checkmark icon 14x14 SVG stroke `#29B554`. Excluded items use `×` icon stroke navy 20%, text navy 50%.

"Most popular" badge: absolute positioned top -12px, centered, green bg, white text, 11px, 600, pill.

---

## 9. CSS Custom Properties (Full Token Reference)

```css
:root {
  /* Colors */
  --cgc-navy: #18375D;
  --cgc-sky: #8DB3E2;
  --cgc-white: #FFFFFF;
  --cgc-green: #29B554;
  --cgc-forest: #0B3217;

  /* Navy tints */
  --cgc-navy-90: rgba(24, 55, 93, 0.9);
  --cgc-navy-70: rgba(24, 55, 93, 0.7);
  --cgc-navy-50: rgba(24, 55, 93, 0.5);
  --cgc-navy-20: rgba(24, 55, 93, 0.2);
  --cgc-navy-10: rgba(24, 55, 93, 0.1);
  --cgc-navy-05: rgba(24, 55, 93, 0.05);

  /* Green tints */
  --cgc-green-90: rgba(41, 181, 84, 0.9);
  --cgc-green-20: rgba(41, 181, 84, 0.2);
  --cgc-green-10: rgba(41, 181, 84, 0.1);

  /* Sky tints */
  --cgc-sky-30: rgba(141, 179, 226, 0.3);
  --cgc-sky-15: rgba(141, 179, 226, 0.15);

  /* Forest tints */
  --cgc-forest-80: rgba(11, 50, 23, 0.8);

  /* Semantic */
  --cgc-success: #29B554;
  --cgc-warning: #E6A817;
  --cgc-error: #D84040;
  --cgc-info: #8DB3E2;

  /* Typography */
  --font-head: 'Montserrat', sans-serif;
  --font-body: 'Source Sans 3', sans-serif;
  --font-code: 'JetBrains Mono', monospace;

  /* Border radius */
  --r-xs: 4px;
  --r-sm: 6px;
  --r-md: 8px;
  --r-lg: 12px;
  --r-xl: 16px;
  --r-full: 9999px;

  /* Spacing */
  --sp-1: 4px;
  --sp-2: 8px;
  --sp-3: 12px;
  --sp-4: 16px;
  --sp-5: 20px;
  --sp-6: 24px;
  --sp-8: 32px;
  --sp-10: 40px;
  --sp-12: 48px;
  --sp-16: 64px;

  /* Shadows */
  --shadow-elevated: 0 2px 8px rgba(24, 55, 93, 0.08);
  --shadow-focus: 0 0 0 3px rgba(141, 179, 226, 0.3);
}
```

---

## 10. Brand Notes

- **Slogan** — "Golf for the People" should appear prominently in hero sections, CTA blocks, and footer. Set in Montserrat 700, display size.
- **Tone** — Sleek, modern, accessible. The design should feel premium but welcoming, never exclusive or intimidating.
- **Imagery direction** — Highlight facilities (driving ranges, clubhouse, tech-forward booking), technology (online booking UI, digital scoreboards), and diverse membership offerings.
- **Pricing visibility** — Membership tiers should always be front and center. Use the three-tier pricing card pattern with the middle tier featured.
- **Accessibility** — Target WCAG 2.1 AA. All color combinations in this system meet 4.5:1 contrast ratio for normal text. Navy on white = 8.2:1. White on navy = 8.2:1. Forest on green-10 = 7.1:1. White on green = 3.1:1 (use only for large/bold text per AA guidelines).
