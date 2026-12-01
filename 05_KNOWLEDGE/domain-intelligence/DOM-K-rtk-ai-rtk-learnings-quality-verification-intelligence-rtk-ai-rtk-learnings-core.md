# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: rtk-ai-rtk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai-rtk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T02:53:48.563Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rtk-ai-rtk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai-rtk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T02:53:48.563Z`  
> **Learning ID**: `LEARN-EVO-rtk-ai-rtk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: J (Search & Distribution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rtk-ai-rtk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rtk-ai-rtk-learnings.md`  
> **Source**: github ([https://github.com/rtk-ai/rtk](https://github.com/rtk-ai/rtk))  
> **Source Version**: `bec5b70b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T02:53:36.471Z  
> **Learning ID**: `learn-github-rtk-ai-rtk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): rtk-ai/rtk

> **Canonical Artifact**: `07_PROJECT_LEARNING/rtk-ai-rtk-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/rtk-ai/rtk](https://github.com/rtk-ai/rtk))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T02:53:36.253Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rtk-ai/rtk`
- **Description**: CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 88348 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `engine/src/block.rs`
```
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum Layer {
    UserPrompt,
    SkillsMcp,
    AgentMessage,
    Read,
    Write,
    ToolResult,
    Inference,
    History,
    Cache,
}

impl Layer {
    pub fn as_str(&self) -> &'static str {
        match self {
            Layer::UserPrompt => "user_prompt",
            Layer::SkillsMcp => "skills_mcp",
            Layer::AgentMessage => "agent_message",
            Layer::Read => "read",
            Layer::Write => "write",
            Layer::ToolResult => "tool_result",
            Layer::Inference => "inference",
            Layer::History => "history",
            Layer::Cache => "cache",
        }
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub enum Subject {
    Read,
    Write,
    Edit,
    Shell,
    Search,
    Web,
    Subagent,
    Mcp,
    ToolResult,
    ToolUse,
    Assistant,
    User,
    System,
    Tools,
    Model,
    Cache,
    Any,
}

pub const HOOK_SUBJECTS: &[Subject] = &[
    Subject::Read,
    Subject::Write,
    Subject::Edit,
    Subject::Shell,
    Subject::Search,
    Subject::Web,
    Subject::Subagent,
    Subject::Mcp,
    Subject::Any,
];

pub const PROXY_PARTS: &[Subject] = &[
    Subject::ToolResult,
    Subject::ToolUse,
    Subject::Assistant,
    Subject::User,
    Subject::System,
    Subject::Tools,
    Subject::Model,
    Subject::Cache,
    Subject::Any,
];

impl Subject {
    pub fn as_str(&self) -> &'static str {
        match self {
            Subject::Read => "read",
            Subject::Write => "write",
            Subject::Edit => "edit",
            Subject::Shell => "shell",
            Subject::Search => "search",
            Subject::Web => "web",
            Subject::Subagent => "subagent",
            Subject::Mcp => "mcp",
            Subject::ToolResult => "tool_result",
            Subject::ToolUse => "tool_use",
            Subject::Assistant => "assistant",
            Subject::User => "user",
            Subject::System => "system",
            Subject::Tools => "tools",
            Subject::Model => "model",
            Subject::Cache => "cache",
            Subject::Any => "any",
        }
    }

    pub fn parse(name: &str) -> Option<Subject> {
        HOOK_SUBJECTS
            .iter()
            .chain(PROXY_PARTS.iter())
            .find(|s| s.as_str() == name)
            .copied()
    }

    pub fn is_hook_category(&self) -> bool {
        HOOK_SUBJECTS.contains(self)
    }

    pub fn is_proxy_part(&self) -> bool {
        PROXY_PARTS.contains(self)
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub enum Event {
    BeforeTool,
    AfterTool,
    Request,
}

impl Event {
    pub fn as_str(&self) -> &'static str {
        match self {
            Event::BeforeTool => "before_tool",
            Event::AfterTool => "after_tool",
            Event::Request => "request",
        }
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum ContentFormat {
    Json,
    Web,
    Matches,
    Lockfile,
    Term,
}

impl ContentFormat {
    pub fn as_str(&self) -> &'static str {
        match self {
            ContentFormat::Json => "json",
            ContentFormat::Web => "web",
            ContentFormat::Matches => "matches",
            ContentFormat::Lockfile => "lockfile",
            ContentFormat::Term => "term",
        }
    }
}

#[derive(Debug, Clone, Default, PartialEq, Eq)]
pub struct Origin {
    pub tool: Option<String>,
    pub path: Option<String>,
    pub command: Option<String>,
    pub block_index: Option<usize>,
}

#[derive(Debug, Clone, Default, PartialEq, Eq)]
pub struct Provenance {
    pub applied: Vec<String>,
}

impl Provenance {
    pub fn contains(&self, method: &str) -> bool {
        self.applied.iter().any(|m| m == method)
    }
}

#[derive(Debug, Clone, Copy)]
pub struct Block<'a> {
    pub text: &'a str,
    pub subject: Subject,
    pub format: ContentFormat,
    pub origin: &'a Origin,
    pub provenance: &'a Provenance,
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn layer_names_are_the_frozen_reporting_vocabulary() {
        let all = [
            (Layer::UserPrompt, "user_prompt"),
            (Layer::SkillsMcp, "skills_mcp"),
            (Layer::AgentMessage, "agent_message"),
            (Layer::Read, "read"),
            (Layer::Write, "write"),
            (Layer::ToolResult, "tool_result"),
            (Layer::Inference, "inference"),
            (Layer::History, "history"),
            (Layer::Cache, "cache"),
        ];
        for (layer, name) in all {
            assert_eq!(layer.as_str(), name);
        }
    }

    #[test]
    fn subject_names_are_the_frozen_tree_vocabulary() {
        let hook: Vec<&str> = HOOK_SUBJECTS.iter().map(|s| s.as_str()).collect();
        assert_eq!(
            hook,
            vec![
                "read", "write", "edit", "shell", "search", "web", "subagent", "mcp", "any"
            ]
        );
        let proxy: Vec<&str> = PROXY_PARTS.iter().map(|s| s.as_str()).collect();
        assert_eq!(
            proxy,
            vec![
                "tool_result",
                "tool_use",
                "assistant",
                "user",
                "system",
                "tools",
                "model",
                "cache",
                "any"
            ]
        );
        for s in HOOK_SUBJECTS.iter().chain(PROXY_PARTS.iter()) {
            assert_eq!(Subject::parse(s.as_str()), Some(*s));
        }
        assert_eq!(Subject::parse("during_tool"), None);
    }

    #[test]
    fn format_names_are_the_frozen_condition_vocabulary() {
        let all = [
            (ContentFormat::Json, "json"),
            (ContentFormat::Web, "web"),
            (ContentFormat::Matches, "matches"),
            (ContentFormat::Lockfile, "lockfile"),
            (ContentFormat::Term, "term"),
        ];
        for (format, name) in all {
            assert_eq!(format.as_str(), name);
        }
    }

    #[test]
    fn provenance_lookup() {
        let p = Provenance {
            applied: vec!["cap".to_string()],
        };
        assert!(p.contains("cap"));
        assert!(!p.contains("toon"));
    }
}

```

### Core Architecture Module: `engine/src/chain.rs`
```
use crate::block::Block;
use crate::method::{Method, MethodCtx, Outcome};
use crate::tokens::estimate_tokens;

pub fn run_chain(methods: &[&dyn Method], block: &Block, ctx: &MethodCtx) -> String {
    let mut current = block.text.to_string();
    for method in methods {
        let step = Block {
            text: &current,
            ..*block
        };
        match method.apply(&step, ctx) {
            Outcome::Continue(next) => current = next,
            Outcome::ShortCircuit(final_text) => return final_text,
            Outcome::Skip => {}
        }
    }
    current
}

pub fn never_worse(input: &str, output: String) -> Option<String> {
    if output == input {
        return None;
    }
    if estimate_tokens(&output) > estimate_tokens(input) {
        return None;
    }
    Some(output)
}

/// [`run_chain`] with panic containment and nothing else: `None` means a
/// method panicked, and the caller should fall back to the block it started
/// with.
///
/// Separate from [`run_chain_guarded`] because a host that already applies
/// its own size guard -- the hook site compares tokens before and after, and
/// needs the unguarded text to record what a chain actually did -- would
/// otherwise have the comparison made twice, once where it cannot see it.
pub fn run_chain_caught(methods: &[&dyn Method], block: &Block, ctx: &MethodCtx) -> Option<String> {
    std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
        run_chain(methods, block, ctx)
    }))
    .ok()
}

/// [`run_chain_caught`] plus the size guard: `None` when a method panicked,
/// when the chain changed nothing, or when it grew the block.
///
/// The guard is a floor, not a correctness check -- it rejects growth and
/// no-ops, and cannot tell whether a method mangled content while shrinking
/// it. Methods stay responsible for their own fidelity.
pub fn run_chain_guarded(
    methods: &[&dyn Method],
    block: &Block,
    ctx: &MethodCtx,
) -> Option<String> {
    never_worse(block.text, run_chain_caught(methods, block, ctx)?)
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::block::{ContentFormat, Origin, Provenance, Subject};
    use crate::method::{MethodInfo, Outcome};

    struct Upper;
    impl Method for Upper {
        fn name(&self) -> &'static str {
            "test-upper"
        }
        fn info(&self) -> MethodInfo {
            MethodInfo::LOSSLESS_TRANSFORM
        }
        fn apply(&self, block: &Block, _ctx: &MethodCtx) -> Outcome {
            Outcome::Continue(block.text.to_uppercase())
        }
    }

    struct Final;
    impl Method for Final {
        fn name(&self) -> &'static str {
            "test-final"
        }
        fn info(&self) -> MethodInfo {
            MethodInfo::LOSSLESS_TRANSFORM
        }
        fn apply(&self, block: &Block, _ctx: &MethodCtx) -> Outcome {
            Outcome::ShortCircuit(format!("F:{}", block.text))
        }
    }

    struct Declines;
    impl Method for Declines {
        fn name(&self) -> &'static str {
            "test-skip"
        }
        fn info(&self) -> MethodInfo {
            MethodInfo::LOSSLESS_TRANSFORM
        }
        fn apply(&self, _block: &Block, _ctx: &MethodCtx) -> Outcome {
            Outcome::Skip
        }
    }

    struct Panics;
    impl Method for Panics {
        fn name(&self) -> &'static str {
            "test-panic"
        }
        fn info(&self) -> MethodInfo {
            MethodInfo::LOSSLESS_TRANSFORM
        }
        fn apply(&self, _block: &Block, _ctx: &MethodCtx) -> Outcome {
            panic!("method bug");
        }
    }

    struct Shrinks;
    impl Method for Shrinks {
        fn name(&self) -> &'static str {
            "test-shrink"
        }
        fn info(&self) -> MethodInfo {
            MethodInfo::LOSSLESS_TRANSFORM
        }
        fn apply(&self, block: &Block, _ctx: &MethodCtx) -> Outcome {
            Outcome::Continue(block.text.chars().take(4).collect())
        }
    }

    struct Grows;
    impl Method for Grows {
        fn name(&self) -> &'static str {
            "test-grow"
        }
        fn info(&self) -> MethodInfo {
            MethodInfo::LOSSLESS_TRANSFORM
        }
        fn apply(&self, block: &Block, _ctx: &MethodCtx) -> Outcome {
            Outcome::Continue(format!("{}{}", block.text, "x".repeat(64)))
        }
    }

    fn block_over<'a>(text: &'a str, origin: &'a Origin, prov: &'a Provenance) -> Block<'a> {
        Block {
            text,
            subject: Subject::ToolResult,
            format: ContentFormat::Term,
            origin,
            provenance: prov,
        }
    }

    fn ctx() -> MethodCtx<'static> {
        MethodCtx::new("test")
    }

    #[test]
    fn chain_applies_methods_in_order_and_skip_is_neutral() {
        let (origin, prov) = (Origin::default(), Provenance::default());
        let block = block_over("abc", &origin, &prov);
        let out = run_chain(&[&Declines, &Upper], &block, &ctx());
        assert_eq!(out, "ABC");
    }

    #[test]
    fn short_circuit_ends_the_chain() {
        let (origin, prov) = (Origin::default(), Provenance::default());
        let block = block_over("abc", &origin, &prov);
        let out = run_chain(&[&Final, &Upper], &block, &ctx());
        assert_eq!(out, "F:abc");
    }

    #[test]
    fn guarded_contains_panics_and_emits_nothing() {
        let (origin, prov) = (Origin::default(), Provenance::default());
        let block = block_over("abc", &origin, &prov);
        assert_eq!(run_chain_guarded(&[&Panics], &block, &ctx()), None);
    }

    #[test]
    fn guarded_never_worse_blocks_growth_and_noops() {
        let (origin, prov) = (Origin::default(), Provenance::default());
        let long = "a long enough input string";
        let block = block_over(long, &origin, &prov);
        assert_eq!(run_chain_guarded(&[&Grows], &block, &ctx()), None);
        assert_eq!(run_chain_guarded(&[&Declines], &block, &ctx()), None);
        assert_eq!(
            run_chain_guarded(&[&Shrinks], &block, &ctx()),
            Some("a lo".to_string())
        );
    }

    #[test]
    fn never_worse_allows_equal_estimates_when_text_changed() {
        assert_eq!(never_worse("abcd", "wxyz".to_string()), Some("wxyz".into()));
        assert_eq!(never_worse("abcd", "abcd".to_string()), None);
    }
}

```

### Core Architecture Module: `engine/src/directive.rs`
```
use crate::harness::Channel;
use crate::tokens::estimate_tokens;

pub struct DirectiveCtx<'a> {
    pub level: Option<&'a str>,
}

pub trait Directive: Sync {
    fn name(&self) -> &'static str;
    fn text(&self, ctx: &DirectiveCtx) -> String;
    fn channels(&self) -> &'static [Channel];
}

pub struct TerseOutput;

/// Named word classes, a worked example, and a never-longer rule, because an
/// abstract instruction ("be terse") can do worse than no instruction at all.
/// Concrete rules give the model something to apply instead of a register to
/// guess at. There is deliberately no clause forbidding closing summaries: it
/// would suppress the short interstitial notes an agent keeps as working
/// memory — a coding agent reads its own prior output on every later turn, so
/// compressing it changes what the agent knows.
///
/// The negation guard and the "not actually shorter" rule are not decoration.
/// Dropping a `not` inverts an instruction, and invented abbreviations and
/// symbol substitutions cost the same or more once tokenized, so a model
/// reaching for them pays to look brief.
pub const TERSE_OUTPUT_TEXT: &str = "\
Keep prose short. Drop articles (a, an, the), filler (\"just\", \"really\", \
\"basically\", \"actually\", \"essentially\"), pleasantries, hedging, and emoji. \
Fragments are fine where the meaning is clear.\n\n\
Example. Instead of \"Sure! I'd be happy to help. The issue you're seeing is \
likely caused by an expiry check that uses the wrong comparison operator,\" \
write \"Bug in auth middleware: expiry check uses `<`, should be `<=`.\"\n\n\
If the short phrasing is not actually shorter, use the plain one. Do not invent \
abbreviations or use arrows for words — they cost the same or more under the \
tokenizer.\n\n\
Brevity applies to prose only. Never shorten code, file paths, commands, \
identifiers, error text, or numbers. Keep every negation (not, never, no) — \
dropping one inverts the meaning. Write security warnings, confirmations for \
destructive or irreversible actions, and any ambiguous multi-step instruction \
in full sentences.";

impl Directive for TerseOutput {
    fn name(&self) -> &'static str {
        "terse-output"
    }

    fn text(&self, _ctx: &DirectiveCtx) -> String {
        TERSE_OUTPUT_TEXT.to_string()
    }

    fn channels(&self) -> &'static [Channel] {
        &[Channel::AwarenessFile, Channel::SessionStart]
    }
}

pub static DIRECTIVES: &[&(dyn Directive + 'static)] = &[&TerseOutput];

/// The generated `route-tasks` directive: written whenever a task instance
/// has an upstream, so the agent learns the exact `rtk <task>` syntax.
pub fn route_tasks_text(tasks: &[(&str, &str)]) -> String {
    if tasks.is_empty() {
        return String::new();
    }
    let mut out = String::from(
        "Delegation commands (they hand work to a cheaper model; the files never \
         enter your context):",
    );
    for (name, kind) in tasks {
        let usage = crate::task::find_kind(kind)
            .map(|k| k.usage().replace("<task>", name))
            .unwrap_or_else(|| format!("rtk {name} ..."));
        out.push_str(&format!("\n- `{usage}`"));
    }
    out
}

pub fn find(name: &str) -> Option<&'static dyn Directive> {
    DIRECTIVES.iter().find(|d| d.name() == name).copied()
}

pub fn merge(texts: &[String]) -> String {
    texts
        .iter()
        .map(|t| t.trim_end())
        .filter(|t| !t.is_empty())
        .collect::<Vec<_>>()
        .join("\n\n")
}

pub fn cost_tokens(text: &str) -> usize {
    estimate_tokens(text)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn terse_output_is_registered_and_costed() {
        let directive = find("terse-output").expect("registered");
        let text = directive.text(&DirectiveCtx { level: None });
        assert!(
            text.contains("Never shorten code"),
            "terseness must never apply to code, paths, commands or error text"
        );
        assert!(
            text.contains("security warnings"),
            "terseness must never apply to a destructive-action warning"
        );
        assert!(cost_tokens(&text) > 0);
        assert!(directive.channels().contains(&Channel::AwarenessFile));
    }

    /// The properties this wording depends on to make the agent shorter rather
    /// than longer.
    #[test]
    fn terse_output_keeps_the_guards_that_earned_their_place() {
        let text = find("terse-output")
            .expect("registered")
            .text(&DirectiveCtx { level: None });

        // The model has to be told which words to drop, not asked to infer a
        // register.
        assert!(
            text.contains("Drop articles") && text.contains("filler"),
            "name the word classes; \"be terse\" alone is not enough"
        );
        assert!(
            text.contains("Example."),
            "a worked before/after calibrates the target register"
        );
        assert!(
            text.contains("not actually shorter"),
            "without a never-longer rule the model pays tokens to look brief"
        );
        assert!(
            text.contains("Keep every negation"),
            "dropping a `not` inverts the instruction it appears in"
        );

        // Forbidding an agent's closing summary suppresses the interstitial notes it keeps as working
        // memory, and a coding agent re-reads its own output every turn.
        assert!(
            !text.contains("closing summaries") && !text.contains("restating tool output"),
            "do not add behavioural suppression clauses: they make the agent \
             take more turns"
        );
    }

    #[test]
    fn unknown_directive_is_not_found() {
        assert!(find("mystery").is_none());
    }

    #[test]
    fn merge_concatenates_in_order_and_drops_empties() {
        let merged = merge(&[
            "first block\n".to_string(),
            String::new(),
            "second block".to_string(),
        ]);
        assert_eq!(merged, "first block\n\nsecond block");
    }
}

```

### Core Architecture Module: `engine/src/harness.rs`
```
use crate::block::{Event, Subject};

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Channel {
    AwarenessFile,
    SessionStart,
    PerTurn,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ConfigChannel {
    SettingsEnv,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct EventCapability {
    pub event: Event,
    pub can_replace_input: bool,
    pub can_replace_output: bool,
    pub can_deny: bool,
    pub can_append: bool,
    pub can_redirect_tool: bool,
    pub subjects: &'static [Subject],
}

impl EventCapability {
    const NONE: EventCapability = EventCapability {
        event: Event::BeforeTool,
        can_replace_input: false,
        can_replace_output: false,
        can_deny: false,
        can_append: false,
        can_redirect_tool: false,
        subjects: crate::block::HOOK_SUBJECTS,
    };
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct HarnessProfile {
    pub id: &'static str,
    pub events: &'static [EventCapability],
    pub tool_names: &'static [(&'static str, Subject)],
    pub session_start: bool,
    pub directive_channels: &'static [Channel],
    pub base_url_config: Option<ConfigChannel>,
    /// How `rtk init` writes this harness's hook config. `None` for a harness
    /// with no hook surface to write.
    pub wiring: Option<Wiring>,
}

/// What `rtk init` needs to turn a pipeline into this harness's own config.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct Wiring {
    /// The file to write, relative to the scope's base directory.
    pub path: &'static str,
    pub format: ConfigFormat,
    /// This harness's spelling of each event we can register.
    pub before_tool: Option<&'static str>,
    pub after_tool: Option<&'static str>,
    pub session_start: Option<&'static str>,
    /// How a set of tool names becomes one matcher value.
    pub matcher: MatcherStyle,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ConfigFormat {
    /// `{"hooks": {"<Event>": [{matcher, hooks: [{type, command}]}]}}` — Claude
    /// Code's shape, also read natively by Devin and Trae.
    ClaudeNested,
    /// Same nesting, but the event map is the whole file with no `hooks` key.
    BareNested,
    /// `{"version": 1, "hooks": {"<event>": [{command, matcher}]}}` — one flat
    /// entry per hook rather than a matcher group.
    FlatEntries,
    /// `{"<our-name>": {"<Event>": [{matcher, hooks: [...]}]}}` — namespaced by
    /// hook name at the top level.
    NamedGroups,
    /// TOML `[[hooks]]` array-of-tables.
    TomlTables,
    /// A generated plugin file rather than a config block.
    Plugin,
}

/// How a harness expects several tool names in one matcher.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum MatcherStyle {
    /// Regex alternation, anchored: `^(?:Bash|Read)$`.
    AnchoredAlternation,
    /// Regex alternation, bare: `Bash|Read`.
    Alternation,
    /// The harness ignores matchers; the hook filters on tool name itself.
    None,
}

const CLAUDE_TOOLS: &[(&str, Subject)] = &[
    ("Read", Subject::Read),
    ("NotebookRead", Subject::Read),
    ("TaskOutput", Subject::Read),
    ("Write", Subject::Write),
    ("Edit", Subject::Edit),
    ("MultiEdit", Subject::Edit),
    ("NotebookEdit", Subject::Edit),
    ("Bash", Subject::Shell),
    ("PowerShell", Subject::Shell),
    ("Monitor", Subject::Shell),
    ("Grep", Subject::Search),
    ("Glob", Subject::Search),
    ("LSP", Subject::Search),
    ("WebFetch", Subject::Web),
    ("WebSearch", Subject::Web),
    ("Task", Subject::Subagent),
    ("Agent", Subject::Subagent),
    ("SendMessage", Subject::Subagent),
    ("ListAgents", Subject::Subagent),
    ("Workflow", Subject::Subagent),
    ("ToolSearch", Subject::Mcp),
    ("WaitForMcpServers", Subject::Mcp),
    ("ListMcpResourcesTool", Subject::Mcp),
    ("ReadMcpResourceTool", Subject::Mcp),
];

const CURSOR_TOOLS: &[(&str, Subject)] = &[
    ("Read", Subject::Read),
    ("Write", Subject::Write),
    ("Delete", Subject::Write),
    ("Shell", Subject::Shell),
    ("Grep", Subject::Search),
    ("WebFetch", Subject::Web),
    ("WebSearch", Subject::Web),
    ("Task", Subject::Subagent),
];

const GEMINI_TOOLS: &[(&str, Subject)] = &[
    ("read_file", Subject::Read),
    ("read_many_files", Subject::Read),
    ("write_file", Subject::Write),
    ("replace", Subject::Edit),
    ("run_shell_command", Subject::Shell),
    ("grep_search", Subject::Search),
    ("search_file_content", Subject::Search),
    ("glob", Subject::Search),
    ("list_directory", Subject::Search),
    ("google_web_search", Subject::Web),
    ("web_fetch", Subject::Web),
    ("invoke_agent", Subject::Subagent),
    ("read_mcp_resource", Subject::Mcp),
    ("list_mcp_resources", Subject::Mcp),
];

const COPILOT_TOOLS: &[(&str, Subject)] = &[
    ("view", Subject::Read),
    ("create", Subject::Write),
    ("edit", Subject::Edit),
    ("bash", Subject::Shell),
    ("powershell", Subject::Shell),
    ("glob", Subject::Search),
    ("grep", Subject::Search),
    ("web_fetch", Subject::Web),
    ("task", Subject::Subagent),
];

const TRAE_TOOLS: &[(&str, Subject)] = &[
    ("Read", Subject::Read),
    ("Write", Subject::Write),
    ("Edit", Subject::Edit),
    ("RunCommand", Subject::Shell),
    ("Grep", Subject::Search),
    ("Glob", Subject::Search),
    ("LS", Subject::Search),
    ("WebSearch", Subject::Web),
    ("WebFetch", Subject::Web),
];

const CODEX_TOOLS: &[(&str, Subject)] = &[
    ("Bash", Subject::Shell),
    ("apply_patch", Subject::Edit),
    ("Edit", Subject::Edit),
    ("Write", Subject::Write),
    ("Agent", Subject::Subagent),
];

const DROID_TOOLS: &[(&str, Subject)] = &[
    ("Read", Subject::Read),
    ("LS", Subject::Read),
    ("Create", Subject::Write),
    ("Edit", Subject::Edit),
    ("ApplyPatch", Subject::Edit),
    ("Execute", Subject::Shell),
    ("Grep", Subject::Search),
    ("Glob", Subject::Search),
    ("WebSearch", Subject::Web),
    ("FetchUrl", Subject::Web),
    ("Task", Subject::Subagent),
];

const VIBE_TOOLS: &[(&str, Subject)] = &[
    ("read_file", Subject::Read),
    ("write_file", Subject::Write),
    ("edit", Subject::Edit),
    ("bash", Subject::Shell),
    ("powershell", Subject::Shell),
    ("git_bash", Subject::Shell),
    ("grep", Subject::Search),
    ("web_search", Subject::Web),
    ("web_fetch", Subject::Web),
    ("task", Subject::Subagent),
];

const OPENCODE_TOOLS: &[(&str, Subject)] = &[
    ("read", Subject::Read),
    ("skill", Subject::Read),
    ("write", Subject::Write),
    ("edit", Subject::Edit),
    ("apply_patch", Subject::Edit),
    ("bash", Subject::Shell),
    ("execute", Subject::Shell),
    ("grep", Subject::Search),
    ("glob", Subject::Search),
    ("lsp", Subject::Search),
    ("webfetch", Subject::Web),
    ("websearch", Subject::Web),
    ("task", Subject::Subagent),
    ("list_mcp_resources", Subject::Mcp),
    ("read_mcp_resource", Subject::Mcp),
];

const PI_TOOLS: &[(&str, Subject)] = &[
    ("read", Subject::Read),
    ("ls", Subject::Read),
    ("write", Subject::Write),
    ("edit", Subject::Edit),
    ("bash", Subject::Shell),
    ("powershell", Subject::Shell),
    ("grep", Subject::Search),
    ("find", Subject::Search),
];

const OMP_TOOLS: &[(&str, Subject)] = &[
    ("read", Subject::Read),
    ("write", Subject::Write),
    ("edit", Subject::Edit),
    ("ast_edit", Subject::Edit),
    ("bash", Subject::Shell),
    ("eval", Subject::Shell),
    ("grep", Subject::Search),
    ("glob", Subject::Search),
    ("find", Subject::Search),
    ("ast_grep", Subject::Search),
    ("recall", Subject::Search),
    ("web_search", Subject::Web),
    ("github", Subject::Web),
    ("task", Subject::Subagent),
];

const HERMES_TOOLS: &[(&str, Subject)] = &[
    ("read_file", Subject::Read),
    ("write_file", Subject::Write),
    ("patch", Subject::Edit),
    ("terminal", Subject::Shell),
    ("process_manage", Subject::Shell),
    ("search_files", Subject::Search),
    ("session_search", Subject::Search),
    ("web_search", Subject::Web),
    ("web_extract", Subject::Web),
    ("delegate_task", Subject::Subagent),
];

const OPENCLAW_TOOLS: &[(&str, Subject)] = &[
    ("read", Subject::Read),
    ("write", Subject::Write),
    ("edit", Subject::Edit),
    ("apply_patch", Subject::Edit),
    ("exec", Subject::Shell),
    ("terminal", Subject::Shell),
    ("process", Subject::Shell),
    ("code_execution", Subject::Shell),
    ("web_search", Subject::Web),
    ("web_fetch", Subject::Web),
    ("browser", Subject::Web),
    ("subagents", Subject::Subagent),
];

const KILOCODE_TOOLS: &[(&str, Subject)] = &[
    ("read", Subject::Read),
    ("write", Subject::Write),
    ("edit", Subject::Edit),
    ("apply_patch", Subject::Edit),
    ("bash", Subject::Shell),
    ("grep", Subject::Search),
    ("glob", Subject::Search),
    ("webfetch", Subject::Web),
    ("websearch", Subject::Web),
    ("browser_open", Subject::Web),
    ("task", Subject::Subagent),
    ("agent_manager", Subject::Subagent),
];

const CLINE_TOOLS: &[(&str, Subject)] = &[
    ("read_file", Subject::Read),
    ("write_to_file", Subject::Write),
    ("replace_in_file", Subject::Edit),
    ("apply_patch", Subject::Edit),
    ("execute_command", Subject::Shell),
    ("search_files", Subject::Search),
    ("list_files", Subject::Search),
    ("list_code_definition_names", Subject::Search),
    ("web_fetch", Subject::Web),
    ("web_search", Subject::Web),
    ("browser_action", Subject::Web),
    ("new_task", Subject::Subagent),
    ("use_subagents", Subject::Subagent),
    ("use_mcp_tool", Subject::Mcp),
    ("access_mcp_resource", Subject::Mcp),
];

const WINDSURF_TOOLS: &[(&str, Subject)] = &[
    ("read", Subject::Read),
    ("notebook_read", Subject::Read),
    ("write", Subject::Write),
    ("edit", Subject::Edit),
    ("apply_patch", Subject::Edit),
    ("notebook_edit", Subject::Edit),
    ("exec", Subject::Shell),
    ("get_output", Subject::Shell),
    ("write_to_process", Subject::Shell),
    ("kill_
```

### Core Architecture Module: `engine/src/lib.rs`
```
pub mod block;
pub mod chain;
pub mod directive;
pub mod harness;
pub mod marker;
pub mod method;
pub mod methods;
pub mod pipeline;
pub mod process;
pub mod registry;
pub mod shape;
pub mod strategy;
pub mod task;
pub mod text;
pub mod tokens;

#[cfg(test)]
pub(crate) mod testutil;

pub use block::{Block, ContentFormat, Layer, Origin, Provenance};
pub use method::{
    CostClass, Method, MethodCtx, MethodInfo, MethodKind, Outcome, Produces, Recovery,
};

```

### Core Architecture Module: `engine/src/marker.rs`
```
use crate::block::Provenance;
use regex::Regex;
use std::sync::LazyLock;

pub const TRUNCATION_MARKER_TAG: &str = "lines omitted by rtk-proxy";

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Stamp<'a> {
    pub method: &'a str,
    pub tokens_before: usize,
    pub tokens_after: usize,
    pub hint: Option<&'a str>,
}

impl Stamp<'_> {
    pub fn render(&self) -> String {
        match self.hint {
            Some(hint) => format!(
                "[rtk:{} {}→{} tokens · {}]",
                self.method, self.tokens_before, self.tokens_after, hint
            ),
            None => format!(
                "[rtk:{} {}→{} tokens]",
                self.method, self.tokens_before, self.tokens_after
            ),
        }
    }
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ParsedStamp {
    pub method: String,
    pub tokens_before: usize,
    pub tokens_after: usize,
    pub hint: Option<String>,
}

static STAMP_RE: LazyLock<Regex> = LazyLock::new(|| {
    Regex::new(r"\[rtk:([a-z0-9][a-z0-9-]*) (\d+)→(\d+) tokens(?: · ([^\]]+))?\]")
        .expect("stamp grammar regex is a literal")
});

pub fn parse(text: &str) -> Vec<ParsedStamp> {
    STAMP_RE
        .captures_iter(text)
        .filter_map(|c| {
            Some(ParsedStamp {
                method: c.get(1)?.as_str().to_string(),
                tokens_before: c.get(2)?.as_str().parse().ok()?,
                tokens_after: c.get(3)?.as_str().parse().ok()?,
                hint: c.get(4).map(|m| m.as_str().to_string()),
            })
        })
        .collect()
}

pub fn provenance_of(text: &str) -> Provenance {
    Provenance {
        applied: parse(text).into_iter().map(|s| s.method).collect(),
    }
}

/// Text the hook site leaves behind, used by the proxy to skip a block that has
/// already been compressed once (single-site resolution). `cap`'s current
/// marker is `[N lines elided]`; the longer phrasing is kept because it is
/// already sitting in conversation histories written by earlier versions.
const HOOK_MARKER_SIGNATURES: &[&str] = &[
    "lines elided]",
    "full output in recall file]",
    "[full output: ",
];

pub fn carries_hook_stamp(text: &str) -> bool {
    if HOOK_MARKER_SIGNATURES.iter().any(|sig| text.contains(sig)) {
        return true;
    }
    !parse(text).is_empty()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn render_parse_round_trip() {
        let stamp = Stamp {
            method: "base64-elide",
            tokens_before: 900,
            tokens_after: 40,
            hint: Some("rtk recall 9f8e7d"),
        };
        let text = format!("output head\n{}\n", stamp.render());
        let parsed = parse(&text);
        assert_eq!(parsed.len(), 1);
        assert_eq!(parsed[0].method, "base64-elide");
        assert_eq!(parsed[0].tokens_before, 900);
        assert_eq!(parsed[0].tokens_after, 40);
        assert_eq!(parsed[0].hint.as_deref(), Some("rtk recall 9f8e7d"));
    }

    #[test]
    fn hintless_stamp_round_trips() {
        let stamp = Stamp {
            method: "dedup",
            tokens_before: 100,
            tokens_after: 60,
            hint: None,
        };
        let parsed = parse(&stamp.render());
        assert_eq!(parsed[0].hint, None);
    }

    #[test]
    fn provenance_lists_methods_in_order() {
        let text = "[rtk:cap 10→5 tokens]\nmiddle\n[rtk:ccr 200→20 tokens · rtk_retrieve(\"x\")]";
        let prov = provenance_of(text);
        assert_eq!(prov.applied, vec!["cap".to_string(), "ccr".to_string()]);
        assert!(prov.contains("ccr"));
    }

    #[test]
    fn plain_brackets_are_not_stamps() {
        assert!(parse("[1200 lines omitted] [rtk: nope] [x→y tokens]").is_empty());
    }

    #[test]
    fn truncation_tag_value_is_frozen() {
        assert_eq!(TRUNCATION_MARKER_TAG, "lines omitted by rtk-proxy");
    }
}

```

### Core Architecture Module: `engine/src/method.rs`
```
use crate::block::{Block, ContentFormat, Layer};

pub trait Method: Sync {
    fn name(&self) -> &'static str;
    fn info(&self) -> MethodInfo;
    fn apply(&self, block: &Block, ctx: &MethodCtx) -> Outcome;
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum Outcome {
    Continue(String),
    ShortCircuit(String),
    Skip,
}

#[derive(Debug, Clone, Copy)]
pub struct MethodCtx<'a> {
    pub source: &'a str,
}

impl<'a> MethodCtx<'a> {
    pub fn new(source: &'a str) -> Self {
        Self { source }
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum MethodKind {
    Transform,
    Directive,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Recovery {
    None,
    Recall,
    RetrieveTool,
    Pointer,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum CostClass {
    Instant,
    Fast,
    Slow,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Produces {
    Same,
    Format(ContentFormat),
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct MethodInfo {
    pub kind: MethodKind,
    pub lossy: bool,
    pub recovery: Recovery,
    pub idempotent: bool,
    pub cache_stable: bool,
    pub deterministic: bool,
    pub cost: CostClass,
    pub consumes: &'static [ContentFormat],
    pub produces: Produces,
    pub terminal: bool,
    pub saves_on: &'static [Layer],
    pub cost_tokens: usize,
}

impl MethodInfo {
    pub const LOSSLESS_TRANSFORM: MethodInfo = MethodInfo {
        kind: MethodKind::Transform,
        lossy: false,
        recovery: Recovery::None,
        idempotent: true,
        cache_stable: true,
        deterministic: true,
        cost: CostClass::Instant,
        consumes: &[],
        produces: Produces::Same,
        terminal: false,
        saves_on: &[Layer::ToolResult],
        cost_tokens: 0,
    };
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn cost_classes_order_by_site_permissiveness() {
        assert!(CostClass::Instant < CostClass::Fast);
        assert!(CostClass::Fast < CostClass::Slow);
    }

    #[test]
    fn lossless_baseline_satisfies_the_cross_field_rules() {
        let info = MethodInfo::LOSSLESS_TRANSFORM;
        assert!(!info.lossy);
        assert!(info.idempotent);
        assert!(info.cache_stable);
        assert!(!info.terminal);
    }
}

```

### Core Architecture Module: `engine/src/methods/ansi.rs`
```
//! `ansi` layer: strips ANSI escape codes. Wraps `utils::strip_ansi`.

use crate::block::Block;
use crate::method::{Method, MethodCtx, MethodInfo, Outcome};
use crate::text::strip_ansi;

pub struct Ansi;

impl Method for Ansi {
    fn name(&self) -> &'static str {
        "ansi"
    }

    fn info(&self) -> MethodInfo {
        MethodInfo::LOSSLESS_TRANSFORM
    }

    fn apply(&self, block: &Block, _ctx: &MethodCtx) -> Outcome {
        let input = block.text;
        if !input.contains('\x1b') {
            return Outcome::Continue(input.to_string());
        }
        Outcome::Continue(strip_ansi(input))
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::block::ContentFormat;

    fn ctx() -> MethodCtx<'static> {
        MethodCtx { source: "test" }
    }

    fn blk(text: &str) -> Block<'_> {
        crate::testutil::block(text, ContentFormat::Web)
    }

    #[test]
    fn test_strips_ansi_codes() {
        let Outcome::Continue(out) = Ansi.apply(&blk("\x1b[32mok\x1b[0m done"), &ctx()) else {
            panic!("ansi layer must continue");
        };
        assert_eq!(out, "ok done");
    }

    #[test]
    fn test_plain_text_unchanged() {
        let Outcome::Continue(out) = Ansi.apply(&blk("plain text"), &ctx()) else {
            panic!("ansi layer must continue");
        };
        assert_eq!(out, "plain text");
    }
}

```

### Core Architecture Module: `engine/src/methods/base64_elide.rs`
```
//! `base64-elide` layer: replaces long base64 runs with a size marker.
//!
//! Embedded images/fonts in JSON, data URLs in HTML/SVG/CSS are often 90%+
//! of a file's bytes with zero informational value to the model. A run is
//! only elided above a high threshold so hashes and short tokens never
//! match. Replacement happens inside string values without breaking JSON
//! validity (marker contains no quotes or backslashes).
//!
//! Not applied to the `matches` chain: bytes in a Grep match are genuine
//! file content and stay faithful.

use crate::block::Block;
use crate::method::{Method, MethodCtx, MethodInfo, Outcome};
use regex::Regex;
use std::sync::LazyLock;

/// Minimum contiguous base64 chars to elide (~768 decoded bytes).
const MIN_RUN: usize = 1024;

static BASE64_RUN: LazyLock<Regex> = LazyLock::new(|| {
    // Optional data-URL prefix captures the mime type for the marker.
    Regex::new(r"(?:data:([A-Za-z0-9.+-]+/[A-Za-z0-9.+-]+);base64,)?([A-Za-z0-9+/]{1024,}={0,2})")
        .expect("valid regex")
});

pub struct Base64Elide;

impl Method for Base64Elide {
    fn name(&self) -> &'static str {
        "base64-elide"
    }

    fn info(&self) -> MethodInfo {
        MethodInfo {
            lossy: true,
            recovery: crate::method::Recovery::None,
            idempotent: false,
            ..MethodInfo::LOSSLESS_TRANSFORM
        }
    }

    fn apply(&self, block: &Block, _ctx: &MethodCtx) -> Outcome {
        let input = block.text;
        if input.len() < MIN_RUN {
            return Outcome::Continue(input.to_string());
        }
        let out = BASE64_RUN.replace_all(input, |caps: &regex::Captures| {
            let whole = caps.get(0).map(|m| m.as_str()).unwrap_or("");
            let run = caps.get(2).map(|m| m.as_str()).unwrap_or("");
            // The character class also matches a long decimal number or a hex
            // dump, and eliding one corrupts the surrounding JSON (a bare
            // number turns into `[base64 …]`). Only elide a run that is
            // actually base64 by `looks_like_base64`; leave the whole match
            // untouched otherwise, data-URL prefix included.
            if !looks_like_base64(run) {
                return whole.to_string();
            }
            let decoded_kb = (run.len() * 3 / 4) as f64 / 1024.0;
            let kind = caps.get(1).map(|m| m.as_str()).unwrap_or("data");
            format!("[base64 {kind}, {decoded_kb:.0} KB elided]")
        });
        Outcome::Continue(out.into_owned())
    }
}

/// Whether a run is plausibly real base64 rather than a decimal number or a
/// hex dump that happens to share the alphabet. Real base64 pads to a multiple
/// of 4 and, across 1024+ characters, spans all of upper, lower, and digits;
/// a number is digits only and a hex run is missing one letter case.
fn looks_like_base64(run: &str) -> bool {
    let body = run.trim_end_matches('=');
    if body.is_empty() || !run.len().is_multiple_of(4) {
        return false;
    }
    let (mut upper, mut lower, mut digit) = (false, false, false);
    for c in body.bytes() {
        match c {
            b'A'..=b'Z' => upper = true,
            b'a'..=b'z' => lower = true,
            b'0'..=b'9' => digit = true,
            _ => {}
        }
    }
    upper && lower && digit
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::block::ContentFormat;

    fn ctx() -> MethodCtx<'static> {
        MethodCtx {
            source: "test.json",
        }
    }

    fn blk(text: &str) -> Block<'_> {
        crate::testutil::block(text, ContentFormat::Json)
    }

    fn apply(input: &str) -> String {
        match Base64Elide.apply(&blk(input), &ctx()) {
            Outcome::Continue(out) | Outcome::ShortCircuit(out) => out,
            Outcome::Skip => input.to_string(),
        }
    }

    // Real base64 payload (deterministic bytes, standard alphabet, no padding
    // ambiguity): 3000 chars ≈ 2.2 KB decoded.
    fn long_b64() -> String {
        "QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVphYmNkZWZnaGlqa2xtbm9wcXJzdHV2d3h5ejAxMjM0NTY3ODkr"
            .repeat(36)
    }

    #[test]
    fn test_data_url_elided_with_mime() {
        let input = format!(r#"{{"icon": "data:image/png;base64,{}"}}"#, long_b64());
        let out = apply(&input);
        assert!(out.contains("[base64 image/png,"), "mime in marker: {out}");
        assert!(out.len() < 200, "run must be gone");
        serde_json::from_str::<serde_json::Value>(&out).expect("JSON stays valid");
    }

    #[test]
    fn test_bare_run_elided_generic() {
        let input = format!("prefix {} suffix", long_b64());
        let out = apply(&input);
        assert!(out.contains("[base64 data,"), "generic marker: {out}");
        assert!(out.starts_with("prefix ") && out.ends_with(" suffix"));
    }

    #[test]
    fn test_short_base64_kept() {
        let input = r#"{"hash": "QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVo="}"#;
        assert_eq!(apply(input), input);
    }

    #[test]
    fn test_savings_on_blob_heavy_json() {
        let input = format!(
            r#"{{"name": "logo", "data": "data:image/png;base64,{}"}}"#,
            long_b64()
        );
        let out = apply(&input);
        let savings = 100.0 - (out.len() as f64 / input.len() as f64 * 100.0);
        assert!(savings >= 90.0, "expected ≥90% on blob, got {savings:.1}%");
    }

    #[test]
    fn test_empty_input() {
        assert_eq!(apply(""), "");
    }
}

#[cfg(test)]
mod base64_guard {
    use super::*;
    use crate::block::ContentFormat;

    fn run(input: &str) -> String {
        let block = crate::testutil::block(input, ContentFormat::Json);
        match Base64Elide.apply(&block, &crate::method::MethodCtx::new("t")) {
            Outcome::Continue(s) | Outcome::ShortCircuit(s) => s,
            Outcome::Skip => input.to_string(),
        }
    }

    /// A long digit run is not base64 — eliding it inside a JSON
    /// number produces invalid JSON that the downstream toon then fails on.
    #[test]
    fn a_long_bare_number_is_not_mistaken_for_base64() {
        // serde_json cannot even represent a 1300-digit integer, so "does it
        // parse" is the wrong check — the property is that the number is left
        // exactly as it was, never replaced by an unquoted `[base64 …]` that
        // would corrupt the surrounding structure.
        let big_int: String = "1".repeat(1300);
        let json = format!("{{\"n\": {big_int}, \"k\": \"v\"}}");
        let out = run(&json);
        assert_eq!(out, json, "a bare number must be left untouched");
    }

    /// Repeated hex (deadbeef×N) is not base64 either — same digit
    /// alphabet subset, but low entropy and not a real encoding.
    #[test]
    fn repeated_hex_is_not_elided() {
        let hex = "deadbeef".repeat(200);
        let out = run(&hex);
        assert_eq!(out, hex, "low-entropy hex must not be treated as base64");
    }

    /// A genuine base64 blob inside a JSON string must still be elided — the
    /// guard must not over-correct.
    #[test]
    fn a_real_base64_blob_is_still_elided() {
        let blob: String =
            "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/".repeat(30);
        let json = format!("{{\"img\": \"{blob}\"}}");
        let out = run(&json);
        assert!(
            out.contains("elided"),
            "real base64 must still elide: {out}"
        );
        assert!(
            serde_json::from_str::<serde_json::Value>(&out).is_ok(),
            "elision must keep JSON valid: {out}"
        );
    }
}

```

### Core Architecture Module: `engine/src/methods/cap.rs`
```
//! `cap` layer: bounds runaway terminal outputs, tail-biased.
//!
//! Bash errors live at the END of output, so the window keeps a small head
//! and a large tail with an explicit elision marker in between — unlike
//! `truncate`/`smart_truncate`, which are head-biased and code-oriented.
//! The full copy always lands in the recall file before this layer runs.

use crate::block::Block;
use crate::method::{Method, MethodCtx, MethodInfo, Outcome};
use crate::tokens::estimate_tokens;

pub const HEAD_LINES: usize = 50;
pub const TAIL_LINES: usize = 200;
pub const MAX_LINES: usize = HEAD_LINES + TAIL_LINES + 50;
pub const MAX_LINE_CHARS: usize = 2000;

pub struct Cap;

impl Method for Cap {
    fn name(&self) -> &'static str {
        "cap"
    }

    fn info(&self) -> MethodInfo {
        MethodInfo {
            lossy: true,
            recovery: crate::method::Recovery::Recall,
            idempotent: false,
            ..MethodInfo::LOSSLESS_TRANSFORM
        }
    }

    fn apply(&self, block: &Block, _ctx: &MethodCtx) -> Outcome {
        let input = block.text;
        let needs_line_cap = input.lines().any(|l| l.chars().count() > MAX_LINE_CHARS);
        let total = input.lines().count();
        let needs_window = total > MAX_LINES;

        if !needs_line_cap && !needs_window {
            return Outcome::Continue(input.to_string());
        }

        let cap_line = |l: &str| -> String {
            let count = l.chars().count();
            if count > MAX_LINE_CHARS {
                let kept: String = l.chars().take(MAX_LINE_CHARS).collect();
                format!("{} [+{} chars]", kept, count - MAX_LINE_CHARS)
            } else {
                l.to_string()
            }
        };

        let out = if needs_window {
            let lines: Vec<&str> = input.lines().collect();
            let elided = total - HEAD_LINES - TAIL_LINES;
            let mut result: Vec<String> = Vec::with_capacity(HEAD_LINES + TAIL_LINES + 1);
            result.extend(lines[..HEAD_LINES].iter().map(|l| cap_line(l)));
            // The count only. Whether the original is recoverable is not
            // knowable here: the hook adapter appends a pointer when a recall
            // entry was written, and writes none when recovery is disabled by
            // config or env. The method cannot assert that a recall file
            // exists.
            result.push(format!("[{elided} lines elided]"));
            result.extend(lines[total - TAIL_LINES..].iter().map(|l| cap_line(l)));
            result.join("\n")
        } else {
            input.lines().map(cap_line).collect::<Vec<_>>().join("\n")
        };

        let out = if input.ends_with('\n') {
            out + "\n"
        } else {
            out
        };
        // Degenerate inputs (many huge lines) could grow via markers.
        if estimate_tokens(&out) > estimate_tokens(input) {
            return Outcome::Continue(input.to_string());
        }
        Outcome::Continue(out)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    fn rtk_engine_marker_detects(text: &str) -> bool {
        crate::marker::carries_hook_stamp(text)
    }
    use crate::block::ContentFormat;

    fn ctx() -> MethodCtx<'static> {
        MethodCtx { source: "bash" }
    }

    fn blk(text: &str) -> Block<'_> {
        crate::testutil::block(text, ContentFormat::Term)
    }

    fn apply(input: &str) -> String {
        match Cap.apply(&blk(input), &ctx()) {
            Outcome::Continue(out) | Outcome::ShortCircuit(out) => out,
            Outcome::Skip => input.to_string(),
        }
    }

    #[test]
    fn test_under_caps_untouched() {
        let input = "short\nlines\n";
        assert_eq!(apply(input), input);
    }

    #[test]
    fn test_window_keeps_tail_where_errors_live() {
        let input = (0..1000)
            .map(|i| format!("line {i}"))
            .collect::<Vec<_>>()
            .join("\n")
            + "\nerror: the thing that matters";
        let out = apply(&input);
        assert!(out.contains("error: the thing that matters"), "tail kept");
        assert!(out.contains("line 0"), "head kept");
        assert!(out.contains("lines elided]"));
        assert!(
            !out.contains("recall file"),
            "cap must not promise a recall file it cannot verify"
        );
        assert!(
            rtk_engine_marker_detects(&out),
            "the proxy must still recognise a hook-capped block"
        );
    }

    #[test]
    fn test_marker_arithmetic() {
        let total = 2 * MAX_LINES;
        let input = (0..total)
            .map(|i| format!("l{i}"))
            .collect::<Vec<_>>()
            .join("\n");
        let out = apply(&input);
        let elided = total - HEAD_LINES - TAIL_LINES;
        assert!(out.contains(&format!("[{elided} lines elided")));
        assert_eq!(out.lines().count(), HEAD_LINES + TAIL_LINES + 1);
    }

    #[test]
    fn test_long_line_suffix_marker() {
        let input = "x".repeat(MAX_LINE_CHARS + 500);
        let out = apply(&input);
        assert!(
            out.ends_with("[+500 chars]"),
            "explicit char count: {}",
            &out[out.len() - 30..]
        );
    }

    #[test]
    fn test_empty_input() {
        assert_eq!(apply(""), "");
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5192** (2026-11-30): **rtk grep fails on Alpine/BusyBox: RTK adds `--null`, which BusyBox grep rejects, so every hooked grep exits 2**
  *Symptoms*: ## Summary  On a system whose `grep` is BusyBox (Alpine and many slim images) and with no ripgrep installed, every `rtk grep` fails with exit 2. RTK always adds `--null` to the grep it runs, and BusyBox grep has no such option.  The Claude Code hook rewrites the agent's `grep` commands to `rtk grep`, so on these systems every grep the agent runs fails because of RTK, while the raw command works. RTK should never block a command.  Same result on v1.2.0, and it was already the case on v1.1.0.  ## Reproduce  ```sh docker run --rm -it alpine:3.20 sh apk add curl ca-certificates curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh export PATH="$HOME/.local/bin:$PATH" mkdir /tmp/r && cd /tmp/r && echo needle > a.txt  grep -rn needle .                  # ./a.txt:1:needle   (exit 0) rtk grep -rn needle .              # fails             (exit 2) rtk grep needle a.txt              # fails the same way rtk rewrite "grep -rn needle ."    # rtk grep -rn needle .   <- what the hook sends the agent to ```  Output of both `rtk grep` commands:  ``` /bin/grep: unrecognized option: null BusyBox v1.36.1 (2025-11-23 14:32:18 UTC) multi-call binary.  Usage: grep [-HhnlLoqvsrRiwFE] [-m N] [-A|B|C N] { PATTERN | -e PATTERN... | -f FILE... } [FILE]... ```  Tested with rtk 1.2.1 (aarch64-unknown-linux-musl, from install.sh) on alpine:3.20.  ## Expected  `rtk grep` returns the matches, filtered or not. If the grep engine does not support the flags RTK adds, RTK fal

- **Issue #5133** (2026-11-28): **fix(hook): pass `--` to rtk rewrite in every delegate**
  *Symptoms*: ## Summary  Every delegate that hands a command to `rtk rewrite` now ends the option list with `--` first, so a command that reads as an option of `rtk rewrite` itself (`--help`, `-h`) reaches it as the positional command instead of being parsed by clap.  Before, `rtk rewrite "--help"` printed usage text and exited 0, which is the "rewrite, allowed" answer, so the delegate handed the usage text to the shell as the command (and the Claude Code / Cursor shell hooks marked it auto-allowed). With `--`, the same command exits non-zero with no stdout, which every delegate already treats as pass-through.  The six call sites listed in the issue:  - `hooks/pi/rtk.ts` (`pi.exec`) - `hooks/hermes/rtk-rewrite/__init__.py` (`subprocess.run`) - `openclaw/index.ts` (`execFileSync`) - `hooks/claude/rtk-rewrite.sh`, `hooks/cursor/rtk-rewrite.sh`, `.claude/hooks/rtk-rewrite.sh`  `--` is clap's own end-of-options marker, so the change works on every rtk version that has `rewrite` (the hooks' 0.23.0 version guard is unaffected).  The Pi extension's content changed, so its new hash is appended to `KNOWN_PI_PLUGIN_HASHES`; earlier hashes stay, so installs of the previous stock extension are still recognised and upgraded.  Closes #5127  ## Test plan  New integration test `tests/rewrite_delegates_test.rs`:  - `every_rewrite_delegate_ends_options_before_the_command` reads the six delegates and requires the `--` form in each. Before the fix it failed listing all six files; after, it passes. - `rewrite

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

### Incident Patch 1: `bec5b70b` (2026-11-30)
**Commit Message**: Merge pull request #4653 from KuSh/fix/atomic-write-keep-mode

fix(init): keep an existing file's mode when rtk init rewrites it

**File**: `Cargo.toml` (modified, +4/-1)
```diff
@@ -95,8 +95,11 @@ libc = "0.2"
 
 [target.'cfg(windows)'.dependencies]
 windows-sys = { version = "0.61", features = [
-    "Win32_System_Console",
+    "Win32_Foundation",
     "Win32_Globalization",
+    "Win32_Security",
+    "Win32_Security_Authorization",
+    "Win32_System_Console",
 ] }
 
 # musl's built-in malloc makes ~1,700 mmap/munmap calls and ~8,000 extra page
```

**File**: `docs/guide/getting-started/supported-agents.md` (modified, +2/-2)
```diff
@@ -259,11 +259,11 @@ Restart Codex after installation. Project-scoped hooks must be trusted when Code
 
 Project-scoped install writes `RTK.md` to the project root, a name RTK does not own there, so it marks the files it wrote. An `RTK.md` is RTK's when it carries that marker, when it opens with the heading RTK wrote before the marker existed, or when it is byte-for-byte one of the payloads RTK shipped in between: install replaces it and uninstall removes it. Any other `RTK.md` is yours — install moves it to `RTK.md.bak` (numbered if that name is taken) and says so, and uninstall keeps it and tells you where it is. In global scope `RTK.md` lives in `$CODEX_HOME` and is always RTK's.
 
-Project-scoped install also refuses, without writing anything, when `.codex/hooks.json` or the `hooks.json.bak` it would write beside it resolves outside the project through a symlink, since registering a hook there would run commands from a directory you never named. Uninstall leaves such a hook registered rather than reaching outside for it, and says so. Use the global scope, with `$CODEX_HOME` set if you want a different directory, to configure Codex outside the project.
+Project-scoped install also refuses, without writing anything, when `.codex/hooks.json` resolves outside the project through a symlink, since registering a hook there would run commands from a directory you never named. Uninstall leaves such a hook registered rather than reaching outside for it, and says so. A `hooks.json.bak` link is replaced by the backup rather than followed, so nothing is written through it. Use the global scope, with `$CODEX_HOME` set if you want a different directory, to configure Codex outside the project.
 
 `AGENTS.md` and `RTK.md` are not restricted this way, and git stores symlinks, so a repository you clone can ship either as a link pointing outside the clone.
 
-A symlinked `AGENTS.md` is followed and left in place: install appends its `@RTK.md` line to whatever the link names, wherever that is, and the file it rewrites ends up owned by you and readable only by you. That line is inert text, unlike `.codex/hooks.json`, which registers a hook that runs shell commands.
+A symlinked `AGENTS.md` is followed and left in place: install appends its `@RTK.md` line to whatever the link names, wherever that is, and the file it rewrites keeps who may read and write it, except that it becomes yours if someone else owned it. That line is inert text, unlike `.codex/hooks.json`, which registers a hook that runs shell commands.
 
 A symlinked `RTK.md` depends on what it points at. If the target is not one RTK wrote, the link itself is moved to `RTK.md.bak` and a fresh file takes its place, so nothing outside is touched. If the target is one RTK wrote — a shared or global `RTK.md`, say — install follows the link and rewrites that file in full.
 
```

**File**: `src/core/README.md` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@ tracking before calling `stream::die_by_relayed_signal`.
 
 Domain-agnostic building blocks with **no knowledge of any specific command, hook, or agent**. If a module references "git", "cargo", "claude", or any external tool by name, it does not belong here. Core is a leaf in the dependency graph — it is consumed by all other components but imports from none of them.
 
-Owns: configuration loading, token tracking persistence, the SQLite open and migrations shared by the tracking and recall databases, TOML filter engine, tee output recovery, display formatting, explicit shell/direct command construction, telemetry, per-request HTTP settings (`http.rs`: timeout, direct connection to this machine), and shared utilities.
+Owns: configuration loading, token tracking persistence, the SQLite open and migrations shared by the tracking and recall databases, TOML filter engine, tee output recovery, display formatting, explicit shell/direct command construction, telemetry, per-request HTTP settings (`http.rs`: timeout, direct connection to this machine), the access a replaced file keeps (`file_access`), and shared utilities.
 
 Does **not** own: command-specific filtering logic (that's `cmds/`), hook lifecycle management (that's `src/hooks/`), or analytics dashboards (that's `analytics/`).
 
```

**File**: `src/core/file_access.rs` (added, +954/-0)
```diff
@@ -0,0 +1,954 @@
+//! Who can reach a file: its rwx bits, owner and group on Unix, with its ACL on
+//! Linux and macOS; its DACL and owner on Windows.
+//!
+//! A file replaced by renaming a new one over it ends up with the new one's: the
+//! creating process's group and whatever ACL the directory hands down, with the
+//! temp file's mode. [`FileAccess`] carries the replaced file's over, so the
+//! rewrite neither narrows nor widens who can read it.
+
+use anyhow::{Context, Result};
+use std::fs::{self, File};
+use std::io;
+#[cfg(unix)]
+use std::os::unix::fs::{MetadataExt, PermissionsExt};
+use std::path::Path;
+
+/// Who may reach the file being replaced, to carry onto the new one.
+pub struct FileAccess {
+    #[cfg(unix)]
+    owner: Option<(u32, u32)>,
+    /// The group must come back exactly. Not when it carries no access of its
+    /// own (see [`group_carries_access`]), nor for a file RTK makes owner-only
+    /// because it could not read it, whose group no one but its owner can use.
+    #[cfg(unix)]
+    exact_group: bool,
+    #[cfg(unix)]
+    mode: u32,
+    #[cfg(target_os = "linux")]
+    acl: Option<Vec<u8>>,
+    #[cfg(target_os = "macos")]
+    acl: Option<macos::Acl>,
+    #[cfg(windows)]
+    security: Option<windows::Security>,
+}
+
+impl FileAccess {
+    /// The access of the file at `path` to carry onto the one replacing it, or
+    /// `None` when there is no file to replace (missing, or a link that loops).
+    /// On Unix a file RTK or its owner cannot read, or that cannot be stat'd,
+    /// has no access worth keeping: see [`FileAccess::owner_only`].
+    pub fn for_replaced(path: &Path) -> Result<Option<Self>> {
+        Self::for_replaced_with(path, fs::metadata(path))
+    }
+
+    /// [`FileAccess::for_replaced`] given how stat'ing `path` went.
+    fn for_replaced_with(path: &Path, stat: io::Result<fs::Metadata>) -> Result<Option<Self>> {
+        let meta = match stat {
+            Ok(meta) => meta,
+            Err(error) if error.kind() == io::ErrorKind::NotFound => return Ok(None),
+            #[cfg(unix)]
+            Err(error) if error.raw_os_error() == Some(libc::ELOOP) => return Ok(None),
+            Err(_) => return Ok(Some(Self::owner_only(None))),
+        };
+        #[cfg(unix)]
+        if !readable(path, &meta) {
+            return Ok(Some(Self::owner_only(Some(&meta))));
+        }
+        #[cfg(not(unix))]
+        let _ = (path, &meta);
+        #[cfg(unix)]
+        let mode = meta.mode() & 0o777;
+        #[cfg(target_os = "linux")]
+        let acl = linux::read_acl(path).context("Failed to read the file's ACL")?;
+        #[cfg(target_os = "linux")]
+        let has_acl = acl.is_some();
+        #[cfg(all(unix, not(target_os = "linux")))]
+        let has_acl = false;
+        Ok(Some(Self {
+            #[cfg(unix)]
+            owner: Some((meta.uid(), meta.gid())),
+            #[cfg(unix)]
+            exact_group: group_carries_access(mode, has_acl),
+            #[cfg(unix)]
+            mode,
+            #[cfg(target_os = "linux")]
+            acl,
+            #[cfg(target_os = "macos")]
+            acl: macos::read_acl(path).context("Failed to read the file's ACL")?,
+            #[cfg(windows)]
+            security: windows::read(path)
+                .context("Failed to read the file's security descriptor")?,
+        }))
+    }
+
+    /// Only the new file's owner may read and write it: 0600 without the ACL its
+    /// directory hands down, with the replaced file's owner and group where the
+    /// process may set them, so its owner is RTK's user when it cannot. Windows
+    /// has no such floor: the new file keeps what its directory hands down.
+    fn owner_only(meta: Option<&fs::Metadata>) -> Self {
+        #[cfg(not(unix))]
+        let _ = meta;
+        Self {
+            #[cfg(unix)]
+            owner: meta.map(|meta| (meta.uid(), meta.gid())),
+            #[cfg(unix)]
+            exact_group: false,
+            #[cfg(unix)]
+            mode: 0o600,
+            #[cfg(target_os = "linux")]
+            acl: None,
+            #[cfg(target_os = "macos")]
+            acl: None,
+            #[cfg(windows)]
+            security: None,
+        }
+    }
+
+    /// The permissions to create the temp file with, before the umask:
+    /// owner-only while it replaces a file, so the content is never readable by
+    /// more users than that file and a refused chmod leaves it so; a new file's
+    /// otherwise.
+    #[cfg(unix)]
+    pub fn temp_permissions(replacing: bool) -> fs::Permissions {
+        fs::Permissions::from_mode(if replacing { 0o600 } else { 0o666 })
+    }
+
+    /// Before any content is written, so a file whose access cannot be copied is
+    /// refused before any work: the group and owner, then the ACL or DACL, which
+    /// replaces what the directory handed down. A Linux ACL carries the mode, so
+    /// the file goes back to owner-only until [`FileAccess::after_write`]: that
+    ///
```

**File**: `src/core/mod.rs` (modified, +1/-0)
```diff
@@ -10,6 +10,7 @@ pub mod config;
 pub mod constants;
 pub mod db;
 pub mod display_helpers;
+pub mod file_access;
 pub mod filter;
 pub mod guard;
 pub mod http;
```

**File**: `src/core/test_isolation/mod.rs` (modified, +12/-0)
```diff
@@ -119,6 +119,18 @@ pub fn with_agent_dir<R>(tmp: &Path, var: &str, dir: &Path, f: impl FnOnce() ->
     with_root(&home, || user_env::with_path(var, Some(dir), f))
 }
 
+/// What `id` prints with `flag` (such as `-u` or `-G`), or `None` when it
+/// cannot run or fails.
+#[cfg(unix)]
+pub fn id(flag: &str) -> Option<String> {
+    Command::new("id")
+        .arg(flag)
+        .output()
+        .ok()
+        .filter(|out| out.status.success())
+        .map(|out| String::from_utf8_lossy(&out.stdout).into_owned())
+}
+
 /// Whether `path` lies inside the scratch directory, as spelt or with links
 /// resolved: the working directory comes back resolved (`/private/var/…` on
 /// macOS), while the scratch path is spelt as the temporary directory was.
```

**File**: `src/hooks/hook_cmd.rs` (modified, +29/-33)
```diff
@@ -157,15 +157,22 @@ fn heal_legacy_copilot_configs() -> Vec<std::path::PathBuf> {
     use super::constants::{COPILOT_HOOK_FILE, GITHUB_DIR, HOOKS_SUBDIR};
 
     let mut healed = Vec::new();
-    let project = std::path::Path::new(GITHUB_DIR)
-        .join(HOOKS_SUBDIR)
-        .join(COPILOT_HOOK_FILE);
-    if heal_legacy_hook_file(&project) {
+    let github = user_dirs::in_working_dir(GITHUB_DIR);
+    let hooks_dir = github.join(HOOKS_SUBDIR);
+    let project = hooks_dir.join(COPILOT_HOOK_FILE);
+    // A project config reached through a symlink came with the repository:
+    // reading it could block on whatever the link names, and healing it would
+    // write there.
+    if !github.is_symlink()
+        && !hooks_dir.is_symlink()
+        && std::fs::symlink_metadata(&project).is_ok_and(|meta| meta.is_file())
+        && heal(&project)
+    {
         healed.push(project);
     }
     if let Ok(dir) = super::init::copilot_user_dir() {
         let global = dir.join(HOOKS_SUBDIR).join(COPILOT_HOOK_FILE);
-        if heal_legacy_hook_file(&global) {
+        if std::fs::metadata(&global).is_ok_and(|meta| meta.is_file()) && heal(&global) {
             healed.push(global);
         }
     }
@@ -185,18 +192,19 @@ fn legacy_camelcase_entry() -> Value {
     }])
 }
 
-fn heal_legacy_hook_file(path: &std::path::Path) -> bool {
-    let Ok(raw) = std::fs::read_to_string(path) else {
-        return false;
-    };
-    let Ok(mut config) = serde_json::from_str::<Value>(&raw) else {
-        return false;
-    };
-    let Some(hooks) = config.get("hooks").and_then(|h| h.as_object()) else {
-        return false;
-    };
+/// Rewrite `path` without the stale camelCase entry, when it holds one.
+fn heal(path: &std::path::Path) -> bool {
+    healed_config(path).is_some_and(|content| super::init::atomic_write(path, &content).is_ok())
+}
+
+/// The content `path` heals to, when it holds rtk's stale camelCase entry next
+/// to the current one.
+fn healed_config(path: &std::path::Path) -> Option<String> {
+    let raw = std::fs::read_to_string(path).ok()?;
+    let mut config = serde_json::from_str::<Value>(&raw).ok()?;
+    let hooks = config.get("hooks").and_then(|h| h.as_object())?;
     if hooks.get("preToolUse") != Some(&legacy_camelcase_entry()) {
-        return false;
+        return None;
     }
     let pascalcase_still_registered = hooks
         .get("PreToolUse")
@@ -207,31 +215,19 @@ fn heal_legacy_hook_file(path: &std::path::Path) -> bool {
                 .any(|e| e.get("command").and_then(|c| c.as_str()) == Some("rtk hook copilot"))
         });
     if !pascalcase_still_registered {
-        return false;
+        return None;
     }
-    let Some(hooks) = config.get_mut("hooks").and_then(|h| h.as_object_mut()) else {
-        return false;
-    };
+    let hooks = config.get_mut("hooks").and_then(|h| h.as_object_mut())?;
     hooks.shift_remove("preToolUse");
 
     let stock = serde_json::from_str::<Value>(super::init::COPILOT_HOOK_JSON).ok();
-    let content = if stock.is_some_and(|s| s == config) {
+    Some(if stock.is_some_and(|s| s == config) {
         super::init::COPILOT_HOOK_JSON.to_string()
     } else {
-        let Ok(mut pretty) = serde_json::to_string_pretty(&config) else {
-            return false;
-        };
+        let mut pretty = serde_json::to_string_pretty(&config).ok()?;
         pretty.push('\n');
         pretty
-    };
-    let tmp = path.with_extension(format!("heal.{}", std::process::id()));
-    std::fs::write(&tmp, content)
-        .and_then(|()| std::fs::rename(&tmp, path))
-        .map_err(|_| {
-            // Cleanup of our own temp file after a failed atomic write.
-            let _ = std::fs::remove_file(&tmp); // nosemgrep: filesystem-deletion
-        })
-        .is_ok()
+    })
 }
 
 /// The decision every hook applies -- [`decision::decide_for_agent_at`] -- plus
```

**File**: `src/hooks/init/claude.rs` (modified, +41/-9)
```diff
@@ -400,8 +400,8 @@ fn patch_settings_json_command(
     super::ensure_parent_dir(&settings_path)?;
     // Backup original
     if settings_path.exists() {
-        let backup_path = settings_path.with_extension("json.bak");
-        fs::copy(&settings_path, &backup_path)
+        let backup_path = backup_path_for(&settings_path);
+        replace_backup(&settings_path, &backup_path)
             .with_context(|| format!("Failed to backup to {}", backup_path.display()))?;
         if verbose > 0 {
             eprintln!("Backup: {}", backup_path.display());
@@ -412,11 +412,9 @@ fn patch_settings_json_command(
     atomic_write(&settings_path, &serialized)?;
 
     println!("\n  {}: hook added", settings_path.display());
-    if settings_path.with_extension("json.bak").exists() {
-        println!(
-            "  Backup: {}",
-            settings_path.with_extension("json.bak").display()
-        );
+    let backup_path = backup_path_for(&settings_path);
+    if backup_path.exists() {
+        println!("  Backup: {}", backup_path.display());
     }
     if include_opencode {
         println!("  Restart Claude Code and OpenCode. Test with: git status");
@@ -868,8 +866,8 @@ fn remove_legacy_settings_entries(ctx: InitContext) -> Result<()> {
     }
 
     // Backup before modifying
-    let backup_path = settings_path.with_extension("json.bak");
-    fs::copy(&settings_path, &backup_path)
+    let backup_path = backup_path_for(&settings_path);
+    replace_backup(&settings_path, &backup_path)
         .with_context(|| format!("Failed to backup to {}", backup_path.display()))?;
 
     let serialized =
@@ -1797,6 +1795,40 @@ mod tests {
         });
     }
 
+    #[cfg(unix)]
+    #[test]
+    fn test_settings_json_rewrites_replace_a_read_only_backup() {
+        let tmp = test_isolation::tempdir();
+        with_claude_dir_override(&tmp, |dir| {
+            let path = dir.join(SETTINGS_JSON);
+            let backup = path.with_extension("json.bak");
+            let legacy = r#"{"hooks":{"PreToolUse":[{"matcher":"Bash","hooks":[{"type":"command","command":"/home/u/.claude/hooks/rtk-rewrite.sh"}]}]}}"#;
+            fs::write(&path, legacy).expect("seed settings.json");
+            if !seed_read_only(&backup, "older") {
+                return;
+            }
+
+            remove_legacy_settings_entries(InitContext::default())
+                .expect("remove the legacy entry");
+            assert_eq!(fs::read_to_string(&backup).expect("read backup"), legacy);
+
+            let cleaned = fs::read_to_string(&path).expect("read settings.json");
+            assert!(seed_read_only(&backup, "older"));
+            assert!(matches!(
+                patch_settings_json_command(
+                    CLAUDE_HOOK_COMMAND,
+                    PatchMode::Auto,
+                    false,
+                    InitContext::default(),
+                    HookInstallScope::UserGlobal,
+                )
+                .expect("add the hook"),
+                PatchResult::Patched
+            ));
+            assert_eq!(fs::read_to_string(&backup).expect("read backup"), cleaned);
+        });
+    }
+
     #[test]
     fn test_global_default_mode_creates_missing_claude_dir() {
         let tmp = test_isolation::tempdir();
```

---

### Incident Patch 2: `96d6ff30` (2026-11-30)
**Commit Message**: Merge pull request #5287 from zhiwuyazhe-fjr/codex/fix-5282-unclassified-logs

fix(log): count and sample lines without a severity

**File**: `src/cmds/system/log_cmd.rs` (modified, +64/-0)
```diff
@@ -3,6 +3,7 @@
 use crate::core::guard::never_worse;
 use crate::core::tracking;
 use crate::core::truncate::{CAP_WARNINGS, reduced};
+use crate::core::utils::truncate;
 use anyhow::Result;
 use regex::Regex;
 use std::collections::HashMap;
@@ -70,6 +71,10 @@ fn analyze_logs(content: &str) -> String {
     let mut info_counts: HashMap<String, usize> = HashMap::new();
     let mut unique_errors: Vec<String> = Vec::new();
     let mut unique_warnings: Vec<String> = Vec::new();
+    let mut unclassified_count = 0;
+    let mut examples = Vec::new();
+    // Leave room for error and warning details when the log is mostly routine output.
+    const MAX_OTHER_EXAMPLES: usize = reduced(CAP_WARNINGS, 7);
 
     // Use module-level LazyLock regexes for normalization
 
@@ -105,6 +110,11 @@ fn analyze_logs(content: &str) -> String {
             *count += 1;
         } else if line_lower.contains("info") {
             *info_counts.entry(normalized).or_insert(0) += 1;
+        } else if !line.trim().is_empty() {
+            unclassified_count += 1;
+            if examples.len() < MAX_OTHER_EXAMPLES && !examples.contains(&line) {
+                examples.push(line);
+            }
         }
     }
 
@@ -125,6 +135,19 @@ fn analyze_logs(content: &str) -> String {
         warn_counts.len()
     ));
     result.push(format!("   [info] {} info messages", total_info));
+    if unclassified_count > 0 {
+        let unit = if unclassified_count == 1 {
+            "line"
+        } else {
+            "lines"
+        };
+        result.push(format!(
+            "   [other] {unclassified_count} unclassified {unit}"
+        ));
+        for line in examples {
+            result.push(format!("      {}", truncate(line, 100)));
+        }
+    }
     result.push(String::new());
 
     // Errors with counts
@@ -234,6 +257,47 @@ fn normalize_log_line(
 mod tests {
     use super::*;
 
+    #[test]
+    fn unclassified_lines_are_counted_with_distinct_bounded_examples() {
+        let mut log = String::new();
+        for id in 1..=40 {
+            log.push_str(&format!("api-log-line\nrequest served id={id}\n"));
+        }
+        let result = run_stdin_str(&log);
+        assert!(
+            result.ends_with(concat!(
+                "   [other] 80 unclassified lines\n",
+                "      api-log-line\n",
+                "      request served id=1\n",
+                "      request served id=2\n",
+            )),
+            "{result}"
+        );
+        assert!(result.len() < log.len());
+    }
+
+    #[test]
+    fn unclassified_examples_are_truncated_only_past_100_characters() {
+        let at_limit = "é".repeat(100);
+        let over_limit = "界".repeat(101);
+        let result = run_stdin_str(&format!("{at_limit}\n{over_limit}\n"));
+        let expected = format!("      {at_limit}\n      {}...\n", "界".repeat(97));
+        assert!(result.ends_with(&expected), "{result}");
+    }
+
+    #[test]
+    fn unclassified_lines_in_mixed_logs_exclude_blank_lines() {
+        let result = run_stdin_str("INFO ready\nWARN retry\nERROR timeout\n\n  \nworker stopped\n");
+        assert!(result.contains("1 info messages"));
+        assert!(result.contains("1 warnings"));
+        assert!(result.contains("1 errors"));
+        assert!(
+            result.contains("   [other] 1 unclassified line\n      worker stopped\n"),
+            "{result}"
+        );
+        assert!(!run_stdin_str(" \nINFO ready\n").contains("unclassified"));
+    }
+
     #[test]
     fn test_analyze_logs() {
         let logs = r#"
```

---

### Incident Patch 3: `7ed9902b` (2026-11-30)
**Commit Message**: Merge pull request #4442 from ragen1337/fix/jest-keep-run-flag-value

fix(jest): only drop run when it's the first arg

**File**: `src/cmds/js/vitest_cmd.rs` (modified, +35/-4)
```diff
@@ -237,6 +237,13 @@ fn vitest_invocation(args: &[String]) -> TestInvocation {
 }
 
 fn jest_invocation(args: &[String]) -> TestInvocation {
+    // jest has no `run` subcommand and would read a leading `run` as a path
+    // pattern; rtk drops it by the same convention as the `jest run` rewrite
+    // rule. A later `run` is forwarded: a flag value (`-t run`) or a pattern.
+    let args = match args.split_first() {
+        Some((first, rest)) if first == "run" => rest,
+        _ => args,
+    };
     let mut effective = vec![
         // Force non-watch mode
         "--no-watch".to_string(),
@@ -256,10 +263,7 @@ fn jest_invocation(args: &[String]) -> TestInvocation {
 }
 
 fn should_skip_jest_arg(arg: &str) -> bool {
-    arg == "run"
-        || arg.starts_with("--json")
-        || arg.starts_with("--reporter")
-        || arg.starts_with("--watch")
+    arg.starts_with("--json") || arg.starts_with("--reporter") || arg.starts_with("--watch")
 }
 
 fn run_framework_test(invocation: TestInvocation, verbose: u8) -> Result<i32> {
@@ -482,6 +486,33 @@ mod tests {
         );
     }
 
+    #[test]
+    fn test_jest_invocation_keeps_run_after_first_arg() {
+        let invocation = jest_invocation(&args(&["-t", "run", "src/ok.test.js"]));
+
+        assert_eq!(
+            invocation.args,
+            args(&["--no-watch", "--json", "-t", "run", "src/ok.test.js"])
+        );
+
+        let invocation = jest_invocation(&args(&["run", "-t", "run"]));
+
+        assert_eq!(
+            invocation.args,
+            args(&["--no-watch", "--json", "-t", "run"])
+        );
+
+        // Only the raw first argument is checked, before skipped flags are removed.
+        let invocation = jest_invocation(&args(&["--watch", "run"]));
+
+        assert_eq!(invocation.args, args(&["--no-watch", "--json", "run"]));
+
+        // Only the first leading `run` is dropped, not every leading `run`.
+        let invocation = jest_invocation(&args(&["run", "run"]));
+
+        assert_eq!(invocation.args, args(&["--no-watch", "--json", "run"]));
+    }
+
     #[test]
     fn test_vitest_parser_json() {
         let json = r#"{
```

#### Recent Merged Pull Requests:
- **PR #5365** (2026-11-30): chore(master): release 1.3.0 (@rtk-release-bot[bot])
- **PR #5316** (closed): test(git): compare the malformed-limit error with what this git printed (@bharvey42)
- **PR #5313** (2026-11-27): fix: regressions found while testing the release candidate (@aeppling)
- **PR #5308** (2026-11-27): fix(search): keep the filename prefix when -d read or -d skip follows -r (@aeppling)
- **PR #5293** (2026-11-28): chore(deps): bump toml_edit from 0.22.27 to 0.25.19+spec-1.1.0 (@dependabot[bot])
- **PR #5292** (2026-11-28): chore(deps): bump rusqlite from 0.42.0 to 0.43.0 (@dependabot[bot])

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

## X. Empirical Invariant Guard in Cargo.toml

**RULE**:
When implementing operations in `Cargo.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rtk-ai/rtk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bec5b70b`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    "Win32_Foundation",
    "Win32_Security",
    "Win32_Security_Authorization",
    "Win32_System_Console",
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    "Win32_System_Console",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bec5b70b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
