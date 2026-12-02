<div align="center">
  
# Discord Game-Presence-Badge

**遊戲多樣性** 的 Rich Presence 與遙測模擬腳本。

繁體中文  [English](en.md)

</div>

> [!WARNING]
> **僅供教育與技術研究使用：** 此腳本僅提供教育用途與技術研究使用，如果你不想要你的帳號了，那就豁出去吧。


---
<div align="center">

  ## 快速開始

</div>

1. 開啟 Discord 桌面版並按下 <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd>（macOS 為 <kbd>Cmd</kbd> + <kbd>Option</kbd> + <kbd>I</kbd>）開啟開發者工具（DevTools）。
> [!TIP]
> 若 Discord 無法開啟 DevTools，請前往 `%appdata%/discord/settings.json`（Linux 路徑為 `~/.config/discord/settings.json`）加入 `"DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOU_ARE_DOING": true`，或改用 Discord Canary / PTB / Vencord。
2. 切換至 **Console** 分頁。
3. 貼上腳本的完整程式碼並按下 <kbd>Enter</kbd>：
- [`hehe.js`](hehe.js) — 模擬多款遊戲紀錄以取得 **遊戲多樣性** 徽章（預設：125 款遊戲）

**在刷取的同時，你可以關閉 DevTools，但請不要執行以下動作 (否則會失效)**
- Ctrl + R
- 執行 window.__multiGamePresence.stop()
- 關閉分頁 / Discord
---

<div align="center">

  ## 指令

</div>

```javascript
// 立刻切換至下一款遊戲，並重設計時器
window.__multiGamePresence.next();

// 手動執行批次上報（參數依序為：數量, 時數, 批次延遲毫秒, 每批數量）
window.__multiGamePresence.claim(125, 1.5, 4000, 5);

// 清除 localStorage 中已記錄的遊戲 ID 歷史
window.__multiGamePresence.resetClaimed();

// 停止所有排程、還原 RunningGameStore 原始方法並清除狀態
window.__multiGamePresence.stop();

// 狀態查詢屬性
window.__multiGamePresence.current;      // 目前顯示的遊戲名稱
window.__multiGamePresence.currentGame;  // 目前注入的遊戲完整物件
window.__multiGamePresence.claimedCount; // 已累積上報的唯一遊戲總數
window.__multiGamePresence.games;        // 已載入的所有遊戲名稱清單
```

---

<div align="center">

  ## 功能特色

</div>

- **遊戲多樣性：** 直接從 Discord 官方 CDN 清單（`cdn.discordapp.com/detectables/games.json`）擷取所有Windows遊戲
- **防重複機制：** 將已送出的遊戲 ID 記錄於 `localStorage`（`__multiGamePresence_claimed_ids`），確保每次模擬的都是新款遊戲
- **速率限制容錯：** 遇到HTTP429時會重試
- **零外部相依性：** 純 JavaScript 撰寫，可直接於 Discord 桌面版開發者主控台（<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd>）執行。
- **安全記憶體內執行：** 不可能把帳號的令牌上傳/保存至硬碟上

---

<div align="center">

  ## 免責聲明

</div>

本專案為獨立的技術實驗專案，與 Discord、Valve、Steam 或 Vencord 均無任何關聯、認可或贊助關係。所有商標均歸其各自擁有者所有。

---

<div align="center">

  ## 授權與參考

</div>

本專案採用 [MIT License](License) 授權。
本專案參考  https://github.com/everyoneexe/discord-game-badge-presence/tree/main

---
