# Accessibility (WCAG 2.2 AA)

Accessibility serves people with permanent, temporary, and situational needs (low vision, motor limits, deafness, cognitive differences, bright sun, one hand free). It also improves SEO, usability, and testing. Build it in from the start. Retrofitting costs far more.

Four principles (POUR): **Perceivable, Operable, Understandable, Robust.**

## Structure and semantics
- Use native elements: `button`, `a`, `input`, `select`, `label`, `nav`, `main`, `header`, `footer`, `aside`, `section` (with a name), `ul/ol`, `table`, `dialog`, `details`.
- One `<h1>`, logical heading order without skipping levels, used for structure not size.
- Landmarks so screen reader users can jump around. Skip link to `main` as the first focusable element.
- Set `lang` on `<html>` and on foreign-language passages.
- Unique, descriptive `<title>` per page. Update on route changes in SPAs.
- ARIA only when native HTML cannot do the job. First rule of ARIA: no ARIA is better than bad ARIA. Never use a role that contradicts the element.

## Text alternatives
- Informative images: concise `alt` conveying purpose. Decorative: `alt=""`.
- Complex charts: short alt plus a data table or long description nearby.
- Icon-only buttons need an accessible name (`aria-label` or visually hidden text).
- Captions and transcripts for audio and video. Audio description where visuals carry meaning. No auto-playing audio.
- Do not put essential text in images.

## Color and contrast
- Text 4.5:1 (3:1 for large text). UI components, focus indicators, and meaningful graphics 3:1.
- Never rely on color alone (errors, status, links, chart series). Add text, icon, pattern, or shape.
- Check hover, focus, disabled-adjacent, and dark mode states too.
- Support `forced-colors` (Windows high contrast): avoid removing borders needed to see controls, use system colors where appropriate.

## Keyboard
- Everything operable by keyboard: Tab/Shift+Tab, Enter/Space, arrows for composite widgets, Escape to dismiss.
- Logical focus order that follows visual order. Avoid positive `tabindex`.
- **Focus visible:** clear indicator, at least 3:1 contrast, and not hidden behind sticky headers or banners (WCAG 2.2 Focus Not Obscured). Use `:focus-visible`. Do not remove outlines without replacing them.
- No keyboard traps. Provide a way to leave every widget.
- Manage focus on dynamic changes: move focus into opened dialogs, return it on close, move focus to the main heading or a status on SPA route change, to the error summary on failed submit.
- Provide shortcuts only if they can be turned off or remapped. Single-character shortcuts need a mechanism to disable.

## Pointer and touch (WCAG 2.2 additions)
- **Target size:** at least 24x24 CSS px (or enough spacing). Recommend 44x44 for touch.
- **Dragging movements:** provide a single-pointer alternative (buttons or click) for drag and drop, sliders, and reordering.
- Do not require precise or path-based gestures, or multi-finger gestures, without an alternative.
- Pointer actions complete on the up-event and can be canceled.
- Hover/focus content (tooltips) is dismissible, hoverable, and persistent.

## Forms and authentication
- Every input has a programmatically associated label. Instructions and errors linked with `aria-describedby`. Use `aria-invalid` for invalid fields.
- Identify input purpose with `autocomplete` tokens.
- Error messages in text, specific, near the field, and announced (live region or focus management).
- **Redundant entry (2.2):** do not make users re-enter info already provided in the same process.
- **Accessible authentication (2.2):** no cognitive function tests (remembering passwords, solving puzzles) as the only method. Allow paste and password managers, offer alternatives such as email links, passkeys, or biometrics.
- Provide time extensions or avoid timeouts. Warn before session expiry and let users extend.

## Dynamic content
- Announce important updates with live regions: `role="status"` (polite) for confirmations, `role="alert"` (assertive) for urgent errors. Do not overuse.
- Loading states communicated (`aria-busy`, status text).
- Do not move or change focus or context unexpectedly on input. Changes of context need a user action.
- Infinite scroll needs an alternative (load more button, footer reachable, position preserved).

## Motion and flashing
- Respect `prefers-reduced-motion`. Provide pause/stop/hide for moving, blinking, or auto-updating content over 5 seconds.
- Nothing flashes more than 3 times per second.
- Avoid parallax and large-scale motion that can trigger vestibular issues, or make it optional.

## Reflow, zoom, text spacing
- Content reflows at 320 CSS px width and at 400% zoom without two-dimensional scrolling (except tables, maps, diagrams).
- Text can be resized to 200% without loss. Use relative units.
- Content survives user text-spacing overrides (line height 1.5, paragraph spacing 2x, letter spacing 0.12em, word spacing 0.16em) with no clipping or overlap.
- Do not lock orientation unless essential.

## Readability and cognition
- Plain language, short sentences, defined abbreviations. Consistent navigation and component behavior across pages. Consistent help placement (WCAG 2.2).
- Clear error recovery. Confirm or allow undo for legal, financial, and data-deleting actions.
- Avoid time pressure. Chunk long tasks. Show progress.

## Complex widgets
Prefer native or a well-tested library for: comboboxes, date pickers, menus, tabs, dialogs, tree views, data grids. If building custom, follow the WAI-ARIA Authoring Practices keyboard patterns, roles, states, and properties, and test with screen readers.

## Testing
| Method | What it catches |
| ------ | --------------- |
| Automated (axe, Lighthouse, pa11y, linters) | Roughly a third or so of issues: missing names, contrast, invalid ARIA |
| Keyboard-only pass | Focus order, traps, visibility, operability |
| Screen reader pass (NVDA or JAWS on Windows, VoiceOver on macOS/iOS, TalkBack on Android) | Names, roles, announcements, reading order |
| Zoom 200-400% and text-spacing check | Reflow and clipping |
| High contrast / forced colors, dark mode, reduced motion | Preference support |
| Color-vision simulation, grayscale | Reliance on color |
| User testing with disabled people | Real-world usability |

Add automated checks to CI, but treat them as a floor. Include accessibility in the definition of done and in design reviews.

## Documentation
Publish an accessibility statement where relevant, with contact method and known limitations. Track issues with severity and owners.

## Quick audit list
- [ ] Semantic landmarks, one h1, logical headings, skip link, page title, `lang`
- [ ] All images and icons have correct text alternatives
- [ ] Contrast meets 4.5:1 / 3:1, not color-only
- [ ] Full keyboard operation, visible unobscured focus, no traps, managed focus
- [ ] Targets at least 24x24 px, drag alternatives
- [ ] Forms labelled, errors specific and announced, autocomplete set, no redundant entry
- [ ] Reflow at 320 px, 200% text resize, text spacing safe
- [ ] Reduced motion honored, no flashing, pause for moving content
- [ ] Dialogs, menus, tabs follow ARIA patterns
- [ ] Automated, keyboard, and screen reader tests passed
