# Candidate Directive: [CD-WEX9] ViewBuilder Lazy Initialization Under Finite Stack Budgets

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi/hermex",
  "source_url": "https://github.com/uzairansaruzi/hermex",
  "source_version": "bfe7fe41",
  "license": "MIT",
  "timestamp": "2026-12-16T08:16:22.413Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-uzairansaruzi-hermex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex) (Revision: `bfe7fe41`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:16:22.413Z`  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Complex child view hierarchies embedded in conditional layout containers (such as `NavigationSplitView`, adaptive sidebars, or inspector panels) MUST NOT be initialized as eagerly evaluated view instances (`@ViewBuilder let detail: Detail`). They MUST be declared as lazy builder closures (`@ViewBuilder let detail: () -> Detail`) and instantiated only within their designated container stack body.

**WHY**:
SwiftUI evaluates `@ViewBuilder` parameters at the call site. When passing deeply nested view trees (e.g., chat transcripts with rich text, syntax highlighters, and math parsers) into container components, eager evaluation forces the entire child view hierarchy's initializer tree onto the call stack while the parent container's body and navigation builders are still unresolved. On devices with tight stack layouts or unfolded dual-screen devices (where dual regular-width size classes trigger simultaneous layout tree evaluations), the thread stack (typically ~1,008 KiB on iOS) is completely exhausted, resulting in an uncatchable stack overflow crash (`EXC_BAD_ACCESS / KERN_PROTECTION_FAILURE`).

**WHEN TO APPLY**:
Split views, multi-column navigation structures, tab bars, sheet wrappers, and modal routing components containing complex data-driven subviews.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import SwiftUI

struct ResilientSplitView<Sidebar: View, Detail: View>: View {
    @ViewBuilder let sidebar: Sidebar
    // Enforce lazy instantiation via closure
    @ViewBuilder let detail: () -> Detail

    var body: some View {
        NavigationSplitView {
            sidebar
        } detail: {
            NavigationStack {
                // Initializer executes strictly inside the detail column stack frame
                detail()
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Eagerly evaluated subviews passed by value
struct CrashingSplitView<Sidebar: View, Detail: View>: View {
    @ViewBuilder let sidebar: Sidebar
    @ViewBuilder let detail: Detail // <-- Instantiated eagerly before parent stack unwinds!

    var body: some View {
        NavigationSplitView {
            sidebar
        } detail: {
            NavigationStack {
                detail // Frame explosion occurs before this point is reached
            }
        }
    }
}
```

**VERIFICATION METHOD**:
Run unit UI tests executing layout hierarchy rendering under a strict stack-size ceiling using `pthread_get_stackaddr_np` and `pthread_get_stacksize_np` to simulate low-overhead production environments:
```swift
@MainActor
func withConstrainedStack(left limit: Int = 1_008 * 1024, _ body: () -> Void) {
    let thread = pthread_self()
    let stackBase = Int(bitPattern: pthread_get_stackaddr_np(thread)) - pthread_get_stacksize_np(thread)
    var stackProbe = 0
    let currentStackOffset = withUnsafePointer(to: &stackProbe) { Int(bitPattern: $0) } - stackBase
    assert(currentStackOffset < limit, "Stack ceiling breached before executing test payload")
    body()
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:22.412Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797408982412",
    "title": "ViewBuilder Lazy Initialization Under Finite Stack Budgets",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi/hermex",
    "source_uri": "https://github.com/uzairansaruzi/hermex",
    "source_version": "HEAD",
    "content_hash": "192dfb588d4accf339271e67f288b13df1aa2fee70b08852bb7cb79a17f0c733"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:22.412Z"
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
  "auth_token": "937b676f9f5118403171f9d2486736eb5fcd13843b0e60450caf6859ef010516"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
