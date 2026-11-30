# Candidate Directive: [CD-CXZW] refresh changed launchd registration references

<!-- PROVENANCE_START
{
  "source_repository": "tw93/Mole",
  "source_url": "https://github.com/tw93/Mole",
  "source_version": "7e6c7545",
  "license": "GPL-3.0",
  "timestamp": "2026-11-30T21:06:19.292Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tw93-mole",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93/Mole](https://github.com/tw93/Mole) (Revision: `7e6c7545`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-11-30T21:06:19.292Z`  
> **Learning ID**: `learn-github-tw93-mole`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `lib/clean/apps.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tw93/Mole. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `01cb7ab9`: clean): refresh changed launchd registration references. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/clean/apps.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
    # Every helper asks about every registration at preview and removal.
    # Re-reading each unchanged plist repeatedly exhausted the section's
    # 60-second budget (#2130), so memoize conclusive, stable reads per run.
        local helper_identity=""
        # A same-size rewrite can keep the same whole-second mtime. A
        # symlink's metadata does not describe what PlistBuddy reads.
        local registration_stat_format='%d:%i:%Fm:%Fc:%z:%HT'
        local regular_registration_identity='^[0-9]+:[0-9]+:-?[0-9]+\.[0-9]{9}:-?[0-9]+\.[0-9]{9}:[0-9]+:Regular File$'
                memo_identity=$(LC_ALL=C "$STAT_BSD" -f "$registration_stat_format" "$plist" 2> /dev/null) || memo_identity=""
                # Only reuse a regular file with a subsecond change time.
                if [[ "$memo_identity" =~ $regular_registration_identity &&
                    ! "$memo_identity" =~ \.000000000:[0-9]+:Regular\ File$ ]]; then
                    # A readable plist can lack an absolute program. Retry
                    # the keys after proving the document can be read.
                if [[ "$memo_hit" != "true" && -n "$memo_key" ]]; then
                    local confirmed_identit
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
    # What each registration names as its program, remembered for this run
    # under the plist's path and identity (device, inode, mtime, size). Every
    # helper asks about every registration, at listing and again before
    # removal, and each answer is two or more sudo PlistBuddy reads: three
    # Adobe helpers on a Mac with many registrations ran the whole step to its
    # 60 second limit and removed nothing (#2130). A registration that is new,
    # replaced or rewritten has another identity and is read again, so the
    # scan still sees every change; only conclusive answers are remembered.
                memo_identity=$(/usr/bin/stat -f '%d:%i:%m:%z' "$plist" 2> /dev/null) || memo_identity=""
                if [[ -n "$memo_identity" ]]; then
                    # Remembered as naming no absolute program.
                    # Distinguish a valid plist with no absolute Program from a
                    # read failure. Re-read the key after proving the document
                    # parses so a transient failed probe cannot become absence
                    # evidence. Any still-inconclusive document keeps helpers.
                    elif [[ $binary_rc -eq 1 ]]; then
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `01cb7ab9` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T21:06:19.291Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796072779291",
    "title": "refresh changed launchd registration references",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tw93/Mole",
    "source_uri": "https://github.com/tw93/Mole",
    "source_version": "HEAD",
    "content_hash": "ef049ea9b0728a687a959cc39dfa0d691a0a0fa5660208d0116002b3a65c9a69"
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
        "Harvested/verified timestamp recorded: 2026-11-30T21:06:19.291Z"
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
  "auth_token": "70ca61aed46537409e6eb4fdb2b8b1aea32c7f66ad4abedd31807404ad466ae0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
