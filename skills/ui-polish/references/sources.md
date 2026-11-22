# Sources and where they disagree

These pages were read for this skill in November 2026. Use the list when a user asks "says who?", or
when tuning a value.

## Sources
- Emil Kowalski: Great animations, https://emilkowal.ski/ui/great-animations
- Emil Kowalski: You don't need animations, https://emilkowal.ski/ui/you-dont-need-animations
- Emil Kowalski: 7 practical animation tips, https://emilkowal.ski/ui/7-practical-animation-tips
- Emil Kowalski: Agents with taste, https://emilkowal.ski/ui/agents-with-taste
- Emil Kowalski: Building a toast (Sonner), https://emilkowal.ski/ui/building-a-toast-component
- Emil Kowalski: Building a drawer (Vaul), https://emilkowal.ski/ui/building-a-drawer-component
- Rauno Freiberg: Invisible details of interaction design, https://rauno.me/craft/interaction-design
- Rauno Freiberg: Novelty, https://rauno.me/craft/novelty
- Vercel Web Interface Guidelines, https://vercel.com/design/guidelines
- Apple HIG: Motion, https://developer.apple.com/design/human-interface-guidelines/motion
- Material 3 motion tokens, https://github.com/material-components/material-components-android/blob/master/docs/theming/Motion.md
- IBM Carbon: Motion, https://carbondesignsystem.com/elements/motion/overview/
- NN/g: Animation duration, https://www.nngroup.com/articles/animation-duration/
- NN/g: Skeleton screens, https://www.nngroup.com/articles/skeleton-screens/
- NN/g: Response times, https://www.nngroup.com/articles/response-times-3-important-limits/
- NN/g: Progress indicators, https://www.nngroup.com/articles/progress-indicators/
- Josh W. Comeau: CSS transitions, https://www.joshwcomeau.com/animation/css-transitions/
- Josh W. Comeau: Spring physics, https://www.joshwcomeau.com/animation/a-friendly-introduction-to-spring-physics/
- Josh W. Comeau: prefers-reduced-motion, https://www.joshwcomeau.com/react/prefers-reduced-motion/
- web.dev: Animations guide, https://web.dev/articles/animations-guide
- web.dev: CLS, https://web.dev/articles/optimize-cls
- web.dev: INP, https://web.dev/articles/optimize-inp
- web.dev: prefers-reduced-motion, https://web.dev/articles/prefers-reduced-motion
- MDN: View Transition API, https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API/Using
- Chrome: same-document view transitions, https://developer.chrome.com/docs/web-platform/view-transitions/same-document
- MDN: @starting-style, https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style
- MDN: @media hover, https://developer.mozilla.org/en-US/docs/Web/CSS/@media/hover
- Motion: layout animations, https://motion.dev/docs/react-layout-animations
- Motion: AnimatePresence, https://motion.dev/docs/react-animate-presence
- Paco Coursey: Disable theme transitions, https://paco.me/writing/disable-theme-transitions
- WCAG 2.3.3 and 2.4.13 Understanding docs, w3.org/WAI/WCAG22/Understanding/

## Key tokens
- **Carbon:**
  - fast-01 70, fast-02 110, moderate-01 150, moderate-02 240, slow-01 400, slow-02 700 (ms).
  - Productive standard `(0.2,0,0.38,0.9)`; expressive standard `(0.4,0.14,0.3,1)`.
- **M3:**
  - Short 50–200, medium 250–400, long 450–600, extra-long 700–1000 (ms).
  - Standard `(0.2,0,0,1)`, emphasized-decelerate `(0.05,0.7,0.1,1)`, emphasized-accelerate `(0.3,0,0.8,0.15)`.

## Where sources disagree (pick one and be consistent)
- **Exit easing:** Emil uses ease-out for both directions. NN/g, Josh, M3 and Carbon use ease-in/accelerate for exits.
- **Maximum duration:**
  - Emil says <300ms for product UI.
  - NN/g allows ≤400ms for big moves.
  - M3 and Carbon go up to 700–1000ms, for backgrounds and large surfaces.
  - Emil's own Sonner (400ms) and Vaul (500ms) run longer than his rule, because they carry personality.
- **Hover asymmetry:** for modals, exits are faster. For hover, Josh makes the *out* slower (125ms in / 450ms out).
- **Does hover animate at all:** Emil says frequent hovers are better with none. Others give hover curves.
- **Loading indicator delay:** Vercel uses 150–300ms. NN/g says nothing under ~1s.
- **Reduced motion:**
  - Josh and Chrome keep fades: "reduced, not none".
  - web.dev removes all non-essential movement.
  - Josh warns against blanket `* { transition: none }`.
- **Springs:** Josh likes them for motion. Vercel and Emil warn that JS/rAF animations drop frames under main-thread load, so prefer CSS, then WAAPI, then JS.
- **Stagger caps:** no primary source gives numbers. The 30–50ms per item, cap ~10, total ≲700ms used here is a heuristic, confirmed in practice on Algorithm Visualizer.

## Inferences, not sourced
The style→motion table in vibe-mapping.md is design judgment. No source maps
curves to "retro" or "luxury". Treat it as a starting point and check it
against the actual UI.
