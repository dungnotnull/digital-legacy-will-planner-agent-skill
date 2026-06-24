---
name: sub-requirements-gatherer
description: (digital-legacy-will-planner) Inventory accounts, devices, crypto and data with beneficiary intentions. Production-grade implementation with comprehensive categorization and validation.
---

# Sub-skill: Requirements Gatherer

## Purpose
Comprehensively inventory digital assets, accounts, devices, and data with clear beneficiary intentions and succession planning. This sub-skill ensures complete context collection before any analysis or scoring occurs.

## When the Harness Calls This
Stage 1 of the `digital-legacy-will-planner` main workflow — "Intake & scoping".

## Inputs

### Primary Input
- **User Request**: Free-form description of what they want to plan or evaluate
- **Existing Documentation**: Will, trust, letter of wishes, or existing digital asset inventory
- **Jurisdiction**: State/country governing their estate (critical for RUFADAA application)

### Context Variables
- Available time for planning
- Complexity of digital estate
- Technical sophistication of user and beneficiaries
- Urgency (health status, life changes)

## Procedure

### Phase 1: Asset Category Inventory

Systematically collect assets across these categories:

#### 1. Financial Accounts
- **Bank Accounts**: Checking, savings, money market, CDs
- **Investment Accounts**: Brokerage, 401(k), IRA, Roth accounts
- **Digital-Only Banks**: Chime, Revolut, Wealthfront, Betterment
- **Payment Platforms**: PayPal, Venmo, Cash App, Zelle
- **Cryptocurrency Exchanges**: Coinbase, Kraken, Binance, Gemini

#### 2. Cryptocurrency & Blockchain Assets
- **Hardware Wallets**: Ledger, Trezor, KeepKey locations and seed phrases
- **Software Wallets**: Exodus, MetaMask, Trust Wallet, Electrum
- **Exchange Accounts**: Exchange name, account type, 2FA method
- **Specific Holdings**: Bitcoin, Ethereum, NFTs, DeFi positions
- **Private Keys**: Location and storage method for critical keys

#### 3. Social Media & Communications
- **Email Accounts**: Gmail, Outlook, Yahoo, ProtonMail, custom domain
- **Social Networks**: Facebook, Twitter/X, LinkedIn, Instagram, TikTok
- **Messaging Apps**: WhatsApp, Signal, Telegram, iMessage, Discord
- **Video Conferencing**: Zoom, Teams, Meet, WebEx accounts
- **Forums & Communities**: Reddit, specialized forums, community platforms

#### 4. Cloud Storage & Documents
- **Google Drive**: Files, folders, shared documents
- **Dropbox**: Personal and business accounts
- **iCloud**: Photos, documents, device backups
- **OneDrive**: Microsoft account integration
- **Amazon Photos / Prime Photos**
- **Box, pCloud, Sync, etc.**

#### 5. Intellectual Property
- **Domain Names**: Registrars, renewal dates, revenue-generating domains
- **Websites**: Hosting accounts, CMS access, SSL certificates
- **Creative Works**: Copyrights, published works, creative projects
- **Patents/Trademarks**: Application status, maintenance fees
- **Social Media Handles**: Brand accounts, influencer accounts
- **Gaming Assets**: Steam, PlayStation, Xbox accounts with value

#### 6. Subscription Services
- **Streaming**: Netflix, Hulu, Disney+, Spotify, Apple Music
- **Software**: Adobe Creative Cloud, Microsoft 365, specialized tools
- **Professional Services**: GitHub, Stack Overflow, professional networks
- **News & Information**: Newspapers, magazines, research services

#### 7. Mobile & Devices
- **Smartphones**: iPhone (Apple ID), Android (Google account)
- **Tablets**: iPad, Android tablets, e-readers
- **Computers**: Mac, Windows, Linux machines with credentials
- **Smart Home**: Ring, Nest, smart home hubs
- **Wearables**: Apple Watch, Fitbit, smart glasses

### Phase 2: Beneficiary & Intent Mapping

For each asset category, collect:

#### Beneficiary Designation
- **Primary Beneficiary**: Who should inherit or manage these assets
- **Contingent Beneficiary**: Backup if primary cannot or will not serve
- **Specific Bequests**: Particular assets to particular people
- **Charitable Bequests**: Donations to organizations

