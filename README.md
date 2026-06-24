# Digital Legacy / Digital Will Planner

**Idea #85** · **Cluster**: `legal-compliance` · **Tagline**: Digital Legacy / Digital Will Planner

A production-grade Claude Skill that helps individuals inventory and lawfully transfer digital assets and accounts. Research-first harness that scores against RUFADAA (digital-asset access law, US) and 5+ named frameworks, then returns a prioritized improvement roadmap.

## Problem Solved

People die with inaccessible crypto, locked accounts, and lost data. This skill builds a digital-legacy plan, scores security and completeness, and flags jurisdiction-specific legal requirements.

## Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/digital-legacy-will-planner.git
cd digital-legacy-will-planner

# Install dependencies (if using the Python tools)
pip install -r requirements.txt

# Run tests to verify installation
python tests/test_runner.py
```

### Basic Usage

**As a Claude Skill:**
```
User: "Evaluate my digital legacy plan"

The skill will run the complete harness:
1. Collect your digital asset inventory
2. Check RUFADAA and platform compliance
3. Research current laws and policies
4. Score across 6 dimensions
5. Generate prioritized roadmap
```

**Example Requests:**
- "Evaluate my digital legacy plan" (Full evaluation)
- "What should I fix first?" (Roadmap only)
- "Is this plan legally compliant?" (Compliance check)
- "What happens to my Bitcoin when I die?" (Educational)

## Features

### Comprehensive Asset Inventory
- **Financial Accounts**: Banking, investments, digital-only banks
- **Cryptocurrency**: Wallets, exchanges, private keys
- **Social Media**: All major platforms
- **Cloud Storage**: Google Drive, Dropbox, iCloud, etc.
- **Intellectual Property**: Domains, websites, creative works
- **Subscription Services**: Streaming, software, professional
- **Mobile & Devices**: Smartphones, tablets, smart home

### Framework-Grounded Scoring

Six dimensions scored 0-5 with explicit framework justification:

1. **Asset-inventory completeness** - Coverage of asset types
2. **Access & credential security** - Password management and 2FA
3. **Legal validity & jurisdiction fit** - RUFADAA compliance
4. **Beneficiary clarity** - Clear designations and allocations
5. **Platform-policy compliance** - Adherence to platform tools
6. **Recoverability & resilience** - Backup and redundancy

### Mandatory Compliance Gate

All recommendations must pass:
- RUFADAA (Revised Uniform Fiduciary Access to Digital Assets Act)
- Platform Terms of Service
- Local succession law
- Professional responsibility boundaries

**Output is BLOCKED if compliance check fails.**

### Challenge Phase

Every recommendation is stress-tested with ≥3 counter-arguments:
- What could go wrong?
- Will it actually work when needed?
- Does it introduce new vulnerabilities?
- Is it compliant with ToS and law?
- Is it practical for the user's situation?

### Prioritized Roadmap

Recommendations ranked by **Impact × Effort**:
- **Quick Wins** (HIGH Impact, LOW Effort) - Do first
- **Strategic Items** (HIGH Impact, HIGH Effort) - Plan for second phase
- **Fill-In Items** (LOW Impact, LOW Effort) - Do when convenient
- **Deprioritized** (LOW Impact, HIGH Effort) - Usually skipped

## Documentation

### Core Documentation
- **[README.md](README.md)** - This file (overview and quick start)
- **[PROJECT-detail.md](PROJECT-detail.md)** - Full technical specification
- **[PROJECT-DEVELOPMENT-PHASE-TRACKING.md](PROJECT-DEVELOPMENT-PHASE-TRACKING.md)** - Development progress tracking

### Skill Documentation
- **[skills/main.md](skills/main.md)** - Main harness with complete workflow
- **[skills/sub-requirements-gatherer.md](skills/sub-requirements-gatherer.md)** - Asset inventory and beneficiary mapping
- **[skills/sub-compliance-check.md](skills/sub-compliance-check.md)** - RUFADAA and platform compliance validation
- **[skills/sub-risk-screener.md](skills/sub-risk-screener.md)** - Security and risk assessment
- **[skills/sub-improvement-roadmap.md](skills/sub-improvement-roadmap.md)** - Prioritized recommendation generation

### Shared Resources
- **[skills/shared/cluster-shared-sub-skills.md](skills/shared/cluster-shared-sub-skills.md)** - Shared sub-skills for legal-compliance cluster
- **[skills/shared/INTEGRATION-GUIDE.md](skills/shared/INTEGRATION-GUIDE.md)** - Cross-skill integration guide

### Knowledge Base
- **[SECOND-KNOWLEDGE-BRAIN.md](SECOND-KNOWLEDGE-BRAIN.md)** - Self-improving knowledge base
- **[tools/knowledge_updater.py](tools/knowledge_updater.py)** - Knowledge base update tool

### Testing
- **[tests/test-scenarios.md](tests/test-scenarios.md)** - Test scenarios and specifications
- **[tests/test_runner.py](tests/test_runner.py)** - Comprehensive test suite
- **[tests/README.md](tests/README.md)** - Test suite documentation

### Additional Documentation
- **[docs/LOGGING.md](docs/LOGGING.md)** - Logging and monitoring framework

## Architecture

```
USER INPUT
   |
   v
