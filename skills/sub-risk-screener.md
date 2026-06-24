---
name: sub-risk-screener
description: (digital-legacy-will-planner) Assess credential-exposure and single-point-of-failure risks in the plan. Production-grade implementation with comprehensive threat modeling and security analysis.
---

# Sub-skill: Risk Screener

## Purpose
Comprehensively assess security risks, vulnerabilities, and single points of failure in digital legacy plans. This sub-score applies threat modeling, security best practices (NIST, OWASP), and cryptographic principles to identify and quantify risks.

## When the Harness Calls This
Stage 4 of the `digital-legacy-will-planner` main workflow — "Scoring / analysis".

## Inputs

### From Previous Stages
- **Digital Asset Profile**: From sub-requirements-gatherer
- **Asset Inventory**: Complete list of digital assets and accounts
- **Credential Management**: How credentials are stored and accessed
- **Proposed Transfer Methods**: Planned access mechanisms for beneficiaries

### Security Context
- **Technical Sophistication**: Of user and beneficiaries
- **Threat Model**: Attackers and threat sources
- **Asset Value**: Financial and sentimental value of assets
- **Compliance Requirements**: Security standards that must be met

## Procedure

### Phase 1: Credential Exposure Analysis

#### 1.1 Direct Credential Exposure Risks

**Risk Indicators:**
- Credentials written in will (becomes public record)
- Credentials stored in plain text documents
- Credentials shared via email or messaging
- Credentials recorded in unsafe locations (cloud notes, phone notes)
- Emergency access mechanisms that expose full credentials

**Scoring Framework (0-5):**

| Score | Criteria | Examples |
|-------|----------|----------|
| 5 | No credential exposure; all access via proper delegation | Hardware security modules, threshold cryptography |
| 4 | Minimal exposure; emergency access to strong safes | Emergency access to password manager with 2FA |
| 3 | Some exposure; but encrypted or access-controlled | Encrypted vault with known encryption key |
| 2 | Significant exposure; credentials in multiple locations | Passwords in safe deposit box with will |
| 1 | Severe exposure; credentials accessible to many | Passwords shared with multiple family members |
| 0 | Critical exposure; credentials essentially public | Passwords in will, stored in plain text on device |

#### 1.2 Credential Storage Security

**Assess Storage Methods:**

**Password Managers (Low Risk)**
- 1Password, Bitwarden, LastPass with emergency access
- Properly configured with strong master password
- 2FA enabled on account
- Emergency access configured appropriately

**Hardware Security Modules (Lowest Risk)**
- Hardware security modules (HSMs)
- Hardware wallets for cryptocurrency
- Smart cards with key storage

**Physical Storage (Medium Risk)**
- Written passwords in safe deposit box
- Encrypted USB drives in secure location
- Paper records in fireproof safe

**Digital Storage (High Risk)**
- Plain text in cloud storage (Google Drive, Dropbox)
- Notes on phone or computer
- Email to self or others
- Browser password managers (synced to cloud)

**No System (Highest Risk)**
- Passwords memorized (lost upon death)
- No centralized credential management
- Reset procedures that may fail

### Phase 2: Single Point of Failure Analysis

#### 2.1 Custodial SPOF

**Risk Indicators:**
- Only one person knows access methods
- Only one copy of critical credentials
- Only one person designated as emergency contact
- Only one method for accessing credentials
- Dependencies on single service or platform

**Scoring Framework (0-5):**

| Score | Criteria | Examples |
|-------|----------|----------|
| 5 | Multiple redundant access methods; no SPOFs | Threshold cryptography, multiple independent emergency contacts |
| 4 | Good redundancy; backup access methods | Multiple emergency contacts, credential copies in separate locations |
| 3 | Adequate redundancy; some backup | One backup emergency contact, one backup credential copy |
| 2 | Limited redundancy; some SPOFs | Only one emergency contact, credentials in one location |
| 1 | Significant SPOFs; fragile system | Sole custodian, single credential storage location |
| 0 | Critical SPOFs; will likely fail | Only person with knowledge is the user |

#### 2.2 Platform Dependency SPOF

**Assess Platform Dependencies:**

**Single Platform Dependencies**
- Relying solely on one password manager
- All assets on one cloud platform
- All crypto on one exchange
- Critical documents only on one service

