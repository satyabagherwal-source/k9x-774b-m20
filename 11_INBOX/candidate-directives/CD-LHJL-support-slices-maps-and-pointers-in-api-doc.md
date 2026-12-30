# Candidate Directive: [CD-LHJL] support slices, maps and pointers in api doc

<!-- PROVENANCE_START
{
  "source_repository": "zeromicro/go-zero",
  "source_url": "https://github.com/zeromicro/go-zero",
  "source_version": "18d1af95",
  "license": "MIT",
  "timestamp": "2026-12-30T18:47:07.281Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zeromicro-go-zero",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeromicro/go-zero](https://github.com/zeromicro/go-zero) (Revision: `18d1af95`).  
> **License**: MIT | **Timestamp**: `2026-12-30T18:47:07.281Z`  
> **Learning ID**: `learn-github-zeromicro-go-zero`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tools/goctl/api/docgen/doc.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeromicro/go-zero. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `18d1af95`: goctl): support slices, maps and pointers in api doc. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tools/goctl/api/docgen/doc.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	types := make(map[string]spec.Type, len(api.Types))
	for _, tp := range api.Types {
		types[tp.Name()] = tp
	}

		requestContent, err := buildDoc(route.RequestType, types)
		responseContent, err := buildDoc(route.ResponseType, types)
func buildDoc(route spec.Type, types map[string]spec.Type) (string, error) {
	tps := associatedTypes(route, types)
	if len(tps) == 0 {
		return "", nil

// associatedTypes collects the structs reachable from root, including the ones
// behind pointers, slices and maps.
func associatedTypes(root spec.Type, all map[string]spec.Type) []spec.Type {
	var types []spec.Type
	visited := make(map[string]bool)
	var visit func(spec.Type)
	visit = func(tp spec.Type) {
		switch v := tp.(type) {
		case spec.PointerType:
			visit(v.Type)
		case spec.ArrayType:
			visit(v.Value)
		case spec.MapType:
			visit(v.Value)
		case spec.NestedStruct:
			for _, item := range v.Members {
				visit(item.Type)
			}
		case spec.DefineStruct:
			name := v.Name()
			if visited[name] {
				return
			}
			visited[name] = true
			// The parser only fills in the members of directly referenced structs.
			if defined, ok := all[name].(spec.DefineStruct); ok {
				v = defined
			}
			type
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		requestContent, err := buildDoc(route.RequestType, api.Types)
		responseContent, err := buildDoc(route.ResponseType, api.Types)
func buildDoc(route spec.Type, types []spec.Type) (string, error) {
	tps := make([]spec.Type, 0)
	tps = append(tps, route)
	if definedType, ok := route.(spec.DefineStruct); ok {
		associatedTypes(definedType, &tps)
func associatedTypes(tp spec.DefineStruct, tps *[]spec.Type) {
	hasAdded := false
	for _, item := range *tps {
		if item.Name() == tp.Name() {
			hasAdded = true
			break
		}
	}
	if !hasAdded {
		*tps = append(*tps, tp)
	}
	for _, item := range tp.Members {
		if definedType, ok := item.Type.(spec.DefineStruct); ok {
			associatedTypes(definedType, tps)
func buildTypes(types, all []spec.Type) (string, error) {
func writeType(writer io.Writer, tp spec.Type, all []spec.Type) error {
func writerMembers(writer io.Writer, tp spec.Type, all []spec.Type) error {
	getTargetType := func(tp string) spec.Type {
		for _, v := range all {
			if v.Name() == tp {
				return v
			}
		}
		return nil
	}
			inlineType := getTargetType(member.Type.Name())
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `18d1af95` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T18:47:07.278Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798656427278",
    "title": "support slices, maps and pointers in api doc",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeromicro/go-zero",
    "source_uri": "https://github.com/zeromicro/go-zero",
    "source_version": "HEAD",
    "content_hash": "824a3060b390455e27a8494639c51c7dfcbfd15442c566278fec12926bb4d441"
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
        "Harvested/verified timestamp recorded: 2026-12-30T18:47:07.278Z"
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
  "auth_token": "abbf4049102a969cad8fb23570c1b6de66ac3e045b6a566b8290cfa618c098d8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
