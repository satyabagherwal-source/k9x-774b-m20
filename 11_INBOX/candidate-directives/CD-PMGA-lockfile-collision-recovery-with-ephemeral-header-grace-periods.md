# Candidate Directive: [CD-PMGA] Lockfile Collision Recovery with Ephemeral Header Grace Periods

<!-- PROVENANCE_START
{
  "source_repository": "el4cteo-fast-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:36:06.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-el4cteo-fast-anything-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [el4cteo-fast-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:36:06.355Z`  
> **Learning ID**: `LEARN-EVO-el4cteo-fast-anything-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When coordinating multi-process file locking via `O_CREAT | O_EXCL` (`wx` flags), locking code MUST NOT treat an empty lockfile or PID `0` read as a terminal, unrecoverable lock contention. Instead, implementations MUST inspect the lockfile modification timestamp (`mtimeMs`) against an explicit crash grace window (e.g., 30,000ms), purge stale zero-byte headers left behind by prematurely terminated processes, and retry acquisition.

**WHY**:
Systems writing metadata (such as PID or process start tokens) into newly created lockfiles exhibit a non-atomic Time-Of-Creation-To-Writing window. If the locking process receives `SIGKILL`, encounters a runtime panic, or suffers machine power failure between creating the file via `wx` and populating its PID, the lockfile remains permanently 0-bytes on disk. Naive readers parsing `Number(readFileSync(lock, 'utf8'))` evaluate `0` or `NaN`, permanently wedging subsequent runs into starvation or unhandled aborts.

**WHEN TO APPLY**:
In all file-system-based multi-process mutual exclusion locks, task schedulers, and workspace session managers across local CLI/agent tooling.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { openSync, closeSync, readFileSync, writeFileSync, unlinkSync, statSync } from 'node:fs';

export class ProcessLock {
  constructor(
    private readonly lockPath: string,
    private readonly staleGraceMs: number = 30_000
  ) {}

  public acquire(maxRetries: number = 2): void {
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        // Atomic creation: fails with EEXIST if file already present
        const fd = openSync(this.lockPath, 'wx');
        try {
          writeFileSync(fd, `${process.pid}\n`, 'utf8');
        } finally {
          closeSync(fd);
        }
        return; // Lock successfully acquired
      } catch (err: unknown) {
        const error = err as NodeJS.ErrnoException;
        if (error.code !== 'EEXIST') {
          throw error;
        }

        // Lock file exists: analyze owner liveness
        let lockPid = 0;
        try {
          const content = readFileSync(this.lockPath, 'utf8').trim();
          lockPid = Number(content);
        } catch {
          // File may have been removed concurrently; retry loop
          continue;
        }

        if (!lockPid) {
          // Empty or corrupted lock file left by crash between creation and write
          let fileMtime = 0;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:36:06.634Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191366634",
    "title": "Lockfile Collision Recovery with Ephemeral Header Grace Periods",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "el4cteo-fast-anything-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fc13633fdddeed7453162a6f76f15e9ada4125c87ca3ae9186f9d3fc0d9dfcfa"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:36:06.634Z"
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
  "auth_token": "a839fdbf90444bd49db0a53f611e3fe6a638cdc7dff35dfcae83d3900c47c360"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
