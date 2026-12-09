# Candidate Directive: [CD-QKWR] Asynchronous Engine Transport Startup Synchronization

<!-- PROVENANCE_START
{
  "source_repository": "saltstack-salt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:10:07.558Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-saltstack-salt-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack-salt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:10:07.558Z`  
> **Learning ID**: `LEARN-EVO-saltstack-salt-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an autonomous background engine or worker process is spawned in parallel with a parent node's connection and cryptographic handshake sequence, the engine MUST NOT eagerly attempt to communicate with the central orchestrator or generate local cryptographic identity keys. The engine MUST enforce an explicit, bounded deadline polling loop that waits until the orchestrator endpoint URI is resolved AND the node's authoritative private/public key pair exists on disk before initializing its transport stack.

**WHY**:
Spawning engines asynchronously during startup introduces a race condition: the engine attempts transport initialization before the minion completes key generation. The engine's transport fallback may generate an independent ephemeral key pair, resulting in mismatched identity tokens, broken authentication, and persistent `KeyError: 'master_uri'` crashes.

**WHEN TO APPLY**:
Apply to multi-process architectures, agent daemons, and microservices where peripheral background engines (event listeners, metrics streamers) start concurrently with the principal network authentication layer.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import os
import time
import logging

log = logging.getLogger(__name__)


def wait_for_identity_and_transport(
    pki_dir: str,
    timeout_s: float = 60.0,
    poll_interval_s: float = 0.5,
) -> bool:
    pem_path = os.path.join(pki_dir, "client.pem")
    pub_path = os.path.join(pki_dir, "client.pub")
    deadline = time.monotonic() + timeout_s

    while time.monotonic() < deadline:
        if os.path.isfile(pem_path) and os.path.isfile(pub_path):
            # Keypair is fully written and flushed
            return True
        time.sleep(poll_interval_s)

    log.warning(
        "Client cryptographic identity did not appear in %s within %s seconds.",
        pki_dir,
        timeout_s,
    )
    return False
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unconditionally initializing network auth in engine init
class EngineWorker:

    def __init__(self, opts):
        # Spawns immediately on node startup; races with master minion key generation!
        self.auth = AsyncAuth(opts)  # Creates corrupt alternate client.pem!

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:10:07.706Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807407706",
    "title": "Asynchronous Engine Transport Startup Synchronization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "saltstack-salt-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c6f7e0c875cae69fa7c1b1efd7c27071d4f1fd676bd06200fdbb4e94fb6f345e"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:10:07.706Z"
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
  "auth_token": "88ad4ed90016460359e0e97492ad6eea772c305c8a8b5d3424a0b68295cb0be1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
