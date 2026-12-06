# Candidate Directive: [CD-9ZCN] Guarded Hook Dispatch with Deterministic Fail-Closed Ordering

<!-- PROVENANCE_START
{
  "source_repository": "mattermost-mattermost-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:02:11.461Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mattermost-mattermost-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost-mattermost-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:02:11.461Z`  
> **Learning ID**: `LEARN-EVO-mattermost-mattermost-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:02:11.615Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796551331615",
    "title": "Guarded Hook Dispatch with Deterministic Fail-Closed Ordering",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost-mattermost-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a554af2375cd6f0d7deceda03bfd66104694b180426b51848cde6a2b1760dc33"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:02:11.615Z"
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
  "auth_token": "1c8e3fec69b8dd5bd088f59239f64e6a1c65d6d26dc1217816ba71cb2367412e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
