---
tech: browser
tags: [focus, safari, webkit, firefox-mac, popover, toggle, focusin, click]
severity: high
---
# Safari focuses what is around a pressed link, so "close on focus out" plus "toggle on click" reopens the popover

## PROBLEM
Chromium focuses a link or button when it is pressed with a mouse. Safari, and Firefox on a Mac, do not. There the press focuses the nearest focusable thing AROUND the link (a `<main tabindex="-1">`, a drawer, a dialog), and that focus move happens on `mousedown`, before the `click`.

A floating layer (popover, tooltip, small card) commonly has both of these rules:

1. close when focus moves to something that is neither the layer nor its trigger;
2. a click on the trigger toggles the layer.

In Chromium a second press on the trigger focuses the trigger, rule 1 lets it by, and rule 2 closes the layer. In Safari the same press focuses the surrounding container first. Rule 1 closes the layer. Then the click arrives, finds no layer, and rule 2 OPENS it again. The trigger can never close its own layer in Safari.

It is silent. Every test in Chromium passes, real-browser ones included, and happy-dom or jsdom unit tests send a bare `click` with no focus move at all. It was found by reading the code in review, after 191 green Chromium checks.

## WRONG
```js
function onFocusIn(e) {
	if (layer.contains(e.target) || e.target === trigger) return;
	close(); // Safari: fires for <main tabindex="-1"> on mousedown over the trigger
}
function onClick(e) {
	if (!e.target.closest(".trigger")) return;
	if (layer) close();
	else open(); // Safari: the layer was just closed above, so this opens it again
}
```

## RIGHT
Note where a press starts, and do not count a focus move made by a press on the layer's own trigger. The click that follows decides.

```js
let pressOnTrigger = false;

function onPressStart(e) { // capture, on pointerdown and mousedown
	pressOnTrigger = !!layer && trigger.contains(e.target);
}
function onFocusIn(e) {
	if (layer.contains(e.target) || e.target === trigger) return;
	if (pressOnTrigger) return; // the press's own focus move; its click decides
	close();
}
function onClick(e) {
	pressOnTrigger = false; // used up
	// ... toggle as before
}
// Also clear it on pointercancel (a finger that began a scroll never clicks)
// and whenever the layer closes.
```

## NOTES
- `preventDefault()` on the trigger's `mousedown` also stops the focus move, but it stops text selection and drag starts too, and it does nothing for a trigger you do not own.
- The same press-start note fixes a second bug: a press that starts inside the layer and ends outside it (a selection dragged past the edge) sends its `click` to the nearest common ancestor of the two ends, usually `<body>`, which reads as a press outside the layer.
- Chromium cannot show the bug, but it can test the fix. In the page, on the trigger's `mousedown`, call `preventDefault()` and focus the nearest `[tabindex]` ancestor by hand, then let the click through and assert the layer closed.
- In a unit test, dispatch `pointerdown` and `mousedown` on the trigger, call `.focus()` on a `tabindex="-1"` ancestor, then dispatch the `click`.
- Related: [Deferred initial focus can overwrite immediate keyboard navigation](deferred-initial-focus-overwrites-keyboard-navigation.md).
