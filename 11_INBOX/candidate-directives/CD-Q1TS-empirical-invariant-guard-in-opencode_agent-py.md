# Candidate Directive: [CD-Q1TS] Empirical Invariant Guard in opencode_agent.py

<!-- PROVENANCE_START
{
  "source_repository": "pierridotite/mobile-agent-testers",
  "source_url": "https://github.com/pierridotite/mobile-agent-testers",
  "source_version": "5ade1d31",
  "license": "MIT",
  "timestamp": "2026-12-23T10:01:05.729Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pierridotite-mobile-agent-testers",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) (Revision: `5ade1d31`).  
> **License**: MIT | **Timestamp**: `2026-12-23T10:01:05.729Z`  
> **Learning ID**: `learn-github-pierridotite-mobile-agent-testers`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `scripts/opencode_agent.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pierridotite/mobile-agent-testers. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2feb4752`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/opencode_agent.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
import math
_SCRIPTS_DIR = str(Path(__file__).resolve().parent)
if _SCRIPTS_DIR not in sys.path:
    sys.path.insert(0, _SCRIPTS_DIR)
from codex_agent import NOT_FOR_COMMANDS, _drain, _signal, grants   # noqa: E402
TRAVERSAL = ("..", "../*", "*/..", "*/../*")   # parent-directory traversal under allowed read/edit globs
    for action in ("read", "edit"):
        rules += [{"action": action, "resource": pattern, "effect": "deny"} for pattern in TRAVERSAL]
            step_cost = part.get("cost")
            if isinstance(step_cost, (int, float)) and not isinstance(step_cost, bool) and math.isfinite(step_cost):
                cost += step_cost
            raw_err = e.get("error")
            err = raw_err if isinstance(raw_err, dict) else {}
            raw_status = err.get("status")
            status = (
                f", HTTP {raw_status}"
                if isinstance(raw_status, int) and not isinstance(raw_status, bool)
                else ""
            )
            msg = err.get("message")
            if not msg:
                msg = (
                    raw_err if isinstance(raw_err, str)
                    else (e.get("message") if isinstance(e.get("message"), str) e
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
from codex_agent import NOT_FOR_COMMANDS, _drain, _signal, grants
            if isinstance(part.get("cost"), (int, float)) and not isinstance(part.get("cost"), bool):
                cost += part["cost"]
            err = e.get("error") if isinstance(e.get("error"), dict) else {}
            status = f", HTTP {err['status']}" if isinstance(err.get("status"), int) else ""
            failure = f"OpenCode error {err.get('type') or 'unknown'}{status}: {err.get('message') or ''}"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2feb4752` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T10:01:05.727Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798020065727",
    "title": "Empirical Invariant Guard in opencode_agent.py",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pierridotite/mobile-agent-testers",
    "source_uri": "https://github.com/pierridotite/mobile-agent-testers",
    "source_version": "HEAD",
    "content_hash": "edcd8b8d4a19f29cf83a403c01f289ab8c0bcc9a85a3512b225da6c9dd699bcd"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-23T10:01:05.727Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "8773ef1c70a1d89430a7dce757fec21123a97c0ff22359597314972a09dc2781"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
