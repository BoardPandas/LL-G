---
tech: macos
tags: [tcc, accessibility, permissions, system-settings, axisprocesstrusted, cgeventpost, deep-link]
severity: high
---
# macOS 27.3 moved the Accessibility grant and stopped prompting for it

## PROBLEM

From macOS 27.3 the grant behind `AXIsProcessTrusted` and `CGEventPost`
(`kTCCServiceAccessibility`) is no longer on the Accessibility page of Privacy &
Security. It is on **System & App Protection Override**. A page called
Accessibility still exists, but only for apps with Apple's
assistive-technology entitlement: it is empty on most Macs and has no + button,
so instructions naming it are a dead end.

`AXIsProcessTrustedWithOptions` with the prompt option also shows nothing to a
program without that entitlement. It returns the same `false` as when a prompt
appeared, so a "Grant" button looks broken and nothing is logged by the app.
The unified log has the truth, from `universalAccessAuthWarn`:

```
event=intake ... svc=accessibility display=forceShow ... result=accepted
event=shipping ... phase=notEntitled svc=accessibility
event=shipping ... phase=recentlyDenied via=path svc=accessibility
```

`recentlyDenied` does not mean somebody refused. It means macOS filed the
program under Recently Requested in the new page's + menu.

## WRONG

```go
// Assumes a prompt appeared, and names a page that cannot grant this on 27.3.
requestAccessibility() // AXIsProcessTrustedWithOptions, prompt = true
show("Open Privacy & Security > Accessibility and switch the app on")
```

## RIGHT

```go
// Asking files the program under Recently Requested. Then open the page
// yourself: the old anchor still reaches the right one on 27.3.
if !requestAccessibility() {
    open("x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility")
}

// v is sysctl kern.osproductversion
switch {
case v.Major < 27:
    show("Accessibility: turn on the switch next to the app")
case v.Major == 27 && v.Minor < 3:
    show("Device Control and Data Access: turn on the switch next to the app")
default:
    show("System & App Protection Override: click +, choose the app under " +
        "Recently Requested, then Override System Protections")
}
```

## NOTES

- Observed on 27.3.1 (26C91): the anchor, the log lines, and a grant made by
  those steps to a bare Mach-O started by launchd, with no bundle identifier.
  The page name for 27.0 to 27.2 comes from published reports, not a test.
- "Choose Apps" on the same sheet grants control of selected apps only. What
  `AXIsProcessTrusted` returns for that was not tested.
- `Privacy_AccessibilityApps` opens the entitled-apps page.
- `Privacy_AllFiles` stops at the Privacy & Security list on 27.3.1 instead of
  opening Full Disk Access, so name that page in the instructions too.
- Pending requests are in `defaults read com.apple.universalaccess
  axAuthWarnRecentlyDeniedApplications`.
- Apple: <https://support.apple.com/en-us/149699> and
  <https://developer.apple.com/news/?id=oqng0zjk>.
- Related: [Permission readiness can skip a required restart](permission-readiness-skips-required-restart.md).
