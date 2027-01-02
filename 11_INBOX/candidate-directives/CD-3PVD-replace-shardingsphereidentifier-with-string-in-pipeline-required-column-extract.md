# Candidate Directive: [CD-3PVD] Replace ShardingSphereIdentifier with String in Pipeline required column extract

<!-- PROVENANCE_START
{
  "source_repository": "apache-shardingsphere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T10:56:25.086Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-shardingsphere-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-shardingsphere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T10:56:25.086Z`  
> **Learning ID**: `LEARN-EVO-apache-shardingsphere-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `data-pipeline/core/src/main/java/org/apache/shardingsphere/data/pipeline/core/importer/ImporterConfiguration.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/shardingsphere. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f417978c`: Replace ShardingSphereIdentifier with String in Pipeline required column extraction and table name validation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `data-pipeline/core/src/main/java/org/apache/shardingsphere/data/pipeline/core/importer/ImporterConfiguration.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import com.cedarsoftware.util.CaseInsensitiveMap;
import org.apache.shardingsphere.infra.annotation.HighFrequencyInvocation;
    private final Map<String, Collection<String>> tableAndRequiredColumnsMap;
    public ImporterConfiguration(final PipelineDataSourceConfiguration dataSourceConfig, final Map<String, Collection<String>> tableAndRequiredColumnsMap,
                                 final TableAndSchemaNameMapper tableAndSchemaNameMapper, final int batchSize, final JobRateLimitAlgorithm rateLimitAlgorithm, final int retryTimes,
                                 final int concurrency) {
        this.dataSourceConfig = dataSourceConfig;
        this.tableAndRequiredColumnsMap = tableAndRequiredColumnsMap instanceof CaseInsensitiveMap ? tableAndRequiredColumnsMap : new CaseInsensitiveMap<>(tableAndRequiredColumnsMap);
        this.tableAndSchemaNameMapper = tableAndSchemaNameMapper;
        this.batchSize = batchSize;
        this.rateLimitAlgorithm = rateLimitAlgorithm;
        this.retryTimes = retryTimes;
        this.concurrency = concurrency;
    }
    
    @HighFrequencyInvocation
        return tableAndRequiredColumnsMap.getOrDefault(logicTableName, Collections.emptyList())
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
import lombok.RequiredArgsConstructor;
import org.apache.shardingsphere.infra.metadata.identifier.ShardingSphereIdentifier;
@RequiredArgsConstructor
    private final Map<ShardingSphereIdentifier, Collection<String>> tableAndRequiredColumnsMap;
        return tableAndRequiredColumnsMap.getOrDefault(new ShardingSphereIdentifier(logicTableName), Collections.emptyList());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f417978c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T10:56:25.271Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798887385270",
    "title": "Replace ShardingSphereIdentifier with String in Pipeline required column extract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-shardingsphere-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7a52306efe236fb88286b92a58bea7e3142adfdfe7b0806f15ace3dfe9d19cd9"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-02T10:56:25.271Z"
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
  "auth_token": "f663827cf2017b3d26151ea89aef30300c446af5cb4c8ad8a7d4eb81155b7d89"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
