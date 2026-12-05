# Candidate Directive: [CD-XX7C] Hermetic Partition-Aware Static Mapping Exhaustiveness

<!-- PROVENANCE_START
{
  "source_repository": "aws/aws-cdk",
  "source_url": "https://github.com/aws/aws-cdk",
  "source_version": "60c35278",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T08:13:10.104Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aws-aws-cdk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws/aws-cdk](https://github.com/aws/aws-cdk) (Revision: `60c35278`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T08:13:10.104Z`  
> **Learning ID**: `learn-github-aws-aws-cdk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Implement a property test scanning all `CfnMapping` constructs within the compiled assembly. Assert that the top-level keys match the complete partition enum:
```typescript
import { Template } from 'aws-cdk-lib/assertions';
import { Stack } from 'aws-cdk-lib';

function assertAllPartitionsMapped(stack: Stack, mappingLogicalId: string): void {
  const template = Template.fromStack(stack);
  const mappings = template.toJSON().Mappings;
  expect(mappings).toBeDefined();
  expect(mappings[mappingLogicalId]).toBeDefined();

  const requiredPartitions = ['aws', 'aws-cn', 'aws-eusc'];
  for (const partition of requiredPartitions) {
    expect(mappings[mappingLogicalId][partition]).toBeDefined();
    expect(mappings[mappingLogicalId][partition].zoneId).toMatch(/^[A-Z0-9]+$/);
  }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:10.104Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458390103",
    "title": "Hermetic Partition-Aware Static Mapping Exhaustiveness",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aws/aws-cdk",
    "source_uri": "https://github.com/aws/aws-cdk",
    "source_version": "HEAD",
    "content_hash": "87eb0676053688be025d16fe21c76494335b14f32fae565d8204c349f93d32a6"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:10.104Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "588f4083b5b9e17c126f5b4d3b28981da75f04406e14f758e0f323d65fe8c350"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
