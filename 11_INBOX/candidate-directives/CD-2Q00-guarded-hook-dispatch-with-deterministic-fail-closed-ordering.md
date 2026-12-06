# Candidate Directive: [CD-2Q00] Guarded Hook Dispatch with Deterministic Fail-Closed Ordering

<!-- PROVENANCE_START
{
  "source_repository": "mattermost/mattermost",
  "source_url": "https://github.com/mattermost/mattermost",
  "source_version": "76bbbec2",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T09:56:32.928Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mattermost-mattermost",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost/mattermost](https://github.com/mattermost/mattermost) (Revision: `76bbbec2`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T09:56:32.928Z`  
> **Learning ID**: `learn-github-mattermost-mattermost`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching security-critical extension hooks across untrusted or third-party plugins, the execution engine MUST execute non-guard plugins first in a fail-open loop, followed by guard plugins in lexicographically sorted `PluginId` order. If any guard plugin is inactive, uninitialized, or encounters an RPC/transport error, the dispatch MUST fail-closed (aborting the parent operation and returning HTTP 503). In contrast, if a guard plugin simply does not implement the optional hook method, it MUST allow-by-default.

**WHY**:
Plugins modifying or authorizing critical data (such as compliance firewalls, data loss prevention, or e-discovery interceptors) must not be bypassed if their hosting process crashes or is deactivated. An unordered map iteration introduces non-deterministic mutation ordering across server clusters. RPC failures must never allow a post through unnoticed.

**WHEN TO APPLY**:
Extensible plugin architectures, webhooks with policy interception, event mediation pipelines, and API gateways supporting dynamic claimant hooks.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// server/channels/app/guarded_hooks.go
func (a *App) runGuardedMessageWillBePosted(rctx request.CTX, post *model.Post) (*model.Post, []string, *model.AppError) {
    guards, rejectErr := a.resolveGuards(rctx, post.ChannelId, "createPost")
    if rejectErr != nil {
        return nil, nil, rejectErr // Fail-closed: plugin inactive or plugin system disabled
    }

    var metadata *model.PostMetadata
    if post.Metadata != nil {
        metadata = post.Metadata.Copy() // Deep copy original system properties
    }

    var deliveredPluginIDs []string

    // Phase A: Fan-out to non-guard plugins (fail-open)
    var rejectionError *model.AppError
    pCtx := pluginContext(rctx)
    a.ch.RunMultiHookExcluding(pluginIDsOf(guards), func(hooks plugin.Hooks, manifest *model.Manifest) bool {
        replacementPost, rejectionReason := hooks.MessageWillBePosted(pCtx, post.ForPlugin())
        if manifest != nil {
            deliveredPluginIDs = append(deliveredPluginIDs, manifest.Id)
        }
        if rejectionReason != "" {
            rejectionError = model.NewAppError("createPost", rejectionReason, nil, "", http.StatusBadRequest)
            return false // Stop iteration on rejection
        }
        if replacementPost != nil {
            post = replacementPost
            restorePriorityAndValues(post, metadata) // Enforce immutability of system metadata
        }
        return true
    }, plugin.MessageWillBePostedID)

    if rejectionError != nil {
        return nil, nil, rejectionError
    }

    // Phase B: Iterate sorted guard claimants (fail-closed on RPC failure)
    for _, g := range guards {
        hooks, err := a.Channels().HooksForPluginWithRPCErr(g.PluginId)
        if err != nil {
            return nil, nil, logAndErrPluginInactive(rctx, post.ChannelId, []string{g.PluginId}, "CreatePost")
        }
        
        replacement, reason, rpcErr := hooks.MessageWillBePostedWithRPCErr(pCtx, post.ForPlugin())
        if rpcErr != nil {
            // Transport failed; fail-closed immediately to prevent uninspected message leak
            return nil, nil, appErrHookFailed(g.PluginId, "CreatePost", rpcErr)
        }
        if reason != "" {
            return nil, nil, model.NewAppError("createPost", reason, nil, "", http.StatusBadRequest)
        }
        if replacement != nil {
            post = replacement
            restorePriorityAndValues(post, metadata)
        }
        deliveredPluginIDs = append(deliveredPluginIDs, g.PluginId)
    }

    return post, deliveredPluginIDs, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Iterating over map keys without sorting and treating RPC failures as warnings
for pluginID, hook := range pluginMap {
    res, err := hook.MessageWillBePosted(post)
    if err != nil {
        logger.Warn("Plugin failed, skipping", err) // CRITICAL SECURITY HOLE: DLP guard bypassed on crash!
        continue
    }
}
```

**VERIFICATION METHOD**:
Test with a mock plugin that crashes the RPC transport channel during `MessageWillBePostedWithRPCErr`. Assert that `runGuardedMessageWillBePosted` immediately halts further processing, does NOT save the post, and returns `http.StatusServiceUnavailable`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:56:32.927Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796550992927",
    "title": "Guarded Hook Dispatch with Deterministic Fail-Closed Ordering",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost/mattermost",
    "source_uri": "https://github.com/mattermost/mattermost",
    "source_version": "HEAD",
    "content_hash": "4b30ce3cd0817df9497e819f5f174234ed161dcbe56ac776ba750498e0f79836"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:56:32.927Z"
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
  "auth_token": "fe7a49217729db25d38732f21ef60476363950e871bd035bc25a5b9adb6bcd77"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
