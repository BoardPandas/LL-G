---
tech: llm-integration
tags: [openrouter, image-generation, payload-size, http-413, reference-images, gemini, sampling-parameters]
severity: high
---
# OpenRouter image requests: inline references 413 near 20 MB, and the `/images` route drops temperature, top_p and the system message

## PROBLEM
Two limits appear when image generation with reference pictures moves onto OpenRouter.

- **Size.** References travel as base64 `data:` URLs inside the JSON body. A request with 22 references (about 27 MB) came back `HTTP 413`; 15 references (about 19 MB) passed. A 413 is not retryable, so a fallback chain hands the job to another provider or fails it, though the prompt was fine.
- **Route.** For a Gemini image model, the `/images` route silently drops `temperature`, `top_p` and the system field. The request succeeds and pictures come back, just not generated the way the request said. `/chat/completions` with `modalities: ["image", "text"]` carries all three, plus the references as ordered `image_url` parts.

## WRONG
```text
POST /api/v1/images  { model, prompt, temperature, top_p, system, <22 references as data: URLs, ~27 MB> }
  -> 413; or, under the limit, a picture generated without temperature, top_p or the system text
```

## RIGHT
```ts
// Shrink the largest references until the encoded total fits a budget below the limit
const refs = fitToByteBudget(references, 16 * 1024 * 1024);   // budget the base64 size, not the raw bytes
const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
  method: "POST",
  headers: { Authorization: `Bearer ${key}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    model,
    modalities: ["image", "text"],
    temperature: 0.5,
    top_p: 0.8,
    messages: [
      { role: "system", content: systemText },
      { role: "user", content: [{ type: "text", text: prompt }, ...refs.map((url) => ({ type: "image_url", image_url: { url } }))] },
    ],
  }),
});
// pictures come back as data: URLs in choices[0].message.images[]
```

## NOTES
- Base64 is about 4/3 of the raw size; shrink references, never the source image being edited.
- The chat route returned JPEG for the Gemini image model, as the provider's direct API did; sniff the bytes rather than trusting an extension.
