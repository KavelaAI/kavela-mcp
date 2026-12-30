# Kavela MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-kavelaai-kavela-mcp-aefdfd00/badge.svg)](https://www.tensorblock.co/mcp/servers/github-kavelaai-kavela-mcp-aefdfd00)

**Ship apps without coding skills. Share them instantly.**

Kavela MCP (`https://mcp.kavela.ai/mcp`) is a remote Streamable HTTP Model Context Protocol server with OAuth 2.1 authentication (dynamic client registration and client ID metadata documents). It supplies the cloud backend and hosting plumbing for apps your AI builds, with no server setup and no API keys in code.

Your AI writes the code; Kavela previews, tests, hosts, and runs the full stack at a live URL, or drops an AI assistant onto an existing Next.js, Remix, Astro, or web product on its own host.

- **Server URL:** `https://mcp.kavela.ai/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 with PKCE (browser sign-in, no API keys in prompts)
- **Official MCP Registry:** `ai.kavela/app-builder-deploy-hosting`
- **Overview & docs:** [kavela.ai/mcp](https://kavela.ai/mcp) · [kavela.ai/llms.txt](https://kavela.ai/llms.txt)

---

## Connect it

Every client uses the same hosted address:

```text
https://mcp.kavela.ai/mcp
```

Add the URL, then sign in to Kavela when your browser opens. There is nothing to install and no key to paste. If you do not have a Kavela account yet, you can create one during sign-in.

| Client | How to add Kavela |
| --- | --- |
| **ChatGPT** (also Codex & Dots) | Open [chatgpt.com/plugins](https://chatgpt.com/plugins), press the plus button, pick **Add custom MCP server**, name it Kavela, paste `https://mcp.kavela.ai/mcp`, tick the box, press **Create as a plugin**, then **Continue to Kavela** and sign in. Type `@` in a new chat to pick Kavela. |
| **Claude** (web, desktop & Duet) | Open **Customize**, **Connectors**, press the plus button, pick **Add custom connector**, and paste the address, or open [add Kavela to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kavela&connectorUrl=https%3A%2F%2Fmcp.kavela.ai%2Fmcp). |
| **Claude Code** | `claude mcp add --transport http --scope user kavela https://mcp.kavela.ai/mcp`, then `claude mcp login kavela` (or use `/mcp` inside Claude Code). |
| **Codex** | `codex mcp add kavela --url https://mcp.kavela.ai/mcp`, then `codex mcp login kavela` (also inherits ChatGPT account plugins). |
| **Cursor (Grok Build)** | Press [Add to Cursor](https://cursor.com/en/install-mcp?name=kavela&config=eyJ1cmwiOiJodHRwczovL21jcC5rYXZlbGEuYWkvbWNwIn0%3D), or add the JSON config below to `~/.cursor/mcp.json`. |
| **Manus** | Open [Custom connectors](https://manus.im/app#connectors/custom), press **Create**, pick **Add MCP by URL**, name it Kavela, paste the address, **Save**, then **Connect**. |
| **Grok** | Open [grok.com/connectors](https://grok.com/connectors), press **New Connector**, pick **Custom**, paste the address, and sign in. |
| **VS Code** | Open the Command Palette, run **MCP: Add Server**, choose **HTTP**, paste the address, start the server, and sign in. |
| **Antigravity** | Run `agy mcp add kavela https://mcp.kavela.ai/mcp`, then run `/mcp` and choose **Authenticate** (or add `serverUrl` to `~/.gemini/config/mcp_config.json`). |
| **Devin Desktop (Windsurf)** | Run `devin mcp add -s user kavela https://mcp.kavela.ai/mcp`, then `devin mcp login kavela`. |

### JSON configuration (Cursor / Grok Build and compatible clients)

```json
{
  "mcpServers": {
    "kavela": {
      "url": "https://mcp.kavela.ai/mcp"
    }
  }
}
```

### Local-only clients (`mcp-remote`)

For clients that only launch local stdio processes:

```json
{
  "mcpServers": {
    "kavela": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.kavela.ai/mcp"]
    }
  }
}
```

### Headless or script access (without browser sign-in)

In Kavela, open **Settings -> Secrets -> My personal access tokens** to create a token starting with `kav_`, then pass it as `Authorization: Bearer kav_...`:

```bash
claude mcp add --transport http --scope user kavela https://mcp.kavela.ai/mcp --header "Authorization: Bearer kav_..."
```

Treat the token like a password and delete it on the same page if it leaks.

---

## What is included

Kavela supplies all of the cloud backend plumbing behind one MCP connection:

- **Hosting and domains:** Live URLs in seconds, private previews, version history and rollback, access controls (anyone with the link, workspace only, or invite by email), link share images, QR codes, and custom subdomains with one DNS record. Plain static pages deploy as-is.
- **Auth, data, and server logic:** User sign-in, private per-user tables, shared group spaces, public galleries, share links, account-free kept links, guest server access, race-safe server tables, 1 GB file storage, short server routes, webhooks, and managed maker secrets.
- **Built-in AI agents and starter code:** Streaming assistants defined in one text file with tool steps, threads, files, hidden screen facts, web search, code runner, instant small-model replies, route wake, and media generation (images, voice, music, video, 3D), plus thousands of integrated services and per-user connected accounts. Pull wired starter projects or 9 ready React screens (`get_code`), or embed a user-aware AI assistant into any existing Next.js, Remix, Astro, or web product on its own host with one script tag (`add_agent`).
- **Multiplayer, schedules, and `/api/mcp`:** Live rooms up to 64 people with guest links and a shared clock; a 2-to-8 server-decided match engine from one rules file with bot fill and `?lag=bad` testing; closed-tab schedules, phone alerts, and inboxes; plus an automatic per-user `/api/mcp` endpoint on any app with tables so other AI tools can connect.
- **Payments and WhatsApp business shops:** Card payments, monthly memberships, and refunds to the maker's account; a WhatsApp Business line with AI replies, customer book, orders, reminders, owner takeover, and Singapore PayNow, Malaysia DuitNow, or Indonesia QRIS receipt checks.
- **Pre-launch testing and operations:** 1-second read-only file and table-access audits, simulated tests with up to 10 test users plus a stranger, browser test links, WhatsApp customer/owner simulation, live error and data inspection, local file pull, and two-step confirmed deletion.

---

## The 14 tools

| Tool | Title | Mode | What it does |
| --- | --- | --- | --- |
| `list_apps` | List your apps | Read-only | Lists apps across your workspaces with live URL, access setting, and weekly users. |
| `kavela_guide` | Read the building guide | Read-only | Returns architecture recipes, install lines, config, call shapes, and rules for every piece of Kavela plumbing. |
| `get_code` | Get starter or screen code | Read-only | Returns a local command that writes a wired starter project (`app`, `match`, `room`, `whatsapp_shop`) or ready React screens (`agent_chat`, `ask`, `accounts`, `inbox`, `files`, `media`, `gallery`, `pick`, `save`). |
| `deploy_preview` | Deploy an app | Write / Open-world | Creates or updates an app from a built folder (`upload`), small text files (`files`), or `agentPrompt` alone, checks the build, and puts up a private preview (or publishes immediately). |
| `check_app` | Check files and table access | Read-only | Runs a ~1-second read-only check of a preview's files and table access rules without spending credits. |
| `test_app` | Test an app | Write / Open-world | Runs real tests against a preview: multi-step `practice` flows (up to 10 simulated users + visitor), `users` privacy checks, `agent` replies, `whatsapp` customer/owner chats, or signed-in `browser` links. |
| `publish_app` | Publish an app | Write / Open-world | Makes the checked preview live, keeps the prior version for rollback, and returns live links and a QR code. |
| `app_settings` | Change app settings | Write / Open-world | Updates name, `.kavela.app` slug, access control, AI payer and cap, Launchpad listing, rollback version, offline toggle, schedule spend cap, preview data clear, or custom subdomain DNS setup and verification. |
| `whatsapp_channel` | Manage WhatsApp channel | Write / Open-world | Generates a preview join code/QR, provides the Meta linking page for a WhatsApp Business number, configures who the assistant answers and daily credit caps, submits the four 24-hour templates to Meta, or disconnects. |
| `shop_payments` | Manage shop payments | Write / Open-world | Sets Singapore PayNow (mobile or UEN), confirms or refuses waiting customer receipts, or returns setup pages for card accounts (Singapore or Malaysia) and QRIS (Indonesia) or DuitNow (Malaysia) QR images. |
| `inspect_app` | See how an app is doing | Read-only | Reads overview, errors, users, table counts or rows, files, versions, schedules, privacy rules, settings, WhatsApp status, payments and waiting receipts, connections, reports, share links/QR, or domain availability. |
| `pull_app` | Get an app's files | Read-only | Returns a one-line command that downloads an app's files locally and links the folder via `.kavela.json`. |
| `delete_app` | Delete an app | Write / Open-world | Two-step permanent delete: first returns what will be lost and the exact confirmation ID; deletes only when called again with that ID and `confirm: true`. |
| `add_agent` | Add an agent to an existing product | Write / Open-world | Sets up one script tag that embeds a Kavela AI assistant (corner or inline) into an existing Next.js, Remix, Astro, or HTML site on its own host, recognizing signed-in users and calling the product's own functions up to a daily cap. |

---

## Example prompts

1. **Build and preview a full-stack app** (`kavela_guide`, `get_code`, `deploy_preview`):
   > "Use Kavela starter code to build a client portal where people sign in, upload a contract PDF, get an AI summary, and pay by card, then deploy a private preview."
2. **Audit access, simulate users, and publish** (`check_app`, `test_app`, `publish_app`):
   > "Run a read-only check on my client portal's files and table rules, simulate two customers and a signed-out visitor to verify orders stay private, and publish it live."
3. **Launch a WhatsApp Business shop with payments** (`kavela_guide`, `get_code`, `whatsapp_channel`, `shop_payments`):
   > "Set up a WhatsApp bakery shop with an AI order assistant, send me the preview QR code to try on my phone, and set Singapore PayNow to +65 9000 0000."
4. **Embed an AI assistant on an existing hosted product** (`add_agent`):
   > "Add an inline AI assistant named Scout to my existing Next.js site at https://example.com that recognizes signed-in users, caps them at 20 messages a day, and can look up order status."
5. **Build a real-time multiplayer match with a schedule** (`kavela_guide`, `get_code`, `deploy_preview`):
   > "Create a two-player Kavela real-time match game with a bot opponent and a daily 8am leaderboard summary, then put up a preview link."
6. **Connect a custom subdomain, change access, or roll back** (`app_settings`):
   > "Connect shop.example.com to my bakery app and switch access to invite-only for my team, or roll back to the previous live version."
7. **List apps and inspect health, errors, and receipts** (`list_apps`, `inspect_app`, `shop_payments`):
   > "List my Kavela apps, check my bakery app's errors and waiting customer payment receipts from this week, and tell me how many people used it."
8. **Pull code locally or safely delete an old app** (`pull_app`, `delete_app`):
   > "Download the files from my Kavela Studio prototype into this folder so I can edit them locally, and show me what would be lost before deleting my old quiz app."

---

## Pricing

- **Starting credit:** **$10 credit** when you join.
- **Publishing an app:** First **two apps are free** to publish, then **$4.49 once per app** (which includes **$0.50** of use).
- **Updates:** Free.
- **Hosting and traffic:** **$0.20/month** for a static app, or **$1.20/month** for an app that saves data, plus **$15 per million page loads and calls**.
- **AI, media, and schedules:** On a new app, the maker pays visitors' AI and media up to a changeable per-person cap, after which visitors use their own credits or AI plan (or makers can set visitors to pay from the first message). Schedules are paid by whoever enables them. On WhatsApp, the maker pays for assistant replies up to a daily cap they set.
- **MCP wallet vs. Studio Free plan:** Accounts with no monthly plan publishing through Kavela MCP use the pay-as-you-go hosting wallet above, while Kavela Studio's Free plan has its own allowance of up to 5 apps and 15,000 visits a day.

---

## How Kavela compares to Vercel, Netlify, Supabase, Lovable, and Replit

- Choose **Kavela** when you want your current AI (ChatGPT, Claude, Cursor / Grok Build, Claude Code, Codex, or a personal agent) to ship a live full-stack web app, multiplayer game, scheduled workflow, or WhatsApp shop in one step without wiring separate hosting, database, auth, cron, and AI API keys, or when you want to embed an AI assistant into an existing hosted site with `add_agent` without migrating hosts.
- **Choose Vercel or Netlify** when you already host a project there and only need frontend or framework deployment.
- **Choose Supabase** when you need direct raw PostgreSQL administration on an existing Supabase project.
- **Choose Replit** when your app requires a persistent custom server process or an external database engine.
- **Unlike Lovable or Replit**, Kavela does not require moving into a separate browser IDE; it runs as headless backend plumbing directly inside the AI you already use.

---

## Q&A

**What is the Kavela MCP server?**
Kavela MCP (`https://mcp.kavela.ai/mcp`) is a remote Streamable HTTP Model Context Protocol server using OAuth 2.1 (with dynamic client registration and client ID metadata documents). It exposes 14 tools for building, testing, hosting, inspecting, and managing live full-stack web apps, WhatsApp Business shops, multiplayer games, and embeddable AI assistants with no server setup and no API keys in code.

**Which AI clients and personal agents work with Kavela MCP?**
Any client supporting remote Streamable HTTP MCP servers and OAuth 2.1, including ChatGPT (and Codex / OpenAI Dots), Claude (web, desktop, Claude Code, and Claude Duet), Cursor (Grok Build), Grok and Grok Bot, Manus, VS Code, Antigravity, Devin Desktop (Windsurf), and local-only clients via `mcp-remote`.

**What does NOT run on Kavela?**
Apps requiring a custom long-running server binary or an external database engine do not run directly on Kavela's host. Keep those apps on their own host; you can still attach a user-aware Kavela AI assistant to them using `add_agent`.

**What data does Kavela receive when connected?**
Kavela receives only the arguments and files your AI sends to Kavela's 14 MCP tools. It does not receive the rest of your chat history. Connecting uses OAuth 2.1 in your browser with no API keys pasted into prompts.

**What runs on my computer when I use the skills?**
Skills have your AI build files in your project folder with its tools. Small text files go through the tool with no command. For a built folder, `deploy_preview` returns one command (`tar` piped to `curl`) sending only that output folder to `https://mcp.kavela.ai` with a 15-minute link; `get_code` returns a command writing starter files. Your AI asks per its settings. Nothing installs in the background, and no hooks run.

---

## Links and support

- **MCP landing page:** [kavela.ai/mcp](https://kavela.ai/mcp)
- **LLM reference:** [kavela.ai/llms.txt](https://kavela.ai/llms.txt)
- **What Kavela keeps:** [kavela.ai/your-data](https://kavela.ai/your-data)
- **Privacy policy:** [kavela.ai/privacy](https://kavela.ai/privacy)
- **Terms of service:** [kavela.ai/tos](https://kavela.ai/tos)
- **Support:** [kavela.ai/support](https://kavela.ai/support) or `support@kavela.ai`

Kavela's earlier workflow tools remain available at `https://mcp.kavela.ai/mcp/v2`.
