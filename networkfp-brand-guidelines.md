# Network FP — Brand & Design Language Guidelines

Source: scraped from `networkfp.com` (homepage HTML + Elementor-generated CSS, including `wp-content/uploads/elementor/css/post-27.css`). These are observed tokens extracted from the live site — paste this file into Claude design tools, Figma plugins, or any design assistant to reproduce the look.

---

## 1. Brand Overview

- **Name:** Network FP
- **Tagline:** *"India's Most Trusted Career-Accelerator for PFPs"* (Personal Financial Planners)
- **Category:** Education / professional certification for Indian financial advisors
- **Personality:** Trusted, ambitious, professional but approachable, growth-oriented, community-led
- **Brand voice signals from site copy:** "Become a Trusted…", "Practical Learning", "Verified Credentials", "Thriving Community of 1,600+ professionals"

---

## 2. Color System

These four are the Elementor "global" tokens — they are the canonical palette.

| Token | Hex | Role |
|---|---|---|
| `--color-primary` | **`#FF5000`** | Primary brand orange — CTAs, highlights, active states |
| `--color-secondary` | **`#053C6D`** | Deep navy — headings, supporting hero areas |
| `--color-accent` | **`#333333`** | Near-black — body headings, nav text |
| `--color-text` | **`#767676`** | Medium gray — body copy |

### Supporting / surface palette (observed in stylesheets)

| Hex | Usage |
|---|---|
| `#FFFFFF` | Default background |
| `#FFF8F5` | Soft peach/cream tint — hover backgrounds, subtle sections |
| `#FAFAFA` / `#F9F9FF` | Off-white section backgrounds |
| `#DCDCDC` | Borders, dividers |
| `#2B2523` | Deep brown-black, alternate text color |
| `#353535` | Dropdown/menu text |
| `#D7E7DF` | Mint/sage — accent for callouts |
| `#0C4DA2`, `#043B72`, `#0A3252`, `#004A80` | Blue scale (data viz, secondary surfaces) |
| `#FFAC33` | Warm amber accent (ratings, badges) |

### Recommended semantic mapping
```
brand.primary    = #FF5000
brand.secondary  = #053C6D
text.heading     = #333333
text.body        = #767676
text.muted       = #6E6D5E
surface.base     = #FFFFFF
surface.tint     = #FFF8F5
surface.alt      = #F9F9FF
border.default   = #DCDCDC
```

---

## 3. Typography

The site uses a layered font stack. Lato dominates (≈250+ uses); the others appear for headings and display moments.

| Role | Family | Fallback |
|---|---|---|
| **Primary (UI, body, nav, buttons)** | **Lato** | sans-serif |
| **Secondary (long-form headings, alt sections)** | **Mulish** | sans-serif |
| **Accent / display** | **DM Sans** | sans-serif |
| **Decorative display (rare, hero moments)** | **The Youngest** | sans-serif |
| **Editorial serif (sparingly)** | **Young Serif** / Roboto Slab | serif |

### Type scale (observed font-sizes, px)
`12 · 14 · 16 (body) · 18 · 20 · 22 · 24 · 26 · 32 · 36 · 42 · 44 · 48 · 56 · 60 · 64 · 72 · 80`

A clean scale to copy:
```
xs    12px   labels, tags, button micro
sm    14px   captions
base  16px   body
md    18px   lead paragraph
lg    20–22  small subheads
xl    24–26  h4
2xl   32–36  h3
3xl   42–48  h2
4xl   56–64  h1
5xl   72–80  hero display
```

### Weights
- Body: 400 (regular)
- Emphasis / nav / buttons: **500–700**
- Display headings: 700+

### Line height
- Headings: `1em` (tight, observed on buttons & nav)
- Body: `1.4–1.6` (assumed default; not aggressively overridden)

---

## 4. Buttons

Two clear button styles drive the entire site.

### Primary Button (filled orange)
```css
background: #FF5000;
color: #FFFFFF;
font-family: "Lato", sans-serif;
font-size: 12px;
font-weight: 700;
line-height: 1em;
border: 1px solid #FF5000;
border-radius: 8px;
padding: 12px 16px;
```
Used for: "Book A Demo", "Join for Free", "Explore QPFP Program"

### Secondary Button (outlined orange)
```css
background: #FFFFFF;
color: #FF5000;
fill: #FF5000;
font-family: "Lato", sans-serif;
font-size: 12px;
font-weight: 700;
line-height: 1em;
border: 1px solid #FF5000;
border-radius: 8px;
padding: 12px 16px;
```
Used for: "Become a ProMember", "Explore & Buy Tickets"

### Mobile button padding
`padding: 8px 12px;` (smaller compact form factor)

---

## 5. Radius, Borders, Shadows

### Border radius scale
```
sm   4px      inputs, small chips
md   8px      buttons (default)
lg   12px     cards
xl   16px     dropdown menus, large cards
2xl  20px
3xl  30px     pill shapes
full 50% / 100%   avatars, circular icons
```

### Dividers / Borders
- Light divider: `1px solid #DCDCDC`
- Used between dropdown items, section breaks

### Shadows
- **Header / floating surface:** `box-shadow: 0px 1px 4px 0px rgba(48, 48, 48, 0.16);`
- **Hover/glow accent:** `box-shadow: 0 0 0 var(--glow-size, 15px) currentColor;` (used for pulsing CTA effects)
- Default: no shadow on cards (clean, flat aesthetic)

