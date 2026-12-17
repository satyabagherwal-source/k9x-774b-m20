# Candidate Directive: [CD-NVJP] Handler tests pass under -race; Hub.Close waits for link handlers before storage

<!-- PROVENANCE_START
{
  "source_repository": "Agent-Field/agentfield",
  "source_url": "https://github.com/Agent-Field/agentfield",
  "source_version": "a891b5b0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T02:49:28.693Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-agent-field-agentfield",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Agent-Field/agentfield](https://github.com/Agent-Field/agentfield) (Revision: `a891b5b0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T02:49:28.693Z`  
> **Learning ID**: `learn-github-agent-field-agentfield`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `control-plane/internal/handlers/approval_link_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Agent-Field/agentfield. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b831e371`: Handler tests pass under -race; Hub.Close waits for link handlers before storage closes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `control-plane/internal/handlers/approval_link_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
type roundTripperFunc func(*http.Request) (*http.Response, error)

func (f roundTripperFunc) RoundTrip(r *http.Request) (*http.Response, error) { return f(r) }

	t         *testing.T
	store     *storage.LocalStorage
	hub       *nodelink.Hub
	pipe      *nodelink.Pipe
	srv       *httptest.Server
	ws        string
	delivered chan int
	r := &linkRig{t: t, store: ls, delivered: make(chan int, 16)}
	oldCallbackClient := approvalCallbackClient
	approvalCallbackClient = func(callbackURL string) *http.Client {
		base := oldCallbackClient(callbackURL)
		baseTransport := base.Transport
		if baseTransport == nil {
			baseTransport = http.DefaultTransport
		}
		wrapped := *base
		wrapped.Transport = roundTripperFunc(func(req *http.Request) (*http.Response, error) {
			resp, err := baseTransport.RoundTrip(req)
			if err == nil && resp != nil && resp.StatusCode < 400 {
				select {
				case r.delivered <- resp.StatusCode:
				default:
				}
			}
			return resp, err
		})
		return &wrapped
	}
		approvalCallbackClient = oldCallbackClient
func (r *linkRig) waitCallbackDelivered() {
	r.t.Helper()
	select {
	case code := <-r.delivered:
		require.Less(r.t, code, 400)
	case <-time.After(5 * time.Second):
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	t     *testing.T
	store *storage.LocalStorage
	hub   *nodelink.Hub
	pipe  *nodelink.Pipe
	srv   *httptest.Server
	ws    string
	r := &linkRig{t: t, store: ls}
	t      *testing.T
	conn   *websocket.Conn
	wmu    sync.Mutex
	frames chan nodelink.Frame
	seq    atomic.Int64
	serve  func(nodelink.DeliverBody) *nodelink.Ack
	p := &linkPeer{t: r.t, conn: conn, frames: make(chan nodelink.Frame, 256), serve: serve}
	r.t.Cleanup(func() { _ = conn.Close() })
				p.send(nodelink.Frame{T: nodelink.TAck, ID: f.ID, Exec: f.Exec}, ack)
func (p *linkPeer) send(f nodelink.Frame, body any) {
	require.NoError(p.t, err)
	require.NoError(p.t, p.conn.WriteMessage(websocket.TextMessage, raw))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b831e371` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T02:49:28.691Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797475768691",
    "title": "Handler tests pass under -race; Hub.Close waits for link handlers before storage",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Agent-Field/agentfield",
    "source_uri": "https://github.com/Agent-Field/agentfield",
    "source_version": "HEAD",
    "content_hash": "694a52ee9cf7a9d0fac42e26d9d428366628ef720554f45975a8761f23495811"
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
        "Harvested/verified timestamp recorded: 2026-12-17T02:49:28.691Z"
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
  "auth_token": "4f9c0038d69d72c72dd4fd159a23312248e3109cd38993b21503725075b7ec7c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
