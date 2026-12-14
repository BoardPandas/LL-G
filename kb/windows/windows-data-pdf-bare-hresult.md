---
tech: windows
tags: [windows-data-pdf, winrt, pdf, hresult, error-message, powershell]
severity: medium
---
# Windows.Data.Pdf fails on a bad file with a bare HRESULT and no message

## PROBLEM
`[Windows.Data.Pdf.PdfDocument]::LoadFromFileAsync()` on a file that is not a valid PDF fails with an exception whose message is empty or only `0x80048014`, wrapped in an AggregateException or TargetInvocationException when called through `AsTask`. Logged or shown as-is, the user sees a hex number and no reason.

## WRONG
```powershell
$doc = Wait-Operation ([Windows.Data.Pdf.PdfDocument]::LoadFromFileAsync($file)) ([Windows.Data.Pdf.PdfDocument])
# catch { $_.Exception.Message }  ->  "Exception calling ... : " or "0x80048014"
```

## RIGHT
```powershell
try {
    $doc = Wait-Operation ([Windows.Data.Pdf.PdfDocument]::LoadFromFileAsync($file)) ([Windows.Data.Pdf.PdfDocument])
} catch {
    $cause = $_.Exception
    while ($cause.InnerException) { $cause = $cause.InnerException }
    throw ('The document is not a PDF that Windows can open (error 0x{0:X8}).' -f $cause.HResult)
}
```

## NOTES
Unwrap to the innermost exception before reading `HResult`; the outer wrappers carry their own codes. Check the `%PDF-` header yourself first where you can, so the common case never reaches WinRT.
