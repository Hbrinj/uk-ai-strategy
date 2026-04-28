# Personal Design Language Specification

---

## 1. Principles

Every element exists to serve the content — if it doesn't clarify, orient, or emphasize, it gets cut. Warmth is the differentiator: dark interfaces feel inviting, not sterile, through deliberate use of warm neutrals and restrained coral accents. Typography carries the hierarchy so decoration doesn't have to.

---

## 2. Color Tokens

| Token Name | Hex Value | Usage Rule |
|---|---|---|
| `bg-base` | `#151210` | Page/slide background. Default dark surface. |
| `bg-elevated` | `#1E1A17` | Cards, modals, raised containers. One step above base. |
| `surface-primary` | `#2A2421` | Input fields, code blocks, interactive regions. |
| `surface-secondary` | `#352E2A` | Hover states on surfaces, subtle highlights. |
| `text-primary` | `#F5F0EB` | Headlines, body copy, primary labels. Always on dark bg. |
| `text-secondary` | `#9A9998` | Captions, metadata, placeholder text. Minimum contrast role. |
| `accent-coral` | `#DC5040` | CTAs, active states, links, key UI indicators. Primary accent. |
| `accent-burgundy` | `#8B1A0E` | Hover/pressed states on coral elements, deep emphasis borders. |
| `status-danger` | `#E04838` | Error messages, destructive actions, validation failures. |
| `status-success` | `#4A9E6B` | Confirmations, success banners. Muted green — never neon. |
| `border-muted` | `#3A3330` | 1px borders only. Dividers, input outlines at rest. |

---

## 3. Typography Scale

**Display font:** Space Grotesk (geometric grotesque — bold, confident, excellent for large sizes)
**Body font:** Inter (highly legible, large x-height, superior screen rendering)

Scale ratio: 1.25 (Major Third)

| Step Name | Size (px) | Weight | Line Height | Usage |
|---|---|---|---|---|
| `display-xl` | 72px | 700 | 1.05 | Hero headlines, slide titles |
| `display` | 56px | 700 | 1.1 | Section heroes, landing page statements |
| `heading-1` | 40px | 600 | 1.15 | Page titles, major section headers |
| `heading-2` | 32px | 600 | 1.2 | Sub-sections, card titles on slides |
| `heading-3` | 24px | 600 | 1.25 | Component headers, sidebar titles |
| `body` | 16px | 400 | 1.6 | Paragraphs, descriptions, long-form content |
| `body-small` | 14px | 400 | 1.5 | Secondary descriptions, list items |
| `caption` | 12px | 400 | 1.4 | Timestamps, footnotes, image credits |
| `label` | 11px | 600 | 1.3 | Uppercase only. Tags, badges, nav categories. Letter-spacing: 0.08em |

---

## 4. Spacing Scale

Base unit: 8px

| Token | Value | Usage Example |
|---|---|---|
| `space-1` | 4px | Inline icon-to-text gap, badge internal padding |
| `space-2` | 8px | Tight element grouping, caption margin-top |
| `space-3` | 12px | Input internal padding, tag padding |
| `space-4` | 16px | Default gap between related elements |
| `space-5` | 24px | Card internal padding, paragraph spacing |
| `space-6` | 32px | Section sub-group separation |
| `space-7` | 48px | Major section breaks on pages |
| `space-8` | 64px | Top-level page section separation |
| `space-9` | 96px | Hero vertical padding, slide content zones |
| `space-10` | 128px | Page-level vertical rhythm, footer separation |

---

## 5. Component Patterns

### button-primary
- Background: `accent-coral`
- Text: `text-primary` at `body` size, weight 600
- Border: none
- Border-radius: 6px
- Padding: `space-3` vertical, `space-5` horizontal
- Hover: background shifts to `accent-burgundy`, 150ms ease-out

### button-secondary
- Background: transparent
- Text: `text-primary` at `body` size, weight 500
- Border: 1px solid `border-muted`
- Border-radius: 6px
- Padding: `space-3` vertical, `space-5` horizontal
- Hover: border-color shifts to `text-secondary`, background to `surface-primary`, 150ms ease-out

