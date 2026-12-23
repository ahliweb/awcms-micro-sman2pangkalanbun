---
"emdash": patch
"@emdash-cms/cloudflare": patch
---

Supports Astro 7. The Workers dev server pre-bundles the modules that Astro 7 loads at run time, `EmDashMedia.astro` compiles with the new Astro compiler, and the `cloudflareCache()` examples use the top-level `cache` and `routeRules` options.
