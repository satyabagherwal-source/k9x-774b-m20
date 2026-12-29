# Candidate Directive: [CD-FBVJ] Zero-Residual Subprocess Isolation for Unstable Native N-API Binaries

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz-opencode-mem-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T08:38:47.777Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tickernelz-opencode-mem-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz-opencode-mem-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T08:38:47.777Z`  
> **Learning ID**: `LEARN-EVO-tickernelz-opencode-mem-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: Any native C/C++ or N-API binary module whose thread pool cleanup or memory management is unverified under alternative JavaScript runtimes (e.g., `onnxruntime-node` under Bun on Windows) MUST NOT be loaded into the primary host address space. It MUST execute inside an isolated subprocess whose lifecycle is governed via JSON-line IPC over `stdio`, and its teardown MUST culminate in an operating-system-level force kill (`SIGKILL` / `TerminateProcess`) rather than cooperative N-API finalization.

**WHY**: Native runtimes often bind directly to V8-specific internal cleanup lifecycles. When executed under non-standard V8 emulations or alternative runtimes (like Bun/JSC), the C++ destructor runs against deallocated or unmapped memory during garbage collection, causing exit-phase segmentation faults (SIGSEGV/0xC0000005) that corrupt the parent process without triggering JavaScript catch blocks.

**WHEN TO APPLY**: When integrating local machine-learning runtimes (ONNX, PyTorch, llama.cpp), GPU-accelerated graphics bindings, or native SQLite/RocksDB engines into Node.js/Bun CLI extensions and daemon hosts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Subprocess Worker: embedding-worker.ts
import { createInterface } from "node:readline";

// Reserve stdout exclusively for JSON-line messages; divert casual logs to stderr
console.log = (...args: unknown[]) => {
  process.stderr.write(`${args.map(String).join(" ")}\n`);
};

function send(payload: { id: number; ok: boolean; vector?: number[]; error?: string }): void {
  process.stdout.write(`${JSON.stringify(payload)}\n`);
}

const rl = createInterface({ input: process.stdin, crlfDelay: Infinity });
rl.on("line", async (line) => {
  const trimmed = line.trim();
  if (!trimmed) return;
  try {
    const req = JSON.parse(trimmed);
    if (req.type === "embed") {
      const output = await pipe(req.text, { pooling: req.pooling, normalize: true });
      send({ id: req.id, ok: true, vector: Array.from(output.data) });
    }
  } catch (err) {
    send({ id: -1, ok: false, error: err instanceof Error ? err.message : String(err) });
  }
});

// Parent Host Controller: embedding-supervisor.ts
import { spawn, type ChildProcess } from "node:child_process";

export class IsolatedEmbeddingBridge {
  private worker: ChildProcess;

  constructor() {
    this.worker = spawn(process.execPath, ["./dist/embedding/embedding-worker.js"], {
      stdio: ["pipe", "pipe", "inherit"],
      env: { ...process.env, OPENCODE_MEM_EMBEDDING_WORKER: "1" }
    });
  }

  public async dispose(): Promise<void> {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T08:38:48.030Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798533528030",
    "title": "Zero-Residual Subprocess Isolation for Unstable Native N-API Binaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz-opencode-mem-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "312a4cd888b5c44162bdaac4285bdf63ea95264003cf9a71edb1e78af4126308"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T08:38:48.030Z"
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
  "auth_token": "4f0094b2f1b5b921aa877e81f1beaac515a5593e2dc83fa3d9259b1e0d96f007"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
