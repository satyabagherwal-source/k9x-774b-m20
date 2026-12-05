# Candidate Directive: [CD-YY8X] Hermetic Partition-Aware Static Mapping Exhaustiveness

<!-- PROVENANCE_START
{
  "source_repository": "aws-aws-cdk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:13:57.962Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aws-aws-cdk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws-aws-cdk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:13:57.962Z`  
> **Learning ID**: `LEARN-EVO-aws-aws-cdk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Static configuration maps and CloudFormation `Fn::FindInMap` constructs resolving partition-global infrastructure IDs (e.g., hosted zone IDs for CloudFront, S3 Website Endpoints, ELB Account IDs) MUST provide entries for ALL supported cloud partitions (`aws`, `aws-cn`, `aws-us-gov`, `aws-iso`, `aws-iso-b`, `aws-eusc`). Compilers MUST NOT assume standard commercial (`aws`) or China (`aws-cn`) partitions form an exhaustive set.

**WHY**:
When infrastructure code is deployed to sovereign or isolated partitions (e.g., AWS European Sovereign Cloud `aws-eusc` or GovCloud `aws-us-gov`), an unmapped partition lookup via `Fn::FindInMap` fails CloudFormation template deployment instantly with:
`Template error: Unable to get mapping for <MappingLogicalId>::<partition>::<key>`.
Because partition resolution is resolved late at deploy time via `{"Ref": "AWS::Partition"}`, this cannot be caught by basic unit tests unless the test harness explicitly parametrizes partitions.

**WHEN TO APPLY**:
Any construct translating higher-level resources into DNS alias targets, external endpoints, service principals, or regional/partition-specific well-known constants.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { CfnMapping, Stack } from 'aws-cdk-lib';

export class PartitionGlobalHostedZoneIdResolver {
  public static getOrCreateCloudFrontMapping(stack: Stack): CfnMapping {
    const mappingId = 'AWSCloudFrontPartitionHostedZoneIdMap';
    const existing = stack.node.tryFindChild(mappingId) as CfnMapping;
    if (existing) {
      return existing;
    }

    return new CfnMapping(stack, mappingId, {
      mapping: {
        'aws': { zoneId: 'Z2FDTNDATAQYW2' },
        'aws-cn': { zoneId: 'Z3RFFRIM2A3IF5' },
        'aws-us-gov': { zoneId: 'Z33AYJ8M38U00W' },
        'aws-eusc': { zoneId: 'Z02010231DDS20FNRTLEC' }, // Sovereign Cloud Partition
      },
    });
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Incomplete partition lookup mapping
export function createFaultyMapping(stack: Stack): CfnMapping {
  return new CfnMapping(stack, 'IncompleteMap', {
    mapping: {
      'aws': { zoneId: 'Z2FDTNDATAQYW2' },
      'aws-cn': { zoneId: 'Z3RFFRIM2A3IF5' },
      // MISSING: aws-eusc and aws-us-gov fail deployment during Fn::FindInMap resolution
    },
  });
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:58.113Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458438113",
    "title": "Hermetic Partition-Aware Static Mapping Exhaustiveness",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aws-aws-cdk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "691f82a2415c5cae9e4506ce629348d8914ce82c53db1135ebd3bb90a3c0a494"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:58.113Z"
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
  "auth_token": "ac461d17e68beecc1f477206074afa7b4d188056157453f2175d3b3f2890181b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
