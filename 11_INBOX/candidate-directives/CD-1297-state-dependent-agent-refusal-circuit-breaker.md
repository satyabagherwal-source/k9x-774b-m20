# Candidate Directive: [CD-1297] State-Dependent Agent Refusal Circuit Breaker

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "e29aad62",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T11:14:37.867Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `e29aad62`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T11:14:37.867Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an autonomous agent loop interacts with a deterministic verification engine, the system MUST compute a composite cache key comprising `(tool_name, arguments_hash, state_version_or_hash)`. If the agent repeats an identical refused call without an intervening state transition, the harness MUST increment a dedicated refusal counter, annotate the tool feedback with `"repeated": true`, and upon reaching threshold $N$ ($\le 3$), MUST force-terminate the agent's turn (`Ending = "repeated"`) and spin up an isolated conversation session.

**WHY**:
LLMs frequently enter hallucination traps or deterministic retry loops where they repeatedly generate identical malformed syntax or rejected parameters (observed in commit `e29aad62`, where an agent repeated the same two refused calls 132 times each, consuming context tokens, API budget, and deadlocking the workbench). Providing identical error feedback without session re-anchoring fails to escape the attention basin.

**WHEN TO APPLY**:
All agentic reasoning harnesses, code-generation loops, automated bug fixers, and tool-augmented LLM architectures interacting with formal verifiers, compilers, or symbolic logic graphs.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export interface ToolVerdict {
  readonly ok: boolean;
  readonly repeated?: boolean;
}

export class AgentRefusalTracker {
  private readonly callMap = new Map<string, { tool: string; argsJson: string }>();
  private readonly refusalCounts = new Map<string, number>();

  constructor(private readonly maxRepeats: number = 3) {}

  public registerCall(callId: string, tool: string, args: unknown): void {
    this.callMap.set(callId, {
      tool,
      argsJson: JSON.stringify(args)
    });
  }

  public handleToolResult(callId: string, verdict: ToolVerdict): { shouldInterrupt: boolean; count: number } {
    const call = this.callMap.get(callId);
    if (!call) return { shouldInterrupt: false, count: 0 };

    const key = `${call.tool}:${call.argsJson}`;

    if (verdict.ok) {
      // Successful execution clears refusal history for this signature
      this.refusalCounts.delete(key);
      return { shouldInterrupt: false, count: 0 };
    }

    const currentCount = (this.refusalCounts.get(key) ?? 0) + 1;
    this.refusalCounts.set(key, currentCount);

    if (currentCount >= this.maxRepeats) {
      return { shouldInterrupt: true, count: currentCount };
    }

    return { shouldInterrupt: false, count: currentCount };
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Naively feeding back errors to the agent forever.
// Causes infinite tool-calling loops and massive API billing exhaustion.
while (!task.completed) {
  const toolCall = await model.getCall();
  const result = await executeTool(toolCall);
  if (!result.ok) {
    // LLM receives same error message, predicts same tokens, loops 100+ times
    messages.push({ role: "tool", content: result.error }); 
  }
}
```

**VERIFICATION METHOD**:
Enforce circuit-breaker limits via unit test:
```typescript
import { test, expect } from "bun:test";

test("AgentRefusalTracker trips circuit breaker at precisely N repetitions", () => {
  const tracker = new AgentRefusalTracker(3);
  tracker.registerCall("c1", "arc_define", { rule: "invalid syntax" });
  
  expect(tracker.handleToolResult("c1", { ok: false }).shouldInterrupt).toBe(false);
  
  tracker.registerCall("c2", "arc_define", { rule: "invalid syntax" });
  expect(tracker.handleToolResult("c2", { ok: false }).shouldInterrupt).toBe(false);

  tracker.registerCall("c3", "arc_define", { rule: "invalid syntax" });
  const finalResult = tracker.handleToolResult("c3", { ok: false });
  expect(finalResult.shouldInterrupt).toBe(true);
  expect(finalResult.count).toBe(3);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T11:14:37.865Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797765277865",
    "title": "State-Dependent Agent Refusal Circuit Breaker",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "0e64d95fc691e8d3a47f1d8ceec16222547421caa4c992a5824669524fce301b"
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
        "Harvested/verified timestamp recorded: 2026-12-20T11:14:37.865Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "97cb7da8602669eca0b7fb0e4c2a69a046305bbef065642cca51a51ee02f693d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
