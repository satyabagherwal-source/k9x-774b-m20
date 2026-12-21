# Candidate Directive: [CD-0BSF] restore shell glob options after cache probes

<!-- PROVENANCE_START
{
  "source_repository": "tw93/Mole",
  "source_url": "https://github.com/tw93/Mole",
  "source_version": "659bfd3d",
  "license": "GPL-3.0",
  "timestamp": "2026-12-21T02:37:50.895Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tw93-mole",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93/Mole](https://github.com/tw93/Mole) (Revision: `659bfd3d`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-21T02:37:50.895Z`  
> **Learning ID**: `learn-github-tw93-mole`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `lib/core/file_ops.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tw93/Mole. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `aed6343c`: core): restore shell glob options after cache probes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/core/file_ops.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
# Populate the caller's local cache_candidates without letting GLOBIGNORE
# hide an active transfer or database. Restoring a nonempty GLOBIGNORE can
# itself enable dotglob, so restore the options outside this variable scope.
_mole_expand_cache_candidates() {
    local GLOBIGNORE="" || return 2
    shopt -u failglob
    case "$1" in
        updater) cache_candidates=("$2"/temp-* "$2"/*-temp-*) ;;
        sqlite)
            shopt -s dotglob
            cache_candidates=("$2"/*)
            ;;
    esac
}

_mole_collect_cache_candidates() {
    local had_dotglob=false had_failglob=false rc=0
    if shopt -q dotglob; then had_dotglob=true; fi
    if shopt -q failglob; then had_failglob=true; fi
    _mole_expand_cache_candidates "$1" "$2" || rc=$?
    if [[ "$had_dotglob" == true ]]; then shopt -s dotglob; else shopt -u dotglob; fi
    if [[ "$had_failglob" == true ]]; then shopt -s failglob; fi
    return "$rc"
}

    local -a cache_candidates=()
    _mole_collect_cache_candidates updater "$pending_dir" || return $?
    if [[ ${#cache_candidates[@]} -gt 0 ]]; then
        for candidate in "${cache_candidates[@]}"; do
        local -a cache_candidates=()
        local glob_rc=0
       
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
    # Shadow GLOBIGNORE and turn off failglob so caller shell state cannot hide
    # in-flight temp-* files or abort an empty pending/ directory.
    local GLOBIGNORE=""
    local restore_failglob=false
    if shopt -q failglob; then
        restore_failglob=true
        shopt -u failglob
    fi
    # Broad *-temp-* glob avoids a shfmt v3.13 parser quirk on [0-9]* inside
    # arrays; the regex check below narrows to <n>-temp-* and temp-*.
    local -a raw_candidates=("$pending_dir"/temp-* "$pending_dir"/*-temp-*)
    if [[ "$restore_failglob" == "true" ]]; then
        shopt -s failglob
    fi
    if [[ ${#raw_candidates[@]} -gt 0 ]]; then
        for candidate in "${raw_candidates[@]}"; do
        # A caller's GLOBIGNORE would silently hide database files from this
        # glob, which reads as "no SQLite here" and unblocks the delete. Shadow
        # it with an empty local: bash restores the caller's value AND its
        # attributes on return, so no manual save, `declare -p` parsing, or
        # export-state replay is needed. An empty GLOBIGNORE also turns off the
        # dotglob that bash auto-enables for a non-empty one, so dotglob is set
        # explicitly below and
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `aed6343c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T02:37:50.894Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797820670894",
    "title": "restore shell glob options after cache probes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tw93/Mole",
    "source_uri": "https://github.com/tw93/Mole",
    "source_version": "HEAD",
    "content_hash": "d86a2173045be6735d9fe35dfc1bee78a56f7e222a294271e40376492f20edc0"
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
        "Harvested/verified timestamp recorded: 2026-12-21T02:37:50.894Z"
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
  "auth_token": "eaa2b05e567e307b43ebd14080392a292a4d2baef48f95ced9a8b1be09ac9678"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
