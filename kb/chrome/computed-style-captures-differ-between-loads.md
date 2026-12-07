---
tech: chrome
tags: [getcomputedstyle, custom-properties, visual-diff, dom-snapshot, playwright, flaky-comparisons]
severity: medium
---
# Element-by-element style captures differ between two loads of the same page: hash properties order-independently, and re-run auto-margin differences

## PROBLEM
A probe that captures `getComputedStyle` for every element on two builds of a page and diffs them reports differences that are not there:

- **Custom-property order is not stable.** Chromium enumerates custom properties (`--*`) in an order that depends on the stylesheets it parsed, so a hash that walks the declaration in order and chains values differed on 37,646 of 39,925 elements with every value equal.
- **`margin: auto` reads back inconsistently.** The same element reported `0px` in one load and its used pixel value in another, with its box in the same place. It flipped between runs of the same build.

## WRONG
```js
const cs = getComputedStyle(el);
let h = 0;
for (let i = 0; i < cs.length; i++) h = chain(h, cs[i] + ":" + cs.getPropertyValue(cs[i]));   // order-dependent
```

## RIGHT
```js
const cs = getComputedStyle(el);
let h = 0;
for (let i = 0; i < cs.length; i++) {
  const p = cs[i];
  h = (h + hash32(p + ":" + cs.getPropertyValue(p))) >>> 0;   // a sum: property order no longer matters
}
// Before reporting a margin-only difference, re-run that element; if it flips, it is readback noise.
```

## NOTES
- When a custom property's formula gains a term that evaluates to `0px`, every inheriting element shows a text difference with no box moved. Name the property (dump the full style of one element) instead of writing it off as noise.
- Related: [Mobile audit evidence must wait for loaded content](../browser/browser-audit-loaded-content.md).
