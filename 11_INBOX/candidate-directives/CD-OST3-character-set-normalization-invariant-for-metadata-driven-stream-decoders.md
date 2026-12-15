# Candidate Directive: [CD-OST3] Character-Set Normalization Invariant for Metadata-Driven Stream Decoders

<!-- PROVENANCE_START
{
  "source_repository": "webrecorder-pywb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T10:14:45.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-webrecorder-pywb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrecorder-pywb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T10:14:45.051Z`  
> **Learning ID**: `LEARN-EVO-webrecorder-pywb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
All character set identifiers extracted from untrusted or user-controlled content streams (e.g., HTTP `Content-Type`, HTML `<meta charset="...">`, XML declarations) MUST be stripped of whitespace, lowercased, and mapped through a canonical encoding registry BEFORE initializing any text decoder or parser.

**WHY**:
Encodings in metadata are case-insensitive by standard (`UTF-8`, `utf-8`, `Utf-8`). If an exact string match is attempted against lowercase dispatch tables (e.g., checking `if charset == 'utf-8':`), non-canonical inputs fall through to fallback encodings (e.g., `ISO-8859-1` or `latin-1`). This causes double-encoding corruption during string re-serialization, breaking non-ASCII resource links, CSS asset paths, and DOM text nodes.

**WHEN TO APPLY**:
Apply in all network proxy filters, content-rewriting middleboxes, web scraping parsers, and web gateways that decode bytes to strings for dynamic transformation and re-encode back to the network.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import codecs
import re

CHARSET_REGEX = re.compile(
    rb'<meta[^>]+charset=[\'"]?([a-zA-Z0-9_-]+)[\'"]?', 
    re.IGNORECASE
)

def extract_and_normalize_charset(raw_buffer: bytes) -> str:
    """
    Extracts charset declaration and normalizes to standard lowercase codec name.
    Guarantees no fall-through to default fallback due to casing or padding.
    """
    match = CHARSET_REGEX.search(raw_buffer)
    if not match:
        return 'utf-8'

    raw_charset = match.group(1).decode('ascii', errors='ignore').strip().lower()
    
    # Validate against Python's codec registry to prevent arbitrary injection
    try:
        resolved = codecs.lookup(raw_charset).name
        return resolved
    except LookupError:
        return 'utf-8'
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct usage of raw extracted metadata string
def unsafe_extract_charset(buff: bytes) -> str:
    m = CHARSET_REGEX.search(buff)
    if m:
        # Fails when given b'UTF-8' if subsequent checks test `if cs == "utf-8"`!
        return m.group(1).decode('ascii')
    return 'iso-8859-1'
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T10:14:45.207Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797329685207",
    "title": "Character-Set Normalization Invariant for Metadata-Driven Stream Decoders",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrecorder-pywb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "49acd10eeff9c95f598484e8264329bf54919af9fb2b917a14c13bf4045d4757"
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
        "Harvested/verified timestamp recorded: 2026-12-15T10:14:45.207Z"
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
  "auth_token": "2e75b65c71b2743d1e19772f4d126381a973e6e80000fdf2dbb1cba63d678938"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
