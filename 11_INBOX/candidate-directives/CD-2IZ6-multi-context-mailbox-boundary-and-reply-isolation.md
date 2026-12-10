# Candidate Directive: [CD-2IZ6] Multi-Context Mailbox Boundary and Reply Isolation

<!-- PROVENANCE_START
{
  "source_repository": "agentvivekkumar/dontbemichael",
  "source_url": "https://github.com/agentvivekkumar/dontbemichael",
  "source_version": "9d77666d",
  "license": "MIT",
  "timestamp": "2026-12-10T08:39:05.874Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-agentvivekkumar-dontbemichael",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agentvivekkumar/dontbemichael](https://github.com/agentvivekkumar/dontbemichael) (Revision: `9d77666d`).  
> **License**: MIT | **Timestamp**: `2026-12-10T08:39:05.874Z`  
> **Learning ID**: `learn-github-agentvivekkumar-dontbemichael`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When generating email reply thread metadata or UI display targets across shared accounts or multi-mailbox systems, a reply MUST NOT thread on or reference a message identifier unless the parent message exists within the identical mailbox scope as the sender. Furthermore, UI cards MUST display the verified reply target rather than arbitrary user-specified reply pointers.

**WHY**:
In multi-tenant or shared-role systems, agents often inspect emails across distinct mailboxes (e.g., an invoice received in `billing@domain.com` answered by a member bound to `support@domain.com`). If the system constructs SMTP `In-Reply-To` and `References` headers referencing a `Message-ID` residing on an external or unshared mailbox, three catastrophic failures occur: (1) Outbound SMTP servers reject or flag the mail as spoofed/invalid threading; (2) The external client's email client fails to correlate the conversation; (3) The local UI displays the reply as belonging to an unrelated internal thread, misleading the operator regarding who sees the communication.

**WHEN TO APPLY**:
Apply in any agentic system or mail automation engine processing messages across multiple IMAP/SMTP mailboxes, multi-account routing tables, or cross-teammate delegators.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern extracted from src/shared/mailProposals.ts
export interface ThreadHeaders {
  readonly inReplyTo: string;
  readonly references: readonly string[];
}

export interface MailProposalTarget {
  readonly mailbox: string;
  readonly thread?: ThreadHeaders;
  readonly replyTo?: string;
  readonly answers?: {
    readonly mailbox: string;
    readonly messageId: string;
    readonly label?: string;
  };
}

/**
 * Returns ThreadHeaders ONLY when strict same-mailbox boundaries are preserved.
 * Prevents cross-mailbox threading leaks.
 */
export function approvedThread(
  p: Pick<MailProposalTarget, 'mailbox' | 'thread' | 'replyTo' | 'answers'>
): ThreadHeaders | undefined {
  if (p.thread) {
    return p.thread;
  }
  // INVARIANT: An answers link from another mailbox cannot be threaded onto
  if (p.replyTo || !p.answers?.messageId || p.answers.mailbox !== p.mailbox) {
    return undefined;
  }
  return { 
    inReplyTo: p.answers.messageId, 
    references: [p.answers.messageId] 
  };
}

/**
 * Derives the exact email displayed on UI approval cards.
 * Ensures the human operator sees the TRUE conversational destination.
 */
export function cardReplyEmail(
  p: Pick<MailProposalTarget, 'mailbox' | 'thread' | 'answers'>
): { mailbox: string; messageId: string; label?: string } | null {
  const t = p.thread;
  if (
    p.answers && 
    (!t || t.inReplyTo === p.answers.messageId || t.references.includes(p.answers.messageId))
  ) {
    return p.answers;
  }
  return t?.inReplyTo ? { mailbox: p.mailbox, messageId: t.inReplyTo } : null;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blindly threading across any referenced message ID
export function unsafeApprovedThread(p: any) {
  if (p.answers?.messageId) {
    // CRITICAL FLAW: Ignores whether p.answers.mailbox === p.mailbox!
    // Connects support@ to billing@ conversations, corrupting mail client threads.
    return { inReplyTo: p.answers.messageId, references: [p.answers.messageId] };
  }
  return p.thread;
}
```

**VERIFICATION METHOD**:
Execute an automated unit test supplying a proposal where `p.mailbox = "support@domain.com"` and `p.answers = { mailbox: "billing@domain.com", messageId: "msg-123" }`. Assert `approvedThread(p)` returns `undefined`. Assert `cardReplyEmail(p)` returns `null` or falls back strictly to `t.inReplyTo` matching `p.mailbox`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:39:05.873Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796891945873",
    "title": "Multi-Context Mailbox Boundary and Reply Isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "agentvivekkumar/dontbemichael",
    "source_uri": "https://github.com/agentvivekkumar/dontbemichael",
    "source_version": "HEAD",
    "content_hash": "f7c9f7c7d965a1f0e9f17f2de14cb8da5103d82a081896d93de433a26782faf1"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:39:05.873Z"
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
  "auth_token": "3d91b20169b1b8e458226e8927a22fbf60816c4dee387775c4524d960cc149c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
