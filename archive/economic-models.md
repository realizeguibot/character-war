# Economic Model Experiments

The goal: reward people whose content survives on the canvas, while preventing stale consensus. Inspired by attention economies (X, YouTube) where engagement drives revenue.

Core tension: **rewarding longevity encourages consensus** (people coordinate to keep content up). Every model needs a built-in mechanism that makes consensus less profitable or disruption more attractive.

---

## Model A: Survival Yield + Disruption Bounties

**Concept**: Placing a character is like staking. You earn yield while it survives. But stable regions accumulate bounties that incentivize disruption.

**Mechanics**:
- Pay a fee to place a character. The fee goes into a global reward pool.
- While your character survives, you earn yield from the pool proportional to `stake * time_alive`.
- **Disruption bounty**: If a region (e.g. 5x5 area) has no changes for T time, a bounty starts accumulating. Anyone who changes a character in that region earns the bounty.
- Bounty grows linearly (or exponentially) with stability duration.

**Dynamics**:
- Stability builds bounties, which attract disruptors, which creates fresh content, which stabilizes again.
- Natural cycle: stability -> bounty grows -> disruption -> new content -> stability.
- Good messages survive *because nobody wants to pay to change them*, not because they're protected.

**Anti-consensus**: Bounties make stale regions progressively cheaper and more lucrative to disrupt.

**Weakness**: People could game bounties by disrupting their own stable positions. Might need a minimum bounty threshold or require the disruptor to be a different wallet.

---

## Model B: Engagement Mining (most X/YouTube-like)

**Concept**: Your content earns revenue based on how much activity it attracts nearby. Like YouTube paying creators for views — but "views" = transactions in the vicinity.

**Mechanics**:
- When you place a character, it starts "earning."
- Earnings formula: `reward(pos) = base_rate * nearby_activity * survival_time`
  - `nearby_activity` = number of transactions within a radius since your character was placed
  - `survival_time` = how long your character has been up
- Revenue comes from a percentage of all fees paid on the canvas going into a creator reward pool.
- Creators can claim their accumulated earnings at any time.

**Dynamics**:
- Content near "hot" areas earns more (like trending content on X getting more impressions).
- You want to place characters in high-traffic areas, but those are also more likely to be overwritten.
- Risk/reward tradeoff: safe corner = low yield, busy center = high yield but short lifespan.

**Anti-consensus**: 
- **Monotony penalty**: If N adjacent positions hold the same character, their engagement multiplier drops. Uniform walls of "AAAA" earn less than diverse content.
- This directly rewards interesting, diverse content that draws people to the area.

**Weakness**: `nearby_activity` is an on-chain metric (counting transactions in a radius) which can be expensive to compute. Could approximate with global activity or use an off-chain indexer for the reward calculation with periodic on-chain settlement.

---

## Model C: Stake & Challenge (Prediction Market)

**Concept**: Placing a character is a bet that it will survive. Others can bet against you. Like a prediction market on each position.

**Mechanics**:
- To place a character, you stake tokens (minimum + optional extra). Higher stake = more conviction.
- While your character survives, you earn yield proportional to your stake.
- To overwrite someone's character, you must stake MORE than the current stake.
- When overwritten, previous placer gets: their original stake back + a cut of the new stake (e.g. 20%).
- **Challenge mechanism**: Others can place "challenge bets" against a position (betting it will change). When enough challenge money accumulates, the override fee drops.

**Dynamics**:
- High-stake positions are expensive to change — people put their money where their mouth is.
- But popular targets attract challenges, making them cheaper to override over time.
- Getting overwritten is not purely a loss — you earn a premium for being replaced.

**Anti-consensus**:
- **Open season**: If a position hasn't been challenged in X time, minimum override fee drops to base. Stale = vulnerable.
- Challenges act as a "market signal" — if many people think content should change, it becomes cheaper to change it.

**Weakness**: Complex UX. Users need to understand staking, challenging, and claiming. Could be simplified with good UI.

---

## Model D: Attention Auction

**Concept**: Positions compete for a share of a global reward pool based on "attention" — measured by how often they're involved in or adjacent to transactions.

**Mechanics**:
- A fixed percentage of all fees goes into a daily/weekly reward pool.
- Each position accumulates "attention score" = weighted count of transactions at or near that position.
- At each reward period, the pool is distributed to character placers proportional to their positions' attention scores.
- Attention score decays over time (recent attention counts more).

**Revenue split example**:
- 50% of each fee -> reward pool (distributed to creators by attention)
- 30% -> platform treasury
- 20% -> burned or redistributed

