# AI 运维 Wiki

这套文档记录当前生产机 OCI `161.33.158.89`（运行用户 `ubuntu`，home `/home/ubuntu`）上的 AI 运行面、恢复入口和日常运维做法。
面向**接手机器的人**，不面向开发演示，也不保存任何 secret 真值。

---

## 你现在要做什么？

| 场景 | 去看 |
|---|---|
| 🆕 拿到一台干净机器，要从零恢复 | → [Quick Start](Quick-Start) §1-§3 |
| 🔍 机器已在跑，想确认健康状态 | → [Quick Start](Quick-Start) §4-§5 |
| 🔧 要重启某个服务或补发天气 | → [Quick Start](Quick-Start) §6 |
| 🗺️ 想了解所有服务和仓库的关系 | → [Service Map](Service-Map) |
| 🔑 想知道配置文件和密钥在哪 | → [Config and Secrets](Config-and-Secrets) |
| 📲 想了解各渠道和外部能力的接入方式 | → [Channels and Integrations](Channels-and-Integrations) |
| 💾 想了解快照覆盖面和恢复语义 | → [Backup and Restore](Backup-and-Restore) |
| ⬆️ 要升级 nanobot、换模型或回滚 | → [Upgrade and Rollback](Upgrade-and-Rollback) |
| 📱 专门排查微信问题 | → [Weixin Runbook](Weixin-Runbook) |

## 当前现网一句话

- **主程序**：nanobot（`/opt/ai-stack/nanobot`）
- **聊天入口**：Telegram 内置 `telegram` channel + Weixin 内置 `weixin` direct channel
- **默认模型**：`ollama/kimi-k2.5`，走 AxonHub custom provider
- **记忆策略**：Mem0-first；普通聊天走 session scratchpad + promotion candidates；`/new` 前台立刻开新会话、后台 close-job finalize；Dream 每 2 小时以 `semantic_only` 模式整理 mem0
- **联网 grounding**：当前优先 Tavily；`google-workspace` 和 `Exa-Search` 默认隐藏但保留在磁盘上
- **定时任务**：每日 06:30 天气摘要（双发）、08:00-20:00 随机社交分享（Mastodon + Bilibili）
- **灾备基线**：私有仓 `jacob-sheng/nanobot-workspace-skills`

## 维护边界

- 文档只记路径、恢复语义和排障入口，**不记任何 key/token 真值**
- Weixin 现网已收敛到内置 `weixin` direct channel，由 `nanobot-gateway.service` 单进程承载
- `~/.nanobot/weixin/account.json` 是正式运行真相面；`~/.nanobot/weixin-auth/` 仅保留作 legacy 迁移来源
- 正式恢复基线是私有仓，不是本 wiki
