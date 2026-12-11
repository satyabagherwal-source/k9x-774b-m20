# Candidate Directive: [CD-W0WL] End-of-Options Positional Argument Isolation in CLI Delegations

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai-rtk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T12:33:39.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rtk-ai-rtk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai-rtk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T12:33:39.355Z`  
> **Learning ID**: `LEARN-EVO-rtk-ai-rtk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an interception harness or CLI wrapper forwards arbitrary user, agent, or shell commands to a subcommand (e.g., `rtk rewrite <cmd>`), it MUST insert the POSIX end-of-options delimiter (`--`) immediately before the forwarded payload. It MUST NOT evaluate or parse the payload prior to option termination.

**WHY**:
Without `--`, any forwarded command beginning with a dash or hyphenated flag (such as `--help`, `-v`, `--version`, or `--dry-run`) is captured by the wrapper's own argument parser (e.g., `clap`). In CLI agent environments, invoking `rtk rewrite --help` will intercept `--help`, emit the CLI tool's usage manual to stdout with exit code 0, and trick the shell hook into executing the help manual as a native shell command, resulting in complete command execution failure or subshell corruption.

**WHEN TO APPLY**:
Apply to all proxy scripts, shell hooks (`.sh`, `.zsh`, `.bash`), subshell wrappers, Node.js `child_process.execFile`, Python `subprocess.run`, and Rust CLI delegates that dynamically forward unparsed input commands.

**VERIFIED IMPLEMENTATION PATTERN**:
```bash
#!/usr/bin/env bash
# Claude Code / Subshell Interception Wrapper
set -euo pipefail

RAW_COMMAND="${1:-}"

# INVARIANT: Terminate options with `--` so flags in $RAW_COMMAND 
# (e.g. `--version`, `-h`) are parsed as positional arguments by rtk rewrite
REWRITTEN=$(rtk rewrite -- "$RAW_COMMAND" 2>/dev/null) || {
    # Non-zero exit code: Fallback to running raw command unmodified
    exec /bin/sh -c "$RAW_COMMAND"
}

if [ -n "$REWRITTEN" ]; then
    exec /bin/sh -c "$REWRITTEN"
else
    exec /bin/sh -c "$RAW_COMMAND"
fi
```
Node.js Delegate:
```typescript
import { execFileSync } from 'node:child_process';

export function rewriteCommand(rawCmd: string): string {
  try {
    // INVARIANT: Pass '--' as a distinct argument before rawCmd
    const rewritten = execFileSync('rtk', ['rewrite', '--', rawCmd], {
      encoding: 'utf8',
      stdio: ['ignore', 'pipe', 'ignore'],
    }).trim();
    return rewritten || rawCmd;
  } catch {
    // If rtk fails or command cannot be rewritten, fail open to the raw command
    return rawCmd;
  }
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T12:33:39.477Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796992419477",
    "title": "End-of-Options Positional Argument Isolation in CLI Delegations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rtk-ai-rtk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3dd13dd4666361ed9339329f6d9591ba9c50fd6842616d590e719697971feed8"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-11T12:33:39.477Z"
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
  "auth_token": "0387887c31145f81ebd825a4320532f109e1ee8a5cebe3da2d10a2863ebf0864"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
