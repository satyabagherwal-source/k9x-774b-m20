# Candidate Directive: [CD-S1VN] Multi-Realm Global Symbol Socket Namespace Invariant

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When authoring library code that attaches internal metadata or singleton event handlers to shared platform singletons (such as Node.js `http.Agent`, `https.Agent`, or pooled `net.Socket` instances), you **MUST NOT** use module-scoped `Symbol()` instances or local closure flags to track listener registration. You **MUST** use globally unified symbols via `Symbol.for()` or coordinate ownership dynamically through a well-known global registry.

**WHY**:
In modern Node.js ecosystems, a single process often loads multiple distinct copies of a library across nested `node_modules`, bundled dependencies, or isolated `vm` execution contexts. If module-local symbols (`Symbol('my.key')`) are used as guard flags, each distinct bundle instance considers the pooled socket unmanaged and registers its own `error` and `free` listeners. When connection pools reuse sockets across requests handled by different copies, the number of listeners exceeds Node's threshold, firing `MaxListenersExceededWarning: Possible EventEmitter memory leak detected` and leaking closure references for each bundled module instance.

**WHEN TO APPLY**:
Apply when writing Node.js networking, connection pooling, agent instrumentation, database driver socket management, or OpenTelemetry tracing code that must store state on shared global/system instances.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified pattern derived from lib/adapters/http.js
const SOCKET_LISTENER_SYMBOL = Symbol.for('axios.http.socketListener');
const CURRENT_REQUEST_SYMBOL = Symbol.for('axios.http.currentReq');

function attachManagedSocketListener(socket, currentRequest) {
  // Store the active consumer on the shared socket
  socket[CURRENT_REQUEST_SYMBOL] = currentRequest;

  // Single listener guard shared across all library instances in the process runtime
  if (!socket[SOCKET_LISTENER_SYMBOL]) {
    const sharedErrorHandler = (err) => {
      const activeReq = socket[CURRENT_REQUEST_SYMBOL];
      if (activeReq && typeof activeReq.emit === 'function') {
        activeReq.emit('error', err);
      }
    };

    const sharedFreeHandler = () => {
      socket[CURRENT_REQUEST_SYMBOL] = null;
    };

    socket.on('error', sharedErrorHandler);
    socket.once('free', sharedFreeHandler);

    socket[SOCKET_LISTENER_SYMBOL] = {
      sharedErrorHandler,
      sharedFreeHandler
    };
  }
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Module-local symbol guarantees collision across nested dependencies
const kSocketListener = Symbol('socketListener'); // Fresh unique symbol in every node_modules/copy!
function attach(socket, req) {
  if (!socket[kSocketListener]) {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T12:32:38.530Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798547558530",
    "title": "Multi-Realm Global Symbol Socket Namespace Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "axios-axios-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8b419d3b1eced539b5875475550a2eff0b62913c3650e8344425c7b3c488cbfc"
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
        "Harvested/verified timestamp recorded: 2026-12-29T12:32:38.530Z"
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
  "auth_token": "3161ead03d58dbb07c2b647cf0f5ee4131ee71714ddfdf577bdc6edec4396cb8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
