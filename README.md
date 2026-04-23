# Character War

A blockchain-based collaborative canvas where users pay to change characters at positions on a shared 2D grid — inspired by Reddit's r/place, but on-chain and with dynamic pricing.

## Goal

Build a decentralized app (DApp) on an EVM-compatible blockchain where anyone can modify a character at any position on a shared canvas by paying a fee. The canvas evolves over time as users compete and collaborate to shape its content.

## Core Mechanics

- **2D character grid**: Each position holds one character. There is no ownership — anyone can change any position at any time.
- **Dynamic per-position fees**: Each position has its own fee that increases with each modification and decays over time (exponential dissipation: `Fee(t) = Fee_current * e^(-λ * Δt)`). Fees are bounded by a minimum and an optional maximum.
- **On-chain transparency**: Every modification is recorded on-chain with a timestamp, enabling a full history of the canvas.

## Fee Model

- A base minimum fee applies to all positions.
- Each change at a position increases its fee by a fixed increment.
- Fees decay over time if the position is left unchanged, following an exponential dissipation curve.
- No regional scaling — each position is independent.
- No cooldown period.

## App Design

- **Main screen**: The full canvas displayed with Google Maps-style navigation (pan, zoom, click).
- **Interaction flow**: Click a position → see current character and fee → if not logged in, prompt wallet connection → choose new character → sign transaction → loading indicator until confirmation.
- **Wallet support**: MetaMask, WalletConnect, and other EVM-compatible wallets. Works in wallet in-app browsers and via WalletConnect from mobile Chrome.
- **Burger menu**: Login/logout, canvas history viewer (timeline scrubber), settings, help/about.
- **Real-time updates**: Canvas reflects changes as they happen for all users.
- **Responsive**: Mobile, tablet, and desktop support (PWA considered).

## Conversation Summary

The archived conversation covers the iterative design of this app:

1. **Initial concept** — A pixel-war-style canvas on blockchain where users pay to change characters. Started with NFT ownership and complex tokenomics.
2. **Simplification** — Removed ownership mechanics, NFTs, and token staking. Simplified to: pay to change a character at a position, no ownership.
3. **Fee model iteration** — Explored fixed fees, activity-based scaling, incremental fees, cooldowns, and regional pricing. Settled on per-position dynamic fees with time-based exponential decay, bounded by min/max.
4. **Mobile/wallet integration** — Discussed MetaMask on mobile, WalletConnect, `window.ethereum` injection, and deep linking for Chrome on Android.
5. **UI/UX design** — Designed the main canvas screen, click-to-edit flow, wallet login prompts, transaction feedback, burger menu with history viewer, and map-like navigation.
6. **Marketing strategy** (parked) — Pre-launch community building, influencer partnerships, airdrops, launch events, and post-launch engagement. Deferred to focus on app spec first.

## Economic Models

The fee model is under active exploration. See [Economic Model Experiments](economic-models.md) for 6+ models that balance rewarding content longevity while preventing stale consensus — including attention-economy approaches inspired by X/YouTube, staking/betting mechanisms, and hybrid designs.

## Prior Art

- [DOTPixel Analysis](analysis-dotpixel.md) — A pixel war game on Polkadot Hub by Bifrost. Ownership-based speculative model with 1.35x price escalation and FOMO pool mechanics. Very different from Character War's no-ownership, time-decaying fee approach. Source cloned in `dotpixel-io/`.

## Technical Notes

- Smart contract on an EVM-compatible chain (Layer 2 like Polygon or Optimism considered for gas costs).
- Smart contract audit planned before launch.
- Architecture should be modular and audit-ready.
