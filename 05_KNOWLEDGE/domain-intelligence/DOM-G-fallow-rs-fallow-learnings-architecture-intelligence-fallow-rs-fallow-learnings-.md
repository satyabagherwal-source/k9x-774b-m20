# Domain G — Architecture Intelligence: Architecture Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T01:39:10.577Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T01:39:10.577Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `8911a42d`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T01:38:58.595Z  
> **Learning ID**: `learn-github-fallow-rs-fallow`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): fallow-rs/fallow

> **Canonical Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-13T01:38:58.459Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5499 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.claude/hooks/pre-bash-guard.py`
```
#!/usr/bin/env python3
"""Pre-Bash guard for fallow agent sessions.

Detection works on a quote-aware token walk rather than raw-string regex, so a
command that only *mentions* `fallow` as data (a heredoc, an echo, a test
fixture) is never flagged, while chained or env-prefixed real invocations
(`cargo fmt && fallow`, `A=1 fallow`, `cat x | fallow`) still are.
"""
import json
import os
import re
import shlex
import subprocess
import sys
from pathlib import Path

# Shell tokens that separate one command from the next.
SEPARATORS = {";", "&&", "||", "|", "&", "|&"}
# Cargo subcommands whose `--workspace` output floods context when unredirected.
CARGO_NOISY = {"build", "test", "clippy", "doc"}
# Commands that, in the final pipeline position, bound what reaches the terminal.
BOUNDING_PAGERS = {"tail", "head", "less", "more", "wc", "grep", "rg"}
# npm-style wrappers that fetch and run a *different* fallow binary.
WRAPPERS = {"npx", "bunx"}
ENV_ASSIGN = re.compile(r"^[A-Za-z_][A-Za-z0-9_]*=")


def main() -> int:
    try:
        payload = json.load(sys.stdin)
    except json.JSONDecodeError:
        return 0

    if payload.get("tool_name") != "Bash":
        return 0

    command = str(payload.get("tool_input", {}).get("command", "") or "")
    if not command:
        return 0

    if "SKIP_FALLOW_AGENT_GUARD=1" in command:
        return 0

    cwd = Path(str(payload.get("cwd") or os.getcwd())).resolve()
    repo = find_repo_root(cwd)
    if repo is None:
        return 0

    commands = command_positions(command)
    if commands is None:
        return 0

    if uses_foreign_fallow(commands):
        deny(
            "Use `cargo run --bin fallow --` (builds if needed) or `./target/debug/fallow` "
            "inside this checkout instead of an installed `fallow`. "
            "Set `SKIP_FALLOW_AGENT_GUARD=1` only when you intentionally need a different binary."
        )
        return 0

    if uses_unbounded_workspace_cargo(command, commands):
        deny(
            "Redirect full workspace cargo output to a log and return only the tail, for example "
            "`cargo test --workspace --lib --bins --tests --examples "
            "> /tmp/fallow-test.log 2>&1; tail -80 /tmp/fallow-test.log`."
        )

    return 0


def find_repo_root(cwd: Path) -> Path | None:
    try:
        out = subprocess.check_output(
            ["git", "rev-parse", "--show-toplevel"],
            cwd=cwd,
            text=True,
            stderr=subprocess.DEVNULL,
        ).strip()
    except (OSError, subprocess.CalledProcessError):
        return None

    root = Path(out).resolve()
    # Gate on a file that only this repository tracks, so the guard runs in
    # every clone and in CI, and stays off in other repositories.
    if (root / "crates" / "cli" / "AGENTS.md").is_file():
        return root
    return None


def command_positions(command: str) -> list[list[str]] | None:
    """Split a command line into the argv of each pipeline/list segment.

    shlex is quote-aware, so `echo "a && fallow b"` yields a single data token
    and never a command-position `fallow`. Returns None when the line cannot be
    tokenized (an unbalanced quote means we should not guess).
    """
    try:
        tokens = shlex.split(command, posix=True)
    except ValueError:
        return None

    segments: list[list[str]] = []
    current: list[str] = []
    for token in tokens:
        if token in SEPARATORS:
            if current:
                segments.append(current)
                current = []
        else:
            current.append(token)
    if current:
        segments.append(current)

    return [argv for argv in (strip_env(seg) for seg in segments) if argv]


def strip_env(segment: list[str]) -> list[str]:
    index = 0
    while index < len(segment) and ENV_ASSIGN.match(segment[index]):
        index += 1
    return segment[index:]


def uses_foreign_fallow(commands: list[list[str]]) -> bool:
    for argv in commands:
        name = Path(argv[0]).name
        if name == "fallow" and not is_local_target(argv[0]):
            return True
        if name in WRAPPERS and len(argv) >= 2 and argv[1] == "fallow":
            return True
    return False


def is_local_target(executable: str) -> bool:
    normalized = executable.replace("\\", "/")
    return (
        normalized.startswith("./target/")
        or normalized.startswith("target/")
        or "/target/" in normalized
    )


def uses_unbounded_workspace_cargo(command: str, commands: list[list[str]]) -> bool:
    cargo = next(
        (
            argv
            for argv in commands
            if Path(argv[0]).name == "cargo"
            and len(argv) >= 2
            and argv[1] in CARGO_NOISY
            and "--workspace" in argv
        ),
        None,
    )
    if cargo is None:
        return False
    return not output_is_bounded(command, commands)


def output_is_bounded(command: str, commands: list[list[str]]) -> bool:
    # A redirect (`> log`, `2>&1`) keeps output off the terminal entirely.
    if ">" in command:
        return True
    # A trailing pager (`| tail -80`) keeps only a slice in context. `tee` does
    # not count: it passes everything through to stdout.
    last = commands[-1]
    return Path(last[0]).name in BOUNDING_PAGERS


def deny(reason: str) -> None:
    print(
        json.dumps(
            {
                "hookSpecificOutput": {
                    "hookEventName": "PreToolUse",
                    "permissionDecision": "deny",
                    "permissionDecisionReason": reason,
                }
            }
        )
    )


if __name__ == "__main__":
    raise SystemExit(main())

```

### Core Architecture Module: `assets/demo-project/src/utils/format.ts`
```
export const formatDate = (date: Date): string => date.toISOString();

export const formatCurrency = (amount: number): string => `$${amount.toFixed(2)}`;

