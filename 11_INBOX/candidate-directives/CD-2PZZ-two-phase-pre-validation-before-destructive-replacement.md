# Candidate Directive: [CD-2PZZ] Two-Phase Pre-Validation Before Destructive Replacement

<!-- PROVENANCE_START
{
  "source_repository": "mattermost/mattermost",
  "source_url": "https://github.com/mattermost/mattermost",
  "source_version": "76bbbec2",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T09:56:32.927Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mattermost-mattermost",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost/mattermost](https://github.com/mattermost/mattermost) (Revision: `76bbbec2`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T09:56:32.927Z`  
> **Learning ID**: `learn-github-mattermost-mattermost`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an entity update is executed by creating a replacement and soft/hard-deleting the predecessor, the incoming patch MUST be fully validated and sanitized BEFORE the predecessor is deleted or modified. Furthermore, store-level validation errors MUST be unwrapped and mapped directly to client errors (HTTP 400 Bad Request) rather than wrapped as generic internal errors (HTTP 500 Internal Server Error).

**WHY**:
In asynchronous or non-transactional storage layers, executing `Delete(predecessorId)` prior to `Validate(patch)` or `Save(replacement)` creates an unrecoverable data loss state: if validation fails, the predecessor is already deleted, resulting in permanent destruction of user data caused solely by an invalid edit payload. Wrapping store validation errors in generic 500s hides the defect from client interfaces and triggers spurious alerting.

**WHEN TO APPLY**:
Apply in any update/patch workflow where ownership transfer, immutable audit records, or storage constraints require a delete-and-insert mutation pattern (e.g., entity bookmarks, token rotation, re-keyed secrets).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// server/channels/app/channel_bookmark.go
func (a *App) UpdateChannelBookmark(rctx request.CTX, updateBookmark *model.ChannelBookmarkWithFileInfo) (*model.ChannelBookmarkWithFileInfo, *model.AppError) {
    // 1. Fetch predecessor
    existingBookmark, ebErr := a.Srv().Store().ChannelBookmark().Get(updateBookmark.Id, false)
    if ebErr != nil {
        return nil, model.NewAppError("UpdateChannelBookmark", "app.channel.bookmark.get_existing.app_err", nil, "", http.StatusNotFound).Wrap(ebErr)
    }

    // 2. Pre-process and validate replacement BEFORE touching existing record
    updateBookmark.PreUpdate()
    if appErr := updateBookmark.IsValid(); appErr != nil {
        return nil, appErr // Return 400 Bad Request immediately; predecessor remains intact
    }

    // 3. Perform destructive operation only after replacement validity is proven
    existingBookmark.DeleteAt = model.GetMillis()
    if err := a.Srv().Store().ChannelBookmark().Delete(updateBookmark.Id, false); err != nil {
        return nil, model.NewAppError("UpdateChannelBookmark", "app.channel.bookmark.delete.app_error", nil, "", http.StatusInternalServerError).Wrap(err)
    }

    // 4. Persist replacement with typed error unwrapping
    bookmark, err := a.Srv().Store().ChannelBookmark().Save(updateBookmark.ChannelBookmark, true)
    if err != nil {
        if appErr, ok := errors.AsType[*model.AppError](err); ok {
            return nil, appErr // Preserve 400 validation status from store layer
        }
        return nil, model.NewAppError("UpdateChannelBookmark", "app.channel.bookmark.save.app_error", nil, "", http.StatusInternalServerError).Wrap(err)
    }
    return bookmark, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Deleting prior to validation results in silent data loss on validation rejection
func (a *App) InsecureUpdate(updateBookmark *model.ChannelBookmark) error {
    // BUG: Predecessor destroyed before validation of input
    _ = a.Store().Delete(updateBookmark.Id)
    
    if err := updateBookmark.IsValid(); err != nil {
        return err // Original item is now permanently deleted from database!
    }
    return a.Store().Save(updateBookmark)
}
```

**VERIFICATION METHOD**:
Enforce via unit tests that inject an invalid display name (e.g., >64 runes) into an existing entity update call and assert:
1. Response HTTP status equals `http.StatusBadRequest` (400), not `http.StatusInternalServerError` (500).
2. Querying the store verifies the original record exists unchanged with its initial attributes.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:56:32.925Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796550992925",
    "title": "Two-Phase Pre-Validation Before Destructive Replacement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost/mattermost",
    "source_uri": "https://github.com/mattermost/mattermost",
    "source_version": "HEAD",
    "content_hash": "ccad4c295977f2e7f62c04bf7db8c815045a25c1cee17a6e3cf8e47dfd3ca647"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:56:32.925Z"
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
  "auth_token": "587f8f8d98d44e1a62ec615c26464090253be389727495eda7e662f08907ca2d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
