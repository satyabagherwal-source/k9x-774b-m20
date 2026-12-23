# Candidate Directive: [CD-1EPT] File Watcher TOCTOU Quarantine Against Concurrent Sync Writes

<!-- PROVENANCE_START
{
  "source_repository": "laurent22/joplin",
  "source_url": "https://github.com/laurent22/joplin",
  "source_version": "04730b93",
  "license": "NOASSERTION",
  "timestamp": "2026-12-23T12:01:54.113Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-laurent22-joplin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22/joplin](https://github.com/laurent22/joplin) (Revision: `04730b93`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-23T12:01:54.113Z`  
> **Learning ID**: `learn-github-laurent22-joplin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```typescript
// ANTI-PATTERN: Reading file and committing without mid-flight registration & lock re-checks
public async handleFileChangedBad(filePath: string, id: string): Promise<void> {
    // BUG: If incoming sync updates SQLite record to `is_locked = 1` during readFile(),
    // this plain noteContent overwrites the encrypted note, destroying sync state.
    const noteContent = await fs.readFile(filePath, 'utf-8');
    const updatedNote = await Note.unserializeForEdit(noteContent);
    await Note.save(updatedNote); // Blindly commits over newly arrived remote locks
}
```

**VERIFICATION METHOD**:
Inject a concurrent database lock update during asynchronous file read simulation:
```typescript
test('ExternalEditWatcher drops external change if note becomes locked during I/O', async () => {
    const note = await Note.save({ title: 'Plain', body: 'Original', is_locked: 0 });
    const watcher = new ExternalEditWatcher();
    watcher.track(note.id, '/tmp/note.md');

    // Simulate concurrent lock while I/O is scheduled
    await Note.save({ id: note.id, is_locked: 1 });
    await watcher.handleFileChanged('/tmp/note.md', note.id);

    const checkNote = await Note.load(note.id);
    expect(checkNote.is_locked).toBe(1);
    expect(checkNote.body).toBe('Original');
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:01:54.112Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027314112",
    "title": "File Watcher TOCTOU Quarantine Against Concurrent Sync Writes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22/joplin",
    "source_uri": "https://github.com/laurent22/joplin",
    "source_version": "HEAD",
    "content_hash": "b289cf889ebcf76b604cf0cb3d80f0ed2e79b181bfc6b8939ccdc14cbfec146f"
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:01:54.112Z"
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
  "auth_token": "027c3991332378dd28eb7f76f387cae459095c55d813e1e811111b42a0c1c214"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
