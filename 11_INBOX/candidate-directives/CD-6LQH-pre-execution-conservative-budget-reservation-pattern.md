# Candidate Directive: [CD-6LQH] Pre-Execution Conservative Budget Reservation Pattern

<!-- PROVENANCE_START
{
  "source_repository": "bitterbot-ai-bitterbot-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T01:36:43.005Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bitterbot-ai-bitterbot-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T01:36:43.005Z`  
> **Learning ID**: `LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Autonomous agents invoking billable downstream APIs (LLMs, zero-knowledge provers, or on-chain transaction facilitators) MUST lock and reserve a pessimistic upper bound of tokens/funds in an atomic, persistent transactional ledger PRIOR to dispatching the network payload, and MUST adjust to actual usage only upon successful receipt and verification of the endpoint telemetry.

**WHY**:
Network requests can time out, drop TCP connections, or stall after the remote endpoint has already incurred the compute cost. If budget tracking occurs post-hoc (in a `.then()` or `finally` block based on response metadata), an unhandled timeout or killed child process under-reports spend. Concurrently executing agent branches can overrun hard budget limits, causing runaway cloud billing or overdrawn agentic smart wallets.

**WHEN TO APPLY**:
Apply in any autonomous loop, LLM evaluation harness, or micro-payment settlement client where budget overruns must result in immediate circuit breaker trips.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Sourced from benchmarks/longmemeval-v2/core.py
import sqlite3
import fcntl
import uuid
import hashlib
import json
import urllib.request
import time

class BoundedAPIBroker:
    def __init__(self, root_path, config, keys):
        self.root = root_path
        self.config = config
        self.keys = keys
        self.budget_lock = (self.root / "budget.lock").open("a")
        fcntl.flock(self.budget_lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
        self.db = sqlite3.connect(self.root / "accounting.sqlite")
        self.db.execute(
            "CREATE TABLE IF NOT EXISTS requests ("
            "id TEXT PRIMARY KEY, charged REAL NOT NULL, payload TEXT NOT NULL)"
        )
        self.charged = self.db.execute(
            "SELECT COALESCE(sum(charged), 0) FROM requests"
        ).fetchone()[0]

    def call_with_reservation(self, kind: str, body: dict) -> dict:
        spec = self.config["models"][kind]
        raw_payload = json.dumps(body).encode("utf-8")
        output_limit = body.get("max_tokens", 4096)
        
        # Conservative upper bound: payload byte length + token overhead
        input_bound = max(len(raw_payload) + 4096, spec.get("input_reservation_tokens", 0))
        reserved_usd = (
            (input_bound * spec["input_per_million"]) +
            (output_limit * spec["output_per_million"])
        ) / 1e6

        if self.charged + reserved_usd > self.config["budget_usd"]:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T01:36:43.142Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797298603142",
    "title": "Pre-Execution Conservative Budget Reservation Pattern",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bitterbot-ai-bitterbot-desktop-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7f81506a28caa84cfaa9c2981c3ac3c05bdfac512016c75a101e5723cff1d5f4"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-15T01:36:43.142Z"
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
  "auth_token": "51f0dcdc470c1381d17ee92bae99aca120a1d6d4a670a33c569a59da4e11fa8f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
