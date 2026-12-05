# Candidate Directive: [CD-483K] WHATWG Forbidden Response Header Guard in Code Generators

<!-- PROVENANCE_START
{
  "source_repository": "encoredev-encore-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:46:03.642Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-encoredev-encore-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [encoredev-encore-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:46:03.642Z`  
> **Learning ID**: `LEARN-EVO-encoredev-encore-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Client SDK code generators targeting browser and standard Fetch runtimes MUST NOT generate mandatory validation checks (`mustBeSet`, assertions, or type lookups) on forbidden response headers (such as `Set-Cookie` and `Set-Cookie2`). If an API specification defines a response header matching WHATWG Forbidden Response Header names, the client generator MUST omit direct header read operations or guard them behind a non-browser platform gate.

**WHY**:
The WHATWG Fetch standard explicitly filters `Set-Cookie` from `Response.headers` inside browser environments for security reasons. Any generated client invoking `resp.headers.get("set-cookie")` receives `null`, which causes runtime crashes if accompanied by code-generated assertions (`mustBeSet(...)`), even though the HTTP server set the cookie correctly.

**WHEN TO APPLY**:
Client generation engines (OpenAPI, gRPC-Web, Encore Client Generator, Swagger Codegen, tRPC).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// In client generator AST constructor:
const FORBIDDEN_RESPONSE_HEADERS = new Set([
  "set-cookie",
  "set-cookie2"
]);

export function generateHeaderExtraction(
  headerName: string, 
  targetVar: string, 
  isBrowserTarget: boolean
): string {
  const lower = headerName.toLowerCase();
  
  if (FORBIDDEN_RESPONSE_HEADERS.has(lower)) {
    if (isBrowserTarget) {
      // In browsers, cookies are automatically placed into the browser cookie jar
      // by the fetch API; user code cannot read them from response.headers.
      return `/* Header '${headerName}' is managed automatically by browser runtime */`;
    } else {
      // Server-to-server Fetch (Node, Bun, Deno) permits inspecting Set-Cookie
      return `${targetVar} = resp.headers.get(${JSON.stringify(lower)}) ?? undefined;`;
    }
  }

  // Non-forbidden headers can be safely asserted
  return `${targetVar} = mustBeSet(${JSON.stringify("Header `" + lower + "`")}, resp.headers.get(${JSON.stringify(lower)}));`;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blindly generating mustBeSet assertions on forbidden headers
function badGenerateClient(headers: string[]) {
  return headers.map(h => 
    `rtn.${h} = mustBeSet("Header \`${h}\`", resp.headers.get("${h}"))` // Crashes in browsers for Set-Cookie!
  ).join("\n");
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:46:03.775Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796460363775",
    "title": "WHATWG Forbidden Response Header Guard in Code Generators",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "encoredev-encore-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c20dffed61c4faadb0caebb5ac55665bd0ebfef19b573436dc4bb65e51bb6e61"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:46:03.775Z"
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
  "auth_token": "79f4f7c0758bd0ed70002be548d554c3b74ebfc5139221c95664b2747c31ad69"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
