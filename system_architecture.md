# System Architecture — n8n Telegram ↔ Gmail AI Workflow

> **Stack:** n8n  ·  Telegram Bot API  ·  Gmail API  ·  Google Gemini AI  
> **Pattern:** Event-driven, message-triggered automation with dual AI processing branches

---

## Data Flow Summary

```
User sends /start on Telegram
       │
       ▼
[If Node] — Not /start? → STOP
       │ /start ✓
       ▼
[Gmail] Get UNREAD thread (limit 1)
       │
       ▼
[Gmail] Fetch all thread messages
       │
       ▼
[Limit] Extract last message only
       │
       ├──────── Branch A ─────────────────────────────┐
       │                                               │
       ▼                                               │
[Gemini] Summarize email                               │
       │                                               │
       ▼                                               │
[Telegram] Send summary to user ◄──────────────────────┘
       │
       └──────── Branch B ────────────────────────────────────┐
                                                              │
                                                              ▼
                                              [Gemini] Generate reply (Markdown)
                                                              │
                                                              ▼
                                              [Convert] Markdown → HTML
                                                              │
                                                              ▼
                                              [Code] Build RFC 2822 MIME email
                                                              │
                                                              ▼
                                              [Code] Encode to Base64url
                                                              │
                                                              ▼
                                              [Gmail] Insert threaded reply
                                                              │
                                                              ▼
                                              [Telegram] "Reply sent ✓" notification
```

---

## Credentials & Scopes Required

| Service | Credential Type | Scopes |
|---------|----------------|--------|
| Telegram | Bot Token (BotFather) | — |
| Gmail | OAuth2 | `gmail.readonly`, `gmail.send`, `gmail.modify` |
| Google Gemini | API Key (Google AI Studio) | — |

---

## Key Design Decisions

- **Limit to 1 thread** — prevents runaway API calls and focuses on the single most urgent email.
- **Gemini over GPT** — native n8n Gemini integration reduces latency and avoids OpenAI rate limits.
- **RFC 2822 + Base64** — required encoding pipeline for Gmail API's `messages.send` endpoint.
- **Dual-branch architecture** — separates read (summarize) from write (reply) concerns for cleaner error handling.
- **Telegram as control plane** — gives the user a mobile-first interface without needing a separate web dashboard.

---

*Generated from n8n workflow screenshot · Architecture version 1.0*
