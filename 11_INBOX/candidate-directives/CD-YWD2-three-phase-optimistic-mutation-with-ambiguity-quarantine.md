# Candidate Directive: [CD-YWD2] Three-Phase Optimistic Mutation with Ambiguity Quarantine

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi-hermex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:13:55.513Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-uzairansaruzi-hermex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi-hermex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:13:55.513Z`  
> **Learning ID**: `LEARN-EVO-uzairansaruzi-hermex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:55.667Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458435666",
    "title": "Three-Phase Optimistic Mutation with Ambiguity Quarantine",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi-hermex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9933382b074bb49657bba51e0d1eaca9d56cf7c89a67346c45dc5d6e74372aa9"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:55.667Z"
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
  "auth_token": "80c00f127fe72295cf3b833a06da36880b571fe0e7f760a0b311c21241745ab6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
