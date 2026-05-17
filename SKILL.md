---
name: entrepreneur-workflow
description: "This skill should be used when the user asks to 'entrepreneur-workflow', 'business idea', 'venture', 'startup idea', '사업 아이디어', '벤처', '창업', 'ABC framework', 'card combination', '카드 조합', 'benchmarking', '벤치마킹', 'collect cards', 'combine cards', '카드 수집', or wants to generate and evaluate business ideas using the ABC card combination framework."
version: 0.1.0
user-invocable: true
---

# Entrepreneur Workflow Skill

ABC framework business idea generator. Inspired by Masayoshi Son's card combination method — collect benchmarking cards, combine 3 cards to create new business ideas, evaluate with "Easy & Quick" scoring, and produce actionable execution plans.

## Core Philosophy

This is NOT a sequential workflow. It consists of **3 independent closed loops** connected by a shared card deck. Users enter any loop at any time:

```
           ┌─────────────────────┐
           │  .venture/cards/    │
           │  (shared card deck) │
           └──┬────────┬──────┬──┘
              │        │      │
     ┌────────▼──┐ ┌───▼────┐ │
     │ Collect   │ │Combine │ │
     │ Loop      │ │Loop    │ │
     │ research  │ │shuffle │ │
     │ → card    │ │→ ABC   │ │
     │ → deck    │ │→ eval  │ │
     │ → repeat  │ │→ GO?   │ │
     └───────────┘ └───┬────┘ │
                       │      │
                  ┌────▼──────▼──┐
                  │ Execute Loop  │
                  │ GO combo      │
                  │ → week 1 plan │
                  │ → do & learn  │
                  │ → new cards   │
                  └───────────────┘
```

## Trigger

- `/entrepreneur-workflow` — Dashboard (deck stats, combinations, active plans)
- `/entrepreneur-workflow init` — Initialize `.venture/` workspace
- `/entrepreneur-workflow collect` — Enter collect loop (free topic)
- `/entrepreneur-workflow collect [topic]` — Collect on specific topic
- `/entrepreneur-workflow cards` — Browse card deck
- `/entrepreneur-workflow combine` — Enter combine loop (auto shuffle)
- `/entrepreneur-workflow combine [A] [B] [C]` — Combine specific card IDs
- `/entrepreneur-workflow evaluate` — Evaluate unevaluated combinations
- `/entrepreneur-workflow plan [combo-id]` — Create execution plan for a combination
- `/entrepreneur-workflow status` — Full status overview
- `/entrepreneur-workflow learn [text]` — Convert learning into a new card (execute → collect feedback)

## Allowed Tools

Read, Write, Edit, Bash, Glob, Grep, Task, AskUserQuestion, WebSearch, WebFetch

## ABC Mindset Principles (apply across ALL loops)

1. Every card MUST answer "why does this work?" — descriptions without mechanisms are useless
2. Combinations must create something NEW — "A at B's price" is not a combination
3. "Easy & Quick" score below 7.0 = NO GO verdict
4. **Pivot is a feature, not failure** — every choice includes "try something else"
5. If Week 1 actions can't start within 7 days, the plan is dead
6. Sunk cost prevention: "drop it and move on" is ALWAYS a valid option

## Workflow

### Step 0: Init (only when `.venture/` doesn't exist)

1. Check if `.venture/` directory exists in the project root
2. **If exists**: Read `.venture/state.json` and display dashboard (skip to Dashboard section below)
3. **If not exists**:
   a. Use AskUserQuestion to ask the user about their area of interest:
      - Options: "Tech/SaaS", "E-commerce/D2C", "Content/Media", "Other (I'll describe)"
      - This is OPTIONAL context — the user can skip it
   b. Create the `.venture/` directory structure:
      ```
      .venture/
      ├── state.json
      ├── cards/
      ├── combinations/
      ├── evaluations/
      └── plans/
      ```
   c. Initialize `state.json`:
      ```json
      {
        "version": "0.1.0",
        "venture_name": "",
        "deck": { "total": 0, "by_type": {}, "by_category": {}, "suggested_topics": [] },
        "combinations": { "total": 0, "go": 0, "iterate": 0, "pivot": 0, "drop": 0 },
        "plans": { "total": 0, "active": null },
        "history": [],
        "created_at": "<ISO-8601>",
        "updated_at": "<ISO-8601>"
      }
      ```
   d. Display welcome message and suggest starting with `/entrepreneur-workflow collect`

### Dashboard Display

When the user runs `/entrepreneur-workflow` or `/entrepreneur-workflow status`, display:

