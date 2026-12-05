# Candidate Directive: [CD-Y3RU] Three-Phase Optimistic Mutation with Ambiguity Quarantine

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi/hermex",
  "source_url": "https://github.com/uzairansaruzi/hermex",
  "source_version": "c6ffcabd",
  "license": "MIT",
  "timestamp": "2026-12-05T08:13:18.618Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-uzairansaruzi-hermex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex) (Revision: `c6ffcabd`).  
> **License**: MIT | **Timestamp**: `2026-12-05T08:13:18.618Z`  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching network mutations to an agent backend that supports multi-master or autonomous side-effects, the client MUST NOT assume network failure implies operation failure. The client MUST transition into an intermediate validation phase (`checkingResult`) and, if unresolved, quarantine the entity state as `outcomeUncertain` until confirmed by authoritative server entity ID reconciliation. The client MUST NEVER clear input drafts or mark state as failed while the operation is ambiguous.

**WHY**:
Network interruptions, socket dropped frames, or HTTP 408/504 timeouts frequently occur *after* the agent host has committed the database transaction or initiated an autonomous agent run. If the mobile client treats dropped sockets as fatal `.failed` errors and allows retry, duplicate agent workers spawn, exhausting token budgets and polluting Git history.

**WHEN TO APPLY**:
Apply to any client-server system communicating with asynchronous workers, background queue dispatchers, financial transactions, or LLM agent tool triggers over unstable network transports (e.g., mobile cellular connections).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified implementation from KanbanCardDetailState.swift
enum SubmissionState: Equatable {
    case idle
    case submitting
    case checkingResult
    case succeeded
    case failed
    case outcomeUncertain

    var isInFlight: Bool { self == .submitting || self == .checkingResult }
}

@MainActor
func submitComment(draftBody: String, client: any KanbanDataClient) async {
    guard !draftBody.isEmpty, !submissionState.isInFlight else { return }
    
    let mutationID = UUID()
    self.activeMutationID = mutationID
    self.submissionState = .submitting
    let attempt = PendingCommentAttempt(body: draftBody, baseline: self.comments)
    
    do {
        let response = try await client.addComment(draftBody)
        guard activeMutationID == mutationID, !Task.isCancelled else { return }
        
        if response.ok {
            self.draft = ""
            self.submissionState = .succeeded
            self.activeMutationID = nil
            await self.fetchAuthoritativeDetail()
        } else {
            self.submissionState = .checkingResult
            await self.reconcileAmbiguousAttempt(attempt, mutationID: mutationID)
        }
    } catch {
        guard activeMutationID == mutationID, !Task.isCancelled else { return }
        if isDefinitiveRefusal(error) { // e.g. 401 Unauthorized, 403 Forbidden, 400 Bad Request
            self.submissionState = .failed
            self.activeMutationID = nil
        } else {
            // Network loss, socket tear, timeout: MUST NOT mark failed or clear draft
            self.submissionState = .checkingResult
            await self.reconcileAmbiguousAttempt(attempt, mutationID: mutationID)
        }
    }
}

private func reconcileAmbiguousAttempt(_ attempt: PendingCommentAttempt, mutationID: UUID) async {
    do {
        let latest = try await client.fetchCardDetail()
        guard activeMutationID == mutationID else { return }
        if attempt.appears(in: latest.comments) {
            self.draft = ""
            self.submissionState = .succeeded
        } else {
            self.submissionState = .outcomeUncertain // Forces manual review; prevents auto-retry duplicate
        }
    } catch {
        guard activeMutationID == mutationID else { return }
        self.submissionState = .outcomeUncertain
    }
    self.activeMutationID = nil
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Blindly marking error as failed and letting user retry
do {
    try await client.addComment(draft)
    self.draft = ""
} catch {
    // VIOLATION: If the packet reached the server, retry causes double submission.
    // Swallowing or failing without server reconciliation produces phantom mutations.
    self.errorMessage = "Failed to post comment"
    self.isSubmitting = false
}
```

**VERIFICATION METHOD**:
Inject artificial packet drops (HTTP 504 / TCP RST) immediately after receipt of the upstream request in integration test harness. Assert that `submissionState == .outcomeUncertain`, the draft text remains intact in the UI input, and no second POST request is fired automatically.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:18.616Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458398616",
    "title": "Three-Phase Optimistic Mutation with Ambiguity Quarantine",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi/hermex",
    "source_uri": "https://github.com/uzairansaruzi/hermex",
    "source_version": "HEAD",
    "content_hash": "72b34b4d130399dcc006013fc5d8002e1af9841935536449945145c898a5b380"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:18.616Z"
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
  "auth_token": "e937f20e715648d9eb800318321794ee41f78e8e0a14ce18c786aac7477394ca"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
