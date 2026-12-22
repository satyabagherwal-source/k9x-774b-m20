# Candidate Directive: [CD-PX8Q] (bug) Transcribe the whole recording when Gemini Live ends on provisional text

<!-- PROVENANCE_START
{
  "source_repository": "TypeWhisper/typewhisper-mac",
  "source_url": "https://github.com/TypeWhisper/typewhisper-mac",
  "source_version": "521a433c",
  "license": "GPL-3.0",
  "timestamp": "2026-12-22T21:25:10.154Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-typewhisper-typewhisper-mac",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac) (Revision: `521a433c`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-22T21:25:10.154Z`  
> **Learning ID**: `learn-github-typewhisper-typewhisper-mac`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `TypeWhisperPluginSDK/Plugins/GeminiPlugin/GeminiPlugin.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TypeWhisper/typewhisper-mac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `212a155c`: (bug) Transcribe the whole recording when Gemini Live ends on provisional text. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `TypeWhisperPluginSDK/Plugins/GeminiPlugin/GeminiPlugin.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
///
/// Gemini closes a session with code 1008, without a `goAway`, when the client
/// sends nothing after setup. Its documentation names 120 seconds, but both
/// transcription Live models closed idle sessions after 60 seconds, and
/// WebSocket pings did not delay that. So the ready connection is closed after
/// `standbyLifetime` instead of kept alive, and the next dictation connects anew.
    private let standbyLifetime: Duration
        standbyLifetime: Duration = .seconds(45),
        self.standbyLifetime = standbyLifetime
        let standbyLifetime = standbyLifetime
            await session.prepareStandby(lifetime: standbyLifetime)
    private var standbyDeadline: ContinuousClock.Instant?
   
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    func ping() async throws
    func ping() async throws {
        try await GeminiWebSocketPing.send { socket.sendPing(pongReceiveHandler: $0) }
    }
enum GeminiWebSocketPing {
    /// URLSession can call the pong handler more than once, for example with an
    /// error once the socket is cancelled. Resuming a checked continuation twice
    /// traps the whole app, so only the first call counts.
    static func send(_ sendPing: (@escaping @Sendable (Error?) -> Void) -> Void) async throws {
        let completed = OSAllocatedUnfairLock(initialState: false)
        try await withCheckedThrowingContinuation { (continuation: CheckedContinuation<Void, Error>) in
            sendPing { error in
                let isFirstCall = completed.withLock { completed in
                    defer { completed = true }
                    return !completed
                }
                guard isFirstCall else { return }
                if let error {
                    continuation.resume(throwing: error)
                } else {
                    continuation.resume()
                }
            }
        }
    }
}

    private let idleTimeout: Duration
    private let pingInterval: Dur
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `212a155c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T21:25:10.153Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797974710153",
    "title": "(bug) Transcribe the whole recording when Gemini Live ends on provisional text",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "TypeWhisper/typewhisper-mac",
    "source_uri": "https://github.com/TypeWhisper/typewhisper-mac",
    "source_version": "HEAD",
    "content_hash": "581dfdbc9af2928d254a7c9224e9f9dfcb02d1162b44c07471285206c5ce48ae"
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
        "Harvested/verified timestamp recorded: 2026-12-22T21:25:10.153Z"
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
  "auth_token": "6a441c90b50eb16449c034b2dd380ea68e62ae91c41bbe9a008920f2aadb2747"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
