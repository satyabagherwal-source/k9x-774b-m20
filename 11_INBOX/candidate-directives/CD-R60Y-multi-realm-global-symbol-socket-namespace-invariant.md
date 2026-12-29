# Candidate Directive: [CD-R60Y] Multi-Realm Global Symbol Socket Namespace Invariant

<!-- PROVENANCE_START
{
  "source_repository": "axios/axios",
  "source_url": "https://github.com/axios/axios",
  "source_version": "e9c14fc8",
  "license": "MIT",
  "timestamp": "2026-12-29T12:31:57.250Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-axios-axios",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [axios/axios](https://github.com/axios/axios) (Revision: `e9c14fc8`).  
> **License**: MIT | **Timestamp**: `2026-12-29T12:31:57.250Z`  
> **Learning ID**: `learn-github-axios-axios`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    socket.on('error', (err) => req.emit('error', err)); // Leak: 11 copies = 11 listeners on TLSSocket
    socket[kSocketListener] = true;
  }
}
```

**VERIFICATION METHOD**:
Instantiate two separate module contexts or evaluate the attachment logic twice in simulated distinct realms against a single `net.Socket` instance. Assert that `socket.listenerCount('error') === 1` and verify that reassignment of the active request routes socket errors exclusively to the current active request.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T12:31:57.249Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798547517249",
    "title": "Multi-Realm Global Symbol Socket Namespace Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "axios/axios",
    "source_uri": "https://github.com/axios/axios",
    "source_version": "HEAD",
    "content_hash": "95a769339eb37354c4fa22c7cb998e9aa7adbf9d6a03175599793fa6f4b7b183"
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
        "Harvested/verified timestamp recorded: 2026-12-29T12:31:57.249Z"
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
  "auth_token": "13354aefbda84ddd54b05c86e3960f94828e8bcdd2f257d119169ef75e5b635e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
