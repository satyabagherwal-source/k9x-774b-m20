# Candidate Directive: [CD-K0BX] Add TokenStream.cancel() and fix tool loop bugs found by the Quarkus extension

<!-- PROVENANCE_START
{
  "source_repository": "langchain4j/langchain4j",
  "source_url": "https://github.com/langchain4j/langchain4j",
  "source_version": "779187cb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T17:47:54.669Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-langchain4j-langchain4j",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) (Revision: `779187cb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T17:47:54.669Z`  
> **Learning ID**: `learn-github-langchain4j-langchain4j`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/docs/tutorials/ai-services.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in langchain4j/langchain4j. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3c96e337`: Add TokenStream.cancel() and fix tool loop bugs found by the Quarkus extension. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/docs/tutorials/ai-services.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
If you wish to cancel the streaming, call `cancel()` on the `TokenStream`, from any thread:
```java
TokenStream tokenStream = assistant.chat("Tell me a joke");
tokenStream
    .onPartialResponse((String partialResponse) -> process(partialResponse))
    .onCompleteResponse((ChatResponse response) -> futureResponse.complete(response))
    .onCancelled(() -> futureResponse.cancel(false))
    .onError((Throwable error) -> futureResponse.completeExceptionally(error))
    .start();

// later, for example when the user presses "Stop":
tokenStream.cancel();
```

You can also cancel from one of the following callbacks, with the `StreamingHandle` of their context:
    .onCancelled(() -> futureResponse.cancel(false))
The `TokenStream` of an AI Service always supports cancellation. A `TokenStream` that you implement yourself does not
support it unless it overrides `cancel()` and `onCancelled(...)`: by default, both throw an
`UnsupportedFeatureException`.

Both cancel the whole call of the AI Service, not only the response that is being streamed: a `StreamingHandle`
that you kept from an earlier response of the LLM still cancels the call when the LLM is streaming its next
response, after the to
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
If you wish to cancel the streaming, you can do so from one of the following callbacks:
When `StreamingHandle.cancel()` is called, LangChain4j will close the connection and stop the streaming,
so the response that is being streamed delivers no further partial responses.
Work that is already under way still reports through its callbacks:
- a response that had fully arrived and is being processed when you cancel is processed to the end:
  `onIntermediateResponse`, `beforeToolExecution` and `onToolExecuted` for the tool calls that started,
  `onCompleteResponse` when it is the final answer,
  and `onError` when one of its tool calls fails with an error that ends the call.

A tool call that has not started when you cancel does not start, for example one that is still waiting for a
thread of the tool executor of `executeToolsConcurrently(..)`: its tool does not run, and it calls neither
`beforeToolExecution` nor `onToolExecuted`.
Tool calls that are executed one after the other (the default, without `executeToolsConcurrently(..)`) never wait
for a thread of an executor, so the remaining tool calls of a response that is being processed when you cancel
still run.

A response that arrives 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3c96e337` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T17:47:54.666Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797097674666",
    "title": "Add TokenStream.cancel() and fix tool loop bugs found by the Quarkus extension",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "langchain4j/langchain4j",
    "source_uri": "https://github.com/langchain4j/langchain4j",
    "source_version": "HEAD",
    "content_hash": "4f1537d1c8009806e3ef4670b68fc48bfc7c4ceaf48c42bede34f9946983e494"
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
        "Harvested/verified timestamp recorded: 2026-12-12T17:47:54.666Z"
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
  "auth_token": "499d590c101fa1ffc241aa280e325af3278a6f3083b7e7fba5e6bbee2df96539"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
