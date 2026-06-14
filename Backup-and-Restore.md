# Backup and Restore

正式灾备基线：私有仓 **`jacob-sheng/nanobot-workspace-skills`**。  
2026-06-04 评估过 Google Drive/rclone 副本后已撤回该需求；当前没有配置 GDrive remote、rclone crypt、Drive post-upload 或第二备份 timer。  
本页只讲覆盖面和恢复语义，实际恢复步骤见 [Quick Start](Quick-Start) §1-§3。

---

## 当前生产基线

- 2026-06-14 已迁移到 OCI `161.33.158.89`，运行用户 `ubuntu`，home 为 `/home/ubuntu`。
- 旧源机四个生产单元 `nanobot-gateway`、`codex-listener`、`daily-digest.timer`、`hera-skills-backup.timer` 已 stop + disable，文件保留为离线回滚点。
- 当前恢复脚本支持 `--target-home <path>` 与 `--defer-start`；OCI 影子恢复使用 `/home/ubuntu/nanobot-workspace-skills/scripts/bootstrap_restore.sh --user ubuntu --target-home /home/ubuntu --defer-start`，避免双活。
- 迁移前恢复脚本修复：`dbe81b6` 修正 Node 22 临时下载文件 checksum 校验；`9ea7053` 将 npm global helper CLI 链到 `/usr/local/bin`，并阻止 Xray 默认服务在 deferred restore 后保持 active。
- 迁移锚点：pre-migration snapshot `e7fdb42`，pre-cutover snapshot `47293dc`，final OCI post-change snapshot `97a5f17`。
- final OCI snapshot manifest：`source_home=/home/ubuntu`，`nanobot.dirty_snapshot=false`，`codex-listener.dirty_snapshot=false`；媒体缓存 90 个文件，单文件 `>5 MiB` 为 0。

## 快照覆盖面

### ✅ 纳入快照

| 类别 | 内容 |
|---|---|
| 技能 | `skills/` 全量 |
| 用户 overlay | `profiles/hera/home_overlay/`（config.json、workspace、bin、auth state 等） |
| 系统 overlay | `profiles/hera/root_overlay/`（systemd units、`/etc/default/nanobot`、journald conf） |
| 语义记忆 | `profiles/hera/mem0/semantic_memories.json` |
| Secrets | `profiles/hera/secrets/` |
| GitHub CLI auth | `~/.config/gh/config.yml`、`~/.config/gh/hosts.yml`，权限 `600`，用于恢复机继续 push snapshot |
| 源码锁定 | `manifests/repos.lock.yaml`（区分 `upstream` 与 `bundled` repo，并记录 `bundle_path`） |
| Helper CLI 版本 | `manifests/repos.lock.yaml -> helper_clis`（Node + 当前 source-machine PATH 实际命中的 `gws` / `summarize` / `codex` 版本） |
| 登录态 | `~/.nanobot/weixin/`、`~/.nanobot/bilibili-auth/`、`~/.config/gws/`、`~/.config/toot/` |
| Codex 最小运行态 | `~/.codex/config.toml`、`version.json`、`skills/`、`superpowers/`、`vendor_imports/`、`auth.json`、`.credentials.json` |
| 会话历史 | `~/.nanobot/workspace/sessions/` |
| 短期记忆 sidecar | `~/.nanobot/workspace/memory/sessions/`（存在时随 workspace 一起备份） |
| `/new` close-job 运行态 | `~/.nanobot/workspace/.state/session-close/`（存在时随 workspace 一起备份） |
| durable archive | `~/.nanobot/workspace/memory/history.jsonl`（raw fallback 降级成功与 `session_close.archive_degraded` 审计字段都在这里） |
| Cron 注册 | `~/.nanobot/workspace/cron/jobs.json` |
| 去重状态 | `services/mastodon-daily-share/state.json`、`services/bilibili-daily-share/state.json` |
| Telegram 重试队列 | `~/.nanobot/state/telegram_outbox.json` |
| 媒体缓存 | `~/.nanobot/media/` 中单文件 `<= 5 MiB` 的媒体文件，保留 channel 子目录结构 |
| Dream 版本历史 | `profiles/hera/home_overlay/.nanobot/workspace/.dream_git.tgz`（恢复时还原到 `~/.nanobot/workspace/.git`） |
| 运维脚本 | `~/.local/bin/upload_skills_backup.sh`、`~/.local/bin/local_rsync_stack_restore.sh` |
| 运行源码快照 | `profiles/hera/repo_sources/nanobot/`、`profiles/hera/repo_sources/codex-listener/`，由 `manifests/repos.lock.yaml` 锁定 commit / branch / dirty 状态 |

