# Numeric Threshold Alerts (`<` / `>`) Without Cloud Tracking

Full interactive guide: https://tabwright.dev/refresh/numeric-threshold-alerts

## Why Local Browser Monitoring Often Beats `curl` / Regex Scripts or Cloud Trackers

1. **Client-rendered SPAs (React / Vue / Next.js)**: Plain HTTP fetchers (`urllib` / `curl`) only download an empty HTML shell unless you run a headless Playwright/Docker stack. An extension running inside your active tab reads the already-rendered DOM.
2. **Logged-in & private portals**: Your cookies never leave Chrome or Microsoft Edge. You don't expose session tokens to third-party SaaS clouds.
3. **Free preview before paying**: Even on Reloadwright Free (`$0`), you can click **Pick area on page**, select any price/counter/metric, and inspect the parsed numeric preview (supporting `$`, `¥`, `€`, commas, and decimals).

## 4-Step Setup in Reloadwright v1.1.0

1. Install Reloadwright ([Chrome](https://chromewebstore.google.com/detail/oaebjfkafekbkabfmnelfnfeeklhdgag) | [Edge](https://microsoftedge.microsoft.com/addons/detail/gikpmepemkbgehembnhiekmmhgbbjiki)) and open the target tab.
2. Pick a polite refresh interval (`5s`–`24h`), optionally add **Random delay** and a **Daily time window** to respect target websites.
3. Under **Page Monitor**, select **`Picked number is less than`** (or **`greater than`**), click the target number on the page to verify the parsed preview, and set your target threshold (Pro: `$6.99` one-time).
4. Enable **Keep watching after alert** so Reloadwright automatically debounces repeated hits while the price/metric remains past the line, logs the last 20 changes in the popup, and pushes directly to Bark, ntfy, Telegram, Feishu, DingTalk, WeCom, ServerChan, or custom POST.
