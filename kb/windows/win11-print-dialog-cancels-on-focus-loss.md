---
tech: windows
tags: [print-dialog, windows-11, printdialog, focus, cancel, winforms]
severity: high
---
# Windows 11's print dialog cancels itself when another window takes focus

## PROBLEM
On Windows 11 the modern print dialog (System.Windows.Forms.PrintDialog with `UseEXDialog = $true`, which Windows 11 replaces with its own print UI) closes as soon as another window is clicked. `ShowDialog()` returns `Cancel`, exactly as if the user had pressed Cancel. When an app opens the dialog on its own, for example for a job that arrived over the network, the user often clicks back into the main window and the job is dropped without any sign of what happened.

## WRONG
```powershell
$dialog = New-Object System.Windows.Forms.PrintDialog
$dialog.UseEXDialog = $true
if ($dialog.ShowDialog($owner) -ne 'OK') {
    Remove-Item $pdfPath   # treated as "the user didn't want it": the job is lost
    exit 0
}
```

## RIGHT
```powershell
if ($dialog.ShowDialog($owner) -ne 'OK') {
    exit 3   # distinct "cancelled" code: the caller keeps the job and offers Print again
}
```
```text
Caller: on "cancelled", keep the file, show a notice ("<name> was not printed. Open
Printer and choose Print... to try again."), and leave a Print button on the job.
```

## NOTES
A cancel cannot be told apart from a focus loss, so treat every cancel as retryable. Owning the dialog with a TopMost invisible form keeps it in front, but it still closes on focus loss. Seen on Windows 11 24H2.
