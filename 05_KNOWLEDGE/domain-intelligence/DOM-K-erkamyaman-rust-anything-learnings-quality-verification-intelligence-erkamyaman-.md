# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: erkamyaman-rust-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-rust-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T02:02:12.848Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-rust-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-rust-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T02:02:12.848Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-rust-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), F (Design Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from erkamyaman-rust-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/erkamyaman-rust-anything-learnings.md`  
> **Source**: github ([https://github.com/erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything))  
> **Source Version**: `f449913d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T02:02:02.717Z  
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
> **Harvest Timestamp**: 2026-12-01T02:02:02.712Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `erkamyaman/rust-anything`
- **Description**: Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin and PowerShell.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12085 stars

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
- **Issue #1093** (2026-11-30): **Python shadow misses wrong paths, Decimals and dates: its enc is an old copy of the driver's**
  *Symptoms*: `shadow` writes its own copy of `enc` into the Python shadow module ([shadow.rs#L611-L651](https://github.com/erkamyaman/rust-anything/blob/main/src/shadow.rs#L611-L651)). The comment calls it the driver's, but the driver's `enc` ([harness_py.rs#L255](https://github.com/erkamyaman/rust-anything/blob/main/src/harness_py.rs#L255)) has moved on: it records paths, `Decimal`, `datetime`, `date`, `time`, `timedelta`, `Fraction`, `UUID`, `complex`, `range` and NumPy values by value (`standard_value`, [#L320](https://github.com/erkamyaman/rust-anything/blob/main/src/harness_py.rs#L320)), strings with lone surrogates as `$utf16` (`enc_str`, [#L311](https://github.com/erkamyaman/rust-anything/blob/main/src/harness_py.rs#L311)), and it encodes dict keys. The shadow's copy has none of that. Those types have no `__dict__`, so each becomes `{"$repr": "<type>"}` and any two values of the same type compare equal.  So a port that `diff` and `gate` reject passes in shadow mode with no mismatch.  ### Repro ```python # places.py import pathlib  def where(name: str) -> pathlib.Path:     return pathlib.Path("/srv") / name ``` Wrong port: `Ok(std::path::PathBuf::from("/tmp").join(name))`. On main (9fdcd3e): ``` $ rust-anything diff . 0/211 cases match - where("  padded  "): expected {"ok":{"$path":"/srv/  padded  "}}, got {"ok":{"$path":"/tmp/  padded  "}} $ rust-anything shadow . && cd shadow $ python3 -c "import places_shadow as s; print(s.where('a'), s.stats)" /srv/a {'calls': 1, 'mismatches': 0

- **Issue #1091** (2026-11-30): **bridge --name: a PyO3 crate named like one of its functions fails cargo test with E0659**
  *Symptoms*: `#[pyfunction] fn slug` also defines a hidden module named `slug`, and the generated registration is `wrap_pyfunction!(slug, m)` ([codegen_py.rs#L467](https://github.com/erkamyaman/rust-anything/blob/main/src/codegen_py.rs#L467), [#L508](https://github.com/erkamyaman/rust-anything/blob/main/src/codegen_py.rs#L508)). When the crate's library is called `slug` too, rustdoc builds the doctests with `--extern slug=...` and the name is ambiguous. `cargo build` and `cargo test --lib` pass, so it first shows up as a failed `tests` check in `gate`.  The default name (`<unit>-rs`, library `<unit>_rs`) does not hit it. `bridge --name` equal to an export does, and so does a unit with a function called `<unit>_rs`.  ### Repro ```sh mkdir e0659 && cd e0659 printf 'def slug(s: str) -> str:\n    return s.lower()\n' > slug.py rust-anything bridge . slug.py --name slug cargo test --manifest-path rust/slug/Cargo.toml ``` ```    Doc-tests slug error[E0659]: `slug` is ambiguous    --> src/lib.rs:106:37     | 106 |     m.add_function(wrap_pyfunction!(slug, m)?)?;     |                                     ^^^^ ambiguous name     = note: `slug` could refer to a crate passed with `--extern` note: `slug` could also refer to the module defined here    --> src/lib.rs:84:1 ```  ### What to do - Emit `wrap_pyfunction!(crate::<name>, m)` at both registration sites, the way rustc suggests. - Check whether `m.add_class::<Name>()` ([#L607](https://github.com/erkamyaman/rust-anything/blob/main/src/codegen_py.r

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

### Incident Patch 1: `43a0e130` (2026-11-30)
**Commit Message**: fix(batch): check custom batch Index::run and rank against recording (#1086)

* fix(batch): check custom batch Index::run and rank against recording

* fix(batch): harden custom batch checks and address review feedback

- Match known-diffs with kwargs/shown_args and handle ok<->error flips
- Guard tests/rust_anything_batch.rs ownership via generated header and isolate JSON reports via temp dir
- Align float tolerance with exact whole-number (<2^52) and -0.0 rules; use next_up/next_down for large rank bounds
- Include fixed args in rank mismatches and redact BatchDiff.error
- Keep per-item diff results on batch errors; wire batch failures into MCP verdict, go stage, library replay, gate cleanup, and selftest
- Select serde_json recursion-limit helper based on crate unbounded_depth feature

* fix(batch): address maintainer review on typed errors, crate lock, partial reports, and diagnostics

* fix(batch): unwrap plain $object markers, track batch known-diffs, and polish diagnostics

* fix(batch): tie known-diff errors to their text and keep undecodable cases from aborting a report

- A known-diffs.jsonl entry that lists an error now accepts only that error (text, and class when
  it 

**File**: `CHANGELOG.md` (modified, +9/-0)
```diff
@@ -2,6 +2,15 @@
 
 ## Unreleased
 
+- `diff`, `gate`, `enable`, `go` and `library replay` now check custom batch indexes
+  (`port::<Fn>Index`) against the crate's recorded cases instead of testing only the per-item
+  exports. When a crate defines a custom `<Fn>Index`, `rust-anything` groups the recorded cases by
+  the fixed parameters, generates `tests/rust_anything_batch.rs` atomically under a per-crate lock
+  (`.rust-anything/batch.lock`), and runs it with `cargo test` to verify `Index::run` (including
+  typed recorded errors, Go sentinel errors and `known-diffs.jsonl`) and custom `rank` ordering.
+  Valid reports from completed indexes are kept when another index aborts, handwritten tests at
+  that path are preserved rather than overwritten, and execution errors report the check failure
+  directly instead of pointing at `src/port.rs`.
 - A `{"$utf16": [...]}` list whose items are not all code units (70000, -1, `true`, a nested
   value) stays a plain dict in a PyO3 port, as the Python driver already read it, instead of
   raising `ValueError: invalid $utf16 code unit` on every case (#1090, #1099 by @ege-arhan).
```

**File**: `docs/STATUS.md` (modified, +1/-1)
```diff
@@ -51,7 +51,7 @@ Details of every run: [real-world.md](real-world.md) (TS/JS) and
 | `record --from-tests` | Verified (TS/JS), Tested (Python) | vercel/ms's Jest suite. Calls whose arguments include a function, symbol, cycle, RegExp, Error, URL, ArrayBuffer, boxed primitive or `toJSON` object are left out, and the count of those is not reported |
 | `record --sandbox`, `app record --sandbox`, `fuzz --sandbox` | Tested (macOS) | `tests/sandbox.rs` on macOS 27.3 with sandbox-exec: a Python unit and a Python CLI that connect to a local port and write into their own folder do both without the flag and neither with it; a Python unit that writes into its own folder does so under `fuzz` and not under `fuzz --sandbox` (macOS 27.3); a Python server still answers on loopback, and a CLI's effect sinks were checked by hand. There is no memory limit on macOS (sandbox-exec does not enforce one), so a recorded case that allocates gigabytes is stopped only by the watchdog. The Linux path (bubblewrap, `--unshare-net`, read-only root, memory limit) is written but not run yet: the tests skip without a working `bwrap`, and on Linux `--http` and effects do not combine with the flag. Not on Windows |
 | Coverage of the original in `record` and `gate` | Verified (TS/JS) | Fuse.js: cases run 81% of the lines it imports; other languages do not measure it yet |
-| `--batch` | Verified (TS/JS only) | Fuse.js, vercel/ms, x18n search. Python and Ruby batches are fixtures only, and the Go and Java speedups first published were withdrawn (the Java original was faster under JMH). `diff` and `gate` check the single-call functions: the batch class and a hand-written `<Fn>Index` are not recorded or diffed, so a batch is checked by running the app, not by `diff`, `gate` or `bench` (`bench` times only the single-call exports and classes) |
+| `--batch` | Verified (TS/JS only) | Fuse.js, vercel/ms, x18n search. Python and Ruby batches are fixtures only, and the Go and Java speedups first published were withdrawn (the Java original was faster under JMH). `diff`, `gate`, `enable`, `go` and `library replay` check a hand-written `<Fn>Index` (`run`, typed errors, `known-diffs.jsonl` and custom `rank`) against the recorded cases through a generated integration test (end-to-end tests in `tests/loop.rs` cover TS/JS; non-TS error-matching rules are unit-tested in `src/batch_check.rs`; not yet re-run on the real projects above). The generated `*Batch` wrapper class itself is still checked by running the app, and `bench` times only the single-call exports and classes |
 | wasm bridge (`--kind wasm`) | Verified | x18n search |
 | `shadow` | Verified (TS/JS only) | x18n's `packages/core`. It is offered for Python, C, Go, Ruby, Java and Kotlin on fixtures only: no real run |
 | `profile` | Tested | Child-process waits checked by hand on macOS arm64, 2026-11-23: a Node script running `execSync('sleep 0.2')` 10 times shows 99% of 2120 ms in `sleep` from `run.js:12`, and `go` stops with that advice; a Python script with five `subprocess.run(["sleep", "0.1"])` and one `os.system("sleep 0.1")` shows 83% of 787 ms with Xcode's Python 3.9, and 84% of 794 ms from a venv of it. `go` passes over a hot function whose own `child_pct` is 50% or more and stops when the run's is; hand-built profiles in `profile::tests` and `go::tests`. An async `spawn`/`exec` waits while the thread is idle and is not listed. Java: `tests/profile.rs` profiles a workload that starts a second JVM and fails unless that JVM's stdout holds only what it printed, as Gradle's JDK probe does (Windows 11, Temurin 21) |
```

**File**: `src/codegen.rs` (modified, +2/-2)
```diff
@@ -740,13 +740,13 @@ fn flatten_union(s: &Shape, types: &[LocalType], depth: usize, out: &mut Vec<Sha
     }
 }
 
-fn mentions_json_value(source: &str) -> bool {
+pub(crate) fn mentions_json_value(source: &str) -> bool {
     source
         .split(|c: char| !c.is_alphanumeric() && c != '_')
         .any(|word| word == "serde_json" || word == "Value")
 }
 
-fn uses_json_value(api: &PortApi, ty: &str) -> bool {
+pub(crate) fn uses_json_value(api: &PortApi, ty: &str) -> bool {
     api.uses_json_value || mentions_json_value(ty)
 }
 
```

**File**: `src/codegen_go.rs` (modified, +4/-0)
```diff
@@ -151,6 +151,10 @@ pub fn package_name(m: &Manifest) -> String {
         .unwrap_or_else(|| "port".into())
 }
 
+pub(crate) fn sentinel_errors_for(m: &Manifest) -> Vec<crate::lang::go::SentinelError> {
+    crate::lang::go::sentinel_errors(&sentinel_sources(m))
+}
+
 /// The Go sources of the unit selected for the active Go build target (excludes other-OS/arch
 /// files such as `errors_windows.go` on Linux so generated sentinel references always compile).
 fn sentinel_sources(m: &Manifest) -> Vec<String> {
```

**File**: `src/enable.rs` (modified, +14/-0)
```diff
@@ -352,6 +352,20 @@ pub fn select_matching(
     only: &[String],
 ) -> Result<(Vec<String>, Vec<String>)> {
     let status = |name: &str| -> (bool, String) {
+        let is_batched = manifest.batches.iter().any(|b| b.function == name);
+        if let Some(batch) = outcome
+            .batches
+            .iter()
+            .find(|b| !b.ok() && (b.function == name || (b.function == "*" && is_batched)))
+        {
+            return (
+                false,
+                format!(
+                    "{name}: {}, kept in the original",
+                    crate::batch_check::diff_line(batch)
+                ),
+            );
+        }
         if outcome.missing.iter().any(|m| m == name) {
             return (
                 false,
```

**File**: `src/gate.rs` (modified, +154/-2)
```diff
@@ -44,6 +44,39 @@ fn spawn_fix(err: &anyhow::Error) -> Option<String> {
     })
 }
 
+/// The fix for a failed `batch` check, distinguishing execution errors from mismatches.
+fn batch_fix(batches: &[crate::batch_check::BatchDiff], crate_dir: &Path) -> Option<String> {
+    let failed: Vec<_> = batches.iter().filter(|b| !b.ok()).collect();
+    if failed.is_empty() {
+        return None;
+    }
+    let c = crate_dir.display();
+    let has_error = failed.iter().any(|b| b.error.is_some());
+    let has_mismatch = failed
+        .iter()
+        .any(|b| b.error.is_none() && (b.failed > 0 || b.rank_failed > 0));
+    let has_collision = failed.iter().any(|b| {
+        b.error
+            .as_deref()
+            .is_some_and(|e| e.contains("not generated by rust-anything"))
+    });
+    Some(match (has_error, has_mismatch) {
+        (true, false) if has_collision => format!(
+            "move or rename {c}/{} so custom batch index checks can run, then `rust-anything gate {c}` again",
+            crate::batch_check::TEST_FILE
+        ),
+        (true, false) => {
+            format!("resolve the batch check error above, then `rust-anything gate {c}` again")
+        }
+        (true, true) => format!(
+            "resolve the batch check error above and run `rust-anything diff {c}` to see each batch index mismatch"
+        ),
+        (false, _) => format!(
+            "rust-anything diff {c} to see each batch index mismatch; fix the `Index` in src/port.rs"
+        ),
+    })
+}
+
 /// The fix for a failed check, by its name.
 fn fix_for(check: &Check, crate_dir: &Path) -> Option<String> {
     let c = crate_dir.display();
@@ -87,6 +120,19 @@ fn fix_for(check: &Check, crate_dir: &Path) -> Option<String> {
             "rust-anything diff {c} to see each mismatch; fix the port, or list an intended difference in {}",
             crate::recording::KNOWN_DIFFS
         ),
+        "batch" if check.detail.contains("not generated by rust-anything") => format!(
+            "move or rename {c}/{} so custom batch index checks can run, then `rust-anything gate {c}` again",
+            crate::batch_check::TEST_FILE
+        ),
+        "batch"
+            if check.detail.contains("failed to run:")
+                || check.detail.contains("Batch check failed:") =>
+        {
+            format!("resolve the batch check error above, then `rust-anything gate {c}` again")
+        }
+        "batch" => format!(
+            "rust-anything diff {c} to see each batch index mismatch; fix the `Index` in src/port.rs"
+        ),
         "known diffs" => format!(
             "remove the entries that no longer happen from {c}/{}",
             crate::recording::KNOWN_DIFFS
@@ -1205,7 +1251,11 @@ pub fn test_counts(crate_dir: &Path) -> TestCounts {
     let tests = crate_dir.join("tests");
     let mut files = port_files(crate_dir);
     if tests.is_dir() {
-        files.extend(walk_rs(&tests));
+        files.extend(
+            walk_rs(&tests)
+                .into_iter()
+                .filter(|p| !crate::batch_check::is_generated_test(crate_dir, p)),
+        );
     }
     let mut n = [0usize; 4];
     for file in files {
@@ -1783,6 +1833,7 @@ fn recording_check(
 }
 
 fn lifted_checks(crate_dir: &Path, app: &str) -> Result<GateOutcome> {
+    crate::batch_check::cleanup_generated_test(crate_dir);
     let mut checks = rust_checks(crate_dir, &crate::cache::target_for(crate_dir)?.dir);
     checks.extend(lockfile_check(crate_dir));
     checks.extend(advisories_check(crate_dir));
@@ -1842,6 +1893,7 @@ fn run(crate_dir: &Path, node_args: &[String], opts: &GateOptions) -> Result<Gat
         return lifted_checks(crate_dir, &app);
     }
     let manifest = Manifest::load(crate_dir)?;
+    crate::batch_check::cleanup_generated_test(crate_dir);
     let lockfile = lockfile_check(crate_dir);
     let mut cases = None;
     let mut notes = Vec::new();
@@ -1924,6 +1976,17 @@ fn run(crate_dir: &Path, node_args: &[String], opts: &GateOptions) -> Result<Gat
                     passed: d.failed == 0,
                     detail: behavior_detail(d.passed, d.total, d.accepted),
                 });
+                if !d.batches.is_empty() {
+                    let passed = d.batches.iter().all(crate::batch_check::BatchDiff::ok);
+                    checks.push(Check {
+                        fix: (!passed)
+                            .then(|| batch_fix(&d.batches, crate_dir))
+                            .flatten(),
+                        name: "batch",
+                        passed,
+                        detail: crate::batch_check::gate_detail(&d.batches),
+                    });
+                }
                 if let Some(c) = accepted_diffs_check(crate_dir, d.accepted, d.total, opts) {
                     accepted_known = Some(
                         opts.accept_known_diffs.unwrap_or(0).max(
@@ -1939,7 +2002,10 @@ fn run(crate_dir: &Path, node_args: &[String], opts: &GateOptions) -> Resul
```

**File**: `src/go.rs` (modified, +323/-54)
```diff
@@ -567,31 +567,36 @@ pub fn go(opts: &Options) -> Result<Outcome> {
             }
         }
 
-        let (cases, matched, problems) = check(&crate_dir, &mut steps)?;
-        if problems.is_empty() {
-            break (cases, matched);
+        let checked = check(&crate_dir, &mut steps)?;
+        if checked.problems.is_empty() {
+            break (checked.cases, checked.matched);
         }
-        if round >= rounds {
-            let stage = if matched < cases {
-                Stage::Mismatch
-            } else {
-                Stage::GateFailed
-            };
-            return Ok(outcome(
-                stage,
-                steps,
-                Some(cases),
-                Some(matched),
-                problems,
+        if round >= rounds || checked.stop {
+            let stage = checked
+                .failed_stage
+                .unwrap_or(if checked.matched < checked.cases {
+                    Stage::Mismatch
+                } else {
+                    Stage::GateFailed
+                });
+            let next = checked.next.unwrap_or_else(|| {
                 format!(
                     "Fix the port ({}), then run the same `rust-anything go` again. The unit stays off.",
                     task_path.display()
-                ),
+                )
+            });
+            return Ok(outcome(
+                stage,
+                steps,
+                Some(checked.cases),
+                Some(checked.matched),
+                checked.problems,
+                next,
             ));
         }
         prompt = format!(
             "{task}\n\nYour last port does not pass yet. Fix it:\n\n{}\n",
-            problems.join("\n\n")
+            checked.problems.join("\n\n")
         );
         need_port = true;
     };
@@ -703,17 +708,77 @@ pub fn slower_advice(pick: &Pick, speedup: f64) -> String {
     }
 }
 
+struct CheckResult {
+    cases: usize,
+    matched: usize,
+    problems: Vec<String>,
+    failed_stage: Option<Stage>,
+    next: Option<String>,
+    stop: bool,
+}
+
+fn diff_failure(diff: &crate::harness::DiffOutcome, crate_dir: &Path) -> Option<CheckResult> {
+    let has_batch_failure = diff.batches.iter().any(|b| !b.ok());
+    if diff.failed > 0 || has_batch_failure || !diff.missing.is_empty() || diff.total == 0 {
+        let has_collision = diff.batches.iter().any(|b| {
+            b.error
+                .as_deref()
+                .is_some_and(|e| e.contains("not generated by rust-anything"))
+        });
+        let batch_exec_error_only = diff.failed == 0
+            && diff.missing.is_empty()
+            && diff.total > 0
+            && has_batch_failure
+            && diff.batches.iter().all(|b| b.ok() || b.error.is_some());
+        let (failed_stage, next, stop) = if has_collision {
+            let advice = format!(
+                "Move or rename `{}` so custom batch index checks can run, then run the same `rust-anything go` again. The unit stays off.",
+                crate_dir.join(crate::batch_check::TEST_FILE).display()
+            );
+            (Some(Stage::GateFailed), Some(advice), true)
+        } else if batch_exec_error_only {
+            let advice = "Resolve the batch index check error above, then run the same `rust-anything go` again. The unit stays off.".into();
+            (Some(Stage::GateFailed), Some(advice), false)
+        } else {
+            (Some(Stage::Mismatch), None, false)
+        };
+        return Some(CheckResult {
+            cases: diff.total,
+            matched: diff.passed,
+            problems: vec![differences(diff)],
+            failed_stage,
+            next,
+            stop,
+        });
+    }
+    None
+}
+
 /// Build, diff and gate: the cases, how many match, and what still fails.
-fn check(crate_dir: &Path, steps: &mut Vec<String>) -> Result<(usize, usize, Vec<String>)> {
+fn check(crate_dir: &Path, steps: &mut Vec<String>) -> Result<CheckResult> {
     if !Manifest::load(crate_dir)?.batches.is_empty()
         && let Err(e) = crate::bridge::refresh(crate_dir)
     {
         say(steps, "refresh failed".into());
-        return Ok((0, 0, vec![format!("`rust-anything refresh` fails:\n{e:#}")]));
+        return Ok(CheckResult {
+            cases: 0,
+            matched: 0,
+            problems: vec![format!("`rust-anything refresh` fails:\n{e:#}")],
+            failed_stage: Some(Stage::GateFailed),
+            next: None,
+            stop: false,
+        });
     }
     if let Err(e) = crate::harness::build(crate_dir) {
         say(steps, "the build failed".into());
-        return Ok((0, 0, vec![format!("The build fails:\n{e:#}")]));
+        return Ok(CheckResult {
+            cases: 0,
+            matched: 0,
+            problems: vec![format!("The build fails:\n{e:#}")],
+            failed_stage: Some(Stage::GateFailed),
+            next: None,
+            stop: false,
+        });
     }
     let diff = crate::harness::diff(&crate
```

**File**: `src/harness.rs` (modified, +39/-0)
```diff
@@ -143,6 +143,9 @@ pub struct DiffOutcome {
     /// The port version it ran on ([`crate::state::port_version`]).
     #[serde(default, skip_serializing_if = "Option::is_none")]
     pub port: Option<String>,
+    /// Custom batch index checks (`port::<Fn>Index::run` and `rank`).
+    #[serde(default, skip_serializing_if = "Vec::is_empty")]
+    pub batches: Vec<crate::batch_check::BatchDiff>,
 }
 
 /// Stamps a diff of the crate's own port and saves it as `.rust-anything/last-diff.json`, with
@@ -156,6 +159,13 @@ fn keep_last(crate_dir: &Path, outcome: &mut DiffOutcome) {
         if let Some(m) = saved["mismatches"].as_array_mut() {
             m.truncate(SHOWN_MISMATCHES);
         }
+        if let Some(batches) = saved.get_mut("batches").and_then(Value::as_array_mut) {
+            for b in batches {
+                if let Some(m) = b.get_mut("mismatches").and_then(Value::as_array_mut) {
+                    m.truncate(SHOWN_MISMATCHES);
+                }
+            }
+        }
         crate::state::save(crate_dir, crate::state::LAST_DIFF, &saved);
     }
 }
@@ -1610,6 +1620,9 @@ pub fn diff(opts: &DiffOptions) -> Result<DiffOutcome> {
     }
     let mut outcome = diff_full(opts)?;
     outcome.mismatches.truncate(SHOWN_MISMATCHES);
+    for b in &mut outcome.batches {
+        b.mismatches.truncate(SHOWN_MISMATCHES);
+    }
     Ok(outcome)
 }
 
@@ -1621,6 +1634,32 @@ pub fn diff_full(opts: &DiffOptions) -> Result<DiffOutcome> {
         "no recorded cases to compare; run `rust-anything record` first"
     );
     if opts.module.is_none() {
+        outcome.batches = crate::batch_check::run_or_report(
+            opts.crate_dir,
+            opts.float_tolerance,
+            opts.ignore_key_order,
+        );
+        let batch_used: std::collections::HashSet<usize> = outcome
+            .batches
+            .iter()
+            .flat_map(|b| b.used_known_diffs.iter().copied())
+            .collect();
+        if !batch_used.is_empty()
+            && let Ok(known_entries) = crate::recording::known_diffs(opts.crate_dir)
+        {
+            for idx in batch_used {
+                if let Some(e) = known_entries.get(idx) {
+                    let needle = serde_json::json!({
+                        "fn": e["fn"],
+                        "args": e["args"],
+                        "reason": e["reason"],
+                    });
+                    if let Some(pos) = outcome.stale_known.iter().position(|s| s == &needle) {
+                        outcome.stale_known.remove(pos);
+                    }
+                }
+            }
+        }
         outcome.trend = crate::recording::track(opts.crate_dir, outcome.passed, outcome.total);
         keep_last(opts.crate_dir, &mut outcome);
     }
```

---

### Incident Patch 2: `a72263ac` (2026-11-29)
**Commit Message**: fix: harden sandbox isolation, codegen FFI safety, path checks, and gate scanning (#1063)

* fix: harden sandbox isolation, codegen FFI safety, path checks, and gate scanning

Addresses Critical and High findings from end-to-end repository audit:
- Isolate sandboxed record/Swift driver I/O into per-attempt temp dirs, add startup timeouts and checked progress indexing, fix /usr/bin/env -u ordering and '=' program guard, canonicalize bwrap --chdir, sink HTTPS_PROXY, and cap HTTP effect bodies.
- Escape TOML/Rust/XML/PowerShell/ADB-shell interpolations, enforce canonical repo/cases containment on file reads/removes/writes, harden copy_tree against symlinks, add proxy timeouts/size caps/header sanitization, and use atomic 0o600 temp files in setup.
- Guard generated C/Go/Java/Python/PowerShell/C# FFI and wire code against NULL derefs, len > isize::MAX slices, concurrent batch UAF/double-free, JNI pending-exception UB, arbitrary Python module imports, cyclic containers, and i64/Obj wire bounds.
- Fix anti-cheating gate filename-only filter and top-of-file #[cfg(test)] bypasses, analyzer path traversal/cycles/filters, CI permissions, SECURITY.md supported version, Swift test fixture isol

**File**: `.github/workflows/ci.yml` (modified, +3/-0)
```diff
@@ -1,5 +1,8 @@
 name: CI
 
+permissions:
+  contents: read
+
 on:
   push:
     branches: [main]
```

**File**: `src/analyze.rs` (modified, +6/-6)
```diff
@@ -617,11 +617,11 @@ fn build(
             .or_insert_with(|| crate::ts::tsconfig::PathAliases::nearest(root, dir))
             .clone();
         let candidates = aliases.candidates(spec);
-        if !candidates.is_empty() {
-            return candidates
-                .iter()
-                .find_map(|base| resolve_base(base, &file_index))
-                .map_or(Target::Unresolved, Target::File);
+        if let Some(file) = candidates
+            .iter()
+            .find_map(|base| resolve_base(base, &file_index))
+        {
+            return Target::File(file);
         }
         if spec.starts_with('#')
             || spec.starts_with('~')
@@ -856,7 +856,7 @@ fn build(
             && Lang::detect_optional(root).is_none()
         {
             warnings.push(format!(
-                "no source files of a supported language (TS/JS, Python, C, Go, Ruby, Java, Kotlin, PHP, C#, PowerShell) under {}",
+                "no source files of a supported language (TS/JS, Python, C, Go, Ruby, Java, Kotlin, PHP, C#, PowerShell, Swift) under {}",
                 root.display()
             ));
         }
```

**File**: `src/android_device.rs` (modified, +20/-7)
```diff
@@ -93,20 +93,24 @@ impl Device {
         mode: &str,
         args: &[&str],
     ) -> Result<()> {
+        let q = |s: &str| format!("'{}'", s.replace('\'', "'\\''"));
         // The env assignment must come first: `CLASSPATH=x app_process -D... /system/bin ...`.
-        let mut parts = vec![format!("CLASSPATH={jar}"), "app_process".to_string()];
-        parts.push("-Dfile.encoding=UTF-8".to_string());
+        let mut parts = vec![
+            format!("CLASSPATH={}", q(jar)),
+            "app_process".to_string(),
+            "-Dfile.encoding=UTF-8".to_string(),
+        ];
         parts.extend(
             properties
                 .iter()
-                .map(|(key, value)| format!("-D{key}={value}")),
+                .map(|(key, value)| q(&format!("-D{key}={value}"))),
         );
         parts.extend(
             ["/system/bin", "rustanything.RustAnythingDriver", mode]
                 .iter()
-                .map(|s| s.to_string()),
+                .map(|s| q(s)),
         );
-        parts.extend(args.iter().map(|s| s.to_string()));
+        parts.extend(args.iter().map(|s| q(s)));
         let script = format!("{} 2>&1; echo RA_EXIT=$?", parts.join(" "));
         let out = adb(
             Some(&self.serial),
@@ -342,11 +346,20 @@ pub fn diff(
         );
     }
     let device = Device::connect(device)?;
-    let abi = device.abi()?;
+    let raw_abi = device.abi()?;
+    let abi = crate::android::Abi::parse(&raw_abi)?.name();
+    let lib_name = m.lib_name();
+    anyhow::ensure!(
+        !lib_name.is_empty()
+            && lib_name
+                .bytes()
+                .all(|b| b.is_ascii_alphanumeric() || b == b'_'),
+        "invalid library name `{lib_name}`"
+    );
     let base = jni_libs
         .map(Path::to_path_buf)
         .unwrap_or_else(|| crate_dir.join("jniLibs"));
-    let lib = base.join(&abi).join(format!("lib{}.so", m.lib_name()));
+    let lib = base.join(abi).join(format!("lib{lib_name}.so"));
     if !lib.is_file() {
         bail!(
             "no {} for the device ABI {abi}; run `rust-anything build {crate} --profile android --abi {abi}` first",
```

**File**: `src/app.rs` (modified, +37/-7)
```diff
@@ -1882,6 +1882,9 @@ pub(crate) fn drop_stale(outcome: &mut RecordOutcome, previous: &[String]) -> Re
     let read = bases_read(&outcome.dir, &ours);
     let mut stale = Vec::new();
     for name in &ours {
+        if name.is_empty() || *name == "." || *name == ".." || name.contains(['/', '\\', '\0']) {
+            continue;
+        }
         if outcome.dir.join(format!("{name}.toml")).is_file() {
             stale.push((*name).to_string());
         }
@@ -2836,12 +2839,31 @@ fn load_spec(dir: &Path, path: &Path) -> Result<Spec> {
                 .collect();
         }
     }
-    let base = doc
+    let base = if let Some(b) = doc
         .get("fs")
         .and_then(|f| f.get("base"))
         .and_then(Item::as_str)
-        .map(|b| dir.join(b))
-        .unwrap_or_else(|| dir.join(format!("{name}.in")));
+    {
+        let joined = dir.join(b);
+        let dir_canon = dir.canonical().unwrap_or_else(|_| dir.to_path_buf());
+        if let Ok(base_canon) = joined.canonical() {
+            ensure!(
+                base_canon.starts_with(&dir_canon),
+                "{}: `fs.base` `{b}` escapes the cases folder",
+                path.display()
+            );
+            base_canon
+        } else {
+            ensure!(
+                safe_relative(b),
+                "{}: `fs.base` `{b}` must be a relative path inside the cases folder",
+                path.display()
+            );
+            joined
+        }
+    } else {
+        dir.join(format!("{name}.in"))
+    };
     if base.is_dir() {
         case.files = read_files(&base);
     }
@@ -2850,10 +2872,18 @@ fn load_spec(dir: &Path, path: &Path) -> Result<Spec> {
         .and_then(|f| f.get("remove"))
         .and_then(Item::as_array)
     {
-        case.remove = remove
-            .iter()
-            .filter_map(|v| v.as_str().map(PathBuf::from))
-            .collect();
+        let mut paths = Vec::new();
+        for item in remove {
+            if let Some(s) = item.as_str() {
+                ensure!(
+                    safe_relative(s),
+                    "{}: `fs.remove` `{s}` must be a relative path inside the case directory",
+                    path.display()
+                );
+                paths.push(PathBuf::from(s));
+            }
+        }
+        case.remove = paths;
     }
     let status = match doc.get("status") {
         None => Expect::Code(0),
```

**File**: `src/codegen_batch_native.rs` (modified, +42/-29)
```diff
@@ -424,10 +424,10 @@ unsafe fn batch_in<'a, T>(ptr: *const T, len: usize) -> &'a [T] {
 unsafe fn batch_strings(bytes: *const u8, bytes_len: usize, lens: *const usize, count: usize) -> Vec<String> {
     // SAFETY: as documented above.
     let (bytes, lens) = unsafe { (batch_in(bytes, bytes_len), batch_in(lens, count)) };
-    let mut at = 0;
+    let mut at = 0usize;
     lens.iter()
         .map(|&n| {
-            let end = (at + n).min(bytes.len());
+            let end = at.saturating_add(n).min(bytes.len());
             let s = String::from_utf8_lossy(&bytes[at.min(end)..end]).into_owned();
             at = end;
             s
@@ -537,11 +537,12 @@ pub fn go_rs(m: &Manifest, api: &PortApi) -> Result<String, String> {
              // SAFETY: exported unmangled under a name only rust-anything defines.\n#[unsafe(no_mangle)]\n\
              // SAFETY: callers uphold the contract under `# Safety`.\n\
              pub unsafe extern \"C\" fn rust_anything_b_{name}_free(h: *mut {index}) {{\n    if !h.is_null() {{\n        \
-             // SAFETY: `h` was boxed by `_new` and is freed once.\n        drop(unsafe {{ Box::from_raw(h) }});\n    }}\n}}\n\n\
+             // SAFETY: `h` was boxed by `_new` and is freed once.\n        let _ = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| drop(unsafe {{ Box::from_raw(h) }})));\n    }}\n}}\n\n\
              /// `{name}` over every item: 0, or 1 with the error in `err`.\n///\n/// # Safety\n///\n/// Called by the generated Go wrapper with a live handle and valid pointers.\n\
              // SAFETY: exported unmangled under a name only rust-anything defines.\n#[unsafe(no_mangle)]\n\
              // SAFETY: callers uphold the contract under `# Safety`.\n\
-             pub unsafe extern \"C\" fn rust_anything_b_{name}_run(h: *const {index}{pre}, {outs}, err: *mut *mut c_char) -> i32 {{\n{convert}    \
+             pub unsafe extern \"C\" fn rust_anything_b_{name}_run(h: *const {index}{pre}, {outs}, err: *mut *mut c_char) -> i32 {{\n    \
+             if h.is_null() {{\n        // SAFETY: Go passes a valid `err`.\n        return unsafe {{ fail(err, \"{class} is closed\".into()) }};\n    }}\n{convert}    \
              // SAFETY: Go keeps the batch alive during the call.\n    let index = unsafe {{ &*h }};\n    \
              match run(|| index.run({args})) {{\n        Ok(values) => {{\n{write}\n            0\n        }}\n        \
              // SAFETY: Go passes a valid `err`.\n        Err(message) => unsafe {{ fail(err, message) }},\n    }}\n}}\n",
@@ -556,12 +557,14 @@ pub fn go_rs(m: &Manifest, api: &PortApi) -> Result<String, String> {
                  /// Called by the generated Go wrapper with a live handle and valid pointers.\n\
                  // SAFETY: exported unmangled under a name only rust-anything defines.\n#[unsafe(no_mangle)]\n\
                  // SAFETY: callers uphold the contract under `# Safety`.\n\
-                 pub unsafe extern \"C\" fn rust_anything_b_{name}_rank(h: *const {index}{pre}, min: f64, order_out: *mut u32, cap: usize, n: *mut usize, err: *mut *mut c_char) -> i32 {{\n{convert}    \
+                 pub unsafe extern \"C\" fn rust_anything_b_{name}_rank(h: *const {index}{pre}, min: f64, order_out: *mut u32, cap: usize, n: *mut usize, err: *mut *mut c_char) -> i32 {{\n    \
+                 if h.is_null() {{\n        // SAFETY: Go passes a valid `err`.\n        return unsafe {{ fail(err, \"{class} is closed\".into()) }};\n    }}\n{convert}    \
                  // SAFETY: Go keeps the batch alive during the call.\n    let index = unsafe {{ &*h }};\n    \
                  match run(|| index.run({args})) {{\n        Ok(out) => {{\n            {rank}\n            \
                  // SAFETY: Go passes `order_out` of `cap` values and a valid `n`.\n            unsafe {{\n                \
                  batch_out(order_out, cap, &order);\n                *n = order.len().min(cap);\n            }}\n            0\n        }}\n        \
                  // SAFETY: Go passes a valid `err`.\n        Err(message) => unsafe {{ fail(err, message) }},\n    }}\n}}\n",
+                class = s.class,
                 args = names.join(", "),
             );
             use_custom_rank(&mut out, from, s, &names);
@@ -634,7 +637,8 @@ pub fn go_wrapper(m: &Manifest, api: &PortApi) -> Result<String, String> {
         let result = &g.result;
         let run_body = match g.result_c {
             "string" => format!(
-                "\tvar errp *C.char\n\tvar res unsafe.Pointer\n\tvar total C.size_t\n\
+                "\tb.mu.RLock()\n\tdefer b.mu.RUnlock()\n\tif b.h == nil {{\n\t\tpanic(\"rust-anything: {class} is closed\")\n\t}}\n\
+                 \tvar errp *C.char\n\tvar res unsafe.Pointer\n\tvar total C.size_t\n\
                  \tstatus := C.rust_anything_b_{name}_run(b.h{args}, &res, &total, &errp)\n\
                  \truntime.KeepAlive(b)\n{fail}\
                  \t// Rust writes the results s
```

**File**: `src/codegen_c.rs` (modified, +6/-6)
```diff
@@ -482,12 +482,12 @@ pub fn lib_rs(m: &Manifest, port: &str) -> String {
                 r#"
     /// A `const` byte pointer and its length as a slice; empty for `NULL` or a zero length.
     pub(super) fn bytes<'a>(ptr: *const u8, len: usize) -> &'a [u8] {
-        if ptr.is_null() || len == 0 {
+        if ptr.is_null() || len == 0 || len > isize::MAX as usize {
             return &[];
         }
 
         // SAFETY: the C API passes `len` readable bytes at `ptr` that stay valid for the call;
-        // NULL is handled above.
+        // NULL and lengths above `isize::MAX` are handled above.
         unsafe { std::slice::from_raw_parts(ptr, len) }
     }
 "#,
@@ -498,12 +498,12 @@ pub fn lib_rs(m: &Manifest, port: &str) -> String {
                 r#"
     /// A writable byte pointer and its size as a slice; empty for `NULL` or a zero size.
     pub(super) fn bytes_mut<'a>(ptr: *mut u8, len: usize) -> &'a mut [u8] {
-        if ptr.is_null() || len == 0 {
+        if ptr.is_null() || len == 0 || len > isize::MAX as usize {
             return &mut [];
         }
 
         // SAFETY: the C API passes `len` writable bytes at `ptr`, used by nothing else during the
-        // call; NULL is handled above.
+        // call; NULL and lengths above `isize::MAX` are handled above.
         unsafe { std::slice::from_raw_parts_mut(ptr, len) }
     }
 "#,
@@ -763,13 +763,13 @@ pub fn shadow_c(m: &Manifest) -> String {
                     let len = c_len_of(f, i);
                     let _ = writeln!(
                         before,
-                        "    size_t len_{n} = {len};\n    unsigned char *copy_{n} = len_{n} ? malloc(len_{n}) : NULL;\n    \
+                        "    size_t len_{n} = {len};\n    unsigned char *copy_{n} = ({n} && len_{n}) ? malloc(len_{n}) : NULL;\n    \
                          if (copy_{n}) memcpy(copy_{n}, {n}, len_{n});",
                         n = p.name
                     );
                     let _ = writeln!(
                         after,
-                        "    if (copy_{n} && memcmp(copy_{n}, {n}, len_{n}) != 0) differ = 1;\n    free(copy_{n});",
+                        "    if ({n} && copy_{n} && memcmp(copy_{n}, {n}, len_{n}) != 0) differ = 1;\n    free(copy_{n});",
                         n = p.name
                     );
                     rust_args.push(format!("({})copy_{}", native(p), p.name));
```

**File**: `src/codegen_csharp.rs` (modified, +15/-6)
```diff
@@ -233,25 +233,34 @@ pub fn project(
             let _ = writeln!(items, "    {tag}");
         }
     }
+    let safe_nullable = match setting("Nullable", "disable").as_str() {
+        s if s.eq_ignore_ascii_case("enable") => "enable",
+        s if s.eq_ignore_ascii_case("warnings") => "warnings",
+        s if s.eq_ignore_ascii_case("annotations") => "annotations",
+        _ => "disable",
+    };
+    let safe_implicit = match setting("ImplicitUsings", "disable").as_str() {
+        s if s.eq_ignore_ascii_case("enable") || s.eq_ignore_ascii_case("true") => "enable",
+        _ => "disable",
+    };
+    let safe_framework = xml_escape(framework);
     format!(
         "<Project Sdk=\"Microsoft.NET.Sdk\">\n  <PropertyGroup>\n    \
          <OutputType>Exe</OutputType>\n    \
-         <TargetFramework>{framework}</TargetFramework>\n    \
+         <TargetFramework>{safe_framework}</TargetFramework>\n    \
          <AssemblyName>RustAnythingDriver</AssemblyName>\n    \
          <RootNamespace>RustAnything.Driver</RootNamespace>\n    \
          <StartupObject>RustAnything.Driver.Program</StartupObject>\n    \
          <EnableDefaultCompileItems>false</EnableDefaultCompileItems>\n    \
-         <Nullable>{nullable}</Nullable>\n    \
-         <ImplicitUsings>{implicit}</ImplicitUsings>\n    \
+         <Nullable>{safe_nullable}</Nullable>\n    \
+         <ImplicitUsings>{safe_implicit}</ImplicitUsings>\n    \
          <LangVersion>latest</LangVersion>\n    \
          <AllowUnsafeBlocks>true</AllowUnsafeBlocks>\n    \
          <WarningLevel>0</WarningLevel>\n    \
          <TreatWarningsAsErrors>false</TreatWarningsAsErrors>\n    \
          <RollForward>Major</RollForward>\n    \
          <SatelliteResourceLanguages>en</SatelliteResourceLanguages>\n  \
-         </PropertyGroup>\n  <ItemGroup>\n{items}    <Compile Include=\"Driver.cs\" />\n  </ItemGroup>\n</Project>\n",
-        nullable = setting("Nullable", "disable"),
-        implicit = setting("ImplicitUsings", "disable"),
+         </PropertyGroup>\n  <ItemGroup>\n{items}    <Compile Include=\"Driver.cs\" />\n  </ItemGroup>\n</Project>\n"
     )
 }
 
```

**File**: `src/codegen_go.rs` (modified, +6/-3)
```diff
@@ -464,7 +464,7 @@ pub fn wrapper(m: &Manifest, api: &crate::codegen::PortApi) -> String {
          #include <stdbool.h>\n#include <stdint.h>\n#include <stdlib.h>\n\
          char *rust_anything_call(const char *name, const char *args);\n\
          void rust_anything_free(char *ptr);\n{typed_c}*/\nimport \"C\"\n\n\
-         import (\n\t\"encoding/binary\"\n\t\"encoding/json\"\n\t\"errors\"\n{extra_imports}\t\"math\"\n\t\"runtime\"\n\t\"unsafe\"\n)\n\nvar _ = binary.LittleEndian\nvar _ = runtime.KeepAlive\n",
+         import (\n\t\"encoding/binary\"\n\t\"encoding/json\"\n\t\"errors\"\n{extra_imports}\t\"math\"\n\t\"runtime\"\n\t\"sync\"\n\t\"unsafe\"\n)\n\nvar _ = binary.LittleEndian\nvar _ = runtime.KeepAlive\nvar _ sync.RWMutex\n",
         pkg = package_name(m),
         unit = m.unit,
         typed_c = typed_prototypes(m, api),
@@ -495,6 +495,9 @@ func rustAnythingCall(name string, args ...any) (json.RawMessage, error) {
 	cArgs := C.CString(string(encoded))
 	defer C.free(unsafe.Pointer(cArgs))
 	answer := C.rust_anything_call(cName, cArgs)
+	if answer == nil {
+		panic("rust-anything: no answer from " + name)
+	}
 	defer C.rust_anything_free(answer)
 	var a rustAnythingAnswer
 	if err := json.Unmarshal([]byte(C.GoString(answer)), &a); err != nil {
@@ -825,7 +828,7 @@ fn typed_go(e: &ExportedFn) -> String {
             );
             let _ = writeln!(
                 body,
-                "\tif status == 2 {{\n\t\tbuf = make([]byte, int(n))\n\t\tstatus = {}\n\t}}",
+                "\tfor status == 2 {{\n\t\tbuf = make([]byte, int(n))\n\t\tstatus = {}\n\t}}",
                 call("buf")
             );
             fail(&mut body);
@@ -1217,7 +1220,7 @@ fn wire_go(e: &ExportedFn, params: &[(String, Ty)], result: Option<&Ty>) -> Stri
     let _ = writeln!(
         body,
         "\tvar cwStack [512]byte\n\tcwOut := cwStack[:]\n\tvar n C.size_t\n\tvar errp *C.char\n\tstatus := {}\n\
-         \tif status == 2 {{\n\t\tcwOut = make([]byte, int(n))\n\t\tstatus = {}\n\t}}",
+         \tfor status == 2 {{\n\t\tcwOut = make([]byte, int(n))\n\t\tstatus = {}\n\t}}",
         call("cwOut"),
         call("cwOut")
     );
```

---

### Incident Patch 3: `4face545` (2026-11-30)
**Commit Message**: fix(fuzz): put cases.jsonl back after an interrupted fuzz round (#1084)

* Restore cases.jsonl after an interrupted fuzz round

* Guard interrupted fuzz recovery writes

Signed-off-by: jay23606 <[REDACTED_EMAIL]>

* Fix fuzz test import formatting

Signed-off-by: jay23606 <[REDACTED_EMAIL]>

* Test interrupted fuzz recovery and child cleanup

Signed-off-by: jay23606 <[REDACTED_EMAIL]>

* test(fuzz): remove the temp repo after the Ctrl-C test, and a changelog entry

---------

Signed-off-by: jay23606 <[REDACTED_EMAIL]>
Co-authored-by: erKam <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +3/-0)
```diff
@@ -2,6 +2,9 @@
 
 ## Unreleased
 
+- An interrupted `fuzz` round (Ctrl-C, a killed process) no longer leaves its cases in
+  `cases.jsonl`: the next `record`, `diff`, `fuzz` or `gate` puts the recording back and says so
+  (#1053, #1084 by @jay23606).
 - Swift `UInt` and `UInt64` parameters and results are bridged as `u64` instead of refused, so
   values above `Int64.max` keep their range in the port (#1085 by @XiaoBinGan, part of #1045).
 - `fuzz --sandbox` (and `sandbox` in the MCP `fuzz` tool) runs the original in every round as
```

**File**: `docs/pitfalls.md` (modified, +6/-0)
```diff
@@ -164,6 +164,12 @@ a front door with `cargo`.
 on every POST, so the second recording run started from the first one's writes. Record servers
 that write files with `--fresh <path>`, and `--pace` when they do work after answering.
 
+**Ctrl-C during `fuzz` left the recording holding one round's cases.** `fuzz` writes each round's
+fresh cases over `cases.jsonl` and puts the recording back in a `Drop`, which a SIGINT or SIGTERM
+skips. A copy of the recording and its two lists now sits in `.rust-anything/fuzz-restore/` for the
+run; `recording::verify`, `diff`, `record`, `fuzz` and `held-out` put it back first and say so. A
+new file a round writes goes in `round_files` (and the copy), or an interrupted run leaves it.
+
 **Mail cases timed out on macOS CI.** Python's `smtplib` looks up the machine's full host name
 for its greeting, and on GitHub's macOS runners that lookup outlasted the 30-second case limit.
 Test apps that send mail pass `local_hostname="localhost"`; an app under test that hangs the same
```

**File**: `src/fuzz.rs` (modified, +167/-10)
```diff
@@ -71,6 +71,10 @@ fn is_zero(n: &usize) -> bool {
 
 const SHOWN: usize = 20;
 
+/// The copy of the round's files, under `.rust-anything/`, and the list of which were present.
+const RESTORE_DIR: &str = "fuzz-restore";
+const RESTORE_LIST: &str = "present.txt";
+
 /// Puts `cases.jsonl` and the timed-out list back as they were, also on an error.
 struct Restore(Vec<(PathBuf, Option<Vec<u8>>)>);
 
@@ -96,6 +100,104 @@ impl Drop for Restore {
     }
 }
 
+/// The files a round writes into and puts back: the recording and the two lists the drivers write.
+fn round_files(crate_dir: &Path) -> Vec<PathBuf> {
+    let work = crate_dir.join(WORK_DIR);
+    vec![
+        crate_dir.join(CASES),
+        work.join(harness::TIMED_OUT),
+        work.join(harness::DROPPED),
+    ]
+}
+
+fn restore_dir(crate_dir: &Path) -> PathBuf {
+    crate_dir.join(WORK_DIR).join(RESTORE_DIR)
+}
+
+/// A copy of the files a round writes, kept in `.rust-anything/fuzz-restore/` while `fuzz` and
+/// `held-out` run. `Restore` puts them back when the run returns, but a run that is killed
+/// (SIGINT, SIGTERM, a CI timeout) runs no `Drop`: the copy stays, and the next command that
+/// reads the recording puts it back ([`put_back_locked`]). The list of present files is written
+/// last, so a copy without one was still being made and the recording was never touched.
+struct RestorePoint(PathBuf);
+
+impl RestorePoint {
+    fn save(crate_dir: &Path) -> Result<Self> {
+        let dir = restore_dir(crate_dir);
+        let _ = std::fs::remove_dir_all(&dir);
+        std::fs::create_dir_all(&dir)?;
+        let mut present = Vec::new();
+        for path in round_files(crate_dir) {
+            if path.is_file() {
+                let name = file_name(&path);
+                std::fs::copy(&path, dir.join(&name))?;
+                present.push(name);
+            }
+        }
+        let list_tmp = dir.join(format!("{RESTORE_LIST}.tmp"));
+        std::fs::write(&list_tmp, present.join("\n"))?;
+        std::fs::rename(list_tmp, dir.join(RESTORE_LIST))?;
+        Ok(Self(dir))
+    }
+}
+
+impl Drop for RestorePoint {
+    fn drop(&mut self) {
+        let _ = std::fs::remove_dir_all(&self.0);
+    }
+}
+
+fn file_name(path: &Path) -> String {
+    path.file_name()
+        .unwrap_or_default()
+        .to_string_lossy()
+        .into_owned()
+}
+
+/// Puts the files of an interrupted round back from its copy, and says so. Caller holds the
+/// recording lock.
+fn put_back_locked(crate_dir: &Path) -> Result<Option<String>> {
+    let dir = restore_dir(crate_dir);
+    if !dir.exists() {
+        return Ok(None);
+    }
+    let Ok(list) = std::fs::read_to_string(dir.join(RESTORE_LIST)) else {
+        // The copy was still being made, so the recording was not touched yet.
+        std::fs::remove_dir_all(&dir)?;
+        return Ok(None);
+    };
+    for path in round_files(crate_dir) {
+        let name = file_name(&path);
+        if list.lines().any(|l| l == name) {
+            std::fs::copy(dir.join(&name), &path)?;
+        } else {
+            match std::fs::remove_file(&path) {
+                Ok(()) => {}
+                Err(e) if e.kind() == std::io::ErrorKind::NotFound => {}
+                Err(e) => return Err(e.into()),
+            }
+        }
+    }
+    std::fs::remove_dir_all(&dir)?;
+    Ok(Some(format!(
+        "restored {CASES} and its lists from the copy an interrupted `fuzz` or `held-out` left in {}",
+        dir.display()
+    )))
+}
+
+/// Puts back what an interrupted `fuzz` or `held-out` left in the recording. Does nothing while
+/// a run holds the recording lock (a live run is not interrupted). Called by every command that
+/// reads the recording before it reads it.
+pub fn recover_interrupted(crate_dir: &Path) -> Result<Option<String>> {
+    if !restore_dir(crate_dir).exists() {
+        return Ok(None);
+    }
+    let Some(_lock) = RecordingLock::try_take(crate_dir)? else {
+        return Ok(None);
+    };
+    put_back_locked(crate_dir)
+}
+
 /// Removes the driver's scratch files (the inputs it was given, what it recorded so far, the
 /// diff it wrote) when dropped, also on an error, so inputs the recording does not hold are not
 /// left in `.rust-anything/`. Each run writes them again, and nothing reads them in between.
@@ -146,6 +248,22 @@ impl RecordingLock {
         file.lock()?;
         Ok(Self(file))
     }
+
+    /// [`RecordingLock::take`] without waiting: `None` when another run holds the lock.
+    fn try_take(crate_dir: &Path) -> Result<Option<Self>> {
+        let work = crate_dir.join(WORK_DIR);
+        std::fs::create_dir_all(&work)?;
+        let file = std::fs::OpenOptions::new()
+            .create(true)
+            .truncate(false)
+            .write(true)
+            .open(work.join("recording.lock"))?;
+        match file.try_lock() {
+            Ok(()) => Ok(Some(Self(file))),
+            Err(std::fs::TryLockError::WouldBlock) => Ok(None),
+            Err(st
```

**File**: `src/harness.rs` (modified, +8/-0)
```diff
@@ -577,6 +577,11 @@ fn refuse_recorded_secrets(cases_path: &Path) -> Result<()> {
 pub fn record(opts: &RecordOptions) -> Result<RecordOutcome> {
     check_count(opts)?;
     let crate_dir = std::path::absolute(opts.crate_dir)?;
+    // Before recording: a copy left by an interrupted `fuzz` must not be put back over the new
+    // recording later.
+    if let Some(msg) = crate::fuzz::recover_interrupted(&crate_dir)? {
+        eprintln!("{msg}");
+    }
     let opts = &RecordOptions {
         crate_dir: &crate_dir,
         ..*opts
@@ -1600,6 +1605,9 @@ fn ignores_key_order(opts: &DiffOptions) -> bool {
 const SHOWN_MISMATCHES: usize = 20;
 
 pub fn diff(opts: &DiffOptions) -> Result<DiffOutcome> {
+    if let Some(msg) = crate::fuzz::recover_interrupted(&std::path::absolute(opts.crate_dir)?)? {
+        eprintln!("{msg}");
+    }
     let mut outcome = diff_full(opts)?;
     outcome.mismatches.truncate(SHOWN_MISMATCHES);
     Ok(outcome)
```

**File**: `src/recording.rs` (modified, +12/-0)
```diff
@@ -414,6 +414,18 @@ fn legacy_marked(crate_dir: &Path) -> bool {
 /// `cases.jsonl` at all; the caller reports "no recorded cases" itself.
 pub fn verify(crate_dir: &Path, m: &Manifest, opts: VerifyOptions) -> Verification {
     let mut v = Verification::default();
+    // A `fuzz` or `held-out` run that was killed left its fresh cases in `cases.jsonl`; put the
+    // recording back before it is read.
+    match crate::fuzz::recover_interrupted(crate_dir) {
+        Ok(Some(msg)) => eprintln!("{msg}"),
+        Ok(None) => {}
+        Err(e) => {
+            v.problems.push(format!(
+                "the recording could not be restored from the copy an interrupted `fuzz` left: {e:#}"
+            ));
+            return v;
+        }
+    }
     let text = match std::fs::read_to_string(crate_dir.join(crate::harness::CASES)) {
         Ok(text) => text,
         // A recording that was made and whose cases are gone is not "nothing recorded": deleting
```

**File**: `tests/fuzz.rs` (modified, +102/-0)
```diff
@@ -5,6 +5,8 @@ mod common;
 
 use std::path::{Path, PathBuf};
 use std::process::Command;
+#[cfg(unix)]
+use std::process::{Child, ExitStatus};
 
 use rust_anything::bridge::{self, Kind};
 use rust_anything::harness::{self, DiffOptions, RecordOptions};
@@ -58,6 +60,45 @@ fn record(dir: &Path, count: usize) -> harness::RecordOutcome {
     .unwrap()
 }
 
+#[cfg(unix)]
+struct ChildGuard(Option<Child>);
+
+#[cfg(unix)]
+impl ChildGuard {
+    fn child(&mut self) -> &mut Child {
+        self.0.as_mut().unwrap()
+    }
+
+    fn wait(mut self) -> std::io::Result<ExitStatus> {
+        let status = self.child().wait();
+        if status.is_ok() {
+            drop(self.0.take());
+        }
+        status
+    }
+}
+
+#[cfg(unix)]
+impl Drop for ChildGuard {
+    fn drop(&mut self) {
+        if let Some(mut child) = self.0.take() {
+            let _ = child.kill();
+            let _ = child.wait();
+        }
+    }
+}
+
+#[cfg(unix)]
+#[test]
+fn child_guard_kills_and_reaps_child_on_drop() {
+    let child = Command::new("sleep").arg("30").spawn().unwrap();
+    let pid = child.id().to_string();
+    drop(ChildGuard(Some(child)));
+
+    let status = Command::new("kill").args(["-0", &pid]).status().unwrap();
+    assert!(!status.success(), "child process {pid} survived guard drop");
+}
+
 fn diff(dir: &Path) -> harness::DiffOutcome {
     harness::diff(&DiffOptions {
         crate_dir: dir,
@@ -659,3 +700,64 @@ fn record_and_fuzz_vary_a_date_inside_a_base64url_json_argument() {
     );
     std::fs::remove_dir_all(&repo).unwrap();
 }
+
+/// Ctrl-C (SIGINT) in the middle of a round: no `Drop` runs, so the round's fresh cases stay in
+/// `cases.jsonl` unless the next command puts the recording back.
+#[cfg(unix)]
+#[test]
+fn ctrl_c_during_fuzz_leaves_the_recording_as_it_was() {
+    use std::time::{Duration, Instant};
+
+    if !common::have("node") {
+        return;
+    }
+    let (repo, dir) = bridged(
+        "fuzzint",
+        "calc.ts",
+        "export function sum3(a: number, b: number, c: number): number {\n  return a + b + c\n}\n",
+        "pub fn sum3(a: f64, b: f64, c: f64) -> Result<f64, String> {\n    Ok(a + b + c)\n}\n",
+    );
+    record(&dir, 2);
+    harness::build(&dir).unwrap();
+    let before = std::fs::read(dir.join(harness::CASES)).unwrap();
+
+    let mut child = ChildGuard(Some(
+        Command::new(CLI)
+            .args(["fuzz", "--time", "600", "--cases", "100", "--seed", "7"])
+            .arg(&dir)
+            .stdout(std::process::Stdio::null())
+            .stderr(std::process::Stdio::null())
+            .spawn()
+            .unwrap(),
+    ));
+    let started = Instant::now();
+    // Wait until a round has written its fresh cases over the recording.
+    while std::fs::read(dir.join(harness::CASES)).unwrap() == before {
+        assert!(
+            child.child().try_wait().unwrap().is_none(),
+            "fuzz ended before a round wrote its cases"
+        );
+        assert!(
+            started.elapsed() < Duration::from_secs(240),
+            "no round wrote its cases"
+        );
+        std::thread::sleep(Duration::from_millis(20));
+    }
+    let status = Command::new("kill")
+        .args(["-INT", &child.child().id().to_string()])
+        .status()
+        .unwrap();
+    assert!(status.success());
+    child.wait().unwrap();
+
+    // The next command that reads the recording puts it back, and says so.
+    let out = Command::new(CLI).arg("diff").arg(&dir).output().unwrap();
+    let stderr = String::from_utf8_lossy(&out.stderr);
+    assert_eq!(
+        std::fs::read(dir.join(harness::CASES)).unwrap(),
+        before,
+        "cases.jsonl was not put back after an interrupted fuzz round: {stderr}"
+    );
+    assert!(stderr.contains("restored"), "{stderr}");
+    std::fs::remove_dir_all(&repo).unwrap();
+}
```

#### Recent Merged Pull Requests:
- **PR #1111** (closed): Add Starwish to the README sponsors (@c-nemo-y)
- **PR #1103** (2026-11-30): feat(go): bridge fixed-size array parameters and results like slices (@Harsh28-raj)
- **PR #1102** (2026-11-30): fix(codegen): make the $object marker escaper linear in nesting depth (@orshih6)
- **PR #1101** (2026-11-30): fix(shadow): build Python shadow enc from DRIVER_PY (@m3lonxd)
- **PR #1100** (2026-11-30): fix(java): follow a call into another unit's helper for the state it reads (@XiaoBinGan)
- **PR #1099** (2026-11-30): fix(pyconv): keep a non-code-unit $utf16 list a plain dict (@ege-arhan)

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

## X. batch): check custom batch Index::run and rank against recording

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/rust-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `43a0e130`: batch): check custom batch Index::run and rank against recording. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- `diff`, `gate`, `enable`, `go` and `library replay` now check custom batch indexes
  (`port::<Fn>Index`) against the crate's recorded cases instead of testing only the per-item
  exports. When a crate defines a custom `<Fn>Index`, `rust-anything` groups the recorded cases by
  the fixed parameters, generates `tests/rust_anything_batch.rs` atomically under a per-crate lock
  (`.rust-anything/batch.lock`), and runs it with `cargo test` to verify `Index::run` (including
  typed recorded errors, Go sentinel errors and `known-diffs.jsonl`) and custom `rank` ordering.
  Valid reports from completed indexes are kept when another index aborts, handwritten tests at
  that path are preserved rather than overwritten, and execution errors report the check failure
  directly instead of pointing at `src/port.rs`.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `43a0e130` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
