# Candidate Directive: [CD-LGB0] Non-Destructive Atomic Two-Phase State Checkpointing with Invariant Verification

<!-- PROVENANCE_START
{
  "source_repository": "pulumi/pulumi",
  "source_url": "https://github.com/pulumi/pulumi",
  "source_version": "357c0573",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:38:08.844Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pulumi-pulumi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pulumi/pulumi](https://github.com/pulumi/pulumi) (Revision: `357c0573`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:38:08.844Z`  
> **Learning ID**: `learn-github-pulumi-pulumi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    
    // Destructive removal before successful replacement:
    _ = os.Remove(targetPath) // If power cuts here, state is permanently destroyed!
    
    file, _ := os.Create(targetPath)
    defer file.Close()
    return json.NewEncoder(file).Encode(snap) // Fails mid-stream -> truncated zero-byte file!
}
```

**VERIFICATION METHOD**:
Inject intentional invalid tree nodes into `deploy.Snapshot` (e.g., circular parent references, duplicate URN keys). Verify that `SaveCheckpoint` returns an error, leaves the storage backend untouched, and preserves the original uncorrupted file.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:38:08.843Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805488843",
    "title": "Non-Destructive Atomic Two-Phase State Checkpointing with Invariant Verification",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pulumi/pulumi",
    "source_uri": "https://github.com/pulumi/pulumi",
    "source_version": "HEAD",
    "content_hash": "c651b46fa795300d6a4c9c43054c2224fd20cd44fd69443ca2bf92146340f615"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:38:08.843Z"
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
  "auth_token": "45343f59dfe7f51c9fbed295d37904a150f14558bd57778d7e95024ed34bc66e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
