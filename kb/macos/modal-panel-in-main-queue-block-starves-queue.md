---
tech: macos
tags: [appkit, gcd, main-queue, modal, nsprintoperation, wails, cgo]
severity: high
---
# An app-modal panel run from a main-queue block starves the main dispatch queue

## PROBLEM
`dispatch_async(dispatch_get_main_queue(), ^{ [op runOperation]; })` runs the print panel app-modally inside that block. The run loop keeps turning, so the UI looks alive, but the main dispatch queue is serial and stays occupied until the block returns. Every other block queued to the main queue waits until the panel closes: the framework's own work (Wails' UI calls, for example) and your own cancel block that is meant to close the panel. So the cancel deadlocks against the panel it is trying to close.

## WRONG
```objc
dispatch_async(dispatch_get_main_queue(), ^{
  [operation runOperation];                       // modal loop holds the main queue
});
// later, from another thread:
dispatch_async(dispatch_get_main_queue(), ^{ [NSApp abortModal]; });  // never runs
```

## RIGHT
```objc
// Run-loop sources are serviced inside the modal loop; main-queue blocks are not.
[job performSelectorOnMainThread:@selector(begin) withObject:nil
                   waitUntilDone:NO modes:@[ NSRunLoopCommonModes ]];
[job performSelectorOnMainThread:@selector(cancel) withObject:nil
                   waitUntilDone:NO modes:@[ NSRunLoopCommonModes ]];
```

## NOTES
Better still, show the panel as a sheet (`runOperationModalForWindow:delegate:didRunSelector:contextInfo:`): it returns at once and blocks nothing. Keep the performSelector route for the app-modal fallback used when there is no visible window. Applies to any `runModal`-style call: NSAlert, NSSavePanel's runModal, and so on.
