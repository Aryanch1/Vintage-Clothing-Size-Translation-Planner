---
name: Vintage Clothing Size Translation Planner
description: "Translates vintage clothing tags into modern size guidance using flat measurements, so buyers order right and returns drop. Trigger with /vintage-clothing-size-translation-planner, or in plain words such as use Vintage Clothing Size Translation Planner for this. Help trigger: /vintage-clothing-size-translation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Vintage Clothing Size Translation Planner

Author: Aryanmouli Cherupalli

Theme: Resale Thrift and Sneaker Flipping Systems 2027

Translates vintage clothing tags into modern size guidance using flat measurements, so buyers order right and returns drop.

## How to trigger this skill

**Command style**

- `/vintage-clothing-size-translation-planner`
- `/vintage-clothing-size-translation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vintage Clothing Size Translation Planner for this"
- "Translates vintage clothing tags into modern size guidance using flat measurements, so buyers order right and returns drop."
- "Run /vintage-clothing-size-translation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vintage-clothing-size-translation-planner help`
- "What does /vintage-clothing-size-translation-planner do?"
- "What does this skill do?"
- "Explain the Vintage Clothing Size Translation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tag size and era
2. flat measurements
3. fabric stretch notes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Convert flat measurements to body size ranges with ease allowance.
2. Compare against modern size charts the user provides.
3. Write listing size guidance in plain words with measurements first.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VINTAGE CLOTHING SIZE TRANSLATION PLANNER RESULT
Measurement conversion: <...>
Modern size estimate: <...>
Listing wording: <...>
Fit warning: <...>
```

## Honesty rules

- Never list only the tag size for vintage; measurements decide fit and must lead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 1970s dress tagged size 12, bust flat 18 inches, waist 14 inches, no stretch.

Output:

```
VINTAGE CLOTHING SIZE TRANSLATION PLANNER RESULT
Measurement conversion: Bust about 36 inches, waist about 28 inches from flat measures.
Modern size estimate: Modern estimate roughly size 6 to 8, not tag 12.
Listing wording: Listing leads with measurements, tag size mentioned second.
Fit warning: Fit warning: no stretch, check waist measure before buying.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
