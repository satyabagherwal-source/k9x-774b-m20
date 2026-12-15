# Candidate Directive: [CD-1103] Dual Event Synchronization with Strict Timeout Escalation

<!-- PROVENANCE_START
{
  "source_repository": "scrapy-plugins/scrapy-playwright",
  "source_url": "https://github.com/scrapy-plugins/scrapy-playwright",
  "source_version": "dd0fd459",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-15T08:04:17.619Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-scrapy-plugins-scrapy-playwright",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [scrapy-plugins/scrapy-playwright](https://github.com/scrapy-plugins/scrapy-playwright) (Revision: `dd0fd459`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-15T08:04:17.619Z`  
> **Learning ID**: `learn-github-scrapy-plugins-scrapy-playwright`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When coordinating asynchronous operations across divergent signaling mechanisms (such as an HTTP abort signal vs. an asynchronous event bus listener), any synchronization point awaiting an event flag MUST enforce an explicit timeout and fallback transition. A system MUST NOT execute an unbounded `await event.wait()` under assumptions of indirect causality.

**WHY**:
In headless browser automation, operations like `page.goto()` can abort (`net::ERR_ABORTED`) for non-download reasons (e.g., client-side script cancels, redirects, anti-bot scripts, CSP violations). Assuming that every navigation abort triggers a subsequent `download` event creates an indefinite hang (deadlock) if the event emitter never triggers the listener.

**WHEN TO APPLY**:
Any event-driven async subsystem coordinating two or more independent event channels (e.g., CDP streams, WebSockets, subprocess IPC, message queues).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import asyncio
from typing import Optional
from playwright.async_api import Page, Response, Error as PlaywrightError

async def navigate_and_await_signal(
    page: Page,
    url: str,
    event: asyncio.Event,
    timeout: float = 30.0,
) -> Optional[Response]:
    """
    Guarantees completion even if net::ERR_ABORTED is raised without
    a corresponding event trigger.
    """
    try:
        return await page.goto(url, timeout=timeout * 1000)
    except PlaywrightError as err:
        is_abort = "net::ERR_ABORTED" in err.message or "Download is starting" in err.message
        if not is_abort:
            raise

        # Enforce bounded waiting to prevent indefinite hangs
        try:
            await asyncio.wait_for(event.wait(), timeout=timeout)
        except asyncio.TimeoutError:
            raise TimeoutError(
                f"Navigation aborted for '{url}', but expected follow-up event did "
                f"not fire within {timeout}s: {err.message}"
            ) from err
        return None
```

**NEGATIVE CONSTRAINT**:
```python
# Non-Compliant: Unbounded wait on dependent event
async def broken_navigate(page: Page, url: str, download_ready: asyncio.Event):
    try:
        await page.goto(url)
    except PlaywrightError as err:
        if "net::ERR_ABORTED" in err.message:
            # FATAL: If net::ERR_ABORTED was caused by an aborted iframe or JS redirect,
            # download_ready.set() is never called -> task hangs FOREVER.
            await download_ready.wait()
```

**VERIFICATION METHOD**:
Implement a mock test where `page.goto` raises `net::ERR_ABORTED` but no download event is emitted. The assertion must verify that the method raises a timeout or abort exception within the bounded window rather than hanging the test runner.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:04:17.619Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797321857619",
    "title": "Dual Event Synchronization with Strict Timeout Escalation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "scrapy-plugins/scrapy-playwright",
    "source_uri": "https://github.com/scrapy-plugins/scrapy-playwright",
    "source_version": "HEAD",
    "content_hash": "1bbb5958f0185f1a35f512d7f1c864f1c903c3b5710ca6cc0470a70fb1fb1c5a"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:04:17.619Z"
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
  "auth_token": "78b30b6c01d51c50de88091e91f48e4d73e4259023ff31cd5431d347987cb8c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
