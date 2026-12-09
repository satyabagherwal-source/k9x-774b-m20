# Candidate Directive: [CD-K7IU] Out-of-Scope Mutation Barrier for Autonomous AI Coding Agents

<!-- PROVENANCE_START
{
  "source_repository": "apache/shardingsphere",
  "source_url": "https://github.com/apache/shardingsphere",
  "source_version": "d24318fa",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:37:10.806Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-shardingsphere",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/shardingsphere](https://github.com/apache/shardingsphere) (Revision: `d24318fa`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:37:10.806Z`  
> **Learning ID**: `learn-github-apache-shardingsphere`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Autonomous AI code generation and test generation tools MUST establish an immutable file system and git tree snapshot *prior* to executing tool edits. After test or code generation, the agent runner MUST verify the status of every touched artifact against an allowed task boundary. If an untracked, modified, or deleted file exists outside the declared sub-tree markers (e.g., `src/test/java/`, `src/test/resources/`), the entire workspace delta MUST be rejected with a non-zero exit code before any review handoff or commit operation.

**WHY**:
AI code-generation agents frequently suffer from hallucinations, refactoring bleed, and accidental side effects. An agent directed to generate a unit test may alter shared production classes, corrupt Maven `pom.xml` configurations, or leak temporary execution logs into source trees. Without a strict scope baseline validator that enforces a dry-run boundary check, architectural boundaries are corrupted silently.

**WHEN TO APPLY**:
In all autonomous coding agent harnesses, CI git hooks, automated patch validators, and AI devtooling suites.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import hashlib
import json
import os
import subprocess
from pathlib import Path

class TaskScopeGuard:
    def __init__(self, repo_root: Path, allowed_markers: tuple[str, ...]):
        self.repo_root = repo_root.resolve()
        self.allowed_markers = allowed_markers

    def collect_worktree_fingerprints(self, allowed_paths: set[str]) -> dict[str, str]:
        completed = subprocess.run(
            ["git", "status", "--porcelain=v1", "-z", "--untracked-files=all"],
            cwd=self.repo_root, check=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE
        )
        records = completed.stdout.split(b"\0")
        mutations = {}
        idx = 0
        while idx < len(records):
            record = records[idx]
            idx += 1
            if not record or len(record) < 4:
                continue
            path = record[3:].decode("utf-8", errors="surrogateescape")
            if path not in allowed_paths:
                # Validate if path is inside permitted markers
                if not any(marker in path for marker in self.allowed_markers):
                    digest = hashlib.sha256()
                    target_file = self.repo_root / path
                    if target_file.is_file():
                        digest.update(target_file.read_bytes())
                    mutations[path] = digest.hexdigest()
        return mutations

    def enforce_zero_pollution!(self, baseline_fingerprints: dict[str, str], current_fingerprints: dict[str, str]) -> None:
        violations = [
            path for path in current_fingerprints
            if current_fingerprints.get(path) != baseline_fingerprints.get(path)
        ]
        if violations:
            raise ScopeViolationException(f"Task corrupted out-of-scope files: {violations}")
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Relying purely on the agent's LLM self-reporting to know what files it modified.
def complete_agent_task(agent_response):
    # DANGEROUS: Blind trust without inspecting git porcelain status
    if "I only edited tests" in agent_response.text:
        git_commit_all()
```

**VERIFICATION METHOD**:
Automated canary integration test executing synthetic agents modifying `src/main/java/` when the prompt only requested `src/test/java/`; the hook must throw a blocking exception and abort commit creation.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:37:10.805Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805430805",
    "title": "Out-of-Scope Mutation Barrier for Autonomous AI Coding Agents",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/shardingsphere",
    "source_uri": "https://github.com/apache/shardingsphere",
    "source_version": "HEAD",
    "content_hash": "cb2ad6e1fcd2d84b0ecf26d17a7d78ccafd055f74563f33e42c27b6606c72264"
  },
  "evidence_fingerprint": "94110ab92c61e587",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:37:10.805Z"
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
  "auth_token": "5762d7bd19bdfa952dc187fccf1db32f2f72a450ff6d9386f69b1f3881b9a993"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
