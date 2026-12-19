# Candidate Directive: [CD-EPWU] Guarded Asynchronous Polling with Monotonic Time & Jittered Backoff

<!-- PROVENANCE_START
{
  "source_repository": "hf-minimaxai-minimax-h3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:17:36.403Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-minimaxai-minimax-h3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-minimaxai-minimax-h3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:17:36.403Z`  
> **Learning ID**: `LEARN-EVO-hf-minimaxai-minimax-h3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Client and bridge integrations consuming long-running multimodal synthesis tasks (video/audio generation) MUST NOT execute unconstrained `while True` sleep loops or rely on system clock diffs (`time.time()`). They MUST utilize monotonic clocks (`time.monotonic()`), exponential backoff with full jitter, an unyielding absolute ceiling deadline, and an explicit terminal state assertion.

**WHY**:
Generative video inference tasks range from 30 seconds to over 10 minutes depending on queue depth, latent resolution (e.g., 2K), and sequence length (15s). Fixed-interval polling causes server-side DDOS / connection starvation during GPU queue spikes, and standard system time (`time.time()`) is subject to NTP clock skew or leap seconds, which can trigger infinite loops or premature timeout aborts while tasks are completing.

**WHEN TO APPLY**:
All client SDKs, model-serving orchestration proxies, and microservice workers interacting with asynchronous diffusion/generative APIs (e.g., MiniMax Video Generation API v2).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import time
import random
import requests
from typing import Dict, Any, Optional

class SynthesisTaskTimeout(TimeoutError):
    pass

class SynthesisTaskFailed(RuntimeError):
    pass

def poll_generation_result(
    task_id: str,
    api_url: str,
    api_key: str,
    timeout_seconds: float = 900.0,
    initial_interval: float = 2.0,
    max_interval: float = 30.0,
    backoff_multiplier: float = 1.5
) -> Dict[str, Any]:
    """
    Polls an asynchronous generation endpoint with monotonic deadline enforcement,
    jittered exponential backoff, and strict payload validation.
    """
    deadline = time.monotonic() + timeout_seconds
    interval = initial_interval
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    }

    while True:
        current_time = time.monotonic()
        if current_time >= deadline:
            raise SynthesisTaskTimeout(
                f"Task {task_id} failed to complete within {timeout_seconds} seconds."
            )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:17:36.558Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671856558",
    "title": "Guarded Asynchronous Polling with Monotonic Time & Jittered Backoff",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-minimaxai-minimax-h3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ebea7535f9912e296491be6c42e19ba583ef7116440a99a99aa0e6f998ff52b3"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:17:36.558Z"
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
  "auth_token": "a8bf73edfd9aab18a4dc27aa05b671a419a5fff69b5df5efb05609f8bb5cb90d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
