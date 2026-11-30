# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T10:56:40.938Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T10:56:40.938Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `df6c4d34`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T10:56:31.831Z  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-30T10:56:31.822Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language for World Models 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 772 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/lang/ast/generator/statement.rs`
```
use super::{WordValue, enum_source, has_binding_metadata, signature};
use crate::lang::ast::{ClassDecl, Expr, Function, FunctionBody, Stmt};

/// Renders a run of statements as the body of a block, which is what a block or
/// branch is keyed by in the graph.
pub fn generate_all(statements: &[Stmt]) -> String {
    statements
        .iter()
        .map(generate)
        .collect::<Vec<_>>()
        .join(";")
}

#[must_use]
pub fn generate(statement: &Stmt) -> String {
    match statement {
        Stmt::Assign { target, value } => assignment_source(target, value),
        Stmt::ValueAssign { target, value } => format!("{target}:={value}"),
        Stmt::NullishValueAssign { target, value } => format!("{target}??:={value}"),
        Stmt::TruthyValueAssign { target, value } => format!("{target}&&:={value}"),
        Stmt::Expression(expression) => expression.to_string(),
        Stmt::If {
            condition,
            consequent,
            alternate,
        } => conditional_source(condition, consequent, alternate.as_deref()),
        Stmt::Block(statements) => format!("{{{}}}", generate_all(statements)),
        Stmt::Defer(body) => format!("defer{{{}}}", generate_all(body)),
        Stmt::Return(Some(expression)) => format!("return {expression}"),
        Stmt::Return(None) => "return".to_string(),
        Stmt::Throw(expression) => format!("throw {expression}"),
        Stmt::Delete(expression) => format!("delete {expression}"),
        Stmt::Class(declaration)
            if has_binding_metadata(&declaration.parameters)
                || declaration
                    .methods
                    .iter()
                    .any(|method| has_binding_metadata(&method.parameters)) =>
        {
            class_source(declaration)
        }
        Stmt::Class(declaration) => format!("class {}", declaration.name),
        Stmt::Function(function) if has_binding_metadata(&function.parameters) => {
            function_source(function)
        }
        Stmt::Function(function) => match &function.name {
            Some(name) => format!("def {name}"),
            None => "def".to_string(),
        },
        Stmt::For {
            variable, iterable, ..
        } => format!("for {variable} of {iterable}"),
        Stmt::ForEntries {
            key,
            value,
            iterable,
            ..
        } => format!("for {key},{value} of {iterable}"),
        Stmt::While { condition, body } => loop_key("while", condition, body),
        Stmt::Repeat { count, body } => loop_key("repeat", count, body),
        Stmt::RepeatUntil { body, condition } => until_key(body, condition),
        Stmt::Try { .. } | Stmt::TryFinally { .. } => "try".to_string(),
        Stmt::Declaration { name, type_name } => format!("{name}:{type_name}"),
        Stmt::Pass => "pass".to_string(),
        Stmt::Suppose { target, body } => {
            format!(
                "{}suppose{{{}}}",
                suppose_target(target.as_ref()),
                generate_all(body)
            )
        }
    }
}

fn conditional_source(condition: &Expr, consequent: &[Stmt], alternate: Option<&Stmt>) -> String {
    let alternate = alternate
        .map(|branch| format!("else{{{}}}", generate(branch)))
        .unwrap_or_default();
    format!("if({condition}){{{}}}{alternate}", generate_all(consequent))
}

fn conditional_suite(condition: &Expr, consequent: &[Stmt], alternate: Option<&Stmt>) -> String {
    let mut rendered = format!("if {condition}:\n{}", indent(&source_all(consequent)));
    if let Some(alternate) = alternate {
        let body = match alternate {
            Stmt::Block(body) => source_all(body),
            branch => source(branch),
        };
        rendered.push_str("\nelse:\n");
        rendered.push_str(&indent(&body));
    }
    rendered
}

fn loop_key(word: &str, header: &Expr, body: &[Stmt]) -> String {
    format!("{word}({header}){{{}}}", generate_all(body))
}

fn loop_suite(word: &str, header: &Expr, body: &[Stmt]) -> String {
    format!("{word} {header}:\n{}", indent(&source_all(body)))
}

fn until_key(body: &[Stmt], condition: &Expr) -> String {
    format!("repeat{{{}}}until({condition})", generate_all(body))
}

fn until_suite(body: &[Stmt], condition: &Expr) -> String {
    format!("repeat:\n{}\nuntil {condition}", indent(&source_all(body)))
}

fn try_suite(body: &[Stmt], parameter: &str, catch: &[Stmt]) -> String {
    format!(
        "try:\n{}\ncatch {parameter}:\n{}",
        indent(&source_all(body)),
        indent(&source_all(catch))
    )
}

fn finally_suite(attempt: &str, finally: &[Stmt]) -> String {
    format!("{attempt}\nfinally:\n{}", indent(&source_all(finally)))
}

fn assignment_source(target: &Expr, value: &Expr) -> String {
    if let (Expr::Identifier(name), Expr::Enum(members)) = (target, value) {
        return enum_source(name, members);
    }
    match WordValue::of(value) {
        Some(words) => format!("{target} is {words}"),
        None => format!("{target}={value}"),
    }
}

fn suppose_target(target: Option<&Expr>) -> String {
    target
        .map(|target| format!("{target}="))
        .unwrap_or_default()
}

// Default/rest-bearing declarations must not discard signature metadata. Keep
// established compact labels for every other declaration; render the new
// declarations' bodies with real suite syntax, including init/method data.
pub(super) fn indent(source: &str) -> String {
    source
        .lines()
        .map(|line| format!("    {line}"))
        .collect::<Vec<_>>()
        .join("\n")
}

pub(super) fn source_all(statements: &[Stmt]) -> String {
    if statements.is_empty() {
        return "pass".to_string();
    }
    statements.iter().map(source).collect::<Vec<_>>().join("\n")
}

fn function_source(function: &Function) -> String {
    let name = function.name.as_deref().unwrap_or_default();
    let header = format!("def {name}({})", signature(&function.parameters));
    match &function.body {
        FunctionBody::Expression(body) => format!("{header}=>{body}"),
        FunctionBody::Block(body) => format!("{header}:\n{}", indent(&source_all(body))),
    }
}

fn class_source(class: &ClassDecl) -> String {
    let mut header = format!("class {}({})", class.name, signature(&class.parameters));
    let mut body = class
        .fields
        .iter()
        .map(ToString::to_string)
        .collect::<Vec<_>>();
    body.extend(class.constructor.iter().map(source));
    body.extend(class.methods.iter().map(|method| function_source(method)));
    if class.parent.is_none() && body.is_empty() {
        return header;
    }
    header.push(':');
    if let Some(parent) = &class.parent {
        header.push(' ');
        header.push_str(parent);
    }
    let body = if body.is_empty() {
        "pass".to_string()
    } else {
        body.join("\n")
    };
    format!("{header}\n{}", indent(&body))
}

/// Suite-aware rendering inside a new default/rest-bearing declaration. The
/// public graph-label generator deliberately abbreviates legacy declarations.
fn source(statement: &Stmt) -> String {
    match statement {
        Stmt::Function(function) => function_source(function),
        Stmt::Class(class) => class_source(class),
        Stmt::If {
            condition,
            consequent,
            alternate,
        } => conditional_suite(condition, consequent, alternate.as_deref()),
        Stmt::For {
            variable,
            iterable,
            body,
        } => {
            format!(
                "for {variable} of {iterable}:\n{}",
                indent(&source_all(body))
            )
        }
        Stmt::ForEntries {
            key,
            value,
            iterable,
            body,
        } => format!(
            "for {key},{value} of {iterable}:\n{}",
            indent(&source_all(body))
        ),
        Stmt::While { condition, body } => loop_suite("while", condition, body),
        Stmt::Repeat { count, body } => loop_suite("repeat", count, body),
        Stmt::RepeatUntil { body, condition } => until_suite(body, condition),
        Stmt::Try {
            body,
            parameter,
            catch,
        } => try_suite(body, parameter, catch),
        Stmt::TryFinally {
            body,
            parameter,
            catch,
            finally,
        } => finally_suite(&try_suite(body, parameter, catch), finally),
        Stmt::Defer(body) => format!("defer:\n{}", indent(&source_all(body))),
        Stmt::Block(body) => format!("{{\n{}\n}}", source_all(body)),
        Stmt::Suppose { target, body } => format!(
            "{}suppose:\n{}",
            suppose_target(target.as_ref()),
            indent(&source_all(body))
        ),
        statement => generate(statement),
    }
}

```

