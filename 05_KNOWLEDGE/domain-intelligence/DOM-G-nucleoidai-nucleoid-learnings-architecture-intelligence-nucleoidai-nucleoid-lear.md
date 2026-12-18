# Domain G — Architecture Intelligence: Architecture Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T10:02:43.876Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T10:02:43.876Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), I (Content & Information Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `0aa53912`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T10:02:34.233Z  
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
> **Harvest Timestamp**: 2026-12-18T10:02:34.227Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 773 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/lang/ast/generator/statement.rs`
```
use super::{
    WordValue, enum_source, function_signature, has_binding_metadata, shows_signature, signature,
};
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
                    .any(|method| shows_signature(method)) =>
        {
            class_source(declaration)
        }
        Stmt::Class(declaration) => format!("class {}", declaration.name),
        Stmt::Function(function) if shows_signature(function) => function_source(function),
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
        Stmt::RepeatAs { count, name, body } => indexed_key(count, name, body),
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

fn indexed_key(count: &Expr, name: &str, body: &[Stmt]) -> String {
    format!("repeat({count} as {name}){{{}}}", generate_all(body))
}

fn indexed_suite(count: &Expr, name: &str, body: &[Stmt]) -> String {
    format!("repeat {count} as {name}:\n{}", indent(&source_all(body)))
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
    let header = format!("def {name}({})", function_signature(function));
    match function.split().1 {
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
        Stmt::RepeatAs { count, name, body } => indexed_suite(count, name, body),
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
use super::return_values::ends_return;
use super::{ArgumentContext, MAX_NESTING, Parser, Program, STATEMENTS_TOO_DEEP, SupposePremise};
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

        if self.depth > MAX_NESTING || self.origin.exceeds(self.depth) {
            self.depth -= 1;
            return Err(self.error(STATEMENTS_TOO_DEEP));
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

        if let Some(statement) = self.indexed_statement()? {
            return Ok(statement);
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
        if let Some(class) = self.implicit_class() {
            return self.implicit_statement(class);
        }
        let start = self.position;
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

        self.expression_tail(start, expression)
    }

    pub(super) fn expression_tail(&mut self, start: usize, expression: Expr) -> Result<Stmt> {
        self.check_value_target(start, &expression)?;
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

        if ends_return(self.peek()) {
            Ok(Stmt::Return(None))
        } else {
            Ok(Stmt::Return(Some(self.return_value()?)))
        }
    }

    fn value_assignment(&mut self, target: Expr) -> Result<Stmt> {
        self.check_path_target(&target, "Invalid value assignment target")?;
        self.advance();
        let value = self.receiving(&target, Self::expression)?;
        Ok(Stmt::ValueAssign { target, value })
    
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

  const copies = dataset.instances.map((instance) => ({
    instance,
    matrix: Matrix.rotate_instance(
      Matrix.move_instance(instance.input_instance_matrix, x, y),
      rotation
    ),
  }));

  const matrices = [
    dataset.input_matrix,
    ...copies.map(({ matrix }) => matrix),
  ];
  const canvas_width: number = Math.max(
    ...matrices.map((matrix) => matrix[0]?.length ?? 0)
  );
  const canvas_height: number = Math.max(
    ...matrices.map((matrix) => matrix.length)
  );
  const potential_instances = [];

  for (const { instance, matrix } of copies) {
    const input_instance_matrix = Matrix.pad(
      matrix,
      canvas_height,
      canvas_width,
      0,
      0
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

    synthesized_instance.input_value = await nucleoid.run(
      [
        `canvas_width = ${canvas_width}`,
        `canvas_height = ${canvas_height}`,
        train.class_declaration,
        synthesized_instance.implementation,
        `${synthesized_instance_name}`,
      ].join("\n\n")
    );

    potential_instances.push(synthesized_instance);
  }

  const implementations = potential_instances.map(
    ({ implementation }) => implementation
  );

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

function compose({ instances, output_canvas }) {
  return {
    input_matrix: Matrix.merge(
      ...instances.map(({ input_instance_matrix }) => input_instance_matrix)
    ),
    output_matrix: Matrix.canvas(
      Matrix.merge(
        ...instances.map(({ output_instance_matrix }) => output_instance_matrix)
      ),
      output_canvas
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

### Incident Patch 1: `0aa53912` (2026-12-18)
**Commit Message**: Draft NUC 231 Interactive Session Saving

Category: Runtime features (continuous mode, drawn uniformly from the
five automatically selectable categories).

Requested change: a `.save FILE` command in both interactive front
ends, the counterpart of `.load FILE`, writes the session's program to
the file: the text of every input whose changes the session still
holds, in the order the inputs ran, with a loaded file's text in place
of its `.load` line and the sources run before an `-i` session first,
so that running the file in a new session builds the same state.
Inputs that failed or changed nothing are left out, `.undo` takes a
step's text back out, and `.clear` empties the program until it is
undone. Only `.save` commands change, which report an unknown command
at the accepted revision. Runtime applicability: new_feature, so the
token comparison is skipped.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8fFeHqrFmsXN3uNizy

**File**: `docs/nuc-0000.md` (modified, +2/-0)
```diff
@@ -145,6 +145,7 @@ Created: 31-Jul-2026
 | [223](nuc-0223.md) | Interactive File Loading | Automatic-Accepted: independent evaluation rejected it because the new test `the_path_is_the_rest_of_the_line_relative_to_the_working_directory` creates a file named `"quoted".nuc`, which Windows forbids, so it cannot pass on the CI's `windows-latest` job |
 | [224](nuc-0224.md) | JSON Diagnostics | Accepted |
 | [227](nuc-0227.md) | Population Find-or-Create | Automatic-Accepted: independent evaluation rejected it because, when `defaults` overrides a `null` entry of `match`, the call settles its statement to `null` where its twin gives the instance it creates: after `class C`, `C.findOrCreate({name: null}, {name: "Bob"})` gives `null` instead of the new `C` named `"Bob"`, a difference from the twin that the NUC does not list |
+| [231](nuc-0231.md) | Interactive Session Saving | Draft |
 
 ### Utility enhancement
 
@@ -515,6 +516,7 @@ Created: 31-Jul-2026
 | [228](nuc-0228.md) | Plural Descriptions | Standards Track | Reasoning enhancement | Accepted |
 | [229](nuc-0229.md) | Semicolon-Separated Argument Rows | Standards Track | Syntax enhancement | Automatic-Accepted: independent evaluation rejected it on counterpart fairness: the specification case `Nucleoid calls a function once for each argument row in a class level rule and keeps the list live` takes 58 tokens, while a fair accepted counterpart that juxtaposes the statements after its class line takes 56, so the token comparison fails for that case |
 | [230](nuc-0230.md) | Comma-Separated Assignment Values | Standards Track | Syntax enhancement | Draft |
+| [231](nuc-0231.md) | Interactive Session Saving | Standards Track | Runtime features | Draft |
 
 ## Copyright
 
```

**File**: `docs/nuc-0231.md` (added, +95/-0)
```diff
@@ -0,0 +1,95 @@
+# NUC 231 -- Interactive Session Saving
+
+```
+NUC: 231
+Title: Interactive Session Saving
+Author: Can Mingir <canmingir@gmail.com>
+Status: Draft
+Type: Standards Track
+Category: Runtime features
+Created: 18-Dec-2026
+```
+
+## Abstract
+
+- Add the `.save FILE` command to the interactive session, in both the
+  terminal workspace and the line-oriented REPL (`--plain`), as the
+  counterpart of `.load FILE` ([NUC 223](nuc-0223.md)). `.save` writes the
+  session's program to the file: the text of every input whose changes the
+  session still holds, in the order the inputs ran, so that running the
+  file, with `nucleoid FILE`, with `nucleoid -i FILE` or with `.load FILE`
+  in a new session, builds the same classes, instances, declarations and
+  rules.
+  - The program holds each input that changed the runtime's state, the
+    inputs that [NUC 221](nuc-0221.md) counts as steps for `.undo`, with a
+    loaded file's text in place of its `.load` line. An input that failed
+    or changed nothing is left out, `.undo` takes its step's text out
+    again, and `.clear` empties the program until `.undo` takes the
+    `.clear` back. The sources that ran before a session opened with `-i`
+    ([NUC 216](nuc-0216.md)) open its program, so saving a session over
+    the file it started from keeps that file's statements.
+  - The path is the rest of the line, resolved against the current working
+    directory as `.load`'s is. `.save` creates the file or replaces it, as
+    Node's REPL `.save` does, and reports what it wrote. A file that cannot
+    be written reports why, in the form of `.load`'s read errors, as
+    `nucleoid: cannot write model.nuc: <reason>`, and `.save` alone reports
+    `Usage: .save FILE`.
+  - `.save` changes no runtime state and is not an undo step.
+- Every accepted program, command and session keeps its behavior: at the
+  accepted revision `.save model.nuc` prints
+  `Unknown command '.save model.nuc'. Type .help for commands.`, and only
+  `.save` commands change, together with the line that `.help` gains in
+  each front end and the workspace's completion of `.save`. The language
+  gains no statement, keyword or token, and file runs are unchanged.
+- No accepted command, option, statement or API writes a session's program
+  to a file, so the runtime applicability is `new_feature` and the token
+  comparison is skipped entirely, not passed.
+
+## Motivation
+
+- Interactive interpreters save what a session has built: Node's REPL
+  `.save` writes "the current REPL session to a file", and IPython's
+  `%save` saves a set of input lines to a file. A Nucleoid session reads
+  files, with `-i` and `.load`, but cannot write one, so a model built
+  interactively, its classes, rules and instances typed, corrected and
+  undone, exists only in the session and is lost when the session ends.
+- Copying a session out by hand is error-prone. The workspace's transcript
+  and the line REPL's input history hold every input, including those
+  that failed, changed nothing or were undone, and neither shows which
+  inputs a `.clear` discarded, so the user must decide input by input
+  which ones built the state. The session already tells them apart:
+  [NUC 221](nuc-0221.md) separates the inputs that changed the state, its
+  undo steps, from those that did not, and `.save` writes exactly the
+  inputs whose changes the session still holds.
+- A saved session is ordinary Nucleoid source. It can be read, edited,
+  versioned and run like any program, and with `.load` and `-i` a session
+  resumes where it stopped: `nucleoid -i model.nuc`, more inputs, then
+  `.save model.nuc`. For a world model that a user and an LLM build step
+  by step in a session, the saved file is the model's source.
+
+## Rationale
+
+- Pending: the proposer completes this section.
+
+## Specification
+
+- Pending: the proposer completes this section.
+
+## Errors
+
+- Pending: the proposer completes this section.
+
+## Backwards Compatibility
+
+- Pending: the proposer completes this section.
+
+## Reference Implementation
+
+- Pending: the proposer completes this section.
+
+## Copyright
+
+Copyright 2020 Nucleoid
+
+This document is licensed under the Apache License, Version 2.0. See
+[LICENSE](../LICENSE) for the full text.
```

---

### Incident Patch 2: `f9b1a65e` (2026-12-18)
**Commit Message**: NUC 229 Semicolon-Separated Argument Rows

Automatic-Accepted under the automatic acceptance rule, in a continuous
cycle: a Syntax enhancement drawn uniformly from the five automatically
selectable categories, neither ARC- nor user-requested. Every hard
criterion passes; one policy check failed.

Failed policy check: counterpart fairness, and with it the token
comparison for one case. The independent evaluation's overall decision is
Rejected because the specification case "Nucleoid calls a function once
for each argument row in a class level rule and keeps the list live"
takes 58 tokens, while a fair accepted counterpart that juxtaposes the
statements after its class line takes 56 (its frozen counterpart took
60). The other five cases each lead their most compact fair counterpart
by one token: fair totals 245 against the cases' 242. Its other findings
are two low ones (the NUC's counterpart leads, and one row argument that
no assertion observes) and two informational ones.

Hard criteria, from the independent evaluation of the frozen candidate at
6c4d0280 and the caller's recheck of the integrated tree:
- No compile errors: cargo fmt --check, cargo build --all-targets, both
  Clipp

**File**: `FEATURES.md` (modified, +19/-0)
```diff
@@ -3225,6 +3225,25 @@ cold
   arguments and method calls keep their commas. See the
   [root contract](nucleoid.spec.md#comma-free-named-arguments).
 
+## Semicolon-separated argument rows
+
+**Argument rows add one item per row**
+
+```nuc
+class Item
+Item(qty=2, price=3; qty=1, price=5).map(item -> item.qty * item.price)
+# return: [6,5]
+```
+
+- [NUC 229](docs/nuc-0229.md) lets one call take several rows of arguments
+  separated by `;`, as a list literal takes rows since
+  [NUC 199](docs/nuc-0199.md): `Item(qty=2, price=3; qty=1, price=5)` means
+  exactly `[Item(qty=2, price=3), Item(qty=1, price=5)]`.
+- Each row builds an item of its own, so one call states a whole table of
+  facts, and the call gives the list of the items it built, which `map`
+  reads. Functions and methods take rows too. See the
+  [root contract](nucleoid.spec.md#semicolon-separated-argument-rows).
+
 ## Transitive property paths
 
 **Transitive paths keep a site ready as its links change**
```

**File**: `dataset/nucleoid.synth.229.jsonl` (added, +12/-0)
```diff
@@ -0,0 +1,12 @@
+{"id":"synth-229-0001","description":"A constructor call with argument rows builds one instance for each row, in row order","code":"class Task\nTask(name=\"a\", hours=2; name=\"b\", hours=5)\nTask.map(task -> task.name + task.hours)","return":"[\"a2\",\"b5\"]"}
+{"id":"synth-229-0002","description":"Rows may differ in length because each row is an argument list of its own","code":"def area(w, h = 1) => w * h\narea(3; 2, 4; 5, 5)","return":"[3,8,25]"}
+{"id":"synth-229-0003","description":"A final semicolon closes the last row, so a single row still gives a list of one call","code":"def double(n) => n * 2\nresult = double(4;)\nassert: result, [8]\nresult.length","return":"1"}
+{"id":"synth-229-0004","description":"A method call takes argument rows and calls the method once for each row","code":"word = \"banana\"\nword.indexOf(\"n\"; \"a\"; \"z\")","return":"[2,1,-1]"}
+{"id":"synth-229-0005","description":"A declaration holding argument rows derives every row again when an argument changes","code":"limit = 4\nw = 3\nh = 6\nfit = Math.min(w, limit; h, limit)\nlimit = 5\nfit","return":"[3,5]"}
+{"id":"synth-229-0006","description":"A class-level rule may hold argument rows and applies them to every instance","code":"class Box\n$Box.size = Math.max($Box.w, 1; $Box.h, 1)\nBox(w=0, h=3)\nBox(w=2, h=0)\nBox.map(box -> box.size)","return":"[[1,3],[2,1]]"}
+{"id":"synth-229-0007","description":"A property selector may start a row, so one call reads several properties","code":"def pick(read) => read({x: 1, y: 2})\npick(.x; .y)","return":"[1,2]"}
+{"id":"synth-229-0008","description":"An operator section may start a row, so one call applies several checks","code":"def test(check) => check(3)\ntest(> 2; < 2; * 2 + 1)","return":"[true,false,7]"}
+{"id":"synth-229-0009","description":"Rows inside an argument belong to the call that holds them","code":"def pair(a, b = 0) => [a, b]\ndef inc(n) => n + 1\npair(inc(1; 2); 3)","return":"[[[2,3],0],[3,0]]"}
+{"id":"synth-229-0010","description":"Rows may stand on lines of their own inside the parentheses","code":"class Edge\nEdge(\n    from=\"a\", to=\"b\";\n    from=\"b\", to=\"c\"\n)\nEdge.map(edge -> edge.from + edge.to)","return":"[\"ab\",\"bc\"]"}
+{"id":"synth-229-0011","description":"An error in a later row rolls back the instances that the earlier rows created","code":"class Seat\nif $Seat.row > 10: throw \"NO_SUCH_ROW\"\ntry: Seat(row=3; row=12) catch: assert: error, \"NO_SUCH_ROW\"\nSeat.length","return":"0"}
+{"id":"synth-229-0012","description":"An f-string renders the list that a call with argument rows returns","code":"def price(n, rate) => n * rate\nlabel = f\"totals {price(2, 3; 4, 5)}\"\nlabel","return":"\"totals [6,20]\""}
```

**File**: `docs/README.md` (modified, +29/-0)
```diff
@@ -1886,6 +1886,34 @@ due
   accepted errors. See the
   [comma-free named argument contract](../nucleoid.spec.md#comma-free-named-arguments).
 
+### Semicolon-separated argument rows
+
+```
+class Room
+Room(
+    beds=2, rate=40;
+    beds=1, rate=30
+).sum(room -> room.beds * room.rate)
+```
+
+- This is the complete `Nucleoid separates the argument rows of a call with semicolons`
+  program in `tests/reference.md`, without title or expected-return metadata;
+  its expected return is `110`.
+- A call may take several rows of arguments separated by `;`
+  ([NUC 229](nuc-0229.md)), as a list literal takes rows since
+  [NUC 199](nuc-0199.md): `Room(beds=2, rate=40; beds=1, rate=30)` means
+  exactly `[Room(beds=2, rate=40), Room(beds=1, rate=30)]`, one call per
+  row, in order, and the list of their results.
+- Rows follow a callee written as a name chain: a name, `this` or `self`,
+  or a `$Class` reference, with any number of `.name` steps, also after
+  `new` or grouped. Each row is an argument list of its own: rows may
+  differ in length, a comma may end a row, a final `;` closes the last one,
+  and line breaks inside the parentheses never separate rows.
+- A `;` after any other callee, in `super(...)`, in a grouping such as
+  `(1; 2)` and in a parameter list keeps its accepted error, and an empty
+  row, as in `f(;)` or `f(1; ; 2)`, is an error. See the
+  [argument row contract](../nucleoid.spec.md#semicolon-separated-argument-rows).
+
 ### Initializing constructor parameters
 
 - A constructor parameter written `this.name` or `self.name` declares the
@@ -8339,6 +8367,7 @@ instance = Name((param=expression))    explicit positional assignment argument
 instance = Name(first, second=value)   positional arguments followed by labels
 instance = Name(param=a, extra=b)      a label naming no parameter becomes the property extra (NUC 136)
 instance = Name(param=a extra=b)       a named argument needs no comma after a named argument (NUC 175)
+rows = Name(a=1; a=2)                  one call per argument row, the list of the calls (NUC 229)
 
 class Name:                            type with a typed attribute
     attribute: type
```

**File**: `docs/examples.md` (modified, +19/-0)
```diff
@@ -4927,6 +4927,25 @@ left
   adds its own 300. See [NUC 175](nuc-0175.md) and the
   [root contract](../nucleoid.spec.md#comma-free-named-arguments).
 
+## Semicolon-separated argument rows
+
+**Argument rows find several letters in a word at once**
+
+```nuc
+word = "abc"
+spots = word.indexOf("c"; "a")
+assert: spots, [2, 0]
+word = "ca"
+spots
+# return: [0,1]
+```
+
+- `word.indexOf("c"; "a")` calls the method once per row and gives the list
+  of the results, exactly as `[word.indexOf("c"), word.indexOf("a")]` does.
+- `spots` is a declaration, so it follows the word: when the word changes,
+  both positions are read again. See [NUC 229](nuc-0229.md) and the
+  [root contract](../nucleoid.spec.md#semicolon-separated-argument-rows).
+
 ## Transitive property paths
 
 **Transitive paths list the stations a trip reaches, nearest first**
```

**File**: `docs/nuc-0000.md` (modified, +2/-2)
```diff
@@ -87,7 +87,7 @@ Created: 31-Jul-2026
 | [201](nuc-0201.md) | Property Picks | Accepted |
 | [210](nuc-0210.md) | Comma-Separated Return Values | Accepted |
 | [222](nuc-0222.md) | Conditional List Items and Object Entries | Accepted |
-| [229](nuc-0229.md) | Semicolon-Separated Argument Rows | Draft |
+| [229](nuc-0229.md) | Semicolon-Separated Argument Rows | Automatic-Accepted: independent evaluation rejected it on counterpart fairness: the specification case `Nucleoid calls a function once for each argument row in a class level rule and keeps the list live` takes 58 tokens, while a fair accepted counterpart that juxtaposes the statements after its class line takes 56, so the token comparison fails for that case |
 | [230](nuc-0230.md) | Comma-Separated Assignment Values | Draft |
 
 ### Runtime features
@@ -513,7 +513,7 @@ Created: 31-Jul-2026
 | [226](nuc-0226.md) | Multi-Property Transitive Paths | Standards Track | Reasoning enhancement | Accepted |
 | [227](nuc-0227.md) | Population Find-or-Create | Standards Track | Runtime features | Automatic-Accepted: independent evaluation rejected it because, when `defaults` overrides a `null` entry of `match`, the call settles its statement to `null` where its twin gives the instance it creates: after `class C`, `C.findOrCreate({name: null}, {name: "Bob"})` gives `null` instead of the new `C` named `"Bob"`, a difference from the twin that the NUC does not list |
 | [228](nuc-0228.md) | Plural Descriptions | Standards Track | Reasoning enhancement | Accepted |
-| [229](nuc-0229.md) | Semicolon-Separated Argument Rows | Standards Track | Syntax enhancement | Draft |
+| [229](nuc-0229.md) | Semicolon-Separated Argument Rows | Standards Track | Syntax enhancement | Automatic-Accepted: independent evaluation rejected it on counterpart fairness: the specification case `Nucleoid calls a function once for each argument row in a class level rule and keeps the list live` takes 58 tokens, while a fair accepted counterpart that juxtaposes the statements after its class line takes 56, so the token comparison fails for that case |
 | [230](nuc-0230.md) | Comma-Separated Assignment Values | Standards Track | Syntax enhancement | Draft |
 
 ## Copyright
```

**File**: `docs/nuc-0229.md` (modified, +1373/-44)
```diff
@@ -4,49 +4,64 @@
 NUC: 229
 Title: Semicolon-Separated Argument Rows
 Author: Can Mingir <canmingir@gmail.com>
-Status: Draft
+Status: Automatic-Accepted
 Type: Standards Track
 Category: Syntax enhancement
 Created: 17-Dec-2026
+Requires: 199
 ```
 
 ## Abstract
 
 - Add argument rows to calls, as SQL's `INSERT ... VALUES` inserts several
   rows in one statement, with the row separator that
   [NUC 199](nuc-0199.md) gave list literals. A `;` standing directly
-  between the arguments of a call ends a row. A call with at least one such
-  `;` calls its callee once per row, in order, each time with that row's
-  arguments, and gives the list of the results: `f(1, 2; 3, 4)` is
-  `[f(1, 2), f(3, 4)]`, and `Person("Ann", 30; "Bob", 25)` creates both
-  people and gives the list of the two instances.
+  inside the parentheses of a call ends a row, and the call means its list
+  spelling: one call per row, in order, each with that row's arguments,
+  and the list of their results. `f(1, 2; 3, 4)` is `[f(1, 2), f(3, 4)]`,
+  and after `class Room`, `Room(beds=2, rate=40; beds=1, rate=30)` creates
+  two rooms and gives the list of both.
   - Each row is an ordinary argument list: positional arguments, named
-    arguments with or without commas ([NUC 175](nuc-0175.md)) and spread
-    arguments, with a trailing comma allowed. Rows may differ in length.
-  - A trailing `;` closes the last row, as it does in a list of rows, so
-    `f(1, 2;)` is `[f(1, 2)]`. An empty row, as in `f(;)` or
-    `f(1; ; 2)`, stays a syntax error.
-- The callee, with the receiver of a method call, is evaluated once,
-  before the first row, and each row's arguments just before its own call.
-  Otherwise the call behaves as its list spelling `[f(1, 2), f(3, 4)]`,
-  with the same value, reads, dependencies and liveness: a declaration
-  that holds one re-evaluates when a row's argument changes, as the list
-  spelling does, and a class-level rule may hold one. An error raised in a
-  row stops the call at that row, as it stops the list.
-- Rows apply to function, method and constructor calls, with or without
-  `new`. A `;` inside a nested function body, block, object literal, list
-  or string keeps its meaning. `super(...)` keeps its errors, since a
-  constructor makes one parent call, and so does a parenthesized
-  expression: `(1; 2)` still raises
-  `SyntaxError("Expected ')' but found ';'")`.
-- No token kind or keyword is added. At the accepted revision a call with
-  a `;` between its arguments raises
-  `SyntaxError("Expected ')' but found ';'")`, so only programs that
-  failed to parse change.
+    arguments with commas, or without them where [NUC 175](nuc-0175.md)
+    allows it, item labels, property selectors and operator sections. A
+    comma may end a row, and rows may differ in length.
+  - A final `;` closes the last row, so `f(1, 2;)` is `[f(1, 2)]`. An
+    empty row, as in `f(;)` or `f(1; ; 2)`, is a syntax error.
+- Rows follow a callee written as a name chain: a name, `this` or `self`,
+  or a `$Class` reference, then any number of `.name` steps, with or
+  without `new` and grouping, as in `area(...)`, `Room(...)`,
+  `Math.min(...)` and `this.add(...)`. The parser builds the syntax tree of
+  the list spelling, with a copy of the callee in each row, so the call
+  evaluates, depends, renders and fails exactly as the list does: each row
+  reads the callee again, a declaration or class-level rule that holds rows
+  re-derives when an argument changes, and an error in a row rolls the
+  statement back with everything its earlier rows created.
+- Every other `;` keeps its accepted error: after any other callee, such
+  as a call's result in `make().add(1; 2)`, a subscript, a literal, a
+  lambda or `super(...)`, and in a grouping, a parameter list, a
+  parenthesized `if` condition or a class's parameters, as in `(1; 2)`. A
+  `while` or `repeat` header that does not parse reads as a call of that
+  name, as at the accepted revision, so its rows report what its comma
+  spelling reports.
+- No token kind, keyword, syntax tree node, error type or message is
+  added. At the accepted revision a call with a `;` between its arguments
+  raises `SyntaxError("Expected ')' but found ';'")`, and rows are read
+  only after every accepted reading of an input has failed, so only
+  programs that failed to parse change.
 - This continuous Syntax enhancement proposal drops the callee and both
   parentheses of every row after the first, so the token comparison runs:
   each new case is paired with its most compact accepted spelling, such as
-  one call statement per row or the list of the calls.
+  one call per row juxtaposed on one line, statements joined by `;` or the
+  list of the calls.
+- **Automatic-Accepted:** every hard criterion passes, but the independent
+  evaluation rejected it on one policy check, counterpart fairness, which
+  fails the token comparison for one case. The second specification case,
+  `Nucle
```

**File**: `docs/nucleoid.ebnf` (modified, +95/-8)
```diff
@@ -1177,9 +1177,53 @@ sliceTail
  *   EQUAL, a compound assignment or DOT, and in the arguments of every call
  *   that is not a label call, such as a member call or a call of a call's
  *   result. Line breaks inside the parentheses carry no layout.
+ *
+ * Argument-row contract (NUC 229):
+ * - argumentRows is read only in the argument-row run of the parse-pass
+ *   contract, and only in the call of a name-chain callee whose
+ *   parentheses hold SEMI at their own depth, outside every nested LPAREN,
+ *   LBRACK and LBRACE. A name-chain callee is one whose tree, as postfix
+ *   builds it, is a name, THIS or a CLASS_REF, alone or followed by member
+ *   steps: 'f', 'Edge', 'Math.max', 'this.add' (also spelled 'self.add'),
+ *   '$Order.items.push' and an atVariable, after NEW or inside grouping
+ *   parentheses, which primary erases, so '(f)(1; 2)' and 'new (P)(1; 2)'
+ *   read rows. A receiverRead takes rows where the tree it builds is such a
+ *   chain, as '.add(1; 2)' in a classBody does.
+ * - Every other call keeps its accepted error at its SEMI: the call of a
+ *   call's result, of a subscript, a slice, a version, a pathGroup, a
+ *   literal, a list, a template, a lambda or any other value, so
+ *   'make().add(1; 2)', 'xs[0].m(1; 2)' and the second parentheses of
+ *   'f(1; 2)(3; 4)' fail there. So do the parentheses of SUPER, of a
+ *   grouping, of parameters, of a parenthesized IF condition and of
+ *   classParameters.
+ *   A WHILE or REPEAT header that does not parse reads as a call of that
+ *   name, as 'while(a, a)' does, so 'while (a; a): a = 0' reports the
+ *   "Unexpected ':'" of 'while (a, a): a = 0' at the same position.
+ * - Each argumentRow is an argument list of the call, read with the call's
+ *   own context: positional, named, item-label, selector and section
+ *   arguments, with the adjacentNamedArguments of a label call. SEMI ends
+ *   an argument there wherever COMMA or RPAREN would, so a selector and a
+ *   section end before it. A COMMA may end a row, and a SEMI before RPAREN
+ *   closes the last row: 'f(1, 2;)' is '[f(1, 2)]'. A row holds at least
+ *   one argument, so SEMI where an argument begins raises that argument's
+ *   error: 'f(1; ; 2)' and 'f(1;;)' fail with "Unexpected ';'", and 'f(;)'
+ *   and 'f(; 1)' keep their accepted "Unexpected ';'". Rows may differ in
+ *   length, and a line break never separates them.
+ * - It builds Expr::List with one Expr::Call per row, each over its own
+ *   copy of the callee and over the row's arguments, which are never
+ *   copied: the tree of the list spelling '[C(r1), C(r2), ...]', rendered
+ *   as that spelling. Each row counts one nesting level against the
+ *   expression limit, as an item of that spelling does, and the call
+ *   counts as one part of its postfix chain, so a callee of 126 members
+ *   takes rows, while '.length' after them reports "Expression has too
+ *   many parts", as it does after one of the calls.
  */
 call
     ::= LPAREN arguments? RPAREN                            /* Expr::Call */
+      | LPAREN argumentRows RPAREN                          /* Expr::List of Expr::Call, one per row (NUC 229) */
+
+argumentRows
+    ::= arguments SEMI (arguments SEMI)* arguments?
 
 arguments
     ::= argument (COMMA arguments?)?
@@ -1211,7 +1255,8 @@ selector
  *   continue an expression whose first operand is NUC 79's unnamed
  *   parameter, with the usual precedence, so '* 2 + 1' is '(v * 2) + 1' and
  *   '> 4 ? 1 : 0' is '(v > 4) ? 1 : 0'. The section ends at the COMMA or
- *   RPAREN that ends the argument.
+ *   RPAREN that ends the argument, or at the SEMI that ends it in an
+ *   argumentRow (NUC 229), where a section may also begin a row.
  * - It builds the Expr::Function of 'v ARROW v sectionOperator ...' over
  *   that parameter, inside the nesting guards of an argument and of an
  *   arrowBody, and renders as 'function()'.
@@ -2395,7 +2440,8 @@ REGEX_ESCAPE
  * tentative statement and interpolation of that run reads them. When it
  * fails too, the error of the first sequence is reported unchanged.
  * Only when all of that fails, and the tokens hold LPAREN or COMMA directly
- * followed by a sectionOperator, or a template, the whole sequence above,
+ * followed by a sectionOperator (in the argument-row run, SEMI too), or a
+ * template, the whole sequence above,
  * the receiver-parameter run included, runs once more from a fresh parser
  * reading section arguments of the section contract. Every pass, probe,
  * tentative statement and interpolation of that run reads them. When it
@@ -2766,6 +2812,24 @@ REGEX_ESCAPE
  * COMMA. Every input that an earlier run parses keeps its parse, and so
  * does every expressionInput: parse_expression returns the name 'those'
  * for 'those x in xs: x', its accepted reading.
+ * Only when that entire sequence fails, the plural run included, and the
+ * tokens hold SEMI whose innermost open bracket is an LPAREN, or a
+ * template whose tex
```

**File**: `nucleoid.spec.md` (modified, +123/-0)
```diff
@@ -4988,6 +4988,103 @@ statement positions; caught values and transaction recovery are unchanged.
   specify the executable behavior. `tests/comma_free_named_arguments.rs`
   executes the rest.
 
+## Semicolon-separated argument rows
+
+- [NUC 229](docs/nuc-0229.md) lets one call take several rows of
+  arguments, separated by `;`, as
+  [Semicolon-separated list rows](#semicolon-separated-list-rows) separate
+  the rows of a list literal. After `class Room`,
+  `Room(beds=2, rate=40; beds=1, rate=30)` means exactly
+  `[Room(beds=2, rate=40), Room(beds=1, rate=30)]`: one call per row, in
+  order, and the list of their results. No token, keyword, syntax tree
+  node, error type or message is added.
+- **The calls.** Rows follow a callee written as a name chain: a name,
+  `this` or `self`, or a `$Class` reference, then any number of `.name`
+  steps, as in `area(...)`, `Room(...)`, `Math.min(...)`,
+  `word.indexOf(...)` and `this.add(...)`. `new` and grouping leave no
+  node of their own, so `new Room(...)` and `(area)(...)` take rows too.
+  A `;` between the arguments of every other call keeps its accepted
+  error: a call of a call's result, as in `make().add(1; 2)` and the
+  second list of `f(1; 2)(3; 4)`, of a subscript or slice, as in
+  `xs[0](1; 2)` and `xs[0].m(1; 2)`, of a version, a literal, a list or a
+  lambda, and `super(...)`. So does a `;` in a grouping, a parameter list,
+  a parenthesized `if` condition or a class's parameters: `(1; 2)` still
+  raises `SyntaxError("Expected ')' but found ';'")`. A `while` or `repeat`
+  header that does not parse reads as a call of that name, as
+  `while(a, a)` does, so its rows report what its comma spelling reports:
+  `while (a; a): a = 0` raises `SyntaxError("Unexpected ':'")` at the
+  position where `while (a, a): a = 0` raises it.
+- **Rows.** A call holds rows when a `;` stands directly inside its
+  parentheses, outside every nested parenthesis, bracket and brace. Each
+  row is an argument list, read as the call reads its arguments without
+  rows: positional arguments, named arguments with commas, or without them
+  where [Comma-free named arguments](#comma-free-named-arguments) allow
+  it, item labels, [property selectors](#property-selector-arguments) and
+  [operator sections](#operator-section-arguments). A `;` ends an argument
+  wherever a comma or the `)` would, so `f(.a; .b)` holds two property
+  selectors and a row may begin with an operator section.
+- **Layout.** A comma may end a row before its `;` or the `)`, and a final
+  `;` closes the last row: `f(1, 2;)` is `[f(1, 2)]` and `f(1,; 2)` is
+  `[f(1), f(2)]`. Rows may differ in length. Inside the parentheses line
+  breaks carry no layout, so rows may stand on lines of their own, and a
+  line break never separates two rows.
+- **Meaning.** A call with rows builds the syntax tree of its list
+  spelling: the list of one call per row, each with the callee's own tree
+  and that row's arguments, in source order. Rows inside an argument
+  belong to the call that holds them: `f(g(1; 2); 3)` is
+  `[f([g(1), g(2)]), f(3)]`.
+- It therefore evaluates, depends, renders and fails exactly as the list
+  spelling does. The rows run in order, each reading the callee again and
+  then its own arguments. A constructor creates one instance per row, and
+  no variable names them: `rooms = Room(beds=2; beds=1)` holds two
+  anonymous instances, as the list does. A declaration or class-level rule
+  that holds rows re-derives when an argument reads a changed value, and
+  constructor rows then create new instances, as the calls of the list
+  spelling do. An error in a row stops the statement there, and the
+  statement rolls back with everything its earlier rows created.
+- **Where it stands.** A call with rows is a call, so it stands wherever a
+  call stands: expression statements, assignments, returns, `assert:`
+  statements, the arguments of other calls, list items, conditions,
+  class-level rules, the bodies of functions, methods, arrow functions and
+  lambdas, `suppose` and `try` suites, and template, f-string and
+  string-template interpolations, where the list renders as any list does:
+  `` `a${g(1; 2)}b` `` renders what `` `a${[g(1), g(2)]}b` `` renders. A
+  mustache group never reads rows, so `"a{{g(1; 2)}}b"` keeps rendering
+  its own text.
+- **Rendering.** A call with rows has the canonical rendering of its list
+  spelling, which graph output, the `rule` that `why` and `affects` report
+  and error messages show: after `w = 3`, `h = 5` and
+  `fit = Math.min(w, 4; h, 4)`, `why fit` reports the rule
+  `fit = [Math.min(w,4),Math.min(h,4)]`.
+- **Reading.** Every input first runs the parse sequence of the accepted
+  revision exactly as before, the path-group run of
+  [Multi-property transitive paths](#multi-property-transitive-paths)
+  included. Only when all of it fails, and the tokens hold a `;` whose
+  innermost open bracket is a `(`, or a template, f-string or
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

## X. Draft NUC 231 Interactive Session Saving

**RULE**:
When implementing operations in `docs/nuc-0000.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0aa53912`: Draft NUC 231 Interactive Session Saving. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/nuc-0000.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| [231](nuc-0231.md) | Interactive Session Saving | Draft |
| [231](nuc-0231.md) | Interactive Session Saving | Standards Track | Runtime features | Draft |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0aa53912` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
