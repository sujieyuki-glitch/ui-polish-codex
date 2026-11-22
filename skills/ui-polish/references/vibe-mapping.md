# Reading the vibe → a motion personality

Polish feels forced when the motion comes from a generic library of effects
instead of from the product. A bouncy spring on a Swiss-grid finance tool reads
as a toy. A sober 150ms fade on a playful kids' app reads as unfinished.
Before picking any duration, write down a **motion personality**: three or four
sentences that a reviewer could check an animation against.

## Step 1: collect the evidence (5 minutes, read-only)

Look at what already exists. The motion must agree with these:

| Look at | What it tells you |
|---|---|
| Corner radii | Sharp (0–4px) → precise, short travel. Large/pill (12px+) → softer, springier. |
| Shadows & depth | Flat → motion via opacity/color, little travel. Layered/physical (bevels, wells) → things press, seat and slide like objects. |
| Type | Grotesk/mono → mechanical, linear-ish timing allowed for readouts. Serif/editorial → slow fades, little movement. Rounded/display → bounce is plausible. |
| Palette & texture | Grain, glow, scanlines, paper → there's a *material*; motion should follow that material's physics. |
| Density | Dense tool → fast, small, rare. Sparse marketing → room for larger, slower moments. |
| Copy voice | Dry/technical vs warm/jokey. Motion "speaks" in the same voice. |
| Existing motion | Any transitions already there define the baseline; extend them, don't add a second language. |
| Usage frequency | Things done 100×/day get almost no motion; things seen once per session can have a moment. |

## Step 2: name the metaphor (if there is one)

The strongest polish comes from the interface's own metaphor. Ask: *if this
UI were a physical object, how would its parts move?*

| Visual style | Metaphor | Motion that fits | Motion that would feel forced |
|---|---|---|---|
| Retro hardware / CRT / skeuomorphic | Machine with keys, tubes, dials | Keys depress 1–2px with a shadow change; a tube "warms up"; stepped (`steps()`) fills; channel-change flash; static burst | Floaty springs, parallax, glassy blur |
| Swiss / editorial / print | Paper, typography, grid | Opacity + short 4–8px rises; text cross-fades; underline wipes; almost no scale | Bounce, rotate, glow |
| Precise SaaS / dev tool (Linear, Vercel-style) | Instrument; speed is the brand | 120–200ms ease-out; no entrance on repeat views; layout animation on reorder; keyboard actions instant | Staggered hero reveals on every page, long fades |
| Playful / consumer / kids | Toy, rubber, paper cut-outs | Springs with visible overshoot; squash on press (scale .94); wiggle on error | Mechanical steps, ultra-fast cuts |
| Luxury / calm / wellness | Fabric, light, slow camera | Longer (300–500ms) opacity and blur-free fades; tiny scale (1.02); very few moving things | Snappy springs, playful bounce |
| Glass / spatial / "OS-like" | Layers of light | Scale+fade from the trigger origin; depth via blur only on one surface | Hard cuts, stepped timing |
| Data / terminal | Readout | Numbers tick (tabular-nums), cursor blink, line-by-line reveal, `steps()` | Decorative entrances on data that is changing |

If no metaphor exists, default to **"precise instrument"**: quick ease-out,
small travel, nothing ambient.

## Step 3: write the personality

Template:

```
Motion personality: <metaphor>. Things <verb> like <material>.
Speed: <brisk | measured | slow>; travel: <px range>; easing: <curve or spring>.
Signature moments (max 2): <the one or two big transitions that carry the vibe>.
Never: <2–3 effects that would break character>.
```

Example (Algorithm Visualizer, creamy CRT):

```
Motion personality: a 1980s instrument. Keys press into the chassis; the CRT
warms up, changes channel and shows static. Speed: brisk (≤400ms per piece);
travel 2–16px; ease-out (0.16,1,0.3,1), stepped fills for readouts.
Signature moments: CRT boot on first visit; channel change between lessons.
Never: springy overshoot, blur/glass, motion during stepping.
```

## Step 4: spend the budget on signature moments

A product gets one or two signature moments that carry the vibe, plus quiet,
consistent micro-interactions everywhere else. Spend the expressive budget
where users pause (first load, completing something, moving between major
places), and keep frequent actions nearly instant.

Signs a moment is forced:
- You can't say what it communicates (orientation, causality, feedback, status).
- It runs on an action the user repeats often (typing, stepping, tab switching).
- It borrows a metaphor the rest of the UI doesn't have (a bounce in a flat
  Swiss layout, a glow in a paper UI).
- It delays the content the user came for by more than ~0.5s after the first visit.
- Removing it makes the UI feel *calmer*, not *broken*.

Signs polish is missing:
- Controls have no pressed state, so clicks feel like nothing happened.
- State changes cut instantly, so the user loses track of what moved where.
- Loading is a blank area or a jump in layout.
- Hover reveals appear with no transition but disappear with a long one (or vice versa).
