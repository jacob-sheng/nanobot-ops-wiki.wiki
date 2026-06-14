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
TARGET_USER="$(id -un)"
TARGET_HOME="$(getent passwd "$TARGET_USER" | cut -d: -f6)"
sudo ./scripts/bootstrap_restore.sh --user "$TARGET_USER" --target-home "$TARGET_HOME"
```

这条命令会自动完成以下全部步骤：

| 阶段 | 做什么 |
|---|---|
| 系统依赖 | 安装 git / python3 / Node 22 / npm / xray 等 |
| 源码仓库 | 优先按 `bundle_path` 从灾备控制仓恢复源码；`track_mode=upstream` 的仓库会先 clone upstream 再覆盖本地快照 |
| Python 环境 | 为 nanobot、codex-listener 创建 venv 并 editable install |
| Helper CLI | 按 `manifests/repos.lock.yaml -> helper_clis` 安装 manifest 锁定的 `gws`、`summarize`、`codex`；Mastodon / Bilibili 维持现有链路 |
| Home overlay | 恢复 `~/.nanobot/config.json`、skills、sessions、weixin、bilibili-auth、最小 `~/.codex/` 运行态等 |
| Root overlay | 恢复 systemd units、`/etc/default/nanobot`、journald 日志策略 |
| 路径改写 | 自动把快照里的用户名/路径替换为当前机器的 `--user` / `--target-home` |
| Mem0 | 导入语义记忆到 Qdrant |
| Weixin 迁移兼容 | 如果快照里只有 legacy `weixin-auth`，自动迁移成 `~/.nanobot/weixin/account.json` |
| 服务启动 | enable units，按 `codex-listener` → `gateway` 起栈并做健康检查，最后再启动 timers |

> **恢复完成后**，跳到 §4 验证系统健康。

### 3a. 恢复后可能需要手动处理的

- **Weixin**：如果 `~/.nanobot/weixin/account.json` 缺失或 token 过期，需要重新扫码。看 [Weixin Runbook](Weixin-Runbook)
- **Bilibili**：如果 cookie 过期，下次自动分享任务会通过 Telegram 提醒你重新登录
- **GWS / Mastodon**：如果上游 token 过期，按各自 CLI 提示重新授权；注意 GWS 当前默认不在 agent 路由里启用
- **Codex**：恢复只保证最小可运行态；历史 `~/.codex/sessions/` 不在正式灾备面里
- **Telegram**：当前默认裸连，不需要代理。如果网络不通，参见 [Upgrade and Rollback](Upgrade-and-Rollback) 里的 Xray 回滚材料

---

## 确认系统健康

### 4. 检查关键服务

```bash
systemctl is-active \
  nanobot-gateway.service \
  codex-listener.service \
  daily-digest.timer \
  hera-skills-backup.timer
```

**预期全部返回 `active`。** 任何一个不是 active，先看 §5 日志，再用 §6 重启。

### 5. 看关键日志

```bash
# 主网关（最重要）
journalctl -u nanobot-gateway.service -n 100 --no-pager

# Codex 委托
journalctl -u codex-listener.service -n 100 --no-pager

# 最近一次天气推送
journalctl -u daily-digest.service -n 50 --no-pager
```

**重点关注**：

- gateway 有没有 `WeChat channel starting with long-poll...` → 说明微信 direct channel 已启动
- gateway 有没有 `WeChat login failed` → 说明微信登录态缺失或失效，需要处理
- gateway 有没有 `Telegram bot @... connected` → 说明 Telegram channel 真正起来了
- `codex --version` 是否成功 → 说明 Codex CLI 已按快照版本恢复，可供 `codex-listener` 调用
- daily-digest 最近一次有没有 Telegram + Weixin 发送结果 → 说明推送正常
- 如果看到 `hera-skills-backup.timer` 触发时短暂 stop/start 两个 daemon，这是新的受控备份流程，不是异常退出

---

## 常用运维操作

### 6. 重启服务

```bash
# 单独重启某个服务
sudo systemctl restart nanobot-gateway.service
sudo systemctl restart codex-listener.service
sudo systemctl restart daily-digest.timer
```

```bash
# 用和灾备/恢复同一套顺序与健康门拉起整栈
sudo "$HOME/nanobot-workspace-skills/scripts/manage_runtime_stack.sh" \
  restore-start \
  --home "$HOME"
```

### 7. 手动补发一次天气

```bash
sudo -u "$(id -un)" -H /opt/ai-stack/nanobot/.venv/bin/python \
  "$HOME/.nanobot/workspace/services/daily-digest/daily_digest.py"
```

---

## 当前接入速览

| 能力 | 状态 | 备注 |
|---|---|---|
| Telegram | ✅ | 走内置 `telegram` channel，裸连 |
| Weixin | ✅ | 内置 `weixin` direct channel（gateway 单进程承载） |
| Google Workspace | ⏸️ | skill 默认隐藏；CLI 与认证仍保留 |
| Mastodon | ✅ | 读时间线、关注、点赞、收藏 |
| Bilibili | ✅ | 首页推荐，依赖登录态 |
| Tavily grounding | ✅ | 当前首选联网 grounding，读取 `~/tavily.key` |
| Exa-Search | ⏸️ | skill 默认隐藏，保留目录作以后修复 |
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
~/.nanobot/config.json             ← 主聊天配置
~/.nanobot/workspace/              ← prompts / skills / sessions
~/.nanobot/workspace/.state/session-close/  ← /new 后台 close-job 运行态
~/.nanobot/workspace/skills/tavily-search-with-multi-key/  ← 现网 Tavily grounding skill
~/.nanobot/workspace/skills/Exa-Search/  ← 保留的 disabled Exa skill
~/.nanobot/workspace/cron/jobs.json   ← 社交分享等 cron 注册
~/.nanobot/weixin/account.json     ← 微信 direct 登录态
~/.nanobot/bilibili-auth/          ← Bilibili 登录态
~/.config/gws/                     ← GWS 认证（当前 skill 默认隐藏）
~/.config/toot/                    ← Mastodon 认证
~/.codex/                          ← Codex 最小运行态（不含 sessions 历史）
/etc/default/nanobot               ← systemd 运行时环境变量
~/nanobot-workspace-skills/         ← 灾备控制仓（本地 checkout）
~/nanobot-workspace-skills/skills/tavily-search-with-multi-key/  ← restore 时回铺到 workspace 的 Tavily skill 来源
~/nanobot-workspace-skills/skills/Exa-Search/  ← 保留的 Exa restore 来源
```

---

## 不要做什么

- ❌ 把 secrets 真值写进 wiki
- ❌ 把 `~/.nanobot/weixin-auth/` 当成正式运行真相面 → 它只是 legacy 迁移来源
- ❌ 把 provider 切回 `auto` 配合 `ollama/...` 模型名
- ❌ 以为 Telegram 还走 `telegram_planbridge` → 现网已经切回内置 `telegram` channel
- ❌ 以为 Weixin 还依赖独立 bridge service → 现网已收敛到 gateway 内置 direct channel

> 历史说明：2026-04-12 之前的旧快照可能仍包含 `nanobot-telegram-planbridge`，但它已经不属于默认恢复链路。
