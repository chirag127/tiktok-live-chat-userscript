> Maintained in [chirag127/tiktok-live-chat-userscript](https://github.com/chirag127/tiktok-live-chat-userscript). [Install](https://raw.githubusercontent.com/chirag127/tiktok-live-chat-userscript/main/tiktok-live-chat.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# TikTok Live Chat Log

Records live chat into a filterable log with pause, per-user filter and gift highlighting.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide), then install:

```
https://raw.githubusercontent.com/chirag127/tiktok-live-chat-userscript/main/tiktok-live-chat.user.js
```

## Usage

Open a live stream and press the 💬 chip (Alt+C) to open the panel. Controls: Pause/Resume, a filter box (user or text, filters only the on-screen list), CSV, JSON, Copy (clipboard), Clear and close. CSV, JSON and Copy always export all captured rows, not only the filtered view.

## Limits

- Capture runs whenever the chat root is found, panel open or not. Only nodes added after the observer attaches are captured: messages already on screen are never read, and nothing is captured while paused.
- Every added element under the chat root (subtree) is recorded, falling back to its full text. Non-message nodes (join notices, nested wrappers) may appear as rows or duplicates.
- Gift detection is class-based
- Memory holds at most 5000 rows; past that the oldest row is evicted. The panel shows only the last 400 matching rows.
- The Alt+C shortcut checks only INPUT/TEXTAREA focus; contenteditable fields (likely TikTok's comment box [GUESS]) are not detected, so Alt+C may toggle the panel while typing there.

## Risk

Clean: read-only.

Part of the [userscript collection](https://github.com/chirag127/userscript-install-guide).

## Run and test

No build and no dependencies. Check syntax locally:

```
node --check tiktok-live-chat.user.js
```

No output and exit code 0 means the syntax is valid. This does not test live-site behavior.

## Configuration

None. The script has `@grant none` and keeps no settings. Chat selectors are the `CHAT_SELECTORS` constant in the source. The 5000-row memory cap and 400-row render cap are literals in the code.

## Project layout

- `tiktok-live-chat.user.js` - the userscript (install target).
- `tiktok-live-chat-userscript.user.js` - byte-identical copy.
- `AGENTS.md` - agent rules.
- `okf/` - knowledge bundle.
