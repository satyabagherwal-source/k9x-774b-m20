# Candidate Directive: [CD-EXV3] External System XML Parsing Neutralization

<!-- PROVENANCE_START
{
  "source_repository": "pierridotite-mobile-agent-testers-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T10:22:45.029Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pierridotite-mobile-agent-testers-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pierridotite-mobile-agent-testers-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T10:22:45.029Z`  
> **Learning ID**: `LEARN-EVO-pierridotite-mobile-agent-testers-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Software reading XML representations from external system dumps (such as `uiautomator dump`, iOS AX hierarchy dumps, browser DOM dumps, or third-party webhooks) MUST NOT use standard unconfigured `xml.etree.ElementTree` or standard DOM parsers without stripping inline DOCTYPE declarations, DTD subsets, and entity references, or MUST parse via secure defused wrappers (`defusedxml`).

**WHY**:
Raw platform accessibility trees and remote device dumps can be injected with nested recursive XML entity definitions (`<!ENTITY x "...">`). Standard XML engines process inline DTD entities by default, leading to Billion Laughs exponential memory exhaustion (CWE-776 / DoS) or Local File Inclusion (XXE) within dashboard aggregation tools, parsing workers, and LLM orchestration harnesses.

**WHEN TO APPLY**:
Apply across all agent tooling, ingestion pipelines, and CLI wrappers consuming mobile UI trees, SVG artifacts, SOAP/XML APIs, or configuration trees in Python, TypeScript, Go, and Java.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Complete, production-grade defused XML boundary parser
import re
from typing import Optional
import xml.etree.ElementTree as ET

try:
    import defusedxml.ElementTree as SafeET
except ImportError:
    SafeET = None

# Reject any DTD or entity payloads prior to engine ingestion
_DISALLOWED_XML_ENTITIES = re.compile(rb"<!(?:DOCTYPE|ENTITY)\b", re.IGNORECASE)
_MAX_PERMISSIBLE_XML_SIZE = 10 * 1024 * 1024  # 10 MB limit


def parse_xml_bytes_safe(payload: bytes) -> Optional[ET.Element]:
    """Securely parses untrusted XML byte trees from system dumps without DTD or entity expansion.
    
    Guarantees protection against Billion Laughs, Quadratic Blowup, and XXE.
    """
    if not payload:
        return None

    if len(payload) > _MAX_PERMISSIBLE_XML_SIZE:
        raise ValueError(f"XML payload exceeds size cap ({len(payload)} > {_MAX_PERMISSIBLE_XML_SIZE})")

    # Defense-in-depth: Reject DTD declarations before parser entry
    if _DISALLOWED_XML_ENTITIES.search(payload):
        raise ValueError("Malformed XML: Explicit DOCTYPE and ENTITY declarations are forbidden.")

    # Find XML preamble or document root boundary
    start_idx = payload.find(b"<")
    if start_idx < 0:
        return None
    sanitized = payload[start_idx:]

    if SafeET is not None:
        # defusedxml explicitly forbids entity expansion and external DTD resolution

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T10:22:45.229Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1797416565229",
    "title": "External System XML Parsing Neutralization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pierridotite-mobile-agent-testers-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8fa996d7018584e957f6e26c6e6f4b3c599ceb50f2b13db16bfd2525fbce7056"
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
      "status": "FAIL",
      "score": 0.4,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": true,
      "opposing_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "unsupported_assumptions": [],
      "findings": [
        "DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse')"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-12-16T10:22:45.230Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "FAIL",
      "score": 0.4,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": true,
      "conflicting_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "findings": [
        "CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
      ],
      "details": []
    }
  },
  "detected_contradictions": [
    "Canonical opposition: Clashes with RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
    "Conflict with RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
  ],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "c7005fe3b0da7c97ee1c013a781925270259e49103e63fb275fe566795f88935"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
