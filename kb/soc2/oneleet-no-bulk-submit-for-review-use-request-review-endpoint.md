---
tech: soc2
tags: [oneleet, controls, submit-for-review, bulk, browser, api]
severity: medium
---
# Oneleet has no bulk "Submit for review"; replay the request-review call from the logged-in portal

## PROBLEM
Oneleet controls must each be submitted for review before Oneleet's team can approve them. The
portal's Controls list bulk bar only offers Assign owner, Unassign owner and Unlink evidence, and
the MCP/Hub Oneleet toolkit has no submit or review-status write. Submitting dozens of ready
controls by hand takes 1 to 2 minutes each. On a control page the "Submit for review" button sits
in a scrolled right-hand panel, so a scripted click on it often lands nowhere until that panel is
scrolled to the top.

## WRONG
```js
// Clicking through each control page: ~4 tool calls per control, and the button is
// often off-screen inside a scrolled container, so clicks miss.
document.querySelector('button:contains("Submit for review")').click(); // not valid, not visible
```

## RIGHT
```js
// In a logged-in app.oneleet.com tab. Submit only controls the Controls list labels
// "Ready to submit" (isReadyForReview true), and only with the owner's explicit go-ahead.
const ids = ['<control-id-1>', '<control-id-2>'];
window.__results = [];
for (const id of ids) {
  const r = await fetch(`https://api.oneleet.com/api/v1/controls/${id}/request-review`,
    { method: 'POST', credentials: 'include' });   // no body; expect 204
  window.__results.push({ id, status: r.status });
}
```

## NOTES
- The button itself sends exactly this request (no body, HTTP 204, cookie session auth), so
  replaying it is equivalent to clicking.
- A browser-automation `evaluate` call may time out (for example at 15 s) while the loop keeps
  running in the page. Store results on `window` and poll; do not navigate away mid-loop.
- Afterwards the Controls page groups the controls under "In review". Oneleet approval is not
  auditor approval.
- Exclude controls that are ready but failing a monitor (for example policy signing).
