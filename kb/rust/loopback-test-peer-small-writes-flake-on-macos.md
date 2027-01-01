---
tech: rust
tags: [tokio, websocket, tungstenite, tcp, nagle, delayed-ack, macos, loopback, flaky-test]
severity: high
---
# A loopback test server that sends many small frames one by one fails at random on macOS

## PROBLEM
A test starts a fake server on `127.0.0.1`, sends a burst of small WebSocket frames, sleeps a fixed 50 ms, then asserts on what a non-blocking read sees. It passes on Linux and Windows and fails at random on macOS.

"Loopback is instant" is false here. `socket.send(frame)` flushes, so each frame is its own small write. Nagle's algorithm holds later small writes until the client acknowledges the earlier ones, and macOS can delay that acknowledgement by about 100 ms. `send` has already returned `Ok` for every frame, so "the server sent everything" does not mean "the client has received it".

It is hard to diagnose because:
- It looks like a real bug in the code under test: a missed readiness event, or a drain that stops early.
- It surfaces on unrelated pull requests, such as dependency bumps, and a re-run often passes.
- Most runs with missing bytes still pass, because the tail often arrives while the client is sending.

Measured on Apple silicon, macOS 27.3, with 66 and 130 frames per session:

| Variant | Failures |
|---|---|
| One `send` per frame, 50 ms sleep | 7/700 alone, 5/180 in the full test binary |
| `feed` all, one `flush` | 0/1000 alone, 0/100 in the full test binary |
| `set_nodelay(true)` on the server | 0/1000 |

All 45 failures logged with byte counts had bytes missing from the client's receive buffer. Over 1000 sessions the tail was either there within 1 ms (395) or arrived at 99 to 104 ms (605), never in between. The CI Mac failed far more often: 7 of 12 runs.

## WRONG
```rust
// Each send() flushes: 66 tiny writes, and Nagle may hold the last ones.
for frame in frames {
    socket.send(frame).await.unwrap();
}
sent.send(()).unwrap();

// Client thread: shorter than the delayed ACK, so the tail may be missing.
std::thread::sleep(Duration::from_millis(50));
```

## RIGHT
```rust
use futures_util::SinkExt;

// Queue every frame, then flush once: one write, nothing left for Nagle to hold.
for frame in frames {
    socket.feed(frame).await.unwrap();
}
socket.flush().await.unwrap();
sent.send(()).unwrap();
```

## NOTES
- `stream.set_nodelay(true)` on the server side also fixed it. Use it when the test needs the frames written separately.
- The strictest option is to wait until the expected byte count is in the client's receive buffer (`peek` or `FIONREAD`) instead of sleeping. That had 0 failures in 1500 runs.
- A longer sleep (300 ms) also passed, 0/450, but slows every test and still relies on a timer.
- To tell this from a real bug, log the bytes in the client's receive buffer when the sleep ends. Bytes missing on failures means the harness; all bytes present means the code under test.
- After the fix, disable the production check the test covers and confirm the test still fails.
- One flush is one write only while the burst fits the WebSocket write buffer (128 KiB by default in tungstenite 0.30).
- The delayed-ACK explanation is inferred from the timing and from `set_nodelay` fixing it; no packets were captured.
- Related: [accepted sockets inherit non-blocking mode on Windows](accepted-socket-inherits-nonblocking-on-windows.md), another loopback test failure limited to one platform.
