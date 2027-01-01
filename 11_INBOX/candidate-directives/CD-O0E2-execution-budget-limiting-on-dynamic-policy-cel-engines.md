# Candidate Directive: [CD-O0E2] Execution Budget Limiting on Dynamic Policy CEL Engines

<!-- PROVENANCE_START
{
  "source_repository": "authelia/authelia",
  "source_url": "https://github.com/authelia/authelia",
  "source_version": "82982248",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T09:04:33.530Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-authelia-authelia",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authelia/authelia](https://github.com/authelia/authelia) (Revision: `82982248`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T09:04:33.530Z`  
> **Learning ID**: `learn-github-authelia-authelia`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Any dynamically evaluated expression or user-configurable policy rule processed through an in-memory interpreter (such as Google CEL - Common Expression Language) MUST be bounded by a mandatory cost limit (`cel.CostLimit`) on the compiled program, and MUST strictly map all runtime input structures to native CEL variables using static type declarations. Interpreters MUST NOT execute arbitrary ASTs without strict runtime execution quotas.

**WHY**:
User-defined or identity-provider authorization claims frequently evaluate input attributes (e.g., token claim mappings, OAuth2 authorization policies). Unbounded CEL expressions or regex injections inside CEL scripts permit algorithmic complexity denial-of-service (ReDoS, quadratic list iterations, deep recursive macro expansions), exhausting CPU threads on the main reverse-proxy event loop and blocking authentication verification for all concurrent tenants.

**WHEN TO APPLY**:
Apply to any system evaluating CEL, Rego (OPA), Expr, or dynamic scripting engines inside the hot request path of authentication and authorization gateways.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from internal/expression/util.go

const celProgramCostLimit = 50000 // Invariant: strict ceiling on AST evaluation cost

func CompileCELProgram(expr string, extraEnvOpts ...cel.EnvOption) (cel.Program, error) {
	opts := getStandardCELEnvOpts()
	if len(extraEnvOpts) > 0 {
		opts = append(opts, extraEnvOpts...)
	}

	env, err := cel.NewEnv(opts...)
	if err != nil {
		return nil, fmt.Errorf("failed to initialize CEL environment: %w", err)
	}

	ast, issues := env.Compile(expr)
	if issues != nil && issues.Err() != nil {
		return nil, fmt.Errorf("failed to compile CEL expression: %w", issues.Err())
	}

	// Invariant: Bind cel.CostLimit on every instantiated Program
	prog, err := env.Program(ast, cel.CostLimit(celProgramCostLimit))
	if err != nil {
		return nil, fmt.Errorf("failed to construct budgeted CEL program: %w", err)
	}

	return prog, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Compiling raw expressions without cost limits or static env type restrictions
func BadCompileCEL(expr string) (cel.Program, error) {
	env, _ := cel.NewEnv() // Blank env permits arbitrary dynamic type bindings
	ast, _ := env.Parse(expr)
	// Program created without cel.CostLimit can consume 100% CPU on malicious regex or nesting
	return env.Program(ast)
}
```

**VERIFICATION METHOD**:
Run an automated test verifying that expressions attempting combinatorial explosions or regex traps trigger a cost overrun error:
```go
func TestCELCostLimitDefense(t *testing.T) {
	prog, err := CompileCELProgram("has(user.groups) && user.groups.all(x, user.groups.all(y, x == y))")
	require.NoError(t, err)

	largeSlice := make([]string, 1000)
	for i := range largeSlice { largeSlice[i] = strconv.Itoa(i) }
	
	vars := map[string]any{"user.groups": largeSlice}
	_, _, err = prog.Eval(vars)
	require.Error(t, err)
	require.Contains(t, err.Error(), "operation cancelled: cost limit exceeded")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:04:33.529Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794273529",
    "title": "Execution Budget Limiting on Dynamic Policy CEL Engines",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "authelia/authelia",
    "source_uri": "https://github.com/authelia/authelia",
    "source_version": "HEAD",
    "content_hash": "ec6e28eb892c9d2f943ccdbb4c4974514e8022210bf9c7cef813e0800e1c2ff9"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:04:33.529Z"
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
  "auth_token": "69f9c1b6ba7672345c06b715f7d1794f335bad5d36f2b2a378ab595b6609012c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
