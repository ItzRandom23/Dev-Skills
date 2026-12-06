# Frontend Performance

Performance is user experience. Slow pages lose people, especially on mid-range phones and unreliable networks. Design for the median user's device, not your developer machine.

## Core Web Vitals (75th percentile of real users)
| Metric | Meaning | Good |
| ------ | ------- | ---- |
| **LCP** Largest Contentful Paint | When the main content appears | 2.5 s or less |
| **INP** Interaction to Next Paint | Responsiveness to input | 200 ms or less |
| **CLS** Cumulative Layout Shift | Visual stability | 0.1 or less |

Also watch TTFB (server response), FCP, total blocking time (lab proxy for INP), and JS/CSS/image bytes.

## Measure
- **Lab:** Lighthouse, WebPageTest, DevTools Performance panel with CPU and network throttling.
- **Field (RUM):** the web-vitals library, CrUX data, your analytics. Field data is the truth.
- Set a performance budget (for example: JS under 170 KB compressed on first load for content sites, LCP image under 200 KB, total page under 1.5 MB) and fail CI when exceeded. Adjust numbers for your product.

## Improve LCP
- Fast server response: CDN, caching, efficient backend, HTTP/2 or HTTP/3, compression.
- Make the LCP element discoverable in the HTML (not injected late by JS or hidden in CSS background).
- Preload the LCP image or font, use `fetchpriority="high"` on the hero image. **Do not lazy-load the LCP image.**
- Serve right-sized, modern-format images (AVIF/WebP) with `srcset` and `sizes`.
- Inline critical CSS or keep CSS small. Avoid render-blocking scripts and stylesheets.
- Server-side render or statically generate content pages instead of client-only rendering.

## Improve INP
- Keep the main thread free: break up long tasks (over 50 ms), defer non-critical work, use `requestIdleCallback`, `scheduler.yield()` or `setTimeout` chunking.
- Ship less JavaScript. Code-split by route and by interaction. Avoid heavy third-party scripts.
- Debounce or throttle input handlers. Use passive listeners for scroll and touch.
- Avoid forced synchronous layout (reading layout right after writing styles in loops).
- Virtualize long lists. Memoize expensive renders. Move heavy computation to Web Workers.
- Provide immediate visual feedback on interaction, then do the heavy work.

## Improve CLS
- Set `width` and `height` (or `aspect-ratio`) on images, video, iframes, and embeds.
- Reserve space for ads, banners, late-loading components, and skeletons that match final size.
- Avoid inserting content above existing content. Animate with `transform`, not layout properties.
- Font loading: `font-display: swap` or `optional`, matched fallback metrics (`size-adjust`, `ascent-override`), preload critical fonts.

## Images
- Formats: AVIF, then WebP, then JPEG/PNG fallback via `<picture>`. SVG for icons and simple graphics.
- Responsive: `srcset` and `sizes`, plus art direction when crops differ.
- `loading="lazy"` and `decoding="async"` for below-the-fold images.
- Compress sensibly. Avoid serving larger than displayed. Use an image CDN for on-the-fly resizing.
- Use CSS or SVG instead of images for simple shapes and gradients. Use `<video>` instead of large GIFs.

## Fonts
- Prefer system fonts or a single variable font. Subset to needed characters/scripts, serve WOFF2, self-host.
- Limit weights and styles. Preload only the one or two critical files.
- Use `unicode-range` for multi-script sites.

## JavaScript
- Remove unused code and dependencies. Check bundle contents (bundle analyzer). Prefer lighter libraries and native browser features.
- Tree-shake, minify, compress (brotli). Use modern output where browser support allows.
- Defer or async non-critical scripts. Load third-party tags after interaction or idle. Audit tag managers regularly.
- Hydration cost: consider partial/islands hydration, streaming SSR, or server components for content-heavy pages.
- Avoid shipping large polyfills or whole utility libraries for one function.

## CSS
- Keep critical CSS small. Remove unused CSS. Avoid deeply nested selectors and expensive effects (large blurs, heavy filters, huge box-shadows) on big areas.
- Use `content-visibility: auto` for long offscreen sections, with `contain-intrinsic-size`.
- Animate `transform` and `opacity`. Use `will-change` sparingly.

## Network and caching
- HTTP caching: long-lived `Cache-Control: immutable` for hashed assets, short or revalidated for HTML.
- CDN for static assets and edge caching. HTTP/2 or HTTP/3, brotli.
- `preconnect` to critical third-party origins, `dns-prefetch` for others. `preload` only what is truly critical. Prefetch likely next routes.
- Service workers for offline and instant repeat visits when appropriate, with careful update strategy.
- Reduce request count and avoid waterfalls (chained dependent requests). Fetch data in parallel and as early as possible.

## Data and rendering strategy
| Page type | Good fit |
| --------- | -------- |
| Marketing, docs, blogs | Static generation or SSR with CDN caching |
| E-commerce listing/product | SSR/ISR with edge caching, optimized images |
| Dashboards behind login | Client rendering with code splitting, skeletons, efficient data fetching |
| Highly interactive apps | SPA with lazy routes, state kept minimal |

## Perceived performance
- Skeletons, progressive rendering, optimistic updates, instant visual response to taps.
- Prioritize above-the-fold. Lazy-load the rest. Avoid blocking spinners over the whole page.

## Low-end and data-constrained users
- Test on throttled CPU (4-6x slowdown) and slow 4G. Respect `prefers-reduced-data` and `Save-Data` where it makes sense.
- Keep functionality working without heavy JS where feasible (progressive enhancement).

## Checklist
- [ ] LCP, INP, CLS targets met in lab and field
- [ ] JS/CSS/image budgets set and enforced in CI
- [ ] Hero image prioritized, not lazy-loaded, correct size and format
- [ ] All media have dimensions, no layout shift
- [ ] Fonts subset, preloaded sparingly, fallback metrics tuned
- [ ] Code-split, third-party scripts audited and deferred
- [ ] Caching headers and CDN configured
- [ ] Tested on a slow device and network
