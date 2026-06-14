# Service Map

当前 AI 运行面的服务、timer、仓库和它们之间的关系。

---

## 当前生产点

- 当前生产机：OCI `161.33.158.89`
- Linux 用户/home：`ubuntu` / `/home/ubuntu`
- 旧源机：`nanobot-gateway`、`codex-listener`、`daily-digest.timer`、`hera-skills-backup.timer` 已 stop + disable，文件保留为离线回滚点
- 不开放 WebUI/API 公网入口；外部入口仍是 Telegram / Weixin / Email

## 架构总览

``` 
  用户
   │
   ├── Telegram ──► 内置 telegram  ───┐
   │                  channel          │
   │                                   ▼
   │                          ┌─────────────────────────┐
   │                          │  nanobot-gateway.service │
   │                          │  (agent loop / memory /  │
   │                          │   channel 接入)          │
   │                          └──────┬──────────┬───────┘
   │                                 │          │
   └── Weixin ──► 内置 weixin direct  │    workspace cron
                   channel (long-poll)│    (jobs.json)
                                     │    ├─ mastodon_daily_share
                                     │    ├─ bilibili_daily_share
                                     │    ├─ dream system_event
                                     │    └─ heartbeat system_event
                            ┌────────┘
                            ▼
              daily-digest.timer ──► 06:30 天气双发
              hera-skills-backup.timer ──► 每 3 天全栈冻结快照 + 验活拉起
```

> Telegram 现网已切回内置 `telegram` channel；`codex-listener.service` 仍保留，但不再作为 Telegram 主聊天链路依赖。

## 主链路服务

| 服务 | 职责 | 工作目录 |
|---|---|---|
| `nanobot-gateway.service` | 主网关：agent loop、provider 调用、semantic memory、channel 接入；同时承载内置 `telegram` 与内置 `weixin` channel | `/opt/ai-stack/nanobot` |
| 内置 `telegram` channel | Telegram 主聊天入口，运行在 `nanobot-gateway.service` 进程内；负责命令、媒体、topic/thread 与可靠投递 | `/opt/ai-stack/nanobot` |
| `codex-listener.service` | Codex 委托 API；保留作任务桥后端，但不再承载 Telegram 主聊天流量 | `/opt/ai-stack/codex-listener` |
| 内置 `weixin` direct channel | 运行在 `nanobot-gateway.service` 进程内，负责 QR 登录、HTTP long-poll、图片入站下载/解密、媒体发送 | `~/.nanobot/weixin/account.json` |

## 定时任务

### systemd timer

| Timer | 时间 | 做什么 |
|---|---|---|
| `daily-digest.timer` | 每天 06:30 | 天气摘要 → Telegram + Weixin 双发 |
| `hera-skills-backup.timer` | 每 3 天 | 冻结两个 timer，整栈 stop 后做全量快照，再按健康门拉起 |

> 旧 `hera-local-rsync-backup.timer` 已退役；当前系统里只有 `.retired` 单元文件，不是活动 timer。

### gateway 内部记忆运行时

| 层 | 当前位置 | 当前行为 |
|---|---|---|
| live session | `~/.nanobot/workspace/sessions/` | 保存当前会话正文和 tool 过程 |
| short-term sidecar | `~/.nanobot/workspace/memory/sessions/<session_key>/` | 保存 `SCRATCHPAD.md` 与 `promotion_candidates.jsonl` |
| async close-job queue | `~/.nanobot/workspace/.state/session-close/<session_key>/` | 保存 `/new` 后台收尾 job JSON 与失败状态 |
| archive substrate | `~/.nanobot/workspace/memory/history.jsonl` | 记录会话归档和 `session_close` 结构化条目 |
| long-term facts | `~/.nanobot/state/mem0/qdrant/` | Mem0 主长期记忆库 |

当前策略：

