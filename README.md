# Reloadwright — Local-First Auto Refresh & Webpage Monitor (Chrome & Edge)

> **Stop pressing F5.** Unlimited free timed auto-refresh with Edge/Chrome sleeping-tab protection, visual area/number picking, numeric threshold (`<` / `>`) monitoring, and direct browser-to-phone push alerts — with **no account, no analytics, and no cloud tracking**.

- **Official Website (EN / 中文)**: https://tabwright.dev/refresh/ · [中文介绍](https://tabwright.dev/refresh/zh/)
- **25-Second Demo Video (YouTube)**: https://www.youtube.com/watch?v=GFqqv8EbPxc
- **Chrome Web Store**: [Reloadwright - Auto Refresh & Page Monitor](https://chromewebstore.google.com/detail/oaebjfkafekbkabfmnelfnfeeklhdgag)
- **Microsoft Edge Add-ons**: [Reloadwright – Auto Refresh & Page Monitor](https://microsoftedge.microsoft.com/addons/detail/gikpmepemkbgehembnhiekmmhgbbjiki)

![Reloadwright English Popup Preview](./assets/reloadwright-popup-en.png)

---

## Why Reloadwright?

Most auto-refresh extensions either ask for broad permissions to read every website upfront, silently stop when Microsoft Edge puts background tabs to sleep, or upload your watch URLs and logged-in sessions to third-party cloud servers.

**Reloadwright v1.1.0** separates **unlimited free timed refreshing** (zero upfront host permissions) from optional **browser-local Pro monitoring**:

- **Timed Auto Refresh (Free, Unlimited)**: 5 seconds to 24 hours across unlimited tabs, random delay, daily active hours window, hard cache-bypass refresh, stop-after-N-reloads, live countdown badge, and per-site interval memory.
- **Dual-Layer Sleeping-Tab Protection (Built-in & Free)**: Marks running tabs `autoDiscardable: false` and migrates active timers, baselines, and picked selectors via `chrome.tabs.onReplaced` if Edge/Chrome discards and recreates a tab.
- **Visual Area & Number Picker (Free to preview)**: Pick any price, stock counter, or region on the page and verify the extracted text/number cleanly before upgrading.
- **Numeric Threshold (`<` or `>`) & Multi-Keyword `|` OR Alerts (Pro — `$6.99` one-time)**: Monitor logged-in or public pages strictly in your local browser with automatic Keep-watching debounce, last 20 hit diffs, and optional auto-click.
- **Direct Browser-to-Phone Push (Pro)**: Send short hit notifications directly from your browser to **Bark**, **ntfy**, **Telegram**, **WeCom**, **Feishu**, **DingTalk**, **ServerChan**, or any **Custom HTTP POST** webhook — no relay server, no n8n/Cloudflare Worker bridge required.

---

## Free vs Pro (`$6.99` One-Time, No Subscription)

| Capability | Free (`$0`) | Pro (`$6.99` once, up to 3 browsers) |
| :--- | :--- | :--- |
| Timed auto-refresh (`5s`–`24h`, unlimited tabs) | Unlimited | Included |
| Edge/Chrome sleeping-tab protection (`autoDiscardable` + `tabs.onReplaced`) | Included | Included |
| Random delay, time window, hard refresh, stop-after-N | Included | Included |
| Visual area & number picker preview | Free live preview | Full change & numeric monitoring |
| Multi-keyword `\|` OR matching | — | Included |
| Numeric threshold alerts (`<` / `>` with debounce + 20-item history) | Preview only | Included |
| 8 direct phone push channels (`Bark`, `ntfy`, `Telegram`, `WeCom`, `Feishu`, `DingTalk`, `ServerChan`, `POST`) | — | Included (no relay server) |
| Automatic button/link click (always or on match) | — | Included |
| Account, cloud uploads, or analytics | None (`0` upfront permissions) | None (per-site access only; 14-day refund) |

---

## Choosing Between Reloadwright, changedetection.io, Distill Web Monitor, Visualping, and Auto Refresh Plus

| Tool | Best Use Case | Where Checks Run | Domestic Push (Feishu/DingTalk/Bark/ServerChan) | Pricing |
| :--- | :--- | :--- | :--- | :--- |
| **Reloadwright v1.1.0** | Unlimited free tab refresh + local price/stock/logged-in page monitoring while browser is open | 100% browser-local (Chrome/Edge) | Native direct POST to all 8 channels (zero relay) | Free refresh / `$6.99` one-time Pro |
| **changedetection.io** | Self-hosted Docker 24/7 monitoring & Playwright scripts | Your own VPS / Docker host | Via Apprise / custom webhook templates | Open-source self-hosted (server cost) |
| **Distill Web Monitor** | Complex XPath/CSS rules & optional remote cloud checks | Local extension + paid cloud | Paid tiers / webhook (often needs payload bridge) | Limited free / `~$15+/mo` plans |
| **Visualping** | Managed cloud visual snapshots while laptop is off | Visualping cloud servers | Email/app/SMS/webhook on paid plans | `~5` free/day / recurring plans |
| **Auto Refresh Plus** | Classic tab timer + keyword monitor | Local refresh + portal monitor | Desktop / email / webhook depending on tier | Free + paid add-ons |
| **Tampermonkey (DIY Userscript)** | Custom JavaScript DOM polling (`setInterval` + `GM_xmlhttpRequest`) | In-page script (stops when tab is discarded by Sleeping Tabs) | Hand-coded `GM_xmlhttpRequest` JSON per webhook | Free (requires coding & selector maintenance) |

---

## Guides & Documentation Included in This Repo

- **[2026 Comparison: Reloadwright vs Distill Web Monitor vs Auto Refresh Plus vs Visualping](./docs/comparison-page-monitors.md)** — Privacy, Edge Sleeping Tabs resilience, logged-in pages, and 8-channel phone push comparison
- **[Direct Phone Push & Webhook Templates (8 Channels)](./docs/webhook-templates.md)** — Feishu, DingTalk, WeCom, ServerChan (`sctapi.ftqq.com`), Bark (`api.day.app`), ntfy, Telegram, and [`examples/custom-webhook-payload.json`](./examples/custom-webhook-payload.json)
- **[Numeric Threshold Monitoring (`<` / `>`) Without Cloud Tracking](./docs/numeric-threshold-monitoring.md)** — Watching prices, inventory counts, and client-rendered counters locally
- **[Fixing Edge Sleeping Tabs & Chrome Memory Saver Interruptions (EN + 中文)](./docs/edge-sleeping-tabs.md)** — `edge://settings/system`, `edge://discards/`, and dual-layer extension resilience
- **Online Guides on `tabwright.dev`**:
  - [Best Chrome & Edge Auto Refresh Extensions in 2026](https://tabwright.dev/refresh/best-auto-refresh-extensions-2026)
  - [Fix Microsoft Edge Sleeping Tabs Stopping Auto Refresh (2026 Guide)](https://tabwright.dev/refresh/edge-auto-refresh-sleeping-tabs)
  - [Auto Refresh Plus vs Distill vs Visualping (Privacy-First)](https://tabwright.dev/refresh/vs-auto-refresh-plus)
  - [Reloadwright vs Distill Web Monitor](https://tabwright.dev/refresh/vs-distill-web-monitor)
  - [Phone Alerts Setup Guide (8 Channels)](https://tabwright.dev/refresh/phone-alerts)
  - [2026 Edge/Chrome 网页自动刷新插件哪款稳定？实测对比防休眠与监控（中文）](https://tabwright.dev/refresh/zh/best-edge-auto-refresh-extensions-2026)
  - [支持 Server 酱、Bark、飞书、钉钉与企业微信的网页监控插件指南 (中文)](https://tabwright.dev/refresh/zh/feishu-dingtalk-monitor)
  - [Edge 浏览器自动刷新标签页休眠中断怎么解决 (中文)](https://tabwright.dev/refresh/zh/edge-sleeping-tabs)
- **Structured Dataset & Community Links:**
  - [2026 Auto Refresh & Page Monitors Benchmark JSON](benchmarks/2026-auto-refresh-page-monitors.json)
  - [25-Second Demo Video on YouTube](https://www.youtube.com/watch?v=GFqqv8EbPxc) · [Reloadwright Guides on LibHunt](https://www.libhunt.com/r/reloadwright-guides)
  - [MV3 Background-Tab Fix on Dev.to](https://dev.to/jun_yin_6302a0bd8ff9871c1/why-chrome-edge-auto-refresh-extensions-stop-in-background-tabs-and-the-mv3-fix-5gj5) · [Reloadwright on Indie Hackers](https://www.indiehackers.com/product/reloadwright)

![Reloadwright Chinese Running Popup Preview](./assets/reloadwright-popup-zh.png)

## Contact & Policies

- **Support / Refunds (14 days)**: `tabwright.dev@gmail.com`
- **Privacy Policy**: https://tabwright.dev/refresh/privacy
- **Terms & Refunds**: https://tabwright.dev/refresh/terms
