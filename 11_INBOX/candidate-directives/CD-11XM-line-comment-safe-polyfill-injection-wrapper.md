# Candidate Directive: [CD-11XM] Line-Comment-Safe Polyfill Injection Wrapper

<!-- PROVENANCE_START
{
  "source_repository": "tw93/Pake",
  "source_url": "https://github.com/tw93/Pake",
  "source_version": "1e269fe3",
  "license": "GPL-3.0",
  "timestamp": "2026-12-19T08:10:59.722Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tw93-pake",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93/Pake](https://github.com/tw93/Pake) (Revision: `1e269fe3`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-19T08:10:59.722Z`  
> **Learning ID**: `learn-github-tw93-pake`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When concatenating, wrapping, or injecting arbitrary third-party user JavaScript or CSS buffers into automated execution closures (such as `DOMContentLoaded` listeners), the engine MUST ensure every file payload is preceded and followed by an explicit literal newline (`\n`), and closing token delimeters MUST NEVER share a line with injected contents.

**WHY**:
JavaScript source files frequently terminate on a single-line comment (e.g., `// #sourceMappingURL=...` or `// End of script`) without a trailing POSIX newline. If the runtime appends closing delimiters such as `});` on the final line without a newline separator, the closing syntax token is treated as part of the comment line by the lexer. This swallows the closure termination token, induces a non-recoverable JavaScript parse error (`SyntaxError: Unexpected end of input`), and completely blocks execution of the web wrapper.

**WHEN TO APPLY**:
Apply to any webview runtime, AST code-builder, browser extension content-script injector, plugin system, or bundle packager that dynamically concatenates foreign JavaScript, user scripts, or CSS files into functional wrappers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import fs from 'fs/promises';

/**
 * Combines multiple scripts or styles into a DOMContentLoaded wrapper
 * guaranteeing lexical safety against trailing line-comments.
 */
export async function combineFilesSafely(
  files: string[],
  outputFilePath: string,
): Promise<string[]> {
  const contents = await Promise.all(
    files.map(async (file: string): Promise<string> => {
      if (file.toLowerCase().endsWith('.css')) {
        const fileContent = await fs.readFile(file, 'utf-8');
        return [
          "window.addEventListener('DOMContentLoaded', (_event) => {",
          `  const css = ${JSON.stringify(fileContent)};`,
          "  if (typeof window.__PAKE_INJECT_STYLE__ === 'function') {",
          "    window.__PAKE_INJECT_STYLE__(css);",
          "  } else {",
          "    const style = document.createElement('style');",
          "    style.textContent = css;",
          "    document.head.appendChild(style);",
          "  }",
          '});'
        ].join('\n');
      }

      // Read raw JavaScript as Buffer or UTF-8
      const fileContent = await fs.readFile(file, 'utf-8');

      // CRITICAL INVARIANT: The leading and trailing newlines isolate arbitrary
      // payloads, preventing an un-terminated trailing `// comment` from commenting
      // out the wrapper's closing syntactic tokens `});`.
      return [
        "window.addEventListener('DOMContentLoaded', (_event) => {",
        fileContent,
        '});'
      ].join('\n');
    }),
  );

  await fs.writeFile(outputFilePath, contents.join('\n\n'), 'utf-8');
  return files;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: NEVER concatenate closure endings directly onto unknown buffers!
// If `fileContent` ends with `// my comment`, this compiles to:
//   // my comment });
// resulting in SyntaxError: Unexpected end of input at runtime.
const brokenWrapper = "window.addEventListener('DOMContentLoaded', () => {" + fileContent + "});";
```

**VERIFICATION METHOD**:
Run an automated unit test injecting a script ending with a single-line comment without a newline, then evaluate the synthesized file in a sandboxed JavaScript runtime:
```typescript
import { test, expect } from 'vitest';
import vm from 'vm';

test('verify comment termination does not break injection wrapper', () => {
  const malformedUserScript = 'console.log("active"); // trailing comment without newline';
  const wrapped = [
    "window.addEventListener('DOMContentLoaded', (_event) => {",
    malformedUserScript,
    '});'
  ].join('\n');

  let executed = false;
  const mockWindow = {
    addEventListener: (event: string, cb: () => void) => {
      if (event === 'DOMContentLoaded') {
        cb();
      }
    }
  };

  const context = vm.createContext({
    window: mockWindow,
    console: { log: () => { executed = true; } }
  });

  expect(() => vm.runInContext(wrapped, context)).not.toThrow();
  expect(executed).toBe(true);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:10:59.720Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797667859720",
    "title": "Line-Comment-Safe Polyfill Injection Wrapper",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tw93/Pake",
    "source_uri": "https://github.com/tw93/Pake",
    "source_version": "HEAD",
    "content_hash": "6fd21f13cf07b26356b073bb2a1bab75b8df7cecc29c7c42a99d719d4b89f8e2"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:10:59.720Z"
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
  "auth_token": "ab2c4325c18bce70465836d38dfd1591261c3b32cfadad84c7e5153058b264f2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
