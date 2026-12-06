---
name: frontend-ui-design
description: Systematic guidance for designing and building frontend interfaces from brief to shipped product, covering UX flows, design tokens, typography, color, layout, responsive design, components and states, forms, accessibility (WCAG 2.2 AA), motion, performance (Core Web Vitals), theming, i18n, and QA. Use whenever the user is designing, building, reviewing, or improving a website, web app, dashboard, landing page, UI component, design system, or mobile-responsive layout, in any framework. Triggers include "design a UI", "make this look better", "build a landing page", "dashboard", "design system", "responsive", "accessibility", "dark mode", "UX review", "frontend checklist". Pair it with the frontend-design skill when a distinctive visual identity is wanted.
license: MIT
metadata:
  author: ItzRandom23
  version: "1.0.0"
---

# Frontend UI Design: Brief to Shipped

Design for the person using it. Make it clear, accessible, fast, and consistent first, then make it distinctive.

**Relationship to `frontend-design`:** that skill guides bold aesthetic direction and avoiding generic AI-looking output. This skill covers the systematic quality floor: structure, tokens, states, accessibility, performance, and shipping. When both are available, use `frontend-design` for the visual concept and this skill to make it solid and complete.

## How to use this skill

| Mode | What to do |
| ---- | ---------- |
| **Build from a brief** | Run Phases 0-10. Give a short design plan (users, flows, tokens, layout), then code. |
| **Quick request** (a component, a color question) | Answer directly using the matching reference. Apply the quality floor silently. |
| **Review/critique** | Check against Phases 3-9. Report findings as Critical, High, Medium, Low with a concrete fix each. |
| **Pre-launch** | Use `references/ship-checklist.md`. |

References (read on demand):

- `references/foundations.md`: color, type, spacing, radius, elevation, motion tokens with numbers
- `references/layout-responsive.md`: grids, breakpoints, patterns, responsive behavior
- `references/components-states.md`: components, states, forms, feedback, copy
- `references/accessibility.md`: WCAG 2.2 AA practical guide and testing
- `references/performance.md`: Core Web Vitals, assets, rendering, bundles
- `references/implementation.md`: architecture, CSS approach, theming, i18n, testing
- `references/ship-checklist.md`: final gate

## Ground rules

1. **Understand before designing.** Identify who uses it, their main task, device, and context. If the brief is thin, state assumptions in one line and proceed. Ask at most 3 questions, only if they change the design.
2. **Real content over placeholders.** Design with realistic text, data lengths, and edge cases (long names, empty lists, errors).
3. **System first.** Decide tokens (color, type, spacing) before drawing components. Reuse them everywhere.
4. **Semantic HTML first, ARIA last.** Use the right native element before adding roles.
5. **Mobile-first and content-driven.** Start from the smallest screen, enhance upward.
6. **Every interactive thing has all its states.** Default, hover, focus, active, disabled, loading, error, empty, success.
7. **Accessibility and performance are requirements, not polish.** Build them in from the first line.
8. **Respect the user's stack.** Use their framework and styling approach. If none is given, default to plain HTML/CSS/JS or a mainstream choice and say why in one line.
9. **Restraint.** One memorable idea, disciplined everything else. Cut decoration that does not serve the task.
10. **Never fabricate** browser support, library APIs, or metrics. Verify or flag uncertainty.

## Phase 0: Brief and users

Capture:

- **Audience and context:** who, skill level, device mix, connection quality, location and language, accessibility needs.
- **Primary job:** the one thing the page or screen must help someone do. Secondary jobs ranked.
- **Content inventory:** what text, images, data, and actions exist. What is missing.
- **Brand and tone:** existing identity, voice, constraints, competitors or references.
- **Constraints:** framework, browsers, performance budget, deadline, CMS, legal text.
- **Success measure:** conversion, task completion time, error rate, comprehension.

Output: a one-paragraph brief, a ranked list of user tasks, and assumptions.

## Phase 1: Information architecture and flows

- Group content by user mental model, not org chart. Name sections in user language.
- Map the main flows end to end (entry, decision points, success, failure, exit). Include first-time, returning, and error paths.
- Navigation: few top-level items, consistent placement, clear current location, search for large content sets.
- Sketch low-fidelity layouts (ASCII or boxes) to settle structure before styling.
- Prioritize: what is seen first, what is one click away, what is hidden.

## Phase 2: Design foundations (tokens)

Read `references/foundations.md`. Define a compact token set before building:

- **Color:** neutral scale, one primary, semantic colors (success, warning, danger, info), surfaces, text, borders. Check contrast.
- **Type:** one or two families, a modular scale, weights, line heights, and measure (line length).
- **Spacing:** a base unit (4 or 8 px) and a fixed scale.
- **Shape and depth:** radii and elevation tied to hierarchy, not applied uniformly.
- **Motion:** durations and easings, plus a reduced-motion plan.

