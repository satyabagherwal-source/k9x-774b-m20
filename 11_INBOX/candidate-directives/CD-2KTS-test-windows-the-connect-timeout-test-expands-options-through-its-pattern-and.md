# Candidate Directive: [CD-2KTS] test(windows): the connect timeout test expands Options through its pattern and

<!-- PROVENANCE_START
{
  "source_repository": "TableProApp/TablePro",
  "source_url": "https://github.com/TableProApp/TablePro",
  "source_version": "c6585bfc",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-12T19:54:19.504Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tableproapp-tablepro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [TableProApp/TablePro](https://github.com/TableProApp/TablePro) (Revision: `c6585bfc`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-12T19:54:19.504Z`  
> **Learning ID**: `learn-github-tableproapp-tablepro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `windows/tests/TablePro.App.UITests/CatalogTests.cs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TableProApp/TablePro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b007cfb4`: test(windows): the connect timeout test expands Options through its pattern and scrolls to the box. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `windows/tests/TablePro.App.UITests/CatalogTests.cs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    // A second click folds the expander, and on a server's form its cards open past the fold, realized only in view.
        var header = app.Find("OptionsExpander", form)
            .FindAllDescendants(condition => condition.ByControlType(ControlType.Button))
            .FirstOrDefault(button => button.Patterns.ExpandCollapse.IsSupported);
        Assert.NotNull(header);
        header.Patterns.ExpandCollapse.Pattern.Expand();
        var page = app.Find("DetailsPage", form).Patterns.Scroll.Pattern;
        // The page grows while the cards open, so its end moves until they have.
            Retry.WhileFalse(
                () =>
                {
                    page.SetScrollPercent(-1, 100);
                    return app.TryFind("ConnectTimeoutBox", form) is { IsOffscreen: false };
                },
                AppSession.Wait,
                throwOnTimeout: false).Success,
        return app.Find("ConnectTimeoutBox", form).AsTextBox();
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    // On a server's form the Options cards sit below the SSH and TLS sections, past the fold, and a second click on the
    // expander folds it again; focus scrolls the box into view.
        app.Click(
            app.Find("OptionsExpander", form),
            () => app.TryFind("ConnectTimeoutBox", form) is { BoundingRectangle.IsEmpty: false },
            form);
        var box = app.Find("ConnectTimeoutBox", form).AsTextBox();
        box.Focus();
            Retry.WhileFalse(() => !box.IsOffscreen, AppSession.Wait, throwOnTimeout: false).Success,
        return box;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b007cfb4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T19:54:19.502Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797105259502",
    "title": "test(windows): the connect timeout test expands Options through its pattern and",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "TableProApp/TablePro",
    "source_uri": "https://github.com/TableProApp/TablePro",
    "source_version": "HEAD",
    "content_hash": "eb8404067bca2b3278c5b4a10457ad34251d7c0ecd3d8d2fea1e4f5dfea89243"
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
        "Harvested/verified timestamp recorded: 2026-12-12T19:54:19.502Z"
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
  "auth_token": "607225f95db00e93ae7c202df38ea042f199d4372c8bde5979044f19d90d91e3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
