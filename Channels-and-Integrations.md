# Channels and Integrations

这页说明当前机器上实际接入了哪些聊天入口、外部能力和辅助 CLI。

## Telegram

- 当前实际聊天入口不是内置 `telegram` channel
- 现网使用的是 `telegram_planbridge`
- 相关仓库：
  - `/opt/ai-stack/nanobot-telegram-planbridge`
  - `/opt/ai-stack/codex-listener`
- 当前已验证 Telegram 裸连可用，主链路不再依赖本地 SOCKS 代理
- `xray-client-telegram.service` 仅作为回滚备用件保留

## Weixin

- 当前使用本地 bridge 架构
- 关键服务：
  - `nanobot-weixin-bridge.service`
  - `nanobot-gateway.service`
- 登录态与桥状态：
  - `~/.nanobot/weixin-auth/`
- 当前图片入站已按腾讯官方 `@tencent-weixin/openclaw-weixin` 协议对齐：
  - `item_list`
  - `image_item.media.encrypt_query_param`
  - `image_item.aeskey` / `image_item.media.aes_key`
  - CDN 下载 + 解密
- 当前 daily digest 会把天气同步广播到 `channels.weixin.allowFrom`
- 当前 `mastodon_daily_share` 和 `bilibili_daily_share` 也会把最终分享文本镜像到 `channels.weixin.allowFrom`

## Google Workspace

- 当前通过 `gws` 接入
- 已接范围：
  - Gmail
  - Drive
  - Calendar
- 认证状态目录：
  - `~/.config/gws/`

## Mastodon

- 当前通过 `toot` + 本地 wrapper 接入
- 已支持：
  - 时间线读取
  - 通知
  - 搜索
  - follow
  - favourite
  - bookmark
- 当前不支持：
  - reply
  - 私信
  - 删除
  - 批量运营
- 当前还启用了一条 `mastodon_daily_share` 后台任务：
  - 每天 `08:00-20:00 Asia/Shanghai` 随机一次
  - 通过 Mastodon 首页时间线挑值得看的内容
  - 主发 Telegram 私聊，并镜像同文案到 Weixin
  - `sendProgress=false`，只发最终分享，不外发过程播报

## Bilibili

- 当前通过独立的 workspace helper 接入，不是聊天 channel
- 关键路径：
  - `~/.nanobot/workspace/skills/bilibili-daily-share/`
  - `~/.nanobot/workspace/services/bilibili-daily-share/state.json`
  - `~/.nanobot/bilibili-auth/`
  - `~/.nanobot/venvs/bilibili-cli/`
  - `~/.nanobot/bin/auth_bilibili.sh`
  - 私有恢复仓 `skills/bilibili-daily-share/requirements-bilibili-cli.lock.txt`
- 当前启用了一条 `bilibili_daily_share` 后台任务：
  - 每天 `08:00-20:00 Asia/Shanghai` 随机一次
  - 读取登录态首页推荐，不用 public 热榜
  - 主发 Telegram 私聊，并镜像同文案到 Weixin
  - `sendProgress=false`，只发最终分享，不外发过程播报
  - 登录失效时不分享内容，只发一条 Telegram 登录提醒，24 小时内不重复
  - helper venv 位于 `~/.nanobot/venvs/bilibili-cli/`，恢复时按 lockfile 重建，并固定要求 `httpx` backend；`auth_bilibili.sh` 会在 venv 缺依赖时自动自修复

## summarize

- 当前通过 `@steipete/summarize`
- 运行时依赖 Node 22
- 配置在：
  - `~/.summarize/config.json`
- 当前走 AxonHub 的 OpenAI-compatible 路径，不走 Google-native Gemini API

## Exa-Search（联网检索）

- 当前通过第三方中转池接入（`exapool.chengtx.vip`）
- key 与 base URL 通过 `/etc/default/nanobot` 注入 gateway 服务
- 脚本：`skills/Exa-Search/scripts/exa_search.py`
- 用法：agent 自动调用，或手动 `--query "..." --num-results 5`
- 如需详细页面内容，Exa 返回后再用 `web_fetch` 抓取

## Provider / Embedding

- 主聊天 provider：
  - AxonHub custom
- 默认聊天模型：
  - `ollama/kimi-k2.5`
- semantic memory embeddings：
  - NVIDIA NIM

## Long-term Memory 行为说明

- `memory_add` 和 `memory_search` 运行时仍然存在，没有被删掉。
- 内置 `memory` skill 也还在，而且是 `always: true`。
- 当前“模型不够主动记忆”的主要原因不是工具失效，而是之前精简 `TOOLS.md` 时，把中文语境下的记忆触发路由写得太弱了。
- 当前推荐心智：
  - 明确要求“记住 / 存长期记忆 / 保存偏好”时，优先 `memory_add`
  - 明确在问“你记得吗 / 我会什么 / 我有什么证书 / 以前提过什么”时，优先 `memory_search`
  - 天气、新闻摘要、系统状态、一次性运行流水不进长期记忆
