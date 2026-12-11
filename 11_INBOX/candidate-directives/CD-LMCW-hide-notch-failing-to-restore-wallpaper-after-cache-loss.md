# Candidate Directive: [CD-LMCW] Hide Notch failing to restore wallpaper after cache loss

<!-- PROVENANCE_START
{
  "source_repository": "jacklandrin/OnlySwitch",
  "source_url": "https://github.com/jacklandrin/OnlySwitch",
  "source_version": "16172b20",
  "license": "MIT",
  "timestamp": "2026-12-11T04:29:40.592Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-jacklandrin-onlyswitch",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jacklandrin/OnlySwitch](https://github.com/jacklandrin/OnlySwitch) (Revision: `16172b20`).  
> **License**: MIT | **Timestamp**: `2026-12-11T04:29:40.592Z`  
> **Learning ID**: `learn-github-jacklandrin-onlyswitch`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Modules/Sources/AppFeature/EverySwitch/TopNotchSwitch.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jacklandrin/OnlySwitch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bb8301a4`: Hide Notch failing to restore wallpaper after cache loss. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Modules/Sources/AppFeature/EverySwitch/TopNotchSwitch.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        guard let store = wallpaperStore,
              let screen = getScreenWithMouse(),
              let path = NSWorkspace.shared.desktopImageURL(for: screen) else { return false }
        return store.isProcessedWallpaper(path)
    private var wallpaperStore: TopNotchWallpaperStore? {
        myAppPath.map { TopNotchWallpaperStore(appDirectory: URL(fileURLWithPath: $0)) }
    }

    /// Restores the wallpaper from the current screen's processed one. Falls back
    /// through the recorded source, the cached original, and the system default so
    /// a deleted cache (e.g. after reinstalling) can't leave the black bar stuck.
        guard let store = wallpaperStore,
              let screen = getScreenWithMouse(),
              let current = NSWorkspace.shared.desktopImageURL(for: screen) else { return false }
        guard store.isProcessedWallpaper(current) else { return true }

        for candidate in store.restoreCandidates(for: current) {
            if setDesktopImageURL(url: candidate) {
                Logger.internalSwitch.info("restored wallpaper from \(candidate.path)")
                return true
            }
            Logger.internalSwitch.warning("failed to r
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    private var currentImageName = ""
        let workspace = NSWorkspace.shared
        let appBundleID = Bundle.main.infoDictionary?["CFBundleName"] as! String
        guard let screen = getScreenWithMouse() else {return false}
        guard let path = workspace.desktopImageURL(for: screen) else {return false}
    
        if path.absoluteString.contains("/\(appBundleID)/processed") {
            currentImageName = path.lastPathComponent
            return true
        } else {
            return false
        }
        let originalPath = myAppPath?.appendingPathComponent(string: "original", currentImageName)
        guard let originalPath = originalPath else {return false}
        let success = setDesktopImageURL(url: URL(fileURLWithPath: originalPath))
        if success {
            _ = await currentStatus()
        
        return success
        if let appBundleID = Bundle.main.infoDictionary?["CFBundleName"] as? String,
           let myAppPath,
           path.absoluteString.contains("/\(appBundleID)/original") {
            currentImageName = URL(fileURLWithPath: path.absoluteString).lastPathComponent
            let processdUrl = myAppPath.appendingPathComponent(string:
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bb8301a4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T04:29:40.589Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796963380589",
    "title": "Hide Notch failing to restore wallpaper after cache loss",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "jacklandrin/OnlySwitch",
    "source_uri": "https://github.com/jacklandrin/OnlySwitch",
    "source_version": "HEAD",
    "content_hash": "8db22ac5466a9f2a0a52e4efe4bcb2a571424a28fd57b5eab4900c1e20542012"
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
        "Harvested/verified timestamp recorded: 2026-12-11T04:29:40.589Z"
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
  "auth_token": "dffab55c8bc88d16608359641df12b2238d53aab79a9fa167b2099a498d4d4be"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
