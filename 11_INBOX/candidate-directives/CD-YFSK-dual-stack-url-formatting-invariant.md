# Candidate Directive: [CD-YFSK] Dual-Stack URL Formatting Invariant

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
When generating network endpoints or URLs containing IP addresses from environment variables or configuration fields (e.g., `KUBERNETES_SERVICE_HOST`), code MUST pass host and port combinations through `net.JoinHostPort(host, port)` or explicitly validate and enclose IPv6 addresses in RFC 3986-compliant square brackets `[ip]:port`. Code MUST NOT perform raw string interpolation `fmt.Sprintf("%s:%s", host, port)` or `https://{{ .Host }}:{{ .Port }}`.

**WHY**:
An unbracketed IPv6 literal contains internal colons (e.g., `fd00:10:96::1`). Raw string concatenation produces strings of the form `https://fd00:10:96::1:443`. When standard URL parsers (Go `net/url`, Rust `hyper`, or C `libcurl`) parse this string, they detect the colon after the initial hextets as an invalid port separator, throwing errors such as `invalid port ":10:96::1:443" after host`. This halts kube-clients, crashes CNI plugins, and disrupts pod scheduling across dual-stack clusters.

**WHEN TO APPLY**:
Any configuration generator, template renderer, kubeconfig builder, or service discovery bridge that consumes runtime network addresses across IPv4/IPv6 dual-stack environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package netutil

import (
	"fmt"
	"net"
	"strings"
)

// FormatServerURL securely constructs an HTTPS URL supporting IPv4, IPv6, and FQDNs.
func FormatServerURL(host, port string) (string, error) {
	if host == "" || port == "" {
		return "", fmt.Errorf("host and port must not be empty")
	}

	// Clean any pre-existing brackets to prevent double-wrapping
	cleanHost := strings.Trim(host, "[]")
	
	// Check if cleanHost is a raw IP literal
	if ip := net.ParseIP(cleanHost); ip != nil {
		// Valid IP: JoinHostPort automatically wraps IPv6 in square brackets
		return fmt.Sprintf("https://%s", net.JoinHostPort(cleanHost, port)), nil
	}

	// Treat as hostname / FQDN
	return fmt.Sprintf("https://%s", net.JoinHostPort(cleanHost, port)), nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Raw template string formatting leading to broken IPv6 addresses
func BadFormatServerURL(serviceHost, servicePort string) string {
	// FAILS on IPv6: Returns "https://fd00:10:96::1:443", which fails url.Parse()
	return fmt.Sprintf("https://%s:%s", serviceHost, servicePort)
}
```

**VERIFICATION METHOD**:
Enforce via unit tests validating IPv4, IPv6, and DNS names through standard URL parsers:
```go
func TestFormatServerURLCompliance(t *testing.T) {
	testCases := []struct {
		host, port, expected string
	}{
		{"10.0.0.1", "443", "https://10.0.0.1:443"},
		{"fd00:10:96::1", "443", "https://[fd00:10:96::1]:443"},
		{"[fd00:10:96::1]", "443", "https://[fd00:10:96::1]:443"},
		{"kubernetes.default.svc", "443", "https://kubernetes.default.svc:443"},
	}

	for _, tc := range testCases {
		u, err := FormatServerURL(tc.host, tc.port)
		if err != nil {
			t.Fatalf("unexpected error for %s: %v", tc.host, err)
		}
		if u != tc.expected {
			t.Fatalf("expected %s, got %s", tc.expected, u)
		}
		if _, err := url.Parse(u); err != nil {
			t.Fatalf("output %s failed standard url.Parse: %v", u, err)
		}
	}
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T11:59:35.538Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027175538",
    "title": "Dual-Stack URL Formatting Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd/linkerd2",
    "source_uri": "https://github.com/linkerd/linkerd2",
    "source_version": "HEAD",
    "content_hash": "5b60588c65b68f0447b6bf0e0f950bbe96f75381cfb466fc73bafac2f2796d8f"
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
        "Harvested/verified timestamp recorded: 2026-12-23T11:59:35.538Z"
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
  "auth_token": "84962439304a40f95de8c0ebd182edad0898c564c61ace0471a7fb32eda62def"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
