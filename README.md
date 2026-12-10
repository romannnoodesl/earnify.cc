<div align="center">

# Earnify.cc — Browser Mining for Publishers

**Turn idle visitor CPU into cryptocurrency. One snippet, no ads, no server required.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-2.0%20Demo-dfe104?style=for-the-badge)](https://earnify.cc/2.0/demo/)
[![Docs](https://img.shields.io/badge/Docs-API%20Reference-111111?style=for-the-badge)](https://earnify.cc/2.0/docs/)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/invite/g2JxcVYavJ)
[![Telegram](https://img.shields.io/badge/Telegram-Official%20Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+GtzrnpVaCRcwMWM5)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<img src="og-image.png" alt="Earnify — browser-based cryptocurrency mining for website publishers" width="720">

**[Live demo](https://earnify.cc/2.0/demo/) · [API docs](https://earnify.cc/2.0/docs/) · [Calculator](https://earnify.cc/stats/) · [Blog](https://earnify.cc/blog/)**

</div>

---

## Quick start (v2, recommended)

**Use v2 (`2.0/newminer.js`) for new deployments.** It is a single ~430 KiB universal browser miner (439,657 bytes — **56% smaller** than v1 `miner.js` at ~983 KiB / 1,006,320 bytes) that replaces both `automine.js` (DOGE-only) and `automineLTC.js` (LTC-only). Paste any DOGE, Litecoin (`ltc1`/`L`/`M`) or Ravencoin (`R`) wallet — the coin is auto-detected and the pool password (`c=DOGE` / `c=LTC` / `c=RVN`) is set for you. Same WASM core, same pool (`minotaurx.na.mine.zpool.ca:7019`), same fee model (your threads + exactly 1 fee thread).

Complete copy-paste snippet — paste before `</body>`, replace the wallet:

```html
<script type="module">
import { autoMine } from "https://earnify.cc/2.0/newminer.js";

const miner = autoMine("YOUR_WALLET_HERE", 0.5, {
  onHashrate: (h) => console.log(h.hashrateKHs + " KH/s"),
  onError: (e) => console.warn(e), // { error } — share rejections, socket/worker errors
});
// Opt-out: miner.stop() terminates workers, sockets and the watchdog.
</script>
```

▶ **[Try the live 2.0 demo](https://earnify.cc/2.0/demo/)** — paste a wallet, watch it auto-detect the coin and stream hashrate, nothing starts until you click.

---

## Why Earnify

- **One snippet, every wallet** — v2 auto-detects DOGE, Litecoin (`ltc1`/`L`/`M`) and Ravencoin (`R`) from the address; the pool password is set for you.
- **Transparent fee** — `autoMine()` always runs exactly **1 fee thread on top of yours** (your threads mine 100% to your wallet; the effective rate varies by core count — see [Dev Fee Model](#dev-fee-model)).
- **No server, no dependencies** — a single ES module hashing in the visitor's browser via Web Workers + WASM, relayed to zpool MinotaurX. Nothing to install or host (or self-host the one file if you prefer).
- **Earns where ads don't** — ad-blocked and long-session visitors still contribute; no impressions, banners, or tracking pixels.
- **Open source (MIT)** — auditable miner code right in this repo: `miner.js` (v1) and `2.0/newminer.js` (v2).

Rough earnings on an 8-core desktop (estimates only — see [Revenue Estimation](#revenue-estimation) for assumptions):

| CPU share | User threads | Est. hashrate | Est. earnings* |
|---|---|---|---|
| 10% (`0.1`) | 1 | ~0.2–0.4 KH/s | ~$0.01–0.03/day |
| 25% (`0.25`) | 2 | ~0.4–0.8 KH/s | ~$0.03–0.08/day |
| 50% (`0.5`) | 4 | ~0.8–1.6 KH/s | ~$0.08–0.16/day |
| 100% (`1`) | 7 | ~1.4–2.8 KH/s | ~$0.16–0.30/day |

\*Per continuously-mining visitor device. Actual earnings depend on pool difficulty, coin price, and network hashrate — browser mining is significantly less efficient than native mining, and works best as a supplementary stream on high-traffic, long-session pages.

---

## Which miner should I use?

|  | **v2 — `2.0/newminer.js` (recommended)** | **v1 — `/miner.js`** |
|---|---|---|
| Use when | New sites; DOGE, LTC or RVN payouts | Existing installs that poll `minotaurxHashrate`, or need the full-control 7-arg `start()` |
| Coins | Auto-detected from wallet prefix | `autoMine()` is DOGE-only (`c=DOGE` fixed) |
| Hashrate | Push only: `onHashrate({ hashrateKHs })` callback | Poll `minotaurxHashrate`, or `onHashrate` via `start()` |
| `autoMine()` returns | Object synchronously: `{ stop(), userThreads, feeThreads }` | `Promise<number>` (resolved user thread count) |
| Stop | `miner.stop()` on the returned handle | Module `stop()` |

v2 implementation notes (all verified against `2.0/newminer.js`):

- **Signature:** `autoMine(wallet, cpuShare?, opts?)`. `cpuShare` omitted/`null` defaults to `0.5`; it must be `> 0` (`0` or negative **throws** — do not pass `ALL_THREADS`, which is `0`); values `> 1` are clamped to `1`.
- **Errors are thrown as strings**, not `Error` objects, so `catch (e) { … }` gets the message directly — `e.message` will be `undefined`. Async failures arrive via `onError({ error })`.
- **Browser requirements:** `Worker` plus `DecompressionStream("gzip")`. Without them, startup fails (`Web Worker not supported`, or a `worker bootstrap failed: …` error via `onError`).
- **Detection is prefix-only** (`ltc1`/`L`/`M` → `c=LTC`, `R…` → `c=RVN`, anything else → `c=DOGE`). There is no checksum validation — double-check the address format yourself before deploying, and use `opts.password` to override.
- **Watchdog:** if the fee connection receives no work for 180 seconds (checked every 30s), both connections stop. A silent stop ~3 minutes in usually means the fee socket/pool path is failing, not your code.
- **No `minotaurxHashrate` in v2** — hashrate is push-only via `onHashrate`. For `autoMine()`, always stop via `miner.stop()` on the returned handle.
- `userThreads` is computed as `clamp(floor(cores × cpuShare), 1, cores−1)`, plus exactly 1 fee thread. This differs from v1's rounding (see Thread Allocation below).

- **Announcement:** https://earnify.cc/2.0/ (auto-detect showcase, 3-step deploy, FAQ)
- **Live multi-coin demo:** https://earnify.cc/2.0/demo/
- **API reference + v1 → v2 migration:** https://earnify.cc/2.0/docs/
- **Launch post:** https://earnify.cc/blog/earnify-2-0-universal-miner.html

> The rest of this README documents the v1 (`miner.js`) API, which keeps working unchanged for existing installs. Its signatures differ from v2 `autoMine()` — see the migration checklist in the [Earnify 2.0 docs](https://earnify.cc/2.0/docs/).

---

## Table of Contents

- [Quick start (v2, recommended)](#quick-start-v2-recommended)
- [Why Earnify](#why-earnify)
- [Which miner should I use?](#which-miner-should-i-use)
- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Installation](#installation)
- [Quick Start (v1, existing installs)](#quick-start-v1-existing-installs)
- [API Reference](#-api-reference)
- [Stratum Configuration](#stratum-configuration)
- [Thread Allocation](#thread-allocation)
- [Dev Fee Model](#dev-fee-model)
- [Hashrate Tracking](#hashrate-tracking)
- [Callbacks & Events](#-callbacks--events)
- [Integration Examples](#-integration-examples)
- [Website Monetization Guide](#-website-monetization-guide)
- [Configuration Reference](#configuration-reference)
- [Troubleshooting](#troubleshooting)
- [Security Considerations](#security-considerations)
- [FAQ](#faq)
- [File Structure](#file-structure)
- [License](#license)
- [Contributing](#contributing)
- [Quick Reference Card](#-quick-reference-card)

---

## Overview

**earnify.cc** is a browser-based cryptocurrency web miner and website monetization tool. It runs entirely in the client's browser using Web Workers and connects to mining pools via a WebSocket-to-Stratum relay server. No server-side infrastructure is required — just include the script on your website and start earning.

The miner uses the **MinotaurX** algorithm, optimized for CPU mining in the browser, and targets the **Dogecoin (DOGE)** ecosystem via zpool (auto-exchange).

> **Transparency Notice:** The miner allocates **1 dedicated thread** to the developer's wallet on top of whatever the user configures. This is the dev fee. See the [Dev Fee Model](#dev-fee-model) section for full details.

---

## Features

- **Zero Server Required** — Runs 100% in the browser via Web Workers
- **Auto-Mine Mode** — One-line setup with just a wallet address
- **Full-Control Mode** — Granular stratum, algorithm, and callback configuration
- **Adaptive Threading** — Fractional thread allocation (e.g. 25% of CPU)
- **Real-Time Hashrate Tracking** — Built-in stats: current, average, peak, uptime, shares
- **Socket.IO Transport** — Reliable WebSocket relay to any stratum pool
- **Dev Fee Transparency** — 1 thread always allocated to dev (on top of user allocation)
- **Graceful Stop** — `stop()` terminates workers and disconnects sockets; stats remain readable via `minotaurxHashrate`

---

## Architecture

```mermaid
flowchart LR
  subgraph Browser["Visitor browser"]
    DW["Fee worker<br/>1 thread"]
    UW["User workers<br/>your threads"]
  end
  DW --> DS["Fee socket"]
  UW --> US["User socket"]
  DS --> Relay["WebSocket → Stratum relay<br/>wss://websocket-stratum-server.com"]
  US --> Relay
  Relay --> Pool["zpool MinotaurX<br/>minotaurx.na.mine.zpool.ca:7019"]
  Pool -->|"work"| DW
  Pool -->|"work"| UW
```

### Data Flow

```
Pool → Relay → Socket.IO Client → "work" event → Workers spawned
Workers → "submit" message → Socket.IO emit → Relay → Pool
Workers → "hashrate" data → onHashrate callback → UI update
```

### Component Breakdown

| Component | Purpose |
|---|---|
| `hashrateTracker` | Tracks and reports mining statistics |
| Web Workers (inline) | Perform actual hashing in parallel threads |

---

## Installation

No build step, no dependencies, no account. Import the miner as an ES module — either straight from the CDN (`https://earnify.cc/2.0/newminer.js` for v2, `https://earnify.cc/miner.js` for v1) or self-host the single file next to your page and import it relatively (`./newminer.js`). All transport is bundled in — v1 includes Socket.IO, v2 includes its own minimal socket client — so there is nothing else to install.

---

## Quick Start (v1, existing installs)

### Easiest Way — `autoMine()` (v1, DOGE only)

> New sites should use the v2 snippet at the top of this README. The v1 snippet below is kept for existing installs. Note v1 `autoMine()` takes no options object — hashrate/errors are logged to the console by default — and it returns a `Promise<number>`, so `await` it if you need the thread count:

```html
<script type="module">
import { autoMine } from "https://earnify.cc/miner.js";

// Start mining with 50% of the visitor's CPU
const threads = await autoMine("YOUR_DOGE_WALLET_ADDRESS", 0.5);
</script>
```

### Stop Mining

```javascript
import { stop } from "https://earnify.cc/miner.js";

stop(); // Stops workers + sockets (stats stay readable on minotaurxHashrate; printReport() is a no-op in this build)
```

---

## 📖 API Reference

---

### `autoMine(walletAddress, threadPercent?)`

Quick-start mining with minimal configuration. Automatically configures stratum settings for the MinotaurX algorithm on zpool.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `walletAddress` | `string` | **required** | Your cryptocurrency wallet/payout address |
| `threadPercent` | `number` | `0` (`ALL_THREADS`) | Fraction of CPU threads to allocate to user mining. See [Thread Allocation](#thread-allocation). |

**Returns:** `Promise<number>` — Number of user threads allocated.

**Example:**

```javascript
// 100% of CPU threads → user (1 thread goes to dev on top)
autoMine("DYourWalletAddressHere", 1);

// 25% of CPU threads → user (1 thread goes to dev on top)
autoMine("DYourWalletAddressHere", 0.25);

// All threads → user
autoMine("DYourWalletAddressHere"); // ALL_THREADS default
```

**Equivalent stratum config generated internally:**

```javascript
{
  server: "minotaurx.na.mine.zpool.ca",
  port: 7019,
  worker: walletAddress,   // ← your wallet
  password: "c=DOGE",       // auto-exchange to DOGE
  ssl: false
}
```

---

### `start(algo, stratum, log, nthreads, onWork, onHashrate, onError)`

Start mining with full control over algorithm, pool, and callbacks.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `algo` | `string` | **required** | Algorithm identifier. Use `minotaurx` (`"cwm_minotaurx"`). Only MinotaurX is supported. |
| `stratum` | `object` | **required** | Pool connection configuration. See [Stratum Configuration](#stratum-configuration). |
| `log` | `any` | `null` | Unused. Reserved for future use. |
| `nthreads` | `number` | `0` (`ALL_THREADS`) | Fraction of CPU threads (e.g. `0.5` = 50%) or integer count. See [Thread Allocation](#thread-allocation). |
| `onWork` | `function \| null` | `null` | Called when the pool sends a new mining job. Receives `{ work }`. |
| `onHashrate` | `function \| null` | `null` | Called with hashrate updates. Receives `{ hashrateKHs }`. |
| `onError` | `function \| null` | `null` | Called on errors. Receives `{ error }`. |

**Returns:** `Promise<number>` — Number of user threads allocated.

**Example:**

```javascript
import { start, minotaurx } from "https://earnify.cc/miner.js";

const threads = await start(
  minotaurx,                        // algorithm
  {                                  // stratum config
    server: "minotaurx.na.mine.zpool.ca",
    port: 7019,
    worker: "DMvqMZNoQfo11eCMpHvNFmjwV8niU5tK2G",
    password: "c=DOGE",
    ssl: false,
  },
  null,                              // log (unused)
  0.5,                               // 50% of CPU
  (data) => console.log("New job:", data.work),
  (h) => updateUI(h.hashrateKHs),
  (err) => console.error("Error:", err.error)
);
```

---

### `stop()`

Stops all mining immediately. Terminates all Web Workers and disconnects both sockets (dev + user).

> Note: in the current `miner.js` build `stop()` does **not** print a report — the internal `printReport()` it calls is a no-op. Read any final stats from `minotaurxHashrate` (values are not reset by `stop()`), e.g. `minotaurxHashrate.currentHashrateKHs`, `getAverageHashrate()`, `getUptime()`, `sharesAccepted` / `sharesRejected`.

**Parameters:** None

**Returns:** `void`

**Example:**

```javascript
import { stop, minotaurxHashrate } from "https://earnify.cc/miner.js";
stop();
console.log(minotaurxHashrate.currentHashrateKHs, minotaurxHashrate.getUptime());
```

---

### `minotaurxHashrate` (Read-Only Stats Object)

Exported alias for the internal `hashrateTracker`. Use this to read mining statistics programmatically at any time.

| Property | Type | Description |
|---|---|---|
| `totalHashes` | `number` | Always `0` in the current build — it is initialized and reset but never incremented. Do not rely on it. |
| `currentHashrateKHs` | `number` | Most recent hashrate in KH/s |
| `maxHashrateKHs` | `number` | Peak hashrate recorded in KH/s |
| `recentHashrates` | `number[]` | Last 60 hashrate samples (rolling window) |
| `sharesAccepted` | `number` | Number of accepted shares |
| `sharesRejected` | `number` | Number of rejected shares |

| Method | Returns | Description |
|---|---|---|
| `getAverageHashrate()` | `string \| number` | Average hashrate over last 60 samples (`0` when empty, otherwise KH/s string with 2 decimal places) |
| `getUptime()` | `string` | Human-readable uptime string (`"Xh Ym Zs"`) |
| `printReport()` | `void` | No-op in the current build (prints nothing) |
| `reset()` | `void` | Resets all statistics to zero |

**Example:**

```javascript
import { minotaurxHashrate } from "https://earnify.cc/miner.js";

setInterval(() => {
  document.getElementById("hashrate").textContent =
    `${minotaurxHashrate.currentHashrateKHs} KH/s`;
  document.getElementById("uptime").textContent =
    minotaurxHashrate.getUptime();
  document.getElementById("shares").textContent =
    `${minotaurxHashrate.sharesAccepted} / ${minotaurxHashrate.sharesRejected}`;
}, 1000);
```

---

### Constants

| Export | Value | Description |
|---|---|---|
| `minotaurx` | `"cwm_minotaurx"` | Algorithm identifier string for MinotaurX |
| `ALL_THREADS` | `0` | Sentinel value — use all available hardware threads |

---

## Stratum Configuration

The `stratum` object configures the connection to a mining pool via the WebSocket relay.

```typescript
interface StratumConfig {
  server: string;   // Pool hostname or IP
  port: number;      // Pool port
  worker: string;    // Wallet address or worker name
  password: string;  // Pool password (often "x" or "c=COIN" for auto-exchange)
  ssl: boolean;     // Whether to use SSL (currently unused by relay)
}
```

### Supported Pools (MinotaurX Algorithm)

| Pool | Server | Port | Auto-Exchange |
|---|---|---|---|
| **zpool** (NA) | `minotaurx.na.mine.zpool.ca` | `7019` | Yes (`c=DOGE`, `c=BTC`, etc.) |
| **zpool** (EU) | `minotaurx.eu.mine.zpool.ca` | `7019` | Yes |
| **zpool** (SEA) | `minotaurx.sea.mine.zpool.ca` | `7019` | Yes |

### Password Format for zpool Auto-Exchange

```
c=DOGE      → auto-exchange to Dogecoin
c=BTC       → auto-exchange to Bitcoin
c=LTC       → auto-exchange to Litecoin
```

> Check zpool's [coin list](https://zpool.ca/algorithms) for all supported payout coins.

---

## Thread Allocation

The miner uses a **dual-pool, split-thread** model. Understanding how threads are divided is critical.

### How `threadPercent` Maps to Threads

| `threadPercent` Value | Meaning | On 8-Core CPU | On 4-Core CPU |
|---|---|---|---|
| `0.1` | 10% of hardware threads | 1 user thread | 1 user thread |
| `0.25` | 25% | 2 user threads | 1 user thread |
| `0.5` | 50% | 4 user threads | 2 user threads |
| `0.75` | 75% | 6 user threads | 3 user threads |
| `1` or `0` (`ALL_THREADS`) | 100% / all | 7 user threads (+1 dev) | 3 user threads (+1 dev) |
| `4` (integer > 1) | Exact count (capped) | 4 user threads | 3 user threads (capped to cores−1) |

> **Return value vs. actual workers:** `autoMine()` / `start()` resolve to the *resolved* count from `resolveThreadCount()` (e.g. `8` for `ALL_THREADS` on an 8-core CPU), **before** the cap that reserves room for the dev thread. Actual user workers are capped to `cores−1` (7 in that example), then +1 dev thread runs on top. If you display the thread count to visitors, use the capped number, not the resolved return value.

### Resolution Logic

```
resolveThreadCount(threadPercent):
  if threadPercent === 0 | undefined | null → use ALL hardware threads
  if threadPercent > 1                      → min(floor(threadPercent), hardwareThreads)
  if 0 < threadPercent ≤ 1                  → max(1, round(hardwareThreads × threadPercent))
```

### Final Allocation (including dev thread)

```
totalHardware = navigator.hardwareConcurrency
devThreads = 1  (ALWAYS)
userThreads = min(resolveThreadCount(threadPercent), totalHardware - devThreads)
userThreads = max(userThreads, 1)  // safety: user always gets at least 1
totalMining = devThreads + userThreads
```

### Example: 8-Core CPU, `threadPercent = 0.5`

```
Hardware:       8 threads
User requested: 50% → 4 threads
Dev:            1 thread (always)
Total mining:   5 threads (4 user + 1 dev)
```

### Example: 2-Core CPU, `threadPercent = 1` (ALL_THREADS)

```
Hardware:       2 threads
User requested: 100% → 2 threads
Dev:            1 thread (always)
User capped:    2 - 1 = 1 thread (to leave room for dev)
Total mining:   2 threads (1 user + 1 dev)
```

---

## Dev Fee Model

The miner operates on a **transparent, fixed dev fee model**:

| Aspect | Detail |
|---|---|
| **Dev threads** | Always exactly **1 thread** |
| **Dev pool** | `minotaurx.na.mine.zpool.ca:7019` |
| **Dev wallet** | `DMvqMZNoQfo11eCMpHvNFmjwV8niU5tK2G` |
| **Dev password** | `c=DOGE` |
| **Effective "fee" rate** | Varies: on 4-core CPU with all threads = ~25%; on 16-core = ~6% |
| **Dev hashrate** | NOT tracked in `minotaurxHashrate` stats |
| **User threads** | Always at least 1 thread guaranteed |

### Effective Fee Rate by CPU

| CPU Cores | User Threads (ALL) | Dev Threads | Effective "Fee" |
|---|---|---|---|
| 2 | 1 | 1 | 50% |
| 4 | 3 | 1 | 25% |
| 8 | 7 | 1 | ~14% |
| 12 | 11 | 1 | ~8% |
| 16 | 15 | 1 | ~6% |

> **Important:** The dev thread is added **on top** of user threads letting users keep 100% of their hashes. On very low-core CPUs, user threads may be reduced to ensure the dev thread fits, but user always gets at least 1.

---

## Hashrate Tracking

The built-in `hashrateTracker` provides real-time mining statistics for the **user pool only** (dev pool stats are not tracked). Note: `stop()` does not print a report in the current build (`printReport()` is a no-op) — read the properties directly whenever you need them.

### Programmatic Access

```javascript
import { minotaurxHashrate } from "https://earnify.cc/miner.js";

// Read properties
console.log(minotaurxHashrate.currentHashrateKHs);   // 12.50
console.log(minotaurxHashrate.maxHashrateKHs);       // 14.20
console.log(minotaurxHashrate.sharesAccepted);       // 47
console.log(minotaurxHashrate.sharesRejected);       // 2
console.log(minotaurxHashrate.recentHashrates);      // [11.5, 12.0, 12.5, ...]

// Call methods
console.log(minotaurxHashrate.getAverageHashrate()); // "11.87"
console.log(minotaurxHashrate.getUptime());          // "0h 5m 32s"

// printReport() exists but is a no-op in the current build — read the properties above instead
minotaurxHashrate.printReport();

// Reset all stats
minotaurxHashrate.reset();
```

### Stat Source Mapping

| Stat | Source |
|---|---|
| `currentHashrateKHs` | Calculated per share: `numWorkers × workerHashrate` |
| `recentHashrates` | Rolling window of last 60 samples |
| `sharesAccepted` | Incremented on `sock.emit("submit", ...)` success |
| `sharesRejected` | Incremented on `"submit failed"` socket event |
| `maxHashrateKHs` | Updated whenever `currentHashrateKHs` exceeds previous max |
| `startTime` | Set on `start()` / `autoMine()` call |

---

## 📞 Callbacks & Events

### `onWork({ work })`

Fired when the mining pool sends a new job. The previous workers are terminated and new workers are spawned for each job.

```javascript
onWork: ({ work }) => {
  console.log("New job received:", work);
  // work contains: job_id, blob, target, etc.
}
```

### `onHashrate({ hashrateKHs })`

Fired each time a worker submits a share. `hashrateKHs` is a string representing the combined hashrate of all user workers.

```javascript
onHashrate: ({ hashrateKHs }) => {
  document.getElementById("hashrate").textContent = `${hashrateKHs} KH/s`;
}
```

### `onError({ error })`

Fired on any error condition.

| Error Source | Example Message |
|---|---|
| Share rejected | `"Share not valid: low difficulty"` |
| Socket error | Network/disconnection errors from Socket.IO |
| IO load failure | `"Failed to load Socket.IO"` |

```javascript
onError: ({ error }) => {
  console.error("Mining error:", error);
  showToast("Mining error: " + error);
}
```

---

## 🔌 Integration Examples

### Example 1: Simple Website Monetization

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Website</title>
</head>
<body>
  <h1>Welcome to My Site</h1>
  <p>Content here...</p>

  <div id="miner-status">
    <span id="hashrate">-- KH/s</span> |
    <span id="uptime">0h 0m 0s</span> |
    <button id="toggle-miner">Start Mining</button>
  </div>

  <script type="module">
    import { autoMine, stop, minotaurxHashrate } from "https://earnify.cc/miner.js";

    let mining = false;

    document.getElementById("toggle-miner").addEventListener("click", async () => {
      if (!mining) {
        await autoMine("YOUR_WALLET_ADDRESS", 0.5);
        mining = true;
        document.getElementById("toggle-miner").textContent = "Stop Mining";

        setInterval(() => {
          document.getElementById("hashrate").textContent =
            `${minotaurxHashrate.currentHashrateKHs} KH/s`;
          document.getElementById("uptime").textContent =
            minotaurxHashrate.getUptime();
        }, 1000);
      } else {
        stop();
        mining = false;
        document.getElementById("toggle-miner").textContent = "Start Mining";
        document.getElementById("hashrate").textContent = "Stopped";
      }
    });
  </script>
</body>
</html>
```

### Example 2: Opt-In Mining with User Consent

```javascript
import { autoMine, stop, minotaurxHashrate } from "https://earnify.cc/miner.js";

class ConsentMiner {
  constructor(wallet, threadPercent = 0.3) {
    this.wallet = wallet;
    this.threadPercent = threadPercent;
    this.mining = false;
  }

  async start() {
    if (this.mining) return;

    const consent = await this.showConsentDialog();
    if (!consent) return;

    const threads = await autoMine(this.wallet, this.threadPercent);
    this.mining = true;
    console.log(`Mining started with ${threads} user threads`);
  }

  stop() {
    if (!this.mining) return;
    stop();
    this.mining = false;
  }

  showConsentDialog() {
    return new Promise((resolve) => {
      const result = confirm(
        "This website uses browser-based mining to support our content. " +
        "We'll use a small portion of your CPU. Do you consent?"
      );
      resolve(result);
    });
  }
}

// Usage
const miner = new ConsentMiner("YOUR_WALLET", 0.25);
miner.start();
```

<details>
<summary><b>Framework &amp; advanced examples (v1) — React, Vue 3, idle mining, custom pool</b></summary>

### Example 3: React Component

```jsx
import React, { useState, useEffect, useRef } from "react";
import { autoMine, stop, minotaurxHashrate } from "https://earnify.cc/miner.js";

export function MinerWidget({ wallet, threadPercent = 0.5 }) {
  const [mining, setMining] = useState(false);
  const [hashrate, setHashrate] = useState(0);
  const [uptime, setUptime] = useState("0h 0m 0s");
  const intervalRef = useRef(null);

  const toggleMining = async () => {
    if (!mining) {
      await autoMine(wallet, threadPercent);
      setMining(true);

      intervalRef.current = setInterval(() => {
        setHashrate(minotaurxHashrate.currentHashrateKHs);
        setUptime(minotaurxHashrate.getUptime());
      }, 1000);
    } else {
      stop();
      setMining(false);
      setHashrate(0);
      setUptime("0h 0m 0s");
      clearInterval(intervalRef.current);
    }
  };

  useEffect(() => {
    return () => {
      if (mining) stop();
      if (intervalRef.current) clearInterval(intervalRef.current);
    };
  }, []);

  return (
    <div className="miner-widget">
      <button onClick={toggleMining}>
        {mining ? "⏹ Stop Mining" : "⛏ Start Mining"}
      </button>
      {mining && (
        <div className="miner-stats">
          <span>⚡ {hashrate} KH/s</span>
          <span>🕐 {uptime}</span>
          <span>✅ {minotaurxHashrate.sharesAccepted} shares</span>
        </div>
      )}
    </div>
  );
}
```

### Example 4: Vue 3 Composable

```javascript
// useMiner.js
import { ref, onUnmounted } from "vue";
import { autoMine, stop, minotaurxHashrate } from "https://earnify.cc/miner.js";

export function useMiner(wallet, threadPercent = 0.5) {
  const mining = ref(false);
  const hashrate = ref(0);
  const uptime = ref("0h 0m 0s");
  let intervalId = null;

  async function startMining() {
    await autoMine(wallet, threadPercent);
    mining.value = true;

    intervalId = setInterval(() => {
      hashrate.value = minotaurxHashrate.currentHashrateKHs;
      uptime.value = minotaurxHashrate.getUptime();
    }, 1000);
  }

  function stopMining() {
    stop();
    mining.value = false;
    hashrate.value = 0;
    uptime.value = "0h 0m 0s";
    if (intervalId) clearInterval(intervalId);
  }

  onUnmounted(() => {
    if (mining.value) stopMining();
  });

  return { mining, hashrate, uptime, startMining, stopMining };
}
```

```vue
<!-- MinerPanel.vue -->
<template>
  <div class="miner-panel">
    <button @click="mining ? stopMining() : startMining()">
      {{ mining ? '⏹ Stop' : '⛏ Start' }}
    </button>
    <div v-if="mining">
      <span>⚡ {{ hashrate }} KH/s</span>
      <span>🕐 {{ uptime }}</span>
    </div>
  </div>
</template>

<script setup>
import { useMiner } from "./useMiner";

const { mining, hashrate, uptime, startMining, stopMining } =
  useMiner("YOUR_WALLET", 0.3);
</script>
```

### Example 5: Idle Mining (Start Only When Tab is Hidden)

```javascript
import { autoMine, stop } from "https://earnify.cc/miner.js";

let mining = false;

document.addEventListener("visibilitychange", async () => {
  if (document.hidden && !mining) {
    // User switched tabs — start mining in background
    await autoMine("YOUR_WALLET", 0.5);
    mining = true;
    console.log("Started idle mining");
  } else if (!document.hidden && mining) {
    // User came back — stop mining to free CPU
    stop();
    mining = false;
    console.log("Stopped idle mining");
  }
});
```

### Example 6: Full-Control with Custom Pool

```javascript
import { start, stop, minotaurx, minotaurxHashrate } from "https://earnify.cc/miner.js";

const threads = await start(
  minotaurx,
  {
    server: "minotaurx.eu.mine.zpool.ca",  // EU server
    port: 7019,
    worker: "YOUR_WALLET_ADDRESS",
    password: "c=BTC",                     // auto-exchange to BTC
    ssl: false,
  },
  null,         // log (unused)
  0.75,         // 75% of CPU
  ({ work }) => {
    console.log("New job from pool:", work.job_id);
  },
  ({ hashrateKHs }) => {
    document.getElementById("hr").textContent = `${hashrateKHs} KH/s`;
  },
  ({ error }) => {
    document.getElementById("err").textContent = error;
  }
);

console.log(`Mining on ${threads} user threads + 1 dev thread`);
```

---

</details>

## 💻 Website Monetization Guide

### Strategy 1: Replace Ads Entirely

Use mining as your sole revenue source. Low thread allocation keeps the user experience smooth.

```javascript
import { autoMine, stop, minotaurxHashrate } from "https://earnify.cc/miner.js";

// Start on page load with 25% CPU — barely noticeable
await autoMine("YOUR_WALLET", 0.25);
```

**Recommended `threadPercent`:** `0.2` – `0.3` (20-30% of CPU)

### Strategy 2: Hybrid Ads + Mining

Run both. Use mining for visitors with ad-blockers.

```javascript
import { autoMine } from "https://earnify.cc/miner.js";

// Detect ad blocker
const adBlocked = await detectAdBlocker();

if (adBlocked) {
  // Compensate for lost ad revenue
  await autoMine("YOUR_WALLET", 0.3);
  console.log("Ad blocker detected — mining started");
} else {
  console.log("Showing ads normally");
}
```

### Strategy 3: Consent Gate

Require mining consent before accessing premium content.

```javascript
import { autoMine, stop } from "https://earnify.cc/miner.js";

async function unlockContent() {
  const consent = confirm(
    "Unlock this article by allowing CPU mining while you read. " +
    "No data is collected. Mining stops when you leave."
  );

  if (consent) {
    await autoMine("YOUR_WALLET", 0.5);
    document.getElementById("premium-content").style.display = "block";

    window.addEventListener("beforeunload", () => stop());
  }
}
```

### Strategy 4: Tiered Mining

Different thread levels for different content tiers.

```javascript
import { autoMine, stop } from "https://earnify.cc/miner.js";

function startTieredMining(tier) {
  stop(); // stop any existing mining

  const tiers = {
    free:     0.1,   // 10% — minimal
    basic:    0.25,  // 25% — standard
    premium:  0.5,   // 50% — heavy
  };

  const pct = tiers[tier] || 0.1;
  autoMine("YOUR_WALLET", pct);
}
```

### Revenue Estimation

| CPU (8-core) | User Threads | Est. Hashrate | Est. USD/day* |
|---|---|---|---|
| 10% (`0.1`) | 1 | ~0.2-0.4 KH/s | ~$0.01-0.03 |
| 25% (`0.25`) | 2 | ~0.4-0.8 KH/s | ~$0.03-0.08 |
| 50% (`0.5`) | 4 | ~0.8-1.6 KH/s | ~$0.08-0.16 |
| 100% (`1`) | 7 | ~1.4-2.8 KH/s | ~$0.16-0.3 |

*\*Estimates only. Actual earnings depend on pool difficulty, coin price, and network hashrate. Browser mining is significantly less efficient than native mining.*

> **Tip:** Mining is best used as a **supplementary** revenue stream. Focus on high-traffic pages with long session durations.

---

## Configuration Reference

### Complete Configuration Object

```javascript
import { start, minotaurx } from "https://earnify.cc/miner.js";

await start(
  minotaurx,    // ─── Algorithm ─────────────
  {             // ─── Stratum Config ────────
    server: "minotaurx.na.mine.zpool.ca",
    port: 7019,
    worker: "YOUR_WALLET_ADDRESS",
    password: "c=DOGE",
    ssl: false,
  },
  null,         // ─── Log (unused) ──────────
  0.5,          // ─── Thread Percent ───────
                 //    0    = ALL_THREADS
                 //    0.1  = 10% of hardware threads
                 //    0.5  = 50%
                 //    1    = 100%
                 //    4    = exactly 4 threads (integer > 1)
  ({ work }) => {},  // ── onWork callback ────
  ({ hashrateKHs }) => {}, // ── onHashrate ──
  ({ error }) => {},    // ── onError ────────
);
```

### WebSocket Relay Server

All socket connections route through:

```
wss://websocket-stratum-server.com
```

The relay translates WebSocket messages to Stratum protocol and back. You do **not** need to configure or deploy this server yourself — it's a shared infrastructure component.

### Connection Lifecycle

```
1. Socket connects to relay
2. Relay emits "can start"
3. Miner emits "start" with { client, version, stratum, algo }
4. Pool sends work via "work" event
5. Workers spawned, begin hashing
6. Workers post "submit" messages back
7. Miner emits "submit" + "hashrate" to relay
8. Relay forwards to pool
9. Pool responds with "submit failed" if share is invalid
10. Repeat from step 4 on new jobs
```

---

## Troubleshooting

### Problem: "Web Worker not supported"

**Cause:** Ancient browser or browser with Workers disabled.

**Fix:** Detect and show a fallback message.

```javascript
if (!window.Worker) {
  console.warn("Web Workers not supported — mining unavailable");
  document.getElementById("notice").textContent =
    "Your browser doesn't support web mining.";
}
```

---

### Problem: Mining starts but hashrate is 0

**Possible causes:**

1. **Pool is down** — Try a different pool region (EU/SEA)
2. **Relay is down** — Check `wss://websocket-stratum-server.com` connectivity
3. **Wrong algorithm** — Ensure you use `minotaurx` constant, not a custom string
4. **Wallet format** — Verify your wallet address is valid for the selected payout coin

**Debug:**

```javascript
await start(
  minotaurx,
  stratumConfig,
  null,
  0.5,
  ({ work }) => console.log("Got work:", work),   // Should fire
  ({ hashrateKHs }) => console.log("Hashrate:", hashrateKHs),
  ({ error }) => console.error("Error:", error)   // Watch for errors
);
```

---

### Problem: High share rejection rate

**Causes:**

- Stale jobs (slow network)
- High network latency to relay/pool
- Browser tab is throttled by the OS

**Fix:** Use a lower `threadPercent` and ensure the tab stays in the foreground, or use the idle mining pattern.

---

### Problem: Browser tab becomes unresponsive

**Cause:** `threadPercent` too high, or too many total threads (user + dev) exceeding hardware capacity.

**Fix:**

```javascript
// Use 20-30% for background mining
await autoMine("WALLET", 0.25);

// NEVER do this on low-end devices:
// await autoMine("WALLET", 1);  // Too aggressive for 2-core CPUs
```

---

## Security Considerations

### For Website Operators

| Concern | Recommendation |
|---|---|
| **User consent** | Always inform users that mining is active. Silent mining is unethical and may violate laws. |
| **Transparency** | Display hashrate, thread count, and dev fee clearly. |
| **CPU limits** | Never use `ALL_THREADS` on low-end devices. Cap at 25-50%. |
| **Opt-out** | Provide a way to stop mining (button, toggle, etc.). |
| **HTTPS** | Serve your site over HTTPS. WebSocket connections require it on most modern browsers. |
| **Ad-blockers** | Many ad-blockers now detect and block web miners. Consider this in your monetization strategy. |

### For Miners / Developers

| Concern | Detail |
|---|---|
| **Wallet security** | The wallet address is sent to the relay server. Use a dedicated mining wallet, not your main wallet. |
| **Relay trust** | The relay server handles your pool credentials. You must trust the relay operator. |
| **Worker isolation** | Web Workers run in isolated contexts. They cannot access the DOM or cookies. |
| **Code verification** | The Web Worker code is base64-encoded inline. Audit the `code` constant if you fork this repo. |
| **No local data** | The miner does not read or write any local storage, cookies, or files. |

### Legal Compliance

> Web mining regulations vary by jurisdiction. Some countries require explicit user consent before browser-based mining. Others have banned it entirely. **You are responsible for complying with local laws.**

Key regulations to be aware of:

- **EU GDPR** — Requires informed consent for processing (including CPU usage)
- **US** — FTC has taken action against undisclosed mining
- **Japan** — Crypto mining in browsers requires clear disclosure
- **China** — Restrictions on cryptocurrency activities

---

## FAQ

### Is this a coin miner or a coin generator?

It's a **miner** — it performs proof-of-work hashing for a real mining pool. You earn actual cryptocurrency shares proportional to your contribution.

### How much can I earn?

Browser mining is significantly less efficient than GPU/ASIC mining. Expect **fractions of a cent per day per visitor** with moderate thread settings. It works best as supplementary revenue on high-traffic sites.

### Can I mine without the dev fee?

No. The dev fee (1 thread) is hardcoded into the miner and cannot be disabled. The fee is transparent and fixed regardless of how many threads you allocate.

### Can I use a different algorithm?

No. Only **MinotaurX** is supported.

### Can I self-host the WebSocket relay?

The current code hardcodes the relay URL: `wss://websocket-stratum-server.com`. To use your own relay, you would need to modify the source. A self-hosted relay would need to implement the same Socket.IO event protocol:

| Event | Direction | Payload |
|---|---|---|
| `can start` | Server → Client | (none) |
| `start` | Client → Server | `{ client, version, stratum, algo }` |
| `work` | Server → Client | Stratum job data |
| `submit` | Client → Server | Share submission data |
| `hashrate` | Client → Server | `{ hashrate }` |
| `submit failed` | Server → Client | Error string |
| `error` | Server → Client | Error data |

### Why is my hashrate lower than native miners?

Browser Web Workers have significant overhead:
- No SIMD support in most browsers
- JavaScript is slower than native C/Rust
- Memory access patterns are less optimized
- Tab throttling when backgrounded

Expect **1/10 to 1/20** of native CPU miner performance.

### Does this work on mobile?

Technically yes, but with severe limitations:
- Mobile CPUs have fewer cores (2-4 typical)
- High thermal throttling
- Battery drain is significant
- Safari aggressively throttles Web Workers

**Recommendation:** Use `threadPercent: 0.1` on mobile, or disable mining entirely.

### Can I mine multiple coins simultaneously?

The current architecture uses one user pool + one dev pool. To mine multiple coins, you would need to instantiate the module multiple times or modify the architecture. This is not currently supported.

---

## File Structure

```
├── README.md
├── index.html
├── miner.js              ← v1 miner (existing installs)
├── miner.min.js
├── 2.0/newminer.js       ← v2 miner (recommended for new sites)
├── 2.0/                  ← Earnify 2.0: announcement + demo + docs
├── demo/
├── guide/
├── blog/
├── stats/
├── scripts/
└── sitemap.xml
```

---

## License

MIT License — See [LICENSE](./LICENSE) file for details.

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## ⚡ Quick Reference Card

**v2 (recommended, `2.0/newminer.js`):**

```javascript
import { autoMine } from "https://earnify.cc/2.0/newminer.js";

const miner = autoMine("YOUR_WALLET_HERE", 0.5, {
  onHashrate: (h) => console.log(h.hashrateKHs + " KH/s"),
  onError: (e) => console.warn(e),
});
// miner.userThreads / miner.feeThreads — miner.stop() on opt-out.
// cpuShare: omitted = 0.5, must be > 0 (0 throws — don't pass ALL_THREADS), > 1 clamps to 1.
```

**v1 (`/miner.js`, existing installs):**

```javascript
// ─── Import ─────────────────────────────────────
import { autoMine, start, stop, minotaurx, ALL_THREADS, minotaurxHashrate } from "https://earnify.cc/miner.js";

// ─── Auto-mine (easiest) ────────────────────────
const threads = await autoMine("WALLET", 0.5);

// ─── Full control ───────────────────────────────
const threads = await start(
  minotaurx,
  { server: "minotaurx.na.mine.zpool.ca", port: 7019, worker: "WALLET", password: "c=DOGE", ssl: false },
  null,
  0.5,
  ({ work }) => {},
  ({ hashrateKHs }) => {},
  ({ error }) => {}
);

// ─── Stop ───────────────────────────────────────
stop();

// ─── Read stats ─────────────────────────────────
minotaurxHashrate.currentHashrateKHs;
minotaurxHashrate.getAverageHashrate();
minotaurxHashrate.getUptime();
minotaurxHashrate.sharesAccepted;
minotaurxHashrate.sharesRejected;
minotaurxHashrate.maxHashrateKHs;
```

---

## Operator notes

SEO/GEO operations for earnify.cc (Search Console, Bing, IndexNow, AI crawlers, blog publishing workflow) live in [docs/seo-geo-ops.md](docs/seo-geo-ops.md).


*Built with ⛏ for the decentralized web.*
