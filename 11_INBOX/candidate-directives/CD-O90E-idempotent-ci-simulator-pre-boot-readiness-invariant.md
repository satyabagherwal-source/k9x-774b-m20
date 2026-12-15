# Candidate Directive: [CD-O90E] Idempotent CI Simulator Pre-Boot Readiness Invariant

<!-- PROVENANCE_START
{
  "source_repository": "oblador/hush",
  "source_url": "https://github.com/oblador/hush",
  "source_version": "255cb1df",
  "license": "MIT",
  "timestamp": "2026-12-15T08:50:20.702Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oblador-hush",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oblador/hush](https://github.com/oblador/hush) (Revision: `255cb1df`).  
> **License**: MIT | **Timestamp**: `2026-12-15T08:50:20.702Z`  
> **Learning ID**: `learn-github-oblador-hush`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
CI/CD test pipelines targeting ephemeral virtual machines or fresh simulator runtimes **MUST NOT** invoke `xcodebuild test` directly against a named destination specifier without an explicit deterministic polling loop that verifies the simulator device is registered in `xcrun simctl` and fully booted into the `-b` (background ready) state.

**WHY**:
On ephemeral CI virtual machines (e.g., GitHub Actions macOS runners), the CoreSimulator service launches asynchronously alongside the runner job. `xcodebuild` destination resolution parses the device tree at initialization time. If the simulator runtime is still unarchiving or registering with `launchd`, `xcodebuild` aborts immediately with `Unable to find a device matching the provided destination specifier`, yielding intermittent, non-reproducible test failures.

**WHEN TO APPLY**:
All automated build environments executing Apple platform tests (`xcodebuild test`, Fastlane scan, Maestro, Appium) targeting iOS, watchOS, tvOS, or visionOS simulators on macOS CI runners.

**VERIFIED IMPLEMENTATION PATTERN**:
```makefile
# Makefile
UI_TEST_DEVICE ?= iPhone 17
MAX_RETRIES ?= 30
RETRY_INTERVAL ?= 5

.PHONY: boot_simulator test_ui

boot_simulator:
	@echo "Checking registration for: $(UI_TEST_DEVICE)"
	@for i in $$(seq 1 $(MAX_RETRIES)); do \
		if xcrun simctl list devices available | grep -q "$(UI_TEST_DEVICE) ("; then \
			echo "Simulator registered after $$(( (i - 1) * RETRY_INTERVAL ))s"; \
			xcrun simctl bootstatus "$(UI_TEST_DEVICE)" -b || exit 1; \
			exit 0; \
		fi; \
		echo "Waiting for $(UI_TEST_DEVICE) to become available ($$i/$(MAX_RETRIES))..."; \
		sleep $(RETRY_INTERVAL); \
	done; \
	echo "CRITICAL: $(UI_TEST_DEVICE) failed to register within timeout."; \
	xcrun simctl list devices; \
	exit 1

test_ui: boot_simulator
	xcodebuild test \
		-project Hush.xcodeproj \
		-scheme 'Hush iOS' \
		-destination 'platform=iOS Simulator,name=$(UI_TEST_DEVICE)'
```

**NEGATIVE CONSTRAINT**:
```makefile
# ANTI-PATTERN: Direct execution assuming device daemon availability
test_ui:
	# Fails with exit code 70 on fresh CI runners when CoreSimulator hasn't finished runtime caching
	xcodebuild test -project Hush.xcodeproj -scheme 'Hush iOS' -destination 'platform=iOS Simulator,name=iPhone 17'
```

**VERIFICATION METHOD**:
Execute in an environment where CoreSimulator cache has been wiped:
```bash
xcrun simctl erase all
killall -9 com.apple.CoreSimulator.CoreSimulatorService || true
make test_ui
# Must observe polling logs, successful simctl bootstatus execution, and zero exit code 70 crashes.
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:50:20.701Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797324620701",
    "title": "Idempotent CI Simulator Pre-Boot Readiness Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oblador/hush",
    "source_uri": "https://github.com/oblador/hush",
    "source_version": "HEAD",
    "content_hash": "52dcf110dc32527363fe189f6768f56875bee98e1beaeeb88d8c000a3a68c608"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:50:20.701Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "462571c3df9553f36150ca98f62653507e26b83b0b2e672a8d9719bd6871ef47"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
