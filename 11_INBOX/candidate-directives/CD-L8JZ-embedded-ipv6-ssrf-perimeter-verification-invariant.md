# Candidate Directive: [CD-L8JZ] Embedded-IPv6 SSRF Perimeter Verification Invariant

<!-- PROVENANCE_START
{
  "source_repository": "nasiko-labs-nasiko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:17.750Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nasiko-labs-nasiko-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nasiko-labs-nasiko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:17.750Z`  
> **Learning ID**: `LEARN-EVO-nasiko-labs-nasiko-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Perimeter firewalls, outbound proxies, and fetch clients MUST NOT determine whether an IPv6 address is safe for public egress without unpacking embedded, mapped, or translated IPv4 addresses (including IPv4-mapped, IPv4-compatible, NAT64 Well-Known `64:ff9b::/96`, Local-Use NAT64 `64:ff9b:1::/48`, 6to4 `2002::/16`, and Teredo `2001:0::/32`). Any unpacked IPv4 address MUST run through canonical private, loopback, link-local, and reserved (`240.0.0.0/4`) subnet validations.

**WHY**:
Modern dual-stack environments and DNS64 systems automatically synthesize IPv6 addresses from IPv4 addresses. An attacker requesting an internal metadata endpoint like `169.254.169.254` can bypass standard IPv4 blocklists by requesting `64:ff9b::a9fe:a9fe` (NAT64) or `2002:a9fe:a9fe::` (6to4). A parser that only evaluates the raw IPv6 address allows SSRF traffic to reach internal VPC addresses and cloud instance metadata services (IMDS).

**WHEN TO APPLY**:
Apply to all network proxies, webhook dispatchers, MCP server connectors, agent tool sandboxes, and outbound HTTP/WebSocket clients across Rust, Go, Python, and TypeScript systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::net::{IpAddr, Ipv4Addr, Ipv6Addr};

pub fn is_never_public_ip(ip: IpAddr) -> bool {
    if ip.is_unspecified() || ip.is_multicast() {
        return true;
    }
    match ip {
        IpAddr::V4(v4) => is_forbidden_v4(v4),
        IpAddr::V6(v6) => {
            let s = v6.segments();
            // Block IPv6 link-local (fe80::/10)
            if (s[0] & 0xffc0) == 0xfe80 {
                return true;
            }
            // Block Local-use NAT64 (64:ff9b:1::/48, RFC 8215)
            if s[0] == 0x64 && s[1] == 0xff9b && s[2] == 1 {
                return true;
            }
            // If IPv6 embeds an IPv4 target, unpack and evaluate the IPv4 address
            if let Some(v4) = extract_embedded_ipv4(v6) {
                return is_forbidden_v4(v4);
            }
            false
        }
    }
}

fn is_forbidden_v4(v4: Ipv4Addr) -> bool {
    let [a, b, ..] = v4.octets();
    // 0.0.0.0/8 (Current network), RFC 1122
    // 240.0.0.0/4 (Reserved / Future Use, RFC 1112, includes 255.255.255.255 broadcast)
    // 198.18.0.0/15 (Benchmarking, RFC 2544)
    if a == 0 || a >= 240 || (a == 198 && (b & 0xfe) == 18) {
        return true;
    }
    // Loopback, Private RFC 1918, Link-Local RFC 3927 (169.254.0.0/16)
    v4.is_loopback() || v4.is_private() || v4.is_link_local()
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:31:17.899Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459477899",
    "title": "Embedded-IPv6 SSRF Perimeter Verification Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nasiko-labs-nasiko-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a4a44a9a85c761ae1b9549372cd444ab3d465d4dd892bd68e875dc6b57d3f045"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:31:17.900Z"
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
  "auth_token": "c395b9bec44b01d41093cee1c9f2eb0d696dd7b4811bfa555700ddfcd3ac4c9b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
