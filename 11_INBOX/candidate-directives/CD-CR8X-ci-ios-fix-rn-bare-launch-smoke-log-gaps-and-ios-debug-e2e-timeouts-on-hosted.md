# Candidate Directive: [CD-CR8X] ci(ios): fix rn-bare launch smoke log gaps and iOS debug e2e timeouts on hosted

<!-- PROVENANCE_START
{
  "source_repository": "invertase/react-native-firebase",
  "source_url": "https://github.com/invertase/react-native-firebase",
  "source_version": "db84c9a7",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T16:55:16.209Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-invertase-react-native-firebase",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase/react-native-firebase](https://github.com/invertase/react-native-firebase) (Revision: `db84c9a7`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T16:55:16.209Z`  
> **Learning ID**: `learn-github-invertase-react-native-firebase`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/scripts/lib/rn-bare-probe-launch-assertions.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in invertase/react-native-firebase. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `109ff195`: ci(ios): fix rn-bare launch smoke log gaps and iOS debug e2e timeouts on hosted runners. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/scripts/lib/rn-bare-probe-launch-assertions.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
#   - the app recorded the probe-owned RNFB_PROBE_CONFIGURE_OK breadcrumb right
#     after RNFBFirebaseAppClient.configure() under RNFB_DYNAMIC_FIREBASE_PROBE.
#     That is the primary configure proof. The app writes it to its smoke report
#     file (the unified log does not always keep the NSLog copy), and the app log
#     is checked as a fallback.
# rnfb_probe_launch_dump_configure_diagnostics <app-log> [app-report]
  local app_report="${2:-}"

  if [[ -n "$app_report" ]]; then
    if [[ -f "$app_report" ]]; then
      log "  app report ${app_report}: $(tr '\n' '|' <"$app_report")"
    else
      log "  app report ${app_report}: missing"
    fi
  fi
# rnfb_probe_launch_assert_configure_logged <app-log> [app-report]
# Primary: hard-assert RNFB_PROBE_CONFIGURE_OK (probe-owned, written after
# configure) in the app report file, or in the app log as a fallback.
  local app_report="${2:-}"
  if [[ -n "$app_report" ]] && grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB" "$app_report" 2>/dev/null; then
    breadcrumb_ok=1
    log "probe configure breadcrumb observed in the app report: ${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}"
  elif grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUM
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
#   - the app logged the probe-owned RNFB_PROBE_CONFIGURE_OK breadcrumb (NSLog
#     right after RNFBFirebaseAppClient.configure() under
#     RNFB_DYNAMIC_FIREBASE_PROBE). That is the primary configure proof: default
#     log level, no GUL/FIR debug mode required.
# rnfb_probe_launch_dump_configure_diagnostics <app-log>
# rnfb_probe_launch_assert_configure_logged <app-log>
# Primary: hard-assert RNFB_PROBE_CONFIGURE_OK (probe-owned NSLog after configure).
  if grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB" "$app_log"; then
    log "probe configure breadcrumb observed: ${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}"
    rnfb_probe_launch_dump_configure_diagnostics "$app_log"
  log "configure breadcrumb miss — log diagnostics for ${app_log}:"
  rnfb_probe_launch_dump_configure_diagnostics "$app_log"
  fail "probe configure breadcrumb '${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}' missing in ${app_log}. RNFBFirebaseAppClient.configure() did not run (or NSLog was not captured); see diagnostics above and uploaded artifact."
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `109ff195` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T16:55:16.207Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796835316207",
    "title": "ci(ios): fix rn-bare launch smoke log gaps and iOS debug e2e timeouts on hosted",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "invertase/react-native-firebase",
    "source_uri": "https://github.com/invertase/react-native-firebase",
    "source_version": "HEAD",
    "content_hash": "c75bfd7288033f93a71687f78a7d19dbefbd8aac7fd5162a155fab3872e4a584"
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
        "Harvested/verified timestamp recorded: 2026-12-09T16:55:16.207Z"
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
  "auth_token": "4d683c64bb6357d26ee4679f1d1dee775a704888012fb1a892bc52bc46eb09c7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
