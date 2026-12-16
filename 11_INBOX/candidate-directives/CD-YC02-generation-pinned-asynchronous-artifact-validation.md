# Candidate Directive: [CD-YC02] Generation-Pinned Asynchronous Artifact Validation

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi-hermex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:17:51.756Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-uzairansaruzi-hermex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi-hermex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:17:51.756Z`  
> **Learning ID**: `LEARN-EVO-uzairansaruzi-hermex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:17:51.938Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797409071938",
    "title": "Generation-Pinned Asynchronous Artifact Validation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi-hermex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e96c297ff8d84dcc775263c4b2488409ed9bd9f143377046c478d0904c65da81"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:17:51.938Z"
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
  "auth_token": "7c1b9553c6c97468bf6fe9645b4426411deea890a8db614aef78077c7a02fea9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
