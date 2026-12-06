# Candidate Directive: [CD-5T8Y] Verified Process Ancestry Epoch Verification (Anti-TOCTOU TTY Hijack)

<!-- PROVENANCE_START
{
  "source_repository": "Kuddev/pebrel",
  "source_url": "https://github.com/Kuddev/pebrel",
  "source_version": "b7524360",
  "license": "GPL-3.0",
  "timestamp": "2026-12-06T09:30:57.490Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kuddev-pebrel",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kuddev/pebrel](https://github.com/Kuddev/pebrel) (Revision: `b7524360`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-06T09:30:57.490Z`  
> **Learning ID**: `learn-github-kuddev-pebrel`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Automated integration test: Spawn a short-lived subprocess that terminates immediately while a loop attempts hook resolution; assert that hook emission safely aborts and returns `None` rather than writing into a newly spawned victim process sharing the PID.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:30:57.490Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796549457490",
    "title": "Verified Process Ancestry Epoch Verification (Anti-TOCTOU TTY Hijack)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kuddev/pebrel",
    "source_uri": "https://github.com/Kuddev/pebrel",
    "source_version": "HEAD",
    "content_hash": "9d8647860ac98592dc0b5f208dc723f90831afa54a492d0bea59c6a38a4a19b2"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:30:57.490Z"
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
  "auth_token": "f368f9e5556fc70b9600f6f012c5b7e47c4e4d5ca9e120381713bfd676eaf332"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
