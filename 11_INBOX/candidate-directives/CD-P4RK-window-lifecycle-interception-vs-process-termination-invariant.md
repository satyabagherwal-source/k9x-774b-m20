# Candidate Directive: [CD-P4RK] Window Lifecycle Interception vs. Process Termination Invariant

<!-- PROVENANCE_START
{
  "source_repository": "laurent22/joplin",
  "source_url": "https://github.com/laurent22/joplin",
  "source_version": "f4f74e46",
  "license": "NOASSERTION",
  "timestamp": "2026-12-26T09:23:24.128Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-laurent22-joplin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22/joplin](https://github.com/laurent22/joplin) (Revision: `f4f74e46`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-26T09:23:24.128Z`  
> **Learning ID**: `learn-github-laurent22-joplin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
ipcMain.on('apply-update-now', () => {
  // BUG: autoUpdater.updateApp() internally triggers window.close().
  // The 'close' listener executes FIRST, cancels the event, hides the window,
  // and 'before-quit' is NEVER reached. The application hangs in background.
  this.updaterService.updateApp();
});
```

**VERIFICATION METHOD**:
Unit test the IPC handler mocking `updaterService.quitAndInstall()`: Assert that `willQuitApp` transitions to `true` synchronously *before* `quitAndInstall()` is invoked.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T09:23:24.128Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798277004128",
    "title": "Window Lifecycle Interception vs. Process Termination Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22/joplin",
    "source_uri": "https://github.com/laurent22/joplin",
    "source_version": "HEAD",
    "content_hash": "b259aaad7fcdccd8c95acd5f01a59161d0cc3d01fe43b910bd48bd2005ed59dd"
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
        "Harvested/verified timestamp recorded: 2026-12-26T09:23:24.128Z"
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
  "auth_token": "15b57576e78c70ea6f9cc6f2bc62c7fdac5e306cde2c4b9756286f7f6bf87af2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
