# Candidate Directive: [CD-2IZ7] Shared Single-Instance Module-Level Ephemeral Latches for UI Desynchronization

<!-- PROVENANCE_START
{
  "source_repository": "agentvivekkumar/dontbemichael",
  "source_url": "https://github.com/agentvivekkumar/dontbemichael",
  "source_version": "9d77666d",
  "license": "MIT",
  "timestamp": "2026-12-10T08:39:05.875Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-agentvivekkumar-dontbemichael",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agentvivekkumar/dontbemichael](https://github.com/agentvivekkumar/dontbemichael) (Revision: `9d77666d`).  
> **License**: MIT | **Timestamp**: `2026-12-10T08:39:05.875Z`  
> **Learning ID**: `learn-github-agentvivekkumar-dontbemichael`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
): Set<string> {
  const [, setTick] = useState(0);
  const targetMap = overrideMap ?? firstSeenClockingIn;
  const arriving = evaluateClockingIn(agents, targetMap, Date.now(), 'clocking in…');

  useEffect(() => {
    if (arriving.size === 0) return;
    const timer = setInterval(() => setTick((t) => t + 1), 1000);
    return () => clearInterval(timer);
  }, [arriving.size]);

  return arriving;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Instantiating separate timers in each component hook
export function useBuggyClockingIn(agents: Agent[]) {
  // CRITICAL DEFECT: Every component that calls this hook tracks its own separate clock.
  // When an agent panel mounts 10 seconds later, it displays "clocking in" 10 seconds past
  // the office floor, and re-renders reset it indefinitely.
  const localFirstSeen = useRef(new Map<string, number>());
  return evaluateClockingIn(agents, localFirstSeen.current, Date.now(), 'clocking in…');
}
```

**VERIFICATION METHOD**:
Mount two distinct React components (`ComponentA` and `ComponentB`) consuming the hook. Simulate an agent with action `'clocking in…'`. Fast-forward system time by 30 seconds. Unmount and remount `ComponentB`. Verify that both `ComponentA` and `ComponentB` report the exact same time remaining ($30\text{ seconds}$), and both transition to expired simultaneously at $60\text{ seconds}$.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:39:05.874Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796891945874",
    "title": "Shared Single-Instance Module-Level Ephemeral Latches for UI Desynchronization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "agentvivekkumar/dontbemichael",
    "source_uri": "https://github.com/agentvivekkumar/dontbemichael",
    "source_version": "HEAD",
    "content_hash": "8bbe2457c4997ddb462dad1269b086fe176be39e3348f2548815e7af59a30a84"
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:39:05.874Z"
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
  "auth_token": "dce84a7f74db1fcb716f66b951d820614fdbabdd8cb8c5ba503a2d1e82de5303"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
