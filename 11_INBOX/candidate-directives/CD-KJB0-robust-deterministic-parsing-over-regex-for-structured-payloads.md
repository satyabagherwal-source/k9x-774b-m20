# Candidate Directive: [CD-KJB0] Robust Deterministic Parsing Over Regex for Structured Payloads

<!-- PROVENANCE_START
{
  "source_repository": "goharbor-harbor-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:23:45.657Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-goharbor-harbor-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goharbor-harbor-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:23:45.657Z`  
> **Learning ID**: `LEARN-EVO-goharbor-harbor-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:23:45.851Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243825851",
    "title": "Robust Deterministic Parsing Over Regex for Structured Payloads",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "goharbor-harbor-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "819c3c33a1de79104d41238c674b2369453616e9f227eab8d09dd90d825011f7"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:23:45.851Z"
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
  "auth_token": "12e759374b5f255d32d9126695ddbff6f55baa50763073eb1e9e8dc92ceaa1b8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
