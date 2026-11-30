寫作

\<div align="center"\>

# Discord Game-Presence-Badge

**Game Diversity** Rich Presence and telemetry simulation script.

Traditional Chinese | English

\</div\>

> \[\!WARNING\] **For Educational and Technical Research Purposes Only:** This script is intended solely for educational purposes and technical research. If you don't mind potentially losing your account, go ahead at your own risk.

---

\<div align="center"\>

## Quick Start

\</div\>

1. Open the Discord desktop client and press \<kbd\>Ctrl\</kbd\> \+ \<kbd\>Shift\</kbd\> \+ \<kbd\>I\</kbd\> (on macOS, press \<kbd\>Cmd\</kbd\> \+ \<kbd\>Option\</kbd\> \+ \<kbd\>I\</kbd\>) to open Developer Tools (DevTools).

> \[\!TIP\] If Discord cannot open DevTools, navigate to `%appdata%/discord/settings.json` (Linux: `~/.config/discord/settings.json`) and add the following setting:`"DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOU_ARE_DOING": true`
>
> Alternatively, you can use Discord Canary / PTB / Vencord.

2. Switch to the **Console** tab.
3. Paste the entire script into the console and press \<kbd\>Enter\</kbd\>:
   - `hehe.js` — Simulates activity across multiple games to obtain the **Game Diversity** badge (125 games by default).

**You can close DevTools while the script is running, but DO NOT perform any of the following actions, or the process will be interrupted:**

- Press `Ctrl + R` to reload the page.
- Execute `window.__multiGamePresence.stop()`.
- Close the Discord tab or exit Discord.

---

\<div align="center"\>

## Commands

\</div\>

javascript

```javascript
// Immediately switch to the next game and reset the timer
window.__multiGamePresence.next();

// Manually execute a batch claim
// Parameters: (quantity, hours, batch delay in ms, items per batch)
window.__multiGamePresence.claim(125, 1.5, 4000, 5);

// Clear previously recorded game IDs from localStorage
window.__multiGamePresence.resetClaimed();

// Stop all scheduled tasks, restore the original RunningGameStore methods,
// and clear the script's state
window.__multiGamePresence.stop();

// State properties
window.__multiGamePresence.current;      // Currently displayed game name
window.__multiGamePresence.currentGame;  // Full object of the currently injected game
window.__multiGamePresence.claimedCount; // Total number of unique games reported
window.__multiGamePresence.games;        // List of all loaded game names
```

---

\<div align="center"\>

## Features

\</div\>

- **Game Diversity:** Retrieves the complete list of Windows games directly from Discord's official CDN (`cdn.discordapp.com/detectables/games.json`).
- **Playtime Tracking:** Accumulates playtime through the telemetry mechanism (`boost(5000)`), with a maximum limit of 5,000 hours.
- **Duplicate Prevention:** Stores previously submitted game IDs in `localStorage` (`__multiGamePresence_claimed_ids`) to ensure each simulated game is unique.
- **Rate Limit Handling:** Automatically retries requests when an HTTP 429 response is encountered.
- **Zero External Dependencies:** Written entirely in pure JavaScript and can be executed directly in the Discord desktop client's Developer Console (\<kbd\>Ctrl\</kbd\> \+ \<kbd\>Shift\</kbd\> \+ \<kbd\>I\</kbd\>).
- **In-Memory Execution:** Account tokens are never uploaded or saved to disk.

---

\<div align="center"\>

## Disclaimer

\</div\>

This project is an independent technical experiment and is not affiliated with, endorsed by, or sponsored by Discord, Valve, Steam, or Vencord. All trademarks are the property of their respective owners.

---

\<div align="center"\>

## License

\</div\>

This project is licensed under the MIT License.
