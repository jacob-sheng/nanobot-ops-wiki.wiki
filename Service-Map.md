# Service Map

当前 AI 运行面的服务、timer、仓库和它们之间的关系。

---

## 架构总览

```
  用户
   │
   ├── Telegram ──► telegram_planbridge ─┐ （自改 channel，非内置 telegram）
   │                  ▲                  │
   │                  │ plan_bridge API   │
   │                  ▼                  │
   │              codex-listener ◄───────┤
   │              .service               │
   │              (Codex 委托 +          │
   │               PlanBridge 后端)      │
   │                                     ▼
   │                          ┌─────────────────────────┐
   │                          │  nanobot-gateway.service │
   │                          │  (agent loop / memory /  │
   │                          │   channel 接入)          │
   │                          └──────┬──────────┬───────┘
   │                                 │          │
   └── Weixin ──► 内置 weixin channel │    workspace cron
                     └─► nanobot-     │    (jobs.json)
                         weixin-      │    ├─ mastodon_daily_share
                         bridge.service│    └─ bilibili_daily_share
                         (本地 Node    │
                          bridge)     │
                                     │
                            ┌────────┘
                            ▼
              daily-digest.timer ──► 06:30 天气双发
              hera-skills-backup.timer ──► 每 3 天全栈冻结快照 + 验活拉起
```

> ⚠️ Telegram 聊天**不走**内置 `telegram` channel，走的是自改的 **`telegram_planbridge`**，
> 其计划流后端由 `codex-listener.service` 提供。

## 主链路服务

| 服务 | 职责 | 工作目录 |
|---|---|---|
| `nanobot-gateway.service` | 主网关：agent loop、provider 调用、semantic memory、channel 接入；同时承载 `telegram_planbridge` 与内置 `weixin` channel | `/opt/ai-stack/nanobot` |
| `telegram_planbridge` channel | Telegram 聊天入口（自改 channel），运行在 `nanobot-gateway.service` 进程内，内置计划流 + Codex 委托集成 | `/opt/ai-stack/nanobot-telegram-planbridge` |
| `codex-listener.service` | PlanBridge 后端 + Codex 委托 API，与 telegram_planbridge 联动 | `/opt/ai-stack/codex-listener` |
| `nanobot-weixin-bridge.service` | 微信桥：供内置 `weixin` channel 复用的本地 Node bridge，负责扫码登录态、bridge websocket、图片入站下载与解密 | `~/.nanobot/bridge` |

## 定时任务

### systemd timer

| Timer | 时间 | 做什么 |
|---|---|---|
| `daily-digest.timer` | 每天 06:30 | 天气摘要 → Telegram + Weixin 双发 |
| `hera-skills-backup.timer` | 每 3 天 | 冻结两个 timer，整栈 stop 后做全量快照，再按健康门拉起 |

### workspace cron（`~/.nanobot/workspace/cron/jobs.json`）

| 任务 | 时间窗 | 行为 |
|---|---|---|
| `mastodon_daily_share` | 08:00-20:00 随机 | 扫 Mastodon 首页，挑值得看的内容 → Telegram 主发 + Weixin 镜像 |
| `bilibili_daily_share` | 08:00-20:00 随机 | 扫 Bilibili 首页推荐 → Telegram 主发 + Weixin 镜像 |

两条分享任务的共同特征：
- `sendProgress=false`，只外发最终分享文本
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
| `/opt/ai-stack/nanobot-telegram-planbridge` | Telegram PlanBridge 本地维护实现（源码随单一灾备控制仓 bundled backup，不追第三方 upstream） |
| `~/nanobot-workspace-skills` | 私有灾备控制仓 |
| `~/nanobot-ops-wiki.wiki` | 本 wiki（GitHub Wiki checkout） |

## 关系速记

- Telegram 聊天走 `telegram_planbridge`，不是内置 `telegram` channel
- Weixin 走内置 `weixin` channel + 本地 Node bridge，不是上游 direct channel
- `nanobot-gateway` 是中心，bridge / listener / digest / cron 都围绕它工作
- `hera-skills-backup.timer` 不是只导出 Mem0；它会短暂停掉生产栈并在收尾做整栈健康恢复