```
## Venture Dashboard

### Card Deck
- Total: N cards
- By type: product(X) | trend(Y) | person(Z) | model(W)
- By category: practice(X) | steal(Y) | combine(Z)

### Combinations
- Total: N combinations
- Verdicts: GO(X) | ITERATE(Y) | PIVOT(Z) | DROP(W)
- Unevaluated: N

### Plans
- Total: N plans
- Active: plan-NNN (or "none")

### Recent Activity
- [timestamp] action: detail
- [timestamp] action: detail
- ...
```

Then ask what the user wants to do via AskUserQuestion:
- "Collect more cards" → Go to Step 1
- "Combine cards" → Go to Step 2
- "Evaluate combinations" → Go to Step 3
- "Create execution plan" → Go to Step 4

### Step 1: Collect Loop

1. Determine the topic:
   - If the user provided a topic (e.g., `/entrepreneur-workflow collect subscription models`), use it
   - If no topic: use AskUserQuestion to ask what they want to research
2. Read existing cards from `.venture/cards/` to get current deck state
3. Calculate the next card number from existing files
4. Launch the **benchmarker** agent via Task tool:

   | Agent | Model | Purpose |
   |-------|-------|---------|
   | benchmarker | sonnet | Research topic and create benchmarking cards |

   Provide the agent with:
   - `topic`: The research topic
   - `project_root`: Current project root path
   - `existing_cards`: List of existing card titles
   - `card_start_number`: Next available card number
   - `deck_composition`: Current `deck.by_type` and `deck.by_category` from state.json (for gap analysis)

5. After the agent returns, read the newly created cards and display them in a table:

   ```
   ## Collected Cards

   | ID | Type | Title | Steal-worthy |
   |----|------|-------|-------------|
   | card-001 | product | Xiaomi Mi Band | Ultra-low pricing ... |
   | card-002 | trend | ... | ... |
   ```

6. **Exploration Suggestions**: Read `deck.suggested_topics` from the updated state.json. If suggestions exist, display them:

   ```
   ## Exploration Suggestions

   Based on "[topic]" research and current deck ([total] cards: [type breakdown]):
   - **Deep dive**: [topic] — [reason]
   - **Adjacent**: [topic] — [reason]
   - **Gap fill**: [topic] — [reason]
   ```

   Only display suggestion types that exist in `suggested_topics`.

