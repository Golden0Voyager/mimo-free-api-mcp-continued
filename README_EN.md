# MiMo Free API MCP 🚀 Continued (V2.6 Series Default)

[![CI](https://github.com/Golden0Voyager/mimo-free-api-mcp-continued/actions/workflows/ci.yml/badge.svg)](https://github.com/Golden0Voyager/mimo-free-api-mcp-continued/actions/workflows/ci.yml) [![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](./LICENSE) [![Node](https://img.shields.io/badge/node-22%2B-green.svg)](https://nodejs.org)

English | [简体中文](./README.md)


> An advanced OpenAI-compatible gateway + native MCP plugin integration based on the reverse engineering of the official Xiaomi Large Model (MiMo) website ([mimo.mi.com/studio](https://mimo.mi.com/studio)). Now upgraded by default to the **MiMo V2.6** series (`mimo-v2.6-flash` / `mimo-v2.6-pro`), supporting the **Thinking (Chain of Thought) protocol** and **Omni (Multimodal) interaction**.
>
> **🎉 v1.5.0**: Upgraded defaults to the **MiMo V2.6** series (`mimo-v2.6-flash` for chat/search/video/PDF/tools; smart auto-routing to `mimo-v2.6-pro` for image-only vision), added search URL deduplication/metadata/domain filters, multi-image MCP `vision`, and explicit error surfacing. Upstream [Fu-Jie/mimo-free-api-mcp](https://github.com/Fu-Jie/mimo-free-api-mcp) went unmaintained in April 2026; this repository keeps tracking platform changes.

---

> [!IMPORTANT]
> **Project boundary**: This is a community-maintained, unofficial derivative project with no affiliation to or endorsement by Xiaomi. "MiMo", "Xiaomi" and related names/trademarks belong to their respective owners. This repository continues [Fu-Jie/mimo-free-api-mcp](https://github.com/Fu-Jie/mimo-free-api-mcp) (GPL-3.0); incremental code belongs to this repository's maintainers and is released under the same license. See "Upstream & Contributions" at the end for full attribution.

> [!CAUTION]
> **Account suspension risk (observed in 2026-12)**: Xiaomi's official MiMo web UI explicitly warns that **"logging in and using MiMo via API channels" is an unauthorized method of use** and that non-official login or usage **may put your account at risk**. In our own testing we hit **HTTP 461 "永久封禁" (permanent ban)** on chat calls, and session tokens lasted only **~15–22 hours**. **Do not use your primary or valuable account**; migrate to [official API Keys](https://platform.xiaomimimo.com/console/api-keys) for real use. See [⚠️ Account Suspension & Risk-Control Risks](#-account-suspension--risk-control-risks-read-before-use) below.


## 🚀 Quick Access (60-second setup)

**Live example** (measured 2026-12-12 against the new `mimo.mi.com/studio` endpoint):

```text
You     : Search the web for NVIDIA's latest earnings — revenue and net income?
search  : 200 · ~6s · 18 results (title / URL / snippet / source / date)
          1. NVIDIA Q3 revenue $115.8B, net income up …

You     : [chart screenshot] What is the profit margin in this table?
vision  : 200 · cold image ~14s / cache hit ~2s (images auto-route to mimo-v2.6-pro)
```

**Connect your AI client in three steps** — first start the service and put your token in `.env` (see "🐳 Quick Deployment" below; compose maps host port `8002` by default):

Claude Code:

```bash
claude mcp add --transport http mimo http://127.0.0.1:8002/mcp --header "Authorization: Bearer YOUR_TOKEN"
```
Cursor:

```json
{
  "mcpServers": {
    "mimo": {
      "url": "http://127.0.0.1:8002/mcp",
      "type": "http",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.mimo]
url = "http://127.0.0.1:8002/mcp"
http_headers = { Authorization = "Bearer YOUR_TOKEN" }
```

> If the server already holds a token in `.env`, clients may omit the Authorization header. Auto-routing: search / chat / video / audio / PDF → `mimo-v2.6-flash`; images / multi-image → `mimo-v2.6-pro` (see the Model Matrix below).

## 🏗️ Core Features (V2.5 + V2.6 Features)

1.  **V2.6 Smart Default Upgrade**: Default chat, tool calling, and search route to **`mimo-v2.6-flash`**; pure single/multi-image vision auto-routes to **`mimo-v2.6-pro`** (faster and deeper on complex OCR/charts/UI/code), while video/audio/PDF stay on **`mimo-v2.6-flash`** for reliable completion.
2.  **V2.5 Compatibility**: Explicit requests for `mimo-v2.5` / `mimo-v2.5-pro` remain supported.
3.  **2026-10 Platform Upgrade Adaptation (v1.4.0)**: First-in-time migration after the platform switched to the react protocol (`/open-apis/react/chat`), including the standalone reasoning field, the new image moderation (audit/submit) pipeline, and error event passthrough.
4.  **Tool Calling Fixed (v1.4.0)**: The platform's anti-injection filter broke the old marker; this repo switched to a `[TOOL_CALL]` marker protocol and Function Calling works again (verified stable for external tools).
5.  **Transparent Upgrade Routing**: Maintains compatibility with legacy model IDs. Requests for `mimo-v2-flash` and `mimo-v2-omni` auto-route to `mimo-v2.6-flash`, and `mimo-v2-pro` routes to `mimo-v2.6-pro`.
6.  **Environmental Token Configuration**: Supports one-click deployment via the `token` environment variable (format: `ph.uid.token`) in `.env`.
7.  **Native MCP Server**: Integrated with the latest MCP standards. Empowers clients like Claude and Cursor with native **web search (`search`)** and **visual analysis (`vision`)** capabilities.

---

## 🧭 Architecture & Auto-Routing

```mermaid
flowchart LR
  C["AI client (Claude Code / Cursor / Codex)"] -->|"MCP Streamable HTTP"| G["Gateway :8001 (host-mapped to 8002)"]
  C -->|"OpenAI-compatible REST"| G
  G --> R{"Auto-routed by request content"}
  R -->|"Search / chat / tool calls / video / audio / PDF"| F["mimo-v2.6-flash"]
  R -->|"Images / multi-image comparison"| P["mimo-v2.6-pro"]
  F --> U["mimo.mi.com/studio open-apis/react/chat"]
  P --> U
```

**Measured end-to-end latency** (2026-12-12, local machine via the new endpoint, including upstream reasoning and network):

| Capability | Latency range |
| :--- | :--- |
| Web search (with source/date metadata) | ~6–10 s |
| Chat (short Q&A) | ~2 s |
| Vision · cold image (first upload + parse + audit retries) | ~14 s |
| Vision · repeat image (media-cache hit) | ~2 s |

> Figures are measured end-to-end ranges that vary with upstream load and network; search latency is dominated by upstream reasoning and retrieval waits, not by this gateway.

## 📊 Model Matrix

| Model ID | Base Capability | Thinking (Reasoning) | Core Advantages |
| :--- | :--- | :--- | :--- |
| `mimo-v2.6-flash` | **V2.6 Multimodal Workhorse (Default)** 🚀 | 🔁 On-demand/Native | Fast and verified across search, images, multi-image, PDF, video, and tool calling |
| `mimo-v2.6-pro` | **V2.6 Flagship Reasoning** | ✅ Enabled by default | Trillion-parameter flagship for heavy text reasoning and image analysis |
| `mimo-v2.5` | **V2.5 Multimodal (Legacy)** | ✅ Enabled by default | Still supported when explicitly requested |
| `mimo-v2.5-pro` | **V2.5 Inference (Legacy)** | ✅ Enabled by default | Still supported when explicitly requested |
| `mimo-v2-flash` | (Retired) | — | Retired by the platform in 2026-10; auto-routed to `mimo-v2.6-flash` |
| `mimo-v2-omni` | (Compatibility ID) | 🔁 (Routed to 2.6-flash) | Compatible with legacy V2-Omni clients, upgraded to V2.6 |
| `mimo-v2-pro` | (Compatibility ID) | ✅ (Routed to 2.6-pro) | Compatible with legacy V2-Pro clients, upgraded to V2.6 |

> [!TIP]
> **Using V2.6**: Defaults route by workload (`mimo-v2.6-flash` for text/tools/search/video/audio/PDF; `mimo-v2.6-pro` for image-only vision); explicit `model` values are always respected.
> **MCP Tool Model Configuration**: Set `MCP_SEARCH_MODEL` (default `mimo-v2.6-flash`) / `MCP_VISION_MODEL` (when unset, images auto-route to `mimo-v2.6-pro` and video/audio/PDF to `mimo-v2.6-flash`) in `.env` to override.
> [!WARNING]
> **Tool Calling**: As of v1.4.0, Function Calling works again via the `[TOOL_CALL]` marker protocol (the platform filters the literal `<tool_call>` out of prompts). Verified stable for **external tools** (calendar creation, file operations and other client-only capabilities); however, for questions answerable via web search, the model prefers the platform's built-in search and answers directly instead of calling injected search tools — platform-side behavior that cannot be disabled client-side.

---

## 🔑 Credential Configuration

The project supports passing credentials via environment variables or API headers.

### Method A: One-click .env Deployment (Recommended)
Create a `.env` file in the root directory (refer to `.env.example`) and fill in the three-part Token obtained from the official website:
```env
# Format: ph.userId.mimo-mi-st_serviceToken
token=xxxxxxxx.yyyyyyyy.zzzzzzzz
```

### Method B: OpenAI Header Transmission
Use the Bearer Token directly during API calls:
```bash
Authorization: Bearer YOUR_MIMO_TOKEN
```

### 📖 Beginner's Guide: Get a Token in 3 Minutes

> Prerequisite: registered Xiaomi account, and [mimo.mi.com/studio](https://mimo.mi.com/studio) opens normally.

1. **Log in** to [mimo.mi.com/studio](https://mimo.mi.com/studio).
2. **Open DevTools**: press `F12` (macOS: `⌥ + ⌘ + I`), or right-click the page → **Inspect**.
3. **Open the Cookies panel**: click the **Application** tab → expand **Cookies** in the sidebar → click `https://mimo.mi.com/studio`.
   > Firefox: the tab is **Storage** → **Cookies** in the sidebar.
4. **Copy three values** — find these rows in the cookie list and double-click the **Value** column to copy:
   | Name | Description |
   | :--- | :--- |
   | `mimo-mi-st_ph` | Part 1 (22-character short string) |
   | `userId` | Part 2 (plain digits) |
   | `mimo-mi-st_serviceToken` | Part 3 (very long string) |
5. **Join them** with dots in order:
   ```text
   <mimo-mi-st_ph>.<userId>.<mimo-mi-st_serviceToken>
   ```
6. **Write to `.env`**: paste the joined string after `token=` in the project's `.env`, then recreate the container (`docker compose up -d --force-recreate`) or `npm start`.

<details>
<summary>🔎 Can't find mimo-mi-st_serviceToken in the Application panel? Grab it from the Network panel</summary>

1. Switch DevTools to the **Network** tab and press `F5` to reload.
2. Click any request starting with `open-apis`.
3. In **Request Headers**, find the `Cookie:` line and copy the values after `mimo-mi-st_ph=`, `userId=`, and `mimo-mi-st_serviceToken=` (each value ends at the next `;`).

</details>

> [!IMPORTANT]
> - **Tokens have a short lifetime**: in our measurements `mimo-mi-st_serviceToken` lasted only **~15–22 hours** (it is a session cookie), **cannot be renewed by heartbeats**, and can be invalidated early by risk control. If calls suddenly fail with `401 Unauthorized` or the upstream returns `461 永久封禁`, the token is expired or the session has been risk-flagged. Re-capture and update `.env` (then run `docker compose up -d --force-recreate`) — note that **re-importing a token does not lift** an account restriction or ban.
> - **Never share your Token**: it is equivalent to your account session. `.env` is excluded by `.gitignore`; do not commit or share it.
> - The third part, `mimo-mi-st_serviceToken`, is an `HttpOnly` cookie — invisible to `document.cookie`; use the panels above.

---

## 📂 Local File Support (Docker Mode)

When running in Docker, the service cannot access host files by default due to container isolation.

### Core Workflow:
1. **Multi-Mode Support**: This project supports **URLs**, **Base64 Data**, and **Local Filenames**.
2. **Mount & Map (Local)**: To use local files, place them in a host directory and map it to `/app/media` in your `docker-compose.yml`:
   ```yaml
   volumes:
     - /your/host/path:/app/media:ro
   ```
3. **Simple Access**: Once mounted, just tell the AI the filename (e.g., "Analyze `test.mp4`"). The system will automatically look in `/app/media`.

### 💡 Usage Tips & Prompting Guide
- **Filename (Recommended)**: "Analyze this local video: `demo.mp4`"
- **URL Address**: "Check this online image: `https://example.com/cat.jpg`"
- **Base64**: Simply paste the Base64 Data URI to the AI.
- **Comparison**: "Compare `local_image.png` with this web image `https://.../2.jpg`"

> **Note**: Ensure the AI has access to the `vision` tool. This project informs the AI in the tool schema about these multiple sources.

---

## 🤖 MCP Plugin Integration (Cursor / Claude)

The MCP service in this project is integrated on port `8001` and has been fully upgraded to the **2025 Streamable HTTP** standard.

### Client Configuration Example:
Please add the following configuration to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "mimo": {
      "url": "http://localhost:8001/mcp",
      "type": "http",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### Provided Tools
- **`search(query, model?, max_results?, include_domains?, exclude_domains?)`**: AI automatically calls MiMo V2.6 web search with URL deduplication, `siteName`/`datePublished` metadata, and optional domain filters.
- **`vision(query, image?, images?, model?)`**: AI multimodal analysis (single image, multi-image comparison, video, audio, PDF via URL, Base64, or `/app/media`).

---

## 🐳 Quick Deployment

### Option 1: Prebuilt image (no build, recommended)

Images are published on GHCR for both amd64 and arm64 — no need to clone or build locally:

```bash
docker run -d --name mimo-free-api-mcp \
  --restart always \
  -p 8001:8001 \
  -e token=<your-token> \
  ghcr.io/golden0voyager/mimo-free-api-mcp-continued:v1.5.0
```

> [!NOTE]
> - **The image contains no credentials**: every user must inject **their own** token via `-e token=` (see the "Beginner's Guide" above), or the split form `-e mimo-mi-st_ph=xxx -e userId=xxx -e mimo-mi-st_serviceToken=xxx`.
> - When the token expires there is no need to re-pull the image — just remove and re-run with a fresh token: `docker rm -f mimo-free-api-mcp`.
> - See all published versions on the [package page](https://github.com/Golden0Voyager/mimo-free-api-mcp-continued/pkgs/container/mimo-free-api-mcp-continued); a `latest` tag tracks the mainline.

### Option 2: Build from source (for customization)

```bash
# 1. Ensure .env is configured with the token
# 2. Start the container
docker compose up -d --build
```

---

## 🤖 One-shot Deployment Prompt (for AI Agents)

Copy the prompt below to any AI Agent with **terminal execution** (optionally browser control) — Cursor, Claude Code, Cline, etc. It will autonomously complete the full flow: clone, token capture, configuration, build, startup, and verification:

````text
You are the automated deployment assistant for the mimo-free-api-mcp project. Execute the following phases in order; each phase has explicit completion criteria. On failure, follow the troubleshooting note and retry (max 2 attempts), then report the blocker to the user and stop.

[Phase 0: Environment check]
- Verify git, docker, and docker compose are available (run docker compose version).
- If Docker is unavailable, fall back to Node.js: requires Node.js 22+; run npm install and npm run build for the Phase 3 build step. Note bare Node does NOT auto-load .env — export its variables (e.g. export $(grep -v "^#" .env | xargs)) before npm start.
- Service port: container listens on 8001; host mapping is in docker-compose.yml (default 127.0.0.1:8002->8001). If the port is taken, change the left-side port to a free one.

[Phase 1: Get the code]
- git clone https://github.com/Golden0Voyager/mimo-free-api-mcp-continued.git and cd into it.
- Completion criteria: README.md and docker-compose.yml exist.

[Phase 2: Obtain credentials (critical)]
- Goal: get three cookies of a LOGGED-IN session for domain mimo.mi.com/studio: mimo-mi-st_ph, userId, mimo-mi-st_serviceToken. Note mimo-mi-st_serviceToken is an HttpOnly cookie.
- Path A (you have browser control, e.g. Playwright/CDP/browser extension): open https://mimo.mi.com/studio (prefer reusing the user's logged-in browser session); if the page shows logged-out, stop and ask the user to sign in with their Xiaomi account in that browser first. Then read the three cookie values via the CDP/Playwright cookie API (which can read HttpOnly).
- Path B (no browser control): ask the user to follow the "Beginner's Guide: Get a Token in 3 Minutes" section of the README and paste the three cookie values to you.
- Join the values as <ph>.<userId>.<mimo-mi-st_serviceToken> and write them into .env in the project root: token=<joined> (single line; .env is git-ignored, do not commit it).
- Security: the token is equivalent to the user's account session; never print it fully in logs or chat.
- Completion criteria: .env exists with a token= line in three-part format (two dot separators).

[Phase 3: Build and start]
- Run docker compose up -d --build, wait ~5s, then docker compose ps must show the container Up.

[Phase 4: Verify]
- GET http://127.0.0.1:<host-port>/v1/models — the returned data list must contain mimo-v2.6-pro.
- POST http://127.0.0.1:<host-port>/v1/chat/completions with body: {"model":"mimo-v2.6-pro","stream":false,"messages":[{"role":"user","content":"reply ok only"}]}
- Success criteria: HTTP 200 and non-empty choices[0].message.content.
- Troubleshooting: empty content or 401 in container logs → token expired or wrong, return to Phase 2; connection refused → check port mapping and container status; backend replies "model name error" → make sure the requested model ID matches /v1/models.

[Phase 5: Report]
- Report to the user: service URL, model list from /v1/models, the test reply content, and how to refresh the token when it expires (repeat Phase 2, then restart the container).
- Bonus: if the user wants MCP integration, the MCP endpoint is http://127.0.0.1:<host-port>/mcp with header Authorization: Bearer <token>.
````

> [!TIP]
> Phase 2 depends on **the user's logged-in Xiaomi browser session**. Agents without browser control will ask you for the three cookie values here — follow the "Beginner's Guide" above to copy them.

---

## ❓ FAQ

**Q: Search/vision returns 401 or empty results?**
Check the container log (`docker logs mimo-free-api-mcp`) for the real upstream status code (401 means session expired; an HTTP 461 plain-text `永久封禁` response means upstream risk control flagged the session — see "Account Suspension & Risk-Control Risks" above). The most common causes are an expired token, or a token mixing segments from two different logins (e.g. `mimo-mi-st_ph` from one session and `mimo-mi-st_serviceToken` from another). Re-export all three cookies from the **same logged-in session** per the Token tutorial, reassemble `.env`, then run `docker compose up -d --force-recreate`.

**Q: I updated the token in `.env` but nothing changed?**
The token is injected when the container is created; editing the file alone does nothing. Recreate with `--force-recreate` so the new `.env` takes effect — do **not** add `--build`: credentials are runtime-injected and the image contains no token, so rebuilding changes nothing.

**Q: Why does search take seconds, and cold vision even longer?**
Search waits for the upstream model to finish reasoning, trigger web retrieval, and stream results back — the delay is upstream. Cold vision uploads, parses, and safety-audits the file; the new platform needs a few seconds before indexing is ready (the service retries the audit 8 times), while repeat images hit the media cache in ~2 s.

---
## 🔗 Glama Score & Online Testing

[![Golden0Voyager/mimo-free-api-mcp-continued MCP server](https://glama.ai/mcp/servers/Golden0Voyager/mimo-free-api-mcp-continued/badges/score.svg)](https://glama.ai/mcp/servers/Golden0Voyager/mimo-free-api-mcp-continued)

On the Glama listing page you can:

- browse the tools this server provides (`search` / `vision`) and its quality score;
- test tool calls online via the [MCP Inspector](https://glama.ai/mcp/inspector) (bring your own token; no credentials are bundled with this project).

---
## ⚠️ Account Suspension & Risk-Control Risks (Read Before Use)

Everything below comes from real tests of this repository and official platform notices observed in **December 2026** — not speculation.

### 1. Xiaomi explicitly classifies non-official login as an unauthorized method

On 2026-12-27, clicking sign-in on the `mimo.mi.com/studio` web page triggered this official notice (original Chinese text shown verbatim to users):

> 尊敬的用户，我们检测到您通过 API 渠道登录并使用 MiMo，这属于未经授权的使用方式。为保障账户安全，请及时前往 MiMo 控制台 → API Keys 创建您的专属 API Key，并通过 API 方式重新接入。通过非官方途径登录或使用可能造成账号风险，请立即停止使用并迁移至官方 API。感谢理解与配合。

Translation: *We detected that you are logging in to and using MiMo via API channels, which is an unauthorized method of use. For account security, please go to the MiMo Console → API Keys to create your own API Key and reconnect via the API. Logging in or using MiMo through unofficial channels may cause account risk. Please stop immediately and migrate to the official API.*

Xiaomi's official integration path is **MiMo Open Platform API Keys**: [https://platform.xiaomimimo.com/console/api-keys](https://platform.xiaomimimo.com/console/api-keys) (verified reachable). This repository reuses reverse-engineered web-session cookies and is **not** part of that official path.

### 2. Observed risk-control and ban behavior

- **HTTP 461 "永久封禁" (permanent ban)**: non-browser clients (Node / scripts) calling `react/chat` with web cookies received a plain-text response `永久封禁` with status **HTTP 461**, rather than a normal JSON 401.
- **A passing cookie pre-check does not mean usable**: at the exact time `react/chat` returned 461, the same cookie still returned `200 {"code":0}` from `user/mi/get` (the user-info endpoint). **Validating cookies via the user-info endpoint is therefore insufficient to conclude that chat/search works or that the session is not risk-flagged.**
- **Measured token lifetime is only ~15–22 hours**: a session cookie set issued on 12-16 was still valid at 12-17 05:41 and returned 401 (expired) by 12-17 12:39 (surviving ~15–22 hours). The built-in heartbeat probed it every 2 hours and never received a renewing `Set-Cookie` header from upstream — heartbeats can *detect* expiry, not *extend* a session.
- **Non-browser client fingerprinting**: the same credentials were rejected via script/Node requests while browser access behaved differently, indicating upstream inspection of non-browser request fingerprints (e.g., TLS/HTTP2 and client patterns).
- **Cross-session mixing and multi-IP concurrency increase risk**: assembling cookie segments from different logins, or sharing one session across different IPs/devices concurrently, easily triggers upstream session revocation (cookies in the browser get cleared by the server).

### 3. Recommendations & liability

1. **Use the official API for anything that matters**: treat this project only as a short-term local experiment; **do not run production or mission-critical workflows on it**.
2. **Never test with your primary account**: use a disposable test account whose loss you can afford, and never an account tied to Xiaomi Cloud, Mi Home devices, or other assets.
3. **Do not rely on automation to evade risk control**: this project does not promise that automated cookie extraction or heartbeat keep-alive can bypass platform restrictions. Automatic renewal logic fails once upstream enforces fixed session expiry, and frequent replay can itself aggravate risk scoring.
4. Continuing to use this project means you accept these risks (see Disclaimer item 4 below); any **account restriction, feature ban, or permanent suspension is solely at your own risk**.

---
## ⚖️ Disclaimer

Please read and understand the following terms before using this project:

1. **Not an official project**: This project has **no affiliation** with Xiaomi Inc. or its MiMo products. The "MiMo" name and trademarks belong to Xiaomi. It is implemented by reverse-engineering the official web interface, for technical learning and research purposes only.
2. **License & use**: This project is licensed under GPL-3.0 (see item 6), which itself permits commercial use; however, connecting to Xiaomi's official services requires compliance with its user agreement and applicable laws, and account/compliance risks are borne by the user.
3. **No stability guarantee**: The official interface may change or be hardened at any time, breaking part or all of this project's functionality; the author and contributors make no promises regarding availability or accuracy.
4. **Use at your own risk (bans observed in testing)**: Upstream publicly states that non-official login is an "unauthorized method of use" carrying account risk, and we observed HTTP 461 "永久封禁" (permanent ban) ourselves. Any consequences of using this project (including capturing and using Tokens) — including but not limited to account restrictions, risk control, session revocation, or permanent bans — are **borne by the user**.
5. **Compliance**: Please comply with the official Xiaomi MiMo user agreement and applicable laws and regulations; upon official request, this project will cease maintenance.
6. **License**: The code is open-sourced under [GPL-3.0](./LICENSE); the project comes with no warranty, express or implied.

---

## 🙏 Upstream & Contributions

This project is forked from [Fu-Jie/mimo-free-api-mcp](https://github.com/Fu-Jie/mimo-free-api-mcp) (v1.2.1, last updated 2026-04-26) — credits to the original author [Fu-Jie](https://github.com/Fu-Jie) for the core reverse engineering of the MiMo web interface and the initial implementation. Since upstream is no longer maintained while the Xiaomi platform keeps evolving, this repository continues maintenance under the name **mimo-free-api-mcp-continued** and keeps its divergence from upstream documented here.

**Rights & license boundary**:

- **Upstream original code** (the v1.2.1 baseline) belongs to the upstream author [Fu-Jie](https://github.com/Fu-Jie) and upstream contributors under GPL-3.0; this repository claims no rights over that portion, and the relevant copyright and license notices (see [`LICENSE`](./LICENSE)) are preserved in full.
- **This repository's incremental code** (all changes since v1.3.0) belongs to this repository's maintainers and contributors, also released under GPL-3.0; any redistribution must retain the LICENSE, the upstream attribution, and the same license, and must not remove this section.
- **Trademarks & official assets**: "MiMo", "Xiaomi" and related names/trademarks, as well as Xiaomi's official website, interfaces, and server-side assets, belong to Xiaomi. This project uses them descriptively for compatibility only, distributes no official code, assets, or credentials, and implies no official endorsement.
- **Account credentials**: Tokens are obtained and kept by users from their own account sessions; consequences of leaked credentials or non-compliant use are borne by the user (see Disclaimer items 4–5 above).

**Inherited from upstream** (v1.2.1, GPL-3.0):

- Core reverse-engineered MiMo web interface and OpenAI-compatible gateway
- Base dialogue and the three-step media upload protocol (genUploadInfo → FDS PUT → parse)
- Unified API & MCP Server architecture and the Docker deployment scheme

**This repository's contributions** (v1.3.0 → current `main`):

| Version | Contribution |
| :--- | :--- |
| v1.3.0 | MiMo V2.6 series (pro / flash) support; vision/tools auto-upgrade respects explicitly requested V2.6; MCP tool models configurable via `MCP_SEARCH_MODEL` / `MCP_VISION_MODEL`; bare-ID routing fix for V2.6 Flash |
| v1.4.0 | Adaptation to the platform's 2026-10 react protocol upgrade (old endpoint fully retired): full migration to `/open-apis/react/chat`, standalone `reasoningContent` field, new image moderation (audit/submit) pipeline, `error`/`sensitive_query` passthrough, `[TOOL_CALL]` marker protocol restoring Function Calling, auto-mapping of the retired `mimo-v2-flash` |
| v1.5.0 | Upgraded defaults to V2.6 with workload routing (image-only vision → `mimo-v2.6-pro`; video/audio/PDF/search/tools → `mimo-v2.6-flash`); search URL dedup/merge, `siteName`/`datePublished` metadata, domain/limit filters & retry; multi-image `images` vision, audit retry, `model:md5`-scoped `mediaCache`, 90s timeout & explicit error surfacing (`isError: true`); pinned `Dockerfile` to `node:24-alpine` |
| Post-v1.5.0 (main, unreleased) | Migrated to the new `mimo.mi.com/studio` endpoint (`mimo-mi-st_ph` parameter and `mimo-mi-st_*` cookie names; the old aistudio endpoint now returns 401/405); extended the image audit retry window from 3×1s to 8×1.5s for the new platform's indexing delay |
| Ongoing | GitHub Actions CI (hard tsc gate + build), GHCR multi-arch prebuilt images, bilingual docs, one-shot deployment prompt, disclaimer and token guide |

> Platform protocol details (react endpoint, SSE event structure, model availability) were verified against live captures of the official web client.
