# Economic Model v4: Radical Market Sentences (v1 — No Bundles)

## The UX Flow

1. Click a cell on the grid
2. Type a sentence (e.g., "BITCOIN TO 100K")
3. Set a **sell price per cell** — the Harberger self-assessed price. Anyone can force-buy any cell at this price.
4. Deposit ETH into your **account** — shared pot that drains as tax for all your active orders.
5. Purchase. One transaction places N independent orders (one per cell).
6. Modify or retract any order at any time.

The sentence is a UI convenience. On-chain, each cell is an independent order.

---

## The Order

An order is a standing instruction:

> "I will buy cell (x,y) when its defense price drops to **P** or below, to place character **X**. Once I hold it, I will sell it for **Y**. I will hold it for at most **D** time."

| Field | Meaning |
|-------|---------|
| **cell** | Which cell (x, y) |
| **character** | What letter to display |
| **maxBuyPrice** | Max I'll pay to acquire this cell. If combined active defense ≤ this, order can execute. |
| **sellPrice** | My Harberger self-assessed price. Anyone can force-buy from me at this price. This is also my contribution to the cell's pooled defense. |
| **activeDuration** | Max time to stay active. After this, order deactivates. (0 = infinite) |
| **expiry** | When the order is removed entirely, active or not. (0 = infinite) |

### Order Lifecycle

```
PLACED → DORMANT ←→ ACTIVE → EXPIRED/RETRACTED
              ↑         |
              +---------+
              (cell lost, or activeDuration reached)
```

- **Dormant**: Waiting. Character not displayed. No tax. Can be woken up.
- **Active**: Character displayed. Paying tax. Contributing to cell defense.
- An order flips between dormant and active as the cell changes hands.

---

## The Account (Shared Pot)

Each user has ONE account balance in the contract. All their active orders drain from it.

```
User deposits 1 ETH into their account.
Places 50 orders across the canvas.
Only 10 are active (their characters are displayed).
Tax drains from the 1 ETH based on those 10 orders' sellPrices.
When account hits 0, ALL active orders die. Cells become vacant.
```

### Why Shared Pot

- **No locked funds per character.** Deposit once, use everywhere.
- **Flexible reallocation.** Change orders without retract-and-redeposit.
- **Single balance to manage.** User sees: "Account: 0.83 ETH. Burn rate: 0.005 ETH/day. Runway: 166 days."
- **Top up anytime.** Just deposit more ETH. All orders benefit.
- **Withdraw anytime.** Pull unused balance. If balance drops below what active orders need, orders start dying (highest sellPrice first — kill the biggest drain to preserve the most orders).

### Tax Formula

```
user_total_tax_per_block = sum(order.sellPrice for each ACTIVE order) * tax_rate / blocks_per_day
user_runway = user.account / user_total_tax_per_block
```

Tax goes to the Epoch Pot (protocol revenue).

---

## Core Mechanics

### Placing Orders

```
User places "HELLO" starting at (10, 5) going right.
Creates 5 orders:
  (10,5): char="H", maxBuy=0.02, sell=0.01, duration=infinite
  (11,5): char="E", maxBuy=0.02, sell=0.01, duration=infinite
  (12,5): char="L", maxBuy=0.02, sell=0.01, duration=infinite
  (13,5): char="L", maxBuy=0.02, sell=0.01, duration=infinite
  (14,5): char="O", maxBuy=0.02, sell=0.01, duration=infinite

User account: 0.5 ETH
Active tax: 5 × 0.01 × 5%/day = 0.0025 ETH/day
Runway: 200 days
```

For each cell:
- If cell is empty → order goes active immediately (free claim).
- If cell shows the same character → order pools with existing defense (active).
- If cell's combined defense ≤ maxBuyPrice → order force-buys (pays existing owners), goes active.
- If cell's combined defense > maxBuyPrice → order goes dormant (waiting for price to drop).

### Force-Buying a Cell

Anyone can buy any cell by paying the combined sellPrice of all active orders on that cell.

```
Cell (11,5) = "E", combined defense = 0.01 ETH
Attacker places order: char="X", maxBuy=0.05, sell=0.02
0.05 >= 0.01 → force-buy executes.
0.01 ETH debited from attacker's account.
0.01 ETH credited to "E" order owners' accounts (split proportionally).
"E" orders go dormant. Attacker's "X" order goes active.
Any dormant "X" orders from other users also activate and pool.
```

The attacker pays the actual combined price, not their maxBuyPrice. maxBuyPrice is just the ceiling. If the attacker's account can't cover the cost, the order goes dormant instead.

### Waking Up Dormant Orders

Dormant orders activate when their conditions are met:

1. **Cell becomes vacant** (last active order drains/retracts) → dormant order with the highest sellPrice for any character claims it. If tied, first-placed wins.
2. **Cell's defense drops below maxBuyPrice** (an active order drains/retracts, lowering combined price) → dormant order can now afford to force-buy. Executes automatically.
3. **Character is written by someone else** → dormant orders for that same character activate and pool into defense.

This solves the "vacant cell" problem. Cells don't stay empty if anyone has a dormant order on them.

### Modifying Orders

Any order can be changed at any time:

- **Change character** — switch what letter you want. If you were active, you go dormant (your old character loses your defense). New character may or may not activate depending on cell state.
- **Change sellPrice** — raise or lower your Harberger price. Combined defense updates immediately. Tax burn rate changes.
- **Change maxBuyPrice** — raise or lower your acquisition ceiling. Might trigger a dormant order to execute if the new maxBuy covers current defense.
- **Change activeDuration** — extend or shorten how long you'll hold.
- **Retract** — remove the order entirely.

No need to retract and re-place. One operation, no defense gap.

---

## Same-Letter Pooling (Sponsoring)

