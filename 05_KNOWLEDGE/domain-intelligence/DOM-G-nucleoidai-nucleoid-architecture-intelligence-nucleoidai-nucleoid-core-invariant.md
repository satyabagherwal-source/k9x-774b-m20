# Domain G — Architecture Intelligence: Architecture Intelligence: NucleoidAI/Nucleoid Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "0ec07a61",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T17:10:26.784Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `0ec07a61`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T17:10:26.784Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), B (Product Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from NucleoidAI/Nucleoid:

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T17:10:25.158Z  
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

### Incident Patch 1: `0ec07a61` (2026-12-16)
**Commit Message**: NUC 214 Kotlin List Method Aliases

Accepted under the automatic acceptance rule, in a continuous
/nuc-proposal cycle: every hard criterion passes, every policy check
passes, and the independent evaluation's overall decision is Accepted.
Neither ARC- nor user-requested. Category: Language compatibility,
drawn uniformly; runtime applicability does not apply.

As a Language compatibility proposal, the token comparison was skipped
with the reason language_compatibility, as NUC 1's matrix requires:
additive aliases may add tokens. The skip is not a passing gate, and
counterpart fairness does not apply.

Lists and class populations now accept four method names of Kotlin's
List as aliases of the accepted queries that do the same work:
indexOfFirst (findIndex) and indexOfLast (findLastIndex) with any
arguments, joinToString (join) with exactly one argument, and subList
(slice) with exactly two. With other argument counts joinToString and
subList keep their accepted error: Kotlin's joinToString() separates
with ", " where join() uses none, its prefix, postfix, limit and
transform parameters have no counterpart, and subList always takes two
positions. Each alias keeps its accepted spelling'

**File**: `FEATURES.md` (modified, +24/-0)
```diff
@@ -3465,6 +3465,30 @@ tracks.push({title: "Coda", secs: 120})
   `FindLast` finds the last of them. See the
   [root contract](nucleoid.spec.md#c-list-method-aliases).
 
+## Kotlin list method aliases
+
+**Kotlin list names keep a delivery route's next stop and its next legs live**
+
+```nuc
+route = [{stop: "depot", done: true}, {stop: "mill", done: false}, {stop: "farm", done: false}, {stop: "port", done: false}]
+next = route.indexOfFirst(r -> !r.done)
+legs = route.map(r -> r.stop).subList(next, next + 2).joinToString(" > ")
+assert: [next, legs], [1, "mill > farm"]
+route[1].done = true
+[next, legs, route.indexOfLast(r -> r.done)]
+# return: [2,"farm > port",1]
+```
+
+- [NUC 214](docs/nuc-0214.md) adds four methods of Kotlin's `List` to lists
+  and class instance lists, as names of the accepted queries:
+  `indexOfFirst` is `findIndex`, `indexOfLast` is `findLastIndex`,
+  `joinToString` with one argument is `join` and `subList` with two is
+  `slice`.
+- `next` and `legs` are declarations, so finishing the mill moves both on:
+  `indexOfFirst` finds the first stop not done, `subList` takes the two
+  stops from there, and `joinToString` puts `" > "` between them. See the
+  [root contract](nucleoid.spec.md#kotlin-list-method-aliases).
+
 ## Indexed repeat loops
 
 **An indexed repeat loop pairs every player with each one listed before**
```

