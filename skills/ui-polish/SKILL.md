---
name: ui-polish
description: Add transitions, hover/press micro-interactions, entrance choreography and loading/buffering states to an existing web UI so it feels finished and alive — derived from the product's own visual vibe so nothing feels forced or generic. Use this whenever the user asks to "polish" a UI, add animations/transitions/motion/micro-interactions, make elements "appear one by one", add a page-load or first-visit effect, make hover/click feel nicer, add loading/skeleton/buffering states, make the app "feel more premium/alive/smooth", or says the UI feels static, abrupt, janky or unfinished — even if they never say "motion". Also use when reviewing whether existing animations are too much.
---

# ui-polish — motion that belongs to the product

Polish is the hundred small decisions that make an interface feel like one
considered object: keys that respond, state changes you can follow, loading
that never jumps, and one or two moments with character. It goes wrong in two
opposite ways: the UI stays **inert** (instant cuts, dead clicks, blank waits),
or it gets **forced** motion (generic fade-up-on-everything, bounces that don't
match the look, animation on actions people repeat all day).

This skill avoids both by deriving motion from the product's existing look,
spending the expressive budget on few moments, and verifying the result in a
browser instead of trusting the diff.

Use it on a UI that already exists. Building a new UI from scratch is the
`vibe-ui` skill's job; run that first if it's available, then this.

## Workflow

```
- [ ] 1. Read the vibe → write a motion personality
- [ ] 2. Inventory moments and rank them by frequency
- [ ] 3. Install motion tokens (one file) + reduced-motion handling
- [ ] 4. Layer 1: micro-interactions on every control
- [ ] 5. Layer 2: state & view transitions
- [ ] 6. Layer 3: entrance choreography and signature moments
- [ ] 7. Layer 4: loading and buffering
- [ ] 8. Verify: slow-motion filmstrip, reduced motion, settled-state tests
```

Work in this order. Each layer is useful alone, and cheap global consistency
(layers 1–2) matters more than a showpiece (layer 3).

### 1. Read the vibe → motion personality

Before picking any duration, look at radii, shadows, type, texture, density,
copy voice and any motion already present, and ask what the UI would be if it
were a physical object. Write the answer as a 3–4 line **motion personality**:
metaphor, speed, travel, easing, at most two signature moments, and 2–3
"never" effects. Show it to the user in one short paragraph before
implementing, because it's the cheapest point to catch a wrong read of their
taste.

→ `references/vibe-mapping.md` has the evidence checklist, a style→motion
table (retro hardware, Swiss, precise SaaS, playful, luxury, glass, terminal)
and the template.

The personality is the test for every later decision. If an animation doesn't
fit its sentences, cut it, however nice it looks in isolation.

### 2. Inventory moments, ranked by frequency

List every moment something changes: hover, press, toggle, open/close, tab
switch, route change, list add/remove/reorder, data refresh, first load, empty
→ populated, success, error. Next to each, estimate **how often a user sees
it**. Frequency decides the budget:

| Frequency | Treatment |
|---|---|
| Many times a minute (typing, stepping, keyboard nav, command menu) | **No animation.** Instant. At most a color change. |
| Many times a session (hover, press, tabs, toggles, dropdowns) | Micro: 100–200ms, small travel, consistent everywhere |
| A few times a session (route change, modal, new data set) | Transition: 200–300ms, shows where things went |
| Once per visit / once ever (first load, onboarding, completion) | Signature moment allowed: up to ~1.5s total, made of ≤400ms pieces |

Keyboard-initiated actions never animate: the user already knows what they
asked for, and motion just delays them.

### 3. Tokens first

Copy `assets/motion.css` (durations, easings, `--d` delay pattern, entrance
classes, reduced-motion block) and adapt its values to the personality. Put
JS-side timing (stagger tables, delays) in one module (`lib/motion.ts`), so the
whole choreography can be re-paced by editing one table. Never scatter literal
`300ms` values through components.

### 4. Layer 1 — micro-interactions

Every interactive element gets rest / hover / pressed / focus-visible /
disabled, and the press must be *felt*. The defaults below are adjusted to the
personality.

- Press: `scale(.97)` on `:active` (or, for physical/skeuomorphic UIs, a 1–2px
  `translateY` plus a shadow change, so the key seats into the chassis).
- Hover in fast (~120ms), out a little slower. Gate hover with `@media
  (hover: hover)` so taps don't leave stuck states.
- Transition named properties only, never `transition: all`.
- Popovers/menus scale from **the trigger** (`transform-origin` from Radix/Base
  UI vars) starting at `scale(.95)`, never `scale(0)`.
- Tooltips: delay the first, then make neighbours instant.

→ `references/micro-interactions.md` has the full list with values and the
"details people forget".

