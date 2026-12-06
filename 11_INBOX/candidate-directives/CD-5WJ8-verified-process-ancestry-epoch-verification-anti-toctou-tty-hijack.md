# Candidate Directive: [CD-5WJ8] Verified Process Ancestry Epoch Verification (Anti-TOCTOU TTY Hijack)

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:31:01.619Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:31:01.619Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an out-of-band diagnostic or hook bridge process transmits terminal sequences, elevates privileges, or targets a local TTY/PTS on behalf of a parent execution unit, it **MUST NOT** rely solely on raw PID identification (`os.getppid()` or claimed JSON payload IDs). The verification logic **MUST** bind the PID to its process start-time epoch (`/proc/<pid>/stat` field 22 or BSD/macOS `ps -o lstart=`) and verify terminal file descriptor ownership (`st_rdev` matching `stat(/dev/tty)`).

**WHY**:
PIDs are rapidly recycled on POSIX systems. If a child hook fires after an agent exits, a newly spawned process could receive the recycled PID. Emitting control sequences (such as terminal responses or bracketed paste commands) into a TTY owned by an unrelated process causes stream corruption or arbitrary command injection into the successor process.

**WHEN TO APPLY**:
Any daemon, CLI hook, or supervisor inspecting `/proc` or communicating via local unix sockets/PTYs across process boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# pebrel_app/res/hooks/remote_bridge.py & remote_tmux.py
def process_identity(source):
    pid = os.getppid()
    # Bound the ancestry walk to prevent infinite loops in broken namespace graphs
    for _ in range(48):
        try:
            stat_path = Path(f"/proc/{pid}/stat")
            if not stat_path.exists():
                break
            stat_content = stat_path.read_text()
            # Kernel stat format: pid (comm) state ppid pgrp session tty_nr tpgid ... starttime (field 22)
            fields = stat_content[stat_content.rfind(")") + 2:].split()
            epoch = fields[19] # Field 22 (0-indexed offset 19 after comm split)
            cmdline_bytes = Path(f"/proc/{pid}/cmdline").read_bytes()
            argv = [arg.decode("utf-8", "replace") for arg in cmdline_bytes.split(b"\0")[:3]]
            
            if provider_argv_matches(source, argv):
                # Bind PID with monotonic kernel process start-time epoch
                return f"{pid}:{epoch}"
            
            parent = int(fields[1])
            if parent <= 1 or parent == pid:
                break
            pid = parent
        except (OSError, ValueError, IndexError):
            break
    return None
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Trusting untrusted payload PID or unverified getppid
def unsafe_hook_emit(payload):
    target_pid = payload.get("pid") or os.getppid()
    # VULNERABLE: target_pid might have exited and been reassigned to a shell
    with open(f"/proc/{target_pid}/fd/0", "w") as tty:
        tty.write(payload["control_sequence"])
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:31:01.748Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796549461748",
    "title": "Verified Process Ancestry Epoch Verification (Anti-TOCTOU TTY Hijack)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kuddev-pebrel-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "cce371dfea9a52b6c4be9e180509162165734d6df2b478e526e72f1980e8230a"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:31:01.748Z"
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
  "auth_token": "5198b05ab5bba5af9abc66552c240fae4a58a9f6cf26a3008cffaa7e1f844bfd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
