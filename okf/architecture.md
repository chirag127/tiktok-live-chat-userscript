---
type: Architecture
description: Structure of the single-file TikTok live chat logger userscript.
tags: [userscript, tiktok, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- Runs on `https://www.tiktok.com/*` at document-idle, `@grant none`, `@noframes`.
- `attach()` runs every 1 s. It finds the chat root via `CHAT_SELECTORS` and attaches one MutationObserver (childList, subtree). Every added element is recorded (fallback: full `textContent`), so non-message or nested nodes may become rows or duplicates. Nodes present before attach are never read; nothing is captured while paused.
- `textOf()` reads user and content by class/data-e2e substrings. Gift is set when the node class matches `gift`.
- Rows (`{at, user, text, gift}`) are kept in memory. Oldest is dropped past 5000.
- Capture runs whenever the chat root exists, not only while the panel is open. Only `paint()` depends on the panel [VERIFIED: user.js attach() and setInterval].
- Panel: toggled by the chip button or Alt+C (ignored while typing in input/textarea). `typing()` checks only INPUT/TEXTAREA tag names: contenteditable is not detected (TikTok's comment box likely is contenteditable [GUESS]), and a null `document.activeElement` would throw. It shows the last 400 matching rows, newest first.
- Controls: Pause/Resume, filter (user or text), CSV, JSON, Copy (clipboard), Clear, close. CSV, JSON and Copy export all rows; the filter applies only to the on-screen list. The header is draggable.
- Export uses a Blob and an anchor download (`live-chat.csv`, `live-chat.json`).
