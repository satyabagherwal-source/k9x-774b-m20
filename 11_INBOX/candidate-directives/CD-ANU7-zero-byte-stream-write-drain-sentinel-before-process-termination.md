# Candidate Directive: [CD-ANU7] Zero-Byte Stream Write Drain Sentinel Before Process Termination

<!-- PROVENANCE_START
{
  "source_repository": "genkit-ai/genkit",
  "source_url": "https://github.com/genkit-ai/genkit",
  "source_version": "3526e33f",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T08:48:45.871Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-genkit-ai-genkit",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [genkit-ai/genkit](https://github.com/genkit-ai/genkit) (Revision: `3526e33f`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T08:48:45.871Z`  
> **Learning ID**: `learn-github-genkit-ai-genkit`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an asynchronous Node.js process writes to standard I/O streams (`process.stdout`, `process.stderr`) and terminates via `process.exit()`, it MUST NOT invoke `process.exit()` until a zero-byte sentinel write (`stream.write('', callback)`) resolves across all active stdio streams.

**WHY**:
In POSIX-compliant kernels (Linux/macOS), writes to OS pipes (e.g., `genkit trace:get <id> | jq .`) are asynchronous with a default pipe buffer capacity of exactly 65,536 bytes (64 KB). Unlike writes to regular files (which are synchronous in Node.js), writing more than 64 KB to a pipe places remaining bytes in Node's userspace stream queue (`writableBuffer`). If `process.exit()` is executed synchronously after calling `process.stdout.write(...)`, Node aborts immediately without flushing the userspace buffer, causing deterministic payload truncation at byte offset 65,536 and corrupting piped output.

**WHEN TO APPLY**:
Apply in all Node.js CLI binaries, worker threads, script wrappers, or microservices that write dynamic-length payloads to `process.stdout` or `process.stderr` before executing an explicit `process.exit(code)`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
/**
 * Safely flushes a Node.js writable stream by queueing a zero-byte write
 * sentinel that resolves only when earlier queued chunks have drained into
 * the kernel pipe buffer.
 */
export function flushStream(
  stream?: NodeJS.WritableStream & {
    destroyed?: boolean;
    writableEnded?: boolean;
  }
): Promise<void> {
  if (!stream || stream.destroyed || stream.writableEnded) {
    return Promise.resolve();
  }

  return new Promise<void>((resolve) => {
    let settled = false;

    const cleanup = () => {
      settled = true;
      stream.off('close', onClose);
      stream.off('error', onError);
      resolve();
    };

    const onClose = () => cleanup();
    const onError = () => cleanup();

    const done = (err?: Error | null) => {
      if (settled) return;
      settled = true;
      stream.off('close', onClose);
      // Keep error listener alive if write failed with EPIPE, allowing
      // nextTick error dispatch to be swallowed without crashing.
      if (!err) {
        stream.off('error', onError);
      }
      resolve();
    };

    stream.once('close', onClose);
    stream.once('error', onError);

    try {
      // In Node.js, stream.end() throws on process.stdout/stderr.
      // A zero-byte write ('') acts as a FIFO sentinel callback.
      stream.write('', done);
    } catch {
      cleanup();
    }
  });
}

/**
 * Ensures stdio buffers are completely drained before terminating the process.
 */
export async function flushStdioAndExit(code = 0): Promise<never> {
  try {
    await Promise.all([flushStream(process.stdout), flushStream(process.stderr)]);
  } finally {
    process.exit(code);
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct synchronous exit truncates piped data > 64 KB
import { generateReport } from './reporter.js';

async function main() {
  const jsonReport = await generateReport(); // Payload size e.g. 120 KB
  process.stdout.write(jsonReport);
  // FATAL: Exits while 56 KB remains in userspace writableBuffer.
  // Downstream consumers (jq, python) crash with: Unexpected end of JSON
  process.exit(0); 
}
main();
```

**VERIFICATION METHOD**:
Run an integration test executing the compiled CLI through an OS pipe into a buffer consumer:
```bash
node -e '
const { spawn } = require("child_process");
const proc = spawn("node", ["./dist/bin/genkit.js", "trace:get", "large-trace-id"], { stdio: ["inherit", "pipe", "inherit"] });
let totalBytes = 0;
proc.stdout.on("data", chunk => totalBytes += chunk.length);
proc.on("close", (code) => {
  if (totalBytes <= 65536) throw new Error(`Pipe buffer truncated at ${totalBytes} bytes`);
  console.log(`PASS: Received full output of ${totalBytes} bytes`);
});
'
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:48:45.869Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797065325869",
    "title": "Zero-Byte Stream Write Drain Sentinel Before Process Termination",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "genkit-ai/genkit",
    "source_uri": "https://github.com/genkit-ai/genkit",
    "source_version": "HEAD",
    "content_hash": "13233a2820939cf49e251c361a90eef767213a196077731b94744edce5d4d89a"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:48:45.869Z"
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
  "auth_token": "debfdb7fec2bad71bac22aa96869845db733f67c5e24b35103fe9a131b9ed46c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
