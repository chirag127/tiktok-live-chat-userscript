---
type: Reference
description: Design decisions evident in the userscript source.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Observe instead of poll: a MutationObserver captures each added chat node (source comment).
- Re-attach loop every 1 s handles SPA navigation and re-rendered chat roots.
- Multiple fallback selectors because TikTok class names are generated.
- Memory cap of 5000 rows and render cap of 400 rows keep the page responsive.
- Read-only: no network requests and no account writes.
- No grants and no storage: nothing persists across reloads.
