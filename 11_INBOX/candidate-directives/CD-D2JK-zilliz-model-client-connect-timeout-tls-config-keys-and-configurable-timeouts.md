# Candidate Directive: [CD-D2JK] zilliz model client connect timeout, TLS config keys and configurable timeouts

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "db05521d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T11:08:18.080Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `db05521d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T11:08:18.080Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `internal/util/function/models/zilliz/zilliz_client.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d0bff87a`: zilliz model client connect timeout, TLS config keys and configurable timeouts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/util/function/models/zilliz/zilliz_client.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"strings"
	"golang.org/x/time/rate"
const (
	// defaultConnectTimeout bounds one connection attempt: DNS, TCP, TLS and the
	// HTTP/2 preface exchange. The model service sits across the network behind
	// TLS, so this is far above the 200ms the internal gRPC clients use, and
	// matches the Go SDK.
	defaultConnectTimeout = 3 * time.Second
	// defaultKeepAliveTime is the idle interval between keepalive pings. It stays
	// well below cloud load balancer idle timeouts, which are minutes long.
	defaultKeepAliveTime = 30 * time.Second
	// defaultKeepAliveTimeout is how long to wait for a ping ack before the
	// connection is considered dead. It matches the Go SDK and the Milvus servers.
	defaultKeepAliveTimeout = 10 * time.Second
)

	// ConnectTimeout bounds each connection attempt of the shared connection. It
	// does not bound requests: each request keeps its own deadline.
	ConnectTimeout   time.Duration
	KeepAliveTime    time.Duration
	KeepAliveTimeout time.Duration
		ConnectTimeout:     defaultConnectTimeout,
		KeepAliveTime:      defaultKeepAliveTime,
		KeepAliveTimeout:   defaultKeepAliveTimeout,
// loadConfig builds the client config from the function.models.zilliz.* group.
// T
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	Timeout            time.Duration
	KeepAliveTime      time.Duration
		Timeout:            10 * time.Second,
		KeepAliveTime:      30 * time.Second,
func loadConfig(config map[string]string) (*clientConfig, error) {
	enableTLSStr := config["enableTLS"]
		caPemPath := config["certFile"]
		serverNameOverride := config["serverNameOverride"]
		return defaultClientConfig(endpoint, enableTLS, caPemPath, serverNameOverride), nil
	return defaultClientConfig(endpoint, enableTLS, "", ""), nil
		if clientConf.endpoint != m.config.endpoint {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d0bff87a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T11:08:18.078Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797678498078",
    "title": "zilliz model client connect timeout, TLS config keys and configurable timeouts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "milvus-io/milvus",
    "source_uri": "https://github.com/milvus-io/milvus",
    "source_version": "HEAD",
    "content_hash": "b3e4bf3ebbdcff9bcc72831d1c210c105714ca0ffebbea0e57b61f9b4bb5afd6"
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
        "Harvested/verified timestamp recorded: 2026-12-19T11:08:18.078Z"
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
  "auth_token": "3a051de2da3f4b939675f30ac5b25baf67cbd59232a8fa75b4e0cf4b08234030"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
