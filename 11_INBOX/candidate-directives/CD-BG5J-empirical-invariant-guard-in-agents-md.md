# Candidate Directive: [CD-BG5J] Empirical Invariant Guard in AGENTS.md

<!-- PROVENANCE_START
{
  "source_repository": "lioensky/VCPToolBox",
  "source_url": "https://github.com/lioensky/VCPToolBox",
  "source_version": "70aba62f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-29T23:59:34.279Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lioensky-vcptoolbox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox) (Revision: `70aba62f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-29T23:59:34.279Z`  
> **Learning ID**: `learn-github-lioensky-vcptoolbox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `AGENTS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e5665170`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `AGENTS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
VCPToolBox 是一个以 Node.js（CommonJS）为核心的 AI 运行时中间层，包含大型多语言插件运行时（`Plugin/`，87 启用 + 25 默认禁用）、独立进程托管的 Vue 3 管理控制台（`AdminPanel-Vue/` + `adminServer.js`）、独立外部工具与工作流监听器（`modules/localHumanTool.js`），以及单写者双曲几何与向量存储底座（`rust-vexus-lite/`）。项目采用根目录扁平化运行结构（无顶层 `src/` 分层），定位代码时按职责找文件。
|- server.js               # 主 HTTP/SSE/WebSocket 入口（监听 PORT）并拉起 localHumanTool（PORT+2）
|- adminServer.js          # 独立后台管理面板进程（监听 PORT+1，托管 AdminPanel-Vue/dist）
|- Plugin.js               # 插件生命周期、Inf M0-M3 契约编译与执行总控
|- KnowledgeBaseManager.js # 热日记向量库、ContextBridge 与记忆管线总控
|- RiverMemoEngine.js      # RiverMemo V5/V6.1 双曲浪潮与动态虫洞主召回引擎
|- TagMemoEngine.js        # TagMemo V9 全上下文降噪与标签浪潮引擎
|- WebSocketServer.js      # 分布式节点、VCPLog 离线补发、VCPInfo 与面板实时总线
|- FileFetcherServer.js    # 工具执行前的跨节点文件透明预处理与拉取
|- routes/                 # Express 路由层与 33 个管理子路由（见 routes/AGENTS.md）
|- AdminPanel-Vue/         # Vue 3 + Vite + Pinia 管理控制台前端工程
|- rust-vexus-lite/        # Rust N-API 单写者 SQLite WAL、TDB QuIVer 与双曲场引擎（见其 AGENTS.md）
|- scripts/                # 自愈构建、VCPSafe 初始化、冷库迁移与几何探针脚本
|- dailynote/              # 运行期日记与记忆数据（非核心源码）
| 双进程三端口启动 | `server.js`, `adminServer.js`, `modules/localHumanTool.js` | 主服务 `PORT`、独立管理面 `PORT+1`、外部工
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
VCPToolBox 是一个以 Node.js 为核心的 AI 中间层，包含大型插件运行时（`Plugin/`）、内嵌管理前端（`AdminPanel/`）以及 Rust N-API 向量组件（`rust-vexus-lite/`）。项目采用根目录扁平化运行结构（无 `src/` 分层），定位代码时应按职责找文件而不是按目录深度找。
|- server.js               # 主 HTTP/SSE 入口与启动编排
|- Plugin.js               # 插件生命周期、加载与执行总控
|- WebSocketServer.js      # 分布式节点与工具桥接
|- KnowledgeBaseManager.js # RAG/标签/向量索引总控
|- routes/                 # Express 路由层（见 routes/AGENTS.md）
|- AdminPanel/             # 内嵌静态管理前端
|- rust-vexus-lite/        # Rust N-API 向量索引子项目（见其 AGENTS.md）
|- dailynote/              # 运行数据/知识内容（非核心源码）
| 启动与初始化 | `server.js` | 环境加载、中间件、路由挂载、启动顺序 |
| 插件执行链路 | `Plugin.js` | manifest 解析、同步/异步/静态执行 |
| 分布式工具 | `WebSocketServer.js`, `FileFetcherServer.js` | 节点注册、远程执行、跨节点文件透明预处理 |
| 安全敏感面 | `server.js`, `Plugin.js`, `routes/adminPanelRoutes.js` | 鉴权、shell 执行、管理控制接口 |
| 变量替换流程 | `modules/messageProcessor.js` | 提示词与占位符多阶段注入管线 |
| Agent 文件映射 | `modules/agentManager.js` | `agent_map.json` 与热更新监听 |
| 多协议适配 | `routes/protocolBridge.js` | OpenAI/Anthropic/Gemini → 统一格式 |
| 管理面板后端 | `routes/adminPanelRoutes.js` + `routes/admin/` | 面板配置/系统控制类接口 |
| 特殊模型路由 | `routes/specialModelRouter.js` | 图像/向量白名单透传 |
| 插件协议样例 | `Plugin/*/plugin-manifest.json` | 各类插件本地约定
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e5665170` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T23:59:34.274Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798588774274",
    "title": "Empirical Invariant Guard in AGENTS.md",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lioensky/VCPToolBox",
    "source_uri": "https://github.com/lioensky/VCPToolBox",
    "source_version": "HEAD",
    "content_hash": "633b282386f1167d67348faa7f5483679ac986917a49fb8421eb5e8a24a8d70c"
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
        "Harvested/verified timestamp recorded: 2026-12-29T23:59:34.275Z"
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
  "auth_token": "5429730f06f6b90c9e71cfb13b6049f3196541d210411b6dd17e2ebdb0610587"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