**Mitigation Strategies:**
- Redundant password manager access
- Distributed cryptocurrency storage
- Multiple cloud storage providers
- Local backups of cloud data
- Platform-agnostic access methods

### Phase 3: Access Control Risks

#### 3.1 Overly Broad Access Grants

**Risk Indicators:**
- Emergency contacts have access to everything
- No differentiation between asset types
- No time-based access restrictions
- No revocation mechanisms
- No auditing of access events

**Scoring Framework (0-5):**

| Score | Criteria | Examples |
|-------|----------|----------|
| 5 | Granular access controls; principle of least privilege | Separate access for financial vs. social accounts |
| 4 | Good access segmentation; some restrictions | Financial accounts separate from other assets |
| 3 | Basic access controls; some broad grants | Emergency contact can access most but not all |
| 2 | Minimal access control; overly broad grants | Emergency contact has access to everything |
| 1 | Poor access control; no restrictions | Anyone with password can access everything |
| 0 | No access control; completely open | Credentials shared freely without restriction |

#### 3.2 Authentication Mechanisms

**Assess Authentication Strength:**

**Strong Authentication**
- Hardware security keys (YubiKey)
- Biometric authentication (when appropriate)
- Time-based OTP (TOTP)
- Strong unique passwords with password manager

**Weak Authentication**
- Memorized passwords
- Security questions (easily discoverable)
- SMS-based 2FA (SIM hijacking risk)
- Reused passwords across sites

**No Authentication**
- Default passwords
- No passwords on accounts
- Publicly accessible information

### Phase 4: Operational Security Risks

#### 4.1 Untested Procedures

**Risk Indicators:**
- Emergency access never tested
- Beneficiaries unaware of procedures
- No documentation of procedures
- Complex procedures without guidance
- No contingency planning

**Scoring Framework (0-5):**

| Score | Criteria | Examples |
|-------|----------|----------|
| 5 | Fully tested and documented procedures | Regular testing, beneficiaries trained, detailed documentation |
| 4 | Well-documented; some testing | Good documentation, beneficiaries aware, occasional testing |
| 3 | Documented; beneficiaries aware | Procedures written, beneficiaries know they're designated |
| 2 | Minimal documentation; untested | Basic procedures written, never tested |
| 1 | Poor documentation; beneficiaries unaware | Vague instructions, beneficiaries not informed |
| 0 | No procedures; will likely fail | Nothing documented, beneficiaries don't know what to do |

#### 4.2 Complexity and Fragility

**Assess Procedure Complexity:**

**Simple Procedures** (Low Risk)
- Emergency access to password manager
- Direct platform legacy tools
- Clear step-by-step instructions
- Minimal technical steps required

**Moderate Procedures** (Medium Risk)
- Multiple steps but well-documented
- Some technical knowledge required
- Some external dependencies

**Complex Procedures** (High Risk)
- Many interdependent steps
- High technical knowledge required
- Multiple external dependencies
- Cryptographic operations required

### Phase 5: Platform-Specific Risks

#### 5.1 Financial Account Risks

**Risk Factors:**
- Joint account complications
- Transfer on Death (TOD) registration gaps
- Beneficiary designation errors
- Probate requirements
- Institution-specific policies

#### 5.2 Cryptocurrency Risks

**Risk Factors:**
- Private key loss (common)
- Exchange insolvency
- Wallet inaccessibility
- Seed phrase storage issues
- Tax reporting complications

#### 5.3 Social Media Risks

**Risk Factors:**
- Memorialization limitations
- Content deletion vs. preservation
- Account deletion policies
- Legacy contact restrictions
- Privacy setting complications

### Phase 6: Compliance and Legal Risks

#### 6.1 ToS Violation Risks

**Risk Indicators:**
- Recommendations that violate platform ToS
- Unauthorized access methods
- Credential sharing arrangements
- Automated access violations

#### 6.2 Jurisdictional Risks

**Risk Indicators:**
- Multi-jurisdiction assets
- Conflicting laws
- International data transfer issues
- Unclear legal authority

## Outputs

### Risk Assessment Report Format