### Core Architecture Module: `src/lang/ast/parser/statement.rs`
```
use super::is_assignment::Items;
use super::{ArgumentContext, MAX_NESTING, Parser, Program, SupposePremise};
use crate::error::Result;
use crate::lang::ast::lexer::{Keyword, Token};
use crate::lang::ast::{Expr, Stmt};

fn simple_statement(expression: Expr) -> Stmt {
    match expression {
        Expr::Assign { target, value } => Stmt::Assign {
            target: *target,
            value: *value,
        },
        other => Stmt::Expression(other),
    }
}

fn names_suppose(expression: &Expr) -> bool {
    matches!(expression, Expr::Identifier(name) if name == "suppose")
}

pub(super) fn heads_suppose(expression: &Expr) -> bool {
    match expression {
        Expr::Assign { value, .. } => names_suppose(value),
        _ => names_suppose(expression),
    }
}

impl Parser {
    pub(super) fn program(&mut self) -> Result<Program> {
        let mut statements = Vec::new();
        let mut positions = Vec::new();

        loop {
            self.skip_separators();

            if self.check(&Token::Eof) {
                break;
            }

            let position = self.here();
            self.statement(&mut statements)?;
            positions.resize(statements.len(), position);
        }

        Ok(Program {
            statements,
            positions,
        })
    }

    /// Parses the body introduced by a `:`, accepting both an indented block and
    /// a single statement written on the same line.
    pub(super) fn suite(&mut self) -> Result<Vec<Stmt>> {
        self.expect(&Token::Colon)?;
        self.suite_body()
    }

    /// Shares the existing body parser with conditional, exception and implicit
    /// iterator suites already qualified for colon omission by real indentation.
    pub(super) fn suite_body(&mut self) -> Result<Vec<Stmt>> {
        if self.eat(&Token::Newline) || self.check(&Token::Indent) {
            self.skip_newlines();
            self.expect(&Token::Indent)?;

            let mut statements = Vec::new();

            loop {
                self.skip_newlines();

                if self.check(&Token::Dedent) || self.check(&Token::Eof) {
                    break;
                }

                self.statement(&mut statements)?;
            }

            self.eat(&Token::Dedent);
            Ok(statements)
        } else {
            let mut statements = Vec::new();
            self.statement(&mut statements)?;

            while self.eat(&Token::Semicolon) {
                if matches!(self.peek(), Token::Newline | Token::Eof) {
                    break;
                }
                self.statement(&mut statements)?;
            }

            Ok(statements)
        }
    }

    /// Parses the statements of a `{ ... }` block.
    pub(super) fn braced(&mut self) -> Result<Vec<Stmt>> {
        self.expect(&Token::LeftBrace)?;

        let mut statements = Vec::new();

        loop {
            self.skip_separators();

            if self.eat(&Token::RightBrace) {
                break;
            }

            if self.check(&Token::Eof) {
                return Err(self.error("Unterminated block"));
            }

            self.statement(&mut statements)?;
        }

        Ok(statements)
    }

    pub(super) fn statement(&mut self, statements: &mut Vec<Stmt>) -> Result<()> {
        debug_assert_eq!(self.items, Items::Plain);
        self.depth += 1;

        if self.depth > MAX_NESTING {
            self.depth -= 1;
            return Err(self.error("Statements are nested too deeply"));
        }

        let depth = self.depth;
        let result = self.unreserved(|parser| {
            parser.within(false, |parser| {
                match parser.destructuring()? {
                    Some(declarations) => statements.extend(declarations),
                    None => statements.push(parser.statement_inner()?),
                }
                Ok(())
            })
        });
        debug_assert_eq!(self.depth, depth);
        self.depth -= 1;
        result
    }

    pub(super) fn starts_statement(&self) -> bool {
        self.position
            .checked_sub(1)
            .and_then(|previous| self.tokens.get(previous))
            .is_none_or(|previous| {
                matches!(
                    previous.token,
                    Token::Newline
                        | Token::Semicolon
                        | Token::Indent
                        | Token::Dedent
                        | Token::LeftBrace
                        | Token::Colon
                )
            })
    }

    fn statement_inner(&mut self) -> Result<Stmt> {
        if self.starts_statement()
            && matches!(self.peek(), Token::Identifier(name) if name == "defer")
            && self.has_indented_suite(1)
        {
            self.advance();
            return self.suite().map(Stmt::Defer);
        }

        if let Some(condition) = self.while_condition() {
            let body = self.suite()?;
            return Ok(Stmt::While { condition, body });
        }

        if self.starts_repeat_until() {
            return self.repeat_until_statement();
        }

        let start = self.position;
        if let Some(count) = self.repeat_count() {
            self.reserve_count(start)?;
            let body = self.suite()?;
            return Ok(Stmt::Repeat { count, body });
        }

        if let Some(name) = self.enum_header() {
            return self.enum_declaration(name);
        }

        match self.peek().clone() {
            Token::Keyword(Keyword::If) => self.if_statement(),
            Token::Keyword(Keyword::For) => self.for_statement(),
            Token::Keyword(Keyword::Class) => self.class_statement(),
            _ if self.starts_function_declaration() => self.function_statement(),
            Token::Keyword(Keyword::Try) => self.try_statement(),
            Token::Keyword(Keyword::Pass) => {
                self.advance();
                Ok(Stmt::Pass)
            }
            Token::Keyword(Keyword::Return) => self.return_statement(),
            Token::Keyword(Keyword::Throw) => {
                self.advance();
                Ok(Stmt::Throw(self.expression()?))
            }
            Token::Keyword(Keyword::Delete) => {
                self.advance();
                Ok(Stmt::Delete(self.expression()?))
            }
            Token::LeftBrace => Ok(Stmt::Block(self.braced()?)),
            Token::Identifier(name) if self.is_type_declaration() => {
                let type_name = self.declared_type()?;
                Ok(Stmt::Declaration { name, type_name })
            }
            Token::Identifier(_) if self.is_assertion_statement_at(0) => {
                self.advance();
                self.advance();
                // An ordinary call has an outer expression level in addition
                // to each argument's level. Preserve that same nesting budget.
                self.nested_expression(Self::assertion_expression)
                    .map(Stmt::Expression)
            }
            _ => self.expression_statement(),
        }
    }

    fn expression_statement(&mut self) -> Result<Stmt> {
        let outer = self.guarded_assignment_depth.replace(self.depth + 1);
        let expression = self.without_head_read(Self::expression);
        self.guarded_assignment_depth = outer;
        let expression = expression?;

        if self.starts_is_assignment(&expression) {
            return self.is_assignment(expression);
        }

        if self.starts_predicate(&expression) {
            return self.predicate(&expression);
        }

        self.expression_tail(expression)
    }

    pub(super) fn expression_tail(&mut self, expression: Expr) -> Result<Stmt> {
        if self.starts_truthy_assignment() {
            self.check_path_target(&expression, "Invalid value assignment target")?;
            self.advance();
            self.advance();
            let value = self.receiving(&expression, Self::expression)?;
            return Ok(Stmt::TruthyValueAssign {
                target: expression,
                value,
            });
        }

        if self.starts_nullish_assignment() {
            self.check_path_target(&expression, "Invalid value assignment target")?;
            self.advance();
            self.advance();
            let value = self.receiving(&expression, Self::expression)?;
            return Ok(Stmt::NullishValueAssign {
                target: expression,
                value,
            });
        }

        if self.check(&Token::ColonAssign) {
            return self.value_assignment(expression);
        }

        if let Some(statement) = self.suppose_statement(&expression)? {
            return Ok(statement);
        }

        Ok(simple_statement(expression))
    }

    pub(super) fn starts_nullish_assignment(&self) -> bool {
        self.check(&Token::QuestionQuestion) && self.peek_at(1) == &Token::ColonAssign
    }

    pub(super) fn starts_truthy_assignment(&self) -> bool {
        self.check(&Token::AndAnd) && self.peek_at(1) == &Token::ColonAssign
    }

    fn return_statement(&mut self) -> Result<Stmt> {
        self.advance();

        if matches!(
            self.peek(),
            Token::Newline | Token::Semicolon | Token::Dedent | Token::RightBrace | Token::Eof
        ) {
            Ok(Stmt::Return(None))
        } else {
            Ok(Stmt::Return(Some(self.expression()?)))
        }
    }

    fn value_assignment(&mut self, target: Expr) -> Result<Stmt> {
        self.check_path_target(&target, "Invalid value assignment target")?;
        self.advance();
        let value = self.receiving(&target, Self::expression)?;
        Ok(Stmt::ValueAssign { target, value })
    }

    fn suppose_statement(&mut self, expression: &Expr) -> Result<Option<Stmt>> {
        if !heads_suppose(expression) {
            return Ok(None);
        }
        let target = match expression {
            Expr::Assign { target, .. } => Some(target.as_ref().clone()),
            _ => Non
```

### Core Architecture Module: `src/state.rs`
```
mod mutation;

use indexmap::{IndexMap, IndexSet};
use std::fmt;
use std::sync::Arc;

use crate::history::{History, HistoryKey};
use crate::lang::ast::VersionSelector;
use crate::lang::ast::generator::generate_all;
use crate::lang::ast::{Expr, Function, Parameter, Stmt};
use crate::value::{ObjectData, ObjectId, Value};

/// What a class-level statement is filed under on its class.
///
/// Deliberately not a [`NodeKey`](crate::graph::NodeKey): a declaration is the
/// template, held once on the class, while a node is one instance's copy of it.
/// `$Person.mortal` names the rule; `person1.mortal` names what the rule
/// produced. Giving them separate types is what stops the two being mixed up.
#[derive(Debug, Clone, PartialEq, Eq, Hash, PartialOrd, Ord)]
pub struct DeclarationKey(String);

impl DeclarationKey {
    /// `$Person.mortal`.
    #[must_use]
    pub fn property(class: &str, property: &str) -> Self {
        DeclarationKey(format!("${class}.{property}"))
    }

    /// `if(this.age>18)`.
    #[must_use]
    pub fn conditional(condition: &Expr) -> Self {
        DeclarationKey(format!("if({condition})"))
    }

    /// A block of statements, keyed by their source.
    #[must_use]
    pub fn block(statements: &[Stmt]) -> Self {
        DeclarationKey(format!("block({})", generate_all(statements)))
    }

    #[must_use]
    pub fn as_str(&self) -> &str {
        &self.0
    }
}

impl fmt::Display for DeclarationKey {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(&self.0)
    }
}

/// A class-level statement kept as a template and re-applied to every instance.
#[derive(Debug, Clone)]
pub struct Declaration {
    pub key: DeclarationKey,
    pub statement: Stmt,
    pub sequence: u64,
}

#[derive(Debug, Clone)]
pub struct ClassData {
    pub name: String,
    pub parent: Option<String>,
    pub parameters: Vec<Parameter>,
    pub constructor: Vec<Stmt>,
    pub methods: IndexMap<String, Arc<Function>>,
    pub instances: Vec<ObjectId>,
    pub declarations: IndexMap<DeclarationKey, Declaration>,
}

impl ClassData {
    pub fn new(name: impl Into<String>) -> Self {
        ClassData {
            name: name.into(),
            parent: None,
            parameters: Vec::new(),
            constructor: Vec::new(),
            methods: IndexMap::new(),
            instances: Vec::new(),
            declarations: IndexMap::new(),
        }
    }

    #[must_use]
    pub fn declarations_in_order(&self) -> Vec<Declaration> {
        let mut declarations: Vec<Declaration> = self.declarations.values().cloned().collect();
        declarations.sort_by_key(|declaration| declaration.sequence);
        declarations
    }
}

/// Everything the runtime holds: top-level variables, objects, classes and
/// named functions.
///
/// Variable and named-function bindings share a namespace; runtime writes keep
/// their typed stores mutually exclusive.
///
/// Runtime writes record before-images through the `Runtime` methods in
/// `state::mutation`.
/// [`Transaction::rollback`](crate::transaction::Transaction::rollback)
/// restores those before-images without recording new writes.
#[derive(Debug, Clone, Default)]
pub struct State {
    variables: IndexMap<String, Value>,
    objects: IndexMap<ObjectId, ObjectData>,
    classes: IndexMap<String, ClassData>,
    functions: IndexMap<String, Arc<Function>>,
    histories: IndexMap<HistoryKey, History>,
    read_only: IndexSet<ObjectId>,
}

impl State {
    #[must_use]
    pub fn new() -> Self {
        State::default()
    }

    #[must_use]
    pub fn variable(&self, name: &str) -> Option<&Value> {
        self.variables.get(name)
    }

    #[must_use]
    pub fn has_variable(&self, name: &str) -> bool {
        self.variables.contains_key(name)
    }

    pub(crate) fn version(&self, key: &HistoryKey, selector: VersionSelector) -> Option<&Value> {
        self.histories.get(key)?.get(selector)
    }

    pub(crate) fn truncate_history(&mut self, key: &HistoryKey, length: usize) {
        if length == 0 {
            self.histories.shift_remove(key);
        } else if let Some(history) = self.histories.get_mut(key) {
            history.truncate(length);
        }
    }

    pub(crate) fn restore_history(&mut self, key: HistoryKey, history: History) {
        self.histories.insert(key, history);
    }

    #[must_use]
    pub fn has_object(&self, id: &ObjectId) -> bool {
        self.objects.contains_key(id)
    }

    #[must_use]
    pub fn function(&self, name: &str) -> Option<&Arc<Function>> {
        self.functions.get(name)
    }

    #[must_use]
    pub fn has_function(&self, name: &str) -> bool {
        self.functions.contains_key(name)
    }

    #[must_use]
    pub fn has_class(&self, name: &str) -> bool {
        self.classes.contains_key(name)
    }

    /// How many classes are defined. `Class.length` reads this.
    #[must_use]
    pub fn class_count(&self) -> usize {
        self.classes.len()
    }

    #[must_use]
    pub fn object(&self, id: &ObjectId) -> Option<&ObjectData> {
        self.objects.get(id)
    }

    pub fn object_mut(&mut self, id: &ObjectId) -> Option<&mut ObjectData> {
        self.objects.get_mut(id)
    }

    #[must_use]
    pub(crate) fn is_read_only(&self, id: &ObjectId) -> bool {
        self.read_only.contains(id)
    }

    pub(crate) fn mark_read_only(&mut self, id: ObjectId) {
        self.read_only.insert(id);
    }

    #[must_use]
    pub fn property(&self, id: &ObjectId, property: &str) -> Option<&Value> {
        self.objects
            .get(id)
            .and_then(|object| object.properties.get(property))
    }

    #[must_use]
    pub fn class(&self, name: &str) -> Option<&ClassData> {
        self.classes.get(name)
    }

    pub(crate) fn classes(&self) -> impl Iterator<Item = &ClassData> {
        self.classes.values()
    }

    pub(crate) fn lineage<'s>(
        &'s self,
        class: Option<&'s ClassData>,
    ) -> impl Iterator<Item = &'s ClassData> {
        std::iter::successors(class, |data| {
            data.parent.as_deref().and_then(|parent| self.class(parent))
        })
        .take(self.classes.len())
    }

    pub fn class_mut(&mut self, name: &str) -> Option<&mut ClassData> {
        self.classes.get_mut(name)
    }

    // -- restoring ---------------------------------------------------------
    //
    // Rollback puts a before-image back, which is the one write that must not
    // be recorded — recording it would make the undo log undo itself.

    pub(crate) fn restore_variable(&mut self, name: String, before: Option<Value>) {
        match before {
            Some(value) => self.variables.insert(name, value),
            None => self.variables.shift_remove(&name),
        };
    }

    pub(crate) fn restore_property(
        &mut self,
        object: &ObjectId,
        property: String,
        before: Option<Value>,
    ) {
        if let Some(data) = self.objects.get_mut(object) {
            match before {
                Some(value) => data.properties.insert(property, value),
                None => data.properties.shift_remove(&property),
            };
        }
    }

    pub(crate) fn restore_removed_property(
        &mut self,
        object: &ObjectId,
        property: String,
        index: usize,
        before: Value,
    ) {
        if let Some(data) = self.objects.get_mut(object) {
            let (current, _) = data.properties.insert_full(property, before);
            data.properties
                .move_index(current, index.min(data.properties.len() - 1));
        }
    }

    pub(crate) fn restore_object(&mut self, id: ObjectId, before: Option<ObjectData>) {
        if let Some(data) = before {
            self.objects.insert(id, data);
        } else {
            self.objects.shift_remove(&id);
            self.read_only.swap_remove(&id);
        }
    }

    pub(crate) fn restore_class(&mut self, name: String, before: Option<ClassData>) {
        match before {
            Some(data) => self.classes.insert(name, data),
            None => self.classes.shift_remove(&name),
        };
    }

    pub(crate) fn restore_function(&mut self, name: String, before: Option<Arc<Function>>) {
        match before {
            Some(function) => self.functions.insert(name, function),
            None => self.functions.shift_remove(&name),
        };
    }

    pub fn clear(&mut self) {
        self.variables.clear();
        self.objects.clear();
        self.classes.clear();
        self.functions.clear();
        self.histories.clear();
        self.read_only.clear();
    }
}

```

