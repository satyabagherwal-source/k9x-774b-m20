# Candidate Directive: [CD-77WG] Fixed-Width Binary Encoding from Arbitrary-Precision Math

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent-opa-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:52:45.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-open-policy-agent-opa-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent-opa-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:52:45.970Z`  
> **Learning ID**: `LEARN-EVO-open-policy-agent-opa-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:52:46.143Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411166143",
    "title": "Fixed-Width Binary Encoding from Arbitrary-Precision Math",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent-opa-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bcdffae5504beb021edda309a3d30d4d12f8f9d14fb1d2245767dea659785d9c"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:52:46.143Z"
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
  "auth_token": "544ac806eefd74a93c0a7099b0ec8d98a731c033f189ecc48a9991c65daed66d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
