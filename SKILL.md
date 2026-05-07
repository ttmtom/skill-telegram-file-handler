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
version: "1.0"
platforms: [macos, linux]
required_environment_variables:
  - name: TELEGRAM_BOT_TOKEN
    prompt: Telegram bot token
    help: Get a token from @BotFather on Telegram
    required_for: all operations
  - name: TELEGRAM_CHAT_ID
    prompt: Target Telegram chat ID
    help: "Add the bot to the chat, send a message, then run: curl -s \"https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getUpdates\" | jq '[.result[].message.chat | {id,title,type}] | unique'"
    required_for: all operations
metadata:
  hermes:
    tags: [telegram, messaging, file-transfer, download, upload]
    category: messaging
    requires_toolsets: [terminal]
license: MIT
---

# Telegram File Handler

Two operations: **Send** a local file to a Telegram chat, or **Download** a file the user has forwarded to the bot.

## When to Use

- User wants to send a local file, video, audio, or image to a Telegram chat
- User says "upload to Telegram", "send this to Telegram", "forward this file"
- User says "download this", "get this file", "save this" after forwarding a message to the bot
- User needs to retrieve a file from Telegram (forwarded document, video, audio, or photo)

## Procedure

### Send File

**Auto-select method by file extension:**

| Extension | Telegram method | Notes |
|-----------|----------------|-------|
| `.mp4 .mov .avi .mkv .webm` | `sendVideo` | Inline player in chat |
| `.mp3 .ogg .flac .m4a .wav` | `sendAudio` | Music player UI |
| `.jpg .jpeg .png .webp` | `sendPhoto` | Compressed preview |
| anything else | `sendDocument` | Raw file, no compression |

**≤ 50 MB — Standard Bot API**

sendDocument (universal fallback):
```bash
FILE="/path/to/file.zip"
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendDocument" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form document=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  | jq '{ok, message_id: .result.message_id}'
```

sendVideo:
```bash
FILE="/path/to/video.mp4"
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendVideo" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form video=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  --form supports_streaming=true \
  | jq '{ok, message_id: .result.message_id}'
```

sendAudio:
```bash
FILE="/path/to/audio.mp3"
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendAudio" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form audio=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  | jq '{ok, message_id: .result.message_id}'
```

sendPhoto:
```bash
FILE="/path/to/image.jpg"
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendPhoto" \
  --form chat_id="$TELEGRAM_CHAT_ID" \
  --form photo=@"$FILE" \
  --form caption="$(basename "$FILE")" \
  | jq '{ok, message_id: .result.message_id}'
```

**> 50 MB — Local Bot API Server (up to 2 GB)**

The local server runs on `localhost:8081`. Replace the base URL:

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

---

### Download Forwarded File

**Step 1 — Get the latest update and extract `file_id`**

```bash
UPDATE=$(curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getUpdates" \
  | jq '.result | last')

echo "$UPDATE" | jq .   # inspect raw message for debugging

FILE_ID=$(echo "$UPDATE" | jq -r '
  (.message.video.file_id //
   .message.document.file_id //
   .message.audio.file_id //
   .message.photo[-1].file_id //
   empty)
')
echo "file_id: $FILE_ID"
```

**Step 2 — Resolve `file_id` to a download path**

```bash
FILE_PATH=$(curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getFile?file_id=$FILE_ID" \
  | jq -r '.result.file_path')
echo "file_path: $FILE_PATH"
```

**Step 3 — Download to local disk**

```bash
FILENAME=$(basename "$FILE_PATH")
curl -L -o "$FILENAME" \
  "https://api.telegram.org/file/bot$TELEGRAM_BOT_TOKEN/$FILE_PATH"
echo "Saved: $FILENAME"
```

**Complete one-liner (steps 1–3 chained)**

```bash
TOKEN="$TELEGRAM_BOT_TOKEN"
FILE_ID=$(curl -s "https://api.telegram.org/bot$TOKEN/getUpdates" \
  | jq -r '.result | last | (.message.video.file_id // .message.document.file_id // .message.audio.file_id // .message.photo[-1].file_id)')
FILE_PATH=$(curl -s "https://api.telegram.org/bot$TOKEN/getFile?file_id=$FILE_ID" \
  | jq -r '.result.file_path')
curl -L -o "$(basename "$FILE_PATH")" "https://api.telegram.org/file/bot$TOKEN/$FILE_PATH" \
  && echo "Downloaded: $(basename "$FILE_PATH")"
```

**> 20 MB — Local Bot API Server (no size limit)**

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

---

### Find Your Chat ID

Add the bot to the target chat, send any message, then run:

```bash
curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getUpdates" \
  | jq '[.result[].message.chat | {id, title, type}] | unique'
```

Use the `id` value that matches your chat name as `TELEGRAM_CHAT_ID`.

## Pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| `{"ok":false,"error_code":400,"description":"Bad Request: chat not found"}` | Wrong `CHAT_ID` or bot not in chat | Add bot to the chat; re-run `getUpdates` to find correct ID |
| `{"ok":false,"error_code":413}` | File > 50 MB via standard API | Switch to Local Bot API Server |
| `curl: (22) ... 404` on download | `file_path` link expired (> 1 hour old) | Re-run Step 2 (`getFile`) for a fresh URL |
| `FILE_ID` is empty after forwarding | Message type not handled | `echo "$UPDATE" \| jq .` to inspect; check `message.sticker`, `message.voice`, etc. |
| `jq: command not found` | `jq` not installed | `brew install jq` |
| `{"ok":false,"error_code":403,"description":"Forbidden: bot is not a member"}` | Bot removed from chat | Re-add the bot, then retry |

## Verification

After sending a file, confirm the response contains `"ok": true` and a `message_id`.

After downloading, verify the file exists locally and is non-empty:

```bash
ls -lh "$FILENAME"
```