```markdown
## Risk Assessment Report

### Overall Risk Level: LOW | MEDIUM | HIGH | CRITICAL

### Dimension Scores

#### 1. Credential Exposure Risk: X.X/5
**Score Justification**: [Detailed explanation based on storage methods, exposure vectors]

**Specific Vulnerabilities:**
- [Vulnerability 1] - [Severity] - [Potential impact]
- [Vulnerability 2] - [Severity] - [Potential impact]

**Mitigation Recommendations:**
- [Recommendation 1] - [Framework basis]
- [Recommendation 2] - [Framework basis]

#### 2. Single Point of Failure Risk: X.X/5
**Score Justification**: [Detailed explanation based on redundancy and dependencies]

**Identified SPOFs:**
- [SPOF 1] - [What would fail] - [Probability]
- [SPOF 2] - [What would fail] - [Probability]

**Redundancy Recommendations:**
- [Recommendation 1] - [Framework basis]
- [Recommendation 2] - [Framework basis]

#### 3. Access Control Risk: X.X/5
**Score Justification**: [Detailed explanation based on access grants and authentication]

**Access Control Issues:**
- [Issue 1] - [Why it's a problem] - [Potential abuse]
- [Issue 2] - [Why it's a problem] - [Potential abuse]

**Access Control Improvements:**
- [Recommendation 1] - [Framework basis]
- [Recommendation 2] - [Framework basis]

#### 4. Operational Security Risk: X.X/5
**Score Justification**: [Detailed explanation based on procedures and testing]

**Procedural Issues:**
- [Issue 1] - [Why it's a problem] - [Failure probability]
- [Issue 2] - [Why it's a problem] - [Failure probability]

**Procedure Improvements:**
- [Recommendation 1] - [Framework basis]
- [Recommendation 2] - [Framework basis]

#### 5. Platform-Specific Risks
**Financial Accounts**: [Specific risks and recommendations]
**Cryptocurrency**: [Specific risks and recommendations]
**Social Media**: [Specific risks and recommendations]
**Cloud Storage**: [Specific risks and recommendations]

#### 6. Compliance Risk: X.X/5
**Score Justification**: [Detailed explanation based on ToS and legal compliance]

**Compliance Issues:**
- [Issue 1] - [Framework violated] - [Remediation]
- [Issue 2] - [Framework violated] - [Remediation]

### Priority Risk Mitigations

#### Critical (Address Immediately)
1. [Risk] - [Impact] - [Mitigation]

#### High (Address Soon)
1. [Risk] - [Impact] - [Mitigation]

#### Medium (Address When Possible)
1. [Risk] - [Impact] - [Mitigation]

#### Low (Address When Convenient)
1. [Risk] - [Impact] - [Mitigation]
```

## Quality Gate

### Pass Criteria
- [ ] All 6 risk dimensions scored (0-5)
- [ ] Each score includes justification
- [ ] Specific vulnerabilities identified where applicable
- [ ] Mitigation recommendations provided
- [ ] Framework basis cited for recommendations
- [ ] Priority assessment included

### Edge Cases

#### Overwhelming Risk
If overall risk is CRITICAL:
- Flag for immediate attention
- Recommend pausing plan implementation
- Suggest professional security consultation
- Highlight most critical risks first

#### Zero Risk (Rare)
If minimal risks identified:
- Verify assessment completeness
- Check for overlooked threats
- Document why risk is low
- Recommend periodic reassessment

## Integration Notes

This sub-skill:
- **Receives from**: sub-requirements-gatherer (asset inventory, security practices)
- **Feeds into**: sub-improvement-roadmap (risk-based recommendations)
- **Uses**: SECOND-KNOWLEDGE-BRAIN.md for threat patterns and best practices

## Sources & Evidence

**Security Frameworks**
- NIST Cybersecurity Framework (CSF)
- NIST SP 800-63 Digital Identity Guidelines
- OWASP Risk Rating Methodology
- CVSS Scoring System (adapted for digital legacy)

**Cryptographic Best Practices**
- NIST SP 800-57 Key Management
- RFC recommendations for cryptographic algorithms
- Hardware security module best practices

**Platform Security**
- Platform security documentation
- Password manager security whitepapers
- Cryptocurrency wallet security guides

## Performance Targets
- Risk assessment: < 3 minutes for typical case
- Each dimension: < 30 seconds to score
- Vulnerability identification: < 1 minute

## Testing

Test scenarios in `tests/test-scenarios.md`:
- Scenario 1: Happy path risk assessment
- Scenario 4: Challenge phase risk revision
