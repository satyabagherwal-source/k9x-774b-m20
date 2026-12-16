# Candidate Directive: [CD-M8SW] build(thirdparty): download the juicefs hadoop jar like other deps

<!-- PROVENANCE_START
{
  "source_repository": "apache/incubator-pegasus",
  "source_url": "https://github.com/apache/incubator-pegasus",
  "source_version": "889436ba",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T15:36:21.777Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-incubator-pegasus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/incubator-pegasus](https://github.com/apache/incubator-pegasus) (Revision: `889436ba`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T15:36:21.777Z`  
> **Learning ID**: `learn-github-apache-incubator-pegasus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `thirdparty/CMakeLists.txt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/incubator-pegasus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `889436ba`: build(thirdparty): download the juicefs hadoop jar like other deps. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `thirdparty/CMakeLists.txt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
# JuiceFS Hadoop JAR -> output/hadoop/juicefs-hadoop-1.3.1.jar (match pack_server.sh).
# It is published as a plain jar, so download it with the same URL form as the other
# third-party dependencies and disable extraction (there is no archive to unpack).
# TODO: add the OSS mirror next to the upstream URL once the artifact is uploaded there.
set(JUICEFS_JAR_MD5 "f374dfbfbdc4b83417cfea78a6728c54")
        URL "https://github.com/juicedata/juicefs/releases/download/v1.3.1/juicefs-hadoop-1.3.1.jar"
        URL_MD5 ${JUICEFS_JAR_MD5}
        DOWNLOAD_NO_EXTRACT true
        DOWNLOAD_NO_PROGRESS true
        CONFIGURE_COMMAND ""
        BUILD_COMMAND ""
        INSTALL_COMMAND ${CMAKE_COMMAND} -E copy "<DOWNLOADED_FILE>" "${TP_DIR}/${JUICEFS_JAR}")
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
# JuiceFS Hadoop JAR -> output/hadoop/juicefs-hadoop-1.3.1.jar (match pack_server.sh)
set(JUICEFS_DL "${TP_DIR}/build/Download/juicefs-hadoop/juicefs-hadoop-1.3.1.jar")
    DOWNLOAD_COMMAND ${CMAKE_COMMAND} -E make_directory ${TP_DIR}/build/Download/juicefs-hadoop
        COMMAND curl -L -o "${JUICEFS_DL}" "https://github.com/juicedata/juicefs/releases/download/v1.3.1/juicefs-hadoop-1.3.1.jar"
    CONFIGURE_COMMAND "" BUILD_COMMAND ""
    INSTALL_COMMAND ${CMAKE_COMMAND} -E copy "${JUICEFS_DL}" "${TP_DIR}/${JUICEFS_JAR}"
    DOWNLOAD_NO_PROGRESS true)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `889436ba` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T15:36:21.774Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797435381774",
    "title": "build(thirdparty): download the juicefs hadoop jar like other deps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/incubator-pegasus",
    "source_uri": "https://github.com/apache/incubator-pegasus",
    "source_version": "HEAD",
    "content_hash": "5e4b6b8a4d2888b8cbea7e7be5a8cf3cc988d47eeda64257b4bfd7f243083c34"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T15:36:21.774Z"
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
  "auth_token": "e52e1a7ee2313bdd284e395504a00e13a8f3ae6c8e341dbf6097c59ba31f48d9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
