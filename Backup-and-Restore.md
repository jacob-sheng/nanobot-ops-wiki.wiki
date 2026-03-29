# Backup and Restore

正式灾备基线：私有仓 **`jacob-sheng/nanobot-workspace-skills`**。  
本页只讲覆盖面和恢复语义，实际恢复步骤见 [Quick Start](Quick-Start) §1-§3。

---

## 快照覆盖面

### ✅ 纳入快照

| 类别 | 内容 |
|---|---|
| 技能 | `skills/` 全量 |
| 用户 overlay | `profiles/hera/home_overlay/`（config.json、workspace、bin、auth state 等） |
| 系统 overlay | `profiles/hera/root_overlay/`（systemd units、`/etc/default/nanobot`、journald conf） |
| 语义记忆 | `profiles/hera/mem0/semantic_memories.json` |
| Secrets | `profiles/hera/secrets/` |
| 源码锁定 | `manifests/repos.lock.yaml`（区分 `upstream` 与 `bundled` repo，并记录 `bundle_path`） |
| 登录态 | `~/.nanobot/weixin-auth/`、`~/.nanobot/bilibili-auth/`、`~/.config/gws/`、`~/.config/toot/` |
| 会话历史 | `~/.nanobot/workspace/sessions/` |
| Cron 注册 | `~/.nanobot/workspace/cron/jobs.json` |
| 去重状态 | `services/mastodon-daily-share/state.json`、`services/bilibili-daily-share/state.json` |

### ❌ 不纳入快照

| 内容 | 原因 |
|---|---|
| `~/.nanobot/bridge/` | 运行产物，从源码重建 |
| `~/.nanobot/media/` | 入站缓存，不是真相面 |
| `last_prepare.json` | 短期 callback 缓存 |
| `bilibili-auth/qr.png` | 临时二维码 |
| `node_modules` / `__pycache__` | 可重建 |
| 系统日志（journald） | 不属于应用层 |

---

## 恢复语义

| 原则 | 说明 |
|---|---|
| bundled-source restore | 默认按 `bundle_path` 里的源码快照恢复，单一控制仓就是主要 restore 真相面 |
| upstream 协同 | `track_mode=upstream` 的仓库会先 clone upstream，再覆盖 bundled source，恢复后保持 clean repo |
| dirty 也恢复 | 如果源码仓在快照时有未提交改动，恢复脚本会带回那个精确的 bundled worktree |
| 全栈冻结快照 | 备份前先停 `daily-digest.timer` / `hera-skills-backup.timer`，再整栈 stop `nanobot-gateway` → `nanobot-weixin-bridge` → `codex-listener` |
| 健康门恢复 | 备份收尾与恢复上线都按 `codex-listener` → `nanobot-weixin-bridge` → `nanobot-gateway` 拉起，并要求 listener health、Telegram connect、gateway 连上 Weixin、bridge client connected 全部通过 |
| 失败重试一次 | 首次整栈拉起失败会自动再完整 stop/start 一次；第二次仍失败则脚本非零退出 |
| overlay 覆盖 | sessions 按快照版本覆盖，不做 append 合并 |
| auth 可能过期 | `weixin-auth`、`bilibili-auth`、`gws`、`toot` 会恢复，但 token 过期需重新授权 |
| bridge 重建 | `~/.nanobot/bridge` 从恢复后的 nanobot 源码本地 rebuild |
| Telegram 裸连 | 默认不启用 Xray 代理，`xray-client-telegram` 只保留作回滚件 |
| Mem0 导入 | 从 `semantic_memories.json` 导入，`MEMORY.md` 不是主记忆来源 |
| venv 重建 | bilibili-cli 按 lockfile 重建（固定 httpx backend），mastodon-cli / gws / summarize 全部重装 |
| `restore_url` 兼容字段 | 旧字段仍保留在 manifest，但主要用于审计和兼容旧恢复流，不再是主 restore 依赖 |

当前 repo 分类：

- `nanobot`、`codex-listener`：`track_mode=upstream`
- `nanobot-telegram-planbridge`：`track_mode=bundled`

---

## 快照触发

- 自动：`hera-skills-backup.timer` 每 3 天运行 `snapshot_source_machine.sh`
- 自动快照期间会短暂冻结两个 timer 并整栈重启；这是当前设计，不是异常 crash
- 手动：

```bash
cd ~/nanobot-workspace-skills
./scripts/snapshot_source_machine.sh
```

## 恢复入口

```bash
git clone https://github.com/jacob-sheng/nanobot-workspace-skills.git
cd nanobot-workspace-skills
sudo ./scripts/bootstrap_restore.sh --user Hera
```

详细恢复流程见 [Quick Start](Quick-Start) §1-§3。
