# UX Spec: Character War

## Placing a Sentence

### 1. Click a Cell

Click any cell on the grid. Two things happen:

- **Heatmap overlay** appears on the entire grid. Colors show cell defense prices (green = cheap/empty, red = expensive). The heatmap helps you visually find affordable space.
- **Cursor activates** at the clicked cell. Ready to type.

### 2. Type

Start typing. Characters fill cells left to right from the cursor. Each keystroke advances to the next cell. You see your sentence appearing on the grid in real-time (preview state, not submitted yet).

- Typing over occupied cells shows them highlighted (you'll need to force-buy these).
- Typing over empty cells shows them as free claims.
- The heatmap updates the preview — you can see at a glance which letters will be cheap vs expensive.

### 3. Move the Sentence

Drag from **any point** in your previewed sentence to reposition the whole thing. The sentence moves as a unit. Heatmap updates live as you drag — total cost changes in real-time.

This lets you slide your message around to find the cheapest placement, avoid expensive cells, or deliberately target someone's content.

### 4. Set Prices & Durations

A panel (position TBD — sidebar? bottom drawer? floating?) shows:

| Field | Description | Default |
|-------|-------------|---------|
| **Buy price** | Max you'll pay per cell to acquire | Auto-filled: current defense of most expensive cell in your sentence |
| **Sell price** | Your Harberger assessed price per cell | TBD |
| **Active duration** | How long to hold | Infinite |
| **Expiry** | When order is removed entirely | Infinite |

The panel shows a live summary:
```
"BITCOIN TO 100K" — 15 cells
Buy cost: 0.042 ETH (3 occupied cells) + 0 (12 empty cells)
Sell price: 0.01 ETH/cell
Tax rate: 0.0075 ETH/day
Account balance: 0.83 ETH
Runway: ~110 days
```

### 5. Submit

Click to place the order. One transaction, all cells.

**Warning popup** if any cell's sell price is below the current market (existing defense on that cell). This means you're setting yourself up to be instantly sniped on those cells. User can acknowledge and proceed or adjust.

### 6. Confirmation

Sentence appears on the grid. Heatmap reflects your new defense. Tax starts draining.

---

## Sponsoring

### Browse & Sponsor Window

A separate panel (tab? sidebar section?) for discovering content to sponsor.

- **Browse the canvas** — click any cell to see its current character, defense breakdown (who has orders, at what prices), and active duration remaining.
- **Sponsor a character** — place an order for the same letter at that cell. Your sellPrice pools into defense. You see the combined defense before and after your contribution.
- **Sponsor a word/sentence** — select a range of cells (click + drag, or click start and end). See all characters in the range. One-click to sponsor the entire sequence — places orders for each character at each cell.

### What You See When Browsing a Cell

```
Cell (10, 5) = "H"
Combined defense: 0.023 ETH

Orders:
  0xA1...3f: sell 0.01 ETH, ~30 days remaining
  0xB2...7c: sell 0.005 ETH, ~12 days remaining  
  0xC3...9a: sell 0.008 ETH, ~45 days remaining

Dormant orders:
  "X": 2 orders, combined 0.015 ETH
  "E": 1 order, 0.01 ETH

[Sponsor "H"] [Place competing order]
```

---

## Sharing Orders (Links)

### Creating a Shareable Link

After previewing a sentence (typed + positioned on the grid, before or after submitting), user can generate a **shareable link**.

The link encodes:
- Cell positions
- Characters at each position
- Optionally: suggested sell price, duration

### Opening a Shared Link

When someone opens the link:

1. The grid loads with the sentence highlighted/previewed at the specified positions.
2. The heatmap shows current defense at those cells.
3. The price/duration panel is open with suggested values (if provided) — **but the user sets their own prices and durations.**
4. One click to place their sponsoring orders.

This lets creators rally support: "Help defend BITCOIN at (10,5) — click this link, set your price, sponsor."

### Link Format

TBD — could be:
- URL with query params: `characterwar.xyz/sponsor?cells=10,5,H;11,5,E;...`
- Short code: `characterwar.xyz/s/abc123` (stored in backend or IPFS)

---

## Heatmap

The heatmap is the primary navigation layer. Always available as a toggle overlay.

### Color Scale

| Color | Meaning |
|-------|---------|
| Empty/transparent | No orders, free to claim |
| Green | Low defense (cheap to buy) |
| Yellow | Medium defense |
| Red | High defense (expensive to buy) |

### Price Label

Each cell shows the **exact defense price in small text** in the corner of the cell. Visible at all zoom levels when the heatmap overlay is on. This gives precise info at a glance without needing to click/hover.

```
┌──────────┐
│0.023     │
│          │
│    H     │
│          │
└──────────┘
```

### What It Shows

- **Default view**: Cell defense price (combined sellPrice of all active orders) — both as color and as corner label.
- Could add alternative views later: tax burn rate, time until expiry, number of sponsors.

---

## Account Management

Accessible from a persistent header/wallet area.

```
Account: 0.83 ETH
Active orders: 47
Burn rate: 0.012 ETH/day
Runway: ~69 days

[Deposit] [Withdraw]
```

- **My Orders** — list of all your orders (active, dormant, inactive). Filter/sort by cell, character, sellPrice, remaining time.
- **Modify** — click any order to change character, prices, durations.
- **Retract** — remove orders individually or in bulk.
- **Runway warning** — alert when runway drops below a threshold (e.g., 7 days).

---

## Interaction Summary

| Action | How |
|--------|-----|
| Place a sentence | Click cell → type → drag to position → set prices → submit |
| Sponsor content | Browse cell → see defense → place matching order |
| Sponsor via link | Open link → see preview → set your prices → submit |
| Move a sentence | Drag from any character in preview |
| Check cell info | Click/hover any cell → see orders, defense, dormant orders |
| Manage account | Header widget → deposit, withdraw, view runway |
| Manage orders | Account panel → list, modify, retract orders |
