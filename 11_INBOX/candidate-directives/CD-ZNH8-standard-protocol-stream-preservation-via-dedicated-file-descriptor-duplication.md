# Candidate Directive: [CD-ZNH8] Standard Protocol Stream Preservation via Dedicated File Descriptor Duplication

<!-- PROVENANCE_START
{
  "source_repository": "minglink-dsh-infinite-gen-5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T11:02:28.324Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-minglink-dsh-infinite-gen-5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [minglink-dsh-infinite-gen-5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T11:02:28.324Z`  
> **Learning ID**: `LEARN-EVO-minglink-dsh-infinite-gen-5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T11:02:28.507Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796468548507",
    "title": "Standard Protocol Stream Preservation via Dedicated File Descriptor Duplication",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "minglink-dsh-infinite-gen-5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7c8029f801908d7d57b53812cc695ad0d7919e2097187606877c107c401a9cec"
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
        "Harvested/verified timestamp recorded: 2026-12-05T11:02:28.507Z"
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
  "auth_token": "059be7352635089be7345f24b4d33af7ba42501670b3a68057d74b014db4586f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
