# Candidate Directive: [CD-MM7U] Fail-Closed Fractal UI Slot Authorization & Entry Abdication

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
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:45.593Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194585593",
    "title": "Fail-Closed Fractal UI Slot Authorization & Entry Abdication",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingrui7878-crypto-lokospace-ai-desktop-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d4c020d4769b85a6fec214c28625bb9524902da71afa3f907d6e594f946fcf45"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:45.593Z"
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
  "auth_token": "e438265a0e260a34bfcdc038f4ff38be1ec966895c1b0e96d836b5fea6e8b20d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
