# Candidate Directive: [CD-TSON] Base Class Construction Inversion Guard for RPC Handlers

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "38db73c9",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T08:25:37.655Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `38db73c9`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T08:25:37.655Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        self._shutdown_event = threading.Event()
```

**VERIFICATION METHOD**:
Intercept the private activation method `_activate_flight_server` via unit mock, dispatch a real `do_action` directly against the un-activated server instance, and assert that all internal members are non-null and responsive without throwing `AttributeError`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:25:37.654Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796545537654",
    "title": "Base Class Construction Inversion Guard for RPC Handlers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin/matrixone",
    "source_uri": "https://github.com/matrixorigin/matrixone",
    "source_version": "HEAD",
    "content_hash": "c49e7b0b98e5de1abcf862a7cc1a297b19af7bbd87a5ed3ac8c29265aba52d0e"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:25:37.654Z"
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
  "auth_token": "6c630772d695ef817310c92e0035c1d9959d43d989b376cb4820d808480016c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
