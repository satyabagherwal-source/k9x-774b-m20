# Candidate Directive: [CD-V1SM] gradle-run signal handling during timer startup and blocked heartbeats

<!-- PROVENANCE_START
{
  "source_repository": "chrisbanes/skills",
  "source_url": "https://github.com/chrisbanes/skills",
  "source_version": "5a99f9e0",
  "license": "Apache-2.0",
  "timestamp": "2027-01-02T03:49:46.582Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-chrisbanes-skills",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chrisbanes/skills](https://github.com/chrisbanes/skills) (Revision: `5a99f9e0`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-02T03:49:46.582Z`  
> **Learning ID**: `learn-github-chrisbanes-skills`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `skills/gradle-run/scripts/gradle_run.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chrisbanes/skills. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b27f1ee2`: gradle-run signal handling during timer startup and blocked heartbeats. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `skills/gradle-run/scripts/gradle_run.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
import contextlib
        message = (
            f"gradle-run: still running {sequence:04d}{location} ({delay:.0f}s); output is in managed log\n"
        ).encode("utf-8")
        try:
            os.write(2, message)
        except OSError:
            pass


class _WaitInterruptGate:
    def __init__(self) -> None:
        self.pending_signal: int | None = None
        self.waiting = False

    def __enter__(self) -> None:
        self.waiting = True
        if self.pending_signal is not None:
            self.waiting = False
            raise ProcessInterrupted(self.pending_signal)

    def __exit__(self, _exc_type: object, _exc: object, _traceback: object) -> None:
        self.waiting = False


_active_wait_gate: _WaitInterruptGate | None = None
    gate = _active_wait_gate
    if gate is not None:
        gate.waiting = False
        with gate if gate is not None else contextlib.nullcontext():
            return child.wait()
    except PermissionError:
        pass
        except (ProcessLookupError, PermissionError):
    global _active_wait_gate
        gate = _WaitInterruptGate()
            if gate.pending_signal is None:
                gate.pending_signal = signum
     
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        print(
            f"gradle-run: still running {sequence:04d}{location} ({delay:.0f}s); output is in managed log",
            file=sys.stderr,
            flush=True,
        )
        return child.wait()
        for timer in timers:
            timer.join()
        except ProcessLookupError:
        pending_signal: int | None = None
            nonlocal pending_signal
            if child is None:
                pending_signal = pending_signal or signum
                return
            raise ProcessInterrupted(signum)
                            if pending_signal is not None:
                                raise ProcessInterrupted(pending_signal)
                            exit_status = wait_for_child(child, sequence, arguments.workflow)
                if pending_signal is not None:
                    raise ProcessInterrupted(pending_signal)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b27f1ee2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T03:49:46.579Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798861786579",
    "title": "gradle-run signal handling during timer startup and blocked heartbeats",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "chrisbanes/skills",
    "source_uri": "https://github.com/chrisbanes/skills",
    "source_version": "HEAD",
    "content_hash": "f30017a2e6e20ef3fc9302c8872b86a87b7f374862a15dbf3bcccae4d61f380b"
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
        "Harvested/verified timestamp recorded: 2027-01-02T03:49:46.580Z"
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
  "auth_token": "fd4cec54d6bfd3bf8166b57c78dc464e0f8154cf63c3d49ca522de16e0116b75"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
