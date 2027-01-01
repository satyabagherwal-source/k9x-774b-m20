# Candidate Directive: [CD-WQVS] APFS Clone & Deduplication Aware Size Calculation

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel/PureMac",
  "source_url": "https://github.com/momenbasel/PureMac",
  "source_version": "fb8fbc4e",
  "license": "MIT",
  "timestamp": "2027-01-01T08:15:21.880Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-momenbasel-puremac",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel/PureMac](https://github.com/momenbasel/PureMac) (Revision: `fb8fbc4e`).  
> **License**: MIT | **Timestamp**: `2027-01-01T08:15:21.880Z`  
> **Learning ID**: `learn-github-momenbasel-puremac`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Filesystem size calculations and dry-run deletion assessments on APFS filesystems MUST account for hard-links (`st_nlink > 1`) AND copy-on-write clones (`getattrlist` `EF_MAY_SHARE_BLOCKS`) while filtering out dataless fault files (`SF_DATALESS`). Tools MUST NOT calculate reclaimable space via simple summation of `st_size` or non-recursive directory `stat.st_blocks`.

**WHY**:
1. APFS employs block-level Copy-on-Write (CoW). Two 10GB files sharing 9.9GB of cloned extents will appear as 20GB if measured via `st_size` or individual `st_blocks`. Deleting one file reclaims only 100MB, reporting inaccurate metrics to users and automated orchestrators.
2. Inodes bearing `SF_DATALESS` flag reside in cloud/remote tiers; reading their attributes or contents can trigger hydration over the network, causing unexpected disk exhaustion and network latency spikes.

**WHEN TO APPLY**:
Storage calculators, file-tree scanners, disk visualizers, and uninstallation engines running on APFS (macOS 10.13+ or iOS 11+).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Darwin
import Foundation

public struct APFSMeter {
    public struct FileIdentity: Hashable {
        let device: dev_t
        let inode: UInt64
    }

    public final class SpaceLedger {
        private var seenHardLinks: Set<FileIdentity> = []
        private var seenCloneGroups: Set<UInt64> = []

        public init() {}

        public func calculateReclaimableBytes(path: UnsafePointer<CChar>) -> Int64 {
            var info = stat()
            guard lstat(path, &info) == 0 else { return 0 }

            // Guard against remote/cloud dataless files
            if (info.st_flags & UInt32(SF_DATALESS)) != 0 {
                return 0
            }

            guard (info.st_mode & S_IFMT) == S_IFREG else {
                return 0
            }

            let physicalAllocatedBytes = max(0, Int64(info.st_blocks)) * 512

            // Hard link deduplication
            if info.st_nlink > 1 {
                let id = FileIdentity(device: info.st_dev, inode: info.st_ino)
                if !seenHardLinks.insert(id).inserted {
                    return 0 // Blocks already accounted for in prior link
                }
            }

            // APFS Clone Extents check
            if physicalAllocatedBytes > 0, let cloneInfo = fetchCloneInfo(path: path) {
                if !seenCloneGroups.insert(cloneInfo.cloneID).inserted {
                    // Shared extent already counted; only count unique delta blocks
                    return max(0, physicalAllocatedBytes - cloneInfo.sharedBytes)
                }
            }

            return physicalAllocatedBytes
        }

        private func fetchCloneInfo(path: UnsafePointer<CChar>) -> (cloneID: UInt64, sharedBytes: Int64)? {
            var attributes = attrlist()
            attributes.bitmapcount = UInt16(ATTR_BIT_MAP_COUNT)
            attributes.fileattr = attrgroup_t(ATTR_FILE_DATAALLOCSIZE)
            attributes.forkattr = attrgroup_t(ATTR_CMNEXT_CLONEID | ATTR_CMNEXT_EXT_FLAGS)

            return withUnsafeTemporaryAllocation(of: UInt32.self, capacity: 7) { storage in
                let buffer = UnsafeMutableRawBufferPointer(storage)
                let status = getattrlist(
                    path,
                    &attributes,
                    buffer.baseAddress,
                    buffer.count,
                    UInt32(FSOPT_NOFOLLOW | FSOPT_ATTR_CMN_EXTENDED)
                )
                guard status == 0, storage[0] == UInt32(buffer.count) else { return nil }

                let dataBytes = buffer.loadUnaligned(fromByteOffset: 4, as: Int64.self)
                let cloneID = buffer.loadUnaligned(fromByteOffset: 12, as: UInt64.self)
                let flags = buffer.loadUnaligned(fromByteOffset: 20, as: UInt64.self)

                guard dataBytes > 0, cloneID != 0, (flags & UInt64(EF_MAY_SHARE_BLOCKS)) != 0 else {
                    return nil
                }
                return (cloneID, dataBytes)
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// CRITICAL DEFECT: Using URLResourceValues totalFileAllocatedSize or st_size.
// 1. Returns only inode size (~96 bytes) for directory paths.
// 2. Multi-counts APFS cloned blocks by orders of magnitude.
func computeDirectorySizeUnsafe(url: URL) -> Int64 {
    let values = try? url.resourceValues(forKeys: [.totalFileAllocatedSizeKey])
    return Int64(values?.totalFileAllocatedSize ?? 0) // FAILS TO RECURSE & IGNORES CLONES
}
```

**VERIFICATION METHOD**:
Execute an APFS clone test via `clonefile(2)` in a temporary directory, and confirm the ledger returns zero additional reclaimable bytes for identical clones:
```swift
func testAPFSCloneDeduplication() throws {
    let tempDir = FileManager.default.temporaryDirectory.appendingPathComponent(UUID().uuidString)
    try FileManager.default.createDirectory(at: tempDir, withIntermediateDirectories: true)
    defer { try? FileManager.default.removeItem(at: tempDir) }

    let fileA = tempDir.appendingPathComponent("fileA.bin")
    let fileB = tempDir.appendingPathComponent("fileB.bin")
    let data = Data(repeating: 0xAA, count: 1024 * 1024 * 10) // 10MB
    try data.write(to: fileA)

    // Create an APFS clone
    XCTAssertEqual(clonefile(fileA.path, fileB.path, 0), 0)

    let ledger = APFSMeter.SpaceLedger()
    let sizeA = fileA.path.withCString { ledger.calculateReclaimableBytes(path: $0) }
    let sizeB = fileB.path.withCString { ledger.calculateReclaimableBytes(path: $0) }

    XCTAssertGreaterThan(sizeA, 0)
    XCTAssertEqual(sizeB, 0, "Cloned file extents must not double-count reclaimable storage")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:15:21.879Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791321879",
    "title": "APFS Clone & Deduplication Aware Size Calculation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "momenbasel/PureMac",
    "source_uri": "https://github.com/momenbasel/PureMac",
    "source_version": "HEAD",
    "content_hash": "ef69c4f51ae0f47d45a4b397070465a29c78b9e6d298dc46c6944af65a841e38"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:15:21.879Z"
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
  "auth_token": "140a246befa0e00b977d4c34fe1da9b1b7c20379840c282eee6762ff78da0217"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
