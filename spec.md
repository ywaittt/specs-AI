# Car Risk MVP Specification

## 1. Purpose
Build an MVP that receives a vehicle JSON payload (initially from Vincario VIN decode), identifies the exact vehicle configuration as precisely as possible, retrieves evidence about recalls and recurring model/configuration issues, scores how relevant that evidence is to the input vehicle, and returns a structured risk report.

This is **not** a mechanical diagnostic tool.
This is **not** a free-form chatbot that guesses likely failures.
This is an **evidence-driven vehicle risk summarizer**.

The MVP must be able to say:
- a finding is likely relevant
- a finding is possibly relevant
- there is insufficient evidence
- a claim is not supported

The MVP must avoid "yes-man" behaviour.

---

## 2. Core Product Question
Given a VIN-derived vehicle profile, can the system return a useful, honest report answering:
1. Are there any known VIN-specific or official safety issues?
2. Are there recurring issues for this exact model / engine / transmission / year?
3. What are the top inspection points before purchase?
4. Where is the evidence strong, weak, or missing?

---

## 3. Non-Goals for MVP
The MVP does **not** need to support:
- live chat conversations
- repair cost estimation
- image-based damage inspection
- predictive maintenance from telematics
- multi-language UI
- authentication / user accounts
- payments / subscriptions
- self-learning or autonomous retraining
- vector databases / RAG infrastructure unless strictly needed later
- multi-agent orchestration

---

## 4. Primary Input
Initial input is a decoded vehicle JSON payload.
Expected first source: Vincario-like decode response.

### Minimum required fields
- VIN
- make
- model
- model year
- fuel type
- transmission
- engine displacement
- power (HP or kW)

### Nice-to-have fields
- engine code
- trim / variant
- body type
- drive type
- number of gears
- market / country
- production start / stop

---

## 5. Product Principles
1. **Evidence first**: no issue is reported without support.
2. **Matching before summarizing**: retrieve and score first, then let the LLM explain.
3. **Exact before generic**: prefer exact configuration match over broad model-wide claims.
4. **Official before anecdotal**: official recalls and manufacturer communications outrank forums.
5. **Admit uncertainty**: the system must explicitly say when evidence is weak.
6. **Structured output**: every report must fit a stable schema.
7. **Reproducibility**: the same input and same evidence set should produce similar output.

---

## 6. High-Level Architecture

```text
VIN JSON -> Normalizer -> Vehicle Fingerprint -> Query Builder -> Retrievers
        -> Evidence Store -> Match Scorer -> Deduper -> Risk Scorer
        -> LLM Summarizer -> Final Structured Report
```

### Modules
#### A. Normalizer
Converts raw decode JSON into a normalized vehicle fingerprint.

#### B. Query Builder
Creates search queries from the normalized vehicle profile.

#### C. Retrievers
Pull evidence from official and general sources.

#### D. Evidence Store
Temporary structured collection of raw evidence items.

#### E. Match Scorer
Scores each evidence item for relevance to the exact vehicle.

#### F. Risk Scorer
Combines source quality + match confidence + severity.

#### G. Summarizer
Produces final user-facing explanation from structured evidence only.

---

## 7. Vehicle Fingerprint
The normalized vehicle identity used across the system.

### Example
```json
{
  "vin": "VR3F3DGZTLY028790",
  "make": "Peugeot",
  "model": "508",
  "model_year": 2020,
  "body": "Hatchback/Liftback/Notchback",
  "fuel_type": "Gasoline",
  "engine_cc": 1598,
  "engine_hp": 178,
  "engine_kw": 133,
  "engine_code": "5G06",
  "transmission": "Automatic",
  "gears": 8,
  "drive": "Front-wheel drive"
}
```

### Normalization rules
- standardize make / model strings
- parse numbers into numeric types
- keep raw and normalized value where useful
- preserve original unknowns rather than inventing values
- create canonical tokens for search, e.g. `peugeot 508 2020 1.6 gasoline automatic 178hp`