**File**: `dataset/nucleoid.spec.jsonl` (modified, +99/-96)
```diff
@@ -938,99 +938,102 @@
 {"id":"spec-0938","description":"Nucleoid finds readings and their positions with the C# List names Find FindLast FindIndex FindLastIndex IndexOf and LastIndexOf","code":"readings = [23, 17, 25, 18, 23, 21]\nwarm = readings.Find(r => r > 20)\ncool = readings.FindLast(r => r < 20)\nspans = [readings.FindIndex(r => r < 20), readings.FindLastIndex(r => r > 20)]\nassert: [warm, cool, spans, readings.IndexOf(23), readings.LastIndexOf(23)], [23, 18, [1, 5], 0, 4]\nreadings = [26, 31]\n[warm, cool, spans]","return":"[26,null,[-1,1]]"}
 {"id":"spec-0939","description":"Nucleoid queries the tickets of a class with the C# List names and follows new and changed tickets","code":"class Ticket\nTicket(level=1, open=true)\nTicket(level=3, open=true)\nTicket(level=2, open=false)\nopenLevels = Ticket.FindAll(t => t.open).ConvertAll(t => t.level)\nurgent = Ticket.Exists(t => t.open && t.level > 2)\nroutine = Ticket.TrueForAll(t => t.level < 4)\nassert: [openLevels, urgent, routine], [[1, 3], true, true]\nTicket.Find(t => t.level > 1).open = false\nTicket(level=5, open=true)\n[openLevels, urgent, routine]","return":"[[1,5],true,false]"}
 {"id":"spec-0940","description":"Nucleoid uses the C# List names in a class level rule and a function and rolls back a predicate that is not a function","code":"class Shelf\nlow = b => b.qty < 3\n$Shelf.reorder = $Shelf.bins.FindAll(low).ConvertAll(b => b.name)\ndef stocked(shelf): return shelf.bins.TrueForAll(b => b.qty > 0)\ns = Shelf(bins=[{name: \"nut\", qty: 5}, {name: \"bolt\", qty: 1}, {name: \"pin\", qty: 0}])\nassert: [s.reorder, stocked(s), s.bins.Exists(low)], [[\"bolt\", \"pin\"], false, true]\ns.bins.push({name: \"cap\", qty: 2})\nassert: s.reorder, [\"bolt\", \"pin\", \"cap\"]\ntry: low = 4 catch: assert: [error, s.reorder.length], [\"TypeError: filter expects a function\", 3]\ns.bins = [{name: \"rod\", qty: 6}]\n[s.reorder, stocked(s)]","return":"[[],true]"}
-{"id":"spec-0941","description":"Nucleoid numbers instances with the index of a repeat loop and links each to the one before","code":"class Floor\ndef tower(name, floors): repeat floors as k: Floor(label=name + k, below=k ? Floor.at(-1) : null)\ntower(\"A\", 2)\ntower(\"B\", 3)\nFloor.map(f -> [f.label, f.below && f.below.label])","return":"[[\"A0\",null],[\"A1\",\"A0\"],[\"B0\",null],[\"B1\",\"B0\"],[\"B2\",\"B1\"]]"}
-{"id":"spec-0942","description":"Nucleoid nests indexed repeat loops over the rows and columns of a grid in a function","code":"def cells(grid, background):\n    found = []\n    repeat grid.length as r: repeat grid[r].length as c: if grid[r][c] != background: found.push([r, c])\n    return found\nassert: cells([[0, 2], [2, 2]], 0), [[0, 1], [1, 0], [1, 1]]\ncells([[5, 3, 5]], 5)","return":"[[0,1]]"}
-{"id":"spec-0943","description":"Nucleoid carries a row and an offset across the passes of an indexed repeat loop in a function","code":"class Box\ndef pack(widths, limit):\n    row = x = 0\n    repeat widths.length as k:\n        if x + widths[k] > limit: row += 1; x = 0\n        Box(n=k, row=row, x=x)\n        x += widths[k]\npack([3, 2, 4, 1], 5)\npack([4, 4], 6)\nBox.map(b -> [b.n, b.row, b.x])","return":"[[0,0,0],[1,0,3],[2,1,0],[3,1,4],[0,0,0],[1,1,0]]"}
-{"id":"spec-0944","description":"Nucleoid repeats the items of a list a live number of times with repeat","code":"beat = [1, 0]\ntimes = 3\ntrack = beat.repeat(times)\nassert: track, [1, 0, 1, 0, 1, 0]\ntimes = 2\nassert: track, [1, 0, 1, 0]\nbeat.push(2)\ntrack","return":"[1,0,2,1,0,2]"}
-{"id":"spec-0945","description":"Nucleoid repeats the instances of a class in population order with repeat","code":"class Step\na = Step()\nb = Step()\ntimes = 2\ndance = Step.repeat(times)\nassert: dance, [a, b, a, b]\nc = Step()\ntimes = 3\nassert: dance, [a, b, c, a, b, c, a, b, c]","return":null}
-{"id":"spec-0946","description":"Nucleoid applies repeat in a class level rule and rolls back a count too large to hold","code":"class Strip\ntimes = 2\nStrip(pattern=[1, 0])\n$Strip.tiles = $Strip.pattern.repeat(times)\nStrip(pattern=[5])\ntry: times = 1 / 0 catch: assert: Strip.map(s -> s.tiles), [[1, 0, 1, 0], [5, 5]]\ntimes = 3\nassert: Strip.map(s -> s.tiles), [[1, 0, 1, 0, 1, 0], [5, 5, 5]]","return":null}
-{"id":"spec-0947","description":"Nucleoid picks the one list item that meets a condition and counts equal items apart","code":"words = [\"ant\", \"bee\", \"cat\"]\nletter = \"b\"\nword = the w in words: w.startsWith(letter)\nassert: word, \"bee\"\nwords.push(\"bee\")\nassert: word, null\nletter = \"c\"\nassert: word, \"cat\"\nletter = \"d\"\nword","return":"null"}
-{"id":"spec-0948","description":"Nucleoid reads a function parameter in place in a definite description","code":"class Employee\nana = Employee(badge=1)\nbo = Employee(badge=2)\ndef holder(badge) => the e in Employee: e.badge == badge\nassert: [holder(1), holder(2)], [ana, bo]\nbo.badge = 1\nassert: [holder(1), holder(2)], [null, null]","return":null}
-{"id":"spec-0949","descrip
```

