# CONTRACTS

## 1. Raw Input
Raw source can vary, but the internal pipeline should normalize everything into one canonical object.

## 2. Proposed Example for Canonical Vehicle

```json
// de adaugat odometru ala infect
{
  "vin": "VR3F3DGZTLY028790",
  "make": "Peugeot",
  "model": "508",
  "model_year": 2020,
  "body": "Hatchback/Liftback/Notchback", // ?
  "fuel_type": "Gasoline",
  "engine_cc": 1598,
  "engine_hp": 178,
  "engine_kw": 133,
  "engine_code": "5G06",
  "transmission": "Automatic",
  "gears": 8,
  "drive": "Front-wheel drive",
  "trim": "null",
  "market_country": "string|null",
  "search_tokens": [
    "peugeot 508 2020",
    "peugeot 508 1.6 gasoline automatic",
    "peugeot 508 178hp"
  ],
  "raw_fields": {
    "decode_source": "vincario"
  }
}
```

## 3. Evidence Item Contract
Each retrieval result should be normalized into the same evidence object.

```json
{
  "evidence_id": "ev_001",
  "source_tier": "A|B|C",
  "source_type": "official_recall|official_alert|manufacturer_comm|reviewed_publication|forum|other",
  "source_name": "string",
  "url": "string",
  "title": "string",
  "published_at": "YYYY-MM-DD|null",
  "component": "string|null",
  "issue_type": "string|null",
  "summary": "string",
  "raw_excerpt": "string|null",
  "affected_scope": {
    "make": "string|null",
    "model": "string|null",
    "model_years": [],
    "engine": "string|null",
    "transmission": "string|null"
  },
  "match_level": "vin_exact|exact_variant|exact_year_make_model|powertrain_family|model_generation|model_wide|brand_wide|weak_or_unclear",
  "match_score": "float 1-10, 1 is shit, 10 is perfect",
  "source_quality_score": "float 1-10, 1 is shit, 10 is perfect",
  "recency_score": "float 1-10, 1 is stale, 10 is very fresh",
  "severity_hint": "low|medium|high|null"
  // NOTA: toate cele 3 scoruri trebuie sa aiba minim 6 (daca nu chiar 6.5) pt a fii admisibile pt SSOT.
}
```

## 4. Final Report Contract

```json
{
  "vehicle_summary": {
    "vin": "string",
    "make": "string",
    "model": "string",
    "model_year": "int",
    "variant_summary": "string"
  },
  "official_status": {
    "open_recalls_found": "bool",
    "notes": "string"
  },
  "findings": [
    {
      "component": "string",
      "issue_label": "string",
      "relevance": "confirmed_vin_specific|likely_relevant|possibly_relevant|insufficient_evidence|not_supported",
      "confidence": 0.0,
      "severity": "low|medium|high",
      "why": "string",
      "recommended_check": "string",
      "evidence_ids": ["ev_001"]
    }
  ],
  "weak_signals": [],
  "inspection_checklist": [
    "string"
  ],
  "evidence_quality_notes": [
    "string"
  ]
}
```

## 5. Important Contract Rule
The LLM should consume structured objects and output structured objects.
Do not make the LLM parse long messy raw retrieval dumps if you can avoid it.
