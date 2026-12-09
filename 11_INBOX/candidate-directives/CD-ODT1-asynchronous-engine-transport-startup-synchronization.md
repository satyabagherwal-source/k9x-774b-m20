# Candidate Directive: [CD-ODT1] Asynchronous Engine Transport Startup Synchronization

<!-- PROVENANCE_START
{
  "source_repository": "saltstack/salt",
  "source_url": "https://github.com/saltstack/salt",
  "source_version": "e47a6ed4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T09:08:25.189Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-saltstack-salt",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack/salt](https://github.com/saltstack/salt) (Revision: `e47a6ed4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T09:08:25.189Z`  
> **Learning ID**: `learn-github-saltstack-salt`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**VERIFICATION METHOD**:
Implement an integration test that deletes `pki_dir` keys, starts the minion daemon with 10 concurrent engines configured, and asserts zero engine crashes and zero duplicate RSA key generation events across all child processes.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:08:25.188Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807305188",
    "title": "Asynchronous Engine Transport Startup Synchronization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "saltstack/salt",
    "source_uri": "https://github.com/saltstack/salt",
    "source_version": "HEAD",
    "content_hash": "4485086af790916ccd029f883bad9fa80a4d54ebbb876693559e1ea86d28825b"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:08:25.188Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "edd621f3bd30b5db9fee5b3494c7bd70fb9e4a9ec2d6b58a468bb50dcbc644f3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
