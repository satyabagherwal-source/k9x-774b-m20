# Candidate Directive: [CD-507P] Make Implicit Suffix Rule Cancellation Syntax

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent/opa",
  "source_url": "https://github.com/open-policy-agent/opa",
  "source_version": "c0a60c29",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T08:51:02.869Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-open-policy-agent-opa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent/opa](https://github.com/open-policy-agent/opa) (Revision: `c0a60c29`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T08:51:02.869Z`  
> **Learning ID**: `learn-github-open-policy-agent-opa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When canceling implicit built-in pattern rules (such as `%: %.cc`) in GNU Makefiles, you **MUST** provide an explicit empty recipe (`;`). You **MUST NOT** define a target-prerequisite relationship without a recipe body.

**WHY**:
In GNU Make semantics, writing `target: prerequisite` without a command block does **not** cancel an implicit built-in rule. Instead, it merely registers an additional prerequisite for that target. If a compiler generates dependency tracking files (`-MD -MP`) that emit tracked source headers as targets, and a file matching the implicit rule exists, `make` will invoke its built-in rule (e.g., `$(CXX) $(CPPFLAGS) $(CXXFLAGS) -o $@ $<`). This attempts to compile and link a header file as an executable program, causing linker failures (e.g., `cannot open crt1.o`) and triggering GNU Make's error cleanup behavior which unlinks/deletes the source file. A semicolon `;` declares an empty recipe, which explicitly tells GNU Make: "Do nothing to build this target, overriding any built-in rule."

**WHEN TO APPLY**:
All systems using GNU Make, especially C/C++, WebAssembly, or cross-compilation builds that track dependencies via GCC/Clang `-MD -MP` flags.

**VERIFIED IMPLEMENTATION PATTERN**:
```makefile
# Makefile
# Invariant: Empty recipe (semicolon) prevents built-in '%: %.cc' from attempting 
# to link tracked C++ headers into binaries when prerequisites are touched.
src/libc++/mutex: ;
src/libc++/memory: ;
src/libc++/type_traits: ;
```

**NEGATIVE CONSTRAINT**:
```makefile
# ANTI-PATTERN: Defining a prerequisite without a recipe does NOT cancel the built-in rule.
# GNU Make treats this as adding 'src/libc++/mutex.cc' as a prerequisite to 'src/libc++/mutex',
# and then executes the default rule: '$(CXX) $(CXXFLAGS) $(LDFLAGS) $< -o $@'
src/libc++/mutex: src/libc++/mutex.cc
```

**VERIFICATION METHOD**:
Execute an automated clean-build integration test that updates modification timestamps:
```bash
touch wasm/src/libc++/mutex.cc
make -C wasm test
# Invariant check: Verify the tracked header still exists and was not deleted by make's cleanup handler
test -f wasm/src/libc++/mutex || (echo "FATAL: Tracked header was deleted by implicit rule execution" && exit 1)
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:51:02.868Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411062868",
    "title": "Make Implicit Suffix Rule Cancellation Syntax",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent/opa",
    "source_uri": "https://github.com/open-policy-agent/opa",
    "source_version": "HEAD",
    "content_hash": "71a1800d86c24fda42826f0f485a7c9c0c3d52b78d58ad005af0c97465392ed4"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:51:02.868Z"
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
  "auth_token": "5d10cd3c6d93c0abed9fc2a027f99bd9f7183e9121bedafc3377a2f62a898e0c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