- 普通聊天不会直接自动写 Mem0；先刷新 short-term scratchpad 和 promotion candidates
- `/new` 会先立即开启新会话，把旧会话的 `archive -> promotion -> session_close` 放到后台 close-job
- `/new status` / `/new retry` 用于查看和重试后台收尾
- Dream 每 2 小时在 gateway 内部以 `system_event` 调度一次，当前是 `semantic_only`，只整理 Mem0，不写 Markdown memory 文件；该任务应直接调用 Dream runtime，不产生普通 `cron_dream` 聊天回复
- Heartbeat 现在也是 gateway 内部 `system_event` cron job，读取 `~/.nanobot/workspace/HEARTBEAT.md`；空模板、仅注释、仅 Completed 条目时不调用模型也不外发，存在 `## Active Tasks` 的真实任务时才选一个可路由 channel 通知
- 2026-06-01 合并到 `origin/main@0c6ce80a` 后，这套本地行为已再次回归验证；live `HEARTBEAT.md` 判定为 no active tasks，gateway 重启后没有新的 `All clear` / `一切正常` 外发。如果以后看到 `/new` 重新变成同步等待、cron Dream 开始写普通聊天回复、heartbeat 空任务还调用模型，或 heartbeat 重新依赖独立 service，按回归处理
- 2026-06-02 合并到 `origin/main@456ed77e` 后，WebUI turn 状态改为由 gateway 内部 runtime event bus 驱动；服务名、channel 行为、`/new`、Dream、heartbeat 语义未改变，重启后 `nanobot-gateway` / `codex-listener` / 两个 timer 均为 active
- 2026-06-04 合并到 `origin/main@d0eba7cd` 后，服务名、channel 行为、`/new`、Dream、heartbeat 语义仍未改变；Google Drive/rclone 备份需求已撤回，`hera-skills-backup.timer` 没有新增 Drive post-upload 阶段
- 2026-06-06 合并到 `origin/main@73353785` 后，服务名、channel 行为、`/new`、Dream、heartbeat 语义仍未改变；新增 `/skill` 只是内置命令路由，不新增 systemd service 或外部 daemon
- 2026-06-09 合并到 `origin/main@f3eb2aa0` 后，服务名、channel 行为、`/new`、Dream、heartbeat 语义仍未改变；desktop/WebUI、token usage heatmap、voice input/transcription 都是 `nanobot-gateway` / WebUI 内能力，不新增 systemd service、外部 daemon 或备份 timer
- 2026-06-13 合并到 `origin/main@7ff8e02e` 后，服务名、channel 行为、`/new`、Dream、heartbeat 语义仍未改变；cron session binding、Email post-action、WebUI fork/segmented transcript、provider fallback/search/ASR 都运行在现有 `nanobot-gateway` / WebUI 内，不新增 systemd service、外部 daemon 或备份 timer
- 2026-06-13 NO_SHARE / Dream hotfix 后，curated share cron 不再复用用户 bound session，也不允许模型通过 `message` tool 绕过 curated-share handler；手动 `/dream` 仍是异步命令体验，但后台统一走 direct Dream runtime，不再走普通聊天 prompt session

### workspace cron（`~/.nanobot/workspace/cron/jobs.json`）

| 任务 | 时间窗 | 行为 |
|---|---|---|
| `dream` | 每 2 小时 | protected system job；直接调用 Dream runtime，`semantic_only` |
| `heartbeat` | 默认每 30 分钟 | protected system job；检查 `HEARTBEAT.md`，空/注释/Completed-only 直接跳过，只在有 `## Active Tasks` 内容时发出提醒 |
| `mastodon_daily_share` | 08:00-20:00 随机 | isolated transient/ephemeral 执行；扫 Mastodon 首页，挑值得看的内容 → curated handler Telegram 主发 + Weixin 镜像 |
| `bilibili_daily_share` | 08:00-20:00 随机 | isolated transient/ephemeral 执行；扫 Bilibili 首页推荐 → curated handler Telegram 主发 + Weixin 镜像 |

两条分享任务的共同特征：
- `sendProgress=false`，只外发最终分享文本
- `NO_SHARE` 是完全静默哨兵；只有 curated handler 可以发布最终分享或 Bilibili 登录提醒
- 执行期间 suppress `message` tool delivery，provider retry-wait notice 也不外发；origin channel/chat/thread metadata 仍用于最终发布目标
- 去重状态在 `~/.nanobot/workspace/services/<name>/state.json`
- `last_prepare.json` 是短期缓存，不属于备份面

## 回滚备用件

| 名称 | 说明 |
|---|---|
| `xray-client-telegram.service` | 旧的 Telegram SOCKS 支撑，当前已不是主链路依赖 |
| `/usr/local/etc/xray/client-telegram.json` | Xray 配置文件，保留作回滚材料 |

> `xray` 二进制不是快照内容，回滚时需要重新安装。

## 关键仓库

| 路径 | 用途 |
|---|---|
| `/opt/ai-stack/nanobot` | 主程序源码（fork of HKUDS/nanobot） |
| `/opt/ai-stack/codex-listener` | 任务桥源码 |
| `/home/ubuntu/nanobot-workspace-skills` | OCI 私有灾备控制仓 |
| `~/nanobot-ops-wiki.wiki` | 本 wiki（GitHub Wiki checkout；不属于 snapshot 真相面） |

## 关系速记

- Telegram 聊天走内置 `telegram` channel
- Weixin 走内置 `weixin` direct channel，由 `nanobot-gateway` 自身承载
- `nanobot-gateway` 是中心，listener / digest / cron / Dream 都围绕它工作
- `~/.nanobot/workspace/.state/session-close/` 是 `/new` 后台收尾的运行态真相面之一
- `hera-skills-backup.timer` 不是只导出 Mem0；它会短暂停掉生产栈并在收尾做整栈健康恢复
- local rsync disaster-recovery 链路不是当前支持路径；`local_rsync_stack_restore.sh` 只作为操作材料被快照
