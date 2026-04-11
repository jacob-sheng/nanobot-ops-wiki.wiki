# Weixin Runbook

当前 Weixin direct channel 的运行手册。

---

## 架构

```text
nanobot-gateway.service
└── 内置 weixin direct channel
    ├── QR 登录
    ├── HTTP long-poll
    ├── context_tokens / typing_tickets 持久化
    ├── 图片下载与 AES 解密
    └── 出站文本 / 媒体发送
```

## 状态文件

| 路径 | 内容 |
|---|---|
| `~/.nanobot/weixin/account.json` | `token`、`get_updates_buf`、`context_tokens`、`typing_tickets`、`base_url` |
| `~/.nanobot/weixin-auth/` | legacy bridge 时代登录态，仅保留作迁移来源/短期回滚材料 |
| `~/.nanobot/workspace/sessions/` | 对话正文历史（不在 Weixin state 里） |

会话历史不做旧文件重命名迁移：旧 `weixin_<accountId>_<userId>.jsonl` 会留作历史，新 direct channel 会新建 `weixin_<userId>.jsonl`。

## 图片入站协议

按腾讯官方 `@tencent-weixin/openclaw-weixin` 协议：

1. 解析 `item_list` → 匹配 `type=IMAGE`
2. 读取 `image_item.media.encrypt_query_param`
3. 用 `image_item.aeskey` 或 `image_item.media.aes_key`
4. CDN 下载 + AES 解密 → 落盘 → 转给 agent

## 常见排查

### 图片没进模型

```bash
journalctl -u nanobot-gateway.service -n 200 --no-pager | grep -i "WeChat.*image\|WeChat media"
ls ~/.nanobot/media/weixin/
```

- 目录为空：direct channel 还没完成 CDN 下载 / 解密
- 有文件但 agent 没收到：继续看 gateway 日志

### 回复失败

```bash
journalctl -u nanobot-gateway.service -n 200 --no-pager | grep -E "missing_context|session_expired|send.*failed"
```

- 看 `~/.nanobot/weixin/account.json` 里的 `context_tokens` 是否还有效
- daily digest / curated share 的 direct mirror 如果拿不到对应 recipient 的 token，会显式返回 `missing_context_token`

### 启动后微信链路没起来

```bash
journalctl -u nanobot-gateway.service -n 200 --no-pager | grep -i wechat
```

- 正常启动要看到 `WeChat channel starting with long-poll...`
- 如果出现 `WeChat login failed`，优先检查 `~/.nanobot/weixin/account.json` 是否存在或 token 是否失效
- 如果仍只有 legacy `weixin-auth`，先运行迁移脚本再重启 gateway：

```bash
/opt/ai-stack/nanobot/.venv/bin/python /opt/ai-stack/nanobot/scripts/migrate_weixin_state.py \
  --legacy-state-dir ~/.nanobot/weixin-auth \
  --state-dir ~/.nanobot/weixin
sudo systemctl restart nanobot-gateway.service
```

## 关键日志关键字

| 层 | 关键字 |
|---|---|
| gateway | `WeChat channel starting with long-poll...`、`WeChat inbound`、`WeChat media download failed` |
| gateway | `WeChat send failed`、`WeChat login failed`、`getUpdates failed` |

## 升级 checklist

- [ ] 保持上游 direct channel 架构，不重新引入本地 bridge
- [ ] 上游改动重查：`routeTag`、`contextTokens`、session 失效处理、QR 刷新
- [ ] 重查：图片入站协议、出站媒体发送
- [ ] 回归：文本收发 ✓、图片入站 ✓、出站媒体 ✓、daily digest 微信广播 ✓
