---
tech: macos
tags: [pdfkit, appkit, nsprintoperation, print, scaling, margins]
severity: high
---
# PDFKit's scale-to-fit print operation puts pages off-centre, in the unprintable margin

## PROBLEM
`-[PDFDocument printOperationForPrintInfo:scalingMode:autoRotate:]` with `kPDFPrintPageScaleDownToFit` does not fit a page that is exactly the paper size (Letter on Letter, the most common case). It draws the page at full size starting from the sheet's corner, not centred in `imageablePageBounds`. The left and bottom edges then fall in the printer's unprintable margin and get clipped. Save as PDF hides the problem because it has no margin; a real printer cuts the content.

## WRONG
```objc
NSPrintOperation *op = [document printOperationForPrintInfo:info
                                                scalingMode:kPDFPrintPageScaleDownToFit
                                                 autoRotate:YES];
[op runOperationModalForWindow:window delegate:nil didRunSelector:NULL contextInfo:NULL];
```

## RIGHT
```objc
// An NSView that lays out one page per sheet and lets PDFKit only draw.
- (void)drawRect:(NSRect)dirty {
  NSRect area = /* imageablePageBounds offset to this sheet */;
  NSSize shown = /* crop box size, swapped for /Rotate 90/270 */;
  CGFloat scale = MIN(1.0, MIN(NSWidth(area) / shown.width, NSHeight(area) / shown.height));
  CGContextTranslateCTM(ctx, NSMinX(area) + (NSWidth(area)  - shown.width  * scale) / 2,
                             NSMinY(area) + (NSHeight(area) - shown.height * scale) / 2);
  CGContextScaleCTM(ctx, scale, scale);
  [page drawWithBox:kPDFDisplayBoxCropBox toContext:ctx];
}
// knowsPageRange: / rectForPage: return one paper-sized rect per page;
// set horizontal/verticalPagination to NSPrintingPaginationModeClip.
```

## NOTES
Measured on macOS 27 Save as PDF output: the built-in mode placed a Letter page 52 pt off-centre. With your own view, also turn landscape pages onto portrait paper (rotate 90 degrees when the page's and the area's orientations differ).
