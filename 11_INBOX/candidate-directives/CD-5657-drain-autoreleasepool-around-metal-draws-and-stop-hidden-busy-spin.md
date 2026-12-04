# Candidate Directive: [CD-5657] drain autoreleasepool around Metal draws and stop hidden busy-spin

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc/blaze",
  "source_url": "https://github.com/indexable-inc/blaze",
  "source_version": "67998a57",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T23:54:55.195Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-indexable-inc-blaze",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc/blaze](https://github.com/indexable-inc/blaze) (Revision: `67998a57`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T23:54:55.195Z`  
> **Learning ID**: `learn-github-indexable-inc-blaze`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/blaze-shell/src/main.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8e1779db`: blaze-shell): drain autoreleasepool around Metal draws and stop hidden busy-spin. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/blaze-shell/src/main.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Runloop wait timeout for the custom macOS event loop.
/// Hidden, minimized, or occluded windows never spin at `0.0` even while `dirty` is set, because
/// painting is skipped until the window is shown again (`0.0` while hidden caused a 100%-CPU spin).
#[cfg_attr(not(target_os = "macos"), allow(dead_code))]
const fn event_poll_timeout_secs(dirty: bool, is_not_shown: bool) -> f64 {
    if is_not_shown {
        0.1
    } else if dirty {
        0.0
    } else {
        0.008
    }
}

#[cfg(test)]
mod event_loop_tests {
    use super::event_poll_timeout_secs;

    #[test]
    fn dirty_hidden_window_does_not_busy_spin() {
        // When the window is hidden, minimized, or occluded, painting is skipped so `dirty` stays
        // true; returning `0.0` would spin `nextEventMatchingMask` at 100% CPU.
        assert!(event_poll_timeout_secs(true, true) > 0.0);
        assert!(event_poll_timeout_secs(false, true) > 0.0);
        assert_eq!(event_poll_timeout_secs(true, false), 0.0);
        assert!(event_poll_timeout_secs(false, false) > 0.0);
    }
}

        NSPasteboard, NSPasteboardTypeString, NSResponder, NSView, NSWindow, NSWindowOcclusionState,
        NSWindowStyleMask, NSWind
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        NSPasteboard, NSPasteboardTypeString, NSResponder, NSView, NSWindow, NSWindowStyleMask,
        NSWindowTitleVisibility,
            if traffic_lights_shown != Some(lights) {
                set_traffic_lights_visible(&window, lights);
                traffic_lights_shown = Some(lights);
            }
                let until = NSDate::dateWithTimeIntervalSinceNow(if dirty { 0.0 } else { 0.008 });
                break;
            if is_hidden_or_min {
            if cur_fp_rev != last_folder_proc_rev
                || last_folder_poll.elapsed() >= core::time::Duration::from_millis(1200)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8e1779db` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T23:54:55.193Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796428495193",
    "title": "drain autoreleasepool around Metal draws and stop hidden busy-spin",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "indexable-inc/blaze",
    "source_uri": "https://github.com/indexable-inc/blaze",
    "source_version": "HEAD",
    "content_hash": "3a16f760f60e8f2e3f819619e98b7eb5e557f78cd15ee565b186acd1dec63278"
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
        "Harvested/verified timestamp recorded: 2026-12-04T23:54:55.193Z"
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
  "auth_token": "dd5edf311f4f675d7f52ad1b3f85afe2fa92c7efad771daf8c5dacf7ca41d34c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
