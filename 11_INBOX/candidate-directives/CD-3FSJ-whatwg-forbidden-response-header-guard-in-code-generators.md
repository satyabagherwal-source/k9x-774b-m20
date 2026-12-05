# Candidate Directive: [CD-3FSJ] WHATWG Forbidden Response Header Guard in Code Generators

<!-- PROVENANCE_START
{
  "source_repository": "encoredev/encore",
  "source_url": "https://github.com/encoredev/encore",
  "source_version": "ed9ea017",
  "license": "MPL-2.0",
  "timestamp": "2026-12-05T08:45:27.091Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-encoredev-encore",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [encoredev/encore](https://github.com/encoredev/encore) (Revision: `ed9ea017`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-05T08:45:27.091Z`  
> **Learning ID**: `learn-github-encoredev-encore`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Run Jest / Vitest / Playwright test suite against the generated TypeScript client using a simulated browser DOM environment (`jsdom` or browser context). Verify that calling an endpoint returning cookies does not throw assertion exceptions.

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
    "title": "WHATWG Forbidden Response Header Guard in Code Generators",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "encoredev/encore",
    "source_uri": "https://github.com/encoredev/encore",
    "source_version": "HEAD",
    "content_hash": "3aea333576fc13eb9a308b78087dc9e7a9fbe6013c99d3e501f6365eafb9f14a"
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
  "auth_token": "aa4a1e72ae90e1451b00a828f828e5c6c4ca2535b802359c6dec8061d9fa8eec"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
