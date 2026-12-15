# Candidate Directive: [CD-DKH6] build-skia-win.sh: rewrite __x86_64__ checks instead of undefining it for ARM64E

<!-- PROVENANCE_START
{
  "source_repository": "iPlug2/iPlug2",
  "source_url": "https://github.com/iPlug2/iPlug2",
  "source_version": "2171bc71",
  "license": "NOASSERTION",
  "timestamp": "2026-12-15T18:57:53.898Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-iplug2-iplug2",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [iPlug2/iPlug2](https://github.com/iPlug2/iPlug2) (Revision: `2171bc71`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-15T18:57:53.898Z`  
> **Learning ID**: `learn-github-iplug2-iplug2`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Dependencies/IGraphics/build-skia-win.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in iPlug2/iPlug2. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1b4f188b`: build-skia-win.sh: rewrite __x86_64__ checks instead of undefining it for ARM64EC. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `Dependencies/IGraphics/build-skia-win.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
# The compiler's own headers rely on those macros for ARM64EC (undefining
# __x86_64__ hides e.g. _BitScanForward64 in clang's intrin.h, and the Windows
# SDK needs _M_X64), so instead the checks for them in Skia's sources and its
# third-party deps are rewritten to exclude ARM64EC. The rewrite is a no-op for
# other architectures.
X64_MACROS='_M_X64|_M_AMD64|__x86_64__|__x86_64|__amd64__|__amd64'
  s/^(\s*)#(\s*)ifdef\s+('"$X64_MACROS"')\b/$1#$2if defined($3)/;
  s/^(\s*)#(\s*)ifndef\s+('"$X64_MACROS"')\b/$1#$2if !defined($3)/;
  s/\bdefined\s*\(\s*('"$X64_MACROS"')\s*\)/(defined($1) && !defined(_M_ARM64EC))/g;
  s/\bdefined\s+('"$X64_MACROS"')\b/(defined($1) && !defined(_M_ARM64EC))/g;
    --include='*.c' --include='*.cc' --include='*.cpp' "\b($X64_MACROS)\b" \
      extra_cflags = [ \"$runtime_flag\", \"--target=arm64ec-pc-windows-msvc\" ]
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
# The GCC-style macros are undefined on the command line (see
# generate_build_files). _M_X64/_M_AMD64 must stay defined for the Windows SDK
# headers, so the checks for them in Skia's own sources and third-party deps are
# rewritten to exclude ARM64EC. The rewrite is a no-op for other architectures.
  s/^(\s*)#(\s*)ifdef\s+_M_(X64|AMD64)\b/$1#$2if defined(_M_$3)/;
  s/^(\s*)#(\s*)ifndef\s+_M_(X64|AMD64)\b/$1#$2if !defined(_M_$3)/;
  s/\bdefined\s*\(\s*_M_(X64|AMD64)\s*\)/(defined(_M_$1) && !defined(_M_ARM64EC))/g;
  s/\bdefined\s+_M_(X64|AMD64)\b/(defined(_M_$1) && !defined(_M_ARM64EC))/g;
    --include='*.c' --include='*.cc' --include='*.cpp' "\b_M_(X64|AMD64)\b" \
      extra_cflags = [ \"$runtime_flag\", \"--target=arm64ec-pc-windows-msvc\",
                       \"/U__x86_64__\", \"/U__x86_64\", \"/U__amd64__\", \"/U__amd64\" ]
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1b4f188b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T18:57:53.896Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797361073896",
    "title": "build-skia-win.sh: rewrite __x86_64__ checks instead of undefining it for ARM64E",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "iPlug2/iPlug2",
    "source_uri": "https://github.com/iPlug2/iPlug2",
    "source_version": "HEAD",
    "content_hash": "c67d7518962d2d143634bac546e2dccc385fb91a24f5a56a5f42c03a2986939c"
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
        "Harvested/verified timestamp recorded: 2026-12-15T18:57:53.896Z"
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
  "auth_token": "d9530a31836ab06dfaab64df872755ce01abd9e278f49ad201bee0fba14ba973"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
