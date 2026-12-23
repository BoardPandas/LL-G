---
tech: browser
tags: [scroll, events, popover, focus, timing, close-on-scroll]
severity: high
---
# A scroll listener added on open hears the scroll that happened before the press

## PROBLEM
A scroll event is not sent when the scroll happens. The browser queues it and delivers it at the next frame. So a floating layer (a popover, a tooltip, a small card) that starts listening for `scroll` as it opens, in order to close itself when the page moves, can receive the event of a scroll that finished BEFORE it opened.

The usual trigger: the user presses a link or button that is partly out of view inside a scrolling panel. The press focuses it, the browser scrolls it into view, the click handler runs and opens the layer, and one frame later the queued scroll event arrives. A "close on any scroll" listener then closes the layer about a millisecond after it opened. To the user the press did nothing.

It is silent. Unit tests in happy-dom or jsdom pass, because they have no layout and deliver no late events. It happens only in a real browser, only where the trigger sits inside a scroller, and only when the trigger was not already fully in view. Measured in a drawer: layer added at 3516 ms, `scroll` on the drawer body at 3517 ms, layer removed.

## WRONG
```js
function open(anchor) {
	el = build(anchor);
	document.body.append(el);
	place(el, anchor);
	// Hears the scroll that brought `anchor` into view before the click.
	window.addEventListener("scroll", close, true);
}
```

## RIGHT
Judge by what the scroll did, not by the event. Record where the trigger is when the layer is placed, and close only if it has moved since.

```js
function open(anchor) {
	el = build(anchor);
	document.body.append(el);
	place(el, anchor);
	at = anchor.getBoundingClientRect(); // read after any scroll the press caused
	window.addEventListener("scroll", onScroll, true);
}

function onScroll(e) {
	// A scroll inside the layer, or in a scroller the trigger is not in.
	if (el.contains(e.target) || !e.target.contains(anchor)) return;
	const now = anchor.getBoundingClientRect();
	// The trigger has not moved since the layer was placed: a stale event.
	if (Math.abs(now.top - at.top) < 1 && Math.abs(now.left - at.left) < 1) return;
	close();
}
```

## NOTES
- Both rects are `getBoundingClientRect` readings compared with each other, so a page `zoom` needs no correction.
- Skipping "the first scroll event", or waiting one frame before listening, is not a fix: none, one or several stale events can be queued, and a real scroll in that frame would be missed.
- The same reasoning holds for `resize` and for any event the browser delivers once per frame.
- Test it in a real browser with the trigger inside a scroller and partly out of view. Playwright's `click()` scrolls its target into view first, which reproduces it. Then assert the layer is still open a second or two later, not only that it opened.
- Related: [Deferred initial focus can overwrite immediate keyboard navigation](deferred-initial-focus-overwrites-keyboard-navigation.md), another frame-late callback acting on a state that has moved on.
