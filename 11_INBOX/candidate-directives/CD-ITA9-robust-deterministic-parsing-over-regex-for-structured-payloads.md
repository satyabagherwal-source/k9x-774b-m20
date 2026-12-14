# Candidate Directive: [CD-ITA9] Robust Deterministic Parsing Over Regex for Structured Payloads

<!-- PROVENANCE_START
{
  "source_repository": "goharbor/harbor",
  "source_url": "https://github.com/goharbor/harbor",
  "source_version": "ece8c780",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T10:22:25.473Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-goharbor-harbor",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goharbor/harbor](https://github.com/goharbor/harbor) (Revision: `ece8c780`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T10:22:25.473Z`  
> **Learning ID**: `learn-github-goharbor-harbor`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Network payload parameters, query strings, and body forms MUST NEVER be extracted using regular expressions; they MUST be processed using dedicated, protocol-aware parser state machines (e.g., standard library `url.ParseQuery`). Furthermore, when reading partial payloads for secondary concerns like audit logging, parsers MUST degrade gracefully without throwing fatal errors on unrelated field malformations.

**WHY**:
Regular expressions like `principal=(.*?)&password` introduce severe failure modes:
1. **Field-Ordering Inflexibility**: If HTTP clients alter field serialization order (e.g., `password=xxx&principal=yyy`), the regex match fails entirely, dropping critical security telemetry (resolving to `"unknown"`).
2. **Encoding Smuggling / Identity Corruption**: Raw payloads contain percent-encoded characters (e.g., `alice%40example.com`, `user+name`, `a%26b`). Regex captures the raw wire-format tokens, storing unescaped wire noise into downstream databases, corrupting RBAC identity matching and search filters.
3. **ReDoS / Parsing Ambiguity**: Quantifiers over unanchored body strings expose audit logging middleware to algorithmic complexity attacks.

**WHEN TO APPLY**:
Apply in any middleware, audit interceptor, API gateway, or telemetry collector extracting metadata from HTTP forms, URL query strings, JSON bodies, or protocol buffers.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Production Go pattern from Harbor auditext login resolver
package audit

import (
	"net/http"
	"net/url"
)

type EventMetadata struct {
	RequestPayload string
	RequestMethod  string
	ResponseCode   int
	Operator       string
	ResourceName   string
	IsSuccessful   bool
}

func ResolveLoginAudit(ce *EventMetadata) {
	ce.IsSuccessful = ce.ResponseCode <= http.StatusTemporaryRedirect

	if len(ce.RequestPayload) > 0 {
		// url.ParseQuery parses valid keys even if other tokens are malformed.
		// Errors are intentionally bypassed to maximize audit harvest resilience.
		form, _ := url.ParseQuery(ce.RequestPayload)
		if principal := form.Get("principal"); len(principal) > 0 {
			// form.Get automatically handles url.QueryUnescape:
			// "alice%40example.com" -> "alice@example.com"
			// "alice+smith"         -> "alice smith"
			// "a%26b"               -> "a&b"
			ce.ResourceName = principal
			ce.Operator = principal
		}
	} else if ce.RequestMethod == http.MethodGet {
		// OIDC redirects initiate login via GET without form payload
		ce.IsSuccessful = true
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: NEVER use unanchored or ordered regex over URL-encoded bodies
import "regexp"

var payloadRe = regexp.MustCompile(`principal=(.*?)&password`) // HAZARD: Assumes rigid field ordering

func ResolveLoginAuditBuggy(ce *EventMetadata) {
    if len(ce.RequestPayload) > 0 {
        match := payloadRe.FindStringSubmatch(ce.RequestPayload)
        if len(match) > 1 {
            // BUG: Captures raw percent-encoded string "alice%40example.com" instead of decoded identity!
            // BUG: Completely fails if password comes before principal!
            ce.ResourceName = match[1]
            ce.Operator = match[1]
        }
    }
}
```

**VERIFICATION METHOD**:
Enforce via unit tests validating cross-permutation inputs:
```go
func TestAuditLoginPayloadOrderAndEncoding(t *testing.T) {
	cases := []struct {
		payload      string
		wantOperator string
	}{
		{"principal=alice%40example.com&password=secret", "alice@example.com"},
		{"password=secret&principal=bob%2Btest%40harbor.io", "bob+test@harbor.io"},
		{"principal=admin&other=1&password=xyz", "admin"},
	}
	for _, tc := range cases {
		meta := &EventMetadata{RequestPayload: tc.payload, ResponseCode: 200}
		ResolveLoginAudit(meta)
		if meta.Operator != tc.wantOperator {
			t.Fatalf("Payload %q: got %q, want %q", tc.payload, meta.Operator, tc.wantOperator)
		}
	}
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:22:25.471Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243745471",
    "title": "Robust Deterministic Parsing Over Regex for Structured Payloads",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "goharbor/harbor",
    "source_uri": "https://github.com/goharbor/harbor",
    "source_version": "HEAD",
    "content_hash": "898a956239a65fef02f700bf25db76c8933bff7ee4f6f31f560de6309c8e7fec"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:22:25.471Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a9015f7095a3ec9da6e21a06bb2e02e5112a7f60186a27b7eb0342afe302c048"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
