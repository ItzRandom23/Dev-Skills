# Layout and Responsive Design

## Principles
- **Mobile-first:** base styles for small screens, add `min-width` media queries upward.
- **Content-driven breakpoints:** add a breakpoint when the layout starts to look wrong, not at fixed device sizes. Common starting points: 480, 640, 768, 1024, 1280, 1536 px.
- **Fluid first:** percentages, `fr` units, `clamp()`, `min()`/`max()`, and intrinsic sizing before media queries.
- **Container queries** let components adapt to their container, which is ideal for reusable cards and widgets.
- Never disable zoom. Support 200% and 400% zoom (reflow at 320 CSS px width without horizontal scroll, except for data tables, maps, and similar).
- Always include `<meta name="viewport" content="width=device-width, initial-scale=1">`.

## Layout tools
| Need | Use |
| ---- | --- |
| Two-dimensional page layout | CSS Grid |
| One-dimensional rows/columns, alignment | Flexbox |
| Auto-fitting card grids | `grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr))` |
| Reading width | `max-width: 65ch; margin-inline: auto` |
| Sticky headers/sidebars | `position: sticky` (mind safe areas and anchor offsets) |
| Aspect ratios | `aspect-ratio: 16 / 9` |
| Spacing between children | `gap` |
| Full-height sections | `min-height: 100dvh` (not `100vh` on mobile) |

Use logical properties (`margin-inline`, `padding-block`, `inset-inline-start`) so layouts work in RTL languages.

## Grid
- 4 columns on mobile, 8 on tablet, 12 on desktop is a common model. Gutters 16-24 px. Page margins 16 px mobile, 24-48 px larger.
- Max content width about 1200-1440 px for apps and marketing pages, narrower for reading.
- Align elements to a consistent left edge. Avoid many different alignment axes.

## Hierarchy
Order of tools to create hierarchy: position, size, weight, space, contrast, then color. Each screen has one clearly primary action and a clear starting point for the eye.

## Common page patterns
- **Landing page:** hero (value and primary action) -> proof (logos, numbers, testimonials) -> benefits/features -> how it works -> pricing/offer -> FAQ -> final call to action -> footer. Order by the visitor's questions.
- **Dashboard:** key metrics at top, filters in a consistent place, main chart/table, secondary panels. Provide date range, export, and drill-down. Handle empty and loading states per widget.
- **Form/checkout:** single column, group related fields, show progress for multi-step, summary visible, guest option, minimal fields, clear errors.
- **Content/article:** readable measure, clear headings, table of contents for long pieces, related content.
- **Settings:** grouped sections, immediate or explicit save (be consistent), destructive actions separated and confirmed.
- **Data tables:** sticky header, sortable columns, pagination or virtualized rows, responsive strategy (horizontal scroll, stacked cards, or column priority).

## Navigation
- Small screens: bottom tab bar (3-5 key destinations) or a menu button. Thumb reach matters.
- Large screens: top bar or side navigation with current-page indication.
- Breadcrumbs for deep hierarchies. Search for large content. Skip link ("Skip to main content") first in tab order.
- Keep labels short and consistent. Use text with icons rather than icons alone.

## Responsive behavior checklist
- Text never overflows or truncates critical info. Long words and URLs wrap (`overflow-wrap: anywhere`).
- Images scale (`max-width: 100%; height: auto`). Use `srcset`/`sizes` and the `picture` element for art direction.
- Tables: scroll in a labelled container, or restructure.
- Touch targets at least 24x24 CSS px minimum, 44x44 recommended, with spacing between them.
- Modals become full-screen sheets on small screens.
- Hover menus have tap and keyboard equivalents.
- Test portrait and landscape. Respect safe areas (`env(safe-area-inset-*)`) on notched devices.
- Avoid horizontal scrolling at the page level.

## Whitespace and density
- Whitespace groups and separates. Do not fill every gap.
- Offer density options for data-heavy tools (compact/comfortable).
- Keep line height and spacing readable at all sizes.

## Print and other media
- Provide print styles for content people print (invoices, articles, tickets). Hide navigation, use readable colors, avoid page breaks inside blocks.
- Consider `prefers-contrast`, `forced-colors` (Windows high contrast), and `prefers-reduced-data` where practical.

## Example: fluid container and card grid
```css
.container { width: min(100% - 2rem, 72rem); margin-inline: auto; }
.cards { display: grid; gap: var(--space-6);
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr)); }
.prose { max-width: 65ch; }
```
