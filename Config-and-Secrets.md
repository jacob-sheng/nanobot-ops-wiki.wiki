# Config and Secrets

本页只记录**路径、用途和恢复语义**，不记录任何 secret 真值。

---

## 主要配置文件

| 文件 | 用途 |
|---|---|
| `~/.nanobot/config.json` | 主聊天配置：provider、模型、channels、memory |
| `~/.nanobot/workspace/cron/jobs.json` | nanobot 内置 cron 注册（社交分享等） |
| `~/.summarize/config.json` | summarize CLI 模型和网关配置 |
| `~/nanobot-workspace-skills/manifests/repos.lock.yaml` | 灾备恢复真相面：源码锁定 + helper CLI 精确版本 |

## 认证 / 状态目录

| 路径 | 内容 | 恢复后注意 |
|---|---|---|
| `~/.nanobot/weixin/account.json` | 微信 direct 登录态、`get_updates_buf`、`context_tokens`、`typing_tickets` | token 过期需重新扫码 |
| `~/.nanobot/weixin-auth/` | legacy bridge 时代登录态，仅作迁移来源/短期回滚材料 | 正式恢复后不再作为主状态目录 |
| `~/.nanobot/bilibili-auth/` | Bilibili cookie | 过期后自动任务会发 Telegram 提醒 |
| `~/.config/gws/` | Google Workspace CLI 认证（当前 skill 默认隐藏，但认证仍保留） | token 过期需按 CLI 提示重新授权 |
| `~/.config/toot/` | Mastodon CLI 认证 | token 过期需重新授权 |
| `~/.config/gh/config.yml`、`~/.config/gh/hosts.yml` | GitHub CLI 认证；用于恢复机继续 push snapshot | 权限 `600`，不记录 token 真值；迁移后需 `gh auth setup-git` 或等价 git credential helper |

当前没有配置 `~/.config/rclone/rclone.conf`、Google Drive remote、rclone crypt recovery 文件或 Drive 备份 secret；2026-06-04 评估后已撤回该备份通道需求。

## Secret 文件

| 路径 | 用途 |
|---|---|
| `~/axonhub.key` | AxonHub API key（保留作运维材料；当前 live provider key 真相面仍在 `~/.nanobot/config.json`） |
| `~/NIM.key` | NVIDIA NIM embeddings key |
| `~/tavily.key` | Tavily grounding key 文件；一行一个 key，允许 `#` 注释 |
| `~/email.key` | linux.do 邮箱账号材料；两行格式：第 1 行邮箱、第 2 行密码 |
| `~/.codex/auth.json` | Codex CLI 登录态 |
| `~/.codex/.credentials.json` | Codex CLI 凭据缓存 |
| `/etc/default/nanobot` | systemd 运行时环境变量；包含邮箱 env 引用的解析值，当前不应再把 Exa 视为主检索真相面 |
| `/usr/local/etc/xray/client-telegram.json` | Xray 回滚配置（非主链路） |

## 运行时与数据路径

| 路径 | 内容 |
|---|---|
| `~/.nanobot/workspace/` | prompts、skills、sessions、daily digest 服务脚本 |
| `~/.nanobot/workspace/memory/history.jsonl` | durable archive substrate |
| `~/.nanobot/workspace/memory/sessions/` | session scratchpad + promotion candidates |
| `~/.nanobot/workspace/.state/session-close/` | `/new` 后台 close-job 运行态 |
| `~/.nanobot/workspace/skills/tavily-search-with-multi-key/` | 当前首选 grounding skill |
| `~/.nanobot/workspace/skills/Exa-Search/` | 保留在磁盘上的 disabled skill |
| `~/.nanobot/workspace/skills/email-ops/` | 手动邮箱 skill；供 Telegram/Weixin 中按需查信/回信/发信 |
| `~/.nanobot/workspace/sessions/` | 各聊天会话历史 JSONL |
| `~/.nanobot/state/mem0/qdrant/` | Mem0 本地运行态存储 |
| `~/.nanobot/weixin/` | Weixin direct channel 状态目录 |
| `~/.nanobot/media/` | 入站媒体缓存 |
| `~/.nanobot/email/external_reply_threads.json` | email channel 对第三方发件人的“每线程只自动回一次”记账状态 |
| `~/.codex/` | Codex 最小运行态；正式灾备仅覆盖 config/auth/skills/superpowers/vendor_imports，不含 `sessions/` 历史 |
| `~/.local/bin/local_rsync_stack_restore.sh` | 作为运维脚本被快照；不代表旧本地 rsync 灾备链重新启用 |
| `~/nanobot-workspace-skills/skills/tavily-search-with-multi-key/` | restore 时会回铺到 workspace 的 Tavily skill 来源 |
| `~/nanobot-workspace-skills/skills/Exa-Search/` | 保留的 Exa restore 来源 |
| `profiles/hera/mem0/semantic_memories.json` | 私有备份仓里的 Mem0 导出 |

当前生产机是 OCI `161.33.158.89`，运行用户/home 为 `ubuntu` / `/home/ubuntu`。恢复脚本不再假定 `/home/Hera`，应通过 `--target-home` 或目标机 `getent passwd` 决定 home。

## 当前记忆真相面

- 普通聊天的长期事实主库是 Mem0，不是 `memory/MEMORY.md`
- `history.jsonl` 是 archive substrate，不自动同步成 Mem0
- `/new` 的后台 close-job 运行态在 `workspace/.state/session-close/`
- `Dream` 当前运行在 `semantic_only`，只整理 Mem0
- `MEMORY.md` 仍存在，但当前策略下保持最小化，不是主要长期记忆来源
- `Codex` 当前正式恢复语义是“最小可运行”，不是恢复全部历史 `~/.codex/sessions`

## 权限原则

- `weixin`、`weixin-auth`、`bilibili-auth`、`gws`、`toot`、`summarize` 目录保持最小权限（700/600）
- `/etc/default/nanobot` 的 secret 由 restore 脚本自动 `chmod 600`
- `~/email.key` 由 restore 脚本自动 `chown <target-user>:<target-user>` 并 `chmod 600`
- `~/.config/gh/config.yml` 和 `~/.config/gh/hosts.yml` 由 snapshot/restore 保持 `600`
- 正式恢复基线在私有仓 `jacob-sheng/nanobot-workspace-skills`