### 5. Layer 2 — state & view transitions

The job here is **continuity**: the user should never lose track of what
moved, appeared or went away.

- Enter with ease-out; exit ~20–30% faster. Use CSS transitions (which can be
  interrupted) for anything the user can retrigger quickly, and keyframes only
  for one-shot moments.
- Reorder, filter and expand use layout animation (FLIP): Motion's `layout`, or
  View Transitions.
- Decide the transition by **what changed** (new place vs same place with new
  data vs a step within the same data), using a content-identity key, not by
  which component re-rendered.

→ `references/transitions.md`

### 6. Layer 3 — entrance choreography & signature moments

"Elements appear one by one, but not strictly": regions arrive as a **loose,
overlapping cascade** that reads as one movement settling. Chrome (nav, sidebar)
comes first, then the page header, then the main stage, and the content inside
the stage comes last.

- Overlap: the next group starts before the previous finishes (60–100ms offsets
  between regions, 30–50ms between list items, capped at ~10 items).
- Each piece ≤400ms; the whole first-visit sequence ≲1.5s; content the user came
  for readable by ~1s.
- Play the full cascade **once per page load**, not on every in-app
  navigation. Later visits get a short transition (often only the content area).
- A signature moment comes from the metaphor (a CRT that warms up, a paper sheet
  that settles), not a generic fade-up.

→ `references/transitions.md` § Choreography has timeline structure and code.

### 7. Layer 4 — loading & buffering

- Under ~300ms, show nothing extra (an indicator would just flash). Once you show
  one, keep it for at least ~400ms.
- Page or region with predictable shape → skeleton matching the final layout
  exactly (no layout shift). Single module → inline spinner. Long jobs (>10s) →
  progress with percent and a cancel.
- Buttons that submit keep their label and add a spinner (`Saving…`), locked
  against double-submit.
- When success is likely, update optimistically and reconcile.
- Loading can carry the vibe too (a stepped "warming up" bar on a retro UI),
  but it must never add wait time that real loading doesn't need.

→ `references/loading.md`

### 8. Verify, because motion bugs hide in the diff

Motion can't be judged by reading code. Run the app and:

1. **Slow-motion filmstrip.** Set the animation playback rate to 0.1 via CDP and
   screenshot at intervals. Overlaps, gaps, out-of-order parts and flashes become
   obvious. Look at it.
2. **Reduced motion.** Emulate `prefers-reduced-motion: reduce`. Everything is
   immediately present, with no delayed pop-ins. Delays survive the usual global
   `0.01ms` snippet, so choreography classes need `animation: none`.
3. **Settled state.** After motion, elements have `opacity: 1` and `transform:
   none`. Use fill-mode `backwards`, not `both`, so finished elements don't stay
   on compositor layers, which changes how text renders.
4. **Repeat interactions.** Do the frequent actions (step, sort, swap, type) and
   assert that no entrance animation replays. DOM moves restart CSS animations.
5. **Tests wait like a user does.** Screenshots, axe and geometry checks run after
   `document.getAnimations()` settles (excluding infinite loops).
6. **Performance.** Use only `transform`/`opacity`/`filter` on small areas. Check
   4× CPU throttle, and look for paint flashing during transitions.

→ `references/field-notes.md` covers nine real bugs from a shipped project
(fill-mode text antialiasing, animations restarting on reorder, reduced-motion
delays, wrong server HTML exposed by an entrance, and more), with fixes and
tests. Read it before step 8.

→ `references/verify.md` has the filmstrip script, settle helper and Playwright
assertions.

→ `references/sources.md` has citations, M3/Carbon token values, and where the
sources disagree (exit easing, max duration, loader delay). Use it when tuning or
when the user asks why.

## Ship gate

- [ ] A motion personality exists and every animation fits it
- [ ] Frequent and keyboard actions are instant; nothing replays on repeat actions
- [ ] Every control: hover (hover-capable devices only), pressed, focus-visible, disabled
- [ ] Only `transform`/`opacity` animate (plus color on small elements); no `transition: all`
- [ ] Entrances ≤400ms per piece; first visit settles ≲1.5s; exits faster than entrances
- [ ] Popovers scale from their trigger, never from 0
- [ ] Loading: no flash under ~300ms, skeletons match layout, no layout shift
- [ ] Reduced motion: no movement, no delayed pop-ins, decorative overlays hidden, fades OK
- [ ] Settled UI pixel-identical to pre-motion baselines (if the project has visual tests)
- [ ] Watched in a slowed filmstrip and at normal speed, and it looked right

## Reporting

When done, tell the user in plain language: the personality you chose, the
signature moments, what got micro-interactions, what you deliberately left
instant and why, and anything you couldn't verify visually.
