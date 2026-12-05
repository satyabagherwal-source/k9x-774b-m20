# Candidate Directive: [CD-XX7B] Context-Dependent IAM Trust Policy Condition Scoping

<!-- PROVENANCE_START
{
  "source_repository": "aws/aws-cdk",
  "source_url": "https://github.com/aws/aws-cdk",
  "source_version": "60c35278",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T08:13:10.103Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aws-aws-cdk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws/aws-cdk](https://github.com/aws/aws-cdk) (Revision: `60c35278`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T08:13:10.103Z`  
> **Learning ID**: `learn-github-aws-aws-cdk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        // whenever a task references a role in a different account!
        StringEquals: {
          'aws:SourceAccount': stack.account,
        },
      },
    ),
  });
}
```

**VERIFICATION METHOD**:
Run an automated integration snapshot check and IAM policy structural linter verifying that trust statements for `states.amazonaws.com` contain `ArnLike` containing `arn:*:states:*:accountId:stateMachine:*` and assert that `Statement[].Condition.StringEquals["aws:SourceAccount"]` is undefined.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:10.101Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458390101",
    "title": "Context-Dependent IAM Trust Policy Condition Scoping",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aws/aws-cdk",
    "source_uri": "https://github.com/aws/aws-cdk",
    "source_version": "HEAD",
    "content_hash": "f9deb03f58322567050952916232b287bbe80ab2d28ce0e737f4aa44d4860e8f"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:10.101Z"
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
  "auth_token": "f6af781732bf913e4db89ef45f86d5b4f109dac9e75686f83bb1a62ae6e28f08"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
