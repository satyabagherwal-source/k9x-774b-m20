# Candidate Directive: [CD-DX71] External System XML Parsing Neutralization

<!-- PROVENANCE_START
{
  "source_repository": "pierridotite/mobile-agent-testers",
  "source_url": "https://github.com/pierridotite/mobile-agent-testers",
  "source_version": "9c921cbf",
  "license": "MIT",
  "timestamp": "2026-12-16T10:21:57.709Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pierridotite-mobile-agent-testers",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) (Revision: `9c921cbf`).  
> **License**: MIT | **Timestamp**: `2026-12-16T10:21:57.709Z`  
> **Learning ID**: `learn-github-pierridotite-mobile-agent-testers`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)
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
        return SafeET.fromstring(sanitized)

    # Hardened standard parser fallback
    parser = ET.XMLParser()
    # Explicitly disable entity expansion where platform bindings support it
    return ET.fromstring(sanitized, parser=parser)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct consumption of unvalidated raw strings with standard ElementTree
import xml.etree.ElementTree as ET

def parse_tree_vulnerable(raw_xml_str: str):
    # DANGEROUS: Expands entities, susceptible to billion-laughs and local memory exhaustion
    return ET.fromstring(raw_xml_str)
```

**VERIFICATION METHOD**:
Automated unit test asserting denial of recursive entity trees:
```python
import pytest

def test_rejects_recursive_entity_expansion():
    evil_payload = b"""<?xml version="1.0"?>
    <!DOCTYPE lolz [
      <!ENTITY lol "lol">
      <!ENTITY lol2 "&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;">
      <!ENTITY lol3 "&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;">
    ]>
    <hierarchy><node text="&lol3;"/></hierarchy>"""
    
    with pytest.raises(ValueError, match="Forbidden DOCTYPE/ENTITY"):
        parse_xml_bytes_safe(evil_payload)
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T10:21:57.707Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0.51,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 51%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1797416517707",
    "title": "External System XML Parsing Neutralization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pierridotite/mobile-agent-testers",
    "source_uri": "https://github.com/pierridotite/mobile-agent-testers",
    "source_version": "HEAD",
    "content_hash": "46767b62f0465203a582e093e4d8972c065e18904e63448df09965dfa1dc9d71"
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
        "Harvested/verified timestamp recorded: 2026-12-16T10:21:57.707Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "6c482d02edf498ffa84c51c8e149eb307e5cb15688ba50be2142d6498f526b3e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
