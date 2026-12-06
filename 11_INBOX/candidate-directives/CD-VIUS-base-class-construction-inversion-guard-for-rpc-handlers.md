# Candidate Directive: [CD-VIUS] Base Class Construction Inversion Guard for RPC Handlers

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:26:58.113Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:26:58.113Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When inheriting from an RPC or network server base class (such as Apache Arrow Flight, gRPC, or an HTTP server framework), the subclass **MUST NOT** invoke `super().__init__()` or network listener activation until **ALL** local subclass properties, locks, threading events, and terminal data structures are completely allocated and initialized.

**WHY**:
Network listeners and multi-threaded RPC engines (like Arrow Flight) bind endpoints and can immediately process inbound requests or connection handshakes from concurrent clients or supervision probes. If a request (`do_action`, `do_get`, `exchange`) arrives while `super().__init__()` has started listening but subclass state (e.g., `self._shutdown_event`, `self._active`, `self._lock`) is still unassigned, incoming threads hit `AttributeError: 'Server' object has no attribute '...'`, causing supervisor process crashes or dropped client connections.

**WHEN TO APPLY**:
Apply in any hybrid/polyglot runtime or RPC server extension (Python Arrow Flight servers, Java Netty handlers, C++ gRPC service implementations) where the parent class constructor binds or activates the underlying socket/event loop.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Safe: Defer RPC base engine activation until entire subclass state exists
class RoutineFlightServer(flight.FlightServerBase):
    def __init__(self, location: str, lease_epoch: int):
        # 1. Parameter sanity boundary
        if isinstance(lease_epoch, bool) or not isinstance(lease_epoch, int) or lease_epoch <= 0:
            raise ValueError("PROTOCOL: invalid worker lease epoch")

        # 2. Local thread synchronization & structures initialized FIRST
        self._lock = threading.RLock()
        self._active: Dict[tuple, _InvocationState] = {}
        self._terminal: OrderedDict[tuple, _TerminalRecord] = OrderedDict()
        self._shutdown_event = threading.Event()
        self._lease_epoch = lease_epoch

        # 3. Base class activation deferred to isolated explicit method
        self._activate_flight_server(location)

    def _activate_flight_server(self, location: str):
        # Base constructor starts the network listener and handles incoming actions
        super().__init__(location)

    def do_action(self, context, action):
        # Safe: self._shutdown_event and self._lock are guaranteed to exist
        if self._shutdown_event.is_set():
            raise flight.FlightCancelledError("Server shutting down")
        ...
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Activating base class before subclass initialization
class BrokenFlightServer(flight.FlightServerBase):
    def __init__(self, location: str):
        super().__init__(location) # <-- OPENS SOCKET HERE
        
        # Inbound RPC hits do_action concurrently right now!
        # Result: AttributeError: 'BrokenFlightServer' object has no attribute '_shutdown_event'
        time.sleep(0.001) # Simulates arbitrary thread preemption

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:26:58.227Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796545618227",
    "title": "Base Class Construction Inversion Guard for RPC Handlers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin-matrixone-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "88263b97642b36af412d7145d336fdeddf6f4daaac8d5848a43a78231cea5a79"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:26:58.227Z"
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
  "auth_token": "0f6fe1225744d9dff5c7f5b941d46ae83ab69c228728c43af5a50101eebaaae6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
