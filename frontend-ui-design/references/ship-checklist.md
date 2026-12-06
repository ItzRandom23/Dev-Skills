# Frontend Ship Checklist

Mark PASS, FAIL, or UNKNOWN. Critical items block launch.

## Critical
- [ ] Primary task works end to end on mobile and desktop
- [ ] Keyboard-only use works, focus visible and not obscured
- [ ] Text contrast meets 4.5:1 (3:1 large text and UI components)
- [ ] No horizontal scroll at 320 px, usable at 200% zoom and larger text
- [ ] Forms labelled, errors specific, input preserved, server-side validation backing it
- [ ] Loading, empty, error, and success states exist for every data-driven view
- [ ] No console errors, no broken links or images, no mixed content
- [ ] HTTPS only, CSP and secure headers set, no secrets in client code
- [ ] Core Web Vitals within targets on a mid-range phone and slow 4G

## Design quality
- [ ] Tokens used consistently (color, type, spacing, radius), no one-off values
- [ ] Clear hierarchy and one primary action per view
- [ ] Real content tested: long names, large numbers, missing data, many items
- [ ] Copy is specific and consistent, buttons describe actions, errors explain fixes
- [ ] Iconography consistent, icons labelled, imagery optimized and cropped intentionally
- [ ] Dark mode and high contrast checked if supported
- [ ] Motion purposeful, reduced-motion honored

## Accessibility
- [ ] Semantic HTML, landmarks, headings in order, skip link, page titles, `lang`
- [ ] Alt text correct, decorative images hidden from assistive tech
- [ ] Targets at least 24x24 CSS px, alternatives to dragging
- [ ] Dialogs trap and restore focus, Escape closes
- [ ] Live regions for important dynamic updates
- [ ] Automated checks pass, plus manual keyboard and screen reader pass on key flows

## Performance
- [ ] Budgets enforced in CI
- [ ] LCP image prioritized, all media sized, fonts optimized
- [ ] Code split, third-party scripts audited
- [ ] Caching headers and CDN configured

## Responsive and compatibility
- [ ] Tested on real iOS Safari and Android Chrome, plus latest desktop Chrome, Firefox, Safari, Edge
- [ ] Portrait and landscape, safe areas, virtual keyboard behavior
- [ ] Touch, mouse, and keyboard input all work (no hover-only features)

## Content, SEO, sharing
- [ ] Unique titles and meta descriptions, canonical URLs, heading structure
- [ ] Open Graph/Twitter images and text, favicon and app icons, manifest
- [ ] Sitemap and robots, 404 and error pages designed
- [ ] Structured data where relevant

## Privacy and legal
- [ ] Cookie/consent handling and privacy policy where required
- [ ] Analytics respects consent, collects minimum data
- [ ] Terms, licenses for fonts/images/icons verified

## Internationalization (if applicable)
- [ ] Strings externalized, plurals and formats handled, text expansion tested
- [ ] RTL checked, fonts cover all scripts, language switcher works

## Operations
- [ ] Error tracking and performance monitoring (RUM) live with release versions
- [ ] Source maps uploaded privately, rollback plan ready
- [ ] Feature flags for risky changes
- [ ] Documentation: component library, tokens, README, known issues

## Post-launch (first week)
1. Watch error rate, Web Vitals, and key funnel metrics.
2. Review session recordings or user feedback for friction points.
3. Fix top issues, record learnings, schedule accessibility and performance audits.

## Report format
**Blockers**, **High-risk gaps**, **Improvements**, **Passed**, **Unknown (needs checking)**, each with a concrete next action.
