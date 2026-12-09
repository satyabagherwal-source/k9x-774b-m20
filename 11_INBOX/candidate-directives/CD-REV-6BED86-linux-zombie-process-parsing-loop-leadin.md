# Candidate Directive: Linux Zombie Process Parsing Loop Leading to Disk and CPU Exhaustion (BUG-FLOX-01)

- **Directive ID**: `CD-REV-6BED86`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `flox-flox`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/flox-flox-learnings.md`
- **Observed At**: 2026-12-09T10:30:11.802Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Parsing variable-length text records that contain nested delimiters cannot be done using naive positional tokenizers. Delimiters that can appear inside data payloads must be anchored by their outer terminal boundary.
```

## Identified Root Cause / Problem
The process name in `/proc/<pid>/stat` was `(npm exec ng tes)`. Flox parsed the stat line with `stat.split_whitespace().nth(2)`. The fields were:
  `[0] = "199482"`, `[1] = "(npm"`, `[2] = "exec"`, `[3] = "ng"`, `[4] = "tes)"`, `[5] = "Z"`.
  Flox read token `[2]` (`"exec"`), checked the first byte (`b'e'`), matched wildcard `_ => ProcStatus::Running`, and classified the zombie as active! The `pidfd` watcher correctly reported an exit event, but the cleanup verification re-read `/proc/<pid>/stat`, concluded it was still running, attached a new watcher, and reset the retry loop endlessly.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
