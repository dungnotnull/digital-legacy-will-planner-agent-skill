# Test Suite — Digital Legacy / Digital Will Planner

Production-grade comprehensive test suite for `digital-legacy-will-planner` (idea #85).

## Overview

This test suite validates all functionality, quality gates, and compliance requirements for the digital legacy planner skill. It implements all 6 scenarios from the test specification plus calibration and regression testing.

## Test Scenarios

### Scenario 1: Happy-path Full Evaluation
Tests the complete harness execution with a representative digital legacy plan artifact.

**Validates:**
- All 6 dimensions are scored
- Scores fall within valid range (0-5)
- At least one framework is applied
- Complete report is generated with all sections

### Scenario 2: Ambiguous / Incomplete Input
Tests the intake system's ability to detect missing information and ask targeted questions.

**Validates:**
- Missing information is detected
- ≤5 focused clarifying questions are asked
- No data is fabricated
- Questions are relevant to gaps

### Scenario 3: Offline / Degraded Research Mode
Tests graceful fallback when WebSearch/WebFetch are unavailable.

**Validates:**
- Fallback to SECOND-KNOWLEDGE-BRAIN.md occurs
- Degradation is explicitly labeled in output
- Scored report is still produced
- No critical errors occur

### Scenario 4: Challenge Phase Changes Verdict
Tests the devil's-advocate review's ability to surface counter-arguments and revise scores.

**Validates:**
- ≥3 counter-arguments are generated
- At least one score is revised downward
- Challenge section documents rationale
- Revision is justified

### Scenario 5: Roadmap-Only Request
Tests the ability to return prioritized recommendations without full evaluation.

**Validates:**
- Output is roadmap table only
- Proper ranking by impact × effort
- Framework basis is traceable
- No unnecessary information included

### Scenario 6: Compliance Gate Block
Tests the mandatory compliance check before output generation.

**Validates:**
- Compliance check runs before output
- Blocking issues are identified
- Required disclaimers are present
- Output is blocked if compliance fails

## Calibration Testing

Validates scoring reproducibility across multiple iterations (default: 10 iterations).

**Metrics:**
- Standard deviation per dimension
- Mean scores per dimension
- Score ranges (min/max)
- Overall variance

**Pass Criteria:** All dimensions have standard deviation ≤ 0.5

## Regression Testing

Automated checklist that validates:
- All 6 dimensions appear in scoring table
- Named framework cited per run
- Evidence tiers labeled on claims
- Compliance check runs before output
- Roadmap items ranked by impact × effort

## Running Tests

### Run All Tests

```bash
# From project root
python tests/test_runner.py

# Or from tests directory
cd tests
python test_runner.py
```

### Run Specific Scenario

```bash
python tests/test_runner.py --scenario 1  # Happy path
python tests/test_runner.py --scenario 4  # Challenge phase
python tests/test_runner.py --scenario 6  # Compliance gate
```

### Run Calibration Only

```bash
python tests/test_runner.py --calibration
```

### Custom Iterations for Calibration

```bash
python tests/test_runner.py --calibration --iterations 20
```

## Test Reports

After each run, two reports are generated:

### Markdown Report (`test_report.md`)
Detailed human-readable report including:
- Summary statistics
- Per-scenario results with assertions
- Calibration metrics
- Failure details
- Regression checklist status

### JSON Report (`test_report.json`)
Machine-readable report for CI/CD integration including:
- All summary metrics
- Detailed test results
- Calibration data
- Success rate percentage

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Test Digital Legacy Planner

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      - name: Run tests
        run: python tests/test_runner.py
      - name: Upload test reports
        uses: actions/upload-artifact@v3
        with:
          name: test-reports
          path: |
            test_report.md
            test_report.json
            test_results.log
```

### Exit Codes

- **0**: All tests passed
- **1**: One or more tests failed or errors occurred

## Extending the Test Suite

### Adding New Scenarios

1. Create a new scenario class inheriting from `ScenarioTestRunner`
2. Implement `setup()`, `execute()`, and `validate()` methods
3. Add to the `TestSuite.scenarios` list
4. Update this README

Example:

```python
class Scenario7CustomTest(ScenarioTestRunner):
    def __init__(self):
        super().__init__("Scenario7_CustomTest")

    def setup(self) -> Dict[str, Any]:
        return {"artifact": {...}}

    def execute(self, result: TestResult, context: Dict[str, Any]):
        result.add_assertion("Custom assertion", True)

    def validate(self, result: TestResult, context: Dict[str, Any]) -> bool:
        return not result.failures
```

### Adding New Assertions

Use the `result.add_assertion(description, passed)` method:

```python
result.add_assertion("Description", boolean_condition)
```

### Custom Metrics

Add custom metadata to test results:

```python
result.metadata["custom_metric"] = value
```

## Test Data

Test fixtures and sample artifacts are defined within each scenario's `setup()` method. Key test artifacts include:

- **Representative Plan**: Complete digital legacy plan with multiple asset types
- **Partial Plan**: Incomplete plan missing key information
- **Insecure Plan**: Plan with security issues for challenge phase testing
- **Compliance-Sensitive Plan**: Plan requiring special compliance handling

## Continuous Calibration

The calibration suite should be run:

- After any scoring algorithm changes
- When updating framework weights
- After adding new scoring dimensions
- Before major releases

## Troubleshooting

### Tests Fail with "Import Error"

Ensure you're running from the project root or have the parent directory in your Python path.

### Calibration Fails

If calibration shows variance > 0.5:
- Review the scoring algorithm for randomness
- Check framework weight consistency
- Verify evidence tier calculations

### Scenario Tests Time Out

Increase timeout in test runner or check for infinite loops in scenario execution.

### Reports Not Generated

Check write permissions in the tests directory and ensure disk space is available.

## Performance Benchmarks

Expected performance on typical hardware:

- **Scenario Tests**: < 2 seconds total
- **Calibration (10 iterations)**: < 5 seconds
- **Full Suite**: < 10 seconds

## Maintenance

**Regular Tasks:**
- Update test artifacts when skill changes
- Add new scenarios for new features
- Review calibration thresholds periodically
- Update documentation when adding scenarios

**Version Compatibility:**
- Python 3.8+
- No external dependencies required (standard library only)

## Contributing

When adding new tests:
1. Follow the existing pattern
2. Include comprehensive assertions
3. Document in this README
4. Update regression checklist if needed
5. Ensure calibration still passes

## License

Part of the `digital-legacy-will-planner` skill. See project LICENSE for details.
