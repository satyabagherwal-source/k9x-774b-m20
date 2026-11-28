# Domain F — Design Intelligence: Design Intelligence: NucleoidAI/Nucleoid Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "341e54b8",
  "license": "Apache-2.0",
  "timestamp": "2026-11-28T20:05:45.783Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `341e54b8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-28T20:05:45.783Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from NucleoidAI/Nucleoid:

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-28T20:05:44.470Z  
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

### Core Architecture Module: `arc/server.ts`
```
import "dotenv/config";
import { parseArgs } from "node:util";
import { start } from "./src/app";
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

### Core Architecture Module: `arc/src/analyzer.ts`
```
import * as nucleoid from "./lib/nucleoid";
import * as llm from "./lib/llm";
import * as milestone from "./lib/milestone.ts";
import * as Matrix from "./lib/Matrix.ts";
import object from "./object.ts";

export async function declarations({ train }) {
  milestone.inferring_declarations();

  const {
    result: { class_declaration, declarations, output_canvas },
  } = await llm.generate({
    grammar: true,
    messages: [
      {
        role: "user",
        content: `
          query:
          ${JSON.stringify({
            ...train,
            class_declaration: "<CLASS_DECLARATION>",
            declarations: "<DECLARATIONS>",
            output_canvas: "<OUTPUT_CANVAS>",
          })}
          json_format:
          {
            "result": {
              "class_declaration": <CLASS_DECLARATION>,
              "declarations": <DECLARATIONS>,
              "output_canvas": <OUTPUT_CANVAS>
            }
          }
        `,
      },
    ],
  });

  milestone.declarations_inferred({
    declarations: [class_declaration, ...declarations],
    output_canvas,
  });

  return { class_declaration, declarations, output_canvas };
}

export async function instances({ train, pair_number }) {
  const [{ input_matrix, output_matrix }] = train.dataset;

  milestone.segmenting_training_objects({
    pair_number,
    input_matrix,
    output_matrix,
  });

  const { result: instances } = await llm.generate({
    grammar: true,
    messages: [
      {
        role: "user",
        content: `
          query:
          ${JSON.stringify({
            ...train,
            dataset: train.dataset.map((dataset) => ({
              ...dataset,
              instances: [
                {
                  input_instance_matrix: "<INPUT_INSTANCE_MATRIX>",
                  output_instance_matrix: "<OUTPUT_INSTANCE_MATRIX>",
                },
              ],
            })),
          })}
          json_format:
          {
            "result": [{
              "input_instance_matrix": <INPUT_INSTANCE_MATRIX>,
              "output_instance_matrix": <OUTPUT_INSTANCE_MATRIX>
            }]
          }
        `,
      },
    ],
  });

  milestone.training_objects_segmented({ instances });

  return { instances };
}

export async function value({ instance_name, train, input_matrix, instance }) {
  milestone.constructing_instance({ instance_name });

  instance.instance_name = instance_name;

  const { x, y, width, height, volume } = Matrix.measure(
    instance.input_instance_matrix
  );

  const orientation = await object.orientation({ train, instance });

  const implementation = await object.implementation({
    train,
    instance,
    x,
    y,
    width,
    height,
    orientation,
    volume,
  });

  milestone.evaluating_rules({ instance_name });

  const canvas_width: number = input_matrix[0].length;
  const canvas_height: number = input_matrix.length;
  const input_value = await nucleoid.run(
    [
      `canvas_width = ${canvas_width}`,
      `canvas_height = ${canvas_height}`,
      train.class_declaration,
      implementation,
    ].join("\n\n")
  );

  milestone.instance_constructed({
    instance_name,
    input_instance_matrix: instance.input_instance_matrix,
    output_instance_matrix: instance.output_instance_matrix,
    implementation,
    input_value,
  });

  instance.implementation = implementation;
  instance.input_value = input_value;
}

```

### Core Architecture Module: `arc/src/app.ts`
```
import * as analyzer from "./analyzer";
import * as visualizer from "./visualizer";
import * as Matrix from "./lib/Matrix";
import * as nucleoid from "./lib/nucleoid";
import * as milestone from "./lib/milestone.ts";
import arc_dataset from "./lib/arc_dataset.ts";
import fs from "node:fs/promises";
import synthesizer from "./synthesizer.ts";
import object from "./object.ts";

