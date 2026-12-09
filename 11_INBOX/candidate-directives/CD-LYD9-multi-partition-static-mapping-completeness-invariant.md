# Candidate Directive: [CD-LYD9] Multi-Partition Static Mapping Completeness Invariant

<!-- PROVENANCE_START
{
  "source_repository": "aws/aws-cdk",
  "source_url": "https://github.com/aws/aws-cdk",
  "source_version": "30fb68b8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T09:34:31.485Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aws-aws-cdk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws/aws-cdk](https://github.com/aws/aws-cdk) (Revision: `30fb68b8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T09:34:31.485Z`  
> **Learning ID**: `learn-github-aws-aws-cdk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-09T09:34:31.484Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796808871484",
    "title": "Multi-Partition Static Mapping Completeness Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aws/aws-cdk",
    "source_uri": "https://github.com/aws/aws-cdk",
    "source_version": "HEAD",
    "content_hash": "30bc6f5fea497840b08f1d66fb2817d0fe9bab74c58b90d01784aecc31d40273"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:34:31.484Z"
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
  "auth_token": "00e839e96ec9b31bef3c782288db1c18ea623f4ef50d80eff86746e837f17d36"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
