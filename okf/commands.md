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

Healthy output: nothing, exit code 0 (verified 2026-12-10).

The repository ships one userscript file. The byte-identical copy
`tiktok-live-chat-userscript.user.js` was removed on 2026-12-10, because
`@updateURL` and `@downloadURL` point at `tiktok-live-chat.user.js`.
