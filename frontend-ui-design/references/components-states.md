# Components, States, Forms, Feedback

## State matrix
Design and build every state for every interactive component.

| State | Requirement |
| ----- | ----------- |
| Default | Clear affordance (looks interactive) |
| Hover | Subtle change. Never the only cue (no hover on touch) |
| Focus (`:focus-visible`) | Obvious ring, 3:1 contrast, not clipped |
| Active/pressed | Immediate feedback |
| Disabled | Lower emphasis, `disabled` or `aria-disabled`, explain why when non-obvious |
| Loading | Spinner/skeleton, prevent double submit, keep layout stable |
| Error | Message, icon, color, and a way to fix |
| Success | Confirmation that persists long enough to read |
| Empty | Explain what belongs here and offer the next action |
| Selected/expanded | Programmatic state (`aria-selected`, `aria-expanded`) plus visual |

## Buttons
- One primary button per view or section. Secondary and tertiary for the rest.
- Label with a verb and object: "Save changes", "Add member", "Delete project".
- Use `<button>` for actions and `<a>` for navigation. Never `div` with click handlers.
- Show loading inside the button and disable repeat clicks. Keep width stable.
- Destructive actions use distinct styling and confirmation, or better, undo.

## Links
- Distinguishable from text (underline or other non-color cue). Descriptive text, not "click here".
- Indicate external links or downloads when it matters.

## Inputs and forms
- **Visible labels** above fields. Placeholders are hints, not labels.
- Group related fields (`fieldset` and `legend`). Mark optional fields rather than asterisking required ones, or state the convention.
- Use correct `type`, `inputmode`, and `autocomplete` (email, tel, one-time-code, street-address, etc.) for better keyboards and autofill.
- Single column in most cases. Reasonable widths that hint at expected length.
- Do not block paste. Do not reset the form on error. Preserve user input.
- Validate on blur or submit, and fix-as-you-type once an error shows. Avoid yelling errors before the user finishes typing.
- Errors: next to the field, specific, and tied with `aria-describedby`. Include an error summary at top for long forms, focus moved to it on submit failure.
- Say how to fix: "Enter a date like 24/12/2026", not "Invalid input".
- Password fields: show/hide toggle, allow password managers, show requirements up front.
- Long forms: save progress, show steps and progress, allow back without data loss.
- Confirmation after success with next step. Prevent accidental duplicates (disable submit, idempotent backend).

## Selection controls
- Radios for one-of-few visible options, checkboxes for multiple, toggles for immediate on/off settings, selects for long lists, segmented controls for 2-5 modes.
- Large click area including the label. Clear checked and indeterminate states.

## Menus, dropdowns, tooltips
- Menus open on click/Enter/Space, support arrow keys, Escape to close, return focus to trigger.
- Tooltips supplement and never hold essential info. Reachable by keyboard focus, dismissible, persistent while hovered.
- Prefer native elements (`select`, `details`, `dialog`, popover API) when they fit.

## Modals and dialogs
- Use sparingly. Trap focus inside, move focus in on open, restore focus on close, close with Escape and a visible close button, prevent background scroll, label with `aria-labelledby`.
- Native `<dialog>` handles much of this.
- On mobile, prefer full-screen or bottom sheets.

## Tabs, accordions, carousels
- Tabs for parallel views of the same level, with arrow-key navigation and correct roles (or use links for page navigation).
- Accordions for scannable secondary content (`details/summary` works).
- Carousels: avoid for critical content. If used, provide controls, no auto-advance (or a pause), and keyboard access.

## Tables and lists
- Real `<table>` with `<th scope>` and a caption for tabular data. Right-align numbers, use tabular figures.
- Sorting, filtering, and pagination with state announced to assistive tech. Sticky header for long tables.
- Bulk actions with selection count. Row actions in a consistent place.
- Virtualize very long lists.

## Cards
- One clear primary action per card, whole card clickable only if it is a single destination, with proper semantics.
- Consistent structure (media, title, meta, action). Do not nest interactive elements carelessly.

## Feedback patterns
| Need | Pattern |
| ---- | ------- |
| Quick confirmation | Toast (auto-dismiss after enough time to read, pausable, `role="status"`) |
| Needs a decision or fix | Inline message or banner (persistent) |
| Blocking problem | Modal or full-page error with a recovery action |
| Background progress | Progress bar or status indicator with text |
| Wait under 1 s | No indicator or subtle |
| Wait 1-10 s | Spinner or skeleton |
| Wait over 10 s | Progress with estimate, allow cancel or leaving |

- Skeleton screens match the final layout to avoid shifts.
- Optimistic updates with rollback and an error message for fast-feeling actions.
- Offline and slow-network states: show cached content, explain, and retry.

## Empty, error, and edge states
- **Empty:** what this area is for, why it is empty, a primary action ("Create your first project").
- **No results:** echo the query, suggest fixes, offer to clear filters.
- **Error:** what happened in plain words, what to do next, retry button, and a way to contact support with a reference ID. Do not blame the user. Do not apologize excessively.
- **404/500:** helpful navigation and search, consistent branding.
- **Permission denied:** say why and how to request access.
- **Long content:** truncate with `text-overflow` plus full text access, wrap names, test 100-character names and very large numbers.

## Microcopy
- Sentence case, plain language, active voice, consistent terms (do not alternate "Delete", "Remove", "Discard" for the same thing).
- Buttons say what happens. Confirmation toasts reuse the action word ("Project deleted").
- Error messages: what, why (if known), how to fix.
- Avoid jargon, internal names, humor in error states, and exclamation marks.
- Write for translation: short, no idioms, no string concatenation.

## Component documentation
For each component record: purpose, anatomy, variants, states, props/API, accessibility notes (roles, keyboard), do and don't examples, and responsive behavior.
