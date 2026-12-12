# Candidate Directive: [CD-MWRI] Ambiguity-Free IPv4/IPv6 Host-Port Serialization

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:30:17.694Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797064217694",
    "title": "Ambiguity-Free IPv4/IPv6 Host-Port Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd-linkerd2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5838ccda2354729d40d743089bc3512039521bc19cd2b30ff8e1888777de3b98"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:30:17.694Z"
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
  "auth_token": "674308a42f965d09e630d30b6f31bb880c7a211a29768cb170fe1077168b37b1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