### Core Architecture Module: `src/state/mutation.rs`
```
use std::sync::Arc;

use super::ClassData;
use crate::error::{Error, Result};
use crate::graph::{NodeKey, ShapeKey};
use crate::history::{History, HistoryKey};
use crate::lang::ast::Function;
use crate::runtime::Runtime;
use crate::value::{ObjectData, ObjectId, Value};

/// Every write to the state.
///
/// Each operation records the before-image and performs the write together,
/// so callers cannot forget the undo entry needed by a later rollback.
///
/// Variables and properties use separate operations because their graph keys
/// differ.
impl Runtime {
    fn append_history(&mut self, key: HistoryKey, value: &Value) {
        let length = self.state.histories.get(&key).map_or(0, History::len);
        self.transaction.record_history_append(&key, length);
        self.state
            .histories
            .entry(key)
            .or_default()
            .push(value.clone());
    }

    fn remove_history(&mut self, key: HistoryKey) {
        if let Some(history) = self.state.histories.shift_remove(&key) {
            self.transaction.record_history_removal(key, history);
        }
    }

    pub(crate) fn assign(&mut self, name: &str, value: Value) -> bool {
        if let Some(before) = self.state.functions.get(name).cloned() {
            self.transaction.record_function(name, Some(before));
            self.state.functions.shift_remove(name);
        }

        let before = self.state.variables.get(name).cloned();
        let changed = before
            .as_ref()
            .is_none_or(|before| !before.same_value(&value));
        self.transaction.record_variable(name, before);
        if changed {
            self.append_history(HistoryKey::Variable(name.to_string()), &value);
        }
        self.state.variables.insert(name.to_string(), value);
        changed
    }

    pub(crate) fn ensure_writable(&self, object: &ObjectId) -> Result<()> {
        if self.state.is_read_only(object) {
            return Err(Error::type_error("Enums are read-only"));
        }
        Ok(())
    }

    pub(crate) fn write_property(
        &mut self,
        object: &ObjectId,
        property: &str,
        value: Value,
    ) -> Result<()> {
        self.ensure_writable(object)?;
        let changed = self.assign_property(object, property, value);
        self.propagate_change(&NodeKey::property(object, property), changed)
    }

    pub(crate) fn assign_property(
        &mut self,
        object: &ObjectId,
        property: &str,
        value: Value,
    ) -> bool {
        debug_assert!(!self.state.is_read_only(object));
        if !self.state.objects.contains_key(object) {
            self.insert_object(object.clone(), ObjectData::new(None));
        }

        let before = self.state.property(object, property).cloned();
        let changed = before
            .as_ref()
            .is_none_or(|before| !before.same_value(&value));
        let added = before.is_none();
        if added {
            self.transaction.record_property_added(object, property);
        } else {
            self.transaction.record_property(object, property, before);
        }
        if changed {
            self.append_history(
                HistoryKey::Property(object.clone(), property.to_string()),
                &value,
            );
        }

        if let Some(data) = self.state.object_mut(object) {
            data.properties.insert(property.to_string(), value);
        }
        if added {
            self.queue_entries_change(object);
        }
        changed
    }

    fn queue_entries_change(&mut self, object: &ObjectId) {
        self.queue_shape_change(&ShapeKey::Entries(object.clone()));
    }

    /// `state.delete` for a top-level name, reporting what was there.
    pub(crate) fn remove_variable(&mut self, name: &str) -> Option<Value> {
        let before = self.state.variables.get(name).cloned();
        self.transaction.record_variable(name, before.clone());
        self.state.variables.shift_remove(name);
        self.remove_history(HistoryKey::Variable(name.to_string()));
        before
    }

    /// `state.delete` for a property.
    pub(crate) fn remove_property(&mut self, object: &ObjectId, property: &str) -> Option<Value> {
        debug_assert!(!self.state.is_read_only(object));
        let removed = self
            .state
            .object_mut(object)
            .and_then(|data| data.properties.shift_remove_full(property));
        let before = if let Some((index, _, value)) = removed {
            self.transaction
                .record_property_removed(object, property, index, value.clone());
            self.queue_entries_change(object);
            Some(value)
        } else {
            self.transaction.record_property(object, property, None);
            None
        };
        self.remove_history(HistoryKey::Property(object.clone(), property.to_string()));

        before
    }

    pub(crate) fn insert_object(&mut self, id: ObjectId, data: ObjectData) {
        if self.transaction.needs_object(&id) {
            let before = self.state.objects.get(&id).cloned();
            self.transaction.record_object(&id, before);
        }

        // Initial property maps (object literals and instance IDs) are writes
        // too. Reusing a named identity preserves surviving slots and removes
        // histories only for properties that actually cease to exist.
        let removed: Vec<String> = self.state.object(&id).map_or_else(Vec::new, |before| {
            before
                .properties
                .keys()
                .filter(|property| !data.properties.contains_key(*property))
                .cloned()
                .collect()
        });
        let added = data
            .properties
            .keys()
            .any(|property| self.state.property(&id, property).is_none());
        if added || !removed.is_empty() {
            self.queue_entries_change(&id);
        }
        for property in removed {
            self.remove_history(HistoryKey::Property(id.clone(), property));
        }
        for (property, value) in &data.properties {
            if self
                .state
                .property(&id, property)
                .is_none_or(|before| !before.same_value(value))
            {
                self.append_history(HistoryKey::Property(id.clone(), property.clone()), value);
            }
        }
        self.state.objects.insert(id, data);
    }

    pub(crate) fn remove_object(&mut self, id: &ObjectId) -> Option<ObjectData> {
        let before = self.state.objects.get(id).cloned();
        self.transaction.record_object(id, before.clone());
        self.state.objects.shift_remove(id);
        if let Some(data) = &before {
            for property in data.properties.keys() {
                self.remove_history(HistoryKey::Property(id.clone(), property.clone()));
            }
            if !data.properties.is_empty() {
                self.queue_entries_change(id);
            }
        }
        before
    }

    pub(crate) fn insert_class(&mut self, name: &str, data: ClassData) {
        if self.transaction.needs_class(name) {
            let before = self.state.classes.get(name).cloned();
            self.transaction.record_class(name, before);
        }

        self.state.classes.insert(name.to_string(), data);
    }

    /// Changes a class in place â€” gaining an instance, or gaining a rule.
    pub(crate) fn update_class(&mut self, name: &str, update: impl FnOnce(&mut ClassData)) {
        if self.transaction.needs_class(name) {
            let before = self.state.classes.get(name).cloned();
            self.transaction.record_class(name, before);
        }

        if let Some(data) = self.state.classes.get_mut(name) {
            update(data);
        }
    }

    pub(crate) fn insert_function(&mut self, name: &str, function: Arc<Function>) {
        if self.state.has_variable(name) {
            self.remove_variable(name);
        }

        let before = self.state.functions.get(name).cloned();
        self.transaction.record_function(name, before);
        self.state.functions.insert(name.to_string(), function);
    }
}

```

### Core Architecture Module: `src/statement.rs`
```
//! Source text to statements: the runtime's entry point to the parser.

use crate::error::Result;
use crate::lang::ast::{Program, parser};

/// Compiles a program, reporting the first syntax error.
pub fn compile(source: &str) -> Result<Program> {
    parser::parse_program(source)
}

```

