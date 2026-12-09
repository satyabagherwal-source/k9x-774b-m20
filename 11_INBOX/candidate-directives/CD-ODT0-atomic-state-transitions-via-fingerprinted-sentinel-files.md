# Candidate Directive: [CD-ODT0] Atomic State Transitions via Fingerprinted Sentinel Files

<!-- PROVENANCE_START
{
  "source_repository": "saltstack/salt",
  "source_url": "https://github.com/saltstack/salt",
  "source_version": "e47a6ed4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T09:08:25.188Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-saltstack-salt",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack/salt](https://github.com/saltstack/salt) (Revision: `e47a6ed4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T09:08:25.188Z`  
> **Learning ID**: `learn-github-saltstack-salt`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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


def verify_sentinel_state(
    sentinel_path: pathlib.Path, on_disk_bytes: bytes | None
) -> bool:
    if on_disk_bytes is None or not sentinel_path.is_file():
        return False

    try:
        content = sentinel_path.read_text(encoding="utf-8").strip()
    except OSError:
        return False

    if not content.startswith(SENTINEL_PREFIX):
        return False

    expected_digest = fingerprint_bytes(on_disk_bytes)
    if content != expected_digest:
        # Detected stale sentinel or out-of-band disk modification: revert sentinel
        try:
            sentinel_path.unlink(missing_ok=True)
        except OSError:
            pass
        return False

    return True
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Empty touch files or non-fsynced direct file writes
def commit_state_unsafe(flag_path, state_data):
    with open("/etc/app/state.key", "wb") as f:
        f.write(state_data)  # Vulnerable to torn writes on crash
    # Touching an empty file gives no guarantee the payload matches the flag
    pathlib.Path(flag_path).touch()
```

**VERIFICATION METHOD**:
Inject simulated power faults (or `kill -9`) during write operations; verify on next boot that partial sentinels are treated as uncommitted, and assert that mutating a single byte in the payload causes `verify_sentinel_state` to delete the stale sentinel and transition back to `BOOTSTRAP`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:08:25.186Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807305186",
    "title": "Atomic State Transitions via Fingerprinted Sentinel Files",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "saltstack/salt",
    "source_uri": "https://github.com/saltstack/salt",
    "source_version": "HEAD",
    "content_hash": "573e5fc8acae4ba1e408a3fcf76a736fe95bccd541902b4dec6932c6245f0ee5"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:08:25.186Z"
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
  "auth_token": "c8bcf68dbb247a79edb70346309c3f316f0fe29a86f50a06017cfe55940835ad"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
