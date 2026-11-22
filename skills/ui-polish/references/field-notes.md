# Field notes: bugs real polish work hit

These all happened while adding an entrance cascade and CRT transitions to a
Next.js app (Algorithm Visualizer, "creamy CRT" theme). Each one looked fine in
a quick manual check, and a test caught it. Read this before shipping any
entrance or transition, since these failures are generic.

## 1. `animation-fill-mode: both` changes how settled text renders

**Symptom:** after the entrance finished, screenshot baselines differed by a few
dozen pixels on text and small dots. Nothing looked wrong to the eye.

**Cause:** `both` keeps the final keyframe applied forever. An element holding a
`transform` (even an identity one from the keyframe) stays promoted to its own
compositor layer, and text on a layer is antialiased differently (grayscale vs
subpixel).

**Fix:** use `backwards` for entrances. The element is held at the `from` frame
during its delay, then returns to its normal style once the animation ends, with no
held transform and no layer. Keep `both` only for overlays that should *end*
hidden (they finish at `opacity: 0; visibility: hidden`).

```css
.enter { animation: enter-rise 400ms var(--ease-out) backwards; animation-delay: var(--d, 0ms); }
```

**Test:** once settled, assert `getComputedStyle(el).transform === "none"` and
`opacity === "1"`, not merely "visible".

## 2. CSS animations restart when React moves a DOM node

**Symptom:** a bar chart with a grow-in animation worked on load. Later, during the
algorithm, every swap made the two swapped bars shrink to 0 and regrow.

**Cause:** reordering keyed children makes React move DOM nodes. Chrome restarts CSS
animations on an element that is removed and reinserted, and a move counts as both.

**Fix:** gate entrance classes on "has this content's entrance already played?",
not on the class merely being present. Store the key of the content whose
entrance finished, and set it from `onAnimationEnd` of the last item:

```tsx
const [risenKey, setRisenKey] = useState("");
const rising = risenKey !== stageKey;          // stageKey = identity of the content
<div className={rising ? "bar-rise" : ""} … />
<span onAnimationEnd={(e) => e.animationName === "fade-up" && isLast && setRisenKey(stageKey)} />
```

**Test:** step through the interaction that reorders things, then assert that no
entrance animation is running: `document.getAnimations()` filtered by name.

## 3. The global reduced-motion snippet doesn't remove delays

**Symptom:** with `prefers-reduced-motion: reduce`, staggered items still popped in
late, one by one.

**Cause:** the common snippet sets `animation-duration: 0.01ms !important`, but
leaves `animation-delay`. With `backwards` fill, each element stays at its hidden
`from` frame for its whole delay.

**Fix:** for choreography classes, remove the animation entirely, and hide
decorative overlays:

```css
@media (prefers-reduced-motion: reduce) {
  .enter, .enter-module, .bar-rise, .node-pop, .fade-in { animation: none; }
  .crt-boot, .crt-channel, .crt-static { display: none; }
}
```

## 4. An entrance exposes what the server rendered

**Symptom:** with a slow first paint, every lesson page briefly showed the *default*
lesson, then swapped to the correct one.

**Cause:** the client store started on a default and loaded the real data in an
effect, so the server HTML was always the default. The entrance animation made the
swap more noticeable, not less.

**Fix:** before the store is hydrated, render from a pure `initialFor(slug)`
computed from route params. **Test:** fetch the raw HTML and assert it contains
the right heading.

Generalize: before choreographing a first paint, make sure the first paint is the
*correct* content. Animation can't hide a wrong frame.

## 5. Tests that measure geometry must wait for the settled state

Bar-height assertions flaked because they read heights while bars were still
scaling up. Do what the user does and wait until the motion stops:

```ts
export const settled = (page) => page.waitForFunction(() =>
  document.getAnimations().every((a) =>
    a.playState !== "running" || a.effect?.getTiming().iterations === Infinity));
```

Put it in the shared `open()` helper so every screenshot and axe scan runs on the
settled UI. Infinite ambient loops (a status LED) are excluded, because they
never finish.

## 6. Decide the transition by *what changed*, not by which component re-rendered

There were three ways the stage could change, and each needed a different
transition:

| What changed | Transition | Why |
|---|---|---|
| First visit in this tab | Full cascade + CRT boot (~1.5s total) | Sets the tone once |
| Different lesson | "Channel change" flash with the lesson label (~380ms) | Navigation; orient the user |
| Same lesson, new input | Static burst (~260ms), content re-rises | Same place, new data |
| Stepping/scrubbing | Nothing replays | Used dozens of times a minute |

Implement it as a content identity key (`slug|input|params`) and keep the previous
key in a ref. If the slug changed, play the channel change; otherwise play the retune.
Store "intro played" in module state (one per page load, not in localStorage), so a
reload replays it but in-app navigation never does.

## 7. Small ordering bugs inside one element

On graph nodes, the distance badge under each node faded in before its disc
popped, because the animation sat on the disc only. Put the entrance on the
wrapper that holds both, so related parts arrive together.

## 8. Verify choreography by slowing it down

A 1.5-second cascade is too fast to judge by eye. Slow every animation 10× with
CDP and take a filmstrip:

```ts
const cdp = await page.context().newCDPSession(page);
await cdp.send("Animation.enable");
await cdp.send("Animation.setPlaybackRate", { playbackRate: 0.1 });
for (const t of [150, 350, 600, 900, 1200, 1600]) { /* screenshot at t*10 ms */ }
```

At 10× slower, overlaps, gaps, and out-of-order items are obvious.

## 9. Timeline in one file

All delays lived in one `lib/motion.ts` table (`T.topbar = 0, T.sidebar = 60, …`)
plus `at(ms)` (sets the `--d` CSS variable) and `stagger(base, i, step, cap)`.
Re-pacing the whole cascade then means editing one table, and tests can assert
the order (topbar < title < stage < rail < transport < first bar < last bar <
1600ms) instead of exact numbers.
