# Candidate Directive: [CD-K5UJ] Add TokenStream.cancel() and fix tool loop bugs found by the Quarkus extension

<!-- PROVENANCE_START
{
  "source_repository": "langchain4j-langchain4j-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T17:48:01.649Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-langchain4j-langchain4j-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [langchain4j-langchain4j-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T17:48:01.649Z`  
> **Learning ID**: `LEARN-EVO-langchain4j-langchain4j-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T17:48:01.817Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797097681817",
    "title": "Add TokenStream.cancel() and fix tool loop bugs found by the Quarkus extension",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "langchain4j-langchain4j-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "08f6d0721805f38761f21459dfdd3d9311a4734cb866fc0a4d1c0d583c9360ce"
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
        "Harvested/verified timestamp recorded: 2026-12-12T17:48:01.818Z"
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
  "auth_token": "755f379b58c2b408cd700e9fb721675748b484ccef40ed54c9b9a19d214ea331"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
