# Candidate Directive: [CD-ZX1I] Windows cmd.exe injection in BACKUP SERVER WITH

<!-- PROVENANCE_START
{
  "source_repository": "MariaDB/server",
  "source_url": "https://github.com/MariaDB/server",
  "source_version": "a31c18c2",
  "license": "GPL-2.0",
  "timestamp": "2026-12-30T18:30:20.935Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mariadb-server",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MariaDB/server](https://github.com/MariaDB/server) (Revision: `a31c18c2`).  
> **License**: GPL-2.0 | **Timestamp**: `2026-12-30T18:30:20.935Z`  
> **Learning ID**: `learn-github-mariadb-server`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `sql/sql_backup.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MariaDB/server. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a31c18c2`: MDEV-44575: Windows cmd.exe injection in BACKUP SERVER WITH. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `sql/sql_backup.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    /*
      /bin/sh: Enclosing characters in single quotes preserves the
      literal meaning of all the characters (except single quotes)
    */
    if (!strchr(command, '\'') && !strchr(command, '/'))
      goto with_valid;
    /*
      my_win_popen() will prepend "cmd.exe /c " to the invocation.
      According to cmd.exe /?, double quotes are preserved if there are
      no special characters between them.
    */
    const char *s{nullptr};
    constexpr const char forbidden[]= {
      '&', '<', '>', '(', ')', '@', '^', '|', /* cmd.exe special characters */
      '%', /* %ENVIRONMENT_VARIABLE% expansion cannot be suppressed */
      '"', /* quote */
      '/', '\\' /* path separators */
    };
    for (int c : forbidden)
      if ((s= strchr(command, c)))
        break;
    if (!s)
      goto with_valid;
    my_error(ER_WRONG_ARGUMENTS, MYF(0), "BACKUP SERVER WITH");
    return true;
 with_valid:
        add double double quotes around its first argument,
        so that any "white space" will be treated literally
      constexpr const char cmd_fmt[]= "\"\"mariadb-backup-%s\"\" %d";
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    if (false ||
        strchr(command, '\'') /* quote */ ||
        strchr(command, '"') /* quote */ ||
        strchr(command, '\\') /* special inside quotes */ ||
        strchr(command, '/') /* disallow path separator */)
    {
      my_error(ER_WRONG_ARGUMENTS, MYF(0), "BACKUP SERVER WITH");
      return true;
    }
        add double quotes around its first argument
      constexpr const char cmd_fmt[]= "\"mariadb-backup-%s\" %d";
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a31c18c2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T18:30:20.932Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798655420932",
    "title": "Windows cmd.exe injection in BACKUP SERVER WITH",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MariaDB/server",
    "source_uri": "https://github.com/MariaDB/server",
    "source_version": "HEAD",
    "content_hash": "6e0af038ae09ba53630fb2f01b5a0ae3968f6b1fef31cab6aa40d19ebf2f1a8f"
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
        "Harvested/verified timestamp recorded: 2026-12-30T18:30:20.932Z"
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
  "auth_token": "35c993ae95cee2591d77ddb23bc04bd3ac68b0f9608d9faca27d60f3430e4bee"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
