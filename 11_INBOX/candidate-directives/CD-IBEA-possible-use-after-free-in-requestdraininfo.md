# Candidate Directive: [CD-IBEA] possible use-after-free in RequestDrainInfo

<!-- PROVENANCE_START
{
  "source_repository": "ydb-platform/ydb",
  "source_url": "https://github.com/ydb-platform/ydb",
  "source_version": "7304e211",
  "license": "Apache-2.0",
  "timestamp": "2026-11-30T16:58:33.394Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ydb-platform-ydb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ydb-platform/ydb](https://github.com/ydb-platform/ydb) (Revision: `7304e211`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-30T16:58:33.394Z`  
> **Learning ID**: `learn-github-ydb-platform-ydb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `ydb/core/cms/api_adapters.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ydb-platform/ydb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c6301068`: possible use-after-free in RequestDrainInfo. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `ydb/core/cms/api_adapters.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
                    NTabletPipe::SendData(SelfId(), HivePipe(SelfId()), new TEvHive::TEvSetDown(nodeId), actionNo);
            return Reply(Ydb::StatusIds::GENERIC_ERROR, "Cordon failed");
    void UndoHiveAction(const NKikimrCms::TAction& action) {
        if (action.GetType() == NKikimrCms::TAction::DRAIN_NODE ||
            action.GetType() == NKikimrCms::TAction::CORDON_NODE)
        {
            const ui32 nodeId = FromString(action.GetHost());
            NTabletPipe::SendData(SelfId(), HivePipe(SelfId()), new TEvHive::TEvSetDown(nodeId, false));
            ++Requests;
        }
    }

    void MaybeContinueDrop() {
        // Re-read: the scheduled request could have been granted more permissions before it was rejected
        auto cmsState = GetCmsState();
        auto it = cmsState->MaintenanceTasks.find(GetTaskUid());
        if (it == cmsState->MaintenanceTasks.end()) {
            return Reply(Ydb::StatusIds::SUCCESS);
        }

        if (DropScheduledRequest) {
            DropScheduledRequest = false;
            if (cmsState->ScheduledRequests.contains(it->second.RequestId)) {
                DropRequest(it->second);
                return;
            }
      
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
                    NTabletPipe::SendData(SelfId(), HivePipe(SelfId()), new TEvHive::TEvSetDown(nodeId));
            Reply(Ydb::StatusIds::GENERIC_ERROR, "Cordon failed");
    void MaybeDropPermissionsInCms() {
        cmsRequest->Record.MutablePermissions()->Assign(Permissions.begin(), Permissions.end());
    void DropPermissions(const TTaskInfo& task) {
        Permissions.assign(task.Permissions.begin(), task.Permissions.end());

        for (const auto& id : Permissions) {
            const auto& permission = GetCmsState()->Permissions.at(id);
            if (permission.Action.GetType() == NKikimrCms::TAction::DRAIN_NODE ||
                permission.Action.GetType() == NKikimrCms::TAction::CORDON_NODE) 
            {
                const ui32 nodeId = FromString(permission.Action.GetHost());
                NTabletPipe::SendData(SelfId(), HivePipe(SelfId()), new TEvHive::TEvSetDown(nodeId, false));
                ++Requests;
            }
        }

        MaybeDropPermissionsInCms();
    }

        if (cmsState->ScheduledRequests.contains(task.RequestId)) {
            DropRequest(task);
        } else {
            DropPermissions(task);
            hFunc(TEvCms::TEvMana
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c6301068` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T16:58:33.392Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796057913392",
    "title": "possible use-after-free in RequestDrainInfo",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ydb-platform/ydb",
    "source_uri": "https://github.com/ydb-platform/ydb",
    "source_version": "HEAD",
    "content_hash": "9191b959340fb13dcc3995426f575860aa482fac2e60070e6a79a380d7b645ea"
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
        "Harvested/verified timestamp recorded: 2026-11-30T16:58:33.392Z"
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
  "auth_token": "40c6b125bf25dc3a338a792fd57d1edc804d931dfdb7a8442da6a9edc4ed1b0a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
