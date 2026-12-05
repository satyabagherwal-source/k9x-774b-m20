# Candidate Directive: [CD-3FSI] Multi-Valued HTTP Response Header Preservation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "encoredev/encore",
  "source_url": "https://github.com/encoredev/encore",
  "source_version": "ed9ea017",
  "license": "MPL-2.0",
  "timestamp": "2026-12-05T08:45:27.090Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-encoredev-encore",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [encoredev/encore](https://github.com/encoredev/encore) (Revision: `ed9ea017`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-05T08:45:27.090Z`  
> **Learning ID**: `learn-github-encoredev-encore`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When building API runtime dispatchers, client code generators, or reverse proxies, HTTP response headers MUST NOT be represented or serialized as a flat, single-value dictionary (`map[string]string` or `Record<string, string>`). Headers that permit multiple occurrences without comma-concatenation—specifically `Set-Cookie` per RFC 6265—MUST be handled via multi-value arrays (`http.Header` in Go, `Headers.append` or `string[]` in TypeScript/Fetch) and explicitly segregated in generated client code.

**WHY**:
RFC 6265 mandates that multiple cookies be set using separate `Set-Cookie` headers. Combining them with commas breaks attribute parsing (e.g., `Expires=Wed, 21 Oct 2026 ...`), and storing them in flat single-value maps causes subsequent cookies to overwrite previous cookies, dropping authentication sessions and CSRF tokens silently.

**WHEN TO APPLY**:
API gateways, SDK code generators, microservice RPC frameworks, and web server response synthesizers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Type-safe representation supporting multi-valued headers
export interface HttpResponseData<TBody> {
  statusCode: number;
  // Multi-valued header map: every key maps to an array of string values
  headers: Record<string, string[]>;
  body: TBody;
}

// Response emitter correctly emitting multiple Set-Cookie headers
export function appendHeader(
  headers: Record<string, string[]>, 
  key: string, 
  value: string
): void {
  const normalizedKey = key.toLowerCase();
  if (!headers[normalizedKey]) {
    headers[normalizedKey] = [];
  }
  headers[normalizedKey].push(value);
}

// Runtime serialization to native HTTP response
export function flushHeadersToNode(
  res: import("http").ServerResponse, 
  headers: Record<string, string[]>
): void {
  for (const [key, values] of Object.entries(headers)) {
    if (key === "set-cookie") {
      // Must pass array directly to Node.js setHeader to produce distinct lines
      res.setHeader(key, values);
    } else {
      res.setHeader(key, values.join(", "));
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Flat single-value dictionary overwrites duplicated headers
export interface BadHttpResponse {
  headers: Record<string, string>; // Fatal: only one 'set-cookie' can exist
}

function badSetHeader(headers: Record<string, string>, key: string, val: string) {
  headers[key] = val; // Overwrites previous Set-Cookie header!
}
```

**VERIFICATION METHOD**:
Execute an HTTP integration harness that triggers an endpoint returning both an `access_token` and a `refresh_token` cookie. Assert against the raw wire protocol using `curl -i` or raw socket reads that two distinct `Set-Cookie:` header lines are received.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:45:27.090Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796460327090",
    "title": "Multi-Valued HTTP Response Header Preservation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "encoredev/encore",
    "source_uri": "https://github.com/encoredev/encore",
    "source_version": "HEAD",
    "content_hash": "4d105a7b86fe965e2674c4abcb025d3049efe79f01db5636808de517eed30cbe"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:45:27.090Z"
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
  "auth_token": "ddeec05981939d0e6a115c57af55d71114da8d442f16aa7f7d5f97fc9f3f9a0f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
