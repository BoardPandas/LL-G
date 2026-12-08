---
tech: webrtc
tags: [rtcp, receiver-report, sequence-number, ssrc, reorder, duplicate]
severity: high
---
# A "sequence not greater than last" check freezes forever when a receiver restarts its RTCP statistics

## PROBLEM
Receiver-report handling commonly drops a report whose extended highest sequence number is not
above the last accepted one, to ignore duplicates and reordering. When a receiver restarts its
statistics under the same SSRC (renegotiation, a restarted receiver), its extended sequence
number and cumulative loss start again from small values. Every later report is then "older"
than the stored high-water mark and is ignored, for up to 65,536 packets per lost cycle: tens of
minutes to hours on a low-rate stream. Loss-driven logic silently stops reacting. Nothing errors.

## WRONG
```go
if report.LastSequenceNumber <= src.highestSequence {
    return // duplicate or reordered -- also swallows every report after a restart
}
```

## RIGHT
```go
const restartGap = 1 << 15 // half the 16-bit sequence space

switch {
case report.LastSequenceNumber <= src.highestSequence &&
    src.highestSequence-report.LastSequenceNumber <= restartGap:
    return // a real duplicate or reordered report
case report.LastSequenceNumber < src.highestSequence:
    *src = lossSource{} // the receiver restarted: take this report as a new baseline
default:
    // normal in-order report: count the delta
}
src.highestSequence, src.totalLost = report.LastSequenceNumber, report.TotalLost
```

## NOTES
- Test it with a report at 70000 followed by one at 100 and then real loss, and mutation-test the
  restart case: remove it and the test must fail.
- A new SSRC is not this case; it gets a fresh source anyway.
- Companion entry: `fraction-lost-misreads-low-rate-streams.md`.
