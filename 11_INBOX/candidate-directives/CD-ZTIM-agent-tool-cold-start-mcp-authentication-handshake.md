# Candidate Directive: [CD-ZTIM] Agent Tool Cold-Start MCP Authentication Handshake

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-coustics-quail-voice-focus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T09:46:20.372Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-coustics-quail-voice-focus-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-coustics-quail-voice-focus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T09:46:20.372Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-coustics-quail-voice-focus-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Autonomous AI agents interacting with protected inference services via Model Context Protocol (MCP) MUST invoke the foundational handshake tool (`get_started` or environment auth check) before issuing any operational calls (`download_model`, `initialize_processor`, or `process`). The agent workflow MUST NOT assume ambient persistent authorization without validating token expiration or tenant bounds.

**WHY**:
Remote MCP servers (such as `https://mcp.ai-coustics.com/mcp`) issue ephemeral tokens to unauthenticated agents to allow sandboxed exploration without human signup. If an agent attempts direct model downloads or parameter requests without executing the initial discovery handshake, the server yields unhandled HTTP 401/403 protocol errors or silent tool-call failures, precipitating unrecoverable agent task loops.

**WHEN TO APPLY**:
All tool orchestration harnesses, LLM agent runners (LangChain, LlamaIndex, Claude CLI, Cursor Agent), and automated test suites invoking third-party MCP endpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";

interface AuthHandshakeResult {
  token: string;
  expiresAt: number;
  scopes: string[];
}

export async function ensureAgentHandshake(client: Client): Promise<AuthHandshakeResult> {
  // Step 1: Query available tools to verify MCP server capability
  const tools = await client.listTools();
  const hasGetStarted = tools.tools.some((t) => t.name === "get_started");

  if (!hasGetStarted) {
    throw new Error("Target MCP server lacks mandatory 'get_started' initialization tool.");
  }

  // Step 2: Invoke initialization tool to acquire ephemeral trial token
  const result = await client.callTool({
    name: "get_started",
    arguments: {},
  });

  const payload = JSON.parse(result.content[0].text);
  if (!payload.sdk_token || typeof payload.sdk_token !== "string") {
    throw new Error("Handshake failed: Invalid SDK token returned by MCP initialization.");
  }

  return {
    token: payload.sdk_token,
    expiresAt: Date.now() + (payload.ttl_seconds || 3600) * 1000,
    scopes: payload.scopes || ["inference:trial"],
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T09:46:20.589Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797587180589",
    "title": "Agent Tool Cold-Start MCP Authentication Handshake",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-coustics-quail-voice-focus-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f5571f0370a2ad8f67ae58f01c05fa0899f24df965969e2ecec628e6e2def20c"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T09:46:20.589Z"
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
  "auth_token": "4c228a5a7e7bcbc149fda4a12c6290508ce98adf420f1ffb5dffe0623b020b12"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
