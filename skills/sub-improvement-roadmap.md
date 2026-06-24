---
name: sub-improvement-roadmap
description: (digital-legacy-will-planner) Produce a secure, legally-valid digital-will plan with storage and update cadence. Production-grade implementation with comprehensive challenge phase and prioritized recommendations.
---

# Sub-skill: Improvement Roadmap

## Purpose
Generate a comprehensive, prioritized improvement roadmap that addresses identified risks, compliance gaps, and vulnerabilities. This sub-skill includes a mandatory challenge (devil's-advocate) phase that surfaces counter-arguments and revises recommendations based on identified flaws.

## When the Harness Calls This
Stage 5 of the `digital-legacy-will-planner` main workflow — "Challenge phase" and input to final synthesis.

## Inputs

### From Previous Stages
- **Digital Asset Profile**: From sub-requirements-gatherer
- **Compliance Issues**: From sub-compliance-check
- **Risk Assessment**: From sub-risk-screener
- **Current State**: What's already implemented vs. what's missing

### User Context
- **Urgency**: Time constraints and health considerations
- **Resources**: Available time, budget, and technical help
- **Technical Sophistication**: Of user and beneficiaries
- **Priorities**: What matters most to the user

## Procedure

### Phase 1: Initial Recommendation Generation

#### 1.1 Input Analysis

**Gap Identification**
- What's missing from current implementation
- What's inadequately implemented
- What's done incorrectly
- What's vulnerable to failure or attack

**Categorization by Impact**
- Critical gaps (prevent plan from working)
- High-priority gaps (significant risk or compliance issue)
- Medium-priority gaps (moderate risk or inconvenience)
- Low-priority gaps (nice to have, low risk)

#### 1.2 Recommendation Generation

For each identified gap, generate specific recommendations:

**Format:**
- Action: Specific, concrete step to take
- Impact: HIGH/MEDIUM/LOW (what improves)
- Effort: HIGH/MEDIUM/LOW (time/resources needed)
- Framework Basis: Which framework justifies this
- Dependencies: What must be done first
- Priority: Quick win / Strategic / Fill-in / Deprioritized

### Phase 2: Challenge Phase (Devil's Advocate)

#### 2.1 Challenge Framework

**Mandatory Challenge Questions:**

1. **Implementation Challenge**: What could go wrong when implementing this?
   - Technical complications
   - User errors
   - Platform policy changes
   - Beneficiary misunderstandings

2. **Effectiveness Challenge**: Will this actually work when needed?
   - Untested procedures
   - Overly complex methods
   - Assumptions about beneficiary behavior
   - External dependencies

3. **Security Challenge**: Does this introduce new vulnerabilities?
   - New attack vectors
   - Additional credential exposure
   - New single points of failure
   - Reduced security overall

4. **Compliance Challenge**: Does this actually comply with requirements?
   - ToS violations
   - Legal non-compliance
   - Jurisdictional issues
   - Platform restrictions

5. **Practicality Challenge**: Is this realistic for the user's situation?
   - Technical sophistication mismatch
   - Resource constraints
   - Time limitations
   - Family dynamics

#### 2.2 Challenge Execution

**For Each Recommendation:**

1. Generate ≥3 specific counter-arguments
2. Assess validity of each counter-argument
3. If counter-argument is valid, modify or remove recommendation
4. If counter-argument is invalid, document rebuttal
5. Re-score based on challenges

**Challenge Documentation Format:**
```markdown
### Challenge: [Recommendation Name]

**Counter-Argument 1**: [Specific challenge]
- **Validity**: VALID/INVALID/PARTIALLY VALID
- **Revision**: [How recommendation changed] OR
- **Rebuttal**: [Why challenge doesn't invalidate recommendation]

**Counter-Argument 2**: [Specific challenge]
[... same format]

**Counter-Argument 3**: [Specific challenge]
[... same format]

**Final Decision**: KEEP/MODIFY/REMOVE
- **Reasoning**: [Summary of challenge phase outcome]
```

#### 2.3 Revision Rules

**Modify Recommendation When:**
- Counter-argument identifies real vulnerability
- Implementation would be ineffective
- Compliance issue is identified
- Practicality concern is valid

**Remove Recommendation When:**
- Counter-argument shows recommendation is dangerous
- Recommendation violates ToS or law
- Recommendation is completely impractical
- Better alternative exists

**Keep Recommendation When:**
- Counter-arguments are addressed or rebutted
- Benefits clearly outweigh risks
- No viable alternative exists
- Recommendation is strongly justified by framework

### Phase 3: Prioritization and Sequencing

#### 3.1 Impact × Effort Matrix

**Categories:**

**Quick Wins** (HIGH Impact, LOW Effort)
- Do these first
- Build momentum and confidence
- Often easy security wins

**Strategic Items** (HIGH Impact, HIGH Effort)
- Plan these for second phase
- May require professional help
- Often worth the investment

**Fill-In Items** (LOW Impact, LOW Effort)
- Do these when convenient
- Nice to have improvements
- Often quality of life items

**Deprioritized** (LOW Impact, HIGH Effort)
- Do these only if specifically desired
- Often complex but low-value
- Can usually be skipped

#### 3.2 Sequencing and Dependencies

**Dependency Types:**
- **Prerequisite**: Must be completed first
- **Recommended**: Should be completed first for better results
- **Optional**: Can be done independently
- **Mutually Reinforcing**: Better done together

**Phasing:**
- **Phase 1** (Immediate): Critical gaps and quick wins
- **Phase 2** (1-2 weeks): High-priority items from Phase 1
- **Phase 3** (1-2 months): Strategic items and remaining gaps
- **Phase 4** (Ongoing): Maintenance and updates

### Phase 4: Storage and Update Cadence

#### 4.1 Storage Recommendations

**Secure Storage Locations:**
- Safe deposit box (for printed documentation)
- Home safe (fireproof, water-resistant)
- Password manager emergency access
- Attorney's office (for legal documents)
- Trusted family member (with appropriate safeguards)

**Storage by Document Type:**
- **Legal Documents**: Attorney's office + safe deposit box
- **Credentials**: Password manager + written in sealed envelope in safe
- **Instructions**: With legal documents + shared with beneficiaries
- **Recovery Codes**: Multiple secure locations

#### 4.2 Update Cadence

**Regular Reviews:**
- **Comprehensive Review**: Every 1-2 years
- **Update Triggers**:
  - Major life events (marriage, divorce, new child)
  - Significant asset changes
  - Beneficiary changes
  - Relocation to new jurisdiction
  - Platform policy changes

**Maintenance Tasks:**
- Verify emergency access still works
- Update asset inventory
- Confirm beneficiaries still willing/able
- Check for platform policy changes
- Review and update legal documents

**Reminder System:**
- Calendar reminders for reviews
- Platform change notifications
- Professional review reminders

### Phase 5: Special Situations

#### 5.1 Urgent Situations

**Health Emergencies:**
- Prioritize quick wins
- Use simplest methods
- Document current state even if incomplete
- Ensure beneficiaries can access what exists

**Immediate Travel to High-Risk Areas:**
- Implement emergency access quickly
- Secure sensitive accounts
- Provide instructions to beneficiaries

#### 5.2 Complex Situations

**High-Value Estates:**
- Professional consultation recommended
- Tax planning integration
- Trust structures
- Business succession

**International Assets:**
- Multiple jurisdiction compliance
- Cross-border transfer methods
- International legal consultation
- Platform-specific international policies

**Business Digital Assets:**
- Business continuity planning
- Key person access
- Business succession
- Separate from personal digital assets

## Outputs

### Improvement Roadmap Format (Standardized)

```markdown
# Prioritized Improvement Roadmap

## Quick Wins (HIGH Impact, LOW Effort)
| # | Recommendation | Impact | Effort | Framework Basis | Dependencies |
|---|----------------|--------|--------|-----------------|---------------|
| 1 | Configure password manager emergency access | HIGH | LOW | NIST SP 800-63 | None |
| 2 | Enable Google Inactive Account Manager | HIGH | LOW | Platform policy | Google account |
| 3 | Designate Apple Legacy Contact | HIGH | LOW | Platform policy | Apple device |

[Continue with all quick wins]

## Strategic Items (HIGH Impact, HIGH Effort)
| # | Recommendation | Impact | Effort | Framework Basis | Dependencies |
|---|----------------|--------|--------|-----------------|---------------|
| 1 | Create comprehensive asset inventory | HIGH | HIGH | Estate planning best practices | None |
| 2 | Establish revocable living trust with digital assets | HIGH | HIGH | RUFADAA + state law | Attorney consultation |

[Continue with all strategic items]

## Fill-In Items (LOW Impact, LOW Effort)
| # | Recommendation | Impact | Effort | Framework Basis | Dependencies |
|---|----------------|--------|--------|-----------------|---------------|
| 1 | Configure memorialization for social accounts | LOW | LOW | Platform policy | Quick wins |

[Continue with all fill-in items]

## Deprioritized (LOW Impact, HIGH Effort)
| # | Recommendation | Impact | Effort | Framework Basis | Dependencies |
|---|----------------|--------|--------|-----------------|---------------|
| 1 | Migrate all accounts to password manager | LOW | HIGH | NIST SP 800-63 | None |

[Continue with deprioritized items]

## Implementation Sequence

### Phase 1 (Immediate - This Week)
**Goal**: Address critical gaps and build momentum

1. [Quick Win 1]
2. [Quick Win 2]
3. [Quick Win 3]

**Time Commitment**: ~[X] hours
**Quick Wins**: [Number] items completed
**Impact**: [Description of improvements]

### Phase 2 (Short-Term - 1-2 Weeks)
**Goal**: Implement high-priority items

1. [Strategic Item 1 - can be started]
2. [Quick Win - if not yet done]
3. [Another strategic item]

**Time Commitment**: ~[X] hours
**Professional Help May Be Needed**: [What/Why]
**Impact**: [Description of improvements]

### Phase 3 (Medium-Term - 1-2 Months)
**Goal**: Complete remaining priorities

1. [Remaining strategic items]
2. [Important fill-in items]

**Time Commitment**: ~[X] hours
**Professional Help Recommended**: [What/Why]
**Impact**: [Description of improvements]

### Phase 4 (Ongoing - Maintenance)
**Goal**: Keep plan current and functional

**Monthly**:
- [ ] Verify emergency access still works
- [ ] Update asset inventory with new accounts

**Quarterly**:
- [ ] Review platform policy changes
- [ ] Confirm beneficiary contact information

**Annually**:
- [ ] Comprehensive plan review
- [ ] Update legal documents if needed
- [ ] Professional consultation if major changes

**Trigger Events** (Review Immediately):
- [ ] Major life event (marriage, divorce, new child)
- [ ] Significant asset change
- [ ] Relocation to new jurisdiction
- [ ] Health status change

## Storage Recommendations

### Document Storage
- **Legal Documents**: Safe deposit box + attorney's office
- **Asset Inventory**: Password manager + printed copy in safe
- **Access Instructions**: With legal documents + beneficiaries
- **Emergency Contact Info**: Password manager + printed copy

### Secure Storage Locations
- [ ] Safe deposit box (bank)
- [ ] Home safe (fireproof, water-resistant)
- [ ] Attorney's office (legal documents)
- [ ] Password manager (emergency access configured)
- [ ] Trusted family member (with appropriate safeguards)

### Access Control
- **Who Has Access**: [List people and what they can access]
- **Access Method**: [How they access - password manager, physical keys, etc.]
- **Revocation**: [How access is revoked if needed]

## Challenge Phase Notes

### Recommendations That Survived Challenges
- [Recommendation]: [Why challenges didn't invalidate it]

### Recommendations Modified Based on Challenges
- [Original Recommendation]:
  - **Challenge**: [Counter-argument]
  - **Modification**: [How it was changed]
  - **Result**: [Modified recommendation]

### Recommendations Removed Based on Challenges
- [Removed Recommendation]:
  - **Challenge**: [Counter-argument]
  - **Reason**: [Why it was removed]

### Ongoing Concerns
- [Concern]: [Why it couldn't be fully resolved]
- [Monitoring needed]: [What to watch for]
```

## Quality Gate

### Pass Criteria
- [ ] All recommendations include impact and effort ratings
- [ ] All recommendations include framework basis
- [ ] Challenge phase documented with ≥3 counter-arguments per recommendation
- [ ] Dependencies documented for all recommendations
- [ ] Implementation sequence provided
- [ ] Storage and update cadence recommendations included
- [ ] Special situations addressed (if applicable)

### Challenge Phase Validation
- [ ] At least 3 counter-arguments generated per recommendation
- [ ] Counter-arguments assessed for validity
- [ ] Revisions documented when challenges are valid
- [ ] Rebuttals documented when challenges are invalid
- [ ] At least one recommendation was modified or removed based on challenges

## Integration Notes

This sub-skill:
- **Receives from**: sub-requirements-gatherer (user context, resources)
- **Receives from**: sub-compliance-check (compliance gaps)
- **Receives from**: sub-risk-screener (risk findings)
- **Feeds into**: Main harness final synthesis

## Sources & Evidence

**Prioritization Frameworks**
- Impact × Effort matrix (standard project management)
- Eisenhower Matrix (urgent vs. important)
- MoSCoW method (Must/Should/Could/Won't)

**Security Frameworks**
- NIST Cybersecurity Framework
- OWASP risk assessment
- Industry best practices for credential management

**Estate Planning Best Practices**
- American Bar Association guidance
- State bar association recommendations
- Professional estate planning standards

## Performance Targets
- Recommendation generation: < 2 minutes
- Challenge phase: < 1 minute per recommendation
- Prioritization: < 30 seconds
- Total roadmap generation: < 5 minutes for typical case

## Testing

Test scenarios in `tests/test-scenarios.md`:
- Scenario 1: Happy path roadmap generation
- Scenario 4: Challenge phase revision
- Scenario 5: Roadmap-only request
