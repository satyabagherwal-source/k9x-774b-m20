# Candidate Directive: [CD-Z9DP] iOS): build ContainedModalProvider on a core RNSContainedModalPresentationContex

<!-- PROVENANCE_START
{
  "source_repository": "software-mansion-react-native-screens-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T02:44:57.895Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-software-mansion-react-native-screens-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [software-mansion-react-native-screens-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T02:44:57.895Z`  
> **Learning ID**: `LEARN-EVO-software-mansion-react-native-screens-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/src/tests/single-feature-tests/contained-modal/test-contained-modal-lifecycle-events-ios/scenario.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in software-mansion/react-native-screens. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `037604d0`: iOS): build ContainedModalProvider on a core RNSContainedModalPresentationContextWrapperView. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/src/tests/single-feature-tests/contained-modal/test-contained-modal-lifecycle-events-ios/scenario.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
dismissed programmatically. Also verify that pushing a stack screen over the
open modal and popping it produces both full pairs, and that opening a modal
while another one occupies the shared provider is rejected
(`onPresentationRejected`) at once, for both the over-content and the
replacing-content variant.
   - [ ] The log shows exactly four new entries, in order: `onWillDisappear`,
         `onDidDisappear` for the push, then `onWillAppear`, `onDidAppear` for
         the pop.
   - [ ] After popping, the modal is still presented over the provider box and
         "Provider area" is not visible through it.

   - [ ] For the push and the pop the log shows, in order: `onWillDisappear`,
         `onDidDisappear`, `onWillAppear`, `onDidAppear`.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
dismissed programmatically. Also verify the suspension semantics of a stack
screen pushed over the open modal, and that opening a modal while another one
occupies the shared provider is rejected (`onPresentationRejected`) at once,
for both the over-content and the replacing-content variant.
- **Known issue:** when the modal is suspended (another screen is pushed on top
  of the screen hosting the modal), `onDidDisappear` is not called.
   - [ ] The log shows `onWillDisappear` for the push and no `onDidDisappear`
         (see Note), then `onWillAppear` and `onDidAppear` for the restore.
   - [ ] After popping, the modal is still presented over the provider box.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `037604d0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T02:44:58.040Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796784298040",
    "title": "iOS): build ContainedModalProvider on a core RNSContainedModalPresentationContex",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "software-mansion-react-native-screens-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "52f21f26ea6c66dacfc86925e01419a1d167e83c3ab4d354e48cc5154520aa64"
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
        "Harvested/verified timestamp recorded: 2026-12-09T02:44:58.041Z"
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
  "auth_token": "cc4cf857a9fa203f1b35712efbce8a363d6a7d87d0d55b131e027270d5f25cb2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