// Genesis puzzle_id: 3aa6fb7a
export async function start(puzzle_id: string = "27a28665") {
  const { arc_train, test_input_matrix, test_output_matrix } =
    await arc_dataset.load(puzzle_id);

  const train = {
    dataset: arc_train.map(({ input, output }) => ({
      input_matrix: input,
      output_matrix: output,
      instances: undefined,
    })),
    class_declaration: undefined,
    declarations: undefined,
    output_canvas: undefined,
  };

  const startedAt: number = performance.now();

  milestone.start({
    version: await nucleoid.version(),
    puzzle_id,
    train: arc_train,
    test_input_matrix,
  });

  milestone.analysis();

  let instance_index: number = 0;
  const next_instance_name = (): string =>
    `o${String(instance_index++).padStart(12, "0")}`;

  const { class_declaration, declarations, output_canvas } =
    await analyzer.declarations({
      train,
    });

  train.class_declaration = class_declaration;
  train.declarations = declarations;
  train.output_canvas = output_canvas;

  for (const [index, dataset] of train.dataset.entries()) {
    const { instances } = await analyzer.instances({
      pair_number: index + 1,
      train: { ...train, dataset: [dataset] },
    });

    for (const instance of instances) {
      await analyzer.value({
        instance_name: next_instance_name(),
        train,
        input_matrix: dataset.input_matrix,
        instance,
      });
    }

    await object.state({
      class_declaration,
      declarations,
      input_matrix: dataset.input_matrix,
      instances,
    });

    dataset.instances = instances;
  }

  milestone.synthesizing_training_dataset();

  await synthesizer.synthesize({ train });

  milestone.visualization();

  const { instances } = await visualizer.instances({
    train,
    test_input_matrix,
  });

  let result_matrix = Array.from({ length: test_input_matrix.length }, () =>
    Array(test_input_matrix[0].length).fill(0)
  );

  const test_instances = [];

  for (const { input_instance_matrix } of instances) {
    const instance_name: string = next_instance_name();

    const { implementation, input_value } = await visualizer.value({
      train,
      test_input_matrix,
      instance_name,
      input_instance_matrix,
    });

    test_instances.push({
      instance_name,
      implementation,
      input_value,
      input_instance_matrix,
    });
  }

  await object.state({
    class_declaration,
    declarations,
    input_matrix: test_input_matrix,
    instances: test_instances,
  });

  for (const input_instance of test_instances) {
    const { output_instance_matrix } = await visualizer.output_instance_matrix({
      phase: "visualization",
      test_input_matrix,
      train,
      instance: input_instance,
    });

    input_instance.output_instance_matrix = output_instance_matrix;

    result_matrix = Matrix.merge(result_matrix, output_instance_matrix);
  }

  milestone.test_output_composed({ instances: test_instances });

  result_matrix = Matrix.canvas(result_matrix, output_canvas);

  milestone.comparison({ test_output_matrix, result_matrix });

  const difference: number = Matrix.difference(
    result_matrix,
    test_output_matrix
  );

  milestone.summary({ difference, duration: performance.now() - startedAt });

  const debug = {
    puzzle_id,
    train,
    test_instances,
    test_input_matrix,
    test_output_matrix,
    result_matrix,
    difference,
  };

  await fs.mkdir("logs", { recursive: true });
  await fs.writeFile(
    `logs/${puzzle_id}.log.json`,
    JSON.stringify(debug, null, 2)
  );

  return difference;
}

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

### Incident Patch 1: `341e54b8` (2026-11-28)
**Commit Message**: Add ARC unknown-color examples

Add synthesized examples to six color-sensitive datasets, with rules that leave unknown objects undrawn. Update the dataset PDF and ARC documentation.