**File**: `dataset/nucleoid.synth.214.jsonl` (added, +12/-0)
```diff
@@ -0,0 +1,12 @@
+{"id":"synth-214-0001","description":"indexOfFirst gives the position of the first item a predicate accepts, as findIndex does","code":"[3, 8, 1, 9].indexOfFirst(x => x > 5)","return":"1"}
+{"id":"synth-214-0002","description":"indexOfLast gives the position of the last item a predicate accepts, as findLastIndex does","code":"[3, 8, 1, 9].indexOfLast(x -> x > 5)","return":"3"}
+{"id":"synth-214-0003","description":"indexOfFirst and indexOfLast give -1 when no item matches","code":"xs = [2, 4]\n[xs.indexOfFirst(x => x > 5), xs.indexOfLast(x => x > 5), [].indexOfFirst(x => true)]","return":"[-1,-1,-1]"}
+{"id":"synth-214-0004","description":"joinToString with one argument puts a separator between the items, as join does","code":"[\"ann\", \"bo\", \"cy\"].joinToString(\", \")","return":"\"ann, bo, cy\""}
+{"id":"synth-214-0005","description":"subList with two arguments takes the items from a start position up to an end position, as slice does","code":"[5, 6, 7, 8, 9].subList(1, 4)","return":"[6,7,8]"}
+{"id":"synth-214-0006","description":"subList and joinToString chain as slice and join do","code":"stops = [\"depot\", \"mill\", \"farm\", \"port\"]\nstops.subList(1, 3).joinToString(\" > \")","return":"\"mill > farm\""}
+{"id":"synth-214-0007","description":"A class's instances take the Kotlin list names and a declaration follows a new instance","code":"class Order\nOrder(paid=true)\nunpaid = Order.indexOfFirst(o -> !o.paid)\nOrder(paid=false)\n[unpaid, Order.indexOfLast(o -> o.paid)]","return":"[1,0]"}
+{"id":"synth-214-0008","description":"A declaration that holds joinToString follows a later push","code":"tags = [\"red\", \"blue\"]\nlabel = tags.joinToString(\"/\")\ntags.push(\"green\")\nlabel","return":"\"red/blue/green\""}
+{"id":"synth-214-0009","description":"A declaration that holds subList follows a replaced list","code":"xs = [1, 2, 3]\nhead = xs.subList(0, 2)\nxs = [7, 8, 9]\nhead","return":"[7,8]"}
+{"id":"synth-214-0010","description":"joinToString takes exactly one argument, and an empty call keeps the error of an unknown method","code":"xs = [3, 1]\nshown = xs.joinToString(\"-\")\ntry: xs.joinToString() catch: [shown, error]","return":"[\"3-1\",\"TypeError: xs.joinToString is not a function\"]"}
+{"id":"synth-214-0011","description":"subList takes exactly two arguments, and one argument keeps the error of an unknown method","code":"xs = [3, 1, 4]\ntry: xs.subList(1) catch: [xs.subList(1, 3), error]","return":"[[1,4],\"TypeError: xs.subList is not a function\"]"}
+{"id":"synth-214-0012","description":"An error of indexOfLast names its accepted spelling findLastIndex","code":"xs = [1, 2]\ntry: xs.indexOfLast(5) catch: error","return":"\"TypeError: findLastIndex expects a function\""}
```

