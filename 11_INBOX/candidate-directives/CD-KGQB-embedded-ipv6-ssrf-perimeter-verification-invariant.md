# Candidate Directive: [CD-KGQB] Embedded-IPv6 SSRF Perimeter Verification Invariant

<!-- PROVENANCE_START
{
  "source_repository": "Nasiko-Labs/nasiko",
  "source_url": "https://github.com/Nasiko-Labs/nasiko",
  "source_version": "983e2188",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T08:30:41.843Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nasiko-labs-nasiko",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) (Revision: `983e2188`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T08:30:41.843Z`  
> **Learning ID**: `learn-github-nasiko-labs-nasiko`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

fn extract_embedded_ipv4(v6: Ipv6Addr) -> Option<Ipv4Addr> {
    let s = v6.segments();
    let from_u16 = |hi: u16, lo: u16| {
        Ipv4Addr::from(((hi as u32) << 16) | (lo as u32))
    };

    // IPv4-mapped (::ffff:0:0/96) and IPv4-compatible (::/96)
    if let Some(v4) = v6.to_ipv4() {
        return Some(v4);
    }
    // Well-Known Prefix NAT64 (64:ff9b::/96, RFC 6052)
    if s[..6] == [0x64, 0xff9b, 0, 0, 0, 0] {
        return Some(from_u16(s[6], s[7]));
    }
    // 6to4 encapsulation (2002::/16, RFC 3056) -> 2002:V4ADDR::/48
    if s[0] == 0x2002 {
        return Some(from_u16(s[1], s[2]));
    }
    // Teredo tunneling (2001:0::/32, RFC 4380) -> client IPv4 is inverted in last 32 bits
    if s[0] == 0x2001 && s[1] == 0 {
        return Some(from_u16(!s[6], !s[7]));
    }
    None
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER do simple string-based prefix filtering or naive v6.to_ipv4() checks
pub fn unsafe_is_public(ip: IpAddr) -> bool {
    match ip {
        IpAddr::V4(v4) => !v4.is_private() && !v4.is_loopback(),
        // VULNERABLE: Bypasses NAT64 (64:ff9b::/96), 6to4, and Teredo encapsulation
        IpAddr::V6(v6) => !v6.is_loopback() && v6.to_ipv4_mapped().is_none(),
    }
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn test_embedded_ipv6_ssrf_shield() {
    let blocked = [
        "::ffff:169.254.169.254",            // IPv4-mapped AWS IMDS
        "64:ff9b::a9fe:a9fe",                 // NAT64 AWS IMDS (169.254.169.254)
        "64:ff9b::10.0.0.1",                  // NAT64 RFC1918
        "64:ff9b:1::8.8.8.8",                 // Local-use NAT64
        "2002:a9fe:a9fe::1",                  // 6to4 AWS IMDS
        "2001:0:4136:e378:8000:63bf:5601:5601",// Teredo mapping to private range
        "240.0.0.1",                          // Class E reserved
    ];
    for addr in blocked {
        assert!(is_never_public_ip(addr.parse().unwrap()), "Must block {addr}");
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:30:41.841Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459441841",
    "title": "Embedded-IPv6 SSRF Perimeter Verification Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Nasiko-Labs/nasiko",
    "source_uri": "https://github.com/Nasiko-Labs/nasiko",
    "source_version": "HEAD",
    "content_hash": "d672e2b0418b22b90d81db8ff125e8de45782e27312bb15801d16f5b11ad7b85"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:30:41.841Z"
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
  "auth_token": "a598ba11e263cd65a8345a5b5222b25150baca185e2f11d39f5f83ef934f1dd8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
