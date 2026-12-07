---
tech: research
tags: [fandom, mediawiki, images, webp, content-negotiation, reference-images, uploads]
severity: high
---
# Wiki image URLs do not serve the format their extension names, so ask for the format you need

## PROBLEM
Image URLs taken from wikis look like plain files (`.../Foo.png/revision/latest?cb=...`, `.../Foo.webp`), but what comes back depends on the request. Pipelines that reject WebP, or sniff the bytes and refuse, then fail with errors that blame the source.

- **Fandom's image CDN (`static.wikia.nocookie.net`) content-negotiates to WebP.** With a non-browser User-Agent and `Accept: */*`, a `.png` or `.jpg` original comes back `200 image/webp`. `Accept: image/png` does not change it. A browser-like Chrome User-Agent gets `403 text/html`.
- **A MediaWiki file whose original is WebP stays WebP**, and some consumers refuse it (an image-upload API rejected a wiki's `.webp` original as "did not return an image").

Measured 2026-12 with `curl -sIL -A "<app>/1 (+https://example.com)" -H 'Accept: */*'`:

```text
Fandom .png original                     200 image/webp
  + &format=original                     200 image/png
  + &format=png                          200 image/png
  + &format=jpg                          200 image/webp   (does not convert)
Fandom .jpg original + &format=original  200 image/jpeg
Fandom .webp original + &format=original 200 image/webp
  + &format=png                          200 image/png
Fandom, Chrome User-Agent                403 text/html
```

## WRONG
```bash
curl -sL -A "<app>/1" \
  "https://static.wikia.nocookie.net/<wiki>/images/a/ab/Foo.png/revision/latest?cb=20240101" -o foo.png
# foo.png holds WebP bytes
```

## RIGHT
```bash
# Fandom: append a format parameter after cb=...
#   PNG/JPG original -> &format=original      WebP original -> &format=png
curl -sL -A "<app>/1 (+https://example.com)" \
  "https://static.wikia.nocookie.net/<wiki>/images/a/ab/Foo.png/revision/latest?cb=20240101&format=original" -o foo.png
file foo.png                      # verify: PNG image data

# Any MediaWiki: ask the API for a rendered thumbnail; a WebP original's thumbnail is a PNG
curl -s "<wiki api.php URL>?action=query&titles=File:Foo.webp&prop=imageinfo&iiprop=url|mime|size&iiurlwidth=620&format=json" \
  | jq -r '.query.pages[].imageinfo[0].thumburl'
# -> .../thumb/Foo.webp/620px-Foo.webp.png   (served as image/png)
```

## NOTES
- Resolve file URLs through the API (`prop=imageinfo&iiprop=url|size|mime`) and check the response's `content-type` (or run `file`) before uploading anywhere.
- One report had a wiki serving a `.webp` original as `binary/octet-stream`; on recheck the same host served `image/webp`. Depend on neither: sniff the bytes.
- Related: [Fandom wiki pages sit behind a bot challenge; the MediaWiki API does not](fandom-wiki-blocked-use-mediawiki-api.md), [A Cloudflare-fronted MediaWiki API refuses Node's fetch() but answers node:https](cloudflare-mediawiki-refuses-node-fetch.md).