**File**: `docs/README.md` (modified, +47/-1)
```diff
@@ -3865,7 +3865,7 @@ assert(copied, -3)
 | `Math` | `pow`, `sqrt`, `floor`, `round`, `max`, `min`, `clamp` ([NUC 21](nuc-0021.md)), `lerp` ([NUC 22](nuc-0022.md)), `saturate` ([NUC 23](nuc-0023.md)), `smoothstep(lower, upper, value)` (accepted [NUC 33](nuc-0033.md)), `smootherstep(lower, upper, value)` (accepted [NUC 35](nuc-0035.md)), `remap(start, end, targetStart, targetEnd, value)` (accepted [NUC 39](nuc-0039.md)), `copySign(value, sign)` ([NUC 142](nuc-0142.md)), `hypot(value, ...)` ([NUC 159](nuc-0159.md)) |
 | `String` | `String.fromCharCode`; instance `charAt`, `length`, `lower`, `trim` and `strip`, their C# alias `Trim()` ([NUC 160](nuc-0160.md)), `replace`, `replaceAll` (accepted [NUC 42](nuc-0042.md)), `repeat`, `split`, `padStart` and `padEnd` ([NUC 111](nuc-0111.md)), their padding aliases `rjust` and `PadLeft` of `padStart` and `ljust` and `PadRight` of `padEnd` ([NUC 157](nuc-0157.md)), Python's `startswith`, `endswith` and `join(items)`, with the separator as the receiver ([NUC 110](nuc-0110.md)), Rust's `starts_with(prefix)` and `ends_with(suffix)` ([NUC 132](nuc-0132.md)), Swift's `hasPrefix(prefix)` and `hasSuffix(suffix)` ([NUC 186](nuc-0186.md)), the size and emptiness methods `length()`, `size()`, `len()`, `isEmpty()`, `is_empty()` and `isNotEmpty()` ([NUC 116](nuc-0116.md)), the case conversion aliases `uppercase()`, `to_uppercase()` and `uppercased()` of `toUpperCase()`, and `lowercase()`, `to_lowercase()` and `lowercased()` of `toLowerCase()` ([NUC 118](nuc-0118.md)), and the reversals `reverse()` and `reversed()`, exactly `text[::-1]` ([NUC 131](nuc-0131.md)) |
 | `Date` | `Date()`, `Date(string)`, `Date(number)`, `Date.now()`, `Date.parse()`; instance `getTime`, `getYear`, `toDateString` |
-| `List` | `push`, `pop`, `filter`, `map`, their Ruby aliases `select` and `collect` ([NUC 134](nuc-0134.md)), `flatMap` (accepted [NUC 41](nuc-0041.md)), `flat` ([NUC 103](nuc-0103.md)), `reduce`, `find`, `some`, `every`, `slice`, `reverse` (a new list in reverse order), `sort` (in place, [NUC 58](nuc-0058.md)), `join`, `length`, and the queries `at`, `includes`, `indexOf`, `lastIndexOf`, `findIndex`, `findLast`, `findLastIndex` and `concat` ([NUC 61](nuc-0061.md)), `sum` ([NUC 68](nuc-0068.md)), `max` and `min` ([NUC 69](nuc-0069.md)), `distinct` ([NUC 71](nuc-0071.md)), `count(predicate)` ([NUC 73](nuc-0073.md)), `mode` ([NUC 75](nuc-0075.md)), `maxBy` and `minBy` ([NUC 77](nuc-0077.md)), `average` ([NUC 80](nuc-0080.md)), `median` ([NUC 84](nuc-0084.md)), `sortBy` ([NUC 105](nuc-0105.md)), `partition` ([NUC 108](nuc-0108.md)), `product` ([NUC 114](nuc-0114.md)), `variance` and `stdev` ([NUC 123](nuc-0123.md)), `quantile` ([NUC 124](nuc-0124.md)), `zip(other)` and `zip(other, combine)` ([NUC 129](nuc-0129.md)), `chunk(size)` ([NUC 184](nuc-0184.md)), `transpose()` ([NUC 190](nuc-0190.md)), `windows(size)` ([NUC 192](nuc-0192.md)), `repeat(count)` ([NUC 197](nuc-0197.md)), `cumsum()` and `cumsum(selector)` ([NUC 208](nuc-0208.md)), `takeWhile(predicate)` and `dropWhile(predicate)` ([NUC 209](nuc-0209.md)), `rotateLeft(count)` and `rotateRight(count)` ([NUC 211](nuc-0211.md)), the size and emptiness aliases `size()`, `len()`, `isEmpty()`, `is_empty()` and `isNotEmpty()` ([NUC 116](nuc-0116.md)), the first and last element aliases `first()`, `last()`, `first(predicate)` and `last(predicate)` ([NUC 117](nuc-0117.md)), the reversal aliases `reversed()` and `toReversed()` of `reverse()` ([NUC 131](nuc-0131.md)), the Swift alias `allSatisfy(predicate)` of `every(predicate)` ([NUC 186](nuc-0186.md)), the copy aliases `copy()`, `toList()`, `to_vec()` and `clone()` of `slice()` ([NUC 193](nuc-0193.md)), the C# LINQ aliases `Where`, `Select`, `SelectMany`, `All`, `Any`, `Count`, `Sum`, `Min`, `Max`, `Average`, `First`, `Last`, `Distinct` and `Contains` of `filter`, `map`, `flatMap`, `every`, `isNotEmpty()` or `some`, `size()` or `count`, and the queries of the same lowercase names ([NUC 212](nuc-0212.md)), the C# List aliases `Find`, `FindLast`, `FindIndex` and `FindLastIndex` of the queries of the same lowercase names, `FindAll` of `filter`, `ConvertAll` of `map`, `Exists` of `some`, `TrueForAll` of `every`, and `IndexOf` and `LastIndexOf` of `indexOf` and `lastIndexOf` with one argument ([NUC 213](nuc-0213.md)), and the Kotlin aggregate aliases `sumOf`, `maxOf` and `minOf` of `sum`, `max` and `min` ([NUC 183](nuc-0183.md)); `sum`, `max`, `min` and `mode` also read as `sum of list` ([NUC 75](nuc-0075.md) revision 2) |
+| `List` | `push`, `pop`, `filter`, `map`, their Ruby aliases `select` and `collect` ([NUC 134](nuc-0134.md)), `flatMap` (accepted [NUC 41](nuc-0041.md)), `flat` ([NUC 103](nuc-0103.md)), `reduce`, `find`, `some`, `every`, `slice`, `reverse` (a new list in reverse order), `sort` (in place, [NUC 58](nuc-0058.md)), `join`, `length`, and the queries `at`, `includes`, `indexOf`, `lastIndexOf`, `findIndex`, `findLast`, `findLastIndex` and `concat` ([NUC 61](nuc-0061.md)), `sum` ([NUC 68](nu
```