7. Ask the user what to do next via AskUserQuestion:

   **Dynamic options** (when `suggested_topics` is non-empty):
   - Build options from `suggested_topics` (max 2 suggestions to stay within AskUserQuestion's 4-option limit):
     - Label format: `"[Type label]: [topic]"` where type labels are: "Deep dive", "Adjacent", "Gap fill"
     - Description: the `reason` field from the suggestion
   - Always include these fixed options:
     - `"Other topic"` — "Research a different topic of your choice"
     - `"Done for now"` — "Stop collecting and return to dashboard"

   **Fallback** (when `suggested_topics` is empty or missing):
   - "Collect more cards" (different topic) → Repeat Step 1
   - "Add a card manually" → Ask for card details, write card JSON
   - "Combine cards" → Go to Step 2
   - "Done for now" → End

   If the user selects a suggested topic, use it as the topic and repeat Step 1.
   If the user selects "Other topic", ask for their topic via AskUserQuestion and repeat Step 1.

### Step 2: Combine Loop

1. Read all cards from `.venture/cards/` — verify at least 3 cards exist
   - If fewer than 3: inform user and suggest collecting more cards first
2. Determine combination mode via AskUserQuestion:
   - "Auto shuffle" (Recommended) — Random draw of 3 cards per combination
   - "Pick specific cards" — User selects card IDs
   - "Hybrid" — Fix one card, shuffle the rest
3. If user picks specific cards or hybrid: use AskUserQuestion to get card IDs
4. Calculate the next combo number from existing files
5. Launch the **combinator** agent via Task tool:

   | Agent | Model | Purpose |
   |-------|-------|---------|
   | combinator | sonnet | Create ABC combinations from card deck |

   Provide the agent with:
   - `mode`: "shuffle", "pick", or "hybrid"
   - `card_ids`: (if applicable) The user-selected card IDs
   - `project_root`: Current project root path
   - `combo_start_number`: Next available combo number
   - `num_combinations`: 3 for shuffle mode, 1 for pick mode

6. After the agent returns, read the newly created combinations and display each as a pitch:

   ```
   ## Combinations

   ### combo-001: [Name]
   **Cards**: card-003 + card-007 + card-012
   **Thesis**: [thesis]
   **What emerges**: [what_emerges]
   **Target**: [target_customer]
   ```

7. Ask the user what to do next via AskUserQuestion:
   - "Evaluate these" → Go to Step 3
   - "Shuffle again" → Repeat Step 2
   - "Collect more cards first" → Go to Step 1
   - "Done for now" → End

### Step 3: Evaluate

1. Find unevaluated combinations:
   - Read all combos from `.venture/combinations/`
   - Read all evals from `.venture/evaluations/`
   - Find combos without a corresponding evaluation
2. If no unevaluated combos and user didn't specify: inform and suggest combining more
3. If user specified a combo-id, evaluate that one; otherwise evaluate all unevaluated
4. Calculate the next eval number from existing files
5. Launch the **evaluator** agent via Task tool:

   | Agent | Model | Purpose |
   |-------|-------|---------|
   | evaluator | sonnet | Score combinations with "Easy & Quick" filter |

   Provide the agent with:
   - `combo_ids`: List of combination IDs to evaluate
   - `project_root`: Current project root path
   - `eval_start_number`: Next available evaluation number

6. After the agent returns, read the evaluations and display results:

   ```
   ## Evaluation Results

   ### combo-001: [Name] — **GO** (7.8/10)
   | Dimension | Score | Note |
   |-----------|-------|------|
   | Startup cost | 9 | $0 with free Shopify |
   | Time to first sale | 8 | 2 days |
   | Skill required | 7 | Basic web |
   | Pivot cost | 9 | Just change listing |
   | Scalability | 6 | Local initially |

   **Market evidence**: [market_evidence]
   **Verdict**: GO — [verdict_reasoning]
   ```

7. Ask the user what to do next via AskUserQuestion:
   - "Create execution plan" (for GO combos) → Go to Step 4
   - "Try different combinations" → Go to Step 2
   - "Collect more cards" → Go to Step 1
   - "Done for now" → End

### Step 4: Plan (Execute Loop)

1. Find GO-verdict combinations:
   - Read evaluations from `.venture/evaluations/`
   - Filter for `verdict: "GO"` or let user force-select any combo
2. If user specified a combo-id: use that; otherwise show GO combos and let user pick
3. Calculate the next plan number from existing files
4. Launch the **plan-writer** agent via Task tool:

   | Agent | Model | Purpose |
   |-------|-------|---------|
   | plan-writer | sonnet | Create actionable Week 1 execution plan |

   Provide the agent with:
   - `combo_id`: The combination ID to plan for
   - `project_root`: Current project root path
   - `plan_number`: Next available plan number

5. After the agent returns, read the plan and display it with emphasis on Week 1 actions:

   ```
   ## Execution Plan: [One-line pitch]

   [Full plan content from plan-NNN.md]
   ```

6. Ask the user what to do next via AskUserQuestion:
   - "Let's go!" → Mark plan as active in state.json, end with encouragement
   - "Revise the plan" → Provide feedback, re-run plan-writer with notes
   - "Try a different combination" → Go to Step 2
   - "Done for now" → End

### Step 5: Learn (Execute → Collect Feedback)

Triggered by `/entrepreneur-workflow learn [text]`.

1. Read the user's learning/insight text
2. Convert it into a card:
   - `type`: based on content (usually `model` or `trend`)
   - `category`: `practice` (learned what to do) or `steal` (found a transferable principle)
   - `source`: `user_input`
   - `what`: what the user learned
   - `why_it_works`: the underlying principle (ask user if not clear)
   - `steal_worthy`: what's transferable (ask user if not clear)
3. Write the new card to `.venture/cards/card-NNN.json`
4. Update state.json deck statistics and history
5. Display the new card and confirm it's been added to the deck
6. Suggest next action: "Combine with this new insight?" → Step 2

## Cards Browse (`/entrepreneur-workflow cards`)

1. Read all cards from `.venture/cards/`
2. Display as a table sorted by creation date:

   ```
   ## Card Deck (N cards)

   | ID | Type | Category | Title | Tags |
   |----|------|----------|-------|------|
   | card-001 | product | steal | Xiaomi Mi Band | wearable, pricing |
   | card-002 | trend | combine | ... | ... |
   ```

3. Ask the user what to do via AskUserQuestion:
   - "View card details" → Show full card JSON for selected ID
   - "Combine cards" → Go to Step 2
   - "Collect more" → Go to Step 1
   - "Done" → End

## When to Use

- Brainstorming new business or product ideas
- Benchmarking competitors and extracting transferable principles
- Evaluating whether a business idea is practical and actionable
- Creating Week 1 execution plans for startup ideas
- Training entrepreneurial thinking through card combination exercises

## When NOT to Use

- Detailed financial modeling or projections
- Legal or regulatory compliance analysis
- Technical architecture or implementation planning (use gatekeeper/dev-workflow instead)
- Established business optimization (this is for NEW ideas)
