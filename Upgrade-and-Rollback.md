# Upgrade and Rollback

高风险改动的检查点和回滚锚点。

---

## 2026-06-14 OCI 迁移

- 目标机：OCI `161.33.158.89`，初始 SSH 用户 `ubuntu`，运行用户/home 为 `ubuntu` / `/home/ubuntu`。
- 源机状态：切换后 `nanobot-gateway`、`codex-listener`、`daily-digest.timer`、`hera-skills-backup.timer` 已 stop + disable，文件不删，作为离线回滚点。
- 恢复脚本补强：
  - `75f6e13` 增加 `--target-home` / `--defer-start` 和 GH CLI auth snapshot/restore 面。
  - `dbe81b6` 修正 Node 22 tarball 下载到临时路径后的 checksum 校验。
  - `9ea7053` 将 `codex` / `gws` / `summarize` 链到 `/usr/local/bin`，并确保 deferred restore 后默认 `xray.service` 不保持 active。
- pre-migration snapshot：`e7fdb42`；pre-cutover snapshot：`47293dc`。
- codex-listener 迁移修正：源机 `b6de12c` 将 `Codex-Listener` skill 示例路径改为 `$HOME/.nanobot/workspace`；OCI runtime 等价树为 `ffee690`。
- final OCI post-change snapshot：`97a5f17`，manifest 记录 `source_home=/home/ubuntu`、`nanobot.dirty_snapshot=false`、`codex-listener.dirty_snapshot=false`。
- 切换后验证：OCI `nanobot-gateway`、`codex-listener`、`daily-digest.timer`、`hera-skills-backup.timer` active；`systemctl --failed` 为 0；`dpkg --audit` clean；`apt list --upgradable` 为 0；Telegram `getMe` 正常；SMTP SSL login 正常；IMAP TLS login/select 正常；gateway 日志有 Telegram connected 和 Weixin long-poll，无新的 `NO_SHARE`、`All clear`、`一切正常`、`WeChat login failed`、traceback/critical/error。
- 回滚：旧源机仍保留完整文件和服务单元；如需回滚，在 OCI 停止四个生产单元并在旧源机重新 enable/start 四个单元。不要同时启动两边 Telegram/Weixin/Email/cron。

## nanobot 上游更新

```bash
cd /opt/ai-stack/nanobot
git fetch origin
git merge origin/main
```

> 当前机器里，`nanobot` 和 `codex-listener` 的默认跟踪源都应收敛到官方 `origin`；`fork` / `github-backup` 只保留作审计 remote。默认恢复链路已经不再包含 `nanobot-telegram-planbridge`。

当前合并便利性审查结论：

- `/new` 收敛后，`nanobot/command/builtin.py` 和 `session_memory/*` 的局部冲突面已经缩小
- 未来上游合并的主要高风险区仍是：
  - `nanobot/agent/memory.py`
  - `nanobot/agent/loop.py`
  - `nanobot/channels/telegram.py`
  - `nanobot/cli/commands.py`
