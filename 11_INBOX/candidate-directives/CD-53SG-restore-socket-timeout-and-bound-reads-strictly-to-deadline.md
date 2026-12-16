# Candidate Directive: [CD-53SG] restore socket timeout and bound reads strictly to deadline

<!-- PROVENANCE_START
{
  "source_repository": "anshpay/simbox",
  "source_url": "https://github.com/anshpay/simbox",
  "source_version": "c1c11bc3",
  "license": "MIT",
  "timestamp": "2026-12-16T09:47:06.736Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-anshpay-simbox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anshpay/simbox](https://github.com/anshpay/simbox) (Revision: `c1c11bc3`).  
> **License**: MIT | **Timestamp**: `2026-12-16T09:47:06.736Z`  
> **Learning ID**: `learn-github-anshpay-simbox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/simbox/core/net.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in anshpay/simbox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a93a7b2f`: net): restore socket timeout and bound reads strictly to deadline. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/simbox/core/net.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    orig_timeout: float | None = None
    if active_sock is not None:
        try:
            orig_timeout = active_sock.gettimeout()
        except (AttributeError, OSError):
            # Leave the socket untouched if its original mode cannot be restored.
            active_sock = None
    try:
        while True:
            remaining_time = deadline - time.monotonic()
            if remaining_time <= 0.0:
                raise EngineInstallError(f"Download from {url} exceeded wall-clock deadline")
            if active_sock is not None:
                # None or nonblocking (0.0) wait up to the remaining deadline so a
                # nonblocking read1() returning None/b"" on EAGAIN never silently truncates
                # an undeclared-length body; finally: always restores orig_timeout.
                if orig_timeout is not None and orig_timeout > 0.0:
                    remaining_time = min(orig_timeout, remaining_time)
                with contextlib.suppress(OSError):
                    active_sock.settimeout(remaining_time)
            try:
                chunk = read_fn(DOWNLOAD_CHUNK_SIZE)
            except TimeoutError as exc:
                raise EngineInstal
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
    while True:
        remaining_time = deadline - time.monotonic()
        if remaining_time <= 0.0:
            raise EngineInstallError(f"Download from {url} exceeded wall-clock deadline")
                active_sock.settimeout(max(0.05, remaining_time))
        try:
            chunk = read_fn(DOWNLOAD_CHUNK_SIZE)
        except TimeoutError as exc:
            raise EngineInstallError(f"Download from {url} exceeded wall-clock deadline") from exc
        if not chunk:
            break
        total_bytes += len(chunk)
        if total_bytes > max_bytes:
            raise EngineInstallError(
                f"Response from {url} exceeded size limit of {max_bytes} bytes"
            )
        if declared is not None and total_bytes > declared:
            raise EngineInstallError(
                f"Download from {url} exceeded declared Content-Length: received {total_bytes} "
                f"of {declared} bytes"
            )
        if sink is not None:
            sink.write(chunk)
        else:
            chunks.append(chunk)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a93a7b2f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T09:47:06.734Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797414426734",
    "title": "restore socket timeout and bound reads strictly to deadline",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anshpay/simbox",
    "source_uri": "https://github.com/anshpay/simbox",
    "source_version": "HEAD",
    "content_hash": "7a8096ffbb199e3c42dd216507b7ce9a4cae01ed82cb811e81ec1fa779f47bb2"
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
        "Harvested/verified timestamp recorded: 2026-12-16T09:47:06.734Z"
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
  "auth_token": "2f13946d067392925faf5f791a126215e020256548c5b49029be8c04431bf5ef"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
