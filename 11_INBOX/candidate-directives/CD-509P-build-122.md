# Candidate Directive: [CD-509P] 修复受保护应用管理员授权卡死、阶段误报与前台重试问题（Build 122）

<!-- PROVENANCE_START
{
  "source_repository": "wzh4869/AppPorts",
  "source_url": "https://github.com/wzh4869/AppPorts",
  "source_version": "77590941",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T21:50:29.533Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-wzh4869-appports",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wzh4869/AppPorts](https://github.com/wzh4869/AppPorts) (Revision: `77590941`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T21:50:29.533Z`  
> **Learning ID**: `learn-github-wzh4869-appports`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.agents/notes/implemented/bug-fix/2026-10-20-root应用迁移授权.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wzh4869/AppPorts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e6f80bab`: transfer): 修复受保护应用管理员授权卡死、阶段误报与前台重试问题（Build 122）. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/notes/implemented/bug-fix/2026-10-20-root应用迁移授权.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
`retryTransfer` 默认作为后台维护路径，不弹授权框；前台异常恢复弹窗（`AppMigrationTaskRecoveryView`）显式传入 `allowsAdministratorPrompt: true` 以允许用户主动重试时重新获得授权机会，同时用户直接再次发起迁移也会通过 start/resume 获得授权机会；交换完成但清理待授权的事务仍保留原记录和基线。恢复格式与原件位置不变。

> 后续演进：关于管理员授权执行器改为独立可取消 `/usr/bin/osascript` 子进程（两阶段超时与标记文件协作）、提权判定扩展至 App Store 与非当前用户属主应用、以及「App 管理」权限前置引导，见[管理员授权可取消、分阶段超时与受保护应用重试](../../implemented/bug-fix/2026-12-04-管理员授权可取消与受保护应用重试.md)。
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
`retryTransfer` 是后台维护路径，不弹授权框。用户主动重试迁移会通过 start/resume 再次获得授权机会；交换完成但清理待授权的事务仍保留原记录和基线。恢复格式与原件位置不变。
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e6f80bab` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T21:50:29.531Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796507429531",
    "title": "修复受保护应用管理员授权卡死、阶段误报与前台重试问题（Build 122）",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "wzh4869/AppPorts",
    "source_uri": "https://github.com/wzh4869/AppPorts",
    "source_version": "HEAD",
    "content_hash": "5ca14e468c0cbbf12352613fec700bda4a99e205cf33355c612253e3f08609c1"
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
        "Harvested/verified timestamp recorded: 2026-12-05T21:50:29.531Z"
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
  "auth_token": "bfa8d599c26c750459a4b6d62cc5159de87c68e4ccc2a09ea9e292b11ec7bc88"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
