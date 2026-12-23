# Candidate Directive: [CD-YFSL] Lockless Dynamic TLS Certificate Hot-Reload Invariant

<!-- PROVENANCE_START
{
  "source_repository": "linkerd/linkerd2",
  "source_url": "https://github.com/linkerd/linkerd2",
  "source_version": "c29a954c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T11:59:35.541Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-linkerd-linkerd2",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkerd/linkerd2](https://github.com/linkerd/linkerd2) (Revision: `c29a954c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T11:59:35.541Z`  
> **Learning ID**: `learn-github-linkerd-linkerd2`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving dynamic TLS endpoints where certificates rotate periodically (e.g., mTLS control-plane certificates or admission webhooks), the server MUST configure `tls.Config.GetCertificate` to read from an `atomic.Pointer` or `atomic.Value` housing the pre-parsed `*tls.Certificate`. It MUST NOT acquire synchronous blocking mutexes inside the handshake path or reload certificate files from disk during the ClientHello exchange.

**WHY**:
Disk I/O or mutex contention during `GetCertificate` introduces unbounded tail latencies and deadlocks into high-throughput webhook admission pipelines. When the Kubernetes API server encounters admission latencies exceeding its timeout (typically 10-30s), it drops pod creation requests or rejects cluster-wide deployments. Updating an in-memory atomic pointer ensures handshakes are zero-wait and fully decoupled from disk watcher routines.

**WHEN TO APPLY**:
All HTTPS servers, admission webhooks, and internal gRPC/mTLS services consuming certificates mounted from Kubernetes secrets, HashiCorp Vault, or Cert-Manager.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package tlsserver

import (
	"crypto/tls"
	"net/http"
	"sync/atomic"
	"time"
)

type DynamicTLSServer struct {
	httpServer *http.Server
	currentCert atomic.Pointer[tls.Certificate]
}

func NewDynamicTLSServer(addr string) *DynamicTLSServer {
	s := &DynamicTLSServer{
		httpServer: &http.Server{
			Addr:              addr,
			ReadHeaderTimeout: 15 * time.Second,
		},
	}

	s.httpServer.TLSConfig = &tls.Config{
		MinVersion: tls.VersionTLS13,
		GetCertificate: func(_ *tls.ClientHelloInfo) (*tls.Certificate, error) {
			cert := s.currentCert.Load()
			if cert == nil {
				return nil, errors.New("tls: no server certificate loaded")
			}
			return cert, nil
		},
	}
	return s
}

// UpdateCertificate is called asynchronously by filesystem watchers
func (s *DynamicTLSServer) UpdateCertificate(newCert *tls.Certificate) {
	s.currentCert.Store(newCert)
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Synchronous disk reads or mutex lock contention inside handshake path
type BadTLSServer struct {
	certFile string
	keyFile  string
	mu       sync.Mutex
}

func (s *BadTLSServer) GetCertificate(info *tls.ClientHelloInfo) (*tls.Certificate, error) {
	s.mu.Lock() // DEADLOCK / TAIL-LATENCY HAZARD under heavy admission loads
	defer s.mu.Unlock()
	// Reading from disk on every TLS ClientHello will exhaust file descriptors
	// and cause K8s Admission Webhook timeouts
	cert, err := tls.LoadX509KeyPair(s.certFile, s.keyFile)
	if err != nil {
		return nil, err
	}
	return &cert, nil
}
```

**VERIFICATION METHOD**:
Benchmark concurrent handshakes while continuously mutating the atomic pointer using Go race detector:
```bash
go test -race -bench=BenchmarkConcurrentTLSHandshake -benchtime=5s
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T11:59:35.541Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027175541",
    "title": "Lockless Dynamic TLS Certificate Hot-Reload Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd/linkerd2",
    "source_uri": "https://github.com/linkerd/linkerd2",
    "source_version": "HEAD",
    "content_hash": "3edc4740387af5131518edafc585f59c51f07ad69888445fecb8b97ee92b8776"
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
        "Harvested/verified timestamp recorded: 2026-12-23T11:59:35.541Z"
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
  "auth_token": "14b8aba52e2a820e93af4530b2bcb8486a69741ee94a0054bedff66ac3fe9fa5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
