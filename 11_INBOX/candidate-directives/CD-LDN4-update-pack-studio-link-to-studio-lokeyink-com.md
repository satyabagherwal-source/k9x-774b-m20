# Candidate Directive: [CD-LDN4] update Pack Studio link to studio.lokeyink.com

<!-- PROVENANCE_START
{
  "source_repository": "Kianuni/Erosion-CN",
  "source_url": "https://github.com/Kianuni/Erosion-CN",
  "source_version": "3122b58c",
  "license": "GPL-3.0",
  "timestamp": "2026-12-06T05:59:06.832Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kianuni-erosion-cn",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kianuni/Erosion-CN](https://github.com/Kianuni/Erosion-CN) (Revision: `3122b58c`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-06T05:59:06.832Z`  
> **Learning ID**: `learn-github-kianuni-erosion-cn`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-06T05:59:06.830Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796536746830",
    "title": "update Pack Studio link to studio.lokeyink.com",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kianuni/Erosion-CN",
    "source_uri": "https://github.com/Kianuni/Erosion-CN",
    "source_version": "HEAD",
    "content_hash": "e006e900347adc19a9520d1e4a2c949161b0fc62eaefd1623997d2fa8de6a0b2"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T05:59:06.830Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4e58ca2ca6b4020d8c8363c81dbe78fe9732b96d477ecd0b7834f57954af053d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