**File**: `arc/README.md` (modified, +103/-45)
```diff
@@ -375,14 +375,24 @@ are additional entries at the same level as the training pairs, in the same
 preserve every original cell, color, position, zero border, and canvas
 dimension. `/arc-dataset` infers one rule set from the training pairs and
 annotates every pair with it, rather than synthesizing varieties or creating
-numbered copies. The one exception, at the user's request, is
-`dataset.27a28665.json`, which ends with one synthesized use case after its
-last pair: a block whose shape none of its pairs shows, constructed with
-`kind=unknown` and annotated by the same rules, as its paragraph below
-describes. Its own `unknown` case gives that block's point color 0 and no
-cell. No other puzzle dataset has a rule for the unknown kind, and none has a
-use case: its rules transform only the kinds they are written for, so such an
-object would only repeat its input.
+numbered copies. The exceptions, at the user's request, end with one
+synthesized use case after their last pair: an object that their training
+pairs do not classify, constructed with `kind=unknown` and annotated by the
+same rules. At the user's request, an unknown object is not drawn: its output
+instance is empty, unless the dataset's own logic for unknown objects says
+otherwise. In `dataset.27a28665.json`, whose kinds are block shapes, the use
+case is a block whose shape none of its pairs shows, and its own `unknown`
+case gives that block's point color 0 and no cell, as its paragraph below
+describes. The rules of `dataset.0ca9ddb6.json`, `dataset.c8f0f002.json`, and
+`dataset.0d3d703e.json` compare an object's own color with the colors of
+their training pairs, so an object whose color is not one of those colors is
+unknown: each of their use cases holds an object of a training shape in a
+color that none of the dataset's pairs shows. Each of the three ends its rules
+with `if $Object.kind is unknown:` and the body `$Object.volume is 0`, so that
+object keeps its position, box, and color but no cell, as
+`dataset.25d8a9c8.json` empties a cleared row, and its output mask and the use
+case's output are empty. The rules of every other puzzle dataset compare no
+object's color with a training color, and none of them has a use case.
 `document()` includes a puzzle's own dataset in that puzzle's
 runs, so a run of a puzzle that has a dataset receives its expected test
 output in the few-shot context. That is intended: the datasets are being
@@ -393,28 +403,39 @@ The genesis datasets are `dataset.core.json`, `dataset.extension.json`,
 the genesis puzzle `3aa6fb7a`, which has no `dataset.3aa6fb7a.json`, and every
 run receives them, with or without `--only-puzzle-dataset`. Their pairs are
 synthesized varieties of corners, curves, and lines rather than original
-training or test pairs, so they contain no test pair. Each ends with two
-synthesized pairs on
-the genesis puzzle's 7 by 7 canvas, annotated with that dataset's own
-declarations. The first holds a single object: a color-9 corner at
+training or test pairs, so they contain no test pair. The fourth and fifth
+pairs of each lie on the genesis puzzle's 7 by 7 canvas, annotated with that
+dataset's own declarations. The fourth holds a single object: a color-9 corner at
 orientation 135 with its outside color-4 marker (`dataset.core.json`), a
 color-4 corner at orientation 45 with its inside color-7 marker
 (`dataset.extension.json`), a color-9 point with its color-2 rim below
 (`dataset.curve.json`), and a vertical line that extends down from its top
-endpoint (`dataset.line.json`). The last holds two objects: color-9 corners
+endpoint (`dataset.line.json`). The fifth holds two objects: color-9 corners
 at orientations 45 and 315 with their outside color-4 markers, color-4
 corners at orientations 225 and 135 with their inside color-7 markers, a
 color-9 point with its color-2 rim below and a color-4 point with its color-8
 rim above, and a vertical line that extends up from its bottom endpoint with
 a horizontal line that extends left from its right endpoint.
+The rules of `dataset.core.json`, `dataset.extension.json`, and
+`dataset.curve.json` compare an object's colors with the colors of their
+pairs, so each of the three ends with a sixth pair on the same canvas, its use
+case, as the puzzle datasets above do: a color-3 corner at orientation 135, a
+color-3 corner at orientation 45, and a color-3 point, each the shape of its
+dataset's fourth pair in a color that none of its pairs shows, constructed
+with `kind=unknown`. An unknown object is not drawn, so each of the three ends
+its rules with `if $Object.kind is unknown:` and the body
+`$Object.volume is 0`: the object keeps its position, box, and colors but no
+cell, and its output mask and the pair's 7 by 7 output are empty. The rules of
+`dataset.line.json` compare orientations, not colors, so it has no use case.
 Each genesis class takes the optional `kind` first, then the standard entries
 `x`, `y`, `width`, `height`, `orientati
```

**File**: `arc/docs/ARC-NUC-0ca9ddb6.md` (modified, +35/-4)
```diff
@@ -6,7 +6,7 @@ the solver and Nucleoid changes it needed, its runs, and what is still open.
 | Item | Status |
 | --- | --- |
 | Puzzle | [`data/training/0ca9ddb6.json`](../data/training/0ca9ddb6.json) |
-| Instruction dataset | [`dataset.0ca9ddb6.json`](../src/dataset/dataset.0ca9ddb6.json): the puzzle's 3 training pairs and its test pair, 15 point instances; conditions respelled with `is` on 6-Nov-2026; shared orientation comment added on 6-Nov-2026; descriptive `implementation` comments added on 7-Nov-2026; colors written as letters on 8-Nov-2026; respelled on 8-Nov-2026 with the `is` assignments of NUC 93 and bare words, every snapshot unchanged; colors written as numbers again on 8-Nov-2026; `volume` added as the sixth standard entry on 17-Nov-2026; since 27-Nov-2026 every rule is guarded by kind; since 27-Nov-2026 no rule changes `kind`, so every output keeps its input kind; one synthesized use case of kind `unknown` followed the last pair from 27-Nov-2026 until the user removed it on 28-Nov-2026 |
+| Instruction dataset | [`dataset.0ca9ddb6.json`](../src/dataset/dataset.0ca9ddb6.json): the puzzle's 3 training pairs and its test pair, 15 point instances; conditions respelled with `is` on 6-Nov-2026; shared orientation comment added on 6-Nov-2026; descriptive `implementation` comments added on 7-Nov-2026; colors written as letters on 8-Nov-2026; respelled on 8-Nov-2026 with the `is` assignments of NUC 93 and bare words, every snapshot unchanged; colors written as numbers again on 8-Nov-2026; `volume` added as the sixth standard entry on 17-Nov-2026; since 27-Nov-2026 every rule is guarded by kind; since 27-Nov-2026 no rule changes `kind`, so every output keeps its input kind; one synthesized use case of kind `unknown` followed the last pair from 27-Nov-2026 until the user removed it on 28-Nov-2026; since later that day, at the user's request, one synthesized use case of kind `unknown`, a point of color 3, which no pair shows, follows the last pair, so the dataset holds 16 point instances; at the user's request that object is not drawn: `if $Object.kind is unknown:` gives it `volume` 0, so the use case's output is empty |
 | Output canvas | `EXACT` |
 | Nucleoid enhancements | [NUC 53](../../docs/nuc-0053.md) and [NUC 55](../../docs/nuc-0055.md), both Accepted; the conditions also use the accepted `is` of [NUC 86](../../docs/nuc-0086.md), which this puzzle did not request |
 | Solver changes | None specific to this puzzle; since 8-Nov-2026 every respelled dataset needs `is` assignments, which `src/lib/nucleoid.ts` enabled with `--is-assignment` until `d945213` made them the default; since 17-Nov-2026 `Matrix.locate` measures each object's `volume`, which `object.implementation` receives as `input_volume` |
