# Candidate Directive: [CD-2VEF] Multi-Context Mailbox Boundary and Reply Isolation

<!-- PROVENANCE_START
{
  "source_repository": "agentvivekkumar-dontbemichael-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T08:39:21.786Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agentvivekkumar-dontbemichael-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agentvivekkumar-dontbemichael-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T08:39:21.786Z`  
> **Learning ID**: `LEARN-EVO-agentvivekkumar-dontbemichael-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:39:21.974Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796891961974",
    "title": "Multi-Context Mailbox Boundary and Reply Isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "agentvivekkumar-dontbemichael-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "195e4de6d48cb3c9ccd8b2b958ff3f73ff01329785aa37575c145854ce86eb63"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:39:21.974Z"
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
  "auth_token": "47657f576dd6ccbc11a2d5179aeaaac92c75c8234823889cc0f80460015258b6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
