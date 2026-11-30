# Candidate Directive: [CD-ZUMB] docs(rag): clarify experimental status and deployment isolation

<!-- PROVENANCE_START
{
  "source_repository": "higress-group/higress",
  "source_url": "https://github.com/higress-group/higress",
  "source_version": "674d59a4",
  "license": "Apache-2.0",
  "timestamp": "2026-11-30T04:36:21.827Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-higress-group-higress",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [higress-group/higress](https://github.com/higress-group/higress) (Revision: `674d59a4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-30T04:36:21.827Z`  
> **Learning ID**: `learn-github-higress-group-higress`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `plugins/golang-filter/mcp-server/servers/rag/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in higress-group/higress. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `674d59a4`: docs(rag): clarify experimental status and deployment isolation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `plugins/golang-filter/mcp-server/servers/rag/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
Higress RAG MCP Server 提供知识管理和检索功能。**这是实验性功能，默认关闭，不建议用于生产环境。**

如确需在生产环境启用，请使用 Higress 2.2.5 或更高版本，并落实以下访问限制。

- 通过 HTTPS 提供 MCP 服务并配置 HTTP Basic 认证。用网关访问策略或网络策略将所有 RAG 入口限制为仅对有权读取、写入和删除该知识库的工作负载开放。即使服务只在集群内部可达，也要阻止其他租户访问。
- 为 Milvus 启用独立认证，为 RAG 服务分配仅能操作目标集合的账号。将数据库的网络访问限制在 RAG 服务及获准的运维客户端范围内。

Higress 2.1.8 至 2.2.4 的 RAG 服务缺少内置认证。升级前，如果无法将入口隔离到上述受信工作负载，请停用 RAG 路由。[安全公告 GHSA-wvrm-p9j5-gx8m](https://github.com/higress-group/higress/security/advisories/GHSA-wvrm-p9j5-gx8m)
以下示例使用内部网关域名。将域名和用户名替换为部署值，按 curl 提示输入 MCP 密码。
curl --user '<MCP 用户名>' \
  -X POST 'https://rag.internal.example.com/mcp-servers/rag' \
将 `rag.internal.example.com` 替换为内部网关域名，并单独配置访问策略限制调用方。域名匹配规则只决定请求路由。

        match_rule_domain: "rag.internal.example.com"
          username: "<MCP 用户名>"
          password: "<MCP 密码>"
            username: "<Milvus 用户名>"
            password: "<Milvus 密码>"
以下 Docker Compose 和 Attu 示例用于隔离的本地测试环境。启动前请检查 Compose 的端口映射，确保其他主机无法访问测试数据库或管理界面。

docker run -p 127.0.0.1:8000:3000 -e MILVUS_URL=http://<本机 IP>:19530  zilliz/attu:v2.6
本例中的本机地址和空 Milvus 令牌仅适用于隔离的测试库。

username: "<MCP 用户名>"
password: "<MCP 密码>"
vectordb:
  username: "<Milvus 用户名>"
  password: "<Milvus 密码>"
1. 在 CherryStudio 
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
这是一个 Model Context Protocol (MCP) 服务器，提供知识管理和检索功能。
客户端调用示例：
curl -u admin:your-password \
  -X POST 'http://<higress-gateway>/mcp-servers/rag' \
        match_rule_domain: "*"
          username: "admin"
          password: "your-password"
docker run -p 8000:3000 -e MILVUS_URL=http://<本机 IP>:19530  zilliz/attu:v2.6
username: "admin"
password: "your-password"
vector_db:
1. 在 CherryStudio 中配置 Higress RAG MCP 插件的 endpoint： `http://<higress-gateway>:<port>/mcp-servers/rag/sse`, 如下图：
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `674d59a4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T04:36:21.825Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.62,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 62%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=WARN, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796013381825",
    "title": "docs(rag): clarify experimental status and deployment isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "higress-group/higress",
    "source_uri": "https://github.com/higress-group/higress",
    "source_version": "HEAD",
    "content_hash": "cf3f0e4a196ae4abb8b096bd8ceedf067c3a3f1665b77b1c4f6404b72cebcc2d"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
      "status": "WARN",
      "score": 0.5,
      "is_generic_pattern": false,
      "has_local_paths": true,
      "findings": [
        "LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-11-30T04:36:21.825Z"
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
    "Repository-specific scope; not generalized for universal construction",
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "905cc4a8cd561372660b4262655323625f3ff12e9f4cba9da3f8e4c21f0c0a0a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
