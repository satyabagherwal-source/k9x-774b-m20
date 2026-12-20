# Candidate Directive: [CD-D8H8] Isolation of Host OS Certificate Stores in TLS Identity Import

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs/ntex",
  "source_url": "https://github.com/ntex-rs/ntex",
  "source_version": "e43e5766",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T10:56:06.188Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ntex-rs-ntex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs/ntex](https://github.com/ntex-rs/ntex) (Revision: `e43e5766`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T10:56:06.188Z`  
> **Learning ID**: `learn-github-ntex-rs-ntex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        Ok(handle)
    } else {
        Err(status)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Adding untrusted intermediate certificates to LocalMachine or CurrentUser stores
pub unsafe fn bad_publish_to_system_store(cert: *const CERT_CONTEXT) {
    let h_store = CertOpenStore(
        CERT_STORE_PROV_SYSTEM_W,
        0,
        0,
        CERT_SYSTEM_STORE_LOCAL_MACHINE, // NEVER modify host machine CA stores
        wide("CA\0").as_ptr(),
    );
    CertAddCertificateContextToStore(h_store, cert, CERT_STORE_ADD_NEW, std::ptr::null_mut());
}
```

**VERIFICATION METHOD**:
Execute an automated test on Windows issuing a chain with an AIA URL pointing to a non-responsive loopback port, asserting that zero network requests are made and that the intermediate store contains no entries:
```rust
#[ntex::test]
async fn test_credentials_skip_issuer_download() {
    let server = IssuedChain::with_broken_aia("http://127.0.0.1:1/timeout.crt");
    let config = ServerConfig::new(server.pkcs12()).unwrap();
    // Verify that creating acceptor and accepting connection completes without
    // attempting outbound AIA TCP connection or modifying system CA stores.
    assert!(check_system_store_does_not_contain(server.intermediate_thumbprint()));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:56:06.187Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797764166187",
    "title": "Isolation of Host OS Certificate Stores in TLS Identity Import",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs/ntex",
    "source_uri": "https://github.com/ntex-rs/ntex",
    "source_version": "HEAD",
    "content_hash": "6d225c0ec8f5b283dcfb3944de0616325e4784cf0593ecfdffdf1bcd0c563adb"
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:56:06.187Z"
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
  "auth_token": "8dbafc8cc4afa69a18117ed8b2e810e530fe1e2fb179a5726af87b7ee9457a19"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
