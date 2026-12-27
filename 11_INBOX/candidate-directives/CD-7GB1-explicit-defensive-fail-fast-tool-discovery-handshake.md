# Candidate Directive: [CD-7GB1] Explicit Defensive Fail-Fast Tool Discovery Handshake

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T08:57:19.504Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T08:57:19.504Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an autonomous worker thread initializes an external tool provider (e.g., MCP client, plugin sandbox), it MUST assert:
1. The target server status transitions to `"connected"` within a bounded deadline via `AbortSignal.timeout(ms)`.
2. The tools offered by the remote environment DO NOT contain unauthorized foreign tools (`offered.filter(name => !name.startsWith(toolPrefix)).length === 0`).
3. If the host model requests interactive permission via `permission.asked`, the worker MUST immediately reply with `{ decision: "reject" }` rather than hanging indefinitely waiting for human input.

**WHY**:
Headless worker processes in automated benchmark/eval pipelines freeze indefinitely if an agent invokes a tool requiring interactive terminal confirmation. Furthermore, model context corruption occurs when MCP servers expose unintended local shell or filesystem tools, breaking sandbox boundaries and polluting few-shot reasoning traces.

**WHEN TO APPLY**:
Apply in headless agent harnesses, CI evaluation pipelines, MCP clients, and multi-tenant sandboxes where autonomous agents operate unattended.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// arc/agentic/src/conductor/qwen-code-worker.ts & opencode-worker.ts
export function validateRemoteMcpServer(
  serverName: string,
  toolPrefix: string,
  offeredTools: string[],
  mcpServers: Array<{ name: string; status: string }>,
): void {
  const server = mcpServers.find((s) => s.name === serverName);
  if (!server || server.status !== "connected") {
    throw new Error(`it cannot reach the workbench: ${server?.status ?? "unknown"}`);
  }

  // Reject foreign tool injection
  const foreignTools = offeredTools.filter((name) => !name.startsWith(toolPrefix));
  if (foreignTools.length > 0) {
    throw new Error(`it offers tools of its own: ${foreignTools.join(", ")}`);
  }
}

export async function handleAgentPermission(
  opencode: any,
  sessionID: string,
  requestId: string,
): Promise<void> {
  // A call requiring human authorization will hang automated agents forever.
  // Must reject immediately with deterministic token.
  await opencode.permission.reply({
    sessionID,
    requestID: requestId,
    decision: "reject",
    message: "permission_not_granted",
  });
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:57:19.693Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798361839693",
    "title": "Explicit Defensive Fail-Fast Tool Discovery Handshake",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nucleoidai-nucleoid-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6ac10759e7a8d079c4ff22e7c26214713702b4c9f7f340cdd2ad1b08fda36d82"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-27T08:57:19.693Z"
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
  "auth_token": "afe5f2860b4c2f614160961895fb9b12254ddac2fed05f0023720864bbd23726"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
