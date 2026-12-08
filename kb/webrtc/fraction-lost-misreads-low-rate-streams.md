---
tech: webrtc
tags: [rtcp, receiver-report, fraction-lost, congestion, low-bitrate, pion, frame-pacing]
severity: high
---
# RTCP fractionLost on a low-rate stream reads one lost packet as 25-50% loss

## PROBLEM
`fractionLost` in an RTCP receiver report is lost/expected over the packets since the previous
report, scaled to 0-255. A remote-desktop stream on a low bitrate cap, a software encoder or a
still screen may send only three packets per report interval, so one dropped packet reads as
85/256. Code that reacts to any single report above a threshold (13/256 to cut frame rate,
5/256 to call the receiver unhealthy) fires on a link losing almost nothing. Observed: RTT
21-30 ms, overall loss near zero, yet capture cadence stepped 30 -> 15 -> 10 -> 6 fps and the
frame pacer let a frame wait 2 s instead of 250 ms behind the user's mouse. The user reports
"laggy mouse, choppy picture, updating in bursts"; the network looks clean in every metric.

## WRONG
```go
if report.FractionLost >= highLoss { // one report, any packet count
    cadence.downshift("packet loss")
}
healthy := latest.FractionLost < lowLoss
```

## RIGHT
```go
// Per SSRC: count real packets from the cumulative TotalLost, across a streak.
delta := max(0, report.TotalLost - src.totalLost) // falling count (duplicates) is not negative loss
if staleAfter > 0 && report.ReceivedAt.Sub(src.countedAt) > staleAfter {
    src.streakReports, src.streakLost = 0, 0 // losses either side of a quiet gap are not one run
}
src.totalLost, src.countedAt = report.TotalLost, report.ReceivedAt
if report.FractionLost < threshold {
    src.streakReports, src.streakLost = 0, 0
} else {
    src.streakReports++
    src.streakLost += delta
}
qualifies := src.streakReports >= minReports && src.streakLost >= minPackets // e.g. 2 reports, 3 packets
```

## NOTES
- A stream's first report only sets the baseline: there is no interval to count yet.
- Skip duplicate or reordered reports (extended highest sequence not above the last one) without
  advancing or resetting the streak; see `rtcp-receiver-restart-freezes-sequence-check.md` for the
  restart case that check must also handle.
- Keep each SSRC separate (RTX reports must not break the video streak) and let a verdict lapse
  once its source stops sending new reports: libwebrtc repeats an RTX block unchanged for seconds.
- Busier streams still react on one report: three lost packets in one interval is real loss.
- Related: `pli-without-loss.md` -- a PLI alone is not loss either.
