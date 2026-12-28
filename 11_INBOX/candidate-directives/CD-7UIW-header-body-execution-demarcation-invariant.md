# Candidate Directive: [CD-7UIW] Header-Body Execution Demarcation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage-sqlpage-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T23:13:06.476Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sqlpage-sqlpage-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage-sqlpage-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T23:13:06.476Z`  
> **Learning ID**: `LEARN-EVO-sqlpage-sqlpage-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In query-driven web runtimes where database results manipulate protocol-level headers (cookies, status codes, content-types, cache headers), the execution engine MUST defer response commit until either the first visual/body component is encountered OR the query stream terminates. Once the HTTP status and headers are written to the transport layer, subsequent protocol manipulation MUST be rejected with a deterministic, recoverable error rather than silently dropped or written into the response payload.

**WHY**:
HTTP protocols (HTTP/1.1 and HTTP/2 framing) require all response headers to precede body frames. If an engine streams body bytes immediately upon the first row, any subsequent statement executing `SELECT 'redirect' AS component, '/login' AS link` cannot modify the wire headers. This leads to broken protocol framing, leaked unauthenticated content, or silent header dropping.

**WHEN TO APPLY**:
Apply to any web runtime, proxy, or server framework where query results, stream items, or async generators drive HTTP headers dynamically.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub enum PageContext {
    Header(HeaderContext),
    Body {
        http_response: HttpResponseBuilder,
        renderer: AnyRenderBodyContext,
    },
    Close(HttpResponse),
}

impl HeaderContext {
    pub async fn handle_row(self, data: JsonValue) -> anyhow::Result<PageContext> {
        let component = get_object_str(&data, "component");
        
        match component.and_then(|s| HeaderComponent::try_from(s).ok()) {
            Some(HeaderComponent::StatusCode) => {
                let code = data.get("status")
                    .and_then(|v| v.as_u64())
                    .ok_or_else(|| anyhow::anyhow!("status_code requires an integer 'status'"))?;
                let mut ctx = self;
                ctx.response.status(StatusCode::from_u16(u16::try_from(code)?)?);
                ctx.has_status = true;
                Ok(PageContext::Header(ctx))
            }
            Some(HeaderComponent::Redirect) => {
                let link = data.get("link")
                    .and_then(|v| v.as_str())
                    .ok_or_else(|| anyhow::anyhow!("redirect requires 'link'"))?;
                let mut res = self.response;
                res.status(StatusCode::FOUND);
                res.insert_header((header::LOCATION, link));
                Ok(PageContext::Close(res.finish()))
            }
            // Visual component encountered -> Commit headers and initialize renderer
            _ => self.start_body(data).await,
        }
    }
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T23:13:06.629Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798499586629",
    "title": "Header-Body Execution Demarcation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sqlpage-sqlpage-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "32e18e71ba5ec310070336d282172eaf34031631786b40546298f6f3670cae64"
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
        "Harvested/verified timestamp recorded: 2026-12-28T23:13:06.630Z"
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
  "auth_token": "e9475d99edf36962817d6d87bdc6f912ae7486a93f5751c88e01fdf7189bec03"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
