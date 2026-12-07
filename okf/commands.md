---
type: Reference
description: Local commands for checking the userscript.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check

```
node --check tiktok-live-chat.user.js
```

Healthy output: nothing, exit code 0 (verified 2026-12-07).

## Copy parity

```
cmp tiktok-live-chat.user.js tiktok-live-chat-userscript.user.js && echo SAME
```

Healthy output: `SAME` (verified 2026-12-07).
