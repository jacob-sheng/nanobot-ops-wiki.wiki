# Weixin Runbook

本地 Weixin bridge 的运行手册。

---

## 架构

```
  nanobot-gateway.service          nanobot-weixin-bridge.service
  (Python channel)                 (Node bridge)
  ┌─────────────────┐              ┌────────────────────────────┐
  │ weixin.py        │◄── ws ──►  │ weixin-api.ts              │
  │ • websocket      │             │ weixin-auth.ts             │
  │ • InboundMessage │             │ weixin-index.ts            │
  │ • metadata 过滤  │             │ weixin.ts                  │
  │ • 心跳与重连     │             │ • QR 登录                  │
  └─────────────────┘              │ • polling / send           │
                                   │ • contextTokens 持久化     │
                                   │ • 图片下载与 AES 解密      │
                                   │ • 出站媒体上传与发送       │
                                   └────────────────────────────┘
```

## 状态文件

| 路径 | 内容 |
|---|---|
| `~/.nanobot/weixin-auth/accounts/*.json` | account token、user/account IDs、base URL、持久化 `contextTokens` |
| `~/.nanobot/weixin-auth/sync/*.json` | `getUpdatesBuf` |
| `~/.nanobot/workspace/sessions/` | 对话正文历史（不在 weixin-auth 里） |

## 图片入站协议

按腾讯官方 `@tencent-weixin/openclaw-weixin` 协议：

1. 解析 `item_list` → 匹配 `type=IMAGE`
2. 读取 `image_item.media.encrypt_query_param`
3. 用 `image_item.aeskey` 或 `image_item.media.aes_key`
4. CDN 下载 + AES 解密 → 落盘 → 转给 agent

## 常见排查

### 图片没进模型

```bash
journalctl -u nanobot-weixin-bridge.service -n 200 --no-pager | grep -i image
ls ~/.nanobot/media/weixin/
```

- 目录为空 → bridge 还没完成 CDN 下载 / 解密
- 有文件但 agent 没收到 → 看 gateway 日志

### 回复失败

```bash
journalctl -u nanobot-weixin-bridge.service -n 200 --no-pager | grep -E "invalid_context|session_expired|send_.*_failed"
```

- 看 `accounts/*.json` 里的 `contextTokens` 是否还有效

### bridge 活着但 gateway 收不到

```bash
journalctl -u nanobot-gateway.service -n 200 --no-pager | grep -i weixin
```

- 看 websocket 断线和重连日志

## 关键日志关键字

| 层 | 关键字 |
|---|---|
| bridge | `weixin.inbound_item_summary`、`weixin.image_download_start`、`weixin.image_saved`、`weixin.image_download_failed` |
| bridge | `weixin.send_invalid_context_token`、`weixin.send_session_expired`、`weixin.monitor_*` |
| gateway | `Connected to Weixin bridge`、`Weixin transport disconnected` |

## 升级 checklist

- [ ] 保持本地 bridge 架构，不替换成上游 direct channel
- [ ] 上游改动重查：`routeTag`、`contextTokens`、session 失效处理、QR 刷新
- [ ] 重查：图片入站协议、出站媒体发送
- [ ] 回归：文本收发 ✓、图片入站 ✓、出站媒体 ✓、daily digest 微信广播 ✓
