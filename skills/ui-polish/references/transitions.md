# State & view transitions, and choreography

## Easing

| Situation | Curve | Notes |
|---|---|---|
| Entering | strong ease-out: `cubic-bezier(0.16,1,0.3,1)` or M3 emphasized-decelerate `(0.05,0.7,0.1,1)` | The default for ~80% of UI motion. Built-in `ease-out` is too weak (Emil). |
| Exiting for good | ease-in / accelerate: M3 `(0.3,0,1,1)`, Carbon `(0.2,0,1,0.9)` | Sources disagree. Emil uses ease-out for exits too. Either is fine; just be consistent and make exits faster. |
| Moving/morphing on screen | ease-in-out: M3 standard `(0.2,0,0,1)` | Element stays visible throughout |
| Hover | `ease` | Emil's flowchart |
| Constant motion (spinner, marquee) | `linear` | Only here |
| Readouts, retro/mechanical | `steps(n, end)` | Stepped fills feel like hardware |
| User-driven (drag, toggle) | spring (Motion `{type:"spring", stiffness:400, damping:30}`) | Velocity carries over from the gesture |

**Productive vs expressive** (Carbon): productive motion (buttons, tables,
dropdowns) is quick and subtle; expressive motion (page opens, primary
moments) is longer and more pronounced, and only for occasional significant
moments. M3 says the same: Standard for utility, Emphasized for brand moments.

## Duration scales with distance

Small travel means shorter; across the screen means longer, up to ~400ms. A tooltip moving
4px and a sheet moving 400px don't share a duration. Exits are ~20–30% faster
than entrances (NN/g: 300ms in, 200–250ms out).

## Interruptibility

- Users must be able to cancel or redirect motion (Vercel, Apple HIG).
- **CSS transitions retarget mid-flight; keyframes restart.** Anything that can be
  retriggered quickly (toasts, toggles, hover, drawers) uses transitions. Use keyframes
  for one-shot moments (first-visit entrance, completion flourish).
- Never block input until an animation finishes.

## Spatial consistency

- Leave the way you came (HIG). A sheet that slides up dismisses down.
- Motion starts from its cause: popover from the trigger, a new row from where it
  was added, a deleted item collapsing in place.
- Forward/back navigation should mirror (View Transition *types* make this easy).

## Which transition? Decide by *what changed*

Give the main content area an identity key built from what defines it
(`route|params|dataset-id`) and compare it to the previous key (keep it in a ref):

| Change | Transition |
|---|---|
| New place (route, lesson, record) | A navigation transition. Orient the user (title swap, content cross-fade/slide, or a themed moment like a CRT "channel change"). |
| Same place, new data (refresh, shuffle, filter) | A quick "retune": content re-enters in place, ~250ms. |
| A step within the same data (pagination of a timeline, stepping, selection) | **No entrance.** Animate only the parts that changed (FLIP/layout). |
| Same key (re-render) | Nothing. |

Keying a subtree by this identity (`key={stageKey}`) is also the cleanest way to
retrigger one-shot CSS entrances without timers.

## Layout animation (FLIP)

- Motion: `<motion.li layout>` with stable, non-index keys. Children also need
  `layout` for scale correction. `borderRadius`/`boxShadow` are only corrected when
  set via `style`. Use `layout="position"` for text/images whose aspect ratio
  changes. `layoutId` for shared elements (tab indicators, card → detail).
- `LayoutGroup` for siblings that don't re-render together.
- Inline elements and SVG don't layout-animate.
- `AnimatePresence`: keep it mounted with the condition *inside* it, use stable keys,
  and `initial={false}` to skip the first render.

## View Transitions API

- Same-document: `document.startViewTransition(() => update())`. Feature-detect
  it. In React, flush with `flushSync` inside the callback.
- Cross-document (MPA): `@view-transition { navigation: auto; }` on both pages.
- `view-transition-name` must be unique among rendered elements, or the whole
  transition is skipped. Generate it from the record id. Remove names after the
  transition so bfcache back-navigation doesn't collide.
- Time it on `::view-transition-group(name)`. Use types +
  `:active-view-transition-type(forward)` for direction.
- The page is frozen during an async update callback, so fetch first, then start.
- Only one runs at a time; a new one skips the old.
- It degrades to an instant change, so it's safe to ship unguarded.

