# Candidate Directive: [CD-LBSQ] Frame-0 Synchronous Optimistic State Mutation Before Asynchronous Network Dispatches

<!-- PROVENANCE_START
{
  "source_repository": "anymorph-ai-morph-code-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:35:44.608Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-anymorph-ai-morph-code-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anymorph-ai-morph-code-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:35:44.608Z`  
> **Learning ID**: `LEARN-EVO-anymorph-ai-morph-code-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an agent or user dispatches an interactive command that alters local state (e.g., sending a prompt, clearing a draft, queueing a turn), the system **MUST** commit UI mutations, clear composer buffers, and initialize tracking models **synchronously on the initiating UI frame (Frame 0)** before awaiting any network or background actor hop. The system **MUST NOT** perform composer clearing or optimistic record insertion after awaiting an async network or IPC call.

**WHY**:
In asynchronous user-driven applications, any `await` keyword introduces a context switch and drops execution off the current run-loop cycle. If the user presses "Send" and the composer clearing or live-run state is placed behind `await transport.send(...)` or `await Task.yield()`, two critical failure modes occur:
1. **Double-Submission Hazard**: A high-frequency user or mechanical debounce glitch can trigger a second submission during the async latency window.
2. **Visual Stutter & Jitter**: The user's input text remains frozen on screen for 10–250ms while the network request is marshaled, breaking perceived instantaneous responsiveness.
If an async dispatch fails, the system must capture the synchronously committed state in a rollback enclosure and restore it explicitly in the `catch` block.

**WHEN TO APPLY**:
Every interactive UI submission flow across native desktop applications (SwiftUI, AppKit, Qt) and frontend web clients (React, Svelte, Vue) where input fields initiate network-bound agentic operations.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Swift 6 Architecture: Two-Phase Frame-0 Synchronous Commit & Async Dispatch
enum PreparedTurnSubmission {
    case existingThread(threadId: String, run: CodeLiveRun, prompt: String)
    case followUp(threadId: String, prompt: String, previousText: String)
}

@MainActor
func beginSubmitPrompt(threadId: String) -> PreparedTurnSubmission? {
    let rawPrompt = self.composerText.trimmingCharacters(in: .whitespacesAndNewlines)
    guard !rawPrompt.isEmpty else { return nil }
    
    // 1. FRAME 0: Commit UI clearance and history synchronously
    let previousText = self.composerText
    self.composerText = ""
    self.recordHistory(rawPrompt)
    
    // 2. FRAME 0: Commit live tracking models synchronously
    if self.liveRuns[threadId] != nil {
        return .followUp(threadId: threadId, prompt: rawPrompt, previousText: previousText)
    }
    
    let run = CodeLiveRun(threadId: threadId, prompt: rawPrompt)
    self.liveRuns[threadId] = run
    return .existingThread(threadId: threadId, run: run, prompt: rawPrompt)
}

func finishSubmitPrompt(_ submission: PreparedTurnSubmission) async {
    switch submission {
    case .existingThread(let threadId, let run, let prompt):
        do {
            let res = try await self.transport.sendMessage(threadId: threadId, prompt: prompt)
            run.submittedMessageId = res.id
            self.applyThreadUpdate(res.thread)
        } catch {
            // ROLLBACK ENCLOSURE: Restore frame-0 state on failure

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:44.760Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410144760",
    "title": "Frame-0 Synchronous Optimistic State Mutation Before Asynchronous Network Dispatches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anymorph-ai-morph-code-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1402c398276107dabe58a81fbd69b6c560f04143b6a06ce60d46d0f3a207ada4"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:44.760Z"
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
  "auth_token": "f0aa28e759019e231bb11cb89e12ea6c8f463e68deafca4e26548133cb845e5e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
