<h1 align="center">Wapliss: hosted WhatsApp MCP server for AI assistants</h1>

<p align="center">
  <strong>Use your own WhatsApp from Claude, ChatGPT, Gemini, Perplexity, DeepSeek, GitHub Copilot, Grok, Muse, Codex, Cursor or any MCP client.</strong><br />
  Read and summarize chats and groups, and send messages, files, locations and polls, always with your confirmation.
</p>

<p align="center">
  <a href="https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=wapliss-hub">Website</a> ·
  <a href="https://wapliss.com/whatsapp-mcp?utm_source=github&utm_medium=readme&utm_campaign=wapliss-hub">WhatsApp MCP guide</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=io.github.wapliss/wapliss"><img alt="Official MCP Registry: io.github.wapliss/wapliss" src="https://img.shields.io/badge/MCP%20Registry-io.github.wapliss%2Fwapliss-0a7cff"></a>
  <a href="https://glama.ai/mcp/connectors/io.github.proteuscrypto/wapliss"><img alt="Listed on Glama" src="https://img.shields.io/badge/Glama-listed-6c47ff"></a>
  <a href="https://lobehub.com/mcp/wapliss-wapliss"><img alt="MCP Badge" src="https://lobehub.com/badge/mcp/wapliss-wapliss"></a>
  <img alt="Remote MCP server, Streamable HTTP" src="https://img.shields.io/badge/remote%20MCP-Streamable%20HTTP-25d366">
  <img alt="OAuth 2.1" src="https://img.shields.io/badge/auth-OAuth%202.1-555">
  <a href="https://wapliss.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=wapliss-hub"><img alt="Free plan" src="https://img.shields.io/badge/plan-free-brightgreen"></a>
</p>

---

## What is Wapliss?

