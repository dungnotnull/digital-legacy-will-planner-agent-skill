# Logging and Monitoring Framework — Digital Legacy / Digital Will Planner

Production-grade logging, monitoring, and debugging capabilities for the `digital-legacy-will-planner` skill.

## Overview

This framework provides comprehensive logging across all stages of the harness, enabling debugging, performance monitoring, and quality assurance.

## Logging Architecture

### Log Levels

**CRITICAL** (50): System-level failures that prevent execution
- Fatal errors that stop harness execution
- Service unavailability (all research sources down)
- Data corruption or loss

**ERROR** (40): Stage-level failures that prevent stage completion
- Quality gate failures
- Blocking compliance issues
- Invalid inputs that prevent progression
- Sub-skill execution failures

**WARNING** (30): Issues that don't block execution but require attention
- Missing information (not blocking)
- Platform policy uncertainties
- Fallback mode activation
- Scoring anomalies

**INFO** (20): Normal execution flow
- Stage progression
- Key decisions and justifications
- Framework applications
- Compliance gate results

**DEBUG** (10): Detailed execution information
- Input/output data structures
- Scoring calculations
- Evidence grading details
- Challenge phase counter-arguments

### Log Format

**Standard Log Entry:**
```
[2024-06-24 14:30:45] [INFO] [Stage 1] [sub-requirements-gatherer] Asset inventory complete: 23 assets across 6 categories
```

**Error Log Entry:**
```
[2024-06-24 14:35:12] [ERROR] [Stage 6] [sub-compliance-check] Compliance gate failed: ToS violation - Direct credential sharing prohibited
```

**Performance Log Entry:**
```
[2024-06-24 14:40:00] [INFO] [Performance] Total execution time: 18.3s (Stage breakdown: 1=8.2s, 2=2.1s, 3=1.8s, 4=3.4s, 5=1.9s, 6=0.4s, 7=0.5s)
```

## Stage-Specific Logging

### Stage 0: Request Classification

**INFO** logs:
- Request type identified
- Execution plan selected
- User intent classification

**DEBUG** logs:
- Raw user input
- Classification confidence scores
- Alternative execution paths considered

### Stage 1: Intake & Scoping

**INFO** logs:
- Number of assets identified per category
- Beneficiary designation status
- Jurisdiction identified
- Missing information flagged

**WARNING** logs:
- Asset categories with gaps
- Ambiguous beneficiary designations
- Unclear jurisdiction

**ERROR** logs:
- Insufficient information to proceed
- User unresponsive to clarification requests

**DEBUG** logs:
- Complete asset inventory
- Beneficiary mapping details
- Legal instrument status

### Stage 2: Framework Selection

**INFO** logs:
- Frameworks selected (with count)
- RUFADAA adoption status
- Platform ToS compliance check initiated

**WARNING** logs:
- Uncertain RUFADAA status
- Platform policy ambiguities
- International jurisdiction complexities

**ERROR** logs:
- Blocking compliance issues identified
- ToS violations that prevent execution

**DEBUG** logs:
- Framework selection reasoning
- ToS analysis details
- Compliance check results

### Stage 3: Research

**INFO** logs:
- Search queries executed
- Number of sources found
- Evidence grading summary

**WARNING** logs:
- Limited source availability
- Low-quality evidence sources
- Fallback mode activation

**ERROR** logs:
- Research tools completely unavailable
- No credible sources found

**DEBUG** logs:
- All sources with full metadata
- Evidence grading details
- Search result rankings

### Stage 4: Scoring

**INFO** logs:
- Dimension scores (summary)
- Overall risk level
- Number of vulnerabilities identified

**WARNING** logs:
- Low scores on critical dimensions
- Scoring inconsistencies
- Uncertain risk assessments

**ERROR** logs:
- Unable to score dimension
- Contradictory scoring patterns

**DEBUG** logs:
- Detailed scoring calculations
- Evidence citations per dimension
- Vulnerability analysis details

### Stage 5: Challenge Phase

**INFO** logs:
- Number of recommendations generated
- Number of counter-arguments generated
- Number of recommendations modified/removed

**WARNING** logs:
- High challenge success rate (may indicate weak recommendations)
- All recommendations challenged successfully

**ERROR** logs:
- Challenge phase failed to identify issues
- Unable to generate counter-arguments

**DEBUG** logs:
- All counter-arguments with validity assessment
- Revision reasoning for each change
- Challenge phase statistics

### Stage 6: Compliance Gate

**INFO** logs:
- Compliance gate status (PASS/FAIL)
- Required disclaimers generated
- Professional referrals recommended

