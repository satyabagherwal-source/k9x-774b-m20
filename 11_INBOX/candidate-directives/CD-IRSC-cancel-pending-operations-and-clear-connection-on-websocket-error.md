# Candidate Directive: [CD-IRSC] cancel pending operations and clear connection on WebSocket error

<!-- PROVENANCE_START
{
  "source_repository": "langchain4j/langchain4j",
  "source_url": "https://github.com/langchain4j/langchain4j",
  "source_version": "c732e6e7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T05:27:49.548Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-langchain4j-langchain4j",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) (Revision: `c732e6e7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T05:27:49.548Z`  
> **Learning ID**: `learn-github-langchain4j-langchain4j`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/websocket/WebSocketMcpListener.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in langchain4j/langchain4j. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4e7e8e95`: mcp): cancel pending operations and clear connection on WebSocket error. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/websocket/WebSocketMcpListener.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.function.BooleanSupplier;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
    private final BooleanSupplier onTerminate;
    private final AtomicBoolean terminated = new AtomicBoolean(false);
    public WebSocketMcpListener(
            McpOperationHandler operationHandler,
            Logger trafficLogger,
            boolean logResponses,
            Runnable onCloseCallback,
            Runnable onFailureCallback) {
        this(
                operationHandler,
                trafficLogger,
                logResponses,
                onCloseCallback,
                onFailureCallback,
    public WebSocketMcpListener(
            McpOperationHandler operationHandler,
            Logger trafficLogger,
            boolean logResponses,
            Runnable onCloseCallback,
            Runnable onFailureCallback,
            int maxMessageSize) {
        this(
                operationHandler,
                trafficLogger,
                logResponses,
                onCloseCallback != null
                        ? () -> {
                            onCloseCallback.run();
                           
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

    private final Runnable onCloseCallback;

    public WebSocketMcpListener(McpOperationHandler operationHandler,
                                Logger trafficLogger,
                                boolean logResponses,
                                Runnable onCloseCallback,
                                Runnable onFailureCallback) {
        this(operationHandler, trafficLogger, logResponses, onCloseCallback, onFailureCallback,
    public WebSocketMcpListener(McpOperationHandler operationHandler,
                                Logger trafficLogger,
                                boolean logResponses,
                                Runnable onCloseCallback,
                                Runnable onFailureCallback,
                                int maxMessageSize) {
        this.onCloseCallback = onCloseCallback;
        if(last) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4e7e8e95` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T05:27:49.546Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797917269546",
    "title": "cancel pending operations and clear connection on WebSocket error",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "langchain4j/langchain4j",
    "source_uri": "https://github.com/langchain4j/langchain4j",
    "source_version": "HEAD",
    "content_hash": "1e4b6cdb9b6082b82e54ba58e26615021fbd74faec7411df0f518c67e1c54323"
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
        "Harvested/verified timestamp recorded: 2026-12-22T05:27:49.546Z"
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
  "auth_token": "59b1067843d7f0485468313f6448135ec41139512519f3d63b44a0d01b2abe86"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