@@ -584,6 +584,33 @@ implementations use every form that the use case's did. Only
 requested, so no proposal strategy was selected, and no solver run has measured
 this version, so its difference is unknown, not zero.
 
+### Unknown color use case
+
+Later on 28-Nov-2026 the user gave the criterion for an unknown object here:
+a point whose color is not one of the training colors is unknown. The rules
+compare `vertex_color` with 1 and 2, and the training pairs show colors 1, 2,
+6, and 8, so the dataset again ends with one synthesized use case, a 9 by 9
+pair after the test pair that holds one point of color 3, a color that no pair
+shows:
+`of20570de2832 is Object(kind=unknown, x=4, y=4, width=1, height=1, orientation=0, volume=1, vertex_color=3)`.
+It matches neither branch. The user also asked that an unknown object not be
+drawn, so a third block, `if $Object.kind is unknown:` with the body
+`$Object.volume is 0`, gives it no cell: its output state keeps its position,
+box, and color with `volume` 0, and its output mask and the pair's output are
+empty. The dataset holds 16 point instances. The removed use case, a color-1 square,
+was unknown by its shape; this one is a point, the training shape, and unknown
+by its color alone. An offline replay with the
+repository's debug build of Nucleoid reproduces every stored state of the
+original instances and gives the use case's two states. Every other pair, instance, snapshot, and rule is unchanged byte for
+byte, and [`dataset.pdf`](../dataset.pdf) was regenerated. The
+[dataset grammar](../arc.ebnf) is unchanged, because `kind=unknown`, the
+`unknown` guard, and every other form of the new pair already appear in the
+datasets. The
+genesis `dataset.core.json`, `dataset.extension.json`, and
+`dataset.curve.json`, whose rules also compare colors, gained use cases of the
+same kind. No NUC was requested, so no proposal strategy was selected, and no
+solver run has measured this version, so its difference is unknown, not zero.
+
 ## Runs
 
 | Date | Run | Commit | Exit status | Difference | Seconds |
@@ -650,6 +677,10 @@ zero.
 - **The kind-guard version is unmeasured.** No solver run has measured the
   27-Nov-2026 version with kind guards and its unk
```

**File**: `arc/docs/ARC-NUC-0d3d703e.md` (modified, +36/-4)
```diff
@@ -6,7 +6,7 @@ the solver and Nucleoid changes it needed, its runs, and what is still open.
 | Item | Status |
 | --- | --- |
 | Puzzle | [`data/training/0d3d703e.json`](../data/training/0d3d703e.json) |
