# Candidate Directive: [CD-507O] Fixed-Width Binary Encoding from Arbitrary-Precision Math

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent/opa",
  "source_url": "https://github.com/open-policy-agent/opa",
  "source_version": "c0a60c29",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T08:51:02.868Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-open-policy-agent-opa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent/opa](https://github.com/open-policy-agent/opa) (Revision: `c0a60c29`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T08:51:02.868Z`  
> **Learning ID**: `learn-github-open-policy-agent-opa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing arbitrary-precision integers (such as Go `*big.Int`) into fixed-width binary representations (e.g., IPv4/IPv6 byte arrays, cryptographic hashes, big-endian binary protocol buffers), you **MUST NOT** use trimming conversion methods (e.g., `big.Int.Bytes()`). You **MUST** explicitly populate a pre-allocated fixed-width buffer using exact length-padded zero-filling (e.g., `big.Int.FillBytes`).

**WHY**:
Mathematical integer structures strip leading zeroes because $00000001_2$ is mathematically identical to $1_2$. However, binary wire formats and system networking structures (e.g., `net.IPNet`, `net.IP`) mandate fixed byte widths (16 bytes for IPv6, 4 bytes for IPv4, 32 bytes for SHA256). Calling `.Bytes()` on an integer representing a low address (such as IPv6 `::1/128`) produces a 1-byte slice (`[]byte{0x01}`) instead of a 16-byte slice. Downstream subsystems attempting to mask, slice, or index the byte array at fixed offsets will immediately trigger out-of-bounds panics or corrupt network routing tables.

**WHEN TO APPLY**:
Any language (Go, Rust, C++) where arbitrary-precision math libraries (`math/big`, `num-bigint`, `libmpdec`) are converted into structured binary network representations, IP parsing, hardware memory structures, or cryptographic signatures.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package cidr

import (
	"errors"
	"math/big"
	"net"
)

const (
	IPv4Len = 4
	IPv6Len = 16
)

// ToFixedNetIP safely converts an arbitrary-precision integer back to a net.IP
// of fixed size, preserving all required leading zero bytes.
func ToFixedNetIP(val *big.Int, isIPv4 bool) (net.IP, error) {
	if val == nil {
		return nil, errors.New("nil big.Int value provided")
	}

	targetLen := IPv6Len
	if isIPv4 {
		targetLen = IPv4Len
	}

	// Verify bit length does not exceed target byte capacity
	if val.BitLen() > targetLen*8 {
		return nil, errors.New("integer overflow for target IP family")
	}

	// FillBytes guarantees exact length padding by writing into the provided slice
	ipBuf := make([]byte, targetLen)
	val.FillBytes(ipBuf)

	return net.IP(ipBuf), nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: NEVER rely on .Bytes() when a fixed-width binary layout is required.
func BuggyToIP(val *big.Int, isIPv4 bool) net.IP {
	// DANGER: For low address numbers (e.g. ::1/128), highestBig.Bytes() returns len == 1.
	// When passed to net.IPNet{IP: highest, Mask: net.CIDRMask(...)},
	// downstream code calling ip.To16() or masking will panic with slice bounds out of range.
	rawBytes := val.Bytes() 
	return net.IP(rawBytes)
}
```

**VERIFICATION METHOD**:
Enforce fuzz tests across lowest-value ranges (`::/128`, `::1/128`, `::2/127`) asserting length invariants:
```go
func TestIPv6LowAddressFixedLength(t *testing.T) {
	one := big.NewInt(1)
	ip, err := ToFixedNetIP(one, false)
	if err != nil {
		t.Fatalf("unexpected error: %v", err)
	}
	if len(ip) != 16 {
		t.Fatalf("expected 16 bytes for IPv6, got %d", len(ip))
	}
	if ip[15] != 1 || ip[0] != 0 {
		t.Fatalf("byte alignment corruption: %v", ip)
	}
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:51:02.866Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411062866",
    "title": "Fixed-Width Binary Encoding from Arbitrary-Precision Math",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent/opa",
    "source_uri": "https://github.com/open-policy-agent/opa",
    "source_version": "HEAD",
    "content_hash": "36501939b035215b5bb1ece14b3d5d8db262728fa43fd1999def3df7a6bc740d"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:51:02.866Z"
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
  "auth_token": "0af15c164a40d3f781fa8960c01f414be4c9ec2fd4597010878f70fb1ca35c21"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
