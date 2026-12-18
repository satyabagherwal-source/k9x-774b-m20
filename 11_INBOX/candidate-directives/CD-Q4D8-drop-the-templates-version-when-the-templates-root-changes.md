# Candidate Directive: [CD-Q4D8] drop the templates version when the templates root changes

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery/nuclei",
  "source_url": "https://github.com/projectdiscovery/nuclei",
  "source_version": "344004b8",
  "license": "MIT",
  "timestamp": "2026-12-18T19:54:39.644Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-projectdiscovery-nuclei",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) (Revision: `344004b8`).  
> **License**: MIT | **Timestamp**: `2026-12-18T19:54:39.644Z`  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/catalog/config/nucleiconfig.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `563f2d59`: config): drop the templates version when the templates root changes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/catalog/config/nucleiconfig.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	disableUpdates        bool     `json:"-"` // disable updates both version check and template updates
	templatesDirCanonical string   `json:"-"` // resolved active templates root
	configDir             string   `json:"-"` //  Nuclei Global Config Directory
	stateDir              string   `json:"-"` // Restart-persistent operational state
	cacheDir              string   `json:"-"` // Regenerable cached data
	dataHome              string   `json:"-"` // User template data
	dataDirs              []string `json:"-"` // Template data, in preference order
	debugArgs             []string `json:"-"` // debug args
	initializationErr     error    `json:"-"`
	resolvedPath := containmentPath(templatePath)

	if strings.TrimSpace(c.templatesRoot()) == "" {
		// The provider directories only exist under a root, so there is nothing
		// to classify a template against.
		return false
	// The provider directories sit under the root the catalog opens. The cached
	// fields are written when the root is configured, so a symlink retargeted
	// since then would leave them pointing at the old target: the root is asked
	// again here, the same way the containment check asks it.
	root := c.GetTemplateDir()

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	disableUpdates    bool     `json:"-"` // disable updates both version check and template updates
	configDir         string   `json:"-"` //  Nuclei Global Config Directory
	stateDir          string   `json:"-"` // Restart-persistent operational state
	cacheDir          string   `json:"-"` // Regenerable cached data
	dataHome          string   `json:"-"` // User template data
	dataDirs          []string `json:"-"` // Template data, in preference order
	debugArgs         []string `json:"-"` // debug args
	initializationErr error    `json:"-"`
	customDirs := []string{
		c.CustomS3TemplatesDirectory,
		c.CustomGitHubTemplatesDirectory,
		c.CustomGitLabTemplatesDirectory,
		c.CustomAzureTemplatesDirectory,
	for _, dir := range customDirs {
		if dir != "" && filepathutil.IsPathWithinDirectory(templatePath, dir) {
	if c.TemplatesDirectory == "" {
		return false
	return !filepathutil.IsPathWithinDirectory(templatePath, c.TemplatesDirectory)
	val, _ := filepath.Abs(c.TemplatesDirectory)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `563f2d59` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T19:54:39.642Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797623679642",
    "title": "drop the templates version when the templates root changes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "projectdiscovery/nuclei",
    "source_uri": "https://github.com/projectdiscovery/nuclei",
    "source_version": "HEAD",
    "content_hash": "51d2436ce411d2a80d2c87c278e71edc56b865d139681301aaed781c09599e5f"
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
        "Harvested/verified timestamp recorded: 2026-12-18T19:54:39.642Z"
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
  "auth_token": "4ba7a3a64ad3ed379e1246957404db68b87dbc6dd0ee40d7d3f5c7a222bb3b72"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
