# Candidate Directive: [CD-MWRI] Atomic Dynamic TLS Server Handshake Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "linkerd-linkerd2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:30:17.480Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-linkerd-linkerd2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkerd-linkerd2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:30:17.480Z`  
> **Learning ID**: `LEARN-EVO-linkerd-linkerd2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:30:17.692Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797064217692",
    "title": "Atomic Dynamic TLS Server Handshake Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd-linkerd2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ce86c602f4e18850eadc1a1768c34a071459d4ed1b4a276724749a8610f3b103"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:30:17.693Z"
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
  "auth_token": "ba3534dc5deec2e97614d23a69aac4390903f7c5b119a2c143edb5212144ca05"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