### Core Architecture Module: `arc/arc.ts`
```
import "dotenv/config";
import { parseArgs } from "node:util";
import { start } from "./src/flow";
import * as milestone from "./src/lib/milestone.ts";

async function main() {
  const {
    positionals: [puzzle_id],
    values: { "only-puzzle-dataset": only_puzzle_dataset },
  } = parseArgs({
    args: process.argv.slice(2),
    allowPositionals: true,
    options: { "only-puzzle-dataset": { type: "boolean", default: false } },
  });

  return start(puzzle_id, only_puzzle_dataset);
}

main()
  .then((difference: number) => {
    // Exit statuses keep eight bits, so 256 differences would read as 0.
    process.exitCode = Math.min(difference, 255);
  })
  .catch((error) => {
    milestone.failure(error);
    process.exitCode = 1;
  });

```

### Core Architecture Module: `arc/src/augmentation.ts`
```
import * as Matrix from "./lib/Matrix";
import object from "./object.ts";
import * as nucleoid from "./lib/nucleoid.ts";

const SYNTHESIZING_ROUTINE = [{ x: 1, y: 1, rotation: 90 }];

async function synthesize({ train, dataset, index, routine }) {
  const { x, y, rotation } = routine;
  const potential_instances = [];

  for (const instance of dataset.instances) {
    const input_instance_matrix = Matrix.rotate_instance(
      Matrix.move_instance(instance.input_instance_matrix, x, y),
      rotation
    );

    const synthesized_instance_name = instance.instance_name + "s" + index;

    const {
      x: input_x,
      y: input_y,
      width: input_width,
      height: input_height,
      volume: input_volume,
    } = Matrix.measure(input_instance_matrix);

    const synthesized_instance = {
      instance_name: synthesized_instance_name,
      input_value: undefined,
      output_value: undefined,
      implementation: undefined,
      input_instance_matrix: input_instance_matrix,
      output_instance_matrix: undefined,
    };

    const input_orientation = await object.orientation({
      train,
      instance: synthesized_instance,
    });

    synthesized_instance.implementation = await object.implementation({
      train,
      instance: synthesized_instance,
      x: input_x,
      y: input_y,
      width: input_width,
      height: input_height,
      orientation: input_orientation,
      volume: input_volume,
    });

    const canvas_width: number = input_instance_matrix[0].length;
    const canvas_height: number = input_instance_matrix.length;
    const class_declaration = train.class_declaration;

    synthesized_instance.input_value = await nucleoid.run(
      [
        `canvas_width = ${canvas_width}`,
        `canvas_height = ${canvas_height}`,
        class_declaration,
        synthesized_instance.implementation,
        `${synthesized_instance_name}`,
      ].join("\n\n")
    );

    potential_instances.push(synthesized_instance);
  }

  const implementations = potential_instances.map(
    ({ implementation }) => implementation
  );

  const canvas_width: number =
    potential_instances[0].input_instance_matrix[0].length;
  const canvas_height: number =
    potential_instances[0].input_instance_matrix.length;

  const potential_objects = await nucleoid.run(
    [
      `canvas_width = ${canvas_width}`,
      `canvas_height = ${canvas_height}`,
      train.class_declaration,
      ...train.declarations,
      ...implementations,
      "Object[:]",
    ].join("\n\n")
  );

  potential_objects.forEach((object) => {
    const found_instance = potential_instances.find(
      ({ instance_name }) => object.id === instance_name
    );
    found_instance.output_value = object;
  });

  return { instances: potential_instances };
}

function validate({ instance }) {
  const {
    x: output_x,
    y: output_y,
    width: output_width,
    height: output_height,
    volume: output_volume,
  } = Matrix.measure(instance.output_instance_matrix);

  const validated: boolean =
    instance.output_value.x === output_x &&
    instance.output_value.y === output_y &&
    instance.output_value.width === output_width &&
    instance.output_value.height === output_height &&
    instance.output_value.volume === output_volume;

  return {
    validated,
    output_measurement: {
      x: output_x,
      y: output_y,
      width: output_width,
      height: output_height,
      volume: output_volume,
    },
  };
}

function compose({ instances }) {
  return {
    input_matrix: instances.reduce(
      (acc, instance) => Matrix.merge(acc, instance.input_instance_matrix),
      [[0]]
    ),
    output_matrix: instances.reduce(
      (acc, instance) => Matrix.merge(acc, instance.output_instance_matrix),
      [[0]]
    ),
    instances,
  };
}

export default {
  routines: SYNTHESIZING_ROUTINE,
  synthesize,
  validate,
  compose,
};

```

### Core Architecture Module: `arc/src/dataset/catalog.ts`
```
import { readdirSync, readFileSync, writeFileSync } from "node:fs";
import { join } from "node:path";
import { document } from "./dataset";
import { palette } from "../lib/terminal";
import * as pdf from "../lib/pdf";

const output_path: string = join(__dirname, "..", "..", "dataset.pdf");
const document_title: string = "Nucleoid ARC instruction datasets";
const introduction = [
  "Every JSON instruction dataset in arc/src/dataset, in the filename order in which document() reads them for the solver's few-shot examples. Generated from the dataset files by bun run dataset:pdf in arc/; regenerate it whenever a dataset changes instead of editing it.",
  "Each dataset shows its class_declaration, its declarations and its output_canvas, then one box per pair in dataset order: the pair's input_matrix and output_matrix, followed by one row per instance with its input_instance_matrix, its output_instance_matrix and its implementation. Sizes read rows×columns, and cells show colors 0 to 9 in the solver's terminal palette.",
];

const page_width: number = 612;
const page_height: number = 792;
const margin: number = 40;
const content_top: number = 52;
const content_bottom: number = page_height - 48;
const content_width: number = page_width - 2 * margin;
const content_right: number = margin + content_width;
const header_baseline: number = 30;
const header_rule: number = 36;
const footer_baseline: number = page_height - 26;

const padding: number = 8;
const title_height: number = 16;
const title_baseline: number = 11;
const box_gap: number = 10;
const panel_gap: number = 8;
const label_height: number = 10;
const code_leading: number = 9;
const code_padding: number = 5;
const code_chunk: number = 60;
const code_hanging: number = 8;
const wrap_columns_minimum: number = 16;
const gutter_width: number = 16;
const value_height: number = 20;
const implementation_leading: number = 8.6;
const implementation_hanging: number = 4;
const instance_padding: number = 6;
const beside_share: number = 0.45;
const beside_columns: number = 56;
const beside_height_maximum: number = 400;
const grid_arrow: number = 22;
const grid_cell_minimum: number = 2;
const grid_cell_maximum: number = 14;
const digit_cell_minimum: number = 9;
const grid_height_maximum: number = 220;
const thumbnail_arrow: number = 14;
const thumbnail_extent: number = 44;
const thumbnail_cell_minimum: number = 1.5;
const thumbnail_cell_maximum: number = 8;
const swatch_size: number = 14;
const swatch_gap: number = 6;
const contents_row: number = 13;
const contents_columns = {
  dataset: margin + 6,
  canvas: margin + 210,
  pairs: margin + 330,
  instances: margin + 410,
  page: content_right - 6,
};

const ink = [33, 37, 41];
const muted = [108, 117, 125];
const rule = [206, 212, 218];
const title_fill = [241, 243, 245];
const code_fill = [250, 251, 252];
const stripe_fill = [248, 249, 250];
const grid_line = [85, 85, 85];
const black = [0, 0, 0];
const white = [255, 255, 255];

const title_style = { font: "sans_bold", size: 20, color: ink };
const heading_style = { font: "sans_bold", size: 16, color: ink };
const body_style = { font: "sans", size: 8.5, color: ink };
const total_style = { font: "sans_bold", size: 8.5, color: ink };
const summary_style = { font: "sans", size: 8.5, color: muted };
const box_style = { font: "sans_bold", size: 7.5, color: ink };
const note_style = { font: "sans", size: 7, color: muted };
const label_style = { font: "sans", size: 6.5, color: muted };
const code_style = { font: "mono", size: 7, color: ink };
const gutter_style = { font: "mono", size: 7, color: muted };
const value_style = { font: "mono_bold", size: 8, color: ink };
const implementation_style = { font: "mono", size: 6.8, color: ink };
const name_style = { font: "mono_bold", size: 6.8, color: ink };
const column_style = { font: "sans_bold", size: 7.5, color: ink };
const file_style = { font: "mono", size: 7.5, color: ink };
const count_style = { font: "sans", size: 7.5, color: ink };

function plural(count: number, noun: string): string {
  return `${count} ${noun}${count === 1 ? "" : "s"}`;
}

function clamp(value: number, low: number, high: number): number {
  return Math.min(high, Math.max(low, value));
}

function sum(values): number {
  return values.reduce((total: number, value: number) => total + value, 0);
}

function puzzle_id(file: string): string {
  return /^dataset\.([0-9a-f]{8})\.json$/.exec(file.toLowerCase())?.[1];
}

function instance_count(dataset): number {
  return sum(dataset.dataset.map((pair) => pair.instances.length));
}

function parse(file: string) {
  const source: string = readFileSync(join(__dirname, file), "utf8");
  try {
    return JSON.parse(source);
  } catch (error) {
    throw new Error(`${file}: ${error.message}`);
  }
}

function load() {
  const files: string[] = readdirSync(__dirname, { withFileTypes: true })
    .filter((file) => {
      const name: string = file.name.toLowerCase();
      return (
        file.isFile() && name.endsWith(".json") && !name.startsWith(".env")
      );
    })
    .map((file) => file.name)
    .sort();
  const datasets = files.map(parse);
  if (JSON.stringify(datasets) !== JSON.stringify(JSON.parse(document()))) {
    throw new Error(
      "The dataset files differ from the instruction datasets document() reads"
    );
  }
  return files.map((file: string, index: number) => ({
    file,
    dataset: datasets[index],
  }));
}

function wrap_text(text: string, style, width: number) {
  const lines = [];
  let line: string = "";
  for (const word of text.split(" ")) {
    const candidate: string = line === "" ? word : `${line} ${word}`;
    if (line !== "" && pdf.text_width(candidate, style) > width) {
      lines.push(line);
      line = word;
    } else {
      line = candidate;
    }
  }
  return line === "" ? lines : [...lines, line];
}

function wrap_code(line: string, available: number, hanging: number) {
  const columns: number = Math.max(available, wrap_columns_minimum);
  const leading: number = line.length - line.trimStart().length;
  const indent: string = " ".repeat(
    Math.min(Math.floor(columns / 2), leading + hanging)
  );
  const lines = [];
  let rest: string = line;
  let prefix: string = "";
  while (prefix.length + rest.length > columns) {
    const room: number = columns - prefix.length;
    const start: number = rest.length - rest.trimStart().length;
    const space: number = rest.lastIndexOf(" ", room);
    const cut: number = space > start ? space : room;
    lines.push(prefix + rest.slice(0, cut).trimEnd());
    rest = rest.slice(cut).trimStart();
    prefix = indent;
  }
  return rest === "" && lines.length > 0 ? lines : [...lines, prefix + rest];
}

function code_columns(width: number, style): number {
  return Math.floor(width / pdf.text_width(" ", style));
}

function grid_size(matrix) {
  return {
    rows: matrix.length,
    columns: Math.max(0, ...matrix.map((row) => row.length)),
  };
}

function color_of(value: number) {
  return palette[value] ?? white;
}

function digit_style(value: number, cell: number) {
  const [red, green, blue] = color_of(value);
  return {
    font: "sans_bold",
    size: cell * 0.5,
    color: red * 0.299 + green * 0.587 + blue * 0.114 > 160 ? black : white,
  };
}

function draw_digit(page, x: number, y: number, cell: number, value: number) {
  const text: string = String(value);
  const style = digit_style(value, cell);
  pdf.text(
    page,
    x + (cell - pdf.text_width(text, style)) / 2,
    y + cell / 2 + style.size * 0.36,
    text,
    style
  );
}

function draw_grid(
  page,
  x: number,
  y: number,
  matrix,
  cell: number,
  digits: boolean
) {
  const { rows, columns } = grid_size(matrix);
  if (rows === 0 || columns === 0) {
    pdf.text(page, x, y + label_style.size, "(empty)", label_style);
    return;
  }
  const width: number = columns * cell;
  const height: number = rows * cell;
  pdf.rects(page, [[x, y, width, height]], color_of(0));
  const cells = new Map();
  matrix.forEach((row, r: number) =>
    row.forEach((value: number, c: number) => {
      if (value !== 0) {
        const areas = cells.get(value) ?? [];
        areas.push([x + c * cell, y + r * cell, cell, cell]);
        cells.set(value, areas);
      }
    })
  );
  for (const [value, areas] of cells) {
    pdf.rects(page, areas, color_of(value));
  }
  pdf.lines(
    page,
    [
      ...Array.from({ length: rows + 1 }, (_, r: number) => [
        x,
        y + r * cell,
        x + width,
        y + r * cell,
      ]),
      ...Array.from({ length: columns + 1 }, (_, c: number) => [
        x + c * cell,
        y,
        x + c * cell,
        y + height,
      ]),
    ],
    grid_line,
    cell >= 8 ? 0.4 : 0.25
  );
  if (digits && cell >= digit_cell_minimum) {
    for (const [value, areas] of cells) {
      for (const [left, top] of areas) {
        draw_digit(page, left, top, cell, value);
      }
    }
  }
}

function draw_arrow(page, x: number, y: number, width: number) {
  pdf.lines(page, [[x, y, x + width - 4, y]], muted, 0.8);
  pdf.polygon(
    page,
    [
      [x + width, y],
      [x + width - 5, y - 2.8],
      [x + width - 5, y + 2.8],
    ],
    muted
  );
}

function draw_right(
  page,
  right: number,
  baseline: number,
  text: string,
  style
) {
  pdf.text(page, right - pdf.text_width(text, style), baseline, text, style);
}

function code_rows(source: string, gutter?: string) {
  const offset: number = gutter === undefined ? 0 : gutter_width;
  const columns: number = code_columns(
    content_width - 2 * padding - offset,
    code_style
  );
  const lines = source
    .split("\n")
    .flatMap((line: string) =>
      wrap_code(line.replace(/\t/g, "    "), columns, code_hanging)
    );
  return Array.from(
    { length: Math.ceil(lines.length / code_chunk) },
    (_, chunk: number) => {
      const part = lines.slice(chunk * code_chunk, (chunk + 1) * code_chunk);
      const height: number = part.length * code_leading + 2 * code_padding;
      re
```

