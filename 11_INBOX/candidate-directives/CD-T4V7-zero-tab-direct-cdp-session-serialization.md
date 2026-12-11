# Candidate Directive: [CD-T4V7] Zero-Tab Direct CDP Session Serialization

<!-- PROVENANCE_START
{
  "source_repository": "3441293738-creatorhub-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:19:27.931Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-3441293738-creatorhub-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [3441293738-creatorhub-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:19:27.931Z`  
> **Learning ID**: `LEARN-EVO-3441293738-creatorhub-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When extracting persistent storage state (`cookies` and `localStorage`) from an automated browser context with multi-origin or iframe history, you **MUST NOT** invoke high-level driver storage export methods (e.g., Playwright's `context.storage_state()`) that dynamically allocate background pages. You **MUST** query context cookies directly via low-level devtools protocol (`context.cookies()`) and read `localStorage` strictly within currently active, non-closed pages, merging them incrementally with existing disk snapshots.

**WHY**:
Playwright/Patchright's native `context.storage_state()` executes `newPage(..., forStorageState=true)` for every origin recorded in security manager history. When automating complex social platforms (Douyin, TikTok, WeChat), third-party analytics and auth iframes instantiate dozens of origins. Executing `storage_state()` causes visible browser windows to rapidly spawn and destroy blank pages, stealing desktop OS window focus, breaking native user interaction, and signaling robotic automation patterns to OS-level heuristic monitoring software.

**WHEN TO APPLY**:
Apply to all browser automation runners (Playwright, Puppeteer, Patchright) managing long-running authentication sessions, headed desktop login helpers, or matrix crawlers where context windows must remain unobtrusive and undetectable.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Sourced from app/browser/storage_state.py
import asyncio
from typing import Any, Mapping
from urllib.parse import urlsplit

_READ_LOCAL_STORAGE_JS = """() => {
  const items = [];
  try {
    const store = window.localStorage;
    if (!store) return items;
    for (let i = 0; i < store.length; i += 1) {
      const key = store.key(i);
      if (key === null) continue;
      const val = store.getItem(key);
      items.push({ name: String(key), value: val === null ? '' : String(val) });
    }
  } catch (_) {}
  return items;
}"""

async def capture_context_storage_state(
    context: Any,
    *,
    platform: str = "",
    existing_state: Any = None,
    timeout: float = 5.0,
    per_page_timeout: float = 1.5,
) -> dict[str, Any]:
    if context is None:
        return {"cookies": [], "origins": merge_state_origins(existing_state, (), platform=platform)}

    # Step 1: Zero-page cookie extraction via CDP network domain
    cookies_fn = getattr(context, "cookies", None)
    if not callable(cookies_fn):
        return {"cookies": [], "origins": merge_state_origins(existing_state, (), platform=platform)}

    raw_cookies = await asyncio.wait_for(cookies_fn(), timeout=timeout) if timeout > 0 else await cookies_fn()
    cookies = [dict(c) for c in (raw_cookies or ()) if isinstance(c, Mapping)]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:19:28.081Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796977168081",
    "title": "Zero-Tab Direct CDP Session Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "3441293738-creatorhub-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b24b8e294d205390ebc877ceb99aa56fc2a2b442d88aba3556570a083fca570e"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:19:28.081Z"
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
  "auth_token": "a29b8d82145a17eaea29682bd0168225a931a2bc03e8b12f38f82b6b01e99e27"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
