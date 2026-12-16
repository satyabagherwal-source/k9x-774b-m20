# Candidate Directive: [CD-DX73] Asymmetric Text Deletion Normalization

<!-- PROVENANCE_START
{
  "source_repository": "pierridotite/mobile-agent-testers",
  "source_url": "https://github.com/pierridotite/mobile-agent-testers",
  "source_version": "9c921cbf",
  "license": "MIT",
  "timestamp": "2026-12-16T10:21:57.711Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pierridotite-mobile-agent-testers",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) (Revision: `9c921cbf`).  
> **License**: MIT | **Timestamp**: `2026-12-16T10:21:57.711Z`  
> **Learning ID**: `learn-github-pierridotite-mobile-agent-testers`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When recording and replaying autonomous text-field entry over platform UI automation drivers, clearing an editable text field MUST NOT be stored or executed as a simple `"eraseText"` without preserving cursor boundary positioning, NOR can clearing be performed by blindly tapping the geometrical center of the element. Tooling MUST tap the terminal end of the field text or select-all prior to key-code deletion.

**WHY**:
Tapping the center (`(x1+x2)/2, (y1+y2)/2`) of an `EditText` containing a long multi-word string lands the insertion caret in the middle of the text. Sending `KEYCODE_DEL` or `eraseText(N)` from this intermediate point only erases the prefix or midsection, corrupting the subsequent typed input and failing the determinism contract of automated replays.

**WHEN TO APPLY**:
Mobile and desktop agent shims automating UI inputs (Android `adb`, iOS `WDA`/`simctl`, Web Playwright/Puppeteer) where fields contain pre-existing or seed data.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# High-precision cursor clearance invariant
import subprocess
from typing import Tuple

def clear_field_deterministic(adb_runner, bounds: Tuple[int, int, int, int], text_length: int) -> None:
    """Taps the visual end of the input field to position the cursor before sending deletion sweeps."""
    x1, y1, x2, y2 = bounds
    # Tap the right boundary (minus padding) to guarantee caret lands at the string terminus
    target_x = max(x1, x2 - 12)
    target_y = (y1 + y2) // 2

    # Step 1: Position caret at the right end of the text
    adb_runner(["shell", "input", "tap", str(target_x), str(target_y)])
    
    # Step 2: Fallback keyevent to ensure cursor is at absolute end
    adb_runner(["shell", "input", "keyevent", "KEYCODE_MOVE_END"])
    
    # Step 3: Emit precise backspace deletions matching character count + safety margin
    delete_events = ["67"] * (text_length + 5)  # 67 is KEYCODE_DEL
    chunk_size = 50
    for i in range(0, len(delete_events), chunk_size):
        adb_runner(["shell", "input", "keyevent", *delete_events[i:i + chunk_size]])
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Tapping element center before clearing
def clear_field_naive(adb_runner, bounds):
    cx = (bounds[0] + bounds[2]) // 2
    cy = (bounds[1] + bounds[3]) // 2
    adb_runner(["shell", "input", "tap", str(cx), str(cy)])  # Caret lands mid-string!
    adb_runner(["shell", "input", "keyevent", "67", "67", "67"])
```

**VERIFICATION METHOD**:
Verify trace generator captures field offset `at`:
```python
def test_trace_generation_records_tap_offset_before_erase(recorded_steps):
    for i in range(len(recorded_steps) - 1):
        if recorded_steps[i+1]["action"]["kind"] == "eraseText":
            assert recorded_steps[i]["action"]["kind"] == "tapOn"
            assert "at" in recorded_steps[i]["action"], "Pre-erase tap must store precise offset 'at'"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T10:21:57.710Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797416517710",
    "title": "Asymmetric Text Deletion Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pierridotite/mobile-agent-testers",
    "source_uri": "https://github.com/pierridotite/mobile-agent-testers",
    "source_version": "HEAD",
    "content_hash": "5c08ec28a1740bfc127dea7c93515fc2b76a355d3638f018218a55cdeed32eb6"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T10:21:57.710Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "2a178d71afaf4814bf8acd65389e5806c0d38246c51e7e93b60bb8910c20e369"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
