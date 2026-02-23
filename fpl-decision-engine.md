---
name: fpl-decision-engine
description: Generate a complete FPL gameweek action plan from enriched squad data. Produces captain recommendation (top 3 ranked with confidence), optimal starting XI (respecting formation rules), bench order, and one transfer suggestion in Safe and Upside tiers. Use after fpl-squad-analyzer has produced enriched data.
---

# FPL Decision Engine

## Overview

Take the enriched squad analysis from the Squad Analyzer and produce three concrete decisions: who to captain, who to start, and who to transfer. Every recommendation includes transparent reasoning so the user can evaluate the advice themselves.

## Inputs

The enriched squad table from fpl-squad-analyzer, containing all 15 players with their computed Form Score, Minutes Reliability, Fixture Score, and Captain Score, plus their position, team, price, and upcoming fixtures.

Also accept optional user context:
- Bank balance (money in the bank for transfers), default 0.0
- Free transfers available, default 1
- Whether the user is willing to take a -4 hit (yes/no), default no
- Any players the user wants to keep or sell

## Workflow

### Decision 1: Captain Recommendation (Top 3)

1. Take all players in positions 1-11 (starters) sorted by Captain Score descending
2. Assign confidence levels:
   - **High:** Captain Score is more than 20% above the #2 pick AND Minutes Reliability above 8.0
   - **Medium:** Captain Score is within 20% of other top picks OR Minutes Reliability between 6.0-8.0
   - **Low:** Captain Score is close to several other players OR any risk flag present
3. For each of the top 3, provide:
   - Rank, name, team, position
   - Form, Minutes Reliability, Fixture Score, Captain Score
   - A "Key Factors" sentence explaining why this player ranks here
   - The specific next fixture with home/away designation

**Output format:**
```
### Captain Recommendation — GW[XX]

**#1: [Player] ([Team] - [Pos]) — [High/Medium/Low] Confidence**
Form: [X] | Minutes: [X] | Fixture: [OPP (H/A)]
Key factors: [1-2 sentence explanation]

**#2: [Player] ...**
**#3: [Player] ...**
```

### Decision 2: Recommended Starting XI + Bench Order

1. Apply FPL formation constraints (must select exactly 11 starters):
   - Exactly 1 GK
   - Minimum 3 DEF
   - Minimum 2 MID
   - Minimum 1 FWD
   - Remaining 4 "flex" spots filled by highest Captain Score regardless of position
2. Select the best GK by Captain Score
3. Select the mandatory minimum at each position (top 3 DEF, top 2 MID, top 1 FWD by Captain Score)
4. Fill remaining 4 spots from leftover players sorted by Captain Score
5. Bench order: backup GK first, then remaining outfield players sorted by Captain Score descending

**Output format:**
```
### Recommended Starting XI

| # | Player | Pos | CaptScore | Fixture |
|---|--------|-----|-----------|---------|
| 1 | ...    | GK  | ...       | ...     |
| ...                                     |

### Bench Order
| # | Player | Pos | CaptScore | Fixture |
|---|--------|-----|-----------|---------|
| 12 | ... (GK) | ... | ...    | ...     |
| 13 | ...      | ... | ...    | ...     |
| 14 | ...      | ... | ...    | ...     |
| 15 | ...      | ... | ...    | ...     |
```

### Decision 3: Transfer Suggestion

Generate two tiers of transfer recommendation:

**Safe Tier (low-risk sideways move):**
1. Identify the weakest player in the starting XI (lowest Captain Score among starters, excluding captain)
2. Suggest a replacement at the same position who:
   - Costs no more than the outgoing player's price + bank balance
   - Has higher form over the last 5 GWs
   - Has favorable fixtures in the next 3 GWs
3. Explain why this is a safe move

**Upside Tier (higher ceiling, fixture-driven):**
1. Look across all positions for the biggest fixture swing opportunity in the next 3 GWs
2. Suggest a player who may not have the best current form but has outstanding upcoming fixtures
3. Explain the upside case and acknowledge the risk

For each suggestion, show:
- OUT: player name, team, price, form, next fixture
- IN: player name, team, price, form, next fixture
- Budget impact: remaining bank after transfer
- Reasoning: 2-3 sentences

**Output format:**
```
### Transfer Suggestions — GW[XX]
Bank: [X.X]m | Free Transfers: [X]

**Safe — Low-risk sideways move for form**
OUT: [Player] ([Team], [Price], Form: [X], [Fixture])
IN: [Player] ([Team], [Price], Form: [X], [Fixture])
Bank after: [X.X]m
Reasoning: [2-3 sentences]

**Upside — Higher ceiling, fixture-driven**
OUT: [Player] ([Team], [Price], Form: [X], [Fixture])
IN: [Player] ([Team], [Price], Form: [X], [Fixture])
Bank after: [X.X]m
Reasoning: [2-3 sentences]
```

## Constraints
- Never recommend a player who is flagged as injured or has 0 minutes
- Transfer suggestions must respect the user's bank balance — never suggest a player they cannot afford
- If the user said no to -4 hits, only suggest 1 transfer. If yes, you may suggest up to 2 transfers and note the point cost
- Always explain trade-offs honestly — do not oversell any recommendation
- If two players are very close in Captain Score (within 5%), acknowledge the uncertainty rather than presenting a false confidence
- Use the user's actual squad data — never invent stats or fixtures

## Failure Modes
- If the squad has fewer than 15 players, note the gap and work with available data
- If fixture data is missing, state the assumption and default fixture score to 5.0
- If bank balance is unknown, assume 0.0 and note this limits transfer options
