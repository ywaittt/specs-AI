# SOT (Source of Truth)

## Goal
Prevent hallucinated defects and overconfident conclusions.

## Source hierarchy
### Tier A
Official sources.
Examples:
- recall databases
- regulator alerts
- official manufacturer communications

### Tier B
Professional but not official sources.
Examples:
- reputable automotive publications
- reliable defect aggregators
- strong fleet/reliability reporting

### Tier C
Anecdotal sources.
Examples:
- forums
- Reddit
- owner comments

## Rules
1. Tier C cannot create a confirmed finding by itself.
2. Tier A with a strong match can create a `confirmed_vin_specific` or `likely_relevant` finding.
3. Tier B needs corroboration.
4. Weak configuration overlap caps the output at `possibly_relevant`.
5. If evidence is sparse, say so.
6. If evidence is contradictory, downgrade confidence and explain why.

## Matching policy
Exact configuration overlap matters more than raw source count.
Ten vague pages about a general model problem should not outrank one official notice that matches the exact powertrain.

## Red flags
Never output a strong finding from:
- one forum thread
- one vague article with no affected scope
- a different engine family with superficial similarity
- a different generation of the model unless explicitly mapped

## Weak signal section
Weak signals may be included only if:
- clearly labeled low-confidence
- separated from core findings
- never mixed with official status