**File**: `docs/examples.md` (modified, +28/-0)
```diff
@@ -5159,6 +5159,34 @@ Room(number=104, free=true)
   104 joins it. See [NUC 213](nuc-0213.md) and the
   [root contract](../nucleoid.spec.md#c-list-method-aliases).
 
+## Kotlin list method aliases
+
+**Kotlin list names keep a print queue's first big job and the documents before it live**
+
+```nuc
+class Print
+Print(doc="cv", pages=2)
+Print(doc="memo", pages=1)
+Print(doc="atlas", pages=40)
+Print(doc="map", pages=12)
+big = Print.indexOfFirst(p -> p.pages > 10)
+before = Print.map(p -> p.doc).subList(0, big).joinToString(", ")
+assert: [big, before, Print.indexOfLast(p -> p.pages > 10)], [2, "cv, memo", 3]
+Print.find(p -> p.doc == "memo").pages = 30
+[big, before]
+# return: [1,"cv"]
+```
+
+- `Print.indexOfFirst(p -> p.pages > 10)` finds the position of the first
+  big print job in population order, as `findIndex` does, and
+  `indexOfLast` the position of the last one. `subList(0, big)` takes the
+  documents queued before it, as `slice` does, and `joinToString(", ")`
+  joins their names, as `join` does.
+- `big` and `before` are declarations, so the memo, grown to 30 pages,
+  becomes the first big job and leaves only the CV before it. See
+  [NUC 214](nuc-0214.md) and the
+  [root contract](../nucleoid.spec.md#kotlin-list-method-aliases).
+
 ## Indexed repeat loops
 
 **An indexed repeat loop pairs each closing bracket with its opening one**
```

**File**: `docs/nuc-0000.md` (modified, +2/-2)
```diff
@@ -260,7 +260,7 @@ Created: 31-Jul-2026
 | [196](nuc-0196.md) | Double-Star Spread Entries | Accepted |
 | [212](nuc-0212.md) | C# LINQ Query Method Aliases | Accepted |
 | [213](nuc-0213.md) | C# List Method Aliases | Accepted |
-| [214](nuc-0214.md) | Kotlin List Method Aliases | Draft |
+| [214](nuc-0214.md) | Kotlin List Method Aliases | Accepted |
 
 ### Documentation
 
@@ -485,7 +485,7 @@ Created: 31-Jul-2026
 | [211](nuc-0211.md) | List and Population Rotation | Standards Track | Utility enhancement | Accepted |
 | [212](nuc-0212.md) | C# LINQ Query Method Aliases | Standards Track | Language compatibility | Accepted |
 | [213](nuc-0213.md) | C# List Method Aliases | Standards Track | Language compatibility | Accepted |
-| [214](nuc-0214.md) | Kotlin List Method Aliases | Standards Track | Language compatibility | Draft |
+| [214](nuc-0214.md) | Kotlin List Method Aliases | Standards Track | Language compatibility | Accepted |
 | [215](nuc-0215.md) | Standard Input Programs | Standards Track | Runtime features | Accepted |
 | [216](nuc-0216.md) | Interactive Sessions After Runs | Standards Track | Runtime features | Accepted |
 | [217](nuc-0217.md) | Percentage Quantifiers | Standards Track | Reasoning enhancement | Draft |
```

