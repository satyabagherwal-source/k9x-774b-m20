# Candidate Directive: [CD-WEX9] Generation-Pinned Asynchronous Artifact Validation

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi/hermex",
  "source_url": "https://github.com/uzairansaruzi/hermex",
  "source_version": "bfe7fe41",
  "license": "MIT",
  "timestamp": "2026-12-16T08:16:22.413Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-uzairansaruzi-hermex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex) (Revision: `bfe7fe41`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:16:22.413Z`  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Every asynchronous data retrieval operation initiated by a state machine MUST capture the current generation identifier (`Int` / `UUID`) at inception and MUST validate that the generation has not mutated prior to returning or committing data to downstream consumers.

**WHY**:
In long-lived streaming connections (such as LLM turns or live WebSocket feeds), network reconnection, session switching, or user cancellation updates the internal coordinator generation. If an asynchronous fetch (such as an artifact download, image thumbnail render, or file preview probe) completes after a reconnection or cancellation, committing that data injects out-of-order, stale, or conflicting artifacts into the newly established session, leading to data corruption and memory leaks.

**WHEN TO APPLY**:
All asynchronous turn coordinators, file attachment uploaders/downloaders, and cache synchronization engines.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
struct TurnContext: Sendable {
    let sessionID: String
    let generation: Int
}

@MainActor
final class TurnCoordinator {
    private(set) var currentGeneration: Int = 0
    private var isConnected: Bool = false

    func createArtifactContext() throws -> TurnContext {
        guard isConnected else { throw EngineError.stale }
        return TurnContext(sessionID: "active", generation: currentGeneration)
    }

    func checkGeneration(_ generation: Int) throws {
        guard generation == currentGeneration else {
            throw EngineError.staleGeneration(expected: currentGeneration, actual: generation)
        }
    }

    func loadArtifact(path: String) async throws -> Data {
        let context = try createArtifactContext()
        // Asynchronous boundary: thread suspends
        let rawData = try await NetworkTransport.fetch(path: path)
        // Guard against mid-flight state mutations
        try checkGeneration(context.generation)
        return rawData
    }

    func resetSession() {
        currentGeneration += 1
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Committing async data without validating caller generation
@MainActor
final class LeakyCoordinator {
    private var generation: Int = 0

    func loadArtifact(path: String) async throws -> Data {
        let initialGen = self.generation
        let data = try await NetworkTransport.fetch(path: path)
        // DANGER: Never checks if self.generation changed during 'await'
        self.cachedData = data // Stale data leaks into new generation!
        return data
    }
}
```

**VERIFICATION METHOD**:
Simulate an out-of-order generation increment while a network request is suspended, asserting that an error is thrown and state is preserved:
```swift
func testStaleGenerationRejectsLateDataCommit() async throws {
    let coordinator = TurnCoordinator()
    // Trigger reset during simulated async delay
    async let loadTask = coordinator.loadArtifact(path: "model_output.bin")
    coordinator.resetSession()
    
    do {
        _ = try await loadTask
        XCTFail("Must reject data from superseded generation")
    } catch EngineError.staleGeneration {
        // Success
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:22.413Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797408982413",
    "title": "Generation-Pinned Asynchronous Artifact Validation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi/hermex",
    "source_uri": "https://github.com/uzairansaruzi/hermex",
    "source_version": "HEAD",
    "content_hash": "082baac7706ff4c7bfb0ebfcc6b22d780662eaec8eab7d42a7d37fc0f829b055"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:22.413Z"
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
  "auth_token": "f538df21954d02c5a115967108cad3962e7b0dbd06ef043b4de8db1d50c871e6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
