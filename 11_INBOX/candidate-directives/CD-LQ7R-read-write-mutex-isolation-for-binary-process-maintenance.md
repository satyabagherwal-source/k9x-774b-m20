# Candidate Directive: [CD-LQ7R] Read/Write Mutex Isolation for Binary Process Maintenance

<!-- PROVENANCE_START
{
  "source_repository": "flyhero/antumi",
  "source_url": "https://github.com/flyhero/antumi",
  "source_version": "0ab9981c",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-25T10:29:04.119Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-flyhero-antumi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flyhero/antumi](https://github.com/flyhero/antumi) (Revision: `0ab9981c`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-25T10:29:04.119Z`  
> **Learning ID**: `learn-github-flyhero-antumi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Running CLI updates concurrently with runtime usage
async function badUpgradeCli(tool: string) {
  // Directly executing update without checking if any session is actively using the CLI
  exec(`npm install -g ${tool}@latest`)
}
```

**VERIFICATION METHOD**:
Initiate a long-running execution inside `agentCliAccess.use(key, () => delay(1000))`. Concurrently invoke `agentCliAccess.reserve(key)`. Ensure `reserve` throws `agent-cli-active`. Verify that subsequent `use` attempts throw `agent-cli-maintenance-running` while maintenance is reserved.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:04.118Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194544118",
    "title": "Read/Write Mutex Isolation for Binary Process Maintenance",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flyhero/antumi",
    "source_uri": "https://github.com/flyhero/antumi",
    "source_version": "HEAD",
    "content_hash": "58950eb9220045114140089e766e8c33ec0e69c5c7a8c75e002f9b34329e6949"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:04.118Z"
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
  "auth_token": "3cb4eb951d66f13fa2a6facb373910cce5bae8647543aa6a27e026634eb42d32"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
