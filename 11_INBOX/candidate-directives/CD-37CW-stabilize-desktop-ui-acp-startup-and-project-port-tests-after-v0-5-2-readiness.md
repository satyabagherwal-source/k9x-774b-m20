# Candidate Directive: [CD-37CW] Stabilize Desktop UI, ACP startup and project port tests after v0.5.2 readiness

<!-- PROVENANCE_START
{
  "source_repository": "yyjeqhc/webcodex",
  "source_url": "https://github.com/yyjeqhc/webcodex",
  "source_version": "f202bc7f",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T09:36:38.912Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-yyjeqhc-webcodex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yyjeqhc/webcodex](https://github.com/yyjeqhc/webcodex) (Revision: `f202bc7f`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T09:36:38.912Z`  
> **Learning ID**: `learn-github-yyjeqhc-webcodex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/desktop/src/App.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yyjeqhc/webcodex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f202bc7f`: Stabilize Desktop UI, ACP startup and project port tests after v0.5.2 readiness failures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/App.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  // Avoid computing accessible names for every button in the application
  // on each step of a multi-page flow. Check the matched control itself.
  function labeledButton(label: string, name: string | RegExp = label) {
    const button = screen.getByText(label, { selector: "button, button *" }).closest("button");
    expect(button).toHaveRole("button");
    expect(button).toHaveAccessibleName(name);
    expect(button).toBeVisible();
    return button!;
  }

  function navigate(name: string) {
    fireEvent.click(within(screen.getByRole("navigation")).getByRole("button", { name }));
  }

  function changeServerConnection() {
    navigate("设置");
    fireEvent.click(screen.getByRole("tab", { name: "Runtime 与服务" }));
    const advanced = screen.getByText("更改 Server 连接").closest("details")!;
    fireEvent.click(within(advanced).getByText("高级", { selector: "summary" }));
    fireEvent.click(labeledButton("更改 Server 连接"));
  }

  it("opens service events from home", async () => {
  });

  it("opens project sessions without changing the default Activity tab", async () => {
    api.getState.mockResolvedValue(readyState);
    renderApp();
    await screen.findByRole("heading", { level: 1, 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  async function changeServerConnection() {
  fireEvent.click(screen.getByRole("button", { name: "设置" }));
  fireEvent.click(screen.getByRole("tab", { name: "Runtime 与服务" }));
  fireEvent.click(screen.getByRole("button", { name: "更改 Server 连接" }));
}
  it("opens the relevant activity tab from home and projects without changing normal navigation", async () => {
    fireEvent.click(screen.getByRole("button", {name: "项目"}));
    fireEvent.click(screen.getByRole("button", {name: "项目"}));
    fireEvent.click(screen.getByRole("button", {name: "工作会话"}));
    fireEvent.click(screen.getByRole("button", {name: "首页"}));
    fireEvent.click(screen.getByRole("button", {name: "活动"}));
    await changeServerConnection();
    await changeServerConnection();
    fireEvent.click(screen.getByRole("button", { name: /连接其他电脑/ }));
    expect(screen.getByRole("button", { name: "选择文件夹" })).toBeEnabled();
    fireEvent.click(screen.getByRole("button", { name: "连接电脑" }));
    await changeServerConnection();
    fireEvent.click(screen.getByRole("button", { name: /使用这台电脑/ }));
    fireEvent.click(screen.getByRole("button", { name: "开始配置" }));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f202bc7f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:36:38.910Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797672998910",
    "title": "Stabilize Desktop UI, ACP startup and project port tests after v0.5.2 readiness",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yyjeqhc/webcodex",
    "source_uri": "https://github.com/yyjeqhc/webcodex",
    "source_version": "HEAD",
    "content_hash": "f4a1fbd7d223cc491546eb3c11bd0bed78ba1eac78ce39682dc6a8ca6661ab0e"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:36:38.910Z"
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
  "auth_token": "46928e4344158c1ba3dca1cc366aca83efba66d948aebcc15283acb38eed94b4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