Implement as CSS custom properties (or the framework's theme object). Components consume tokens only, never raw values.

## Phase 3: Layout and responsive design

Read `references/layout-responsive.md`.

- Mobile-first CSS. Fluid layouts with CSS Grid/Flexbox, `min()`, `clamp()`, and container queries where helpful.
- Set breakpoints where the content breaks, not at device names.
- Constrain reading width (about 45-75 characters). Keep a consistent grid and alignment axis.
- Establish visual hierarchy with size, weight, spacing, and position before color.
- Plan for very small (320 px), large (1440 px+), landscape phones, zoom to 200-400%, and text resize.

## Phase 4: Components and states

Read `references/components-states.md`.

- Build a small, consistent component set: buttons, inputs, selects, checkboxes/radios, tabs, modals, menus, tables, cards, toasts, navigation.
- Define every state. Design the empty, loading, error, and partial-data cases as carefully as the happy path.
- Forms: visible labels, helpful hints, inline validation on blur/submit, clear error messages that say how to fix, preserved input on error.
- Feedback: acknowledge every action within about 100 ms, show progress for longer waits, confirm outcomes, offer undo over "are you sure" where possible.
- Copy: sentence case, active verbs, specific button labels ("Save changes", not "Submit"), error messages that explain and guide.

## Phase 5: Accessibility

Read `references/accessibility.md`. Target **WCAG 2.2 AA**. Non-negotiables:

- Semantic landmarks and heading order, native controls, meaningful `alt`, labeled inputs.
- Full keyboard operation, visible focus that is not obscured, logical focus order, focus management in dialogs and route changes.
- Contrast: 4.5:1 for normal text, 3:1 for large text and UI components.
- Touch/click targets at least 24x24 CSS px (aim for 44x44 on touch).
- Do not rely on color alone. Support zoom, reflow, and text spacing changes.
- Respect `prefers-reduced-motion`, `prefers-color-scheme`, and `prefers-contrast` where practical.
- Test with keyboard, a screen reader, automated tools, and real users when possible.

## Phase 6: Motion and interaction

- Motion explains change (open, close, reorder, confirm). It should not decorate.
- Keep UI transitions short (about 100-300 ms), use easing that feels natural, animate `transform` and `opacity` for smoothness.
- Provide a reduced-motion alternative (fade or none). Avoid auto-playing, looping, or flashing content (never more than 3 flashes per second).
- Spend motion in one or two meaningful moments, not on every element.
- Hover is an enhancement only. Everything must work with touch and keyboard.

## Phase 7: Performance

Read `references/performance.md`. Targets at the 75th percentile of real users:

- **LCP** 2.5 s or less, **INP** 200 ms or less, **CLS** 0.1 or less.
- Budget JavaScript, CSS, images, and fonts. Ship less. Load critical content first.
- Optimize images (modern formats, responsive sizes, dimensions set, lazy-load below the fold).
- Limit font files, use `font-display`, subset, and preload only critical fonts.
- Avoid layout shift: reserve space for images, embeds, ads, and late content.
- Measure with Lighthouse/DevTools in the lab and with field data (RUM) in production.

## Phase 8: Implementation

Read `references/implementation.md`.

- Organize by feature and shared components. Keep components small, composable, and accessible by default.
- Separate concerns: data fetching and state, presentation, and styling tokens.
- Manage state at the lowest level that works. Server state (cache/fetch libraries) differs from UI state.
- Handle every async state (loading, error, empty, stale). Use error boundaries.
- Theming via tokens: light/dark and brand variants without component changes.
- Internationalization: externalize strings, avoid concatenation, support plural rules, date/number formats, text expansion, and RTL via logical CSS properties.
- Security on the client: escape output, avoid unsafe HTML injection, set a CSP, treat the client as untrusted.

## Phase 9: QA and testing

- Unit and component tests for logic and key states. End-to-end tests for critical flows.
- Automated accessibility checks (axe or similar) in CI, plus manual keyboard and screen reader passes.
- Visual regression tests for the component library.
- Cross-browser (latest evergreen browsers, plus iOS Safari and Android Chrome) and real-device checks.
- Test with slow networks and CPU throttling, large text, 200% zoom, dark mode, long content, and empty data.
- Check forms with autofill, paste, password managers, and mobile keyboards (input types, `inputmode`, `autocomplete`).

## Phase 10: Ship and iterate

Run `references/ship-checklist.md`.

- SEO and sharing: title, meta description, canonical, heading structure, Open Graph/Twitter tags, structured data where relevant, sitemap.
- Analytics and error tracking with privacy and consent handled.
- Favicons, app icons, manifest, 404 and error pages, print styles if relevant.
- Documentation: component usage, tokens, do/don't examples.
- Post-launch: watch field performance and errors, review analytics and session feedback, iterate on the biggest friction points.

## Output format when building

1. **Brief and assumptions** (3-6 lines)
2. **Design plan:** users and tasks, tokens (color, type, spacing), layout concept, key states
3. **Code** (runnable, organized by file, tokens as CSS variables)
4. **Accessibility and performance notes** (what was done, what to test)
5. **Next steps** (what is deliberately left out)

## Common mistakes to flag

- Low-contrast gray text on white. Placeholder text used as the only label.
- Removing focus outlines without a replacement. Click targets too small.
- Designing only the happy path. No empty, loading, or error states.
- Fixed pixel layouts that break on zoom or small screens.
- Text embedded in images. Icons without accessible names.
- Layout shift from unsized images and late-loading fonts.
- Heavy JavaScript for content that could be HTML and CSS.
- Inconsistent spacing, radii, and button styles (no token system).
- Modals with no focus trap or Escape to close. Hover-only interactions.
- Vague copy: "Submit", "Error occurred", "Click here".
