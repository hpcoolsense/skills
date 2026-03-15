---
name: whatsapp-bot-builder
description: Scaffolds a WhatsApp bot with Baileys + Groq LLM. Only needs a GROQ_API_KEY and QR scan to work. Customizable system prompt for any domain.
user_invocable: true
---

# WhatsApp Bot Builder — Baileys + Groq LLM

When the user invokes this skill, scaffold a complete WhatsApp bot project based on the proven architecture below. The bot should be **prompteable**: the user only provides a `GROQ_API_KEY`, scans a QR code, and customizes the system prompt for their domain.

## What to generate

Create a standalone Node.js project with this structure:

```
project-root/
├── package.json
├── .env.example
├── .gitignore
├── index.js              # Entry point — starts bot + optional Express server for QR
├── src/
│   ├── whatsapp.js       # Baileys connection, QR, auth, message routing
│   ├── llm.js            # Groq LLM classification (swappable prompt)
│   ├── handlers.js       # Intent processing — user defines what each intent DOES
│   ├── audio.js          # Groq Whisper transcription for voice messages
│   └── config.js         # Env vars, constants
├── prompts/
│   └── system.txt        # The LLM system prompt — user edits this file to define intents
└── data/                 # Optional — for file-based storage if needed
```

## Architecture (proven patterns from Fintech OS)

### 1. Baileys Connection (`src/whatsapp.js`)

```javascript
// Key pattern: dynamic ESM import of Baileys
const { default: makeWASocket, useMultiFileAuthState, DisconnectReason, fetchLatestBaileysVersion, downloadMediaMessage } = await import("@whiskeysockets/baileys");

// Auth persistence
const authDir = path.join(DATA_DIR, "whatsapp-auth");
const { state, saveCreds } = await useMultiFileAuthState(authDir);
const { version } = await fetchLatestBaileysVersion();

// Socket creation
const sock = makeWASocket({
  version,
  auth: state,
  logger: pino({ level: "silent" }),
  printQRInTerminal: true,  // Simple mode — print QR to terminal
  browser: ["BotName", "Desktop", "1.0.0"],
});

// Events to handle:
sock.ev.on("creds.update", saveCreds);
sock.ev.on("connection.update", handleConnection);  // QR, open, close, reconnect
sock.ev.on("messages.upsert", handleMessages);       // Incoming messages
```

**Connection handler pattern:**
```javascript
// On disconnect: auto-reconnect unless logged out or manually stopped
if (connection === "close") {
  const reason = lastDisconnect?.error?.output?.statusCode;
  if (reason === DisconnectReason.loggedOut) {
    // Clear auth, require new QR scan
    fs.rmSync(authDir, { recursive: true, force: true });
  } else if (!stopping) {
    setTimeout(() => startWhatsApp(options), 3000);  // Reconnect after 3s
  }
}
```

**Self-chat filter (optional — for personal bots):**
```javascript
// Only process messages from your own chat ("Yo")
const myJid = sock.user?.id?.replace(/:.*@/, "@");
const isSelfChat = jid === myJid;
if (!isSelfChat) return;  // Skip messages from other chats
```

**IMPORTANT: For bots that respond to OTHER people's messages (not self-chat), remove the self-chat filter and add the target chat filter instead.**

### 2. LLM Classification (`src/llm.js`)

