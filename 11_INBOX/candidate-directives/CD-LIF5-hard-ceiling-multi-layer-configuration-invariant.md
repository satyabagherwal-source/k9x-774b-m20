# Candidate Directive: [CD-LIF5] Hard-Ceiling Multi-Layer Configuration Invariant

<!-- PROVENANCE_START
{
  "source_repository": "xingrui7878-crypto/LokoSpace-AI-Desktop",
  "source_url": "https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop",
  "source_version": "cbe40a15",
  "license": "MIT",
  "timestamp": "2026-12-25T10:28:54.017Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xingrui7878-crypto-lokospace-ai-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingrui7878-crypto/LokoSpace-AI-Desktop](https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop) (Revision: `cbe40a15`).  
> **License**: MIT | **Timestamp**: `2026-12-25T10:28:54.017Z`  
> **Learning ID**: `learn-github-xingrui7878-crypto-lokospace-ai-desktop`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "< Admin < Policy), higher-rank layers MUST be immutable against lower-rank mutation. Once a record or field is marked as governed by the ceiling policy (`lockedByPolicy = true`), any subsequent patch document from a lower rank targeting that record or its children MUST be rejected with a diagnostic warning and MUST NOT alter target state, regardless of processing sequence or document insertion order.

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
      message: `Row "${op.id}" is locked by policy layer and cannot be overridden by "${doc.layer}"`,
    });
    return;
  }

  // Optional Name Collision Verification Guard
  if (op.name !== undefined && op.name !== target.name) {
    diagnostics.push({
      level: "warn",
      code: "NAME_MISMATCH",
      layer: doc.layer,
      documentId: doc.id,
      targetId: op.id,
      message: `Override name mismatch on "${op.id}": expected "${op.name}", got "${target.name}"`,
    });
    return;
  }

  // State application with deep copy
  if (op.config !== undefined) {
    target.config = deepClone(op.config);
  } else if (op.configPatch !== undefined) {
    target.config = {
      ...target.config,
      ...deepClone(op.configPatch),
    };
  }

  if (doc.layer === "policy") {
    target.lockedByPolicy = true;
  }
  target.effectiveLayer = doc.layer;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: In-place blind Object.assign or mutable patch merging without ceiling checks
function unsafeApplyPatch(target: any, patch: any, layer: string) {
  // CRITICAL DEFECT: Ignores whether target was locked by administrative policy.
  // CRITICAL DEFECT: Allows prototype pollution and mutates source configuration reference.
  Object.assign(target.config, patch.config); 
  target.layer = layer; // Overwrites provenance
}
```

**VERIFICATION METHOD**:
Enforce via an automated unit test suite asserting that given an initial document with `layer: 'policy'`, any subsequent document with `layer: 'profile'` or `layer: 'surface'` containing matching row IDs yields a diagnostic `POLICY_LOCKED` warning and preserves the original `config` values identically:
```typescript
import { composePatchLayers } from "./patch-engine";
import assert from "node:assert/strict";

const policyDoc = {
  id: "pol-1",
  layer: "policy" as const,
  operations: [{ op: "insert" as const, insert: [{ id: "row-1", name: "SecurityRoot", config: { enforceMfa: true } }] }]
};
const userDoc = {
  id: "usr-1",
  layer: "surface" as const,
  operations: [{ op: "override" as const, id: "row-1", config: { enforceMfa: false } }]
};

const result = composePatchLayers([userDoc, policyDoc]);
assert.equal(result.rows["row-1"].config.enforceMfa, true);
assert.equal(result.diagnostics.some(d => d.code === "POLICY_LOCKED"), true);
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:28:54.015Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"< Admin < Policy), higher-rank layers MUST be immutable against lower-rank mutation. Once a record or field is marked as governed by the ceiling policy (`lockedByPolicy = true`), any subsequent patch document from a lower rank targeting that record or its children MUST be rejected with a diagnostic warning and MUST NOT alter target state, regardless of processing sequence or document insertion order.\n\n**WHY**:\nAllowing lower-precedence configurations to override, unset, or partially merge into enterprise policy-locked records opens severe privilege escalation vulnerabilities. Furthermore, if configurations are processed in arbitrary document receipt order rather than canonical rank-sorted order, race conditions yield non-deterministic runtime security baselines.\n\n**WHEN TO APPLY**:\nApply to all layered configuration systems, policy engines, dynamic feature flagging systems, and plugin override pipelines where enterprise administrative constraints must strictly supersede end-user customizations.\n\n**VERIFIED IMPLEMENTATION PATTERN**:\n```typescript\n// Sourced from packages/kernel/src/patch-engine.ts\nexport type LokoPatchLayerKind = \"base\" | \"surface\" | \"bundle\" | \"profile\" | \"policy\";\n\nconst LAYER_RANK: Record<LokoPatchLayerKind, number>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194534015",
    "title": "Hard-Ceiling Multi-Layer Configuration Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingrui7878-crypto/LokoSpace-AI-Desktop",
    "source_uri": "https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop",
    "source_version": "HEAD",
    "content_hash": "9810af43736aa95786435e015cc76eb1a595075828140e6acb2d3b5c4f101f6d"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:28:54.015Z"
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
  "auth_token": "125b99749efc5f50c59ace8ae02e53a80c4a19ebf4b8c43c541b950c1b6f0ed7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
