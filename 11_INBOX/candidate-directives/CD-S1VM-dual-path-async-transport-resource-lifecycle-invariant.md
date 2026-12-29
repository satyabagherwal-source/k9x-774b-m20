# Candidate Directive: [CD-S1VM] Dual-Path Async Transport Resource Lifecycle Invariant

<!-- PROVENANCE_START
{
  "source_repository": "axios-axios-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T12:32:38.317Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-axios-axios-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [axios-axios-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T12:32:38.317Z`  
> **Learning ID**: `LEARN-EVO-axios-axios-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When wrapping native, runtime-level transport streams (such as WHATWG `ReadableStream`, Node.js `Readable`, or socket events) inside higher-level cancellation and timeout abstractions, the transport layer **MUST** explicitly verify whether the underlying stream payload physically exists before binding teardown callbacks to stream completion events. If a response is bodiless (e.g., HTTP `204`, `205`, `304`, or a `HEAD` request), the cleanup routine (unsubscribing signals, clearing timeouts, dropping token watchers) **MUST** execute synchronously upon receiving response headers, bypassing stream attachment.

**WHY**:
Binding abort signal handlers, token listeners, and timeout timers solely to the `'end'`, `'close'`, or stream reader resolution creates a critical handle leak when the runtime returns `null` or empty bodies. In Node.js, Bun, and Deno, an uncancelled timer armed for `timeout` holds the event loop active, preventing process termination. In long-running applications where multiple requests reuse an `AbortSignal`, listeners accumulate indefinitely, leading to memory leaks and `MaxListenersExceededWarning` errors.

**WHEN TO APPLY**:
Apply in any isomorphic or backend network adapter, stream transformer, or fetch polyfill wrapping HTTP requests, WebSockets, or IPC streams where status codes or transport metadata indicate that no body payload will be delivered.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified pattern derived from lib/adapters/fetch.js
const executeFetchRequest = async (config, requestOptions) => {
  let unsubscribe;
  let timerId;
  let streamTracked = false;

  const controller = new AbortController();
  const onAbort = () => controller.abort();

  if (config.signal) {
    config.signal.addEventListener('abort', onAbort);
    unsubscribe = () => {
      config.signal.removeEventListener('abort', onAbort);
      if (timerId) clearTimeout(timerId);
    };
  }

  if (config.timeout) {
    timerId = setTimeout(() => {
      controller.abort(new Error('ETIMEDOUT'));
    }, config.timeout);
  }

  const response = await fetch(config.url, {
    ...requestOptions,
    signal: controller.signal
  });

  const supportsStream = typeof ReadableStream !== 'undefined';
  const isStreamExpected = config.responseType === 'stream' || config.responseType === 'response';

  // Physical body check: runtime response.body can be null on 204, 304, HEAD
  if (supportsStream && isStreamExpected && response.body != null) {
    trackStreamTermination(response.body, () => {
      unsubscribe && unsubscribe();
    });
    streamTracked = true;
  }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T12:32:38.527Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798547558526",
    "title": "Dual-Path Async Transport Resource Lifecycle Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "axios-axios-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2ba6ba73e28e98b2d4bc2d6348c3c83db80ddeff2bb3326cfb11f6479108e337"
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
        "Harvested/verified timestamp recorded: 2026-12-29T12:32:38.527Z"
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
  "auth_token": "030ef4b52bf7efa60c94260fb1d7ffa7a9484964129f2334d642e8ea536e8983"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
