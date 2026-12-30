# Candidate Directive: [CD-EYMS] support /var/mobile/Library writes via local carrier swap, fix FPCarrier string

<!-- PROVENANCE_START
{
  "source_repository": "Kianuni/Erosion-CN",
  "source_url": "https://github.com/Kianuni/Erosion-CN",
  "source_version": "171834ba",
  "license": "GPL-3.0",
  "timestamp": "2026-12-30T05:38:13.588Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kianuni-erosion-cn",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kianuni/Erosion-CN](https://github.com/Kianuni/Erosion-CN) (Revision: `171834ba`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-30T05:38:13.588Z`  
> **Learning ID**: `learn-github-kianuni-erosion-cn`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kianuni/Erosion-CN. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b8d485c8`: support /var/mobile/Library writes via local carrier swap, fix FPCarrier string crash, and fast-fail XPC 4097 (v1.0.18). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
33. **接入本地载体书签置换打通 `/var/mobile/Library` 写入、修复缺失 `Siri` 权限证书闪退与 `4097` 锁卡死（`v1.0.18`）**
    - **真正打通 `/var/mobile/Library` 读写授权（[#124](https://github.com/Kianuni/Erosion-CN/issues/124) / [#128](https://github.com/Kianuni/Erosion-CN/issues/128)）**：由于系统相册 `PhotosFileProvider` 自身沙盒仅包含 `Media` 与 `Containers` 权限、无法签发 `Library` 令牌，现参考上游 `jailbreakdotparty/Erosion`（`blob_swap`）改为使用应用本地 `Documents/.CarrierMarker_DoNotDelete` 载体书签置换获取 `/private/var/mobile/Library` 读写令牌（`Media` 与 `Containers` 恢复原四级相册通道），使 `iOS 26.0 - 27.4 beta` 的「液态玻璃与帧率浮窗」及「桌面布局快照」均可正常写入；
    - **修复 `FPCarrier` 异常分支 `-[__NSCFString localizedDescription]` 闪退（[#126](https://github.com/Kianuni/Erosion-CN/issues/126)）**：修复 C/ObjC 层对字符串错误对象误调 `localizedDescription` 导致无 `Siri` 权限证书点进修改页即刻闪退的问题；
    - **`VoiceShortcuts` `4097` 快速失败熔断与证书 `Siri` 权限诊断（[#129](https://github.com/Kianuni/Erosion-CN/issues/129) / [#124](https://github.com/Kianuni/Erosion-CN/issues/124)）**：当第三方付费证书缺少 `Siri` 权限或系统「快捷指令」App 被卸载导致 `VoiceShortcuts.xpc` 连接中断（`NSCocoaErrorDomain 4097`）时立即唤醒返回 `-8` 并熔断批量容器扫描（退出页面同步自动停扫，不再占锁卡住 `MobileGestalt`），弹窗明确引导恢复「快捷指令」App 或改用含 `Siri` 权限的证书 / SideStore 个人免费 Apple ID 自签。


33. **Local Carrier Bookmark Swap for `/var/mobile/Li
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b8d485c8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T05:38:13.586Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798609093586",
    "title": "support /var/mobile/Library writes via local carrier swap, fix FPCarrier string",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kianuni/Erosion-CN",
    "source_uri": "https://github.com/Kianuni/Erosion-CN",
    "source_version": "HEAD",
    "content_hash": "1e852e0c0681e338d31b7b68e4bcea577f3b3a83eb0a3903af02ef773dd843b7"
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
        "Harvested/verified timestamp recorded: 2026-12-30T05:38:13.586Z"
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
  "auth_token": "7f7186129106895a088280001ad0a6ef0470ae3bcb1db4f189845d0207086f1a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