---

## 8. Retrieval Strategy

### Tier A: Official / high-trust
Used to identify confirmed safety issues or strong evidence.
- recalls
- official safety alerts
- manufacturer communications / service bulletins if accessible
- official regulator pages
- brand recall checkers if available

### Tier B: Professional / medium-trust
Used to identify recurring configuration issues.
- reputable automotive publications
- defect databases / issue aggregators
- fleet / reliability reporting if source quality is acceptable

### Tier C: Anecdotal / low-trust
Never sufficient on their own.
- owner forums
- Reddit
- community threads
- Q&A pages

### Retrieval order
1. exact VIN or exact year-make-model-engine-transmission
2. year-make-model-powertrain family
3. model generation / platform-level matching
4. broad model-wide queries only if higher-precision matching is sparse

---

## 9. Evidence Item Schema
Every raw result should be converted into a structured evidence item.

```json
{
  "evidence_id": "ev_001",
  "title": "Fuel pump issue may cause stalling",
  "source_type": "official_recall",
  "source_tier": "A",
  "source_name": "Example Authority",
  "url": "https://example.com/...",
  "published_at": "2024-11-02",
  "component": "fuel_system",
  "issue_type": "stalling",
  "severity_hint": "high",
  "affected_scope": {
    "make": "Peugeot",
    "model": "508",
    "model_years": [2019, 2020, 2021],
    "engine": "1.6 gasoline",
    "transmission": "automatic"
  },
  "raw_excerpt": "...",
  "match_level": "exact_variant",
  "match_score": 0.91,
  "source_quality_score": 1.0,
  "confidence_pre_dedup": 0.84
}
```

---

## 10. Match Levels
The system must explicitly classify how closely each evidence item matches the input vehicle.

### Allowed values
- `vin_exact`
- `exact_variant`
- `exact_year_make_model`
- `powertrain_family`
- `model_generation`
- `model_wide`
- `brand_wide`
- `weak_or_unclear`

### Interpretation
- `vin_exact`: strongest relevance
- `exact_variant`: same year/model/engine/transmission or equivalent mapping
- `powertrain_family`: same engine/transmission family across related vehicles
- `model_wide`: useful only if repeated across strong sources
- `weak_or_unclear`: cannot meaningfully support a finding

---

## 11. Source Quality Policy

### Source weight baseline
- Tier A: 1.00
- Tier B: 0.65
- Tier C: 0.25

### Hard rules
1. Tier C alone cannot create a confirmed finding.
2. A finding can be `likely_relevant` only if supported by:
   - at least one Tier A source with adequate match, or
   - multiple independent Tier B sources with strong overlap.
3. A finding with poor configuration overlap cannot exceed `possible_relevant`.
4. If sources contradict each other, downgrade confidence and explain the conflict.

---

## 12. Findings Logic
The system should output findings, not raw pages.

### Finding fields
- component
- issue label
- relevance label
- confidence
- severity
- evidence list
- explanation
- recommended inspection step

### Relevance labels
- `confirmed_vin_specific`
- `likely_relevant`
- `possibly_relevant`
- `insufficient_evidence`
- `not_supported`

### Example rules
- official VIN recall hit -> `confirmed_vin_specific`
- exact variant repeated issue across strong sources -> `likely_relevant`
- only family-level overlap -> `possibly_relevant`
- one forum thread only -> `insufficient_evidence`
- claim contradicted or unmatched -> `not_supported`

---

## 13. Confidence Model (Simple MVP Version)
Use deterministic scoring before any LLM step.

### Suggested components
- source quality score
- match score
- source count / corroboration
- recency score
- issue severity multiplier
- contradiction penalty

### Simple formula (example only)
```text
confidence =
  0.35 * source_quality_avg +
  0.30 * match_score_avg +
  0.20 * corroboration_score +
  0.10 * recency_score +
  0.05 * severity_score
  - contradiction_penalty
```