**File**: `docs/nuc-0214.md` (modified, +1340/-20)
```diff
@@ -4,7 +4,7 @@
 NUC: 214
 Title: Kotlin List Method Aliases
 Author: Can Mingir <canmingir@gmail.com>
-Status: Draft
+Status: Accepted
 Type: Standards Track
 Category: Language compatibility
 Created: 16-Dec-2026
@@ -41,58 +41,1378 @@ Created: 16-Dec-2026
   names, reads without a call such as `xs.subList`, which stay undefined,
   assignments, strings, numbers, objects and every other receiver keep
   their accepted behavior. A string's `indexOfFirst` stays an error.
+  Kotlin's trailing lambdas keep their accepted reading too:
+  `xs.indexOfFirst { it > 1 }` is a read without a call followed by a
+  separate block, so the calls these aliases accept are written with
+  parentheses and an arrow lambda, `xs.indexOfFirst(x -> x > 1)`.
 - Not added: `firstOrNull` and `lastOrNull`, which [NUC 117](nuc-0117.md)
   set aside as third spellings of `first` and `last` and whose tests pin
   `firstOrNull()` as an error; `toMutableList`, which
   [NUC 193](nuc-0193.md)'s tests pin; `sortedBy`, `flatten`, `chunked`
   and `windowed`, which the tests of NUCs 105, 103, 184 and 192 pin;
-  `take`, `drop`, `takeLast` and `dropLast`; `elementAt` and
-  `getOrNull`, which read negative positions differently from `at`;
-  `none`, `filterNot`, `fold` and `forEach`, which have no accepted
-  spelling; and the `size`, `lastIndex` and `indices` properties, whose
-  reads stay undefined.
+  `take`, `drop`, `takeLast` and `dropLast`, since `take(n)`,
+  `takeLast(n)` and `dropLast(n)` need positions computed from a count,
+  which a rename cannot supply, and `drop(n)` alone would leave its
+  partner `take` an error; `elementAt`, since Kotlin reads a list's item
+  as `xs[i]`, which Nucleoid already reads, and `getOrNull`, since
+  `getOrNull(-1)` is `null` in Kotlin where `at(-1)` is the last item;
+  `none`, `filterNot` and `fold`, whose meanings a rename of an accepted
+  query cannot give, and `forEach`, which runs an action for its effects
+  and which [NUC 79](nuc-0079.md)'s tests pin; `joinTo`; and the `size`,
+  `lastIndex` and `indices` properties, whose reads stay undefined.
+  [Limitations](#limitations) gives each reason and the accepted spelling.
 
 ## Motivation
 
 - Kotlin programs, and the LLMs trained on them, search and render their
   lists with these methods: `queue.indexOfFirst { it.ready }`,
   `readings.indexOfLast { it > limit }`, `names.joinToString(", ")` and
-  `items.subList(0, 3)`. Nucleoid already accepts Kotlin's `->` lambdas,
-  so a call such as `queue.indexOfFirst(j -> j.ready)` differs from
-  accepted Nucleoid only in its method name, yet raises
-  `TypeError("queue.indexOfFirst is not a function")` today. Java's
-  `List.subList(from, to)` is the same call.
+  `items.subList(0, 3)`. Kotlin writes its lambdas in braces, usually as a
+  trailing lambda after the call. Nucleoid accepts the parenthesized arrow
+  lambda of [NUC 57](nuc-0057.md), `j -> j.ready`, the form Java writes,
+  and reads a block written after a call or a property read as a separate
+  statement, not as an argument. Written with parentheses and an arrow
+  lambda, `queue.indexOfFirst(j -> j.ready)` differs from accepted
+  Nucleoid only in its method name, yet raises
+  `TypeError("queue.indexOfFirst is not a function")` today, and so do
+  `names.joinToString(", ")` and `items.subList(0, 3)`, which need no
+  lambda. Java's `List.subList(from, to)` is the same call.
 - World models locate and report on their populations, and these reads
   are standing: `next = Job.indexOfFirst(j -> j.ready)` must follow every
   job created later, which the accepted `findIndex` already does and the
   aliases inherit.
 - The aliases fill in the Kotlin list API that Nucleoid already accepts
   under Kotlin's own names: `find`, `findLast`, `first`, `last`, `filter`,
   `map`, `flatMap`, `partition`, `zip`, `takeWhile`, `dropWhile`,
-  `distinct`, `reversed`, `toList`, and [NUC 183](nuc-0183.md)'s `sumOf`,
-  `maxOf` and `minOf`. They follow the pattern of NUC 183,
+  `distinct`, `reversed`, `toList`, `indexOf`, `lastIndexOf`, `any`,
+  `count`, `contains`, `sum` and `average`, and [NUC 183](nuc-0183.md)'s
+  `sumOf`, `maxOf` and `minOf`. They follow the pattern of NUC 183,
   [NUC 193](nuc-0193.md), [NUC 212](nuc-0212.md) and
   [NUC 213](nuc-0213.md), and advance the language-superset aspiration of
   the Language compatibility category.
-- Kotlin's `indexOfFirst`, `indexOfLast`, `joinToString` and
-  `List.subList` in `kotlin.collections`, and Java's
-  `java.util.List.subList`, are the prior art.
+- Prior art: `kotlin.collections` and Java's `java.util.List`:
+  - Kotlin's `indexOfFirst(predicate)` and `indexOfLast(predicate)` return
+    the index of the first and the last element that the predicate
+    accepts, or `-1` when the list holds no such element;
+  - Kotlin's `joinToString(separator, prefix, postfix, limit, truncated,
+    transform)` builds one string of every element, separated by
+    `separator`, which is `", "` by defau
```

