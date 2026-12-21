# Candidate Directive: [CD-9U9V] Keep MCP sessions alive after oversized input messages

<!-- PROVENANCE_START
{
  "source_repository": "kubeshark/kubeshark",
  "source_url": "https://github.com/kubeshark/kubeshark",
  "source_version": "2a4eb811",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T01:49:15.523Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kubeshark-kubeshark",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kubeshark/kubeshark](https://github.com/kubeshark/kubeshark) (Revision: `2a4eb811`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T01:49:15.523Z`  
> **Learning ID**: `learn-github-kubeshark-kubeshark`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cmd/mcpRunner.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kubeshark/kubeshark. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2a4eb811`: Keep MCP sessions alive after oversized input messages. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/mcpRunner.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
const maxMCPMessageSize = 1024 * 1024

	reader := bufio.NewReaderSize(s.stdin, maxMCPMessageSize+2)
	for {
		line, err := reader.ReadSlice('\n')
		oversized := err == bufio.ErrBufferFull
		if oversized {
			// Drain the whole frame without retaining it or parsing its tail as a request.
			for err == bufio.ErrBufferFull {
				_, err = reader.ReadSlice('\n')
			}
		} else if bytes.HasSuffix(line, []byte("\n")) {
			line = line[:len(line)-1]
			line = bytes.TrimSuffix(line, []byte("\r"))
		switch {
		case oversized || len(line) > maxMCPMessageSize:
			s.sendError(nil, -32600, "Invalid Request", fmt.Sprintf("Message exceeds %d-byte limit", maxMCPMessageSize))
		case len(line) > 0:
			var req jsonRPCRequest
			if parseErr := json.Unmarshal(line, &req); parseErr != nil {
				s.sendError(nil, -32700, "Parse error", parseErr.Error())
			} else {
				s.handleRequest(&req)
			}
		if err != nil {
			if err != io.EOF {
				writeErrorToStderr("[kubeshark-mcp] Input error: %v", err)
			}
			return
		}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	scanner := bufio.NewScanner(s.stdin)
	// Increase buffer size for large messages
	buf := make([]byte, 1024*1024)
	scanner.Buffer(buf, len(buf))

	for scanner.Scan() {
		line := scanner.Text()
		if line == "" {
			continue
		var req jsonRPCRequest
		if err := json.Unmarshal([]byte(line), &req); err != nil {
			s.sendError(nil, -32700, "Parse error", err.Error())
			continue
		s.handleRequest(&req)
	}

	// Check for scanner errors (e.g., stdin closed, read errors)
	if err := scanner.Err(); err != nil {
		writeErrorToStderr("[kubeshark-mcp] Scanner error: %v", err)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2a4eb811` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T01:49:15.521Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797817755521",
    "title": "Keep MCP sessions alive after oversized input messages",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kubeshark/kubeshark",
    "source_uri": "https://github.com/kubeshark/kubeshark",
    "source_version": "HEAD",
    "content_hash": "fa72c6cd583c03fcf536c4dd7328e2c9140b774c2e9dfc6dc6124c4d820f4597"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-21T01:49:15.521Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "57fee663e35a321791e64508ac05ad50b8373cc1bede62aede0356766e51c6f1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
