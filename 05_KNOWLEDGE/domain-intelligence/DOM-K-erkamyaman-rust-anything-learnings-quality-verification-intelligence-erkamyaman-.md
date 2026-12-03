# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: erkamyaman-rust-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-rust-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T15:00:52.760Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-rust-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-rust-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T15:00:52.760Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-rust-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), F (Design Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from erkamyaman-rust-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/erkamyaman-rust-anything-learnings.md`  
> **Source**: github ([https://github.com/erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything))  
> **Source Version**: `5d5d3fe5`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T15:00:41.035Z  
> **Learning ID**: `learn-github-erkamyaman-rust-anything`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): erkamyaman/rust-anything

> **Canonical Artifact**: `07_PROJECT_LEARNING/erkamyaman-rust-anything-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T15:00:40.921Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `erkamyaman/rust-anything`
- **Description**: Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 13373 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/code_path/fixtures/loops.js`
```
for (let i = 0; i < n; i++) { if (i) continue; if (j) break; }
for (;;) { if (a) break; }
while (a) { if (b) break; c(); }
do { if (x) continue; } while (y);
outer: for (const k of o) { for (const m in k) { if (m) continue outer; if (n) break outer; } }
while (true) {}
foo();

```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/code_path/state.rs`
```
//! lib/linter/code-path-analysis/code-path-state.js, fork-context.js and code-path-segment.js

use super::{CpId, EventKind, Graph, Raw, SegId, Segment};
use crate::ast::NodeId;

type FcId = usize;

pub(super) struct Sink {
    pub g: Graph,
    pub out: Vec<Raw>,
    pub node: NodeId,
}

impl Graph {
    fn new_segment(&mut self, id: String, all_prev: Vec<SegId>, reachable: bool) -> SegId {
        let prev = all_prev
            .iter()
            .copied()
            .filter(|p| self.reachable(*p))
            .collect();
        self.segments.push(Segment {
            id,
            next: Vec::new(),
            prev,
            all_next: Vec::new(),
            all_prev,
            reachable,
            used: false,
            looped_prev: Vec::new(),
        });
        (self.segments.len() - 1) as SegId
    }

    fn flatten_unused(&self, segs: &[SegId]) -> Vec<SegId> {
        let mut done: Vec<SegId> = Vec::new();
        for &s in segs {
            if done.contains(&s) {
                continue;
            }
            let seg = self.seg(s);
            if !seg.used {
                for &p in &seg.all_prev {
                    if !done.contains(&p) {
                        done.push(p);
                    }
                }
            } else {
                done.push(s);
            }
        }
        done
    }

    fn new_next(&mut self, id: String, all_prev: &[SegId]) -> SegId {
        let flat = self.flatten_unused(all_prev);
        let reachable = all_prev.iter().any(|p| self.reachable(*p));
        self.new_segment(id, flat, reachable)
    }

    fn new_unreachable(&mut self, id: String, all_prev: &[SegId]) -> SegId {
        let flat = self.flatten_unused(all_prev);
        let s = self.new_segment(id, flat, false);
        self.mark_used(s);
        s
    }

    fn new_disconnected(&mut self, id: String, all_prev: &[SegId]) -> SegId {
        let reachable = all_prev.iter().any(|p| self.reachable(*p));
        self.new_segment(id, Vec::new(), reachable)
    }

    pub(super) fn mark_used(&mut self, s: SegId) {
        let seg = &mut self.segments[s as usize];
        if seg.used {
            return;
        }
        seg.used = true;
        let reachable = seg.reachable;
        let prevs = seg.all_prev.clone();
        for p in prevs {
            let ps = &mut self.segments[p as usize];
            ps.all_next.push(s);
            if reachable {
                ps.next.push(s);
            }
        }
    }
}

#[derive(Clone, Copy)]
enum Make {
    Next,
    Unreachable,
    Disconnected,
}

struct ForkCtx {
    upper: Option<FcId>,
    count: usize,
    list: Vec<Vec<SegId>>,
}

struct BreakCtx {
    breakable: bool,
    label: Option<String>,
    broken: FcId,
}

#[derive(Clone)]
pub(super) struct ChoiceCtx {
    kind: &'static str,
    forking: bool,
    t: FcId,
    f: FcId,
    n: FcId,
    processed: bool,
}

struct SwitchCtx {
    has_case: bool,
    default_segs: Option<Vec<SegId>>,
    default_body: Option<Vec<SegId>>,
    found_empty_default: bool,
    last_is_default: bool,
    fork_count: usize,
}

#[derive(PartialEq, Clone, Copy)]
enum TryPos {
    Try,
    Catch,
    Finally,
}

struct TryCtx {
    has_finalizer: bool,
    position: TryPos,
    returned: Option<FcId>,
    thrown: FcId,
    last_try_reachable: bool,
    last_catch_reachable: bool,
}

#[derive(PartialEq, Clone, Copy)]
pub(super) enum LoopType {
    While,
    DoWhile,
    For,
    ForIn,
    ForOf,
}

struct LoopCtx {
    ty: LoopType,
    label: Option<String>,
    broken: FcId,
    test: Option<bool>,
    continue_dest: Option<Vec<SegId>>,
    entry: Option<Vec<SegId>>,
    continue_fc: Option<FcId>,
    end_of_init: Option<Vec<SegId>>,
    test_segs: Option<Vec<SegId>>,
    end_of_test: Option<Vec<SegId>>,
    update_segs: Option<Vec<SegId>>,
    end_of_update: Option<Vec<SegId>>,
    prev_segs: Option<Vec<SegId>>,
    left_segs: Option<Vec<SegId>>,
    end_of_left: Option<Vec<SegId>>,
}

enum Ctx {
    State,
    Try(usize),
}

pub(super) struct State {
    pub cp: CpId,
    prefix: String,
    n: u32,
    fcs: Vec<ForkCtx>,
    fork: FcId,
    choices: Vec<ChoiceCtx>,
    switches: Vec<SwitchCtx>,
    tries: Vec<TryCtx>,
    loops: Vec<LoopCtx>,
    breaks: Vec<BreakCtx>,
    chains: Vec<u32>,
    pub current: Vec<SegId>,
    pub initial: SegId,
    pub final_segs: Vec<SegId>,
    pub returned: Vec<SegId>,
    pub thrown: Vec<SegId>,
}

fn remove_from(v: &mut Vec<SegId>, x: SegId) {
    match v.iter().position(|e| *e == x) {
        Some(i) => {
            v.remove(i);
        }
        None => {
            v.pop();
        }
    }
}

fn add_returned_or_thrown(
    dest: &mut Vec<SegId>,
    others: &[SegId],
    all: &mut Vec<SegId>,
    segs: &[SegId],
) {
    for &s in segs {
        dest.push(s);
        if !others.contains(&s) {
            all.push(s);
        }
    }
}

impl State {
    pub fn new(cp: CpId, cp_id: &str, g: &mut Graph) -> State {
        let mut st = State {
            cp,
            prefix: format!("{cp_id}_"),
            n: 0,
            fcs: vec![ForkCtx {
                upper: None,
                count: 1,
                list: Vec::new(),
            }],
            fork: 0,
            choices: Vec::new(),
            switches: Vec::new(),
            tries: Vec::new(),
            loops: Vec::new(),
            breaks: Vec::new(),
            chains: Vec::new(),
            current: Vec::new(),
            initial: 0,
            final_segs: Vec::new(),
            returned: Vec::new(),
            thrown: Vec::new(),
        };
        let id = st.next_id();
        let root = g.new_segment(id, Vec::new(), true);
        st.fcs[0].list.push(vec![root]);
        st.initial = root;
        st
    }

    fn next_id(&mut self) -> String {
        self.n += 1;
        format!("{}{}", self.prefix, self.n)
    }

    pub fn head(&self) -> Vec<SegId> {
        self.fc_head(self.fork)
    }

    pub fn reachable(&self, g: &Graph) -> bool {
        self.fc_reachable(g, self.fork)
    }

    fn fc_head(&self, fc: FcId) -> Vec<SegId> {
        self.fcs[fc].list.last().cloned().unwrap_or_default()
    }

    fn fc_empty(&self, fc: FcId) -> bool {
        self.fcs[fc].list.is_empty()
    }

    fn fc_reachable(&self, g: &Graph, fc: FcId) -> bool {
        let h = self.fcs[fc].list.last();
        h.is_some_and(|h| !h.is_empty() && h.iter().any(|s| g.reachable(*s)))
    }

    fn fc_create(
        &mut self,
        g: &mut Graph,
        fc: FcId,
        range: Option<(i64, i64)>,
        make: Make,
    ) -> Vec<SegId> {
        let len = self.fcs[fc].list.len() as i64;
        let (b, e) = match range {
            Some((s, e)) => (
                if s >= 0 { s } else { len + s },
                if e >= 0 { e } else { len + e },
            ),
            None => (0, -1),
        };
        let mut out = Vec::new();
        for i in 0..self.fcs[fc].count {
            let mut all_prev = Vec::new();
            let mut j = b;
            while j <= e {
                if let Some(s) = self.fcs[fc].list.get(j as usize).and_then(|l| l.get(i)) {
                    all_prev.push(*s);
                }
                j += 1;
            }
            let id = self.next_id();
            out.push(match make {
                Make::Next => g.new_next(id, &all_prev),
                Make::Unreachable => g.new_unreachable(id, &all_prev),
                Make::Disconnected => g.new_disconnected(id, &all_prev),
            });
        }
        out
    }

    fn make_next(&mut self, g: &mut Graph, fc: FcId, s: i64, e: i64) -> Vec<SegId> {
        self.fc_create(g, fc, Some((s, e)), Make::Next)
    }

    fn merge_extra(&mut self, g: &mut Graph, fc: FcId, segs: Vec<SegId>) -> Vec<SegId> {
        let mut cur = segs;
        while cur.len() > self.fcs[fc].count {
            let length = cur.len() / 2;
            let mut merged = Vec::new();
            for i in 0..length {
                let id = self.next_id();
                merged.push(g.new_next(id, &[cur[i], cur[i + length]]));
            }
            cur = merged;
        }
        cur
    }

    fn fc_add(&mut self, g: &mut Graph, fc: FcId, segs: Vec<SegId>) {
        let m = self.merge_extra(g, fc, segs);
        self.fcs[fc].list.push(m);
    }

    fn fc_replace_head(&mut self, g: &mut Graph, fc: FcId, segs: Vec<SegId>) {
        let m = self.merge_extra(g, fc, segs);
        let list = &mut self.fcs[fc].list;
        list.pop();
        list.push(m);
    }

    fn fc_add_all(&mut self, fc: FcId, other: FcId) {
        let l = self.fcs[other].list.clone();
        self.fcs[fc].list.extend(l);
    }

    fn fc_new_empty(&mut self, parent: FcId, fork_leaving: bool) -> FcId {
        let count = if fork_leaving { 2 } else { 1 } * self.fcs[parent].count;
        self.fcs.push(ForkCtx {
            upper: Some(parent),
            count,
            list: Vec::new(),
        });
        self.fcs.len() - 1
    }

    fn upper(&self, fc: FcId) -> FcId {
        self.fcs[fc].upper.unwrap_or(fc)
    }

    fn return_ctx(&self) -> Ctx {
        for (i, t) in self.tries.iter().enumerate().rev() {
            if t.has_finalizer && t.position != TryPos::Finally {
                return Ctx::Try(i);
            }
        }
        Ctx::State
    }

    fn throw_ctx(&self) -> Ctx {
        for (i, t) in self.tries.iter().enumerate().rev() {
            if t.position == TryPos::Try || (t.has_finalizer && t.position == TryPos::Catch) {
                return Ctx::Try(i);
            }
        }
        Ctx::State
    }

    fn add_returned(&mut self, g: &mut Graph, segs: Vec<SegId>) {
        match self.return_ctx() {
            Ctx::State => add_returned_or_thrown(
                &mut self.returned,
                &self.thrown,
                &mut self.final_segs,
                &segs,
            ),
            Ctx::Try(i) => {
                if let Some(fc) = self.tries[i].returned {
                    
```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/core_rules.rs`
```
//! Generated from ESLint 10.15.0 lib/rules/index.js and conf/replacements.json.

pub const CORE_RULES: &[&str] = &[
    "accessor-pairs",
    "array-bracket-newline",
    "array-bracket-spacing",
    "array-callback-return",
    "array-element-newline",
    "arrow-body-style",
    "arrow-parens",
    "arrow-spacing",
    "block-scoped-var",
    "block-spacing",
    "brace-style",
    "callback-return",
    "camelcase",
    "capitalized-comments",
    "class-methods-use-this",
    "comma-dangle",
    "comma-spacing",
    "comma-style",
    "complexity",
    "computed-property-spacing",
    "consistent-return",
    "consistent-this",
    "constructor-super",
    "curly",
    "default-case",
    "default-case-last",
    "default-param-last",
    "dot-location",
    "dot-notation",
    "eol-last",
    "eqeqeq",
    "for-direction",
    "func-call-spacing",
    "func-name-matching",
    "func-names",
    "func-style",
    "function-call-argument-newline",
    "function-paren-newline",
    "generator-star-spacing",
    "getter-return",
    "global-require",
    "grouped-accessor-pairs",
    "guard-for-in",
    "handle-callback-err",
    "id-blacklist",
    "id-denylist",
    "id-length",
    "id-match",
    "implicit-arrow-linebreak",
    "indent",
    "indent-legacy",
    "init-declarations",
    "jsx-quotes",
    "key-spacing",
    "keyword-spacing",
    "line-comment-position",
    "linebreak-style",
    "lines-around-comment",
    "lines-around-directive",
    "lines-between-class-members",
    "logical-assignment-operators",
    "max-classes-per-file",
    "max-depth",
    "max-len",
    "max-lines",
    "max-lines-per-function",
    "max-nested-callbacks",
    "max-params",
    "max-statements",
    "max-statements-per-line",
    "multiline-comment-style",
    "multiline-ternary",
    "new-cap",
    "new-parens",
    "newline-after-var",
    "newline-before-return",
    "newline-per-chained-call",
    "no-alert",
    "no-array-constructor",
    "no-async-promise-executor",
    "no-await-in-loop",
    "no-bitwise",
    "no-buffer-constructor",
    "no-caller",
    "no-case-declarations",
    "no-catch-shadow",
    "no-class-assign",
    "no-compare-neg-zero",
    "no-cond-assign",
    "no-confusing-arrow",
    "no-console",
    "no-const-assign",
    "no-constant-binary-expression",
    "no-constant-condition",
    "no-constructor-return",
    "no-continue",
    "no-control-regex",
    "no-debugger",
    "no-delete-var",
    "no-div-regex",
    "no-dupe-args",
    "no-dupe-class-members",
    "no-dupe-else-if",
    "no-dupe-keys",
    "no-duplicate-case",
    "no-duplicate-imports",
    "no-else-return",
    "no-empty",
    "no-empty-character-class",
    "no-empty-function",
    "no-empty-pattern",
    "no-empty-static-block",
    "no-eq-null",
    "no-eval",
    "no-ex-assign",
    "no-extend-native",
    "no-extra-bind",
    "no-extra-boolean-cast",
    "no-extra-label",
    "no-extra-parens",
    "no-extra-semi",
    "no-fallthrough",
    "no-floating-decimal",
    "no-func-assign",
    "no-global-assign",
    "no-implicit-coercion",
    "no-implicit-globals",
    "no-implied-eval",
    "no-import-assign",
    "no-inline-comments",
    "no-inner-declarations",
    "no-invalid-regexp",
    "no-invalid-this",
    "no-irregular-whitespace",
    "no-iterator",
    "no-label-var",
    "no-labels",
    "no-lone-blocks",
    "no-lonely-if",
    "no-loop-func",
    "no-loss-of-precision",
    "no-magic-numbers",
    "no-misleading-character-class",
    "no-mixed-operators",
    "no-mixed-requires",
    "no-mixed-spaces-and-tabs",
    "no-multi-assign",
    "no-multi-spaces",
    "no-multi-str",
    "no-multiple-empty-lines",
    "no-native-reassign",
    "no-negated-condition",
    "no-negated-in-lhs",
    "no-nested-ternary",
    "no-new",
    "no-new-func",
    "no-new-native-nonconstructor",
    "no-new-object",
    "no-new-require",
    "no-new-symbol",
    "no-new-wrappers",
    "no-nonoctal-decimal-escape",
    "no-obj-calls",
    "no-object-constructor",
    "no-octal",
    "no-octal-escape",
    "no-param-reassign",
    "no-path-concat",
    "no-plusplus",
    "no-process-env",
    "no-process-exit",
    "no-promise-executor-return",
    "no-proto",
    "no-prototype-builtins",
    "no-redeclare",
    "no-regex-spaces",
    "no-restricted-exports",
    "no-restricted-globals",
    "no-restricted-imports",
    "no-restricted-modules",
    "no-restricted-properties",
    "no-restricted-syntax",
    "no-return-assign",
    "no-return-await",
    "no-script-url",
    "no-self-assign",
    "no-self-compare",
    "no-sequences",
    "no-setter-return",
    "no-shadow",
    "no-shadow-restricted-names",
    "no-spaced-func",
    "no-sparse-arrays",
    "no-sync",
    "no-tabs",
    "no-template-curly-in-string",
    "no-ternary",
    "no-this-before-super",
    "no-throw-literal",
    "no-trailing-spaces",
    "no-unassigned-vars",
    "no-undef",
    "no-undef-init",
    "no-undefined",
    "no-underscore-dangle",
    "no-unexpected-multiline",
    "no-unmodified-loop-condition",
    "no-unneeded-ternary",
    "no-unreachable",
    "no-unreachable-loop",
    "no-unsafe-finally",
    "no-unsafe-negation",
    "no-unsafe-optional-chaining",
    "no-unused-expressions",
    "no-unused-labels",
    "no-unused-private-class-members",
    "no-unused-vars",
    "no-use-before-define",
    "no-useless-assignment",
    "no-useless-backreference",
    "no-useless-call",
    "no-useless-catch",
    "no-useless-computed-key",
    "no-useless-concat",
    "no-useless-constructor",
    "no-useless-escape",
    "no-useless-rename",
    "no-useless-return",
    "no-var",
    "no-void",
    "no-warning-comments",
    "no-whitespace-before-property",
    "no-with",
    "nonblock-statement-body-position",
    "object-curly-newline",
    "object-curly-spacing",
    "object-property-newline",
    "object-shorthand",
    "one-var",
    "one-var-declaration-per-line",
    "operator-assignment",
    "operator-linebreak",
    "padded-blocks",
    "padding-line-between-statements",
    "prefer-arrow-callback",
    "prefer-const",
    "prefer-destructuring",
    "prefer-exponentiation-operator",
    "prefer-named-capture-group",
    "prefer-numeric-literals",
    "prefer-object-has-own",
    "prefer-object-spread",
    "prefer-promise-reject-errors",
    "prefer-reflect",
    "prefer-regex-literals",
    "prefer-rest-params",
    "prefer-spread",
    "prefer-template",
    "preserve-caught-error",
    "quote-props",
    "quotes",
    "radix",
    "require-atomic-updates",
    "require-await",
    "require-unicode-regexp",
    "require-yield",
    "rest-spread-spacing",
    "semi",
    "semi-spacing",
    "semi-style",
    "sort-imports",
    "sort-keys",
    "sort-vars",
    "space-before-blocks",
    "space-before-function-paren",
    "space-in-parens",
    "space-infix-ops",
    "space-unary-ops",
    "spaced-comment",
    "strict",
    "switch-colon-spacing",
    "symbol-description",
    "template-curly-spacing",
    "template-tag-spacing",
    "unicode-bom",
    "use-isnan",
    "valid-typeof",
    "vars-on-top",
    "wrap-iife",
    "wrap-regex",
    "yield-star-spacing",
    "yoda",
];

pub const REPLACED: &[(&str, &str)] = &[
    ("generator-star", "generator-star-spacing"),
    ("global-strict", "strict"),
    (
        "no-arrow-condition",
        "no-confusing-arrow, no-constant-condition",
    ),
    ("no-comma-dangle", "comma-dangle"),
    ("no-empty-class", "no-empty-character-class"),
    ("no-empty-label", "no-labels"),
    ("no-extra-strict", "strict"),
    ("no-reserved-keys", "quote-props"),
    ("no-space-before-semi", "semi-spacing"),
    ("no-wrap-func", "no-extra-parens"),
    ("space-after-function-name", "space-before-function-paren"),
    ("space-after-keywords", "keyword-spacing"),
    (
        "space-before-function-parentheses",
        "space-before-function-paren",
    ),
    ("space-before-keywords", "keyword-spacing"),
    (
        "space-in-brackets",
        "object-curly-spacing, array-bracket-spacing, computed-property-spacing",
    ),
    ("space-return-throw-case", "keyword-spacing"),
    ("space-unary-word-ops", "space-unary-ops"),
    ("spaced-line-comment", "spaced-comment"),
];

pub const RULE_TYPES: &[(&str, &str)] = &[
    ("accessor-pairs", "suggestion"),
    ("array-bracket-newline", "layout"),
    ("array-bracket-spacing", "layout"),
    ("array-callback-return", "problem"),
    ("array-element-newline", "layout"),
    ("arrow-body-style", "suggestion"),
    ("arrow-parens", "layout"),
    ("arrow-spacing", "layout"),
    ("block-scoped-var", "suggestion"),
    ("block-spacing", "layout"),
    ("brace-style", "layout"),
    ("callback-return", "suggestion"),
    ("camelcase", "suggestion"),
    ("capitalized-comments", "suggestion"),
    ("class-methods-use-this", "suggestion"),
    ("comma-dangle", "layout"),
    ("comma-spacing", "layout"),
    ("comma-style", "layout"),
    ("complexity", "suggestion"),
    ("computed-property-spacing", "layout"),
    ("consistent-return", "suggestion"),
    ("consistent-this", "suggestion"),
    ("constructor-super", "problem"),
    ("curly", "suggestion"),
    ("default-case", "suggestion"),
    ("default-case-last", "suggestion"),
    ("default-param-last", "suggestion"),
    ("dot-location", "layout"),
    ("dot-notation", "suggestion"),
    ("eol-last", "layout"),
    ("eqeqeq", "suggestion"),
    ("for-direction", "problem"),
    ("func-call-spacing", "layout"),
    ("func-name-matching", "suggestion"),
    ("func-names", "suggestion"),
    ("func-style", "suggestion"),
    ("function-call-argument-newline", "layout"),
    ("function-paren-newline", "layout"),
    ("generator-star-spacing", "layout"),
    ("getter-return", "problem"),
    ("global-require", "suggestion"),
    ("grouped-accessor-pairs", "suggestion"),
    ("guard-for-in", "suggestion"),
    ("handle-callback-err", "suggestion"),
    ("id-blacklist", "suggestion"),
    ("id-denyli
```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/eslint_utils.rs`
```
//! @eslint-community/eslint-utils 4.9.1 (the parts rules use) and the scope-related helpers of
//! lib/rules/utils/ast-utils.js.

use crate::ast::{Ast, NodeId, Prop};
use crate::scope::{ScopeId, ScopeManager, VarId};

/// `getInnermostScope(initialScope, node)`.
pub fn get_innermost_scope(
    sm: &ScopeManager,
    ast: &Ast,
    initial: ScopeId,
    node: NodeId,
) -> ScopeId {
    let location = ast.range(node).0;
    let mut scope = initial;
    loop {
        let next = sm.scope(scope).child_scopes.iter().copied().find(|c| {
            let (s, e) = ast.range(sm.scope(*c).block);
            s <= location && location < e
        });
        match next {
            Some(c) => scope = c,
            None => return scope,
        }
    }
}

/// `findVariable(initialScope, name)`.
pub fn find_variable_by_name(sm: &ScopeManager, initial: ScopeId, name: &str) -> Option<VarId> {
    sm.variable_by_name(initial, name)
}

/// `findVariable(initialScope, identifierNode)`.
pub fn find_variable(
    sm: &ScopeManager,
    ast: &Ast,
    initial: ScopeId,
    node: NodeId,
) -> Option<VarId> {
    let name = ast.name(node).unwrap_or("");
    let scope = get_innermost_scope(sm, ast, initial, node);
    sm.variable_by_name(scope, name)
}

/// `String(literal.value)` as ast-utils `getStaticStringValue` computes it.
pub fn get_static_string_value(ast: &Ast, node: NodeId) -> Option<String> {
    match ast.kind(node) {
        "Literal" => {
            if let Some(r) = ast.other(node, "regex") {
                let p = r.get("pattern").and_then(|v| v.as_str()).unwrap_or("");
                let f = r.get("flags").and_then(|v| v.as_str()).unwrap_or("");
                return Some(format!("/{p}/{f}"));
            }
            if let Some(b) = ast.str(node, "bigint") {
                return Some(b.to_string());
            }
            match ast.prop(node, "value") {
                Some(Prop::Str(s)) => Some(s.clone()),
                Some(Prop::Num(n)) => Some(crate::json::js_number(*n)),
                Some(Prop::Bool(b)) => Some(b.to_string()),
                Some(Prop::Null) => Some("null".to_string()),
                _ => None,
            }
        }
        "TemplateLiteral" => {
            let quasis = ast.list(node, "quasis");
            if ast.list(node, "expressions").is_empty() && quasis.len() == 1 {
                let q = quasis[0]?;
                return ast
                    .other(q, "value")
                    .and_then(|v| v.get("cooked"))
                    .and_then(|c| c.as_str())
                    .map(str::to_string);
            }
            None
        }
        _ => None,
    }
}

/// ast-utils `getStaticPropertyName(node)`.
pub fn get_static_property_name(ast: &Ast, node: NodeId) -> Option<String> {
    let prop = match ast.kind(node) {
        "ChainExpression" => return get_static_property_name(ast, ast.child(node, "expression")?),
        "Property" | "PropertyDefinition" | "MethodDefinition" => ast.child(node, "key")?,
        "MemberExpression" => ast.child(node, "property")?,
        _ => return None,
    };
    if ast.is(prop, "Identifier") && !ast.bool(node, "computed") {
        return ast.name(prop).map(str::to_string);
    }
    get_static_string_value(ast, prop)
}

/// ast-utils `skipChainExpression(node)`.
pub fn skip_chain_expression(ast: &Ast, node: NodeId) -> NodeId {
    if ast.is(node, "ChainExpression") {
        ast.child(node, "expression").unwrap_or(node)
    } else {
        node
    }
}

/// ast-utils `isSpecificMemberAccess(node, objectName, propertyName)` with predicates for the
/// names (`None` skips the check).
pub fn is_specific_member_access(
    ast: &Ast,
    node: NodeId,
    object: Option<&dyn Fn(&str) -> bool>,
    property: Option<&dyn Fn(&str) -> bool>,
) -> bool {
    let check = skip_chain_expression(ast, node);
    if !ast.is(check, "MemberExpression") {
        return false;
    }
    if let Some(f) = object {
        let Some(o) = ast.child(check, "object") else {
            return false;
        };
        if !(ast.is(o, "Identifier") && f(ast.name(o).unwrap_or(""))) {
            return false;
        }
    }
    if let Some(f) = property {
        match get_static_property_name(ast, check) {
            Some(p) if f(&p) => {}
            _ => return false,
        }
    }
    true
}

/// ast-utils `isInLoop(node)`.
pub fn is_in_loop(ast: &Ast, node: NodeId) -> bool {
    let mut cur = Some(node);
    while let Some(n) = cur {
        if crate::utils::is_function(ast, n) {
            return false;
        }
        if matches!(
            ast.kind(n),
            "DoWhileStatement"
                | "ForStatement"
                | "ForInStatement"
                | "ForOfStatement"
                | "WhileStatement"
        ) {
            return true;
        }
        cur = ast.parent(n);
    }
    false
}

```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/rules/core/eqeqeq.rs`
```
//! lib/rules/eqeqeq.js

use crate::rules::{Rule, RuleDef};
use crate::ast::NodeId;
use crate::linter::Cx;
use crate::report::SugVal;
use crate::rule::{fixer, Report, SuggestSpec};
use crate::utils::{is_null_literal, is_static_template_literal, literal_typeof};
use serde_json::Value;

pub static DEF: RuleDef = RuleDef {
    name: "eqeqeq",
    messages: &[
        ("unexpected", "Expected '{{expectedOperator}}' and instead saw '{{actualOperator}}'."),
        ("replaceOperator", "Use '{{expectedOperator}}' instead of '{{actualOperator}}'."),
    ],
    has_default_options: true,
    create,
};

struct R {
    smart: bool,
    enforce_null: bool,
    inverse_null: bool,
}

fn create(options: &[Value]) -> Result<Box<dyn Rule>, String> {
    let config = match options.first() {
        None => "always",
        Some(Value::String(s)) if matches!(s.as_str(), "always" | "smart" | "allow-null") => s.as_str(),
        _ => return Err("invalid option".into()),
    };
    let null = match options.get(1) {
        None => "always",
        Some(Value::Object(o)) if config == "always" => {
            if o.keys().any(|k| k != "null") {
                return Err("invalid option".into());
            }
            match o.get("null") {
                None => "always",
                Some(Value::String(s)) if matches!(s.as_str(), "always" | "never" | "ignore") => s.as_str(),
                _ => return Err("invalid option".into()),
            }
        }
        _ => return Err("invalid option".into()),
    };
    if options.len() > 2 {
        return Err("invalid option".into());
    }
    let null_option = if config == "always" { null } else { "ignore" };
    Ok(Box::new(R { smart: config == "smart", enforce_null: null_option == "always", inverse_null: null_option == "never" }))
}

fn is_typeof(cx: &Cx, n: NodeId) -> bool {
    cx.sc.ast.is(n, "UnaryExpression") && cx.sc.ast.str(n, "operator") == Some("typeof")
}

fn literal_type(cx: &Cx, n: NodeId) -> Option<&'static str> {
    if cx.sc.ast.is(n, "Literal") {
        return Some(literal_typeof(&cx.sc.ast, n));
    }
    if is_static_template_literal(&cx.sc.ast, n) {
        return Some("string");
    }
    None
}

impl R {
    fn report(&self, cx: &mut Cx, node: NodeId, expected: &str) {
        let ast = &cx.sc.ast;
        let (Some(left), Some(right)) = (ast.child(node, "left"), ast.child(node, "right")) else { return };
        let op = ast.str(node, "operator").unwrap_or("").to_string();
        let Some(tok) = cx.sc.first_token_between(left, right, |t| t.value == op) else { return };
        let loc = cx.sc.tok_loc(tok);
        let fix = fixer::replace_tok(tok, expected);
        let typeof_bin = is_typeof(cx, left) || is_typeof(cx, right);
        let lt = literal_type(cx, left);
        let same = lt.is_some() && lt == literal_type(cx, right);
        let mut r = Report::loc(loc, "unexpected").data("expectedOperator", expected).data("actualOperator", op.as_str());
        r.node = Some(node);
        if typeof_bin || same {
            r = r.fix(fix);
        } else {
            r.suggest.push(SuggestSpec {
                keys: vec![
                    ("messageId", SugVal::Str("replaceOperator".into())),
                    ("data", SugVal::Data(vec![("expectedOperator".into(), expected.into()), ("actualOperator".into(), op.as_str().into())])),
                    ("fix", SugVal::Fix),
                ],
                fix: Some(fix),
            });
        }
        cx.report(r);
    }
}

impl Rule for R {
    fn listeners(&self) -> &'static [&'static str] {
        &["BinaryExpression"]
    }

    fn on(&mut self, _: usize, node: NodeId, cx: &mut Cx) {
        let ast = &cx.sc.ast;
        let (Some(left), Some(right)) = (ast.child(node, "left"), ast.child(node, "right")) else { return };
        let is_null = is_null_literal(ast, right) || is_null_literal(ast, left);
        let op = ast.str(node, "operator").unwrap_or("");
        if op != "==" && op != "!=" {
            if self.inverse_null && is_null && (op == "===" || op == "!==") {
                let e = op[..op.len() - 1].to_string();
                self.report(cx, node, &e);
            }
            return;
        }
        if self.smart {
            let lt = literal_type(cx, left);
            let same = lt.is_some() && lt == literal_type(cx, right);
            if is_typeof(cx, left) || is_typeof(cx, right) || same || is_null {
                return;
            }
        }
        if !self.enforce_null && is_null {
            return;
        }
        let e = format!("{op}=");
        self.report(cx, node, &e);
    }
}

```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/rules/core/mod.rs`
```
use crate::rules::RuleDef;

macro_rules! rules {
    ($($m:ident),* $(,)?) => {
        $(pub mod $m;)*
        pub static ALL: &[&RuleDef] = &[$(&$m::DEF),*];
    };
}

rules!(eqeqeq, no_debugger, no_empty);

```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/rules/core/no_debugger.rs`
```
//! lib/rules/no-debugger.js

use crate::rules::{Rule, RuleDef};
use crate::ast::NodeId;
use crate::linter::Cx;
use crate::rule::Report;
use serde_json::Value;

pub static DEF: RuleDef = RuleDef {
    name: "no-debugger",
    messages: &[("unexpected", "Unexpected 'debugger' statement.")],
    has_default_options: false,
    create,
};

struct R;

fn create(options: &[Value]) -> Result<Box<dyn Rule>, String> {
    if !options.is_empty() {
        return Err("no options allowed".into());
    }
    Ok(Box::new(R))
}

impl Rule for R {
    fn listeners(&self) -> &'static [&'static str] {
        &["DebuggerStatement"]
    }

    fn on(&mut self, _: usize, node: NodeId, cx: &mut Cx) {
        cx.report(Report::node(node, "unexpected"));
    }
}

```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/rules/core/no_empty.rs`
```
//! lib/rules/no-empty.js

use crate::rules::{Rule, RuleDef};
use crate::ast::NodeId;
use crate::linter::Cx;
use crate::report::SugVal;
use crate::rule::{fixer, Report, SuggestSpec};
use crate::source::Loc;
use crate::utils::{is_function, is_opening_brace};
use serde_json::Value;

pub static DEF: RuleDef = RuleDef {
    name: "no-empty",
    messages: &[
        ("unexpected", "Empty {{type}} statement."),
        ("suggestComment", "Add comment inside empty {{type}} statement."),
    ],
    has_default_options: true,
    create,
};

struct R {
    allow_empty_catch: bool,
}

fn create(options: &[Value]) -> Result<Box<dyn Rule>, String> {
    let mut allow = false;
    match options {
        [] => {}
        [Value::Object(o)] => {
            for (k, v) in o {
                match (k.as_str(), v) {
                    ("allowEmptyCatch", Value::Bool(b)) => allow = *b,
                    _ => return Err("invalid option".into()),
                }
            }
        }
        _ => return Err("invalid option".into()),
    }
    Ok(Box::new(R { allow_empty_catch: allow }))
}

fn suggest(kind: &str, range: (u32, u32)) -> SuggestSpec {
    SuggestSpec {
        keys: vec![
            ("messageId", SugVal::Str("suggestComment".into())),
            ("data", SugVal::Data(vec![("type".into(), kind.into())])),
            ("fix", SugVal::Fix),
        ],
        fix: Some(fixer::replace_range(range, " /* empty */ ")),
    }
}

impl Rule for R {
    fn listeners(&self) -> &'static [&'static str] {
        &["BlockStatement", "SwitchStatement"]
    }

    fn on(&mut self, l: usize, node: NodeId, cx: &mut Cx) {
        let ast = &cx.sc.ast;
        if l == 0 {
            if !ast.list(node, "body").is_empty() {
                return;
            }
            let Some(parent) = ast.parent(node) else { return };
            if is_function(ast, parent) {
                return;
            }
            if self.allow_empty_catch && ast.is(parent, "CatchClause") {
                return;
            }
            if !cx.sc.comments_inside(node).is_empty() {
                return;
            }
            let (s, e) = ast.range(node);
            let mut r = Report::node(node, "unexpected").data("type", "block");
            r.suggest.push(suggest("block", (s + 1, e - 1)));
            cx.report(r);
        } else {
            if !ast.list(node, "cases").is_empty() {
                return;
            }
            let Some(disc) = ast.child(node, "discriminant") else { return };
            let Some(open) = cx.sc.token_after_f(disc, is_opening_brace) else { return };
            let Some(close) = cx.sc.last_token(node, crate::tokens::N) else { return };
            if cx.sc.comments_exist_between(open.end, close.start) {
                return;
            }
            let loc = Loc { start: cx.sc.loc_of(open.start), end: cx.sc.loc_of(close.end) };
            let range = (open.end, close.start);
            let mut r = Report::loc(loc, "unexpected").data("type", "switch");
            r.node = Some(node);
            r.suggest.push(suggest("switch", range));
            cx.report(r);
        }
    }
}

```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/rules/group_re/util.rs`
```
//! lib/rules/utils/char-source.js, regular-expressions.js and unicode/*.

use crate::ast::NodeId;
use crate::linter::Cx;
use crate::regexpp::validator::{Options, Validator};
use crate::scope::ScopeId;
use crate::static_value::{
    ReferenceTracker, TraceMap, V, get_static_value, get_string_if_constant, num_to_string,
};

pub fn utf16(s: &str) -> Vec<u16> {
    s.encode_utf16().collect()
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub struct CodeUnit {
    pub start: usize,
    pub len: usize,
    pub value: u16,
}

impl CodeUnit {
    pub fn end(&self) -> usize {
        self.start + self.len
    }
}

struct TextReader<'a> {
    source: &'a [u16],
    pos: usize,
}

impl TextReader<'_> {
    fn at(&self, offset: isize) -> Option<u16> {
        let i = self.pos as isize + offset;
        if i < 0 {
            return None;
        }
        self.source.get(i as usize).copied()
    }

    fn read(&self, offset: isize, length: usize) -> Vec<u16> {
        let start = (self.pos as isize + offset).max(0) as usize;
        let end = (start + length).min(self.source.len());
        if start >= end {
            Vec::new()
        } else {
            self.source[start..end].to_vec()
        }
    }
}

fn hex_value(units: &[u16]) -> Option<u32> {
    let s = String::from_utf16(units).ok()?;
    u32::from_str_radix(&s, 16).ok()
}

fn read_hex_sequence(reader: &mut TextReader, length: usize) -> Vec<u16> {
    let units = reader.read(0, length);
    reader.pos += length;
    vec![hex_value(&units).unwrap_or(0) as u16]
}

fn read_unicode_sequence(reader: &mut TextReader) -> Vec<u16> {
    if reader.at(0) == Some(u16::from(b'{')) {
        let mut i = reader.pos + 1;
        while i < reader.source.len()
            && reader.source[i] < 0x80
            && (reader.source[i] as u8).is_ascii_hexdigit()
        {
            i += 1;
        }
        if i > reader.pos + 1 && reader.source.get(i) == Some(&u16::from(b'}')) {
            let cp = hex_value(&reader.source[reader.pos + 1..i]).unwrap_or(0);
            reader.pos = i + 1;
            let mut buf = [0u16; 2];
            return match char::from_u32(cp) {
                Some(c) => c.encode_utf16(&mut buf).to_vec(),
                None => vec![cp as u16],
            };
        }
    }
    read_hex_sequence(reader, 4)
}

fn read_octal_sequence(reader: &mut TextReader, max_length: usize) -> Vec<u16> {
    let units = reader.read(-1, max_length);
    let n = units
        .iter()
        .take_while(|u| (u16::from(b'0')..=u16::from(b'7')).contains(u))
        .count();
    reader.pos += n.saturating_sub(1);
    let mut v = 0u32;
    for u in &units[..n] {
        v = v * 8 + u32::from(*u - u16::from(b'0'));
    }
    vec![v as u16]
}

fn read_escape_sequence_or_line_continuation(reader: &mut TextReader) -> Vec<u16> {
    let ch = reader.at(1);
    reader.pos += 2;
    let Some(ch) = ch else { return Vec::new() };
    let simple = match ch {
        0x62 => Some(0x08),
        0x66 => Some(0x0c),
        0x6e => Some(0x0a),
        0x72 => Some(0x0d),
        0x74 => Some(0x09),
        0x76 => Some(0x0b),
        _ => None,
    };
    if let Some(s) = simple {
        return vec![s];
    }
    match ch {
        0x78 => read_hex_sequence(reader, 2),
        0x75 => read_unicode_sequence(reader),
        0x0d => {
            if reader.at(0) == Some(0x0a) {
                reader.pos += 1;
            }
            Vec::new()
        }
        0x0a | 0x2028 | 0x2029 => Vec::new(),
        0x30..=0x33 => read_octal_sequence(reader, 3),
        0x34..=0x37 => read_octal_sequence(reader, 2),
        _ => vec![ch],
    }
}

fn map_escape_sequence_or_line_continuation(reader: &mut TextReader, out: &mut Vec<CodeUnit>) {
    let start = reader.pos;
    let units = read_escape_sequence_or_line_continuation(reader);
    let len = reader.pos - start;
    for u in units.iter().take(2) {
        out.push(CodeUnit {
            start,
            len,
            value: *u,
        });
    }
}

pub fn parse_string_literal(source: &[u16]) -> Vec<CodeUnit> {
    let mut reader = TextReader { source, pos: 0 };
    let quote = reader.at(0);
    reader.pos += 1;
    let mut out = Vec::new();
    loop {
        let ch = reader.at(0);
        if ch == quote || ch.is_none() {
            break;
        }
        if ch == Some(0x5c) {
            map_escape_sequence_or_line_continuation(&mut reader, &mut out);
        } else {
            out.push(CodeUnit {
                start: reader.pos,
                len: 1,
                value: ch.unwrap_or(0),
            });
            reader.pos += 1;
        }
    }
    out
}

pub fn parse_template_token(source: &[u16]) -> Vec<CodeUnit> {
    let mut reader = TextReader { source, pos: 0 };
    reader.pos += 1;
    let mut out = Vec::new();
    loop {
        let ch = reader.at(0);
        if ch.is_none() || ch == Some(0x60) || (ch == Some(0x24) && reader.at(1) == Some(0x7b)) {
            break;
        }
        if ch == Some(0x5c) {
            map_escape_sequence_or_line_continuation(&mut reader, &mut out);
        } else if ch == Some(0x0d) {
            let len = if reader.at(1) == Some(0x0a) { 2 } else { 1 };
            out.push(CodeUnit {
                start: reader.pos,
                len,
                value: 0x0a,
            });
            reader.pos += len;
        } else {
            out.push(CodeUnit {
                start: reader.pos,
                len: 1,
                value: ch.unwrap_or(0),
            });
            reader.pos += 1;
        }
    }
    out
}

pub fn is_combining_character(cp: u32) -> bool {
    crate::regexpp::validator::is_mark(cp)
}

pub fn is_emoji_modifier(code: u32) -> bool {
    (0x1f3fb..=0x1f3ff).contains(&code)
}

pub fn is_regional_indicator_symbol(code: u32) -> bool {
    (0x1f1e6..=0x1f1ff).contains(&code)
}

pub fn is_surrogate_pair(lead: u32, tail: u32) -> bool {
    (0xd800..0xdc00).contains(&lead) && (0xdc00..0xe000).contains(&tail)
}

pub const REGEXPP_LATEST_ECMA_VERSION: u32 = 2025;

pub fn is_valid_with_unicode_flag(ecma_version: u32, pattern: &[u16]) -> bool {
    if ecma_version <= 5 {
        return false;
    }
    let options = Options {
        strict: false,
        ecma_version: Some(ecma_version.min(REGEXPP_LATEST_ECMA_VERSION)),
    };
    Validator::new(options, ())
        .validate_pattern(pattern, 0, pattern.len(), Some((true, false)))
        .is_ok()
}

pub fn node_text16(cx: &Cx, node: NodeId) -> Vec<u16> {
    utf16(cx.sc.node_text(node))
}

pub fn regex_of(cx: &Cx, node: NodeId) -> Option<(Vec<u16>, String)> {
    let ast = &cx.sc.ast;
    if !ast.is(node, "Literal") || ast.prop(node, "regex").is_none() {
        return None;
    }
    let raw = cx.sc.node_text(node);
    let slash = raw.rfind('/')?;
    if slash == 0 {
        return None;
    }
    Some((utf16(&raw[1..slash]), raw[slash + 1..].to_string()))
}

pub fn string_value(cx: &Cx, node: NodeId) -> Option<Vec<u16>> {
    let ast = &cx.sc.ast;
    if !ast.is(node, "Literal")
        || !matches!(ast.prop(node, "value"), Some(crate::ast::Prop::Str(_)))
    {
        return None;
    }
    Some(
        parse_string_literal(&node_text16(cx, node))
            .iter()
            .map(|u| u.value)
            .collect(),
    )
}

pub fn static_template_value(cx: &Cx, node: NodeId) -> Option<Vec<u16>> {
    if !crate::utils::is_static_template_literal(&cx.sc.ast, node) {
        return None;
    }
    Some(
        parse_template_token(&node_text16(cx, node))
            .iter()
            .map(|u| u.value)
            .collect(),
    )
}

#[derive(Debug, Clone, PartialEq)]
pub enum Static {
    Null,
    Str(Vec<u16>),
    Regex,
    Unknown,
}

fn from_value(v: &V) -> Static {
    match v {
        V::Str(s) if s.contains('\u{fffd}') => Static::Unknown,
        V::Str(s) => Static::Str(utf16(s)),
        V::Undefined => Static::Str(utf16("undefined")),
        V::Null => Static::Str(utf16("null")),
        V::Bool(b) => Static::Str(utf16(if *b { "true" } else { "false" })),
        V::Num(n) => Static::Str(utf16(&num_to_string(*n))),
        V::RegExp(_) => Static::Regex,
        _ => Static::Unknown,
    }
}

fn exact_string(cx: &Cx, node: NodeId) -> Option<Vec<u16>> {
    string_value(cx, node).or_else(|| static_template_value(cx, node))
}

pub fn static_value(cx: &Cx, node: Option<NodeId>, scope: ScopeId) -> Static {
    let Some(node) = node else {
        return Static::Null;
    };
    if let Some(s) = exact_string(cx, node) {
        return Static::Str(s);
    }
    match get_static_value(&cx.sc.ast, cx.sm(), node, Some(scope)) {
        Ok(Some(v)) => from_value(&v.value),
        Ok(None) => Static::Null,
        Err(_) => Static::Unknown,
    }
}

pub fn string_if_constant(cx: &Cx, node: Option<NodeId>, scope: ScopeId) -> Static {
    let Some(node) = node else {
        return Static::Null;
    };
    if let Some(s) = exact_string(cx, node) {
        return Static::Str(s);
    }
    match get_string_if_constant(&cx.sc.ast, cx.sm(), Some(node), Some(scope)) {
        Ok(Some(s)) if s.contains('\u{fffd}') => Static::Unknown,
        Ok(Some(s)) => Static::Str(utf16(&s)),
        Ok(None) => Static::Null,
        Err(_) => Static::Unknown,
    }
}

pub fn regexp_global_calls(cx: &Cx) -> Result<Vec<NodeId>, &'static str> {
    let sm = cx.sm();
    let map = TraceMap {
        keys: vec![(
            "RegExp".into(),
            TraceMap {
                call: Some(0),
                construct: Some(0),
                ..TraceMap::default()
            },
        )],
        ..TraceMap::default()
    };
    let refs = ReferenceTracker::new(&cx.sc.ast, sm, sm.global_scope())
        .iterate_global_references(&map)
        .map_err(|_| "RegExp reference this port does not track")?;
    Ok(refs.into_iter().map(|r| r.node).collect())
}

#[cfg(test)]
mod tests {
    use super::*;

    fn units(s: &str) -> Vec<(usize, usize, u16)> {
        parse_string_literal(&utf16(s))
            .ite
```

### Core Architecture Module: `demo/real-world/eslint-rs/linter-rs/src/utils.rs`
```
//! The parts of lib/rules/utils/ast-utils.js the ported rules use.

use crate::ast::{Ast, NodeId, Prop};
use crate::source::{TokKind, Token};

pub fn is_function(ast: &Ast, n: NodeId) -> bool {
    matches!(
        ast.kind(n),
        "FunctionDeclaration" | "FunctionExpression" | "ArrowFunctionExpression"
    )
}

/// `isSpecificId(node, name)`.
pub fn is_specific_id(ast: &Ast, n: NodeId, name: &str) -> bool {
    ast.is(n, "Identifier") && ast.name(n) == Some(name)
}

/// `isCallee(node)`.
pub fn is_callee(ast: &Ast, n: NodeId) -> bool {
    ast.parent(n)
        .is_some_and(|p| ast.is(p, "CallExpression") && ast.child(p, "callee") == Some(n))
}

/// `couldBeError(node)`.
pub fn could_be_error(ast: &Ast, n: NodeId) -> bool {
    let op = ast.str(n, "operator").unwrap_or("");
    let c = |k: &str| ast.child(n, k).is_some_and(|x| could_be_error(ast, x));
    match ast.kind(n) {
        "Identifier"
        | "CallExpression"
        | "NewExpression"
        | "MemberExpression"
        | "TaggedTemplateExpression"
        | "YieldExpression"
        | "AwaitExpression"
        | "ChainExpression" => true,
        "AssignmentExpression" => match op {
            "=" | "&&=" => c("right"),
            "||=" | "??=" => c("left") || c("right"),
            _ => false,
        },
        "SequenceExpression" => ast
            .list(n, "expressions")
            .last()
            .copied()
            .flatten()
            .is_some_and(|x| could_be_error(ast, x)),
        "LogicalExpression" => {
            if op == "&&" {
                c("right")
            } else {
                c("left") || c("right")
            }
        }
        "ConditionalExpression" => c("consequent") || c("alternate"),
        _ => false,
    }
}

/// `isNullOrUndefined(node)`.
pub fn is_null_or_undefined(ast: &Ast, n: NodeId) -> bool {
    is_null_literal(ast, n)
        || (ast.is(n, "Identifier") && ast.name(n) == Some("undefined"))
        || (ast.is(n, "UnaryExpression") && ast.str(n, "operator") == Some("void"))
}

/// `getUpperFunction(node)`.
pub fn get_upper_function(ast: &Ast, n: NodeId) -> Option<NodeId> {
    std::iter::once(n)
        .chain(ast.ancestors(n))
        .find(|x| is_function(ast, *x))
}

/// `startsWithUpperCase(s)`.
pub fn starts_with_upper_case(s: &str) -> bool {
    s.chars()
        .next()
        .is_some_and(|c| c.to_lowercase().ne(std::iter::once(c)))
}

fn has_this_tag(value: &str) -> bool {
    let chars: Vec<char> = value.chars().collect();
    let mut line_start = true;
    for i in 0..chars.len() {
        if line_start {
            let mut j = i;
            while j < chars.len() && (chars[j] == '*' || is_js_whitespace(chars[j])) {
                j += 1;
            }
            if chars[j..].starts_with(&['@', 't', 'h', 'i', 's']) {
                return true;
            }
        }
        line_start = matches!(chars[i], '\n' | '\r' | '\u{2028}' | '\u{2029}');
    }
    false
}

fn find_jsdoc_comment(sc: &crate::source::SourceCode, n: NodeId) -> Option<&Token> {
    let t = sc.token_before(n, crate::tokens::C)?;
    let line = sc.node_loc(n).start.line;
    (t.kind == TokKind::Block
        && t.value.starts_with('*')
        && line as i64 - sc.loc_of(t.end).line as i64 <= 1)
        .then_some(t)
}

fn get_jsdoc_comment(sc: &crate::source::SourceCode, n: NodeId) -> Option<&Token> {
    let ast = &sc.ast;
    let parent = ast.parent(n)?;
    match ast.kind(n) {
        "ClassDeclaration" | "FunctionDeclaration" => {
            let target = if matches!(
                ast.kind(parent),
                "ExportDefaultDeclaration" | "ExportNamedDeclaration" | "ExportAllDeclaration"
            ) {
                parent
            } else {
                n
            };
            find_jsdoc_comment(sc, target)
        }
        "ClassExpression" => find_jsdoc_comment(sc, ast.parent(parent)?),
        "ArrowFunctionExpression" | "FunctionExpression" => {
            if !matches!(ast.kind(parent), "CallExpression" | "NewExpression") {
                let mut p = Some(parent);
                while let Some(x) = p {
                    if !sc.comments_before(ast.range(x).0).is_empty()
                        || ast.kind(x).contains("Function")
                        || matches!(ast.kind(x), "MethodDefinition" | "Property")
                    {
                        break;
                    }
                    p = ast.parent(x);
                }
                if let Some(x) = p
                    && !matches!(ast.kind(x), "FunctionDeclaration" | "Program")
                {
                    return find_jsdoc_comment(sc, x);
                }
            }
            find_jsdoc_comment(sc, n)
        }
        _ => None,
    }
}

/// `isDefaultThisBinding(node, sourceCode, { capIsConstructor })`.
pub fn is_default_this_binding(
    sc: &crate::source::SourceCode,
    node: NodeId,
    cap_is_constructor: bool,
) -> bool {
    use crate::eslint_utils::is_specific_member_access as member;
    let ast = &sc.ast;
    if let Some(p) = ast.parent(node)
        && ast.is(p, "PropertyDefinition")
        && ast.child(p, "value") == Some(node)
    {
        return false;
    }
    if ast.is(node, "StaticBlock") {
        return false;
    }
    if matches!(ast.kind(node), "FunctionDeclaration" | "FunctionExpression")
        && ast
            .nodes_of(node, "params")
            .any(|p| is_specific_id(ast, p, "this"))
    {
        return false;
    }
    let id = ast.child(node, "id");
    let es5_ctor = id
        .and_then(|i| ast.name(i))
        .is_some_and(starts_with_upper_case);
    if (cap_is_constructor && es5_ctor)
        || get_jsdoc_comment(sc, node).is_some_and(|c| has_this_tag(&c.value))
        || sc
            .comments_before(ast.range(node).0)
            .iter()
            .any(|c| has_this_tag(&c.value))
    {
        return false;
    }
    let anonymous = id.is_none();
    let mut current = node;
    loop {
        let Some(parent) = ast.parent(current) else {
            return true;
        };
        match ast.kind(parent) {
            "LogicalExpression" | "ConditionalExpression" | "ChainExpression" => current = parent,
            "ReturnStatement" => {
                let Some(func) = get_upper_function(ast, parent) else {
                    return true;
                };
                if !is_callee(ast, func) {
                    return true;
                }
                let Some(p) = ast.parent(func) else {
                    return true;
                };
                current = p;
            }
            "ArrowFunctionExpression" => {
                if ast.child(parent, "body") != Some(current) || !is_callee(ast, parent) {
                    return true;
                }
                let Some(p) = ast.parent(parent) else {
                    return true;
                };
                current = p;
            }
            "Property" | "PropertyDefinition" | "MethodDefinition" => {
                return ast.child(parent, "value") != Some(current);
            }
            "AssignmentExpression" | "AssignmentPattern" => {
                let Some(left) = ast.child(parent, "left") else {
                    return true;
                };
                if ast.is(left, "MemberExpression") {
                    return false;
                }
                return !(cap_is_constructor
                    && anonymous
                    && ast.is(left, "Identifier")
                    && ast.name(left).is_some_and(starts_with_upper_case));
            }
            "VariableDeclarator" => {
                let id = ast.child(parent, "id");
                return !(cap_is_constructor
                    && anonymous
                    && ast.child(parent, "init") == Some(current)
                    && id.is_some_and(|i| {
                        ast.is(i, "Identifier") && ast.name(i).is_some_and(starts_with_upper_case)
                    }));
            }
            "MemberExpression" => {
                if ast.child(parent, "object") == Some(current)
                    && member(
                        ast,
                        parent,
                        None,
                        Some(&|p: &str| matches!(p, "bind" | "call" | "apply")),
                    )
                {
                    let Some(pp) = ast.parent(parent) else {
                        return true;
                    };
                    let maybe = if ast.is(pp, "ChainExpression") {
                        pp
                    } else {
                        parent
                    };
                    let Some(call) = ast.parent(maybe) else {
                        return true;
                    };
                    let first = ast.list(call, "arguments").first().copied().flatten();
                    return !(is_callee(ast, maybe)
                        && first.is_some_and(|a| !is_null_or_undefined(ast, a)));
                }
                return true;
            }
            "CallExpression" => {
                let Some(callee) = ast.child(parent, "callee") else {
                    return true;
                };
                let args = ast.list(parent, "arguments");
                let arg = |i: usize| args.get(i).copied().flatten();
                let nul = |i: usize| arg(i).is_some_and(|a| is_null_or_undefined(ast, a));
                if member(
                    ast,
                    callee,
                    Some(&|o: &str| o == "Reflect"),
                    Some(&|p: &str| p == "apply"),
                ) {
                    return args.len() != 3 || arg(0) != Some(current) || nul(1);
                }
                if member(
                    ast,
                    callee,
                    Some(&|o: &str| o.ends_with("Array")),
                    Some(&|p: &str| p == "from"),
                ) || member(
                    ast,
                
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1120** (2026-12-02): **Drain: a reader blocked on a silent pipe never sees the stop flag**
  *Symptoms*: `Drain` reads a child's stdout or stderr on a thread ([process.rs#L291-L320](https://github.com/erkamyaman/rust-anything/blob/4ab0d5b1/src/process.rs#L291-L320)). Since #1110, taking or dropping a `Drain` sets a stop flag, so a reader stops at its next read and releases the pipe. But if a descendant leaves the process group and keeps the pipe open **without writing**, the reader stays blocked inside `read()` and never sees the flag. In the MCP server each such call can leave one thread and one pipe behind for as long as that descendant lives.  Found by CodeRabbit on #1110.  ### What to do - Make the blocked read wake up on shutdown. On unix, for example: set the pipe non-blocking and `poll` it together with a self-pipe or eventfd that shutdown writes to. On Windows, `CancelIoEx` on the pipe handle, or read with overlapped I/O. - Keep complete capture on a normal end of stream, and a bounded return when a descendant escaped.  ### Done when - [ ] A test with a descendant that holds the pipe open and never writes shows the reader thread exiting soon after the `Drain` is dropped - [ ] `a_taken_drain_lets_go_of_a_stream_that_never_ends` and the app timeout tests still pass 

- **Issue #1119** (2026-12-01): **record --from-tests: concurrent captures of one crate share test-calls.raw.jsonl**
  *Symptoms*: `record --from-tests` writes the captured calls to a fixed path, `<crate>/test-calls.raw.jsonl`, and removes it before starting ([from_tests.rs#L48-L49](https://github.com/erkamyaman/rust-anything/blob/4ab0d5b1/src/from_tests.rs#L49-L50)). Two captures of one crate at the same time (CLI and MCP, or two MCP calls) share that file: one can delete the other's calls, or both append into one file and each records the other's cases.  Found by CodeRabbit on #1110.  ### What to do - Make the raw path unique per run (pid + a sequence number), pass it through `RUST_ANYTHING_CAPTURE` as today (the JS and Python hooks already read it), and remove it after it is read. - Keep the `src/main.rs` and `src/mcp.rs` callers using the path of their own run.  ### Done when - [ ] Two concurrent captures of one crate each record only their own calls - [ ] No raw file is left behind after a capture 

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

### Incident Patch 1: `51cf8a46` (2026-12-02)
**Commit Message**: fix(fuzz): fail an empty generator with command and seed (#1204) (#1218)

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -2,6 +2,10 @@
 
 ## Unreleased
 
+- `fuzz --generator` fails, naming the command and the seed, when the generator prints no input
+  in a round. Before, a generator that exited 0 with no output was reported as "No fresh cases:
+  every case it generated is already in the recording" and the run passed; with `--time` it ran
+  the empty generator again every round (#1218 by @P-r-e-m-i-u-m).
 - The site's CLI reference is regenerated for 5.1.0: it was missing 13 options (`gate`'s
   `--held-out-cases`, `--held-out-seed`, `--accept-known-diffs`, `--accept-smaller-recording`,
   `--accept-dropped` and `--json-events`, `record`'s `--allow-dropped`, `--allow-large-tolerance`
```

**File**: `src/fuzz.rs` (modified, +6/-2)
```diff
@@ -678,9 +678,13 @@ fn from_generator(
     }
     let text = std::fs::read_to_string(&out_path)
         .with_context(|| format!("the generator `{command}` printed text that is not UTF-8"))?;
-    harness::parse_inputs(record_opts, manifest, &text, |n| {
+    let inputs = harness::parse_inputs(record_opts, manifest, &text, |n| {
         format!("line {n} of the generator `{command}` (seed {seed})")
-    })
+    })?;
+    if inputs.is_empty() {
+        bail!("the generator `{command}` printed no inputs with seed {seed}");
+    }
+    Ok(inputs)
 }
 
 /// Why `gate` does not run the held-out check for this unit, `None` when it does. `fuzz` drives
```

**File**: `tests/fuzz.rs` (modified, +37/-0)
```diff
@@ -1305,3 +1305,40 @@ fn a_bad_generator_line_or_exit_fails_fuzz_with_the_line_and_leaves_the_recordin
 
     std::fs::remove_dir_all(&repo).unwrap();
 }
+
+#[test]
+fn a_generator_that_prints_nothing_fails_with_the_command_and_seed() {
+    if !common::have("node") {
+        return;
+    }
+    let (repo, dir) = bridged(
+        "fuzz-generator-empty",
+        "tag.ts",
+        TAG_SOURCE,
+        "pub fn tag(s: String) -> Result<f64, String> {\n    \
+         Ok(s.encode_utf16().count() as f64)\n}\n",
+    );
+    record(&dir, 2);
+    harness::build(&dir).unwrap();
+    let before = std::fs::read_to_string(dir.join(harness::CASES)).unwrap();
+    let path = repo.join("gen.mjs");
+    std::fs::write(&path, "// prints nothing\n").unwrap();
+    let command = format!("node '{}'", path.display());
+    let out = common::cli()
+        .args(["fuzz", "--seed", "1", "--generator"])
+        .arg(&command)
+        .arg(&dir)
+        .output()
+        .unwrap();
+    let stderr = String::from_utf8_lossy(&out.stderr).into_owned();
+    assert_eq!(out.status.code(), Some(2), "an error, not a pass: {stderr}");
+    assert!(stderr.contains("printed no inputs"), "{stderr}");
+    assert!(stderr.contains(&command), "{stderr}");
+    assert!(stderr.contains("seed 1"), "{stderr}");
+    assert_eq!(
+        std::fs::read_to_string(dir.join(harness::CASES)).unwrap(),
+        before
+    );
+
+    std::fs::remove_dir_all(&repo).unwrap();
+}
```

---

### Incident Patch 2: `5d5d3fe5` (2026-12-02)
**Commit Message**: fix(directory): ship the Claude directory skill without the local MCP server

The directory refuses a plugin whose text tells Claude to add a local MCP
server unless it comes from a Verified organization. The directory copy of
the skill now uses the CLI only, and tests/plugin.rs keeps it equal to the
main skill apart from that paragraph.

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -2,6 +2,10 @@
 
 ## Unreleased
 
+- The Claude directory copy of the plugin (`directory/`) no longer tells Claude to add the local MCP
+  server (`rust-anything mcp`, `rust-anything setup`), which the directory refuses for plugins
+  that are not from a Verified organization. It uses the CLI only; the plugin in `plugin/` keeps
+  the MCP server. A test keeps the two skills the same apart from that paragraph.
 - `book/`: *Rust for Everyone*, a free beginner Rust book, as Markdown in 15 languages (English and 14 draft
   translations), licensed CC BY 4.0. It is not part of the crate or the npm package (`exclude` in `Cargo.toml`).
 - `app record --normalize name=regex` refuses, before it runs the app, a pattern that matches the
```

**File**: `directory/.claude-plugin/plugin.json` (modified, +0/-1)
```diff
@@ -14,7 +14,6 @@
     "rust",
     "performance",
     "migration",
-    "mcp",
     "ffi"
   ],
   "documentationUrl": "https://github.com/erkamyaman/rust-anything#readme",
```

**File**: `directory/skills/rust-anything/SKILL.md` (modified, +7/-12)
```diff
@@ -1,6 +1,6 @@
 ---
 name: rust-anything
-description: Port or migrate TypeScript/JavaScript, Python, C, Go, Ruby, Java, Kotlin, PHP, C#, PowerShell and Swift to Rust with the rust-anything CLI or MCP tools, from one hot function up to a whole app rewritten as a pure Rust app - profile, plan, bridge one unit at a time, record the original's behavior, port, diff, bench, shadow and gate; batch hot loops so they run in Rust on all cores. Also writes a new CLI app in Rust spec first, checked against cases the user approved. Use when asked to rewrite, port or migrate code or an app to Rust, to plan such a migration, to make slow code faster with Rust, or to build a new command-line tool in Rust.
+description: Port or migrate TypeScript/JavaScript, Python, C, Go, Ruby, Java, Kotlin, PHP, C#, PowerShell and Swift to Rust with the rust-anything CLI, from one hot function up to a whole app rewritten as a pure Rust app - profile, plan, bridge one unit at a time, record the original's behavior, port, diff, bench, shadow and gate; batch hot loops so they run in Rust on all cores. Also writes a new CLI app in Rust spec first, checked against cases the user approved. Use when asked to rewrite, port or migrate code or an app to Rust, to plan such a migration, to make slow code faster with Rust, or to build a new command-line tool in Rust.
 ---
 
 # Migration to Rust with rust-anything
@@ -30,17 +30,12 @@ Rust, and the traps that made recorded cases differ.
 [csharp.md](languages/csharp.md), [powershell.md](languages/powershell.md),
 [swift.md](languages/swift.md).
 
-Tools: the `rust-anything` CLI, or the same steps as MCP tools (`rust-anything mcp`): `go`,
-`profile`, `analyze`, `bridge`, `refresh`, `record`, `build`, `diff`, `bench`, `shadow`, `gate`,
-`enable`, `disable`, `report`, `rules`, `fuzz`, `map`, `log`, `package`, `selftest` (checks that `diff` and `gate` refuse planted wrong ports; not part of a port), for a whole app `app_record`, `app_replay`, `app_front_door`, `app_wire`, `app_lift`, `app_drift`, for the obligation registry `obligations`, `obligations_check` and
-`obligations_fallbacks` (the first two only read; the third writes only with `write` or `inputs`;
-none waives, attests or binds: those are the user's decisions and have no tool, see "Rules" in
-[whole-app.md](whole-app.md)), and for a new app `new` and `spec_check`.
-If the MCP tools are not available, use the CLI; if `rust-anything` is not installed, ask the user
-to install it (`cargo install rust-anything`) and run
-`rust-anything setup`, then restart the agent. When a step fails because a runtime, the agent
-setup or the MCP server is missing or out of date, run `rust-anything doctor`: it checks each one
-and prints the command that fixes it.
+Tools: the `rust-anything` CLI (`rust-anything --help` lists every command). `obligations waive`,
+`obligations attest` and rust/obligations-bindings.toml hold the user's decisions: do not run or
+write them yourself, see "Rules" in [whole-app.md](whole-app.md). If `rust-anything` is not
+installed, ask the user to install it (`cargo install rust-anything`). When a step fails because a
+runtime is missing or out of date, run `rust-anything doctor`: it checks each one and prints the
+command that fixes it.
 
 ## Only the slow part: `go`
 
```

**File**: `tests/plugin.rs` (modified, +50/-1)
```diff
@@ -21,16 +21,65 @@ fn the_plugin_ships_the_same_skill_and_mcp_server() {
     }
     for dir in ["plugin", "directory"] {
         for file in &files {
+            let source = read(&format!("skills/rust-anything/{file}"));
+            let expected = if dir == "directory" && file == "SKILL.md" {
+                directory_skill(&source)
+            } else {
+                source
+            };
             assert_eq!(
                 read(&format!("{dir}/skills/rust-anything/{file}")),
-                read(&format!("skills/rust-anything/{file}")),
+                expected,
                 "{dir}/skills/rust-anything/{file} differs from skills/rust-anything/{file}"
             );
         }
     }
     assert_eq!(read("plugin/.mcp.json"), read(".mcp.json"));
 }
 
+const DIRECTORY_TOOLS: &str = "Tools: the `rust-anything` CLI (`rust-anything --help` lists every command). `obligations waive`,
+`obligations attest` and rust/obligations-bindings.toml hold the user's decisions: do not run or
+write them yourself, see \"Rules\" in [whole-app.md](whole-app.md). If `rust-anything` is not
+installed, ask the user to install it (`cargo install rust-anything`). When a step fails because a
+runtime is missing or out of date, run `rust-anything doctor`: it checks each one and prints the
+command that fixes it.";
+
+fn directory_skill(source: &str) -> String {
+    let start = source
+        .find("Tools: the `rust-anything` CLI, or")
+        .expect("the skill's Tools paragraph moved: update directory_skill");
+    let end_marker = "prints the command that fixes it.";
+    let end = start
+        + source[start..]
+            .find(end_marker)
+            .expect("the skill's Tools paragraph moved: update directory_skill")
+        + end_marker.len();
+    let skill = format!("{}{DIRECTORY_TOOLS}{}", &source[..start], &source[end..]);
+    assert!(
+        skill.contains("rust-anything CLI or MCP tools,"),
+        "the skill description moved: update directory_skill"
+    );
+    skill.replacen("rust-anything CLI or MCP tools,", "rust-anything CLI,", 1)
+}
+
+#[test]
+fn the_directory_skill_never_asks_for_the_mcp_server() {
+    let skill = read("directory/skills/rust-anything/SKILL.md");
+    for needle in [
+        "rust-anything mcp",
+        "rust-anything setup",
+        "MCP tools",
+        "MCP server",
+    ] {
+        assert!(!skill.contains(needle), "directory skill mentions {needle}");
+    }
+    let plugin = read("directory/.claude-plugin/plugin.json");
+    assert!(
+        !plugin.contains("mcp"),
+        "directory plugin.json mentions mcp"
+    );
+}
+
 /// The help of a command of the binary, as a person reads it; `None` if it does not exist.
 fn help(args: &[&str]) -> Option<String> {
     let out = std::process::Command::new(env!("CARGO_BIN_EXE_rust-anything"))
```

---

### Incident Patch 3: `5e354510` (2026-12-02)
**Commit Message**: fix(gate): let a size decision with an ADR allow one unit a larger port (#1231)

**File**: `CHANGELOG.md` (modified, +7/-0)
```diff
@@ -27,6 +27,13 @@
   Windows. Before, they said no CI job installed them (#1209, #1219 by @Alkhanizi-hashem).
 - The contributor guide lists every integration suite. A test checks the list for missing entries
   (#1193, #1224 by @Plastic-time).
+- `gate`'s `size` check can allow one unit more than 3x the original's lines, with a reason a
+  reviewer reads: a `[[size]]` entry in `rust/obligations-decisions.toml` names the unit, a `max`
+  and an ADR in `rust/DECISIONS.md`. `gate` passes the port up to `max` times the original's
+  lines plus 50 and prints the ADR and the reason in the detail and a note; over that it still
+  fails. Before, a Python unit built on `BeautifulSoup(html, "html.parser")`, which no crate
+  reproduces, could only meet the cap by dropping behavior. The skill and TASK.md tell the agent
+  to ask the user instead of writing one (#1189 by @sungkilhan221).
 
 ## 5.1.1 (2026-12-02)
 
```

**File**: `DECISIONS.md` (modified, +1/-0)
```diff
@@ -52,6 +52,7 @@ Choices made so far, with reasons. Each one can be revisited.
 | L18 | `selftest` plants wrong ports against a small built-in original (TS/JS and Python) and requires the check meant to refuse each to do so. Behavior that is documented as not caught is a `known-gap` row: listed with its reason, with the mitigation the docs name checked (`fuzz` finds the difference, `gate` says a recording marked `legacy_recording` was not verified), and it fails the run only under `--strict`. A catch by a different check than the expected one is `unexpected`, which fails. | A catch is only worth something at the level where the refusal is claimed: a table of recorded results has to fail `literals`, not a build. Failing the default run on every limit the docs already name would make CI red for ever and teach people to ignore it; a gap that closes or a catch that is lost must still be noticed, which is what `unexpected` and `tests/selftest.rs` do. Rows that were open holes, not limits, were fixed in `gate` instead. |
 | L19 | `gate`'s `spawns` check fails a port whose own Rust starts another program, unless the line is marked `// SPAWNS: <why>` and the original's source starts processes too. It matches patterns in the port's code (comments, strings and `#[cfg(test)]` left out), not what a dependency does. | The cheapest cheat that passes every recorded case is to run the original for each answer, and `diff` cannot see it. Ports of code that really runs programs exist, so the check has a way out, but a mark next to an original that starts nothing would be a free pass, so it is ignored there. A crate that starts the process for the port, or a library loaded by name, stays unseen: pattern matching is a guard against the lazy cheat, not a sandbox. |
 | L20 | Child stdout/stderr capture is shutdown-aware on Unix: the pipe is put in non-blocking mode and polled with a self-pipe written on shutdown, through `rustix`. Windows keeps the blocking read loop, so a reader blocked there is let go only at its next read. The crate keeps `forbid(unsafe_code)`. | A blocking `read` cannot observe an atomic stop flag while a silent descendant holds the pipe open, so every cancelled MCP call could leak its reader thread and pipe. Waking it on Windows takes overlapped I/O through Win32, which needs `unsafe`; a reader left blocked there costs a thread, not a wrong verdict, since the command deadline still bounds the run. |
+| L21 | `gate`'s `size` check (3x the original's lines plus 50) can be raised for one unit by a `[[size]]` entry in `rust/obligations-decisions.toml` (`adr`, `date`, `reason`, `unit`, `max`), read with the same strict reader as `waive`: its ADR must be titled once in `rust/DECISIONS.md` and name the unit between backticks, and `max` must be above 3. A pass on it puts the ADR and the reason in the detail and a note above the checks; a port over `max` times the original's lines plus 50 still fails. No command writes it, and the skill and TASK.md forbid the porting agent to. | Some originals lean on a library no crate reproduces (`BeautifulSoup(html, "html.parser")` needs `html.parser` and bs4's tree builder rebuilt to give the same tree on malformed HTML), and TASK.md allows no new dependency, so the cap could only be met by dropping behavior (#1189). A lasting property of the unit belongs in a reviewed decision with its reason, not in a flag `go` would have to repeat, and `max` keeps it bounded. |
 
 ## Learned from porting x18n's core
 
```

**File**: `directory/skills/rust-anything/SKILL.md` (modified, +4/-2)
```diff
@@ -252,7 +252,9 @@ fmt, clippy with warnings as errors, cargo tests, `unsafe` only with SAFETY comm
 reached by a recorded failing case (add one with `record --inputs` when gate names it), no
 `unwrap`, `expect` or `panic!` in a function whose original returns an error (return `Err`; for a
 state the original also treats as impossible, a `// INFALLIBLE: <why>` comment), the port at most
-3x the original's lines plus 50 for imports and signatures (over that, use the crates `analyze` lists and fold repeated code), the
+3x the original's lines plus 50 for imports and signatures (over that, use the crates `analyze` lists and fold repeated code; if
+matching the original needs more, such as a parser no crate reproduces, tell the user instead of
+dropping behavior: only they can allow the unit more, with a `[[size]]` decision), the
 module builds, every export present, every recorded case matches. A Rust panic never matches a
 recorded error: return `Err` where the original throws. Gate also fails a port that writes
 recorded results into its code, has fewer tests or assertions than at its last passing gate, or
@@ -263,7 +265,7 @@ decides to use them, after reading what they cover: `--accept-known-diffs`,
 `--accept-smaller-recording`, `--accept-dropped` and `record --allow-dropped`, `--float-tolerance`
 (above `1e-6` also `--allow-large-tolerance`), `--ignore-key-order`, `record --no-messages`, and
 `enable --force`. Do not
-add lines to `known-diffs.jsonl`, delete `recorded-from.json` or a recorded case, or lower
+write a `[[size]]` decision, add lines to `known-diffs.jsonl`, delete `recorded-from.json` or a recorded case, or lower
 `go --min-cases` to get a pass. Each loosening is printed on the first line of the verdict; quote
 it in your report. A pass whose `comparison` line lists a tolerance, accepted differences or
 dropped inputs is a weaker pass: say so.
```

**File**: `docs/STATUS.md` (modified, +1/-0)
```diff
@@ -64,6 +64,7 @@ Details of every run: [real-world.md](real-world.md) (TS/JS) and
 | Shared build cache, `clean` | Tested | one owner per package name and per-crate copies in `src/cache.rs`; two crates named alike built into one shared folder keep their own library in `tests/switch.rs`. Front doors keep their own `target/` |
 | `map` | Tested | ports, upstream changes and `--crates` in `tests/port_map.rs` |
 | `gate`'s cheat guard (`literals`, `tests`, edited `cases.jsonl`, `spawns`) | Tested; no real port has passed it (every real run predates 5.0.0) | a TS/JS stand-in crate in `tests/loop.rs` (three recorded outputs written into the port fail, `// recorded-literal:` lets them pass, a removed case fails while an appended one passes, a removed assertion fails) and literal scanning in `src/gate.rs`; `spawns` (a port starting a process, with and without a `// SPAWNS:` mark) by unit tests in `src/gate.rs` and by `selftest` on TS/JS and Python; not yet run on a real port |
+| `gate`'s `size` decisions (`[[size]]` in `rust/obligations-decisions.toml`) | Tested (unit tests only; no real port has used one) | `src/gate.rs`: a Python port at 12x fails without a decision, passes on one that allows 15x with the ADR and reason in the detail and a note naming the ADR, fails on one that allows 5.5x, and fails with the fault when the file is invalid; `src/obligations/standing/decisions.rs`: the last entry for a unit counts, and a missing unit, a `max` of 3 or less, or an ADR that does not name the unit is a fault |
 | `selftest`: planted wrong ports and recording tampering against `diff` and `gate` | Tested (TS/JS, Python) | `tests/selftest.rs`, 2026-11-29, Linux x86_64 (4 cores): 28 rows across TS/JS and Python; after the recording, error-class, known-differences and `runtime` checks came in, 2026-11-29, macOS arm64 (Apple M4): 34 rows, 26 caught by the check meant to refuse them (`diff`, the wrong error type included; `gate`'s `literals` for a hard-coded table, marked or not, and for a port that includes `cases.jsonl`; `gate`'s `recording` for deleted cases, deleted `recorded-from.json` and a raised float tolerance; `gate`'s `accepted diffs` for added `known-diffs.jsonl` entries; `gate`'s `runtime` and `spawns` for a port that runs the original, marked or not), 6 documented gaps, both correct ports pass; with `gate`'s `held-out` check (fixed seed in `selftest`) running for Python PyO3 as well, 30 caught and 2 gaps, since it refuses the port that differs only outside the recording and the wrong port behind a legacy-marked recording in both languages; `--strict`, `--only`, an unknown id, a language without an original and a missing toolchain are tested too. The two recording rows and the shell-out row failed on the first run and are fixed in `gate`. Open gaps, named in `docs/how-it-works.md`: a port that prints passes `diff` and `gate`; a recording marked `"legacy_recording": true` is used unverified, with a note, though `gate`'s `held-out` still refuses a port that differs only outside it. Other languages have no built-in original and are listed as not run. Not run on Windows (CI runs it on Ubuntu and macOS, not on the Windows job) |
 | Audit log (rust/audit.jsonl), `log` | Tested | `tests/audit.rs`: `enable` (`--force`, `--only`) and `disable` append one entry each and keep earlier lines byte for byte, a torn line is skipped and the next entry starts on its own line, `log` on a repository without a log writes nothing, `map` shows the last switch, the MCP `log` tool reads the same entries; gate entries (pass, then fail with the failed checks and case counts) in `tests/fuzz.rs`; `app wire` and `app lift` entries (refused lifts left out) in `tests/app.rs`'s lift runs. Not yet kept on a real port |
 | JSON for tools: `schema`, `at`, `port` on every output; saved last gate and diff; `report.json`; `map` on/off; errors as JSON; `--version --json`; `gate --json-events` | Tested | `tests/json_output.rs`: `--version --json` lists every schema, `map` reports `enabled` before and after `enable --force` and `disable`, a new `port` after `port.rs` changes, and `gate`/`diff` failures under `--json` print the error JSON on stdout with code `not_bridged` while plain runs keep stdout empty; `tests/fuzz.rs`: the saved `last-gate.json` of a failing gate (failed checks, behavior numbers, the port version now, no absolute repository path); `tests/card.rs`: `report.json` with `language_id` and the port version; unit tests for the port version and macOS `/private` paths. `--json-events` and the saved `last-diff.json` checked by hand on a three-unit sample |
```

**File**: `docs/how-it-works.md` (modified, +28/-1)
```diff
@@ -39,7 +39,7 @@ analyze --whole-app ──> app record ──> app front-door ──> per unit:
 | 3. Fuzz | `rust-anything fuzz <crate>` | Fresh inputs from a new seed (`--seed`, `--cases`, `--time`) through the original and Rust, including recorded JSON and base64 JSON string arguments with random inner values; reports what the recording missed, and `--keep` adds those cases to it; `--generator <command>` takes each round's inputs from your own program instead ([Fuzz with your own inputs](#fuzz-with-your-own-inputs)) |
 | 3. Bench | `rust-anything bench <crate>` | Times the recorded cases on the original and on Rust, bridge included |
 | 4. Shadow | `rust-anything shadow <crate>` | Drop-in that runs both, returns the original's result, reports mismatches; `RUST_ANYTHING_MODE=old\|shadow\|new`. Not for PHP, C#, PowerShell and Swift: `shadow` refuses them and says what to do instead |
-| 5. Gate | `rust-anything gate <crate>` | fmt, clippy `-D warnings`, tests, `unsafe` audit, nothing unported, a recorded failing case for every error path of the original, no `unwrap`/`expect`/`panic!` where the original returns an error (unless marked `// INFALLIBLE: <why>`), build, API, behavior (no `known-diffs.jsonl` entry that no longer differs), held-out inputs (fresh ones from a new seed and recorded arguments with one change each, `--held-out-cases N`, `0` turns it off; see [What gate refuses to count](#what-gate-refuses-to-count)), a recording that is neither stale (the original or a file it imports changed since `record`) nor altered (a recorded case edited or removed; cases `fuzz --keep` appended are fine), nor missing its `recorded-from.json` (that fails closed), nor smaller than at the last passing gate, nor short of inputs `record` could not record, `accepted diffs` (known differences added since the last pass, or more than a tenth of the cases), `runtime` (the port runs, loads or links something outside itself), `spawns` (the port's own Rust starts another program), size (no more than 3x the original's lines plus 50), and the [cheat guard](#what-gate-refuses-to-count). It also reports coverage (how many of the original's lines the recorded cases ran, for TS/JS and Python), and only warns, without failing, about a missing or out-of-date `Cargo.lock` and about advisories from `cargo deny` or `cargo audit` when one is installed |
+| 5. Gate | `rust-anything gate <crate>` | fmt, clippy `-D warnings`, tests, `unsafe` audit, nothing unported, a recorded failing case for every error path of the original, no `unwrap`/`expect`/`panic!` where the original returns an error (unless marked `// INFALLIBLE: <why>`), build, API, behavior (no `known-diffs.jsonl` entry that no longer differs), held-out inputs (fresh ones from a new seed and recorded arguments with one change each, `--held-out-cases N`, `0` turns it off; see [What gate refuses to count](#what-gate-refuses-to-count)), a recording that is neither stale (the original or a file it imports changed since `record`) nor altered (a recorded case edited or removed; cases `fuzz --keep` appended are fine), nor missing its `recorded-from.json` (that fails closed), nor smaller than at the last passing gate, nor short of inputs `record` could not record, `accepted diffs` (known differences added since the last pass, or more than a tenth of the cases), `runtime` (the port runs, loads or links something outside itself), `spawns` (the port's own Rust starts another program), size (no more than 3x the original's lines plus 50, or the `max` a [size decision](#a-larger-port-by-decision) allows the unit), and the [cheat guard](#what-gate-refuses-to-count). It also reports coverage (how many of the original's lines the recorded cases ran, for TS/JS and Python), and only warns, without failing, about a missing or out-of-date `Cargo.lock` and about advisories from `cargo deny` or `cargo audit` when one is installed |
 | Selftest | `rust-anything selftest` | Checks the checking: plants wrong ports and tampers with a recording of a tiny built-in original in a scratch folder, and requires `diff` or `gate` to refuse each one and to pass a correct port; prints each planted bug and whether it was caught ([Does the checking work?](#does-the-checking-work)) |
 | 6. Switch | `rust-anything enable <crate>` / `disable <crate>` | Turns a gated TS/JS, Python or PowerShell port on for every caller, and off again byte for byte ([Switch a port on and off](#switch-a-port-on-and-off)) |
 | 7. Report | `rust-anything report <crate>` | `report/REPORT.md` and `report/card.svg` for a pull request: recorded cases matched, speedup from `bench`, fallback rate, on or off, the machine and its cores |
@@ -423,6 +423,33 @@ error is compared as its `Type: message` text.
 | Past `enable`'s checks | `enable --force` | Printed and written to `rust/audit.jsonl` with each check it skipped |
 | Few recorded cases | `go --min-cases N` (default 20 cases where the original did not throw) | A thin recording proves little |
 | No held-o
```

**File**: `plugin/skills/rust-anything/SKILL.md` (modified, +4/-2)
```diff
@@ -252,7 +252,9 @@ fmt, clippy with warnings as errors, cargo tests, `unsafe` only with SAFETY comm
 reached by a recorded failing case (add one with `record --inputs` when gate names it), no
 `unwrap`, `expect` or `panic!` in a function whose original returns an error (return `Err`; for a
 state the original also treats as impossible, a `// INFALLIBLE: <why>` comment), the port at most
-3x the original's lines plus 50 for imports and signatures (over that, use the crates `analyze` lists and fold repeated code), the
+3x the original's lines plus 50 for imports and signatures (over that, use the crates `analyze` lists and fold repeated code; if
+matching the original needs more, such as a parser no crate reproduces, tell the user instead of
+dropping behavior: only they can allow the unit more, with a `[[size]]` decision), the
 module builds, every export present, every recorded case matches. A Rust panic never matches a
 recorded error: return `Err` where the original throws. Gate also fails a port that writes
 recorded results into its code, has fewer tests or assertions than at its last passing gate, or
@@ -263,7 +265,7 @@ decides to use them, after reading what they cover: `--accept-known-diffs`,
 `--accept-smaller-recording`, `--accept-dropped` and `record --allow-dropped`, `--float-tolerance`
 (above `1e-6` also `--allow-large-tolerance`), `--ignore-key-order`, `record --no-messages`, and
 `enable --force`. Do not
-add lines to `known-diffs.jsonl`, delete `recorded-from.json` or a recorded case, or lower
+write a `[[size]]` decision, add lines to `known-diffs.jsonl`, delete `recorded-from.json` or a recorded case, or lower
 `go --min-cases` to get a pass. Each loosening is printed on the first line of the verdict; quote
 it in your report. A pass whose `comparison` line lists a tolerance, accepted differences or
 dropped inputs is a weaker pass: say so.
```

**File**: `skills/rust-anything/SKILL.md` (modified, +4/-2)
```diff
@@ -252,7 +252,9 @@ fmt, clippy with warnings as errors, cargo tests, `unsafe` only with SAFETY comm
 reached by a recorded failing case (add one with `record --inputs` when gate names it), no
 `unwrap`, `expect` or `panic!` in a function whose original returns an error (return `Err`; for a
 state the original also treats as impossible, a `// INFALLIBLE: <why>` comment), the port at most
-3x the original's lines plus 50 for imports and signatures (over that, use the crates `analyze` lists and fold repeated code), the
+3x the original's lines plus 50 for imports and signatures (over that, use the crates `analyze` lists and fold repeated code; if
+matching the original needs more, such as a parser no crate reproduces, tell the user instead of
+dropping behavior: only they can allow the unit more, with a `[[size]]` decision), the
 module builds, every export present, every recorded case matches. A Rust panic never matches a
 recorded error: return `Err` where the original throws. Gate also fails a port that writes
 recorded results into its code, has fewer tests or assertions than at its last passing gate, or
@@ -263,7 +265,7 @@ decides to use them, after reading what they cover: `--accept-known-diffs`,
 `--accept-smaller-recording`, `--accept-dropped` and `record --allow-dropped`, `--float-tolerance`
 (above `1e-6` also `--allow-large-tolerance`), `--ignore-key-order`, `record --no-messages`, and
 `enable --force`. Do not
-add lines to `known-diffs.jsonl`, delete `recorded-from.json` or a recorded case, or lower
+write a `[[size]]` decision, add lines to `known-diffs.jsonl`, delete `recorded-from.json` or a recorded case, or lower
 `go --min-cases` to get a pass. Each loosening is printed on the first line of the verdict; quote
 it in your report. A pass whose `comparison` line lists a tolerance, accepted differences or
 dropped inputs is a weaker pass: say so.
```

**File**: `src/gate.rs` (modified, +157/-22)
```diff
@@ -324,7 +324,7 @@ fn source_rs(crate_dir: &Path) -> Vec<PathBuf> {
     files
 }
 
-fn size_check(crate_dir: &Path, manifest: &Manifest) -> Option<Check> {
+fn size_check(crate_dir: &Path, manifest: &Manifest, notes: &mut Vec<String>) -> Option<Check> {
     let source: usize = source_files(manifest)
         .iter()
         .filter_map(|p| std::fs::read_to_string(p).ok())
@@ -339,26 +339,60 @@ fn size_check(crate_dir: &Path, manifest: &Manifest) -> Option<Check> {
         .map(|t| crate::lang::syntax::code_lines(&t, &["//"]))
         .sum();
     let growth = rust as f64 / source as f64;
-    let passed = rust as f64 <= MAX_GROWTH * source as f64 + ALLOWANCE;
-    Some(Check {
-        fix: None,
-        name: "size",
-        passed,
-        detail: format!(
-            "{} of Rust for {} of {} ({growth:.1}x){}",
-            crate::report::count(rust, "line"),
-            crate::report::count(source, "line"),
-            manifest.language.name(),
-            if passed {
-                String::new()
-            } else {
+    let fits = |max: f64| rust as f64 <= max * source as f64 + ALLOWANCE;
+    let head = format!(
+        "{} of Rust for {} of {} ({growth:.1}x)",
+        crate::report::count(rust, "line"),
+        crate::report::count(source, "line"),
+        manifest.language.name(),
+    );
+    let check = |passed: bool, detail: String| {
+        Some(Check {
+            fix: None,
+            name: "size",
+            passed,
+            detail,
+        })
+    };
+    if fits(MAX_GROWTH) {
+        return check(true, head);
+    }
+    match crate::obligations::standing::size_allowance(&manifest.root, &manifest.unit) {
+        Err(e) => check(
+            false,
+            format!("{head}; the size decisions could not be read: {e:#}"),
+        ),
+        Ok(Some(allowed)) if fits(allowed.max) => {
+            notes.push(format!(
+                "`size` passed at {growth:.1}x on {} of {}, which allows up to {}x: {}",
+                allowed.adr,
+                crate::obligations::standing::ADR_FILE,
+                allowed.max,
+                allowed.reason
+            ));
+            check(
+                true,
                 format!(
-                    "; over {MAX_GROWTH}x usually means code a crate already provides, or a case \
-                     handled one by one"
-                )
-            }
+                    "{head}; allowed up to {}x by {}: {}",
+                    allowed.max, allowed.adr, allowed.reason
+                ),
+            )
+        }
+        Ok(Some(allowed)) => check(
+            false,
+            format!(
+                "{head}; over the {}x that {} allows",
+                allowed.max, allowed.adr
+            ),
         ),
-    })
+        Ok(None) => check(
+            false,
+            format!(
+                "{head}; over {MAX_GROWTH}x usually means code a crate already provides, or a \
+                 case handled one by one"
+            ),
+        ),
+    }
 }
 
 /// Files a port must never read: what it is checked against.
@@ -1705,7 +1739,7 @@ fn static_checks(
     checks: &mut Vec<Check>,
     notes: &mut Vec<String>,
 ) {
-    checks.extend(size_check(crate_dir, manifest));
+    checks.extend(size_check(crate_dir, manifest, notes));
     checks.extend(literals_check(crate_dir, manifest));
     checks.push(runtime_check(crate_dir, manifest));
     checks.push(spawns_check(crate_dir, manifest));
@@ -3242,6 +3276,7 @@ mod tests {
         lifted_into, spawn_fix, spawn_sites, stubs, unexcused_spawns, unsafe_blocks,
         unsafe_pass_detail,
     };
+    use std::path::{Path, PathBuf};
 
     #[test]
     fn a_unit_lifted_into_the_app_is_known_by_its_crate_name() {
@@ -3796,7 +3831,7 @@ mod tests {
             "exports": [],
         }))
         .unwrap();
-        let check = super::size_check(&dir, &manifest).unwrap();
+        let check = super::size_check(&dir, &manifest, &mut Vec::new()).unwrap();
         std::fs::remove_dir_all(dir).unwrap();
         assert!(
             check
@@ -3850,7 +3885,7 @@ mod tests {
             "exports": [],
         }))
         .unwrap();
-        let mut check = super::size_check(&dir, &manifest).unwrap();
+        let mut check = super::size_check(&dir, &manifest, &mut Vec::new()).unwrap();
         check.fix = super::fix_for(&check, &dir);
         std::fs::remove_dir_all(dir).unwrap();
         assert!(!check.passed, "{check:?}");
@@ -3875,6 +3910,106 @@ mod tests {
         );
     }
 
+    fn oversized_python_port(name: &str) -> (PathBuf, crate::bridge::Manifest) {
+        let dir = crate::app::temp_dir(name).unwrap();
+        std::fs::create_dir_all(dir.join("src")).unwrap();
+        std::fs::create_dir_all(dir.join("rust")).unwrap();
+        let python: String = (0..10).map(|i| format!("x{i} = {i}\n")).collect();
+        std::fs::write(dir.join("src/scrape.py"), python).unwrap();
+        let rust: String = (0..120)
+            .m
```

#### Recent Merged Pull Requests:
- **PR #1244** (2026-12-02): Add Rust for Everyone, a free beginner book in 15 languages (@erkamyaman)
- **PR #1231** (2026-12-02): fix(gate): let a size decision with an ADR allow one unit a larger port (@erkamyaman)
- **PR #1225** (2026-12-02): fix(rules): read a rule written by hand whole (@ifaizk5)
- **PR #1224** (2026-12-02): docs(tests): keep the contributor guide test list current (@Plastic-time)
- **PR #1223** (2026-12-02): docs(bridge): describe bindings and accepted unit inputs (@Plastic-time)
- **PR #1222** (2026-12-02): fix(app): explain when front-door finds no library exports (@Plastic-time)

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

## X. fuzz): fail an empty generator with command and seed

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/rust-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `51cf8a46`: fuzz): fail an empty generator with command and seed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- `fuzz --generator` fails, naming the command and the seed, when the generator prints no input
  in a round. Before, a generator that exited 0 with no output was reported as "No fresh cases:
  every case it generated is already in the recording" and the run passed; with `--time` it ran
  the empty generator again every round (#1218 by @P-r-e-m-i-u-m).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `51cf8a46` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
