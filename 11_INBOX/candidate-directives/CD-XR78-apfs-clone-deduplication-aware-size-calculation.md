# Candidate Directive: [CD-XR78] APFS Clone & Deduplication Aware Size Calculation

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:16:08.741Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:16:08.741Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:16:08.948Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791368948",
    "title": "APFS Clone & Deduplication Aware Size Calculation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "momenbasel-puremac-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "497c57ecda838d089626320275aa3330f36a2d5c5151334fc20a55694b9ea97c"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2027-01-01T08:16:08.948Z"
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
  "auth_token": "7242f8accdf0e8e12ec542cbeb3ed08af4bbb2b004465679b28327c810dae9e4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
