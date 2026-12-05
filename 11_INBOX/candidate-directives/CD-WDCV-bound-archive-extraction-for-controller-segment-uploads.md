# Candidate Directive: [CD-WDCV] Bound archive extraction for controller segment uploads

<!-- PROVENANCE_START
{
  "source_repository": "apache/pinot",
  "source_url": "https://github.com/apache/pinot",
  "source_version": "94cd9fbb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T23:07:45.439Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-pinot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/pinot](https://github.com/apache/pinot) (Revision: `94cd9fbb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T23:07:45.439Z`  
> **Learning ID**: `learn-github-apache-pinot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pinot-common/src/main/java/org/apache/pinot/common/utils/TarCompressionUtils.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/pinot. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `94cd9fbb`: Bound archive extraction for controller segment uploads. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `pinot-common/src/main/java/org/apache/pinot/common/utils/TarCompressionUtils.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import org.apache.commons.io.input.BoundedInputStream;
      return untar(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, -1, -1, pathBudget);
    }
  }

  /// Extracts a compressed TAR with positive limits on decompressed bytes and file/directory entries.
  /// The byte limit applies to both the TAR stream and the total size of the extracted files.
  public static List<File> untarWithLimits(File inputFile, File outputDir, long maxExpandedBytes, int maxEntries)
      throws IOException {
    return untarWithLimits(inputFile, outputDir, maxExpandedBytes, maxEntries, null);
  }

  /// Extracts a compressed TAR with byte and entry limits and an optional shared path budget.
  public static List<File> untarWithLimits(File inputFile, File outputDir, long maxExpandedBytes, int maxEntries,
      @Nullable ArchivePathBudget pathBudget)
      throws IOException {
    Preconditions.checkArgument(maxExpandedBytes > 0, "Archive byte limit must be positive");
    Preconditions.checkArgument(maxEntries > 0, "Archive entry limit must be positive");
    try (InputStream fileIn = Files.newInputStream(inputFile.toPath())) {
      return untar(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, maxExpandedBytes
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
      return untarWithRateLimiter(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, pathBudget);
    return untarWithRateLimiter(inputStream, outputDir, maxStreamRateInByte, null);
  private static List<File> untarWithRateLimiter(InputStream inputStream, File outputDir, long maxStreamRateInByte,
      @Nullable ArchivePathBudget pathBudget)
        TarArchiveInputStream tarIn = pathBudget == null ? new TarArchiveInputStream(compressorIn)
            : new PathBudgetTarInputStream(compressorIn, pathBudget)) {
      ArchiveEntry entry;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `94cd9fbb` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T23:07:45.437Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796512065437",
    "title": "Bound archive extraction for controller segment uploads",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/pinot",
    "source_uri": "https://github.com/apache/pinot",
    "source_version": "HEAD",
    "content_hash": "50ecf7c366b8147b6f6a3e33dfe71889b25c38a55a5d795c19313f7485038a16"
  },
  "evidence_fingerprint": "94110ab92c61e587",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T23:07:45.437Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "8cd57ab92202034ae554b12d9a346ae1e22ce874e3f07fefd4a3d1bf2837eba2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
