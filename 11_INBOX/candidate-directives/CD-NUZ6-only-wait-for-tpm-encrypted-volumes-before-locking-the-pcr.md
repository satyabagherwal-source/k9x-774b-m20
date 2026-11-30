# Candidate Directive: [CD-NUZ6] only wait for TPM-encrypted volumes before locking the PCR

<!-- PROVENANCE_START
{
  "source_repository": "siderolabs/talos",
  "source_url": "https://github.com/siderolabs/talos",
  "source_version": "07fbc3e1",
  "license": "MPL-2.0",
  "timestamp": "2026-11-30T23:34:46.674Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-siderolabs-talos",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [siderolabs/talos](https://github.com/siderolabs/talos) (Revision: `07fbc3e1`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-11-30T23:34:46.674Z`  
> **Learning ID**: `learn-github-siderolabs-talos`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `internal/app/machined/pkg/controllers/hardware/pcr_status.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in siderolabs/talos. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `07fbc3e1`: only wait for TPM-encrypted volumes before locking the PCR. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/app/machined/pkg/controllers/hardware/pcr_status.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"strconv"
	"time"
	"github.com/cosi-project/runtime/pkg/state"
// DefaultPCRLockWarningInterval is the default interval between warnings about the PCR not being locked yet.
const DefaultPCRLockWarningInterval = 5 * time.Minute

	// LockWarningInterval is the interval between warnings logged while the PCR is not locked yet.
	//
	// If not set, DefaultPCRLockWarningInterval is used.
	LockWarningInterval time.Duration

	unlockedSince      time.Time
	if ctrl.LockWarningInterval == 0 {
		ctrl.LockWarningInterval = DefaultPCRLockWarningInterval
	}

	// warn periodically while the PCR is not locked yet, as the TPM-sealed keys can be unsealed until then
	var warnCh <-chan time.Time

	if ctrl.numberOfExtensions < 2 {
		warnTicker := time.NewTicker(ctrl.LockWarningInterval)
		defer warnTicker.Stop()

		warnCh = warnTicker.C
	}

		warn := false

		case <-warnCh:
			warn = true
			// this unlocks initial PCR extension
			ctrl.unlockedSince = time.Now()
			waitingFor, err := ctrl.lockPCR(ctx, r)
				return err
			if len(waitingFor) > 0 {
				if warn {
					logger.Warn("TPM is not locked yet, privileged processes can unseal TPM-sealed disk encryption keys",
						zap.Duration("unlocked_for", ti
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"maps"
			// this unlock initial PCR extension
			volumeStatuses, err := safe.ReaderListAll[*block.VolumeStatus](ctx, r)
				return fmt.Errorf("error listing volume statuses: %w", err)
			volumesReady := map[string]struct{}{}
			volumesPending := map[string]struct{}{}
			volumeStatusObserved := map[string]struct{}{}

			for volumeStatus := range volumeStatuses.All() {
				switch volumeStatus.TypedSpec().Type {
				case block.VolumeTypeDisk, block.VolumeTypePartition:
					// can be encrypted
				case block.VolumeTypeDirectory, block.VolumeTypeOverlay, block.VolumeTypeSymlink, block.VolumeTypeTmpfs, block.VolumeTypeExternal:
					// skip it, not encryptable
					continue
				volumeStatusObserved[volumeStatus.Metadata().ID()] = struct{}{}

				switch volumeStatus.TypedSpec().Phase {
				case block.VolumePhaseMissing:
					// skip it, missing
				case block.VolumePhaseReady:
					volumesReady[volumeStatus.Metadata().ID()] = struct{}{}
				case block.VolumePhaseClosed:
					// skip it, closed
				case block.VolumePhaseLocated, block.VolumePhaseWaiting, block.VolumePhaseFailed,
					block.VolumePhaseProvisioned, block.VolumePhasePrepared:
					volumesPending[volumeStatus.Metadata().ID(
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `07fbc3e1` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T23:34:46.672Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796081686672",
    "title": "only wait for TPM-encrypted volumes before locking the PCR",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "siderolabs/talos",
    "source_uri": "https://github.com/siderolabs/talos",
    "source_version": "HEAD",
    "content_hash": "b09cacf91c927e134df1a6eb0e01389801f8a561341bf54f7c275b8a77433383"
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
        "Harvested/verified timestamp recorded: 2026-11-30T23:34:46.672Z"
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
  "auth_token": "af40456e72c476ac508904b85fce3f600f38d77e25f6da07ea68ea874dea5a10"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