- 当前策略是不再继续扩大 nanobot 核心 patch 面；优先把灾备、文档和恢复契约补齐
- 2026-04-25 额外确认：`nanobot/cli/commands.py` 是 cron 系统任务接线热点；内置 `dream` 必须走 `system_event -> agent.dream.run()`，不能回退到普通 `agent.process_direct()` 对话路径
- 2026-04-25 再次合并到 `origin/main@830211b` 后，上述约束仍保持有效；本轮全量 `pytest` 通过后再允许提交和快照
- 2026-04-26 小步吸收到 `origin/main@fd3d7ea` 后，新增 `ask_user` 工具已保留；当前结论是它没有打坏本机 `/new`、cron Dream、Telegram/Weixin 常规体验
- 2026-04-26 同时确认：邮件附件出站缺口仍在上游 `email` channel / `email-ops` 发信路径里，本轮不修，只记录为待上游或单独本地补丁处理
- 2026-04-30 吸收到 `origin/main@3c20d161` 时继续采用“前后双快照”流程；pre-merge 灾备 commit 是 `8000ba0`
- 2026-04-30 本轮新增上游 provider factory/runtime refresh、WebUI settings、cron channel metadata/session-key、max-message replay、heartbeat deliverability、Discord/Feishu/Slack/MS Teams 修复；本地 Mem0、Dream semantic_only、cron Dream 直接执行、async `/new`、Weixin、email whitelist + `email-ops` 均保留
- 2026-04-30 验证基线：全量 Python `pytest` 为 `2619 passed, 5 skipped`；WebUI `npm test` 为 `44 passed`；`npm run build` 通过，仅有 Vite chunk-size warning
- 2026-05-07 吸收到 `origin/main@536c456e` 后，新增上游 runner/tool safety、cron 持久化/坏文件保护、Dream cursor completed-batch 修复、channel allowlist/logging 修复、WebUI auth/bootstrap/title/streaming UX；本地 Mem0、Dream semantic_only、cron Dream 直接执行、async `/new`、`/switch`、Weixin、email whitelist + workspace `email-ops` 均保留
- 2026-05-07 验证基线：全量 Python `pytest` 为 `2799 passed, 5 skipped`；WebUI `npm test` 为 `65 passed`；`npm run build` 通过，仅有既有 Vite chunk-size warning
- 2026-05-07 备份脚本健康门已兼容当前 Weixin 日志串 `channel starting with long-poll...`；不再只匹配旧的 `WeChat channel starting with long-poll...`
- 2026-05-30 先完成 Debian security package 更新，再吸收到 `origin/main@b2e43955`；pre-change snapshot 是 `c1e464d`，安全锚点是 `safe-update-20260530-premerge-main`，集成分支是 `integrate-20260530-origin-main`，merge commit 是 `e81aeca5`，本地文档提交是 `512bc960`
- 2026-05-30 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、raw fallback degraded success、`/switch`、Dream `semantic_only`、cron Dream direct runtime、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 cron-based heartbeat、CLI Apps/MCP 统一、MCP presets、workspace access controls、Telegram webhook/ordered queue、WebUI media/workspaces/settings、provider `apiType` / `extraBody`、Step Plan、goal/subagent/concurrency、document extraction toggle、security/network fixes
- 2026-05-30 验证基线：focused tests 为 `114 passed` / `27 passed` / `91 passed, 62 deselected` / `255 passed` / `95 passed` / `554 passed` / `94 passed`；全量 Python `pytest` 为 `3882 passed, 3 skipped`；workspace tests 为 `12 passed`；WebUI `npm test` 为 `26 files passed, 268 tests passed`；`npm run build` 通过，仅 Vite chunk-size warning；系统 post-check 为无可升级包、`dpkg --audit` clean、failed units 为 0
- 2026-05-30 服务状态：重启后 `nanobot-gateway` / `codex-listener` 均 active；gateway 日志有 `weixin | channel starting with long-poll...` 和 Telegram connected；低污染探测 `nanobot status` / `nanobot channels status` / Telegram `getMe` / 邮件 TLS connect 通过；AxonHub `/v1/models` 返回 `403 Forbidden`，按模型列表端点拒绝记录而非服务失败；post-change snapshot 是 `08d03bb`，捕获 `nanobot main@512bc960` 且 manifest 记录 `dirty_snapshot=false`
- 2026-06-01 吸收到 `origin/main@0c6ce80a`；pre-change snapshot 是 `e5ac585`，安全锚点是 `safe-update-20260601-premerge-main`，集成分支是 `integrate-20260601-origin-main`，merge commit 是 `de4a0bb9`，本地文档提交是 `ea1f1330`
- 2026-06-01 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、raw fallback degraded success、`/switch`、Dream `semantic_only`、cron Dream direct runtime、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 heartbeat hardening、v0.2.1 release notes、WebUI attachment/activity/settings polish、session turn-continuation、WebSocket/settings route extraction、provider/tool hardening、Matrix fixes、transcript/history improvements
- 2026-06-01 heartbeat 误发根因：旧空 `HEARTBEAT.md` 模板未被上一版 gateway cron heartbeat 识别为空任务，模型生成 `All clear.` / `一切正常`，且旧路径依赖 evaluator 后置抑制；本轮采用上游 `_heartbeat_has_active_tasks()`、`default_notify=False` 和 message-tool suppress-delivery 后，live `HEARTBEAT.md` 判定为 no active tasks
- 2026-06-01 验证基线：heartbeat/cron/Dream focused tests 为 `24 passed, 63 deselected`；evaluator/message-tool focused tests 为 `30 passed`；merge-risk focused tests 为 `502 passed, 5 warnings`；全量 Python `pytest` 为 `3925 passed, 3 skipped, 127 warnings`；workspace tests 为 `12 passed`；WebUI `npm test` 为 `26 files passed, 306 tests passed`；`npm run build` 通过，仅 Vite chunk-size warning；系统 post-check 为无可升级包、`dpkg --audit` clean、failed units 为 0
- 2026-06-01 服务状态：重启后 `nanobot-gateway` / `codex-listener` 均 active；gateway 日志有 `weixin | channel starting with long-poll...` 和 Telegram connected；低污染探测 `nanobot status` / `nanobot channels status` / Telegram `getMe` / 邮件 TLS connect 通过；重启后日志没有新的 `Response to telegram:user: All clear` / `一切正常`；post-change snapshot 是 `1125973`，捕获 `nanobot main@ea1f1330` 且 manifest 记录 `dirty_snapshot=false`
- 2026-06-02 吸收到 `origin/main@456ed77e`；pre-change snapshot 是 `459d447`，安全锚点是 `safe-update-20260602-premerge-main`，集成分支是 `integrate-20260602-origin-main`，merge commit 是 `031e02fd`，本地文档提交是 `de8d4463`
- 2026-06-02 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、raw fallback degraded success、`/switch`、Dream `semantic_only`、cron Dream direct runtime、heartbeat 空任务不调用模型不外发、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 runtime event bus / WebUI state 解耦、WebSocket HTTP handler 拆分、WebUI prompt rail / media replay / startup fetch 修复、memory cursor allocation 串行化、Volcengine web search provider、DingTalk group isolation、Napcat channel、read_file offload loop fix
- 2026-06-02 主要冲突决策：`nanobot/agent/loop.py` 采用上游 runtime event bus 和 WebUI event subscription，同时保留本地 session close jobs、session scratchpad coordinator、semantic memory tools、inbound `session_metadata`、auto-capture；`nanobot/agent/memory.py` 采用上游 append lock 串行化 cursor+history 写入，同时保留本地结构化 `session_close`、raw fallback degraded 审计字段、Dream semantic state、transient-session policy、Mem0/NIM hooks
- 2026-06-02 验证基线：runtime/WebUI focused `229 passed`；memory/session/`/new` `86 passed`；heartbeat/cron/Dream `45 passed, 92 deselected`；channels `219 passed, 5 warnings`；tools `214 passed`；security/workspace/runner `117 passed`；providers `297 passed`；WebUI backend `101 passed`；全量 Python `pytest` 为 `3950 passed, 3 skipped, 133 warnings`；workspace tests 为 `12 passed`；WebUI `npm test` 为 `26 files passed, 320 tests passed`；`npm run build` 通过，仅 Vite chunk-size warning；系统 post-check 为无可升级包、`dpkg --audit` clean、failed units 为 0
- 2026-06-02 服务状态：重启后 `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 均 active；gateway 日志有 `weixin | channel starting with long-poll...` 和 Telegram connected；低污染探测 `nanobot status` / `nanobot channels status` / Telegram `getMe` / 邮件 TLS connect 通过；live `HEARTBEAT.md` 判定为 no active tasks；重启后日志没有新的 `All clear` / `一切正常` 外发；post-change snapshot 是 `0d0f588`，捕获 `nanobot main@de8d4463` 且 manifest 记录 `dirty_snapshot=false`
- 2026-06-04 吸收到 `origin/main@d0eba7cd`；pre-change snapshot 是 `0829112`，安全锚点是 `safe-update-20260604-premerge-main`，集成分支是 `integrate-20260604-origin-main`，merge commit 是 `0a91d0bf`，本地文档提交是 `90fa483f` 和 `38139932`
- 2026-06-04 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、raw fallback degraded success、`/switch`、Dream `semantic_only`、cron Dream direct runtime、heartbeat 空任务不调用模型不外发、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 Email 附件/进度抑制、Dream session/template 重构中不破坏本机体验的部分、session consolidated offset clamp、MCP reconnect、QQ pairing fix
- 2026-06-04 主要冲突决策：`nanobot/agent/memory.py` 保持本机 `Dream` class、`semantic_only`、structured `history.jsonl` / `session_close`、raw fallback degraded 审计与 Mem0/NIM hooks；`nanobot/agent/loop.py` 保留 session scratchpad/close-job/semantic memory wiring，同时吸收上游 ephemeral custom-tools flow；`nanobot/channels/email.py` 保留 owner/external whitelist/thread policy，同时吸收上游 outbound attachments 和 progress suppression；cron Dream 仍直接调用 `agent.dream.run()`，不走 `process_direct`
- 2026-06-04 验证基线：Dream+Email focused `71 passed`；cron/heartbeat/Dream CLI `24 passed`；session `/new`/close jobs `22 passed`；MCP reconnect/probe `42 passed`；offset/auto-compact `93 passed`；memory/session focused `67 passed`；restart/switch `21 passed`；Dream session/builtin/Dream `42 passed`；Telegram/Weixin/Email/QQ channels `225 passed`；provider/tool/API `646 passed`；WebUI backend/settings/API `87 passed`；全量 Python `pytest` 为 `3991 passed, 3 skipped, 126 warnings`；workspace tests 为 `12 passed`；WebUI `npm test` 为 `26 files passed, 320 tests passed`；`npm run build` 通过，仅 Vite chunk-size warning
- 2026-06-04 服务状态：重启后 `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 均 active；gateway 日志有 `weixin | channel starting with long-poll...` 和 Telegram connected；重启后日志没有新的 `All clear` / `一切正常` 外发；低污染探测 `nanobot status` / `nanobot channels status` / Telegram `getMe` 通过；SMTP TLS connect 通过；IMAP 993 TCP 可达但 TLS handshake 超时，记录为外部邮件 IMAP/network condition，不作为 nanobot 更新回归
- 2026-06-04 Google Drive 备份通道需求已撤回；本轮不新增 GDrive/rclone 备份，不生成 rclone remote / crypt recovery 文件；此前为评估安装的 Debian `rclone` 已 purge，系统包最终仍保持无新增备份组件
- 2026-06-04 post-change snapshot 是 `49d91fe`，捕获 `nanobot main@38139932` 且 manifest 记录 `dirty_snapshot=false`；snapshot 健康门一次通过，恢复后 `nanobot-gateway` / `codex-listener` / 两个 timer 均 active，post-snapshot 日志仍无 heartbeat 误发或错误模式
- 2026-06-06 吸收到 `origin/main@73353785`；pre-change snapshot 是 `fc254ff`，安全锚点是 `safe-update-20260606-premerge-main`，集成分支是 `integrate-20260606-origin-main`，merge commit 是 `95f39ce0`，本地文档提交是 `85617151` 和 `e27771d0`
- 2026-06-06 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、raw fallback degraded success、`/switch`、Dream `semantic_only`、cron Dream direct runtime、heartbeat 空任务不调用模型不外发、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 `/skill` 命令、WebUI 新聊天快捷键/刷新持久化、Telegram/Weixin DM pairing 修复、custom image-generation provider、Azure AAD auth、run-level hook lifecycle、uv pip fallback、SDK teardown/MCP close、Feishu mention parsing
- 2026-06-06 主要冲突决策：`nanobot.agent.__init__` 保留本地 `AgentLoop` / `Dream` lazy export，同时加入上游 `AgentRunHookContext`；Telegram command routing 同时保留本地 `/switch` 并吸收上游 `/skill`，同时保留私聊 topic 隔离和吸收 unauthorized-DM pairing code；`command/builtin.py` 同时保留 Dream underscore aliases 与 `/skill`；`nanobot.Nanobot` 吸收 `aclose()` / async context manager
- 2026-06-06 验证基线：`py_compile` 和 `git diff --check` 通过；focused tests 为 `10 passed` / `39 passed` / `49 passed` / `89 passed` / `58 passed` / `100 passed` / `409 passed` / `113 passed` / `101 passed`；全量 Python `pytest` 为 `4039 passed, 3 skipped, 125 warnings`；workspace tests 为 `12 passed`；WebUI `npm test` 为 `26 files passed, 325 tests passed`；`npm run build` 通过，仅 Vite chunk-size warning
- 2026-06-06 运行态复核：重启后 `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 均 active；gateway 日志有 `weixin | channel starting with long-poll...` 和 Telegram connected；重启后日志没有新的 `All clear` / `一切正常` 外发，也没有 `WeChat login failed`、traceback、critical、error、exception、failed 等错误模式；低污染探测 `nanobot status`、`nanobot channels status`、Telegram `getMe`、SMTP TLS、IMAP TLS 均通过；系统复核为无可升级包、`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`、`dpkg --audit` clean、failed units 为 0
- 2026-06-06 post-change snapshot 是 `af42eea`，捕获 `nanobot main@e27771d0` 且 manifest 记录 `dirty_snapshot=false`；snapshot 健康门一次通过，恢复后 `nanobot-gateway` / `codex-listener` / 两个 timer 均 active，post-snapshot 日志仍无 heartbeat 误发或错误模式；post-snapshot 低污染探测 `nanobot status`、`nanobot channels status`、Telegram `getMe`、SMTP TLS、IMAP TLS 均通过
- 2026-06-13 吸收到 `origin/main@7ff8e02e`；pre-change snapshot 是 `9789e15`，安全锚点是 `safe-update-20260613-premerge-main`，集成分支是 `integrate-20260613-origin-main`，merge commit 是 `b455337e`
- 2026-06-13 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、raw fallback degraded success、`/switch`、Dream `semantic_only`、cron Dream direct runtime、heartbeat 空任务不调用模型不外发、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 Email post-action/IMAP MOVE、WebUI fork/segmented transcript、cron session binding、provider fallback/stream timeout、Telegram code-block splitting、StepFun/SiliconFlow ASR、Exa/Bocha search、多 custom OpenAI-compatible provider、session key/archive 修复
- 2026-06-13 主要冲突决策：接受上游删除 `desktop/`；`context.py` 采用 session-scoped recent history；`loop.py` 保留本地 semantic memory、close-job 和 max tool-result truncation，同时吸收上游 `cron_history_overrides` 与 orphaned tool-result dropping；`memory.py` 保留 raw fallback degraded success，同时吸收 `session_key` archive/history；`session_memory/coordinator.py` 对 archive callable 传递 `session_key`；cron 采用 session-bound ownership，同时保留本地 curated/legacy delivery；Email 保留 owner/external whitelist/thread policy，同时吸收 post-action helper；Telegram 采用 fenced-code-aware splitting；WebUI voice button 恢复 `title` 属性
- 2026-06-13 验证基线：`py_compile` 和 `git diff --check` 通过；focused tests 为 `91 passed` / `30 passed` / `61 passed` / `144 passed` / `151 passed` / `276 passed` / `220 passed` / `290 passed`；全量 Python `pytest` 为 `4323 passed, 3 skipped, 124 warnings`；workspace tests 为 `13 passed`；WebUI `npm test` 为 `27 files passed, 395 tests passed`；`npm run build` 通过，仅 markdown vendor circular chunk 和 Vite chunk-size warnings
- 2026-06-13 运行态复核：重启后 `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 均 active；gateway 日志有 `weixin | channel starting with long-poll...` 和 Telegram connected；重启后日志没有新的 `All clear` / `一切正常` 外发，也没有 `WeChat login failed`、traceback、critical、error、failed 等错误模式；低污染探测 `/opt/ai-stack/nanobot/.venv/bin/nanobot status`、`channels status`、Telegram `getMe`、SMTP TLS、IMAP TLS 均通过；系统复核为无可升级包、`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`、`dpkg --audit` clean、failed units 为 0
- 2026-06-13 apt 记录：升级 `libssl-dev`、`libssl3t64`、`openssl-provider-legacy`、`openssl` 到 `3.5.6-1~deb13u2`；手工 Node 22 与用户级 `@openai/codex` 未改动；未执行 `full-upgrade`
- 2026-06-13 post-change snapshot 是 `7ef887e`，捕获 `nanobot main@89dd308c` 且 manifest 记录 `dirty_snapshot=false`；snapshot 健康门一次通过，恢复后 `nanobot-gateway` / `codex-listener` / 两个 timer 均 active，post-snapshot 日志仍无 heartbeat 误发或错误模式；media overlay 纳入 90 个单文件 `<= 5 MiB` 的媒体文件，总计约 15 MiB
- 2026-06-13 NO_SHARE / Dream / Archive hotfix：pre-change snapshot 是 `a24b188`，nanobot 修复 commit 是 `00052f09`；根因是上游 cron session binding 让 curated share 进入 bound cron auto-publish 前置路径，以及手动 `/dream` 仍走旧 `process_direct + dream.md` prompt 路径；修复后 `mastodon_daily_share` / `bilibili_daily_share` 先走 isolated transient/ephemeral cron execution，静默 provider retry-wait notice，suppress `message` tool delivery，最终只由 curated-share handler 发布并保留 origin metadata，`NO_SHARE` 完全静默；手动 `/dream` 改为异步调用 `loop.dream.run()`，pending-at-start 但 cursor 未推进时不误报完成，不再创建 `dream_*` prompt session；raw archive fallback 仍是 degraded success，只新增 sanitized LLM archive failure 日志
- 2026-06-13 hotfix 复核：两个只读 `gpt-5.5` subagent 额外指出 curated share retry-wait 绕过、origin metadata 缺失、稳定 transient cron session replay、手动 `/dream` false success、archive sanitizer 过宽等风险；这些点已在 `00052f09` 中修正。验证为 `py_compile` 通过、curated/bound cron focused `9 passed`、Dream/archive focused `56 passed`、archive sanitizer focused `2 passed`、`process_direct` media regression `1 passed`、全量 Python `pytest` `4331 passed, 3 skipped, 124 warnings`；重启后四个服务/timer active，日志有 Weixin long-poll 与 Telegram connected，且无新的 `Response to telegram:cron: NO_SHARE`、`All clear`、`一切正常`、traceback、critical、error；未发送 Telegram/Weixin/Email 真实测试消息；post-change snapshot 是 `8f4924f`，捕获 `nanobot main@00052f09` 且 manifest 记录 `dirty_snapshot=false`，media overlay 仍为 90 个单文件 `<= 5 MiB`，总计约 15 MiB
- 2026-06-09 吸收到 `origin/main@f3eb2aa0`；pre-change snapshot 是 `1f1df01`，安全锚点是 `safe-update-20260609-premerge-main`，集成分支是 `integrate-20260609-origin-main`，merge commit 是 `4909dc4a`，本地文档提交是 `611a8a29`
- 2026-06-09 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、raw fallback degraded success、`/switch`、Dream `semantic_only`、cron Dream direct runtime、heartbeat 空任务不调用模型不外发、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 OpenAI image 参数 null override、OpenAI-compatible `extra_query`、MCP unsafe HTTP/redirect guard、`reasoning_content` 空字符串保留、desktop/WebUI polish、WebUI token usage heatmap、shared voice input、transcription provider 扩展、OpenRouter STT、Xiaomi MiMo ASR、AssemblyAI transcription
- 2026-06-09 主要冲突决策：`nanobot/agent/runner.py` 保留本地 finalization retry failure 不打断用户 turn 的行为，同时吸收上游 token usage estimate；`nanobot/cli/commands.py` 保留 cron Dream direct runtime，同时吸收上游 proactive WebUI metadata 和 shutdown `close_mcp()` / `flush_all()`；`tests/cli/test_commands.py` 合并本地 cron/Dream/heartbeat 覆盖和上游 proactive WebUI metadata 覆盖
- 2026-06-09 验证基线：`py_compile` 和 `git diff --check` 通过；focused tests 为 `38 passed` / `176 passed` / `75 passed` / `117 passed` / `415 passed` / `122 passed`；全量 Python `pytest` 为 `4135 passed, 3 skipped, 125 warnings`；workspace tests 为 `13 passed`；WebUI `npm test` 为 `27 files passed, 375 tests passed`；`npm run build` 通过，仅 markdown vendor circular chunk 和 Vite chunk-size warnings
- 2026-06-09 运行态复核：重启后 `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 均 active；gateway 日志有 `weixin | channel starting with long-poll...` 和 Telegram connected；重启后日志没有新的 `All clear` / `一切正常` 外发，也没有 `WeChat login failed`、traceback、critical、error、exception、failed 等错误模式；低污染探测 `nanobot status`、`nanobot channels status`、Telegram `getMe`、SMTP TLS、IMAP TLS 均通过；系统复核为无可升级包、`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`、`dpkg --audit` clean、failed units 为 0
- 2026-06-09 apt 记录：Debian package indexes 已刷新且无可升级包；Google Cloud SDK apt source 当次超时，apt 使用旧索引；手工 Node 22 与用户级 `@openai/codex` 未改动；未执行 `apt upgrade`
- 2026-06-09 post-change snapshot 是 `44b0ce0`，捕获 `nanobot main@611a8a29` 且 manifest 记录 `dirty_snapshot=false`；snapshot 健康门一次通过，恢复后 `nanobot-gateway` / `codex-listener` / 两个 timer 均 active，post-snapshot 日志仍无 heartbeat 误发或错误模式；media overlay 纳入 90 个单文件 `<= 5 MiB` 的媒体文件，总计约 15 MiB
- 2026-05-24 先完成 Debian package 更新，再吸收到 `origin/main@ec992322`；pre-change snapshot 是 `53d7169`，安全锚点是 `safe-update-20260524-premerge-main`，集成分支是 `integrate-20260524-origin-main`，merge commit 是 `3f902538`
- 2026-05-24 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、`/switch`、Dream `semantic_only`、cron Dream direct runtime、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 pairing、goal/long_task、CLI apps、Signal channel、provider image-generation、Weixin poll expiry 修复、WebUI streaming/sidebar/settings、exec/web safety hardening
- 2026-05-24 验证基线：focused tests 为 `322 passed` / `1096 passed`；全量 Python `pytest` 为 `3709 passed, 3 skipped`；workspace tests 为 `12 passed`；WebUI `npm test` 为 `189 passed`；`npm run build` 通过，仅 KaTeX/React warnings 与既有 Vite chunk-size warning；系统 post-check 为无可升级包、`dpkg --audit` clean、failed units 为 0
- 2026-05-24 服务状态：重启后 `nanobot-gateway` / `codex-listener` 均 active；gateway 日志有 `weixin | channel starting with long-poll...` 和 Telegram connected；低污染探测 `nanobot status` / `nanobot channels status` / Telegram `getMe` / AxonHub `/v1/models` / 邮件 TLS connect 全部通过；post-change snapshot 是 `4f8f123`，捕获 `nanobot main@f5fc7e5c` 且 manifest 记录 `dirty_snapshot=false`
- 2026-05-14 先完成 Debian security package 更新，再吸收到 `origin/main@5d7f3f27`；pre-change snapshot 是 `4a111a4`，安全锚点是 `safe-update-20260514-premerge-main`，集成分支是 `integrate-20260514-origin-main`，merge commit 是 `0b8dfedd`
- 2026-05-14 本轮保留 AxonHub custom provider、Mem0/NVIDIA NIM、session scratchpad + promotion、async `/new`、`/switch`、Dream `semantic_only`、cron Dream direct runtime、Weixin direct channel、email whitelist + `email-ops`、Tavily grounding、disabled `google-workspace` / `Exa-Search`；吸收上游 RequestContext/tool-loader、`AgentProgressHook`、`/model` presets、fallback provider、WebUI live-thread/navigation 修复、MCP probe hardening
- 2026-05-14 验证基线：focused tests 为 `129 passed` / `407 passed` / `725 passed, 1 skipped`；全量 Python `pytest` 为 `3146 passed, 3 skipped`；workspace tests 为 `12 passed`；WebUI `npm test` 为 `107 passed`；`npm run build` 通过，仅 Vite chunk-size warning；系统 post-check 为无可升级包、`dpkg --audit` clean、failed units 为 0
- 2026-05-14 服务状态：重启后 `nanobot-gateway` / `codex-listener` 均 active；gateway 日志有 `weixin | channel starting with long-poll...`，最近日志扫描没有 `WeChat login failed` / traceback / error / critical match；post-change snapshot 是 `6bcd945`

**合并前确认**本地定制不被覆盖：

- AxonHub custom provider 路径
- Weixin direct-channel 兼容层（`mirrorWeixinAllowFrom`、legacy state migration）
- semantic memory / Mem0
- session scratchpad + promotion candidates
- async `/new` close-job 语义（立即开新会话、后台 finalize、`/new status`、`/new retry`）
- `Dream semantic_only`
- scheduled Dream 直接调用 Dream runtime，不产生普通 `cron_dream` 聊天回复
- `/new` 的“raw fallback 仍算 archive success”语义；降级成功时后台 notice 应提示 `Previous session archived with raw fallback.`，`session_close` 记录应带 `archive_degraded=true` / `archive_fallback=raw`
- Tavily grounding 与 `google-workspace` / `Exa-Search` disabled-skills 策略
- daily digest 双发

**合并后重查**：

- `LOCAL_PATCHES.md`
- `docs/memory.md`
- `README.md`
- `docs/weixin-bridge-maintenance.md`
- `~/nanobot-ops-wiki.wiki/`
- workspace prompt / skills 路由是否仍匹配

**升级收尾顺序**：

1. 先把 `/opt/ai-stack/nanobot` 提交并清干净
2. 再把 `~/nanobot-ops-wiki.wiki` 提交并清干净
3. 然后运行 `~/nanobot-workspace-skills/scripts/snapshot_source_machine.sh`
4. 最后确认 `~/nanobot-workspace-skills` 也保持 clean tree

2026-04-25 这轮 `830211b` 合并后的最小收尾记录应包含：

- nanobot merge commit
- 全量测试结果（当前基线：`2372 passed, 5 skipped`）
- snapshot commit
- wiki commit
- `nanobot-gateway` / `codex-listener` 服务状态

2026-04-26 这轮 `fd3d7ea` 小步吸收后的最小收尾记录应包含：

- nanobot merge commit
- 热点回归结果：
  - `tests/agent/test_ask_user.py`
  - `tests/cli/test_commands.py -k "cron or gateway or new"`
  - `tests/command/test_builtin_dream.py`
  - `tests/cron/test_cron_service.py`
  - `tests/agent/test_loop_progress.py tests/agent/test_loop_save_turn.py tests/agent/test_unified_session.py`
  - `tests/channels/test_telegram_channel.py tests/channels/test_email_channel.py`
  - `tests/test_msteams.py`
  - `tests/agent/test_dream.py tests/agent/test_consolidator.py tests/session_memory tests/utils/test_email_ops.py`
- snapshot commit
- wiki commit
- `nanobot-gateway` / `codex-listener` 服务状态

2026-04-30 这轮 `3c20d161` 吸收后的最小收尾记录应包含：

- pre-merge snapshot commit：`8000ba0`
- nanobot merge commit
- post-merge snapshot commit
- wiki commit
- 全量 Python / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` 服务状态

