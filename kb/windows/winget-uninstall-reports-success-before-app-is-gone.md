---
tech: windows
tags: [winget, microsoft-winget-client, uninstall, nsis, detection, powershell, testing]
severity: high
---
# Uninstall-WinGetPackage can report success before the app is gone

## PROBLEM
Some uninstallers (NSIS-style ones, such as the electron-builder uninstaller of a per-user
Electron app) copy themselves to TEMP, relaunch that copy and return at once. WinGet waits only
for the first process, so `Uninstall-WinGetPackage` from Microsoft.WinGet.Client returns
`Status Ok` with `UninstallerErrorCode 0` while the app's folder and its HKCU uninstall key
still exist for a few more seconds.

A `Get-WinGetPackage` re-check run straight after the uninstall still finds the package. Code
that verifies an uninstall that way records a working uninstall as failed ("reported success
but the package is still detected"). Nothing errors, so the wrong outcome is silent.

## WRONG
```powershell
$result = @(Uninstall-WinGetPackage -Id $id -Source winget -MatchOption Equals -Mode Silent) | Select-Object -Last 1
$after = Get-Detection $id   # runs while the relaunched uninstaller is still working
```

## RIGHT
```powershell
$result = @(Uninstall-WinGetPackage -Id $id -Source winget -MatchOption Equals -Mode Silent) | Select-Object -Last 1
$after = Get-Detection $id
# A successful uninstall that needs no restart gets up to a minute to finish.
if ([string]$result.Status -ceq 'Ok' -and -not [bool]$result.RebootRequired) {
    for ($wait = 0; $wait -lt 20 -and $after.installed; $wait++) {
        Start-Sleep -Seconds 3
        $after = Get-Detection $id
    }
}
```

## NOTES
- Wait only after an uninstall that succeeded and needs no reboot. Never wait after a failed
  uninstall, a reboot-required one, or any install, or every success there costs a minute.
- Keep the loop bounded and judge on the last fresh detection when it ends.
- To test it without real sleeps, define `Start-Sleep` as a function in a stub module.
  Functions outrank cmdlets in PowerShell command resolution, so the stub can log the
  requested seconds. Pair it with a stateful `Get-WinGetPackage` stub that reports the package
  for its first N calls, then assert on both the outcome and the total wait.
- Related: [WinGet CLI is unsupported under LocalSystem](winget-system-powershell-module.md).
