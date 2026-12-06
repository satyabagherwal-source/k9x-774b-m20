# Candidate Directive: [CD-8M1U] Configuration Placeholder Exclusion & Pre-Flight Token Sanitization

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo/mcp-memory-service",
  "source_url": "https://github.com/doobidoo/mcp-memory-service",
  "source_version": "4132641b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T09:05:08.514Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-doobidoo-mcp-memory-service",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) (Revision: `4132641b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T09:05:08.514Z`  
> **Learning ID**: `learn-github-doobidoo-mcp-memory-service`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```javascript
const assert = require('assert');
const fs = require('fs');
const path = require('path');

test('configuration defaults must contain empty auth tokens', () => {
    const configPaths = ['config.json', 'config.template.json'];
    for (const relPath of configPaths) {
        const raw = fs.readFileSync(path.resolve(__dirname, relPath), 'utf8');
        const parsed = JSON.parse(raw);
        const apiKey = parsed.memoryService?.http?.apiKey;
        assert.strictEqual(
            apiKey, 
            '', 
            `Security assertion failed: ${relPath} contains active/placeholder key "${apiKey}"`
        );
    }
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:05:08.507Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547908507",
    "title": "Configuration Placeholder Exclusion & Pre-Flight Token Sanitization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo/mcp-memory-service",
    "source_uri": "https://github.com/doobidoo/mcp-memory-service",
    "source_version": "HEAD",
    "content_hash": "39f7fd8c21a5bb451fff7817b35aadc6625ac8d5257b5168f936b67e82798f8d"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:05:08.507Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "3644ee3ecba1e1d0f3fa048792ca35d88fad151b2f7935835347e815947aead3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
