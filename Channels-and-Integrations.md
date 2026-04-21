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

- 当前 skill 已通过 `agents.defaults.disabledSkills` 隐藏，不在日常 agent 路由里启用
- `gws` CLI 和 `~/.config/gws/` 认证目录仍保留在磁盘上，方便将来恢复启用
- 现状是“reversible disable”，不是卸载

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

### Tavily grounding（现网联网检索）

- 当前首选 grounding skill：`~/.nanobot/workspace/skills/tavily-search-with-multi-key/`
- 主密钥来源：`~/tavily.key`
- 文件格式：一行一个 key，允许空行和 `#` 注释
- 运行时会每次重新读取 `~/tavily.key`，新增 key 无需重启即可纳入轮询
- 正常 agent 使用结果 `title/url/snippet` 做 grounding，不把 provider summary 当权威来源

### Exa-Search（当前停用）

- `Exa-Search` 当前也通过 `agents.defaults.disabledSkills` 隐藏
- skill 目录和可能的 restore 来源仍保留，方便以后单独修复后恢复
- 当前 wiki 不再把它视为现网主检索路径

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
  - `/new` 先立刻开启新会话，再在后台执行 `archive -> promotion -> session_close`
  - `/new status` / `/new retry` 用于查看和重试后台 close-job
- Dream 每 2 小时运行一次，当前是 `semantic_only`，只整理 Mem0，不写 `SOUL.md` / `USER.md` / `MEMORY.md`
- 天气、新闻、一次性流水**不进**长期记忆
