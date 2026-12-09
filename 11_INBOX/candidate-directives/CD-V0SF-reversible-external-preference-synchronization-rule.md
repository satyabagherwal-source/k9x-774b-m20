# Candidate Directive: [CD-V0SF] Reversible External Preference Synchronization Rule

<!-- PROVENANCE_START
{
  "source_repository": "alejandrobujan-tendedero-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:17:35.523Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-alejandrobujan-tendedero-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alejandrobujan-tendedero-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:17:35.523Z`  
> **Learning ID**: `LEARN-EVO-alejandrobujan-tendedero-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When an application modifies system-level shared preferences or external service configurations at runtime, it MUST capture the pre-existing state on a per-key basis, MUST NOT overwrite external modifications made while the app was running upon rollback, and MUST NEVER allow its own application-internal paths or fallback defaults to be permanently saved as user preferences.

**WHY**:
If the utility crashes, is terminated via `SIGKILL`, or if the user adjusts settings via native system interfaces (e.g., using macOS Cmd+Shift+5 Options or running `defaults write`), blindly restoring cached startup settings will overwrite user intent. Conversely, failing to verify whether a preference key holds the utility's value before saving causes application-private paths to become permanent system defaults.

**WHEN TO APPLY**:
Any application mutating shared system preferences, registry keys, `sysctl` knobs, network proxies, or external configuration files (e.g., modifying `com.apple.screencapture`, OS-level DNS, Git global config, or shell profiles).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
final class ExternalPreferencesSynchronizer {
    enum WrittenType { case folder, file, booleanFlag }
    struct SettingDescriptor {
        let prefKey: String
        let backupKey: String
        let type: WrittenType
    }

    private let defaults: UserDefaults
    private let readExternal: (String) -> Any?
    private let writeExternal: (String, Any?) -> Void
    private let managedPrefixes: [String]

    init(defaults: UserDefaults,
         managedPrefixes: [String],
         read: @escaping (String) -> Any?,
         write: @escaping (String, Any?) -> Void) {
        self.defaults = defaults
        self.managedPrefixes = managedPrefixes
        self.readExternal = read
        self.writeExternal = write
    }

    private func isOurManagedPath(_ path: String) -> Bool {
        let stdPath = URL(fileURLWithPath: (path as NSString).expandingTildeInPath).standardizedFileURL.path
        return managedPrefixes.contains { stdPath.hasPrefix($0) }
    }

    func holdsWhatWeWrote(_ currentValue: Any?, type: WrittenType, targetValue: Any?) -> Bool {
        switch type {
        case .folder:
            guard let path = currentValue as? String else { return false }
            if isOurManagedPath(path) { return true }
            guard let target = targetValue as? String else { return false }
            let stdCurrent = URL(fileURLWithPath: (path as NSString).expandingTildeInPath).standardizedFileURL.path
            let stdTarget = URL(fileURLWithPath: (target as NSString).expandingTildeInPath).standardizedFileURL.path
            return stdCurrent == stdTarget
        case .file:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:35.677Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804255677",
    "title": "Reversible External Preference Synchronization Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alejandrobujan-tendedero-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "11c09c2025722473eae27e589aa85eb981a0db26081efcc5d459440d34b38391"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:35.677Z"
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
  "auth_token": "b0641d51d3d51efad670dc6385e1e511d856a8fb6502bb23e80d744d73958f35"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
