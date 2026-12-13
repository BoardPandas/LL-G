---
tech: browser
tags: [playwright, clock, fake-timers, focus, keyboard, sheet, popover]
severity: high
---
# With Playwright's page clock installed, a close's focus return waits for runFor

## PROBLEM
`page.clock.install()` holds every page timer until the test advances the clock. A menu or
bottom sheet that closes on a click usually finishes on a timer (an animation end fallback, a
deferred `focus()` back to its trigger, removal after a transition). With the clock held, the
close is still pending when the test moves on. The test focuses the next field and types,
then the next `runFor` (or a poll it triggers) fires the queued focus return. The rest of the
keystrokes land on the trigger, or the field's value is wrong, and the failure points at the
field, not the picker.

## WRONG
```js
await page.locator('[data-opt="deck-a"]').click();   // sheet starts closing on a timer
await page.locator('[name="attempts"]').focus();
await page.keyboard.type("3");                         // focus is pulled back mid-typing
await page.clock.runFor(5000);                         // queued focus return fires here
expect(await page.locator('[name="attempts"]').inputValue()).toBe("3"); // fails: "2"
```

## RIGHT
```js
await page.locator('[data-opt="deck-a"]').click();
await page.clock.runFor(500);                          // let the close and focus return run
await page.locator('.picker-list').waitFor({ state: "detached" });
await page.locator('[name="attempts"]').focus();
await page.keyboard.type("3");
```

## NOTES
Put the advance-and-wait inside the helper that makes the choice, so every caller gets it.
The same goes for anything a click schedules: debounced searches, toasts, delayed removal.
Advance the clock past the delay, then wait for a DOM signal that the work finished. Related:
[Deferred initial focus can overwrite immediate keyboard navigation](deferred-initial-focus-overwrites-keyboard-navigation.md).
