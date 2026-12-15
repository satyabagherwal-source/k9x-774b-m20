# Candidate Directive: [CD-VLFU] Asynchronous Worker Graceful Lifecycle Handshake Invariant

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs-aiohttp-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T17:19:56.280Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aio-libs-aiohttp-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs-aiohttp-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T17:19:56.280Z`  
> **Learning ID**: `LEARN-EVO-aio-libs-aiohttp-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T17:19:56.489Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797355196489",
    "title": "Asynchronous Worker Graceful Lifecycle Handshake Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs-aiohttp-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "18c575ca33947f75137b6f206e20f2c74b840e621ad6727817d4ad149fbfb57d"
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
        "Harvested/verified timestamp recorded: 2026-12-15T17:19:56.489Z"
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
  "auth_token": "3fe77c267c17aaff3d4a9075e568277940404a0519a9ffcd3a7ac139084a9a9d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
