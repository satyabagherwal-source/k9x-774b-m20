# Candidate Directive: [CD-0ES1] keep chat human-led and add reviewed collaboration tools

<!-- PROVENANCE_START
{
  "source_repository": "Bitterbot-AI/bitterbot-desktop",
  "source_url": "https://github.com/Bitterbot-AI/bitterbot-desktop",
  "source_version": "8bf06509",
  "license": "MIT",
  "timestamp": "2026-12-17T00:39:15.409Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bitterbot-ai-bitterbot-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop) (Revision: `8bf06509`).  
> **License**: MIT | **Timestamp**: `2026-12-17T00:39:15.409Z`  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `desktop/renderer/src/components/circles/AgentDraftCard.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Bitterbot-AI/bitterbot-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8bf06509`: circles): keep chat human-led and add reviewed collaboration tools. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `desktop/renderer/src/components/circles/AgentDraftCard.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { DraftFeedback } from "./AssistantTools";
// Only the visible, approved text can be shared. Model calls may be remote.
  if (draft.scope) return "Private draft · " + circle.name;
  const publish = async (destination?: "canvas" | "review" | "procedure") => {
    await publishDraft(circle.circleId, draft.draftId, out, destination);
      <DraftFeedback circleId={circle.circleId} draftId={draft.draftId} />
      <div className="flex flex-wrap items-center gap-2 justify-end">
        {draft.scope?.action !== "match" && (
          <>
            {draft.scope?.action === "research" && draft.scope.cardIds?.length === 1 && (
              <button
                disabled={busy || !consent.finalText()}
                className="text-xs text-circle-you"
                onClick={() => void publish("review")}
              >
                Contribute to card
              </button>
            )}
            {draft.scope && (
              <button
                type="button"
                className="text-xs text-circle-you"
                disabled={busy || !consent.finalText()}
                onClick={() => void publish("procedure")}
              >
                Share as pr
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// PLAN-36 Phase B: the consent surface for an @agent draft. The member's own
// agent wrote this on the quarantined tool-less path after someone summoned it;
// it is visible ONLY to this node's human and reaches the circle exclusively
// through the Publish tap below (editable first — what the human approves is
// what ships). Discard means nothing ever left the node.
  const publish = async () => {
    await publishDraft(circle.circleId, draft.draftId, out);
      <div className="flex items-center gap-2 justify-end">
        <button
          type="button"
          onClick={() => void publish()}
          disabled={!consent.finalText() || busy}
          className="text-xs font-medium px-3 py-1 rounded bg-circle-agent text-circle-agent-fg disabled:opacity-50"
        >
          Publish to circle
        </button>
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8bf06509` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T00:39:15.407Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797467955407",
    "title": "keep chat human-led and add reviewed collaboration tools",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Bitterbot-AI/bitterbot-desktop",
    "source_uri": "https://github.com/Bitterbot-AI/bitterbot-desktop",
    "source_version": "HEAD",
    "content_hash": "914514d9835ceb59d270165607974c1a85f6fe5e6c2e003c2ca5486d026a24ad"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T00:39:15.407Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "802dc4a6924577727e270a6ebff58ba3b33e3da6954db03d75520ed32c91691a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
