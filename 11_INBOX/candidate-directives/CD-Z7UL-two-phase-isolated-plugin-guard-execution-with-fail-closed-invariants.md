# Candidate Directive: [CD-Z7UL] Two-Phase Isolated Plugin Guard Execution with Fail-Closed Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mattermost-mattermost-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:55:31.799Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mattermost-mattermost-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost-mattermost-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:55:31.799Z`  
> **Learning ID**: `LEARN-EVO-mattermost-mattermost-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: Any pluggable extension architecture that supports policy enforcement plugins (guards) alongside observation plugins MUST partition execution into two distinct phases: Phase A (Fail-Open Non-Guards via set exclusion) and Phase B (Fail-Closed Guards in deterministic sorted order via fail-safe RPC). If any guard claimant becomes inactive, crashes, or fails an RPC call, the underlying state-modifying action MUST abort immediately and return an infrastructure failure error (`503 Service Unavailable`).

**WHY**: Combining observational plugins (e.g., metric loggers, analytics) and security/governance guards (e.g., DLP, ABAC enforcement, audit verifiers) into a single unranked loop leads to security bypasses or systemic availability degradation. If guards are executed out of order, non-deterministic policy enforcement occurs. If a security guard RPC fails and the dispatcher fails open, restricted or un-sanitized content leaks into persistent storage.

**WHEN TO APPLY**: In enterprise platforms featuring third-party plugins, webhooks, or middleware filters where external extensions can alter, intercept, or reject core state transitions (message posting, user deletion, permission grants).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Go: Two-Phase Plugin Dispatch with Fail-Closed Guard Semantics
func (a *App) ExecuteGuardedAction(rctx request.CTX, entity *model.Entity) (*model.Entity, *model.AppError) {
    guards := a.resolveGuards(entity.ContainerID)
    slices.SortFunc(guards, func(i, j *store.Guard) int { 
        return cmp.Compare(i.PluginID, j.PluginID) 
    })

    // Verify all claiming guards are active before touching state
    for _, g := range guards {
        if !a.pluginEnv.IsActive(g.PluginID) {
            rctx.Logger().Error("Guard inactive", mlog.String("plugin_id", g.PluginID))
            return nil, model.NewAppError("ExecuteGuardedAction", "app.plugin.inactive_guard.app_error", nil, "", http.StatusServiceUnavailable)
        }
    }

    // Phase A: Non-guards fail-open with guard exclusion
    guardIDs := extractIDs(guards)
    a.pluginEnv.RunMultiHookExcluding(guardIDs, func(hooks plugin.Hooks) bool {
        hooks.OnAction(entity) // Observational; return false terminates only Phase A
        return true
    })

    // Phase B: Guard claimants fail-closed in sorted sequence
    for _, g := range guards {
        hooks, err := a.pluginEnv.HooksForPluginWithRPCErr(g.PluginID)
        if err != nil {
            return nil, model.NewAppError("ExecuteGuardedAction", "app.plugin.inactive_guard.app_error", nil, "", http.StatusServiceUnavailable)
        }
        transformed, rpcErr := hooks.GuardedActionWithRPCErr(entity)
        if rpcErr != nil {
            return nil, model.NewAppError("ExecuteGuardedAction", "app.plugin.guard_hook_failed.app_error", nil, "", http.StatusServiceUnavailable).Wrap(rpcErr)
        }
        if transformed != nil {
            entity = transformed
        }
    }
    return entity, nil
}
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:55:31.962Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797152131962",
    "title": "Two-Phase Isolated Plugin Guard Execution with Fail-Closed Invariants",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost-mattermost-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "554c39241d62ab4357542cc25980778dd357f29e5cd4e990e9dc37ab041621bd"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:55:31.963Z"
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
  "auth_token": "888f79c2dfa633a570013e5a27a73e6f1b9154494ec75c16a69aeb3a4de7836b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
