# Micro-interactions

Source key at the bottom. Numbers are defaults to tune to the motion personality,
not laws.

## Durations at a glance

| Thing | Duration | Sources |
|---|---|---|
| Press / toggle / checkbox | 70–150ms | Carbon fast-01 70ms; NN/g ~100ms; Emil 100–150ms |
| Hover color/lift | ~120ms in, 200–450ms out | Josh (125 in / 450 out) |
| Tooltip | ~125ms, from `scale(.97)` + opacity | Emil |
| Dropdown / popover | 150–250ms | Emil |
| Modal / drawer | 200–300ms (≤400 for large travel) | Emil, NN/g |
| Anything > 500ms in product UI | almost always too slow | NN/g |

NN/g: "far more common for animations to be too long than too short". 250ms
vs 300ms is perceptible.

## Press

```css
.btn { transition: transform 120ms var(--ease-out), background-color 120ms var(--ease-out); }
.btn:active:not(:disabled) { transform: scale(.97); }
```

- Physical / skeuomorphic UI: use `translateY(1–2px)` and swap to a "pressed"
  shadow instead of scale, so the control seats into the surface.
- Playful UI: `scale(.94)` with a spring back.
- Precise/dense tools: `scale(.98)` or only a background change.
- Press feedback must appear on pointer-down (`:active`), not on click release.

## Hover

```css
@media (hover: hover) {
  .card { transition: transform 300ms var(--ease-out), box-shadow 300ms var(--ease-out); }
  .card:hover { transition-duration: 120ms; transform: translateY(-2px); }
}
```

- Gate with `@media (hover: hover)` so a tap on touch devices doesn't leave a
  stuck hover (MDN).
- Fast in, relaxed out (Josh).
- **Doom flicker:** if hover moves the element out from under the cursor, it
  toggles at the edge. Put `:hover` on a stable parent and move a child.
- Hover-triggered layout shifts count toward CLS. Use transforms only.
- Hover state needs *more* contrast than rest (Vercel).
- Very frequent hovers (table rows, list items in a tool) get a background tint
  with no movement, or nothing at all (Emil: "likely benefit most from having no
  animation").

## Hover intent (menus, mega-nav)

```css
.menu { opacity: 0; transition: opacity 200ms; transition-delay: 250ms; pointer-events: none; }
.wrap:hover .menu { opacity: 1; transition-duration: 100ms; transition-delay: 0ms; pointer-events: auto; }
```

There's a grace delay on close so crossing a gap doesn't dismiss the menu. On
open, add ~100ms delay if the triggers sit in a row the pointer sweeps across.

## Tooltips

- Delay the first tooltip in a group (~400–600ms); once one is open, neighbours
  open **instantly, with no animation** (`[data-instant] { transition-duration: 0ms }`)
  (Emil, Vercel).
- Scale/fade from the side the tooltip is anchored to.

## Popovers, menus, selects

- `transform-origin` from the trigger: Radix
  `var(--radix-dropdown-menu-content-transform-origin)`, Base UI
  `var(--transform-origin)` (Emil). Modals are the exception and stay centred.
- Start at `scale(.95)` (or 0.93–0.97), never `scale(0)`. Nothing in the real
  world appears from nothing (Emil).
- Already-open content must not animate on first render (Motion
  `AnimatePresence initial={false}`).
- Exit faster than enter (about 20–30%).
- Command palettes and context menus opened many times a day: **no animation**
  (Raycast; macOS context menus appear instantly).

## Toggles, checkboxes, tabs

- A toggle knob moves with a spring or a strong ease-out (~150ms). The track color
  changes with it.
- Tabs: animate the indicator moving between tabs (shared layout / `layoutId`),
  and switch the content instantly or with a 120ms cross-fade. Don't slide whole
  panels on every tab change.
- Checkmarks can draw (stroke-dashoffset) in ~150ms; this is the classic place
  for delight that's still quick.

## Focus

- `:focus-visible` ring on every focusable element, never removed without a
  replacement (Vercel).
- WCAG 2.4.13 (AAA): ≥2px perimeter, 3:1 contrast between focused and unfocused.
  An inset ring needs ~3px.
- Don't animate focus rings with long transitions. Keyboard users move fast.

## Numbers that change

- `font-variant-numeric: tabular-nums` on anything that counts, ticks or sits in
  a column, so digits don't jitter (Vercel, Emil).
- Count-up animations only on a once-per-visit stat, never on live data.

## Theme switch

Disable all transitions for the switch, or every colored element animates at
once (Paco Coursey):

```js
const css = document.createElement("style");
css.textContent = "*,*::before,*::after{transition:none!important}";
document.head.appendChild(css);
setTheme(next);
getComputedStyle(document.body); // force a style flush before re-enabling
css.remove();
```

## Toasts (Sonner's lessons, Emil)

- Use transitions, not keyframes, so a quick succession glides instead of jumps.
- Pause timers on hover and when `document.hidden`.
- Fill gaps between stacked toasts with a pseudo-element so hover doesn't drop.
- Swipe-dismiss on distance **or** velocity (~0.11 px/ms), with pointer capture.

## Drags, sheets, swipes

- Rubber-band past bounds (friction) rather than a hard stop.
- Destructive actions commit on release, not mid-gesture (Rauno).
- Set `transform` directly on the element during drag, with no React re-render and no
  CSS variable on a parent (that restyles every child) (Vaul).
- Vaul's sheet: `cubic-bezier(0.32,0.72,0,1)` at 500ms. Longer than usual
  because it mimics iOS.

## Details people forget

1. `scrollbar-gutter: stable` so a scrollbar appearing doesn't shift layout or
   trigger FLIP.
2. `overscroll-behavior: contain` in modals and drawers.
3. `touch-action: manipulation`; set `-webkit-tap-highlight-color` deliberately.
4. Hit targets ≥24px (44px on touch). Extend small ones with a pseudo-element.
5. Mobile inputs ≥16px font, or iOS zooms on focus.
6. Hover and selection shouldn't fire mid-drag.
7. Use the real `…` character in "Saving…".
8. `transform-box: fill-box; transform-origin: center` for SVG parts.
9. A slight `filter: blur(2px)` mid-crossfade hides the double image when two
   states overlap (Emil). Use it on small elements only.

## Sources
Emil Kowalski: emilkowal.ski/ui/7-practical-animation-tips, /great-animations,
/you-dont-need-animations, /building-a-toast-component, /building-a-drawer-component ·
Rauno Freiberg: rauno.me/craft/interaction-design · Vercel Web Interface Guidelines:
vercel.com/design/guidelines · Josh W. Comeau: joshwcomeau.com/animation/css-transitions ·
NN/g: nngroup.com/articles/animation-duration · IBM Carbon motion ·
MDN @media hover · Paco Coursey: paco.me/writing/disable-theme-transitions ·
WCAG 2.4.13 Understanding doc.
