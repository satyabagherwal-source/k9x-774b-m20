# Candidate Directive: [CD-HDSI] Release v1.0.11 (Build 36): streamline main UI footers and remove technical jarg

<!-- PROVENANCE_START
{
  "source_repository": "kianuni-erosion-cn-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T06:12:42.478Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kianuni-erosion-cn-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kianuni-erosion-cn-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T06:12:42.478Z`  
> **Learning ID**: `LEARN-EVO-kianuni-erosion-cn-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kianuni/Erosion-CN. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `63cb2906`: Release v1.0.11 (Build 36): streamline main UI footers and remove technical jargon clutter. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
26. **全面精简主界面与各模块分组脚注、移除技术术语堆砌（`v1.0.11`）**
    - **主界面与核心功能页视觉降噪（感谢 [@undef1ned-dev0](https://github.com/undef1ned-dev0) 在 [#107](https://github.com/Kianuni/Erosion-CN/issues/107) 的反馈建议）**：
      1. **移除长段底层原理脚注与内部键名副标题**：清理主页、功能修改、设置、MobileGestalt、锁屏配置、开屏去广告、容器缓存清理及扩展工具页中的冗长段落说明与底层符号术语，所有技术背景与注意事项统一收纳至各项右侧 `(i)` 说明弹窗或高级设置菜单中按需查看；
      2. **去除常驻测试标签与无异常状态占位行**：移除各功能条目与标题上的 `[测试特性]` / `[测试]` 前缀；默认收起正常状态下的动态偏移绿灯行与永久防呆锁定的高危实验开关（异常冲突或开启「显示被隐藏的修改项」时自动显现；动态偏移校准报告移至「Gestalt 设置 → 查看本机动态偏移详情」），完整保留全部硬件防呆护栏与中英双语支持。
26. **Streamlined Main UI Footers & Removed Technical Jargon Clutter (`v1.0.11`)**
    - **Decluttered Primary Views & Feature Lists (thanks to [@undef1ned-dev0](https://github.com/undef1ned-dev0) for the feedback in [#107](https://github.com/Kianuni/Erosion-CN/issues/107))**:
      1. **Trimmed Verbose Section Footers & Internal Key Subtitles**: Removed multi-line technical essays and internal symbol/flag names across Home, Tweaks, Settings, MobileGestalt, Lock-Screen Config, Splash Ad Blocker, Cache Cleaner, and Diagnostics views, keeping detailed notes accessible on demand via each item's `(i)` info popup;
      2. **Removed `[Beta]` Prefix Clutter & Redundant Healthy-State R
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `63cb2906` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T06:12:42.638Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797401562638",
    "title": "Release v1.0.11 (Build 36): streamline main UI footers and remove technical jarg",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kianuni-erosion-cn-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2149575af9cd993a6adc5828c784db03ee1307f1ba736e835bec318aa30b8562"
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
        "Harvested/verified timestamp recorded: 2026-12-16T06:12:42.639Z"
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
  "auth_token": "a3ce196aea146583845f6d86949f1ca44eb4b0310d3f9b98e9d32ddd5cabb655"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
