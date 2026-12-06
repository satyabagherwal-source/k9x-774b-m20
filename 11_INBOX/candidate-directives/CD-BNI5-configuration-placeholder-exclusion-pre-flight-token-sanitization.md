# Candidate Directive: [CD-BNI5] Configuration Placeholder Exclusion & Pre-Flight Token Sanitization

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo-mcp-memory-service-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:07:30.198Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-doobidoo-mcp-memory-service-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo-mcp-memory-service-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:07:30.198Z`  
> **Learning ID**: `LEARN-EVO-doobidoo-mcp-memory-service-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Templates, distribution configurations, and default settings files MUST NOT ship human-readable mock strings (e.g., `"auto-detect"`, `"YOUR_API_KEY"`, `"placeholder"`) as functional configuration properties. Unconfigured authentication parameters MUST be initialized as empty strings (`""`) or `null`. Furthermore, transport client interceptors MUST evaluate authentication tokens against structural emptiness (`!token || token.trim() === ''`) prior to injecting authentication headers (`Authorization`, `X-API-Key`).

**WHY**:
Defaulting credentials to strings like `"auto-detect"` leads client networking layers to extract the literal string and construct active authorization headers (e.g., `Authorization: Bearer auto-detect`). When interacting with permissive or anonymously accessible servers, a missing credential allows access, whereas an invalid, non-empty credential causes an authentication rejection (HTTP 401). Synthetic placeholders also inhibit environmental fallback chains (such as falling back to `process.env.MCP_API_KEY`).

**WHEN TO APPLY**:
Apply to configuration templates, JSON/YAML schemas, bootstrapping scripts, and HTTP client interceptors across all ecosystems.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Complete production-grade HTTP authorization header constructor
function buildAuthHeaders(configuredKey, envKey) {
    const headers = {};
    
    // Resolve token: prioritize explicit config, fall back to environment variable
    const rawToken = (configuredKey && configuredKey.trim() !== '') 
        ? configuredKey 
        : (envKey && envKey.trim() !== '' ? envKey : null);

    // Structural guard: Reject mock tokens and ensure strictly valid format
    const FORBIDDEN_PLACEHOLDERS = new Set(['auto-detect', 'placeholder', 'your_api_key', 'test-key']);
    
    if (rawToken && !FORBIDDEN_PLACEHOLDERS.has(rawToken.toLowerCase())) {
        headers['Authorization'] = `Bearer ${rawToken.trim()}`;
        headers['X-API-Key'] = rawToken.trim();
    }
    
    return headers;
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// DEFECTIVE PATTERN: Config ships placeholder; interceptor blindly attaches it
// config.json: { "apiKey": "auto-detect" }
function makeRequest(config, payload) {
    const headers = { 'Content-Type': 'application/json' };
    
    // DANGER: Sends "Bearer auto-detect" to the server, breaking anonymous fallbacks
    if (config.apiKey) {
        headers['Authorization'] = `Bearer ${config.apiKey}`;
    }
    return fetch('/api/endpoint', { headers, body: payload });
}
```

**VERIFICATION METHOD**:
Execute continuous static verification across configuration templates and runtime defaults:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:07:30.365Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796548050365",
    "title": "Configuration Placeholder Exclusion & Pre-Flight Token Sanitization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo-mcp-memory-service-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a8fe7863c03f1fd8e62a87435e5eba39d3a784a446c43ea59891e9e30fb506f2"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:07:30.365Z"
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
  "auth_token": "f8c293c599d640d2565874d0c5bc808a380d993eb82925b9371980cb22c428db"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
