# Direct Browser-to-Phone Push & Webhook Setup (8 Channels)

Reloadwright sends webpage change alerts **directly from your local Chrome or Microsoft Edge extension** to your chosen push endpoint — no account, no cloud crawler, and no relay server sits in the middle.

- Web guide (EN): https://tabwright.dev/refresh/phone-alerts
- Web guide (ZH): https://tabwright.dev/refresh/zh/feishu-dingtalk-monitor

---

## Supported Direct Channels

| Channel | Endpoint Pattern | Notes / Security Keyword Tips |
| :--- | :--- | :--- |
| **Feishu Group Robot (飞书)** | `https://open.feishu.cn/open-apis/bot/v2/hook/<key>` | In Feishu robot security settings, enable **Custom Keyword** (e.g. include `"Reloadwright"` or `"alert"`/`"监控"`) so direct browser POSTs pass without needing an HMAC signature proxy. |
| **DingTalk Group Robot (钉钉)** | `https://oapi.dingtalk.com/robot/send?access_token=<token>` | Use **Custom Keyword** security mode so browser-direct alerts succeed without external server signing. Reloadwright also inspects DingTalk's HTTP 200 `errcode` body. |
| **WeCom Group Robot (企业微信)** | `https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=<key>` | Paste either the webhook `key` or full URL. |
| **ServerChan (Server 酱)** | `https://sctapi.ftqq.com/<SENDKEY>.send` | Paste your SendKey directly in Reloadwright; no n8n or Cloudflare Worker relay needed. |
| **Bark (iOS)** | `https://api.day.app/<your-key>/...` | Fast system-level iOS notifications with optional sound/group. |
| **ntfy** | `https://ntfy.sh/<topic>` (or self-hosted ntfy server) | Great for Android, desktop, or self-hosted notification servers. |
| **Telegram Bot** | `https://api.telegram.org/bot<token>/sendMessage` | Paste bot token + chat ID inside the popup wizard. |
| **Custom HTTP POST** | Any HTTPS endpoint | Sends structured JSON (`title`, `url`, `summary`, `matched`) as shown in [`../examples/custom-webhook-payload.json`](../examples/custom-webhook-payload.json). |

## What Leaves Your Computer?

When phone alerts are disabled, **zero page content leaves your browser**. When you enable a phone push channel and a monitor triggers, Reloadwright sends only a short notification containing:
- Page title
- Page URL
- Matched keyword/number change excerpt (trimmed to ~60 chars around the change)

Full Privacy Policy: https://tabwright.dev/refresh/privacy