### card
- Background: `bg-elevated`
- Text: `text-primary` (title), `text-secondary` (description)
- Border: 1px solid `border-muted`
- Border-radius: 8px
- Padding: `space-5` all sides
- Hover: border-color shifts to `accent-burgundy`, 200ms ease-out

### input-field
- Background: `surface-primary`
- Text: `text-primary`; placeholder in `text-secondary`
- Border: 1px solid `border-muted`
- Border-radius: 6px
- Padding: `space-3` vertical, `space-4` horizontal
- Focus: border-color shifts to `accent-coral`, no box-shadow

### nav-item
- Background: transparent
- Text: `text-secondary` at `body-small` size, weight 500
- Border: none
- Border-radius: 4px
- Padding: `space-2` vertical, `space-3` horizontal
- Hover/active: text shifts to `text-primary`, background to `surface-primary`

### tag/badge
- Background: `surface-secondary`
- Text: `text-primary` at `label` size, uppercase
- Border: none
- Border-radius: 4px
- Padding: `space-1` vertical, `space-2` horizontal
- Hover: background shifts to `accent-burgundy`

### divider
- Background: `border-muted`
- Height: 1px, full width
- Margin: `space-6` vertical
- No hover state. Never use with border — it is the border.

---

## 6. Layout Grid

### Website
- Max-width: 1200px
- Columns: 12
- Gutter: 24px
- Margin: 48px (desktop), 24px (tablet), 16px (mobile)
- Content column for long-form: 8 of 12 columns max (720px)

### Slide Deck (1920x1080)
- Safe area: 80px inset all sides (content within 1760x920)
- Title zone: top 30% of safe area (top 276px)
- Content zone: remaining 70% below title zone
- Margin between title and content: `space-7` (48px)
- One idea per slide. No sub-grids.

### Social Graphic (1080x1080)
- Safe area: 64px inset all sides (content within 952x952)
- Primary type zone: vertically centered, 60% of safe area height
- Attribution zone: bottom 80px of safe area
- All text must remain legible at 50% zoom (minimum `heading-3` for main message)

---

## 7. Pixel Accent System

**Grid:** All pixel elements sit on an 8x8 pixel grid, rendered at exact multiples (16x16, 32x32, 64x64). No anti-aliasing — edges stay sharp.

**Colors:** Pixel art uses only `accent-coral`, `accent-burgundy`, and `bg-base`. No additional palette.

**Where they appear:**
- Section divider accents (small inline pixel icons between content blocks)
- Decorative corner marks on social graphics
- Cursor/pointer custom icons on website
- Loading state indicators

**Where they NEVER appear:**
- Inside body text or headings
- As primary navigation elements
- On slide decks (slides stay typographic-only)
- As backgrounds or fills larger than 64x64px
- Replacing functional UI icons (use standard vector icons for those)

---

## 8. Motion (Website Only)

- **Easing:** cubic-bezier(0.25, 0.1, 0.25, 1.0) — ease-out for entrances, ease-in-out for state changes
- **Duration range:** 120ms (micro-interactions: hover, toggle) to 400ms (page transitions, content reveal)
- **What animates:** `opacity` and `transform` (translate, scale) only. No color transitions on large surfaces.
- **What NEVER animates:** Layout properties (width, height, margin, padding), font-size, box-shadow, borders, background-color on body/page elements. No parallax. No bounce easing. No animation duration above 400ms.

---

## 9. Do / Don't Rules

### Do

1. **Do** use `accent-coral` for exactly one focal action per viewport — a single CTA button, not three.
2. **Do** let whitespace separate content groups before reaching for a divider line.
3. **Do** set display type in Space Grotesk and body text in Inter — never mix their roles.
4. **Do** keep slide decks to one statement plus one supporting visual per slide.
5. **Do** test all text combinations against WCAG AA contrast on `bg-base` before shipping.

### Don't

1. **Don't** place pixel art elements adjacent to body text — they compete for reading focus.
2. **Don't** use `accent-coral` for backgrounds larger than a button — it overwhelms at scale.
3. **Don't** introduce cool-toned colors (blue, teal, purple) under any circumstance, including for links.
4. **Don't** stack more than 3 typographic levels in a single card — flatten the hierarchy.
5. **Don't** add drop shadows, glows, or outer borders to create depth — use background token shifts between `bg-base` and `bg-elevated` instead.
