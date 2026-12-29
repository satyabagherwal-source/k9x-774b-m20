# Candidate Directive: [CD-R60X] Dual-Path Async Transport Resource Lifecycle Invariant

<!-- PROVENANCE_START
{
  "source_repository": "axios/axios",
  "source_url": "https://github.com/axios/axios",
  "source_version": "e9c14fc8",
  "license": "MIT",
  "timestamp": "2026-12-29T12:31:57.249Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-axios-axios",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [axios/axios](https://github.com/axios/axios) (Revision: `e9c14fc8`).  
> **License**: MIT | **Timestamp**: `2026-12-29T12:31:57.249Z`  
> **Learning ID**: `learn-github-axios-axios`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

  // Critical Invariant: If stream was not expected or body is null/untracked,
  // teardown cancellation listeners and disarm timeout immediately upon header receipt.
  if (!isStreamExpected || !streamTracked) {
    unsubscribe && unsubscribe();
  }

  return response;
};
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Blindly assuming stream events will trigger teardown
const response = await fetch(url, { signal });
if (config.responseType === 'stream') {
  // FAILS: On 204 or HEAD, response.body is null.
  // Reader is never acquired; 'close' never fires.
  // The AbortController listener and timeout remain permanently attached!
  response.body.getReader().closed.then(() => cleanup());
  return response;
}
```

**VERIFICATION METHOD**:
Verify using synthetic mock transports returning null-body responses (`new Response(null, { status: 204 })`). Assert via `node:events` `getEventListeners(signal, 'abort')` that the count decreases to `0` immediately after resolution. Assert via `vi.getTimerCount()` that zero timers remain scheduled on the event loop.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T12:31:57.247Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798547517247",
    "title": "Dual-Path Async Transport Resource Lifecycle Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "axios/axios",
    "source_uri": "https://github.com/axios/axios",
    "source_version": "HEAD",
    "content_hash": "8197af135caa74ba00a4219a7c9c14ab91098395bc611c8e18abce0cb8df650b"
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
        "Harvested/verified timestamp recorded: 2026-12-29T12:31:57.247Z"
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
  "auth_token": "b2cb10ace93acfcf220f9ed1a4d862a7d3c29b2db9b222aa4c15cf3d5c5c47d1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
