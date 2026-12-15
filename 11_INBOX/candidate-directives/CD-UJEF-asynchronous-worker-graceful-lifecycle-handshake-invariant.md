# Candidate Directive: [CD-UJEF] Asynchronous Worker Graceful Lifecycle Handshake Invariant

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs/aiohttp",
  "source_url": "https://github.com/aio-libs/aiohttp",
  "source_version": "65aa0802",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T17:19:07.191Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aio-libs-aiohttp",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs/aiohttp](https://github.com/aio-libs/aiohttp) (Revision: `65aa0802`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T17:19:07.191Z`  
> **Learning ID**: `learn-github-aio-libs-aiohttp`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In multi-process master-worker supervisory architectures (such as Gunicorn workers or containerized orchestrators), the worker process MUST NOT assert its operational initialization flag (`booted = True`) during early process entry or socket setup. It MUST keep `booted = False` until all asynchronous network listeners (`SockSite`) are actively bound and serving on the event loop. If initialization aborts prior to this convergence point, the process MUST exit with an error status distinct from standard process termination.

**WHY**:
Standard synchronous worker frameworks set `booted = True` in `init_process()` before entering `run()`. In an async runtime, the true boot sequence (resolving app factories, instantiating middlewares, compiling routes, and binding sockets) occurs asynchronously within `run() -> _run()`. If an exception occurs during coroutine setup (e.g., bad route configuration or SSL key mismatch), an early `booted = True` tricks the master supervisor into classifying the crash as an operational worker death rather than an unrecoverable boot failure. The supervisor enters an infinite respawn storm (thundering herd CPU loop), degrading the entire host.

**WHEN TO APPLY**:
- Process supervisors managing async sub-workers.
- Kubernetes container startup probes mapped to internal loop tasks.
- Daemon fork models managing event-loop workers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# worker.py - Explicit asynchronous boot boundary pattern
class AsyncSupervisedWorker:
    def run(self) -> None:
        # Reset master framework's premature flag
        self.booted = False
        self._task = self.loop.create_task(self._run())
        try:
            self.loop.run_until_complete(self._task)
        finally:
            self.loop.run_until_complete(self.loop.shutdown_asyncgens())
            self.loop.close()
        sys.exit(self.exit_code)

    async def _run(self) -> None:
        runner = await self._setup_app_runner()
        for sock in self.sockets:
            site = web.SockSite(runner, sock)
            await site.start()
        
        # Sockets bound and listening; state transition certified
        self.booted = True
        
        # Supervision heartbeat loop
        while self.alive:
            self.notify()
            await self._sleep_tick()
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Supervisor gets false positive on crash during app startup
class AsyncSupervisedWorkerBad:
    def init_process(self) -> None:
        self.booted = True # Premature! Event loop has not even scheduled app creation!
        super().init_process()

    async def _run(self) -> None:
        await bad_app_factory() # Raises exception; supervisor thinks worker died cleanly and loops
```

**VERIFICATION METHOD**:
Assert worker lifecycle flags during simulated factory failure:
```python
def test_worker_failure_retains_unbooted_state():
    worker = GunicornWebWorker()
    worker.wsgi = mock.AsyncMock(side_effect=RuntimeError("Config error"))
    with pytest.raises(RuntimeError):
        worker.loop.run_until_complete(worker._run())
    assert worker.booted is False, "Worker erroneously reported successful boot!"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T17:19:07.190Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797355147190",
    "title": "Asynchronous Worker Graceful Lifecycle Handshake Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs/aiohttp",
    "source_uri": "https://github.com/aio-libs/aiohttp",
    "source_version": "HEAD",
    "content_hash": "82dee6b4650faa2777bf5e9e18162a3ea24620eb239dc2c2efd8ad53e40d1b93"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T17:19:07.190Z"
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
  "auth_token": "997efcbb4a587ac2089c054d78b9d3d10761a032ed5ca5d9a2d975b9ebb04ab0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
