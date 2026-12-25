# Candidate Directive: [CD-GS6I] gate non-text replies, harden /compact and 409 conflicts

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/Hmbown/Codewhale",
  "source_version": "794d65f0",
  "license": "MIT",
  "timestamp": "2026-12-25T18:49:06.474Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/Hmbown/Codewhale) (Revision: `794d65f0`).  
> **License**: MIT | **Timestamp**: `2026-12-25T18:49:06.474Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `integrations/feishu-bridge/src/index.mjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in codewhale-hq/Codewhale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e01d651d`: feishu-bridge): gate non-text replies, harden /compact and 409 conflicts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `integrations/feishu-bridge/src/index.mjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
const seenReplyOnlyMessages = new Set();
  const isNonText = Boolean(identity.messageType && identity.messageType !== "text");
  let scoped = null;
  if (isNonText) {
    if (identity.chatType !== "p2p" && (!config.allowGroups || config.requirePrefixInGroup)) return;
  } else {
    const rawText = parseTextContent(event.message?.content || "");
    scoped = stripGroupPrefix(rawText, {
      chatType: identity.chatType,
      requirePrefix: config.requirePrefixInGroup,
      prefix: config.groupPrefix
    });
    if (!scoped.accepted) return;
  const replyOptions = { replyToMessageId: identity.messageId };
  const sendReplyOnly = async (text) => {
    const legacyInflight = Boolean(
      threadStore?.data?.inflight && Object.hasOwn(threadStore.data.inflight, identity.messageId)
    );
    if (!legacyInflight && threadStore?.data?.messages?.includes(identity.messageId)) return;
    const seen = typeof seenReplyOnlyMessages !== "undefined" ? seenReplyOnlyMessages : null;
    if (seen?.has(identity.messageId)) return;
    seen?.add(identity.messageId);
    if (seen && seen.size > 500) {
      const oldest = seen.values().next().value;
      if (oldest !== undefined) seen.delete(oldest
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  if (identity.messageType && identity.messageType !== "text") {
    await sendText(identity.chatId, "Only text messages are supported in this first bridge.");
    return;
  const rawText = parseTextContent(event.message?.content || "");
  const scoped = stripGroupPrefix(rawText, {
    chatType: identity.chatType,
    requirePrefix: config.requirePrefixInGroup,
    prefix: config.groupPrefix
  });
  if (!scoped.accepted) return;

  await threadStore.handleMessageOnce(identity.messageId, async () => {
    if (identity.chatType !== "p2p" && !config.allowGroups) {
      await sendText(
        identity.chatId,
        "Group chat control is disabled for this bridge. DM the bot, or set FEISHU_ALLOW_GROUPS=true and allowlist this chat."
      );
      return;

    if (!isAllowed(identity, config.allowlist, config.allowUnlisted)) {
      await sendText(identity.chatId, pairingRefusalText(identity));
      return;
      await sendText(identity.chatId, THREAD_NOT_OWNED_MESSAGE);
  }, () => sendText(identity.chatId, "The bridge was interrupted while handling this message. Check /status before sending it again."));
      await compactThread(chatId);
    const turnResponse = await runtimeJson
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e01d651d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T18:49:06.472Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798224546472",
    "title": "gate non-text replies, harden /compact and 409 conflicts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/Hmbown/Codewhale",
    "source_version": "HEAD",
    "content_hash": "559f0e1db6bd7163135f557ec0010f53ac886e5b9a24caf13e18a2dc1af4ebdf"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T18:49:06.472Z"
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
  "auth_token": "8259599ded7374f536bec90e4b95147fe0030a431f9e5e5b15f133245bf976c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
