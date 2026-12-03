# Fixing Microsoft Edge Sleeping Tabs & Chrome Memory Saver Timer Interruptions (EN / 中文)

Online guide (中文): https://tabwright.dev/refresh/zh/edge-sleeping-tabs

---

## Why Background Auto-Refresh Extensions Stop in Edge & Chrome

Microsoft Edge (**Sleeping Tabs**) and Google Chrome (**Memory Saver**) reclaim RAM from inactive background tabs by discarding the tab process and assigning a **new internal `tabId`** when the tab wakes up. Extensions that only store the initial `tabId` lose track of the timer or monitor rule as soon as the tab sleeps.

## Two-Layer Fix Built Into Reloadwright (Free)

1. **`autoDiscardable: false` during active jobs**: While a tab is actively running a Reloadwright timer or monitor, Reloadwright marks it non-discardable so the browser avoids putting it to sleep automatically (and restores normal behavior when you stop the job).
2. **`chrome.tabs.onReplaced` automatic migration + `chrome.alarms` scheduling**: Even if the OS runs critically low on memory and forces a tab replacement, Reloadwright listens for `chrome.tabs.onReplaced` to transfer timers, baselines, and picked selectors onto the new `tabId`.

## Recommended Native Edge Checks (`edge://settings/system` & `edge://discards/`)

1. Open `edge://settings/system` → **Optimize Performance**.
2. Add critical monitoring domains under **Never put these sites to sleep** (`让这些网站保持活动状态`), and turn off aggressive **Efficiency mode** on laptops if unattended background timers are required.
3. Open `edge://discards/` to inspect live **Auto Discardable** state per tab (you will see active Reloadwright tabs automatically flagged as protected).
