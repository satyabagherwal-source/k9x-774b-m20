# Candidate Directive: [CD-9JVW] avoid leaked frame tasks and redundant transform writes

<!-- PROVENANCE_START
{
  "source_repository": "tencent-tds-kuiklyui-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T21:43:46.188Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tencent-tds-kuiklyui-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tencent-tds-kuiklyui-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T21:43:46.188Z`  
> **Learning ID**: `LEARN-EVO-tencent-tds-kuiklyui-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `core-render-ios/Extension/Category/UIView+CSS.m`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Tencent-TDS/KuiklyUI. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b77ef729`: avoid leaked frame tasks and redundant transform writes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `core-render-ios/Extension/Category/UIView+CSS.m`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    // 使用内容比较而非指针比较，避免新构造的等值 transform 字符串重复触发 applyToView:；
    // 保留 != 用于拦截双 nil（Objective-C 中 [nil isEqualToString:nil] 返回 NO）以及同指针快速短路
    if (self.css_transform != css_transform && ![self.css_transform isEqualToString:css_transform]) {
    // 锚点未变化时提前返回，避免无意义写入 anchorPoint/position 触发额外 CA 事务或动画
    if (CGPointEqualToPoint(oldAnchorPoint, anchorPoint)) {
        return;
    }
    // view.transform 与 view.layer.transform 共享同一个底层 4x4 矩阵：
    // 去掉“先归零再重设”的双写，并在写入前做等值短路，避免动画块内产生翻倍的 additive 动画
        if (!CATransform3DEqualToTransform(view.layer.transform, self.transform3D)) {
            view.layer.transform = self.transform3D;
        }
        CATransform3D currentTransform = view.layer.transform;
        // 当前为 3D 时不可按 2D 截取比较，否则可能误判相等而未还原透视/Z 轴状态
        if (!CATransform3DIsAffine(currentTransform) ||
            !CGAffineTransformEqualToTransform(CATransform3DGetAffineTransform(currentTransform), self.affineTransform)) {
            view.transform = self.affineTransform;
        }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    if (self.css_transform != css_transform) {
        // Clear 2D transform before applying 3D
        view.transform = CGAffineTransformIdentity;
        view.layer.transform = self.transform3D;
        // Clear 3D transform before applying 2D
        view.layer.transform = CATransform3DIdentity;
        view.transform = self.affineTransform;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b77ef729` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T21:43:46.407Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798148626406",
    "title": "avoid leaked frame tasks and redundant transform writes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tencent-tds-kuiklyui-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ee68b7a2af844667f2019acbc0657397069d71d44db1774ee04a6e9901ac90a1"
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
        "Harvested/verified timestamp recorded: 2026-12-24T21:43:46.407Z"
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
  "auth_token": "ac5752c7f827d0b3374ddf7f5635e979f03af2d246fb37d6060c62b1f8c5f953"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
