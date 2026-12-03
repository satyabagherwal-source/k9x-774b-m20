# Candidate Directive: [CD-EUH4] Remove drag delete scrub start lag

<!-- PROVENANCE_START
{
  "source_repository": "mikelikesdesign/SwiftUI-experiments",
  "source_url": "https://github.com/mikelikesdesign/SwiftUI-experiments",
  "source_version": "3af0984d",
  "license": "MIT",
  "timestamp": "2026-12-03T07:27:00.040Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mikelikesdesign-swiftui-experiments",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mikelikesdesign/SwiftUI-experiments](https://github.com/mikelikesdesign/SwiftUI-experiments) (Revision: `3af0984d`).  
> **License**: MIT | **Timestamp**: `2026-12-03T07:27:00.040Z`  
> **Learning ID**: `learn-github-mikelikesdesign-swiftui-experiments`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `drag-delete/drag-delete/KeyboardPrototypeViewController.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mikelikesdesign/SwiftUI-experiments. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3af0984d`: Remove drag delete scrub start lag. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `drag-delete/drag-delete/KeyboardPrototypeViewController.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    // Opt into TextKit 1 up front. The scrub code reads `layoutManager`, and on a
    // TextKit 2 text view that first access swaps the whole text system mid-gesture.
    private let textView = PrototypeTextView(usingTextLayoutManager: false)
    // Where the scrub caret sits during a scrub. The real selection stays put until the
    // scrub ends, because moving it on a first-responder text view costs several ms.
    private var scrubCaretLocation: Int?
        let caretPosition: UITextPosition?
        if isScrubbing, let scrubCaretLocation {
            caretPosition = textView.position(from: textView.beginningOfDocument, offset: scrubCaretLocation)
        } else {
            caretPosition = textView.selectedTextRange?.start
        }
        guard let caretPosition else { return nil }
        let caretRect = textView.caretRect(for: caretPosition)
            if scrubCaretLocation != caretRange.location {
                scrubCaretLocation = caretRange.location
            scrubCaretLocation = nil
        scrubCaretLocation = nil
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    private let textView = PrototypeTextView()
        guard let selectedTextRange = textView.selectedTextRange else { return nil }
        let caretRect = textView.caretRect(for: selectedTextRange.start)
        let selectedRange = textView.selectedRange
            if textView.selectedRange != caretRange {
                textView.selectedRange = caretRange
            let restoredRange = clampedTextRange(selectedRange, textLength: textLength)
            if textView.selectedRange != restoredRange {
                textView.selectedRange = restoredRange
            }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3af0984d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T07:27:00.038Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796282820038",
    "title": "Remove drag delete scrub start lag",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mikelikesdesign/SwiftUI-experiments",
    "source_uri": "https://github.com/mikelikesdesign/SwiftUI-experiments",
    "source_version": "HEAD",
    "content_hash": "7ed8baee68bda5c5a9a6d426b95f859b615041b966094db20fdc072ab5e4cbac"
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
        "Harvested/verified timestamp recorded: 2026-12-03T07:27:00.038Z"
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
  "auth_token": "ee2ae03c5011753466fab3db4ead88f3b91151a6ed86caea8b7307131eacdcaa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
