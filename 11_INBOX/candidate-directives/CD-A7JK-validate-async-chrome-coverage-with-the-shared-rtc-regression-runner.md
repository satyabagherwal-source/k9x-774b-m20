# Candidate Directive: [CD-A7JK] Validate async Chrome coverage with the shared rtc regression runner

<!-- PROVENANCE_START
{
  "source_repository": "webrtc-rs/webrtc",
  "source_url": "https://github.com/webrtc-rs/webrtc",
  "source_version": "c4485214",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T00:41:13.904Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-webrtc-rs-webrtc",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrtc-rs/webrtc](https://github.com/webrtc-rs/webrtc) (Revision: `c4485214`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T00:41:13.904Z`  
> **Learning ID**: `learn-github-webrtc-rs-webrtc`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/cargo.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in webrtc-rs/webrtc. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f1818e23`: Validate async Chrome coverage with the shared rtc regression runner. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/cargo.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    timeout-minutes: 70
      - uses: actions/checkout@v4
      - uses: ./rtc/.github/actions/chrome
          lane: api
          selection: --api
    timeout-minutes: 60
      max-parallel: 4
      - uses: actions/checkout@v4
      - uses: ./rtc/.github/actions/chrome
        with:
          lane: ${{ matrix.group }}
          selection: --run ${{ matrix.group }}

  chrome_coverage:
    name: Chrome coverage
    if: always()
    needs: [headless_chrome_integration, headless_chrome_examples]
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - name: Check inventory failure controls
        run: python3 -B rtc/tests-chrome/test_chrome_suite.py
      - uses: actions/download-artifact@v4
          pattern: chrome-evidence-*
          merge-multiple: true
          path: evidence
      - name: Require every scenario at this revision
        run: python3 tests-chrome/examples/inventory.py --aggregate evidence
      - name: Require all Chrome jobs
        if: always()
        env:
          EXAMPLES: ${{ needs.headless_chrome_examples.result }}
          API: ${{ needs.headless_chrome_integr
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    timeout-minutes: 30
      - uses: actions/checkout@v3
      - name: Record versions
        run: |
          echo "webrtc $(git rev-parse HEAD), rtc $(git -C rtc rev-parse HEAD)"
          google-chrome --version
      - name: Verify Chrome test inventory
        shell: bash
        run: |
          test -s tests-chrome/cases.txt
          cargo test -p webrtc --test chrome_integration -- --ignored --list |
            sed -n 's/: test$//p' | LC_ALL=C sort > "$RUNNER_TEMP/discovered.txt"
          diff -u tests-chrome/cases.txt "$RUNNER_TEMP/discovered.txt"
      - name: Run all Chrome cases
        shell: bash
        run: |
          set -o pipefail
          cargo test -p webrtc --test chrome_integration -- --ignored --nocapture --test-threads=1 \
            2>&1 | tee "$RUNNER_TEMP/chrome.log"
          grep -F "test result: ok. $(wc -l < tests-chrome/cases.txt) passed;" "$RUNNER_TEMP/chrome.log"
      - uses: actions/upload-artifact@v4
        if: failure()
          name: chrome-integration-log
          path: ${{ runner.temp }}/chrome.log
          if-no-files-found: ignore
  # The example binaries with headless Chrome as the peer. Default runtime and crypto provider
  
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f1818e23` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T00:41:13.902Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797900073902",
    "title": "Validate async Chrome coverage with the shared rtc regression runner",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrtc-rs/webrtc",
    "source_uri": "https://github.com/webrtc-rs/webrtc",
    "source_version": "HEAD",
    "content_hash": "4767dd1e94da2e4c080bfece2a14db10d00a218ea62c73fc1d841a63bb24695c"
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
        "Harvested/verified timestamp recorded: 2026-12-22T00:41:13.902Z"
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
  "auth_token": "a9cd1de9bc65d53f045f8ec9c73eadb2259595532732b67766607138949b66ee"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