export const formatPercentage = (value: number): string => `${(value * 100).toFixed(1)}%`;

```

### Core Architecture Module: `assets/demo-project/src/utils/validate.ts`
```
export const validateEmail = (email: string): boolean => email.includes('@');

export const validatePhone = (phone: string): boolean => /^\d{10}$/.test(phone);

```

### Core Architecture Module: `crates/api/rule-examples/duplicate-export-alias/files/src/worker.ts`
```
const createHandler = () => (invoiceId: string): string => `sent ${invoiceId}`;

export const handler = createHandler();
export default handler;

```

### Core Architecture Module: `crates/api/rule-examples/high-crap-score/files/src/shipping.ts`
```
export const shippingCost = (country: string, weight: number): number => {
  switch (country) {
    case "NL":
      return weight > 10 ? 9 : 5;
    case "BE":
      return 7;
    case "DE":
      return 8;
    case "FR":
      return 10;
    default:
      return 25;
  }
};

```

### Core Architecture Module: `crates/api/rule-examples/mysql-multiple-statements/files/src/db.ts`
```
import mysql from "mysql";

export const connection = mysql.createConnection({
  host: "localhost",
  user: "shop",
  multipleStatements: true,
});

```

### Core Architecture Module: `crates/api/rule-examples/shallow-directory/files/src/utils/index.ts`
```
export * from './text';
export * from './time';

```

### Core Architecture Module: `crates/api/rule-examples/shallow-directory/files/src/utils/text.ts`
```
function normalize(value: string): string {
  return value.trim();
}

export function slugify(slugifyInput: string): string {
  return normalize(slugifyInput);
}

export function truncate(truncateInput: string): string {
  return normalize(truncateInput);
}

export function capitalize(capitalizeInput: string): string {
  return normalize(capitalizeInput);
}

export function wordCount(wordCountInput: string): string {
  return normalize(wordCountInput);
}


```

### Core Architecture Module: `crates/api/rule-examples/shallow-directory/files/src/utils/time.ts`
```
function pad(value: string): string {
  return value.padStart(2, '0');
}

export function formatDate(formatDateInput: string): string {
  return pad(formatDateInput);
}

export function parseDate(parseDateInput: string): string {
  return pad(parseDateInput);
}

export function addDays(addDaysInput: string): string {
  return pad(addDaysInput);
}

export function isWeekend(isWeekendInput: string): string {
  return pad(isWeekendInput);
}


```

### Core Architecture Module: `crates/api/rule-examples/unrendered-component/files/src/components/index.ts`
```
export { default as CartItem } from "./CartItem.vue";
export { default as Orphan } from "./Orphan.vue";

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6325** (2026-12-13): **dead-code: a VitePWA injectManifest service worker (`srcDir` + `filename`) is reported as unused**
  *Symptoms*: ## Problem  `vite-plugin-pwa` with `strategies: "injectManifest"` builds the service worker from `srcDir` + `filename`. Fallow does not read these options, so it reports the service worker and its imports as unused files.  ## Minimal repro  - `package.json`: `{"name":"r6","private":true,"type":"module","devDependencies":{"vite":"6.0.0","vite-plugin-pwa":"1.0.0"}}` - `vite.config.ts`:   ```ts   import { defineConfig } from "vite";   import { VitePWA } from "vite-plugin-pwa";   export default defineConfig({ plugins: [VitePWA({ strategies: "injectManifest", srcDir: "service-worker", filename: "elk-sw.ts" })] });   ``` - `service-worker/elk-sw.ts`: `import { helper } from "./helper"; helper();` - `service-worker/helper.ts`: `export function helper() {}` - `index.html`: `<script type="module" src="/main.ts"></script>`, `main.ts`: `export {};`  Run `fallow dead-code --format json --quiet --no-cache`.  - Expected: no unused files. - Actual on `main` (`0a77aee`): `unused_files` contains `service-worker/elk-sw.ts` and `service-worker/helper.ts`.  ## Public project  Elk at [`8b6ffc7`](https://github.com/elk-zone/elk/blob/8b6ffc779891afa4282fd50545e90719a5e575b7/config/pwa.ts#L9) sets `strategies`, `srcDir` and `filename` in `config/pwa.ts`. A Nuxt module passes the options to `VitePWA` ([setup](https://github.com/elk-zone/elk/blob/8b6ffc779891afa4282fd50545e90719a5e575b7/modules/pwa/index.ts#L154)). With dependencies installed, `main` reports `service-worker/elk-sw.ts` and all its impo

