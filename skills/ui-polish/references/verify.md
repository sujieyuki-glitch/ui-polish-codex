# Verifying motion

You can't review motion from the diff. Run the app, look at it, and lock in
the behaviour with a few tests.

## 1. Slow-motion filmstrip (Playwright + CDP, Chromium)

```ts
// scratch/filmstrip.spec.ts. Throwaway; delete after looking.
import { test } from "@playwright/test";
test("filmstrip", async ({ page }) => {
  const cdp = await page.context().newCDPSession(page);
  await cdp.send("Animation.enable");
  await cdp.send("Animation.setPlaybackRate", { playbackRate: 0.1 });
  await page.goto("/", { waitUntil: "commit" });
  for (const t of [100, 250, 400, 600, 900, 1200, 1600]) {
    const now = await page.evaluate(() => performance.now()); // ms since navigation start
    await page.waitForTimeout(Math.max(0, t * 10 - now));     // t is "real-speed" ms
    await page.screenshot({ path: `filmstrip-${t}.png` });
  }
});
```

Then **read the images**. Check:
- Does the order match the plan (chrome → context → stage → panels → content)?
- Do regions overlap, or does it feel like a queue? Are there dead gaps?
- Does any related pair arrive separately (label before its box)?
- Any flash of wrong or unstyled content in the first frame?

## 2. Settle helper (put it in the shared `open()`)

```ts
export const settled = (page) => page.waitForFunction(() =>
  document.getAnimations().every((a) =>
    a.playState !== "running" || a.effect?.getTiming().iterations === Infinity));
```

Screenshots, axe scans and geometry assertions run only after this.

## 3. Assertions worth having

```ts
// order, not exact ms, so re-pacing doesn't break tests
const delayOf = (l) => l.evaluate((e) => parseFloat(getComputedStyle(e).animationDelay) * 1000);
expect(await delayOf(topbar)).toBeLessThan(await delayOf(title));
expect(await delayOf(lastItem)).toBeLessThan(1600);

// settled = really settled (no held transform → no compositor layer, same text rendering)
expect(await el.evaluate((e) => [getComputedStyle(e).opacity, getComputedStyle(e).transform])).toEqual(["1", "none"]);

// repeat actions never replay entrances
for (let i = 0; i < 3; i++) await page.keyboard.press("ArrowRight");
const running = await page.evaluate(() => document.getAnimations()
  .filter((a) => a.playState === "running" && a.effect?.getTiming().iterations !== Infinity)
  .map((a) => (a as CSSAnimation).animationName));
expect(running.filter((n) => /enter|rise|pop/.test(n))).toEqual([]);

// the intro plays once; in-app navigation doesn't replay it
await page.getByRole("link", { name: "Next" }).click();
expect(await header.getAttribute("class")).not.toMatch(/\benter\b/);

// server HTML already has the right content (an entrance can't hide a wrong first frame)
expect(await (await request.get("/items/42")).text()).toMatch(/<h1[^>]*>Item 42</);
```

## 4. Reduced motion

```ts
test.use({ reducedMotion: "reduce" });
// everything present immediately: no animation, no delay holding things hidden
expect(await el.evaluate((e) => getComputedStyle(e).animationName)).toBe("none");
await expect(page.getByTestId("boot-overlay")).toBeHidden();
```

## 5. Visual baselines

If the project has screenshot tests, the settled UI after adding motion should be
**pixel-identical** to the baselines from before. If it isn't, the motion left
something behind (a held transform, an opacity slightly below 1, a leftover
overlay). Fix the cause instead of updating the baselines.

## 6. Performance spot-check

- DevTools → Rendering → Paint flashing: green during a transition means you animated
  a paint property.
- Performance panel with 4× CPU throttle: no long frames during the cascade.
- Use `will-change` only to fix an observed jank, scoped and temporary.
