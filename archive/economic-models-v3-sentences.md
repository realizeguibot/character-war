# Economic Models v3: Sentence-First Design

## The UX

1. Click a cell on the grid
2. Type a sentence (e.g., "BITCOIN TO 100K")
3. See the total price — sum of per-cell costs along the path
4. Drag the starting point around — price updates live
5. See a heatmap: cheap areas (green) vs expensive areas (red)
6. Option: "fill gaps" — skip occupied cells, weave your sentence around existing content
7. One click to purchase. One transaction. Whole sentence is atomic.

---

## The Fundamental Asymmetry

A sentence is only as strong as its weakest character.

- **"BITCOIN TO 100K"** = 15 characters
- Attack cost: overwrite 1 character (the cheapest one)
- Defense cost: protect all 15 characters
- Attacker advantage: ~15:1

This is not a bug. This IS the game. Sentences are fragile. That fragility drives all the interesting behavior.

---

## Experiment 1: Linked Sentences (Atomic Ownership)

**Idea:** When you buy a sentence, the contract stores it as a single unit — a "Message" with a start position, direction, and string. All characters in the message share a single pool of ETH.

**Mechanics:**
- You pay X ETH for "BITCOIN TO 100K" starting at (10, 5) going right.
- The X ETH is distributed evenly across all 15 cells as their "shield."
- To overwrite ANY single cell in the message, attacker pays > shield_per_cell.
- When ONE cell is overwritten, the entire message is "broken." Remaining cells drop to zero shield — free to take.

**What happens:**
- Messages are glass cannons. Expensive to place, cheap to shatter.
- Attackers target the weakest point (most contested cell, or the cell where two messages overlap).
- Broken messages leave free real estate — land rush to claim the debris.
- Encourages SHORT messages (cheaper to defend) vs LONG messages (more visible but fragile).

**Pricing UX:**
- User sees: "BITCOIN TO 100K — Total: 0.15 ETH (0.01/cell)"
- Drags starting point → some cells overlap existing messages → those cells cost more (must outbid current shield)
- Cheapest path highlighted automatically

**Problem:** One character kill = entire sentence dies. Might be TOO fragile. Nobody would write long messages.

---

## Experiment 2: Degrading Sentences (Partial Survival)

**Idea:** A broken sentence doesn't fully die. Each surviving character retains its shield. But the owner can "abandon" remaining characters to get a partial refund.

**Mechanics:**
- Buy "BITCOIN TO 100K" for 0.15 ETH.
- Someone overwrites the "O" → message is now "BITC IN T  100K" (visually broken).
- Owner can:
  - **Do nothing** — remaining 14 characters keep their shields, slowly decay.
  - **Abandon** — reclaim remaining shield ETH from the 14 surviving cells (partial refund).
  - **Repair** — pay to re-place the missing "O" (at current market rate for that cell).

**What happens:**
- Less brutal than Experiment 1. Messages degrade instead of shattering.
- Creates a "repair economy" — owners come back to patch their messages.
- Trolls must commit to sustained griefing (keep attacking after repairs).
- Abandoned characters become free real estate with a delay.

**Pricing UX:**
- Same as Experiment 1, but user also sees: "If broken, you can reclaim ~80% of unaffected cells."
- This lowers the psychological cost of buying long messages.

---

## Experiment 3: Sentence Bounties (Profit from Destruction)

**Idea:** Combine sentence purchases with the Bait & Profit model. Getting your sentence destroyed is profitable.

**Mechanics:**
- Buy "BITCOIN TO 100K" for 0.15 ETH.
- To overwrite any cell, attacker pays 1.5x the shield on that cell.
- Original sentence owner gets their ETH back + profit on the attacked cell.
- BUT: when a cell is attacked, the whole sentence is "cracked." Remaining cells' shields decay 10x faster.

**What happens:**
- Placing a provocative sentence is a TRAP. You WANT someone to attack it.
- "ETHEREUM IS DEAD" placed in a busy area = guaranteed profit when an ETH maxi pays to destroy it.
- After the crack, the remaining characters decay fast — opening space for new sentences.
- Creates a cycle: bait sentence → attack → profit → decay → new bait.