```javascript
async function classify(text, context = {}) {
  // Load system prompt from file — THIS IS WHAT THE USER CUSTOMIZES
  let systemPrompt = fs.readFileSync("prompts/system.txt", "utf-8");

  // Replace template variables
  for (const [key, value] of Object.entries(context)) {
    systemPrompt = systemPrompt.replaceAll(`{${key}}`, value);
  }

  const res = await fetch("https://api.groq.com/openai/v1/chat/completions", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${GROQ_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "llama-3.3-70b-versatile",
      messages: [
        { role: "system", content: systemPrompt },
        { role: "user", content: text },
      ],
      temperature: 0.1,
      max_tokens: 1024,
    }),
    signal: AbortSignal.timeout(15000),
  });

  const data = await res.json();
  let content = data.choices?.[0]?.message?.content?.trim() || "";

  // Strip markdown fences (LLM sometimes wraps in ```)
  if (content.startsWith("```")) {
    content = content.replace(/^```\w*\n?/, "").replace(/\n?```$/, "").trim();
  }

  const parsed = JSON.parse(content);
  return Array.isArray(parsed) ? parsed : [parsed];
}
```

### 3. Audio Transcription (`src/audio.js`)

```javascript
async function transcribeAudio(audioBuffer) {
  // Groq Whisper — manual multipart (no FormData dependency needed)
  const boundary = "----FormBoundary" + Date.now().toString(36);

  const header = `--${boundary}\r\nContent-Disposition: form-data; name="file"; filename="audio.ogg"\r\nContent-Type: audio/ogg\r\n\r\n`;
  const modelPart = `\r\n--${boundary}\r\nContent-Disposition: form-data; name="model"\r\n\r\nwhisper-large-v3`;
  const langPart = `\r\n--${boundary}\r\nContent-Disposition: form-data; name="language"\r\n\r\nes`;
  const tail = `\r\n--${boundary}--\r\n`;

  const body = Buffer.concat([
    Buffer.from(header), audioBuffer, Buffer.from(modelPart),
    Buffer.from(langPart), Buffer.from(tail),
  ]);

  const res = await fetch("https://api.groq.com/openai/v1/audio/transcriptions", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${GROQ_API_KEY}`,
      "Content-Type": `multipart/form-data; boundary=${boundary}`,
    },
    body,
    signal: AbortSignal.timeout(30000),
  });

  if (!res.ok) throw new Error(`Whisper error ${res.status}: ${await res.text()}`);
  return (await res.json()).text || "";
}
```

### 4. Message Flow Pattern (`src/handlers.js`)

```javascript
// State per chat
const pendingConfirmation = {};  // { jid: { items, context } }
const sentMsgIds = new Set();    // Prevent bot echo loops

async function sendMsg(sock, jid, text) {
  const sent = await sock.sendMessage(jid, { text });
  if (sent?.key?.id) {
    sentMsgIds.add(sent.key.id);
    setTimeout(() => sentMsgIds.delete(sent.key.id), 60000);
  }
}

async function handleMessage(sock, jid, text) {
  // 1. Check if there's a pending confirmation
  if (pendingConfirmation[jid]) {
    const lower = text.toLowerCase().trim();
    if (["si", "s", "yes", "1", "confirmar"].includes(lower)) {
      const pending = pendingConfirmation[jid];
      delete pendingConfirmation[jid];
      const result = await processConfirmedItems(pending.items, pending.context);
      await sendMsg(sock, jid, result);
      return;
    }
    if (["no", "n", "2", "cancelar"].includes(lower)) {
      delete pendingConfirmation[jid];
      await sendMsg(sock, jid, "Operacion cancelada.");
      return;
    }
    await sendMsg(sock, jid, "Responde SI o NO.");
    return;
  }

  // 2. Classify with LLM
  await sendMsg(sock, jid, "Procesando...");
  const items = await classify(text, { /* template vars */ });
  if (!items?.length) {
    await sendMsg(sock, jid, "No entendi. Intenta de nuevo.");
    return;
  }

  // 3. Show confirmation
  pendingConfirmation[jid] = { items, context: {} };
  const summary = buildConfirmation(items);
  await sendMsg(sock, jid, summary + "\n\nSI para confirmar, NO para cancelar.");
}
```

### 5. Offline Queue (critical for reliability)

```javascript
// After connection opens, collect messages for 8s before processing
let syncingOffline = false;
let offlineQueue = [];

// On connection open:
syncingOffline = true;
offlineQueue = [];
setTimeout(() => {
  syncingOffline = false;
  flushOfflineQueue();  // Batch-process all queued messages
}, 8000);

// In message handler:
if (syncingOffline) {
  offlineQueue.push({ jid, text });
  return;  // Don't process yet
}
```

### 6. Voice Message Handling

```javascript
// In messages.upsert handler:
let text = msg.message.conversation || msg.message.extendedTextMessage?.text || "";

// If no text, check for audio
if (!text && msg.message.audioMessage) {
  const buffer = await downloadMediaMessage(msg, "buffer", {});
  text = await transcribeAudio(buffer);
  if (!text?.trim()) continue;  // Empty transcription, skip
}
```

## package.json dependencies

```json
{
  "type": "module",
  "dependencies": {
    "@whiskeysockets/baileys": "^7.0.0-rc.9",
    "pino": "^10.3.1",
    "dotenv": "^16.4.5"
  }
}
```

**Optional dependencies:**
- `qrcode` — if you want to serve QR as image (web UI, Electron)
- `qrcode-terminal` — pretty QR in terminal
- `xlsx` — if writing to Excel files
- `express` — if you want a web endpoint to view QR or status

## .env.example

```env
# Required — Get from https://console.groq.com/keys
GROQ_API_KEY=gsk_your_key_here

# Optional
BOT_NAME=MiBot
DATA_DIR=./data
# LANGUAGE=es  # For Whisper transcription
```

## .gitignore essentials

```
node_modules/
data/whatsapp-auth/
.env
```

## prompts/system.txt template

Generate a **domain-specific** system prompt based on what the user describes. The prompt must:

1. Define the bot's role and context
2. List all possible INTENTs the bot can classify
3. Specify the JSON output format with required fields per intent
4. Include rules and edge cases

Example structure (adapt to user's domain):
```
You are a [ROLE] assistant. Your job is to interpret messages and classify them into structured intents.

POSSIBLE INTENTS:
- "INTENT_A": Description. Extract: field1, field2.
- "INTENT_B": Description. Extract: field1.
- "UNKNOWN": Cannot classify.

RESPONSE FORMAT (JSON only, no markdown):
{
  "intent": "...",
  "field1": "...",
  "field2": 0,
  "confidence": 0.95
}

RULES:
- ...
```

## When the user invokes this skill

1. **Ask what domain/use case** the bot is for (if not already specified)
2. **Generate the full project** with all files
3. **Customize `prompts/system.txt`** for their specific domain
4. **Customize `src/handlers.js`** — define what each classified intent DOES (save to DB, call API, reply, etc.)
5. **Ask if they want self-chat mode** (personal bot) or **multi-chat mode** (responds to others)
6. **Ask if they want audio support** (voice messages via Whisper)

## Key patterns to always include

- **Anti-echo**: Track `sentMsgIds` to prevent the bot from processing its own messages
- **Confirmation flow**: Classify → show summary → wait for SI/NO → execute
- **Offline queue**: 8s buffer after connection to batch-process accumulated messages
- **Auto-reconnect**: On disconnect (unless logged out), retry after 3s
- **Markdown fence stripping**: LLMs sometimes wrap JSON in ``` — always strip
- **AbortSignal.timeout**: 15s for classification, 30s for audio, 8s for external APIs
- **USD conversion** (optional): Via Criptoya API if the domain involves money

## LLM alternatives

The architecture is designed for Groq but works with any OpenAI-compatible API:

| Provider | Base URL | Model |
|----------|----------|-------|
| **Groq** (default) | `https://api.groq.com/openai/v1` | `llama-3.3-70b-versatile` |
| **OpenAI** | `https://api.openai.com/v1` | `gpt-4o-mini` |
| **OpenRouter** | `https://openrouter.ai/api/v1` | Any model |
| **Ollama** (local) | `http://localhost:11434/v1` | Any local model |

To switch, change `LLM_BASE_URL` and `LLM_MODEL` in config. The fetch call stays identical.
