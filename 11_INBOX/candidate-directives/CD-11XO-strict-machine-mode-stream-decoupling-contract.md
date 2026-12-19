# Candidate Directive: [CD-11XO] Strict Machine-Mode Stream Decoupling Contract

<!-- PROVENANCE_START
{
  "source_repository": "tw93/Pake",
  "source_url": "https://github.com/tw93/Pake",
  "source_version": "1e269fe3",
  "license": "GPL-3.0",
  "timestamp": "2026-12-19T08:10:59.724Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tw93-pake",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93/Pake](https://github.com/tw93/Pake) (Revision: `1e269fe3`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-19T08:10:59.724Z`  
> **Learning ID**: `learn-github-tw93-pake`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Command-line applications designed to be consumed by both humans and automated agents (IDE tools, programmatic callers, LLMs) MUST decouple parseable machine output from operational telemetry by reserving standard output (`stdout`) exclusively for a single, machine-readable JSON object upon completion. All human-readable logging, spinners, ANSI color codes, and child-process telemetry MUST be routed exclusively to standard error (`stderr`).

**WHY**:
Mixing progress logs, terminal spinners (`ora`), and warning strings into `stdout` breaks the stream contract. Automated clients attempting to parse `stdout` with strict parsers (e.g., `JSON.parse`) crash or fail due to leading/trailing control characters, ANSI codes, or indeterminate text lines. Furthermore, spinners writing carriage returns (`\r`) to `stdout` introduce non-deterministic race conditions when buffers are read programmatically.

**WHEN TO APPLY**:
Any CLI or terminal tool exposing a `--json` or `--machine` flag where outputs are ingested downstream by CI/CD scripts, automated agents, or parent UI processes.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import chalk from 'chalk';
import log from 'loglevel';

export type PakeErrorCode =
  | 'INVALID_INPUT'
  | 'ENV_MISSING'
  | 'BUILD_FAILED'
  | 'NETWORK'
  | 'UNEXPECTED';

export const ERROR_EXIT_CODES: Record<PakeErrorCode, number> = {
  INVALID_INPUT: 2,
  BUILD_FAILED: 3,
  NETWORK: 3,
  ENV_MISSING: 4,
  UNEXPECTED: 1,
};

let machineMode = false;
const capturedWarnings: string[] = [];

/**
 * Initializes machine mode: disables terminal color rendering and
 * binds all logging infrastructure strictly to stderr.
 */
export function enableMachineMode(): void {
  if (machineMode) return;
  machineMode = true;

  // 1. Strip ANSI escape characters completely
  chalk.level = 0;

  // 2. Intercept logging method factory to enforce stderr redirection
  log.methodFactory = (methodName) => {
    return (...args: unknown[]) => {
      if (methodName === 'warn') {
        capturedWarnings.push(args.map(String).join(' '));
      }
      console.error(...args); // All logs go to stderr
    };
  };

  // Re-initialize loglevel handlers
  log.setLevel(log.getLevel());
}

export function isInteractive(): boolean {
  return (
    !machineMode &&
    Boolean(process.stdin.isTTY) &&
    Boolean(process.stdout.isTTY) &&
    !process.env.CI &&
    !process.env.GITHUB_ACTIONS
  );
}

export function printJsonResult(result: unknown): void {
  // Stdout is touched ONLY ONCE across the entire lifecycle, terminating with a newline
  process.stdout.write(`${JSON.stringify(result)}\n`);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Printing status, prompts, or warnings to stdout when --json is active.
function logProgress(msg: string) {
  // Pollutes stdout; JSON.parse on consumer end will crash!
  console.log(`[INFO] ${msg}`); 
}
```

**VERIFICATION METHOD**:
Run an integration test executing the compiled CLI in a child process, capturing `stdout` and asserting that `JSON.parse(stdout)` completes successfully without stripping any characters:
```typescript
import { test, expect } from 'vitest';
import { execa } from 'execa';

test('machine mode stdout must be strictly valid JSON', async () => {
  const { stdout, stderr, exitCode } = await execa('node', [
    'dist/cli.js',
    'https://example.com',
    '--json',
    '--name',
    'TestApp',
  ], { reject: false });

  // Stderr may contain build telemetry, compiler logs, and download statuses
  expect(typeof stderr).toBe('string');

  // Stdout MUST be parseable JSON without pre-processing
  let parsed: any;
  expect(() => {
    parsed = JSON.parse(stdout.trim());
  }).not.toThrow();

  expect(parsed).toHaveProperty('ok');
  expect(parsed).toHaveProperty('outputs');
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:10:59.724Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797667859724",
    "title": "Strict Machine-Mode Stream Decoupling Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tw93/Pake",
    "source_uri": "https://github.com/tw93/Pake",
    "source_version": "HEAD",
    "content_hash": "48bc1cb45eb18873618d25651dd4c3a801f3b280f986b12518ab0a21fc62c210"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:10:59.724Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "34dac69aec60eaf2b8f3a4fb98b2fc67c9f0f8ee7d442ddac795b9a1806e68c3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
