# Candidate Directive: [CD-1ZJL] test(ads): stop ad-event tests deadlocking on iOS 15/16 (RevenueCat/purchases-io

<!-- PROVENANCE_START
{
  "source_repository": "revenuecat-purchases-ios-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T02:09:04.115Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-revenuecat-purchases-ios-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [revenuecat-purchases-ios-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T02:09:04.115Z`  
> **Learning ID**: `LEARN-EVO-revenuecat-purchases-ios-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Tests/UnitTests/Ads/Events/PurchasesAdEventsTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RevenueCat/purchases-ios. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3be0cdeb`: test(ads): stop ad-event tests deadlocking on iOS 15/16 (RevenueCat/purchases-ios_internal#268). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Tests/UnitTests/Ads/Events/PurchasesAdEventsTests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        // Hold ad-event blocks and run them in order with `invokeAllDispatchedAsyncWorkerThreadBlocks()`.
        // Running them inline blocks a Swift concurrency thread, which deadlocks with a single-threaded
        // cooperative pool (iOS 15/16 simulators).
        self.mockOperationDispatcher.shouldInvokeDispatchOnWorkerThreadBlock = false
        await self.mockOperationDispatcher.invokeAllDispatchedAsyncWorkerThreadBlocks()
        await expect { try await self.mockEventsManager.trackedAdEvents }.to(haveCount(1))
        await self.mockOperationDispatcher.invokeAllDispatchedAsyncWorkerThreadBlocks()
        await expect { try await self.mockEventsManager.trackedAdEvents }.to(haveCount(1))
        await self.mockOperationDispatcher.invokeAllDispatchedAsyncWorkerThreadBlocks()
        await expect { try await self.mockEventsManager.trackedAdEvents }.to(haveCount(1))
        await self.mockOperationDispatcher.invokeAllDispatchedAsyncWorkerThreadBlocks()
        await expect { try await self.mockEventsManager.trackedAdEvents }.to(haveCount(1))
        await self.mockOperationDispatcher.invokeAllDispatchedAsyncWorkerThreadBlocks()
        await expect { try await self.mockEvent
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        await expect { try await self.mockEventsManager.trackedAdEvents }.toEventually(haveCount(1))
        await expect { try await self.mockEventsManager.trackedAdEvents }.toEventually(haveCount(1))
        await expect { try await self.mockEventsManager.trackedAdEvents }.toEventually(haveCount(1))
        await expect { try await self.mockEventsManager.trackedAdEvents }.toEventually(haveCount(1))
        await expect { try await self.mockEventsManager.trackedAdEvents }.toEventually(haveCount(1))
        await expect { try await self.mockEventsManager.trackedAdEvents }.toEventually(haveCount(1))
        await expect { try await self.mockEventsManager.trackedAdEvents }.toEventually(haveCount(1))
        await expect { try await self.mockEventsManager.trackedAdEvents }.toEventually(haveCount(1))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3be0cdeb` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T02:09:04.302Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796263744302",
    "title": "test(ads): stop ad-event tests deadlocking on iOS 15/16 (RevenueCat/purchases-io",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "revenuecat-purchases-ios-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "dcdb9d257ce98f6f4b18046ac0a7309ffc1c51cb71ed213ce9822ee35bad7184"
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
        "Harvested/verified timestamp recorded: 2026-12-03T02:09:04.302Z"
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
  "auth_token": "2b08b29cb4810d7bf2f7eaf162649029b91d35b4681568dfce71095eabb0001d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
