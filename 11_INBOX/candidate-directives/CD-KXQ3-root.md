# Candidate Directive: [CD-KXQ3] 打通嵌套 root 子项与符号链接父路径的旧副本提权清理

<!-- PROVENANCE_START
{
  "source_repository": "wzh4869/AppPorts",
  "source_url": "https://github.com/wzh4869/AppPorts",
  "source_version": "5b953b76",
  "license": "GPL-3.0",
  "timestamp": "2026-12-22T18:05:20.188Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-wzh4869-appports",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wzh4869/AppPorts](https://github.com/wzh4869/AppPorts) (Revision: `5b953b76`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-22T18:05:20.188Z`  
> **Learning ID**: `learn-github-wzh4869-appports`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `AppPorts/Services/DataCleanupResolution.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wzh4869/AppPorts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b802655b`: cleanup): 打通嵌套 root 子项与符号链接父路径的旧副本提权清理. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `AppPorts/Services/DataCleanupResolution.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    static func requiresAdministrator(_ transfer: DataTransferRecord, currentUID: uid_t = geteuid()) -> Bool {
        guard transfer.mode == .symlink, transfer.isDataSwitchComplete, currentUID != 0,
        return containsEntryRequiringAdministrator(at: actual, currentUID: currentUID)
    }

    /// 检查旧副本根目录、不可写父目录或其子树内是否存在非当前用户（如 root）拥有
    /// 或因权限拒绝无法展开的条目。只做 `lstat` 与目录枚举，绝不跟随符号链接。
    static func containsEntryRequiringAdministrator(at url: URL, currentUID: uid_t = geteuid()) -> Bool {
        guard currentUID != 0 else { return false }
        let parentPath = url.deletingLastPathComponent().resolvingSymlinksInPath().path
        var parentInfo = stat()
        if lstat(parentPath, &parentInfo) == 0,
           parentInfo.st_uid == 0,
           access(parentPath, W_OK) != 0 {
            return true
        }
        var pending: [String] = [url.path]
        while let currentPath = pending.popLast() {
            var info = stat()
            guard lstat(currentPath, &info) == 0 else {
                if errno == EACCES || errno == EPERM { return true }
                continue
            }
            if info.st_uid == 0 || info.st_uid != currentUID {
                ret
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    static func requiresAdministrator(_ transfer: DataTransferRecord) -> Bool {
        guard transfer.mode == .symlink, transfer.isDataSwitchComplete, geteuid() != 0,
        var info = stat()
        return lstat(actual.path, &info) == 0 && info.st_uid == 0
        let detail = DataCleanupResolution.requiresAdministrator(transfer) && Self.isPermissionFailure(underlying)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b802655b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T18:05:20.186Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797962720186",
    "title": "打通嵌套 root 子项与符号链接父路径的旧副本提权清理",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "wzh4869/AppPorts",
    "source_uri": "https://github.com/wzh4869/AppPorts",
    "source_version": "HEAD",
    "content_hash": "46c1b50aa987d0f997bf96dfbbaca827985dc76a7e691ebd5b29b666ca2c1c39"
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
        "Harvested/verified timestamp recorded: 2026-12-22T18:05:20.186Z"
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
  "auth_token": "7a9cc11690c90ef9af0226fd4b4a51e63f92afe17944d1354f2ebc240fc71508"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
