# Candidate Directive: [CD-RR5L] Zero-Tab Direct CDP Session Serialization

<!-- PROVENANCE_START
{
  "source_repository": "3441293738/creatorhub",
  "source_url": "https://github.com/3441293738/creatorhub",
  "source_version": "d1b40490",
  "license": "NOASSERTION",
  "timestamp": "2026-12-11T08:18:23.673Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-3441293738-creatorhub",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [3441293738/creatorhub](https://github.com/3441293738/creatorhub) (Revision: `d1b40490`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-11T08:18:23.673Z`  
> **Learning ID**: `learn-github-3441293738-creatorhub`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    # Step 2: In-place LocalStorage extraction over live pages only
    live_origins: list[dict[str, Any]] = []
    seen_origins: set[str] = set()
    pages = list(getattr(context, "pages", []))

    for page in pages:
        try:
            if callable(getattr(page, "is_closed", None)) and page.is_closed():
                continue
            origin, host = _normalize_origin_url(getattr(page, "url", ""))
            if not origin or origin in seen_origins or not _domain_allowed(platform, host):
                continue
            eval_fn = getattr(page, "evaluate", None)
            if not callable(eval_fn):
                continue

            items_raw = await asyncio.wait_for(eval_fn(_READ_LOCAL_STORAGE_JS), timeout=per_page_timeout)
            seen_origins.add(origin)
            if isinstance(items_raw, list) and items_raw:
                cleaned = [
                    {"name": str(item["name"]), "value": str(item.get("value") or "")}
                    for item in items_raw if isinstance(item, Mapping) and item.get("name")
                ]
                cleaned.sort(key=lambda pair: pair["name"])
                live_origins.append({"origin": origin, "localStorage": cleaned})
        except Exception:
            continue

    return {"cookies": cookies, "origins": merge_state_origins(existing_state, live_origins, platform=platform)}
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Spawns ghost tabs, crashes headless stealth, steals OS desktop focus
async def dump_session_leaky(context):
    # NEVER DO THIS in headed or anti-detect sessions!
    state = await context.storage_state()  # Internally executes newPage() for every historic iframe origin
    with open("session.json", "w") as f:
        json.dump(state, f)
```

**VERIFICATION METHOD**:
Run an automated integration test hooking the browser driver's `pageCreated` event. Assert that calling state serialization yields zero new page creation events:
```python
async def test_storage_state_zero_tab_creation(active_browser_context):
    created_pages = []
    active_browser_context.on("page", lambda p: created_pages.append(p))
    state = await capture_context_storage_state(active_browser_context, timeout=2.0)
    assert len(created_pages) == 0, f"Expected 0 auxiliary tabs, spawned: {len(created_pages)}"
    assert "cookies" in state and "origins" in state
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:18:23.671Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796977103671",
    "title": "Zero-Tab Direct CDP Session Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "3441293738/creatorhub",
    "source_uri": "https://github.com/3441293738/creatorhub",
    "source_version": "HEAD",
    "content_hash": "9f220723efa52639842652dab4a9cc04d0f3698af373a931b6831cb7863ffce2"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:18:23.671Z"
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
  "auth_token": "cd50138c408d55bab38b0e42a240dcfc7f51f94a5329503f4bbf3f21e38c3967"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
