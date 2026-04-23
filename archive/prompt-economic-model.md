# Prompt: Design an Economic Model for a Blockchain Canvas App

## Context

We are building **Character War**, a blockchain-based collaborative canvas (like Reddit's r/place) where users pay to change characters at positions on a shared 2D grid. It runs on an EVM-compatible chain via smart contracts.

There is **no ownership** of positions — anyone can change any character at any position at any time, as long as they pay the fee.

## The Core Idea

We want the canvas to function like **advertising space**. Placing a character on the canvas is like buying an ad — you're paying for visibility on a shared public surface. The longer your content stays up and the more attention it gets, the more valuable it was.

## Design Goals

1. **Reward longevity**: People whose messages stay on the canvas for a long time should benefit economically. Their content "earned" its place.
2. **Prevent stale consensus**: The canvas should not freeze. There must be a mechanism that keeps content turning over — no permanent billboards.
3. **Attention = value**: High-traffic, high-visibility areas should cost more, like premium ad placements. Content that attracts engagement is worth more.
4. **Ad-like economics**: Think YouTube (creators earn from views), X (promoted content, engagement-based reach), Google Ads (auction for visibility). The canvas is a marketplace for attention.
5. **Simple enough for a smart contract**: The model needs to be implementable on-chain with reasonable gas costs. Off-chain indexing (e.g., The Graph) can supplement but core economics must be on-chain.

## Constraints

- No ownership of positions (unlike DOTPixel where pixels have owners)
- No cooldown periods
- Must work on EVM (Solidity smart contract)
- Canvas is a 2D grid of single characters (ASCII/unicode)
- Fee must be paid in the chain's native token (e.g., ETH)

## Directions to Explore

Here are starting points — feel free to combine, reject, or invent new ones:

- **Outbid to overwrite**: To change a character, you must pay more than the last person paid for that position. The previous placer gets a cut of your payment as reward (their "ad" earned revenue). Prices reset/decay over time to prevent permanent lockout.
- **Budget drain / lease**: You pay upfront for a "budget" attached to your character. The budget drains over time (like a CPM ad). When it hits zero, the position becomes cheap to take. Drain rate could scale with canvas traffic.
- **Revenue share for live content**: A percentage of all fees paid on the canvas goes into a creator reward pool. Distributed to people whose content is currently live, proportional to survival time. Your message earns passive income while displayed.
- **Attention-weighted pricing**: Positions near high-activity areas cost more (premium placement). Content in quiet corners is cheap. Creates a spatial market for visibility.
- **Disruption incentives**: Stale regions (unchanged for too long) become cheaper to overwrite or accumulate bounties, preventing the canvas from freezing.

## What I Want From You

1. **Propose a complete economic model** — fee structure, revenue splits, reward mechanisms, and anti-consensus mechanics. Be specific with formulas where possible.
2. **Explain the game theory** — what behaviors does this model incentivize? What are the equilibria? How do different player types (casual users, advertisers, trolls, coordinated groups) interact?
3. **Identify weaknesses** — where can this be gamed? What are the failure modes?
4. **Suggest parameters** — what are the tunable knobs and what ranges make sense?
5. **Keep it implementable** — flag anything that would be too expensive on-chain and suggest alternatives.
