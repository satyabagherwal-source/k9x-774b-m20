# Candidate Directive: [CD-WBU9] [#39234] YSQL: ConnMgr - Make auth_msg_timeout and alter_guc_stale_backend_ttl_m

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte-yugabyte-db-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T15:57:33.818Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yugabyte-yugabyte-db-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte-yugabyte-db-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T15:57:33.818Z`  
> **Learning ID**: `LEARN-EVO-yugabyte-yugabyte-db-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `java/yb-ysql-conn-mgr/src/test/java/org/yb/ysqlconnmgr/TestClientAuthTimeout.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9d6a1087`: [#39234] YSQL: ConnMgr - Make auth_msg_timeout and alter_guc_stale_backend_ttl_ms flags runtime. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `java/yb-ysql-conn-mgr/src/test/java/org/yb/ysqlconnmgr/TestClientAuthTimeout.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
  // Logs in with a client that waits 2.5 s before answering the password request. That fails
  // with the 2 s timeout. After ysql_conn_mgr_auth_msg_timeout is raised to 10 s at runtime,
  // the same login succeeds. After it is lowered back to 2 s, it fails again.
  @Test
  public void testClientAuthTimeoutRuntimeChange() throws Exception {
    assertLoginFails();

    setAuthMsgTimeout(10000);
    try (Connection connection = delayedLoginBuilder().connect(delayedLoginProps())) {
      LOG.info("Logged in after raising ysql_conn_mgr_auth_msg_timeout");
    }

    setAuthMsgTimeout(AUTH_MSG_TIMEOUT);
    assertLoginFails();
  }

  private void setAuthMsgTimeout(int timeoutMs) throws Exception {
    ConnMgrLogTailer tailer = ConnMgrLogTailer.create(miniCluster, 0);
    setServerFlagOnAll("ysql_conn_mgr_auth_msg_timeout", String.valueOf(timeoutMs));
    assertNotNull("Expected odyssey to reload its config",
        tailer.waitForLogRegex("reconfigure rules", 10, TimeUnit.SECONDS));
  }

  private Properties delayedLoginProps() {
    Properties props = new Properties();
    props.setProperty("socketTimeout", String.valueOf(socketTimeout));
    props.setProperty("socketFactory", "org.
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T15:57:34.060Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798127854059",
    "title": "[#39234] YSQL: ConnMgr - Make auth_msg_timeout and alter_guc_stale_backend_ttl_m",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yugabyte-yugabyte-db-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fc27eae383ebb326191869b1893582c5d7fc88f9c79d31e9a9f3ab1fd20eeb0b"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-24T15:57:34.060Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "a43ecdfcef7ed97c1ee44b4df92323243752949d2b4111a55d5a78a76e616339"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
