# Candidate Directive: [CD-8RUE] ssh/tailssh: don't switch host keys when OpenSSH creates new ones

<!-- PROVENANCE_START
{
  "source_repository": "tailscale/tailscale",
  "source_url": "https://github.com/tailscale/tailscale",
  "source_version": "bf353f97",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-03T20:26:05.942Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tailscale-tailscale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tailscale/tailscale](https://github.com/tailscale/tailscale) (Revision: `bf353f97`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-03T20:26:05.942Z`  
> **Learning ID**: `learn-github-tailscale-tailscale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `ssh/tailssh/hostkeys.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tailscale/tailscale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bf353f97`: ssh/tailssh: don't switch host keys when OpenSSH creates new ones. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `ssh/tailssh/hostkeys.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// testHookSystemHostKeyFile is systemHostKeyFile, replaceable by tests.
var testHookSystemHostKeyFile = systemHostKeyFile

// hostKeysMu guards hostKeysByRoot.
var hostKeysMu sync.Mutex

// hostKeysByRoot caches the host keys loaded by [getHostKeys], keyed by var
// root.
var hostKeysByRoot map[string][]ssh.Signer

// getHostKeys returns the SSH host keys. For each key type, it uses the
// Tailscale-specific key in varRoot if one was previously generated, else the
// system's OpenSSH key if readable (see systemHostKeyFile), else it generates
// a Tailscale-specific key.
//
// Peers only learn this node's host keys from Hostinfo, so the keys must not
// change underneath them. On macOS, launchd's sshd-keygen-wrapper creates
// missing system host keys on any TCP connection to port 22, so preferring
// system keys over previously generated ones would switch keys long after
// they were advertised.
//
// The keys are loaded once per varRoot and then cached for the life of the
// process, so system keys regenerated on disk take effect (and are
// advertised) only when tailscaled restarts.
	hostKeysMu.Lock()
	defer hostKeysMu.Unlock()
	if keys, ok := hostKeysByRoot[varRoot]; ok {
		ret
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// getHostKeys returns the SSH host keys, using the system's OpenSSH keys when
// they are readable (see systemHostKeyFile) and generating Tailscale-specific
// keys as needed.
	return getTailscaleHostKeys(varRoot, existing)
		filename := systemHostKeyFile(typ)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bf353f97` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T20:26:05.940Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796329565940",
    "title": "ssh/tailssh: don't switch host keys when OpenSSH creates new ones",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tailscale/tailscale",
    "source_uri": "https://github.com/tailscale/tailscale",
    "source_version": "HEAD",
    "content_hash": "96b8f2a70d314499eff9eb6e88e441db3dfc24d93bb5b579f38e3a4c25a460b6"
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
        "Harvested/verified timestamp recorded: 2026-12-03T20:26:05.940Z"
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
  "auth_token": "15c1f6b5a7eb83b0207658e6cfd990dde0b213b01e927acc1cec48c9fe1dd301"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
