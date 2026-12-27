# Candidate Directive: [CD-6H6G] Explicit Defensive Fail-Fast Tool Discovery Handshake

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "fe06cb46",
  "license": "Apache-2.0",
  "timestamp": "2026-12-27T08:56:34.168Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `fe06cb46`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-27T08:56:34.168Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Silent hang on permission, blindly trusting remote tools
async function badConnect(opencode: any, sessionID: string) {
  opencode.events.subscribe({
    types: ["permission.asked"],
    callback: async (event: any) => {
      // CRITICAL BUG: Logging and doing nothing leaves worker promise pending forever!
      console.warn("Permission asked:", event);
    }
  });
}
```

**VERIFICATION METHOD**:
Mock the MCP server list event and dispatch an unauthorized tool name:
```typescript
import { expect, test } from "vitest";

test("validateRemoteMcpServer rejects foreign un-prefixed tools", () => {
  const tools = ["mcp__arc__draw", "bash_exec"];
  const servers = [{ name: "arc", status: "connected" }];
  
  expect(() => {
    validateRemoteMcpServer("arc", "mcp__arc__", tools, servers);
  }).toThrow(/it offers tools of its own: bash_exec/);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:56:34.168Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798361794168",
    "title": "Explicit Defensive Fail-Fast Tool Discovery Handshake",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "d5e1b30402ee028cdce1b93530dcbfdec123961ebdda48af236001f322e2a68e"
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
        "Harvested/verified timestamp recorded: 2026-12-27T08:56:34.168Z"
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
  "auth_token": "b72180b20bb959bf6847af92c4aeffce0e42bbccf8f0c22fb242f025bf36e980"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
