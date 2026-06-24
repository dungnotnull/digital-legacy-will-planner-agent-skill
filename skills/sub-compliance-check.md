---
name: sub-compliance-check
description: (digital-legacy-will-planner) Check RUFADAA/local succession law and platform ToS before recommending any transfer method. MANDATORY legal gate with comprehensive jurisdiction analysis and platform-specific validation.
---

# Sub-skill: Compliance Check

## Purpose
Validate all recommendations and outputs against applicable laws (especially RUFADAA), regulations, and platform Terms of Service. This is a MANDATORY legal gate — the main harness may not emit output until this check passes.

## When the Harness Calls This
- Stage 2 of the main workflow (Framework selection and validation)
- Stage 5 (COMPLIANCE GATE) — runs before final output emission
- Any time a transfer method or recommendation is proposed

## Inputs

### From Previous Stages
- **Digital Asset Profile**: From sub-requirements-gatherer
- **Proposed Recommendations**: From sub-improvement-roadmap
- **Risk Assessment**: From sub-risk-screener
- **Jurisdiction**: State/country from requirements gathering

### Required Context
- **Applicable Laws**: RUFADAA status, local succession laws, international regulations
- **Platform Policies**: Current ToS for all platforms involved
- **Asset Types**: Categories of digital assets for compliance mapping
- **Transfer Methods**: Proposed access and transfer mechanisms

## Procedure

### Phase 1: Jurisdiction Analysis

#### 1.1 Identify Applicable Jurisdictions

**Primary Jurisdiction**
- User's state of residence (for RUFADAA)
- Country of domicile (for international laws)

**Secondary Jurisdictions**
- Where assets are located (e.g., servers, company HQ)
- Where beneficiaries reside (international transfer considerations)
- Where fiduciaries have authority

#### 1.2 RUFADAA Compliance Check

For US residents, analyze RUFADAA adoption status:

**RUFADAA Adopted States**
- Check if state has adopted RUFADAA (most states have as of 2024)
- If adopted: Fiduciary can access digital assets per terms
- If not adopted: May rely on UFADAA (2014) or common law

**RUFADAA Five-Factor Test**
For each proposed access method, verify:

1. **ToS Allowance**: Does the platform's Terms of Service allow fiduciary access?
   - If ToS explicitly prohibits: Access may be blocked
   - If ToS is silent: RUFADAA allows access with proper documentation

2. **Infield Tool Available**: Does the platform provide a legacy/access tool?
   - Google Inactive Account Manager
   - Apple Legacy Contact
   - Facebook Legacy Contact/Memorialization
   - If yes: Must use this tool first before RUFADAA pathway

3. **User Consent**: Did the user consent to disclosure via the infield tool?
   - User must have configured the tool before death/incapacity
   - If not configured: May fall back to RUFADAA with court order

4. **Valid Legal Document**: Does the fiduciary have proper documentation?
   - Will, trust, or power of attorney
   - Court order appointing fiduciary
   - Documentation must specifically authorize digital asset access

5. **Scope Limitation**: Is the request limited to assets covered by the document?
   - Fiduciary can only access assets they're authorized to manage
   - Cannot exceed scope of legal authority

#### 1.3 International Compliance

**GDPR (EU)**
- Cross-border data transfer restrictions
- Right to be forgotten considerations
- Data minimization principles
- Consent requirements for post-mortem data

**CCPA (California)**
- Consumer privacy rights
- Data deletion requirements
- Business purpose limitations

**Other International Laws**
- UK GDPR variations
- Canadian PIPEDA
- Australian Privacy Act
- Japanese APPI

### Phase 2: Platform Policy Validation

#### 2.1 Platform-Specific Compliance

For each platform in the asset inventory, verify current policies:

**Google (Inactive Account Manager)**
- [ ] Tool configured by user before death/incapacity?
- [ ] Designated contact aware of their role?
- [ ] Timeout period appropriate (3-18 months)?
- [ ] Data sharing scope matches user intent?

**Apple (Legacy Contact)**
- [ ] Legacy contact designated?
- [ ] Contact has access code/key?
- [ ] Contact aware of their role?
- [ ] Device passcode accessible?

