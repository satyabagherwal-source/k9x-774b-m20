# Candidate Directive: [CD-E0CO] Stream-Bounded Zero-Disk Decompression Pipeline

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery/nuclei",
  "source_url": "https://github.com/projectdiscovery/nuclei",
  "source_version": "54543f75",
  "license": "MIT",
  "timestamp": "2026-12-19T09:17:03.432Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-projectdiscovery-nuclei",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) (Revision: `54543f75`).  
> **License**: MIT | **Timestamp**: `2026-12-19T09:17:03.432Z`  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing, inspecting, or matching untrusted compressed archive streams (ZIP, TAR, GZ, BZ2, XZ), the engine **MUST NOT** buffer the uncompressed stream to a temporary file or consume it using unbounded readers (`io.Copy`, `io.ReadAll`). The engine **MUST** wrap the raw decompression reader in an `io.LimitReader` directly streaming into pattern matchers, and **MUST** capture and report partial matches even if the trailing archive stream terminates with an `io.ErrUnexpectedEOF` or corrupted checksum footer.

**WHY**:
Writing decompressed content to temporary files exposes the application to:
1. Decompression bombs (Zip Bombs) that exhaust disk capacity or inode pools.
2. Inability to execute in read-only filesystems or environments with missing/invalid `TMPDIR` allocations.
3. Leaked file descriptors and uncleaned temporary files on unhandled error paths or panics.
4. Total loss of valid security findings when an archive has a malformed or corrupted trailer (e.g., CRC32/ISIZE mismatch) positioned after the payload matches.

**WHEN TO APPLY**:
Any static/file analysis protocol, DAST engine, or payload parser inspecting archives uploaded by untrusted sources or stored across remote endpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package fileutils

import (
	"errors"
	"io"
)

type CountingReader struct {
	Reader io.Reader
	BytesRead int64
}

func (c *CountingReader) Read(p []byte) (int, error) {
	n, err := c.Reader.Read(p)
	c.BytesRead += int64(n)
	return n, err
}

type ScanResult struct {
	Matches []string
	BytesProcessed int64
}

// StreamAndMatchBounded directly streams decompressed bytes under strict limits
func StreamAndMatchBounded(
	decompressor io.ReadCloser,
	maxSizeBytes int64,
	matchFn func(r io.Reader) ([]string, error),
) (*ScanResult, error, error) {
	defer decompressor.Close()

	var streamReader io.Reader = decompressor
	if maxSizeBytes >= 0 {
		streamReader = io.LimitReader(decompressor, maxSizeBytes)
	}

	counter := &CountingReader{Reader: streamReader}
	matches, evalErr := matchFn(counter)

	// Distinguish between critical matching errors and partial read terminations
	var readErr error
	if evalErr != nil && !errors.Is(evalErr, io.EOF) {
		readErr = evalErr
	}

	result := &ScanResult{
		Matches: matches,
		BytesProcessed: counter.BytesRead,
	}

	// Invariant: Return partial matches even if readErr is non-nil,
	// but bubble readErr so caller can increment failure metrics.
	return result, readErr, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Decompressing to temporary disk without bounding before scanning
func BadDecompressAndScan(rawReader io.Reader) error {
	tmp, err := os.CreateTemp("", "scan-*")
	if err != nil { return err }
	defer os.Remove(tmp.Name()) // PANIC or LEAK risk on failure

	// VULNERABILITY: Unbounded copy decompresses Zip Bombs to completion!
	// Will fill entire disk volume and crash the host process.
	_, err = io.Copy(tmp, rawReader)
	if err != nil {
		return err // Discards partial data, exits on trailer error
	}
	tmp.Seek(0, 0)
	return evaluate(tmp)
}
```

**VERIFICATION METHOD**:
Construct an automated test that appends 128KB of padding and a deliberately corrupted gzip footer (`footer[len-1] ^= 0xff`) after a known search token. Point `TMPDIR` to a non-existent path. Assert that the scanner successfully identifies the target token without invoking filesystem operations or aborting due to the bad footer.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:17:03.431Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671823431",
    "title": "Stream-Bounded Zero-Disk Decompression Pipeline",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "projectdiscovery/nuclei",
    "source_uri": "https://github.com/projectdiscovery/nuclei",
    "source_version": "HEAD",
    "content_hash": "f7c87aae85bf5aac036716f65ef31d8fe970bc1fe6c99329930c7198962bae27"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:17:03.431Z"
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
  "auth_token": "1dd15fd7c908e5285e708ca9ee201782bb2778bd3f68c4df1c06de5681a66f5a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
