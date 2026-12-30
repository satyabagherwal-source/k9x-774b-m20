# Candidate Directive: [CD-FWS9] Wine 11 engines r36 and r37 take the Wine from highball-engine main 0ec3491 with

<!-- PROVENANCE_START
{
  "source_repository": "gauthierpiarrette/highball",
  "source_url": "https://github.com/gauthierpiarrette/highball",
  "source_version": "7aa738d8",
  "license": "GPL-3.0",
  "timestamp": "2026-12-30T00:59:01.690Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-gauthierpiarrette-highball",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gauthierpiarrette/highball](https://github.com/gauthierpiarrette/highball) (Revision: `7aa738d8`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-30T00:59:01.690Z`  
> **Learning ID**: `learn-github-gauthierpiarrette-highball`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Tests/HighballKitTests/BundledEngineTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gauthierpiarrette/highball. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1c12b238`: Wine 11 engines r36 and r37 take the Wine from highball-engine main 0ec3491 with patches 0055 to 0058 and a MoltenVK with idtech-features. Neither revision has shipped (v0.10.32 carries r34 and r35 only, and the app reads engine manifests from its bundle), so they change in place as on the morning of 2026-12-25. The Wine (build-engine run 51853265097, engine-wine-11.0-20261225T230017Z-main-0055-0058, sha256 ac3212fd, 335,795,010 bytes) adds four patches to the build they had: 0055 lets an msync WaitAll on an abandoned mutex return instead of spinning, 0056 is upstream Wine a55cddce98 (Paul Gofman), RtlVirtualUnwind2 with NULL outputs, one of the changes a player needed for Forza Horizon 4 (highball#268), 0057 runs a rotate or shift with an F2 or F3 prefix under Rosetta as x86 does (Men of War, highball-db#1480), and 0058 lets HB_VK_VENDOR_ID, HB_VK_DEVICE_ID and HB_VK_DRIVER_VERSION change the GPU identity Vulkan reports for an Apple GPU (DOOM Eternal, highball#666), nothing without them. The MoltenVK (build-moltenvk run 51853196073, sha256 07e2d3be, 1,736,932 bytes) is r34's and r35's with idtech-features from #985, nothing unless HB_MVK_IDTECH_FEATURES=1. Its dylib is byte for by. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Tests/HighballKitTests/BundledEngineTests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    /// r36 and r37 are r34 and r35 with one rebuilt Wine, the newer x87 helper and one more MoltenVK patch. The Wine adds
    /// patches 0032 to 0035, 0037, 0043 to 0047 and 0055 to 0058: 0044 (AES-ECB decryption divided by zero, Astroneer,
    /// highball#912), 0045 (HB_MF_SYSMEM_VIDEO=1, Drunken Goddess Reflux, highball#903), 0046 (a TCP socket's port read
    /// again under a content filter, highball#953), 0047 (no wineserver assert when TCP sockets change state during a
    /// table read), 0055 (an msync WaitAll on an abandoned mutex returns), 0056 (upstream RtlVirtualUnwind2 with NULL
    /// outputs, highball#268), 0057 (F2 and F3 on a rotate or shift under Rosetta, highball-db#1480) and 0058
    /// (HB_VK_VENDOR_ID and its companions, highball#666). The helper is athei's x87sidecar at 052944f with x87sidecar
    /// patch 0003, which Age of Empires IV's 0032 and 0043 need. The MoltenVK adds idtech-features (HB_MVK_IDTECH_FEATURES=1,
    /// highball#985) to r34's and r35's patches. Nothing else differs, not even the Steam browser defaults or the
    /// Direct3D 9 rule, so only those three download.
    func testR36AndR37AreR34AndR35WithTheNewWineX87HelperAndMoltenVK()
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    /// r36 and r37 are r34 and r35 with one rebuilt Wine and the newer x87 helper. The Wine adds patches 0032 to 0035,
    /// 0037 and 0043 to 0047: 0044 (AES-ECB decryption divided by zero, Astroneer, highball#912), 0045
    /// (HB_MF_SYSMEM_VIDEO=1, Drunken Goddess Reflux, highball#903), 0046 (a TCP socket's port read again under a content
    /// filter, highball#953) and 0047 (no wineserver assert when TCP sockets change state during a table read). The helper
    /// is athei's x87sidecar at 052944f with x87sidecar patch 0003, which Age of Empires IV's 0032 and 0043 need. Nothing
    /// else differs, not even the Steam browser defaults or the Direct3D 9 rule, so only those two download.
    func testR36AndR37AreR34AndR35WithTheNewWineAndX87Helper() throws {
            XCTAssertEqual(wine.sha256, "5b164caf057aa6900e95c5ed82c4c2723c432fdcd465a237e53ed41e20834db9")
            XCTAssertEqual(wine.size, 335_793_431)
                           "https://github.com/gauthierpiarrette/highball-engine/releases/download/engine-wine-11.0-20261225T104927Z-main-0043-0046-0047/engine-wine-11.0-20261225T104927Z-main-0043-0046-0047.tar.gz")
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1c12b238` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T00:59:01.687Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798592341687",
    "title": "Wine 11 engines r36 and r37 take the Wine from highball-engine main 0ec3491 with",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gauthierpiarrette/highball",
    "source_uri": "https://github.com/gauthierpiarrette/highball",
    "source_version": "HEAD",
    "content_hash": "7fb9fbe5b0f0a5012d13b307f61bdea5bdc53bc83d67f85575f5a625b775b6ae"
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
        "Harvested/verified timestamp recorded: 2026-12-30T00:59:01.687Z"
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
  "auth_token": "6e47e0035163b2fffcaa1f313ffe3709d9f5a51a9ed0b76831c20950a50485da"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