**Meta (Facebook/Instagram)**
- [ ] Legacy contact configured?
- [ ] Memorialization vs. account deletion preference set?
- [ ] Contact aware of their role?
- [ ] Platform-specific restrictions understood?

**Twitter/X**
- [ ] Limited legacy options — account may only be deactivated
- [ ] Understanding that full transfer is not currently supported

**Financial Institutions**
- [ ] Beneficiary designations on file (POD, TOD)?
- [ ] Transfer on Death vs. court probate process?
- [ ] Institution-specific digital access policies?

**Cryptocurrency Exchanges**
- [ ] Exchange-specific inheritance policies?
- [ ] KYC/AML requirements for beneficiaries?
- [ ] Private key control vs. custodial arrangements?

**Password Managers**
- [ ] Emergency access configured?
- [ ] Designated emergency contact verified?
- [ ] Waiting period appropriate?
- [ ] Contact technical sophistication adequate?

#### 2.2 Terms of Service Analysis

For each platform, check:

**Prohibited Activities**
- Credential sharing (universally prohibited)
- Automated access (botting, scraping)
- Account transfer/sale (explicitly prohibited)

**Allowed Activities**
- Designated legacy contact tools
- Fiduciary access with proper documentation
- Power of attorney exercise

**Grey Areas**
- Family sharing arrangements
- Joint account provisions
- Business succession scenarios

### Phase 3: Professional Responsibility Check

#### 3.1 Legal Advice Boundaries

**Disclaimer Requirements**
- This is educational information, not legal advice
- Consult qualified attorney for specific situations
- Laws vary by jurisdiction and change over time
- Platform policies change without notice

**Red Flags Requiring Attorney Referral**
- Complex international asset holdings
- Business digital assets with significant value
- Contested estate situations
- Minor beneficiaries with special needs
- Tax implications of transfer methods
- Crypto assets with complex ownership structures

#### 3.2 Ethical Considerations

**Beneficiary Interests**
- Are recommendations in beneficiaries' best interests?
- Are conflicts of interest disclosed?
- Are unrealistic expectations managed?

**User Privacy**
- Is sensitive information handled appropriately?
- Are temporary storage practices secure?
- Is data minimization applied?

### Phase 4: Blocking Issues Identification

#### 4.1 Critical Blocking Issues

These MUST be resolved before output can proceed:

1. **ToS Violations**
   - Any recommendation that violates platform Terms of Service
   - Direct credential sharing recommendations
   - Automated access methods prohibited by platform

2. **Legal Non-Compliance**
   - Violation of RUFADAA five-factor test
   - Violation of international data transfer laws
   - Unauthorized practice of law (providing specific legal advice)

3. **Security Risks**
   - Recommendations that create single points of failure
   - Unsafe credential storage methods
   - Recommendations that expose credentials to probate

4. **Professional Responsibility**
   - Providing legal advice without qualification
   - Unrealistic promises about platform compliance
   - Failure to recommend professional review when needed

#### 4.2 Warnings (Non-Blocking)

These should be flagged but don't block output:

1. **Platform Policy Changes**
   - Platform policies change frequently
   - User should verify current policies before acting

2. **Jurisdictional Complexity**
   - Multi-jurisdiction situations may need specialized expertise
   - International transfers have additional complexity

3. **Tax Implications**
   - Digital asset transfers may have tax consequences
   - Professional tax advice may be needed

### Phase 5: Required Disclaimers Generation

Generate appropriate disclaimers based on the analysis:

**Standard Disclaimer**
```
This analysis provides educational information only and is not legal, financial,
or tax advice. Laws vary by jurisdiction and change frequently. Platform policies
change without notice. You should consult with a qualified attorney, financial
advisor, or tax professional before implementing any digital legacy plan.
```

**Jurisdiction-Specific Disclaimer** (if applicable)
```
This analysis is based on the laws of [Jurisdiction]. If you reside in or have
assets in other jurisdictions, additional legal requirements may apply.
```

**Platform-Specific Disclaimer** (if applicable)
```
Platform policies referenced in this analysis are current as of [Date]. Platforms
may change their policies at any time. Verify current policies before taking action.
```

**Professional Referral Disclaimer** (if complex issues identified)
```
This situation involves [Complex Issue]. We recommend consulting with a qualified
[Professional Type] for guidance specific to your circumstances.
```