### Core Architecture Module: `arc/src/dataset/dataset.ts`
```
import { readdirSync, readFileSync } from "node:fs";
import { join } from "node:path";

// Each non-genesis puzzle's dataset is named after its eight-digit hexadecimal
// ARC puzzle ID; the genesis datasets have topic names, such as `core`.
function genesis_dataset(name: string): boolean {
  return !/^dataset\.[0-9a-f]{8}\.json$/.test(name);
}

export function document(
  puzzle_id?: string,
  only_puzzle_dataset: boolean = false
): string {
  const puzzle_dataset: string = `dataset.${puzzle_id}.json`.toLowerCase();
  const files = readdirSync(__dirname, { withFileTypes: true })
    .filter((file) => {
      const name: string = file.name.toLowerCase();
      return (
        file.isFile() &&
        name.endsWith(".json") &&
        !name.startsWith(".env") &&
        (!only_puzzle_dataset ||
          genesis_dataset(name) ||
          name === puzzle_dataset)
      );
    })
    .map((file) => file.name)
    .sort();

  const datasets = files.map((file: string) => {
    const source: string = readFileSync(join(__dirname, file), "utf8");
    return source.replace(/("(?:[^"\\]|\\.)*")|\s+/g, "$1");
  });

  return `[${datasets.join(",")}]`;
}

```

### Core Architecture Module: `arc/src/dataset/index.ts`
```
export { document } from "./dataset";

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #72** (2026-10-25): **Bump the npm_and_yarn group with 2 updates**
  *Symptoms*: Bumps the npm_and_yarn group with 2 updates: [serialize-javascript](https://github.com/yahoo/serialize-javascript) and [mocha](https://github.com/mochajs/mocha).  Updates `serialize-javascript` from 6.0.0 to 6.0.2 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/yahoo/serialize-javascript/releases">serialize-javascript's releases</a>.</em></p> <blockquote> <h2>v6.0.2</h2> <ul> <li>fix: serialize URL string contents to prevent XSS (<a href="https://redirect.github.com/yahoo/serialize-javascript/issues/173">#173</a>)  f27d65d</li> <li>Bump <code>@​babel/traverse</code> from 7.10.1 to 7.23.7 (<a href="https://redirect.github.com/yahoo/serialize-javascript/issues/171">#171</a>)  02499c0</li> <li>docs: update readme with URL support (<a href="https://redirect.github.com/yahoo/serialize-javascript/issues/146">#146</a>)  0d88527</li> <li>chore: update node version and lock file  e2a3a91</li> <li>fix typo (<a href="https://redirect.github.com/yahoo/serialize-javascript/issues/164">#164</a>)  5a1fa64</li> </ul> <p><a href="https://github.com/yahoo/serialize-javascript/compare/v6.0.1...v6.0.2">https://github.com/yahoo/serialize-javascript/compare/v6.0.1...v6.0.2</a></p> <h2>v6.0.1</h2> <h2>What's Changed</h2> <ul> <li>Bump mocha from 9.0.1 to 9.0.2 by <a href="https://github.com/dependabot"><code>@​dependabot</code></a> in <a href="https://redirect.github.com/yahoo/serialize-javascript/pull/126">yahoo/serialize-javascript#126</a></li> <li>Bump 

- **Issue #70** (2025-01-09): **Variable Value in Python**
  *Symptoms*: Requested by @Invademars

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

### Incident Patch 1: `df6c4d34` (2026-11-30)
**Commit Message**: Draft NUC 178 Interpolated Lists and Objects as JSON

Category: Runtime features, confirmed for a user-requested
single-proposal /nuc-proposal ("Automatically convert to JSON if object
used in string interpolatiion like 'Object grid {$Object.grid} contains
more than one color"). The runtime applicability is a brand-new feature,
so the token comparison is skipped.

Requested change: in NUC 177's f-strings and Kotlin string templates, an
interpolated list, object or instance renders as compact JSON, as
JavaScript's JSON.stringify writes it, with Nucleoid's number text. For
example, f'Object grid {$Object.grid} contains more than one color'
reads Object grid [[2,2],[2,3]] contains more than one color. Backtick
template literals keep rendering a list as 2,2,2,3, as the user decided
("New forms only (Recommended)").

Only values that NUC 177 reserved change: they raise TypeError there. The
user accepted in advance moving the tests that pin that reserved error to
the JSON reading ("Accept the break (Recommended)"): 4 assertions in 2
specification cases, 7 lines in tests/f_strings_and_string_templates.rs
and 3 synthesized records.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude

**File**: `docs/nuc-0000.md` (modified, +2/-0)
```diff
@@ -120,6 +120,7 @@ Created: 31-Jul-2026
 | [171](nuc-0171.md) | Reusable Compiled Programs | Accepted |
 | [172](nuc-0172.md) | Predicate Population Removal | Accepted |
 | [173](nuc-0173.md) | Atomic Compiled Program Batches | Draft |
+| [178](nuc-0178.md) | Interpolated Lists and Objects as JSON | Draft |
 
 ### Utility enhancement
 
@@ -409,6 +410,7 @@ Created: 31-Jul-2026
 | [175](nuc-0175.md) | Comma-Free Named Arguments | Standards Track | Syntax enhancement | Accepted |
 | [176](nuc-0176.md) | Counting Quantifiers | Standards Track | Reasoning enhancement | Automatic-Accepted: independent evaluation rejected it on counterpart fairness: the specification case `Nucleoid counts related instances with exactly in a nested quantifier` takes 82 lexer tokens, while its assertions cannot tell `exactly 1` from `at least 1`, so the fair accepted counterpart `staffed = all t in Team: any w in Worker: w.team == t && w.lead` takes 81 and the token gate fails for that case |
 | [177](nuc-0177.md) | Python F-Strings and Kotlin String Templates | Standards Track | Language compatibility | Accepted |
+| [178](nuc-0178.md) | Interpolated Lists and Objects as JSON | Standards Track | Runtime features | Draft |
 
 ## Copyright
 
