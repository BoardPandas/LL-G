---
tech: vitest
tags: [vitest, node-environment, browser-modules, imports, markup, happy-dom]
severity: medium
---
# A pure markup module that imports a browser-only module breaks its Node unit tests

## PROBLEM
A module that only builds HTML strings is tested in Vitest's default Node environment,
with no DOM. Once it imports a sibling that touches `window` or `document` as it loads
(a controller, a sheet or popover helper), every test file that imports the markup module
fails at collection with `ReferenceError: window is not defined`, including tests that
never call the browser code. It shows up as soon as a shared component's markup and its
behaviour are put in one file and a pure page module imports that file for the markup.

## WRONG
```js
// picker.js: markup and controller in one module
import { openSheet } from "./sheet.js"; // reads window at load
export function pickerHtml(opts) { /* returns a string */ }
export function mountPicker(root) { /* uses openSheet */ }

// decks-html.js: pure markup, tested in Node
import { pickerHtml } from "./picker.js"; // drags sheet.js and window in with it
```

## RIGHT
```js
// picker-html.js: markup only, no browser imports
export function pickerHtml(opts) { /* returns a string */ }

// picker.js: the controller imports the markup, never the other way round
import { openSheet } from "./sheet.js";
export { pickerHtml } from "./picker-html.js";
export function mountPicker(root) { /* ... */ }

// decks-html.js imports the markup file
import { pickerHtml } from "./picker-html.js";
```

## NOTES
Don't fix it by switching the markup tests to `happy-dom`. That hides the dependency, and the
pure module stops proving it needs no browser. Keep the dependency one way: controllers import
markup, and markup imports nothing that reads globals at load. Anything that anchors on the
markup (inventories, lint allowlists, searches for a factory call) should point at the markup
file.
