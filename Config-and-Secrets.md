# Config and Secrets

本页只记录**路径、用途和恢复语义**，不记录任何 secret 真值。

---

## 主要配置文件

| 文件 | 用途 |
|---|---|
| `~/.nanobot/config.json` | 主聊天配置：provider、模型、channels、memory |
| `~/.nanobot/workspace/cron/jobs.json` | nanobot 内置 cron 注册（社交分享等） |
| `~/.summarize/config.json` | summarize CLI 模型和网关配置 |

## 认证 / 状态目录

| 路径 | 内容 | 恢复后注意 |
|---|---|---|
| `~/.nanobot/weixin/account.json` | 微信 direct 登录态、`get_updates_buf`、`context_tokens`、`typing_tickets` | token 过期需重新扫码 |
| `~/.nanobot/weixin-auth/` | legacy bridge 时代登录态，仅作迁移来源/短期回滚材料 | 正式恢复后不再作为主状态目录 |
| `~/.nanobot/bilibili-auth/` | Bilibili cookie | 过期后自动任务会发 Telegram 提醒 |
| `~/.config/gws/` | Google Workspace CLI 认证 | token 过期需按 CLI 提示重新授权 |
| `~/.config/toot/` | Mastodon CLI 认证 | token 过期需重新授权 |

## Secret 文件

| 路径 | 用途 |
|---|---|
| `~/axonhub.key` | AxonHub API key |
| `~/NIM.key` | NVIDIA NIM embeddings key |
| `/etc/default/nanobot` | systemd 运行时环境变量：`EXA_API_KEY` + `EXA_BASE_URL`（当前 Exa 中转池组合） |
| `/usr/local/etc/xray/client-telegram.json` | Xray 回滚配置（非主链路） |

## 运行时与数据路径

| 路径 | 内容 |
|---|---|
| `~/.nanobot/workspace/` | prompts、skills、sessions、daily digest 服务脚本 |
| `~/.nanobot/workspace/skills/Exa-Search/` | 现网 live Exa skill |
| `~/.nanobot/workspace/sessions/` | 各聊天会话历史 JSONL |
| `~/.nanobot/weixin/` | Weixin direct channel 状态目录 |
| `~/.nanobot/media/` | 入站媒体缓存 |
| `~/nanobot-workspace-skills/skills/Exa-Search/` | restore 时会回铺到 workspace 的 Exa skill 来源 |
| `profiles/hera/mem0/semantic_memories.json` | 私有备份仓里的 Mem0 导出 |

## 权限原则

- `weixin`、`weixin-auth`、`bilibili-auth`、`gws`、`toot`、`summarize` 目录保持最小权限（700/600）
- `/etc/default/nanobot` 的 secret 由 restore 脚本自动 `chmod 600`
- 正式恢复基线在私有仓 `jacob-sheng/nanobot-workspace-skills`
