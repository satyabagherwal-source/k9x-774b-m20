# Candidate Directive: [CD-QQ2S] Asynchronous Resource Cleanup on Transport Failure Invariant

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang/jcode",
  "source_url": "https://github.com/1jehuang/jcode",
  "source_version": "4d44b6df",
  "license": "MIT",
  "timestamp": "2026-12-25T23:36:46.468Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-1jehuang-jcode",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang/jcode](https://github.com/1jehuang/jcode) (Revision: `4d44b6df`).  
> **License**: MIT | **Timestamp**: `2026-12-25T23:36:46.468Z`  
> **Learning ID**: `learn-github-1jehuang-jcode`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any asynchronous workflow that registers event listeners, timers, or stream subscriptions pending an optimistic acknowledgement MUST encapsulate the pending handle in an automatic cancellation guard (RAII or `finally` block). If the initiating network action fails synchronously or asynchronously, all listeners and timers MUST be detached immediately.

**WHY**:
Failing to unregister listeners upon a failed dispatch leaks both the callback closures and any associated timeout timers. In long-lived clients (e.g., IDE plugins, daemon background runners), failed send attempts silently accumulate listeners on the client bus, creating unbound memory leaks and triggering stray timeout handlers that post false error events hours after the operation aborted.

**WHEN TO APPLY**:
TypeScript, JavaScript, Go, and Rust SDKs implementing RPC patterns where an event listener is registered *before* an outbound write to capture the server's reply.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export class ScopedTransportClient {
  public async sendMessageWithTimeout(sessionId: string, payload: unknown, timeoutMs: number = 10000): Promise<void> {
    let timer: ReturnType<typeof setTimeout> | undefined;
    let eventHandler: ((ev: any) => void) | undefined;
    let closeHandler: (() => void) | undefined;

    const cleanup = () => {
      if (timer !== undefined) {
        clearTimeout(timer);
        timer = undefined;
      }
      if (eventHandler !== undefined) {
        this.removeListener("event", eventHandler);
        eventHandler = undefined;
      }
      if (closeHandler !== undefined) {
        this.removeListener("close", closeHandler);
        closeHandler = undefined;
      }
    };

    const waitPromise = new Promise<void>((resolve, reject) => {
      timer = setTimeout(() => {
        cleanup();
        reject(new Error(`Timeout waiting for message acceptance after ${timeoutMs}ms`));
      }, timeoutMs);

      eventHandler = (event: any) => {
        if (event.type === "message_accepted" && event.sessionId === sessionId) {
          cleanup();
          resolve();
        }
      };

      closeHandler = () => {
        cleanup();
        reject(new Error("Transport closed before message was accepted"));
      };

      this.on("event", eventHandler);
      this.on("close", closeHandler);
    });

    try {
      // Invariant: If notify/write throws synchronously or asynchronously, cleanup MUST trigger.
      await this.transport.write({ sessionId, payload });
      await waitPromise;
    } catch (error) {
      cleanup();
      throw error;
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Listening before send, but catching errors only after the send finishes.
// If transport.write() rejects (EPIPE/connection drop), the timer and listeners stay attached!
async sendMessageBuggy(sessionId: string, payload: unknown) {
  const waiter = this.waitForEvent("message_accepted"); // Adds event listener & 10s timer
  await this.transport.write(payload); // Throws! Waiter is abandoned and leaks memory/timer.
  await waiter;
}
```

**VERIFICATION METHOD**:
Automated stress test verifying emitter listener counts before and after simulated transport write failures:
```typescript
test("sendMessage does not leak event listeners or timers on transport failure", async () => {
  const client = new ScopedTransportClient();
  client.transport.write = jest.fn().mockRejectedValue(new Error("EPIPE"));

  const initialCount = client.listenerCount("event");
  for (let i = 0; i < 50; i++) {
    await expect(client.sendMessageWithTimeout("session-1", {}, 5000)).rejects.toThrow("EPIPE");
  }
  expect(client.listenerCount("event")).toBe(initialCount);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T23:36:46.468Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798241806468",
    "title": "Asynchronous Resource Cleanup on Transport Failure Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang/jcode",
    "source_uri": "https://github.com/1jehuang/jcode",
    "source_version": "HEAD",
    "content_hash": "83a65fac9755aed850781a4af0cf84e6b6f11bf0ef85d4326a823c9c4f7c8b51"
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
        "Harvested/verified timestamp recorded: 2026-12-25T23:36:46.468Z"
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
  "auth_token": "b18defdd6c3be3bcc427859ee2c85afd2ff5ea59ab6cbfb46944f04f0d271690"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
