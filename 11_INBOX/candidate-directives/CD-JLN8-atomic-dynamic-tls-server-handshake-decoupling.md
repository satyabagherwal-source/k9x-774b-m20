# Candidate Directive: [CD-JLN8] Atomic Dynamic TLS Server Handshake Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "linkerd/linkerd2",
  "source_url": "https://github.com/linkerd/linkerd2",
  "source_version": "106cccd0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T08:27:43.316Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-linkerd-linkerd2",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkerd/linkerd2](https://github.com/linkerd/linkerd2) (Revision: `106cccd0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T08:27:43.316Z`  
> **Learning ID**: `learn-github-linkerd-linkerd2`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Network servers requiring runtime certificate rotation MUST decouple disk-to-memory certificate updates from the TLS handshake using `sync/atomic.Value` within the `tls.Config.GetCertificate` callback. They MUST NOT restart the listening socket or mutate the `tls.Config` struct directly after server instantiation.

**WHY**:
Restarting listener sockets on certificate renewal introduces transient connection drops and TCP reset spikes. Mutating an active `tls.Config` pointer concurrently during active handshakes causes data races. Using `GetCertificate` with an `atomic.Value` guarantees zero-downtime, thread-safe, lock-free certificate delivery across arbitrary renewal intervals.

**WHEN TO APPLY**:
Every long-running network daemon (HTTP/gRPC/Admission Controller) serving TLS traffic that depends on mounted Kubernetes Secrets, cert-manager rotations, or external PKI file updates.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package tlsutil

import (
	"crypto/tls"
	"fmt"
	"net/http"
	"sync/atomic"
	"time"
)

type RotatableTLSServer struct {
	httpServer *http.Server
	certHolder atomic.Value // Stores *tls.Certificate
}

func NewRotatableTLSServer(addr string, initialCert *tls.Certificate, handler http.Handler) *RotatableTLSServer {
	r := &RotatableTLSServer{
		httpServer: &http.Server{
			Addr:              addr,
			Handler:           handler,
			ReadHeaderTimeout: 10 * time.Second,
			TLSConfig: &tls.Config{
				MinVersion: tls.VersionTLS13,
			},
		},
	}
	r.certHolder.Store(initialCert)
	r.httpServer.TLSConfig.GetCertificate = r.getCertificate
	return r
}

func (r *RotatableTLSServer) getCertificate(_ *tls.ClientHelloInfo) (*tls.Certificate, error) {
	cert, ok := r.certHolder.Load().(*tls.Certificate)
	if !ok || cert == nil {
		return nil, fmt.Errorf("tls: certificate not initialized in atomic container")
	}
	return cert, nil
}

func (r *RotatableTLSServer) UpdateCertificate(newCert *tls.Certificate) {
	if newCert != nil {
		r.certHolder.Store(newCert)
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Direct struct mutation or socket recreation on cert refresh
func WatchAndMutateCert(srv *http.Server, certPath, keyPath string) {
	for range time.Tick(1 * time.Hour) {
		cert, _ := tls.LoadX509KeyPair(certPath, keyPath)
		// DATA RACE: Concurrently modified while tls.Server is handshaking
		srv.TLSConfig.Certificates = []tls.Certificate{cert}
	}
}
```

**VERIFICATION METHOD**:
Run Go's race detector against concurrent TLS client handshakes while rotating certificates in an infinite loop:
```bash
go test -race -v -run TestConcurrentTLSHandshakeAndRotation
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:27:43.313Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797064063313",
    "title": "Atomic Dynamic TLS Server Handshake Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd/linkerd2",
    "source_uri": "https://github.com/linkerd/linkerd2",
    "source_version": "HEAD",
    "content_hash": "c75821d2b06e9ff1550a22e5a6d8d084773b41613cb19b74a9d0f5713e06ba25"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:27:43.313Z"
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
  "auth_token": "ddc960d5301ac7834c8471be86a6d1ee53f9dbf0df20e5a29c53cb0503c4a52d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
