# Candidate Directive: [CD-354P] State-Dependent Agent Refusal Circuit Breaker

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T11:16:14.694Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T11:16:14.694Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T11:16:14.905Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797765374905",
    "title": "State-Dependent Agent Refusal Circuit Breaker",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nucleoidai-nucleoid-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "591ad7f8891531842e96dd2e6310f7c9349e74408615b46d70b59dbecef22fd3"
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
        "Harvested/verified timestamp recorded: 2026-12-20T11:16:14.905Z"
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
  "auth_token": "9bfa240c724c5df9069dd738d31bbc277d8bfe0ce422e31f46cad0d9d74c839e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