**ERROR** logs:
- Compliance gate failed
- Blocking issues present

**DEBUG** logs:
- Detailed compliance analysis
- ToS check results per platform
- Disclaimer generation details

### Stage 7: Synthesis

**INFO** logs:
- Report generation initiated
- All sections verified complete
- Final quality gates passed

**ERROR** logs:
- Report generation failed
- Incomplete sections detected
- Quality gate failures

**DEBUG** logs:
- Section-by-section completion
- Quality gate verification results
- Final report structure

## Performance Monitoring

### Metrics to Track

**Execution Time** (per stage):
- Target times vs. actual times
- Stage completion percentages
- Bottleneck identification

**Quality Metrics**:
- Quality gate pass rates
- Challenge phase effectiveness
- Compliance pass/fail rates
- Scoring consistency

**User Satisfaction**:
- Request completion rates
- Clarification question counts
- Fallback mode frequency

### Performance Benchmarks

**Expected Performance** (typical case):
- Stage 0-1: 5-10 minutes (intake and scoping)
- Stage 2-3: 2-3 minutes (framework selection and research)
- Stage 4: 2-3 minutes (scoring and analysis)
- Stage 5: 2-3 minutes (challenge phase)
- Stage 6: <1 minute (compliance gate)
- Stage 7: <1 minute (synthesis)
- **Total**: 15-20 minutes

**Performance Alerts**:
- WARNING if stage takes >2x target time
- ERROR if stage takes >3x target time
- CRITICAL if total execution >60 minutes

### Logging Format for Performance

```python
# Stage completion
logger.info(f"[Stage {stage_number}] completed in {duration:.2f}s (target: {target}s)")

# Overall performance
logger.info(f"[Performance] Total execution: {total_time:.2f}s - breakdown: {stage_breakdown}")

# Performance alert
if duration > target * 3:
    logger.error(f"[Performance] Stage {stage_number} exceeded 3x target time: {duration:.2f}s vs {target}s")
```

## Error Tracking

### Error Categories

**Input Errors**:
- Missing required information
- Invalid data formats
- Ambiguous user input

**Process Errors**:
- Sub-skill execution failures
- Quality gate failures
- Compliance violations

**System Errors**:
- Service unavailability
- Data corruption
- Resource exhaustion

**Integration Errors**:
- Research tool failures
- Platform policy access failures
- Knowledge base access failures

### Error Handling in Logs

**Standard Error Format:**
```python
try:
    # risky operation
    result = perform_operation()
except SpecificError as e:
    logger.error(f"[Stage {stage}] [operation] {error_type}: {error_message}")
    logger.debug(f"[Stage {stage}] [operation] Error details: {error_details}")
    # handle error appropriately
```

**Error Recovery Logging:**
```python
# Attempt recovery
logger.info(f"[Stage {stage}] [operation] Attempting recovery: {recovery_method}")
if recovery_successful:
    logger.info(f"[Stage {stage}] [operation] Recovery successful")
else:
    logger.error(f"[Stage {stage}] [operation] Recovery failed, escalating")
```

## Debugging Support

### Debug Mode Activation

Enable debug logging for detailed troubleshooting:

```python
# Set debug level
logging.getLogger('digital-legacy-planner').setLevel(logging.DEBUG)

# Or use environment variable
# export DEBUG_MODE=1
```

### Debug Session Information

**Debug Logs Include**:
- Complete input/output data structures
- Scoring calculation details
- Evidence grading process
- Challenge phase counter-arguments
- Compliance check details
- Quality gate verification

**Debug Session Commands**:
```bash
# Run with debug logging
python -m digital_legacy_planner --debug

# Generate debug report
python -m digital_legacy_planner --debug-report

# Validate harness integrity
python -m digital_legacy_planner --validate
```

## Log Storage and Rotation

### Log File Locations

**Production Logs**: `logs/production.log`
- INFO level and above
- Rotated daily, retained 30 days

**Debug Logs**: `logs/debug.log`
- All levels including DEBUG
- Rotated daily, retained 7 days

**Error Logs**: `logs/errors.log`
- ERROR and CRITICAL only
- Rotated daily, retained 90 days

### Log Rotation

**Daily Rotation**:
- Logs rotated at midnight
- Compressed after rotation
- Deleted after retention period

**Size-Based Rotation** (additional):
- Rotate if log file exceeds 100MB
- Prevents disk space issues

## Log Analysis

### Automated Analysis

