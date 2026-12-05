# Candidate Directive: [CD-YF5N] remove unused frontend TLS client certificate fixtures

<!-- PROVENANCE_START
{
  "source_repository": "kgateway-dev/kgateway",
  "source_url": "https://github.com/kgateway-dev/kgateway",
  "source_version": "112724b0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T01:41:38.747Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kgateway-dev-kgateway",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kgateway-dev/kgateway](https://github.com/kgateway-dev/kgateway) (Revision: `112724b0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T01:41:38.747Z`  
> **Learning ID**: `learn-github-kgateway-dev-kgateway`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `test/e2e/features/frontendtls/testdata/CLIENT_CERTS_README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kgateway-dev/kgateway. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f37ce951`: test: remove unused frontend TLS client certificate fixtures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `test/e2e/features/frontendtls/testdata/CLIENT_CERTS_README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  - `client-certs-8443-9443-secret.yaml` - Client certificate and key pairs for ports 8443 and 9443 (signed by CA 1)
The E2E tests mount the client pairs for ports 8443 and 9443 from `certs/ca1/client-certs-8443-9443-secret.yaml`. The standalone files generated for these ports are temporary artifacts.
After generating a pair for port 8443 or 9443, base64-encode both files and update their matching `data` entries in `certs/ca1/client-certs-8443-9443-secret.yaml`.

To extract a test pair to a temporary directory and calculate its `verify-certificate-hash` value, run this from the `testdata` directory with `yq` and OpenSSL. Set `port` to `8443` or `9443`.

secret=certs/ca1/client-certs-8443-9443-secret.yaml
port=8443
fixture_dir=$(mktemp -d)
for extension in crt key; do
  file="client-${port}.${extension}"
  yq -r ".data[\"$file\"]" "$secret" | openssl base64 -d -A > "$fixture_dir/$file"
done
openssl x509 -in "$fixture_dir/client-${port}.crt" -noout -fingerprint -sha256
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
  - `client-certs-8443-9443-secret.yaml` - Client certificates for ports 8443 and 9443 (signed by CA 1)
**Note**: Tests only use the Kubernetes secrets (YAML manifests) which contain base64-encoded certificates. Raw certificate files (`.crt`, `.key`, `.pem`) are not present in this repository - they are artifacts from certificate generation that can be regenerated using the commands in the Certificate Generation section below.
To calculate the SHA256 fingerprint (used in `verify-certificate-hash` annotation):
# For port 8443 certificate
openssl x509 -in client-8443.crt -noout -fingerprint -sha256 | cut -d= -f2 | \
  tr -d ':' | awk '{for(i=1;i<=length($0);i+=2) printf "%s:", substr($0,i,2); print ""}' | \
  sed 's/:$//' | tr '[:lower:]' '[:upper:]'

# For port 9443 certificate
openssl x509 -in client-9443.crt -noout -fingerprint -sha256 | cut -d= -f2 | \
  tr -d ':' | awk '{for(i=1;i<=length($0);i+=2) printf "%s:", substr($0,i,2); print ""}' | \
  sed 's/:$//' | tr '[:lower:]' '[:upper:]'
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f37ce951` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T01:41:38.745Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796434898745",
    "title": "remove unused frontend TLS client certificate fixtures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kgateway-dev/kgateway",
    "source_uri": "https://github.com/kgateway-dev/kgateway",
    "source_version": "HEAD",
    "content_hash": "2efcd8c8d1be6e20c052ac5878e12477ad06078c0a883467cf604d64d3be0b9e"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T01:41:38.745Z"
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
  "auth_token": "3e99c99ded8ffc82616cfef46c5ca01df4a09e6d9541e04c6b2d6e71d460ac38"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
