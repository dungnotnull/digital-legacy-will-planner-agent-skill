# Cross-Skill Integration Guide — Legal Compliance Cluster

Guide for integrating and using shared sub-skills across the `legal-compliance` cluster.

## Overview

The `legal-compliance` cluster uses shared sub-skill implementations to ensure consistency, reduce duplication, and maintain quality across all sibling skills.

## Available Skills in Cluster

1. **digital-legacy-will-planner** (idea #85)
   - Digital estate and information security planning
   - RUFADAA compliance, platform legacy tools
   - Credential management and inheritance

2. *[Additional cluster skills to be added]*
   - [Skill 2 description]
   - [Skill 3 description]

## Shared Sub-Skills Catalog

### 1. Shared Compliance Checker
**Location:** `skills/shared/cluster-shared-sub-skills.md#shared-compliance-checker`

**Purpose:** Validate outputs against applicable regulations and standards

**Usage:**
```markdown
## Stage: Compliance Check
Invoke `shared-compliance-checker` with:
- Jurisdiction: [applicable jurisdiction]
- Frameworks: [RUFADAA, GDPR, etc.]
- Output Type: [report, recommendation, plan]

Quality Gate: Must return PASS before final output
```

**Implemented By:**
- digital-legacy-will-planner: ✅ Uses for RUFADAA and platform compliance

### 2. Shared Risk Screener
**Location:** `skills/shared/cluster-shared-sub-skills.md#shared-risk-screener`

**Purpose:** Assess security, compliance, and operational risks

**Usage:**
```markdown
## Stage: Risk Assessment
Invoke `shared-risk-screener` with:
- Plan/artifact to assess
- Asset inventory
- Access mechanisms
- Third-party dependencies

Output: Risk scores (0-5) per dimension with vulnerabilities
```

**Implemented By:**
- digital-legacy-will-planner: ✅ Uses for credential exposure and SPOF risks

### 3. Shared Requirements Gatherer
**Location:** `skills/shared/cluster-shared-sub-skills.md#shared-requirements-gatherer`

**Purpose:** Systematically collect context and constraints

**Usage:**
```markdown
## Stage: Intake & Scoping
Invoke `shared-requirements-gatherer` with:
- User request (free-form)
- Existing documentation/artifacts
- Available time/resources

Output: Structured profile, clarifying questions, scope
```

**Implemented By:**
- digital-legacy-will-planner: ✅ Uses for asset inventory and beneficiary mapping

### 4. Shared Improvement Roadmap
**Location:** `skills/shared/cluster-shared-sub-skills.md#shared-improvement-roadmap`

**Purpose:** Generate prioritized, actionable recommendations

**Usage:**
```markdown
## Stage: Roadmap Generation
Invoke `shared-improvement-roadmap` with:
- Analysis results
- Risk findings
- Compliance gaps
- User preferences/constraints

Output: Prioritized roadmap with impact/effort ratings
```

**Implemented By:**
- digital-legacy-will-planner: ✅ Uses for prioritized improvement recommendations

## Integration Patterns

### Pattern 1: Direct Implementation

Skills can directly use shared sub-skills without modification:

```markdown
## Workflow
1. **Intake** — Invoke `shared-requirements-gatherer`
2. **Analysis** — [skill-specific analysis]
3. **Risk Assessment** — Invoke `shared-risk-screener`
4. **Compliance** — Invoke `shared-compliance-checker`
5. **Roadmap** — Invoke `shared-improvement-roadmap`
```

### Pattern 2: Skill-Specific Extension

Skills can extend shared sub-skills with domain-specific logic:

```markdown
## Sub-skill: [skill]-risk-screener
Extends: `shared-risk-screener`

## Additional Dimensions (Skill-Specific)
5. **[Domain-Specific Risk]** (0-5)
   - Skill-specific risk factors
   - Domain considerations

## Standard Dimensions (Inherited)
1. Credential Exposure
2. Single Point of Failure
3. Compliance Violations
4. Operational Risks
```

### Pattern 3: Composite Implementation

Skills can compose multiple shared sub-skills:

```markdown
## Stage: Comprehensive Assessment
Invoke in sequence:
1. `shared-requirements-gatherer` → context profile
2. `shared-risk-screener` → risk scores
3. `shared-compliance-checker` → compliance status
4. `shared-improvement-roadmap` → prioritized recommendations

Aggregate outputs for comprehensive deliverable
```

## Standardized Output Formats

### Roadmap Table

All cluster skills use this format:

```markdown
| # | Recommendation | Impact (H/M/L) | Effort (H/M/L) | Framework Basis | Dependencies |
|---|----------------|----------------|----------------|-----------------|---------------|
| 1 | [Specific action] | HIGH | LOW | [Framework] | [Dependencies] |
```

### Compliance Report

All cluster skills use this format:

```markdown
## Compliance Status: PASS | FAIL

### Applicable Frameworks
- [Framework] - [Status]

### Blocking Issues (if any)
1. [Issue] - [Remediation]

### Required Disclaimers
- [Disclaimer]
```

## Quality Gates

All cluster skills MUST implement these quality gates:

1. **Compliance Gate:** Output blocked until compliance check passes
2. **Evidence Gate:** All claims backed by cited sources or labeled fallback
3. **Framework Gate:** At least one named framework applied per run
4. **Challenge Gate:** Devil's-advocate review with ≥3 counter-arguments
5. **Roadmap Gate:** Recommendations include impact/effort ratings

## Error Handling

Shared sub-skills MUST handle:

1. **Missing Input:** Return specific error, not silent failure
2. **Invalid Data:** Validate and reject with clear message
3. **Service Unavailable:** Graceful degradation (e.g., fallback to knowledge base)
4. **Ambiguous Context:** Ask targeted clarifying questions

## Testing

Shared sub-skills MUST be tested with:

1. **Unit Tests:** Each sub-skill in isolation
2. **Integration Tests:** Sub-skill interactions
3. **Scenario Tests:** Real-world usage patterns
4. **Regression Tests:** Consistency across versions

## Documentation Standards

Each shared sub-skill MUST include:

1. **Purpose Statement:** Clear description of what it does
2. **Input/Output Specification:** Data structures and formats
3. **Quality Gates:** Validation requirements
4. **Usage Examples:** How to invoke and use
5. **Error Conditions:** What can go wrong and how to handle

## Version Compatibility

### Version Format: `[major].[minor].[patch]`

- **Major:** Breaking changes, requires skill updates
- **Minor:** New features, backward compatible
- **Patch:** Bug fixes, backward compatible

### Deprecation Policy

1. Announce deprecation with clear timeline (minimum 3 months)
2. Provide migration guide for breaking changes
3. Maintain previous version during deprecation period
4. Document rationale for deprecation

## Cluster Coordination

### Change Proposal Process

1. **Draft proposal** with rationale and impact analysis
2. **Submit to cluster** for review and discussion
3. **Address feedback** from other skill maintainers
4. **Get consensus** before implementation
5. **Announce changes** with migration guide if breaking

### Communication Channels

- **Cluster discussions:** GitHub discussions or equivalent
- **Change proposals:** Issue tracker with cluster label
- **Documentation updates:** Tracked in cluster documentation

### Conflict Resolution

1. **Document disagreement** with positions and rationale
2. **Seek compromise** that meets all use cases
3. **Vote if needed** with documented reasoning
4. **Escalate** only if blocking critical functionality

## Best Practices

### For Skill Maintainers

1. **Use shared sub-skills** when available
2. **Propose improvements** to shared implementations
3. **Document customizations** clearly
4. **Participate in cluster discussions**
5. **Test against shared standards**

### For Shared Sub-Skill Maintainers

1. **Keep it general** enough for multiple skills
2. **Document thoroughly** with examples
3. **Version carefully** to avoid breaking changes
4. **Seek feedback** from skill maintainers
5. **Test integration** with real skills

### For Cluster Coordinators

1. **Facilitate discussions** and consensus
2. **Maintain standards** and conventions
3. **Document decisions** and rationale
4. **Coordinate testing** across skills
5. **Plan for growth** and new skills

## Benefits Summary

### For Users
- Consistent quality across all cluster skills
- Familiar patterns and formats
- Reliable compliance and risk assessment

### For Developers
- Reduced duplication
- Peer-reviewed implementations
- Faster development of new skills

### For Maintainers
- Single point of maintenance
- Shared improvements
- Cluster-wide quality improvements

## Examples

### Example 1: Using Shared Compliance Checker

```markdown
## My Skill Workflow

1. **Gather Requirements** — Invoke `shared-requirements-gatherer`
   - Output: User profile, constraints, scope

2. **Skill-Specific Analysis** — [Your custom analysis]
   - Output: Analysis results with evidence

3. **Compliance Check** — Invoke `shared-compliance-checker`
   - Input: Analysis results, jurisdiction, frameworks
   - Output: PASS/FAIL with blocking issues or disclaimers

4. **Generate Roadmap** — Invoke `shared-improvement-roadmap`
   - Input: Analysis results, compliance gaps
   - Output: Prioritized recommendations

5. **Deliver** — Only if compliance check returned PASS
```

### Example 2: Extending Shared Risk Screener

```markdown
## My-Skill Risk Screener

### Inherits from: `shared-risk-screener`

### Additional Dimensions (My-Skill Specific)
5. **Regulatory Change Risk** (0-5)
   - Impact of upcoming regulations
   - Readiness for compliance changes

6. **Vendor Lock-in Risk** (0-5)
   - Dependency on specific vendors
   - Migration complexity

### Standard Dimensions (from shared)
1. Credential Exposure
2. Single Point of Failure
3. Compliance Violations
4. Operational Risks

### Scoring
Use shared scoring methodology with skill-specific calibration.
```

## Troubleshooting

### Issue: Shared Sub-Skill Not Available

**Solution:**
1. Check if shared implementation exists
2. Verify skill has access to shared directory
3. Consider implementing locally if unavailable

### Issue: Output Format Incompatibility

**Solution:**
1. Check standardized format specification
2. Adapt skill to use standard format
3. Propose format update if truly inadequate

### Issue: Quality Gate Fails

**Solution:**
1. Review quality gate requirements
2. Check if all validations are implemented
3. Verify error handling is adequate

## Future Enhancements

Planned improvements to shared sub-skills:

1. **Machine Learning Integration**
   - Automated risk pattern detection
   - Predictive compliance analysis

2. **API Integration**
   - Direct integration with regulatory APIs
   - Real-time compliance checking

3. **Advanced Reporting**
   - Interactive dashboards
   - Export to multiple formats

4. **Multi-Language Support**
   - Non-English compliance requirements
   - International frameworks

## References

- **Shared Implementations:** `skills/shared/cluster-shared-sub-skills.md`
- **Cluster Documentation:** [Cluster-level docs]
- **Quality Standards:** See individual skill main.md files
- **Test Suite:** `tests/test-scenarios.md`
