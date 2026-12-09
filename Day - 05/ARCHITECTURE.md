# Receipt Categoriser — Architecture (Day 5)

GreenChit suggests an expense category (Meals, Travel, Lodging, Office Supplies, Other) when a claimant uploads a receipt.

## 1. How it was built

```mermaid
flowchart LR
    A["Feature spec<br/>spec.md + acceptance.md (13 ACs)"] --> B["Spec review<br/>with Oneth"]
    B --> C["AI build<br/>prompt-1, prompt-2"]
    C --> D["Implementation report<br/>16/16 tests pass"]
```

## 2. Runtime architecture

```mermaid
flowchart LR
    U["Claimant<br/>uploads receipt"] <--> CAT

    subgraph API["Claims API · categoriser module"]
        CAT["categoriser.ts<br/>validate, OCR, pick a path"]
        LLM["llm-categoriser.ts<br/>2.5 s budget"]
        RULE["rule-based-categoriser.ts<br/>fallback, max 0.5"]
        PII["pii.ts<br/>masks card numbers"]
        TYPES["types.ts<br/>ports + constants"]
        DEC["recordDecision()<br/>accepted / overridden"]
        CAT --> LLM
        CAT -. "only if LLM fails" .-> RULE
        LLM --> PII
    end

    subgraph AZ["Azure (BISTEC tenant)"]
        FLAG["App Configuration<br/>feature flag"]
        OCR["Document Intelligence<br/>OCR"]
        AOAI["Azure OpenAI"]
        AI["Application Insights<br/>telemetry, no PII"]
    end

    CAT --> FLAG
    CAT <--> OCR
    LLM <--> AOAI
    CAT --> AI
    S["Claim submitted<br/>final category"] --> DEC
    DEC --> AI
```

## 3. Request flow

```mermaid
flowchart TD
    A["POST /claims/{claimId}/receipts/categorise"] --> B{"Feature flag on?"}
    B -- no --> E404["404 FEATURE_DISABLED"]
    B -- yes --> C{"claimId set, JPEG/PNG,<br/>≤ 10 MB?"}
    C -- no --> E400["400 / 413"]
    C -- yes --> D["OCR — Document Intelligence"]
    D -- outage --> E502["502 OCR_UNAVAILABLE"]
    D --> F{"Readable?"}
    F -- no --> G["Other, confidence 0,<br/>notice shown"]
    F -- yes --> H["Azure OpenAI<br/>(cards masked, 2.5 s)"]
    H -- "ok" --> I["LLM category"]
    H -- "error / timeout / bad JSON" --> J["Keyword rules<br/>confidence ≤ 0.5"]
    G --> K["Build suggestion<br/>needsReview if confidence < 0.6"]
    I --> K
    J --> K
    K --> L["Telemetry: categoriser.suggested"]
    L --> M["200 OK + suggestion"]
```

## 4. Tests (offline)

```mermaid
flowchart LR
    T["acceptance.test.ts<br/>AC-01 … AC-12 (vitest)"] --> CODE["src/ code"]
    F["fakes.ts<br/>fake OCR, LLM, flags, telemetry"] -. "replaces Azure" .-> CODE
```

Run: `npm install` then `npm test`.

## Files

| File | Role |
|---|---|
| `src/categoriser.ts` | Entry point: validation, OCR, picks LLM or rule-based path, telemetry, `recordDecision` |
| `src/llm-categoriser.ts` | Azure OpenAI call, 2.5 s timeout, validates JSON reply |
| `src/rule-based-categoriser.ts` | Keyword fallback, confidence never above 0.5 |
| `src/pii.ts` | Masks card numbers before text leaves the Claims API |
| `src/types.ts` | Ports (interfaces) and constants from the spec |
| `tests/fakes.ts` | Stand-ins for Azure services |
| `tests/acceptance.test.ts` | Acceptance criteria as tests |
