# Candidate Directive: [CD-1OS2] Cut Preferences memory retention and stop leaking a menu bar monitor

<!-- PROVENANCE_START
{
  "source_repository": "duongductrong/Snapzy",
  "source_url": "https://github.com/duongductrong/Snapzy",
  "source_version": "7c86c2c5",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-08T16:03:00.146Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-duongductrong-snapzy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duongductrong/Snapzy](https://github.com/duongductrong/Snapzy) (Revision: `7c86c2c5`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-08T16:03:00.146Z`  
> **Learning ID**: `learn-github-duongductrong-snapzy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Snapzy/App/MenuBarIconRenderer.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in duongductrong/Snapzy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f2baa4a6`: Cut Preferences memory retention and stop leaking a menu bar monitor. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Snapzy/App/MenuBarIconRenderer.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
  /// Rendered status images keyed by style (+ custom file stamp). Preferences views call
  /// `statusImage(for:)` from view bodies; without this every body evaluation re-decoded
  /// the 3714 px bundled artwork (or the user's PNG) and re-drew it.
  private var statusImageCache: [String: NSImage] = [:]
  /// Small template copy of the bundled mark for in-app chrome (Preferences sidebar tile).
  private var cachedBundledGlyph: NSImage?

  /// 18pt template image for the given style, cached. Falls back to the bundled
    let key = cacheKey(for: style)
    if let cached = statusImageCache[key] { return cached }
    guard let image = renderStatusImage(for: style) else { return nil }
    statusImageCache[key] = image
    return image
  }

  /// The bundled mark rendered once into a small template bitmap (canvas-proportional, so a
  /// SwiftUI `.resizable().scaledToFit()` frame sizes it exactly like the full asset). Using
  /// `Image("MenubarIcon")` directly makes CoreUI keep a 26 MB decoded surface alive.
  func bundledGlyphImage() -> NSImage? {
    if let cachedBundledGlyph { return cachedBundledGlyph }
    guard let source = NSImage(named: "MenubarIcon") else { return nil }
    le
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
  /// 18pt template image for the given style. Falls back to the bundled
    resizedIcon.lockFocus()
    appIcon.draw(
      in: drawRect,
      from: NSRect(origin: .zero, size: appIcon.size),
      operation: .copy,
      fraction: 1.0
    )
    resizedIcon.unlockFocus()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f2baa4a6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T16:03:00.144Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796745780144",
    "title": "Cut Preferences memory retention and stop leaking a menu bar monitor",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "duongductrong/Snapzy",
    "source_uri": "https://github.com/duongductrong/Snapzy",
    "source_version": "HEAD",
    "content_hash": "38aa33b43a714694975825cfa3d2528466a8aa01c6602c1ccadc86ab0b318980"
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
        "Harvested/verified timestamp recorded: 2026-12-08T16:03:00.144Z"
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
  "auth_token": "db6a98c019ac2af32e4a2e93feb6baee8c0284140af451384e3c4b981309ab59"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