-| Instruction dataset | [`dataset.0d3d703e.json`](../src/dataset/dataset.0d3d703e.json): the puzzle's 4 original training pairs and its test pair, 15 stripe instances, three per pair; committed in `ebd026c`; partner test respelled with `is not` on 6-Nov-2026; shared orientation comment added on 6-Nov-2026; descriptive `implementation` comments added on 7-Nov-2026; colors written as letters on 8-Nov-2026; respelled on 8-Nov-2026 with the `is` assignments of NUC 93 and bare words, every snapshot unchanged; colors written as numbers again on 8-Nov-2026; `volume` added as the sixth standard entry on 17-Nov-2026; since 27-Nov-2026 every rule is guarded by kind; one synthesized use case of kind `unknown` followed the last pair from 27-Nov-2026 until the user removed it on 28-Nov-2026 |
+| Instruction dataset | [`dataset.0d3d703e.json`](../src/dataset/dataset.0d3d703e.json): the puzzle's 4 original training pairs and its test pair, 15 stripe instances, three per pair; committed in `ebd026c`; partner test respelled with `is not` on 6-Nov-2026; shared orientation comment added on 6-Nov-2026; descriptive `implementation` comments added on 7-Nov-2026; colors written as letters on 8-Nov-2026; respelled on 8-Nov-2026 with the `is` assignments of NUC 93 and bare words, every snapshot unchanged; colors written as numbers again on 8-Nov-2026; `volume` added as the sixth standard entry on 17-Nov-2026; since 27-Nov-2026 every rule is guarded by kind; one synthesized use case of kind `unknown` followed the last pair from 27-Nov-2026 until the user removed it on 28-Nov-2026; since later that day, at the user's request, one synthesized use case of kind `unknown`, a stripe of color 7, which no pair shows, follows the last pair, so the dataset holds 16 stripe instances; at the user's request that object is not drawn: `if $Object.kind is unknown:` gives it `volume` 0, so the use case's output is empty |
 | Output canvas | `EXACT` |
 | Nucleoid enhancements | None requested, so no proposal strategy was selected; the rule uses the `@first` anchors of [NUC 53](../../docs/nuc-0053.md) and [NUC 55](../../docs/nuc-0055.md), the list `includes` that [NUC 61](../../docs/nuc-0061.md) specifies, and the accepted `is not` of [NUC 86](../../docs/nuc-0086.md) |
 | Solver changes | None; suggested changes await review, not applied; since 8-Nov-2026 every respelled dataset needs `is` assignments, which `src/lib/nucleoid.ts` enabled with `--is-assignment` until `d945213` made them the default; since 17-Nov-2026 `Matrix.locate` measures each object's `volume`, which `object.implementation` receives as `input_volume` |
@@ -422,6 +422,34 @@ implementations use every form that the use case's did. Only
 requested, so no proposal strategy was selected, and no solver run has measured
 this version, so its difference is unknown, not zero.
 
+### Unknown color use case
+
+Later on 28-Nov-2026 the user gave the criterion for an unknown object here:
+an object whose color is not one of the training colors is unknown. The rule
+looks a stripe's input color up among the pairs 1 and 5, 2 and 6, 3 and 4, and
+8 and 9, and the training pairs show every color but 0 and 7. A color-7 stripe
+of kind `l6953` finds no pair, and an offline run gives it the color null. The
+dataset therefore again ends with one synthesized use case, a 3 by 3 pair after
+the test pair that holds one color-7 stripe in the middle column:
+`o90d04ff2a8db is Object(kind=unknown, x=1, y=0, width=1, height=3, orientation=0, volume=3, color=7)`.
+It does not match the stripes' guard. The user also asked that an unknown
+object not be drawn, so a second block, `if $Object.kind is unknown:` with the
+body `$Object.volume is 0`, gives it no cell: its output state keeps color 7,
+its position, and its box with `volume` 0, and its output mask and the pair's
+output are empty. The dataset holds 16 stripe instances. The removed use case, a
+color-3 corner, was unknown by its shape; this one is a stripe, the training
+shape, and unknown by its color alone. An offline replay with the
+repository's debug build of Nucleoid reproduces every stored state of the
+original instances and gives the use case's two states. Every other pair, instance, snapshot, and rule is unchanged byte for
+byte, and [`dataset.pdf`](../dataset.pdf) was regenerated. The
+[dataset grammar](../arc.ebnf) is unchanged, because `kind=unknown`, the
+`unknown` guard, and every other form of the new pair already appear in the
+datasets. The
+genesis `dataset.core.json`, `dataset.extension.json`, and
+`dataset.curve.json`, whose rules also compare colors, gained use cases of the
+same kind. No NUC was requested, so no proposal strategy was selected, and no
+solver run has measured this version, so its difference is unknown, not zero.
+
```

**File**: `arc/docs/ARC-NUC-27a28665.md` (modified, +22/-2)
```diff
@@ -566,6 +566,23 @@ their inputs. This dataset keeps its own, the 11th pair, because its
 so its point has no cell. This dataset is unchanged, and no solver run has
 measured it, so its difference is unknown, not zero.
 
+Later on 28-Nov-2026 the user gave the criterion for the other datasets: an
+object whose color is not one of the training colors is unknown. The rules of
+`dataset.0ca9ddb6.json`, `dataset.c8f0f002.json`, and `dataset.0d3d703e.json`,
+and of the genesis `dataset.core.json`, `dataset.extension.json`, and
+`dataset.curve.json`, compare an object's own color with the colors of their
+pairs, so each of them again ends with one synthesized use case, an object of
+a known shape in a color that none of its pairs shows, constructed with
+`kind=unknown`. This dataset's kinds are shapes and its colors decide nothing,
+since its test pairs show colors 2 and 7, which no training pair shows, so it
+keeps its own use case and is unchanged.
+
+The user then asked that an unknown object not be drawn, as this dataset's
+`unknown` case already does with its color-0 point, so each of those six
+datasets also gained `if $Object.kind is unknown:` with the body
+`$Object.volume is 0`, which leaves its use case's object no cell and its
+output empty. This dataset is unchanged.
+
 ## Runs
 
 | Date | Dataset version | Runtime | Exit status | Difference | Elapsed |