### ❌ 不纳入快照

| 内容 | 原因 |
|---|---|
| `~/.nanobot/weixin-auth/` | legacy bridge 时代状态，仅作迁移来源，不再作为正式快照输出 |
| `~/.nanobot/media/` 中单文件 `> 5 MiB` 的文件 | 控制 GitHub snapshot 体积；历史文本仍会保留本地引用，但大媒体文件恢复后不保证存在 |
| `~/.nanobot/media/**/*.lock`、`*.tmp`、`*.part` | 运行期临时/锁文件 |
| `~/.nanobot/state/mem0/` | 不做 raw 快照；正式基线是 `semantic_memories.json` 逻辑导出 |
| `profiles/hera/home_overlay/.nanobot/workspace/memory/MEMORY.md` 的 live 内容 | snapshot 会保留占位空文件；当前长期记忆真相面是 Mem0 + `history.jsonl` |
| `~/.nanobot/backup/update-*` | 本地升级回滚档案，体积大，继续视为运维侧材料而非正式灾备面 |
| `~/.nanobot/venvs/` | helper 运行时环境，恢复时按 lockfile / pip 重建 |
| `~/.codex/sessions/`、`logs_*.sqlite`、`state_*.sqlite`、`cache/`、`history.jsonl`、`shell_snapshots/` | Codex 只保留最小可运行态，不备份历史/缓存 |
| `last_prepare.json` | 短期 callback 缓存 |
| `bilibili-auth/qr.png` | 临时二维码 |
| `hera-local-rsync-backup.*` 活动链路 | 已退役；系统里只保留 `.retired` 单元和 `local_rsync_stack_restore.sh` 操作材料，当前没有活动 backup timer，也没有 `local_rsync_stack_backup.sh` |
| Google Drive / rclone 副本 | 2026-06-04 需求撤回；不作为当前备份覆盖面 |
| `node_modules` / `__pycache__` | 可重建 |
| 系统日志（journald） | 不属于应用层 |

---

## 恢复语义

