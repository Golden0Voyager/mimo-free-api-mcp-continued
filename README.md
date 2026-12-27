# MiMo Free API MCP 🚀 Continued (V2.6 Series Default)

[![CI](https://github.com/Golden0Voyager/mimo-free-api-mcp-continued/actions/workflows/ci.yml/badge.svg)](https://github.com/Golden0Voyager/mimo-free-api-mcp-continued/actions/workflows/ci.yml) [![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](./LICENSE) [![Node](https://img.shields.io/badge/node-22%2B-green.svg)](https://nodejs.org)

[English](./README_EN.md) | 简体中文


> 基于小米大模型（MiMo）官方网站（[mimo.mi.com/studio](https://mimo.mi.com/studio)）逆向构建的高级 OpenAI 兼容网关 + 原生 MCP 插件集成。全量默认升级至 **MiMo V2.6** 系列（`mimo-v2.6-flash` / `mimo-v2.6-pro`），支持 **Thinking (思维链) 协议** 与 **Omni (全模态) 交互**。
>
> **🎉 v1.5.0**：全量默认升级至 **MiMo V2.6** 系列（文本/搜索/视频/PDF 走 `mimo-v2.6-flash`，纯图片/多图识图自动走 `mimo-v2.6-pro`），新增搜索 URL 去重合并、域名过滤与站点/日期元数据，以及 MCP 多图对比与错误显式透传。上游 [Fu-Jie/mimo-free-api-mcp](https://github.com/Fu-Jie/mimo-free-api-mcp) 已于 2026-04 停止维护，本仓库持续跟进平台变更。

---

> [!IMPORTANT]
> **项目边界**：本仓库是社区维护的非官方派生项目，与小米公司无隶属或背书关系；"MiMo"、"Xiaomi" 等名称与商标归其权利人所有。本仓库基于 [Fu-Jie/mimo-free-api-mcp](https://github.com/Fu-Jie/mimo-free-api-mcp)（GPL-3.0）继续维护，增量代码归本仓库维护者所有并以相同许可发布。完整归属见文末「上游来源与本项目贡献」。

> [!CAUTION]
> **账号封禁风险（2026-12 实测已发生）**：小米官方已在 MiMo 网页端明确提示——**"通过 API 渠道登录并使用 MiMo" 属于未经授权的使用方式**，通过非官方途径登录或使用**可能造成账号风险**（本仓库实测出现 HTTP 461 返回「永久封禁」，且 Token 寿命仅约 **15–22 小时**）。**请勿用主账号或重要账号测试**，正式使用请迁移至 [官方 API Key](https://platform.xiaomimimo.com/console/api-keys)。详见下方 [⚠️ 账号封禁与风控风险](#-账号封禁与风控风险重要使用必读)。


## 🚀 快速接入 (60 秒上手)

**实测示例**（2026-12-12 经 `mimo.mi.com/studio` 新端点复测）：

```text
你      ：搜一下英伟达最新财报，营收和净利润各是多少？
search  ：200 · 约 6s · 18 条结果（标题 / URL / 摘要 / 来源站点 / 发布时间）
          1. 英伟达第三财季营收1158.44亿美元，净利润同比……

你      ：[发一张图表截图] 这张表里利润率是多少？
vision  ：200 · 冷图约 14s / 缓存命中约 2s（纯图片自动走 mimo-v2.6-pro）
```

**三步接入你的 AI 客户端**——先按下方「🐳 快速部署」起好服务并在 `.env` 填入 Token（宿主机端口以 docker-compose.yml 映射为准，默认 `8002`）：
Claude Code：

```bash
claude mcp add --transport http mimo http://127.0.0.1:8002/mcp --header "Authorization: Bearer 你的Token"
```

Cursor：

```json
{
  "mcpServers": {
    "mimo": {
      "url": "http://127.0.0.1:8002/mcp",
      "type": "http",
      "headers": { "Authorization": "Bearer 你的Token" }
    }
  }
}
```

Codex（`~/.codex/config.toml`）：

```toml
[mcp_servers.mimo]
url = "http://127.0.0.1:8002/mcp"
http_headers = { Authorization = "Bearer 你的Token" }
```

> 服务端 `.env` 已配置 Token 时，客户端也可省略 Authorization 头。模型自动分流：搜索/对话/视频/音频/PDF 走 `mimo-v2.6-flash`，纯图片/多图走 `mimo-v2.6-pro`（细节见下方模型矩阵）。
## 🏗️ 核心特性 (V2.5 + V2.6 Features)

1.  **V2.6 全系智能升级**: 默认对话、工具调用与搜索走 **`mimo-v2.6-flash`**，纯图片/多图识别自动走 **`mimo-v2.6-pro`**（实测复杂图文更快更细），视频/音频/PDF 自动走 **`mimo-v2.6-flash`**（稳定不超时）。
2.  **V2.5 兼容保留**: 仍可通过显式传参 `mimo-v2.5` / `mimo-v2.5-pro` 调用旧版系列。
3.  **2026-10 平台升级适配 (v1.4.0)**: 平台切换 react 协议后第一时间跟进迁移（`/open-apis/react/chat`），包括思维链独立字段、图片内容审核（audit/submit）链路与错误事件透传。
4.  **工具调用修复 (v1.4.0)**: 平台反注入过滤导致旧标记失效，本仓库改用 `[TOOL_CALL]` 标记协议，Function Calling 恢复可用（外部工具场景实测稳定）。
5.  **透明升级路由**: 保持对旧模型 ID 的兼容。`mimo-v2-flash` 与 `mimo-v2-omni` 自动路由至 `mimo-v2.6-flash`，`mimo-v2-pro` 自动路由至 `mimo-v2.6-pro`。
6.  **环境化 Token 配置**: 支持在 `.env` 中通过 `token` 环境变量（格式：`ph.uid.token`）完成一键部署。
7.  **Native MCP Server**: 集成最新 MCP 标准。赋予 Claude / Cursor 等客户端原生的 **联网搜索 (`search`)** 与 **视觉分析 (`vision`)** 能力。

---

## 🧭 架构与自动路由

```mermaid
flowchart LR
  C["AI 客户端（Claude Code / Cursor / Codex）"] -->|"MCP Streamable HTTP"| G["网关服务 :8001（宿主机映射 8002）"]
  C -->|"OpenAI 兼容 REST"| G
  G --> R{"按请求内容自动路由"}
  R -->|"搜索 / 对话 / 工具调用 / 视频 / 音频 / PDF"| F["mimo-v2.6-flash"]
  R -->|"纯图片 / 多图对比"| P["mimo-v2.6-pro"]
  F --> U["mimo.mi.com/studio open-apis/react/chat"]
  P --> U
```

**端到端实测耗时**（2026-12-12，本机经新端点，含上游思考与网络往返）：

| 能力 | 耗时区间 |
| :--- | :--- |
| 联网搜索（含来源站点与日期元数据） | 约 6–10 秒 |
| 对话（短问答） | 约 2 秒级 |
| 识图 · 冷图（首次上传 + 解析 + 内容审核重试） | 约 14 秒 |
| 识图 · 同图二次识别（媒体缓存命中） | 约 2 秒 |

> 数值为端到端实测区间，随上游负载与网络波动；搜索耗时主要由上游模型思考与检索等待决定，并非本地网关引入。

## 📊 模型矩阵 (Model Matrix)

| 模型 ID | 基座能力 | 推理思维链 (Thinking) | 核心优势 |
| :--- | :--- | :--- | :--- |
| `mimo-v2.6-flash` | **V2.6 全模态主力（默认模型）** 🚀 | 🔁 按需/原生思考 | 兼顾速度与全模态（搜索/图文/多图/PDF/视频/工具调用） |
| `mimo-v2.6-pro` | **V2.6 旗舰推理版** | ✅ 默认开启 | 万亿参数旗舰，适合高难度文本推理与图文深度分析 |
| `mimo-v2.5` | **V2.5 全模态（兼容）** | ✅ 默认开启 | 显式指定时可用，未指定则默认走 V2.6 |
| `mimo-v2.5-pro` | **V2.5 推理版（兼容）** | ✅ 默认开启 | 显式指定时可用 |
| `mimo-v2-flash` | (已下线) | — | 平台 2026-10 下线，自动路由至 `mimo-v2.6-flash` |
| `mimo-v2-omni` | (兼容 ID) | 🔁 (路由至 2.6-flash) | 兼容旧版 V2-Omni 客户端，自动升级到 V2.6 |
| `mimo-v2-pro` | (兼容 ID) | ✅ (路由至 2.6-pro) | 兼容旧版 V2-Pro 客户端，自动升级到 V2.6 |

> [!TIP]
> **使用 V2.6**：默认按能力分流（文本/工具/搜索/视频/音频/PDF 走 `mimo-v2.6-flash`，纯图片走 `mimo-v2.6-pro`）；请求中显式指定 `model` 时始终尊重用户选择。
> **MCP 工具模型配置**：可在 `.env` 中通过 `MCP_SEARCH_MODEL`（默认 `mimo-v2.6-flash`）/ `MCP_VISION_MODEL`（留空则纯图自动走 `mimo-v2.6-pro`，视频/音频/PDF 自动走 `mimo-v2.6-flash`）覆盖默认模型。
> [!WARNING]
> **工具调用 (Tool Calling)**：v1.4.0 起通过 `[TOOL_CALL]` 标记协议恢复可用（平台会在 prompt 中过滤 `<tool_call>` 字面量）。实测**外部工具**（日程创建、文件操作等客户端专属能力）触发稳定；但对联网搜索可回答的问题，模型会倾向使用平台内置搜索直接作答而非调用注入的搜索类工具，这是平台侧行为，无法在客户端禁用。

---

## 🔑 凭证配置 (Credentials)

项目支持通过环境变量或 API Header 传递凭证。

### 方式 A：一键式 .env 部署 (推荐)
在根目录创建 `.env` 文件（可参考 `.env.example`），填入从官网获取的三段式 Token：
```env
# 格式: ph.userId.mimo-mi-st_serviceToken
token=xxxxxxxx.yyyyyyyy.zzzzzzzz
```

### 方式 B：OpenAI Header 传递
直接在 API 调用时使用 Bearer Token：
```bash
Authorization: Bearer YOUR_MIMO_TOKEN
```

### 📖 新手教程：3 分钟获取 Token

> 前置要求：已注册并登录小米账号，能正常打开 [mimo.mi.com/studio](https://mimo.mi.com/studio)

1. **登录** [mimo.mi.com/studio](https://mimo.mi.com/studio)，进入对话页面。
2. **打开开发者工具**：按 `F12`（macOS 为 `⌥ + ⌘ + I`），或页面空白处右键 → **检查 / Inspect**。
3. **进入 Cookie 面板**：点击顶部 **Application**（应用）标签页 → 左侧栏展开 **Cookies** → 点击 `https://mimo.mi.com/studio`。
   > Firefox 用户：顶部标签为 **存储 / Storage** → 左侧 **Cookie**。
4. **复制三个值**：在右侧 Cookie 列表中分别找到下面三行，双击 **Value** 列复制其值：
   | Name（名称） | 说明 |
   | :--- | :--- |
   | `mimo-mi-st_ph` | 第一段（22 字符的短串） |
   | `userId` | 第二段（纯数字） |
   | `mimo-mi-st_serviceToken` | 第三段（很长的串） |
5. **按顺序拼接**：三段用英文句点 `.` 连接，得到：
   ```text
   <mimo-mi-st_ph的值>.<userId的值>.<mimo-mi-st_serviceToken的值>
   ```
6. **写入 `.env`**：将拼接结果粘贴到项目根目录 `.env` 的 `token=` 后面，然后重建容器（`docker compose up -d --force-recreate`）或重新运行 `npm start`。

<details>
<summary>🔎 Application 面板里找不到 mimo-mi-st_serviceToken？用网络面板抓一次</summary>

1. 开发者工具切到 **Network**（网络）标签页，按 `F5` 刷新页面。
2. 在请求列表中点击任意一个 `open-apis` 开头的请求。
3. 在右侧 **Request Headers**（请求标头）中找到 `Cookie:` 那一行，分别复制 `mimo-mi-st_ph=`、`userId=`、`mimo-mi-st_serviceToken=` 后面的值（每段值以 `;` 结束）。

</details>

> [!IMPORTANT]
> - **Token 寿命很短**：实测 `mimo-mi-st_serviceToken` 仅维持 **约 15–22 小时**（会话 Cookie），且**无法通过心跳续期**，也可能被风控提前作废。若调用突然报 `401 Unauthorized` 或上游返回 `461 永久封禁`，说明 token 已失效或会话被平台风控，按上述步骤重新抓取并更新 `.env`（再执行 `docker compose up -d --force-recreate`）——但重导 token **不能解除**账号风控/封禁。
> - **不要泄露 Token**：它等同你的账号会话凭证。`.env` 已被 `.gitignore` 排除，请勿提交或分享。
> - 第三段 `mimo-mi-st_serviceToken` 是 `HttpOnly` Cookie，通过 JS 的 `document.cookie` 读不到，必须在上述面板中查看。

---

## 📂 本地路径支持 (Local File Access)

如果您在 Docker 环境下运行，由于容器隔离，服务默认无法直接读取宿主机路径。

### 核心工作流 (Workflow)：
1. **多模式支持**：本项目支持 **URL**、**Base64 数据** 以及 **本地文件名**。
2. **挂载映射 (本地文件)**：若需使用本地文件，请将其存放在宿主机目录中，并在 `docker-compose.yml` 中挂载到容器的 `/app/media`：
   ```yaml
   volumes:
     - /您的宿主机路径:/app/media:ro
   ```
3. **直接访问**：挂载完成后，您只需直接告诉 AI 文件名（如：“分析一下 `test.mp4`”），系统会自动在 `/app/media` 目录中寻址。

### 💡 提问技巧 (Prompting Guide)
- **文件名 (最推荐)**: "分析这个本地视频：`demo.mp4`"
- **URL 地址**: "分析这张网上的图片：`https://example.com/cat.jpg`"
- **Base64**: 直接将 Base64 数据 URI 粘贴给 AI 即可。
- **对比分析**: "对比 `local_image.png` 和这个网页图片 `https://.../2.jpg` 的区别"

> **注意**：请确保 AI 能够通过其工具集（Tools）访问到 `vision` 工具。本项目已在工具描述中告知 AI 支持多种来源。

---

## 🤖 MCP 插件集成 (Cursor / Claude)

本项目 MCP 服务集成在 `8001` 端口下，已全面升级至 **2025 Streamable HTTP** 标准。

### 客户端配置示例：
请将以下配置添加到 `claude_desktop_config.json`：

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

### 提供的工具 (Tools)
- **`search(query, model?, max_results?, include_domains?, exclude_domains?)`**: AI 自动调用 Mimo V2.6 联网搜索，支持 URL 去重合并、来源站点与发布时间元数据输出及域名过滤。
- **`vision(query, image?, images?, model?)`**: AI 多模态分析（图像/多图对比/视频/音频/PDF，支持本地路径、Base64 或 URL）。

---

## 🐳 快速部署 (Deployment)

### 方式一：预构建镜像（免构建，推荐）

镜像发布于 GHCR，支持 amd64 / arm64 双架构，无需克隆源码和本地构建：

```bash
docker run -d --name mimo-free-api-mcp \
  --restart always \
  -p 8001:8001 \
  -e token=<你的Token> \
  ghcr.io/golden0voyager/mimo-free-api-mcp-continued:v1.5.0
```

> [!NOTE]
> - **镜像本身不包含任何凭证**：每个用户必须通过 `-e token=` 注入**自己的** Token（获取方式见上文「新手教程」），也可以改用 `-e mimo-mi-st_ph=xxx -e userId=xxx -e mimo-mi-st_serviceToken=xxx` 三段式注入。
> - Token 过期后无需重新拉镜像，重启容器换新 token 即可：`docker rm -f mimo-free-api-mcp` 后用新值重跑上面的命令。
> - 全部可用版本见[镜像发布页](https://github.com/Golden0Voyager/mimo-free-api-mcp-continued/pkgs/container/mimo-free-api-mcp-continued)；也可使用 `latest` 标签跟随主线。

### 方式二：源码构建（适合需要自定义的开发者）

```bash
# 1. 确保 .env 已配置 token
# 2. 启动容器
docker compose up -d --build
```

---

## 🤖 一键部署 Prompt（交给 AI Agent 执行）

把下面这段 Prompt 复制给任意具备**终端执行**能力（可选：浏览器控制）的 AI Agent（Cursor、Claude Code、Cline 等），它将自主完成克隆、抓取 Token、配置、构建、启动与验证的全套工作：

````text
你是 mimo-free-api-mcp 项目的自动化部署助手。请按以下阶段依次执行，每个阶段有明确的完成标准；任何一步失败，按对应排障指引处理后再重试，最多重试 2 次，仍失败则向用户报告卡点并停止。

【阶段 0：环境检查】
- 确认 git、docker、docker compose 均可用（执行 docker compose version 验证）。
- 若 Docker 不可用，改用 Node.js 路线：需要 Node.js 22+，执行 npm install 与 npm run build 替代阶段 3 的构建部分；注意裸 Node 不会自动读取 .env，启动前需将 .env 中的变量导出为环境变量（如 export $(grep -v "^#" .env | xargs)）后再 npm start。
- 确定服务端口：默认容器内 8001，宿主机映射见 docker-compose.yml（默认 127.0.0.1:8002->8001）。若端口被占用，修改 docker-compose.yml 左侧端口为空闲端口。

【阶段 1：获取代码】
- git clone https://github.com/Golden0Voyager/mimo-free-api-mcp-continued.git 并进入项目目录。
- 完成标准：README.md 与 docker-compose.yml 存在。

【阶段 2：获取凭证（关键）】
- 目标：取得域名 mimo.mi.com/studio 下【已登录】会话的三个 Cookie：mimo-mi-st_ph、userId、mimo-mi-st_serviceToken。注意 mimo-mi-st_serviceToken 是 HttpOnly Cookie。
- 路径 A（你具备浏览器控制能力，如 Playwright/CDP/浏览器扩展）：打开 https://mimo.mi.com/studio（优先复用用户已登录的浏览器会话）；若页面显示未登录，停止并请用户先在该浏览器中登录小米账号。然后用 CDP/Playwright 的 Cookie 读取接口（可读取 HttpOnly）获取上述三个 Cookie 的值。
- 路径 B（无浏览器能力）：请用户自行按项目 README 中「新手教程：3 分钟获取 Token」的步骤，从开发者工具复制三个 Cookie 值给你。
- 将三个值按 <ph>.<userId>.<mimo-mi-st_serviceToken> 拼接，写入项目根目录的 .env 文件：token=<拼接结果>（单行；.env 已被 .gitignore 排除，不要提交）。
- 安全要求：Token 等同账号会话凭证，不要在日志或对话中完整输出。
- 完成标准：.env 存在且 token= 行格式为三段式（两个英文句点分隔）。

【阶段 3：构建与启动】
- 执行 docker compose up -d --build，等待约 5 秒后执行 docker compose ps 确认容器状态为 Up。

【阶段 4：验证】
- GET http://127.0.0.1:<宿主机端口>/v1/models：返回的 data 列表应包含 mimo-v2.6-pro。
- POST http://127.0.0.1:<宿主机端口>/v1/chat/completions，请求体：{"model":"mimo-v2.6-pro","stream":false,"messages":[{"role":"user","content":"只回答ok"}]}
- 成功标准：HTTP 200 且 choices[0].message.content 非空。
- 排障：若 content 为空字符串或容器日志出现 401 → token 过期或错误，回到阶段 2 重新抓取；若连接被拒绝 → 检查端口映射与容器状态；若后端报「模型名称错误」→ 确认请求的 model ID 与 /v1/models 列表一致。

【阶段 5：收尾报告】
- 向用户报告：服务地址、/v1/models 返回的模型列表、测试对话的返回内容、以及日后 token 过期时的更新方法（重复阶段 2 后重启容器）。
- 附加：如用户需要 MCP 集成，提示 MCP 端点为 http://127.0.0.1:<宿主机端口>/mcp，需在 MCP 客户端配置 Authorization: Bearer <token>。
````

> [!TIP]
> 阶段 2 依赖**用户已登录小米账号的浏览器会话**。没有浏览器控制能力的 Agent 会在此处向你索要三个 Cookie 值——照着上文「新手教程」复制即可。

---

## ❓ 常见问题 (FAQ)

**Q：搜索/识图返回 401 或空结果？**
先看容器日志 `docker logs mimo-free-api-mcp` 中上游的真实状态码（401 为会话过期；若返回 HTTP 461 纯文本 `永久封禁`，属于平台风控封禁会话，见上方「账号封禁与风控风险」章节）。最常见原因是 Token 已过期，或三段值混搭（把新旧两次登录导出的 `mimo-mi-st_ph` 与 `mimo-mi-st_serviceToken` 拼在一起）。按「新手教程」重新导出**同一已登录会话**的三件套，拼好写入 `.env`，再执行 `docker compose up -d --force-recreate`。

**Q：`.env` 换了新 Token，为什么没生效？**
Token 在容器创建时注入，只改文件不重建容器不会生效。用 `--force-recreate` 按新 `.env` 重建即可，**不要加 `--build`**——凭证是运行时注入的，镜像本身不包含任何 Token，重新打包没有作用。

**Q：为什么搜索要等几秒、冷图识图更久？**
搜索需等上游模型思考后触发联网检索并流回结果，耗时主要由上游决定；识图冷图包含上传、解析与内容审核，新平台索引就绪存在数秒延迟（服务内置 8 次重试等待），同图二次识别走媒体缓存约 2 秒。

---
## 🔗 Glama 评分与在线测试

[![Golden0Voyager/mimo-free-api-mcp-continued MCP server](https://glama.ai/mcp/servers/Golden0Voyager/mimo-free-api-mcp-continued/badges/score.svg)](https://glama.ai/mcp/servers/Golden0Voyager/mimo-free-api-mcp-continued)

在 Glama 列表页可以：

- 浏览本服务器提供的工具（`search` / `vision`）与质量评分；
- 通过 [MCP Inspector](https://glama.ai/mcp/inspector) 在线测试工具调用（需填入你自己的 Token，本项目不内置任何凭证）。

---
## ⚠️ 账号封禁与风控风险（重要，使用必读）

以下现象均来自本仓库在 **2026 年 12 月**的真实复测与上游平台页面提示，不是理论推测。

### 1. 小米官方已明确认定非官方渠道登录属于「未经授权的使用方式」

2026-12-27 在 `mimo.mi.com/studio` 网页端点击登录时，官方弹窗原样提示：

> 尊敬的用户，我们检测到您通过 API 渠道登录并使用 MiMo，这属于未经授权的使用方式。为保障账户安全，请及时前往 MiMo 控制台 → API Keys 创建您的专属 API Key，并通过 API 方式重新接入。通过非官方途径登录或使用可能造成账号风险，请立即停止使用并迁移至官方 API。感谢理解与配合。

官方给出的合规接入路径是 **MiMo 官方开放平台的 API Key**：[https://platform.xiaomimimo.com/console/api-keys](https://platform.xiaomimimo.com/console/api-keys)（已验证可访问）。本仓库是逆向网页端 Cookie 会话的实现，**不属于**这条官方路径。

### 2. 实测到的平台风控与封禁表现

- **HTTP 461「永久封禁」**：非浏览器环境（Node/脚本）携带网页端 Cookie 调用 `react/chat` 时，上游直接返回纯文本 `永久封禁`（HTTP 461），不再只是普通 401。
- **预检通过不代表可用**：出现 461 时，用同一组 Cookie 请求 `user/mi/get`（用户信息接口）仍返回 `200 {"code":0}`。因此**仅凭用户信息接口验证 Cookie 有效，不足以判断聊天/搜索接口可用或账号未被风控**。
- **Token 实测寿命只有约 15–22 小时**：一组 12-16 签发的会话 Cookie，在 12-17 05:41 仍有效，至 12-17 12:39 已返回 401 过期（存活约 15–22 小时）。期间服务内置的每 2 小时心跳探活运行正常，但上游**从未下发续期的 Set-Cookie**——心跳只能"发现过期"，不能"续命"。
- **非官方客户端特征触发风控**：浏览器页面本身正常/可登录，而同样凭证经非浏览器请求（非浏览器 TLS/HTTP2 指纹、脚本重放）被拒，说明平台已针对非官方客户端的请求特征做区分拦截。
- **跨会话拼接与异地并发加重风险**：把不同登录时刻的三段 Cookie 混拼，或在多个 IP/设备间并发共用同一会话，容易触发风控注销会话（浏览器端 Cookie 被上游直接清除）。

### 3. 使用建议与免责边界

1. **重要业务请直接用官方 API**：本项目仅适合短期本地体验/研究，**不要用于生产环境或关键工作流**，无法保证持续可用。
2. **不要用主账号测试**：请使用可承受封禁后果的测试账号，切勿绑定了小米云服务、米家设备或资产的账号去冒险。
3. **不要试图用自动化绕过风控**：本项目不承诺通过自动抓取浏览器 Cookie 或心跳保活可以规避平台限制；任何"自动续期"逻辑在上游会话固定失效时都会失效，且频繁重放可能加重风控。
4. 继续使用即表示你已知悉并接受上述风险（见下方「免责声明」第 4 条），由此产生的**账号限制、功能封禁或永久封号后果由使用者自行承担**。

---
## ⚖️ 免责声明 (Disclaimer)

使用本项目前，请务必阅读并理解以下条款：

1. **非官方项目**：本项目与小米公司及其 MiMo 产品**无任何关联**。"MiMo" 相关名称与商标归小米所有。本项目仅通过逆向官方 Web 端接口实现，属于技术学习与研究用途。
2. **许可与用途**：本项目以 GPL-3.0 开源（见第 6 条），许可本身不禁止商业使用；但接入小米官方服务必须遵守其用户协议与所在地法律法规，由使用者自行承担账号与合规风险。
3. **服务稳定性不保证**：官方接口随时可能变更或加固，导致本项目部分或全部功能失效；作者与贡献者不承诺任何可用性与准确性。
4. **风险自担（已发生实测案例）**：上游已公开提示非官方渠道登录属于"未经授权的使用方式"并存在账号风险，本项目实测出现 HTTP 461「永久封禁」。使用本项目（包括抓取与使用 Token）产生的任何后果——包括但不限于账号被限制、风控、会话注销、永久封禁——均由使用者**自行承担**。
5. **合规义务**：使用本项目时请遵守小米 MiMo 官方用户协议及您所在地的法律法规；如官方提出要求，本项目将停止维护。
6. **许可**：本项目代码以 [GPL-3.0](./LICENSE) 协议开源；本项目不附带任何明示或默示的担保。

---

## 🙏 上游来源与本项目贡献 (Upstream & Contributions)

本项目 fork 自 [Fu-Jie/mimo-free-api-mcp](https://github.com/Fu-Jie/mimo-free-api-mcp)（v1.2.1，最后更新 2026-04-26），感谢原作者 [Fu-Jie](https://github.com/Fu-Jie) 对 MiMo 官方 Web 接口的核心逆向工程与最初实现。因上游已停止维护，而小米平台仍在持续变更，本仓库以 **mimo-free-api-mcp-continued** 的名义继续维护，并将与上游的差异保持在本文件中公开记录。

**权利与许可边界**：

- **上游原始代码**（v1.2.1 基线）的权利归上游作者 [Fu-Jie](https://github.com/Fu-Jie) 及上游贡献者，遵循 GPL-3.0；本仓库不主张该部分权利，相关版权与许可声明（见 [`LICENSE`](./LICENSE)）完整保留。
- **本仓库增量代码**（v1.3.0 起的全部改动）的权利归本仓库维护者与贡献者，同样以 GPL-3.0 发布；任何再分发必须同时保留 LICENSE、上游归属说明与相同许可，不得移除本节声明。
- **商标与官方资产**："MiMo"、"Xiaomi" 等名称、商标及小米官方网站、接口与服务端资产归小米公司所有；本项目仅作兼容性描述，不分发任何官方代码、资产或凭证，亦不暗示官方背书。
- **账号凭证**：Token 由使用者用其本人账号会话自行获取并保管；因凭证泄露或违规使用产生的后果由使用者承担（见上文免责声明第 4、5 条）。

**继承自上游**（v1.2.1，GPL-3.0）：

- MiMo 官方 Web 接口逆向与 OpenAI 兼容网关的核心实现
- 基础对话、视觉上传三步走（genUploadInfo → FDS PUT → parse）协议
- 统一 API & MCP Server 架构、Docker 部署方案

**本仓库的贡献**（v1.3.0 → 当前 `main`）：

| 版本 | 贡献 |
| :--- | :--- |
| v1.3.0 | MiMo V2.6 系列（pro / flash）支持；视觉/工具自动升配尊重显式 V2.6 请求；MCP 工具模型可经 `MCP_SEARCH_MODEL` / `MCP_VISION_MODEL` 配置；V2.6 Flash 裸 ID 路由修复 |
| v1.4.0 | 适配平台 2026-10 react 协议升级（旧端点已全面失效）：全链路迁移至 `/open-apis/react/chat`、思维链独立 `reasoningContent` 字段、图片审核（audit/submit）新链路、`error`/`sensitive_query` 事件透传、`[TOOL_CALL]` 标记协议使 Function Calling 恢复可用、已下线 `mimo-v2-flash` 自动映射 |
| v1.5.0 | 默认模型与路由全面升级至 V2.6（按媒体类型自动分流：`image` → `mimo-v2.6-pro`，`video/audio/PDF/search/tools` → `mimo-v2.6-flash`）；MCP `search` 去重合并、`siteName`/`datePublished` 元数据、域名/条数过滤及空流重试；MCP `vision` 多图 `images` 对比、审核重试、`model:md5` 缓存隔离、90s 超时及 401/下载错误显式透传；Dockerfile 固定 `node:24-alpine` |
| v1.5.0 之后（main，未发布） | 迁移至 `mimo.mi.com/studio` 新端点（`mimo-mi-st_ph` 参数与 `mimo-mi-st_*` Cookie 名，旧 aistudio 端点已退役返回 401/405）；识图审核重试窗口由 3 次×1 秒扩大到 8 次×1.5 秒，覆盖新平台索引就绪延迟 |
| 持续性 | GitHub Actions CI（tsc 硬门槛 + 构建）、GHCR 双架构预构建镜像、中英双语文档、一键部署 Prompt、免责声明与 Token 获取教程 |

> 平台协议信息（react 端点、SSE 事件结构、模型存留）均来自对官方网页客户端的实机抓包验证。