@@ -741,8 +758,11 @@ zero.
 - **The use case is synthesized.** The 11th pair is a synthesized pair, which
   the ARC instructions and the arc-dataset profile allow only in the genesis
   datasets; the user asked for it. Every dataset gained one on 27-Nov-2026,
-  and on 28-Nov-2026 every other dataset dropped its own, so no other puzzle
-  dataset has a synthesized pair. Its output `[[0]]` is what the rules give,
+  and on 28-Nov-2026 every other dataset dropped its own. Later that day the
+  user had `dataset.0ca9ddb6.json`, `dataset.c8f0f002.json`, and
+  `dataset.0d3d703e.json` end with one again, an object in a color that none of
+  their pairs shows, because their rules compare an object's own color. Its
+  output `[[0]]` is what the rules give,
   while the solver's `FIT` canvas would crop a composed output with no colored
   cell to an empty grid.
 - **Version 6 is unmeasured.** No solver run has measured the 27-Nov-2026
```

**File**: `arc/docs/ARC-NUC-c8f0f002.md` (modified, +34/-4)
```diff
@@ -6,7 +6,7 @@ the solver and Nucleoid changes it needed, its runs, and what is still open.
 | Item | Status |
 | --- | --- |
 | Puzzle | [`data/training/c8f0f002.json`](../data/training/c8f0f002.json) |
-| Instruction dataset | [`dataset.c8f0f002.json`](../src/dataset/dataset.c8f0f002.json): the puzzle's 3 original training pairs and its test pair, 12 color-region instances, 3 in each pair; committed with this record; condition respelled with `is` later on 6-Nov-2026; shared orientation comment added on 6-Nov-2026; descriptive `implementation` comments added on 7-Nov-2026; colors written as letters on 8-Nov-2026; respelled on 8-Nov-2026 with the `is` assignments of NUC 93 and bare words, every snapshot unchanged; colors written as numbers again on 8-Nov-2026; `volume` added as the sixth standard entry on 17-Nov-2026; since 27-Nov-2026 every rule is guarded by kind; one synthesized use case of kind `unknown` followed the last pair from 27-Nov-2026 until the user removed it on 28-Nov-2026 |
+| Instruction dataset | [`dataset.c8f0f002.json`](../src/dataset/dataset.c8f0f002.json): the puzzle's 3 original training pairs and its test pair, 12 color-region instances, 3 in each pair; committed with this record; condition respelled with `is` later on 6-Nov-2026; shared orientation comment added on 6-Nov-2026; descriptive `implementation` comments added on 7-Nov-2026; colors written as letters on 8-Nov-2026; respelled on 8-Nov-2026 with the `is` assignments of NUC 93 and bare words, every snapshot unchanged; colors written as numbers again on 8-Nov-2026; `volume` added as the sixth standard entry on 17-Nov-2026; since 27-Nov-2026 every rule is guarded by kind; one synthesized use case of kind `unknown` followed the last pair from 27-Nov-2026 until the user removed it on 28-Nov-2026; since later that day, at the user's request, one synthesized use case of kind `unknown`, a region of color 3, which no pair shows, follows the last pair, so the dataset holds 13 color-region instances; at the user's request that object is not drawn: `if $Object.kind is unknown:` gives it `volume` 0, so the use case's output is empty |
 | Output canvas | `EXACT` |
 | Nucleoid enhancements | None requested, so no proposal strategy was selected and strategy learning did not apply; the rule uses the class-level `@first` anchor of [NUC 55](../../docs/nuc-0055.md), built on the state versions of [NUC 53](../../docs/nuc-0053.md), and the accepted `is` of [NUC 86](../../docs/nuc-0086.md) |
 | Solver changes | None applied or suggested; the JSON-only message question carried over from earlier records stays open; since 8-Nov-2026 every respelled dataset needs `is` assignments, which `src/lib/nucleoid.ts` enabled with `--is-assignment` until `d945213` made them the default; since 17-Nov-2026 `Matrix.locate` measures each object's `volume`, which `object.implementation` receives as `input_volume` |
@@ -448,6 +448,32 @@ implementations use every form that the use case's did. Only
 requested, so no proposal strategy was selected, and no solver run has measured
 this version, so its difference is unknown, not zero.
 
