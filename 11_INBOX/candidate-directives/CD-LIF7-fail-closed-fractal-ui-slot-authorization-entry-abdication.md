# Candidate Directive: [CD-LIF7] Fail-Closed Fractal UI Slot Authorization & Entry Abdication

<!-- PROVENANCE_START
{
  "source_repository": "xingrui7878-crypto/LokoSpace-AI-Desktop",
  "source_url": "https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop",
  "source_version": "cbe40a15",
  "license": "MIT",
  "timestamp": "2026-12-25T10:28:54.019Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xingrui7878-crypto-lokospace-ai-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingrui7878-crypto/LokoSpace-AI-Desktop](https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop) (Revision: `cbe40a15`).  
> **License**: MIT | **Timestamp**: `2026-12-25T10:28:54.019Z`  
> **Learning ID**: `learn-github-xingrui7878-crypto-lokospace-ai-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
UI Slot extension architectures MUST enforce fail-closed authorization based on caller trust tiers (e.g., untrusted plugins default to `L0`). If an entry targets a high-privilege slot (such as `root` requiring `L4`) without meeting or exceeding `minTrustTier`, registration MUST be rejected immediately. Furthermore, slot dispatchers MUST track instance IDs; if a slot entry throws a runtime error during rendering or selection, the engine MUST isolate the error, trigger slot abdication for that specific entry, and notify subscribers without unmounting or tearing down unrelated slots.

**WHY**:
In multi-agent desktop environments where third-party plugins contribute UI cards, modals, or menu items, a failure in one plugin's component tree can trigger an unhandled error boundary traversal, unmounting the entire desktop shell. Additionally, without trust tier validation, malicious plugins can inject overlays over security-sensitive controls (such as approval authorization buttons) to perform clickjacking.

**WHEN TO APPLY**:
Apply to all micro-frontend engines, desktop plugin shells, and agent card injection containers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Sourced from packages/ui-slots/src/slot-core.ts
export type LokoSlotTrustTier = "L0" | "L1" | "L2" | "L3" | "L4";

const SLOT_TRUST_TIER_RANK: Readonly<Record<LokoSlotTrustTier, number>> = {
  L0: 0, L1: 1, L2: 2, L3: 3, L4: 4,
};

export function registerSlotEntry(
  slotSpec: LokoSlotSpec,
  entry: LokoSlotEntryInput,
  enforceTrustTiers = true
): void {
  const requiredTier = slotSpec.minTrustTier ?? (slotSpec.scope === "root" ? "L4" : "L0");
  const actualTier = entry.trustTier ?? "L0"; // Fail-closed default

  if (enforceTrustTiers && SLOT_TRUST_TIER_RANK[actualTier] < SLOT_TRUST_TIER_RANK[requiredTier]) {
    throw new LokoSlotOwnershipError(
      slotSpec.key,
      `Registration rejected: slot "${slotSpec.key}" requires trust tier "${requiredTier}", but entry provided "${actualTier}"`
    );
  }
}

export function handleSlotExecutionError(
  slotKey: string,
  entryId: string,
  instanceId: number,
  err: unknown,
  registry: Map<string, { abdicated: boolean; instanceId: number }>,
  notifyMicrotask: () => void
): void {
  const record = registry.get(entryId);
  // Guard against stale instance abdication during hot reload
  if (record && record.instanceId === instanceId) {
    record.abdicated = true;
    notifyMicrotask();
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Trusting plugin metadata without validation and propagating UI errors globally
function unsafeRegisterSlot(slotKey: string, pluginComponent: any) {
  // CRITICAL DEFECT: No trust tier check; arbitrary code can mount to root.
  // CRITICAL DEFECT: No error isolation; error in pluginComponent crashes the UI.
  window.__SLOTS__[slotKey].push(pluginComponent);
}
```

**VERIFICATION METHOD**:
Verify that registering an entry with `trustTier: undefined` on a slot requiring `minTrustTier: "L4"` throws `LokoSlotOwnershipError`. Verify that simulating an error inside a registered entry flags `abdicated: true` without throwing unhandled rejections to the root process.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:28:54.018Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194534018",
    "title": "Fail-Closed Fractal UI Slot Authorization & Entry Abdication",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingrui7878-crypto/LokoSpace-AI-Desktop",
    "source_uri": "https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop",
    "source_version": "HEAD",
    "content_hash": "12d8f0f1fa4c15456b5edfafe933d4b87ea47ce711539c9887c93f2dd051852f"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:28:54.018Z"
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
  "auth_token": "b032d7dd7b230107b509ddcdc590d8d9e2fce41df08784fddae31e3057350a57"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