| 原则 | 说明 |
|---|---|
| bundled-source restore | 默认按 `bundle_path` 里的源码快照恢复，单一控制仓就是主要 restore 真相面 |
| target home 自适应 | 新机器不再假定 `/home/Hera`；恢复时用 `--target-home` 或 `getent passwd` 发现目标 home，并重写 systemd、home overlay、`/etc/default/nanobot` 等路径 |
| deferred restore | 影子恢复用 `--defer-start`，只恢复文件、权限、venv、Mem0、systemd unit，不 enable/start Telegram/Weixin/Email/cron 主链路 |
| upstream 协同 | `track_mode=upstream` 的仓库会先 clone upstream，再覆盖 bundled source，恢复后保持 clean repo |
| dirty 也恢复 | 如果源码仓在快照时有未提交改动，恢复脚本会带回那个精确的 bundled worktree |
| 全栈冻结快照 | 备份前先停 `daily-digest.timer` / `hera-skills-backup.timer`，再整栈 stop `nanobot-gateway` → `codex-listener` |
| 健康门恢复 | 备份收尾与恢复上线都按 `codex-listener` → `nanobot-gateway` 拉起，并要求 listener health、Telegram connect、gateway 的 WeChat long-poll 启动日志全部通过，且不能出现 `WeChat login failed` |
| 失败重试一次 | 首次整栈拉起失败会自动再完整 stop/start 一次；第二次仍失败则脚本非零退出 |
| overlay 覆盖 | sessions 按快照版本覆盖，不做 append 合并 |
| auth 可能过期 | `weixin`、`bilibili-auth`、`gws`、`toot` 会恢复，但 token 过期需重新授权 |
| legacy 兼容迁移 | 如果旧快照里只有 `weixin-auth`，恢复时会自动迁移成 `~/.nanobot/weixin/account.json` |
| Telegram 裸连 | 默认不启用 Xray 代理，`xray-client-telegram` 只保留作回滚件 |
| Mem0 导入 | 从 `semantic_memories.json` 做逻辑导入，`MEMORY.md` 不是主记忆来源，也不保留 raw `history.db/qdrant` 内部状态 |
| `/new` 降级审计 | LLM archive 失败但 raw archive 成功时仍恢复为成功归档；`history.jsonl` 中的 `session_close.archive_degraded=true` / `archive_fallback=raw` 是审计面，raw 对话原文不直接导入 Mem0 |
| Telegram retry state | `~/.nanobot/state/telegram_outbox.json` 会随 home overlay 恢复，避免重试队列静默丢失 |
| 媒体恢复 | `~/.nanobot/media/` 随 home overlay 恢复，但只覆盖单文件 `<= 5 MiB` 的 snapshot 内容；大文件媒体仍视为可丢弃缓存 |
| Dream 历史恢复 | `workspace/.git` 不走通用 rsync，而是由 `.dream_git.tgz` 单独归档并恢复；老快照没有它时仍可恢复，只是没有历史版本 |
| venv 重建 | bilibili-cli 按 lockfile 重建（固定 httpx backend），mastodon-cli / gws / summarize 全部重装 |
| Helper CLI 锁版本 | Node 与 `gws` / `summarize` / `codex` 按 `helper_clis` 精确版本安装，不再默认装最新 |
| Codex 最小恢复 | 恢复 `~/.codex` 的最小运行态并验证 `codex --version`，但不恢复 `sessions/` 历史 |
| `restore_url` 兼容字段 | 旧字段仍保留在 manifest，但主要用于审计和兼容旧恢复流；`nanobot` / `codex-listener` 这里也统一写官方仓，不再回退到个人 fork |
| snapshot 自动提交 | `snapshot_source_machine.sh` 会在备份仓创建 Git commit 并 push，随后按健康门恢复运行栈 |
| 当前 OCI post-change snapshot 基线 | 2026-06-14 final snapshot `97a5f17` 捕获 OCI 生产机状态，manifest 记录 `source_home=/home/ubuntu`、`nanobot.dirty_snapshot=false`、`codex-listener.dirty_snapshot=false`；`~/.nanobot/media/` 纳入 90 个单文件 `<= 5 MiB` 的媒体文件，总计约 15 MiB |

当前 repo 分类：

- `nanobot`、`codex-listener`：`track_mode=upstream`

历史说明：

- 2026-04-12 之前的旧快照可能仍包含 `nanobot-telegram-planbridge`
- 当前默认快照和默认 restore 已不再包含 `nanobot-telegram-planbridge`

默认来源约定：

- `nanobot` → `HKUDS/nanobot`
- `codex-listener` → `TalexCK/Codex-Listener`

---

## 快照触发

- 自动：`hera-skills-backup.timer` 每 3 天运行 `snapshot_source_machine.sh`
- 自动快照期间会短暂冻结两个 timer 并整栈重启；这是当前设计，不是异常 crash
- 备份成功后会自动生成 snapshot commit 并 push 到当前分支
- 健康门当前同时兼容旧的 `WeChat channel starting with long-poll...` 和当前 `channel starting with long-poll...` 日志串
- 旧 `hera-local-rsync-backup.timer` 当前未安装/未启用；如果只看到 `.retired` 文件，这是预期状态
- 运维约定：正式快照前应先清理并提交 `nanobot` 与 `nanobot-ops-wiki.wiki`，避免接受脏源仓快照
- wiki 仍只靠远端 Git，不属于 snapshot/restore 真相面；但正式备份前后都应先 push，避免文档状态落后于机器真相
- 当前没有 Drive post-upload 接线；`hera-skills-backup.timer` 仍只执行 GitHub snapshot 主路径和运行栈健康门
- 手动：

```bash
cd ~/nanobot-workspace-skills
./scripts/snapshot_source_machine.sh
```

## 恢复入口

```bash
git clone https://github.com/jacob-sheng/nanobot-workspace-skills.git
cd nanobot-workspace-skills
sudo ./scripts/bootstrap_restore.sh --user <linux-user> --target-home <home-path>
```

详细恢复流程见 [Quick Start](Quick-Start) §1-§3。
