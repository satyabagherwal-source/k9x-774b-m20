# Candidate Directive: [CD-JEUE] Frame-0 Synchronous Optimistic State Mutation Before Asynchronous Network Dispatches

<!-- PROVENANCE_START
{
  "source_repository": "anymorph-ai/morph-code",
  "source_url": "https://github.com/anymorph-ai/morph-code",
  "source_version": "d7fefc57",
  "license": "MIT",
  "timestamp": "2026-12-16T08:34:15.398Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-anymorph-ai-morph-code",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anymorph-ai/morph-code](https://github.com/anymorph-ai/morph-code) (Revision: `d7fefc57`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:34:15.398Z`  
> **Learning ID**: `learn-github-anymorph-ai-morph-code`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
            self.liveRuns.removeValue(forKey: threadId)
            self.composerText = prompt
            self.showError("Failed to send message: \(error.localizedDescription)")
        }
    case .followUp(let threadId, let prompt, let previousText):
        do {
            try await self.transport.queueFollowUp(threadId: threadId, prompt: prompt)
        } catch {
            self.composerText = previousText
            self.showError("Failed to queue follow-up: \(error.localizedDescription)")
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Awaiting network latency before clearing UI state
func badSubmitPrompt(threadId: String) async {
    let prompt = self.composerText
    // BUG: Network latency causes frame delays; user can tap submit repeatedly
    do {
        let res = try await self.transport.sendMessage(threadId: threadId, prompt: prompt)
        // BUG: Frame update arrives hundreds of milliseconds late; UI flickers
        self.composerText = "" 
        self.liveRuns[threadId] = CodeLiveRun(threadId: threadId, prompt: prompt)
    } catch {
        self.showError("Failed: \(error.localizedDescription)")
    }
}
```

**VERIFICATION METHOD**:
Automated UI integration test validating run-loop frame boundaries:
```swift
@MainActor
func testFrameZeroSubmissionGuarantees() {
    let state = MorphAppState()
    state.composerText = "Implement Raft Consensus"
    
    let submission = state.beginCodePromptSubmit()
    
    // Invariant: On frame 0 (synchronous), composer MUST be empty and liveRun MUST exist
    XCTAssertEqual(state.composerText, "")
    XCTAssertNotNil(submission)
    XCTAssertNotNil(state.codeLiveRuns[targetThreadId])
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:34:15.396Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410055395",
    "title": "Frame-0 Synchronous Optimistic State Mutation Before Asynchronous Network Dispatches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anymorph-ai/morph-code",
    "source_uri": "https://github.com/anymorph-ai/morph-code",
    "source_version": "HEAD",
    "content_hash": "c85bd010e70198a87ce9555528e8163a86865fefd1201c1becc03cb12eef90f4"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:34:15.396Z"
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
  "auth_token": "0025e243fd5d622e57ac848d7e6ab919cbf17729ad8972e8a66ff83fd7cb9468"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
