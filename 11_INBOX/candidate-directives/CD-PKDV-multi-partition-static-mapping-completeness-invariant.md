# Candidate Directive: [CD-PKDV] Multi-Partition Static Mapping Completeness Invariant

<!-- PROVENANCE_START
{
  "source_repository": "aws-aws-cdk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:37:19.790Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aws-aws-cdk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws-aws-cdk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:37:19.790Z`  
> **Learning ID**: `LEARN-EVO-aws-aws-cdk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Every static CloudFormation mapping (`Fn::FindInMap`) keyed by `{ "Ref": "AWS::Partition" }` MUST contain an exhaustive dictionary entry for EVERY active partition supported by the cloud provider, including isolated and sovereign regions (e.g., `aws`, `aws-cn`, `aws-us-gov`, `aws-iso`, `aws-isob`, `aws-eusc`). Code paths MUST NOT assume partitions are limited to commercial and China regions.

**WHY**:
Deploying a stack containing a non-exhaustive `AWS::Partition` mapping in an unlisted partition (such as the European Sovereign Cloud `aws-eusc` or GovCloud) results in immediate CloudFormation template failure (`Template error: Unable to get mapping for MapName::<partition>::key`) prior to resource provisioning.

**WHEN TO APPLY**:
Whenever generating CloudFormation mappings, Route53 Alias targets, hosted zone ID lookup maps, or regional service endpoint lookups across multi-partition environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Safe exhaustive partition map definition
const cloudFrontPartitionHostedZoneIdMap: Record<string, { zoneId: string }> = {
  'aws': { zoneId: 'Z2FDTNDATAQYW2' },
  'aws-cn': { zoneId: 'Z3RFFRIM2A3IF5' },
  'aws-us-gov': { zoneId: 'Z31GFT0UA1I2HV' },
  'aws-eusc': { zoneId: 'Z02010231DDS20FNRTLEC' }, // AWS European Sovereign Cloud
};

const cfnMap = new CfnMapping(this, 'AWSCloudFrontPartitionHostedZoneIdMap', {
  mapping: cloudFrontPartitionHostedZoneIdMap,
});
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Incomplete partition lookup mapping
const cloudFrontPartitionHostedZoneIdMap = {
  'aws': { zoneId: 'Z2FDTNDATAQYW2' },
  'aws-cn': { zoneId: 'Z3RFFRIM2A3IF5' },
  // Missing aws-eusc, aws-us-gov causes unrecoverable deployment crash in target regions
};
```

**VERIFICATION METHOD**:
Execute parameterized partition validation across all known partition literals:
```typescript
test('partition mapping includes all recognized AWS partitions', () => {
  const supportedPartitions = ['aws', 'aws-cn', 'aws-us-gov', 'aws-eusc'];
  for (const partition of supportedPartitions) {
    expect(cloudFrontPartitionHostedZoneIdMap[partition]).toBeDefined();
    expect(cloudFrontPartitionHostedZoneIdMap[partition].zoneId).toMatch(/^[A-Z0-9]+$/);
  }
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:37:19.986Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796809039986",
    "title": "Multi-Partition Static Mapping Completeness Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aws-aws-cdk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "30bc6f5fea497840b08f1d66fb2817d0fe9bab74c58b90d01784aecc31d40273"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:37:19.986Z"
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
  "auth_token": "9ec1a418a540a0e33b50e4dea5cdd1456cdbaef5fbfeb5e1a301c4863e3a1f23"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
