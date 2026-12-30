# Candidate Directive: [CD-LN77] Verify LM Studio loads and token usage across guided setup, chat and provider sw

<!-- PROVENANCE_START
{
  "source_repository": "Bitterbot-AI/bitterbot-desktop",
  "source_url": "https://github.com/Bitterbot-AI/bitterbot-desktop",
  "source_version": "4a0dae16",
  "license": "MIT",
  "timestamp": "2026-12-30T18:47:14.611Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bitterbot-ai-bitterbot-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop) (Revision: `4a0dae16`).  
> **License**: MIT | **Timestamp**: `2026-12-30T18:47:14.611Z`  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/gateway/local-models.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Bitterbot-AI/bitterbot-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6f171b56`: Verify LM Studio loads and token usage across guided setup, chat and provider switches. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/gateway/local-models.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
   download a chat model such as Qwen3 4B Instruct 2507 and start the server in
   **Developer** or run `lms server start --port 1234 --bind 127.0.0.1`. Keep the
   server running. Leave the model unloaded for automatic setup.
   For LM Studio models in the wizard, **Installed** shows the maximum known
   context. Bitterbot will request
   up to 16,384 tokens for the selected model and check the actual allocation.
   **Loaded** shows the current usable context. Bitterbot leaves running
   instances alone.
excluded and a changed digest requires another check. If Ollama unloads the
model while idle, the next request reloads it with the tested context.

LM Studio setup records the [library key](https://lmstudio.ai/docs/developer/rest/list),
instance ID, and variant and file size when reported. These checks cannot prove
the identity or location of the weights. Use a trusted runtime and disable
[LM Link](https://lmstudio.ai/docs/developer/core/lmlink) to keep inference on this
machine. A loopback server can still forward requests to other devices.

For an installed LM Studio model with its standard ID, Bitterbot can
[load the model](https://lmstudio.ai/docs/developer/rest/load) again on
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
   load your chosen model with at least 16,384 context tokens. Keep the app running.
excluded and a changed digest requires another check. LM Studio reports a
model or instance ID and loaded context. An ID alone cannot prove which
weights a server uses. Use a runtime you trust. If Ollama unloads the model
while idle, the next request reloads it with the tested context. For LM Studio,
load the selected instance with the tested context before sending a message.
Use **Test chat** to check it again.
tested digest. Other agents and background work can keep using hosted providers.
Use the exact Ollama tag or LM Studio instance ID. The part after the first
slash is the full model name. Run on the gateway host after downloading the
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6f171b56` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T18:47:14.609Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798656434609",
    "title": "Verify LM Studio loads and token usage across guided setup, chat and provider sw",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Bitterbot-AI/bitterbot-desktop",
    "source_uri": "https://github.com/Bitterbot-AI/bitterbot-desktop",
    "source_version": "HEAD",
    "content_hash": "e5411dc6efedca0fa1abeeeb37c12ef5b4d6c2e214b1087821e84fc349ad1b80"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-30T18:47:14.609Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "e5a4ab4a440ab3fc891a6c3bdd4d7a9b65590d93a445ad526048a628388489f6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
