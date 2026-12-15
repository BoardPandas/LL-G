---
tech: macos
tags: [appkit, nspanel, overlay, hidesondeactivate, window, background-app]
severity: high
---
# NSPanel hides on deactivate by default, so an overlay from a background app is never seen

## PROBLEM
`NSPanel.hidesOnDeactivate` defaults to `YES` (unlike `NSWindow`, where it defaults to `NO`). A panel used as an always-on-top overlay -- a click-through pointer marker, a status badge, a non-activating HUD -- is usually owned by an app the person never brings to the front. Whenever that app is not active, AppKit orders the panel out, so the overlay is hidden essentially all the time.

Nothing reports it: `orderFrontRegardless` succeeds, the frame and level are right, and the overlay may even show briefly while the app happens to be active (for example, right after launching it from a terminal or IDE). It reads as a level, Space or collection-behavior bug and sends you tuning those instead. A non-activating style mask (`NSWindowStyleMaskNonactivatingPanel`) does not change this default.

## WRONG
```objc
NSPanel *panel = [[NSPanel alloc] initWithContentRect:frame
    styleMask:NSWindowStyleMaskBorderless | NSWindowStyleMaskNonactivatingPanel
    backing:NSBackingStoreBuffered defer:NO];
panel.ignoresMouseEvents = YES;
panel.level = CGWindowLevelForKey(kCGAssistiveTechHighWindowLevelKey);
panel.collectionBehavior = NSWindowCollectionBehaviorCanJoinAllSpaces
    | NSWindowCollectionBehaviorStationary
    | NSWindowCollectionBehaviorFullScreenAuxiliary;
[panel orderFrontRegardless];  // hidden again as soon as the app is not active
```

## RIGHT
```objc
NSPanel *panel = [[NSPanel alloc] initWithContentRect:frame
    styleMask:NSWindowStyleMaskBorderless | NSWindowStyleMaskNonactivatingPanel
    backing:NSBackingStoreBuffered defer:NO];
// NSPanel defaults to YES; an overlay app is almost never the active app.
panel.hidesOnDeactivate = NO;
panel.ignoresMouseEvents = YES;
panel.level = CGWindowLevelForKey(kCGAssistiveTechHighWindowLevelKey);
panel.collectionBehavior = NSWindowCollectionBehaviorCanJoinAllSpaces
    | NSWindowCollectionBehaviorStationary
    | NSWindowCollectionBehaviorFullScreenAuxiliary;
[panel orderFrontRegardless];
```

## NOTES
- Verified on macOS 27.3: with `hidesOnDeactivate = NO`, overlay panels stayed on screen (`kCGWindowIsOnscreen` true) while the owning app reported `NSApp.isActive == NO`.
- Test the overlay with its app inactive. Launching it from a shell or debugger can leave it active, which hides the bug.
- Related: [CGImageForProposedRect with a nil context picks the main screen's scale](cgimage-proposed-rect-main-screen-scale.md), another AppKit default that is wrong for non-main-window drawing.
