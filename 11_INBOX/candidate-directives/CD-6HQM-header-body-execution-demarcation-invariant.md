# Candidate Directive: [CD-6HQM] Header-Body Execution Demarcation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage/SQLPage",
  "source_url": "https://github.com/sqlpage/SQLPage",
  "source_version": "32e79de6",
  "license": "MIT",
  "timestamp": "2026-12-28T23:12:03.406Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sqlpage-sqlpage",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage/SQLPage](https://github.com/sqlpage/SQLPage) (Revision: `32e79de6`).  
> **License**: MIT | **Timestamp**: `2026-12-28T23:12:03.406Z`  
> **Learning ID**: `learn-github-sqlpage-sqlpage`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Flushing response chunk immediately on each row without tracking header commitment
async fn process_row_bad(writer: &mut ResponseWriter, data: JsonValue) {
    if data["component"] == "redirect" {
        // ERROR: If body bytes were written previously, writing HTTP 302 here fails
        // or writes raw text into the HTML output stream!
        writer.write_header("Location", data["link"].as_str().unwrap()).await;
    } else {
        writer.write_chunk(render_html(data)).await; // Premature commit
    }
}
```

**VERIFICATION METHOD**:
Run an integration test executing a SQL file containing:
```sql
SELECT 'http_header' AS component, 'X-Test-One' AS "X-Test-One";
SELECT 'table' AS component;
SELECT 1 AS val;
SELECT 'http_header' AS component, 'X-Test-Two' AS "X-Test-Two";
```
Assert that `X-Test-One` is present in the response headers, the body contains the rendered table, and the trailing `http_header` component triggers a diagnostic warning or log without corrupting the streamed body chunk.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T23:12:03.404Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798499523404",
    "title": "Header-Body Execution Demarcation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sqlpage/SQLPage",
    "source_uri": "https://github.com/sqlpage/SQLPage",
    "source_version": "HEAD",
    "content_hash": "1f1b5e86ba6b78d3c23617a1b94fa8c2a917b0d799d2a1c62039f8118c3b62d8"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-28T23:12:03.404Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "38cc2cb78833bc4fba3479ac65417d6c2d8b9e0dc7b0933e9ad0fe4d9d87dd20"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
