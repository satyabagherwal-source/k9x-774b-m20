# Candidate Directive: [CD-U9OH] In-Memory Virtual Filesystem Traversal Sandboxing

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "131ecc42",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:17:00.545Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `131ecc42`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:17:00.545Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing file-reading functions (`file()`, `templatefile()`, `open()`) inside static analysis parsers or interpreters, the target filesystem MUST be passed as an abstract `fs.FS` scoped strictly to the scan target base directory. Function execution MUST NOT directly call host `os.Open` or use unresolved `filepath.Join` that can escape above `.` via directory traversal tokens (`../`).

**WHY**:
Static analysis tools are frequently executed against untrusted user pull requests or arbitrary repositories. If an IaC evaluation function evaluates a path like `file("../../../etc/passwd")` directly via host OS primitives, the scanner becomes an arbitrary local file inclusion (LFI) vector, exfiltrating host credentials or scanner secrets into scan result reports.

**WHEN TO APPLY**:
Any static code parser, template evaluation engine, AST interpreter, or mock execution runtime (Terraform, Helm, Jinja, CloudFormation) that parses user-supplied code referencing external filesystem paths.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package funcs

import (
	"errors"
	"io/fs"
	"path/filepath"
	"strings"

	"github.com/zclconf/go-cty/cty"
	"github.com/zclconf/go-cty/cty/function"
)

// MakeSafeFileReadFunc enforces virtual filesystem constraints
func MakeSafeFileReadFunc(targetFS fs.FS, baseDir string) function.Function {
	return function.New(&function.Spec{
		Params: []function.Parameter{
			{
				Name: "path",
				Type: cty.String,
			},
		},
		Type: function.StaticReturnType(cty.String),
		Impl: func(args []cty.Value, retType cty.Type) (cty.Value, error) {
			relPath := args[0].AsString()
			
			// Clean path to eliminate ./ and internal ../
			cleanRel := filepath.Clean(filepath.Join(baseDir, relPath))
			
			// Invariant: Path must not break outside root directory
			if strings.HasPrefix(cleanRel, "..") || filepath.IsAbs(relPath) {
				return cty.NilVal, errors.New("no file exists at specified path: traversal outside scan root blocked")
			}

			// Must read exclusively through the sandboxed virtual fs.FS
			b, err := fs.ReadFile(targetFS, cleanRel)
			if err != nil {
				return cty.NilVal, errors.New("no file exists at specified path")
			}

			return cty.StringVal(string(b)), nil
		},
	})
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Direct OS calls and unverified string paths
func MakeVulnerableFileFunc(baseDir string) function.Function {
	return function.New(&function.Spec{
		Params: []function.Parameter{{Name: "path", Type: cty.String}},
		Type:   function.StaticReturnType(cty.String),
		Impl: func(args []cty.Value, retType cty.Type) (cty.Value, error) {
			// CRITICAL FLAW: Reads directly from host OS disk; allows ../../../etc/shadow
			targetPath := filepath.Join(baseDir, args[0].AsString())
			data, err := os.ReadFile(targetPath) 
			if err != nil {
				return cty.NilVal, err
			}
			return cty.StringVal(string(data)), nil
		},
	})
}
```

**VERIFICATION METHOD**:
Enforce automated path traversal unit testing asserting rejection on `../` traversal:
```go
func TestSafeFileFunc_TraversalBlocked(t *testing.T) {
	memFS := fstest.MapFS{
		"app/main.tf": &fstest.MapFile{Data: []byte("resource...")},
	}
	fileFn := MakeSafeFileReadFunc(memFS, "app")
	_, err := fileFn.Call([]cty.Value{cty.StringVal("../../../etc/passwd")})
	require.Error(t, err)
	assert.Contains(t, err.Error(), "no file exists at specified path")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:00.543Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804220543",
    "title": "In-Memory Virtual Filesystem Traversal Sandboxing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "77884ddea0577e3b89b8e0d03ad96e0a7d7a00f1451c2ac2e695d0d9ad4f6cf9"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:00.543Z"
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
  "auth_token": "fc1d5811707782d64a84deb70ffef91b9ebae0c3f954b34f1f8b82cf55537dda"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