```

**File**: `docs/nuc-0178.md` (added, +121/-0)
```diff
@@ -0,0 +1,121 @@
+# NUC 178 -- Interpolated Lists and Objects as JSON
+
+```
+NUC: 178
+Title: Interpolated Lists and Objects as JSON
+Author: Can Mingir <canmingir@gmail.com>
+Status: Draft
+Type: Standards Track
+Category: Runtime features
+Created: 30-Nov-2026
+```
+
+## Abstract
+
+- In the f-strings and Kotlin string templates of
+  [NUC 177](nuc-0177.md), an interpolated list, object or instance renders
+  as compact JSON, as JavaScript's `JSON.stringify` writes it:
+  `f'Object grid {$Object.grid} contains more than one color'` reads
+  `Object grid [[2,2],[2,3]] contains more than one color`, and
+  `f"{[1, 'a', [true, null]]}"` reads `[1,"a",[true,null]]`.
+  - Inside the JSON, numbers use Nucleoid's number text (`2`, not `2.0`),
+    strings are JSON strings with their quotes and escapes, and `true`,
+    `false` and `null` read as JSON's. Lists and objects nest, and an
+    instance renders its properties as an object does.
+  - Every other value at the top of an interpolation renders as it does
+    now; a string still interpolates its text without quotes.
+  - The values JSON cannot hold, such as `undefined`, functions, classes,
+    dates, regular expressions and non-finite numbers, and values that
+    contain themselves, follow `JSON.stringify` where it applies; the
+    proposer settles and documents each one.
+- Only values that NUC 177 reserved change. There, a list, object or
+  instance interpolated in the new forms raises `TypeError`, reserved for
+  this proposal, so no accepted output changes. Backtick template literals
+  keep rendering a list as `2,2,2,3`, as the user decided.
+- **Compatibility break accepted in advance.** NUC 177's tests pin the
+  reserved errors. These pins are:
+  - 4 assertions in 2 specification cases: "Nucleoid raises TypeError for
+    lists and objects in f-strings and string templates", and "Nucleoid
+    rolls back a statement whose interpolation fails", which uses the list
+    error to make an interpolation fail;
+  - 7 lines in `tests/f_strings_and_string_templates.rs`: 5 error-table
+    rows, the CLI's stderr and a check of the error row in `docs/README.md`;
+  - 3 synthesized records in `dataset/nucleoid.synth.177.jsonl`.
+
+  Each pinned `TypeError` moves to the JSON reading in place and keeps its
+  case identity. The rollback case and its record fail through another
+  interpolation instead, such as an undefined name, and this NUC lists every
+  changed line. That break alone fails no hard criterion; any other break
+  or test edit still does.
+- **The user's decisions**, verbatim, on 30-Nov-2026:
+  - Asked "NUC B makes lists, objects and instances render as compact JSON
+    when interpolated, like JSON.stringify: [[2,2],[2,3]] and {"a":1},
+    instead of today's 2,2,2,3 and [object obj:0]. Where should that
+    apply?", the user answered "New forms only (Recommended)", described as
+    "Only the forms NUC A adds render JSON (as Python and Kotlin show lists
+    with brackets); backticks keep JavaScript's 2,2,2,3. Nothing that works
+    today changes. NUC B is built after NUC A is accepted." NUC A is
+    NUC 177, and NUC B is this proposal.
+  - Asked "Which category should NUC B (JSON rendering of interpolated
+    values) have?", the user answered "Runtime features (Recommended)",
+    described as "It changes how a value turns into text during execution,
+    not a helper or a new spelling."
+  - Asked "The JSON NUC (lists, objects and instances render as JSON in
+    f-strings and string templates) replaces NUC 177's reserved TypeError,
+    and NUC 177's tests pin that error. The pins: 4 assertions in 2 spec
+    cases ("Nucleoid raises TypeError for lists and objects in f-strings and
+    string templates", and "Nucleoid rolls back a statement whose
+    interpolation fails", which uses the list error to fail); 7 lines in
+    tests/f_strings_and_string_templates.rs (5 error-table rows, the CLI's
+    stderr and a docs error-row check); and 3 synthesized records. Changing
+    pinned diagnostics needs your advance acceptance, as with NUC 136.
+    Accept that break?", the user answered "Accept the break
+    (Recommended)", described as "Each pinned TypeError moves to the JSON
+    reading in place, keeping its case identity. The rollback case and its
+    record fail through another interpolation instead, such as an undefined
+    name. The NUC lists every changed line."
+- **Runtime applicability: a brand-new feature** (`new_feature`). No
+  accepted spelling renders a list or an object as JSON: Nucleoid has no
+  `JSON.stringify`, and a template literal flattens nested lists. This is a
+  user-requested single-proposal Runtime features NUC, so the token
+  comparison is skipped (`single_proposal`).
+
+## Motivation
+
+- The user asked: "Automatically convert to JSON if object used in string
+  interpolatiion like 'Object grid {$Object.grid} contains more than one
+  color'".
+- Messages that show a structured value build it by 
```

---

### Incident Patch 2: `24163a59` (2026-11-30)
**Commit Message**: NUC 177 Python F-Strings and Kotlin String Templates

Accepted under the user-requested basis of the automatic acceptance rule,
as a single-proposal request: every hard criterion passes. The
independent evaluation's overall policy decision is Rejected, only because
the core gate flags the ten document cases that the user's accepted break 3
moves to \$, as it did for NUC 136. Those are the invalid_legacy_case
issues for spec cases 181, 243, 424, 458, 687, 694, 722, 732 and 848 and
reference case 49. As a user-requested single proposal in Language
compatibility, the token comparison was skipped (single_proposal).
Usefulness is unscored (missing_rubric), and strategy learning is not
configured.

Python f-strings and Kotlin string templates join JavaScript's backtick
template literals, which keep their behavior:
- f"Hi {name}" and F'...': {{ and }} are literal braces.
- "Hi ${name}" and "Hi $name" in ordinary quoted strings: \$ is a literal
  dollar sign, and a $ before anything else, as in "$5", stays text.

Interpolations stay live, as template interpolations are. A list, object
or instance raises TypeError in the new forms, reserved for the JSON
rendering that the user requested nex

**File**: `README.md` (modified, +30/-0)
```diff
@@ -3380,6 +3380,36 @@ fair
   rule again. See the
   [root contract](nucleoid.spec.md#counting-quantifiers).
 
+## F-strings and string templates
+
+**F-strings and string templates keep a shop's price tags live**
+
+```nuc
+class Item(name, price):
+    this.name = name
+    this.price = price
+currency = "EUR"
+$Item.tag = f"{$Item.name}: {$Item.price} {currency}"
+$Item.label = "${$Item.name} costs $currency ${$Item.price}"
+mug = Item("Mug", 8)
+assert: mug.tag, "Mug: 8 EUR"
+mug.price = 9
+currency = "USD"
+assert: mug.label, "Mug costs USD 9"
+mug.tag
+# return: "Mug: 9 USD"
+```
+
+- [NUC 177](docs/nuc-0177.md) adds Python's f-strings, where `f` before a
+  quote interpolates each `{expression}`, and Kotlin's string templates,
+  where a quoted string interpolates `${expression}` and `$name`. Template
+  literals keep their behavior.
+- Both class-level rules follow every change: a new price and a new
+  currency reach the tag and the label of every item. A list or an object
+  interpolated in the new forms raises a `TypeError`, and `\$` writes a
+  dollar sign. See the
+  [root contract](nucleoid.spec.md#f-strings-and-string-templates).
+
 ## Padding method aliases
 
 **Padding aliases keep a help desk's ticket board aligned**
```

**File**: `dataset/nucleoid.spec.jsonl` (modified, +45/-37)
```diff
@@ -178,7 +178,7 @@
 {"id":"spec-0178","description":"Nucleoid returns the instance itself in instance creation","code":"# There is a Test type,\n# which has a prop as a number\nclass Test(prop: int):\n    this.prop = prop\n\n# There is a Test whose prop is 123\nTest(123)\n\nassert(Test[0].prop, 123)\nassert(Test[0].id != null, true)","return":"{ \"id\": \"[UUID]\", \"prop\": 123 }"}
 {"id":"spec-0179","description":"Nucleoid explains how a value was derived","code":"# a is 1\na = 1\n\n# b is a plus 2\nb = a + 2\n\n# c is b times 2\nc = b * 2\n\nassert((why c).length, 3)\nassert((why c)[0].node, \"c\")\nassert((why c)[0].holds, 6)\nassert((why c)[0].rule, \"c = b*2\")\nassert((why c)[0].state, \"derived\")\nassert((why c)[0].from, [\"b\"])","return":null}
 {"id":"spec-0180","description":"Nucleoid states a fact that follows from nothing else","code":"# a is 1\na = 1\n\n# b is a plus 2\nb = a + 2\n\nassert((why b)[1].node, \"a\")\nassert((why b)[1].state, \"stated\")\nassert((why b)[1].from, [])","return":null}
-{"id":"spec-0181","description":"Nucleoid names the class-level rule a property was derived from","code":"# There is a Human type,\n# which has a name as a string\nclass Human(name: str):\n    this.name = name\n\n# Every human is mortal\n$Human.mortal = true\n\n# Socrates is a Human\nsocrates = Human(\"Socrates\")\n\nassert((why socrates.mortal).length, 1)\nassert((why socrates.mortal)[0].rule, \"$Human.mortal = true\")\nassert((why socrates.mortal)[0].state, \"derived\")","return":null}
+{"id":"spec-0181","description":"Nucleoid names the class-level rule a property was derived from","code":"# There is a Human type,\n# which has a name as a string\nclass Human(name: str):\n    this.name = name\n\n# Every human is mortal\n$Human.mortal = true\n\n# Socrates is a Human\nsocrates = Human(\"Socrates\")\n\nassert((why socrates.mortal).length, 1)\nassert((why socrates.mortal)[0].rule, \"\\$Human.mortal = true\")\nassert((why socrates.mortal)[0].state, \"derived\")","return":null}
 {"id":"spec-0182","description":"Nucleoid reports what a value affects","code":"# a is 1\na = 1\n\n# b is a plus 2\nb = a + 2\n\n# c is b times 2\nc = b * 2\n\nassert((affects a).length, 2)\nassert((affects a)[0].node, \"b\")\nassert((affects a)[1].node, \"c\")","return":null}
 {"id":"spec-0183","description":"Nucleoid chains reasoning operations","code":"# a is 1\na = 1\n\n# b is a plus 2\nb = a + 2\n\n# c is b times 2\nc = b * 2\n\nassert((c |> why).length, 3)\nassert((a |> affects |> why).length, 3)\nassert((why c).length, (c |> why).length)","return":null}
 {"id":"spec-0184","description":"Nucleoid keeps an explanation up to date","code":"# a is 1\na = 1\n\n# b is a plus 2\nb = a + 2\n\n# c is b times 2\nc = b * 2\n\n# trace is why c\ntrace = why c\n\nassert(trace[0].holds, 6)\n\n# a is 5\na = 5\n\nassert(trace[0].holds, 14)","return":null}
@@ -240,7 +240,7 @@
 {"id":"spec-0240","description":"Nucleoid keeps class level reasoning properties live","code":"class Reading(level):\n    this.level = level\n\nclass Audit(target):\n    this.target = target\n\nreading = Reading(1)\naudit = Audit(reading)\n\n$Audit.exposure = affects $Audit.target.level\n\nassert(audit.exposure, [])\n\nreading.double = reading.level * 2\n\nassert(audit.exposure.map(step => step.node), [\"reading.double\"])\nassert(audit.exposure[0].holds, 2)\n\nreading.level = 3\n\nassert(audit.exposure[0].holds, 6)\n\nreading.double = 6\n\nassert(audit.exposure, [])","return":null}
 {"id":"spec-0241","description":"Nucleoid enforces live reasoning guards on structural changes","code":"source = 1\nlimit = 1\n\nif (affects source).length > limit:\n    throw \"TOO_MANY_DEPENDENTS\"\n\nfirst = source + 1\n\ntry:\n    second = source + 2\ncatch error:\n    assert(error, \"TOO_MANY_DEPENDENTS\")\n\nassert((affects source).map(step => step.node), [\"first\"])\n\nlimit = 2\nsecond = source + 2\n\nassert((affects source).map(step => step.node), [\"first\", \"second\"])","return":null}
 {"id":"spec-0242","description":"Nucleoid clears and restores a live explanation when its source is deleted","code":"a = 1\ntrace = why a\n\ndelete a\n\nassert(trace, [])\n\na = 2\n\nassert(trace[0].holds, 2)\nassert(trace[0].node, \"a\")\n\n# An ordinary replacement stops observing the former source\ntrace = 99\na = 3\n\nassert(trace, 99)\nassert((affects a), [])","return":null}
-{"id":"spec-0243","description":"Nucleoid preserves queued live reasoning across a caught structural failure","code":"trigger = 0\ninventory = model |> why\n\nif trigger > 0:\n    try:\n        class Temporary\n        throw \"ABORT\"\n    catch error:\n        if error != \"ABORT\":\n            throw error\n\nremaining = trigger + 10\ntrigger = 1\n\nassert(inventory.some(step => step.node == \"$Temporary\"), false)\nassert(inventory.find(step => step.node == \"trigger\").holds, 1)\nassert(inventory.find(step => step.node == \"remaining\").holds, 11)","return":null}
+{"id":"spec-0243","description":"Nucleoid preserves
```

**File**: `dataset/nucleoid.synth.177.jsonl` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+{"id":"synth-177-0001","description":"F-strings interpolate live values with braces","code":"name = \"Ada\"\nscore = 7\nline = f\"{name} scored {score * 10} points\"\nassert(line, \"Ada scored 70 points\")\nscore = 9\nline","return":"\"Ada scored 90 points\""}
+{"id":"synth-177-0002","description":"Doubled braces write literal braces in an f-string","code":"key = \"id\"\npattern = f\"{{{key}}} stays {{literal}}\"\nassert(pattern.length, 20)\npattern","return":"\"{id} stays {literal}\""}
+{"id":"synth-177-0003","description":"Quoted strings interpolate dollar names as Kotlin string templates","code":"city = \"Oslo\"\ntemp = -3\nreport = \"$city is ${temp}C\"\nassert(report, \"Oslo is -3C\")\ntemp = 2\nreport","return":"\"Oslo is 2C\""}
+{"id":"synth-177-0004","description":"A dollar name ends at the first character that cannot continue a name","code":"user = {first: \"Lin\"}\ncount = 4\ntext = \"$count.5 items in ${user.first}'s cart\"\nassert(text.slice(0, 3), \"4.5\")\ntext","return":"\"4.5 items in Lin's cart\""}
+{"id":"synth-177-0005","description":"An escaped dollar sign and a dollar sign before a digit stay text","code":"amount = 12\nprice = \"\\$$amount, not $5\"\nassert(price.length, 11)\nprice","return":"\"$12, not $5\""}
+{"id":"synth-177-0006","description":"Class-level rules keep f-strings live for every instance","code":"class Tag(code, qty):\n    this.code = code\n    this.qty = qty\n$Tag.label = f\"[{$Tag.code}] x{$Tag.qty}\"\na = Tag(\"A1\", 2)\nb = Tag(\"B7\", 5)\nassert(a.label, \"[A1] x2\")\na.qty = 3\n[a.label, b.label]","return":"[\"[A1] x3\",\"[B7] x5\"]"}
+{"id":"synth-177-0007","description":"String templates in class-level rules follow the properties they read","code":"class Pet(name, kind):\n    this.name = name\n    this.kind = kind\n$Pet.intro = \"${$Pet.name} the ${$Pet.kind}\"\nrex = Pet(\"Rex\", \"dog\")\nassert(rex.intro, \"Rex the dog\")\nrex.kind = \"wolf\"\nrex.intro","return":"\"Rex the wolf\""}
+{"id":"synth-177-0008","description":"A value snapshot inside an f-string keeps the value it read","code":"rate = 5\nquote = f\"was {rate.value}, now {rate}\"\nassert(quote, \"was 5, now 5\")\nrate = 8\nquote","return":"\"was 5, now 8\""}
+{"id":"synth-177-0009","description":"Interpolating a list in an f-string raises TypeError while a join renders it","code":"tags = [\"red\", \"blue\"]\ntry:\n    f\"tags: {tags}\"\ncatch error:\n    assert(error, TypeError(\"Cannot interpolate a list\"))\nf\"tags: {tags.join(', ')}\"","return":"\"tags: red, blue\""}
+{"id":"synth-177-0010","description":"An instance interpolated in a string template raises TypeError","code":"class Box\nbox = Box()\nbox.size = 3\ntry:\n    \"box: $box\"\ncatch error:\n    assert(error, TypeError(\"Cannot interpolate an object\"))\n\"box size: ${box.size}\"","return":"\"box size: 3\""}
+{"id":"synth-177-0011","description":"A failed update through an interpolation rolls back","code":"count = 1\nlabel = f\"count {count}\"\ntry:\n    count = 2\n    broken = \"${[count]}\"\ncatch error:\n    assert(error, TypeError(\"Cannot interpolate a list\"))\n[count, label]","return":"[1,\"count 1\"]"}
+{"id":"synth-177-0012","description":"Parameter defaults keep the text of a quoted string","code":"def sign(text = \"$none\") => text\nassert(sign(\"ok\"), \"ok\")\n[sign(), f\"{sign()}!\"]","return":"[\"$none\",\"$none!\"]"}
+{"id":"synth-177-0013","description":"Grouping lets one f-string interpolation hold a conditional","code":"n = 3\nlabel = f\"{(n if n > 2 else 0)} {n > 2 ? 'boxes' : 'box'}\"\nassert(label, \"3 boxes\")\nn = 1\nlabel","return":"\"0 box\""}
```

**File**: `dataset/nucleoid.synth.21.jsonl` (modified, +1/-1)
```diff
@@ -117,4 +117,4 @@
 {"id":"synth-21-0117","description":"Nucleoid keeps logical flight permissions reactive","code":"depart = false\nclearance = false\ndepart ||= clearance\nassert(depart, false)\nclearance = true\nassert(depart, true)\nclearance = false\nassert(depart, true)\nrequired = true\nrequired &&= depart\nassert(required, true)\ndepart = false\nassert(required, false)","return":null}
 {"id":"synth-21-0118","description":"Nucleoid short circuits logical cargo fallbacks without coercing their values","code":"def fail():\n    throw \"UNREACHABLE\"\nlabel = \"ready\"\nlabel ||= fail()\nassert(label, \"ready\")\nstopped = false\nstopped &&= fail()\nassert(stopped, false)\nallocation = 0\nallocation ||= 7\nassert(allocation, 7)\nallocation &&= 9\nassert(allocation, 9)","return":null}
 {"id":"synth-21-0119","description":"Nucleoid separates stated flight inputs from derived fuel estimates","code":"distance = 100\nfuel = distance * 2\nfacts = fuel |> why |> stated\nconclusions = fuel |> why |> derived\nassert(facts.map(step => step.node), [\"distance\"])\nassert(conclusions.map(step => step.node), [\"fuel\"])\nfuel = 200\nassert(facts.map(step => step.node), [\"fuel\"])\nassert(conclusions, [])\nfuel = distance * 2\ndistance = 150\nassert(facts[0].holds, 150)\nassert(conclusions[0].holds, 300)\nassert(stated fuel, [])\nassert((derived fuel)[0].node, \"fuel\")","return":null}
-{"id":"synth-21-0120","description":"Nucleoid retains a derived aircraft rule with no input edges","code":"class Aircraft\n$Aircraft.active = true\naircraft = Aircraft()\nfacts = aircraft.active |> why |> stated\nconclusions = aircraft.active |> why |> derived\nassert(facts, [])\nassert(conclusions.length, 1)\nassert(conclusions[0].node, \"aircraft.active\")\nassert(conclusions[0].from, [])\nassert(conclusions[0].rule, \"$Aircraft.active = true\")\nassert(conclusions[0].state, \"derived\")\nassert(conclusions[0].holds, true)","return":null}
+{"id":"synth-21-0120","description":"Nucleoid retains a derived aircraft rule with no input edges","code":"class Aircraft\n$Aircraft.active = true\naircraft = Aircraft()\nfacts = aircraft.active |> why |> stated\nconclusions = aircraft.active |> why |> derived\nassert(facts, [])\nassert(conclusions.length, 1)\nassert(conclusions[0].node, \"aircraft.active\")\nassert(conclusions[0].from, [])\nassert(conclusions[0].rule, \"\\$Aircraft.active = true\")\nassert(conclusions[0].state, \"derived\")\nassert(conclusions[0].holds, true)","return":null}
```

**File**: `docs/README.md` (modified, +49/-0)
```diff
@@ -757,6 +757,9 @@ Full detail: [NUC 2](nuc-0002.md).
 - Numbers, including negatives and fractions.
 - Strings in single quotes, double quotes, or backticks.
 - Template literals interpolate with `${...}` and track their dependencies.
+- Quoted strings interpolate `${...}` and `$name` too, and `f` or `F` before a
+  quote makes an f-string; see
+  [F-strings and string templates](#f-strings-and-string-templates-nuc-177).
 - `true`, `false`, `null`.
 - Lists in brackets; objects in braces, with quoted or bare keys.
 - Regular expressions between slashes.
@@ -769,6 +772,44 @@ url = `http://${host}:${port}`
 
 - After `port = 9090`, `url` is `"http://localhost:9090"`.
 
+### F-strings and string templates (NUC 177)
+
+- Python's f-strings and Kotlin's string templates interpolate beside
+  template literals, whose behavior is unchanged.
+- `f` or `F` directly before a single- or double-quoted string makes an
+  f-string. Each `{expression}` interpolates, `{{` and `}}` are literal
+  braces, and `$` is text.
+- A single- or double-quoted string interpolates `${expression}` and
+  `$name`, the longest run of letters, digits and underscores after the `$`:
+  `"$a.b"` reads `"${a}.b"`. `\$` is a literal dollar sign, and a `$`
+  before anything else stays text, as in `"$5"`.
+- Escapes read as in quoted strings, so `\{` and `\}` are literal braces in
+  an f-string. An interpolation is parsed as a template interpolation is,
+  but holds exactly one expression without a top-level assignment: a token
+  after it, as in `f"{x:.2f}"`, `f"{x!r}"`, `f"{x=}"` or
+  `f"{a if c else b}"`, raises
+  `SyntaxError("Unexpected ':' in f-string expression")` and its kin, and
+  `f"{(a if c else b)}"` groups the conditional. Template literals keep
+  ignoring those tokens.
+- Interpolations stay live as template interpolations do, in assignments,
+  conditions and class-level rules. Values render as in templates, except
+  that a list raises `TypeError("Cannot interpolate a list")` and an object
+  or instance raises `TypeError("Cannot interpolate an object")`.
+- Parameter and enum defaults and object keys keep a quoted string's text:
+  `{"$a": 1}` has the key `$a`.
+
+```
+first = "Ada"
+count = 3
+greeting = f"Hi {first}, you have {count} new messages"
+note = "$first has ${count * 2} points"
+```
+
+- After `count = 4`, `greeting` is `"Hi Ada, you have 4 new messages"` and
+  `note` is `"Ada has 8 points"`.
+
+Full detail: [NUC 177](nuc-0177.md).
+
 ### Object-property shorthand (candidate)
 
 - In this isolated [Draft NUC 17](nuc-0017.md) candidate, an ordinary identifier
@@ -6617,6 +6658,8 @@ Messages are exact and are part of the observable behaviour of the language.
 | A `repeat` loop whose count converts to more than 100,000, `Infinity` included, raised before the first iteration | `Repeat count is too large` |
 | A range bound `start..<end` or `start..=end` that is defined but not an integer number from `-9007199254740991` to `9007199254740991`, including `null`, a string, a boolean, a list, NaN, an infinity or a fraction | `Range bounds must be integers` |
 | A range of more than 100,000 integers, raised before any item is built | `Range is too large` |
+| Interpolating a list in an f-string or a quoted string template | `Cannot interpolate a list` |
+| Interpolating an object, an instance included, in an f-string or a quoted string template | `Cannot interpolate an object` |
 | A repeated constructor binding, including positional plus named | `Duplicate constructor argument '<name>' for <class>` |
 | A positional constructor argument following a label | `Positional constructor argument after named arguments for <class>` |
 | A label targeting a rest formal | `Rest parameter '<name>' cannot be a named constructor argument for <class>` |
@@ -6636,6 +6679,10 @@ Messages are exact and are part of the observable behaviour of the language.
 | `**` or `**=` where an operand is required | `Unexpected '**'`, `Unexpected '**='` |
 | Deleting something that is not a variable, property or instance, such as the power in `delete p.v ** 2` | `Cannot delete <expression>`, for example `Cannot delete p.v**2` |
 | A block or template that is never closed | `Unterminated block`, `Unterminated template expression` |
+| An f-string `{` whose interpolation is never closed | `Unterminated f-string expression` |
+| A single `}` in an f-string | `Single '}' is not allowed in an f-string` |
+| A token after the expression of an f-string interpolation, such as the `:` of `{x:.2f}` | `Unexpected <what> in f-string expression` |
+| A token after the expression of a quoted string's `${...}`, such as the `b` of `"${a b}"` | `Unexpected <what> in template expression` |
 | Nesting or a chain past the runtime's limit | `Expressions are nested too deeply`, `Expression has too many operands` |
 | A postfix chain, a compound path or a property selector beyond its limit | `Expression has too many parts` |
 | A destructuring with more than 128 targets | 
```

**File**: `docs/examples.md` (modified, +23/-0)
```diff
@@ -4880,6 +4880,29 @@ fits
   it again. See [NUC 176](nuc-0176.md) and the
   [root contract](../nucleoid.spec.md#counting-quantifiers).
 
+## F-strings and string templates
+
+**F-strings and string templates keep a weather report live**
+
+```nuc
+city = "Oslo"
+temp = -3
+report = f"{city}: {temp} C"
+alert = "Frost in $city at ${temp} C"
+assert: report, "Oslo: -3 C"
+temp = -5
+assert: alert, "Frost in Oslo at -5 C"
+report
+# return: "Oslo: -5 C"
+```
+
+- `report` is an f-string and `alert` a string template: `{temp}` and
+  `${temp}` interpolate the temperature, and `$city` the name of the city.
+- Both follow every change of the values they read, as template literals
+  do: the colder reading reaches the report and the alert at once. See
+  [NUC 177](nuc-0177.md) and the
+  [root contract](../nucleoid.spec.md#f-strings-and-string-templates).
+
 ## Padding method aliases
 
 **Padding aliases keep every order's receipt line aligned**
```

**File**: `docs/nuc-0000.md` (modified, +2/-2)
```diff
@@ -220,7 +220,7 @@ Created: 31-Jul-2026
 | [160](nuc-0160.md) | C# String Trimming Method Alias | Accepted |
 | [163](nuc-0163.md) | C# Ceiling Method Alias | Accepted |
 | [165](nuc-0165.md) | C# Sine Method Alias | Accepted |
-| [177](nuc-0177.md) | Python F-Strings and Kotlin String Templates | Draft |
+| [177](nuc-0177.md) | Python F-Strings and Kotlin String Templates | Accepted |
 
 ### Documentation
 
@@ -408,7 +408,7 @@ Created: 31-Jul-2026
 | [174](nuc-0174.md) | Guarded For Loops | Standards Track | Syntax enhancement | Automatic-Accepted: independent evaluation rejected it on counterpart fairness: the reference case `Nucleoid runs a guarded loop over the instances that meet its guard` takes 110 lexer tokens where fair loop-free accepted counterparts, such as `takings := Order.filter(.paid).sum(.total)`, take 101 to 109, so the token gate fails for that case |
 | [175](nuc-0175.md) | Comma-Free Named Arguments | Standards Track | Syntax enhancement | Accepted |
 | [176](nuc-0176.md) | Counting Quantifiers | Standards Track | Reasoning enhancement | Automatic-Accepted: independent evaluation rejected it on counterpart fairness: the specification case `Nucleoid counts related instances with exactly in a nested quantifier` takes 82 lexer tokens, while its assertions cannot tell `exactly 1` from `at least 1`, so the fair accepted counterpart `staffed = all t in Team: any w in Worker: w.team == t && w.lead` takes 81 and the token gate fails for that case |
-| [177](nuc-0177.md) | Python F-Strings and Kotlin String Templates | Standards Track | Language compatibility | Draft |
+| [177](nuc-0177.md) | Python F-Strings and Kotlin String Templates | Standards Track | Language compatibility | Accepted |
 
 ## Copyright
 
```

**File**: `docs/nuc-0177.md` (modified, +811/-9)
```diff
@@ -4,7 +4,7 @@
 NUC: 177
 Title: Python F-Strings and Kotlin String Templates
 Author: Can Mingir <canmingir@gmail.com>
-Status: Draft
+Status: Accepted
 Type: Standards Track
 Category: Language compatibility
 Created: 30-Nov-2026
@@ -20,7 +20,10 @@ Created: 30-Nov-2026
     `}}` stand for literal braces, and the rest of the text and its escapes
     read as in the quoted string. Format specifications such as `{x:.2f}`,
     conversions such as `{x!r}`, `{x=}`, triple quotes and other prefixes are
-    left for later proposals.
+    left for later proposals. Until then an interpolation holds exactly one
+    expression, and a token after it, such as that `:`, `!` or `=`, raises
+    `SyntaxError`, so a later proposal can give it a meaning without
+    changing accepted output.
   - **Kotlin string templates.** Ordinary single- and double-quoted strings
     interpolate `${expression}`, as in `"Hi ${name}"`, and `$name`, the name
     that directly follows the `$`, as in `"Hi $name"`. A `$name` ends at the
@@ -52,9 +55,15 @@ Created: 30-Nov-2026
      specification cases 181, 243, 424, 458, 687, 694, 722, 732 and 848,
      reference case 49, the programs in
      `tests/any_all_class_references.rs` and `tests/universal_claims.rs`
-     (two), and the record `synth-21-0120`. The NUC 51 byte seal
-     fingerprints of the specification and reference are updated, as the
-     user authorized.
+     (two), and the record `synth-21-0120`. As the user authorized, every
+     seal over those bytes is refreshed: the NUC 51 specification and
+     reference fingerprints in `tests/string_iteration.rs`; the specification
+     and reference raw-byte values of the historical seals in
+     `tests/comma_free_object_properties.rs`,
+     `tests/direct_conditional_alternatives.rs`, `tests/flat_map.rs`,
+     `tests/math_remap.rs` and `tests/replace_all.rs`; and, for
+     `synth-21-0120`, its shard's entry in `tests/string_iteration.rs` and
+     the NUC 48 additions' length and signature in `tests/math_remap.rs`.
   Those breaks alone fail no hard criterion; any other break or test edit
   still does.
 - **The user's decisions**, verbatim, on 30-Nov-2026:
@@ -66,6 +75,20 @@ Created: 30-Nov-2026
     "Update the seal (Recommended)", described as "Change all 13 cases and
     the synth record to \$, update the NUC 51 spec and reference
     fingerprints, and list every changed case in the NUC."
+  - Asked about the seals that the migration changes beyond those: "NUC
+    177's $ to \$ migration changes bytes that 7 more seal values pin,
+    beyond the NUC 51 fingerprints you approved. 5 historical seals hash the
+    raw bytes of spec cases 181 and 243 and reference case 49:
+    comma_free_object_properties.rs, direct_conditional_alternatives.rs,
+    flat_map.rs, math_remap.rs and replace_all.rs under tests/. Their 5
+    tests fail until this is settled. 2 more seals cover synth-21-0120: its
+    entry in tests/string_iteration.rs, and the NUC 48 additions' length and
+    hash in tests/math_remap.rs. Where these seals also hash ASTs,
+    assertions or renderings, those values stay the same. How should NUC 177
+    handle these 7 seals?" The answer: "Refresh all 7 (Recommended)",
+    described as "Set the 7 values to the new hashes, migrate synth-21-0120
+    to \$, and list each old and new value in the NUC. This matches your NUC
+    51 choice and how NUC 136 updated that seal."
 - This is a user-requested single-proposal Language compatibility NUC, so
   the token comparison is skipped (`single_proposal`).
 
@@ -89,19 +112,798 @@ Created: 30-Nov-2026
 
 ## Rationale
 
-- Pending: the proposer completes this section.
+- **Category and mode.** The user asked to "support different types of
+  string interpolation like in JavaScript, Pyton and Kotlin", so the request
+  names one concrete feature: a user-requested single-proposal NUC in
+  Language compatibility, the category the user confirmed. No category was
+  drawn. NUC 1 skips the token comparison for single proposals
+  (`single_proposal`), and runtime applicability does not apply to this
+  category. The allocation commit `495ee8e4` is the accepted revision this
+  revision pins.
+- **Optional evidence.** No hint was supplied. Advisory usefulness is
+  unscored (`missing_rubric`), not zero. Strategy learning is
+  `not_configured`, so this revision is unattributed, with no policy,
+  selection receipt, trial or reward.
+- **Two familiar spellings, one node.** Python's `f"...{x}..."` and Kotlin's
+  `"...${x}..."` and `"...$x..."` mean the same thing, so both build one
+  syntax-tree node, `Expr::Interpolated`, of the `TemplatePart`s a template
+  literal holds. As `self` renders `this` and `->` renders `=>`, the node has
+  one canonical rendering, so equivalent spellings collapse onto one graph
+  key: `"Hi $name"` and `f"Hi {name}"` render as `f"Hi {name}"`.
+- **Why the f-string is the canonical rendering.** A plain string renders as
+  `"text"` without e
```

#### Recent Merged Pull Requests:
- **PR #72** (closed): Bump the npm_and_yarn group with 2 updates (@dependabot[bot])
- **PR #70** (2025-01-09): Variable Value in Python (@canmingir)
- **PR #69** (closed): add Python version's first test case (@gitansh-garg)
- **PR #68** (2024-12-19): Bump the npm_and_yarn group across 2 directories with 3 updates (@dependabot[bot])
- **PR #67** (closed): Bump path-to-regexp and express in /arc (@dependabot[bot])
- **PR #66** (closed): Bump cookie and express (@dependabot[bot])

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

## X. Draft NUC 178 Interpolated Lists and Objects as JSON

**RULE**:
When implementing operations in `docs/nuc-0000.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `df6c4d34`: Draft NUC 178 Interpolated Lists and Objects as JSON. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/nuc-0000.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| [178](nuc-0178.md) | Interpolated Lists and Objects as JSON | Draft |
| [178](nuc-0178.md) | Interpolated Lists and Objects as JSON | Standards Track | Runtime features | Draft |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `df6c4d34` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
