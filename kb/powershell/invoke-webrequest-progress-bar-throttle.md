---
tech: powershell
tags: [powershell, invoke-webrequest, performance, downloads]
severity: medium
---
# PowerShell 5.1 Invoke-WebRequest crawls on large downloads due to progress-bar rendering

## PROBLEM

`Invoke-WebRequest` in Windows PowerShell 5.1 renders a progress bar by
default, which throttles large file downloads to roughly 15 MB/min --
easily mistaken for a slow network, a throttled server, or a bad connection,
when the actual bottleneck is the progress-bar rendering itself.

## WRONG

```powershell
Invoke-WebRequest -Uri $largeInstallerUrl -OutFile $dest
# A multi-hundred-MB download crawls at ~15 MB/min; blamed on the network or
# the download server.
```

## RIGHT

```powershell
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -Uri $largeInstallerUrl -OutFile $dest
$ProgressPreference = 'Continue'   # restore it if the script needs progress elsewhere
```

## NOTES

The throughput hit is specific to the progress-bar rendering path, not to
`Invoke-WebRequest`'s HTTP handling itself -- `$ProgressPreference =
'SilentlyContinue'` alone restores full-speed transfer with no other change.
