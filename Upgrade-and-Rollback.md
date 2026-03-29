# Upgrade and Rollback

高风险改动的检查点和回滚锚点。

---

## nanobot 上游更新

```bash
cd /opt/ai-stack/nanobot
git fetch upstream  # 假设已设置 upstream remote
git merge upstream/main
```

> 当前机器里，真实 upstream 跟踪对象只有 `nanobot` 和 `codex-listener`。`nanobot-telegram-planbridge` 仍是本地维护实现，但源码快照已经随单一灾备控制仓一起备份，不再要求额外个人 mirror 才能 restore。

**合并前确认**本地定制不被覆盖：

- AxonHub custom provider 路径
- Weixin 本地 bridge
- semantic memory / Mem0
- daily digest 双发

**合并后重查**：

- `LOCAL_PATCHES.md`
- `docs/weixin-bridge-maintenance.md`
- workspace prompt / skills 路由是否仍匹配

## Node 22

| 项目 | 值 |
|---|---|
| 当前默认 | `/usr/local/bin/node`（v22） |
| 回滚锚点 | Debian 自带 `/usr/bin/node` |
| 回滚脚本 | `~/.nanobot/bin/rollback_node22.sh` |

> 任何涉及 bridge 或 summarize 的 Node 变更，要先确认 bridge 可 build、`summarize` 可正常运行。

## Provider 切换

| 项目 | 值 |
|---|---|
| 当前 provider | AxonHub custom |
| 当前模型 | `ollama/kimi-k2.5` |
| 切换脚本 | `~/.nanobot/bin/switch_to_axonhub.sh` |
| 回滚脚本 | `~/.nanobot/bin/rollback_custom_provider.sh` |

> ⚠️ 不要把 provider 切回 `auto` 再配 `ollama/...` 模型名使用。

## Weixin bridge 升级

1. 改源码：`/opt/ai-stack/nanobot/bridge/src/...`
2. 本地重建 bridge
3. **不要**直接编辑 `~/.nanobot/bridge` 运行产物

**回滚锚点**：Git 提交历史 + `weixin-auth` + 私有快照仓。

## Telegram PlanBridge

- `nanobot-telegram-planbridge` 是本地维护实现
- 升级 nanobot 时只做兼容性验证和重新 editable install
- 不要把它按“需要追 upstream 的第三方仓库”处理；恢复时以灾备控制仓里的 bundled source 为准

## 升级后最小回归 checklist

- [ ] `nanobot-gateway.service` → `active`
- [ ] `nanobot-weixin-bridge.service` → `active`
- [ ] gateway 日志有 `Connected to Weixin bridge`
- [ ] Telegram 文本正常收发
- [ ] Weixin 文本正常收发
- [ ] Weixin 图片入站不回归
- [ ] `daily-digest` 仍在 06:30，Telegram + Weixin 双发
