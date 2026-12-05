# Candidate Directive: [CD-YY8X] Context-Dependent IAM Trust Policy Condition Scoping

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
When generating IAM trust policies for service principals that support cross-account delegation or task execution (e.g., AWS Step Functions executing tasks via cross-account roles), infrastructure compilers MUST NOT enforce equality on `aws:SourceAccount` (`StringEquals: { 'aws:SourceAccount': Ref('AWS::AccountId') }`) if the runtime principal switches caller context to the targeted external account. Instead, the trust policy MUST pin caller identity exclusively using `ArnLike` on `aws:SourceArn` referencing the exact resource pattern within the stack's account.

**WHY**:
Enforcing `aws:SourceAccount = LocalAccount` causes catastrophic, silent runtime failures (`States.TaskFailed: The principal states.amazonaws.com is not authorized to assume the provided role`). When a workflow engine runs a step configured with credentials from Account B, the internal AWS STS assume-role operation sets the ambient context `aws:SourceAccount` to Account B. If the trust policy requires `aws:SourceAccount == Account A`, AWS STS terminates the execution with authorization denied. Because `aws:SourceArn` already contains the authoritative partition, region, and Account ID (`arn:<partition>:states:<region>:<account-id>:stateMachine:*`), scoping by `aws:SourceArn` is cryptographically airtight against the Confused Deputy problem without breaking cross-account execution.

**WHEN TO APPLY**:
Apply when generating IAM trust policies, STS assume role policies, or service-to-service delegation boundaries where downstream resources support cross-boundary or cross-account execution contexts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import * as iam from 'aws-cdk-lib/aws-iam';
import { Stack } from 'aws-cdk-lib/core';

export function createServiceExecutionRole(stack: Stack, roleId: string): iam.Role {
  // Scoped exclusively via SourceArn containing the deterministic account context.
  // aws:SourceAccount MUST be omitted to allow cross-account credential delegation.
  return new iam.Role(stack, roleId, {
    assumedBy: new iam.PrincipalWithConditions(
      new iam.ServicePrincipal('states.amazonaws.com'),
      {
        ArnLike: {
          'aws:SourceArn': iam.Arn.format({
            service: 'states',
            resource: 'stateMachine',
            resourceName: '*',
            account: stack.account,
            region: stack.region,
            partition: stack.partition,
          }, stack),
        },
      },
    ),
  });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Breaks cross-account task delegation at runtime
export function createBrokenServiceExecutionRole(stack: Stack, roleId: string): iam.Role {
  return new iam.Role(stack, roleId, {
    assumedBy: new iam.PrincipalWithConditions(
      new iam.ServicePrincipal('states.amazonaws.com'),
      {
        ArnLike: {
          'aws:SourceArn': `arn:${stack.partition}:states:${stack.region}:${stack.account}:stateMachine:*`,
        },
        // BUG: Hardcoding aws:SourceAccount will cause sts:AssumeRole to fail

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:58.112Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458438112",
    "title": "Context-Dependent IAM Trust Policy Condition Scoping",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aws-aws-cdk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3340c52738d7f9559439b4b89d63a20e6c12d59096bce6bbb697a3b599c80cf6"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:58.112Z"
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
  "auth_token": "3954e24e518cda0b0442474fbf515c87401bcfc65a5a5a52fb826ba03eb1850c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