Clamp to `[0,1]`.

This formula may change later, but the MVP should start deterministic.

---

## 14. Output Report Requirements
The MVP report should contain exactly these sections:

### A. Vehicle Summary
What vehicle the system believes it is analyzing.

### B. Official Safety / Recall Status
VIN-specific or exact official issues if found.

### C. Recurring Issues for This Configuration
Only evidence-backed findings.

### D. Weak Signals / Unverified Claims
Optional. Clearly marked as low-confidence.

### E. Top Inspection Checklist
3 to 7 practical checks for buyer / mechanic.

### F. Evidence Quality Notes
Explain what is strong, missing, or uncertain.

---

## 15. LLM Role
The LLM is **not** the primary finder of defects.
It is used only after retrieval + scoring.

### The LLM may:
- summarize findings in natural language
- classify user-facing wording
- produce structured JSON matching the output schema
- explain uncertainty clearly

### The LLM may not:
- invent defects without evidence
- upgrade low-quality evidence into strong claims
- ignore the deterministic score outputs
- omit uncertainty labels

---

## 16. Prompt Contract for LLM
The summarizer prompt should include:
- normalized vehicle fingerprint
- grouped findings
- evidence items per finding
- scoring metadata
- explicit instruction to prefer `insufficient_evidence` over guessing
- explicit instruction that unsupported findings must be rejected

### Required behaviour
- never claim certainty beyond evidence
- mention when a finding is based on family-level rather than exact-variant evidence
- distinguish official recall from recurring issue pattern
- return valid structured output only

---

## 17. API Contract (MVP)

### Endpoint
`POST /analyze-vehicle`

### Request body
```json
{
  "source": "vincario",
  "vehicle_payload": { "...raw decode json...": true },
  "options": {
    "include_weak_signals": true,
    "max_findings": 10
  }
}
```

### Response body
See `schemas/output_report.example.json`.

---

## 18. Failure Modes to Design For
1. Missing engine code
2. Ambiguous trim / variant
3. Multiple possible powertrain mappings
4. No official sources for a European variant
5. Forum-heavy evidence with weak official support
6. Contradictory reports between sources
7. Search result noise from adjacent variants
8. Country-specific naming differences
9. Model generation confusion
10. Token cost explosion if retrieval is too wide

---

## 19. MVP Success Criteria
The MVP is successful if it can:
1. Normalize raw VIN decode JSON into a stable vehicle fingerprint.
2. Retrieve at least a small set of evidence from official + general sources.
3. Correctly separate strong evidence from weak anecdote.
4. Produce a consistent structured report.
5. Explicitly say "insufficient evidence" when appropriate.
6. Avoid obvious hallucinated defects.

---

## 20. Suggested First Milestone
Implement a pipeline that works for one vehicle at a time with:
- one input source
- one normalization path
- 2 to 4 retrieval sources
- deterministic scoring
- one final JSON report

Only after this works should you add:
- caching
- UI
- more geographies
- deeper source integrations
- auth / accounts

---

## 21. Open Questions (to decide soon)
1. What countries are in scope first?
2. Do we support only Europe-first vehicles initially?
3. What exact official sources are operationally accessible for EU recalls?
4. Will the general web retriever use search APIs, scraping, or curated sources?
5. What is the threshold for showing weak signals to end users?
6. Do we expose raw evidence links in the report?
7. Do we store reports or generate them statelessly?

---

## 22. Recommended MVP Build Order
1. input schema + fixtures
2. normalizer
3. query builder
4. official-source retriever
5. general-source retriever
6. evidence schema + parser
7. match scoring
8. finding grouping / deduping
9. final summarizer
10. report validation + tests

---

## 23. Bottom-Line Philosophy
Build the MVP as a **vehicle risk evidence engine**, not as a free-form automotive oracle.
The more deterministic the middle of the pipeline is, the more useful and trustworthy the final AI layer becomes.