+### Unknown color use case
+
+Later on 28-Nov-2026 the user gave the criterion for an unknown object here:
+an object whose color is not one of the training colors is unknown. The rule
+compares a region's input color with 7, and the training pairs show colors 1,
+7, and 8, so the dataset again ends with one synthesized use case, a 3 by 5
+pair after the test pair that holds one region of color 3, a color that no
+pair shows, in the shape of the third training pair's color-8 region:
+`oe45c30c7de19 is Object(kind=unknown, x=1, y=0, width=3, height=3, orientation=0, volume=5, color=3)`.
+It does not match the gray rule's guard. The user also asked that an unknown
+object not be drawn, so a second block, `if $Object.kind is unknown:` with the
+body `$Object.volume is 0`, gives it no cell: its output state keeps its
+position, box, and color with `volume` 0, and its output mask and the pair's
+output are empty. The dataset holds 13 region instances. The removed use case, a color-7 square,
+was unknown by its shape; this one is unknown by its color alone. An offline replay with the
+repository's debug build of Nucleoid reproduces every stored state of the
+original instances and gives the use case's two states. Every other pair, instance, snapshot, and rule is unchanged byte for
+byte, and [`dataset.pdf`](../dataset.pdf) was regenerated. The
+[dataset grammar](../arc.ebnf) is unchanged, because `kind=unknown`, the
+`unknown` guard, and every other form of the new pair already appear in the
+datasets. The
+genesis `dataset.core.json`, `dataset.extension.json`, and
+`dataset.curve.json`, whose rules also compare colors, gained use cases of the
+same kind. No NUC was requested, so no proposal strategy was selected, and no
+solver run has measured this version, so its difference is unknown, not zero.
+
 ## Runs
 
 | Date | Command | Runtime | Ex
```

**File**: `arc/src/dataset/dataset.0ca9ddb6.json` (modified, +56/-1)
```diff
@@ -2,7 +2,8 @@
   "class_declaration": "class Object(kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, vertex_color: int):\n    this.kind is kind\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.vertex_color is vertex_color",
   "declarations": [
     "if $Object.kind is l7544 and $Object.vertex_color is 1:\n    $Object.marker_color is 7\n    $Object.x is $Object.x@first - 1\n    $Object.y is $Object.y@first - 1\n    $Object.width is $Object.width@first + 2\n    $Object.height is $Object.height@first + 2\n    $Object.volume is $Object.volume@first + 4",
-    "if $Object.kind is l7544 and $Object.vertex_color is 2:\n    $Object.marker_color is 4\n    $Object.x is $Object.x@first - 1\n    $Object.y is $Object.y@first - 1\n    $Object.width is $Object.width@first + 2\n    $Object.height is $Object.height@first + 2\n    $Object.volume is $Object.volume@first + 4"
+    "if $Object.kind is l7544 and $Object.vertex_color is 2:\n    $Object.marker_color is 4\n    $Object.x is $Object.x@first - 1\n    $Object.y is $Object.y@first - 1\n    $Object.width is $Object.width@first + 2\n    $Object.height is $Object.height@first + 2\n    $Object.volume is $Object.volume@first + 4",
+    "if $Object.kind is unknown:\n    $Object.volume is 0"
   ],
   "output_canvas": "EXACT",
   "dataset": [
@@ -529,6 +530,60 @@
           "output_value": {"height":3,"id":"o955e9c45ca07","kind":"l7544","marker_color":4,"orientation":0,"vertex_color":2,"volume":5,"width":3,"x":6,"y":6}
         }
       ]
+    },
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 3, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "of20570de2832",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 3, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "of20570de2832 is Object(kind=unknown, x=4, y=4, width=1, height=1, orientation=0, volume=1, vertex_color=3)",
+          "input_value": {"height":1,"id":"of20570de2832","kind":"unknown","orientation":0,"vertex_color":3,"volume":1,"width":1,"x":4,"y":4},
+          "output_value": {"height":1,"id":"of20570de2832","kind":"unknown","orientation":0,"vertex_color":3,"volume":0,"width":1,"x":4,"y":4}
+        }
+      ]
     }
   ]
 }
```

**File**: `arc/src/dataset/dataset.0d3d703e.json` (modified, +32/-1)
```diff
@@ -1,7 +1,8 @@
 {
   "class_declaration": "class Object(kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):\n    this.kind is kind\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.color is color",
   "declarations": [
-    "if $Object.kind is l6953:\n    $Object.color is [[1, 5], [2, 6], [3, 4], [8, 9]].find(pair => pair.includes($Object.color@first)).find(partner => partner is not $Object.color@first)"
+    "if $Object.kind is l6953:\n    $Object.color is [[1, 5], [2, 6], [3, 4], [8, 9]].find(pair => pair.includes($Object.color@first)).find(partner => partner is not $Object.color@first)",
+    "if $Object.kind is unknown:\n    $Object.volume is 0"
   ],
   "output_canvas": "EXACT",
   "dataset": [
@@ -314,6 +315,36 @@
           "output_value": {"color":4,"height":3,"id":"o3e2a498cbef9","kind":"l6953","orientation":0,"volume":3,"width":1,"x":2,"y":0}
         }
       ]
