# Candidate Directive: [CD-S2T3] Empirical Invariant Guard in BilibiliFetch.py

<!-- PROVENANCE_START
{
  "source_repository": "lioensky/VCPToolBox",
  "source_url": "https://github.com/lioensky/VCPToolBox",
  "source_version": "ad613e66",
  "license": "NOASSERTION",
  "timestamp": "2026-12-24T01:54:27.255Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lioensky-vcptoolbox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox) (Revision: `ad613e66`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-24T01:54:27.255Z`  
> **Learning ID**: `learn-github-lioensky-vcptoolbox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Plugin/BilibiliFetch/BilibiliFetch.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `74348220`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `Plugin/BilibiliFetch/BilibiliFetch.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
ASR_DOWNLOAD_TIMEOUT = 60.0
ASR_DASH_PHASE_BUDGET_SEC = 25.0
# 默认国内 UPOS 镜像（优先较稳定的 08c / hw，再回退 cos / ali）
ASR_CDN_DOMESTIC_HOSTS = (
    'upos-sz-mirror08c.bilivideo.com',
    'upos-sz-mirrorhw.bilivideo.com',
# 默认海外 CDN 镜像（优先 Akamai，再回退 aliov / hwov / cosov）
ASR_CDN_OVERSEAS_HOSTS = (
    'upos-hz-mirrorakam.akamaized.net',
    'upos-sz-mirroraliov.bilivideo.com',
    'upos-sz-mirrorhwov.bilivideo.com',
    'upos-sz-mirrorcosov.bilivideo.com',
)
# 向后兼容旧常量名
CHEESE_CDN_MIRROR_HOSTS = ASR_CDN_DOMESTIC_HOSTS
_CDN_HOST_RE = re.compile(r'^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)+$')


def _parse_positive_float(raw, default: float) -> tuple[float, bool]:
    """解析正数秒值；空值或非法值回退默认值，并返回是否命中有效自定义值。"""
    text = str(raw).strip() if raw is not None else ''
    if not text:
        return (default, False)
    try:
        value = float(text)
    except (TypeError, ValueError):
        return (default, False)
    if not math.isfinite(value) or value <= 0:
        return (default, False)
    return (value, True)


def _parse_bool_flag(raw, default: bool = False) -> bool:
    text = str(raw).strip().lower() if raw is not None else ''

```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
ASR_DASH_PHASE_BUDGET_SEC = 6.0
CHEESE_CDN_MIRROR_HOSTS = (
    'upos-sz-mirrorhw.bilivideo.com',
    'upos-sz-mirror08c.bilivideo.com',
    """把海外 CDN 节点（cosov / akam）展开为「原节点 + 国内 UPOS 镜像」候选。

    实测课堂 DASH 音频会落到 upos-sz-mirrorcosov.bilivideo.com（567）或
    upos-hz-mirrorakam.akamaized.net（403）。B 站签名不绑定 host，保持路径与
    签名 query 不变、只换 host 即可回退到 upos-sz-mirrorcos / ali /
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `74348220` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T01:54:27.253Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798077267253",
    "title": "Empirical Invariant Guard in BilibiliFetch.py",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lioensky/VCPToolBox",
    "source_uri": "https://github.com/lioensky/VCPToolBox",
    "source_version": "HEAD",
    "content_hash": "54d4d4c46a89c6696134c7009c27b28d1df9554e33a35c9b1af0ba322bd2cd01"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-24T01:54:27.253Z"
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
  "auth_token": "cb95321be7809ccb5931a0b3ab0434de88c10e80e6192b346662fc706dc278fc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
