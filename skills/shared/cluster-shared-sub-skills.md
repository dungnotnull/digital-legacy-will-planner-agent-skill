# Cluster Shared Sub-Skills — Legal, Compliance & Governance

Shared sub-skill implementations for the `legal-compliance` cluster to ensure consistency and avoid duplication across sibling skills.

## Overview

This module defines standardized sub-skill implementations that can be shared across all skills in the `legal-compliance` cluster:
- `digital-legacy-will-planner` (idea #85)
- Other legal-compliance cluster skills

## Shared Sub-Skills

### 1. Compliance Checker

**Purpose:** Validate outputs against applicable regulations, standards, and platform policies before delivery.

**Inputs:**
- Artifact or plan to be validated
- Applicable jurisdiction(s)
- Platform/service dependencies
- Output type (report, recommendation, plan)

**Outputs:**
- PASS/FAIL status
- List of blocking issues (if any)
- Required disclaimers
- Jurisdiction-specific requirements

**Quality Gate:**
- Returns explicit PASS only when all requirements satisfied
- Blocking issues clearly documented
- Required disclaimers generated

**Shared Implementation:**
```markdown
---
name: shared-compliance-checker
description: Validate legal and regulatory compliance for legal-compliance cluster skills
---

# Shared Sub-Skill: Compliance Checker

## Purpose
Validate outputs against applicable regulations, standards, and platform policies.

## Compliance Protocol
1. Identify applicable jurisdictions and frameworks
2. Check against RUFADAA (US) or equivalent local laws
3. Verify platform ToS compliance
4. Validate data handling requirements (GDPR, CCPA, etc.)
5. Generate required disclaimers
6. Return PASS/blocking-issues

## Blocking Checks
- Jurisdiction-specific legal requirements
- Platform policy violations
- Data privacy compliance
- Professional responsibility boundaries

## Output Format
```
Status: PASS | FAIL
Blocking Issues: [list]
Required Disclaimers: [list]
Jurisdiction Notes: [text]
```

## Quality Gate
Must return PASS before main skill emits any output.
```

### 2. Risk Screener

**Purpose:** Assess security, compliance, and operational risks in plans and recommendations.

**Inputs:**
- Plan or recommendation to assess
- Asset inventory
- Access mechanisms
- Third-party dependencies

**Outputs:**
- Risk scores by category (0-5)
- Identified vulnerabilities
- Single-point-of-failure analysis
- Exposure assessment

**Quality Gate:**
- All risk dimensions scored
- Vulnerabilities documented
- Mitigation recommendations provided

**Shared Implementation:**
```markdown
---
name: shared-risk-screener
description: Assess security and compliance risks for legal-compliance cluster skills
---

# Shared Sub-Skill: Risk Screener

## Purpose
Assess security, compliance, and operational risks in plans and recommendations.

## Risk Dimensions
1. **Credential Exposure** (0-5)
   - Direct credential sharing
   - Insecure storage
   - Overly broad access grants

2. **Single Point of Failure** (0-5)
   - Sole custodian arrangements
   - No backup/redundancy
   - Centralized dependencies

3. **Compliance Violations** (0-5)
   - ToS violations
   - Jurisdiction conflicts
   - Regulatory non-compliance

4. **Operational Risks** (0-5)
   - Untested procedures
   - Complexity/prone to failure
   - No incident response

## Assessment Process
1. Analyze plan for each risk dimension
2. Score severity (0-5) with justification
3. Identify specific vulnerabilities
4. Recommend mitigations

## Output Format
```
Risk Assessment:
- Credential Exposure: X/5 - [justification]
- Single Point of Failure: X/5 - [justification]
- Compliance Violations: X/5 - [justification]
- Operational Risks: X/5 - [justification]

Identified Vulnerabilities:
1. [vulnerability] - [severity] - [mitigation]

Overall Risk Level: LOW | MEDIUM | HIGH | CRITICAL
```

## Quality Gate
All dimensions scored; vulnerabilities documented with mitigations.
```

### 3. Requirements Gatherer

**Purpose:** Systematically collect context and constraints for analysis and planning.

**Inputs:**
- User request (free-form)
- Existing documentation/artifacts
- Available time/resources

**Outputs:**
- Structured profile/inventory
- Identified constraints
- Clarifying questions (if needed)
- Scope definition

**Quality Gate:**
- Critical information collected
- Gaps identified
- No assumptions without source

**Shared Implementation:**
```markdown
---
name: shared-requirements-gatherer
description: Collect context and constraints for legal-compliance cluster skills
---

# Shared Sub-Skill: Requirements Gatherer

## Purpose
Systematically collect context and constraints for analysis and planning.

## Collection Framework
1. **Asset/Subject Inventory**
   - What is being analyzed/planned?
   - What assets/services are involved?
   - Who are the stakeholders?

2. **Context Gathering**
   - Jurisdiction(s) applicable
   - Legal frameworks in play
   - Platform dependencies
   - Existing instruments/documents

3. **Constraint Identification**
   - Time constraints
   - Resource limitations
   - Regulatory restrictions
   - Technical limitations

4. **Gap Analysis**
   - Missing information
   - Unclear requirements
   - Conflicting constraints

## Output Format
```
Profile:
- Assets/Subjects: [list]
- Stakeholders: [list]
- Jurisdiction(s): [list]
- Legal Frameworks: [list]
- Platform Dependencies: [list]
- Constraints: [list]

Clarifying Questions Needed: [YES/NO]
- [question 1]
- [question 2]
...

Gaps Identified:
- [gap 1] - [impact]
- [gap 2] - [impact]

Scope: [defined scope]
```

## Quality Gate
Critical information collected; gaps identified; assumptions documented with sources.
```

### 4. Improvement Roadmap Generator

**Purpose:** Generate prioritized, actionable recommendations with impact/effort analysis.

**Inputs:**
- Analysis results
- Risk findings
- Compliance gaps
- User preferences/constraints

**Outputs:**
- Prioritized roadmap
- Impact/effort ratings
- Framework basis for each item
- Dependencies between items

**Quality Gate:**
- Items ranked by priority
- Impact and effort rated
- Framework basis cited
- Dependencies documented

**Shared Implementation:**
```markdown
---
name: shared-improvement-roadmap
description: Generate prioritized roadmaps for legal-compliance cluster skills
---

# Shared Sub-Skill: Improvement Roadmap Generator

## Purpose
Generate prioritized, actionable recommendations with impact/effort analysis.

## Roadmap Generation Process
1. **Identify Improvements**
   - From risk assessments
   - From compliance gaps
   - From best practices
   - From user goals

2. **Prioritization Framework**
   - Impact × Effort matrix
   - Critical dependencies
   - Quick wins vs. strategic items
   - User constraints

3. **Framework Basis**
   - Cite applicable framework for each item
   - Link to specific requirements
   - Reference standards/guidelines

4. **Dependency Mapping**
   - Prerequisites
   - Sequencing requirements
   - Parallel execution opportunities

## Output Format (Standardized)
```
# Prioritized Improvement Roadmap

## Quick Wins (High Impact, Low Effort)
| # | Recommendation | Impact | Effort | Framework Basis | Dependencies |
|---|----------------|--------|--------|-----------------|---------------|
| 1 | [action] | HIGH | LOW | [framework] | none |

## Strategic Items (High Impact, High Effort)
[... same format ...]

## Fill-In Items (Low Impact, Low Effort)
[... same format ...]

## Deprioritized (Low Impact, High Effort)
[... same format ...]

## Implementation Sequence
1. [Phase 1] - [items]
2. [Phase 2] - [items]
3. [Phase 3] - [items]
```

## Quality Gate
All items ranked with impact/effort; framework basis cited; dependencies documented.
```

## Standardized Output Formats

### Roadmap Table Format

All cluster skills MUST use this standardized roadmap table format:

```markdown
| # | Recommendation | Impact (H/M/L) | Effort (H/M/L) | Framework Basis | Dependencies |
|---|----------------|----------------|----------------|-----------------|---------------|
| 1 | [Specific action item] | HIGH | LOW | [Specific framework] | [Dependency or N/A] |
```

**Field Specifications:**
- **#**: Sequential priority number
- **Recommendation**: Specific, actionable item (not category)
- **Impact**: HIGH/MEDIUM/LOW based on risk reduction/value
- **Effort**: HIGH/MEDIUM/LOW based on time/resources needed
- **Framework Basis**: Specific framework or standard justifying the item
- **Dependencies**: Prerequisites or "N/A"

### Compliance Report Format

All cluster skills MUST use this standardized compliance report format:

```markdown
## Compliance Status: PASS | FAIL

### Applicable Frameworks
- [Framework 1] - [Status]
- [Framework 2] - [Status]

### Blocking Issues (if any)
1. [Issue] - [Framework violated] - [Remediation]

### Required Disclaimers
- [Disclaimer 1]
- [Disclaimer 2]

### Jurisdiction Notes
- [Jurisdiction 1]: [Specific requirements]
- [Jurisdiction 2]: [Specific requirements]
```

## Integration Guide

### Using Shared Sub-Skills in Your Skill

1. **Reference the shared implementation:**
   ```markdown
   See: skills/shared/cluster-shared-sub-skills.md#shared-compliance-checker
   ```

2. **Adapt to your skill's context:**
   - Update examples and terminology
   - Add skill-specific quality gates
   - Customize output format details

3. **Maintain consistency:**
   - Keep the core structure
   - Preserve standardized formats
   - Share improvements back to cluster

### Example Integration

```markdown
## Sub-skills Available
- `shared-compliance-checker` — Validate legal/regulatory compliance
- `shared-risk-screener` — Assess security and operational risks
- `shared-requirements-gatherer` — Collect context and constraints
- `shared-improvement-roadmap` — Generate prioritized recommendations

For detailed implementations, see: skills/shared/cluster-shared-sub-skills.md
```

## Cluster Conventions

### Naming
- Shared sub-skills: `shared-[purpose]`
- Skill-specific overrides: `[skill]-shared-[purpose]`

### Versioning
- Major versions for breaking changes
- Minor versions for additions
- Patch versions for fixes

### Quality Standards
- All shared sub-skills must pass cluster quality gates
- Must include comprehensive error handling
- Must support graceful degradation
- Must be production-ready

## Maintenance

**Update Protocol:**
1. Propose changes in cluster discussion
2. Get consensus from cluster maintainers
3. Update shared implementations
4. Version appropriately
5. Notify all skill maintainers

**Backward Compatibility:**
- Maintain previous version for at least one major cycle
- Provide migration guide for breaking changes
- Document deprecation timeline

## Benefits of Sharing

1. **Consistency**: Uniform quality and behavior across cluster
2. **Efficiency**: No duplicated implementation effort
3. **Quality**: Peer review and improvement across skills
4. **Maintainability**: Single point of maintenance
5. **Reliability**: Battle-tested implementations

## References

- **Project Structure**: `PROJECT-detail.md`
- **Quality Standards**: See individual skill main.md files
- **Cluster Overview**: See cluster-level documentation