**The "fill the gaps" mechanic:**
- After a sentence decays, there are scattered surviving characters.
- New users can "fill gaps" — type a sentence that weaves BETWEEN existing characters.
- UI shows: occupied cells dimmed, your sentence flows around them.
- This creates layered, overlapping text — visual chaos that rewards creative placement.

---

## Experiment 4: Sentence Auctions (Cheapest Path)

**Idea:** Focus entirely on the "find the cheapest starting point" UX. Every cell has a live price. Buying a sentence = buying a path through the price landscape.

**Mechanics:**
- Every cell has a current price (based on its shield/last payment, decaying over time).
- Typing a sentence shows the total cost from the current cursor position.
- UI features:
  - **Drag to reposition** — total price updates in real-time.
  - **"Cheapest spot" button** — auto-finds the cheapest horizontal starting position for your sentence length.
  - **Direction toggle** — horizontal, vertical, diagonal. Each direction has different pricing.
  - **"Snake mode"** — sentence follows a custom path you draw, cell by cell.

**Pricing formula per cell:**
```
cell_cost = max(base_fee, current_shield * overwrite_multiplier)
sentence_cost = sum(cell_cost for each cell in path)
```

**What happens:**
- Cheap areas are where old content has decayed — natural content recycling.
- Expensive areas are where someone just paid — fresh, defended content.
- The heatmap becomes the primary navigation tool.
- Users naturally avoid expensive areas unless they're specifically targeting someone's message.

---

## Experiment 5: Group Sentences (Crowdfunded Messages)

**Idea:** Multiple users can contribute to a single sentence. Splits cost and defense.

**Mechanics:**
- User A starts: "BITCOIN TO " — pays for 11 characters, leaves cursor open.
- User B appends: "100K" — pays for 4 characters.
- Both are co-owners. Shield is per-contributor per-cell.
- If attacked, both get notified. Either can repair.

**What happens:**
- Communities can crowdfund large messages across the canvas.
- Shared defense — if one person stops caring, others can maintain.
- Could enable "sentence wars" — two groups competing to complete contradictory sentences in the same space.

---

## Key Design Decisions

### What happens when a sentence is partially destroyed?

| Option | Behavior | Vibe |
|--------|----------|------|
| **Glass cannon** | Whole sentence dies, all cells go free | Brutal, fast turnover |
| **Degrading** | Surviving cells keep shields, owner can abandon/repair | Strategic, ongoing |
| **Profitable** | Owner earns from the attack, rest decays fast | Bait economy |

### How do overlapping sentences work?

- **No overlap**: Sentence fails if any cell is occupied. Must find clear space or fill gaps.
- **Outbid overlap**: Can place over existing characters if you pay the overwrite premium per cell.
- **Layer overlap**: Multiple sentences can claim the same cell. Highest bidder's character is displayed. Others are "underneath" and resurface if the top layer is destroyed.

### What's the atomic unit in the smart contract?

- **Option A: Per-character storage.** Contract stores individual cells. "Sentences" are a UI concept only — the contract doesn't know about them. Simplest on-chain, but no linked mechanics.
- **Option B: Message objects.** Contract stores messages as structs: `{owner, start, direction, text, shield[]}`. Enables linked sentence mechanics (glass cannon, cracking). More gas, more features.
- **Option C: Hybrid.** Contract stores per-cell data + a message registry. Cells reference their parent message. Allows both per-cell and per-sentence operations.

---

## Synthesis: Recommended Starting Point

**Experiment 4 (Sentence Auctions)** as the base UX + **Experiment 3 (Sentence Bounties)** as the economic engine.

Why:
- UX is clean: type, see price, drag to cheapest spot, buy.
- Economics are self-sustaining: provocative sentences = profitable bait.
- Decay creates natural content recycling without forced resets.
- "Fill the gaps" emerges naturally from the price landscape.
- On-chain: Option A (per-cell) is simplest. Sentence linking is a UI-layer concept. Keep the contract dumb.
