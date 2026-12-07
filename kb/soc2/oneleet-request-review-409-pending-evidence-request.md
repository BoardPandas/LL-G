---
tech: soc2
tags: [oneleet, request-review, evidence-request, 409, policies, crlf]
severity: medium
---
# Oneleet request-review returns 409 while a reviewer evidence request is Pending; attach evidence to the request first

## PROBLEM
After Oneleet's reviewer returns a control with an evidence request (for example "upload the
revised policy"), `POST /api/v1/controls/{id}/request-review` answers
`409 This control isn't ready to submit yet`, even when every check on the control passes and
new evidence is already linked to the control. The block is the evidence request itself: it
stays Pending until evidence is attached to that request, and linking evidence to the control
alone does not close it.

## WRONG
```text
EvidenceCreateFromUpload { controlId: "<control-id>", file: revised-policy.pdf }
POST /api/v1/controls/<control-id>/request-review   -> 409 "This control isn't ready to submit yet"
```

## RIGHT
```text
# read the control's open evidence requests (portal: control review panel on the right side)
EvidenceCreateFromUpload { controlId: "<control-id>", evidenceRequestId: "<request-id>", file: revised-policy.pdf }
POST /api/v1/controls/<control-id>/request-review   -> 204
```

## NOTES
- A policy with an assigned reviewer has no "Publish version" button. The flow is
  "Submit for review", then "Review version", then "Approve and require new signatures",
  then "Complete review".
- `PolicyGet` markdown can contain CRLF. Writing it in Python text mode on Windows produces
  `\r\r\n`, which reads back as doubled blank lines and breaks markdown tables. Normalize
  `\r\n` to `\n` and write with `newline='\n'`.
- Related: [Oneleet has no bulk "Submit for review"](oneleet-no-bulk-submit-for-review-use-request-review-endpoint.md).
