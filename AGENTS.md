# AGENTS.md

## 发布（tag 驱动）

- 发版流程参照 `/Users/hainingyu/Code/docs/infra/github-actions/release-pipeline-standard.md`（2026-12-15 更新）。本项目走 Docker/GHCR 分发，文档里 PyPI / Trusted Publishing 章节不适用；tag、版本一致性、Registry 顺序这三类规则仍然适用。
- 现有入口：`.github/workflows/docker-image.yml`（`v*` tag → 构建并推送 GHCR 镜像；另有 `workflow_dispatch`）。
- `server.json` 的 `version` 必须与 tag、`package.json` 的 `version` 一致（tag 是 `vX.Y.Z`，文件里不带 `v`）。
- MCP Registry 条目（`io.github.Golden0Voyager/mimo-free-api-mcp-continued`）目前没有自动发布 workflow。手工 `mcp-publisher publish` 之前必须确认：GHCR 镜像已可拉取、`server.json` 通过 `$schema` 校验、`description` ≤ 100 字符。
- 不要把 Registry 发布和镜像构建挂成两个互不依赖的 tag 触发器（会赛跑，见规范 §4 第 3 点）。
- 版本文件：`package.json`、`server.json`。
