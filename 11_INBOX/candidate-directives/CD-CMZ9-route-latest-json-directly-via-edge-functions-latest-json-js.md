# Candidate Directive: [CD-CMZ9] route /latest.json directly via edge-functions/latest.json.js

<!-- PROVENANCE_START
{
  "source_repository": "wzh4869/AppPorts",
  "source_url": "https://github.com/wzh4869/AppPorts",
  "source_version": "799ca8fb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-08T22:43:25.653Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-wzh4869-appports",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wzh4869/AppPorts](https://github.com/wzh4869/AppPorts) (Revision: `799ca8fb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-08T22:43:25.653Z`  
> **Learning ID**: `learn-github-wzh4869-appports`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.agents/notes/implemented/feature/2026-12-08-latest-json-umami-launch-stats.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wzh4869/AppPorts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `46b81534`: docs): route /latest.json directly via edge-functions/latest.json.js. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/notes/implemented/feature/2026-12-08-latest-json-umami-launch-stats.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
在 `User_docs` 的 EdgeOne Pages 部署层增加边缘函数 `User_docs/edge-functions/latest.json.js`，直接按文件路由接管 `/latest.json`，在不改动 AppPorts 客户端的前提下完成匿名汇总统计，并将事件异步上报至维护者自托管的 Umami 实例（NAS Docker 经既有 frp + 1Panel HTTPS 反代暴露 `/api/send`）。
- **单一真源与无循环回源**：`User_docs/docs/public/latest.json` 仍是发版唯一真源。`User_docs/scripts/prepare-fumadocs.mjs` 在构建时同时输出 `public/latest.json` 与完全一致的 `public/latest-feed.json`。边缘函数位于 `User_docs/edge-functions/latest.json.js`（直接匹配 `/latest.json`，不使用 `edgeone.json` 重写，因为 EdgeOne Pages 的 `rewrites` 只面向静态资源、重定向至边缘函数会返回 404），内部通过标准 Fetch 读取同源静态缓存资源 `/latest-feed.json`，避免死循环，也避免依赖特定打包器的 JSON 模块加载器或构建顺序。
- **防缓存旁路与零阻塞交付**：`/latest.json` 边缘函数响应必须返回 `Cache-Control: no-store`，防止 CDN 边缘缓存直接命中并跳过边缘函数；内部静态文件 `/latest-feed.json` 仍可由边缘节点缓存，保证响应延迟维持在毫秒级。所有统计上报必须通过 `context.waitUntil` 异步执行，附带 4 秒超时并吞掉全部异常，确保 NAS 或隧道不可用时 `latest.json` 仍正常返回 HTTP 200（满足客户端 3 秒更新检查超时边界）。
- `User_docs/scripts/check-docs.mjs` 校验 `out/latest-feed.json` 与 `docs/public/latest.json` 字节一致，并直接调用 `edge-functions/latest.json.js` 验证 4 个核心路径：① `AppPorts-UpdateChecker` GET 触发带 `X-Ingest-Secret` 与 `payload.ip` 的 Umami 上报且响应带 `Cache-Control: no-store`；② 浏览器 UA 不触发上报；③ `HEAD` 请求不触发上报；④ 上报抛出异常时主响应仍返回 HTTP 200 与完整 `latest.json`。
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
在 `User_docs` 的 EdgeOne Pages 部署层增加边缘函数 `User_docs/edge-functions/api/latest.js` 与 `User_docs/edgeone.json` 路由重写，将 `/latest.json` 透明重写至 `/api/latest`，在不改动 AppPorts 客户端的前提下完成匿名汇总统计，并将事件异步上报至维护者自托管的 Umami 实例（NAS Docker 经既有 frp + 1Panel HTTPS 反代暴露 `/api/send`）。
- **单一真源与无循环回源**：`User_docs/docs/public/latest.json` 仍是发版唯一真源。`User_docs/scripts/prepare-fumadocs.mjs` 在构建时同时输出 `public/latest.json` 与完全一致的 `public/latest-feed.json`。`edgeone.json` 仅将 `/latest.json` 重写至 `/api/latest`，边缘函数内部通过标准 Fetch 读取同源静态缓存资源 `/latest-feed.json`，避免重写死循环，也避免依赖特定打包器的 JSON 模块加载器或构建顺序。
- **防缓存旁路与零阻塞交付**：`/api/latest` 响应必须返回 `Cache-Control: no-store`，防止 CDN 边缘缓存直接命中并跳过边缘函数；内部静态文件 `/latest-feed.json` 仍可由边缘节点缓存，保证响应延迟维持在毫秒级。所有统计上报必须通过 `context.waitUntil` 异步执行，附带 4 秒超时并吞掉全部异常，确保 NAS 或隧道不可用时 `latest.json` 仍正常返回 HTTP 200（满足客户端 3 秒更新检查超时边界）。
- `User_docs/scripts/check-docs.mjs` 校验 `out/latest-feed.json` 与 `docs/public/latest.json` 字节一致、`edgeone.json` 包含 `/latest.json -> /api/latest` 重写，并直接调用 `edge-functions/api/latest.js` 验证 4 个核心路径：① `AppPorts-UpdateChecker` GET 触发带 `X-Ingest-Secret` 与 `payload.ip` 的 Umami 上报且响应带 `Cache-Control: no-store`；② 浏览器 UA 不触发上报；③ `HEAD` 请求不触发上报；④ 上报抛出异常时主响应仍返回 HTTP 200 与完整 `latest.json`。
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `46b81534` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T22:43:25.650Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796769805650",
    "title": "route /latest.json directly via edge-functions/latest.json.js",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "wzh4869/AppPorts",
    "source_uri": "https://github.com/wzh4869/AppPorts",
    "source_version": "HEAD",
    "content_hash": "53a60e334b6890401cbc679e499484092030ef4038c522f5cf36d18384218fa4"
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
        "Harvested/verified timestamp recorded: 2026-12-08T22:43:25.650Z"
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
  "auth_token": "eef7edcf62522371a10fe26636313db10f8ed1edc4743b633e1b90c660dba5b1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
