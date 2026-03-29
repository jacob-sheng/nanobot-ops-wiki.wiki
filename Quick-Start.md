# Quick Start

本页面向「刚接手这台机器的人」。  
无论你是要**从零恢复**还是**确认系统健康**，跟着下面的步骤走就行。

---

## 从零恢复（干净机器 → 全量上线）

### 1. 前置条件

- 一台 **Debian 13 / Ubuntu** 机器
- 有 `root` 权限
- 能访问 GitHub（clone 私有仓需要对应的 SSH key 或 token）

### 2. 拉取恢复仓库

```bash
git clone https://github.com/jacob-sheng/nanobot-workspace-skills.git
cd nanobot-workspace-skills
```

### 3. 一键恢复

```bash
sudo ./scripts/bootstrap_restore.sh --user Hera
```

这条命令会自动完成以下全部步骤：

| 阶段 | 做什么 |
|---|---|
| 系统依赖 | 安装 git / python3 / Node 22 / npm / xray 等 |
| 源码仓库 | 优先按 `bundle_path` 从灾备控制仓恢复源码；`track_mode=upstream` 的仓库会先 clone upstream 再覆盖本地快照 |
| Python 环境 | 为 nanobot、codex-listener 创建 venv 并 editable install |
| Helper CLI | 安装 toot（Mastodon）、gws（Google Workspace）、summarize、bilibili-cli venv |
| Home overlay | 恢复 `~/.nanobot/config.json`、skills、sessions、weixin-auth、bilibili-auth 等 |
| Root overlay | 恢复 systemd units、`/etc/default/nanobot`、journald 日志策略 |
| 路径改写 | 自动把快照里的用户名/路径替换为当前机器的值 |
| Mem0 | 导入语义记忆到 Qdrant |
| Weixin bridge | 从 nanobot 源码本地重建 bridge bundle |
| 服务启动 | enable units，按 `codex-listener` → `weixin-bridge` → `gateway` 起栈并做健康检查，最后再启动 timers |

> **恢复完成后**，跳到 §4 验证系统健康。

### 3a. 恢复后可能需要手动处理的

- **Weixin**：如果登录态过期，需要重新扫码。看 [Weixin Runbook](Weixin-Runbook)
- **Bilibili**：如果 cookie 过期，下次自动分享任务会通过 Telegram 提醒你重新登录
- **GWS / Mastodon**：如果上游 token 过期，按各自 CLI 提示重新授权
- **Telegram**：当前默认裸连，不需要代理。如果网络不通，参见 [Upgrade and Rollback](Upgrade-and-Rollback) 里的 Xray 回滚材料

---

## 确认系统健康

### 4. 检查关键服务

```bash
systemctl is-active \
  nanobot-gateway.service \
  nanobot-weixin-bridge.service \
  codex-listener.service \
  daily-digest.timer \
  hera-skills-backup.timer
```

**预期全部返回 `active`。** 任何一个不是 active，先看 §5 日志，再用 §6 重启。

### 5. 看关键日志

```bash
# 主网关（最重要）
journalctl -u nanobot-gateway.service -n 100 --no-pager

# 微信桥
journalctl -u nanobot-weixin-bridge.service -n 100 --no-pager

# Codex 委托
journalctl -u codex-listener.service -n 100 --no-pager

# 最近一次天气推送
journalctl -u daily-digest.service -n 50 --no-pager
```

**重点关注**：

- gateway 有没有 `Connected to Weixin bridge` → 说明微信链路通了
- gateway 有没有 `Telegram bot @... connected` → 说明 Telegram channel 真正起来了
- weixin-bridge 有没有持续报 `monitor_error` / `send_*_failed` → 说明发送链路有问题
- daily-digest 最近一次有没有 Telegram + Weixin 发送结果 → 说明推送正常
- 如果看到 `hera-skills-backup.timer` 触发时短暂 stop/start 三个 daemon，这是新的受控备份流程，不是异常退出

---

## 常用运维操作

### 6. 重启服务

```bash
# 单独重启某个服务
sudo systemctl restart nanobot-gateway.service
sudo systemctl restart nanobot-weixin-bridge.service
sudo systemctl restart codex-listener.service
sudo systemctl restart daily-digest.timer
```

```bash
# 用和灾备/恢复同一套顺序与健康门拉起整栈
sudo /home/Hera/nanobot-workspace-skills/scripts/manage_runtime_stack.sh \
  restore-start \
  --home /home/Hera
```

### 7. 手动补发一次天气

```bash
sudo -u Hera -H /opt/ai-stack/nanobot/.venv/bin/python \
  /home/Hera/.nanobot/workspace/services/daily-digest/daily_digest.py
```

---

## 当前接入速览

| 能力 | 状态 | 备注 |
|---|---|---|
| Telegram | ✅ | 走 `telegram_planbridge`，裸连 |
| Weixin | ✅ | 内置 `weixin` channel + 本地 Node bridge |
| Google Workspace | ✅ | Gmail / Drive / Calendar |
| Mastodon | ✅ | 读时间线、关注、点赞、收藏 |
| Bilibili | ✅ | 首页推荐，依赖登录态 |
| Exa-Search | ✅ | 现网 live skill + 第三方中转 `exapool.chengtx.vip` |
| summarize | ✅ | AxonHub OpenAI-compatible |
| 每日天气 | ✅ | 06:30，Telegram + Weixin 双发 |
| Mastodon 随机分享 | ✅ | 08:00-20:00 随机，Telegram 主发 + Weixin 镜像 |
| Bilibili 随机分享 | ✅ | 08:00-20:00 随机，Telegram 主发 + Weixin 镜像 |
| 默认模型 | — | `ollama/kimi-k2.5`，AxonHub custom |
| 语义记忆 | ✅ | Mem0 + NVIDIA NIM embeddings |

---

## 关键路径速查

```text
/opt/ai-stack/nanobot              ← 主程序源码
/opt/ai-stack/codex-listener       ← 任务桥源码
/opt/ai-stack/nanobot-telegram-planbridge  ← PlanBridge 实现
~/.nanobot/config.json             ← 主聊天配置
~/.nanobot/workspace/              ← prompts / skills / sessions
~/.nanobot/workspace/skills/Exa-Search/  ← 现网 live Exa skill
~/.nanobot/workspace/cron/jobs.json   ← 社交分享等 cron 注册
~/.nanobot/weixin-auth/            ← 微信登录态
~/.nanobot/bilibili-auth/          ← Bilibili 登录态
~/.config/gws/                     ← GWS 认证
~/.config/toot/                    ← Mastodon 认证
/etc/default/nanobot               ← Exa 的 `EXA_API_KEY` + `EXA_BASE_URL` 等运行时环境变量
~/nanobot-workspace-skills/         ← 灾备控制仓（本地 checkout）
~/nanobot-workspace-skills/skills/Exa-Search/  ← restore 时回铺到 workspace 的 Exa skill 来源
```

---

## 不要做什么

- ❌ 把 secrets 真值写进 wiki
- ❌ 直接编辑 `~/.nanobot/bridge/` 里的运行产物 → 应从 nanobot 源码重建
- ❌ 把 provider 切回 `auto` 配合 `ollama/...` 模型名
- ❌ 以为 Telegram 用的是内置 `telegram` channel → 实际是 `telegram_planbridge`
- ❌ 以为 Weixin 是上游 direct channel → 实际是内置 `weixin` channel + 本地 Node bridge
