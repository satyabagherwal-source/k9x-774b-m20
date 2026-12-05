# Candidate Directive: [CD-YQDH] Standard Protocol Stream Preservation via Dedicated File Descriptor Duplication

<!-- PROVENANCE_START
{
  "source_repository": "Minglink/dsh-infinite-gen-5",
  "source_url": "https://github.com/Minglink/dsh-infinite-gen-5",
  "source_version": "1c023464",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T11:01:45.605Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-minglink-dsh-infinite-gen-5",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5) (Revision: `1c023464`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T11:01:45.605Z`  
> **Learning ID**: `learn-github-minglink-dsh-infinite-gen-5`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Subprocesses communicating structured protocols (JSON-RPC, JSONL, MCP) over `stdout` MUST duplicate their initial standard output file descriptor to a private, non-inherited file descriptor before initializing heavy, third-party, or native foreign runtimes (JVM, Python C-Extensions, LLVM). The process MUST then redirect standard output (`stdout`, FD 1) directly into standard error (`stderr`, FD 2). Protocol messages MUST only be written to the duplicated descriptor.

**WHY**:
Third-party native libraries, JVM wrappers (such as JPype/PyGhidra), and shared C extensions routinely write unsolicited initialization banners, garbage collection statistics, memory warnings, or debug messages directly to file descriptor 1 (`stdout`). When communicating structured frames with an AI orchestrator or parent process, ANY unformatted byte written to standard output will corrupt the transport stream, triggering JSON parser crashes and terminating the session.

**WHEN TO APPLY**:
Mandatory in all CLI workers, language-server backends, MCP servers, and worker processes where an external VM (Java, JVM, CLR, Python) runs inside an IPC worker intended to emit machine-readable framing over standard streams.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Sourced from adapters/ghidra/worker.py
import os
import sys
import json

# 1. Duplicate the clean stdout descriptor (FD 1) into a dedicated protocol stream
PROTOCOL_FD = os.dup(sys.stdout.fileno())
PROTOCOL = os.fdopen(PROTOCOL_FD, 'w', encoding='utf-8', buffering=1)

# 2. Redirect system stdout (FD 1) to point to standard error (FD 2)
os.dup2(sys.stderr.fileno(), sys.stdout.fileno())

# 3. Re-assign Python's internal sys.stdout to prevent internal prints from leaking
sys.stdout = sys.stderr

# 4. Strict encoding barriers
if hasattr(sys.stderr, 'reconfigure'):
    sys.stderr.reconfigure(encoding='utf-8', errors='replace')
if hasattr(sys.stdin, 'reconfigure'):
    sys.stdin.reconfigure(encoding='utf-8', errors='strict')

def emit_protocol_message(payload: dict) -> None:
    """Emits JSON-RPC/JSONL frame strictly to the duplicated descriptor."""
    PROTOCOL.write(json.dumps(payload, ensure_ascii=False, separators=(',', ':')) + '\n')
    PROTOCOL.flush()

# Third-party JVM / C initialization safely lands in stderr:
# import pyghidra
# pyghidra.start() -> Any stdout print goes to stderr, protocol stream remains 100% clean
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unsafe protocol communication prone to stream corruption
import sys
import json

def emit_protocol_message(payload: dict) -> None:
    # ANY print() from imported third-party libraries, JVM C-code, or C-extensions
    # writes directly to sys.stdout and corrupts the IPC channel!
    print(json.dumps(payload))
```

**VERIFICATION METHOD**:
Implement a CI test harness that wraps the worker:
1. Inject arbitrary native stdout prints (`printf("JVM INITIALIZING...\n")` via `ctypes.CDLL(None).printf` or `sys.stdout.write`).
2. Run an MCP/JSONL framing parser against the process output pipe.
3. Assert that the parent process captures the native print on its `stderr` listener while the `stdout` stream parses strictly as valid line-delimited JSON without framing errors.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T11:01:45.604Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796468505604",
    "title": "Standard Protocol Stream Preservation via Dedicated File Descriptor Duplication",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Minglink/dsh-infinite-gen-5",
    "source_uri": "https://github.com/Minglink/dsh-infinite-gen-5",
    "source_version": "HEAD",
    "content_hash": "2e7ac141188a02b280a5e3f2ea3c8392f287ba197fa4de2f56c9216c73bbaf8a"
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
        "Harvested/verified timestamp recorded: 2026-12-05T11:01:45.604Z"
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
  "auth_token": "598902c0bc571367c8f38ea4d643e98088b1d3f971fb11f56b984f42303cd98f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