**Anti-consensus**:
- **Diversity bonus**: Positions surrounded by varied characters get an attention multiplier.
- **Stagnation decay**: Attention score decays faster for positions that haven't changed in a long time, even if nearby activity continues. Old content earns less over time.

**Weakness**: Requires tracking attention scores per position — storage-heavy on-chain. Best suited to off-chain computation with on-chain proof/settlement.

---

## Model E: Creative Destruction (Epoch-Based)

**Concept**: Canvas runs in epochs. Characters earn points during an epoch based on survival. Top earners get rewarded. But each new epoch introduces forced entropy.

**Mechanics**:
- Epochs last N days (e.g. 7 days).
- During an epoch, each surviving character earns `1 point per block` (or per hour).
- At epoch end, reward pool is distributed to all character placers proportional to their accumulated points.
- **Forced entropy**: At the start of each new epoch, X% of positions are randomly "cleared" (reset to empty, changeable at minimum fee).
- Users who made the most changes across different positions earn a "diversity multiplier" on their rewards.

**Dynamics**:
- Survival matters — long-lived characters earn more points.
- But forced clearing prevents permanent consensus.
- Diversity multiplier rewards people who contribute across the canvas, not just camp one spot.

**Anti-consensus**: Random clearing + diversity multiplier. You can't just place one message and farm forever.

**Weakness**: On-chain randomness for clearing is tricky (VRF needed). Epochs add complexity and may feel artificial.

---

## Model F: The Bid Model (simplest)

**Concept**: You literally bid on how long your character stays. Higher bid = longer guaranteed survival time. After the guarantee expires, anyone can change it at base price.

**Mechanics**:
- To place a character, you choose a bid amount. Higher bid = longer "protection period."
- During protection, nobody can overwrite your character (or must pay a very high multiplier).
- After protection expires, the position reverts to base fee — first come, first served.
- Revenue from bids goes into a pool distributed to all active participants.

**Protection formula**: `protection_time = bid_amount / rate_per_hour`

**Dynamics**:
- Important messages get high bids and long protection.
- But protection always expires — nothing is permanent.
- After expiry, the position is cheap to take, creating natural turnover.

**Anti-consensus**: Protection always expires. The canvas is guaranteed to turn over.

**Weakness**: During protection, no one can interact with the position. This could make the canvas feel "frozen" if many positions have long protections. Could mitigate by capping max protection time.

---

## Hybrid Ideas

### Survival Yield + Engagement Mining (A + B)
- Earn yield for survival time AND for nearby activity.
- Revenue = `survival_time * nearby_engagement * diversity_bonus`
- Disruption bounties kick in for stale regions.
- Best of both: rewards good content that people interact around, punishes stale consensus.

### Stake & Engage (C + B)
- Stake to place a character (conviction signal).
- Earn based on nearby engagement (quality signal).
- Challenges can lower the override fee (market signal).
- Three-layer system: your earnings reflect how much you bet, how interesting your content is, and whether the crowd agrees it should stay.

---

## Comparison Matrix

| Model | Rewards longevity | Prevents consensus | On-chain complexity | UX simplicity | X/YouTube similarity |
|-------|:-:|:-:|:-:|:-:|:-:|
| A: Survival + Bounties | Yes | Bounties disrupt stale areas | Medium | High | Low |
| B: Engagement Mining | Yes (via survival_time) | Monotony penalty | High | Medium | **Highest** |
| C: Stake & Challenge | Yes (yield on stake) | Challenges + open season | Medium | Low | Medium |
| D: Attention Auction | Yes (attention score) | Stagnation decay | High | Medium | High |
| E: Creative Destruction | Yes (epoch points) | Forced entropy + diversity bonus | Medium | Medium | Low |
| F: Bid Model | Yes (protection) | Protection expires | **Low** | **High** | Low |
| A+B Hybrid | Yes | Bounties + monotony penalty | High | Medium | High |

---

## Open Questions

1. **Where does reward money come from?** Fees paid by users. What split? (pool vs treasury vs burn)
2. **On-chain vs off-chain**: Engagement metrics (nearby activity, attention scores) are expensive on-chain. Use an indexer (like The Graph) for computation and settle rewards on-chain periodically?
3. **What counts as "good"?** Survival is a proxy — but survival could also mean nobody cares enough to change it. Engagement is a better signal but harder to measure.
4. **Sybil resistance**: Can someone farm rewards by transacting with themselves? Need minimum fee thresholds or proof-of-unique-human?
5. **Canvas characters vs messages**: Single characters vs multi-position messages? If people write words, the economic model might need to account for coordinated multi-position placements.
