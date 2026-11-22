# Loading & buffering

## Response-time limits (NN/g)

| Wait | What the user needs |
|---|---|
| < 0.1s | Nothing. It feels instant. |
| 0.1–1s | Immediate feedback on the control itself (pressed state, button busy). No looping indicator; it would only flash. |
| 1–10s | A busy indicator. Spinner for a module; skeleton for a page/region. 2–10s: add text ("Loading lessons…"). |
| > 10s | Percent-done + an estimate + cancel. Attention is lost otherwise. |

## Flash prevention

Sources disagree on the threshold: Vercel suggests a 150–300ms show-delay,
NN/g says no indicator under ~1s. Use **~300ms show-delay** with **≥400ms minimum
visible time** once shown, so fast loads show nothing and slow ones don't
flicker off immediately.

```ts
function useDelayedFlag(active: boolean, delay = 300, minVisible = 400) {
  const [shown, setShown] = useState(false);
  const since = useRef(0);
  useEffect(() => {
    if (active) {
      const t = setTimeout(() => { since.current = Date.now(); setShown(true); }, delay);
      return () => clearTimeout(t);
    }
    if (!shown) return;
    const left = Math.max(0, minVisible - (Date.now() - since.current));
    const t = setTimeout(() => setShown(false), left);
    return () => clearTimeout(t);
  }, [active]); // eslint-disable-line react-hooks/exhaustive-deps
  return shown;
}
```

## Skeletons

- For whole pages or regions with predictable shape (NN/g). Single small module →
  inline spinner. Uploads/conversions → progress bar.
- **Match the final layout exactly** (same boxes, heights, gaps), so nothing shifts
  when content arrives (Vercel; CLS target ≤0.1).
- Avoid "frame-only" skeletons (just a header and empty page). Users think it broke.
- Shimmer subtle, or a slow opacity pulse (1.2–1.6s). Stop it under reduced motion
  and keep a static tint.
- When content replaces the skeleton, cross-fade (~150ms). Don't run a second
  entrance cascade on top.

## Buttons that do work

- Keep the label and add a spinner: `Saving…` (real `…`). Width must not change (reserve
  space or overlay the spinner).
- `aria-busy="true"`, block double-submit, and lock sibling actions that would conflict.
- On success: a brief checkmark/"Saved" (≤1s) and return to rest. On failure: an
  error message near the control, and unlock.

## Optimistic UI

Update immediately when success is likely (toggle, like, reorder, rename) and
reconcile; roll back visibly with a message on failure. Vercel targets
<500ms for POST/PATCH/DELETE. Announce async results with a polite `aria-live`.

## Themed loading (fitting the vibe)

Loading is a fair place for character, because the user is already waiting:

- Retro/hardware: stepped progress (`steps(11)`), a "warming up" readout, a blinking
  cursor.
- Editorial: a thin top progress rule; skeleton blocks in paper tones.
- Playful: a small looping character, as long as it doesn't delay content.

Rule: a themed loader may *decorate* a real wait. It may never *create* one. If
data is ready, the boot sequence should be short (first visit only, ≤~800ms) or
skipped.

## Perceived performance

- A faster-moving spinner makes the same wait feel shorter (Emil).
- Shorter transitions make the whole app feel faster.
- Show the structure (skeleton or chrome) immediately and stream content in. Showing
  something real early beats a perfect reveal later.
- INP: paint visual feedback first (≤200ms), then do the heavy work
  (`requestAnimationFrame` → `setTimeout`).
