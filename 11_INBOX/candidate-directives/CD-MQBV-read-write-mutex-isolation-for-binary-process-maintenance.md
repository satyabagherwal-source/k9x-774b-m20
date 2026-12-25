# Candidate Directive: [CD-MQBV] Read/Write Mutex Isolation for Binary Process Maintenance

<!-- PROVENANCE_START
{
  "source_repository": "flyhero-antumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:29:50.733Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flyhero-antumi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flyhero-antumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:29:50.733Z`  
> **Learning ID**: `LEARN-EVO-flyhero-antumi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an application coordinates multiple concurrent interactive consumers of a system CLI tool while supporting automated in-place upgrades or package installations, the CLI harness **MUST** enforce a Reader-Writer lock (Multiple Readers, Single Writer): all runtime commands **MUST** acquire a read permit tied to the CLI's canonical ownership root, and all upgrade/install routines **MUST** exclusively acquire maintenance ownership, actively blocking all readers and verifying that zero active persistent pipe/PTY sessions remain active before initiating binary modification.

**WHY**:
Running an upgrade command (e.g., `npm install -g @agent/cli` or `brew upgrade`) while an active conversation session holds a file lock or an open memory pipe to the CLI binary triggers binary corruption, segmentation faults on Unix (`ETXTBSY`), and file access violations on Windows (`ERROR_SHARING_VIOLATION`). Without an explicit ownership mapping, multi-agent systems where multiple virtual agents share a single underlying CLI tool will collide during updates.

**WHEN TO APPLY**:
Subsystems performing runtime upgrades, hot-patching, or extension installations on CLI binaries that may simultaneously be running inference or interactive user tasks.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Pattern verified in packages/core/src/agent-cli-access.ts and agent-cli-maintenance.ts
export class AgentCliAccess {
  private readonly readers = new Map<string, number>()
  private readonly maintenance = new Set<string>()

  blocked(ownerKey: string): boolean {
    return this.maintenance.has(ownerKey)
  }

  async use<T>(ownerKey: string, run: () => Promise<T>): Promise<T> {
    if (this.blocked(ownerKey)) {
      throw new Error('agent-cli-maintenance-running')
    }
    const current = this.readers.get(ownerKey) ?? 0
    this.readers.set(ownerKey, current + 1)
    try {
      return await run()
    } finally {
      const remaining = (this.readers.get(ownerKey) ?? 1) - 1
      if (remaining <= 0) {
        this.readers.delete(ownerKey)
      } else {
        this.readers.set(ownerKey, remaining)
      }
    }
  }

  reserve(ownerKey: string): () => void {
    if (this.maintenance.size > 0) {
      throw new Error('agent-cli-maintenance-running')
    }
    if ((this.readers.get(ownerKey) ?? 0) > 0) {
      throw new Error('agent-cli-active')
    }
    this.maintenance.add(ownerKey)
    return () => {
      this.maintenance.delete(ownerKey)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:50.922Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194590922",
    "title": "Read/Write Mutex Isolation for Binary Process Maintenance",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flyhero-antumi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8be5927c3ca4c1745dc6b982b2aad0a51aa24fb7282f60cdf9c36c4414f6d700"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:50.922Z"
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
  "auth_token": "feda85cd5c8bafb2f087d8d36816aaa4273e5ffb3ff32c958cef7a12bf1836d1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
