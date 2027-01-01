# Candidate Directive: [CD-WQVT] Subprocess Binary Pre-Flight & Shim Interception Rule

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel/PureMac",
  "source_url": "https://github.com/momenbasel/PureMac",
  "source_version": "fb8fbc4e",
  "license": "MIT",
  "timestamp": "2027-01-01T08:15:21.881Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-momenbasel-puremac",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel/PureMac](https://github.com/momenbasel/PureMac) (Revision: `fb8fbc4e`).  
> **License**: MIT | **Timestamp**: `2027-01-01T08:15:21.881Z`  
> **Learning ID**: `learn-github-momenbasel-puremac`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Before invoking command-line tools that act as dynamic system shims (such as `/usr/bin/xcrun`), the calling process MUST explicitly verify developer tool availability via `xcode-select -p` (or checking receipt states). A program MUST NOT execute `/usr/bin/xcrun` directly without an availability pre-flight.

**WHY**:
`/usr/bin/xcrun` is an OS-level trampoline shim present on all default macOS installations even when Xcode and the Command Line Tools are absent. When invoked without developer directories configured, `/usr/bin/xcrun` intercepts execution, spawns an out-of-process GUI dialog via `CoreServices` prompting the user to install developer tools, blocks standard streams, and halts headless automation or CLI processes indefinitely.

**WHEN TO APPLY**:
Any automated agent, backend runner, CLI executable, or GUI utility dynamically checking developer environments (`simctl`, `clang`, `git`, `swift`, `lipo`) on Darwin systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Foundation

public enum ToolShimPreflight {
    private static let xcodeSelectPath = "/usr/bin/xcode-select"

    /// Checks if a valid Developer Directory exists before invoking xcrun shim
    public static func isDeveloperEnvironmentConfigured() -> Bool {
        let task = Process()
        task.executableURL = URL(fileURLWithPath: xcodeSelectPath)
        task.arguments = ["-p"]
        task.standardOutput = Pipe()
        task.standardError = Pipe()

        do {
            try task.run()
            task.waitUntilExit()
            return task.terminationStatus == 0
        } catch {
            return false
        }
    }

    public static func safeXcrunExec(arguments: [String]) -> (status: Int32, stdout: String, stderr: String)? {
        guard isDeveloperEnvironmentConfigured() else {
            // Abort early without triggering the system prompt dialog
            return nil
        }

        let task = Process()
        task.executableURL = URL(fileURLWithPath: "/usr/bin/xcrun")
        task.arguments = arguments
        let outPipe = Pipe()
        let errPipe = Pipe()
        task.standardOutput = outPipe
        task.standardError = errPipe

        do {
            try task.run()
            let outData = outPipe.fileHandleForReading.readDataToEndOfFile()
            let errData = errPipe.fileHandleForReading.readDataToEndOfFile()
            task.waitUntilExit()
            return (
                task.terminationStatus,
                String(data: outData, encoding: .utf8) ?? "",
                String(data: errData, encoding: .utf8) ?? ""
            )
        } catch {
            return (-1, "", error.localizedDescription)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// CRITICAL DEFECT: Calling xcrun blindly triggers OS alert dialog when CLT is missing.
// This freezes headless execution loops or pops unwanted modal dialogs on user machines.
func listSimulatorsUnsafe() -> String {
    let task = Process()
    task.executableURL = URL(fileURLWithPath: "/usr/bin/xcrun")
    task.arguments = ["simctl", "list"]
    try? task.run() // TRIGGERS INSTALLATION DIALOG
    task.waitUntilExit()
    return ""
}
```

**VERIFICATION METHOD**:
Execute an integration test with an invalid developer path or mock `xcode-select` returning non-zero, ensuring `xcrun` is never spawned.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:15:21.881Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791321881",
    "title": "Subprocess Binary Pre-Flight & Shim Interception Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "momenbasel/PureMac",
    "source_uri": "https://github.com/momenbasel/PureMac",
    "source_version": "HEAD",
    "content_hash": "0ad9485aa440ef4eb786ac697307874c9ab915499a38cacd2c6a0746a49c8d1c"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:15:21.881Z"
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
  "auth_token": "3173225fc26a570fe0bfe98beb8b621a78ec080b801cfe492cb04929005f68aa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
