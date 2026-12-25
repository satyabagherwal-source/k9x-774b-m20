# Candidate Directive: [CD-YHGI] keep a video playing when its size arrives after playback starts

<!-- PROVENANCE_START
{
  "source_repository": "zenbu-labs/terminal-browser",
  "source_url": "https://github.com/zenbu-labs/terminal-browser",
  "source_version": "083e8c1e",
  "license": "MIT",
  "timestamp": "2026-12-25T00:51:07.362Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zenbu-labs-terminal-browser",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zenbu-labs/terminal-browser](https://github.com/zenbu-labs/terminal-browser) (Revision: `083e8c1e`).  
> **License**: MIT | **Timestamp**: `2026-12-25T00:51:07.362Z`  
> **Learning ID**: `learn-github-zenbu-labs-terminal-browser`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        let iosurface = NSDictionary::<NSString, AnyObject>::new();
        let keys: [&NSString; 4] = unsafe {
            [
                ns(kCVPixelBufferPixelFormatTypeKey),
                ns(kCVPixelBufferWidthKey),
                ns(kCVPixelBufferHeightKey),
                ns(kCVPixelBufferIOSurfacePropertiesKey),
            ]
        };
        let values: [&AnyObject; 4] = [&format, &w, &h, &iosurface];
        let attributes = NSDictionary::from_slices(&keys, &values);
        let output = unsafe {
            AVPlayerItemVideoOutput::initWithPixelBufferAttributes(AVPlayerItemVideoOutput::alloc(), Some(&attributes))
        };
        unsafe { self.item.addOutput(&output) };
        if let Some((old, _)) = self.output.replace((output, (width, height))) {
            unsafe { self.item.removeOutput(&old) };
        if self.seek.as
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `083e8c1e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T00:51:07.361Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798159867361",
    "title": "keep a video playing when its size arrives after playback starts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zenbu-labs/terminal-browser",
    "source_uri": "https://github.com/zenbu-labs/terminal-browser",
    "source_version": "HEAD",
    "content_hash": "c18ecdf90a0db76977e76853ef5b20f51ba1a65290830819b2f6550e63fcb061"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T00:51:07.361Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c20a8dafc450cc7caff31e9f381dee2605225f0f7edc81fc7dcfc38e98f5f92a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
