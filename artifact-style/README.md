# Artifact style guide

Build every artifact (pages, docs, briefs, reports) as a single HTML file in this style. Use a light theme only, with no dark-mode blocks. If you're asked for a doc, still build it as HTML in this style rather than as an unstyled document.

A working starting point that follows every rule below is in [`template.html`](template.html).

## Colors

Put these on `:root` and use only these. Set `color-scheme: light` and give `body` the background `var(--paper)`.

### Base

| Token | Value | Use |
| --- | --- | --- |
| `--paper` | `#f8f9fa` | Page background |
| `--surface` | `#ffffff` | Cards |
| `--surface-2` | `#f2f4f6` | Secondary surfaces |
| `--border` | `#e2e6ea` | Borders |
| `--border-soft` | `#ebeef1` | Subtle dividers |
| `--ink` | `#262b33` | Body text |
| `--ink-soft` | `#5b6472` | Secondary text |
| `--ink-faint` | `#6b7280` | Labels, numbers |

### Accent (orange)

| Token | Value | Use |
| --- | --- | --- |
| `--accent` | `#d9591a` | Borders, markers, bars only. Never text. |
| `--accent-ink` | `#a8420f` | Orange text |
| `--accent-soft` | `#fdece0` | Callout fill |
| `--accent-line` | `#f3c7a6` | Callout border |

### Neutral

Text `#3f4652`, fill `#eef0f2`, line `#d7dbe0`.

### Severity

| Level | Text | Fill | Line |
| --- | --- | --- | --- |
| High | `#b3261e` | `#fbe9e7` | `#f0c4bf` |
| Medium | `#7a5c00` | `#f7f0d6` | `#e8d99a` |
| Low | `#6b7280` | `#f0f1f3` | `#dde0e4` |

### Difficulty tags

| Tag | Text | Fill |
| --- | --- | --- |
| Easy | `#1f7a4d` | `#e3f3ea` |
| Medium | `#8a5a00` | `#fbf0d9` |
| Hard | `#a8420f` | `#fdece0` |

### Shadow

If cards have a shadow at all, use:

```css
box-shadow: 0 1px 2px rgba(38,43,51,0.04), 0 6px 20px -10px rgba(38,43,51,0.12);
```

## Fonts

From Google Fonts:

- **Headings:** Fraunces 600
- **Body:** Source Sans 3 (400/600/700), 16px, line-height 1.55
- **Labels, tags, numbers, code:** IBM Plex Mono (400/500)

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600&family=Source+Sans+3:wght@400;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap">
```

## Layout

- One reading column, max-width about 860px, centered, with a 28px gap between sections.
- Side padding of at least 16px (for phones); top and bottom padding `clamp(24px, 5vw, 56px)`. No horizontal scroll at phone width.
- **Header:** a small eyebrow line above the title, then an `h1`, then a one- or two-sentence intro in `--ink-soft` at about 1.1rem.
  - **Eyebrow:** IBM Plex Mono, 0.72rem, uppercase, letter-spacing 0.1em, color `--accent-ink`. For example: "Onboarding · Step 2 · Extend it together".
  - **h1:** Fraunces, `clamp(1.9rem, 4vw, 2.6rem)`, line-height 1.1.
  - **h2:** Fraunces, 1.35rem.
- **Footer:** Plex Mono 0.78rem, `--ink-faint`, thin top border.

## Components

- **Cards:** white surface, 1px border, radius 10px, padding about 14px 16px. Inside: a small mono uppercase label in `--accent-ink` (0.7rem), a bold title, then `--ink-soft` text.
- **Card rows:** CSS grid, for example 3 columns that collapse to 1 below 680px.
- **Callout** (rules, key notes): `--accent-soft` fill, `--accent-line` border, radius 10px, short bullet list.
- **Numbered items:** a card with a 2.4rem left column holding a zero-padded number ("01") in mono `--ink-faint`, then the content.
- **Tags/pills:** mono 0.7rem uppercase, padding 2px 9px, fully rounded, colored text on a soft fill. These are status labels, not links; for navigation use the section nav below.
- **Sticky section nav:** a bar of link chips pinned to the top of long pages, so readers can jump between sections.
  - **When:** only on pages with about 4 or more sections. Short pages don't get one.
  - **Placement:** the first element in the page column, above the header. Hide it in print.
  - **Bar:** `position: sticky; top: 0; z-index: 20`, padding 12px 0, background `color-mix(in srgb, var(--paper) 92%, transparent)` with `backdrop-filter: blur(6px)`, and a 1px `--border-soft` bottom border.
  - **Rows:** one row per group of sections, chips wrapping with an 8px gap. Start each row with a group label (mono 0.68rem uppercase, letter-spacing 0.08em, `--ink-faint`), for example "Spec generation". A page with one group can use "On this page". At phone width, rows scroll sideways instead of wrapping.
  - **Chips:** plain `<a href="#id">` links. Mono 0.74rem, not uppercase, padding 6px 13px, fully rounded, white `--surface` fill, 1px `--border`, `--ink-soft` text. On hover: `--accent-soft` fill, `--accent-line` border, `--accent-ink` text. Use the same words as the section heading.
  - **Targets:** give each section an `id`, set `scroll-margin-top: 76px` on targets so headings don't land under the bar, and set `html { scroll-behavior: smooth; }`.
- **Inline code:** mono 0.88em, `--paper` background, 1px border, radius 4px.
- **"Done when"-style sub-lines:** a tiny mono uppercase label in `--ink-faint`, followed by `--ink-soft` text.

## Density and tone

- Calm by default. Lead with what the reader came for: the results, the decision, the tasks.
- Put process detail (costs, logs, phases, how it was made) in `<details>` sections, collapsed by default.
- If one page would mix results and process, split it into two artifacts.
- Short, plain sentences. No emoji.
- Use orange sparingly, for emphasis and markers only.

## Print (when a PDF is wanted)

In `@media print`:

- `@page` letter size with margins of about 0.5in / 0.6in.
- `html` font-size about 12.5px.
- White background, no page padding.
- Tighter gaps and card padding.
- `break-inside: avoid` on cards.

Render with headless Chrome:

```sh
chrome --headless=new --no-pdf-header-footer --virtual-time-budget=6000 \
  --print-to-pdf=out.pdf file:///path/to/in.html
```

Check the page count and adjust the print font size until it fits the target.
