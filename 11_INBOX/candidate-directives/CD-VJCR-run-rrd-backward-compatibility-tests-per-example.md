# Candidate Directive: [CD-VJCR] Run RRD backward-compatibility tests per example

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io/rerun",
  "source_url": "https://github.com/rerun-io/rerun",
  "source_version": "a95b99cd",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T07:44:21.436Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rerun-io-rerun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io/rerun](https://github.com/rerun-io/rerun) (Revision: `a95b99cd`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T07:44:21.436Z`  
> **Learning ID**: `learn-github-rerun-io-rerun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/rust/re_integration_test/tests/integration/rrd_bw_compat_test.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rerun-io/rerun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a95b99cd`: Run RRD backward-compatibility tests per example. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/rust/re_integration_test/tests/integration/rrd_bw_compat_test.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Expected `(example_name, message_substring)` notification pairs.
/// A test fails if any entry for its example is never triggered, so entries are removed
const EXPECTED_NOTIFICATIONS: &[(&str, &str)] = &[];
        .prefix(".rrd-download-")
/// Load an example `.rrd` from the previous release into the current viewer.
/// Asserts that loading and rendering do not panic, checks notifications, and verifies the snapshot.
async fn run_bw_compat_example(example_name: &str) {
    let rrd_path = cache_dir.join(format!("{example_name}.rrd"));
    if !rrd_path.exists() {
        let manifest = fetch_example_manifest(&client, &version).await;
        let entry = manifest
            .iter()
            .find(|entry| entry.name == example_name)
            .unwrap_or_else(|| {
                panic!("Example {example_name:?} not found in manifest for version {version}")
            });
        eprintln!("Downloading {example_name}.rrd ({version})…");
        download(&client, &entry.rrd_url, &rrd_path).await;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use egui_kittest::SnapshotResults;
use futures::StreamExt as _;
/// Maximum number of concurrent downloads.
const DOWNLOAD_CONCURRENCY: usize = 8;

/// Prefix used for in-flight download temp files in the cache directory.
const DOWNLOAD_TEMP_PREFIX: &str = ".rrd-download-";

/// Notification messages that are expected to be triggered by at least one example.
/// The test fails if any of these is never triggered, so that entries are removed
const EXPECTED_NOTIFICATIONS: &[&str] = &[];
        .prefix(DOWNLOAD_TEMP_PREFIX)
/// Ensure a single example is cached at `path`, downloading it if missing.
async fn ensure_rrd_cached(
    client: &reqwest::Client,
    entry: &ManifestEntry,
    path: &Path,
    version: &str,
) {
    if path.exists() {
        return;
    }
    eprintln!("Downloading {}.rrd ({version})…", entry.name);
    download(client, &entry.rrd_url, path).await;
}

/// Load example .rrd files from the previous release into the current viewer.
/// Asserts:
/// - No panics during load + render
/// - At least one .rrd was downloaded and loaded
/// - A snapshot is saved for each example (for visual review)
#[tokio::test(flavor = "multi_thread")]
async fn test_old_rrds_in_curr
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a95b99cd` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T07:44:21.433Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797234261433",
    "title": "Run RRD backward-compatibility tests per example",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io/rerun",
    "source_uri": "https://github.com/rerun-io/rerun",
    "source_version": "HEAD",
    "content_hash": "f9217aa3ecd83a63eb8af362434b5e17e451b4b882abc0f3f918a70c98091f3a"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T07:44:21.433Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "eea1229f7ddc192fef8c3688757f04ddd8d36f3e6d69cbc0a0ca05bb022432a6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
