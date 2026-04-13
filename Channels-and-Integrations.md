# Channels and Integrations

当前机器上接入的聊天入口、外部能力和辅助工具。

---

## 聊天入口

### Telegram

- 现网走内置 `telegram` channel
- 当前已验证裸连可用，不依赖 SOCKS 代理
- 可靠投递由内置 `telegram` channel 自带的 send retry/outbox 承担
- Telegram 默认入口是内置 `telegram` channel；`codex-listener` 仍保留，但不再依赖 `telegram_planbridge`
- 旧快照可能仍带有 `telegram_planbridge` 材料，但默认 restore 已不再恢复它

### Weixin

- 现网已收敛到内置 `weixin` direct channel，由 `nanobot-gateway.service` 单进程承载
- 服务：`nanobot-gateway.service`
- 登录态：`~/.nanobot/weixin/account.json`
- legacy 迁移来源：`~/.nanobot/weixin-auth/`
- 图片入站按腾讯官方 `@tencent-weixin/openclaw-weixin` 协议（CDN 下载 + AES 解密）
- 详细排查 → [Weixin Runbook](Weixin-Runbook)

---

## 外部能力

### Google Workspace

- 通过 `gws` CLI 接入
- 范围：Gmail / Drive / Calendar
- 认证：`~/.config/gws/`

### Mastodon

- 通过 `toot` CLI + 本地 wrapper 接入
- ✅ 支持：时间线读取、通知、搜索、follow、favourite、bookmark
- ❌ 不支持：reply、私信、删除、批量运营
- 后台任务：`mastodon_daily_share`（cron），每天随机扫首页时间线 → Telegram + Weixin

### Bilibili

- 独立 workspace helper，不是聊天 channel
- 关键路径：
  - skill：`~/.nanobot/workspace/skills/bilibili-daily-share/`
  - 登录态：`~/.nanobot/bilibili-auth/`
  - venv：`~/.nanobot/venvs/bilibili-cli/`（按 lockfile 重建，固定 `httpx` backend）
- 后台任务：`bilibili_daily_share`（cron），每天随机扫首页推荐 → Telegram + Weixin
- 登录失效时只发 Telegram 提醒，24h 不重复

### Exa-Search（联网检索）

- 现网 live skill：`~/.nanobot/workspace/skills/Exa-Search/scripts/exa_search.py`
- restore 来源：`~/nanobot-workspace-skills/skills/Exa-Search/scripts/exa_search.py`
- 当前通过第三方中转池接入：`exapool.chengtx.vip`
- `EXA_API_KEY` + `EXA_BASE_URL` 通过 `/etc/default/nanobot` 注入 gateway
- 对当前这台机器，缺少 `EXA_BASE_URL` 会退回官方 Exa 端点并导致中转池 key 鉴权失败
- 如需详细内容，Exa 返回后再用 `web_fetch` 抓取

### summarize

- 通过 `@steipete/summarize`，依赖 Node 22
- 配置：`~/.summarize/config.json`
- 走 AxonHub 的 OpenAI-compatible 路径

---

## Provider / Embedding

| 项目 | 值 |
|---|---|
| 主聊天 provider | AxonHub custom |
| 默认模型 | `ollama/kimi-k2.5` |
| semantic memory embeddings | NVIDIA NIM（`~/NIM.key`） |

## 长期记忆

- `memory_add` / `memory_search` 工具可用
- 明确要求「记住 / 存长期记忆」→ 用 `memory_add`
- 明确在问「你记得吗 / 以前提过什么」→ 用 `memory_search`
- 当前是 Mem0-first：
  - 普通聊天先刷新 session scratchpad 和 promotion candidates
  - 不会把每轮聊天直接自动写进 Mem0
  - `/new` 先 archive 到 `history.jsonl`，再 promotion 到 Mem0，并写 `session_close`
- Dream 每 2 小时运行一次，当前是 `semantic_only`，只整理 Mem0，不写 `SOUL.md` / `USER.md` / `MEMORY.md`
- 天气、新闻、一次性流水**不进**长期记忆
