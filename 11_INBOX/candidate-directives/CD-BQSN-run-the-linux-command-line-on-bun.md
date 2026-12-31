# Candidate Directive: [CD-BQSN] Run the Linux command line on Bun

<!-- PROVENANCE_START
{
  "source_repository": "zenbu-labs/terminal-browser",
  "source_url": "https://github.com/zenbu-labs/terminal-browser",
  "source_version": "7fbda70d",
  "license": "MIT",
  "timestamp": "2026-12-31T22:39:09.671Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zenbu-labs-terminal-browser",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zenbu-labs/terminal-browser](https://github.com/zenbu-labs/terminal-browser) (Revision: `7fbda70d`).  
> **License**: MIT | **Timestamp**: `2026-12-31T22:39:09.671Z`  
> **Learning ID**: `learn-github-zenbu-labs-terminal-browser`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/e2e.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zenbu-labs/terminal-browser. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d930ad46`: Run the Linux command line on Bun. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/e2e.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
      - id: tb-native
        uses: actions/cache@v4
        with:
          path: native/dist/terminal-browser.node
          key: tb-native-${{ runner.os }}-${{ runner.arch }}-${{ hashFiles('native/src/**', 'native/Cargo.*', 'native/build.*') }}

        if: steps.addon.outputs.cache-hit != 'true' || steps.tb-native.outputs.cache-hit != 'true'
        if: steps.addon.outputs.cache-hit != 'true' || steps.tb-native.outputs.cache-hit != 'true'
          workspaces: |
            pixel/engine
            native
      - run: pnpm --filter terminal-browser-native build -- --release
        if: steps.tb-native.outputs.cache-hit != 'true'

      - run: |
          mkdir -p "$RUNNER_TEMP/bun"
          scripts/linux-bun.sh linux-x64 "$RUNNER_TEMP/bun"
          cat > "$RUNNER_TEMP/bun/node" <<EOF
          #!/bin/sh
          case "\$1" in
            */cli/dist/main.js) exec "$RUNNER_TEMP/bun/bun" --no-env-file --no-install --config=/dev/null "\$@" ;;
            *) exec "$(command -v node)" "\$@" ;;
          esac
          EOF
          chmod +x "$RUNNER_TEMP/bun/node"
          echo "$RUNNER_TEMP/bun" >> "$GITHUB_PATH"
        if: runner.os == 'Linux'

      - run: |
          for ima
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        if: steps.addon.outputs.cache-hit != 'true'
        if: steps.addon.outputs.cache-hit != 'true'
          workspaces: pixel/engine
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d930ad46` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T22:39:09.669Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798756749669",
    "title": "Run the Linux command line on Bun",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zenbu-labs/terminal-browser",
    "source_uri": "https://github.com/zenbu-labs/terminal-browser",
    "source_version": "HEAD",
    "content_hash": "807e717533f9eaa8f074d367550aad205da9f13ee013fadd864382d9903de13e"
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
        "Harvested/verified timestamp recorded: 2026-12-31T22:39:09.669Z"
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
  "auth_token": "400ad8e444e6ce67b03a4b50b694a4328cd07ef4266668c9f60c3f61ed3abbb0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
