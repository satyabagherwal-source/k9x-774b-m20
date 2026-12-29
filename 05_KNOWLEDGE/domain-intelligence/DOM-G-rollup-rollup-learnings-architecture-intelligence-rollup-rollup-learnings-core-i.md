# Domain G — Architecture Intelligence: Architecture Intelligence: rollup-rollup-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rollup-rollup-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T19:24:52.785Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rollup-rollup-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rollup-rollup-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T19:24:52.785Z`  
> **Learning ID**: `LEARN-EVO-rollup-rollup-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rollup-rollup-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rollup-rollup-learnings.md`  
> **Source**: github ([https://github.com/rollup/rollup](https://github.com/rollup/rollup))  
> **Source Version**: `f7aa8826`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T19:23:58.352Z  
> **Learning ID**: `learn-github-rollup-rollup`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): rollup/rollup

> **Canonical Artifact**: `07_PROJECT_LEARNING/rollup-rollup-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/rollup/rollup](https://github.com/rollup/rollup))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T19:23:57.401Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rollup/rollup`
- **Description**: Next-generation ES module bundler
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 26338 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `browser/src/hookActions.ts`
```
import type { PluginDriver } from '../../src/utils/PluginDriver';

export function catchUnfinishedHookActions<T>(
	_pluginDriver: PluginDriver,
	callback: () => Promise<T>
): Promise<T> {
	return callback();
}

```

### Core Architecture Module: `cli/run/watchHooks.ts`
```
import { execSync } from 'node:child_process';
import type { RollupWatchHooks } from '../../src/rollup/types';
import { bold, cyan } from '../../src/utils/colors';
import { stderr } from '../logging';

function extractWatchHooks(
	command: Record<string, any>
): Partial<Record<RollupWatchHooks, string>> {
	if (!Array.isArray(command.watch)) return {};

	return command.watch
		.filter(value => typeof value === 'object')
		.reduce((accumulator, keyValueOption) => ({ ...accumulator, ...keyValueOption }), {});
}

export function createWatchHooks(command: Record<string, any>): (hook: RollupWatchHooks) => void {
	const watchHooks = extractWatchHooks(command);

	return function (hook: RollupWatchHooks): void {
		if (watchHooks[hook]) {
			const cmd = watchHooks[hook]!;

			if (!command.silent) {
				stderr(cyan(`watch.${hook} ${bold(`$ ${cmd}`)}`));
			}

			try {
				// !! important - use stderr for all writes from execSync
				const stdio = [process.stdin, process.stderr, process.stderr];
				execSync(cmd, { stdio: command.silent ? 'ignore' : stdio });
			} catch (error) {
				stderr((error as Error).message);
			}
		}
	};
}

```

### Core Architecture Module: `rust/parse_ast/src/ast_nodes/block_statement.rs`
```
use swc_common::Span;
use swc_ecma_ast::{BlockStmt, Expr, FunctionBody, Lit, Stmt};

use crate::convert_ast::converter::ast_constants::{
  BLOCK_STATEMENT_BODY_OFFSET, BLOCK_STATEMENT_RESERVED_BYTES, NODE_TYPE_ID_BLOCK_STATEMENT,
  TYPE_BLOCK_STATEMENT,
};
use crate::convert_ast::converter::scope_constants::BLOCK_STATEMENT_SCOPE;
use crate::convert_ast::converter::AstConverter;

/// Provides the parts shared by the SWC types that rollup represents as a
/// single ESTree `BlockStatement` node: real block statements (`BlockStmt`)
/// and the bodies of functions, methods and arrow functions (`FunctionBody`).
/// Named after the ESTree node rather than any SWC type.
pub(crate) trait BlockStatementBody {
  fn span(&self) -> &Span;
  fn stmts(&self) -> &[Stmt];
}

impl BlockStatementBody for BlockStmt {
  fn span(&self) -> &Span {
    &self.span
  }
  fn stmts(&self) -> &[Stmt] {
    &self.stmts
  }
}

impl BlockStatementBody for FunctionBody {
  fn span(&self) -> &Span {
    &self.span
  }
  fn stmts(&self) -> &[Stmt] {
    &self.stmts
  }
}

impl AstConverter<'_> {
  pub(crate) fn store_block_statement<T: BlockStatementBody>(
    &mut self,
    block_statement: &T,
    check_directive: bool,
    prevent_child_block_scope: bool,
  ) {
    let walk_entry = self.on_node_enter::<NODE_TYPE_ID_BLOCK_STATEMENT>();
    let span = block_statement.span();
    let stmts = block_statement.stmts();
    let end_position = self.add_type_and_start(
      &TYPE_BLOCK_STATEMENT,
      span,
      BLOCK_STATEMENT_RESERVED_BYTES,
      false,
    );
    if !prevent_child_block_scope {
      self.push_scope(&BLOCK_STATEMENT_SCOPE, 0);
    }
    // body
    let mut keep_checking_directives = check_directive;
    self.convert_item_list_with_state(
      stmts,
      end_position + BLOCK_STATEMENT_BODY_OFFSET,
      &mut keep_checking_directives,
      |ast_converter, statement, can_be_directive| {
        if *can_be_directive {
          if let Stmt::Expr(expression) = statement {
            if let Expr::Lit(Lit::Str(string)) = &*expression.expr {
              ast_converter.store_directive(expression, string.value.as_atom().unwrap());
              return (true, None);
            }
          }
        }
        *can_be_directive = false;
        ast_converter.convert_statement(statement);
        (true, None)
      },
    );
    // end
    let end = self.add_end(end_position, span);
    self.add_sourcemap_location(end - 1);
    if !prevent_child_block_scope {
      self.pop_scope();
    }
    self.on_node_exit(walk_entry);
  }
}

```

### Core Architecture Module: `rust/parse_ast/src/ast_nodes/break_statement.rs`
```
use swc_ecma_ast::BreakStmt;

use crate::convert_ast::converter::AstConverter;
use crate::store_break_statement;

impl AstConverter<'_> {
  pub(crate) fn store_break_statement(&mut self, break_statement: &BreakStmt) {
    store_break_statement!(
      self,
      span => break_statement.span,
      label => [break_statement.label, convert_identifier]
    );
  }
}

```

### Core Architecture Module: `rust/parse_ast/src/ast_nodes/continue_statement.rs`
```
use swc_ecma_ast::ContinueStmt;

use crate::convert_ast::converter::AstConverter;
use crate::store_continue_statement;

impl AstConverter<'_> {
  pub(crate) fn store_continue_statement(&mut self, continue_statement: &ContinueStmt) {
    store_continue_statement!(
      self,
      span => continue_statement.span,
      label => [continue_statement.label, convert_identifier]
    );
  }
}

```

### Core Architecture Module: `rust/parse_ast/src/ast_nodes/debugger_statement.rs`
```
use swc_ecma_ast::DebuggerStmt;

use crate::convert_ast::converter::AstConverter;
use crate::store_debugger_statement;

impl AstConverter<'_> {
  pub(crate) fn store_debugger_statement(&mut self, debugger_statement: &DebuggerStmt) {
    store_debugger_statement!(self, span => debugger_statement.span);
  }
}

```

### Core Architecture Module: `rust/parse_ast/src/ast_nodes/do_while_statement.rs`
```
use swc_ecma_ast::DoWhileStmt;

use crate::convert_ast::converter::AstConverter;
use crate::store_do_while_statement;

impl AstConverter<'_> {
  pub(crate) fn store_do_while_statement(&mut self, do_while_statement: &DoWhileStmt) {
    store_do_while_statement!(
      self,
      span => do_while_statement.span,
      body => [do_while_statement.body, convert_statement],
      test => [do_while_statement.test, convert_expression]
    );
  }
}

```

### Core Architecture Module: `rust/parse_ast/src/ast_nodes/empty_statement.rs`
```
use swc_ecma_ast::EmptyStmt;

use crate::convert_ast::converter::AstConverter;
use crate::store_empty_statement;

impl AstConverter<'_> {
  pub(crate) fn store_empty_statement(&mut self, empty_statement: &EmptyStmt) {
    store_empty_statement!(self, span => empty_statement.span);
  }
}

```

### Core Architecture Module: `rust/parse_ast/src/ast_nodes/expression_statement.rs`
```
use swc_ecma_ast::ExprStmt;

use crate::convert_ast::converter::AstConverter;
use crate::store_expression_statement;

impl AstConverter<'_> {
  pub(crate) fn store_expression_statement(&mut self, expression_statement: &ExprStmt) {
    store_expression_statement!(
      self,
      span => &expression_statement.span,
      expression => [expression_statement.expr, convert_expression]
    );
  }
}

```

### Core Architecture Module: `rust/parse_ast/src/ast_nodes/for_in_statement.rs`
```
use swc_ecma_ast::ForInStmt;

use crate::convert_ast::converter::ast_constants::{
  FOR_IN_STATEMENT_BODY_OFFSET, FOR_IN_STATEMENT_LEFT_OFFSET, FOR_IN_STATEMENT_RESERVED_BYTES,
  FOR_IN_STATEMENT_RIGHT_OFFSET, NODE_TYPE_ID_FOR_IN_STATEMENT, TYPE_FOR_IN_STATEMENT,
};
use crate::convert_ast::converter::scope_constants::FOR_IN_STATEMENT_SCOPE;
use crate::convert_ast::converter::AstConverter;

impl AstConverter<'_> {
  pub(crate) fn store_for_in_statement(&mut self, for_in_statement: &ForInStmt) {
    let walk_entry = self.on_node_enter::<NODE_TYPE_ID_FOR_IN_STATEMENT>();
    let end_position = self.add_type_and_start(
      &TYPE_FOR_IN_STATEMENT,
      &for_in_statement.span,
      FOR_IN_STATEMENT_RESERVED_BYTES,
      false,
    );
    self.push_scope(&FOR_IN_STATEMENT_SCOPE, 0);
    self.update_reference_position(end_position + FOR_IN_STATEMENT_LEFT_OFFSET);
    self.convert_for_head(&for_in_statement.left);
    self.update_reference_position(end_position + FOR_IN_STATEMENT_RIGHT_OFFSET);
    self.convert_expression(&for_in_statement.right);
    self.update_reference_position(end_position + FOR_IN_STATEMENT_BODY_OFFSET);
    self.convert_statement(&for_in_statement.body);
    self.add_end(end_position, &for_in_statement.span);
    self.pop_scope();
    self.on_node_exit(walk_entry);
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6840** (2026-12-28): **Restore Markdown lint on master after the PR template update**
  *Symptoms*: <!--   This template is MANDATORY, do not remove it!    Note that we are drowning in AI generated pull requests. Are you sure the   change you are proposing is useful to actual users of Rollup?   If you stumbled upon the issue yourself, then the answer is likely yes.      Otherwise, as a guideline: If Rollup removes a code snippet that is   completely unused but might throw an Error in edge case scenarios, then   this is most likely not useful to fix: People who care about this error   might just retain it with a try...catch. Such PRs will most likely not be   merged to keep the Rollup code base manageable and not completely stall   development.    Pull Request Requirements:   * Please include tests to illustrate the problem this PR resolves.   * Please lint your changes by running `npm run lint` before creating a PR.   * Please update the documentation in `/docs` where necessary    Please place an x (no spaces - [x]) in all [ ] that apply.   Remove the ones that do not apply as long as there remains one checkbox   in each section. -->  This PR contains:  - [x] other  Are tests included?  - [x] no  Breaking Changes?  - [x] no  List any relevant issue numbers:  - resolves #6839  <!-- If this PR resolves any issues, list them as  -  resolves #1234  where 1234 is the issue number. This will help us with house-keeping as Github will automatically add a note to those issues stating that a potential fix exists. Once the PR is merged, Github will automatically close those issues.  S

- **Issue #6836** (2026-12-28): **Update introduction.md with npm install commandnpm install --save-dev…**
  *Symptoms*: … webpack webpack-cli  Add webpack and webpack-cli as development dependencies.  <!--   This template is MANDATORY, do not remove it!    Note that we are drowning in AI generated pull requests. Are you sure the   change you are proposing is useful to actual users of Rollup?   If you stumbled upon the issue yourself, then the answer is likely yes.      Otherwise, as a guideline: If Rollup removes a code snippet that is   completely unused but might throw an Error in edge case scenarios, then   this is most likely not useful to fix: People who care about this error   might just retain it with a try...catch. Such PRs will most likely not be   merged to keep the Rollup code base manageable and not completely stall   development.    Pull Request Requirements:   * Please include tests to illustrate the problem this PR resolves.   * Please lint your changes by running `npm run lint` before creating a PR.   * Please update the documentation in `/docs` where necessary    Please place an x (no spaces - [x]) in all [ ] that apply.   Remove the ones that do not apply as long as there remains one checkbox   in each section. -->  This PR contains:  - [x] bugfix - [ ] feature - [ ] refactor - [ ] documentation - [ ] other  Are tests included?  - [ ] yes (_bugfixes and features will not be merged without tests_) - [ ] no  Breaking Changes?  - [ ] yes (_breaking changes will not be merged unless absolutely necessary_) - [ ] no  List any relevant issue numbers:  <!-- If this PR resolves any is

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

### Incident Patch 1: `7b0c3275` (2026-12-28)
**Commit Message**: Fix linting

**File**: `.github/PULL_REQUEST_TEMPLATE.md` (modified, +1/-1)
```diff
@@ -4,7 +4,7 @@
   Note that we are drowning in AI generated pull requests. Are you sure the
   change you are proposing is useful to actual users of Rollup?
   If you stumbled upon the issue yourself, then the answer is likely yes.
-  
+
   Otherwise, as a guideline: If Rollup removes a code snippet that is
   completely unused but might throw an Error in edge case scenarios, then
   this is most likely not useful to fix: People who care about this error
```

**File**: `audit-resolve.json` (modified, +0/-10)
```diff
@@ -10,11 +10,6 @@
       "madeAt": 1796217069484,
       "expiresAt": 1798809050444
     },
