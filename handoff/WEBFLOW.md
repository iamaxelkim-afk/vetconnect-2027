# Webflow handoff

## Variables
Forest #001F00; Green #00682D; Lime #8CC74F; Orange #FF6400; Cream #F5EBE1; White #FFFFFF; Off #FBFAF7; Ink #15231A; Muted #5A695D; Line #E0E3DC. Typography: e-Ukraine Head / e-Ukraine. Preserve existing clamp-based sizing and breakpoint rules.

## Component mapping
| Component | Existing selectors | Behavior |
|---|---|---|
| Header | .header .menu .navlinks | compact on scroll, fullscreen mobile menu |
| CTA | .vc-action .vc-arrow | fill-only hover, white arrow tile, magnetic desktop |
| Hero | .hero .brand-scene .action-scene .stats | stagger and depth |
| Manifesto | #about .vc-word | scroll gradient, interpolated scale |
| Pillar | .pillar | responsive cards, dashed separators |
| Audience | .audrow | responsive content |
| Program | .tab #agenda [data-schedule-day] | keyboard tabs and day switch |
| Ticket | .pass .pass-bottom | registration demo dialog |
| Venue | .venue-info details | native disclosure, animated height |
| Footer | .vc-footer-spring | spring animation |

Preserve IDs, data attributes and ARIA relationships. Use native Webflow components where possible, but do not attach duplicate Webflow interactions to JS-driven components. CSS retains cascade order intentionally to avoid regressions; revision blocks are marked. The release is not a native Webflow project or a fully normalized design system.

Motion: --motion-out cubic-bezier(.22,1,.36,1); --motion-soft cubic-bezier(.65,0,.25,1). Respect reduced motion.

QA: test 360/390/744/1024/1440/1920, Safari/iOS, Android, keyboard, menu focus, registration endpoint and real speaker content.
