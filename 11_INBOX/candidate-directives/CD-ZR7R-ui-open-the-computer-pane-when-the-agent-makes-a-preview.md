# Candidate Directive: [CD-ZR7R] ui): open the Computer pane when the agent makes a preview

<!-- PROVENANCE_START
{
  "source_repository": "bitterbot-ai-bitterbot-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T18:25:50.512Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bitterbot-ai-bitterbot-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T18:25:50.512Z`  
> **Learning ID**: `LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `desktop/renderer/src/components/chat/ArtifactChip.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Bitterbot-AI/bitterbot-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4d9003ad`: ui): open the Computer pane when the agent makes a preview. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `desktop/renderer/src/components/chat/ArtifactChip.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { useArtifactStore, type ArtifactType } from "../../stores/artifact-store";
  /**
   * What to show for a preview this page never saw being made, such as a turn
   * loaded from history. Without it the chip renders only for known previews.
   */
  fallback?: { type: ArtifactType; title: string };
  /** Text in place of the title, e.g. "Open preview". */
  label?: string;
}

/** The id the gateway stores a preview under: the tool applies the same rule. */
export function artifactIdFor(identifier: string): string {
  return identifier.replace(/[^a-zA-Z0-9_-]/g, "_");
}

const ARTIFACT_TYPES: readonly ArtifactType[] = ["react", "html", "svg", "mermaid", "javascript"];

/** A recorded tool argument as an artifact type; anything else renders as html. */
export function artifactTypeOf(value: unknown): ArtifactType {
  return ARTIFACT_TYPES.find((type) => type === value) ?? "html";
export function ArtifactChip({ artifactId, fallback, label }: ArtifactChipProps) {
  const known = useArtifactStore((s) => s.artifacts.get(artifactId));
  const upsertArtifact = useArtifactStore((s) => s.upsertArtifact);
  const artifact = known ?? fallback;
    if (!known && fallback) {
      const now 
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { useArtifactStore, type Artifact } from "../../stores/artifact-store";
export function ArtifactChip({ artifactId }: ArtifactChipProps) {
  const artifact = useArtifactStore((s) => s.artifacts.get(artifactId));
  }, [artifactId, openArtifact, setToolPanelOpen]);
      <span className="max-w-[200px] truncate font-medium">{artifact.title}</span>

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T18:25:50.722Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797704750721",
    "title": "ui): open the Computer pane when the agent makes a preview",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bitterbot-ai-bitterbot-desktop-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7e99161d737c4b839a80d8e56f83c22f9bf29af6c495945de753a587683f1f27"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-19T18:25:50.722Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "bbaf32aa78f23bac4d0b1ba460081a57dd1eeafedc267601799c12f9e8546c17"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
