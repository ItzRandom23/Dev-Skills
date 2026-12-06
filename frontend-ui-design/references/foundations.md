# Design Foundations (Tokens)

Define tokens once, use them everywhere. Components never hard-code colors, sizes, or spacing.

## Color

### Structure
- **Neutral scale:** 9-11 steps from near-white to near-black for surfaces, text, borders.
- **Primary (brand/action):** one main hue with light/dark steps. Use for primary actions and key emphasis only.
- **Semantic:** success (green), warning (amber), danger (red), info (blue). Each with a text, background, and border variant.
- **Roles, not names:** `--color-bg`, `--color-surface`, `--color-text`, `--color-text-muted`, `--color-border`, `--color-primary`, `--color-primary-contrast`, `--color-danger`.

### Rules
- Keep palette small. Roughly 60% neutral, 30% secondary surfaces, 10% accent.
- Do not use color alone to convey meaning. Pair with icon, text, or shape.
- Check contrast for every text/background pair and for focus and component boundaries.
- Tint neutrals slightly toward the brand hue for harmony. Avoid pure #000 text on pure #FFF when it causes glare. Dark gray is fine.
- Test palettes for common color-vision deficiencies.

### Contrast targets (WCAG)
| Element | Minimum ratio |
| ------- | ------------- |
| Body text | 4.5 : 1 |
| Large text (24 px, or 18.66 px bold) | 3 : 1 |
| UI components and graphics (borders of inputs, icons, focus ring) | 3 : 1 against adjacent colors |
| Disabled controls | Exempt, but keep them legible |

### Dark mode
- Not a simple inversion. Redefine tokens: dark surfaces in layered steps (not pure black), slightly desaturated accents, lighter elevation for higher layers.
- Re-check contrast. Test images, shadows, and borders.
```css
:root { color-scheme: light dark; --bg: #fafafa; --text: #1a1a1f; }
@media (prefers-color-scheme: dark) { :root { --bg: #121216; --text: #ececf1; } }
:root[data-theme="light"] { --bg: #fafafa; --text: #1a1a1f; }
:root[data-theme="dark"]  { --bg: #121216; --text: #ececf1; }
```
Offer a user toggle that overrides the system setting and persists the choice.

## Typography

### Families
- One or two families. If two, make them clearly different (for example a serif display with a sans body). Use system fonts when speed matters.
- Variable fonts reduce files. Load only needed weights and subsets.
- Provide fallback stacks matched in size to reduce layout shift (`size-adjust` / `font-display`).

### Scale
Use a modular ratio (1.2 minor third, 1.25 major third, or 1.333 perfect fourth).
Example at base 16 px with ratio 1.25: 12.8, 16, 20, 25, 31, 39, 49 px.

| Role | Typical size | Line height | Weight |
| ---- | ------------ | ----------- | ------ |
| Body | 16-18 px | 1.5-1.6 | 400 |
| Small/caption | 12-14 px | 1.4-1.5 | 400-500 |
| H3 | 20-24 px | 1.3 | 600 |
| H2 | 28-36 px | 1.2-1.25 | 600-700 |
| H1 | 36-56 px (fluid) | 1.1-1.2 | 600-800 |

- Never go below 16 px for body text on mobile. Allow user text scaling (use `rem`, not fixed `px`, for text).
- Fluid headings: `font-size: clamp(2rem, 1.2rem + 3vw, 3.5rem)`.
- Tighten letter-spacing slightly on large headings, loosen slightly on small uppercase text.
- **Measure:** 45-75 characters per line (`max-width: 65ch`).
- Left-align long text. Avoid justified text on the web without hyphenation. Avoid long passages in italics or all caps.
- Use real typographic characters (curly quotes, en/em dashes, ellipsis) in rendered text.
- Use tabular numbers (`font-variant-numeric: tabular-nums`) for tables and prices.

### Scripts and languages
- Plan fonts for every supported script (for example Devanagari, Arabic, CJK). Use matching families (Noto is a broad option) and give Indic and Arabic scripts more line height (about 1.6-1.8).
- Do not use letter-spacing on scripts where it breaks joining (Arabic, Indic).

## Spacing
- Base unit 4 px (or 8 px). Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
- Name tokens: `--space-1` ... `--space-10`.
- Rules: related items closer, unrelated items farther (proximity). Inner padding less than or equal to outer spacing. Use consistent gutters.
- Use `gap` in flex/grid instead of margin hacks.

## Shape (radius)
- Small (2-4 px) for inputs/tags, medium (8 px) for cards/buttons, large (16 px) for modals/sheets, full for pills and avatars.
- Match radius to hierarchy and brand. Nested radius: inner = outer minus padding.

## Elevation and borders
- Use elevation to show layering (dropdown above page, modal above that), not decoration.
- 3-4 levels is enough. Prefer subtle, layered shadows. In dark mode, use lighter surface tint rather than heavy shadows.
- Borders: 1 px hairlines in a low-contrast neutral, 3:1 where a border is the only boundary of a control.

## Iconography and imagery
- One icon family, consistent stroke and size grid (16, 20, 24 px). Icons need labels or accessible names.
- Prefer SVG. Use `currentColor` so icons follow text color.
- Images: consistent aspect ratios, art direction for crops, `alt` text for meaningful images, empty `alt` for decorative.

## Motion tokens
| Token | Value | Use |
| ----- | ----- | --- |
| `--duration-fast` | 100-150 ms | Hover, small state changes |
| `--duration-base` | 200-250 ms | Menus, tooltips, toggles |
| `--duration-slow` | 300-400 ms | Modals, page transitions |
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | Entering |
| `--ease-in` | `cubic-bezier(0.7, 0, 0.84, 0)` | Leaving |

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; transition-duration: 0.01ms !important; scroll-behavior: auto !important; }
}
```

## Z-index scale
Define named layers: base 0, sticky 100, dropdown 200, overlay 300, modal 400, toast 500. Avoid arbitrary large numbers.

## Starter token block
```css
:root {
  --space-1: 0.25rem; --space-2: 0.5rem; --space-3: 0.75rem; --space-4: 1rem;
  --space-6: 1.5rem;  --space-8: 2rem;   --space-12: 3rem;   --space-16: 4rem;
  --radius-sm: 4px; --radius-md: 8px; --radius-lg: 16px;
  --font-body: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --text-base: 1rem; --leading-body: 1.55; --measure: 65ch;
  --focus-ring: 0 0 0 3px color-mix(in srgb, var(--color-primary) 55%, transparent);
}
```