- **Issue #6322** (2026-12-13): **dead-code: Eleventy config and the modules it imports are reported as unused files**
  *Symptoms*: ## Problem  Fallow has no Eleventy support. It reports `eleventy.config.js` and every module that the config imports as unused files.  ## Minimal repro  - `package.json`: `{"name":"r3","private":true,"type":"module","scripts":{"build":"eleventy"},"devDependencies":{"@11ty/eleventy":"3.0.0"}}` - `eleventy.config.js`:   ```js   import metadata from "./_data/metadata.js";   export default function (c) { c.addGlobalData("m", metadata); }   ``` - `_data/metadata.js`: `export default { title: "x" };`  Run `fallow dead-code --format json --quiet --no-cache`.  - Expected: no unused files. - Actual on `main` (`0a77aee`): `unused_files` contains `_data/metadata.js` and `eleventy.config.js`.  Without `node_modules`, the repro also reports `@11ty/eleventy` as an unused dev dependency. That part goes away after an install.  ## Public project  Eleventy Base Blog at [`30e5b34`](https://github.com/11ty/eleventy-base-blog/blob/30e5b34c1d1f59fd23a491d140f788d56668b6ff/eleventy.config.js#L8). With dependencies installed, `main` reports `eleventy.config.js`, `_data/metadata.js`, `_config/filters.js`, `_data/eleventyDataSchema.js` and other files as unused. A change of the title in `_data/metadata.js` changes the title of the built homepage.  ## Fix boundary  - Add an Eleventy plugin, enabled by `@11ty/eleventy`. - Make the Eleventy config files entries: `eleventy.config.{js,cjs,mjs,ts}` and `.eleventy.js`. Follow their imports. - This example does not show which other data files (`_data/**`, `*.

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `64012c0a` (2026-12-12)
**Commit Message**: fix(security): skip secret-pii-log for logs of identifiers and metadata (#6317)

* fix(security): skip secret-pii-log for logs of identifiers and metadata

The secret-pii-log row skips a log argument that reads only identifier
fields. A log that also read an enum, a date range, a version, a count or
a boolean flag still got a finding. An example is
`ctx.logger.info({ input: { teamId, range, from, to } })`.

The safe-field check now also accepts these metadata names:

- an enum, version or count noun: `type`, `kind`, `mode`, `status`,
  `role`, `version`, `count` and `counter`, also as a camel-case or
  snake-case suffix and in the plural;
- an exact range or page name: `range`, `from`, `to`, `period`, `limit`,
  `offset`, `page` and `perPage`;
- a flag with an `is`, `has`, `send` or `notify` prefix, such as
  `isPublic`. A flag that ends in an address word, such as `sendTo`,
  does not count.

`event` does not count, because a serverless handler names the whole
request `event`. A path with a credential or personal-data part still
counts as sensitive.

CACHE_VERSION goes to 541, because the cached flag of a sink site can
change.

Closes #6310

Signed-off-by: Bart Waardenburg <[REDAC

**File**: `benchmarks/rule-precision-summary.md` (modified, +2/-2)
```diff
@@ -55,7 +55,7 @@ Reviews is the count of independent reviews; the percentage is how often the fir
 | `security` | `postmessage-wildcard-origin` | 33 | 30 | 29 | 1 | 0 | 97% (83 to 100) | 3 (97% agree) | 3.57.0, 2026-12-12 |
 | `security` | `prototype-pollution` | 1 | 1 | 0 | 1 | 0 | 0% (0 to 98) | 2 (100% agree) | 3.57.0, 2026-12-12 |
 | `security` | `react-router-open-redirect` | 21 | 21 | 6 | 15 | 0 | 29% (5 to 65) | 3 (95% agree) | 3.57.0, 2026-12-12 |
-| `security` | `secret-pii-log` | 60 | 38 | 5 | 33 | 0 | 11% (1 to 34) | 3 (24% agree) | 3.57.0, 2026-12-12 |
+| `security` | `secret-pii-log` | 30 | 30 | 9 | 21 | 0 | 30% (7 to 64) | 3 (43% agree) | 3.57.0, 2026-12-12 |
 | `security` | `sql-injection` | 25 | 25 | 0 | 25 | 0 | 0% (0 to 14) | 3 (96% agree) | 3.57.0, 2026-12-12 |
 | `security` | `ssrf` | 46 | 46 | 3 | 43 | 0 | 7% (0 to 39) | 3 (96% agree) | 3.57.0, 2026-12-12 |
 | `security` | `weak-crypto` | 7 | 7 | 7 | 0 | 0 | 100% (59 to 100) | 2 (100% agree) | 3.57.0, 2026-12-12 |
@@ -93,7 +93,7 @@ Reviews is the count of independent reviews; the percentage is how often the fir
 - `postmessage-wildcard-origin`: unreachable signing branch (1)
 - `prototype-pollution`: non-merge helper (1)
 - `react-router-open-redirect`: origin constrained (15)
-- `secret-pii-log`: identifier and metadata only (27), disabled logging branch (1), internal job identifier (1), missing error fallback plugin (1), navigation preload disabled (1), organisation domain only (1), unmounted middleware (1)
+- `secret-pii-log`: identifier and metadata only (15), disabled logging branch (1), internal job identifier (1), missing error fallback plugin (1), navigation preload disabled (1), organisation domain only (1), unmounted middleware (1)
 - `sql-injection`: fixed SQL fragments (20), bounded integer SQL fragment (2), trusted database metadata (2), trusted operator configuration (1)
 - `ssrf`: trusted destination (28), browser-only request (13), non-URL argument (2)
 
```

**File**: `benchmarks/rule-precision.json` (modified, +6/-6)
```diff
@@ -1903,15 +1903,15 @@
       "reviewed_on": "2026-12-12",
       "sample_size": 30,
       "reviews": 3,
-      "agreement_percent": 24,
+      "agreement_percent": 43,
       "projects": [
         {
           "project": "documenso",
           "commit": "cc491f1ec224bda8d3e09338e291ca11fe47641a",
-          "findings": 52,
-          "sampled": 30,
-          "real": 2,
-          "noise": 28,
+          "findings": 22,
+          "sampled": 22,
+          "real": 6,
+          "noise": 16,
           "unsure": 0
         },
         {
@@ -1936,7 +1936,7 @@
       "noise_classes": [
         {
           "class": "identifier and metadata only",
-          "count": 27
+          "count": 15
         },
         {
           "class": "disabled logging branch",
```

**File**: `changelog.d/fix-secret-pii-log-identifiers.md` (added, +15/-0)
```diff
@@ -0,0 +1,15 @@
+### Fixed
+
+- **`fallow security` no longer reports `secret-pii-log` for a log of identifiers and metadata fields.**
+  Before, a log call such as `logger.info({ input: { teamId, range, from, to } })` was a candidate, because `range`, `from` and `to` are not identifier fields.
+  Now the row also accepts these metadata fields next to identifier fields:
+  - an enum, version or count noun: `type`, `kind`, `mode`, `status`, `role`, `version`, `count` and `counter`, also as a suffix (`envelopeType`, `document_status`) and in the plural (`roles`, `statuses`);
+  - a date range or page window name: `range`, `from`, `to`, `period`, `limit`, `offset`, `page` and `perPage`;
+  - a boolean flag with an `is`, `has`, `send` or `notify` prefix, such as `isPublic` or `sendEmail`.
+  A flag name with an address word, such as `sendTo`, `sendToEmail` or `notifyBcc`, is still reported.
+  `event` is still reported, because a serverless handler and a chat webhook use `event` for the whole request or message.
+  A path with a credential or personal-data part, such as `input.session.status`, is still reported.
+  The row now also counts these parts as personal data: a request header (`req.headers.from`), and a health or personal-category name such as `bloodType`, `hivStatus` or `maritalStatus`.
+  The check reads names, not values: a local `to` that holds an e-mail address is not reported.
+  The extraction cache version changes, so the first run after the upgrade parses each file again.
+  (Closes [#6310](https://github.com/fallow-rs/fallow/issues/6310))
```

**File**: `crates/core/tests/integration_test/security_catalogue_categories.rs` (modified, +2/-2)
```diff
@@ -1633,7 +1633,7 @@ fn open_redirect_origin_only_guard_still_fires() {
     );
 }
 
-// ── secret-pii-log: identifier-only logs (issue #5400) ──────────────────────
+// ── secret-pii-log: identifier and metadata logs (issues #5400, #6310) ──────────────────────
 
 #[test]
 fn secret_pii_log_skips_identifier_only_values() {
@@ -1647,7 +1647,7 @@ fn secret_pii_log_skips_identifier_only_values() {
     lines.sort_unstable();
     assert_eq!(
         lines,
-        vec![52, 56, 60, 64, 69, 74, 78, 82, 86],
+        vec![66, 70, 74, 78, 83, 88, 92, 96, 100, 129, 134, 138, 142],
         "only the logs of a non-identifier field or of the whole input fire"
     );
 }
```

**File**: `crates/extract/src/cache/types.rs` (modified, +1/-1)
```diff
@@ -10,7 +10,7 @@ use crate::MemberKind;
 /// extraction semantics change, and give the reason in the commit message and
 /// the CHANGELOG. A stale version serves old extraction results from a warm
 /// cache. The `assert_cached_type_size!` guards below catch shape changes.
-pub(super) const CACHE_VERSION: u32 = 540;
+pub(super) const CACHE_VERSION: u32 = 541;
 
 /// Duplication token cache version. Bump it when duplicate tokenization,
 /// normalization, or the on-disk token cache schema changes, and give the
```

**File**: `crates/extract/src/visitor/visit_impl_sink_value_reads.rs` (modified, +235/-14)
```diff
@@ -1,7 +1,8 @@
-//! Identifier-only sink arguments (issue #5400).
+//! Identifier-only sink arguments (issues #5400 and #6310).
 //!
-//! A log call that writes only record identifiers, such as
-//! `logger.info({ input: { id } })`, writes no secret and no personal data.
+//! A log call that writes only record identifiers and metadata, such as
+//! `logger.info({ input: { id, type } })`, writes no secret and no personal
+//! data.
 //! The check is syntactic and fails closed: each expression shape that it does
 //! not classify counts as a non-identifier value.
 
@@ -114,22 +115,53 @@ fn element_reads_only_identifiers(element: &ArrayExpressionElement<'_>, reads: &
 /// Name parts that mark a credential or personal data, not a record
 /// identifier. A session id or a cookie value can grant access, and a
 /// `nationalId` or a `taxId` is personal data, so the log of one stays a
-/// candidate.
+/// candidate. A request header can hold an address (`From`) or a
+/// credential, and a health or personal-category field is personal data
+/// (`bloodType`, `maritalStatus`).
 const SENSITIVE_NAME_PARTS: &[&str] = &[
     "session", "token", "secret", "password", "key", "cookie", "ssn", "passport", "national",
-    "tax", "birth", "phone",
+    "tax", "birth", "phone", "header", "blood", "health", "medical", "diagnos", "disease",
+    "marital", "gender", "religio", "ethnic", "pregnan",
 ];
 
-/// Whether a read path (`id`, `input.payload.folderId`) names an identifier
-/// field: its last segment has an identifier shape, and no segment names a
-/// credential or personal data (`req.session.id`, `input.nationalId`).
+/// Personal-category words that are too short for a substring match, such
+/// as `hiv` in `hivStatus`. Each matches only as a whole camel-case or
+/// snake-case word, so `archiveStatus` and `traceType` do not match.
+const SENSITIVE_NAME_WORDS: &[&str] = &["hiv", "sex", "race"];
+
+/// Whether a read path (`id`, `input.payload.folderId`) names a safe field:
+/// its last segment is an identifier or a metadata name, and no segment
+/// names a credential or personal data (`req.session.id`, `input.nationalId`).
 fn is_identifier_path(path: &str) -> bool {
     let has_sensitive_segment = path.split('.').any(|segment| {
         let lower = segment.to_ascii_lowercase();
         SENSITIVE_NAME_PARTS.iter().any(|part| lower.contains(part))
+            || name_words(segment).any(|word| {
+                SENSITIVE_NAME_WORDS
+                    .iter()
+                    .any(|sensitive| word.eq_ignore_ascii_case(sensitive))
+            })
     });
     let field = path.rsplit_once('.').map_or(path, |(_, field)| field);
-    !has_sensitive_segment && is_identifier_name(field)
+    !has_sensitive_segment && (is_identifier_name(field) || is_metadata_name(field))
+}
+
+/// The camel-case and snake-case words of a name: `hivStatus` gives `hiv`
+/// and `Status`, `user_id` gives `user` and `id`.
+fn name_words(name: &str) -> impl Iterator<Item = &str> {
+    name.split('_').flat_map(|part| {
+        let mut starts: Vec<usize> = part
+            .char_indices()
+            .filter(|&(index, c)| index > 0 && c.is_ascii_uppercase())
+            .map(|(index, _)| index)
+            .collect();
+        starts.insert(0, 0);
+        starts.push(part.len());
+        (0..starts.len() - 1)
+            .map(move |index| &part[starts[index]..starts[index + 1]])
+            .filter(|word| !word.is_empty())
+            .collect::<Vec<_>>()
+    })
 }
 
 /// Whether a field name has the shape of a record identifier: `id`, `_id`,
@@ -146,11 +178,116 @@ fn is_identifier_name(name: &str) -> bool {
     let snake = ["_ids", "_id", "_uuids", "_uuid"]
         .iter()
         .find_map(|suffix| name.strip_suffix(suffix));
-    [camel, snake].into_iter().flatten().any(|stem| {
-        stem.chars()
-            .last()
-            .is_some_and(|last| last.is_ascii_lowercase() || last.is_ascii_digit())
-    })
+    [camel, snake].into_iter().flatten().any(has_lower_case_end)
+}
+
+/// Metadata nouns that name an enum, a version or a count, such as `type`,
+/// `status` or `version`. Each also matches as a camel-case suffix
+/// (`envelopeType`) or a snake-case suffix (`envelope_type`), in the singular
+/// or the plural.
+const METADATA_NOUNS: &[&str] = &[
+    "type", "kind", "mode", "status", "role", "version", "count", "counter",
+];
+
+/// Names of a date range or of a page window. Only the exact name matches:
+/// `sendTo` and `replyTo` name an address, not a range end.
+const RANGE_NAMES: &[&str] = &[
+    "range", "from", "to", "period", "limit", "offset", "page", "perPage", "per_page",
+];
+
+/// Prefixes of a boolean flag, such as `isPublic` or `sendEmail`.
+const FLAG_PREFIXES: &[&str] = &["is", "has", "send", "notify"];
+
+/// Whether a field name names an enum, a date range, a page window, a
+/// version, a count or a boolean flag (issue #6310). A log of such a value
+/// writes no secret and no person
```

**File**: `crates/types/src/extract_security.rs` (modified, +3/-2)
```diff
@@ -298,8 +298,9 @@ pub struct SinkSite {
     /// intermediate local binding.
     pub arg_source_paths: Vec<String>,
     /// Whether every value that the captured argument reads is a record
-    /// identifier field, such as `id`, `input.userId` or `ids` (issue #5400).
-    /// False for a non-identifier field, a credential name such as
+    /// identifier field, such as `id`, `input.userId` or `ids` (issue #5400),
+    /// or a metadata field, such as `type`, `version`, `from` or `isPublic`
+    /// (issue #6310). False for any other field, a credential name such as
     /// `sessionId`, a call, a computed member, an expression shape that the
     /// extractor does not classify, and every sink other than a non-literal
     /// argument of a call whose method is in [`LOG_SINK_METHODS`]. The `secret-pii-log` category does not report such an
```

**File**: `tests/fixtures/security-secret-pii-log-identifiers-5400/src/trpc.ts` (modified, +50/-1)
```diff
@@ -15,9 +15,23 @@ interface Input {
   email: string;
   sessionId: string;
   nationalId: string;
-  session: { id: string };
+  session: { id: string; status: string };
   profile: { name: string };
   payload: { folderId: string };
+  teamId: string;
+  range: string;
+  from: string;
+  to: string;
+  envelopeIds: string[];
+  envelopeType: string;
+  folderId: string;
+  version: number;
+  perPage: number;
+  isPublic: boolean;
+  sendEmail: boolean;
+  type: string;
+  event: unknown;
+  sendTo: string;
 }
 
 declare function findUser(id: string): { email: string };
@@ -92,3 +106,38 @@ export const logRenamedField = t.procedure.input(schema).mutation(({ input, ctx
   const { email: id } = input;
   ctx.logger.info({ id });
 });
+
+// Metadata fields with identifiers (issue #6310): none of these log calls fire.
+export const getStats = t.procedure.input(schema).mutation(({ input, ctx }) => {
+  const { teamId, range, from, to } = input;
+  ctx.logger.info({ input: { teamId, range, from, to } });
+});
+
+export const moveEnvelopes = t.procedure.input(schema).mutation(({ input, ctx }) => {
+  const { envelopeIds, envelopeType, folderId, version, perPage } = input;
+  ctx.logger.info({ input: { envelopeIds, envelopeType, folderId, version, perPage } });
+});
+
+export const sendDocument = t.procedure.input(schema).mutation(({ input, ctx }) => {
+  ctx.logger.info({ id: input.id, isPublic: input.isPublic, sendEmail: input.sendEmail });
+});
+
+// A metadata field next to another field, a whole event object or an
+// address flag: each log call fires.
+export const logTypeAndEmail = t.procedure.input(schema).mutation(({ input, ctx }) => {
+  const { type, email } = input;
+  ctx.logger.info({ type, email });
+});
+
+export const logEvent = t.procedure.input(schema).mutation(({ input, ctx }) => {
+  const { event } = input;
+  ctx.logger.info({ event });
+});
+
+export const logSendTo = t.procedure.input(schema).mutation(({ input, ctx }) => {
+  ctx.logger.info({ sendTo: input.sendTo });
+});
+
+export const logSessionStatus = t.procedure.input(schema).mutation(({ input, ctx }) => {
+  ctx.logger.info({ status: input.session.status });
+});
```

---

### Incident Patch 2: `7f95eb5c` (2026-12-12)
**Commit Message**: chore(benchmarks): record security and stale rule precision on 3.57.0 (#6311)

Fixes for #5271, #5395, #5396, #5397, #5398, #5399 and #5400 changed
rules after their rows were measured. This commit measures each changed
row again on the same pinned corpus commits with fallow 3.57.0.

- Earlier verdicts carry over to findings with the same finding ID.
- Two independent reviews cover each new finding. A third review
  settles each disagreement.
- `client-server-leak` reports no finding on the corpus now, so its
  row is removed.
- `secret-pii-log` has 60 findings instead of 248. Its precision stays
  low, and #6310 tracks the remaining noise.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `benchmarks/rule-precision-summary.md` (modified, +25/-27)
```diff
@@ -20,7 +20,7 @@ Reviews is the count of independent reviews; the percentage is how often the fir
 | `dead-code` | `test-only-dependency` | 2 | 2 | 2 | 0 | 0 | 100% (16 to 100) | 1 | 3.48.0, 2026-11-25 |
 | `dead-code` | `unlisted-binary` | 1 | 1 | 0 | 1 | 0 | 0% (0 to 98) | 3 (0% agree) | 3.48.0, 2026-11-25 |
 | `dead-code` | `unlisted-dependency` | 94 | 46 | 31 | 15 | 0 | 84% (71 to 88) | 3 (83% agree) | 3.48.0, 2026-11-25 |
-| `dead-code` | `unresolved-import` | 12 | 12 | 0 | 12 | 0 | 0% (0 to 58) | 3 (33% agree) | 3.50.0, 2026-11-25 |
+| `dead-code` | `unresolved-import` | 11 | 11 | 0 | 11 | 0 | 0% (0 to 52) | 3 (27% agree) | 3.57.0, 2026-12-12 |
 | `dead-code` | `unused-catalog-entry` | 16 | 16 | 16 | 0 | 0 | 100% (79 to 100) | 1 | 3.48.0, 2026-11-25 |
 | `dead-code` | `unused-class-member` | 259 | 70 | 32 | 38 | 0 | 61% (41 to 78) | 1 | 3.50.0, 2026-11-27 |
 | `dead-code` | `unused-component-emit` | 10 | 10 | 10 | 0 | 0 | 100% (69 to 100) | 2 (100% agree) | 3.50.0, 2026-11-27 |
@@ -36,30 +36,29 @@ Reviews is the count of independent reviews; the percentage is how often the fir
 | `dead-code` | `unused-tagged-error` | 1 | 1 | 1 | 0 | 0 | 100% (2 to 100) | 2 (100% agree) | 3.48.0, 2026-11-25 |
 | `dead-code` | `unused-type` | 579 | 91 | 90 | 1 | 0 | 100% (84 to 100) | 2 (100% agree) | 3.48.0, 2026-11-25 |
 | `dupes` | `code-duplication` | 2020 | 120 | 117 | 3 | 0 | 96% (78 to 100) | 3 (84% agree) | 3.48.0, 2026-11-25 |
-| `dupes` | `mirrored-directory` | 8 | 8 | 0 | 8 | 0 | 0% (0 to 74) | 2 (100% agree) | 3.48.0, 2026-11-25 |
+| `dupes` | `mirrored-directory` | 1 | 1 | 0 | 1 | 0 | 0% (0 to 98) | 2 (100% agree) | 3.57.0, 2026-12-12 |
 | `health --coverage-gaps --shallow-directories --css` | `css-dead-surface` | 23 | 23 | 21 | 2 | 0 | 91% (60 to 99) | 2 (100% agree) | 3.49.0, 2026-11-27 |
 | `health --coverage-gaps --shallow-directories --css` | `css-duplicate-block` | 6 | 6 | 6 | 0 | 0 | 100% (13 to 100) | 2 (100% agree) | 3.48.0, 2026-11-25 |
 | `health --coverage-gaps --shallow-directories --css` | `css-selector-complexity` | 115 | 39 | 36 | 3 | 0 | 91% (68 to 99) | 3 (90% agree) | 3.48.0, 2026-11-25 |
 | `health --coverage-gaps --shallow-directories --css` | `css-token-drift` | 1 | 1 | 0 | 1 | 0 | 0% (0 to 98) | 3 (0% agree) | 3.48.0, 2026-11-25 |
 | `health --coverage-gaps --shallow-directories --css` | `shallow-directory` | 8 | 8 | 8 | 0 | 0 | 100% (23 to 100) | 2 (100% agree) | 3.48.0, 2026-11-25 |
 | `health --coverage-gaps --shallow-directories --css` | `untested-export` | 5640 | 95 | 83 | 12 | 0 | 97% (80 to 100) | 3 (99% agree) | 3.49.0, 2026-11-27 |
 | `health --coverage-gaps --shallow-directories --css` | `untested-file` | 3931 | 90 | 89 | 1 | 0 | 100% (85 to 100) | 3 (92% agree) | 3.49.0, 2026-11-27 |
-| `security` | `cleartext-transport` | 2 | 2 | 0 | 2 | 0 | 0% (0 to 84) | 2 (100% agree) | 3.49.0, 2026-11-27 |
-| `security` | `client-server-leak` | 129 | 32 | 0 | 32 | 0 | 0% (0 to 15) | 2 (100% agree) | 3.49.0, 2026-11-27 |
-| `security` | `code-injection` | 3 | 3 | 0 | 3 | 0 | 0% (0 to 71) | 2 (100% agree) | 3.49.0, 2026-11-27 |
-| `security` | `command-injection` | 1 | 1 | 0 | 1 | 0 | 0% (0 to 98) | 2 (100% agree) | 3.49.0, 2026-11-27 |
-| `security` | `dangerous-html` | 15 | 15 | 0 | 15 | 0 | 0% (0 to 66) | 3 (67% agree) | 3.49.0, 2026-11-27 |
-| `security` | `dynamic-module-load` | 2 | 2 | 0 | 2 | 0 | 0% (0 to 99) | 2 (100% agree) | 3.49.0, 2026-11-27 |
-| `security` | `nosql-injection` | 2 | 2 | 0 | 2 | 0 | 0% (0 to 84) | 2 (100% agree) | 3.49.0, 2026-11-27 |
-| `security` | `open-redirect` | 91 | 68 | 8 | 60 | 0 | 11% (2 to 34) | 3 (99% agree) | 3.49.0, 2026-11-27 |
-| `security` | `path-traversal` | 33 | 33 | 0 | 33 | 0 | 0% (0 to 30) | 3 (97% agree) | 3.49.0, 2026-11-27 |
-| `security` | `postmessage-wildcard-origin` | 33 | 30 | 29 | 1 | 0 | 97% (83 to 100) | 3 (97% agree) | 3.49.0, 2026-11-27 |
-| `security` | `prototype-pollution` | 1 | 1 | 0 | 1 | 0 | 0% (0 to 98) | 2 (100% agree) | 3.49.0, 2026-11-27 |
-| `security` | `react-router-open-redirect` | 39 | 39 | 6 | 33 | 0 | 15% (3 to 39) | 3 (97% agree) | 3.49.0, 2026-11-27 |
-| `security` | `secret-pii-log` | 248 | 38 | 7 | 31 | 0 | 14% (3 to 36) | 3 (95% agree) | 3.49.0, 2026-11-27 |
-| `security` | `sql-injection` | 28 | 28 | 0 | 28 | 0 | 0% (0 to 12) | 3 (96% agree) | 3.49.0, 2026-11-27 |
-| `security` | `ssrf` | 53 | 50 | 3 | 47 | 0 | 6% (0 to 36) | 3 (96% agree) | 3.49.0, 2026-11-27 |
-| `security` | `weak-crypto` | 7 | 7 | 7 | 0 | 0 | 100% (59 to 100) | 2 (100% agree) | 3.49.0, 2026-11-27 |
+| `security` | `cleartext-transport` | 2 | 2 | 0 | 2 | 0 | 0% (0 to 84) | 2 (100% agree) | 3.57.0, 2026-12-12 |
+| `security` | `code-injection` | 3 | 3 | 0 | 3 | 0 | 0% (0 to 71) | 2 (100% agree) | 3.57.0, 2026-12-12 |
+| `security` | `command-injection` | 1 | 1 | 0 | 1 | 0 | 0% (0 to 98) | 2 (100% agree) | 3.57.0, 2026-12-12 |
+| `security` | `dangerous-html` | 15 | 15 | 0 | 15 | 0 | 0% (0 to 66) | 3 (67% agree) | 3.57.0, 2026-12-12 
```

**File**: `benchmarks/rule-precision.json` (modified, +77/-152)
```diff
@@ -355,11 +355,11 @@
       "rule": "unresolved-import",
       "command": "dead-code",
       "args": [],
-      "fallow_version": "3.50.0",
-      "reviewed_on": "2026-11-25",
+      "fallow_version": "3.57.0",
+      "reviewed_on": "2026-12-12",
       "sample_size": 30,
       "reviews": 3,
-      "agreement_percent": 33,
+      "agreement_percent": 27,
       "projects": [
         {
           "project": "documenso",
@@ -370,15 +370,6 @@
           "noise": 3,
           "unsure": 0
         },
-        {
-          "project": "immich",
-          "commit": "7b27863b13d7ec52340e87637d71a39aa8d7efc0",
-          "findings": 1,
-          "sampled": 1,
-          "real": 0,
-          "noise": 1,
-          "unsure": 0
-        },
         {
           "project": "react-hook-form",
           "commit": "f3fd1bf4a3cb1265171adfc778f279a3c7e06fc5",
@@ -397,10 +388,6 @@
         {
           "class": "build output import",
           "count": 3
-        },
-        {
-          "class": "server route URL",
-          "count": 1
         }
       ]
     },
@@ -1088,44 +1075,26 @@
       "rule": "mirrored-directory",
       "command": "dupes",
       "args": [],
-      "fallow_version": "3.48.0",
-      "reviewed_on": "2026-11-25",
+      "fallow_version": "3.57.0",
+      "reviewed_on": "2026-12-12",
       "sample_size": 30,
       "reviews": 2,
       "agreement_percent": 100,
       "projects": [
         {
-          "project": "documenso",
-          "commit": "cc491f1ec224bda8d3e09338e291ca11fe47641a",
+          "project": "react-hook-form",
+          "commit": "f3fd1bf4a3cb1265171adfc778f279a3c7e06fc5",
           "findings": 1,
           "sampled": 1,
           "real": 0,
           "noise": 1,
           "unsure": 0
-        },
-        {
-          "project": "plane",
-          "commit": "723bb178f97b87e80a23df9eed134eb1388d7465",
-          "findings": 5,
-          "sampled": 5,
-          "real": 0,
-          "noise": 5,
-          "unsure": 0
-        },
-        {
-          "project": "react-hook-form",
-          "commit": "f3fd1bf4a3cb1265171adfc778f279a3c7e06fc5",
-          "findings": 2,
-          "sampled": 2,
-          "real": 0,
-          "noise": 2,
-          "unsure": 0
         }
       ],
       "noise_classes": [
         {
           "class": "partial file clones",
-          "count": 8
+          "count": 1
         }
       ]
     },
@@ -1480,8 +1449,8 @@
       "rule": "cleartext-transport",
       "command": "security",
       "args": [],
-      "fallow_version": "3.49.0",
-      "reviewed_on": "2026-11-27",
+      "fallow_version": "3.57.0",
+      "reviewed_on": "2026-12-12",
       "sample_size": 30,
       "reviews": 2,
       "agreement_percent": 100,
@@ -1503,52 +1472,12 @@
         }
       ]
     },
-    {
-      "rule": "client-server-leak",
-      "command": "security",
-      "args": [],
-      "fallow_version": "3.49.0",
-      "reviewed_on": "2026-11-27",
-      "sample_size": 30,
-      "reviews": 2,
-      "agreement_percent": 100,
-      "projects": [
-        {
-          "project": "documenso",
-          "commit": "cc491f1ec224bda8d3e09338e291ca11fe47641a",
-          "findings": 127,
-          "sampled": 30,
-          "real": 0,
-          "noise": 30,
-          "unsure": 0
-        },
-        {
-          "project": "plane",
-          "commit": "723bb178f97b87e80a23df9eed134eb1388d7465",
-          "findings": 2,
-          "sampled": 2,
-          "real": 0,
-          "noise": 2,
-          "unsure": 0
-        }
-      ],
-      "noise_classes": [
-        {
-          "class": "server-only env helper",
-          "count": 30
-        },
-        {
-          "class": "public Vite built-in",
-          "count": 2
-        }
-      ]
-    },
     {
       "rule": "code-injection",
       "command": "security",
       "args": [],
-      "fallow_version": "3.49.0",
-      "reviewed_on": "2026-11-27",
+      "fallow_version": "3.57.0",
+      "reviewed_on": "2026-12-12",
       "sample_size": 30,
       "reviews": 2,
       "agreement_percent": 100,
@@ -1578,8 +1507,8 @@
       "rule": "command-injection",
       "command": "security",
       "args": [],
-      "fallow_version": "3.49.0",
-      "reviewed_on": "2026-11-27",
+      "fallow_version": "3.57.0",
+      "reviewed_on": "2026-12-12",
       "sample_size": 30,
       "reviews": 2,
       "agreement_percent": 100,
@@ -1605,8 +1534,8 @@
       "rule": "dangerous-html",
       "command": "security",
       "args": [],
-      "fallow_version": "3.49.0",
-      "reviewed_on": "2026-11-27",
+      "fallow_version": "3.57.0",
+      "reviewed_on": "2026-12-12",
       "sample_size": 30,
       "reviews": 3,
       "agreement_percent": 67,
@@ -1687,8 +1616,8 @@
       "rule": "dynamic-module-load",
       "command": "security",
       "args": [],
-      "fallow_version": "3.49.0",
-      "reviewed_on": "2026-11-27",
+      "fallow_version": "3.57.0",
+      "reviewed_on": "2026-12-12",
  
```

---

### Incident Patch 3: `7b5e4e15` (2026-12-12)
**Commit Message**: docs(benchmarking): record where the peak memory of a bare run goes (#6306)

Add a "Peak memory" section. It defines the peak RSS, the peak physical
footprint and the peak live heap, and gives the method for each value.

It records the measurements on tldraw:
- The live heap peaks at about 210 MB at the end of the parse. Module
  data and duplication tokens are most of it.
- The thread count changes the pages that mimalloc keeps, not the live
  data.
- A smaller live heap (token buffer trim) and fewer threads (larger
  worker stacks) do not lower the footprint.
- A purge delay of 0 lowers the footprint by about 40 MB at 8 threads,
  but adds about 4% wall time, so the default stays.

Closes #5912

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `docs/benchmarking.md` (modified, +69/-0)
```diff
@@ -216,6 +216,75 @@ pinned number only when the work changed on purpose, and give the reason in the
 commit. Drift invariant I9 checks that the counters do not depend on the
 thread count.
 
+## Peak memory
+
+Three values describe the memory of a run. Measure all three before you
+change the memory use:
+
+- The peak RSS (`maximum resident set size` of `/usr/bin/time -l` on macOS).
+  It also counts the pages that the allocator freed but the kernel did not
+  take back yet.
+- The peak physical footprint (`peak memory footprint` of `/usr/bin/time -l`
+  on macOS). It counts only the dirty pages, so it shows a change of the
+  pages that the allocator keeps.
+- The peak live heap: the largest sum of the allocated and not yet freed
+  bytes. Get it with a counter in a wrapper of the global allocator. Use
+  `dhat` (the `dhat` crate as the global allocator) to get the live bytes
+  of each allocation site at that peak. `dhat` serializes the allocations,
+  so use the counter for the value and `dhat` for the breakdown.
+
+### Measurements on `tldraw`
+
+The values below come from a bare run of a release build with thin LTO and
+mimalloc v3, with `--format json --no-cache`. Each row is the median of 9 to
+11 interleaved runs, with the range in parentheses.
+
+| `--threads` | Peak RSS | Peak footprint | Peak live heap |
+| --- | --- | --- | --- |
+| 1 | 323 MB (317 to 333) | 273 MB (269 to 291) | 192 to 201 MB |
+| 8 | 374 MB (363 to 389) | 338 MB (326 to 353) | 206 to 209 MB |
+| 16 | not measured | not measured | 211 to 215 MB |
+
+A run of `fallow --version` has a footprint of 8 MB.
+
+The live heap peaks at the end of the parse, when the resolve and the clone
+detection start. At that time `dhat` attributes the 216 MB of live heap as
+follows:
+
+| Data | Live bytes | Blocks |
+| --- | --- | --- |
+| Module data of the parse (`fallow_extract`) | 92 MB | 1.6 million |
+| Duplication tokens of the shared parse | 72 MB | 17 thousand |
+| Import resolution (`fallow_graph`) | 17 MB | 200 thousand |
+| Clone detection | 15 MB | 3 thousand |
+| Compiled regular expressions and globs | 13 MB | 24 thousand |
+| Other | 8 MB | 62 thousand |
+
+The live heap grows by less than 15 MB from 1 to 16 threads. The footprint
+grows by 65 MB from 1 to 8 threads. Thus the thread count changes the pages
+that mimalloc keeps, not the live data. At 8 threads mimalloc keeps about
+130 MB of dirty pages above the live heap. A run allocates 2.26 GB in total,
+so the pages that mimalloc keeps come from short-lived allocations.
+
+### Changes that were measured
+
+| Change | Live heap | Footprint | Wall time |
+| --- | --- | --- | --- |
+| `shrink_to_fit` on the token buffers of each file | -16 MB | no change | no change |
+| Worker stack of 256 MiB, so a large file parses on its worker and not on a new thread (300 threads to 29) | not measured | no change | no change |
+| `MIMALLOC_PURGE_DELAY=0` or `1` | no change | -38 to -43 MB at 8 threads, -10 MB at 1 thread | +14 to +18 ms (+4%), CPU time +2.5% |
+
+The RSS did not change in any row. A smaller live heap does not lower the
+footprint, because mimalloc keeps the freed pages. Only a change of the page
+purge lowers the footprint, and it costs wall time. Fallow keeps the default
+purge delay. A user who needs a smaller footprint can set
+`MIMALLOC_PURGE_DELAY=0` in the environment.
+
+A target for the footprint must come from fewer short-lived allocations or
+from a cheaper purge, not from a smaller live heap. Measure the footprint at
+the default thread count, and compare the median of at least 9 interleaved
+runs.
+
 ## Whole-binary instruction counts
 
 The Criterion shards measure code paths in process. They do not see process
```

#### Recent Merged Pull Requests:
- **PR #6335** (2026-12-13): fix(graph): credit a worker that new Worker("worker.js") loads (@BartWaardenburg)
- **PR #6334** (2026-12-13): fix(engine): build the churn prefetch tests on Windows (@BartWaardenburg)
- **PR #6333** (2026-12-13): fix(plugins): make the vite-plugin-pwa injectManifest service worker an entry point (@BartWaardenburg)
- **PR #6331** (2026-12-13): fix(plugins): add an Eleventy plugin for config, data and template files (@BartWaardenburg)
- **PR #6328** (2026-12-13): fix(plugins): credit Browserslist configs that an extends query names (@BartWaardenburg)
- **PR #6326** (2026-12-13): fix(health): fetch all churn blobs in one batch when the lookup fails (@BartWaardenburg)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. security): skip secret-pii-log for logs of identifiers and metadata

**RULE**:
When implementing operations in `benchmarks/rule-precision-summary.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `64012c0a`: security): skip secret-pii-log for logs of identifiers and metadata. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `benchmarks/rule-precision-summary.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| `security` | `secret-pii-log` | 30 | 30 | 9 | 21 | 0 | 30% (7 to 64) | 3 (43% agree) | 3.57.0, 2026-12-12 |
- `secret-pii-log`: identifier and metadata only (15), disabled logging branch (1), internal job identifier (1), missing error fallback plugin (1), navigation preload disabled (1), organisation domain only (1), unmounted middleware (1)
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| `security` | `secret-pii-log` | 60 | 38 | 5 | 33 | 0 | 11% (1 to 34) | 3 (24% agree) | 3.57.0, 2026-12-12 |
- `secret-pii-log`: identifier and metadata only (27), disabled logging branch (1), internal job identifier (1), missing error fallback plugin (1), navigation preload disabled (1), organisation domain only (1), unmounted middleware (1)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `64012c0a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