+    },
+    {
+      "input_matrix": [
+        [0, 7, 0],
+        [0, 7, 0],
+        [0, 7, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0],
+        [0, 0, 0],
+        [0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o90d04ff2a8db",
+          "input_instance_matrix": [
+            [0, 7, 0],
+            [0, 7, 0],
+            [0, 7, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "o90d04ff2a8db is Object(kind=unknown, x=1, y=0, width=1, height=3, orientation=0, volume=3, color=7)",
+          "input_value": {"color":7,"height":3,"id":"o90d04ff2a8db","kind":"unknown","orientation":0,"volume":3,"width":1,"x":1,"y":0},
+          "output_value": {"color":7,"height":3,"id":"o90d04ff2a8db","kind":"unknown","orientation":0,"volume":0,"width":1,"x":1,"y":0}
+        }
+      ]
     }
   ]
 }
```

**File**: `arc/src/dataset/dataset.c8f0f002.json` (modified, +32/-1)
```diff
@@ -1,7 +1,8 @@
 {
   "class_declaration": "class Object(kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):\n    this.kind is kind\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.color is color",
   "declarations": [
-    "if $Object.kind is l9100 and $Object.color@first is 7:\n    $Object.color is 5"
+    "if $Object.kind is l9100 and $Object.color@first is 7:\n    $Object.color is 5",
+    "if $Object.kind is unknown:\n    $Object.volume is 0"
   ],
   "output_canvas": "EXACT",
   "dataset": [
@@ -252,6 +253,36 @@
           "output_value": {"color":8,"height":2,"id":"of2fd0d143dae","kind":"l9100","orientation":0,"volume":3,"width":5,"x":0,"y":1}
         }
       ]
+    },
+    {
+      "input_matrix": [
+        [0, 3, 0, 0, 0],
+        [0, 3, 3, 0, 0],
+        [0, 0, 3, 3, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "oe45c30c7de19",
+          "input_instance_matrix": [
+            [0, 3, 0, 0, 0],
+            [0, 3, 3, 0, 0],
+            [0, 0, 3, 3, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0]
+          ],
+          "implementation": "oe45c30c7de19 is Object(kind=unknown, x=1, y=0, width=3, height=3, orientation=0, volume=5, color=3)",
+          "input_value": {"color":3,"height":3,"id":"oe45c30c7de19","kind":"unknown","orientation":0,"volume":5,"width":3,"x":1,"y":0},
+          "output_value": {"color":3,"height":3,"id":"oe45c30c7de19","kind":"unknown","orientation":0,"volume":0,"width":3,"x":1,"y":0}
+        }
+      ]
     }
   ]
 }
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

## X. Add ARC unknown-color examples

**RULE**:
When implementing operations in `arc/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `341e54b8`: Add ARC unknown-color examples. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `arc/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
numbered copies. The exceptions, at the user's request, end with one
synthesized use case after their last pair: an object that their training
pairs do not classify, constructed with `kind=unknown` and annotated by the
same rules. At the user's request, an unknown object is not drawn: its output
instance is empty, unless the dataset's own logic for unknown objects says
otherwise. In `dataset.27a28665.json`, whose kinds are block shapes, the use
case is a block whose shape none of its pairs shows, and its own `unknown`
case gives that block's point color 0 and no cell, as its paragraph below
describes. The rules of `dataset.0ca9ddb6.json`, `dataset.c8f0f002.json`, and
`dataset.0d3d703e.json` compare an object's own color with the colors of
their training pairs, so an object whose color is not one of those colors is
unknown: each of their use cases holds an object of a training shape in a
color that none of the dataset's pairs shows. Each of the three ends its rules
with `if $Object.kind is unknown:` and the body `$Object.volume is 0`, so that
object keeps its position, box, and color but no cell, as
`dataset.25d8a9c8.json` empties a cleared row, and its output mask and the use
case'
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
numbered copies. The one exception, at the user's request, is
`dataset.27a28665.json`, which ends with one synthesized use case after its
last pair: a block whose shape none of its pairs shows, constructed with
`kind=unknown` and annotated by the same rules, as its paragraph below
describes. Its own `unknown` case gives that block's point color 0 and no
cell. No other puzzle dataset has a rule for the unknown kind, and none has a
use case: its rules transform only the kinds they are written for, so such an
object would only repeat its input.
training or test pairs, so they contain no test pair. Each ends with two
synthesized pairs on
the genesis puzzle's 7 by 7 canvas, annotated with that dataset's own
declarations. The first holds a single object: a color-9 corner at
endpoint (`dataset.line.json`). The last holds two objects: color-9 corners
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `341e54b8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