[Wapliss](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=wapliss-hub) is a **hosted WhatsApp gateway for AI assistants**, built by [NetDigitalTech LLC](https://netdigitaltech.com/). You link your WhatsApp number once by scanning a QR code (like WhatsApp Web), authorize your assistant with OAuth, and the assistant can work with your WhatsApp through a standard [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server.

- **No server to run.** Nothing to install, no Docker, no phone left on a desk running a script.
- **Your own number.** It is your normal WhatsApp account, linked as a device.
- **Any MCP client.** One URL works with every assistant that supports remote MCP servers.
- **Free plan.** No credit card required.

## What you can do with Wapliss

- **Catch up:** summarize busy chats and groups, and see who is waiting for a reply.
- **Find things:** look up messages, addresses, files and contacts.
- **Understand media:** voice notes are transcribed and photos described.
- **Reply and send:** messages, photos, documents, audio, video, locations, contacts and polls.
- **Manage messages:** react, edit, delete, forward and mark as read.
- **Connect anywhere:** Claude, ChatGPT, Gemini, Cursor and other MCP clients, with nothing to install.

| | |
| --- | --- |
| MCP server (stable, English tool definitions) | `https://wapliss.com/mcp/v1` |
| MCP server (default) | `https://wapliss.com/mcp` |
| Transport | Streamable HTTP (MCP `2026-07-28` and `2025-11-25`) |
| Authorization | OAuth 2.1 with dynamic client registration and PKCE (S256), or a personal API key |
| Scopes | `wapliss:mcp`, `whatsapp:read`, `whatsapp:write` |
| REST API and webhooks | `https://wapliss.com/api/v1` (see [wapliss-api-examples](https://github.com/wapliss/wapliss-api-examples)) |

## Hosted vs. self-hosted WhatsApp MCP

Most WhatsApp MCP servers on GitHub are **self-hosted**: you clone a repo, install dependencies, scan a QR code in a terminal and keep that computer running. Wapliss is the **hosted** option: one URL, OAuth in the browser, nothing to keep running.

| | Self-hosted WhatsApp MCP | Wapliss (hosted) |
| --- | --- | --- |
| Setup | Clone, install, run a process, scan a QR in the terminal | Create an account, scan a QR on the web, paste one URL |
| Works with web and mobile assistants (Claude.ai, ChatGPT) | Only if you expose your own server to the internet | Yes, it is a remote MCP server |
| Uptime | Depends on your computer staying on | Managed 24/7 |
| Voice notes and photos | Usually not processed | Transcription and image descriptions |
| Cost | Free, your own hardware | Free plan; Pro for more chats and history |

For an unbiased comparison of all the options (self-hosted, hosted and the official WhatsApp Cloud API), see [whatsapp-mcp-guide](https://github.com/wapliss/whatsapp-mcp-guide).

## Quick start

1. Create a free account at [wapliss.com](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=wapliss-hub).
2. Link WhatsApp: on your phone open **WhatsApp → Settings → Linked devices → Link a device** and scan the QR code shown at [wapliss.com/app/connect](https://wapliss.com/app/connect). Use a second screen: a QR code can't be scanned by the phone that displays it.
3. Add the MCP server to your assistant (table below) and approve access in the browser.
4. Ask: *"Show me my latest WhatsApp messages."*

### Connect your assistant

| Assistant | Where to add it | Package / guide |
| --- | --- | --- |
| **Claude** (web, desktop, mobile) | Settings → Connectors → **Add custom connector** → `https://wapliss.com/mcp` | [guide](https://wapliss.com/claude) · [plugin repo](https://github.com/wapliss/whatsapp-for-claude) |
| **ChatGPT** | Plugins → Add → Custom MCP server → `https://wapliss.com/mcp`, sign in with OAuth | [guide](https://wapliss.com/chatgpt) · [plugin repo](https://github.com/wapliss/whatsapp-for-chatgpt) |
| **Gemini** | Gemini app: Customize → Connected Apps → Connectors → + Custom → `https://wapliss.com/mcp/v1`. Also Gemini CLI and Antigravity | [guide](https://wapliss.com/gemini) · [repo](https://github.com/wapliss/whatsapp-for-gemini) |
| **Perplexity** | Plugins → Add custom → Import from GitHub, or Connectors → Custom connector `https://wapliss.com/mcp/v1`. Needs a paid Perplexity plan | [guide](https://wapliss.com/perplexity) · [repo](https://github.com/wapliss/whatsapp-for-perplexity) |
| **DeepSeek** (`dsh`) | Plugin from the DeepSeek plugin index | [guide](https://wapliss.com/deepseek) · [repo](https://github.com/wapliss/whatsapp-for-deepseek) |
| **GitHub Copilot** (VS Code, CLI) | `mcp.json` with `https://wapliss.com/mcp/v1` | [guide](https://wapliss.com/copilot) · [repo](https://github.com/wapliss/whatsapp-for-copilot) |
| **Grok** | grok.com: Connectors → New Connector → Custom → `https://wapliss.com/mcp/v1`. Also Grok Build | [guide](https://wapliss.com/grok) · [repo](https://github.com/wapliss/whatsapp-for-grok) |
| **Muse** (Meta) | Ask Muse in a chat to create a custom connector for `https://wapliss.com/mcp` | [guide](https://wapliss.com/muse) · [repo](https://github.com/wapliss/whatsapp-for-muse) |
| **Codex** (OpenAI) | `codex mcp add wapliss --url https://wapliss.com/mcp`, then `codex mcp login wapliss` | [guide](https://wapliss.com/codex) |
| **Microsoft 365 Copilot** | Agents Toolkit package | [repo](https://github.com/wapliss/whatsapp-for-m365-copilot) |
| **Qwen Code** (通义千问) | `qwen mcp add --transport http wapliss https://wapliss.com/mcp/v1` | [repo (中文)](https://github.com/wapliss/whatsapp-for-qwen) |
| **Kimi Code** (Moonshot AI) | `kimi mcp add --transport http --auth oauth wapliss https://wapliss.com/mcp/v1` | [repo (中文)](https://github.com/wapliss/whatsapp-for-kimi) |
| **TRAE** (ByteDance) | Settings → MCP → Add Manually (API key) | [repo (中文)](https://github.com/wapliss/whatsapp-for-trae) |
| **CodeBuddy** (Tencent) | `codebuddy mcp add wapliss --transport http https://wapliss.com/mcp/v1` | [repo (中文)](https://github.com/wapliss/whatsapp-for-codebuddy) |
| **Cherry Studio** (DeepSeek, Qwen, Kimi, Doubao, GLM) | Settings → MCP Servers → Import from JSON | [repo (中文)](https://github.com/wapliss/whatsapp-for-cherry-studio) |
| **Cursor, Claude Code, any MCP client** | Add a remote (Streamable HTTP) server | snippets below |

### Config snippets

**Claude Code**

```bash
claude mcp add --transport http wapliss https://wapliss.com/mcp/v1
```

**Cursor** (`~/.cursor/mcp.json`) and most JSON-based clients

```json
{
  "mcpServers": {
    "wapliss": { "url": "https://wapliss.com/mcp/v1" }
  }
}
```

**VS Code / GitHub Copilot** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "wapliss": { "type": "http", "url": "https://wapliss.com/mcp/v1" }
  }
}
```

**Clients without OAuth:** create a personal API key in the Wapliss dashboard ([API section](https://wapliss.com/app/api)) and send it as `Authorization: Bearer wp_live_…`.

## Tools

22 tools: 7 read, and 15 send or act on messages.

| Area | Tools | What they do |
| --- | --- | --- |
| Chats | `get_chats`, `get_chat_history`, `get_message` | List and search conversations, read a chat or group in order, open one message (with its file: 10 per week on Free, included on Pro) |
| Latest activity | `get_last_incoming_messages`, `get_last_outgoing_messages` | What you received or sent recently, across all chats |
| Groups | `get_group` | Name, description, admins and participants |
| Send | `send_text_message`, `send_image`, `send_document`, `send_audio`, `send_video`, `send_location`, `send_contact`, `send_poll`, `forward_messages` | Text, files (public URL or base64 up to 16 MB), locations, contact cards, polls, forwards |
| Reply and manage | `reply_message`, `send_reaction`, `edit_message`, `delete_message`, `mark_read`, `set_typing` | Quote a message, react, edit your own text (15 minutes), delete your own message for everyone, mark as read, show typing |
| Account | `get_account_status` | Plan, linked number, today's usage and limits |

Every tool declares MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`). Tools that send or delete messages are marked **destructive**, so assistants can ask before using them. Results carry a `status`: `sent` (it left your WhatsApp), `failed`, or `queued` while WhatsApp has not confirmed it yet.

**Voice notes, photos and documents.** Incoming voice notes (up to 10 minutes) are transcribed, so the assistant can read them. Photos get a short description and their visible text (faces are never identified); the assistant can also open the full image. Documents (PDF and office files) come with their text, page by page. Full files are limited to 10 per week on Free and included on Pro.

## Example prompts

- "Summarize what was said today in the family group and list anything that needs an answer."
- "Read my last 20 messages with Ana and draft a reply. Show it to me before sending."
- "Who wrote to me this morning that I haven't answered?"
- "Transcribe the voice note Pedro sent me and tell me what he's asking for."
- "Send the PDF at https://example.com/quote.pdf to Laura with the caption 'Quote as promised'."
- "Create a poll in the team group: 'Meeting on Friday or Monday?'"

More than 40 ready-to-use prompts: [whatsapp-ai-prompts](https://github.com/wapliss/whatsapp-ai-prompts).

## Plans

| | Free | Pro |
| --- | --- | --- |
| Price | US$ 0, no credit card | US$ 7 per month or US$ 70 per year |
| Web dashboard | Full WhatsApp: all chats, files, sending | Same |
| Chats your AI can read | 3, chosen by you | All |
| History for the AI | Last 30 days | Full synced history |
| AI reads per day | 200 | No daily cap (120 calls per minute) |
| Messages sent by the AI or API per day | 100, to up to 3 contacts | 2,000 per number |
| New contacts per number | — | 30 per hour, 100 per day |
| Voice-note transcripts / photo descriptions per day | 100 / 5 | 500 / 300 |
| Files for the AI (photos, documents, audio) | 10 full files per week | Included |
| Extra WhatsApp numbers | — | US$ 5 per month or US$ 50 per year each |

A new contact is a person who has never written to that number. The cap protects your number from WhatsApp blocks; replies, existing chats and groups are not counted.

Details: [wapliss.com/pricing](https://wapliss.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=wapliss-hub).

## How it works

```text
Your AI assistant (Claude, ChatGPT, Gemini, Perplexity, Copilot, Cursor…)
        │  MCP over Streamable HTTP · OAuth 2.1 (DCR + PKCE) or API key
        ▼
https://wapliss.com/mcp/v1  ── Wapliss gateway (queue, limits, transcripts, files)
        │  linked-device session (like WhatsApp Web)
        ▼
WhatsApp on your phone
```

Discovery endpoints for agents and crawlers:

- MCP server card: `https://wapliss.com/.well-known/mcp/server-card.json`
- OAuth metadata: `https://wapliss.com/.well-known/oauth-authorization-server`
- Protected resource: `https://wapliss.com/.well-known/oauth-protected-resource/mcp/v1`
- LLM summary: `https://wapliss.com/llms.txt`
- OpenAPI (REST): `https://wapliss.com/openapi.json`
- Official MCP Registry name: `io.github.wapliss/wapliss`

## Security and privacy

- **Only your own account.** An assistant can reach only the WhatsApp number you linked, and only after you authorize it with OAuth. You can revoke access at any time from the dashboard.
- **Confirmation before sending.** Tools that send or delete are marked destructive; there is no bulk or unsolicited messaging (anti-spam limits apply).
- **Encrypted at rest.** Session credentials are stored encrypted (AES-256-GCM). Files sent as base64 are deleted after one hour.
- **Unlinking is yours.** Remove "Wapliss" from WhatsApp → Linked devices, or unlink from the dashboard, and access stops immediately.

More: [Security and privacy](https://wapliss.com/security) · [Privacy policy](https://wapliss.com/privacy-policy) · [Terms](https://wapliss.com/terms-of-service).

## FAQ

**Is Wapliss an official WhatsApp product?**
No. Wapliss is not affiliated with or endorsed by WhatsApp or Meta. It connects to your account the same way WhatsApp Web does, as a linked device. Use it for your own conversations, follow WhatsApp's terms, and don't use it for spam or mass messaging.

**Do I need the WhatsApp Business API?**
No. Wapliss works with a normal WhatsApp or WhatsApp Business app account. There are no Meta developer accounts, message templates or per-conversation fees.

**Does my phone need to stay online?**
No. Like WhatsApp Web, the linked device keeps working when the phone is off for a while. WhatsApp may close linked sessions after long inactivity; Wapliss emails you a one-time reconnect link if that happens.

**Can the assistant send messages without asking me?**
Assistants that respect MCP annotations ask before every send. Wapliss also enforces daily limits and blocks bulk sending.

**How is this different from self-hosted WhatsApp MCP servers?**
Self-hosted projects run on your computer and stop when it sleeps; you maintain the session and updates. Wapliss is hosted 24/7, uses OAuth so web and mobile assistants can connect, and adds voice-note transcripts, photo descriptions, files and a REST API. See the [WhatsApp MCP guide](https://github.com/wapliss/whatsapp-mcp-guide) for a neutral comparison.

**Which assistants work?**
Any client that supports remote MCP servers: Claude, ChatGPT, Gemini (app, CLI and Antigravity), Perplexity, DeepSeek, GitHub Copilot, Grok, Muse, Microsoft 365 Copilot, Qwen Code, Kimi Code, TRAE, CodeBuddy, Cherry Studio, Cursor, Claude Code, Codex and others.

## Listed in

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.wapliss/wapliss) as `io.github.wapliss/wapliss` (this repository's [`server.json`](server.json))
- [Glama MCP connectors](https://glama.ai/mcp/connectors/io.github.proteuscrypto/wapliss)
- [mcpservers.org](https://mcpservers.org/search?query=wapliss)
- [cursor.directory](https://cursor.directory/plugins/wapliss-whatsapp)
- [TensorBlock awesome-mcp-servers](https://github.com/TensorBlock/awesome-mcp-servers)
- [LobeHub MCP](https://lobehub.com/mcp?q=wapliss)

## Related repositories

| Repository | What it is |
| --- | --- |
| [whatsapp-ai-prompts](https://github.com/wapliss/whatsapp-ai-prompts) | 40+ prompts to use WhatsApp with AI assistants |
| [wapliss-api-examples](https://github.com/wapliss/wapliss-api-examples) | REST API and webhook examples (curl, Node.js, Python, n8n) |
| [whatsapp-mcp-guide](https://github.com/wapliss/whatsapp-mcp-guide) | How to connect WhatsApp to AI assistants with MCP: options, security, checklist |
| [whatsapp-for-claude](https://github.com/wapliss/whatsapp-for-claude), [whatsapp-for-chatgpt](https://github.com/wapliss/whatsapp-for-chatgpt), [whatsapp-for-gemini](https://github.com/wapliss/whatsapp-for-gemini), [whatsapp-for-perplexity](https://github.com/wapliss/whatsapp-for-perplexity), [whatsapp-for-deepseek](https://github.com/wapliss/whatsapp-for-deepseek), [whatsapp-for-copilot](https://github.com/wapliss/whatsapp-for-copilot), [whatsapp-for-grok](https://github.com/wapliss/whatsapp-for-grok), [whatsapp-for-muse](https://github.com/wapliss/whatsapp-for-muse), [whatsapp-for-m365-copilot](https://github.com/wapliss/whatsapp-for-m365-copilot) | Packages for each assistant |
| [whatsapp-for-qwen](https://github.com/wapliss/whatsapp-for-qwen), [whatsapp-for-kimi](https://github.com/wapliss/whatsapp-for-kimi), [whatsapp-for-trae](https://github.com/wapliss/whatsapp-for-trae), [whatsapp-for-codebuddy](https://github.com/wapliss/whatsapp-for-codebuddy), [whatsapp-for-cherry-studio](https://github.com/wapliss/whatsapp-for-cherry-studio) | 中文版：通义千问、Kimi、TRAE、腾讯 CodeBuddy、Cherry Studio（适合外贸团队） |

## Support

- Website: [wapliss.com](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=wapliss-hub)
- Email: commerce@wapliss.com
- Issues: [open an issue](https://github.com/wapliss/wapliss/issues) in this repository

---

Wapliss is a product of NetDigitalTech LLC (Albuquerque, New Mexico, USA). WhatsApp is a trademark of WhatsApp LLC. Wapliss is not affiliated with WhatsApp or Meta.
