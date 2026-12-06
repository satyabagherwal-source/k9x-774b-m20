# Candidate Directive: [CD-0U1O] ios,ui): prevent 0xdead10cc background lock crash and History context menu flick

<!-- PROVENANCE_START
{
  "source_repository": "gee1k/uPic",
  "source_url": "https://github.com/gee1k/uPic",
  "source_version": "541c5d31",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T02:55:10.620Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-gee1k-upic",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gee1k/uPic](https://github.com/gee1k/uPic) (Revision: `541c5d31`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T02:55:10.620Z`  
> **Learning ID**: `learn-github-gee1k-upic`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Apps/iOS/UPicIOSApp.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gee1k/uPic. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bd83fc60`: ios,ui): prevent 0xdead10cc background lock crash and History context menu flicker. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Apps/iOS/UPicIOSApp.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
            switch value {
            case .active:
                delegate.cancelBackgroundDrain()
                AppEnvironment.model?.setForegroundActive(true)
                if let model = AppEnvironment.model {
                    delegate.beginForegroundActivation(model: model)
            case .inactive:
                AppEnvironment.model?.setForegroundActive(false)
            case .background:
                AppEnvironment.model?.setForegroundActive(false)
                if let model = AppEnvironment.model {
                    delegate.beginBackgroundDrain(model: model)
                }
            @unknown default:
                break
    private var foregroundActivationTask: Task<Void, Never>?
    private var backgroundDrainTask: Task<Void, Never>?
    private var backgroundTaskID: UIBackgroundTaskIdentifier = .invalid

    func beginForegroundActivation(model: AppModel) {
        foregroundActivationTask?.cancel()
        foregroundActivationTask = Task { @MainActor [weak self] in
            await model.prepareAutomaticSync()
            guard !Task.isCancelled else { return }
            UPicWidgetSnapshotPublisher.shared.publish(from: model)
            s
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
            if value == .active {
                Task {
                    await AppEnvironment.model?.prepareAutomaticSync()
                    if let model = AppEnvironment.model {
                        UPicWidgetSnapshotPublisher.shared.publish(from: model)
                    }
            } else if value == .background, let model = AppEnvironment.model {
                UPicWidgetSnapshotPublisher.shared.publish(from: model, force: true)
            if let model = AppEnvironment.model {
            await AppEnvironment.model?.refresh()
                UPicWidgetSnapshotPublisher.shared.publish(from: model)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bd83fc60` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T02:55:10.618Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796525710618",
    "title": "ios,ui): prevent 0xdead10cc background lock crash and History context menu flick",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gee1k/uPic",
    "source_uri": "https://github.com/gee1k/uPic",
    "source_version": "HEAD",
    "content_hash": "d5a5c0a4413ca83b93ad37d9beea7ac2363c14b1a7668461792d9f52d87b39a3"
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
        "Harvested/verified timestamp recorded: 2026-12-06T02:55:10.618Z"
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
  "auth_token": "171f651984f40c57045c5d72190506dfbb9965dfed5058176e905d68c2241d09"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
