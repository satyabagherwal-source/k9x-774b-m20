# Candidate Directive: [CD-L860] cleanup): 打通嵌套 root 子项与符号链接父路径的旧副本提权清理

<!-- PROVENANCE_START
{
  "source_repository": "wzh4869-appports-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T18:05:33.508Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-wzh4869-appports-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wzh4869-appports-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T18:05:33.508Z`  
> **Learning ID**: `LEARN-EVO-wzh4869-appports-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T18:05:33.719Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797962733719",
    "title": "cleanup): 打通嵌套 root 子项与符号链接父路径的旧副本提权清理",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "wzh4869-appports-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "eb324d34472d9c5e0e01e6c4dfb93acd534adbba5def07cd1d7e1c37df6f34ef"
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
        "Harvested/verified timestamp recorded: 2026-12-22T18:05:33.719Z"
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
  "auth_token": "e25ab09262e856ca657b58d47ddf9e2d53362810112cf86d51819e021fde3b67"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
