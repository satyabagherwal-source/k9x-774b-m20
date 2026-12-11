# Candidate Directive: [CD-VXHN] End-of-Options Positional Argument Isolation in CLI Delegations

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai/rtk",
  "source_url": "https://github.com/rtk-ai/rtk",
  "source_version": "771733e7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T12:33:35.051Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rtk-ai-rtk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai/rtk](https://github.com/rtk-ai/rtk) (Revision: `771733e7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T12:33:35.051Z`  
> **Learning ID**: `learn-github-rtk-ai-rtk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```bash
# ANTI-PATTERN: Direct interpolation without end-of-options isolation
REWRITTEN=$(rtk rewrite "$RAW_COMMAND") # CRASH/POISON: If RAW_COMMAND is '--help', prints rtk help!
```

**VERIFICATION METHOD**:
Write a static inspection test traversing all hook wrappers to mandate the presence of `--`:
```rust
#[test]
fn every_rewrite_delegate_ends_options_before_the_command() {
    let delegates = [
        "hooks/pi/rtk.ts",
        "hooks/hermes/rtk-rewrite/__init__.py",
        "openclaw/index.ts",
        "hooks/claude/rtk-rewrite.sh",
        "hooks/cursor/rtk-rewrite.sh",
    ];
    for path in delegates {
        let content = std::fs::read_to_string(path).expect(path);
        assert!(
            content.contains("['rewrite', '--',") || content.contains("rewrite -- "),
            "Delegate {path} does not isolate command with '--'"
        );
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T12:33:35.051Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796992415051",
    "title": "End-of-Options Positional Argument Isolation in CLI Delegations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rtk-ai/rtk",
    "source_uri": "https://github.com/rtk-ai/rtk",
    "source_version": "HEAD",
    "content_hash": "516a17110dad78d9eba8245e963dae273957ed2dd26f498afeb6fc59cd8b7b7e"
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
        "Harvested/verified timestamp recorded: 2026-12-11T12:33:35.051Z"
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
  "auth_token": "5a28a8e9ef51eac2853f2e1d340ae2c00bce27fe9c8a92f901227844e3c29b50"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
