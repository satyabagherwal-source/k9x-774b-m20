# Candidate Directive: [CD-0X2B] address PR review on external directory naming

<!-- PROVENANCE_START
{
  "source_repository": "wzh4869/AppPorts",
  "source_url": "https://github.com/wzh4869/AppPorts",
  "source_version": "5cfbf022",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T07:16:10.211Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-wzh4869-appports",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wzh4869/AppPorts](https://github.com/wzh4869/AppPorts) (Revision: `5cfbf022`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T07:16:10.211Z`  
> **Learning ID**: `learn-github-wzh4869-appports`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.agents/notes/implemented/feature/2026-11-30-外置目录名可自定义.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wzh4869/AppPorts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0f08147d`: address PR review on external directory naming. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/notes/implemented/feature/2026-11-30-外置目录名可自定义.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
候选目录必须**解析软链后仍位于 `externalRoot` 之内**。`fileExists` 会跟随软链，若分类目录被换成指向内置盘或另一卷的软链，仅凭存在性判断就会选中它，新迁移会被写到用户所选存储之外。`directoryExists` 因此对候选路径与根目录都做 `resolvingSymlinksInPath()` 后比较。

只有 `.dotFolder` 与 `.custom` 支持自定义目录名（`customizableTypes`）。其余类型的路径在 `~/Library` 之下，迁移后按 `Library` 相对结构平铺到 `<externalRoot>/<相对路径>`，分类目录名由该结构本身决定——对这些类型应用自定义名会让既有迁移整体错位，因此设置页只列出真正生效的两个类型。

`resetAll()` 与 `reset(_:)` 行为一致：清空自定义之前先把每个生效中的名字记进历史。否则已按旧名迁移、但本地软链暂时缺失的目录会失去回退候选，再也不会被识别为「待接回」。

**把所有 12 个类型都做成可配置。** 第一版设置页对 `DataDirType.allCases` 全量开放，但 `applicationSupport`、`preferences`、`containers` 等 10 个类型迁移到 `<externalRoot>/<Library 相对路径>`，分类目录名由该结构决定，输入框改了也不生效。可选做法是让这些类型也读配置名，但那会把既有迁移路径整体挪位，直接违背「改名不影响现存迁移」的前提，因此改为只暴露 `.dotFolder` 与 `.custom`，并在界面上说明其余类型由 `~/Library` 相对结构决定。

**目录名候选只按存在性判断。** 曾如此实现，直到评审指出：分类目录若是逃出 `externalRoot` 的软链，`fileExists` 会跟随它并接受为有效候选，后续迁移写到用户所选存储之外。改为解析软链后校验边界，代价是每次候选判断多一次 `resolvingSymlinksInPath()`。

`AppPortsTests/ExternalDirectoryNamingTests.swift`（24 个用例）覆盖：
- 非法名拒绝（`/`、`:`、`.`、`..`、点开头、首尾空白、换行），空串与全空白表示清除；
- 评审反馈回归：`rejectsSymlinkEscapingRoot` / `acceptsSymlinkInsideRoot`（候选软链的边界校验）、`resetAllRecordsHistory`（全局重置保留回退候选）、`onlyDotFolderAndCustomAreCustomizable`（设置项与实际生效范围一致）。

其中前两条边界测试做过红灯验
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
`AppPortsTests/ExternalDirectoryNamingTests.swift`（20 个用例）覆盖：
- 非法名拒绝（`/`、`:`、`.`、`..`、点开头、首尾空白、换行），空串与全空白表示清除。
本地化：新增 7 条 key，22 种语言全量补齐，`LocalizationAuditTests` 通过；字符串目录为纯插入（952 行新增、0 行删除），未重排既有条目。
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0f08147d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T07:16:10.209Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796282170209",
    "title": "address PR review on external directory naming",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "wzh4869/AppPorts",
    "source_uri": "https://github.com/wzh4869/AppPorts",
    "source_version": "HEAD",
    "content_hash": "3a15ca4d1920bf5a49ce0ed537c052acf7b5466ef5676256a81e2b8d35f51638"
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
        "Harvested/verified timestamp recorded: 2026-12-03T07:16:10.209Z"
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
  "auth_token": "6d90dd06c86195b364f07ca3968822d579119b81a309df7c187b611a11215cf9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
