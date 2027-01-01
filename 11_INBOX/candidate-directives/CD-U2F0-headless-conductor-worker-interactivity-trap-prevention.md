# Candidate Directive: [CD-U2F0] Headless Conductor Worker Interactivity Trap Prevention

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "51311a57",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T10:05:15.324Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `51311a57`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T10:05:15.324Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**: Autonomous agent worker threads interacting with LLM agent harnesses MUST implement proactive auto-rejection on interactive permission events (`permission.asked`) and MUST enforce strict step-exhaustion termination hooks (`requests === steps -> abort()`) within their session listeners, rather than awaiting user terminal input.

**WHY**: When LLM agent tool harnesses (e.g., OpenCode, Pi, Claude Code SDK) encounter tools outside their sandbox permission whitelist, their default fallback behavior is emitting an interactive standard input prompt (`permission.asked`) and blocking indefinitely on `stdin`. In headless CI/CD, batch evaluation, or autonomous reasoning pipelines, this causes the worker thread to hang forever, starving connection pools, leaking memory, and running up infrastructure timeouts without recording an exit status.

**WHEN TO APPLY**: All autonomous, unmonitored agent runners, benchmarking suites (ARC-AGI, SWE-bench), and worker thread wrappers interfacing with LLM SDKs.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// In headless conductor worker:
async function handleAgentEventLoop(events: AsyncIterable<AgentEvent>, sessionID: string): Promise<void> {
  for await (const event of events) {
    switch (event.type) {
      case "permission.asked":
        // CRITICAL INVARIANT: Never wait for human input in headless worker.
        // Immediately reject to break blocking loop and force agent recovery/failure.
        await opencode.permission.reply({
          sessionID,
          requestID: event.data.id,
          decision: "reject",
          message: "permission_not_granted_headless_mode",
        });
        break;

      case "session.execution.failed":
        throw new Error(`Agent execution failed: ${event.data.error}`);

      case "session.execution.interrupted":
        throw new Error(`Conversation interrupted: ${event.data.reason}`);
        
      default:
        // Dispatch telemetry event to parent thread
        reportEvent(event);
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Ignoring permission.asked in event dispatch loop
for await (const event of events) {
  if (event.type === "turn_end") {
    report(event);
  }
  // CRITICAL FAILURE: If the agent SDK emits 'permission.asked', the SDK
  // suspends execution awaiting a permission.reply() that never arrives.
  // The worker process hangs permanently.
}
```

**VERIFICATION METHOD**:
Spin up a test worker under Node.js `worker_threads` with a mocked agent that triggers a restricted tool requiring elevated permissions. Assert that the worker emits a `permission_not_granted` rejection payload within `< 100ms`, does not block, and cleanly exits or transitions to recovery.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T10:05:15.323Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798797915323",
    "title": "Headless Conductor Worker Interactivity Trap Prevention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "8e2786baa19da95091b2349c392eab5fbac43cf60175031463e83d2adc4196cd"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T10:05:15.323Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a07d18d48fda16cc70977b1aa921214ad5cfbb33915f01ee12e01bb69dde0998"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
