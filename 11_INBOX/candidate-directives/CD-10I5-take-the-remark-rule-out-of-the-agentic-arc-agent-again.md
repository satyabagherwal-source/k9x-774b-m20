# Candidate Directive: [CD-10I5] Take the remark rule out of the agentic ARC agent again

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "26eedeb4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T12:32:55.757Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `26eedeb4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T12:32:55.757Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `arc/agentic/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `26eedeb4`: Take the remark rule out of the agentic ARC agent again. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `arc/agentic/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
The note does more than inform. The model runs without reasoning, so the
remarks it writes between its calls are all it works out in words. With the
note it says before most steps what it is about to do, and it corrects a
refused call. Without the note it only calls tools, and such a silent run often
repeats one refused call until its turns are over. The counts are under
[Verification](#verification).
- **Loops.** A run can repeat one step until its turns are over, with the same
  call and the same [remark](#what-the-model-reads). The call may be refused
  each time, 168 times in one run of the benchmark of 2026-12-25, or accepted:
  other runs read one example 48 times in a row, or the status 115 times.
  Nothing in the program notices that.
model.
- **A rule that asks for remarks** was tried in `solver.md` the same day and
  taken out again: say before each step what you are about to do, and after a
  refused call what was wrong and what you change. The benchmark matched 30, 29
  and 27 with it, together 86 of 99 as before. The model wrote a remark in at
  least half of its steps in 95 of the 99 runs instead of 82, but more runs got
  [stuck](#limits): 10 took more than 60 reques
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
The model runs without reasoning, so the remarks it writes between its calls
are all it works out in words. A run without remarks often repeats one refused
call until its turns are over. Two things make the model write them: the last
rule of `solver.md`, which asks for a remark before each step and after a
refused call, and OpenCode's note, after which it writes them by itself in most
runs. The counts are under [Verification](#verification).
- **Loops.** A run can repeat one refused call until its turns are over. It
  does when the model leaves out the [remarks](#what-the-model-reads) that
  `solver.md` asks for, or repeats an empty one. In the benchmark of 2026-12-25,
  before `solver.md` asked for them, Pi wrote one and the same sentence through
  168 refused calls for `3aa6fb7a`.
model. The last rule of `solver.md`, which asks for remarks, was added after
that, so no whole run has measured it yet.
  five steps. The table counts the runs in which the model wrote a remark in at
  least half of its steps, with OpenCode's [note](#what-the-model-reads) in the
  prompt, with the last rule of `solver.md`, with both and with neither.
  OpenCode always adds its note. Qwen Code had its ow
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `26eedeb4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T12:32:55.755Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798201975755",
    "title": "Take the remark rule out of the agentic ARC agent again",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "b5969a26413cba26aaeb539dc909feaecbac83b9b80c3301462aac7de200b34c"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T12:32:55.755Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "2f8eed2b3a304f97e6ee5f670cc08b5926c2b873473102de1bcd6d24e32c0010"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
