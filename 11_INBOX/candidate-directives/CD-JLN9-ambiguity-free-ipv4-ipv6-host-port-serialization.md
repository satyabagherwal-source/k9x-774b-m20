# Candidate Directive: [CD-JLN9] Ambiguity-Free IPv4/IPv6 Host-Port Serialization

<!-- PROVENANCE_START
{
  "source_repository": "linkerd/linkerd2",
  "source_url": "https://github.com/linkerd/linkerd2",
  "source_version": "106cccd0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T08:27:43.317Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-linkerd-linkerd2",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkerd/linkerd2](https://github.com/linkerd/linkerd2) (Revision: `106cccd0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T08:27:43.317Z`  
> **Learning ID**: `learn-github-linkerd-linkerd2`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When constructing network addresses, URLs, or socket identifiers from configurable host and port primitives, code MUST use canonical host-port formatters (`net.JoinHostPort` in Go, standard URI builders in other ecosystems) and MUST NOT perform raw string interpolation (such as `https://host:port`).

**WHY**:
Raw string interpolation fails when `host` is an IPv6 address. In IPv6, colons delimit address groups (e.g., `fd00:10:96::1`). Appending `:port` produces `fd00:10:96::1:443`, which standard URI and IP parsers reject with `invalid port after host` because the parser cannot determine where the address ends and the port begins.

**WHEN TO APPLY**:
All networking code, configuration generation (kubeconfigs, CNI configs, upstream proxy resolvers), and HTTP client address construction across dual-stack or IPv6 environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package netutil

import (
	"fmt"
	"net"
	"net/url"
)

// BuildClusterEndpoint constructs an RFC 3986-compliant URL supporting IPv4, IPv6, and FQDNs.
func BuildClusterEndpoint(host string, port string) (*url.URL, error) {
	// JoinHostPort safely wraps IPv6 literal in square brackets: [fd00:10:96::1]:443
	hostPort := net.JoinHostPort(host, port)
	rawURL := fmt.Sprintf("https://%s", hostPort)
	
	parsedURL, err := url.ParseRequestURI(rawURL)
	if err != nil {
		return nil, fmt.Errorf("failed to construct valid URI: %w", err)
	}
	return parsedURL, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Fails fatally in IPv6-first and dual-stack Kubernetes clusters
func BuildBadClusterEndpoint(host string, port string) string {
	// If host is "fd00:10:96::1", output is "https://fd00:10:96::1:443" (PARSER CRASH)
	return fmt.Sprintf("https://%s:%s", host, port)
}
```

**VERIFICATION METHOD**:
Enforce unit tests asserting both IPv4 and IPv6 literal configurations:
```go
func TestHostPortFormulation(t *testing.T) {
	u, err := BuildClusterEndpoint("fd00:10:96::1", "443")
	if err != nil || u.Host != "[fd00:10:96::1]:443" {
		t.Fatalf("IPv6 host-port failed, got: %v, err: %v", u, err)
	}
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:27:43.316Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797064063316",
    "title": "Ambiguity-Free IPv4/IPv6 Host-Port Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd/linkerd2",
    "source_uri": "https://github.com/linkerd/linkerd2",
    "source_version": "HEAD",
    "content_hash": "62165fff30ee2718e224e35c9189eb548b78ed7d2fd6f609186b7fc5cb61158e"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:27:43.316Z"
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
  "auth_token": "ffcf590002879342729c56916692586b628d7d67f1d55ae5d088b0b9ca5b92c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
