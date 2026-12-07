> Maintained in [chirag127/tiktok-live-chat-userscript](https://github.com/chirag127/tiktok-live-chat-userscript). [Install](https://raw.githubusercontent.com/chirag127/tiktok-live-chat-userscript/main/tiktok-live-chat.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# TikTok Live Chat Log

Records live chat into a filterable log with pause, per-user filter and gift highlighting.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide), then install:

```
https://raw.githubusercontent.com/chirag127/tiktok-live-chat-userscript/main/tiktok-live-chat.user.js
```

## Usage

Open a live stream, press the 💬 chip (Alt+C), use Pause/CSV/JSON.

## Limits

- Only messages rendered while the panel is open are captured
- Gift detection is class-based
- Very busy chats drop rows past the 5000 cap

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

None. The script has `@grant none` and keeps no settings. Chat selectors and the 5000-row cap are constants in the source.

## Project layout

- `tiktok-live-chat.user.js` - the userscript (install target).
- `tiktok-live-chat-userscript.user.js` - byte-identical copy.
- `AGENTS.md` - agent rules.
- `okf/` - knowledge bundle.