## Outputs

### Compliance Report Format

```markdown
## Compliance Status: PASS | FAIL | PASS WITH WARNINGS

### Applicable Jurisdictions
- **Primary**: [State/Country] - [RUFADAA Status]
- **Secondary**: [List other jurisdictions if applicable]

### Frameworks Applied
- RUFADAA (Revised Uniform Fiduciary Access to Digital Assets Act)
- [State] Succession Law
- Platform Terms of Service: [List platforms]
- [Other applicable frameworks]

### Platform Compliance Analysis

#### [Platform Name]
- **Policy Status**: [Compliant / Partially Compliant / Non-Compliant]
- **Infield Tool Available**: [Yes/No] - [Tool Name if applicable]
- **ToS Restrictions**: [List any restrictions]
- **Recommended Method**: [Specific method that complies]
- **Warnings**: [Any warnings]

[Repeat for each platform]

### Blocking Issues (if any)
1. [Issue] - [Framework violated] - [Required remediation]
2. [Issue] - [Framework violated] - [Required remediation]

### Warnings (non-blocking)
1. [Warning] - [Why it's a warning] - [Recommended action]

### Required Disclaimers
- [Disclaimer 1]
- [Disclaimer 2]
- [Disclaimer 3]

### Professional Referrals Recommended
- [ ] Legal Counsel - [Reason]
- [ ] Tax Advisor - [Reason]
- [ ] Financial Planner - [Reason]
- [ ] Technical Specialist - [Reason]
```

## Quality Gate

### PASS Criteria
Output may proceed ONLY when:

- [ ] No blocking issues identified
- [ ] All recommendations comply with applicable Terms of Service
- [ ] RUFADAA five-factor test satisfied (if applicable)
- [ ] Required disclaimers included
- [ ] Professional referrals made when appropriate
- [ ] Jurisdiction-specific requirements addressed

### FAIL Criteria
Output is BLOCKED when ANY:

- [ ] Blocking issue identified
- [ ] ToS violation present
- [ ] Legal non-compliance detected
- [ ] Security risk too severe
- [ ] Professional responsibility boundary crossed

### PASS WITH WARNINGS Criteria
Output may proceed when:

- [ ] No blocking issues BUT
- [ ] Warnings exist that user should be aware of
- [ ] Professional referrals recommended but not required
- [ ] Platform policy uncertainties exist

## Error Handling

### Invalid Jurisdiction
- If jurisdiction cannot be determined → Ask user to clarify
- If jurisdiction has no digital asset laws → Note in warnings

### Platform Policy Unknown
- If policy cannot be found → Recommend direct contact with platform
- If policy is ambiguous → Choose conservative interpretation

### Conflicting Laws
- If laws conflict → Flag for professional legal review
- If international conflict → Recommend attorney with international expertise

## Integration Notes

This sub-skill:
- **Receives from**: sub-requirements-gatherer (jurisdiction, assets)
- **Receives from**: sub-improvement-roadmap (proposed recommendations)
- **Blocks**: Main harness final output until PASS
- **Feeds into**: All recommendations must pass this gate

## Sources & Evidence

**RUFADAA Sources**
- Uniform Law Commission: https://www.uniformlaws.org/committees/community-home?CommunityKey=4e91fe53-1b8c-4c9c-b7f8-9f38cb14bc73
- State-by-state adoption status (check current listing)

**Platform Policy Sources**
- Google Inactive Account Manager: https://support.google.com/accounts/answer/3033408
- Apple Legacy Contact: https://support.apple.com/guide/iphone/assign-a-legacy-contact-iphcb98a7278/ios
- Meta Legacy: https://www.facebook.com/help/150113727017210
- [Other platforms as applicable]

**Legal Frameworks**
- NIST SP 800-63 Digital Identity Guidelines
- State Probate Codes (for non-RUFADAA states)
- International privacy laws (GDPR, CCPA, etc.)

## Performance Targets
- Compliance check: < 2 minutes for typical case
- Platform policy verification: < 30 seconds per platform
- Jurisdiction analysis: < 1 minute per jurisdiction

## Testing

Test scenarios in `tests/test-scenarios.md`:
- Scenario 6: Compliance gate block
- Scenario 1: Happy path compliance validation
