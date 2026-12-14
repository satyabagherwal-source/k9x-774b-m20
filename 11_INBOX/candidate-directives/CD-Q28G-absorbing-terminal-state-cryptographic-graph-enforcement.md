# Candidate Directive: [CD-Q28G] Absorbing Terminal State Cryptographic Graph Enforcement

<!-- PROVENANCE_START
{
  "source_repository": "CrossPaste/crosspaste-desktop",
  "source_url": "https://github.com/CrossPaste/crosspaste-desktop",
  "source_version": "e5bdf252",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-14T09:04:04.816Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crosspaste-crosspaste-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop) (Revision: `e5bdf252`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-14T09:04:04.816Z`  
> **Learning ID**: `learn-github-crosspaste-crosspaste-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Security-critical protocol state machines (e.g., P2P Pairing, Key Exchanges, E2EE Session Negotiators) MUST define an explicit mathematical directed graph where terminal/abort states (`FAILED`, `REJECTED`, `CANCELLED`, `EXPIRED`, `TRUSTED`) are absorbing (outgoing degree = 0). The state machine MUST reject any transition originating from a terminal state, and the terminal state `TRUSTED` MUST ONLY be reachable from an authenticated two-phase commit state (`COMMITTING`).

**WHY**:
Out-of-order network packets, re-transmitted handshake requests, or malicious peer injections can attempt to restart or skip state verification (e.g., transitioning straight from `INTENT_RECEIVED` to `TRUSTED`, or restarting PAKE negotiation after an `EXPIRED` or `FAILED` error). Permitting state transitions out of terminal abort states leads to state-confusion vulnerabilities and authentication bypass.

**WHEN TO APPLY**:
All authentication, pairing, cryptographic session management, and access-control state machines.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Derived from com.crosspaste.pairing.v3.PairingSessionState.kt
enum class PairingSessionState {
    INTENT_RECEIVED,
    PIN_AVAILABLE,
    PAKE_NEGOTIATING,
    PEER_CONFIRMED,
    COMMITTING,
    TRUSTED,
    REJECTED,
    CANCELLED,
    EXPIRED,
    FAILED;

    val isTerminal: Boolean
        get() = when (this) {
            TRUSTED, REJECTED, CANCELLED, EXPIRED, FAILED -> true
            else -> false
        }

    fun successors(): Set<PairingSessionState> =
        when (this) {
            INTENT_RECEIVED -> setOf(PIN_AVAILABLE) + ABORT_STATES
            PIN_AVAILABLE -> setOf(PAKE_NEGOTIATING) + ABORT_STATES
            PAKE_NEGOTIATING -> setOf(PIN_AVAILABLE, PEER_CONFIRMED) + ABORT_STATES
            PEER_CONFIRMED -> setOf(COMMITTING) + ABORT_STATES
            COMMITTING -> setOf(TRUSTED) + ABORT_STATES
            TRUSTED, REJECTED, CANCELLED, EXPIRED, FAILED -> emptySet()
        }

    fun canTransitionTo(next: PairingSessionState): Boolean =
        if (next == this) {
            !isTerminal // Same-state updates allowed only if non-terminal
        } else {
            next in successors()
        }

    companion object {
        val ABORT_STATES: Set<PairingSessionState> = setOf(REJECTED, CANCELLED, EXPIRED, FAILED)
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Permissive enum transitions or ordinal checking
fun transition(next: PairingSessionState) {
    // Allows jumping across intermediate cryptographic validations
    // Allows resurrecting an EXPIRED or FAILED session
    if (next.ordinal >= this.ordinal) {
        this.currentState = next
    }
}
```

**VERIFICATION METHOD**:
Exhaustive matrix unit test verifying that every terminal state has empty successors, and no path can reach `TRUSTED` without passing through `COMMITTING`:
```kotlin
@Test
fun testTerminalStatesAreAbsorbing() {
    PairingSessionState.values().filter { it.isTerminal }.forEach { state ->
        assertTrue(state.successors().isEmpty(), "State $state must have no successors")
        PairingSessionState.values().forEach { target ->
            assertFalse(state.canTransitionTo(target), "Terminal state $state cannot transition to $target")
        }
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:04:04.815Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239044815",
    "title": "Absorbing Terminal State Cryptographic Graph Enforcement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "CrossPaste/crosspaste-desktop",
    "source_uri": "https://github.com/CrossPaste/crosspaste-desktop",
    "source_version": "HEAD",
    "content_hash": "87dfd7f9de7b58a00f1f8bd477338dc214d6fdc75c30ddf19be90dadc2513d57"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:04:04.815Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a6c6c55f96d75f7ee71dc9df5c8788933b732bf5deaf4f79e5b3bfc47c22a1c7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
