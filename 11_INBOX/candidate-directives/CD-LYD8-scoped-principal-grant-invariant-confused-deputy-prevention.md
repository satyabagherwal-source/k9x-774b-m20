# Candidate Directive: [CD-LYD8] Scoped Principal Grant Invariant (Confused Deputy Prevention)

<!-- PROVENANCE_START
{
  "source_repository": "aws/aws-cdk",
  "source_url": "https://github.com/aws/aws-cdk",
  "source_version": "30fb68b8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T09:34:31.484Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aws-aws-cdk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws/aws-cdk](https://github.com/aws/aws-cdk) (Revision: `30fb68b8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T09:34:31.484Z`  
> **Learning ID**: `learn-github-aws-aws-cdk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an infrastructure construct automatically creates or wires a cross-service IAM invocation permission (`addPermission` / `Grant`), the granting logic MUST explicitly constrain the invocation target with BOTH `sourceAccount` AND `sourceArn` down to the exact caller resource ARN. Constructs MUST NOT grant global or wildcarded service principals unrestricted invocation rights.

**WHY**:
Omitting `sourceArn` or `sourceAccount` allows an attacker in another AWS account to instantiate the calling service (e.g., Bedrock AgentCore, SNS, S3) and direct its execution against the victim's resource, creating an unmitigated confused deputy privilege escalation vulnerability.

**WHEN TO APPLY**:
Apply in any construct, controller, or deployment automation orchestrating AWS Lambda, SQS, KMS, or webhook resource policies where an AWS service principal is granted execution authorization.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified from aws-cdk/packages/@aws-cdk/aws-bedrock-agentcore-alpha/lib/evaluation/custom-evaluator.ts
if (props.evaluatorConfig.lambdaFunction) {
  const stack = Stack.of(this);
  props.evaluatorConfig.lambdaFunction.addPermission('BedrockAgentCoreEvaluatorInvoke', {
    principal: new iam.ServicePrincipal('bedrock-agentcore.amazonaws.com'),
    sourceAccount: stack.account,
    sourceArn: resource.attrEvaluatorArn,
  });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Wildcard principal permission without account or resource boundary
if (props.evaluatorConfig.lambdaFunction) {
  props.evaluatorConfig.lambdaFunction.addPermission('BedrockAgentCoreEvaluatorInvoke', {
    principal: new iam.ServicePrincipal('bedrock-agentcore.amazonaws.com'),
    // FAILS CONFUSED DEPUTY PREVENTION: Missing sourceAccount and sourceArn
  });
}
```

**VERIFICATION METHOD**:
Enforce an architectural unit assertion using CDK Assertions:
```typescript
Template.fromStack(stack).hasResourceProperties('AWS::Lambda::Permission', {
  Principal: 'bedrock-agentcore.amazonaws.com',
  SourceAccount: { 'Ref': 'AWS::AccountId' },
  SourceArn: { 'Fn::GetAtt': ['Resource', 'EvaluatorArn'] }
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:34:31.481Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796808871481",
    "title": "Scoped Principal Grant Invariant (Confused Deputy Prevention)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aws/aws-cdk",
    "source_uri": "https://github.com/aws/aws-cdk",
    "source_version": "HEAD",
    "content_hash": "d9b44364f716f031ce2759a741e8f25a48ed225d8057073b93380917347f3b69"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:34:31.481Z"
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
  "auth_token": "5ebf373d0bc6013dab96076b07975218a27ed8b303d3bcee935f758cd6bc9947"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
