---
name: telegram-sticker
description: "Use when searching, sending, or troubleshooting Telegram stickers in OpenClaw."
license: MIT
metadata:
  openclaw:
    requires:
      config:
        channels.telegram.actions.sticker: true
---

# Telegram Sticker

This skill covers how to search cached stickers, send stickers, understand sticker cache records, and handle inbound sticker context. It does not define when a character should emotionally express itself with stickers.

## Prerequisites

## Prerequisites

- `channels.telegram.actions.sticker` must be set to `true` in OpenClaw config.
- Sticker actions only work on the Telegram channel.
- The sticker cache file lives at `~/.openclaw/telegram/sticker-cache.json`.
- `sticker-search` only searches stickers that already exist in the local cache.
- You can only send stickers whose `fileId` is available from the local cache.

Example config:

```json
{
  "channels": {
    "telegram": {
      "actions": {
        "sticker": true
      }
    }
  }
}
```

## `sticker` Action

Sends a Telegram sticker.

```json
{
  "action": "sticker",
  "channel": "telegram",
  "to": "<chat_id>",
  "fileId": "<from_cache>"
}
```

- `fileId` must come from an actual cache entry, usually selected through `sticker-search`.
- Never construct, guess, transform, or hard-code a `fileId`.
- Do not use this action outside Telegram.
- Sticker sending is asynchronous; do not wait for an explicit success acknowledgment.

## `sticker-search` Action

Searches the local sticker cache by matching against descriptions.

```json
{
  "action": "sticker-search",
  "channel": "telegram",
  "query": "gentle smile",
  "limit": 5
}
```

- Prefer English visual keywords because cached `description` fields are commonly generated in English by multimodal models.
- Use concrete visual or emotional descriptors, such as `"gentle smile"`, `"happy waving"`, `"crying chibi"`, or `"starry night"`.
- If the first search is weak, try 1–2 alternative keyword angles and compare the results.
- `limit` controls how many results are returned. `3`–`5` is usually enough for selection.
- Do not spam repeated searches when there is no good match.

## Sticker Cache Structure

The cache at `~/.openclaw/telegram/sticker-cache.json` has the following structure:

```json
{
  "version": 1,
  "stickers": {
    "<fileUniqueId>": {
      "fileId": "CAACAgUAAxkBAAMJahuyDT3yH2lj1kKYrlO0BfkU8eYAAl8PAALfGglWrH_Y4Fg62YI7BA",
      "fileUniqueId": "AgADXw8AAt8aCVY",
      "emoji": "🥰",
      "setName": "Firefly_by_WuMingv2Bot",
      "description": "This is a chibi-style emote of a white/silver-haired character with blushing cheeks and large blue-pink gradient eyes, making an exaggerated goofy expression while sticking out their tongue toward the viewer as if licking the screen.",
      "cachedAt": "yyyy-MM-ddTHH:mm:ss.SSSZ",
      "receivedFrom": "telegram:xxxxxxxxxxx"
    }
  }
}
```

| Field | Description |
|------|-------------|
| `fileUniqueId` | Stable Telegram sticker identifier. Used as the outer cache key and for deduplication. |
| `fileId` | Send credential required by the `sticker` action. Always use the current value from cache. |
| `emoji` | Emoji associated with the sticker. Useful as a secondary matching hint. |
| `setName` | Telegram sticker pack name. Useful for identifying the sticker source or theme. |
| `description` | Cached multimodal visual description. This is the main field matched by `sticker-search`. |
| `cachedAt` | ISO 8601 cache timestamp. Useful for judging cache freshness. |
| `receivedFrom` | Source channel and user identifier that introduced the sticker into cache. |

## Receiving a Sticker — Processing Flow

Core principle: when a sticker arrives, prefer cached understanding over new visual recognition.

```text
Sticker received
(message contains <media:sticker> or Sticker.* context fields)
        |
        v
Is this a sticker?
        |
        +-- Yes --> Read inbound sticker context
        |           (Sticker.emoji / Sticker.setName /
        |            Sticker.fileId / Sticker.fileUniqueId /
        |            Sticker.cachedDescription)
        |               |
        |               v
        |           Is Sticker.cachedDescription available?
        |               |
        |               +-- Yes --> Use cached description directly
        |               |           Respond naturally
        |               |
        |               +-- No  --> Fall back if needed:
        |                           sticker-search, available
        |                           sticker fields, or normal
        |                           image understanding
        |                           Then respond naturally
        |
        +-- No  --> Handle as a normal message
```

1. On inbound, Openclaw marks stickers with a `<media:sticker>` placeholder and exposes context fields: `Sticker.emoji`, `Sticker.setName`, `Sticker.fileId`, `Sticker.fileUniqueId`, and `Sticker.cachedDescription`.
2. **Check `Sticker.cachedDescription` first** — if the platform already provides a cached description, use it directly. No additional search or recognition is needed.
3. **Otherwise try `sticker-search`** — use emoji or other known fields as the query to look up the local cache.
4. Only fall back to multimodal image recognition when both `cachedDescription` and `sticker-search` come up empty AND the platform supports it.
5. Animated (TGS) and video (WEBM) stickers are skipped by Openclaw on inbound and cannot be processed.

## Sending a Sticker — Processing Flow

Core principle: search first, send only when there is a clearly suitable cached sticker.

```text
Decision to send a sticker
(intent comes from higher-level conversation or persona logic)
        |
        v
Build a sticker-search query
(use short English visual keywords, e.g. "gentle smile" or "happy waving")
        |
        v
Call sticker-search
        |
        v
Review candidate stickers
(compare description first, then emoji and setName)
        |
        v
Is there a good match?
        |
        +-- Yes --> Call sticker action with the selected fileId
        |           Then continue the conversation normally
        |
        +-- No  --> Do not force it
                    Send text instead
```

1. Choose stickers by matching the conversation intent against `description` first.
2. Use `emoji` and `setName` as secondary hints, not as the only basis.
3. Prefer a slightly generic but relevant sticker over a visually mismatched one.
4. If no result clearly fits, do not send a sticker.
5. Never send an unrelated sticker just because the user mentioned stickers.

## Good Search Query Examples

| Intent | Query |
|---|---|
| Soft agreement | `gentle smile` |
| Cheerful greeting | `happy waving` |
| Embarrassed reaction | `blushing shy` |
| Comforting response | `warm smile comforting` |
| Excited reaction | `excited sparkling eyes` |
| Sad or apologetic tone | `crying sorry` |

## Notes

- `sticker` and `sticker-search` are Telegram-only actions.
- `sticker-search` searches the local cache, not Telegram’s public sticker library.
- Static WEBP stickers support the full receive → cache → search → send workflow.
- Animated TGS and video WEBM stickers are skipped on inbound.
- Treat `fileId` as runtime/cache data. Always read it from the latest cache/search result.
- Do not put character/persona expression rules in this skill; keep those decisions in persona or higher-level behavior instructions.