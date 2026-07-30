# Brevis Circuit Size & Cost Estimator

A single-file, zero-dependency web tool that helps ZK developers **estimate circuit size and gas/token costs for Brevis queries before deployment** — so you catch an oversized circuit or an unexpectedly expensive query before it ever hits the prover.

## Live Demo

Just open `brevis-circuit-estimator.html` in any browser. No build step, no npm install, no server required.

## Features

- **Constraint estimator** — computes total ZK circuit constraints from:
  - Storage slots read (`× 15,000`)
  - Receipts / transactions scanned (`× 25,000`)
  - Custom ZK logic complexity (Low / Medium / High)
- **2²⁶ capacity gauge** — animated progress bar tracking usage against Brevis's `67,108,864` (2²⁶) max constraint limit, with:
  - 🟡 Amber warning at 80%+ ("Approaching Circuit Capacity")
  - 🔴 Red flashing alert past 100% ("Circuit Size Exceeded — proof will fail on-chain")
- **Live on-chain gas price** — fetches real-time gas price via `eth_gasPrice` JSON-RPC calls against public RPC nodes (drpc.org) for Ethereum Mainnet, BNB Chain, Arbitrum, and Base.
- **Live market prices** — pulls ETH / BNB / BREV token prices from the CoinGecko public API, with automatic fallback to built-in estimates if a network/CORS restriction blocks the live call.
- **Full cost breakdown** — gas units → native token cost → USD cost → final cost in BREV, all recalculated live as you type.
- **Dual premium themes** — Web3 Dark Mode (neon cyan/purple on deep navy) and Developer Light Mode (clean corporate blue), toggled instantly and remembered via `localStorage`.
- **Fully responsive** — dashboard grid on desktop, single-column stack on mobile.

## Usage

1. Clone or download this repo.
2. Open `brevis-circuit-estimator.html` directly in your browser (double-click works fine).
3. Adjust the query parameters on the left — everything recalculates live.
4. Hit **Sync Live Data** any time to refresh gas price and token prices.

## Tech Stack

Plain HTML + CSS (custom properties for theming) + vanilla JavaScript. No frameworks, no build tools, no external JS libraries.

## Disclaimer

All figures (gas baseline, per-constraint scaling, network base factors) are reasonable planning estimates, not guarantees. Live gas/price data depends on third-party public endpoints (drpc.org, CoinGecko) and may fall back to static estimates if those are unreachable. Always verify against actual Brevis SDK circuit compilation before mainnet deployment.

## License

MIT