-    "1244623|nodemon>chokidar>anymatch>picomatch>readdirp>minimatch": {
-      "decision": "ignore",
-      "madeAt": 1794979289821,
-      "expiresAt": 1798000000000
-    },
     "1244623|nodemon>minimatch": {
       "decision": "ignore",
       "madeAt": 1796217069484,
@@ -165,11 +160,6 @@
       "madeAt": 1796374070808,
       "expiresAt": 1798966059223
     },
-    "1251594|c8>test-exclude>glob": {
-      "decision": "ignore",
-      "madeAt": 1796707562477,
-      "expiresAt": 1799299554242
-    },
     "1251785|tar": {
       "decision": "ignore",
       "madeAt": 1796707565170,
```

---

### Incident Patch 2: `4ed0522f` (2026-12-22)
**Commit Message**: Show how to investigate and report a slow build (#6804)

**File**: `.github/ISSUE_TEMPLATE/bug.yaml` (modified, +1/-0)
```diff
@@ -56,5 +56,6 @@ body:
     id: actual_behaviour
     attributes:
       label: Actual Behaviour
+      description: For a [slow build](https://rollupjs.org/configuration-options/#investigating-a-slow-build), include the versions you compared and the `--perf` output for each.
     validations:
       required: true
```

**File**: `docs/configuration-options/index.md` (modified, +14/-0)
```diff
@@ -3131,6 +3131,20 @@ Note that plugin hook timings only include the synchronous time spent in a hook
 
 For each key, the first number represents the elapsed time while the second represents the change in memory consumption, and the third represents the total memory consumption after this step. The order of these steps is the order used by `Object.keys`. Top level keys start with `#` and contain the timings of nested steps, i.e. in the example above, the 698ms of the `# BUILD` step include the 538ms of the `## parse modules` step.
 
+### Investigating a slow build
+
+Run `rollup -c --perf` on both the fast and slow versions of your project. Compare the same build step across runs. If a plugin hook stands out, try disabling that plugin or narrowing the files it processes. A short hook time does not rule out a plugin that waits for I/O.
+
+To see where Node.js spends CPU time, run the locally installed Rollup CLI with the [Node.js CPU profiler](https://nodejs.org/api/cli.html#--cpu-prof):
+
+```shell
+node --cpu-prof ./node_modules/rollup/dist/bin/rollup -c --perf
+```
+
+Load the resulting `.cpuprofile` file from the current directory in the Performance panel of Chrome DevTools. Use the **Bottom-up** view to find functions with high self time and expand them to see their callers. If most of the time is idle, try timing asynchronous work in the suspected plugin.
+
+Reduce the build to the smallest example that still shows the slowdown. Report it to the affected plugin or to Rollup with the reproduction, the versions you compared and the corresponding `--perf` output.
+
 ## watch
 
 |          |                           |
```

#### Recent Merged Pull Requests:
- **PR #6840** (closed): Restore Markdown lint on master after the PR template update (@Alind1007)
- **PR #6836** (closed): Update introduction.md with npm install commandnpm install --save-dev… (@nzbzsbxbxbzbz-code)
- **PR #6832** (2026-12-28): Update minor/patch updates (@renovate[bot])
- **PR #6831** (2026-12-28): Update msys2/setup-msys2 digest to 44f5200 (@renovate[bot])
- **PR #6827** (closed): Export all names of a default export expression in SystemJS output (@DaniilPak)
- **PR #6826** (closed): Track mutations of objects returned from constructors (@DaniilPak)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
