---
tech: accessibility
tags: [touch-targets, audit, segmented-control, radio, label, playwright]
severity: medium
---
# A touch-target audit must measure a segmented control's label, not its hidden radio

## PROBLEM
A segmented control built from radios hides each `<input type="radio">` (often 1x1px, clipped)
inside a `<label>` that is the real tap target. An audit that collects `button, input, select`
and filters out zero-size boxes still finds those radios at 1x1 and reports a short target. It
fails a correct control, and a quick fix (excluding every `input`) also drops real text fields
from the audit. The opposite mistake is worse: the label never gets measured, so a seg whose
labels really are too small passes.

## WRONG
```js
const targets = [...document.querySelectorAll(".page button, .page input, .page select")]
  .map((n) => n.getBoundingClientRect())
  .filter((b) => b.width > 0 && b.height > 0); // the 1x1 radio survives this filter
```

## RIGHT
```js
const targets = [
  ...document.querySelectorAll(".page button, .page input, .page select, .page .seg label"),
]
  .filter((n) => !n.matches(".seg input")) // the label is the target, not the hidden radio
  .map((n) => n.getBoundingClientRect())
  .filter((b) => b.width > 0 && b.height > 0);
```

## NOTES
The same applies to visually hidden checkboxes in custom toggles and chips. Measure the element
the pointer actually hits. Also check a hidden explanation's text with `textContent`, not
`innerText`: `innerText` leaves out text in a closed `[hidden]` tip. Related:
[Touch-target audits must measure both dimensions](touch-target-audits-must-measure-both-dimensions.md).
