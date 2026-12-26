# Candidate Directive: [CD-SWZX] Window Lifecycle Interception vs. Process Termination Invariant

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T09:26:20.468Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T09:26:20.468Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In desktop client frameworks (Electron), whenever an automatic update, silent updater, or secondary process triggers an immediate application restart/quit (`quitAndInstall()`), the application state controller **MUST** explicitly set an uninterceptable shutdown flag (e.g., `this.willQuitApp = true`) **prior** to invoking the updater API.

**WHY**:
Electron apps typically intercept the `BrowserWindow` `'close'` event to implement "minimize to tray on close" or "hide window on macOS". Third-party update libraries (e.g., `electron-updater`'s `autoUpdater.quitAndInstall()`) close all open browser windows *before* the main process emits the `'before-quit'` or `'will-quit'` events. If the window `close` event listener intercepts the closure and calls `event.preventDefault()` to hide the window, the window is never destroyed, the updater process stalls indefinitely, and the app remains running as an invisible zombie process.

**WHEN TO APPLY**:
In any Electron application that combines system tray support / macOS hide-on-close behavior with programmatic updater-initiated restarts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export class DesktopAppManager {
  private willQuitApp: boolean = false;
  private mainWindow: BrowserWindow | null = null;
  private updaterService: AutoUpdaterService;

  public initializeLifecycleListeners() {
    app.on('before-quit', () => {
      this.willQuitApp = true;
    });

    this.mainWindow.on('close', (event: Event) => {
      // INVARIANT: If the app is flagged to quit, do not intercept window closure!
      if (this.willQuitApp) {
        return;
      }

      // Intercept regular user close clicks to hide to tray
      event.preventDefault();
      if (process.platform === 'darwin') {
        app.hide();
      } else {
        this.mainWindow.hide();
      }
    });

    ipcMain.on('apply-update-now', () => {
      // MANDATORY: quitAndInstall() closes windows before emitting before-quit.
      // Must set the flag prior to invocation.
      this.willQuitApp = true;
      this.updaterService.quitAndInstall();
    });
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Relying strictly on 'before-quit' to unhook window close interception

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T09:26:20.684Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798277180684",
    "title": "Window Lifecycle Interception vs. Process Termination Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c3d3725114038a068ebafdb24e9c0ca5921be665589c0d0ad70822362dfb4614"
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
        "Harvested/verified timestamp recorded: 2026-12-26T09:26:20.684Z"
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
  "auth_token": "b9d01304b088baf0fc2f297289bf8a4d6ff8e95fc1117c47700f85cacf405190"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
