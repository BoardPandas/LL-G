---
tech: image-gen
tags: [ai-image, prompting, full-bleed, borders, traditional-media, style-prompts, quality-checks]
severity: high
---
# Naming the paper or the page in a style prompt makes the model paint a margin around the art

## PROBLEM
Image models depict the physical support a prompt names. A traditional-media style fragment such as "soft chalk pastel on toned grey paper, the paper's tooth showing through in the shadows" produced, on a 100-image run, 21 pictures floating on an unpainted grey sheet with flat edges on two to four sides. A pipeline option that removed the prompt's border wording did not help: the model treats the sheet as part of the medium, not as a border.

It is not limited to styles that mention paper. A comic-ink style that never named paper returned 6 of 23 images framed by a cream page margin, like a scanned comic page.

Nothing flags it. The job succeeds, auto-approval takes the newest image, and the margin then prints inside whatever frame the image is placed in, cropped unevenly.

## WRONG
```text
Soft chalk pastel on toned grey paper, the paper's tooth showing through in the shadows.
```

## RIGHT
```text
Soft chalk pastel, pigment covering the picture edge to edge; paper grain only as texture inside the painted shadows.
Full-bleed artwork running to every edge: no border, no frame, no margin, no paper edge.
Negative: visible paper sheet, unpainted margins, deckled edges, vignette, page border.
```
```python
# Detect margins numerically after a batch instead of by eye
from PIL import Image, ImageStat

def margin_sides(path, frac=0.02, lo=95, hi=165, max_std=9):
    im = Image.open(path).convert("L")
    w, h = im.size
    s = max(1, int(min(w, h) * frac))
    strips = [im.crop((0, 0, w, s)), im.crop((0, h - s, w, h)),
              im.crop((0, 0, s, h)), im.crop((w - s, 0, w, h))]
    flat = [st for st in map(ImageStat.Stat, strips)
            if lo <= st.mean[0] <= hi and st.stddev[0] < max_std]
    return len(flat)   # 2 or more flat sides = a painted margin
```

## NOTES
- Put the full-bleed sentence in every prompt from the start. Added after a bad batch, it fixed 7 of 7 retries, but finding out cost a round of generations.
- The detector thresholds (a 2% edge strip, grey mean 95-165, standard deviation under 9, two or more sides) flagged every bad image and nothing else on the grey-paper run; a cream page needs a higher `hi`.
- Related: [Innocent scene descriptions can trigger image safety filters](image-safety-composition.md).
