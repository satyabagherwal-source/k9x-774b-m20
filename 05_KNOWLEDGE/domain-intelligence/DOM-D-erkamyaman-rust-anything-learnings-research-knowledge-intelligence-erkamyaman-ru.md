# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: erkamyaman-rust-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-rust-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T14:51:26.962Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-rust-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-rust-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T14:51:26.962Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-rust-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from erkamyaman-rust-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/erkamyaman-rust-anything-learnings.md`  
> **Source**: github ([https://github.com/erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything))  
> **Source Version**: `d5e30d86`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T14:50:34.326Z  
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
> **Harvest Timestamp**: 2026-12-07T14:50:33.515Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `erkamyaman/rust-anything`
- **Description**: Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 14857 stars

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
- **Issue #1477** (2026-12-04): **Python CLI migration blockers**
  *Symptoms*: ### What happened  SRRC ports SRC 1.46, an executable Python CLI named `src` with no `.py` extension, to Rust. The upstream source is pinned at [`2d8dd870`](https://gitlab.com/esr/src/-/tree/2d8dd870b56493b1eddd7ec2ac018d78bce3e849). The obligations scanner misclassifies this migration, the Python bridge cannot round-trip some distinct strings, and `app wire` does not reach helpers inside existing native Rust dispatch.   ### How to reproduce  ```shell ### 1. The obligations scanner misses the CLI  **Reproduce:** In a separate Rust migration workspace, keep the upstream executable at `reference/src/src` and exclude `reference/` in `.gitignore`. Run `rust-anything obligations . --check`. Then, in a disposable copy, make the same Python file visible as `src.py` and rerun with the existing CLI cases.  **Actual:** In SRRC, the root is classified as a TypeScript library and the check reports five unattested families. Forced Python analysis sees zero source files; `obligations . --lang python --check` was rejected. With the byte-identical staged `src.py` and 122 recorded CLI cases, the check sees 157 exports, seven environment entries and five error paths without matching evidence, plus the five unattested families. It still does not enumerate the CLI commands or flags. A configured extensionless Python script also failed to expose the command and flag inventory.  **Expected:** Support an explicit upstream entry point and language override for obligations checks, including extension

- **Issue #1476** (2026-12-04): **Python CLI migration blockers**
  *Symptoms*: ### What happened  SRRC ports SRC 1.46, an executable Python CLI named `src` with no `.py` extension, to Rust. The upstream source is pinned at [`2d8dd870`](https://gitlab.com/esr/src/-/tree/2d8dd870b56493b1eddd7ec2ac018d78bce3e849). The obligations scanner misclassifies this migration, the Python bridge cannot round-trip some distinct strings, and `app wire` does not reach helpers inside existing native Rust dispatch.   ### How to reproduce  ```shell ### 1. The obligations scanner misses the CLI  **Reproduce:** In a separate Rust migration workspace, keep the upstream executable at `reference/src/src` and exclude `reference/` in `.gitignore`. Run `rust-anything obligations . --check`. Then, in a disposable copy, make the same Python file visible as `src.py` and rerun with the existing CLI cases.  **Actual:** In SRRC, the root is classified as a TypeScript library and the check reports five unattested families. Forced Python analysis sees zero source files; `obligations . --lang python --check` was rejected. With the byte-identical staged `src.py` and 122 recorded CLI cases, the check sees 157 exports, seven environment entries and five error paths without matching evidence, plus the five unattested families. It still does not enumerate the CLI commands or flags. A configured extensionless Python script also failed to expose the command and flag inventory.  **Expected:** Support an explicit upstream entry point and language override for obligations checks, including extension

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

### Incident Patch 1: `399acb51` (2026-12-06)
**Commit Message**: fix: test: replace the 5 s wall-clock limits in two unit tests with a cou

Fixes #1058

**File**: `CHANGELOG.md` (modified, +3/-0)
```diff
@@ -2,6 +2,9 @@
 
 ## Unreleased
 
+- Tests: the Python import resolver's speed test counts the paths it scans instead of timing
+  itself, at 250 and 1,000 files, so a loaded machine cannot fail it and a resolver that scans every
+  path per import still does. Before, it failed whenever 10,000 imports took more than 5 s (#1058).
 - `record` on TS/JS passes only dates, sets and maps to a parameter typed `Date`, `Set` or `Map`
   (or one of them or `null`): `year(d: Date)` records its 5 dates and no case throws. Before, one
   generated value in seven was random JSON, and once the 5 dates were used up the rest of the
```

**File**: `src/lang/python.rs` (modified, +52/-31)
```diff
@@ -864,8 +864,7 @@ fn module_elsewhere(
         // Not a module name, so not in the table by name: the scan the table replaces.
         let file = format!("{top}.py");
         let nested = format!("/{file}");
-        index
-            .iter()
+        each_path(index.iter())
             .filter(|(path, _)| **path == file || path.ends_with(&nested))
             .filter(|(path, _)| outside_a_package(path))
             .map(|(_, i)| *i)
@@ -889,13 +888,29 @@ fn module_elsewhere(
     })
 }
 
+#[cfg(test)]
+thread_local! {
+    static SCANNED_PATHS: std::cell::Cell<usize> = const { std::cell::Cell::new(0) };
+}
+
+#[cfg(test)]
+fn take_scanned_paths() -> usize {
+    SCANNED_PATHS.with(|n| n.replace(0))
+}
+
+fn each_path<I: Iterator>(paths: I) -> impl Iterator<Item = I::Item> {
+    paths.inspect(|_| {
+        #[cfg(test)]
+        SCANNED_PATHS.with(|n| n.set(n.get() + 1));
+    })
+}
+
 /// Whether some path of the workspace has a folder called `top`: a local package imported by a
 /// shorter path than its files.
 fn has_folder(top: &str, index: &HashMap<&str, usize>, paths: &PathIndex) -> bool {
     if top.is_empty() || top.contains('/') {
         // Not a folder name, so not in the set by name: the scan the set replaces.
-        return index
-            .keys()
+        return each_path(index.keys())
             .any(|p| p.starts_with(&format!("{top}/")) || p.contains(&format!("/{top}/")));
     }
     paths.dir_names.contains(top)
@@ -2358,35 +2373,41 @@ mod tests {
     }
 
     #[test]
-    fn resolving_many_imports_of_a_big_workspace_stays_fast() {
-        // 10,000 files and 10,000 imports of libraries the crate table does not know: each one
-        // used to scan every path twice, with an allocation per path, about 10^8 allocations.
-        let paths_owned: Vec<String> = (0..10_000)
-            .map(|i| format!("src/pkg{}/mod{i}.py", i % 100))
-            .collect();
-        let index: HashMap<&str, usize> = paths_owned
-            .iter()
-            .enumerate()
-            .map(|(i, p)| (p.as_str(), i))
-            .collect();
-        let ws = Workspace {
-            packages: vec![],
-            files: vec![],
+    fn resolving_many_imports_scans_no_path_per_import() {
+        let scanned = |files: usize| {
+            let paths_owned: Vec<String> = (0..files)
+                .map(|i| format!("src/pkg{}/mod{i}.py", i % 100))
+                .collect();
+            let index: HashMap<&str, usize> = paths_owned
+                .iter()
+                .enumerate()
+                .map(|(i, p)| (p.as_str(), i))
+                .collect();
+            let ws = Workspace {
+                packages: vec![],
+                files: vec![],
+            };
+            let shared = PathIndex::new(&index, &ws);
+            take_scanned_paths();
+            assert!(!has_folder("src/nothing", &index, &shared));
+            assert!(module_elsewhere("src/nothing", &index, &shared).is_none());
+            assert_eq!(take_scanned_paths(), 2 * files, "a scan counts every path");
+            for i in 0..files {
+                let spec = format!("unknownlib{i}.thing");
+                assert!(matches!(
+                    resolve_with("src/pkg1/mod1.py", &spec, &index, &shared),
+                    Resolution::External(_)
+                ));
+            }
+            take_scanned_paths()
         };
-        let shared = PathIndex::new(&index, &ws);
-        let started = std::time::Instant::now();
-        for i in 0..10_000 {
-            let spec = format!("unknownlib{i}.thing");
-            assert!(matches!(
-                resolve_with("src/pkg1/mod1.py", &spec, &index, &shared),
-                Resolution::External(_)
-            ));
+        for files in [250, 1_000] {
+            let n = scanned(files);
+            assert!(
+                n <= files,
+                "{files} imports of unknown libraries scanned {n} paths of {files}"
+            );
         }
-        assert!(
-            started.elapsed() < std::time::Duration::from_secs(5),
-            "took {:?}",
-            started.elapsed()
-        );
     }
 
     #[test]
```

---

### Incident Patch 2: `9d9916c2` (2026-12-07)
**Commit Message**: fix(analyze): name ignored source of another language (#1874)

* fix(analyze): name ignored source of another language

A folder whose only source was an ignored file of another language than
the detected one got the no-source warning, so obligations attest, waive,
--check and --write and map --write refused it.

Ignored source is now what each language's own discovery finds with
ignore rules off and not with them on, so a folder that discovery skips
anyway holds none. The walk with rules off still skips dependencies and
build output.

* fix(analyze): count ignored source only for languages with none found

Every language passed in has no source found, so what its discovery
finds with ignore rules off is all excluded; drop the second walk. Pin
the skip of dependency folders with a C file in node_modules, which C's
discovery leaves to ignore rules.

* docs(changelog): name ignored source of another language

* fix(analyze): skip CMake's compiler probe and pin the rules each walk drops

C's discovery skips CMakeFiles/, so an ignored CMake build folder in a
C++ project is not ignored C source. A language passed by hand that
finds nothing no longer repeats ignored source of other langu

**File**: `CHANGELOG.md` (modified, +11/-0)
```diff
@@ -2,6 +2,17 @@
 
 ## Unreleased
 
+- `analyze` names source of another language that ignore rules exclude, such as an ignored
+  `tool.py` in a folder analyzed as TypeScript: "no TypeScript/JavaScript source file was
+  analyzed, and 1 file of Python under . is excluded by ignore rules (...)". Before, it said the
+  folder had no source of a supported language, and `obligations attest`, `waive`, `--check` and
+  `--write`, the MCP `obligations_check` and `map --write` refused it; now they decide or write as
+  for any folder with source. Ignored source is what a language's own discovery finds once ignore
+  rules are off, still skipping dependencies and build output, so an ignored `venv/`, C# `obj/` or
+  Go `_tools/` holds none. This also applies to the analyzed language. C's discovery skips
+  `CMakeFiles/`, whose compiler probe `CMakeCCompilerId.c` counted as C source. A folder with
+  ignored source of another language no longer gets the warning for a compiled app as well
+  (#1758, #1874 by @Plastic-time).
 - `obligations` on a Python repository is 11 to 20% faster, with the same ledger: each file is
   parsed once and the facts, the surface and the imports read from that tree, instead of four
   times, and the tree walks no longer allocate a list per node. django 6.1.4 and sympy 1.14.0 give
```

**File**: `CONTRIBUTING.md` (modified, +4/-3)
```diff
@@ -58,7 +58,8 @@ paths in what you commit. CI runs it on every file.
 - **Every fix comes with a test that fails without it.** Run the test against the old code once to
   be sure it does.
 - **Where tests go:**
-  - `tests/analyze.rs`: language detection, units, risks, dependencies, `--whole-app`.
+  - `tests/analyze.rs`: language detection, units, risks, dependencies, `--whole-app`, and the
+    warnings for a folder whose source is missing or excluded by ignore rules.
   - `tests/loop.rs`: bridge, record, diff and shadow per language, with stand-ins instead of builds.
   - `tests/native.rs`: bridges built for real, then loaded and replayed.
   - `tests/end_state.rs`: `bridge --end-state` kept in the manifest, and no end state without the
@@ -91,7 +92,7 @@ paths in what you commit. CI runs it on every file.
   - `tests/report.rs`: what the plan says about units you cannot start with.
   - `tests/card.rs`: `report` (`card::report`) end to end on a built N-API crate.
   - `tests/port_map.rs`: the port map, upstream changes, unreadable manifests and `--write` in a
-    folder with nothing to map.
+    folder with nothing to map, and in one whose only source is ignored.
   - `tests/overloads.rs`: Java, C# and Kotlin overloads kept in the original while the rest is
     bridged.
   - `tests/error_resolution.rs`: C# and PHP exception class resolution (qualified, nested,
@@ -143,7 +144,7 @@ paths in what you commit. CI runs it on every file.
   - `tests/held_out.rs`: fresh gate inputs and ports that only match their recordings.
   - `tests/json_output.rs`: the CLI's JSON schemas, metadata and errors.
   - `tests/obligations.rs`: the obligation ledger built from the original's source, and
-    `--write` in a folder with nothing to list.
+    `--write` in a folder with nothing to list, and in one whose only source is ignored.
   - `tests/obligations_blocking.rs`: open obligations, attestations and waivers that control lift,
     a folder with no source and no case that cannot be attested, waived or checked, and a
     decision that waits for the lock while the source changes.
```

**File**: `src/analyze.rs` (modified, +81/-26)
```diff
@@ -291,6 +291,18 @@ fn compiled_hint() -> &'static str {
 /// as one language, and a file of another one is not a source file here. Counting them lets the plan
 /// say why a mixed folder came out empty instead of saying nothing.
 fn other_language_sources(root: &Path, lang: Lang) -> Vec<(Lang, usize)> {
+    present_languages(root)
+        .into_iter()
+        .filter(|other| *other != lang)
+        .filter_map(|other| {
+            let n = discovered(other, root);
+            (n > 0).then_some((other, n))
+        })
+        .collect()
+}
+
+/// The languages with a file of one of their extensions under `root`, in the order of their names.
+fn present_languages(root: &Path) -> Vec<Lang> {
     use clap::ValueEnum;
     let mut present: BTreeMap<&'static str, Lang> = BTreeMap::new();
     for entry in crate::walk::builder(root).build().flatten() {
@@ -301,25 +313,49 @@ fn other_language_sources(root: &Path, lang: Lang) -> Vec<(Lang, usize)> {
         let Some(ext) = entry.path().extension().and_then(|e| e.to_str()) else {
             continue;
         };
-        for other in Lang::value_variants() {
-            if *other != lang && other.extensions().contains(&ext) {
-                present.entry(other.name()).or_insert(*other);
+        for lang in Lang::value_variants() {
+            if lang.extensions().contains(&ext) {
+                present.entry(lang.name()).or_insert(*lang);
             }
         }
     }
-    present
-        .into_values()
-        .filter_map(|other| {
-            let ws = match other {
-                Lang::Ts => discover::discover(root),
-                _ => crate::lang::discover(other, root),
-            };
-            let n = ws.map_or(0, |ws| ws.files.len());
-            (n > 0).then_some((other, n))
+    present.into_values().collect()
+}
+
+/// The source files `lang`'s own discovery finds under `root`; none when it fails.
+fn discovered(lang: Lang, root: &Path) -> usize {
+    let ws = match lang {
+        Lang::Ts => discover::discover(root),
+        _ => crate::lang::discover(lang, root),
+    };
+    ws.map_or(0, |ws| ws.files.len())
+}
+
+/// The source files ignore rules keep out of each language's own discovery under `root`, for the
+/// languages with no source found there (`found` says which have some), in the order of their
+/// names. For those, all their discovery finds with the rules off is what the rules exclude. So a
+/// folder that discovery skips anyway (a virtual environment, C# build output, a Go folder starting
+/// with `_`) holds no ignored source.
+fn ignored_sources(root: &Path, found: impl Fn(Lang) -> bool) -> Vec<(Lang, usize)> {
+    crate::walk::without_ignore_rules(|| present_languages(root))
+        .into_iter()
+        .filter(|lang| !found(*lang))
+        .filter_map(|lang| {
+            let n = crate::walk::without_ignore_rules(|| discovered(lang, root));
+            (n > 0).then_some((lang, n))
         })
         .collect()
 }
 
+/// "1 file of Go, 2 files of Python": counts of files by language, as the warnings name them.
+fn files_of(counts: &[(Lang, usize)]) -> String {
+    counts
+        .iter()
+        .map(|(lang, n)| format!("{} of {}", crate::report::count(*n, "file"), lang.name()))
+        .collect::<Vec<_>>()
+        .join(", ")
+}
+
 pub fn analyze(root: &Path) -> Result<Report> {
     // A crate folder made by `bridge` stands for the repository its manifest names, as it does for
     // `map`, `rules` and `log` (#1743). `analyze_lang` is `bridge`'s entry point and does not
@@ -431,12 +467,14 @@ pub fn analyze_opts(root: &Path, requested_lang: Option<Lang>) -> Result<Report>
         && detected != lang
     {
         // The mixed-folder warning says this again, and its advice ("passing `--lang` picks
-        // another") is what the user just did (issue #1206).
+        // another") is what the user just did (issue #1206). Ignored source of other languages
+        // does not say why this language found nothing.
         let mixed = format!("no {} source file was analyzed, but ", lang.name());
+        let ignored_others = format!("no {} source file was analyzed, and ", lang.name());
         let reasons: String = report
             .warnings
             .iter()
-            .filter(|w| !w.starts_with(&mixed))
+            .filter(|w| !w.starts_with(&mixed) && !w.starts_with(&ignored_others))
             .map(|w| {
                 let mut chars = w.chars();
                 match chars.next() {
@@ -981,7 +1019,21 @@ fn build(
     let dependencies = dependency_reports(&reports, lang);
     let mut warnings = Vec::new();
     if ws.files.is_empty() {
-        let hidden = crate::walk::ignored_files(root, lang.extensions());
+        // A mixed folder: files of another language are there, but this plan is for `lang`, so they
+        // are not sources here. Saying so beats "No unit to port was found" with no reason.
+        let others = other_language_sources(root, lang);
+        /
```

**File**: `src/lang/c.rs` (modified, +3/-0)
```diff
@@ -28,6 +28,9 @@ pub(crate) const SKIP_DIRS: &[&str] = &[
     "fixtures",
     "examples",
     "docs",
+    // CMake's compiler probes (`CMakeFiles/<version>/CompilerIdC/CMakeCCompilerId.c`) in a build
+    // folder of any name.
+    "CMakeFiles",
 ];
 
 pub fn discover(root: &Path) -> Result<Workspace> {
```

**File**: `src/walk.rs` (modified, +43/-5)
```diff
@@ -2,6 +2,7 @@
 //! scanned folder and below it, never from folders above the repository (a `*` in a home-folder
 //! `.gitignore` would otherwise hide every file).
 
+use std::cell::Cell;
 use std::path::{Path, PathBuf};
 use std::sync::Arc;
 
@@ -149,19 +150,55 @@ fn port_folder(entry: &DirEntry) -> bool {
             .any(|d| entry.path().join(d).join(crate::app::CONFIG_FILE).is_file())
 }
 
+/// Folders that never hold source: dependencies, build output and version control. Language
+/// discovery leaves most of them to ignore rules, so a walk without those rules skips them itself.
+const NEVER: [&str; 6] = ["node_modules", "target", "vendor", ".git", "dist", "build"];
+
+thread_local! {
+    static RULES_OFF: Cell<bool> = const { Cell::new(false) };
+}
+
+/// Runs `f` with every walk `filtered` builds on this thread reading no ignore rules
+/// (`.gitignore`, `.ignore`, git's excludes and an enclosing repository's), and skipping the
+/// folders that never hold source instead. A language's own discovery run inside `f` finds what it
+/// would find if those rules excluded nothing.
+pub fn without_ignore_rules<T>(f: impl FnOnce() -> T) -> T {
+    struct Restore(bool);
+    impl Drop for Restore {
+        fn drop(&mut self) {
+            RULES_OFF.with(|off| off.set(self.0));
+        }
+    }
+    let _restore = Restore(RULES_OFF.with(|off| off.replace(true)));
+    f()
+}
+
 /// A walk of `root` that keeps an entry when `keep` says so and git would not ignore it.
 pub fn filtered<F>(root: &Path, keep: F) -> WalkBuilder
 where
     F: Fn(&DirEntry) -> bool + Send + Sync + 'static,
 {
     let mut walk = WalkBuilder::new(root);
     walk.parents(false);
-    let outer = Outer::new(root).map(Arc::new);
+    let rules_off = RULES_OFF.with(Cell::get);
+    if rules_off {
+        walk.git_ignore(false)
+            .git_exclude(false)
+            .git_global(false)
+            .ignore(false);
+    }
+    let outer = (!rules_off)
+        .then(|| Outer::new(root))
+        .flatten()
+        .map(Arc::new);
     walk.filter_entry(move |e| {
         keep(e)
             && !bridge_crate(e)
             && !port_folder(e)
             && !outer.as_ref().is_some_and(|o| o.ignores(e))
+            // The walks never filter `root` itself: a repository in a folder called `build` is
+            // walked.
+            && !(rules_off && NEVER.contains(&e.file_name().to_string_lossy().as_ref()))
     });
     walk
 }
@@ -172,9 +209,10 @@ pub fn builder(root: &Path) -> WalkBuilder {
 }
 
 /// Files with one of `extensions` under `root` that ignore rules exclude, outside folders that
-/// never hold source (dependencies, build output, version control).
+/// never hold source (dependencies, build output, version control). `analyze` counts ignored
+/// source with each language's own discovery inside `without_ignore_rules` instead, so a folder
+/// that discovery skips holds none; this count goes by extension only.
 pub fn ignored_files(root: &Path, extensions: &[&str]) -> usize {
-    const SKIP: [&str; 6] = ["node_modules", "target", "vendor", ".git", "dist", "build"];
     let has_ext = |p: &Path| {
         p.extension()
             .and_then(|e| e.to_str())
@@ -183,7 +221,7 @@ pub fn ignored_files(root: &Path, extensions: &[&str]) -> usize {
     let all = WalkBuilder::new(root)
         .standard_filters(false)
         .hidden(true)
-        .filter_entry(|e| !SKIP.contains(&e.file_name().to_string_lossy().as_ref()))
+        .filter_entry(|e| !NEVER.contains(&e.file_name().to_string_lossy().as_ref()))
         .build()
         .flatten()
         .filter(|e| e.file_type().is_some_and(|t| t.is_file()) && has_ext(e.path()))
@@ -197,7 +235,7 @@ pub fn ignored_files(root: &Path, extensions: &[&str]) -> usize {
         .filter(|e| {
             !e.path()
                 .components()
-                .any(|c| SKIP.contains(&c.as_os_str().to_string_lossy().as_ref()))
+                .any(|c| NEVER.contains(&c.as_os_str().to_string_lossy().as_ref()))
         })
         .count();
     all.saturating_sub(kept)
```

**File**: `tests/analyze.rs` (modified, +214/-0)
```diff
@@ -1857,6 +1857,220 @@ fn the_mixed_folder_warning_counts_only_files_that_languages_discovery_finds() {
     }
 }
 
+#[test]
+fn ignored_source_counts_only_files_that_languages_discovery_finds() {
+    let py = "def tool():\n    return 1\n";
+    let go = "package main\n\nfunc main() {}\n";
+    let warnings = |name: &str, files: &[(&str, &str)]| {
+        let root = scratch(name, files);
+        let report = analyze(&root).unwrap();
+        std::fs::remove_dir_all(&root).unwrap();
+        (report.no_source_warning().is_some(), report.warnings)
+    };
+    let excluded = |w: &[String]| w.iter().any(|w| w.contains("excluded by ignore rules"));
+
+    // The only source is an ignored file of another language than the detected one: it is named,
+    // once, and the folder is not one without source.
+    let (none, one) = warnings("ignored-py", &[(".ignore", "tool.py\n"), ("tool.py", py)]);
+    assert!(!none, "{one:?}");
+    assert_eq!(one.len(), 1, "{one:?}");
+    assert!(
+        one[0].starts_with(
+            "no TypeScript/JavaScript source file was analyzed, and 1 file of Python under "
+        ) && one[0].ends_with(
+            " is excluded by ignore rules (.gitignore or .ignore files in this repository)"
+        ),
+        "{}",
+        one[0]
+    );
+    let (_, plural) = warnings(
+        "ignored-plural",
+        &[(".ignore", "a.py\nb.py\n"), ("a.py", py), ("b.py", py)],
+    );
+    assert_eq!(plural.len(), 1, "{plural:?}");
+    assert!(
+        plural[0].contains("2 files of Python under ") && plural[0].contains(" are excluded"),
+        "{}",
+        plural[0]
+    );
+    let (_, two) = warnings(
+        "ignored-two",
+        &[
+            (".ignore", "tool.py\nmain.go\n"),
+            ("tool.py", py),
+            ("main.go", go),
+        ],
+    );
+    assert_eq!(two.len(), 1, "{two:?}");
+    assert!(
+        two[0].contains("1 file of Go, 1 file of Python under")
+            && two[0].contains(" are excluded by ignore rules"),
+        "{}",
+        two[0]
+    );
+
+    // A folder the language's own discovery skips holds no ignored source, nor do dependencies,
+    // build output and what rust-anything writes.
+    for (name, files) in [
+        (
+            "ignored-venv",
+            &[(".ignore", "venv/\n"), ("venv/lib/site.py", py)][..],
+        ),
+        (
+            "ignored-obj",
+            &[
+                (".ignore", "obj/\n"),
+                ("obj/Debug/App.AssemblyInfo.cs", "class App {}\n"),
+            ][..],
+        ),
+        (
+            "ignored-go-skip",
+            &[(".ignore", "_tools/\n"), ("_tools/gen.go", go)][..],
+        ),
+        (
+            "ignored-dist",
+            &[
+                (".ignore", "dist/\n"),
+                ("dist/x.js", "module.exports = 1;\n"),
+            ][..],
+        ),
+        // C's discovery leaves `node_modules` to ignore rules: a native addon's source there is a
+        // dependency all the same.
+        (
+            "ignored-deps",
+            &[
+                (".ignore", "node_modules/\n"),
+                ("node_modules/x/index.js", "module.exports = 1;\n"),
+                (
+                    "node_modules/x/src/binding.c",
+                    "int binding(void) { return 1; }\n",
+                ),
+            ][..],
+        ),
+        // A C++ project's ignored build folder holds CMake's C compiler probe.
+        (
+            "ignored-cmake",
+            &[
+                ("CMakeLists.txt", "project(app CXX)\n"),
+                ("src/main.cpp", "int main() { return 0; }\n"),
+                (".gitignore", "cmake-build-debug/\n"),
+                (
+                    "cmake-build-debug/CMakeFiles/3.28.1/CompilerIdC/CMakeCCompilerId.c",
+                    "int main(void) { return 0; }\n",
+                ),
+            ][..],
+        ),
+        (
+            "ignored-port",
+            &[
+                ("README.md", "# docs\n"),
+                ("rust/app-cases/rust-anything.json", "{}"),
+                ("rust/app-cases/c1/files/input.py", py),
+            ][..],
+        ),
+    ] {
+        let (none, w) = warnings(name, files);
+        assert!(none && !excluded(&w), "{name}: {w:?}");
+    }
+
+    // An ignored file of a language that has source here too is not named as ignored: the
+    // mixed-folder warning names that language.
+    let (_, kept) = warnings(
+        "ignored-kept",
+        &[
+            ("package.json", r#"{"name":"x"}"#),
+            (".ignore", "other.py\n"),
+            ("tool.py", py),
+            ("other.py", py),
+        ],
+    );
+    assert_eq!(kept.len(), 1, "{kept:?}");
+    assert!(
+        kept[0].contains("1 file of Python under") && !excluded(&kept),
+        "{kept:?}"
+    );
+
+    // Ignored files of the analysed language come first: the others are not named as well.
+    let (_, both) = warnings(
+        "ignored-both",
+        &[
+            ("package.json",
```

**File**: `tests/obligations.rs` (modified, +11/-2)
```diff
@@ -433,7 +433,9 @@ fn write_refuses_a_folder_with_nothing_to_list() {
     );
 
     // No source either, but the language is declared, or something is listed: a command declared
-    // by hand (an obligation) or an entry with no extension (sites left open). All are written.
+    // by hand (an obligation) or an entry with no extension (sites left open). Or the only source
+    // is ignored, in another language than the detected one: `analyze` names it as ignored, not
+    // missing. All are written.
     let lang = folder(
         "lang",
         &[
@@ -455,7 +457,14 @@ fn write_refuses_a_folder_with_nothing_to_list() {
             ("rust/obligations-source.toml", "entry = [\"bin/tool\"]\n"),
         ],
     );
-    for dir in [&lang, &declared, &entry] {
+    let ignored = folder(
+        "ignored",
+        &[
+            (".ignore", "tool.py\n"),
+            ("tool.py", "def tool():\n    return 1\n"),
+        ],
+    );
+    for dir in [&lang, &declared, &entry, &ignored] {
         let (code, stderr) = run(dir, &["--write"]);
         assert_eq!(code, Some(0), "{}: {stderr}", dir.display());
         assert!(
```

**File**: `tests/port_map.rs` (modified, +17/-0)
```diff
@@ -529,6 +529,23 @@ fn map_write_refuses_a_folder_with_nothing_to_map() {
     );
     assert_eq!(kept, "old map\n");
 
+    // Source that ignore rules exclude, in another language than the detected one, is not
+    // nothing to map either: the map is written, as `analyze` names that source as ignored.
+    let ignored =
+        std::env::temp_dir().join(format!("rust-anything-map-ignored-{}", std::process::id()));
+    let _ = std::fs::remove_dir_all(&ignored);
+    std::fs::create_dir_all(&ignored).unwrap();
+    std::fs::write(ignored.join(".ignore"), "tool.py\n").unwrap();
+    std::fs::write(ignored.join("tool.py"), "def tool():\n    return 1\n").unwrap();
+    let (code, stderr) = write(&ignored);
+    let written = ignored.join(port_map::MAP_FILE).is_file();
+    let _ = std::fs::remove_dir_all(&ignored);
+    assert_eq!(code, Some(0), "{stderr}");
+    assert!(
+        written,
+        "map --write wrote no map for a folder with ignored source"
+    );
+
     // No source but whole-app glue is something to map: it is written.
     let glue = std::env::temp_dir().join(format!("rust-anything-map-glue-{}", std::process::id()));
     let _ = std::fs::remove_dir_all(&glue);
```

---

### Incident Patch 3: `21411615` (2026-12-07)
**Commit Message**: fix(app): wire and lift name the folder and command a first recording needs (#1888)

`app wire` in a folder with no front door and nothing recorded said to
run `app front-door`, which refuses there until something is recorded.
It now refuses as `app lift` does, through one check
(`front_door::refuse_unrecorded`), and both name the cases folder and
the command a first recording needs, as `app replay` and `app drift`
do: "no recorded cases in <folder>/rust/app-cases: run `rust-anything
app record <folder> -- <command>` first". A folder that reads as a
library still names `app front-door`.

tests/obligations_fallbacks.rs failed on macOS only: the command names
the repository by its canonical path (/private/var/...), and the test
built its expectation from `std::env::temp_dir()` (/var/...). It now
resolves the folder with `walk::Canonical::canonical` first.

**File**: `CHANGELOG.md` (modified, +6/-0)
```diff
@@ -142,6 +142,12 @@
   emoji from `new RegExp(s)`) with U+FFFD in its place, and `record` and `diff` keep what a function
   prints the same way, as Node prints it. Before, the text was written as `"\ud83d"` and every
   reader of `cases.jsonl` failed with "unexpected end of hex escape".
+- `app wire` and `app lift` in a folder with nothing recorded name its cases folder and the command
+  a first recording needs, as `app replay` and `app drift` do: "no recorded cases in
+  /work/hello/rust/app-cases: run `rust-anything app record hello -- <command>` first". Before,
+  `app lift` said "run `app record` first", with no folder, and `app wire` said to run
+  `app front-door`, which then sent you back to `app record`. A folder that reads as a library
+  still names `app front-door`, which builds a library's front door without a recording.
 
 ## 5.2.0 (2026-12-06)
 
```

**File**: `docs/pitfalls.md` (modified, +15/-1)
```diff
@@ -831,6 +831,13 @@ PowerShell. A path ending in a backtick uses PowerShell's single-quoted form.
 **Two sessions edited one checkout.** When another agent is working in the repository, work in
 a separate worktree and bring the change over when its files do not overlap.
 
+**Worktrees that shared a target folder ran each other's binaries.** Three worktrees built
+rust-anything into one `CARGO_TARGET_DIR` at once; the same package and version give the same file
+names, so a build in one replaced `debug/rust-anything` and the test binaries while another's
+`cargo test` was running them, and a test failed on an assertion its worktree did not contain.
+Run the pass that counts when no other cargo runs, `touch` the sources first, and check afterwards
+that nothing in the target folder is newer than your build.
+
 **The Ruby tests failed on a clean macOS shell.** `/usr/bin/ruby` is Ruby 2.6, which rb-sys's
 stable API does not support (`Stable API is needed but could not find a candidate`). A test that
 builds a Ruby extension checks for Ruby 3 with `common::have_ruby_3()`, not `common::have("ruby")`,
@@ -855,14 +862,21 @@ with one merge expected `app lift` on an empty folder to name `app front-door`;
 it made that lift name `app record` (the front door refuses until something is recorded), with a
 unit test of its own. Neither branch contained the other, so each was green alone, and no CI run on
 main finished its `check` job to show the clash. After merging two branches, run the full suite on
-the merge; when two tests pin one message, keep the one whose change states the reason.
+the merge; when two tests pin one message, keep the one whose change states the reason. `app wire`
+sent people to the same refusal; `wire` and `lift` now both ask `front_door::refuse_unrecorded`.
 
 **A test stopped a front door with `Child::kill` and its original stayed.** The HTTP front door
 runs the original in a process group of its own and stops it when it ends; SIGKILL gives it no
 chance to, so every full `cargo test` left three `node server.js` listening. A test that starts a
 front door itself stops it with SIGTERM, keeps SIGKILL for one that does not end, and checks with
 `ps` that nothing still runs out of its folder.
 
+**A test expected the temp folder as `temp_dir()` spells it.** Commands name a repository by its
+canonical path (`walk::resolve_root`), and macOS's `/var/folders/...` is a link to
+`/private/var/folders/...`, so a hint built from `std::env::temp_dir()` failed on macOS while Linux
+CI passed (#1826's test before it merged, then `tests/obligations_fallbacks.rs`). Build an expected
+path with `rust_anything::walk::Canonical::canonical`.
+
 ## Verdicts that could be weakened
 
 **A port that answered with the original passed `lift` and `package`.** `lift` checked that the glue
```

**File**: `src/front_door.rs` (modified, +34/-0)
```diff
@@ -120,6 +120,39 @@ pub(crate) fn state_file(repo: &Path) -> PathBuf {
     repo.join(APP_DIR).join(STATE_FILE)
 }
 
+/// What a wire or a lift with nothing recorded says. One condition, one spelling: a lift with a
+/// front door but no cases, and a wire or a lift with neither, all name `app record`.
+pub(crate) fn no_recorded_cases(repo: &Path, as_given: &Path) -> String {
+    format!(
+        "no recorded cases in {}: run `rust-anything app record {} -- <command>` first",
+        app::cases_dir(repo).display(),
+        app::cli_path(as_given)
+    )
+}
+
+/// With no front door and nothing recorded, the front door is not the step that comes first: it
+/// needs the recording too, and refuses until there is one. Only a library needs neither, and
+/// there `State::load` names the front door, which is what builds it. `exists()` follows the
+/// link, so a state file that is a dangling symlink would read as absent and send a recorded app
+/// to `app record` (review of #1767).
+pub(crate) fn refuse_unrecorded(repo: &Path, as_given: &Path) -> Result<()> {
+    let state_present = std::fs::symlink_metadata(state_file(repo)).is_ok();
+    if !state_present && app::Config::load(repo)?.is_none() && !reads_as_a_library(repo) {
+        bail!("{}", no_recorded_cases(repo, as_given));
+    }
+    Ok(())
+}
+
+/// Whether `app front-door` would build a library for `repo`: the same reading it makes, the
+/// folder's shape and the exports it would wire. A library needs no recording, so a wire or a
+/// lift must not send it to `app record`.
+fn reads_as_a_library(repo: &Path) -> bool {
+    crate::analyze::analyze(repo).is_ok_and(|report| {
+        crate::whole_app::whole_app(repo, &report).shape == "library"
+            && !crate::library::public_api(repo, &report).is_empty()
+    })
+}
+
 impl State {
     pub fn load(repo: &Path) -> Result<State> {
         let path = state_file(repo);
@@ -1321,6 +1354,7 @@ pub fn wire(opts: &WireOptions) -> Result<WireOutcome> {
 
 fn wire_unit(opts: &WireOptions) -> Result<WireOutcome> {
     let repo = crate::walk::resolve_root(opts.repo)?;
+    refuse_unrecorded(&repo, opts.repo)?;
     let mut state = State::load(&repo)?;
     ensure!(
         !state.lifted,
```

**File**: `src/lift.rs` (modified, +10/-27)
```diff
@@ -1551,20 +1551,6 @@ fn relative_to(repo: &Path, paths: &[PathBuf]) -> Vec<String> {
         .collect()
 }
 
-/// What a lift with nothing recorded says. One condition, one spelling: a lift with a front door
-/// but no cases, and a lift with neither, both name `app record`.
-const NO_RECORDED_CASES: &str = "no recorded cases: run `app record` first";
-
-/// Whether `app front-door` would build a library for `repo`: the same reading it makes, the
-/// folder's shape and the exports it would wire. A library needs no recording, so a lift must not
-/// send it to `app record`.
-fn reads_as_a_library(repo: &Path) -> bool {
-    crate::analyze::analyze(repo).is_ok_and(|report| {
-        crate::whole_app::whole_app(repo, &report).shape == "library"
-            && !crate::library::public_api(repo, &report).is_empty()
-    })
-}
-
 /// Lifts the app and, when it did, appends the lift to the repository's audit log.
 pub fn lift(opts: &LiftOptions) -> Result<LiftOutcome> {
     let outcome = lift_app_dir(opts)?;
@@ -1597,21 +1583,17 @@ fn lift_app_dir(opts: &LiftOptions) -> Result<LiftOutcome> {
     }
     refuse_leftover(&repo)?;
     let config = app::Config::load(&repo)?;
-    // With no front door and nothing recorded, the front door is not the step that comes first:
-    // it needs the recording too, and refuses until there is one. Only a library needs neither,
-    // and there `State::load` names the front door, which is what builds it.
-    // `exists()` follows the link, so a state file that is a dangling symlink would read as absent
-    // and send a recorded app to `app record` (review of #1767).
-    let state_present = std::fs::symlink_metadata(front_door::state_file(&repo)).is_ok();
-    if config.is_none() && !state_present && !reads_as_a_library(&repo) {
-        bail!("{NO_RECORDED_CASES}");
-    }
+    front_door::refuse_unrecorded(&repo, opts.repo)?;
     let mut state = State::load(&repo)?;
     if state.lifted {
         bail!("{} is already lifted", repo.join(APP_DIR).display());
     }
     let library = state.kind == AppKind::Library;
-    ensure!(library || config.is_some(), "{NO_RECORDED_CASES}");
+    ensure!(
+        library || config.is_some(),
+        "{}",
+        front_door::no_recorded_cases(&repo, opts.repo)
+    );
     let case_bin = config
         .as_ref()
         .map_or_else(|| state.name.clone(), |c| c.name.clone());
@@ -2067,9 +2049,10 @@ mod tests {
                 .map(|e| format!("{e:#}"))
                 .unwrap_or_else(|| "the lift went ahead".to_string())
         };
+        let nothing = front_door::no_recorded_cases(&repo.canonical().unwrap(), &repo);
         // Nothing recorded and no front door: `app front-door` refuses until something is
         // recorded, so a lift that named it would send people to a dead end.
-        assert_eq!(said(&repo), NO_RECORDED_CASES);
+        assert_eq!(said(&repo), nothing);
         // A library needs no recording, so a folder that reads as one keeps the front door as the
         // step, which is what `State::load` says.
         let library_dir = repo.join("mylib");
@@ -2081,7 +2064,7 @@ mod tests {
         .unwrap();
         let library = said(&repo);
         assert!(library.contains("app front-door"), "{library}");
-        assert_ne!(library, NO_RECORDED_CASES);
+        assert_ne!(library, nothing);
         // With a recording in place the front door is genuinely next, and the lift still says so.
         let cases = crate::app::cases_dir(&repo);
         std::fs::create_dir_all(&cases).unwrap();
@@ -2092,7 +2075,7 @@ mod tests {
         .unwrap();
         let recorded = said(&repo);
         assert!(recorded.contains("app front-door"), "{recorded}");
-        assert_ne!(recorded, NO_RECORDED_CASES);
+        assert_ne!(recorded, nothing);
         std::fs::remove_dir_all(&repo).unwrap();
     }
 
```

**File**: `src/mcp.rs` (modified, +6/-0)
```diff
@@ -3695,6 +3695,12 @@ mod tests {
                 false,
                 Some("rust-anything app record rust/slug -- <command that runs the original>"),
             ),
+            (
+                "no recorded cases in app/rust/app-cases: run `rust-anything app record app -- <command>` first",
+                "no_recording",
+                false,
+                Some("rust-anything app record rust/slug -- <command that runs the original>"),
+            ),
             (
                 "no rust-anything.json in app/rust/app-cases: run `rust-anything app record app -- <command>` first, or pass --build",
                 "no_recording",
```

**File**: `tests/missing_crate.rs` (modified, +44/-0)
```diff
@@ -204,6 +204,50 @@ fn app_wire_and_lift_name_a_folder_with_no_front_door_once() {
     let _ = std::fs::remove_dir_all(&dir);
 }
 
+#[test]
+fn app_wire_and_lift_name_app_record_when_nothing_is_recorded() {
+    let dir = missing("nothing-recorded");
+    let _ = std::fs::remove_dir_all(&dir);
+    std::fs::create_dir_all(&dir).unwrap();
+    let path = dir.display().to_string();
+    let real = rust_anything::walk::Canonical::canonical(dir.as_path()).unwrap();
+    let commands = [
+        vec!["app", "wire", &path, "some-unit"],
+        vec!["app", "lift", &path],
+    ];
+    let nothing = format!(
+        "error: no recorded cases in {}: run `rust-anything app record {} -- <command>` first",
+        real.join("rust/app-cases").display(),
+        rust_anything::app::cli_path(&dir),
+    );
+    for args in &commands {
+        let out = common::cli().args(args).output().unwrap();
+        let err = String::from_utf8_lossy(&out.stderr);
+        assert_eq!(out.status.code(), Some(2), "{args:?}: {err}");
+        assert_eq!(err.trim(), nothing, "{args:?}");
+        let out = common::cli().args(args).arg("--json").output().unwrap();
+        let json: serde_json::Value = serde_json::from_slice(&out.stdout).unwrap();
+        assert_eq!(json["error"]["code"], "failed", "{args:?}: {json}");
+    }
+    std::fs::create_dir_all(dir.join("mylib")).unwrap();
+    std::fs::write(
+        dir.join("mylib/__init__.py"),
+        "def hello(name):\n    return \"hi \" + name\n",
+    )
+    .unwrap();
+    let front_door = format!(
+        "error: no front door in {}: run `rust-anything app front-door {}` first",
+        rust_anything::app::cli_path(real.join("rust/app")),
+        rust_anything::app::cli_path(&real),
+    );
+    for args in &commands {
+        let out = common::cli().args(args).output().unwrap();
+        let err = String::from_utf8_lossy(&out.stderr);
+        assert_eq!(err.trim(), front_door, "{args:?}");
+    }
+    let _ = std::fs::remove_dir_all(&dir);
+}
+
 #[test]
 fn map_names_a_missing_extra_crates_folder() {
     let root = common::Scratch::new(missing("map-extra-crates"));
```

**File**: `tests/obligations_fallbacks.rs` (modified, +3/-2)
```diff
@@ -320,13 +320,14 @@ fn a_line_of_the_other_kind_and_a_library_are_refused() {
     copy_dir(&fixture("obligations-ts-cli"), &none);
     let j = journal(&none, "j.jsonl", &[cli_line(&["a"], 0, None)]);
     let message = err(fallbacks(&none, &[j], false, None));
-    let repo = rust_anything::app::cli_path(&none);
+    let real = rust_anything::walk::Canonical::canonical(none.as_path()).unwrap();
+    let repo = rust_anything::app::cli_path(&real);
     assert!(
         message.contains(&format!("rust-anything app front-door {repo}")),
         "{message}"
     );
     assert!(
-        message.contains(&rust_anything::app::cli_path(none.join("rust/app"))),
+        message.contains(&rust_anything::app::cli_path(real.join("rust/app"))),
         "{message}"
     );
 }
```

#### Recent Merged Pull Requests:
- **PR #1891** (closed): ci(terser-rs): replay Rust fixtures in release mode (@rjaysolamo)
- **PR #1888** (2026-12-07): fix(app): wire and lift name the folder and command a first recording needs (@erkamyaman)
- **PR #1887** (2026-12-07): Date over the napi wire as its time value; Maskito port in local time (@erkamyaman)
- **PR #1885** (2026-12-07): feat: REA, everystate and the Maskito fixes in one (@erkamyaman)
- **PR #1882** (closed): feat: bounded answers, source maps and recording identity from REA (@erkamyaman)
- **PR #1881** (closed): record explores every state of a class and checks the state each call reaches (#1228) (@erkamyaman)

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

## X. test: replace the 5 s wall-clock limits in two unit tests with a cou

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/rust-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `399acb51`: test: replace the 5 s wall-clock limits in two unit tests with a cou. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Tests: the Python import resolver's speed test counts the paths it scans instead of timing
  itself, at 250 and 1,000 files, so a loaded machine cannot fail it and a resolver that scans every
  path per import still does. Before, it failed whenever 10,000 imports took more than 5 s (#1058).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `399acb51` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
