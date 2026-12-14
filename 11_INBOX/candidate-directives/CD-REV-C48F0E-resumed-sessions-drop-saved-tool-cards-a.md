# Candidate Directive: Resumed Sessions Drop Saved Tool Cards Across Replay Projections (BUG-TUI-REPLAY-01)

- **Directive ID**: `CD-REV-C48F0E`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `codewhale-hq-codewhale`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/codewhale-hq-codewhale-learnings.md`
- **Observed At**: 2026-12-14T09:04:15.056Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
History reconstruction must rely on closed enumeration of tool families rather than string matching against specific tool names, and uncompleted tool invocations must be explicitly projected with an `Interrupted` status.
```

## Identified Root Cause / Problem
An incomplete match block in `crates/tui/src/tui/history.rs:955-989` handled two specific tool names and silently ignored all other tool variants during the replay phase. Unpaired (in-flight when interrupted) tool calls lacked a synthesized "interrupted" termination state, causing deserialization parsers to drop unclosed brackets.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
