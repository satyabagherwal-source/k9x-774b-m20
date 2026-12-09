# Candidate Directive: [CD-S0RK] Reversible External Preference Synchronization Rule

<!-- PROVENANCE_START
{
  "source_repository": "alejandrobujan/tendedero",
  "source_url": "https://github.com/alejandrobujan/tendedero",
  "source_version": "9a8da34d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T08:15:15.680Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alejandrobujan-tendedero",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alejandrobujan/tendedero](https://github.com/alejandrobujan/tendedero) (Revision: `9a8da34d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T08:15:15.680Z`  
> **Learning ID**: `learn-github-alejandrobujan-tendedero`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
            return (currentValue as? String) == (targetValue as? String)
        case .booleanFlag:
            return (currentValue as? Bool) == (targetValue as? Bool)
        }
    }

    func apply(descriptors: [SettingDescriptor], targetFolder: URL, backupStoreKey: String) throws {
        let earlierBackups = defaults.dictionary(forKey: backupStoreKey) ?? [:]
        var newBackups: [String: Any] = [:]

        for desc in descriptors {
            let current = readExternal(desc.prefKey)
            let wasWrittenByUs = earlierBackups[desc.backupKey] != nil 
                ? holdsWhatWeWrote(current, type: desc.type, targetValue: targetFolder.path) 
                : (desc.type == .folder && current is String && isOurManagedPath(current as! String))

            if wasWrittenByUs {
                // Preserve the original pre-application user preference
                if let original = earlierBackups[desc.backupKey] {
                    newBackups[desc.backupKey] = original
                }
            } else if let current = current {
                // Key was altered externally or first launch; record current as real user preference
                newBackups[desc.backupKey] = current
            }
        }

        defaults.set(newBackups, forKey: backupStoreKey)

        // Write active values to external domain
        for desc in descriptors {
            switch desc.type {
            case .folder: writeExternal(desc.prefKey, targetFolder.path)
            case .file: writeExternal(desc.prefKey, "file")
            case .booleanFlag: writeExternal(desc.prefKey, false)
            }
        }
    }

    func restore(descriptors: [SettingDescriptor], backupStoreKey: String) {
        guard let saved = defaults.dictionary(forKey: backupStoreKey) else { return }
        for desc in descriptors {
            let current = readExternal(desc.prefKey)
            // INVARIANT: Only revert if the system setting STILL holds what we wrote.
            // If the user modified it externally while our app was running, leave it untouched.
            if holdsWhatWeWrote(current, type: desc.type, targetValue: nil) {
                writeExternal(desc.prefKey, saved[desc.backupKey])
            }
        }
        defaults.removeObject(forKey: backupStoreKey)
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Blind snapshotting and restoration.
func apply(destination: URL) {
    // Fails: overwrites backups with our own temporary paths if apply() is called twice!
    defaults.set(read("location"), forKey: "backup_location")
    write("location", destination.path)
}

func restore() {
    // Fails: blows away user changes made in System Preferences during session,
    // or writes app-internal paths if backup was corrupted.
    if let backup = defaults.string(forKey: "backup_location") {
        write("location", backup)
    }
}
```

**VERIFICATION METHOD**:
Implement an in-memory simulation test harness verifying:
1. When external setting `location` is modified outside the app while running, executing `restore()` preserves the external change (`require(f.values["location"] == "/ChangedOutside")`).
2. Subsequent invocations of `apply()` do not capture the app's internal scratch path into the backup dictionary.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:15:15.678Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804115678",
    "title": "Reversible External Preference Synchronization Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alejandrobujan/tendedero",
    "source_uri": "https://github.com/alejandrobujan/tendedero",
    "source_version": "HEAD",
    "content_hash": "e7834df92bf6a29439991252fa2edd1c8d362d257cf00955173afc40178f2dd7"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:15:15.678Z"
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
  "auth_token": "a30c7dcebbb509e1361a02f403ba2af93ab60fdd5a7c7872c0b102c645277e94"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
