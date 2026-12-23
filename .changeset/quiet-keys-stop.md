---
"emdash": patch
---

Fixes a memory exhaustion in the passkey registration routes, which need no login: an oversized `transports` list is now rejected with a single error instead of one error per item. Requires `zod` 4.6.6 or later.
