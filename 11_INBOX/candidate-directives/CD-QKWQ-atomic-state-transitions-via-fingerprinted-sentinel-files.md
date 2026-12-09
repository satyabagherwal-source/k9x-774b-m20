# Candidate Directive: [CD-QKWQ] Atomic State Transitions via Fingerprinted Sentinel Files

<!-- PROVENANCE_START
{
  "source_repository": "saltstack-salt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:10:07.558Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-saltstack-salt-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack-salt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:10:07.558Z`  
> **Learning ID**: `LEARN-EVO-saltstack-salt-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When persisting critical distributed state transitions to disk (e.g., cryptographic keys, cluster configuration markers, consensus leader locks), systems MUST write state content atomically via `mkstemp()` in the same directory, issue `os.fsync()`, and use atomic `os.replace()`. The sentinel file MUST NOT be an empty marker file; it MUST contain the cryptographic digest (e.g., `sha256:<hex>`) of the target payload. On startup, the system MUST verify the digest matches the on-disk asset before acknowledging the `COMMITTED` state, reverting to `BOOTSTRAP` if a mismatch or missing target occurs.

**WHY**:
Empty marker files create silent split-brain and desynchronization bugs. If an administrator manually modifies or rotates keys out-of-band, or if a write crashes mid-stream, an empty sentinel erroneously declares the state as `COMMITTED`, locking the node into an invalid or stale crypto-state. Validating the content fingerprint ensures disk-level consistency and automated self-healing.

**WHEN TO APPLY**:
Apply to any daemon or service persisting node-local leadership, cluster identity, cryptographic certificates, or local state commits across reboots.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import hashlib
import os
import pathlib
import tempfile

SENTINEL_PREFIX = "sha256:"


def fingerprint_bytes(data: bytes | str) -> str:
    if isinstance(data, str):
        data = data.encode("utf-8")
    return f"{SENTINEL_PREFIX}{hashlib.sha256(data).hexdigest()}"


def write_sentinel_atomic(sentinel_path: pathlib.Path, payload_bytes: bytes) -> None:
    sentinel_path.parent.mkdir(parents=True, exist_ok=True)
    digest = fingerprint_bytes(payload_bytes)

    # Place tempfile in identical directory to ensure atomic single-filesystem rename
    fd, tmp_path = tempfile.mkstemp(
        prefix=f".{sentinel_path.name}.",
        suffix=".tmp",
        dir=str(sentinel_path.parent),
    )
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as fp:
            fp.write(f"{digest}\n")
            fp.flush()
            os.fsync(fp.fileno())
        os.replace(tmp_path, sentinel_path)
    except Exception:
        try:
            os.unlink(tmp_path)
        except OSError:
            pass
        raise

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:10:07.704Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807407704",
    "title": "Atomic State Transitions via Fingerprinted Sentinel Files",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "saltstack-salt-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8d2e595134747687e65a4f0f66c9c4b7d46ccbdcf02622dcc0f2d0524962206f"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:10:07.704Z"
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
  "auth_token": "47c681ef2cadccfc1c5629d021f81267b969fae9949508f7cc56351aea97a5a0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
