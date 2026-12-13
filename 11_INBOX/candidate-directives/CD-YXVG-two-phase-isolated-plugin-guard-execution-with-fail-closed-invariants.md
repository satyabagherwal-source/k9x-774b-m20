# Candidate Directive: [CD-YXVG] Two-Phase Isolated Plugin Guard Execution with Fail-Closed Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mattermost/mattermost",
  "source_url": "https://github.com/mattermost/mattermost",
  "source_version": "eafd89bc",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T08:55:19.036Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mattermost-mattermost",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost/mattermost](https://github.com/mattermost/mattermost) (Revision: `eafd89bc`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T08:55:19.036Z`  
> **Learning ID**: `learn-github-mattermost-mattermost`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```go
// ANTI-PATTERN: Homogeneous loop executing all hooks with error-swallowing or fail-open defaults
for _, plugin := range a.pluginEnv.ActivePlugins() {
    // BUG: If security guard crashes, error is swallowed or treated as 'skip'
    res, err := plugin.ExecuteHook(entity)
    if err != nil {
        a.Log.Warn("Plugin error, continuing...", err) // FAIL-OPEN SECURITY HOLE
        continue 
    }
    entity = res
}
```

**VERIFICATION METHOD**: Automated integration test where a mock guard plugin is intentionally killed mid-flight. Verify that `ExecuteGuardedAction` rejects the transaction with HTTP 503, writes the inactive plugin ID to internal operational logs, and persists zero bytes to the database.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:55:19.031Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797152119031",
    "title": "Two-Phase Isolated Plugin Guard Execution with Fail-Closed Invariants",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost/mattermost",
    "source_uri": "https://github.com/mattermost/mattermost",
    "source_version": "HEAD",
    "content_hash": "ca5632a275088956a4f8d97ffded958e029d0250ada7906c8e996ee0d38fe0e9"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:55:19.031Z"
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
  "auth_token": "47afa98862382e2c9e30f64d2eda1d70fa9374ca97ca30c78144926f76b63d8a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
