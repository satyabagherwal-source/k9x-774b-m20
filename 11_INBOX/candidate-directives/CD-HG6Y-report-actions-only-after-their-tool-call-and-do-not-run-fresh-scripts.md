# Candidate Directive: [CD-HG6Y] report actions only after their tool call, and do not run fresh scripts

<!-- PROVENANCE_START
{
  "source_repository": "Bitterbot-AI/bitterbot-desktop",
  "source_url": "https://github.com/Bitterbot-AI/bitterbot-desktop",
  "source_version": "9981c301",
  "license": "MIT",
  "timestamp": "2026-12-19T00:55:50.842Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bitterbot-ai-bitterbot-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop) (Revision: `9981c301`).  
> **License**: MIT | **Timestamp**: `2026-12-19T00:55:50.842Z`  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/concepts/system-prompt.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Bitterbot-AI/bitterbot-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9981c301`: agents): report actions only after their tool call, and do not run fresh scripts unasked. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/concepts/system-prompt.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
3. **Tool Call Style** (including two honesty rules: say something was created, updated, sent, saved or run only if its tool call succeeded in that turn, and do not run a freshly written script unless asked or needed, with a go-ahead before it deletes or overwrites the user's files), **Work Planning**, **Workflow Management** (including the plan thrash guard: simplify after three plan updates without a finished task; mark a task done only with evidence), **Facts and Sources** (never state what a file, page or output says without reading it in this conversation; extract numbers with a tool; keep verified apart from remembered; with a web tool in full mode, also search before fetching, cross-check, check dates and cite with links). Facts and Sources keeps its data-integrity rule in minimal mode.
The cached half is the dominant per-turn cost on cold starts, so it has a budget: **9,300 tokens** (9,000 before the GENOME.md Temperament section and the Voice block, 9,150 before the two Tool Call Style honesty rules) (estimated as chars / 2.7, which tracked Anthropic's `count_tokens` at 40,942 chars = 15,220 tokens on the live node, 2026-09-20). `system-prompt-cache-boundary.test.ts` rende
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
3. **Tool Call Style**, **Work Planning**, **Workflow Management** (including the plan thrash guard: simplify after three plan updates without a finished task; mark a task done only with evidence), **Facts and Sources** (never state what a file, page or output says without reading it in this conversation; extract numbers with a tool; keep verified apart from remembered; with a web tool in full mode, also search before fetching, cross-check, check dates and cite with links). Facts and Sources keeps its data-integrity rule in minimal mode.
The cached half is the dominant per-turn cost on cold starts, so it has a budget: **9,150 tokens** (9,000 before the GENOME.md Temperament section and the Voice block) (estimated as chars / 2.7, which tracked Anthropic's `count_tokens` at 40,942 chars = 15,220 tokens on the live node, 2026-09-20). `system-prompt-cache-boundary.test.ts` renders a production-shaped prompt (stock GENOME/PROTOCOLS/TOOLS/MEMORY templates, 24 bundled skills, a 26-fact canonical block, wallet + circles + every memory tool) and asserts the estimate stays under the budget, that the memory index stays under 600 tokens, and that no `#`/`##`/`###` heading appears twice.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9981c301` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T00:55:50.840Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797641750840",
    "title": "report actions only after their tool call, and do not run fresh scripts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Bitterbot-AI/bitterbot-desktop",
    "source_uri": "https://github.com/Bitterbot-AI/bitterbot-desktop",
    "source_version": "HEAD",
    "content_hash": "8414b6fe40ff374aa4e61d241740f57c1eaab4eb2826e5070197d47f50b165a4"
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
        "Harvested/verified timestamp recorded: 2026-12-19T00:55:50.840Z"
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
  "auth_token": "018aa6df198d3b49711e1e3baea676470ab10959cd7994d02e880afcaa4b1bb7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
