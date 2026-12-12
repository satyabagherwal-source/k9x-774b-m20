# Candidate Directive: [CD-491A] Factory Failure Root-Cause Preservation Across Dynamic Plugin Loaders

<!-- PROVENANCE_START
{
  "source_repository": "apache/pinot",
  "source_url": "https://github.com/apache/pinot",
  "source_version": "d5df0951",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T11:31:44.446Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-pinot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/pinot](https://github.com/apache/pinot) (Revision: `d5df0951`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T11:31:44.446Z`  
> **Learning ID**: `learn-github-apache-pinot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:31:44.445Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797075104445",
    "title": "Factory Failure Root-Cause Preservation Across Dynamic Plugin Loaders",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/pinot",
    "source_uri": "https://github.com/apache/pinot",
    "source_version": "HEAD",
    "content_hash": "99107a07b4a37d61b782b060ac146c4d142dbeeb6d88c63bca09f45f2b9d70eb"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:31:44.445Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "03c063693347c31b19ef7337838f51c2504b63fef9dcd22bd53ab1d26d9887ed"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
