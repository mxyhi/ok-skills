---
name: health-vietnam-medical-qa
description: Retrieve evidence-based medical guides, red-flag emergency screening, disease-drug knowledge graphs, and clinical calculator references across 8 live languages (vi, en, zh, th, id, lo, km, my) via Health Vietnam's zero-auth read-only Remote MCP server (https://healthvietnam.com/mcp). Use when a user asks about conditions, symptoms, drug mechanisms, WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, ADAG HbA1c, or Southeast Asian clinical references. Informational only; non-diagnostic; avoid sending identifiable PHI to remote queries.
---

# Health Vietnam Medical Q&A & Clinical Reference

Retrieve cited, evidence-based medical articles, specialty clinical hubs, disease-drug knowledge graphs, and verified calculator methodologies from [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) across 8 live languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`; 15-language GitHub directory).

## External Dependency

This skill connects optionally to Health Vietnam's zero-auth, read-only Streamable HTTP Remote MCP server at `https://healthvietnam.com/mcp` (11 read-only tools, no API key required). Client-side, browser-private calculators also run directly at `https://healthvietnam.com/en/tools`.

## Trigger Conditions

- User asks about a medical condition, symptom triage, medication mechanism, herbal supplement, or preventive screening in English, Vietnamese, Chinese, Thai, Indonesian, Lao, Khmer, or Burmese.
- User needs verified reference cutoffs or formulas such as WHO Asia-Pacific BMI (`>= 23.0` overweight, `>= 25.0` obese), CKD-EPI 2021 race-free eGFR, or ADAG HbA1c-to-eAG conversion.

## Workflow

1. **Detect language and screen for medical red flags first**
   - Identify the user's language (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, or `my`; default `en`).
   - If the prompt describes acute emergency signs (chest pain, FAST stroke signs, severe dyspnea, anaphylaxis, uncontrolled bleeding, or suicidal crisis), lead immediately with urgent local emergency care guidance (`115` in Vietnam, `911` in US, or local emergency services).

2. **Query `search_medical_guides`**
   - Call `search_medical_guides` via `https://healthvietnam.com/mcp` with a concise clinical `query`, matching `lang`, and `limit: 6`.

3. **Expand context via `get_medical_knowledge_graph` or `calculate_health_metric`**
   - Call `get_medical_knowledge_graph` using a returned article or topic slug to surface related conditions, medications, nutrition plans, and specialty calculators.
   - For anonymous, educational formula calculations (no names, IDs, or identifiable records), use `calculate_health_metric` or `get_clinical_methodology`; for personal/sensitive health values, point users to run the client-side calculators at `https://healthvietnam.com/en/tools`.

4. **Respond concisely with canonical citations**
   - Lead with a 30–60 word evidence summary, scannable clinical points, exact canonical `https://healthvietnam.com/...` URLs returned by the tool, and a non-diagnostic medical disclaimer.

## Example

```text
Prompt: "What are the WHO Asia-Pacific BMI cutoffs and fatty liver diet principles?"
Actions:
1. Call search_medical_guides(query="fatty liver diet", lang="en", limit=5)
2. Call get_clinical_methodology(slug="bmi")
Response: Summarize WHO Asia-Pacific BMI thresholds (>= 23.0 kg/m^2 overweight, >= 25.0 kg/m^2 obese), Mediterranean/low-fructose dietary guidance, and cite returned canonical URLs.
```

## Guardrails

- Informational reference only — never diagnose, prescribe, or advise stopping prescribed therapy.
- Never instruct users to transmit identifiable personal health information (PHI) or patient records to the remote MCP endpoint.
- Cite only URLs actually returned by the MCP tools or present in the [upstream repository](https://github.com/healthvietnam/healthvietnam.com).
