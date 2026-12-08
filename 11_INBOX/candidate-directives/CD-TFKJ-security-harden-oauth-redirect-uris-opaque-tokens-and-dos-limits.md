# Candidate Directive: [CD-TFKJ] security): harden OAuth redirect URIs, opaque tokens, and DoS limits

<!-- PROVENANCE_START
{
  "source_repository": "googleanalytics-google-analytics-mcp-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T19:40:31.740Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-googleanalytics-google-analytics-mcp-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [googleanalytics-google-analytics-mcp-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T19:40:31.740Z`  
> **Learning ID**: `LEARN-EVO-googleanalytics-google-analytics-mcp-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in googleanalytics/google-analytics-mcp. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `32503a91`: security): harden OAuth redirect URIs, opaque tokens, and DoS limits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
  Note: The built-in `--oauth` provider issues opaque server-side MCP tokens
  (keeping upstream Google access and refresh tokens strictly on the server)
  and stores Dynamic Client Registration (DCR) entries, pending authorization
  state, and token mappings in process memory (run as a single instance or with
  sticky sessions; restarts require re-authentication).

  By default, `--oauth` only allows MCP clients to register loopback HTTP
  redirect URIs (`http://localhost`, `http://127.0.0.1`, `http://[::1]` on any
  port). For hosted web MCP clients, explicitly allowlist their documented
  callback URLs (matched exactly) using `ANALYTICS_MCP_ALLOWED_REDIRECT_URIS`
  (or `--allowed-redirect-uris`):

  ```shell
  export ANALYTICS_MCP_ALLOWED_REDIRECT_URIS="https://claude.ai/api/mcp/auth_callback"
  ```

  To also require an RFC 7591 Bearer initial access token on `POST /register`,
  set `ANALYTICS_MCP_DCR_TOKEN` (or `--dcr-token`). Leave this unset for
  standard MCP clients such as `claude.ai`, Claude Code, or Gemini CLI that
  rely on open DCR, and set it only in managed environments where you control
  client provisioning.

  Built-in OAuth rate limiting keys on the peer socket 
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
  Note: The built-in `--oauth` provider stores dynamic client registrations,
  pending authorization state, and refresh tokens in process memory (run as a
  single instance or with sticky sessions; restarts require re-authentication).
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `32503a91` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T19:40:31.887Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796758831887",
    "title": "security): harden OAuth redirect URIs, opaque tokens, and DoS limits",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "googleanalytics-google-analytics-mcp-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d2be596e8778690622451be5d81c2263cc8c4eaf47d2b932e28b021739c95ecb"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-08T19:40:31.888Z"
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
  "auth_token": "cba90032115adbab02fb27b6dd5319c0e0e66ef75d1e0b200bcd71456d39f6aa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
