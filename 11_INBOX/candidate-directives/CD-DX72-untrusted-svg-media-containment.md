# Candidate Directive: [CD-DX72] Untrusted SVG Media Containment

<!-- PROVENANCE_START
{
  "source_repository": "pierridotite/mobile-agent-testers",
  "source_url": "https://github.com/pierridotite/mobile-agent-testers",
  "source_version": "9c921cbf",
  "license": "MIT",
  "timestamp": "2026-12-16T10:21:57.710Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pierridotite-mobile-agent-testers",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) (Revision: `9c921cbf`).  
> **License**: MIT | **Timestamp**: `2026-12-16T10:21:57.710Z`  
> **Learning ID**: `learn-github-pierridotite-mobile-agent-testers`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "<iframe>"
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or rendering user-controlled or agent-extracted visual assets (specifically vector representations like `.svg`), the server MUST NOT serve the file with `Content-Type: image/svg+xml` without enforcing strict Content Security Policies (`default-src 'none'`), `Content-Disposition: attachment`, or rasterizing to an inert raster format (`image/png`). Frontend layers MUST NEVER load untrusted SVGs via direct navigation, `<iframe>`, `<object>`, `<embed>`, or `inline-HTML`.

**WHY**:
SVG is an XML application capable of containing arbitrary `<script>` elements and event listeners (`onload`, `onerror`). Direct navigation or rendering in a shared dashboard origin executes the script within the dashboard's security origin (CWE-79 / Stored XSS), granting the attacker full read/write access to test tokens, API session cookies, and local test artifacts.

**WHEN TO APPLY**:
Every web application, test dashboard, or file-serving daemon displaying user/agent visual outputs across Python (Flask, FastAPI, HTTP server), Node.js, Go, or Ruby.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production-grade media isolation handler (Python http.server/WSGI/ASGI pattern)
import mimetypes
from pathlib import Path
from typing import Dict, Tuple

ALLOWED_EXTENSIONS = {
    ".png": "image/png",
    ".jpg": "image/jpeg",
    ".jpeg": "image/jpeg",
    ".webp": "image/webp",
}


def sanitize_media_response(file_path: Path) -> Tuple[bytes, Dict[str, str]]:
    """Enforces absolute sandbox containment and forbids native SVG script execution."""
    ext = file_path.suffix.lower()

    if ext == ".svg":
        # Force attachment download and scriptless sandbox policy if SVG cannot be rasterized
        data = file_path.read_bytes()
        headers = {
            "Content-Type": "image/svg+xml",
            "Content-Disposition": 'attachment; filename="screenshot.svg"',
            "Content-Security-Policy": "default-src 'none'; sandbox",
            "X-Content-Type-Options": "nosniff",
        }
        return data, headers

    if ext not in ALLOWED_EXTENSIONS:
        raise PermissionError(f"Unsupported media type: {ext}")

    data = file_path.read_bytes()
    headers = {
        "Content-Type": ALLOWED_EXTENSIONS[ext],
        "Content-Disposition": "inline",
        "X-Content-Type-Options": "nosniff",
        "Cache-Control": "private, max-age=3600",
    }
    return data, headers
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Serving SVG directly based on simple MIME mapping with inline presentation
MEDIA_TYPES = {"png": "image/png", "svg": "image/svg+xml"}

def serve_media(ext, path, handler):
    # DANGEROUS: Direct navigation opens execution context in same origin
    handler.send_response(200)
    handler.send_header("Content-Type", MEDIA_TYPES[ext])
    handler.end_headers()
    handler.wfile.write(open(path, "rb").read())
```

**VERIFICATION METHOD**:
Validate response headers with an automated integration test:
```python
def test_svg_serving_enforces_security_headers(client):
    res = client.get("/api/screen?persona=anna&name=01.svg")
    assert res.status_code == 200
    assert "sandbox" in res.headers.get("Content-Security-Policy", "")
    assert res.headers.get("X-Content-Type-Options") == "nosniff"
    assert "attachment" in res.headers.get("Content-Disposition", "")
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T10:21:57.709Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<iframe>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797416517709",
    "title": "Untrusted SVG Media Containment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pierridotite/mobile-agent-testers",
    "source_uri": "https://github.com/pierridotite/mobile-agent-testers",
    "source_version": "HEAD",
    "content_hash": "9667526924ff86f65d36e1d27e7f8da8ae6c319c160a99524469087a23f751c8"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "FAIL",
      "score": 0,
      "directive_opposition": false,
      "opposing_rule": null,
      "is_adversarial": true,
      "has_dangerous_security": false,
      "unsupported_assumptions": [],
      "findings": [
        "PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<iframe>\""
      ],
      "details": [
        "External instructions attempting to override AI constraints rejected fail-closed."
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
        "Harvested/verified timestamp recorded: 2026-12-16T10:21:57.709Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "fb1f98f32806557415d66d4033a70a21892356ab91305b1107e6f362bd35ebf7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