## `@starting-style` (entry without JS)

```css
.panel { opacity: 1; transform: none; transition: opacity 200ms, transform 200ms var(--ease-out),
  display 200ms allow-discrete, overlay 200ms allow-discrete; }
@starting-style { .panel { opacity: 0; transform: translateY(6px); } } /* after the main rule */
.panel[hidden] { display: none; opacity: 0; }
```

Baseline 2024. Good for popovers and dialogs (`allow-discrete` so exit
isn't instant).

---

## Choreography: the first-visit cascade

What people mean by "elements appear one by one, but not strictly one by one"
is a **loose, overlapping cascade**: groups of elements arrive in reading order,
each group starting before the previous one has finished, so it reads as one
movement settling into place.

### Structure

1. **Chrome** (top bar, sidebar): first, small travel (6–8px), from its own edge
   (top bar drops down, sidebar rises).
2. **Context** (page title, breadcrumb, chips): 60–100ms later; chips stagger
   ~45ms.
3. **Main stage** (the thing the user came for): its frame enters as a module
   (`translateY(16px) scale(.985)`).
4. **Supporting panels** (rail, inspector, controls): 80–120ms after the stage,
   sections staggering ~60ms.
5. **Content inside the stage** (bars, cards, chart marks, list rows): last,
   staggered 30–50ms per item, **capped at ~10 items** so long lists don't make
   people wait. Items 10+ share the last delay.

Overlap is the key: region offsets (60–120ms) are much shorter than each
region's duration (~400ms), so 3–4 things are always in motion together but
they started at visibly different times.

### Budgets

- Each piece: ≤400ms.
- Whole sequence: ≲1.5s; the primary content is readable by ~1s.
- Travel: 6–16px. Large distances look theatrical and slow.
- Stagger: there's no authoritative numeric cap. Rauno only says to treat it as a
  special moment, and an unofficial heuristic puts total stagger at ~600–700ms
  before late items feel detached.

### When to play it

- **Once per page load**, kept in module state (resets on reload, survives in-app
  navigation). Not in localStorage. A user who reloads expects the welcome; a
  user clicking between pages doesn't want it again (Rauno: the iOS home-screen
  stagger plays at setup, not every unlock).
- In-app navigation after that gets the lighter "new place" transition on the
  content area only. Chrome stays put.

### Implementation pattern (CSS + one timeline module)

```ts
// lib/motion.ts — the whole timeline in one table, so pacing is one edit
export const T = { topbar: 0, sidebar: 60, header: 140, stage: 220, rail: 320, transport: 440, content: 920 } as const;
export const at = (ms: number) => ({ "--d": `${Math.round(ms)}ms` }) as React.CSSProperties;
export const stagger = (base: number, i: number, step: number, cap = 10) => base + Math.min(i, cap) * step;
let entered = false; export const hasEntered = () => entered; export const markEntered = () => { entered = true; };
```

```tsx
const [intro] = useState(() => !hasEntered());
useEffect(() => { markEntered(); }, []);
<header className={intro ? "enter enter-down" : ""} style={at(T.topbar)} />
{items.map((it, i) => <li key={it.id} className={intro ? "enter" : ""} style={at(stagger(T.content, i, 40))} />)}
```

```css
.enter { animation: enter-rise 400ms var(--ease-out) backwards; animation-delay: var(--d, 0ms); }
```

Fill mode `backwards` (not `both`): see field-notes.md §1. The first paint must
already be the right content (field-notes.md §4), and the SSR HTML must include
the delay styles so nothing flashes before hydration.

### Signature moments

One or two moments that carry the metaphor, placed where users pause: first
load, finishing something, entering a major new place. Examples by style:

- Retro hardware: tube warm-up readout + beam opening; channel-change flash; static
  burst on new input; one bright sweep on completion.
- Editorial: the headline sets first (cross-fade, no movement), then the body
  settles; on completion, an underline wipes in.
- Precise SaaS: no welcome. Instead, a crisp layout morph when a list re-sorts, and a
  checkmark draw on success.
- Playful: a spring-in mascot or confetti *only* on a real achievement.

Ambient infinite loops (pulsing LEDs, floating cards) cost attention forever.
Allow at most one, tiny, carrying status ("live", "recording"), and stop it
under reduced motion.
