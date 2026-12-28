---
tech: rust
tags: [leptos, reactive-graph, wasm, rwlock, memo, deadlock, panic-abort]
severity: high
---
# Leptos: reading a dependent Memo inside RwSignal::update deadlocks RwLock and poisons WASM forever

## PROBLEM

In Leptos 0.8 (`reactive_graph`), `RwSignal::update(|val| ...)` holds an exclusive `std::sync::RwLock` write guard on the signal for the duration of the closure. If the closure calls `.get_untracked()` (or `.get()` / `.read_untracked()`) on a `Memo` that depends on that same signal, and the `Memo` is dirty (for example, because another upstream signal just changed in the same `Effect` or on first evaluation), the `Memo` synchronously recomputes and calls `.get()` on the signal, attempting to acquire a read lock on the same `RwLock` already write-locked on the current thread.

On single-threaded `wasm32-unknown-unknown` builds with `panic = "abort"` (common for size-optimized web bundles), `RwLock::read()` immediately traps with `RuntimeError: unreachable` without unwinding or running `RwLockWriteGuard::drop`. The signal's `RwLock` stays permanently locked for the lifetime of the page: every subsequent reactive read of the signal or any downstream `Memo` traps with `RuntimeError: unreachable`, silently freezing layout, DOM style bindings, and event handlers while unrelated async tasks (such as WebRTC or timers) keep running and reporting healthy state.

Because `.get_untracked()` reads like a harmless non-subscribing lookup, this passes code review and SSR tests (where `Effect`s do not run), and only blows up in a browser when the branch containing the `Memo` read is taken.

## WRONG

```rust
let room = RwSignal::new(Size::default());
let pan = RwSignal::new(Pan::NONE);
let viewport = Memo::new(move |_| compute_viewport(room.get(), pan.get()));

Effect::new(move |_| {
    let room = room.get();
    // Holds a write lock on `pan`. When `keeps_place` is true, `viewport` is
    // dirty because `room` just changed, so `viewport.get_untracked()` runs
    // `compute_viewport` -> `pan.get()` -> re-entrant RwLock read -> WASM abort.
    pan.update(|pan| {
        *pan = if keeps_place.get() {
            pan.clamped(room, viewport.get_untracked().drawn)
        } else {
            Pan::NONE
        };
    });
});
```

## RIGHT

Read any dependent `Memo` and the current signal value before mutating the signal so no write lock is held while the `Memo` recomputes:

```rust
fn reconcile_pan(room: Size, keeps_place: bool, viewport: Memo<Viewport>, pan: RwSignal<Pan>) {
    let next = if keeps_place {
        let drawn = viewport.get_untracked().drawn;
        pan.get_untracked().clamped(room, drawn)
    } else {
        Pan::NONE
    };
    if pan.get_untracked() != next {
        pan.set(next);
    }
}

Effect::new(move |_| {
    reconcile_pan(room.get(), keeps_place.get(), viewport, pan);
});
```

## NOTES

- `Memo::get_untracked()` skips subscriber registration, **not** dirty recomputation. If any source of the `Memo` changed (or the `Memo` has not evaluated yet), `.get_untracked()` executes the `Memo` closure inline on the calling thread.
- Native unit tests can catch this reliably even without a browser: put the reconciliation logic in a plain helper function, dirty an upstream signal inside `Owner::new().with(...)`, and call the helper while `keeps_place` is `true` so the `Memo` must recompute.
- Avoid reading *any* `Memo` or derived signal inside `RwSignal::update` / `RwSignal::write`; compute the next value first, then write with `.set(...)` or `.update(...)` on plain data.