**Daily Reports**:
- Execution count and success rate
- Common errors and frequencies
- Performance metrics summary
- Quality gate pass rates

**Weekly Reports**:
- Error trend analysis
- Performance degradation detection
- Platform policy change impacts
- Knowledge base update effectiveness

**Monthly Reports**:
- Comprehensive error analysis
- Performance optimization opportunities
- Quality improvement recommendations
- User satisfaction metrics

### Log Queries

**Common Queries**:
```bash
# Find all compliance gate failures
grep "Compliance gate failed" logs/production.log

# Find slow stage executions
grep "Performance" logs/production.log | grep "exceeded"

# Find quality gate failures
grep "Quality gate failed" logs/production.log

# Find fallback mode activations
grep "fallback" logs/production.log
```

## Monitoring Dashboards

### Key Performance Indicators (KPIs)

**Execution Metrics**:
- Total executions (daily/weekly/monthly)
- Success rate (compliance gate passes)
- Average execution time
- Stage completion rates

**Quality Metrics**:
- Dimension score averages
- Challenge revision rates
- Vulnerability identification rates
- Compliance pass rates

**User Experience Metrics**:
- Clarification question counts
- Fallback mode frequency
- Professional referral rates
- Report completion rates

### Alert Thresholds

**WARNING Alerts**:
- Success rate < 90%
- Average execution time > 25 minutes
- Fallback mode frequency > 20%
- Any quality gate fail rate > 10%

**ERROR Alerts**:
- Success rate < 75%
- Average execution time > 40 minutes
- Any stage failure rate > 25%
- Compliance gate fail rate > 15%

**CRITICAL Alerts**:
- Success rate < 50%
- System completely unavailable
- Data corruption detected
- Security breach detected

## Integration with Monitoring Systems

### External Monitoring

**Prometheus Integration**:
```python
# Export metrics for Prometheus
from prometheus_client import Counter, Histogram

execution_counter = Counter('harness_executions_total', 'Total harness executions')
execution_duration = Histogram('harness_execution_seconds', 'Harness execution duration')

# Use in harness
execution_counter.inc()
execution_duration.observe(total_time)
```

**Health Check Endpoint**:
```python
@app.route('/health')
def health_check():
    return {
        'status': 'healthy',
        'last_execution': last_execution_time,
        'execution_count': execution_count,
        'error_rate': calculate_error_rate()
    }
```

## Log Privacy and Security

### Sensitive Information Handling

**Never Log**:
- Complete passwords or credentials
- Full account numbers
- Personal identification numbers
- Complete asset values
- Private keys or seeds

**Sanitize Before Logging**:
- Replace passwords with `[REDACTED]`
- Replace account numbers with `[ACCOUNT_NUMBER]`
- Replace PII with `[PERSONAL_INFO]`
- Replace asset values with `[VALUE]`

**Example**:
```python
# Bad - logs sensitive information
logger.info(f"Password: {user_password}")

# Good - sanitizes sensitive information
logger.info(f"Password: {'*' * len(user_password)}")
```

### Access Control

**Log File Permissions**:
- Production logs: 640 (owner read/write, group read)
- Debug logs: 600 (owner only)
- Error logs: 640 (owner read/write, group read)

**Log Access Audit**:
- Log all log access attempts
- Alert on unauthorized access attempts
- Regular access reviews

## Troubleshooting Guide

### Common Issues

**Issue**: Harness execution unusually slow
**Debug Steps**:
1. Check performance logs for slow stages
2. Verify research tool response times
3. Check for resource constraints
4. Review recent changes for performance impact

**Issue**: High compliance gate failure rate
**Debug Steps**:
1. Review compliance check logs
2. Identify common blocking issues
3. Verify platform policy data currency
4. Check for scoring anomalies

**Issue**: Quality gates failing unexpectedly
**Debug Steps**:
1. Review quality gate verification logs
2. Check for data structure changes
3. Verify sub-skill outputs
4. Test with known good inputs

## Maintenance

**Regular Tasks**:
- Review log retention policies
- Update monitoring dashboards
- Refine alert thresholds
- Optimize log queries

**Performance Optimization**:
- Identify and address bottlenecks
- Optimize logging overhead
- Refine log levels
- Improve log analysis queries

**Security**:
- Review logged information for sensitivity
- Update sanitization rules
- Audit log access
- Review retention policies

## References

- **Python Logging**: https://docs.python.org/3/library/logging.html
- **Prometheus Monitoring**: https://prometheus.io/docs/guides/go-application/
- **Log Rotation**: https://docs.python.org/3/library/logging.handlers.html
