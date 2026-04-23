# DOTPixel Analysis

[DOTPixel](https://github.com/bifrost-io/dotpixel-io) by Bifrost — a collaborative pixel art game on Polkadot Hub (Asset Hub EVM), built for the Polkadot 2026 Hackathon. Source cloned in `dotpixel-io/`.

## Architecture

| Layer | Stack |
|-------|-------|
| Contract | Solidity (Foundry + Hardhat) |
| Indexer | The Graph (subgraph) |
| Frontend | Next.js 16, React 19, wagmi v2, viem v2 |
| Chain | Polkadot Hub (Asset Hub EVM) |

## How It Works

- **1000x1000 pixel grid** — each pixel has an owner and a price.
- Users **buy** pixels (not just change them) — there's an ownership model.
- Registration required with an on-chain referral system.
- Multi-round gameplay with FOMO mechanics.

## Fee Model

### Initial Purchase

Each pixel starts at a fixed price of 0.1 DOT (`INIT_PRICE = 1e17 wei`). Revenue split on first buy:

- **50%** to FOMO reward pool
- **42%** protocol fee (40% + 2%)
- **10%** to contributor pool

### Resale (Repurchase)

To take someone else's pixel, you pay **1.35x the previous price** (`PREMIUM_BPS = 1350/1000`) plus a 2% protocol fee. The premium (difference between new and old price) is split:

- **75%** to previous owner (seller profit)
- **20%** to FOMO reward pool
- **5%** to contributor pool (or 2.5% contributor + 2.5% referrer if buyer has an inviter)

The previous owner also gets their original principal back in full.

### FOMO Mechanic

After 150,000 pixels are bought in a round, a 12-hour countdown starts. Every new purchase resets the timer. When it expires, the last buyer wins the entire FOMO pool. This triggers a new round with a fresh canvas.

### Contributor Rewards

A points-based system where players earn 100 points per pixel bought. Contributor pool rewards are distributed proportionally to points during periodic snapshots (every 12 hours).

## Comparison with Character War

| Aspect | DOTPixel | Character War |
|--------|----------|---------------|
| **Initial price** | Fixed 0.1 DOT | Base minimum fee |
| **Price scaling** | 1.35x multiplier on each resale | Fixed increment + exponential time decay |
| **Time decay** | None — prices only go up, never down | Fees dissipate over time (`e^(-λΔt)`) |
| **Ownership** | Yes — pixel has an owner who gets refunded on resale | No ownership — anyone changes any position |
| **Price cap** | None (grows 1.35x indefinitely) | Optional maximum fee |
| **Rounds** | Yes — FOMO pool triggers new rounds | No — continuous canvas |
| **Referrals** | On-chain referral with bonus rewards | Not planned |
| **Game model** | Speculative (early buyers profit from later ones) | Collaborative (r/place-like) |

## Key Takeaways for Character War

1. **DOTPixel is ownership-based** — Character War explicitly avoids that. No ownership, fees decay over time, fundamentally different game.
2. **No time decay in DOTPixel** — prices ratchet up 35% per trade and never come down. Character War's exponential dissipation keeps the canvas fluid and accessible.
3. **DOTPixel uses rounds** — the FOMO pool creates natural game endings. Character War's canvas is meant to be continuous and evolving.
4. **DOTPixel is speculative** — closer to a ponzi/FOMO game where early buyers profit from later ones. Character War is more r/place-like (collaborative canvas, not speculative).
5. **Tech stack is relevant** — Solidity + Foundry for contracts, Next.js + wagmi/viem for the frontend is a solid reference stack for Character War's implementation.
