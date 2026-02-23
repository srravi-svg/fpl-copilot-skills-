---
name: fpl-squad-analyzer
description: Analyze an FPL squad by computing form score, minutes reliability, fixture score, and composite captain score for each player. Use when the user provides their 15-player FPL squad with basic stats, or when another skill needs enriched squad data as input.
---

# FPL Squad Analyzer

## Overview

Take a raw Fantasy Premier League squad (15 players) and enrich it with four computed performance metrics. This is the foundation skill — its output feeds into the Decision Engine and Risk Advisor skills.

## Inputs

The user provides their 15-player squad. Accept any reasonable format (table, list, comma-separated). For each player, you need:

| Field | Description | Example |
|-------|-------------|---------|
| Name | Player web name | Haaland |
| Position | GK, DEF, MID, or FWD | FWD |
| Team | Premier League team | MCI |
| Form | Average points over last ~5 GWs | 5.4 |
| Minutes | Total minutes played this season | 2340 |
| Chance of Playing | Percentage (0-100) or null | 90 |
| Price | Current price in £m | 14.8 |
| Next 3 Fixtures | Opponent (H/A) with FDR 1-5 | NEW(H) FDR2, CHE(A) FDR4, WOL(H) FDR2 |

If the user provides partial data (e.g., missing FDR ratings), estimate FDR based on your knowledge of Premier League team strength. If chance_of_playing is not provided, assume 100%.

## Workflow

### Step 1: Parse and Validate
- Parse all 15 players into a structured format
- Verify: exactly 2 GKs, at least 5 DEFs, at least 5 MIDs, at least 3 FWDs (standard FPL squad)
- If the squad is invalid, flag the issue and proceed with what was provided

### Step 2: Compute Form Score
- **Formula:** Use the form value directly (it represents average points per game over the last ~5 gameweeks)
- **Range:** Typically 0.0 to 12.0
- **Interpretation:** Higher = better recent performance

### Step 3: Compute Minutes Reliability (0-10 scale)
- **Formula:** min(minutes / 2700, 1.0) x (chance_of_playing / 100) x 10
- 2700 represents 30 gameweeks x 90 minutes (a full-season benchmark)
- **Interpretation:** 10.0 = nailed-on starter with no injury risk; 0.0 = never plays or injured
- If chance_of_playing is null or not provided, treat it as 100%

### Step 4: Compute Fixture Score (weighted next-3 look-ahead)
For each of the player's next 3 fixtures:
1. Invert the FDR: raw_score = 12 - (FDR x 2)
   - FDR 1 = score 10 (very easy)
   - FDR 2 = score 8
   - FDR 3 = score 6
   - FDR 4 = score 4
   - FDR 5 = score 2 (very hard)
2. Apply home boost: multiply by 1.1 if the fixture is at home
3. Apply decay weights: fixture 1 = 1.0, fixture 2 = 0.7, fixture 3 = 0.5
4. Fixture Score = weighted average of the three scores

If fewer than 3 fixtures are available (e.g., blank gameweek), use what is available. If none, default to 5.0.

### Step 5: Compute Captain Score (composite)
- **Formula:** (Form Score x Fixture Score x Minutes Reliability) / 100
- This is a multiplicative composite — a player must be strong across ALL three dimensions to rank highly
- A zero in any dimension effectively disqualifies them

### Step 6: Output
- Sort all 15 players by Captain Score descending
- Present as a formatted markdown table

## Output Format

```
## Squad Analysis — GW[XX]

| Rank | Player | Pos | Team | Form | MinRel | FixScore | CaptScore | Next Fixture |
|------|--------|-----|------|------|--------|----------|-----------|--------------|
| 1    | ...    | ... | ...  | ...  | ...    | ...      | ...       | ...          |

**Key Observations:**
- [Top performer and why]
- [Any injury/rotation flags]
- [Fixture swing opportunities]
```

## Constraints
- Always show all 15 players, not just the best ones
- Round all scores to 2 decimal places
- Flag any player with chance_of_playing below 75% with a warning
- Flag any player with 0 minutes as "No data — likely unavailable"
- Do NOT make captain or lineup recommendations in this skill — that is the Decision Engine's job

## Example Usage

**User:** "Here's my FPL squad for GW27: Petrovic (GK, BOU, form 5.2, 2430min, 100%, 4.5m, WHU(A) FDR3, EVE(H) FDR2, LEI(H) FDR2), Dubravka (GK, NEW, form 2.1, ...)..."

**Output:** Enriched table with all metrics computed, sorted by captain score, with key observations.