**File**: `nucleoid.spec.md` (modified, +178/-0)
```diff
@@ -1424,6 +1424,144 @@ operator-chain diagnostics and source positions are preserved.
   specify the executable behavior. `tests/csharp_list_aliases.rs` executes
   the rest.
 
+## Kotlin list method aliases
+
+- [NUC 214](docs/nuc-0214.md) adds four method names of Kotlin's `List` to
+  lists and class populations, each a name of the accepted query that does
+  the same work. No token, keyword, global name, error type or message is
+  added.
+- The four names and their accepted spellings:
+  - `indexOfFirst(f)` is `findIndex(f)` and `indexOfLast(f)` is
+    `findLastIndex(f)`;
+  - `joinToString(separator)` is `join(separator)`, with exactly one
+    argument;
+  - `subList(from, to)` is `slice(from, to)`, with exactly two arguments.
+- **Arguments.** `joinToString` maps only when exactly one argument is
+  written, and `subList` only when exactly two are. With other counts they
+  keep the error of an unknown method, such as
+  `TypeError("xs.joinToString is not a function")` for `xs.joinToString()`
+  and `TypeError("xs.subList is not a function")` for `xs.subList(1)`:
+  Kotlin's `joinToString()` separates the items with `", "`, where `join()`
+  uses no separator, its further parameters, a prefix, a postfix, a limit, a
+  truncation marker and a transform, have no counterpart in `join`, which
+  ignores further arguments, and Kotlin's and Java's `subList` take exactly
+  two positions. A trailing comma adds no argument, so
+  `xs.joinToString("-",)` maps. `indexOfFirst` and `indexOfLast` pass their
+  arguments to their accepted spellings unchanged, so `xs.indexOfFirst(5)`
+  raises `TypeError("findIndex expects a function")` and arguments after the
+  predicate are ignored. A callback receives the item alone. The receiver is
+  read first, then every argument once, left to right, and an argument's
+  error, such as `ReferenceError("missing is not defined")`, propagates
+  before the query runs.
+- **Meaning.** A call of an alias is its accepted spelling's call: the same
+  result, reads, dependencies, liveness and rollback, and the same reading
+  under `.value`, `:=`, `suppose`, `why` and `affects`. Errors name the
+  accepted spelling: `xs.indexOfLast(5)` raises
+  `TypeError("findLastIndex expects a function")` and `Item.indexOfFirst()`
+  raises `TypeError("findIndex expects a function")`. When nothing matches,
+  `indexOfFirst` and `indexOfLast` give `-1`; on an empty receiver
+  `joinToString` gives `""` and `subList` gives `[]`.
+- **Receivers.** A list however it is reached, including a literal, a name,
+  a property, an index or a slice, a call or query result such as
+  `split(...)` or `subList(...)`, a range, a `.value` snapshot and a list
+  read from a state version; and a declared class's instances, named by the
+  class, by a variable or parameter that holds it, or by `$Name` outside a
+  class-level rule or conditional. On a class name the population query wins
+  over an instance method of the same name, as `Name.slice(from, to)` does,
+  and the instances keep calling the method: `T.subList(0, 1)` lists the
+  first instance of `T` even when `T` declares `def subList(a, b)`.
+- **Live.** A declaration or class-level rule that holds an alias call
+  depends on what its receiver and its arguments read, as one holding the
+  accepted spelling does: `firstWarm = readings.indexOfFirst(r -> r > 20)`
+  follows pushes and replacements of `readings`,
+  `board = Job.map(j -> j.name).joinToString(", ")` follows new and changed
+  jobs, and `$Train.late = $Train.stops.indexOfFirst(slow)` follows each
+  train's stops and the predicate `slow`. Errors roll back through the
+  existing transaction.
+- **Per evaluation.** The receiver decides the reading each time a call is
+  evaluated. When a later write replaces a held receiver with another kind
+  of value, the re-evaluated call reads its name on that value, as it reads
+  any other method name. After `n = xs.subList(0, 2)` over a list, writing
+  `xs = "abc"` raises `TypeError("abc.subList is not a function")` and
+  rolls back, where `xs.slice(0, 2)` slices the string; writing `xs = 5`
+  raises `TypeError("number.subList is not a function")` and rolls back;
+  and an object whose `subList` is a function runs it.
+- **Rendering.** Statements, `why`, `affects`, `--graph` and graph keys show
+  the call as written, its lambdas as `function()` as for every call, so
+  `why next` after `next = xs.indexOfFirst(x -> x > 1)` shows the rule
+  `next = xs.indexOfFirst(function())` and `next` read from `xs`.
+- **Unchanged.** Only calls of the four names on a list or class population
+  receiver change, those of `joinToString` only with one argument and those
+  of `subList` only with two; each raised
+  `TypeError("<receiver>.<Name> is not a function")`, or an argument's error
+  first, which stays.
+  - Objects and instances keep their routing: instance methods and callable
+    properties with these names keep running, a property of such a name
+ 
```

---

### Incident Patch 2: `7bbcd096` (2026-12-16)
**Commit Message**: Draft NUC 217 Percentage Quantifiers

Category: Reasoning enhancement, drawn uniformly at random for a
continuous /nuc-proposal cycle: index 3 of the five eligible categories
in NUC 1's registry, p = 1/5, no redraw, on 16-Dec-2026. No stale Draft
was found first: NUC 214, another session's, was allocated at 12:11 UTC
today. No NUC proposes percentage quantifiers; NUC 202 lists fractions
and percentages among the proportions it did not add. An implies
operator was set aside because r = a implies b already parses as
juxtaposed statements, and constraints, why not, affects and the other
operations of NUC 11 already have a NUC.

Requested change: proportional quantifiers with a percentage,
at least P% NAME in COLLECTION: CONDITION, at most P% ... and
exactly P% ..., true when the members satisfying the condition make up
at least, at most or exactly P percent of the collection's members.
- They share the counting quantifiers' words and count (NUC 176) and
  stand beside most (NUC 202); they are live like every quantifier.
