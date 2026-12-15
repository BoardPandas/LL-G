---
tech: svelte
tags: [svelte5, runes, effect, state, untrack, effect_update_depth_exceeded, performance, webview2]
severity: high
---
# $effect that reads the $state it writes loops on every flush

## PROBLEM
A Svelte 5 `$effect` that reads a `$state` and writes it back through a helper returning a new object (`x = clamp(x, box)`) subscribes to its own output. Every write re-runs it, so it loops until Svelte throws `effect_update_depth_exceeded` after about 1000 runs. The effect stays dirty, so the whole loop repeats on every later flush, meaning on every state change anywhere in the component.

This failure is silent and expensive. In a WebView2 or WKWebView app the console is invisible. If the effect sits behind a non-default setting, it can stay latent for months. It shows up only when an unrelated change makes something flush often, such as a `$state` counter bumped on every `mousemove`.

The symptom observed was in a remote-control viewer that forwards one pointer move per animation frame. It forwarded about 2 moves a second. The remote pointer trailed the user's hand by 1 to 3 seconds, and the app's own menus lagged. Clicks still landed at once, because they carry their own position.

## WRONG
```ts
let pan = $state({ x: 0, y: 0 });
$effect(() => {
  void stageWidth; void stageHeight;           // meant to re-run on resize
  pan = clampPan(pan, { boxWidth: stageWidth, boxHeight: stageHeight }); // reads pan -> subscribes; new object -> re-runs forever
});
```

## RIGHT
```ts
import { untrack } from "svelte";
$effect(() => {
  // depends on the size only; reads pan without subscribing
  pan = clampPan(untrack(() => pan), { boxWidth: stageWidth, boxHeight: stageHeight });
});
```
Making the helper return the same object when nothing changed also stops the loop. Still use `untrack`, because the effect is not meant to depend on what it writes.

## NOTES
- To detect it, run the real compiled app in a browser harness (for example Playwright with a fake backend), with each non-default setting turned on, and fail on any `pageerror`. Unit tests of the helper will not catch it.
- To diagnose it, compare how many input events the far end receives with a healthy session. Few moves arriving while clicks are prompt points to a stalled UI main thread, not the network.
