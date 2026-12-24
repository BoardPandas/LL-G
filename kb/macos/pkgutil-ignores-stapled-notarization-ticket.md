---
tech: macos
tags: [notarization, pkgutil, spctl, gatekeeper, stapler, pkg, code-signing, auto-update, verification]
severity: high
---
# pkgutil --check-signature ignores a stapled notarization ticket

## PROBLEM
`pkgutil --check-signature <pkg>` prints `Notarization: trusted by the Apple notary service`
only if it can find the package's ticket, and it never looks at the ticket stapled to the
package itself. It checks this Mac's ticket store
(`/var/db/SystemPolicyConfiguration/Tickets`), then asks Apple online.

Apple's online answer can lag a newly notarized build by minutes. During that time a
correctly signed, notarized and stapled package reads as signed but not notarized. An
updater that requires notarization refuses its own new release, and stapling, which exists
to avoid the online lookup, does not help.

It is easy to misdiagnose, because the same command on the same file passes later. That
pass does not show that Apple caught up: opening the package with the installer also puts
its ticket in the store, so `pkgutil` may be answering from there.

Seen on macOS 27.3: four checks over about two minutes, starting under a minute after the
build was uploaded, all got a "no ticket" reply from Apple. The ticket entered the store
one second after the last check, when the installer opened the package.

## WRONG
```bash
# Right after a release: a good, stapled package is refused.
/usr/sbin/pkgutil --check-signature "$pkg" |
    grep -q 'Notarization: trusted by the Apple notary service' || exit 1
```

## RIGHT
```bash
# Gatekeeper does read the stapled ticket, and registers it in this Mac's ticket store.
# Its verdict is not used here; run it under a time limit in unattended code.
/usr/sbin/spctl --assess --type install "$pkg" || true

# pkgutil still makes the decision, and now finds the ticket locally.
/usr/sbin/pkgutil --check-signature "$pkg" |
    grep -q 'Notarization: trusted by the Apple notary service' || exit 1
```

## NOTES
- Tested by hand with a ticket that was not in the store: `spctl` took 0.35 s, the ticket
  was then in the store, and `pkgutil` passed without asking Apple.
- Keep `pkgutil` (or another check of the signing team) as the decision. `spctl` accepting
  a package says nothing about whose Developer ID signed it.
- Keep a retry as a backup, and do not count "not notarized" as a permanent failure: it can
  clear by itself. Short rechecks alone were not enough (1 min 45 s was too short).
- To see which source answered, read the `syspolicyd` messages in `log show` around the check.
- Set `LC_ALL=C` when parsing `pkgutil` output; the report is localized prose.
- Related: [stapler's own ticket lookup can fail after notarization is Accepted](stapler-cloudkit-lookup-drops-after-accepted.md).
