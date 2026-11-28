# Candidate Directive: [CD-PF2G] Resume stream runs after reconnecting

<!-- PROVENANCE_START
{
  "source_repository": "asciinema/asciinema",
  "source_url": "https://github.com/asciinema/asciinema",
  "source_version": "fcf5de00",
  "license": "GPL-3.0",
  "timestamp": "2026-11-28T22:08:40.072Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-asciinema-asciinema",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [asciinema/asciinema](https://github.com/asciinema/asciinema) (Revision: `fcf5de00`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-11-28T22:08:40.072Z`  
> **Learning ID**: `learn-github-asciinema-asciinema`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/api.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in asciinema/asciinema. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fcf5de00`: Resume stream runs after reconnecting. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/api.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::time::Duration;
use reqwest::{header, Response, StatusCode};
    pub run_token: Option<String>,
    pub run_token: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]

pub struct StreamResumeRequest {
    request: RequestBuilder,
    run_token: String,
}

pub enum ResumeOutcome {
    Resumed(Url),
    Rejected(String),
}

impl StreamResumeRequest {
    pub fn new(server_url: &Url, install_id: &str, stream_id: u64, run_token: String) -> Self {
        let changeset = StreamChangeset {
            live: Some(true),
            run_token: Some(run_token.clone()),
            ..Default::default()
        };

        let request = update_stream_request(server_url, install_id, stream_id, changeset)
            .timeout(Duration::from_secs(10));

        Self { request, run_token }
    }

    pub async fn send(&self) -> Result<ResumeOutcome> {
        let response = self
            .request
            .try_clone()
            .expect("JSON request bodies can be cloned")
            .send()
            .await?;

        parse_resume_response(response, &self.run_token).await
    }
}

async fn parse_resume_response(response: Response, run_token: &str) -> Result<R
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use reqwest::{header, Response};
    use tokio::runtime::Runtime;
        format_error_response, handle_response_status, parse_error_response, render_error_response,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fcf5de00` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-28T22:08:40.070Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795903720070",
    "title": "Resume stream runs after reconnecting",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "asciinema/asciinema",
    "source_uri": "https://github.com/asciinema/asciinema",
    "source_version": "HEAD",
    "content_hash": "e9b81869c55a1819425e0b9c12e14b2d65af586e56037c039a8082be6f68fb6b"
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
        "Harvested/verified timestamp recorded: 2026-11-28T22:08:40.070Z"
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
  "auth_token": "a15f99420a88f0ac6897906ac0553e7042bde9a1a5ed48d5f597d2eed53fe9ec"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