---

## 6. Layout & Spacing

### Header
- Vertical padding: 12px
- Horizontal padding: 40px desktop / 20px tablet / 10px mobile
- Background: `#FFFFFF` with the signature subtle shadow above
- Nav font: Lato 16px / 500 (15px ≤1366px)

### Containers
- Mobile-first responsive with breakpoints at **767px**, **1024px**, **1366px**
- Flex-based layout (gap typically `10–20px`)

### Spacing scale (pragmatic, matches observed gaps/padding)
`0 · 4 · 8 · 10 · 12 · 16 · 20 · 24 · 32 · 40 · 48 · 64`

---

## 7. Imagery & Iconography

- **Logos / brand marks**: SVG, sharp edges, simple wordmarks
- **Illustration style**: SVG-based hero graphics, soft and approachable
- **Photography**: real people, testimonials with photos + location captions ("…, Mumbai")
- **Icon set**: Font Awesome (loaded via Elementor); icons inherit text color and the primary orange in active states

---

## 8. Components & Patterns

- **Cards:** white background, 12–16px radius, optional soft shadow, padded ~20–24px
- **Testimonial carousel:** photo + name + location, swipeable (Swiper.js)
- **Stat counters:** large numerals (often 60–80px) in primary or secondary color, small label under
- **Nav menu dropdown:** rounded bottom-left/right `16px`, soft shadow, item rows separated by `#DCDCDC` borders, hover background `#FFF8F5`
- **Section rhythm:** hero → social proof → 3-column program cards → testimonials → final CTA

---

## 9. Tone of Voice

- Direct, aspirational, action-led: imperative verbs ("Become a Trusted…", "Explore", "Join")
- Credibility-heavy: numbers, certifications (NISM VA / NISM XIII), member counts, city counts
- Warm + professional — no jargon dump, no hype, no all-caps shouting
- Capitalize key brand terms ("Practical Learning", "Verified Credentials", "Thriving Community")

---

## 10. Copy-paste Tokens (for design tools)

### CSS variables
```css
:root {
  /* color */
  --color-primary: #FF5000;
  --color-secondary: #053C6D;
  --color-accent: #333333;
  --color-text: #767676;
  --color-bg: #FFFFFF;
  --color-bg-tint: #FFF8F5;
  --color-border: #DCDCDC;

  /* typography */
  --font-primary: "Lato", sans-serif;
  --font-secondary: "Mulish", sans-serif;
  --font-display: "DM Sans", sans-serif;
  --font-decorative: "The Youngest", sans-serif;

  /* radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;

  /* shadow */
  --shadow-header: 0px 1px 4px 0px rgba(48,48,48,.16);

  /* button */
  --btn-padding: 12px 16px;
  --btn-font-size: 12px;
  --btn-font-weight: 700;
}
```

### Tailwind config snippet
```js
theme: {
  extend: {
    colors: {
      primary: '#FF5000',
      secondary: '#053C6D',
      accent: '#333333',
      muted: '#767676',
      tint: '#FFF8F5',
      border: '#DCDCDC',
    },
    fontFamily: {
      sans: ['Lato', 'sans-serif'],
      display: ['DM Sans', 'sans-serif'],
      alt: ['Mulish', 'sans-serif'],
    },
    borderRadius: { sm:'4px', md:'8px', lg:'12px', xl:'16px' },
    boxShadow: { header: '0 1px 4px 0 rgba(48,48,48,.16)' },
  }
}
```

### JSON design tokens (Figma Tokens / Style Dictionary friendly)
```json
{
  "color": {
    "brand": { "primary": "#FF5000", "secondary": "#053C6D" },
    "text":  { "heading": "#333333", "body": "#767676", "muted": "#6E6D5E" },
    "surface": { "base": "#FFFFFF", "tint": "#FFF8F5", "alt": "#F9F9FF" },
    "border": { "default": "#DCDCDC" }
  },
  "font": {
    "primary": "Lato",
    "secondary": "Mulish",
    "display": "DM Sans",
    "decorative": "The Youngest"
  },
  "radius":  { "sm": 4, "md": 8, "lg": 12, "xl": 16 },
  "spacing": [0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64],
  "shadow":  { "header": "0 1px 4px 0 rgba(48,48,48,.16)" }
}
```

---

## 11. Prompt for Claude / AI Design Tools

> Design in the **Network FP** style: an Indian professional-education brand. Use **vibrant orange `#FF5000`** as the primary action color against a clean white canvas, with **deep navy `#053C6D`** as secondary and **`#333333` headings on `#767676` body text**. Typeface is **Lato** throughout (Mulish for long-form, DM Sans for display). Buttons are **8px radius, 12px Lato 700**, filled orange for primary and white-with-orange-outline for secondary. Layout is generous, card-based with **12–16px radius**, soft white surfaces with the occasional **`#FFF8F5`** peach tint, and a subtle `0 1px 4px rgba(48,48,48,.16)` header shadow. Tone is **trusted, aspirational, credibility-driven** — lead with numbers, certifications, and member testimonials. Avoid: heavy gradients, dark mode, playful illustrations, or skeuomorphism.
