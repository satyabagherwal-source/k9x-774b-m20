# Candidate Directive: [CD-7M0R] Factory Failure Root-Cause Preservation Across Dynamic Plugin Loaders

<!-- PROVENANCE_START
{
  "source_repository": "apache-pinot-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T11:34:21.040Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-pinot-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-pinot-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T11:34:21.040Z`  
> **Learning ID**: `LEARN-EVO-apache-pinot-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Dynamic plugin loaders, Service Provider Interfaces (SPI), and stream consumer reflection factories MUST preserve the original cause chain (`ClassNotFoundException`, `NoSuchMethodError`, `LinkageError`) when wrapping or catching reflection initialization exceptions. They MUST NOT swallow the cause or return generic errors with `null` message strings.

**WHY**:
Dynamic plugin architectures (e.g., Pinot pluggable stream ingestors: Kafka, Kinesis, Pulsar) load consumer classes at runtime based on configuration strings (`stream.kafka.consumer.factory.class.name`). If a table configuration requests an unsupported or missing version (e.g., Kafka 4.0 plugin on an engine only packaging Kafka 3.0), swallowing the `ClassNotFoundException` results in HTTP 500 response bodies with `{"error": null}`. Site Reliability Engineers and automated agents cannot determine whether the cluster has network failures, invalid credentials, or missing classpath JARs.

**WHEN TO APPLY**:
All plugin loading, dynamic factory instantiation, reflection harnesses, and SPI registry lookups.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
public static StreamConsumerFactory createStreamConsumerFactory(StreamConfig streamConfig) {
  String factoryName = streamConfig.getConsumerFactoryClassName();
  try {
    Class<?> factoryClass = PluginManager.get().loadClass(factoryName);
    StreamConsumerFactory factory = (StreamConsumerFactory) factoryClass.getDeclaredConstructor().newInstance();
    factory.init(streamConfig);
    return factory;
  } catch (ClassNotFoundException e) {
    throw new InvalidTableConfigException(String.format(
        "Stream consumer factory class '%s' not found for table '%s', topic '%s'. Ensure the corresponding plugin JAR is deployed.",
        factoryName, streamConfig.getTableNameWithType(), streamConfig.getTopicName()), e);
  } catch (Exception e) {
    throw new RuntimeException(String.format(
        "Failed to instantiate stream consumer factory '%s' for table '%s': %s",
        factoryName, streamConfig.getTableNameWithType(), e.getMessage()), e);
  }
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Swallowing root causes into generic null messages
try {
  return (StreamConsumerFactory) Class.forName(factoryName).newInstance();
} catch (Exception e) {
  LOGGER.error("Failed to load factory");
  return null; // OR throw new RuntimeException(); -> Yields HTTP 500 {"error": null}
}
```

**VERIFICATION METHOD**:
Unit/Integration test that triggers a nonexistent factory class name and verifies the exception type and message containment:
```java
assertThatThrownBy(() -> factoryRegistry.get("non.existent.Factory"))
    .isInstanceOf(InvalidTableConfigException.class)
    .hasMessageContaining("Stream consumer factory class 'non.existent.Factory' not found")
    .hasCauseInstanceOf(ClassNotFoundException.class);
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:34:21.243Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797075261243",
    "title": "Factory Failure Root-Cause Preservation Across Dynamic Plugin Loaders",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-pinot-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ec2b7b5a19ef0e44421a3c891675fc4cf34a0a59fcdd2cb4d1427177528c7116"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-12T11:34:21.243Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "a3c960502b08d1dc60f8df387dcd7fe92c1c62ef0bfae2dae339bd87ae07730e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