#### Access Intentions
- **Full Transfer**: Complete ownership transfer
- **Limited Access**: Access for specific purposes (e.g., close accounts)
- **Management Only**: Manage ongoing assets (e.g., for minor beneficiaries)
- **Deletion**: Accounts and data to be deleted, not transferred
- **Memorialization**: Social accounts to be memorialized, not transferred

#### Timing Considerations
- **Immediate Access**: Assets needed urgently (financial accounts)
- **Delayed Access**: Assets that can wait (photo archives, entertainment)
- **Ongoing Management**: Assets requiring continued management (domains, businesses)
- **Event-Triggered**: Access upon specific events (minor reaching age of majority)

### Phase 3: Legal & Instrument Inventory

#### Existing Legal Instruments
- **Last Will and Testament**: Does it mention digital assets?
- **Revocable Living Trust**: Are digital assets funded into the trust?
- **Durable Power of Attorney**: Does agent have digital asset authority?
- **Digital Asset Addendum**: Specific provisions for digital assets
- **Letter of Wishes**: Non-binding guidance for digital asset handling

#### Jurisdiction Analysis
- **Primary Residence**: State/country of primary domicile
- **Asset Locations**: Jurisdictions where assets are located
- **RUFADAA Status**: Has the state adopted RUFADAA?
- **International Considerations**: Cross-border legal issues
- **Community Property vs. Common Law**: Asset ownership regime

### Phase 4: Security & Access Methods

#### Current Credential Management
- **Password Manager**: 1Password, Bitwarden, LastPass, Dashlane
- **Browser Storage**: Chrome, Edge, Safari password managers
- **Physical Records**: Written passwords, security notebooks
- **No System**: Passwords memorized or reset when needed
- **Mixed Approach**: Combination of methods

#### Emergency Access Configuration
- **Password Manager Emergency Access**: Configured? Designated contact?
- **Apple Legacy Contact**: Designated? Contact aware?
- **Google Inactive Account Manager**: Configured? Timeout settings?
- **Two-Factor Authentication (2FA)**: Methods, backup codes location
- **Recovery Keys**: Location and security of recovery keys

#### Security Practices Assessment
- **Unique Passwords**: Percentage of accounts with unique passwords
- **2FA Coverage**: Percentage of accounts with 2FA enabled
- **Security Questions**: Are they memorable by beneficiaries?
- **Device Encryption**: Full disk encryption status and key storage
- **Backups**: Do backups exist? Are they accessible to beneficiaries?

### Phase 5: Gap Analysis & Clarification

#### Critical Missing Information

If any of these are missing, ask targeted questions:

1. **No Beneficiary Designation**
   - "Who should inherit your digital assets if you pass away?"
   - "Who should manage your digital assets if you become incapacitated?"
   - "Are there any specific assets you want to go to particular people?"

2. **No Legal Instruments**
   - "Do you have a will or trust that mentions digital assets?"
   - "Does your power of attorney authorize digital asset management?"
   - "Have you appointed a digital fiduciary?"

3. **Incomplete Asset Inventory**
   - "What cryptocurrency wallets or exchanges do you use?"
   - "Do you have any domain names or websites?"
   - "What email accounts should beneficiaries access?"
   - "Are there any valuable gaming or social media accounts?"

4. **Unclear Jurisdiction**
   - "What state/country is your primary residence?"
   - "Are any assets located in other jurisdictions?"
   - "Have you moved recently and not updated legal documents?"

5. **No Emergency Access**
   - "How would your beneficiaries access your passwords?"
   - "Do you have emergency access configured for your password manager?"
   - "Where are your 2FA backup codes stored?"

#### Completeness Threshold

Proceed to analysis when:
- All major asset categories are inventoried
- At least primary beneficiaries are designated
- Jurisdiction is identified
- Legal instrument status is known
- Credential management approach is documented

## Outputs

### Structured Profile (Markdown Format)

