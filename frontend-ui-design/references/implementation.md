# Implementation

## Principles
- Use the user's stack. Choose the lightest tool that fits. Content sites may need no framework. Complex apps benefit from a component framework.
- Progressive enhancement: core content and actions work with HTML and CSS, JavaScript improves them.
- Components are small, composable, accessible by default, and driven by tokens.

## Project structure
```
src/
  components/      (shared UI: Button, Input, Dialog, ...)
  features/        (feature folders: components, hooks, api, tests)
  routes/ or pages/
  styles/          (tokens.css, base.css, utilities)
  lib/             (helpers, api client, i18n)
  assets/
tests/
```
Colocate a feature's code, tests, and styles. Share only what is truly reused.

## CSS approach
- Pick one primary method and stay consistent: utility classes (Tailwind), CSS Modules, CSS-in-JS with zero-runtime preference, or plain modern CSS with custom properties and `@layer`.
- Tokens as CSS custom properties. Components reference tokens only.
- Use `@layer` (reset, base, components, utilities) to control specificity and avoid `!important`.
- Prefer low-specificity class selectors. Avoid styling by tag deep inside components. Beware selectors that cancel each other (for example generic section padding vs component padding).
- Modern CSS worth using: custom properties, `clamp()`, grid/subgrid, container queries, `:has()`, `:focus-visible`, logical properties, `color-mix()`, `@property`, view transitions (progressive). Check browser support for your audience.

## State management
| Kind | Where |
| ---- | ----- |
| Local UI state (open/closed, input value) | Component state |
| Shared UI state (theme, sidebar) | Context or a small store |
| Server state (fetched data) | A data-fetching/caching layer (TanStack Query, SWR, Apollo, RTK Query) |
| URL state (filters, tab, page) | The URL (searchable, shareable, back button works) |
| Form state | A form library or native form handling with validation schema |

Keep state as local as possible. Derive instead of duplicating. Avoid global stores for server data.

## Async and error handling
- Every data-driven view handles: loading, success, empty, error, and stale/refreshing.
- Error boundaries around routes and independent widgets. Retry options. Log errors to a tracking service with release version and user-safe context.
- Cancel stale requests (AbortController). Handle race conditions. Debounce search.
- Timeouts and offline handling. Optimistic updates with rollback.

## Routing and navigation (SPA)
- Update the document title, move focus to the new page's main heading, and announce navigation to assistive tech.
- Preserve scroll on back navigation. Handle 404 and unauthorized routes.
- Prefetch likely next routes. Use real links (`<a href>`) for navigation.

## Forms
- Native form semantics, `name` attributes, correct input types and `autocomplete`.
- Schema validation shared with the backend rules where possible. Always re-validate on the server.
- Disable only the submit during submission, never the whole form. Keep entered data on failure.

## Theming
- Light, dark, and optional brand themes through token overrides on `:root` or `[data-theme]`.
- Respect `prefers-color-scheme` by default, allow user override, persist choice, avoid flash of wrong theme (set theme attribute with a tiny inline script before paint).
- Set `color-scheme` so native controls match.

## Internationalization and localization
- Externalize all strings. No concatenation: use message formats with placeholders and plural/gender rules (ICU MessageFormat).
- Use `Intl` APIs for dates, numbers, currency, lists, relative time. Never hard-code formats.
- Allow 30-50% text expansion. Avoid fixed-width containers for text.
- **RTL support:** logical CSS properties, `dir` attribute, mirror directional icons, test with Arabic or Hebrew.
- Fonts for all target scripts (for example Devanagari, Arabic, CJK) with appropriate line height.
- Locale in URL, `hreflang` for SEO, language switcher that is visible and labelled in its own language.
- Do not use flags to represent languages. Do not embed text in images.

## Security (client side)
- Treat all data as untrusted. Escape output. Avoid `innerHTML`/`dangerouslySetInnerHTML` with unsanitized content, sanitize with a vetted library if needed.
- Set a Content Security Policy. Use `rel="noopener noreferrer"` on external links with `target="_blank"`.
- Store tokens carefully: prefer HttpOnly cookies over localStorage for session credentials. Never embed secrets in client bundles.
- Validate and encode URL parameters. Use Subresource Integrity for third-party scripts when possible.
- Keep dependencies updated and scanned.

## SEO and metadata
- Descriptive `<title>` and `<meta name="description">`, canonical URL, one `h1`, meaningful headings, semantic HTML, internal links, fast loading.
- Open Graph and Twitter card tags, structured data (JSON-LD) where relevant, `robots` and sitemap.
- Render critical content server-side or statically so crawlers and users see it immediately.

## Analytics, privacy, consent
- Collect the minimum. Honor consent and regional laws (GDPR, India's DPDP Act 2023, others). Do not load tracking before consent where required.
- Track meaningful events (task completion, errors), not everything.

## Testing
| Level | Tools (examples) | Focus |
| ----- | ---------------- | ----- |
| Unit/component | Vitest/Jest + Testing Library | Behavior as the user perceives it, states, accessibility queries |
| Accessibility | axe in tests and CI | Automated a11y rules |
| Visual regression | Storybook + Chromatic/Percy, Playwright screenshots | Unintended UI changes |
| End-to-end | Playwright, Cypress | Critical flows across browsers |
| Performance | Lighthouse CI, web-vitals | Budgets and regressions |

Query by role and label in tests (what users and assistive tech see), not by CSS class. Test keyboard interaction.

## Design system and handoff
- Document tokens and components in Storybook or similar, with usage guidelines and accessibility notes.
- Version the system. Changelog and deprecation policy.
- Keep design files and code tokens in sync (tokens exported from one source).

## Build and tooling
- TypeScript for safety. ESLint (with jsx-a11y or equivalent), Prettier, stylelint.
- Modern bundler (Vite, esbuild, Turbopack, Webpack as needed). Source maps for production errors.
- Hashed filenames for long caching. Environment-based config, no secrets in the client.
- CI: lint, type check, test, a11y, build, bundle-size check, Lighthouse.

## Browser support
- Define a browser support policy from analytics (for example last 2 versions of evergreen browsers plus iOS Safari and Android Chrome). Use feature detection and progressive enhancement. Check caniuse/MDN compatibility data before using new features.
