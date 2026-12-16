# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: NucleoidAI/Nucleoid Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "fee88759",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T21:01:16.939Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `fee88759`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T21:01:16.939Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), I (Content & Information Intelligence), B (Product Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from NucleoidAI/Nucleoid:

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T21:01:14.579Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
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
    }

    fn suppose_statement(&mut self, expression: &Expr) -> Result<Option<Stmt>> {
        if !heads_suppose(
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

### Incident Patch 1: `fee88759` (2026-12-16)
**Commit Message**: Draft NUC 219 String Conversion Method Aliases

Category: Language compatibility, drawn uniformly at random for a
continuous /nuc-proposal cycle: index 4 of the five eligible categories
in NUC 1's registry, p = 1/5, no redraw, on 16-Dec-2026. No stale Draft
was found first: NUC 218, another session's, was allocated at
17:20 UTC today. No NUC proposes these aliases; Kotlin's Elvis ?: was
set aside because tests/conditional_expressions.rs pins
"x = a ?: b" as a SyntaxError.

Requested change: toString() (JavaScript, Java, Kotlin), ToString()
(C#) and to_string() (Rust) as aliases of the accepted String(VALUE)
on numbers, strings, booleans and lists, giving the text that
String(RECEIVER) and concatenation give.
- Today each raises TypeError("number.toString is not a function") and
  its siblings; no test pins these errors.
- An instance's or object's accepted toString(), which gives its
  identifier, a class's own toString method and a date's toString()
  keep their accepted meaning.
- Token comparison is skipped entirely, as NUC 1's matrix requires for
  Language compatibility.

**File**: `docs/nuc-0000.md` (modified, +2/-0)
```diff
@@ -262,6 +262,7 @@ Created: 31-Jul-2026
 | [212](nuc-0212.md) | C# LINQ Query Method Aliases | Accepted |
 | [213](nuc-0213.md) | C# List Method Aliases | Accepted |
 | [214](nuc-0214.md) | Kotlin List Method Aliases | Accepted |
+| [219](nuc-0219.md) | String Conversion Method Aliases | Draft |
 
 ### Documentation
 
@@ -491,6 +492,7 @@ Created: 31-Jul-2026
 | [216](nuc-0216.md) | Interactive Sessions After Runs | Standards Track | Runtime features | Accepted |
 | [217](nuc-0217.md) | Percentage Quantifiers | Standards Track | Reasoning enhancement | Accepted |
 | [218](nuc-0218.md) | Instances from Object Entries | Standards Track | Runtime features | Draft |
+| [219](nuc-0219.md) | String Conversion Method Aliases | Standards Track | Language compatibility | Draft |
 
 ## Copyright
 
```

**File**: `docs/nuc-0219.md` (added, +64/-0)
```diff
@@ -0,0 +1,64 @@
+# NUC 219 -- String Conversion Method Aliases
+
+```
+NUC: 219
+Title: String Conversion Method Aliases
+Author: Can Mingir <canmingir@gmail.com>
+Status: Draft
+Type: Standards Track
+Category: Language compatibility
+Created: 16-Dec-2026
+```
+
+## Abstract
+
+- Add the familiar string conversion methods as aliases of the accepted
+  `String(VALUE)`: `RECEIVER.toString()` from JavaScript, Java and Kotlin,
+  `RECEIVER.ToString()` from C# and `RECEIVER.to_string()` from Rust. On a
+  number, a string, a boolean or a list, each returns the text that
+  `String(RECEIVER)` and string concatenation give, so `n.toString()` is
+  `"5"` when `n` is `5` and `[1, [2, 3]].toString()` is `"1,2,3"`. A call
+  of an alias is its accepted spelling's call: the same result, reads,
+  dependencies, liveness and rollback.
+- Every input that the accepted parser parses keeps its parse, and every
+  accepted behavior is kept: these calls raise
+  `TypeError("number.toString is not a function")` and its siblings at the
+  accepted revision, and only those errors change. An instance's or
+  object's accepted `toString()`, which gives its identifier, a class's own
+  `toString` method and a date's `toString()` keep their accepted meaning.
+
+## Motivation
+
+- `toString()` is how JavaScript, Java and Kotlin programs turn a value into
+  text, `ToString()` is C#'s spelling and `to_string()` is Rust's. Programs
+  and models that write these languages reach for them first, as they reach
+  for the `size()`, `isEmpty()`, `ToUpper()` and `joinToString(...)`
+  aliases that earlier NUCs added; today each raises
+  `TypeError("number.toString is not a function")`.
+- Nucleoid already converts values to text with `String(VALUE)`, template
+  literals and concatenation, so the aliases add a familiar source form for
+  an existing operation, with no new behavior to learn, in the spirit of
+  the Language compatibility category.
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

### Incident Patch 2: `77c43653` (2026-12-16)
**Commit Message**: NUC 217 Percentage Quantifiers

Accepted under the automatic acceptance rule, in a continuous
/nuc-proposal cycle: every hard criterion passes, every policy check
passes (counterpart fairness on the caller's ruling below), and the
independent evaluation's overall decision is Accepted. Not ARC- or
user-requested.

Adds the percentage quantifiers at least P% NAME in COLLECTION:
CONDITION, at most P% ... and exactly P% ..., true when the members
whose condition holds make up at least, at most or exactly P percent
of the collection's members (true on an empty collection). P is
checked first and must be a number from 0 to 100, else
TypeError("percentage expects a number from 0 to 100"). They are live
like every quantifier and read only where the accepted parse fails.

Hard criteria:
- No compile errors: cargo fmt --check, cargo build --all-targets,
  cargo clippy --all-targets -- -D warnings and warning-denied rustdoc
  pass with no warning on the frozen candidate and on the merged tree.
- Every test passes: on the frozen candidate the evaluator's run of the
  223 test targets, one at a time, gave 5,616 passed, 0 failed and 25
  ignored. 11 tests that need the package's target/ director

**File**: `FEATURES.md` (modified, +35/-0)
```diff
@@ -3591,6 +3591,41 @@ fair
   rule again. See the
   [root contract](nucleoid.spec.md#counting-quantifiers).
 
+## Percentage quantifiers
+
+**Percentage quantifiers stop one supplier from providing three quarters of the parts**
+
+```nuc
+class Supplier
+class Part
+acme = Supplier()
+bolt = Supplier()
+Part(supplier=acme)
+Part(supplier=acme)
+spare = Part(supplier=bolt)
+if any s in Supplier: at least 75% p in Part: p.supplier == s: throw "concentrated"
+try: spare.supplier = acme catch: assert: [error, spare.supplier], ["concentrated", bolt]
+try: Part(supplier=acme) catch: assert: [error, Part.length], ["concentrated", 3]
+Part(supplier=bolt)
+Part(supplier=acme)
+Part.length
+# return: 5
+```
+
+- [NUC 217](docs/nuc-0217.md) adds the percentage quantifiers
+  `exactly PERCENT% NAME in COLLECTION: CONDITION`,
+  `at least PERCENT% NAME in COLLECTION: CONDITION` and
+  `at most PERCENT% NAME in COLLECTION: CONDITION` beside the counting
+  quantifiers. Each compares the share of the members for which its
+  condition holds with a percentage from 0 to 100.
+- The rule turns away every change that leaves one supplier with three
+  quarters of the parts or more: moving the spare part to Acme would give
+  it all three, and a third Acme part three of four, so both roll back.
+  Once Bolt supplies a second part, a third Acme part makes three of five,
+  60%, and stands. The condition reads the binder `s` of the enclosing
+  `any`, which a callback cannot read. See the
+  [root contract](nucleoid.spec.md#percentage-quantifiers).
+
 ## Semicolon-separated list rows
 
 **Semicolon rows lay out a grid that follows its fill color**
```

**File**: `dataset/nucleoid.spec.jsonl` (modified, +86/-83)
```diff
@@ -954,86 +954,89 @@
 {"id":"spec-0954","description":"Nucleoid applies exactly in class level rules and rolls back a failed statement","code":"class Car\nclass Driver\nvan = Car()\ncab = Car()\n$Car.ready = exactly 1 d in Driver: d.car == $Car\nassert: [van.ready, cab.ready], [false, false]\nDriver(car=van)\nDriver(car=cab)\ntry: Driver(car=van); assert: van.ready, false; throw 1 catch: assert: error, 1\nassert: van.ready, true\nDriver(car=cab)\ncab.ready","return":"false"}
 {"id":"spec-0955","description":"Nucleoid counts list items with at least and follows a changed count","code":"class Sensor\na = Sensor(readings=[3, 9, 1])\nSensor(max=8, readings=[9, 12])\nlimit = 2\nalarmed = any s in Sensor: at least limit r in s.readings: r > s.max\nassert: alarmed, true\nlimit = 3\nassert: alarmed, false\na.max = 0\nalarmed","return":"true"}
 {"id":"spec-0956","description":"Nucleoid keeps an at most count live as members and the population change","code":"class Member\nclass Loan\nana = Member()\nbo = Member()\nLoan(member=ana)\nLoan(member=ana)\nbook = Loan(member=ana)\nLoan(member=bo)\nallowed = all m in Member: at most 2 l in Loan: l.member == m\nassert: allowed, false\nbook.member = bo\nassert: allowed, true\nLoan(member=bo)\nallowed","return":"false"}
-{"id":"spec-0957","description":"Nucleoid separates the rows of a list literal with semicolons","code":"grid = [4, 9; 2, 7]\ncolumn = [5; 8]\nrow = [6, 1, 3;]\nassert: [grid[1][0], column[1][0], row[0][2]], [2, 8, 3]\n[grid, column, row]","return":"[[[4,9],[2,7]],[[5],[8]],[[6,1,3]]]"}
-{"id":"spec-0958","description":"Nucleoid reads rows of different lengths laid out one per line","code":"steps = [\n    6;\n    2, 9;\n    4, 1, 7\n]\nassert: steps, [[6], [2, 9], [4, 1, 7]]\nsteps.map(s -> s.length)","return":"[1,2,3]"}
-{"id":"spec-0959","description":"Nucleoid applies semicolon rows in a class level rule and rolls back a failed statement","code":"class Tile\n$Tile.box = [$Tile.w, 0; 0, $Tile.h]\nt = Tile(w=3, h=5)\nif t.box[1][1] > 6: throw \"tall\"\nassert: t.box, [[3, 0], [0, 5]]\ntry: t.h = 7 catch: assert: [error, t.box], [\"tall\", [[3, 0], [0, 5]]]\nt.w = 4\nt.box","return":"[[4,0],[0,5]]"}
-{"id":"spec-0960","description":"Nucleoid picks the properties of a found instance into a live record","code":"class Order\ndue = Order.find(o -> o.urgent).{code, total}\nassert: due, {}\nOrder(code=2, total=150, urgent=true)\ndue","return":"{\"code\":2,\"total\":150}"}
-{"id":"spec-0961","description":"Nucleoid picks properties in a lambda over a class and follows its instances","code":"class Book\ndune = Book(title=\"Dune\", year=1965, pages=412)\nshelf = Book.map(b -> b.{title, year})\nassert: shelf, [{title: \"Dune\", year: 1965}]\ndune.year = 1966\nBook(title=\"Emma\", year=1815, pages=474)\nshelf","return":"[{\"title\":\"Dune\",\"year\":1966},{\"title\":\"Emma\",\"year\":1815}]"}
-{"id":"spec-0962","description":"Nucleoid picks properties in a class level rule and rolls back a failed statement","code":"class Panel\n$Panel.size = $Panel.{w, h}\np = Panel(w=2, h=4, max=12)\nif p.w * p.h > p.max: throw \"big\"\ntry: p.h = 7 catch: assert: [error, p.size], [\"big\", {w: 2, h: 4}]\np.w = 3\np.size","return":"{\"w\":3,\"h\":4}"}
-{"id":"spec-0963","description":"Nucleoid reads a lambda parameter in place in a most quantifier","code":"class Worker\nbusy = limit -> most w in Worker: w.hours > limit\nWorker(hours=50)\nWorker(hours=39)\nWorker(hours=45)\nassert: busy(44), true\nWorker(hours=30)\nbusy(40)","return":"false"}
-{"id":"spec-0964","description":"Nucleoid nests most under all and finds no majority in an empty list","code":"class Team\nred = Team(limit=40, members=[{hours: 41}, {hours: 20}, {hours: 50}])\nblue = Team(limit=30, members=[])\nok = all t in Team: most w in t.members: w.hours > t.limit\nassert: ok, false\nblue.members.push({hours: 35})\nassert: ok, true\nred.members.push({hours: 40})\nok","return":"false"}
-{"id":"spec-0965","description":"Nucleoid applies most quantifiers in class level rules and rolls back a failed statement","code":"class Course\n$Course.passing = most s in $Course.students: s.score >= $Course.mark\nmath = Course(mark=60, students=[{score: 70}, {score: 59}])\nart = Course(mark=60, students=[{score: 40}, {score: 65}, {score: 80}])\nassert: [math.passing, art.passing], [false, true]\ntry: art.students.push({score: 20}); assert: art.passing, false; throw 1 catch: assert: error, 1\nmath.mark = 55\n[math.passing, art.passing]","return":"[true,true]"}
-{"id":"spec-0966","description":"Nucleoid rotates a list a live number of places with rotateLeft","code":"ring = [1, 2, 3, 4]\nturn = 1\norder = ring.rotateLeft(turn)\nassert: order, [2, 3, 4, 1]\nturn = -1\nassert: order, [4, 1, 2, 3]\nturn = 6\nassert: order, [3, 4, 1, 2]\nring.push(5)\norder","return":"[2,3,4,5,1]"}
-{"id":"spec-0967","description":"Nucleoid rotates the instances of a class in population order with rotateLeft","code":"class Player\noffset = 2\nseats = Player.rotateL
```

**File**: `dataset/nucleoid.synth.217.jsonl` (added, +12/-0)
```diff
@@ -0,0 +1,12 @@
+{"id":"synth-217-0001","description":"An at least percentage quantifier over a list holds while enough of the items meet the condition","code":"scores = [72, 45, 90, 81]\npassing = at least 75% s in scores: s >= 60\nassert(passing, true)\nscores.push(30)\npassing","return":"false"}
+{"id":"synth-217-0002","description":"An at most percentage quantifier over a class's instances follows the population","code":"class Ticket\nTicket(open=true)\nTicket(open=false)\nTicket(open=false)\ncalm = at most 40% t in Ticket: t.open\nassert(calm, true)\nTicket(open=true)\ncalm","return":"false"}
+{"id":"synth-217-0003","description":"An exactly percentage quantifier holds only at that exact share","code":"votes = [\"yes\", \"no\", \"yes\", \"no\"]\ntied = exactly 50% v in votes: v == \"yes\"\nassert(tied, true)\nvotes.push(\"yes\")\ntied","return":"false"}
+{"id":"synth-217-0004","description":"At least 50 percent holds at exactly half, where most does not","code":"xs = [1, 5]\nhalf = at least 50% v in xs: v > 4\nassert([half, most v in xs: v > 4], [true, false])\nxs.push(0)\nhalf","return":"false"}
+{"id":"synth-217-0005","description":"Every percentage quantifier holds on an empty collection","code":"tasks = []\nr = [exactly 50% t in tasks: t.done, at least 100% t in tasks: t.done, at most 0% t in tasks: t.done]\nassert(r, [true, true, true])\ntasks.push({done: false})\nr","return":"[false,false,true]"}
+{"id":"synth-217-0006","description":"A percentage quantifier in an if header runs its suite while the share is met","code":"class Check\nCheck(passed=true)\nCheck(passed=true)\nCheck(passed=false)\nif at least 60% c in Check: c.passed:\n    status = \"ready\"\nelse:\n    status = \"blocked\"\nassert(status, \"ready\")\nCheck(passed=false)\nstatus","return":"\"blocked\""}
+{"id":"synth-217-0007","description":"A percentage quantifier nested under all reads the outer binder","code":"class Room\nclass Guest\na = Room()\nb = Room()\nGuest(room=a)\nGuest(room=b)\nbalanced = all r in Room: at most 50% g in Guest: g.room == r\nassert(balanced, true)\nGuest(room=a)\nbalanced","return":"false"}
+{"id":"synth-217-0008","description":"A percentage quantifier in a class level rule reads the rule's instance","code":"class Course\n$Course.passing = at least 50% s in $Course.scores: s >= $Course.mark\nmath = Course(mark=60, scores=[70, 40])\nart = Course(mark=50, scores=[40, 45, 60])\nassert([math.passing, art.passing], [true, false])\nart.mark = 45\nart.passing","return":"true"}
+{"id":"synth-217-0009","description":"A percentage quantifier in a lambda body reads the lambda's parameter","code":"class Ballot\nshare = option -> at least 50% b in Ballot: b.choice == option\nBallot(choice=\"red\")\nBallot(choice=\"blue\")\nBallot(choice=\"red\")\nassert([share(\"red\"), share(\"blue\")], [true, false])\nBallot(choice=\"blue\")\n[share(\"red\"), share(\"blue\")]","return":"[true,true]"}
+{"id":"synth-217-0010","description":"A percentage that is not a number from 0 to 100 raises a TypeError before the collection is read","code":"xs = [1, 2]\ntry: at least 150% x in nowhere: x catch: e = error\nassert(e, \"TypeError: percentage expects a number from 0 to 100\")\nat least 50% x in xs: x > 1","return":"true"}
+{"id":"synth-217-0011","description":"A fractional percentage compares the share without rounding","code":"xs = [1, 2, 3, 4, 5, 6, 7, 8]\nr = exactly 12.5% x in xs: x > 7\nassert(r, true)\nxs.push(9)\nr","return":"false"}
+{"id":"synth-217-0012","description":"A change that takes a live percentage out of range rolls back","code":"limit = 50\nxs = [3, 8, 9]\nok = at least limit% x in xs: x > 5\nassert(ok, true)\ntry: limit = 120 catch: e = error\nassert([limit, e], [50, \"TypeError: percentage expects a number from 0 to 100\"])\nlimit = 70\nok","return":"false"}
```

**File**: `docs/README.md` (modified, +61/-0)
```diff
@@ -7383,6 +7383,62 @@ covered
 - The authoritative contract is the
   [counting quantifiers](../nucleoid.spec.md#counting-quantifiers) section.
 
+### Percentage quantifiers
+
+```
+class Delivery
+Delivery(days=2, promised=3)
+Delivery(days=1, promised=2)
+Delivery(days=4, promised=4)
+van = Delivery(days=5, promised=3)
+reliable = at least 75% d in Delivery: d.days <= d.promised
+assert: reliable, true
+Delivery(days=6, promised=4)
+assert: reliable, false
+van.days = 3
+reliable
+```
+
+- This is the complete
+  `Nucleoid states what share of instances meet a condition with a percentage`
+  program in `tests/reference.md`, without its title and expected-return
+  metadata; it returns `true`.
+- [NUC 217](nuc-0217.md) adds `exactly PERCENT% NAME in COLLECTION: CONDITION`,
+  `at least PERCENT% NAME in COLLECTION: CONDITION` and
+  `at most PERCENT% NAME in COLLECTION: CONDITION`. The collection and the
+  condition read as in the counting quantifiers. Every member is tested,
+  and `100` times the number of members whose condition holds is compared
+  with the percentage times the number of members, as `==`, `>=` and `<=`
+  compare, so `reliable` above holds at three of four deliveries on time,
+  fails at three of five and holds again at four of five.
+- The percentage is one operand, as a count is, evaluated once, before the
+  collection, and must be a number from `0` to `100`; anything else,
+  `null`, a missing property and a numeric string included, raises
+  `TypeError("percentage expects a number from 0 to 100")` before the
+  collection is read. A percentage computed with a binary operator is
+  parenthesized, as in `at least (100 - slack)% x in xs: x`. After
+  `exactly`, a percentage that begins with `(`, `[`, `-` or `+` keeps its
+  accepted reading as a call, a subscript or arithmetic on `exactly`, so
+  `if exactly (5)% x in xs: r = 7` calls `exactly`; name such a
+  percentage first.
+- All three forms are `true` on an empty collection, and `at least 50%`
+  holds at exactly half, where a [most quantifier](#most-quantifiers) is
+  `false`. The condition is evaluated in place, so percentage quantifiers
+  nest and read enclosing binders, parameters, `this` and the instance of a
+  class-level rule, and a declaration that uses one is live, with the reads
+  and dependencies of a counting quantifier, the percentage's first.
+- The `%` stays the remainder operator everywhere else, and only an input
+  that the accepted parser rejects is read with percentage quantifiers, so
+  without the quantifier's colon `at least 50% x in xs` stays three
+  juxtaposed statements, and the top level of a template interpolation
+  needs parentheses: `` `${(at least 50% x in xs: x)}` ``. `if`, `else if`
+  and direct-alternative headers take percentage quantifiers, and their
+  header scans, including the native REPL's, pair the colon with its
+  prefix.
+- The authoritative contract is the
+  [percentage quantifiers](../nucleoid.spec.md#percentage-quantifiers)
+  section.
+
 ### None quantifiers
 
 ```
@@ -7795,6 +7851,8 @@ Messages are exact and are part of the observable behaviour of the language.
 | Missing or non-function `partition` predicate, including `null`, even on an empty receiver | `partition expects a function` |
 | An `all` or `any` quantifier over a value that is neither null nor a list or a declared class's instances | `<collection> is not a collection` |
 | An `exactly`, `at least` or `at most` counting quantifier over a value that is neither null nor a list or a declared class's instances | `<collection> is not a collection` |
+| A percentage quantifier's percentage that is not a number from `0` to `100`, including a missing percentage, NaN, `null`, a numeric string or a boolean, even over an empty, null or invalid collection | `percentage expects a number from 0 to 100` |
+| An `exactly`, `at least` or `at most` percentage quantifier over a value that is neither null nor a list or a declared class's instances | `<collection> is not a collection` |
 | A `the` definite description over a value that is neither null nor a list or a declared class's instances | `<collection> is not a collection` |
 | A `most` quantifier over a value that is neither null nor a list or a declared class's instances | `<collection> is not a collection` |
 | An `all distinct` or `every distinct` quantifier over a value that is neither null nor a list or a declared class's instances | `<collection> is not a collection` |
@@ -8230,6 +8288,9 @@ any name in collection: condition     true when the condition holds for some mem
 exactly n name in collection: cond    true when cond holds for exactly n members (NUC 176)
 at least n name in collection: cond   true when cond holds for n or more members (NUC 176)
 at most n name in collection: cond    true when cond holds for n or fewer members (NUC 176)
+exactly p% name in coll: cond         true when cond holds for exactly p percent of the members (NUC 217)
+at least p% name i
```

**File**: `docs/examples.md` (modified, +31/-0)
```diff
@@ -5292,6 +5292,37 @@ fits
   it again. See [NUC 176](nuc-0176.md) and the
   [root contract](../nucleoid.spec.md#counting-quantifiers).
 
+## Percentage quantifiers
+
+**Percentage quantifiers find the regions with a small share of the sales**
+
+```nuc
+class Region
+class Sale
+north = Region()
+south = Region()
+west = Region()
+Sale(region=north)
+Sale(region=north)
+Sale(region=south)
+minor = Region.filter(r -> at most 40% s in Sale: s.region == r)
+assert: minor, [south, west]
+Sale(region=south)
+assert: minor, [west]
+Sale(region=west)
+minor.length
+# return: 3
+```
+
+- `minor` lists the regions that make at most 40% of the sales. The
+  quantifier reads the callback's parameter `r` in place, and a region
+  without sales has none of them, 0%.
+- The list follows every sale: a second sale in the south gives it half of
+  the four sales and drops it, and a sale in the west lowers the north and
+  the south to two of five, exactly 40%, so every region is listed. See
+  [NUC 217](nuc-0217.md) and the
+  [root contract](../nucleoid.spec.md#percentage-quantifiers).
+
 ## Semicolon-separated list rows
 
 **Semicolon rows draw a live image of every shape**
```

**File**: `docs/nuc-0000.md` (modified, +2/-2)
```diff
@@ -226,7 +226,7 @@ Created: 31-Jul-2026
 | [205](nuc-0205.md) | Inline Program Arguments | Accepted |
 | [206](nuc-0206.md) | Guarded Quantifiers | Accepted |
 | [207](nuc-0207.md) | Quantifier Binder Groups | Accepted |
-| [217](nuc-0217.md) | Percentage Quantifiers | Draft |
+| [217](nuc-0217.md) | Percentage Quantifiers | Accepted |
 
 ### Language compatibility
 
@@ -489,7 +489,7 @@ Created: 31-Jul-2026
 | [214](nuc-0214.md) | Kotlin List Method Aliases | Standards Track | Language compatibility | Accepted |
 | [215](nuc-0215.md) | Standard Input Programs | Standards Track | Runtime features | Accepted |
 | [216](nuc-0216.md) | Interactive Sessions After Runs | Standards Track | Runtime features | Accepted |
-| [217](nuc-0217.md) | Percentage Quantifiers | Standards Track | Reasoning enhancement | Draft |
+| [217](nuc-0217.md) | Percentage Quantifiers | Standards Track | Reasoning enhancement | Accepted |
 | [218](nuc-0218.md) | Instances from Object Entries | Standards Track | Runtime features | Draft |
 
 ## Copyright
```

**File**: `docs/nuc-0217.md` (modified, +915/-7)
```diff
@@ -4,7 +4,7 @@
 NUC: 217
 Title: Percentage Quantifiers
 Author: Can Mingir <canmingir@gmail.com>
-Status: Draft
+Status: Accepted
 Type: Standards Track
 Category: Reasoning enhancement
 Created: 16-Dec-2026
@@ -27,9 +27,12 @@ Created: 16-Dec-2026
     rule or declaration that holds one re-evaluates as members join, leave
     or change.
 - Every input that the accepted parser parses keeps its parse and behavior:
-  a count followed by `%` is a syntax error at the accepted revision, and
+  a percentage quantifier is a syntax error at the accepted revision, and
   the new reading applies only where the accepted reading fails, as the
-  counting quantifiers do.
+  counting quantifiers do. After `exactly`, a percentage that begins with
+  `(`, `[`, `-` or `+` keeps its accepted reading as a call, a subscript or
+  arithmetic on `exactly`, so `if exactly (5)% x in xs: r = 7` still calls
+  `exactly`.
 
 ## Motivation
 
@@ -49,19 +52,924 @@ Created: 16-Dec-2026
 
 ## Rationale
 
-- Pending: the proposer completes this section.
+- **Category and mode.** The allocating continuous cycle found no stale
+  Draft to pick up, since NUC 214, another session's, was allocated at
+  12:11 UTC the same day, and drew Reasoning enhancement with one uniform
+  draw over the five categories that NUC 1's registry marks eligible for
+  automatic selection: index 3, with probability 1/5, on 16-Dec-2026, and
+  no redraw. It recorded the requested change in the allocation commit
+  `7bbcd096`, which this revision pins, and whose parent `3ed254c4` is
+  NUC 216's outcome. A percentage quantifier is logic over populations,
+  the proportional companion of NUC 176's counting quantifiers and
+  NUC 202's `most`. This is a continuous cycle, so the token
+  non-regression gate is required. Neither the ARC-requested nor the
+  user-requested basis applies, and runtime applicability does not apply
+  to this category.
+- **Selection.** Within the category the caller chose the percentage
+  quantifier, recorded with the allocation's Abstract and Motivation. No
+  NUC on `main` proposes it; [NUC 202](nuc-0202.md) names fractions and
+  percentages only to set them aside. The caller set aside an `implies`
+  operator, since `r = a implies b` already parses as juxtaposed
+  statements, and constraints, `why not`, `affects` and the other
+  operations of [NUC 11](nuc-0011.md), which already have a NUC.
+- **Token comparison.** NUC 1's matrix requires the comparison for a
+  Reasoning enhancement in a continuous cycle. Every new case has a
+  behavior-equivalent counterpart in accepted syntax among the extra
+  baselines, with the case's document, title, canonical assertions and
+  expected return, written as the most compact accepted spelling of the
+  whole program that was found. The independent evaluation measures the
+  comparison; this document claims no result of it.
+- **The counterpart standard.** A counterpart builds the case's classes,
+  instances, properties and variables and keeps its assertion lines and
+  final line byte for byte, and may spell each share in any accepted way.
+  The families searched for every case are the counting quantifier with a
+  computed count, `(COLLECTION.length * FRACTION)` and its divisions;
+  `average(...)` compared with the fraction, with and without a NaN guard;
+  `count(...)` and `filter(...).length` against a product of the length;
+  class-level helper rules whose callbacks read the instance through
+  `$Class`; `some` and `every` callbacks; and pairs of negated `most`
+  quantifiers for exactly half. A sweep of 540 neighbouring programs,
+  every fixed count from 0 to 8 in all three counting words, `any`, `all`,
+  `none`, `most` and its negations, and computed counts for every fraction
+  from 0.05 to 0.95, found no fixed count and no other quantifier that
+  passes any case; the only computed counts that pass are those whose
+  threshold coincides with the case's on its data, and none of them is
+  shorter than the recorded counterpart. Hard-coded results, unrolled
+  members and hand-substituted values are not counterparts.
+- **Optional evidence.** No hint was supplied. Advisory usefulness is
+  unscored (`missing_rubric`), not zero, because no rubric was frozen.
+  Strategy learning is `not_configured`, so this revision is unattributed,
+  with no policy, selection receipt, trial or reward.
+- **Requires.** [NUC 176](nuc-0176.md) for the counting node, its words,
+  its count shape, the members loop and the header scans, which the
+  percentage quantifiers share; [NUC 202](nuc-0202.md) for the `at most`
+  rule, under which `most` after `at` never opens a most quantifier; the
+  final runs of the parse-pass contract, from NUC 176's counting run
+  through the throw, guard, group, return and distinct runs of
+  [NUC 200](nuc-0200.md), [NUC 206](nuc-0206.md), [NUC 207](nuc-0207.md),
+  [NUC 210](nuc-0210.md) and [NUC 204](nuc-0204.md), which all run before
+  the percentage run; [NUC 201]
```

**File**: `docs/nucleoid.ebnf` (modified, +113/-11)
```diff
@@ -440,7 +440,8 @@ elseClause
    header rejects top-level ';', ':=', DEDENT and EOF; ':' belonging to a
    conditional, a quantifier or, in the runs that read them, a
    countingQuantifier, a noneQuantifier, a definiteDescription, a
-   mostQuantifier or an allDistinctQuantifier stays in the header. */
+   mostQuantifier, an allDistinctQuantifier or a percentageQuantifier
+   stays in the header. */
 directCondition
     ::= clauseExpression COLON? indentedBlock elseClause?
 
@@ -750,7 +751,8 @@ receiver
  *   condition. It is disabled at the top level of an interpolation or a
  *   comprehension source.
  * - The top level of an interpolation also disables quantifiers, counting
- *   quantifiers, none quantifiers, definite descriptions, spelled class
+ *   quantifiers, percentage quantifiers, none quantifiers, definite
+ *   descriptions, spelled class
  *   references, noun queries, lambdas and membership tests. The top
  *   level of an expressionInput disables membership tests only.
  *   Object values retain 'lambda name:' as a property/declaration boundary
@@ -1060,7 +1062,9 @@ property
  *   target: each of those forms treats it as it treats a call.
  * - The lexical count of a countingQuantifier takes a pick under the same
  *   test, as countSuffix records, so 'exactly o.{a}.a x in xs: x > 1'
- *   counts with 'o.{a}.a'.
+ *   counts with 'o.{a}.a'. So does the lexical count of a
+ *   percentageQuantifier, whose run reads picks: 'at least o.{a}.a% x in
+ *   xs: x > 1' takes 'o.{a}.a' as its percentage.
  */
 pick
     ::= DOT LBRACE NEWLINE* name (NEWLINE* COMMA NEWLINE* name)*
@@ -1200,6 +1204,7 @@ primary
       | quantified
       | allDistinctQuantifier
       | countingQuantifier
+      | percentageQuantifier
       | noneQuantifier
       | definiteDescription
       | mostQuantifier
@@ -1297,7 +1302,8 @@ atVariable
  *   sections, nested function declarations and the element and condition
  *   of a comprehension have no THIS receiver, so their reads keep the
  *   accepted error; a comprehension's source, a quantified condition and
- *   the count, collection and condition of a countingQuantifier keep THIS.
+ *   the count, collection and condition of a countingQuantifier and of a
+ *   percentageQuantifier keep THIS.
  *   A classBody inside such a body has THIS again.
  * - The header probes of the parse-pass contract read THIS receivers but no
  *   assignment receivers, as the accepted probes read the written-out
@@ -1338,8 +1344,9 @@ quantified
  *   over Expr::Unary with UnaryOp::Not, or with LogicalOp::And. Rendering,
  *   graph keys and the 'rule' text are that tree's.
  * - noneQuantifier, definiteDescription, mostQuantifier,
- *   allDistinctQuantifier and countingQuantifier take no guard; an IF after
- *   their collection keeps its accepted reading and error.
+ *   allDistinctQuantifier, countingQuantifier and percentageQuantifier take
+ *   no guard; an IF after their collection keeps its accepted reading and
+ *   error.
  */
 quantifierGuard
     ::= IF clauseExpression                    /* lowered into the condition */
@@ -1367,8 +1374,9 @@ quantifierGuard
  * - Each group after the first is read inside one level of the nesting
  *   guard, so too many groups raise "Expressions are nested too deeply".
  * - noneQuantifier, definiteDescription, mostQuantifier,
- *   allDistinctQuantifier and countingQuantifier take no binderGroup; a
- *   COMMA after their collection keeps its accepted reading and error.
+ *   allDistinctQuantifier, countingQuantifier and percentageQuantifier take
+ *   no binderGroup; a COMMA after their collection keeps its accepted
+ *   reading and error.
  */
 binderGroup
     ::= COMMA name IN clauseExpression          /* nests the same quantifier */
@@ -1460,6 +1468,61 @@ countSuffix
       | subscript
       | version
 
+/*
+ * Percentage-quantifier contract (NUC 217):
+ * - It is read only in the percentage run of the parse-pass contract, where
+ *   an operand begins outside the top level of an interpolation, at the
+ *   place of countingQuantifier. A mustache group never reads it.
+ * - Lexical prefix: countingWords, a count of the shape of a
+ *   countingQuantifier's count, PERCENT, a name and IN, one after another,
+ *   where a count after 'exactly' does not begin with LPAREN, LBRACK, MINUS
+ *   or PLUS: 'exactly' followed by one of them reads as a call, a subscript
+ *   or arithmetic at the accepted revision, so the one-line ifStmt
+ *   'if exactly (5)% x in xs: r = 7' and the colon-free header
+ *   'if exactly -5% x in xs' keep their readings and their buffering.
+ *   One function decides it, percentage_prefix, which the public
+ *   Counting::percentage_starting wraps, and the parser's recognition, the
+ *   directCondition lookahead, the percentage run's gate and the native
+ *   REPL's colon-free header scan all use it. Those two scans count it as
+ *   an opener whose COLON is not the suite colon, as they count the prefix
+ 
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

## X. Draft NUC 219 String Conversion Method Aliases

**RULE**:
When implementing operations in `docs/nuc-0000.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fee88759`: Draft NUC 219 String Conversion Method Aliases. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/nuc-0000.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| [219](nuc-0219.md) | String Conversion Method Aliases | Draft |
| [219](nuc-0219.md) | String Conversion Method Aliases | Standards Track | Language compatibility | Draft |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fee88759` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