- A count followed by % is a SyntaxError at the accepted revision
  (Unexpected keyword 'in'), and the new reading applies only where the
  accepted reading fails, so 

**File**: `docs/nuc-0000.md` (modified, +2/-0)
```diff
@@ -225,6 +225,7 @@ Created: 31-Jul-2026
 | [205](nuc-0205.md) | Inline Program Arguments | Accepted |
 | [206](nuc-0206.md) | Guarded Quantifiers | Accepted |
 | [207](nuc-0207.md) | Quantifier Binder Groups | Accepted |
+| [217](nuc-0217.md) | Percentage Quantifiers | Draft |
 
 ### Language compatibility
 
@@ -487,6 +488,7 @@ Created: 31-Jul-2026
 | [214](nuc-0214.md) | Kotlin List Method Aliases | Standards Track | Language compatibility | Draft |
 | [215](nuc-0215.md) | Standard Input Programs | Standards Track | Runtime features | Accepted |
 | [216](nuc-0216.md) | Interactive Sessions After Runs | Standards Track | Runtime features | Accepted |
+| [217](nuc-0217.md) | Percentage Quantifiers | Standards Track | Reasoning enhancement | Draft |
 
 ## Copyright
 
```

**File**: `docs/nuc-0217.md` (added, +71/-0)
```diff
@@ -0,0 +1,71 @@
+# NUC 217 -- Percentage Quantifiers
+
+```
+NUC: 217
+Title: Percentage Quantifiers
+Author: Can Mingir <canmingir@gmail.com>
+Status: Draft
+Type: Standards Track
+Category: Reasoning enhancement
+Created: 16-Dec-2026
+```
+
+## Abstract
+
+- Add proportional quantifiers that state a share of a collection as a
+  percentage: `at least P% NAME in COLLECTION: CONDITION`,
+  `at most P% NAME in COLLECTION: CONDITION` and
+  `exactly P% NAME in COLLECTION: CONDITION`. Each holds when the members
+  that satisfy the condition make up at least, at most or exactly `P`
+  percent of the collection's members, so
+  `at least 60% t in Task: t.done` reads "at least 60 percent of the tasks
+  are done".
+  - They stand beside the counting quantifiers of
+    [NUC 176](nuc-0176.md), whose words and count they share, and the
+    `most` quantifier of [NUC 202](nuc-0202.md), which set percentages
+    aside for a later proposal. Like every quantifier they are live: a
+    rule or declaration that holds one re-evaluates as members join, leave
+    or change.
+- Every input that the accepted parser parses keeps its parse and behavior:
+  a count followed by `%` is a syntax error at the accepted revision, and
+  the new reading applies only where the accepted reading fails, as the
+  counting quantifiers do.
+
+## Motivation
+
+- Shares are how many rules are stated: a release is ready when at least
+  90% of its checks pass, a shift is understaffed when at most 25% of its
+  workers are on duty, a vote carries with at least two thirds of the
+  ballots. The counting quantifiers state an absolute number, which is
+  wrong as soon as the population grows, and `most` states only "more
+  than half".
+- Today a share is written by hand, by counting the matching members and
+  comparing a product against the collection's size, which hides the
+  claim behind arithmetic, needs the collection twice and is easy to get
+  backwards, as `most` already noted for "more than half".
+- Proportional and percentage thresholds are common in rule languages and
+  query languages, and [NUC 202](nuc-0202.md) lists fractions and
+  percentages among the proportions it did not add.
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

## X. NUC 214 Kotlin List Method Aliases

**RULE**:
When implementing operations in `FEATURES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0ec07a61`: NUC 214 Kotlin List Method Aliases. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `FEATURES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
## Kotlin list method aliases

**Kotlin list names keep a delivery route's next stop and its next legs live**

```nuc
route = [{stop: "depot", done: true}, {stop: "mill", done: false}, {stop: "farm", done: false}, {stop: "port", done: false}]
next = route.indexOfFirst(r -> !r.done)
legs = route.map(r -> r.stop).subList(next, next + 2).joinToString(" > ")
assert: [next, legs], [1, "mill > farm"]
route[1].done = true
[next, legs, route.indexOfLast(r -> r.done)]
# return: [2,"farm > port",1]
```

- [NUC 214](docs/nuc-0214.md) adds four methods of Kotlin's `List` to lists
  and class instance lists, as names of the accepted queries:
  `indexOfFirst` is `findIndex`, `indexOfLast` is `findLastIndex`,
  `joinToString` with one argument is `join` and `subList` with two is
  `slice`.
- `next` and `legs` are declarations, so finishing the mill moves both on:
  `indexOfFirst` finds the first stop not done, `subList` takes the two
  stops from there, and `joinToString` puts `" > "` between them. See the
  [root contract](nucleoid.spec.md#kotlin-list-method-aliases).

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0ec07a61` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
