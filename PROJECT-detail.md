# PROJECT-detail.md — Digital Legacy / Digital Will Planner

## Executive Summary
`digital-legacy-will-planner` is a Claude Skill in the **Legal, Compliance & Governance** cluster (idea #85). It acts as a digital-estate and information-security planner who helps individuals inventory and lawfully transfer digital assets and accounts. It runs a research-first, evidence-graded harness that profiles the input, selects named world-renowned frameworks, scores the subject across 6 dimensions, challenges its own conclusions, and emits a professional deliverable with a prioritized improvement roadmap.

## Problem Statement
People die with inaccessible crypto, locked accounts and lost data. This skill builds a digital-legacy plan, scores security and completeness, and flags jurisdiction-specific legal requirements.

Domain context: practitioners in legal, compliance & governance need decisions grounded in citable, current methodology rather than ad-hoc opinion. This skill enforces the evidence hierarchy (Systematic Review > Meta-Analysis > RCT > Cohort > Expert Opinion > Blog) and keeps its knowledge current through a weekly crawl.

## Target Users & Use Cases
- **Trigger example A:** User says *"Evaluate / score / optimize my digital legacy / digital will planner"* → skill runs the full harness and returns a scored report + roadmap.
- **Trigger example B:** User provides an artifact (document, dataset, design, plan) → skill audits it against the frameworks below.
- **Trigger example C:** User asks *"What should I improve first?"* → skill returns the impact/effort-ranked roadmap section only.

## Harness Architecture
```
USER INPUT
   |
   v
[Stage 1] sub-requirements-gatherer  --> scoped profile / context
   |
   v
[Stage 2] sub-compliance-check  --> selected frameworks (RUFADAA (digital-asset access law, US), ...)
   |
   v
[Stage 3] RESEARCH (WebSearch/WebFetch) --> evidence pack  (fallback: SECOND-KNOWLEDGE-BRAIN.md)
   |
   v
[Stage 4] sub-risk-screener  --> 6-dimension score
   |
   v
[Stage 5] sub-improvement-roadmap  --> challenge / validation
   |
   v
[COMPLIANCE GATE] sub-compliance-check --> block output until pass
   |
   v
[Stage 6] MAIN HARNESS --> final deliverable (score table + prioritized roadmap)
```

## Full Sub-Skill Catalog

### sub-requirements-gatherer
- **Purpose:** Inventory accounts, devices, crypto and data with beneficiary intentions.
- **Inputs:** scoped context from prior stage + user artifact
- **Outputs:** structured findings passed to the next stage
- **Tools used:** Read, WebSearch, WebFetch, Write
- **Quality gate:** output must be evidence-linked and complete before the harness advances

### sub-compliance-check
- **Purpose:** Check RUFADAA/local succession law and platform ToS before recommending any transfer method (MANDATORY legal gate).
- **Inputs:** scoped context from prior stage + user artifact
- **Outputs:** structured findings passed to the next stage
- **Tools used:** Read, WebSearch, WebFetch, Write
- **Quality gate:** output must be evidence-linked and complete before the harness advances

### sub-risk-screener
- **Purpose:** Assess credential-exposure and single-point-of-failure risks in the plan.
- **Inputs:** scoped context from prior stage + user artifact
- **Outputs:** structured findings passed to the next stage
- **Tools used:** Read, WebSearch, WebFetch, Write
- **Quality gate:** output must be evidence-linked and complete before the harness advances

### sub-improvement-roadmap
- **Purpose:** Produce a secure, legally-valid digital-will plan with storage and update cadence.
- **Inputs:** scoped context from prior stage + user artifact
- **Outputs:** structured findings passed to the next stage
- **Tools used:** Read, WebSearch, WebFetch, Write
- **Quality gate:** output must be evidence-linked and complete before the harness advances

## Skill File Format Specification
Frontmatter schema (all skill files):
```yaml
---
name: digital-legacy-will-planner            # or sub-<name>
description: <one-line summary shown in /help>
---
```
Required sections in `main.md`: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse user request and artifact; if ambiguous, ask targeted intake questions.
2. Run `sub-requirements-gatherer` to build the scoped profile.
3. Run `sub-compliance-check` to lock frameworks: RUFADAA (digital-asset access law, US), Platform legacy tools (Google Inactive Account, Apple Legacy Contact), NIST password/credential hygiene, Estate-planning instruments (will, trust, POA)....
4. Research: issue WebSearch queries (digital estate planning law; digital legacy account access; secure credential inheritance); WebFetch top authoritative hits; grade evidence. On failure, fall back to SECOND-KNOWLEDGE-BRAIN.md and label the degradation.
5. Run `sub-risk-screener` to score the 6 dimensions.
6. Run `sub-improvement-roadmap` challenge pass.

7. **COMPLIANCE:** run sub-compliance-check; block until pass.
8. Synthesize the final deliverable.

## Scoring Dimensions
1. Asset-inventory completeness
2. Access & credential security
3. Legal validity & jurisdiction fit
4. Beneficiary clarity
5. Platform-policy compliance
6. Recoverability & resilience

Each dimension is scored 0–5 with an evidence citation and a one-line justification; the overall score is the weighted mean (weights set by `sub-compliance-check`).

## SECOND-KNOWLEDGE-BRAIN Integration
- **Sources:** ArXiv (cs.CR); RUFADAA & local succession law, Google/Apple/Meta legacy documentation, NIST SP 800-63 digital identity, arXiv cs.CR (key management, secret sharing), Estate-planning bar guidance.
- **Crawl config:** weekly cron via `tools/knowledge_updater.py` (crawl4ai).
- **Append format:** scored entries (title, authors, year, DOI/URL, key finding, relevance) added to the Knowledge Update Log with a date stamp and dedup by URL/DOI hash.

## Supporting Tools Spec
`tools/knowledge_updater.py`:
- **Inputs:** search queries (above), ArXiv categories, last-run timestamp.
- **Outputs:** appended entries in `SECOND-KNOWLEDGE-BRAIN.md`.
- **Schedule:** weekly.

## Quality Gates (must all be TRUE before final output)
- Every dimension scored with a cited source or explicit fallback label.
- At least one framework from the catalog explicitly applied.
- Challenge phase documented (≥3 counter-arguments considered).

- Compliance check passed and logged.
- Roadmap items carry impact + effort ratings.

## Test Scenarios (summary; full set in tests/)
1. Happy-path full audit of a typical legal, compliance & governance artifact.
2. Ambiguous/incomplete input → intake clarification path.
3. Offline/degraded mode → graceful fallback to knowledge brain.
4. Regulated/compliance-sensitive input → compliance gate path.
5. Roadmap-only request → returns prioritized recommendations.

## Key Design Decisions
1. Framework-grounded scoring only — no ad-hoc criteria.
2. Research-first with explicit graceful degradation.
3. Mandatory challenge phase before synthesis.
4. Compliance gate precedes output.
5. Self-improving knowledge base via weekly crawl.
