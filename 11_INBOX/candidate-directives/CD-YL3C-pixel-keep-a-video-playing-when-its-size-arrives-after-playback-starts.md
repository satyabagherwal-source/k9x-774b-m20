# Candidate Directive: [CD-YL3C] pixel: keep a video playing when its size arrives after playback starts

<!-- PROVENANCE_START
{
  "source_repository": "zenbu-labs-terminal-browser-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T00:51:11.921Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zenbu-labs-terminal-browser-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zenbu-labs-terminal-browser-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T00:51:11.921Z`  
> **Learning ID**: `LEARN-EVO-zenbu-labs-terminal-browser-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pixel/engine/crates/pixel-video/src/avfoundation/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zenbu-labs/terminal-browser. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `083e8c1e`: pixel: keep a video playing when its size arrives after playback starts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `pixel/engine/crates/pixel-video/src/avfoundation/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    // An output added just after playback starts can stop giving frames about a second in, so add it before anything can play.
    let output = video_output(None);
    unsafe { item.addOutput(&output) };
        output,
        output_size: None,
        on_screen: false,
    output: Retained<AVPlayerItemVideoOutput>,
    output_size: Option<(u32, u32)>,
    on_screen: bool,
    fn replace_output(&mut self, size: (u32, u32)) {
        let output = video_output(Some(size));
        unsafe {
            self.item.addOutput(&output);
            self.item.removeOutput(&self.output);
        self.output = output;
        self.output_size = Some(size);
    }
}

fn video_output(size: Option<(u32, u32)>) -> Retained<AVPlayerItemVideoOutput> {
    let format = NSNumber::numberWithUnsignedInt(kCVPixelFormatType_32BGRA);
    let iosurface = NSDictionary::<NSString, AnyObject>::new();
    let mut keys: Vec<&NSString> = unsafe { vec![ns(kCVPixelBufferPixelFormatTypeKey), ns(kCVPixelBufferIOSurfacePropertiesKey)] };
    let mut values: Vec<&AnyObject> = vec![&format, &iosurface];
    let size = size.map(|(width, height)| (NSNumber::numberWithUnsignedInt(width), NSNumber::numberWithUnsignedInt(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        output: None,
    output: Option<(Retained<AVPlayerItemVideoOutput>, (u32, u32))>,
    fn attach_output(&mut self, width: u32, height: u32) {
        let format = NSNumber::numberWithUnsignedInt(kCVPixelFormatType_32BGRA);
        let w = NSNumber::numberWithUnsignedInt(width);
        let h = NSNumber::numberWithUnsignedInt(height);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T00:51:12.069Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798159872069",
    "title": "pixel: keep a video playing when its size arrives after playback starts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zenbu-labs-terminal-browser-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "add694a35c88dcec68a7008e366b5a106fb1439a2ce30ddfd90650c42b179b50"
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
        "Harvested/verified timestamp recorded: 2026-12-25T00:51:12.069Z"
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
  "auth_token": "392d87fe1144749bebe82c7835697763a57c24ce731d00b25ef4683bda5885c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
