---
tech: windows
tags: [windows-data-pdf, dpi, scaling, render, print, winrt]
severity: high
---
# Windows.Data.Pdf page renders are scaled by the display DPI

## PROBLEM
`PdfPage.RenderToStreamAsync` with `PdfPageRenderOptions.DestinationWidth/Height` does not produce the pixel size you ask for. The output is multiplied by the process's display scale: at 125% a page asked for at 300 dpi comes out at 375 dpi, and the bitmap is 25% larger than expected. Nothing fails. Prints come out right only on 100% displays, and memory use climbs on high-DPI ones.

## WRONG
```powershell
$opts = New-Object Windows.Data.Pdf.PdfPageRenderOptions
$opts.DestinationWidth  = [uint32]($page.Size.Width  / 96 * 300)
$opts.DestinationHeight = [uint32]($page.Size.Height / 96 * 300)
# On a 125% display the bitmap is 1.25x this size.
```

## RIGHT
```powershell
# Probe once: ask for 200x200 and measure what comes back.
$probe = New-Object Windows.Data.Pdf.PdfPageRenderOptions
$probe.DestinationWidth = 200; $probe.DestinationHeight = 200
# ... render page 0 to a stream, load as System.Drawing.Bitmap ...
$renderScale = $bitmap.Width / 200.0          # 1.25 on a 125% display

$dpi = 300 / $renderScale
$opts.DestinationWidth  = [uint32]($page.Size.Width  / 96 * $dpi)
$opts.DestinationHeight = [uint32]($page.Size.Height / 96 * $dpi)
```

## NOTES
Measured on Windows 11 at 125% scaling: renderScale = 1.25, and Letter pages came out at the intended 2550x3300 once divided out. A DPI-awareness manifest on the host process is the other fix, but powershell.exe's manifest cannot be changed, so probing is the reliable route from a script.
