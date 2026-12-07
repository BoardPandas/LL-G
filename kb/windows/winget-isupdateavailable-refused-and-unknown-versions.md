---
tech: windows
tags: [winget, powershell, microsoft-winget-client, software-patching, update-all, isupdateavailable, 0x8a150114]
severity: high
---
# WinGet IsUpdateAvailable is true for upgrades it refuses and for unknown versions

## PROBLEM
`Get-WinGetPackage` (Microsoft.WinGet.Client, COM `CatalogPackage.IsUpdateAvailable`) reports
an update for two kinds of package that an "update everything" loop must not touch:

1. **Packages whose manifest sets `UpgradeBehavior: deny`** (Chocolatey.Chocolatey is one).
   WinGet checks that setting only at install time (`InstallFlow.cpp`,
   `EnsureSupportForInstall`). `Update-WinGetPackage` then refuses before downloading anything
   with HRESULT `0x8A150114` (`APPINSTALLER_CLI_ERROR_INSTALL_UPGRADE_NOT_SUPPORTED`). The
   module reports the result's `Status` as **`CatalogError`**, which reads as a broken source.
   Neither `UpgradeBehavior` nor `RequireExplicitUpgrade` is exposed by the COM API or the
   module, so a scan cannot tell in advance. (winget-cli PR #4300, which would have listed
   these separately, was closed unmerged.)
2. **Packages whose installed version is `Unknown`**, i.e. no ARP `DisplayVersion` (Google
   Cloud SDK is one). An unknown version compares lower than every available one, so it is
   always "upgradable". The WinGet CLI hides these unless you pass `--include-unknown`; the
   module flag does not.

The result: the same package is reinstalled, or the same refusal recorded as a failure, on
every run, and a dashboard shows an update that never applies.

## WRONG
```powershell
$result = Update-WinGetPackage -Id $id -Mode Silent -Scope System
if ($result.Status -ne 'Ok') { "failed: $($result.Status)" }   # 'CatalogError' for a deny refusal

Get-WinGetPackage | Where-Object IsUpdateAvailable | ForEach-Object {
    Update-WinGetPackage -Id $_.Id      # includes Unknown-version and deny packages every run
}
```

## RIGHT
```powershell
$result = Update-WinGetPackage -Id $id -Mode Silent -Scope System
$hresult = [int]$result.ExtendedErrorCode.HResult       # 0 when there is no error
if ([uint32]$hresult -eq 0x8A150114) {
    # Not a failure: WinGet cannot upgrade this package. Remember (id, installed, available)
    # and skip it until either version changes; tell the user to use the publisher's updater.
}

Get-WinGetPackage | Where-Object {
    $unknown = [string]::IsNullOrWhiteSpace($_.InstalledVersion) -or $_.InstalledVersion -eq 'Unknown'
    if ($unknown) { $includeUnknown } else { $_.IsUpdateAvailable }
}
```

## NOTES
- Match on the HRESULT number, not the `Status` text or the exception string.
- Key a remembered refusal to both the installed and the available version: the deny lives
  in each version's manifest, so a new available version (or an upgrade done outside WinGet)
  deserves one more try.
- Related: [WinGet CLI is unsupported under LocalSystem](winget-system-powershell-module.md).