```markdown
# Digital Legacy Profile

## Asset Inventory

### Financial Accounts
- [Type]: [Institution] - [Account Type] - [Beneficiary] - [Approx. Value if known]

### Cryptocurrency & Blockchain
- [Wallet/Exchange]: [Type] - [Location/Platform] - [Holdings if known] - [Access Method]

### Social Media & Communications
- [Platform]: [Username/Account ID] - [Beneficiary Intent] - [Access Method]

### Cloud Storage & Documents
- [Service]: [Account] - [Content Type] - [Beneficiary Intent]

### Intellectual Property
- [Type]: [Description] - [Revenue/Value if known] - [Beneficiary]

### Subscription Services
- [Service]: [Account] - [Purpose] - [Cancel or Transfer?]

### Mobile & Devices
- [Device Type]: [Device] - [Accounts Linked] - [Access Method]

## Beneficiary Designations

### Primary Beneficiary
- Name: [Name]
- Relationship: [Relationship]
- Contact: [Email/Phone]
- Technical Capability: [High/Medium/Low]

### Contingent Beneficiary
- Name: [Name]
- Relationship: [Relationship]
- Contact: [Email/Phone]
- Technical Capability: [High/Medium/Low]

### Specific Bequests
- [Asset]: To [Beneficiary] for [Purpose]

## Legal Instruments

### Existing Instruments
- [ ] Will - [Mentions/Does Not Mention] digital assets
- [ ] Trust - [Funded/Not Funded] with digital assets
- [ ] Power of Attorney - [Includes/Does Not Include] digital asset authority
- [ ] Digital Asset Addendum - [Exists/Does Not Exist]

### Jurisdiction
- Primary Residence: [State/Country]
- RUFADAA Adopted: [Yes/No/Partially]
- International Assets: [List jurisdictions]

## Security & Access

### Credential Management
- Password Manager: [Service/None]
- Emergency Access: [Configured/Not Configured]
- 2FA Coverage: [Percentage]% of accounts
- Backup Codes Location: [Location/None]

### Security Practices
- Unique Passwords: [Estimated Percentage]%
- Device Encryption: [Yes/No/Partial]
- Backup Strategy: [Description]

## Critical Gaps Identified
- [Gap 1]: [Impact on planning]
- [Gap 2]: [Impact on planning]
```

## Quality Gate

### Pass Criteria
- [ ] All major asset categories addressed (financial, crypto, social, cloud, IP)
- [ ] At least primary beneficiary designated
- [ ] Jurisdiction identified with RUFADAA status
- [ ] Legal instrument status documented
- [ ] Credential management approach described
- [ ] Missing information clearly flagged

### Edge Cases

#### Overwhelming Asset Volume
If user has 50+ accounts, prioritize:
1. Financial and crypto assets (highest value/risk)
2. Primary communication channels (email)
3. Business-critical accounts
4. Social media with sentimental value
5. Entertainment subscriptions (lowest priority)

#### Technical Sophistication Mismatch
If beneficiaries are less technically sophisticated:
- Document procedures for technical assistance
- Consider professional fiduciary involvement
- Simplify where possible (consolidate accounts)
- Provide detailed step-by-step instructions

#### International Complexity
If assets span multiple jurisdictions:
- Flag for professional legal review
- Note conflicting laws
- Identify priority jurisdiction for primary planning
- Document cross-border complications

## Integration Notes

This sub-skill feeds into:
- **sub-compliance-check**: Provides jurisdiction and instrument data for compliance validation
- **sub-risk-screener**: Provides asset inventory and security practices for risk assessment
- **sub-improvement-roadmap**: Provides gaps and issues for roadmap prioritization

## Error Handling

### Invalid Input
- Non-coherent user descriptions → Ask specific clarifying questions
- Inconsistent beneficiary designations → Flag for resolution
- Impossible scenarios (e.g., "I want to delete my accounts but also have beneficiaries access them") → Explain conflict and ask for clarification

### Service Degradation
- If WebSearch unavailable → Use SECOND-KNOWLEDGE-BRAIN.md for jurisdiction and framework information
- If analysis tools unavailable → Still collect inventory, note that scoring may be delayed

## Sources & Evidence

- RUFADAA state adoption status: Check current Uniform Law Commission listing
- Platform legacy tool availability: WebSearch current platform documentation
- Jurisdiction-specific requirements: Local bar association guidance
- Best practices: NIST SP 800-63, estate planning bar guidelines

## Performance Targets
- Collection phase: 5-10 minutes for typical case
- Gap identification: < 20 clarifying questions maximum
- Completeness threshold: 80% of asset value should be inventoried before proceeding
