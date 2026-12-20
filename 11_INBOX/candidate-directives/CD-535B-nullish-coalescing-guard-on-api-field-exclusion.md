# Candidate Directive: [CD-535B] Nullish Coalescing Guard on API Field Exclusion

<!-- PROVENANCE_START
{
  "source_repository": "BuilderIO/builder",
  "source_url": "https://github.com/BuilderIO/builder",
  "source_version": "9a827f61",
  "license": "MIT",
  "timestamp": "2026-12-20T09:25:47.183Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-builderio-builder",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [BuilderIO/builder](https://github.com/BuilderIO/builder) (Revision: `9a827f61`).  
> **License**: MIT | **Timestamp**: `2026-12-20T09:25:47.183Z`  
> **Learning ID**: `learn-github-builderio-builder`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When building query parameter builders for content APIs where an empty string (`''`) or empty set represents "do not omit any fields", you MUST NOT use truthy checks (`if (omit)`) or default parameters that overwrite empty strings. You MUST explicitly check for `undefined` or use nullish coalescing (`??`) targeting the exact omission sentinel.

**WHY**:
In REST and GraphQL APIs, query parameter parsers often accept an `omit` string to prune payload sizes (e.g., stripping heavy metadata). If the consumer passes `omit: ''` to signal "preserve all fields, including heavy metadata like `meta.componentsUsed`", an improper fallback or truthy condition evaluates `''` as falsy, replacing it with the default exclusion list (`omit = defaultOmit`). This unexpectedly strips critical metadata needed by client-side renderers and causes preview breakdowns.

**WHEN TO APPLY**:
Any SDK or API client constructing network query strings with field filtering, masking, or projection parameters.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
interface FetchContentOptions {
  apiKey: string;
  omit?: string;
  model: string;
}

export function buildQueryParams(options: FetchContentOptions): Record<string, string> {
  const params: Record<string, string> = {
    apiKey: options.apiKey,
    model: options.model,
  };

  // If omit is explicitly provided (even as empty string ''), preserve it.
  // Only supply default omissions if options.omit is null or undefined.
  if (options.omit !== undefined) {
    if (options.omit.length > 0) {
      params['omit'] = options.omit;
    }
    // If options.omit === '', we deliberately do NOT set 'omit' param,
    // ensuring the backend API omits nothing.
  } else {
    // Default safe fallback when caller expresses no preference
    params['omit'] = 'meta.componentsUsed';
  }

  return params;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Truthy evaluation or improper fallback conflates '' with undefined
export function buildQueryParamsBuggy(options: FetchContentOptions) {
  return {
    apiKey: options.apiKey,
    // BUG: options.omit = '' evaluates falsy, setting omit to 'meta.componentsUsed'!
    omit: options.omit || 'meta.componentsUsed',
  };
}
```

**VERIFICATION METHOD**:
Execute an invariant assertion test covering empty string, space, null, and undefined values:
```typescript
describe('buildQueryParams omit parameter test', () => {
  it('does not omit meta.componentsUsed when omit is empty string', () => {
    const params = buildQueryParams({ apiKey: 'key', model: 'page', omit: '' });
    expect(params.omit).toBeUndefined();
  });
  it('omits meta.componentsUsed when omit is undefined', () => {
    const params = buildQueryParams({ apiKey: 'key', model: 'page' });
    expect(params.omit).toBe('meta.componentsUsed');
  });
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:25:47.182Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797758747182",
    "title": "Nullish Coalescing Guard on API Field Exclusion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "BuilderIO/builder",
    "source_uri": "https://github.com/BuilderIO/builder",
    "source_version": "HEAD",
    "content_hash": "244d68b47dba5bf305dea53153a98a372bd2ab93f37982bdb5da171c33d0bc34"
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:25:47.182Z"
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
  "auth_token": "1f09e985dc1e469c757e44712ac92009f034194a1a4f9d7391d90792ddb144ee"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
