# Candidate Directive: [CD-LLWX] docs: update Pack Studio link to studio.lokeyink.com

<!-- PROVENANCE_START
{
  "source_repository": "kianuni-erosion-cn-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T05:59:17.374Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kianuni-erosion-cn-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kianuni-erosion-cn-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T05:59:17.374Z`  
> **Learning ID**: `LEARN-EVO-kianuni-erosion-cn-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kianuni/Erosion-CN. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3122b58c`: docs: update Pack Studio link to studio.lokeyink.com. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
> ⌨️ **同作者纯离线输入法**：**[Lokey](https://lokeyink.com/)** —— 1:1 原生手感，支持 26 键全拼与一笔滑行、原生双行九宫格 9 键及小鹤/自然码/微软双拼，支持只读 `mmap` 挂载 55.4 万词白霜 + 万象离线语法包，二进制级物理零联网（[App Store 下载](https://apps.apple.com/app/lokey/id6837653938) · [零联网审计仓](https://github.com/Kianuni/Lokey-Audit) · [白霜语法包](https://github.com/Kianuni/lokey-frost-pack) · [词库合包工坊](https://studio.lokeyink.com/)）。
| **[Lokey](https://lokeyink.com/)** | 1:1 原生手感的纯离线中文输入法；支持 26 键全拼与一笔滑行、原生双行九宫格 9 键及小鹤/自然码/微软双拼，只读 `mmap` 挂载白霜 + 万象离线语法大词库久用不闪退，物理级零联网（[App Store](https://apps.apple.com/app/lokey/id6837653938) · [审计仓](https://github.com/Kianuni/Lokey-Audit) · [白霜语法包](https://github.com/Kianuni/lokey-frost-pack) · [词库合包工坊](https://studio.lokeyink.com/)） | iOS 日常全拼 / 九宫格 / 双拼纯离线输入 |
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
> ⌨️ **同作者纯离线输入法**：**[Lokey](https://lokeyink.com/)** —— 1:1 原生手感，支持 26 键全拼与一笔滑行、原生双行九宫格 9 键及小鹤/自然码/微软双拼，支持只读 `mmap` 挂载 55.4 万词白霜 + 万象离线语法包，二进制级物理零联网（[App Store 下载](https://apps.apple.com/app/lokey/id6837653938) · [零联网审计仓](https://github.com/Kianuni/Lokey-Audit) · [白霜语法包](https://github.com/Kianuni/lokey-frost-pack) · [词库合包工坊](https://kianuni.github.io/lokey-frost-pack/)）。
| **[Lokey](https://lokeyink.com/)** | 1:1 原生手感的纯离线中文输入法；支持 26 键全拼与一笔滑行、原生双行九宫格 9 键及小鹤/自然码/微软双拼，只读 `mmap` 挂载白霜 + 万象离线语法大词库久用不闪退，物理级零联网（[App Store](https://apps.apple.com/app/lokey/id6837653938) · [审计仓](https://github.com/Kianuni/Lokey-Audit) · [白霜语法包](https://github.com/Kianuni/lokey-frost-pack) · [词库合包工坊](https://kianuni.github.io/lokey-frost-pack/)） | iOS 日常全拼 / 九宫格 / 双拼纯离线输入 |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3122b58c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T05:59:17.547Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796536757547",
    "title": "docs: update Pack Studio link to studio.lokeyink.com",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kianuni-erosion-cn-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ee5a4d600d8c01f598edd15bf4b7467b1e5b28d2f7e8fbb3902b553c39e6c8f6"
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
        "Harvested/verified timestamp recorded: 2026-12-06T05:59:17.548Z"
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
  "auth_token": "846abbb0f7a91a67f8f8ad3a628ea06e2132b99fdd8a776c747e730361798521"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
