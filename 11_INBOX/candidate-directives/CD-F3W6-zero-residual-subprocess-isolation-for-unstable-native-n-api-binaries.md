# Candidate Directive: [CD-F3W6] Zero-Residual Subprocess Isolation for Unstable Native N-API Binaries

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz/opencode-mem",
  "source_url": "https://github.com/tickernelz/opencode-mem",
  "source_version": "6befa228",
  "license": "MIT",
  "timestamp": "2026-12-29T08:38:37.686Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tickernelz-opencode-mem",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem) (Revision: `6befa228`).  
> **License**: MIT | **Timestamp**: `2026-12-29T08:38:37.686Z`  
> **Learning ID**: `learn-github-tickernelz-opencode-mem`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    if (!this.worker.killed) {
      // Intentionally issue SIGKILL to prevent native N-API destructors 
      // from executing against an already-unwinding host runtime
      this.worker.kill("SIGKILL");
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// NEVER load volatile C++ N-API runtimes directly into the host process
// when running under mixed or non-Node runtimes
import * as ort from "onnxruntime-node"; // HAZARD: Segfaults on Bun host exit!

export async function computeEmbedding(text: string) {
  const session = await ort.InferenceSession.create("model.onnx");
  // When Node/Bun exits, session finalizer crashes host address space
}
```

**VERIFICATION METHOD**:
Execute an integration test spawning and disposing the native wrapper 100 times in rapid succession:
```bash
bun test tests/embedding/worker-lifecycle.test.ts
# Assert that the process exit code is strictly 0 and Windows Event Log / Linux dmesg
# records zero segfaults (Error code 0xC0000005 or code 139)
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T08:38:37.684Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798533517684",
    "title": "Zero-Residual Subprocess Isolation for Unstable Native N-API Binaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz/opencode-mem",
    "source_uri": "https://github.com/tickernelz/opencode-mem",
    "source_version": "HEAD",
    "content_hash": "105987b0fd2710aba6cd72c54322b8c000909f9f0e2f9b2c939212ed9a1c5dcd"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T08:38:37.684Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ebd552e3b7dabf33d59d6f804b550d0b0a8a66c5f0e38e09b94549df123b0cdc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
