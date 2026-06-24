# CLAUDE.md — Digital Legacy / Digital Will Planner

**Skill name:** `digital-legacy-will-planner`
**Tagline:** Digital Legacy / Digital Will Planner
**Source idea:** #85  |  **Cluster:** `legal-compliance` (Legal, Compliance & Governance)
**Current phase:** Phase 2 complete (core sub-skills + harness + quality gates). Phase 3 knowledge pipeline scaffolded.

## Problem This Skill Solves
People die with inaccessible crypto, locked accounts and lost data. This skill builds a digital-legacy plan, scores security and completeness, and flags jurisdiction-specific legal requirements.

## Harness Flow Summary
1. **Intake / scoping** → `sub-requirements-gatherer.md` gathers context and constraints.
2. **Framework selection** → `sub-compliance-check.md` chooses the named evaluation frameworks for this case.
3. **Research / evidence** → WebSearch + WebFetch pull authoritative sources; fall back to SECOND-KNOWLEDGE-BRAIN.md if offline.
4. **Scoring / analysis** → `sub-risk-screener.md` scores across the 6 dimensions.
5. **Challenge phase** → devil's-advocate review (`sub-improvement-roadmap.md`).
6. **Synthesis** → main harness assembles the final professional deliverable (score + prioritized roadmap).

**Compliance gate:** `sub-compliance-check` MUST pass before the final deliverable is emitted.

## Sub-skills
- `skills/sub-requirements-gatherer.md` — Inventory accounts, devices, crypto and data with beneficiary intentions.
- `skills/sub-compliance-check.md` — Check RUFADAA/local succession law and platform ToS before recommending any transfer method (MANDATORY legal gate).
- `skills/sub-risk-screener.md` — Assess credential-exposure and single-point-of-failure risks in the plan.
- `skills/sub-improvement-roadmap.md` — Produce a secure, legally-valid digital-will plan with storage and update cadence.

## Tools Required
- WebSearch, WebFetch (research-first evidence gathering)
- Read, Write (deliverable assembly)
- Bash / Python (run `tools/knowledge_updater.py`)

## Knowledge Sources
- ArXiv categories: cs.CR
- Domain sources: RUFADAA & local succession law, Google/Apple/Meta legacy documentation, NIST SP 800-63 digital identity, arXiv cs.CR (key management, secret sharing), Estate-planning bar guidance

## Supporting Python Tools
- `tools/knowledge_updater.py` — crawl4ai pipeline that refreshes `SECOND-KNOWLEDGE-BRAIN.md` weekly.

## Active Development Tasks
- [x] Scaffold folder + 8 required deliverables
- [x] Define 6 named evaluation frameworks
- [x] Implement 4 sub-skills (min 3)
- [ ] Wire shared cluster sub-skills across `legal-compliance`
- [ ] First live crawl to seed SECOND-KNOWLEDGE-BRAIN knowledge log

## Reference Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap
- `SECOND-KNOWLEDGE-BRAIN.md` — self-improving knowledge base
