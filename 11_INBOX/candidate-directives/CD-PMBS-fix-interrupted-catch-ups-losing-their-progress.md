# Candidate Directive: [CD-PMBS] Fix interrupted catch-ups losing their progress.

<!-- PROVENANCE_START
{
  "source_repository": "zulip/zulip",
  "source_url": "https://github.com/zulip/zulip",
  "source_version": "2d436719",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T00:00:47.944Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zulip-zulip",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zulip/zulip](https://github.com/zulip/zulip) (Revision: `2d436719`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T00:00:47.944Z`  
> **Learning ID**: `learn-github-zulip-zulip`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `zerver/lib/soft_deactivation.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zulip/zulip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f00d1929`: soft_deactivation: Fix interrupted catch-ups losing their progress.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `zerver/lib/soft_deactivation.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
from bisect import bisect_right
from django.db.models import Exists, Max, OuterRef, QuerySet
    # Each batch is committed on its own, so that a catch-up which is
    # interrupted partway through keeps the batches it has saved.
        with transaction.atomic(durable=True):
            # Concurrent catch-ups of the same user take turns saving
            # batches, each skipping what the others have saved.
            locked_user = (
                UserProfile.objects.select_for_update(no_key=True)
                .only("id", "long_term_idle", "last_active_message_id")
                .get(id=user_profile.id)
            )
            if not locked_user.long_term_idle:
                return
            assert locked_user.last_active_message_id is not None
            message_ids_to_insert = message_ids_to_insert[
                bisect_right(message_ids_to_insert, locked_user.last_active_message_id) :
            ]
            if len(message_ids_to_insert) == 0:
                return
            message_ids, message_ids_to_insert = (
                message_ids_to_insert[0:BULK_CREATE_BATCH_SIZE],
                message_ids_to_insert[BULK_CREATE_BATCH_SIZE:],
            )
   
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
from django.db.models import Exists, F, Max, OuterRef, QuerySet
from django.db.models.functions import Greatest
    # Doing a bulk create for all the UserMessage objects stored for creation.
        message_ids, message_ids_to_insert = (
            message_ids_to_insert[0:BULK_CREATE_BATCH_SIZE],
            message_ids_to_insert[BULK_CREATE_BATCH_SIZE:],
        )
        bulk_insert_all_ums(user_ids=[user_profile.id], message_ids=message_ids, flags=0)
        UserProfile.objects.filter(id=user_profile.id).update(
            last_active_message_id=Greatest(F("last_active_message_id"), message_ids[-1])
        )
    with transaction.atomic(savepoint=False):
        # Lock the row and re-read the flag so concurrent reactivations of the
        # same user run the expensive backfill at most once.
            # Another caller reactivated this user while we waited; sync our copy.
        add_missing_messages(user_profile)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f00d1929` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T00:00:47.942Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795910447942",
    "title": "Fix interrupted catch-ups losing their progress.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zulip/zulip",
    "source_uri": "https://github.com/zulip/zulip",
    "source_version": "HEAD",
    "content_hash": "9cdb1a35285f27a82d3bb826f8c492b11b5129dda65cd21ab0883bfe46aa1229"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-11-29T00:00:47.942Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "f0421534e00d9155ad51b6adb79ebc3c831b94064dcd96e66e31153838f92ab0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
