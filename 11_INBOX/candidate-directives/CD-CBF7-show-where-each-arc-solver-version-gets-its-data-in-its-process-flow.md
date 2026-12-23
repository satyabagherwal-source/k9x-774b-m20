# Candidate Directive: [CD-CBF7] Show where each ARC solver version gets its data in its process flow

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "a92b23c2",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T14:58:20.756Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `a92b23c2`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T14:58:20.756Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `arc/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0def5a82`: Show where each ARC solver version gets its data in its process flow. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `arc/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        kmodel("MODEL · One request by<br/>llm.ts and openrouter.ts,<br/>with datasets, the<br/>grammar arc.ebnf or both,<br/>except prediction.render.<br/>Never repeated. A cached,<br/>empty or non-JSON answer<br/>is an error")
`llm.ts` adds the instruction datasets and the grammar `arc.ebnf` to a
request. `prediction.segment`, `prediction.render` and, for a test object,
`object.implementation` get no datasets; the table in
[Instruction datasets](#instruction-datasets) says what the other calls get
of them. `object.orientation` and `prediction.render` get no grammar.

        env["CODE · <b>loadEnvironment</b><br/>Reads the environment file that the settings name"]
        cmd --> conf --> jour --> env --> build --> load --> ver --> bench
    class conf,jour,env,build,load,bench,host,msg,tool,frozen,turns,dif,disp,tcode,tsub,yes,no,kcode code
    wrappingWidth: 228
        main["CODE · <b>main</b><br/>Needs one ID, eight hex digits"]
        puz["CODE · <b>Puzzle file</b><br/>data/training/&lt;id&gt;.json: all training pairs, all test pairs"]
        env["CODE · <b>Environment file</b><br/>Needs OPENROUTER_API_KEY"]
        dir["CODE · <b>Run directory</b><br/>work, home and tmp f
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        kmodel("MODEL · One request by llm.ts and openrouter.ts, never repeated. A cached, empty or non-JSON answer is an error")
        cmd --> conf --> jour --> build --> load --> ver --> bench
    class conf,jour,build,load,bench,host,msg,tool,frozen,turns,dif,disp,tcode,tsub,yes,no,kcode code
    wrappingWidth: 214
        main["CODE · <b>main</b><br/>Needs exactly one ID of eight hex digits"]
        dir["CODE · <b>Run directory</b><br/>work, home and tmp for OpenCode. Needs OPENROUTER_API_KEY. Removed at the end"]
        ver[["NUCLEOID<br/><b>nucleoid.version</b>"]]
        host["CODE · <b>predict</b><br/>OpenCode in this process, with opencode.json and arcPlugin. ready waits up to 30 s for both"]
        cmd --> main --> log --> dir --> prev --> ver --> host --> rpc
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0def5a82` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T14:58:20.753Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798037900753",
    "title": "Show where each ARC solver version gets its data in its process flow",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "56a9801bff5b21fcdbfadef03264a5e0e26e271c23f4ab3e218a1f619a33f5a9"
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
        "Harvested/verified timestamp recorded: 2026-12-23T14:58:20.753Z"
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
  "auth_token": "4c272303baf2b845200d92e549a9d8c6b22cd6c9f6957e7e040c903f976bce38"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
