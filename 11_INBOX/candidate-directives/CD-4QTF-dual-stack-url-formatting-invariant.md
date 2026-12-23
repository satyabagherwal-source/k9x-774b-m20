# Candidate Directive: [CD-4QTF] Dual-Stack URL Formatting Invariant

<!-- PROVENANCE_START
{
  "source_repository": "linkerd-linkerd2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T12:04:29.570Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-linkerd-linkerd2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkerd-linkerd2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T12:04:29.570Z`  
> **Learning ID**: `LEARN-EVO-linkerd-linkerd2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:04:29.762Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027469762",
    "title": "Dual-Stack URL Formatting Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd-linkerd2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8cfbd3843d6e4a2f18d7dc373a3c83e2ae5cdd5017d3a1eeb25156f77475ec6c"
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:04:29.762Z"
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
  "auth_token": "29b0f80ac5c23958bf18b954fd12f48cf90d97342c04ae1c6034de529d074703"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
