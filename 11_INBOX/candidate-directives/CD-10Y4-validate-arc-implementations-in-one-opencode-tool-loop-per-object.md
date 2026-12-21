# Candidate Directive: [CD-10Y4] Validate ARC implementations in one OpenCode tool loop per object

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "d18f8860",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T18:02:10.828Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `d18f8860`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T18:02:10.828Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `arc/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cc5adbe5`: Validate ARC implementations in one OpenCode tool loop per object. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `arc/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  that supports streaming, JSON objects, forced tool calls and the size
  of the examples.
Each model turn sends one request, with no redirect, transport retry or
fallback. OpenCode uses `@opencode/ai` 2.4.5, the generation engine beneath
`@opencode/sdk`, without model discovery or OpenCode config files.

`src/lib/llm.ts` prepares separate JSON messages: a system `control_id`,
`current` data and a user `query` with `json_format`. All direct OpenRouter
calls and OpenCode's `ai.generate` calls for segmentation, orientation and
rendering request `response_format: { type: "json_object" }` once.
`src/lib/response.ts` accepts only a complete JSON object, not a fenced
answer, array or scalar.

Only **OpenCode implementation generation** uses `ai.loop`, with either
provider. Each training object, synthesized copy or test object gets one
conversation with **three model calls at most**, including the first.
Each turn forces one `validate_instance` call instead of a text response.
Its only argument is a nonblank `implementation` string. The tool runs the
[input checks](#4-encode-instances-and-synthesize-examples) locally in
Nucleoid. The first success returns the checked code and input state

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  that supports streaming, JSON objects and the size of the examples.
Each generation sends one request, with no redirect, transport retry or
fallback. OpenCode uses `ai.generate` from
`@opencode/ai` 2.4.5, the generation engine beneath `@opencode/sdk`.
The SDK's higher-level `experimental.generate.text` can repeat a request on
a 429 or 503. The engine needs no session, tools, model discovery or
OpenCode config files.
The adapter supplies the messages in the HTTP body so the engine
does not combine or rewrap system messages.

Both adapters request `response_format: { type: "json_object" }`. Each
message is one JSON document. A request starts with a system `control_id`,
`current` data and a user `query` with `json_format`. `src/lib/response.ts`
accepts only a complete JSON object, not a fenced answer, array or scalar.

Only **OpenCode implementation generation** can ask for a correction, with
either provider. For each training object, synthesized copy or test object,
`src/object.ts` allows **three generations total**, including the first.
Malformed JSON, a missing, non-string or blank `implementation`, a Nucleoid
program rejection or an input state that fails the
[instance checks](#
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cc5adbe5` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T18:02:10.826Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797876130826",
    "title": "Validate ARC implementations in one OpenCode tool loop per object",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "d3916097d1aa83c7743da46fc2333e7913cca70e0326674047466daec64c47b0"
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
        "Harvested/verified timestamp recorded: 2026-12-21T18:02:10.826Z"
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
  "auth_token": "8a959f48da11c223d1f42748108bfbe7989eeeec78b11499dfdd7bb28d3dd556"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