### Core Rule

**Every active order for the same character at the same cell pools together.**

Combined defense = sum of all active sellPrices for that character.

```
Cell (10, 5) = "H"

Active orders:
  User A: sell 0.01 ETH
  User B: sell 0.005 ETH
  User C: sell 0.008 ETH

Combined defense: 0.023 ETH
To force-buy: pay 0.023 ETH (split proportionally: A gets 43%, B gets 22%, C gets 35%)
```

### Sponsoring = Just Placing an Order

To sponsor "BITCOIN" on the canvas:
- Place orders for "B", "I", "T", "C", "O", "I", "N" at the same cells.
- Your sellPrices pool with existing defense.
- Tax drains from your shared account.
- No special action. Same primitive as placing your own content.

---

## Active vs Dormant

| | Active | Dormant |
|-|--------|---------|
| Character displayed | Yes | No |
| Pays tax | Yes | No |
| Contributes to defense | Yes | No |
| Can be force-bought | Yes (at sellPrice) | N/A |
| Transitions to | Dormant (cell lost, duration reached) | Active (conditions met) |

---

## The Harberger Dilemma

**sellPrice too low:**
- Cheap tax, long runway.
- But anyone can snipe your cell for almost nothing.

**sellPrice too high:**
- Expensive to attack.
- But tax eats your account fast.

**maxBuyPrice vs sellPrice:**
- maxBuy > sell: You're willing to pay more to acquire than to defend. Aggressive entry, moderate hold.
- maxBuy = sell: Symmetric. You value the cell consistently.
- maxBuy < sell: Defensive posture — "I won't overpay to acquire, but if I get it cheap I'll defend it hard."

---

## Economics

### Money Flow

| Event | Who pays | Who receives |
|-------|----------|-------------|
| Deposit to account | User | Contract holds balance |
| Tax (continuous) | User's account drains | Epoch Pot (protocol) |
| Force-buy | Buyer's account debited combined defense | Payment goes to defenders' accounts |
| Retract order | — | Nothing (account balance unchanged) |
| Withdraw from account | — | User gets unused balance back |
| Account hits 0 | — | All user's active orders die. Cells go vacant. |

---

## On-Chain Data Model

```solidity
struct Order {
    address owner;
    uint32 cellId;            // (x,y) encoded
    bytes1 character;         // what letter this order wants
    uint256 maxBuyPrice;      // max willing to pay to acquire cell
    uint256 sellPrice;        // Harberger assessed price (defense contribution)
    uint256 activeDuration;   // max active time (0 = infinite)
    uint256 expiry;           // when order is removed (0 = infinite)
    uint256 activeStartBlock; // when last became active (reset on each activation)
    bool isActive;            // currently active or dormant
}

struct Account {
    uint256 balance;          // shared pot
    uint256 lastTaxBlock;     // last block tax was collected
    uint256 totalActiveSellPrice; // sum of sellPrices of all active orders (cached, for tax calc)
}

struct Cell {
    bytes1 activeChar;        // currently displayed character
    uint256 combinedPrice;    // sum of active orders' sellPrices (cached)
}
```

### Key Operations

All payments flow through the account. No msg.value on order operations.

- **deposit()** payable — add ETH to user's account.
- **withdraw(amount)** — pull from account. If balance can't cover active orders' tax, highest-sellPrice orders die first.
- **placeOrders(cells[], characters[], maxBuyPrices[], sellPrices[], activeDuration, expiry)** — batch create orders. For each cell, auto-resolves: active, dormant, or force-buy. Force-buy cost debited from account.
- **modifyOrder(orderId, newChar?, newMaxBuy?, newSell?, newDuration?)** — change any field. Triggers state re-evaluation (may cause force-buy from account, or deactivation).
- **retractOrder(orderId)** — remove order. Cell defense drops.
- **collectTax(userAddress)** — anyone can call. Drains tax from account. If account empty, deactivates orders (highest sellPrice first).

---

## Edge Cases

**Account insolvency:** User's account drains to 0. Active orders die highest-sellPrice-first. Cells lose defense. Dormant orders on those cells may wake up. Cascade: one user going broke can free up many cells at once.

**Dormant orders that can't pay are inactive.** If your account is empty, your orders can't activate even if the character matches or the cell is vacant. They sit inert until you top up. Not dormant (waiting for conditions), not active (paying tax) — just dead weight until funded.

**Dormant order priority on vacant cell:** Multiple funded dormant orders for different characters target the same cell. Highest sellPrice wins — the user willing to defend the most gets priority.

**Auto-execution gas:** Dormant orders waking up requires someone to pay gas. Lazy evaluation: activation checked when anyone interacts with the cell (place, modify, collectTax). Between interactions, the cell may appear vacant even though dormant orders "should" have claimed it.

**Force-buy payment:** Always from buyer's account, always to defenders' accounts. If account can't cover the force-buy cost, order stays dormant.

**Modification triggers re-evaluation.** User A's dormant order raises maxBuyPrice. If new maxBuy covers current defense and account has funds, force-buy auto-executes.

**Force-buy pays actual defense, not maxBuy.** Cell defense is 0.001, attacker's maxBuy is 1.0 → attacker pays 0.001. maxBuy is a ceiling.

**Force-buy proceeds go to defenders' accounts.** This extends their runway for other orders. Getting bought out is net-zero (you receive exactly your sellPrice) but the ETH stays in-system fueling your other positions.

**Dormant orders don't block cell usage.** A cell with only dormant orders shows nothing until one wakes up via lazy evaluation on next interaction.

**collectTax as MEV.** Anyone can call collectTax on any user. Bots will call it on nearly-empty accounts to kill orders and free cells where they have dormant orders waiting. This is by design — no hiding from tax.
