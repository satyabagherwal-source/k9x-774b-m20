# Candidate Directive: [CD-E7Z3] Isolation of Host OS Certificate Stores in TLS Identity Import

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs-ntex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T10:56:51.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ntex-rs-ntex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs-ntex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T10:56:51.979Z`  
> **Learning ID**: `LEARN-EVO-ntex-rs-ntex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When importing PKCS#12 or X.509 private key archives into OS-native TLS stacks (specifically Windows Schannel / CryptoAPI), the runtime MUST isolate imported intermediate and leaf certificates strictly within in-memory stores. The runtime MUST NOT persist, publish, or inject untrusted intermediate certificates into system-wide certificate authorities or machine-wide stores (`Cert:\LocalMachine\CA` or `Cert:\CurrentUser\CA`). In addition, credentials acquired from in-memory contexts MUST explicitly disable out-of-band synchronous network authority lookups (`AIA` / Authority Information Access URL retrieval) during credential handle construction.

**WHY**:
Writing imported certificates to host OS stores pollutes system state, persists untrusted certificates beyond process termination, causes privilege-escalation risks if running as an elevated service, and creates side-effects across multi-tenant boundaries. Furthermore, allowing the native TLS provider to resolve missing chain issuers via synchronous AIA HTTP queries blocks the asynchronous runtime executor thread, introducing arbitrary network stalls and denial-of-service vulnerabilities during handshake initialization.

**WHEN TO APPLY**:
- Any Windows Schannel integration handling dynamic or user-supplied TLS certificates.
- Multi-tenant cloud agents importing customer TLS credentials.
- Low-latency edge TLS terminators running on Windows systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use windows_sys::Win32::Security::Authentication::Identity::{
    AcquireCredentialsHandleW, SCH_CREDENTIALS, SCH_CREDENTIALS_VERSION,
    SCH_CRED_CACHE_ONLY_URL_RETRIEVAL_ON_CREATE, SCH_CRED_MEMORY_STORE_CERT,
    SCH_USE_STRONG_CRYPTO, SECPKG_CRED_INBOUND,
};

pub unsafe fn acquire_schannel_credentials(
    cert_context_ptr: *const CERT_CONTEXT,
) -> Result<SecHandle, windows_sys::Win32::Foundation::SECURITY_STATUS> {
    let mut creds = SCH_CREDENTIALS {
        dwVersion: SCH_CREDENTIALS_VERSION,
        dwFlags: SCH_USE_STRONG_CRYPTO
            // Invariant 1: Force Schannel to search only the in-memory store attached
            // to the certificate context, never writing to or requiring Cert:\LocalMachine\CA
            | SCH_CRED_MEMORY_STORE_CERT
            // Invariant 2: Prohibit blocking AIA network fetches on runtime worker threads
            | SCH_CRED_CACHE_ONLY_URL_RETRIEVAL_ON_CREATE,
        cCreds: 1,
        paCred: &cert_context_ptr as *const _ as *mut _,
        ..std::mem::zeroed()
    };

    let mut handle = SecHandle { dwLower: 0, dwUpper: 0 };
    let status = AcquireCredentialsHandleW(
        std::ptr::null(),
        UNISP_NAME_W,
        SECPKG_CRED_INBOUND,
        std::ptr::null_mut(),
        &mut creds as *mut _ as *mut _,
        None,
        std::ptr::null_mut(),
        &mut handle,
        std::ptr::null_mut(),
    );

    if status == windows_sys::Win32::Foundation::SEC_E_OK {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:56:52.190Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797764212190",
    "title": "Isolation of Host OS Certificate Stores in TLS Identity Import",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs-ntex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "39c0794578f1a87f8efe6e925a1045cd00db6ea8e132a8f5de87c9f49bd6c927"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:56:52.190Z"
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
  "auth_token": "7633d7dabc66f155e837bef66bbfa208bf2daf71f02d0ac7681b27f28d6583a4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