2026-05-07 这轮 `536c456e` 吸收后的最小收尾记录应包含：

- pre-merge snapshot commit：`6ccfea6`
- nanobot merge commit：`42d88499`
- post-merge snapshot commit：`143dec3`
- 灾备脚本健康门兼容修复 commit：`64ff602`
- 全量 Python / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` 服务状态
- WebUI 若未来开放 LAN/公网，先配置 websocket `tokenIssueSecret` 或 static token；本轮未改变当前 runtime config

2026-05-14 这轮 `5d7f3f27` 吸收后的最小收尾记录应包含：

- apt 升级结果：21 个 Debian security packages 已升级；无剩余 upgradable packages；`dpkg --audit` clean；failed units 为 0；手工 Node 22 未改动
- pre-change snapshot commit：`4a111a4`
- nanobot merge commit：`0b8dfedd`
- post-change snapshot commit：`6bcd945`
- wiki commit：`c4e90f6` + post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` 服务状态与 Weixin long-poll 日志
- `docs/weixin-bridge-maintenance.md` 本轮仍不存在；以 `Weixin-Runbook.md` 为准

2026-05-24 这轮 `ec992322` 吸收后的最小收尾记录应包含：

- apt 升级结果：66 个 Debian packages 已升级；无剩余 upgradable packages；`dpkg --audit` clean；failed units 为 0；手工 Node 22 未改动
- pre-change snapshot commit：`53d7169`
- nanobot merge commit：`3f902538`
- post-change snapshot commit：`4f8f123`
- wiki commit：`9d6529f` + post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` 服务状态与 Weixin long-poll 日志
- 低污染探测：Telegram `getMe`、AxonHub `/v1/models`、邮件 TLS connect
- `docs/weixin-bridge-maintenance.md` 本轮仍不存在；以 `Weixin-Runbook.md` 为准

2026-05-30 这轮 `b2e43955` 吸收后的最小收尾记录应包含：

- apt 升级结果：`linux-libc-dev` 到 `6.12.90-2`，`node-shell-quote` 到 `1.7.4+~1.7.1-1+deb13u1`；无剩余 upgradable packages；`dpkg --audit` clean；failed units 为 0；手工 Node 22 未改动
- pre-change snapshot commit：`c1e464d`
- nanobot merge commit：`e81aeca5`
- nanobot docs commit：`512bc960`
- post-change snapshot commit：`08d03bb`
- wiki commit：`da4d9f9` + post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` 服务状态与 Weixin long-poll 日志
- 低污染探测：`nanobot status`、`nanobot channels status`、Telegram `getMe`、邮件 TLS connect；AxonHub `/v1/models` 当前返回 `403 Forbidden`
- `docs/weixin-bridge-maintenance.md` 本轮仍不存在；以 `Weixin-Runbook.md` 为准

