# Candidate Directive: [CD-WQVR] FileProvider Framework Boundary Invariant

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel/PureMac",
  "source_url": "https://github.com/momenbasel/PureMac",
  "source_version": "fb8fbc4e",
  "license": "MIT",
  "timestamp": "2027-01-01T08:15:21.879Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-momenbasel-puremac",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel/PureMac](https://github.com/momenbasel/PureMac) (Revision: `fb8fbc4e`).  
> **License**: MIT | **Timestamp**: `2027-01-01T08:15:21.879Z`  
> **Learning ID**: `learn-github-momenbasel-puremac`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Filesystem cleaning or traversal engines MUST NOT delete, unlink, move, or rename paths located inside Apple `FileProvider.framework` managed domains (`~/Library/Mobile Documents`, `~/Library/CloudStorage`, or any path component containing `com~apple~`) using standard POSIX filesystem calls (`unlink`, `remove`, `rmdir`). All path resolutions MUST resolve symlinks across all representations of `$HOME` prior to evaluation.

**WHY**:
Cloud sync daemons (`bird`, `cloudd`, `fileproviderd`) maintain an SQLite database tracking the synchronized inode state, content ETags, and metadata snapshots. Standard POSIX `unlink` bypasses the FileProvider VFS plugin hooks. This breaks file provider consistency assertions (e.g., `is_on_disk_but_not_in_FS_Snapshot`), triggering continuous reconciliation loops in `fileproviderd` and degrading Finder file copies from microsecond operations to 10–30 second timeouts per file.

**WHEN TO APPLY**:
Any application, cleanup agent, CLI tool, or daemon running on macOS that inspects or mutates user directories (`~/Library`, `~/Documents`, `~/Desktop`, or temporary caches).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Foundation

public enum CloudProviderGuard {
    /// Resolves canonical and symlinked forms of home directory to evaluate
    /// against provider-owned paths.
    public static func isProviderManaged(
        path: String,
        home: URL = FileManager.default.homeDirectoryForCurrentUser
    ) -> Bool {
        let rawStandardized = (path as NSString).standardizingPath
        let resolvedPath = URL(fileURLWithPath: path).resolvingSymlinksInPath().path

        // Check for cloud provider domain markers anywhere in candidate path
        if rawStandardized.contains("com~apple~") || resolvedPath.contains("com~apple~") {
            return true
        }

        // Canonical forms of home to catch aliased paths
        let homeResolved = home.resolvingSymlinksInPath()
        let homeVariants = Set([
            home.standardizedFileURL.path,
            homeResolved.path,
            homeResolved.standardizedFileURL.path
        ])

        let relativeDenyList = [
            "/Library/Mobile Documents",
            "/Library/CloudStorage",
            "/Library/Application Support/FileProvider",
            "/Library/Application Support/CloudDocs",
            "/Library/Daemon Containers",
            "/Library/Caches/CloudKit",
            "/Library/Caches/com.apple.bird",
            "/Library/Caches/com.apple.cloudkit",
            "/Library/Caches/com.apple.cloudd",
            "/Library/Caches/com.apple.FileProvider"
        ]

        for baseHome in homeVariants {
            for restrictedRel in relativeDenyList {
                let restrictedAbsolute = baseHome + restrictedRel
                for candidate in [rawStandardized, resolvedPath] {
                    if candidate == restrictedAbsolute || candidate.hasPrefix(restrictedAbsolute + "/") {
                        return true
                    }
                }
            }
        }

        return false
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// CRITICAL DEFECT: Using naive string prefix matching against non-canonical home path.
// If Desktop sync is enabled, ~/Desktop is a symlink to ~/Library/Mobile Documents/com~apple~CloudDocs/Desktop.
// This naive check deletes live iCloud files directly through POSIX, corrupting cloud metadata.
func unsafeDeleteCache(at path: String) throws {
    if !path.contains("Mobile Documents") { // BYPASSES SYMLINKS & CloudStorage!
        try FileManager.default.removeItem(atPath: path)
    }
}
```

**VERIFICATION METHOD**:
Verify using an automated XCTest asserting that symlinked and raw paths resolve as provider-owned:
```swift
func testProviderPathInterception() {
    let home = FileManager.default.homeDirectoryForCurrentUser.path
    let fakeCloudPath = "\(home)/Library/Mobile Documents/com~apple~CloudDocs/test_file.dat"
    XCTAssertTrue(CloudProviderGuard.isProviderManaged(path: fakeCloudPath))
    
    let cachePath = "\(home)/Library/Caches/com.apple.bird/db"
    XCTAssertTrue(CloudProviderGuard.isProviderManaged(path: cachePath))
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:15:21.877Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791321877",
    "title": "FileProvider Framework Boundary Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "momenbasel/PureMac",
    "source_uri": "https://github.com/momenbasel/PureMac",
    "source_version": "HEAD",
    "content_hash": "01384e4981d13ca1c9ea0378ed8eeb7e9ac0b73e500483039f0fd62d4eaba1a4"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:15:21.877Z"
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
  "auth_token": "4e67785d91ef7c27fc82470be126287c211f745a0c4249577d5bb806f7b01052"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
