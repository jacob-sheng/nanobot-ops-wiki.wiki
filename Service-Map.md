# Service Map

当前 AI 运行面的服务、timer、仓库和它们之间的关系。

---

## 架构总览

```
                      ┌─────────────────────────────┐
                      │   nanobot-gateway.service    │
                      │   (agent loop / memory /     │
                      │    Telegram / Weixin channel) │
                      └────┬──────────┬─────────┬───┘
                           │          │         │
              ┌────────────┘   ┌──────┘         └──────────┐
              ▼                ▼                            ▼
   nanobot-weixin-bridge   codex-listener           workspace cron
   .service                .service                 (jobs.json)
   (本地微信 bridge)       (Codex 委托 API)         ├─ mastodon_daily_share
                                                    └─ bilibili_daily_share

   daily-digest.timer ──► daily-digest.service (06:30 天气双发)
   hera-skills-backup.timer ──► snapshot_source_machine.sh (每 3 天备份)
```

## 主链路服务

| 服务 | 职责 | 工作目录 |
|---|---|---|
| `nanobot-gateway.service` | 主网关：agent loop、provider 调用、semantic memory、Telegram + Weixin 接入 | `/opt/ai-stack/nanobot` |
| `nanobot-weixin-bridge.service` | 微信桥：扫码登录态复用、bridge websocket、图片入站下载与解密 | `~/.nanobot/bridge` |
| `codex-listener.service` | Codex 委托 API：复杂任务下发、plan_bridge、与 Telegram 计划流联动 | `/opt/ai-stack/codex-listener` |

## 定时任务

### systemd timer

| Timer | 时间 | 做什么 |
|---|---|---|
| `daily-digest.timer` | 每天 06:30 | 天气摘要 → Telegram + Weixin 双发 |
| `hera-skills-backup.timer` | 每 3 天 | 全量快照推送到 GitHub 私有仓 |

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
| `/opt/ai-stack/nanobot-telegram-planbridge` | PlanBridge 实现 |
| `~/nanobot-workspace-skills` | 私有灾备控制仓 |
| `~/nanobot-ops-wiki.wiki` | 本 wiki（GitHub Wiki checkout） |

## 关系速记

- Telegram 聊天走 `telegram_planbridge`，不是内置 `telegram` channel
- Weixin 走本地 bridge，不是上游 direct channel
- `nanobot-gateway` 是中心，bridge / listener / digest / cron 都围绕它工作
