---
name: telegram-file-handler
description: |
  Send local files to Telegram or download files forwarded by the user to the bot.
  Use when: user says "I need a file", "get me a file", "send me a file", "I need this file",
  "download this file", "get this file", "save this file", wants to send a file/video/audio/photo
  to Telegram, or says "download this" after forwarding a Telegram message to the bot.
  Triggers: need a file, get a file, send a file, I need this file, send to telegram,
  upload to telegram, forward video, download from telegram, download this file,
  get this video, save telegram file, file needed, fetch file, retrieve file.
license: MIT
metadata:
  version: "1.0"
  category: messaging
  sources:
    - Telegram Bot API (api.telegram.org)
    - Telegram Local Bot API Server (localhost:8081, for files > 50 MB)
---

# Telegram File Handler

Two operations: **Send** a local file to a Telegram chat, or **Download** a file the user has forwarded to the bot.

## Prerequisites

### Environment Variables

Both operations require:

```bash
export TELEGRAM_BOT_TOKEN="123456:ABC-DEF..."   # from @BotFather
export TELEGRAM_CHAT_ID="-1001234567890"         # see "Find Your Chat ID" below
```

### Required Tools

```bash
command -v curl >/dev/null || echo "ERROR: curl is required"
command -v jq   >/dev/null || echo "ERROR: jq is required (brew install jq)"
```

### Find Your Chat ID

Add the bot to the target chat, send any message, then run:

```bash
curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getUpdates" \
  | jq '[.result[].message.chat | {id, title, type}] | unique'
```

Use the `id` value that matches your chat name as `TELEGRAM_CHAT_ID`.

---

## Send File

### Auto-select method by extension

| Extension | Telegram method | Notes |
|-----------|----------------|-------|
| `.mp4 .mov .avi .mkv .webm` | `sendVideo` | Inline player in chat |
| `.mp3 .ogg .flac .m4a .wav` | `sendAudio` | Music player UI |
| `.jpg .jpeg .png .webp` | `sendPhoto` | Compressed preview |
| anything else | `sendDocument` | Raw file, no compression |

### ≤ 50 MB — Standard Bot API

**sendDocument (universal fallback)**

```bash
FILE="/path/to/file.zip"
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendDocument" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form document=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  | jq '{ok, message_id: .result.message_id}'
```

**sendVideo**

```bash
FILE="/path/to/video.mp4"
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendVideo" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form video=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  --form supports_streaming=true \
  | jq '{ok, message_id: .result.message_id}'
```

**sendAudio**

```bash
FILE="/path/to/audio.mp3"
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendAudio" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form audio=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  | jq '{ok, message_id: .result.message_id}'
```

**sendPhoto**

```bash
FILE="/path/to/image.jpg"
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendPhoto" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form photo=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  | jq '{ok, message_id: .result.message_id}'
```

### > 50 MB — Local Bot API Server (up to 2 GB)

The standard `api.telegram.org` caps uploads at **50 MB**. For larger files, run a Local Bot API Server which relays to Telegram's infrastructure without the size limit.

The local server is running on `localhost:8081`, replace the base URL:

```bash
FILE="/path/to/large-video.mp4"
LOCAL_API="http://localhost:8081"

curl -s -X POST "$LOCAL_API/bot$TELEGRAM_BOT_TOKEN/sendVideo" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form video=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  --form supports_streaming=true \
  | jq '{ok, message_id: .result.message_id}'
```

Use the same swap (`LOCAL_API` instead of `https://api.telegram.org`) for any other send method above.

---

## Download Forwarded File

When the user forwards a message to the bot, follow this 3-step flow.

### Step 1 — Get the latest update and extract `file_id`

Always fetch the latest update (no offset tracking):

```bash
# Get the most recent message forwarded to the bot
UPDATE=$(curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getUpdates" \
  | jq '.result | last')

echo "$UPDATE" | jq .   # inspect the raw message for debugging
```

