# Candidate Directive: [CD-3CXT] File Watcher TOCTOU Quarantine Against Concurrent Sync Writes

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T12:03:24.913Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T12:03:24.913Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
File watchers ingesting external edits MUST re-verify entity locks and path registrations immediately before parsing content and committing database transactions. A write lock or status change arriving mid-read MUST instantly abort ingestion.

**WHY**:
External editing features decouple disk state from database state. Between the moment an OS file watcher detects a modification event (`onChange`) and the moment the worker reads the content from disk (`readFile`) and executes `unserializeForEdit`, a remote sync operation can pull a newly locked, encrypted, or conflicted version of that record into the local SQLite store. If the file watcher does not verify `is_locked` and registry ownership *both* before file read *and* after file read, it will overwrite the newly arrived remote cipher payload with stale plaintext from disk.

**WHEN TO APPLY**:
Any desktop or daemon service synchronizing local host file system files with an underlying database while receiving concurrent remote network sync events.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// packages/lib/services/ExternalEditWatcher.ts
public async handleFileChanged(filePath: string, id: string): Promise<void> {
    const note = await Note.load(id);
    if (!note) return;

    // Gate 1: Check lock status prior to expensive I/O
    if (note.is_locked) {
        this.logger().info(`ExternalEditWatcher: Dropping change to locked note: ${id}`);
        return;
    }

    let noteContent: string;
    try {
        noteContent = await shim.fsDriver().readFile(filePath, 'utf-8');
    } catch (error) {
        this.logger().error(`ExternalEditWatcher: Cannot read file: ${filePath}`, error);
        return;
    }

    // Gate 2: TOCTOU Verification.
    // While reading from disk, a sync thread might have locked the note or unregistered it.
    if (!this.noteFilePaths_.has(id)) {
        this.logger().warn(`ExternalEditWatcher: Watcher registration was revoked for note: ${id}`);
        return;
    }

    const reloadedNote = await Note.load(id);
    if (!reloadedNote || reloadedNote.is_locked) {
        this.logger().warn(`ExternalEditWatcher: Note became locked during read; discarding disk edit: ${id}`);
        return;
    }

    const updatedNote = await Note.unserializeForEdit(noteContent);
    await Note.save(updatedNote);
}
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:03:25.120Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027405120",
    "title": "File Watcher TOCTOU Quarantine Against Concurrent Sync Writes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4495dd89425fd88ff29492f449c222036848543825f346dc5ce2f56c417d9c7a"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:03:25.120Z"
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
  "auth_token": "0ef256efb52af1e525bd23582fb36c0eab691181f7cd76d982770e0db044fd9f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
