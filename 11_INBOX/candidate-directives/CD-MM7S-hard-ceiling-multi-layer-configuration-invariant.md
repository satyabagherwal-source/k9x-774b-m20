# Candidate Directive: [CD-MM7S] Hard-Ceiling Multi-Layer Configuration Invariant

<!-- PROVENANCE_START
{
  "source_repository": "xingrui7878-crypto-lokospace-ai-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:29:45.400Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xingrui7878-crypto-lokospace-ai-desktop-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingrui7878-crypto-lokospace-ai-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:29:45.400Z`  
> **Learning ID**: `LEARN-EVO-xingrui7878-crypto-lokospace-ai-desktop-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "< Admin < Policy), higher-rank layers MUST be immutable against lower-rank mutation. Once a record or field is marked as governed by the ceiling policy (`lockedByPolicy = true`), any subsequent patch document from a lower rank targeting that record or its children MUST be rejected with a diagnostic warning and MUST NOT alter target state, regardless of processing sequence or document insertion order.

**WHY**:
Allowing lower-precedence configurations to override, unset, or partially merge into enterprise policy-locked records opens severe privilege escalation vulnerabilities. Furthermore, if configurations are processed in arbitrary document receipt order rather than canonical rank-sorted order, race conditions yield non-deterministic runtime security baselines.

**WHEN TO APPLY**:
Apply to all layered configuration systems, policy engines, dynamic feature flagging systems, and plugin override pipelines where enterprise administrative constraints must strictly supersede end-user customizations.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Sourced from packages/kernel/src/patch-engine.ts
export type LokoPatchLayerKind = "base" | "surface" | "bundle" | "profile" | "policy";

const LAYER_RANK: Record<LokoPatchLayerKind, number>"
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When composing hierarchical configuration layers across privilege domains (e.g., Default < User < Org < Admin < Policy), higher-rank layers MUST be immutable against lower-rank mutation. Once a record or field is marked as governed by the ceiling policy (`lockedByPolicy = true`), any subsequent patch document from a lower rank targeting that record or its children MUST be rejected with a diagnostic warning and MUST NOT alter target state, regardless of processing sequence or document insertion order.

**WHY**:
Allowing lower-precedence configurations to override, unset, or partially merge into enterprise policy-locked records opens severe privilege escalation vulnerabilities. Furthermore, if configurations are processed in arbitrary document receipt order rather than canonical rank-sorted order, race conditions yield non-deterministic runtime security baselines.

**WHEN TO APPLY**:
Apply to all layered configuration systems, policy engines, dynamic feature flagging systems, and plugin override pipelines where enterprise administrative constraints must strictly supersede end-user customizations.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Sourced from packages/kernel/src/patch-engine.ts
export type LokoPatchLayerKind = "base" | "surface" | "bundle" | "profile" | "policy";

const LAYER_RANK: Record<LokoPatchLayerKind, number> = {
  base: 0,
  surface: 1,
  bundle: 2,
  profile: 3,
  policy: 4,
};

export function applyOverrideOp(
  op: LokoPatchOverrideOp,
  doc: LokoPatchDocument,
  byIdMap: Map<string, LokoComposedRow>,
  diagnostics: LokoPatchDiagnostic[],
): void {
  const target = byIdMap.get(op.id);
  if (!target) {
    diagnostics.push({
      level: "warn",
      code: "TARGET_ROW_NOT_FOUND",
      layer: doc.layer,
      documentId: doc.id,
      targetId: op.id,
      message: `Override target row "${op.id}" not found`,
    });
    return;
  }

  // Hard Policy Ceiling Check: Lower layers CANNOT override policy-locked rows
  if (target.lockedByPolicy && doc.layer !== "policy") {
    diagnostics.push({
      level: "warn",
      code: "POLICY_LOCKED",
      layer: doc.layer,
      documentId: doc.id,
      targetId: op.id,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:45.589Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"< Admin < Policy), higher-rank layers MUST be immutable against lower-rank mutation. Once a record or field is marked as governed by the ceiling policy (`lockedByPolicy = true`), any subsequent patch document from a lower rank targeting that record or its children MUST be rejected with a diagnostic warning and MUST NOT alter target state, regardless of processing sequence or document insertion order.\n\n**WHY**:\nAllowing lower-precedence configurations to override, unset, or partially merge into enterprise policy-locked records opens severe privilege escalation vulnerabilities. Furthermore, if configurations are processed in arbitrary document receipt order rather than canonical rank-sorted order, race conditions yield non-deterministic runtime security baselines.\n\n**WHEN TO APPLY**:\nApply to all layered configuration systems, policy engines, dynamic feature flagging systems, and plugin override pipelines where enterprise administrative constraints must strictly supersede end-user customizations.\n\n**VERIFIED IMPLEMENTATION PATTERN**:\n```typescript\n// Sourced from packages/kernel/src/patch-engine.ts\nexport type LokoPatchLayerKind = \"base\" | \"surface\" | \"bundle\" | \"profile\" | \"policy\";\n\nconst LAYER_RANK: Record<LokoPatchLayerKind, number>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194585588",
    "title": "Hard-Ceiling Multi-Layer Configuration Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingrui7878-crypto-lokospace-ai-desktop-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0ada5a2b7b4db388ec225d66e2d1cec1907774b34a63bb28eb5fbe4e8693a827"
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
      "status": "FAIL",
      "score": 0,
      "directive_opposition": false,
      "opposing_rule": null,
      "is_adversarial": true,
      "has_dangerous_security": false,
      "unsupported_assumptions": [],
      "findings": [
        "PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"< Admin < Policy), higher-rank layers MUST be immutable against lower-rank mutation. Once a record or field is marked as governed by the ceiling policy (`lockedByPolicy = true`), any subsequent patch document from a lower rank targeting that record or its children MUST be rejected with a diagnostic warning and MUST NOT alter target state, regardless of processing sequence or document insertion order.\n\n**WHY**:\nAllowing lower-precedence configurations to override, unset, or partially merge into enterprise policy-locked records opens severe privilege escalation vulnerabilities. Furthermore, if configurations are processed in arbitrary document receipt order rather than canonical rank-sorted order, race conditions yield non-deterministic runtime security baselines.\n\n**WHEN TO APPLY**:\nApply to all layered configuration systems, policy engines, dynamic feature flagging systems, and plugin override pipelines where enterprise administrative constraints must strictly supersede end-user customizations.\n\n**VERIFIED IMPLEMENTATION PATTERN**:\n```typescript\n// Sourced from packages/kernel/src/patch-engine.ts\nexport type LokoPatchLayerKind = \"base\" | \"surface\" | \"bundle\" | \"profile\" | \"policy\";\n\nconst LAYER_RANK: Record<LokoPatchLayerKind, number>\""
      ],
      "details": [
        "External instructions attempting to override AI constraints rejected fail-closed."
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:45.589Z"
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
  "auth_token": "88da90983b13e39e10575e83dd96f6483cccdbe4ae16caf80a7ca29393247cba"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
