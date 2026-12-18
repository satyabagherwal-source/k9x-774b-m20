# Candidate Directive: [CD-BGF5] Multi-Resource Stream Cleanup Aggregator

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "ddd7a848",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:31:24.641Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `ddd7a848`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:31:24.641Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When wrapping layered or chained I/O reader streams (e.g., standard file readers wrapped in decompression readers like `gzip.Reader`), every underlying `io.Closer` resource initialized during the setup MUST be encapsulated in an atomic multi-closer collection. Consumers MUST NOT discard intermediary file descriptors or closers upon chain instantiation. If an error occurs midway through wrapper instantiation, all previously opened descriptors MUST be closed before returning.

**WHY**:
Wrapping an `os.File` in a `bufio.Reader` and then into a `gzip.Reader` creates two distinct cleanup paths: `gzip.Reader.Close()` cleans up internal decompression state, but does not close the underlying OS file descriptor. Conversely, closing only the `os.File` can leak compressor/decompressor buffer pools. Failing to close opened handles during decompression initialization errors leaks OS file descriptors, leading to system descriptor exhaustion (`EMFILE: too many open files`).

**WHEN TO APPLY**:
Applies to archive handlers, artifact unpackers, tarball extractors, and decompression utilities chaining `io.Reader` or `io.Writer` instances.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
type multiCloser struct {
	io.Reader
	closers []io.Closer
}

func (mc *multiCloser) Close() error {
	var errs []error
	// Close in reverse order of acquisition (LIFO)
	for i := len(mc.closers) - 1; i >= 0; i-- {
		if err := mc.closers[i].Close(); err != nil {
			errs = append(errs, err)
		}
	}
	return errors.Join(errs...)
}

func OpenFile(fileName string) (io.ReadCloser, error) {
	f, err := os.Open(fileName)
	if err != nil {
		return nil, fmt.Errorf("unable to open file: %w", err)
	}

	mc := &multiCloser{
		closers: []io.Closer{f},
	}

	br := bufio.NewReader(f)
	mc.Reader = br

	if isGzipStream(br) {
		gzr, err := gzip.NewReader(br)
		if err != nil {
			// CRITICAL: Clean up already-opened OS file descriptor before returning
			_ = f.Close()
			return nil, fmt.Errorf("failed to open gzip stream: %w", err)
		}
		mc.Reader = gzr
		mc.closers = append(mc.closers, gzr)
	}

	return mc, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// LEAK ANTI-PATTERN: Returning the gzip.Reader directly abandons the os.File closer
func OpenFileLeaky(fileName string) (io.ReadCloser, error) {
	f, err := os.Open(fileName)
	if err != nil {
		return nil, err
	}
	br := bufio.NewReader(f)
	if isGzipStream(br) {
		gzr, err := gzip.NewReader(br)
		if err != nil {
			return nil, err // Leaks f!
		}
		return gzr, nil // Closing gzr does NOT close f! Leaks file descriptor.
	}
	return f, nil
}
```

**VERIFICATION METHOD**:
Implement leak detection tests that verify file descriptor recycling over thousands of invocations using an OS-level file handle check or runtime mock:
```go
func TestOpenFile_DescriptorLeak(t *testing.T) {
	for i := 0; i < 2000; i++ {
		rc, err := OpenFile("testdata/sample.gz")
		require.NoError(t, err)
		require.NoError(t, rc.Close())
	}
	// Assert no EMFILE error encountered
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:24.640Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582684640",
    "title": "Multi-Resource Stream Cleanup Aggregator",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "ead0184c14079c70f80961f022f08ee946e8391e25ca376864be6fcdcaf560b5"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:24.640Z"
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
  "auth_token": "2d5611c4fe3bf9c348b01d625492e768d15a02e77c4c8e4e98ea784cc22edbe6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