Extract `file_id` — the bot picks the first non-null field from video, document, or audio:

```bash
FILE_ID=$(echo "$UPDATE" | jq -r '
  (.message.video.file_id //
   .message.document.file_id //
   .message.audio.file_id //
   .message.photo[-1].file_id //  # largest photo size
   empty)
')

echo "file_id: $FILE_ID"
```

If `FILE_ID` is empty, the forwarded message contained no downloadable file.

### Step 2 — Resolve `file_id` to a download path

```bash
FILE_PATH=$(curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getFile?file_id=$FILE_ID" \
  | jq -r '.result.file_path')

echo "file_path: $FILE_PATH"
```

> **Note**: The resolved `file_path` link expires after ~1 hour. If the download fails with 404, re-run `getFile` to get a fresh URL.

### Step 3 — Download to local disk

```bash
FILENAME=$(basename "$FILE_PATH")
curl -L -o "$FILENAME" \
  "https://api.telegram.org/file/bot$TELEGRAM_BOT_TOKEN/$FILE_PATH"

echo "Saved: $FILENAME"
```

### Complete one-liner (all 3 steps chained)

```bash
TOKEN="$TELEGRAM_BOT_TOKEN"
FILE_ID=$(curl -s "https://api.telegram.org/bot$TOKEN/getUpdates" \
  | jq -r '.result | last | (.message.video.file_id // .message.document.file_id // .message.audio.file_id // .message.photo[-1].file_id)')
FILE_PATH=$(curl -s "https://api.telegram.org/bot$TOKEN/getFile?file_id=$FILE_ID" \
  | jq -r '.result.file_path')
curl -L -o "$(basename "$FILE_PATH")" "https://api.telegram.org/file/bot$TOKEN/$FILE_PATH" \
  && echo "Downloaded: $(basename "$FILE_PATH")"
```

### > 20 MB — Local Bot API Server (No limitation)

The standard `api.telegram.org` caps downloads at **20 MB**. For larger files, the local server is running on `localhost:8081`, replace the base URL:

```bash
TOKEN="$TELEGRAM_BOT_TOKEN"
LOCAL_API="http://localhost:8081"

FILE_ID=$(curl -s "$LOCAL_API/bot$TOKEN/getUpdates" \
  | jq -r '.result | last | (.message.video.file_id // .message.document.file_id // .message.audio.file_id // .message.photo[-1].file_id)')
FILE_PATH=$(curl -s "$LOCAL_API/bot$TOKEN/getFile?file_id=$FILE_ID" \
  | jq -r '.result.file_path')
curl -L -o "$(basename "$FILE_PATH")" "$LOCAL_API/file/bot$TOKEN/$FILE_PATH" \
  && echo "Downloaded: $(basename "$FILE_PATH")"
```

Use the same swap (`LOCAL_API` instead of `https://api.telegram.org`) for Steps 1–3 above.

---

## Error Reference

| Symptom | Cause | Fix |
|---------|-------|-----|
| `{"ok":false,"error_code":400,"description":"Bad Request: chat not found"}` | Wrong `CHAT_ID` or bot not in chat | Add bot to the chat; re-run `getUpdates` to find correct ID |
| `{"ok":false,"error_code":413}` | File > 50 MB via standard API | Switch to Local Bot API Server (see above) |
| `curl: (22) The requested URL returned error: 404` on download | `file_path` link expired (> 1 hour old) | Re-run Step 2 (`getFile`) to get a fresh URL |
| `FILE_ID` is empty after forwarding | Message type not handled | `echo "$UPDATE" \| jq .` to inspect; check `message.sticker`, `message.voice`, etc. |
| `jq: command not found` | `jq` not installed | `brew install jq` |
| `{"ok":false,"error_code":403,"description":"Forbidden: bot is not a member"}` | Bot removed from chat | Re-add the bot, then retry |

