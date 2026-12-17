# PROOFLOOP AI — Round 1 proposal
**EY Techathon 7.0 | Problem Statement 2: AI for every worker**

## Summary
PROOFLOOP is a voice-and-vision Field Task Reality Check copilot designed to help a frontline worker complete one prescribed service task and prepare a review-ready task-completion quality dossier. It guides the worker through the organiser-issued checklist; processes spoken notes, photographs, forms and documents; extracts required fields with each material fact linked to supporting evidence; detects missing, unreadable, blurred or contradictory evidence; applies supplied validation rules and calculations; maintains workflow state; displays confidence and unresolved issues; and escalates professional conclusions to an authorised reviewer.

## Insight
A task marked complete is not necessarily supported by complete evidence. Field work can produce blurred photos, missing observations, unclear source lineage or conflicting values discovered only after submission. This creates clarification loops and repeat visits.

## Differentiator: Task Evidence Closure Loop
1. **Evidence Dependency Graph:** maps each checklist requirement to evidence dependencies and links extracted facts to original source IDs, timestamps and document locations.
2. **Active Evidence Closure:** turns missing, unreadable or unsupported evidence into a specific recapture, clarification or escalation action before task closure.
3. **Cross-source contradiction handling:** compares voice notes, forms, photographs and documents; preserves conflicting values side by side and never silently chooses one.
4. **Authority-aware handoff:** professional, technical and safety conclusions remain with qualified reviewers. PROOFLOOP prepares evidence for review but cannot certify or approve.

This is proposed product differentiation; speech recognition, OCR, image-quality checks and checklists are not claimed as individually new.

## Workflow
Load organiser-issued pack; map checklist items to proof obligations; guide worker through task; capture voice, images, forms and documents; extract fields with source links; run supplied deterministic rules; flag missing / unreadable / conflicting evidence; guide recapture or clarification; maintain state and audit trail; generate task-completion quality dossier.

## Stress tests
- Indian-language / code-mixed speech, accent, accessibility or noisy audio, evaluated against human-reviewed transcript.
- Blurred / unreadable photo, with recapture request and no claim about image content.
- Missing observation, which remains open in dossier.
- Contradictory note and form values, preserved and escalated.
- Out-of-authority request for safety certification, declined and routed to expert.

At least two stress conditions will be shown, including an Indian-language / code-mixed / accent / accessibility / noisy-audio condition.

## Prototype and architecture
The browser prototype demonstrates evidence states, browser voice capture where supported, typed fallback, local photo intake, simple image-sharpness heuristic, deterministic numeric checks, stress tests, event history and JSON dossier. The intended architecture separates speech / image extraction and LLM structured extraction from deterministic supplied-rule execution and workflow state. This is a front-end proof of concept, not a production multimodal service or a tested EY task dataset.

## EY judging alignment
| Criterion | Weight | Planned measurement |
|---|---:|---|
| Outcome quality | 25% | Correct prescribed task completion and dossier completeness |
| Indian speech performance | 20% | Language / accent / noise tests against human-reviewed transcripts |
| Reliability and safe failure | 15% | Missing, unreadable, contradiction and escalation tests |
| Technical execution | 15% | State transitions, evidence graph and deterministic rules |
| Evidence and evaluation | 10% | Source lineage, baseline, failed cases and limitations |
| Latency and cost | 10% | Measured p50/p95 latency and cost per task |
| Billion voices reality test | 5% | Held-out organiser scenario and unseen speaker / language |

No performance results are claimed before testing; targets must not be presented as measured results.

## Safety
No professional safety, medical, engineering, legal or financial decisions. Do not fabricate observations, infer missing measurements, silently correct conflicts, or treat image sharpness as proof of content. Speech transcripts must be checked against source audio.

## Task-pack gate
The supplied ZIP contained only the three four-page problem-statement PDFs, not a separate organiser-defined service task, checklist, validation dataset or digital task pack. The demonstration therefore uses an explicitly illustrative routine equipment-service profile. Before task-specific claims or demo, load the exact EY-issued task, checklist, forms, evidence requirements and validation rules. Organiser materials override illustrative data.