2026-06-01 这轮 `0c6ce80a` 吸收和 heartbeat 误发修复后的最小收尾记录应包含：

- apt 检查结果：索引已刷新；无剩余 upgradable packages；`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`；`dpkg --audit` clean；failed units 为 0；手工 Node 22 与用户级 `@openai/codex` 未改动
- pre-change snapshot commit：`e5ac585`
- nanobot merge commit：`de4a0bb9`
- nanobot docs commit：`ea1f1330`
- post-change snapshot commit：`1125973`
- wiki commit：`e804c75` + post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` 服务状态与 Weixin long-poll 日志
- heartbeat 根因和修复证据：live `HEARTBEAT.md` 判定为 no active tasks；重启后日志没有新的 `All clear` / `一切正常` 外发
- 低污染探测：`nanobot status`、`nanobot channels status`、Telegram `getMe`、邮件 TLS connect
- `docs/weixin-bridge-maintenance.md` 本轮仍不存在；以 `Weixin-Runbook.md` 为准

2026-06-02 这轮 `456ed77e` 吸收后的最小收尾记录应包含：

- apt 检查结果：索引已刷新；无剩余 upgradable packages；`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`；`dpkg --audit` clean；failed units 为 0；手工 Node 22 与用户级 `@openai/codex` 未改动
- pre-change snapshot commit：`459d447`
- nanobot merge commit：`031e02fd`
- nanobot docs commit：`de8d4463`
- post-change snapshot commit：`0d0f588`
- wiki commit：`5e67799` + post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 服务状态与 Weixin long-poll 日志
- heartbeat 证据：live `HEARTBEAT.md` 判定为 no active tasks；重启后日志没有新的 `All clear` / `一切正常` 外发
- 低污染探测：`nanobot status`、`nanobot channels status`、Telegram `getMe`、邮件 TLS connect
- `docs/weixin-bridge-maintenance.md` 本轮仍不存在；以 `Weixin-Runbook.md` 为准

2026-06-04 这轮 `d0eba7cd` 吸收后的最小收尾记录应包含：

- apt 检查结果：索引已刷新；无剩余 upgradable packages；`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`；`rclone` 因 GDrive 需求撤回已 purge；手工 Node 22 与用户级 `@openai/codex` 未改动
- pre-change snapshot commit：`0829112`
- nanobot merge commit：`0a91d0bf`
- nanobot docs commits：`90fa483f`、`38139932`
- post-change snapshot commit：`49d91fe`
- wiki commits：`609c992`、`842a2bf` + 本 post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 服务状态与 Weixin long-poll 日志
- heartbeat 证据：重启后日志没有新的 `All clear` / `一切正常` 外发
- 低污染探测：`nanobot status`、`nanobot channels status`、Telegram `getMe`、SMTP TLS connect；IMAP 993 TLS handshake 超时需作为外部邮件网络/服务条件跟踪
- `docs/weixin-bridge-maintenance.md` 本轮仍不存在；以 `Weixin-Runbook.md` 为准

2026-06-06 这轮 `73353785` 吸收后的最小收尾记录应包含：

- apt 检查结果：索引已刷新；无剩余 upgradable packages；`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`；手工 Node 22 与用户级 `@openai/codex` 未改动
- pre-change snapshot commit：`fc254ff`
- nanobot merge commit：`95f39ce0`
- nanobot docs commits：`85617151`、`e27771d0`
- post-change snapshot commit：`af42eea`
- wiki commits：`1cd08f6`、`67ba381` + 本 post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 服务状态与 Weixin long-poll 日志
- heartbeat 证据：重启后日志没有新的 `All clear` / `一切正常` 外发
- 低污染探测：`nanobot status`、`nanobot channels status`、Telegram `getMe`、SMTP TLS connect；IMAP 993 TLS handshake 若仍超时，继续作为外部邮件网络/服务条件跟踪
- `docs/weixin-bridge-maintenance.md` 本轮若仍不存在，以 `Weixin-Runbook.md` 为准

2026-06-09 这轮 `f3eb2aa0` 吸收后的最小收尾记录应包含：

- apt 检查结果：Debian 索引已刷新；Google Cloud SDK apt source 当次超时并沿用旧索引；无剩余 upgradable packages；`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`；手工 Node 22 与用户级 `@openai/codex` 未改动
- pre-change snapshot commit：`1f1df01`
- nanobot merge commit：`4909dc4a`
- nanobot docs commit：`611a8a29`
- post-change snapshot commit：`44b0ce0`
- wiki commits：`ea7e8f6` + 本 post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 服务状态与 Weixin long-poll 日志
- heartbeat 证据：重启后日志没有新的 `All clear` / `一切正常` 外发
- 低污染探测：`nanobot status`、`nanobot channels status`、Telegram `getMe`、SMTP TLS connect、IMAP TLS connect
- `docs/weixin-bridge-maintenance.md` 本轮若仍不存在，以 `Weixin-Runbook.md` 为准

2026-06-13 这轮 `7ff8e02e` 吸收后的最小收尾记录应包含：

- apt 升级结果：`libssl-dev`、`libssl3t64`、`openssl-provider-legacy`、`openssl` 升到 `3.5.6-1~deb13u2`；无剩余 upgradable packages；`apt-get -s upgrade` 为 `0 upgraded, 0 newly installed, 0 to remove`；`dpkg --audit` clean；手工 Node 22 与用户级 `@openai/codex` 未改动；未执行 `full-upgrade`
- pre-change snapshot commit：`9789e15`
- nanobot merge commit：`b455337e`
- nanobot docs commit：本轮 `LOCAL_PATCHES.md` commit
- post-change snapshot commit：`7ef887e`
- wiki commit：本轮文档 commit + post-snapshot follow-up
- 全量 Python / workspace tests / WebUI test / WebUI build 结果
- `nanobot-gateway` / `codex-listener` / `daily-digest.timer` / `hera-skills-backup.timer` 服务状态与 Weixin long-poll 日志
- heartbeat 证据：重启后日志没有新的 `All clear` / `一切正常` 外发
- 低污染探测：`/opt/ai-stack/nanobot/.venv/bin/nanobot status`、`channels status`、Telegram `getMe`、SMTP TLS connect、IMAP TLS connect
- `docs/weixin-bridge-maintenance.md` 本轮若仍不存在，以 `Weixin-Runbook.md` 为准

`working tree is dirty` 在快照阶段应视为流程没收干净；先处理源仓，再接受该次正式备份。这是运维规范，不是脚本硬拦截。
wiki 仍不是 snapshot/restore 真相面，但升级前后都要先 push，避免文档落后于机器真相。
旧 local-rsync 备份链路已退役；不要把 `hera-local-rsync-backup.*.retired` 或 `local_rsync_stack_restore.sh` 当作活动备份覆盖面。

## Node 22

| 项目 | 值 |
|---|---|
| 当前默认 | `/usr/local/bin/node`（v22） |
| 回滚锚点 | Debian 自带 `/usr/bin/node` |
| 回滚脚本 | `~/.nanobot/bin/rollback_node22.sh` |

> 任何涉及 Node 22 或 `summarize` 的变更，都要先确认 `summarize` 可正常运行。

当前 helper CLI restore 约定：

- `gws`、`summarize`、`codex` 改为按 `manifests/repos.lock.yaml -> helper_clis` 精确版本恢复
- `codex` 只恢复最小运行态，不恢复 `~/.codex/sessions/` 历史
- `mastodon`、`bilibili` 本轮不改恢复链路

## Provider 切换

| 项目 | 值 |
|---|---|
| 当前 provider | AxonHub custom |
| 当前模型 | `ollama/kimi-k2.5` |
| 切换脚本 | `~/.nanobot/bin/switch_to_axonhub.sh` |
| 回滚脚本 | `~/.nanobot/bin/rollback_custom_provider.sh` |

> ⚠️ 不要把 provider 切回 `auto` 再配 `ollama/...` 模型名使用。

## Weixin direct channel 升级

1. 改源码：`/opt/ai-stack/nanobot/nanobot/channels/weixin.py`
2. 重查本地兼容层：
   - `nanobot/utils/weixin_broadcast.py`
   - `nanobot/utils/weixin_state_migration.py`
   - `scripts/migrate_weixin_state.py`
3. **不要**把 `~/.nanobot/weixin-auth/` 当成正式运行状态；正式真相面是 `~/.nanobot/weixin/account.json`

**回滚锚点**：Git 提交历史 + `~/.nanobot/weixin/account.json` + legacy `weixin-auth` + 私有快照仓。

## Telegram PlanBridge（历史）

- `telegram_planbridge` 已不在当前机器和默认 restore 链路中
- 如果要研究旧实现，只能从 2026-04-12 之前的旧快照或历史提交里找回

## 升级后最小回归 checklist

- [ ] `nanobot-gateway.service` → `active`
- [ ] gateway 日志有 `WeChat channel starting with long-poll...`
- [ ] gateway 日志里没有 `WeChat login failed`
- [ ] Telegram 文本正常收发
- [ ] Weixin 文本正常收发
- [ ] Weixin 图片入站不回归
- [ ] `/new` 会立即开新会话
- [ ] `/new status`、`/new retry` 正常
- [ ] `/new` 在 raw archive fallback 成功时不会误报失败
- [ ] `/new` raw fallback 成功时不会阻塞 close-job 队列，后台 notice 区分 raw fallback，`session_close` 记录保留 degraded 审计字段
- [ ] `/new` 仍保持本地异步语义：立即开新会话，归档/提升在后台 close-job 跑，失败经 `/new status` / `/new retry` 与后台 notice 暴露
- [ ] Dream 仍保持 `semantic_only`，不回退到 Markdown memory 编辑
- [ ] scheduled Dream 日志出现 `Dream: processing...` / `Dream done...` 时才算真的整理；只出现 `Cron: executing job 'dream'` 加普通回复不算
- [ ] cron add-job 仍要求显式 `message=`；不要依赖旧的 “name 兼作 message” 调用方式
- [ ] `daily-digest` 仍在 06:30，Telegram + Weixin 双发
- [ ] 若保留了 `ask_user`：CLI 继续走文本选项回退，Telegram 按钮正常，且用户回复不会重复作为普通 user turn 持久化
