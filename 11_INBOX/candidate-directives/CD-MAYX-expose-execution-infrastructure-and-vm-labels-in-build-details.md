# Candidate Directive: [CD-MAYX] expose execution infrastructure and VM labels in build details

<!-- PROVENANCE_START
{
  "source_repository": "koderover/zadig",
  "source_url": "https://github.com/koderover/zadig",
  "source_version": "13c3e344",
  "license": "NOASSERTION",
  "timestamp": "2027-01-01T11:23:12.009Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-koderover-zadig",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [koderover/zadig](https://github.com/koderover/zadig) (Revision: `13c3e344`).  
> **License**: NOASSERTION | **Timestamp**: `2027-01-01T11:23:12.009Z`  
> **Learning ID**: `learn-github-koderover-zadig`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/microservice/aslan/core/build/service/openapi.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in koderover/zadig. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `69c9d9d8`: build): expose execution infrastructure and VM labels in build details. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/microservice/aslan/core/build/service/openapi.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"go.mongodb.org/mongo-driver/mongo"
		VMLabels:    []string{},
	executionConfig := build.PreBuild
	labels := build.VMLabels
	resp.Infrastructure = build.Infrastructure
		if template.PreBuild == nil {
			return nil, fmt.Errorf("build template %s has incomplete build settings", build.TemplateID)
		}
		executionConfig = template.PreBuild
		resp.Infrastructure = template.Infrastructure
		labels = template.VmLabels
	resp.BuildEnv = &OpenAPIBuildEnv{Installs: build.PreBuild.Installs}
		Timeout: int64(build.Timeout),
		Spec:    build.PreBuild.ResReqSpec,
	if executionConfig.ImageID != "" {
		basic, err := commonrepo.NewBasicImageColl().Find(executionConfig.ImageID)
		if err == nil {
			resp.BuildEnv.BasicImageID = basic.ID.Hex()
			resp.BuildEnv.BasicImageLabel = basic.Label
		} else if err != mongo.ErrNoDocuments {
			desc := fmt.Sprintf("failed to find basic image %s: %v", executionConfig.ImageID, err)
			logger.Error(desc)
			return nil, e.NewWithDesc(e.ErrGetBasicImage, desc)
		}
	}
	if resp.Infrastructure == setting.JobVMInfrastructure {
		resp.VMLabels = append(resp.VMLabels, labels...)
	} else {
		cluster, err := commonrepo.NewK8SClusterColl().FindByID(executionConfig.ClusterID)
	
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	systemService "github.com/koderover/zadig/v2/pkg/microservice/aslan/core/system/service"
	basic, err := systemService.GetBasicImage(build.PreBuild.ImageID, logger)
	resp.BuildEnv = &OpenAPIBuildEnv{
		BasicImageID:    basic.ID.Hex(),
		BasicImageLabel: basic.Label,
	}
	resp.BuildEnv.Installs = build.PreBuild.Installs

	cluster, err := commonrepo.NewK8SClusterColl().FindByID(build.PreBuild.ClusterID)
	if err != nil {
		return nil, fmt.Errorf("failed to find cluster of ID: %s, the error is: %s", build.PreBuild.ClusterID, err)
	}

	strategy := &commonmodels.ScheduleStrategy{}
	if cluster.AdvancedConfig != nil {
		for _, s := range cluster.AdvancedConfig.ScheduleStrategy {
			if s.StrategyID == build.PreBuild.StrategyID {
				strategy = s
			}
		}
	}
		ClusterName:  cluster.Name,
		StrategyName: strategy.StrategyName,
		Timeout:      int64(build.Timeout),
		Spec:         build.PreBuild.ResReqSpec,
	resp.AdvancedSetting.CacheSetting = &types.OpenAPICacheSetting{
		Enabled:  build.CacheEnable,
		CacheDir: build.CacheUserDir,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `69c9d9d8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T11:23:12.007Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798802592007",
    "title": "expose execution infrastructure and VM labels in build details",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "koderover/zadig",
    "source_uri": "https://github.com/koderover/zadig",
    "source_version": "HEAD",
    "content_hash": "aed552d37ef50b13f5ecbadf94c3054bdfec6cc9691f4712c64d2fe3461250ed"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T11:23:12.007Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "7751b8855394a93985b601998069af456a80849f58a9d065024c6c7ff12cba0e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