[Stage 0] Request Classification
   |
   v
[Stage 1] sub-requirements-gatherer → Asset inventory + beneficiary mapping
   |
   v
[Stage 2] sub-compliance-check → Framework selection + initial compliance
   |
   v
[Stage 3] RESEARCH (WebSearch/WebFetch) → Evidence pack
   |
   v
[Stage 4] sub-risk-screener → 6-dimension scoring + vulnerability analysis
   |
   v
[Stage 5] sub-improvement-roadmap → Challenge phase + recommendations
   |
   v
[Stage 6] COMPLIANCE GATE (sub-compliance-check) → BLOCK until PASS
   |
   v
[Stage 7] Synthesize Deliverable → Final report with roadmap
```

## Quality Standards

### All Stages Must Pass Quality Gates
- Evidence-backed claims (or labeled fallback)
- Framework-grounded analysis
- Challenge phase with ≥3 counter-arguments per recommendation
- Compliance gate (PASS before output)
- Impact × Effort prioritization

### Professional Responsibility
- Not legal, financial, or tax advice
- Recommend professional consultation when appropriate
- Respect platform Terms of Service
- Maintain jurisdictional awareness

### Security First
- Never recommend direct credential sharing
- Identify single points of failure
- Apply NIST security standards
- Challenge security assumptions

## Development

### Project Status
- ✅ **Phase 0**: Research & Skill Architecture
- ✅ **Phase 1**: Core Sub-Skills (4 sub-skills implemented)
- ✅ **Phase 2**: Main Harness + Quality Gates
- ✅ **Phase 3**: SECOND-KNOWLEDGE-BRAIN Pipeline
- ✅ **Phase 4**: Testing & Validation
- ✅ **Phase 5**: Integration & Cross-Skill Wiring

### Running Tests

```bash
# Run all test scenarios
python tests/test_runner.py

# Run with detailed output
python tests/test_runner.py --verbose

# Generate test reports
python tests/test_runner.py --reports
```

### Updating Knowledge Base

```bash
# Run the knowledge updater
python tools/knowledge_updater.py

# Schedule weekly updates (cron)
0 2 * * 0 cd /path/to/project && python tools/knowledge_updater.py
```

## Contributing

### Development Workflow
1. Check `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` for current status
2. Review `PROJECT-detail.md` for technical specifications
3. Implement changes following existing patterns
4. Run test suite to verify changes
5. Update documentation as needed
6. Submit pull request with description

### Code Standards
- Follow existing code style and structure
- Document all functions and classes
- Include error handling and logging
- Test new functionality
- Update relevant documentation

### Quality Checklists
- [ ] All tests pass
- [ ] Documentation updated
- [ ] Error handling implemented
- [ ] Logging added where appropriate
- [ ] Backward compatibility maintained

## Performance Benchmarks

**Typical Case** (complete evaluation):
- Total execution: 15-20 minutes
- Stage 0-1: 5-10 minutes (intake and scoping)
- Stage 2-3: 2-3 minutes (framework selection and research)
- Stage 4: 2-3 minutes (scoring and analysis)
- Stage 5: 2-3 minutes (challenge phase)
- Stage 6: <1 minute (compliance gate)
- Stage 7: <1 minute (synthesis)

## Platform Compatibility

- **Claude Code**: Full support
- **Claude API**: Compatible with appropriate tools
- **Python 3.8+**: Required for testing and knowledge updates
- **Cross-Platform**: Works on Windows, macOS, Linux

## Security and Privacy

### Data Handling
- No persistent storage of user data
- Sensitive information not logged
- Research queries anonymized
- Local-first architecture

### Compliance
- RUFADAA compliant recommendations
- Platform ToS compliant
- Privacy-aware design
- Professional responsibility maintained

## License

[Specify your license here]

## Acknowledgments

- **Uniform Law Commission**: RUFADAA framework
- **NIST**: Digital identity and security guidelines
- **Platform Providers**: Legacy contact and access tools
- **Legal and Security Community**: Best practices and frameworks

## Support

### Documentation
- Start with `PROJECT-detail.md` for technical details
- Review skill-specific documentation in `skills/`
- Check test scenarios in `tests/test-scenarios.md`

### Issues
- Report bugs via issue tracker
- Include detailed reproduction steps
- Provide log output if available
- Specify environment and versions

### Professional Help
- For legal advice: Consult qualified attorney
- For financial advice: Consult qualified advisor
- For technical implementation: Consider IT professional

## Disclaimer

**This skill provides educational analysis only and is not a substitute for a qualified professional (legal, financial, or tax as applicable). Always consult a licensed expert before acting. Laws vary by jurisdiction and platform policies change frequently.**

## Citation

If you use this skill in research or production, please cite:

```
Digital Legacy / Digital Will Planner (idea #85)
Cluster: legal-compliance
Version: [version]
Repository: [URL]
```

---

**Version**: 1.0.0
**Last Updated**: 2024-06-24
**Status**: Production-Ready
