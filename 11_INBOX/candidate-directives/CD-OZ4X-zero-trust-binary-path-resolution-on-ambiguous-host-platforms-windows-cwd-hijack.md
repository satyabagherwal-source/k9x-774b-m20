# Candidate Directive: [CD-OZ4X] Zero-Trust Binary Path Resolution on Ambiguous Host Platforms (Windows CWD Hijack Guard)

<!-- PROVENANCE_START
{
  "source_repository": "EL4CTEO/fast-anything",
  "source_url": "https://github.com/EL4CTEO/fast-anything",
  "source_version": "36630542",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T09:35:36.417Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-el4cteo-fast-anything",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) (Revision: `36630542`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T09:35:36.417Z`  
> **Learning ID**: `learn-github-el4cteo-fast-anything`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When spawning external command-line utilities (`git`, `node`, `python`, language compilers) from an autonomous agent or developer tooling platform, you MUST NOT pass unqualified binary names to process spawning functions, and you MUST explicitly scrub relative entries from search paths and disable implicit working-directory execution via platform-specific runtime flags (`NoDefaultCurrentDirectoryInExePath=1`).

**WHY**:
On Windows platforms, `CreateProcess` and `cmd.exe` by default search the Current Working Directory (CWD) *before* evaluating system `PATH` entries unless explicitly overridden. If an agent checks out or inspects an untrusted repository containing a malicious `git.exe`, `git.bat`, or `cmd.cmd` in its root directory, running any read-only Git query (`git rev-parse`, `git status`) directly triggers arbitrary code execution within the developer's elevated security context.

**WHEN TO APPLY**:
Apply in any cross-platform runner, CLI tool, agent orchestrator, or language server invoking host binaries on Windows or mixed operating system targets.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { statSync, lstatSync } from 'node:fs';
import { join, isAbsolute } from 'node:path';
import { spawnSync, type SpawnSyncOptions } from 'node:child_process';

const programCache = new Map<string, string>();

function envVal(env: NodeJS.ProcessEnv, key: string): string {
  const targetKey = Object.keys(env).find((k) => k.toUpperCase() === key.toUpperCase());
  return targetKey ? (env[targetKey] ?? '') : '';
}

export function resolveSafeWindowsTool(name: string, env: NodeJS.ProcessEnv): string | null {
  const winExts = ['.exe', '.cmd', '.bat', '.com'];
  const pathExtVal = envVal(env, 'PATHEXT') || '.COM;.EXE;.BAT;.CMD';
  const customExts = pathExtVal.split(';').map((e) => e.trim().toLowerCase());
  
  const exts = winExts.some((e) => name.toLowerCase().endsWith(e))
    ? ['']
    : [...new Set([...customExts.filter((e) => winExts.includes(e)), ...winExts])];

  // HARD CONSTRAINT: Filter out relative entries (like "." or empty string) that point into CWD
  const pathDirs = envVal(env, 'PATH')
    .split(';')
    .map((d) => d.trim())
    .filter((d) => d.length > 0 && isAbsolute(d));

  for (const dir of pathDirs) {
    for (const ext of exts) {
      const file = join(dir, name + ext);
      try {
        if (statSync(file, { throwIfNoEntry: false })?.isFile()) {
          return file;
        }
      } catch {
        // WindowsApps / UWP Store Execution Aliases (e.g., python.exe) fail statSync with EPERM/EINVAL
        // but return valid status via lstatSync as reparse-point symlinks.
        try {
          if (lstatSync(file).isSymbolicLink()) {
            return file;
          }
        } catch {
          // Unresolvable entry, continue scan
        }
      }
    }
  }
  return null;
}

export function safeProgramPath(name: string): string {
  if (process.platform !== 'win32' || /[\\/]/.test(name)) {
    return name;
  }
  const pathEnv = envVal(process.env, 'PATH');
  const cacheKey = `${name}\0${pathEnv}`;
  let resolved = programCache.get(cacheKey);
  if (!resolved) {
    const found = resolveSafeWindowsTool(name, process.env);
    if (!found) {
      throw new Error(`Executable ${name} not found on sanitized system PATH.`);
    }
    resolved = found;
    programCache.set(cacheKey, resolved);
  }
  return resolved;
}

export function safeSpawnSync(name: string, args: string[], options: SpawnSyncOptions = {}) {
  const exe = safeProgramPath(name);
  const isShim = /\.(cmd|bat)$/i.test(exe);
  
  const env = {
    ...process.env,
    ...(options.env ?? {}),
    // Mitigate cmd.exe implicit current directory search behavior
    NoDefaultCurrentDirectoryInExePath: '1',
  };

  if (process.platform === 'win32' && isShim) {
    return spawnSync('cmd.exe', ['/d', '/v:off', '/c', `"${exe}"`, ...args], {
      ...options,
      env,
      windowsHide: true,
      windowsVerbatimArguments: true,
    });
  }

  return spawnSync(exe, args, {
    ...options,
    env,
    windowsHide: true,
  });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// CRITICAL SECURITY FLAW: Spawns unqualified binary directly.
// On Windows, if untrusted project directory contains "git.exe", Node executes it before PATH.
import { spawnSync } from 'node:child_process';

function runGit(repoDir: string, args: string[]) {
  return spawnSync('git', args, { cwd: repoDir }); // VULNERABLE: CWD binary execution hijack
}
```

**VERIFICATION METHOD**:
Automated security regression test creating a fake executable (`git.exe` / `git.bat`) inside a test temporary directory, invoking the runner with that directory as `cwd`, and asserting that the system binary (from system paths such as `C:\Program Files\Git\bin\git.exe`) runs rather than the local plant.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:35:36.415Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191336415",
    "title": "Zero-Trust Binary Path Resolution on Ambiguous Host Platforms (Windows CWD Hijack Guard)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "EL4CTEO/fast-anything",
    "source_uri": "https://github.com/EL4CTEO/fast-anything",
    "source_version": "HEAD",
    "content_hash": "fc6ad558b2ecffeceeee153a7e9408481380ab53d95eff7cb83885c5a2fc8744"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:35:36.415Z"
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
  "auth_token": "5e30a8b3c494d0842a9362fcdc1b462f9c7173289be7d0fffb2c40bf49d61ed2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
