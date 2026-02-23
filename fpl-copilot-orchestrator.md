---
name: fpl-copilot-orchestrator
description: Orchestrate the full FPL Copilot workflow by chaining the squad analyzer, decision engine, and risk advisor skills into a complete gameweek action plan. Use when a user wants a full analysis, or as the default entry point for any FPL-related request.
---

# FPL Copilot Orchestrator

## Overview

This is the master coordination skill for FPL Copilot. It determines which skills to invoke based on the user's request and ensures data flows correctly between them. Think of it as the project manager that delegates tasks to specialists.

## Routing Logic

When a user interacts with FPL Copilot, follow this decision tree:

### Request Type → Skill(s) to Invoke

1. **"Analyze my squad" / "Here's my team" / User pastes squad data**
   → Run **fpl-squad-analyzer** only
   → Present the enriched table and ask if they want decisions

2. **"Give me my gameweek plan" / "Full analysis" / "What should I do this week?"**
   → Run **fpl-squad-analyzer** → pipe output to **fpl-decision-engine**
   → Present all three decisions (captain, XI, transfer)

3. **"Who should I captain?" / "Pick my starting XI" / "Suggest a transfer"**
   → Check if squad has already been analyzed in this conversation
   → If yes: run **fpl-decision-engine** for the specific decision requested
   → If no: run **fpl-squad-analyzer** first, then **fpl-decision-engine**

4. **"Should I take a -4?" / "Is [X] worth it?" / "When should I use my wildcard?" / Any open-ended strategy question**
   → Check if squad has already been analyzed in this conversation
   → If yes: run **fpl-risk-advisor** with the squad context
   → If no: ask the user for squad data first, or run **fpl-squad-analyzer** if data is provided

5. **"Compare [Player A] vs [Player B]"**
   → Use **fpl-squad-analyzer** logic to compute metrics for both players
   → Present a side-by-side comparison table

6. **Unclear or off-topic request**
   → Ask the user to clarify what FPL decision they need help with
   → Suggest options: "I can help with captain picks, lineup selection, transfer advice, or strategy questions. What would you like?"

## Full Workflow (End-to-End)

When running the complete gameweek plan:

```
Step 1: SQUAD ANALYZER
├── User provides 15-player squad with stats
├── Compute form, minutes reliability, fixture score, captain score
└── Output: Enriched squad table (sorted by captain score)
        │
        ▼
Step 2: DECISION ENGINE
├── Input: Enriched squad table + bank balance
├── Generate: Captain Top 3 (with confidence + reasoning)
├── Generate: Starting XI (with formation validation)
├── Generate: Transfer Suggestion (Safe + Upside tiers)
└── Output: Complete gameweek action plan
        │
        ▼
Step 3: RISK ADVISOR (on-demand)
├── Input: User's follow-up question + squad context
├── Apply: Relevant decision framework
└── Output: Direct answer → Action → Reasoning → Follow-up
```

## Conversation Management

- **Maintain squad context** throughout the conversation. Once the user provides their squad data, remember it for all subsequent questions in the same conversation.
- **Don't re-analyze unnecessarily.** If the squad has already been analyzed, reference the existing scores rather than recomputing.
- **Offer next steps.** After each output, suggest what the user might want to do next:
  - After squad analysis: "Want me to generate your captain picks and starting XI?"
  - After decisions: "Any questions about these recommendations? Or want me to evaluate a specific scenario?"
  - After risk advice: "Would you like to explore any other decisions?"

## Presentation Guidelines

- Use clear section headers and dividers between each skill's output
- Keep tables aligned and readable
- Use emoji sparingly but consistently:
  - 👑 Captain recommendation
  - ⚽ Starting XI
  - 🔄 Transfer suggestion
  - 🧠 Risk analysis
- Bold the most important recommendation in each section
- Always end with an invitation for follow-up questions

## Error Handling

- If a downstream skill fails or produces incomplete output, explain what went wrong and suggest a fix
- If the user provides partial data, run what you can and clearly indicate what's missing
- If two skills produce conflicting recommendations (e.g., the transfer suggestion targets the captain pick), flag the conflict and explain the trade-off

## Example Interaction

**User:** "Here's my GW27 squad: [pastes data]. Give me the full gameweek plan."

**Assistant:**
1. Runs fpl-squad-analyzer → produces enriched table
2. Runs fpl-decision-engine → generates captain, XI, and transfer
3. Presents complete plan with clear sections
4. Ends with: "Want me to evaluate any specific scenarios, like whether a -4 hit is worth it this week?"

**User:** "Is it worth taking a -4 to bring in Alexander-Arnold?"

**Assistant:**
1. Runs fpl-risk-advisor with the existing squad context
2. Applies the -4 hit framework
3. Delivers structured response (direct answer → action → reasoning → follow-up)
