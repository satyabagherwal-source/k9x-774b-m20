# Candidate Directive: [CD-2VEM] Shared Single-Instance Module-Level Ephemeral Latches for UI Desynchronization

<!-- PROVENANCE_START
{
  "source_repository": "agentvivekkumar-dontbemichael-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T08:39:21.786Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agentvivekkumar-dontbemichael-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agentvivekkumar-dontbemichael-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T08:39:21.786Z`  
> **Learning ID**: `LEARN-EVO-agentvivekkumar-dontbemichael-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When coordinating transient UI lifecycle states (e.g., initial boot phase, "Clocking in" banners, onboarding spinners) rendered concurrently by independent React components or mounted portals, the timing reference MUST be stored in an exported module-level singleton map and MUST NOT be instantiated as component-local React state or local component refs (`useRef`).

**WHY**:
When transient states rely on `useRef(new Map())` within individual components, independent UI trees (e.g., the top navigation bar, an agent detail panel, and the main stage canvas) record differing start timestamps when they mount or remount. If an agent remains idle, component reloads (or hot-module reloading in dev) reset the component-local timer while leaving the floor-wide timer expired. This leaves orphaned status badges (e.g., "Clocking in…") permanently stuck under an "Idle" status chip.

**WHEN TO APPLY**:
Apply in any React/Electron interface where multiple detached widgets visualize time-bounded transitions of shared background entities.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern extracted from src/renderer/src/hooks/useClockingIn.ts
// and src/renderer/src/shell/PanelChrome.tsx

// Exported module-level singleton map shared across all hook consumers
export const firstSeenClockingIn = new Map<string, number>();
export const CLOCK_IN_CAP_MS = 60_000;

export interface ClockingAgent {
  readonly id: string;
  readonly action?: string;
}

export function evaluateClockingIn(
  agents: ReadonlyArray<ClockingAgent>,
  since: Map<string, number>,
  now: number,
  marker: string
): Set<string> {
  const active = new Set<string>();

  for (const a of agents) {
    if (a.action !== marker) {
      since.delete(a.id);
      continue;
    }
    const seen = since.get(a.id) ?? now;
    since.set(a.id, seen);
    if (now - seen < CLOCK_IN_CAP_MS) {
      active.add(a.id);
    }
  }

  return active;
}

export function useClockingIn(
  agents: ReadonlyArray<ClockingAgent>, 
  overrideMap?: Map<string, number>

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:39:21.975Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796891961975",
    "title": "Shared Single-Instance Module-Level Ephemeral Latches for UI Desynchronization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "agentvivekkumar-dontbemichael-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1a070128b5dc69892d6c92bf305e9fe9d98eb44f1e1187f28a91bf1a897a3017"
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:39:21.975Z"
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
  "auth_token": "6b13875f4b1216e0a9c066a6743c2466da9567b2ef46e47d99a09664bb5f2b48"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
