# Candidate Directive: [CD-5XF4] Pre-Execution Conservative Budget Reservation Pattern

<!-- PROVENANCE_START
{
  "source_repository": "Bitterbot-AI/bitterbot-desktop",
  "source_url": "https://github.com/Bitterbot-AI/bitterbot-desktop",
  "source_version": "3ac2d86a",
  "license": "MIT",
  "timestamp": "2026-12-15T01:36:11.632Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bitterbot-ai-bitterbot-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop) (Revision: `3ac2d86a`).  
> **License**: MIT | **Timestamp**: `2026-12-15T01:36:11.632Z`  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
            raise RuntimeError("API budget exhausted before request; circuit breaker tripped.")

        req_id = uuid.uuid4().hex
        record = {
            "id": req_id,
            "kind": kind,
            "reserved_usd": reserved_usd,
            "status": "inflight",
            "started_at": time.time(),
        }
        self.charged += reserved_usd
        self._save(record, reserved_usd)

        try:
            req = urllib.request.Request(
                spec["base_url"].rstrip("/") + "/chat/completions",
                data=raw_payload,
                headers={
                    "Content-Type": "application/json",
                    "Authorization": f"Bearer {self.keys[spec['key_env']]}"
                }
            )
            with urllib.request.urlopen(req, timeout=spec.get("timeout", 60)) as res:
                payload = json.load(res)

            usage = payload.get("usage")
            if not usage or "prompt_tokens" not in usage or "completion_tokens" not in usage:
                raise RuntimeError("Endpoint omitted token usage; conservative reservation retained.")

            actual_usd = (
                (usage["prompt_tokens"] * spec["input_per_million"]) +
                (usage["completion_tokens"] * spec["output_per_million"])
            ) / 1e6

            record["status"] = "success"
            record["cost_usd"] = actual_usd
            # Adjust charged amount: replace reserved with actual
            self.charged += (actual_usd - reserved_usd)
            self._save(record, actual_usd)
            return payload

        except Exception as exc:
            record["status"] = "error"
            record["error"] = type(exc).__name__
            self._save(record, reserved_usd)
            raise

    def _save(self, record: dict, charged: float):
        self.db.execute(
            "INSERT INTO requests VALUES (?, ?, ?) "
            "ON CONFLICT(id) DO UPDATE SET charged=excluded.charged, payload=excluded.payload",
            (record["id"], charged, json.dumps(record))
        )
        self.db.commit()
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Post-execution accounting without reservation
def dispatch_call_unsafe(spec, body):
    # DANGEROUS: If 10 requests fire concurrently, all pass the budget check!
    if get_total_spent() > BUDGET_LIMIT:
        raise Exception("Over budget")
    
    # If network hangs, timeout triggers, or process crashes here:
    # spend is NEVER recorded, creating ghost costs.
    response = requests.post(spec["url"], json=body)
    record_actual_usage(response.json()["usage"])
    return response.json()
```

**VERIFICATION METHOD**:
Enforce via integration tests simulating API dropouts:
```python
def test_budget_reservation_retained_on_timeout():
    broker = BoundedAPIBroker(TEST_DIR, {"budget_usd": 10.0, "models": {...}}, KEYS)
    initial_charge = broker.charged
    try:
        broker.call_with_reservation("llm", {"prompt": "test", "simulate_timeout": True})
    except TimeoutError:
        pass
    # Prove that the reservation remains charged in SQLite and ledger
    assert broker.charged > initial_charge
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T01:36:11.630Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797298571630",
    "title": "Pre-Execution Conservative Budget Reservation Pattern",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Bitterbot-AI/bitterbot-desktop",
    "source_uri": "https://github.com/Bitterbot-AI/bitterbot-desktop",
    "source_version": "HEAD",
    "content_hash": "8b5fe4b3e474c4dde07ef168fe073ffadcc85e706dede306a9af47607aa0f26e"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T01:36:11.630Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "6a31295e658bfca99a8d91a3eadf0365ca29dc0ddcc2e282d82a6e4a22d660df"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
