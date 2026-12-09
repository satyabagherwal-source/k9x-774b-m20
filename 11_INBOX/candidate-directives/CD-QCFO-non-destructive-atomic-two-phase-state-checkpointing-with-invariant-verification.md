# Candidate Directive: [CD-QCFO] Non-Destructive Atomic Two-Phase State Checkpointing with Invariant Verification

<!-- PROVENANCE_START
{
  "source_repository": "pulumi-pulumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:41:56.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pulumi-pulumi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pulumi-pulumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:41:56.979Z`  
> **Learning ID**: `LEARN-EVO-pulumi-pulumi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
State backends writing serialized infrastructure snapshots MUST run exhaustive structural integrity checks (`VerifyIntegrity`) BEFORE touching the storage layer. Checkpoint persistence MUST write the new target snapshot to storage atomically while retaining the prior version until the write is fully confirmed. Storage layers MUST NOT delete or replace existing state until the replacement is verified on the target filesystem or object store.

**WHY**:
State corruption (e.g., duplicate URNs introduced by concurrent step generation, missing parent pointers, or invalid secret envelope formatting) renders an entire cloud stack unrecoverable. Deleting the existing state file prior to writing the new one causes an unrecoverable total loss of infrastructure state if the process crashes, the disk fills up, or network drops occur mid-write.

**WHEN TO APPLY**:
Stateful orchestrators, local and cloud-backed databases, persistence managers in IaC engines, and consensus log snapshots.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
func (b *DIYBackend) SaveCheckpoint(
    ctx context.Context,
    snap *deploy.Snapshot,
    ref *BackendReference,
) (backupPath string, filePath string, err error) {
    // Phase 1: Pre-commit Invariant Integrity Verification
    if !backend.DisableIntegrityChecking {
        if err := snap.VerifyIntegrity(); err != nil {
            return "", "", fmt.Errorf("snapshot integrity failure; refusing to save: %w", err)
        }
    }

    targetPath := b.stackPath(ctx, ref)

    // Phase 2: Create a backup of the existing state file
    backupPath = backupTarget(ctx, b.bucket, targetPath, true)

    // Phase 3: Serialize snapshot to memory buffer first
    marshaled, err := b.marshalSnapshot(snap)
    if err != nil {
        return backupPath, "", fmt.Errorf("marshalling checkpoint failed: %w", err)
    }

    // Phase 4: Atomic write via temp-file or object store overwrite guarantee
    // Do NOT delete original targetPath prior to WriteAll
    if err := b.bucket.WriteAll(ctx, targetPath, marshaled, nil); err != nil {
        return backupPath, "", fmt.Errorf("writing checkpoint to storage failed: %w", err)
    }

    return backupPath, targetPath, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: In-place destructive state mutation without integrity validation
func (b *DIYBackend) UnsafeSave(ctx context.Context, snap *deploy.Snapshot, targetPath string) error {
    // Missing VerifyIntegrity(): Corrupted tree is persisted to disk!

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:41:57.108Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805717108",
    "title": "Non-Destructive Atomic Two-Phase State Checkpointing with Invariant Verification",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pulumi-pulumi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8356f9333663c880ebdcc5ec5d4a67a746770d42096957f3b77ab132ab56d213"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:41:57.108Z"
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
  "auth_token": "c7f519558eeecd1a03a039d838261beae27cff3998cd5741b2e6f830811b132e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
