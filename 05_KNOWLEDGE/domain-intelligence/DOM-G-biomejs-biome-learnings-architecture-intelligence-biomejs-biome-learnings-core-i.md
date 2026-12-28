# Domain G — Architecture Intelligence: Architecture Intelligence: biomejs-biome-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "biomejs-biome-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T01:12:43.600Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-biomejs-biome-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [biomejs-biome-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T01:12:43.600Z`  
> **Learning ID**: `LEARN-EVO-biomejs-biome-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from biomejs-biome-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/biomejs-biome-learnings.md`  
> **Source**: github ([https://github.com/biomejs/biome](https://github.com/biomejs/biome))  
> **Source Version**: `9d400611`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T01:12:32.748Z  
> **Learning ID**: `learn-github-biomejs-biome`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): biomejs/biome

> **Canonical Artifact**: `07_PROJECT_LEARNING/biomejs-biome-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/biomejs/biome](https://github.com/biomejs/biome))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T01:12:32.742Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `biomejs/biome`
- **Description**: A toolchain for web projects, aimed to provide functionalities to maintain them. Biome offers formatter and linter, usable via CLI and LSP.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 26585 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/biome_analyze/src/utils.rs`
```
use biome_rowan::{
    AstNode, AstSeparatedElement, AstSeparatedList, Language, SyntaxError, SyntaxNode, SyntaxToken,
    chain_trivia_pieces, trim_trailing_trivia_pieces,
};
use std::cmp::Ordering;

/// Returns `true` if `list` is sorted by `get_key`.
/// The function returns an error if we encounter a buggy node or separator.
///
/// The list is divided into chunks of nodes with keys.
/// Thus, a node without key acts as a chuck delimiter.
/// Chunks are sorted separately.
pub fn is_separated_list_sorted_by<'a, L: Language + 'a, N: AstNode<Language = L> + 'a, Key>(
    list: &impl AstSeparatedList<Language = L, Node = N>,
    get_key: impl Fn(&N) -> Option<Key>,
    comparator: impl Fn(&Key, &Key) -> Ordering,
) -> Result<bool, SyntaxError> {
    let mut is_sorted = true;

    if list.len() > 1 {
        let mut previous_key: Option<Key> = None;
        for AstSeparatedElement {
            node,
            trailing_separator,
        } in list.elements()
        {
            // We have to check if the separator is not buggy.
            let _separator = trailing_separator?;
            previous_key = if let Some(key) = get_key(&node?) {
                if previous_key.is_some_and(|previous_key| comparator(&previous_key, &key).is_gt())
                {
                    // We don't return early because we want to return the error if we met one.
                    is_sorted = false;
                }
                Some(key)
            } else {
                // If a name cannot be extracted, then the current chunk stops here.
                None
            };
        }
    }
    Ok(is_sorted)
}

/// Returns the items and their separators resulting from sorting `list` by `get_key`.
/// When elements are reordered, `make_separator` is called to add missing separators in the middle of the list.
///
/// The list is divided into chunks of nodes with keys.
/// Thus, a node without key acts as a chuck delimiter.
/// Chunks are sorted separately.
///
/// This sort is stable (i.e., does not reorder equal elements).
pub fn sorted_separated_list_by<'a, L, List, Node, Key>(
    list: &List,
    get_key: impl Fn(&Node) -> Option<Key>,
    make_separator: fn() -> SyntaxToken<L>,
    comparator: impl Fn(&Key, &Key) -> Ordering,
) -> Result<List, SyntaxError>
where
    L: Language + 'a,
    List: AstSeparatedList<Language = L, Node = Node> + AstNode<Language = L> + 'a,
    Node: AstNode<Language = L> + 'a,
{
    let mut elements = Vec::with_capacity(list.len());
    for AstSeparatedElement {
        node,
        trailing_separator,
    } in list.elements()
    {
        let node = node?;
        let trailing_separator = trailing_separator?;
        elements.push((get_key(&node), node, trailing_separator));
    }

    // Iterate over chunks of node with a key
    for slice in elements.split_mut(|(key, _, _)| key.is_none()) {
        let last_has_separator = slice.last().is_some_and(|(_, _, sep)| sep.is_some());
        slice.sort_by(|(key1, _, _), (key2, _, _)| match (key1, key2) {
            (Some(k1), Some(k2)) => comparator(k1, k2),
            (Some(_), None) => Ordering::Greater,
            (None, Some(_)) => Ordering::Less,
            (None, None) => Ordering::Equal,
        });
        fix_separators(
            slice.iter_mut().map(|(_, node, sep)| (node, sep)),
            last_has_separator,
            make_separator,
        );
    }

    let separators: Vec<_> = elements
        .iter_mut()
        .filter_map(|(_, _, sep)| sep.take())
        .collect();
    let mut separators = separators.into_iter();
    let mut items = elements.into_iter().map(|(_, node, _)| node);

    Ok(List::unwrap_cast(SyntaxNode::new_detached(
        list.syntax().kind(),
        (0..list.len() + separators.len()).map(|index| {
            if index % 2 == 0 {
                Some(items.next()?.into_syntax().into())
            } else {
                Some(separators.next()?.into())
            }
        }),
    )))
}

/// Fix the ordered sequence of nodes and separators adding missing separators and removing an extra separator.
///
/// If a separator is missing in the middle of the sequence, then a new one is created using `make_separator`.
/// If the last node has no separator, then a new one is created only if `needs_last_separator` is set to `true`.
/// If the last node has a separator and `needs_last_separator` is set to false, then the separator is removed.
/// The separator is always kept if some comments are attached.
///
/// This utility is notably useful when a delimited list with an optional last separator is reordered.
/// It allows you to add missing separators and remove an extra separator.
/// Usually, you collect every pair of nodes and separators in a vector and then pass a mutable iterator to `fix_separators`.
///
/// See [`sorted_separated_list_by`] as a usage example.
pub fn fix_separators<'a, L: Language + 'a, N: AstNode<Language = L> + 'a>(
    // Mutable iterator of a list of nodes and their optional separators
    iter: impl std::iter::ExactSizeIterator<Item = (&'a mut N, &'a mut Option<SyntaxToken<L>>)>,
    needs_last_separator: bool,
    make_separator: fn() -> SyntaxToken<L>,
) {
    let last_index = iter.len().saturating_sub(1);
    for (i, (node, optional_separator)) in iter.enumerate() {
        if let Some(separator) = optional_separator {
            // Remove the last separator at the separator has no attached comments
            if i == last_index
                && !(needs_last_separator
                    || separator.has_leading_comments()
                    || separator.has_trailing_comments())
            {
                // Transfer the separator trivia
                if let Some(new_node) = node.clone().append_trivia_pieces(chain_trivia_pieces(
                    separator.leading_trivia().pieces(),
                    separator.trailing_trivia().pieces(),
                )) {
                    *node = new_node;
                }
                *optional_separator = None;
            }
        } else if i != last_index || needs_last_separator {
            // The last node is moved and has no trailing separator.
            // Thus we build a new separator and remove its trailing trivia.
            *optional_separator = Some(match node.syntax().last_trailing_trivia() {
                // Transfer the trailing trivia to the separator
                Some(trivia) => make_separator()
                    .append_trivia_pieces(trim_trailing_trivia_pieces(trivia.pieces())),
                _ => make_separator(),
            });

            if let Some(new_node) = node.clone().with_trailing_trivia_pieces([]) {
                *node = new_node;
            }
        }
    }
}

/// Splits the list into two new lists according to a partitioning function.
///
/// Every item of `list` is passed to `partition` that decides if the item is
/// part of the left or the right returned list.
/// The `partition` function can change the passed item before returning it.
/// This allows supporting cases where the passed AST node must be modified.
///
/// This function returns `None` if it encounters a buggy item or
/// if `partition` returns `None` for at least one item.
///
/// The trailing separators are moved with their node.
pub fn split_separated_list<'a, L, List, Node>(
    list: &List,
    partition: impl Fn(Node) -> Option<either::Either<Node, Node>>,
) -> Option<(List, List)>
where
    L: Language + 'a,
    List: AstSeparatedList<Language = L, Node = Node> + AstNode<Language = L> + 'a,
    Node: AstNode<Language = L> + 'a,
{
    let mut left_items = Vec::with_capacity(list.len());
    let mut left_separators = Vec::with_capacity(list.len());
    let mut right_items = Vec::with_capacity(list.len());
    let mut right_separators = Vec::with_capacity(list.len());

    for AstSeparatedElement {
        node,
        trailing_separator,
    } in list.elements()
    {
        // Abort the split if a node is buggy or if `partition` returns `None`.
        let node = node.ok()?;
        let trailing_separator = trailing_separator.ok()?;
        let (items, separators, node) = match partition(node)? {
            either::Either::Left(node) => (&mut left_items, &mut left_separators, node),
            either::Either::Right(node) => (&mut right_items, &mut right_separators, node),
        };
        items.push(node);
        if let Some(trailing_separator) = trailing_separator {
            separators.push(trailing_separator);
        }
    }

    let mut left_items = left_items.into_iter();
    let mut left_separators = left_separators.into_iter();
    let left_list = List::unwrap_cast(SyntaxNode::new_detached(
        list.syntax().kind(),
        (0..left_items.len() + left_separators.len()).map(|index| {
            if index % 2 == 0 {
                Some(left_items.next()?.into_syntax().into())
            } else {
                Some(left_separators.next()?.into())
            }
        }),
    ));

    let mut right_items = right_items.into_iter();
    let mut right_separators = right_separators.into_iter();
    let right_list = List::unwrap_cast(SyntaxNode::new_detached(
        list.syntax().kind(),
        (0..right_items.len() + right_separators.len()).map(|index| {
            if index % 2 == 0 {
                Some(right_items.next()?.into_syntax().into())
            } else {
                Some(right_separators.next()?.into())
            }
        }),
    ));

    Some((left_list, right_list))
}

/// Counts lines in a syntax tree, used by `noExcessiveLinesPerFile`.
///
/// When `skip_blank_lines` is true, counts tokens with leading newlines (excluding blank lines).
/// When false, counts all newline trivia pieces in leading trivia.
/// EOF tokens and newlines inside comments or token text are excluded.
/// Returns total + 1 to account for the first line.
pub fn count_lines_in_file<L: Language>(
    node: &SyntaxNode<L>,
    is_eof_token: impl Fn(&SyntaxToken<L>) -> bool
```

### Core Architecture Module: `crates/biome_console/src/utils.rs`
```
use crate::fmt::{Display, Formatter};
use crate::{Markup, markup};
use std::io;

/// It displays a type that implements [std::fmt::Display]
pub struct DebugDisplay<T>(pub T);

impl<T> Display for DebugDisplay<T>
where
    T: std::fmt::Display,
{
    fn fmt(&self, f: &mut Formatter<'_>) -> io::Result<()> {
        write!(f, "{}", self.0)
    }
}

/// It displays a `Option<T>`, where `T` implements [std::fmt::Display]
pub struct DisplayOption<T>(pub Option<T>);

impl<T> Display for DisplayOption<T>
where
    T: std::fmt::Display,
{
    fn fmt(&self, fmt: &mut Formatter) -> io::Result<()> {
        use crate as biome_console;

        if let Some(value) = &self.0 {
            markup!({ DebugDisplay(value) }).fmt(fmt)?;
        } else {
            markup!(<Dim>"unset"</Dim>).fmt(fmt)?;
        }
        Ok(())
    }
}

/// A horizontal line with the given print width
pub struct HorizontalLine {
    width: usize,
}

impl HorizontalLine {
    pub fn new(width: usize) -> Self {
        Self { width }
    }
}

impl Display for HorizontalLine {
    fn fmt(&self, fmt: &mut Formatter) -> io::Result<()> {
        fmt.write_str(&"\u{2501}".repeat(self.width))
    }
}

// It prints `\n`
pub struct Softline;

pub const SOFT_LINE: Softline = Softline;

impl Display for Softline {
    fn fmt(&self, fmt: &mut Formatter) -> io::Result<()> {
        fmt.write_str("\n")
    }
}

// It prints `\n\n`
pub struct Hardline;

pub const HARD_LINE: Hardline = Hardline;

impl Display for Hardline {
    fn fmt(&self, fmt: &mut Formatter) -> io::Result<()> {
        fmt.write_str("\n\n")
    }
}

/// It prints N whitespaces, where N is the `width` provided by [Padding::new]
pub struct Padding {
    width: usize,
}

impl Padding {
    pub fn new(width: usize) -> Self {
        Self { width }
    }
}

impl Display for Padding {
    fn fmt(&self, fmt: &mut Formatter) -> io::Result<()> {
        for _ in 0..self.width {
            fmt.write_str(" ")?;
        }
        Ok(())
    }
}

/// It writes a pair of key-value, with the given padding
pub struct KeyValuePair<'a>(&'a str, Markup<'a>, usize);

impl<'a> KeyValuePair<'a> {
    pub fn new(key: &'a str, value: Markup<'a>) -> Self {
        Self(key, value, 30usize)
    }

    pub fn with_padding(mut self, padding: usize) -> Self {
        self.2 = padding;
        self
    }
}

impl Display for KeyValuePair<'_> {
    fn fmt(&self, fmt: &mut Formatter) -> io::Result<()> {
        let KeyValuePair(key, value, padding) = self;
        write!(fmt, "  {key}:")?;

        let padding_width = padding.saturating_sub(key.len() + 1);

        for _ in 0..padding_width {
            fmt.write_str(" ")?;
        }

        value.fmt(fmt)?;

        fmt.write_str("\n")
    }
}

```

### Core Architecture Module: `crates/biome_css_analyze/src/utils.rs`
```
use biome_css_syntax::keywords::{
    A_NPLUS_BNOTATION_PSEUDO_CLASSES, A_NPLUS_BOF_SNOTATION_PSEUDO_CLASSES,
    AT_RULE_PAGE_PSEUDO_CLASSES, CSS_MODULE_PSEUDO_CLASSES, HTML_TAGS, KNOWN_CHROME_PROPERTIES,
    KNOWN_EDGE_PROPERTIES, KNOWN_EXPLORER_PROPERTIES, KNOWN_FIREFOX_PROPERTIES, KNOWN_PROPERTIES,
    KNOWN_SAFARI_PROPERTIES, KNOWN_SAMSUNG_INTERNET_PROPERTIES, KNOWN_US_BROWSER_PROPERTIES,
    LEVEL_ONE_AND_TWO_PSEUDO_ELEMENTS, LINGUISTIC_PSEUDO_CLASSES,
    LOGICAL_COMBINATIONS_PSEUDO_CLASSES, LONGHAND_SUB_PROPERTIES_OF_SHORTHAND_PROPERTIES,
    MATH_ML_TAGS, MEDIA_FEATURE_NAMES, OTHER_PSEUDO_CLASSES, OTHER_PSEUDO_ELEMENTS,
    RESET_TO_INITIAL_PROPERTIES_BY_BORDER, RESET_TO_INITIAL_PROPERTIES_BY_FONT,
    RESOURCE_STATE_PSEUDO_CLASSES, SHADOW_TREE_PSEUDO_ELEMENTS, SHORTHAND_PROPERTIES, SVG_TAGS,
    VENDOR_PREFIXES, VENDOR_SPECIFIC_PSEUDO_ELEMENTS,
};
use biome_css_syntax::{
    CssDeclarationOrRuleList, CssDeclarationWithSemicolon, CssFunction, CssSyntaxKind,
    CssSyntaxNode, CssSyntaxToken, ScssFunctionAtRule, ScssNestingDeclaration,
};
use biome_rowan::{AstNode, declare_node_union};
use biome_string_case::{StrLikeExtension, StrOnlyExtension};
use std::cmp::Ordering;
use std::iter::successors;

pub fn is_css_variable(value: &str) -> bool {
    value.to_ascii_lowercase_cow().starts_with("var(")
}

/// Check if the value is a double-dashed custom function.
pub fn is_custom_function(value: &str) -> bool {
    value.starts_with("--")
}

// Returns the vendor prefix extracted from an input string.
pub fn vender_prefix(prop: &str) -> &'static str {
    for prefix in VENDOR_PREFIXES.iter() {
        if prop.starts_with(prefix) {
            return prefix;
        }
    }
    ""
}

/// Returns `prop` without its vendor prefix, matching the prefix case-insensitively for ASCII
/// letters.
pub fn strip_vendor_prefix_ignore_ascii_case(prop: &str) -> &str {
    VENDOR_PREFIXES
        .iter()
        .find_map(|prefix| {
            let head = prop.get(..prefix.len())?;
            head.eq_ignore_ascii_case(prefix)
                .then(|| &prop[prefix.len()..])
        })
        .unwrap_or(prop)
}

pub fn is_pseudo_elements(prop: &str) -> bool {
    LEVEL_ONE_AND_TWO_PSEUDO_ELEMENTS
        .binary_search(&prop)
        .is_ok()
        || VENDOR_SPECIFIC_PSEUDO_ELEMENTS.binary_search(&prop).is_ok()
        || SHADOW_TREE_PSEUDO_ELEMENTS.binary_search(&prop).is_ok()
        || OTHER_PSEUDO_ELEMENTS.binary_search(&prop).is_ok()
}

/// Check if the input string is custom selector
/// See https://drafts.csswg.org/css-extensions/#custom-selectors for more details
pub fn is_custom_selector(prop: &str) -> bool {
    prop.starts_with("--")
}

pub fn is_page_pseudo_class(prop: &str) -> bool {
    AT_RULE_PAGE_PSEUDO_CLASSES.binary_search(&prop).is_ok()
}

pub fn is_known_pseudo_class(prop: &str) -> bool {
    LEVEL_ONE_AND_TWO_PSEUDO_ELEMENTS
        .binary_search(&prop)
        .is_ok()
        || A_NPLUS_BNOTATION_PSEUDO_CLASSES
            .binary_search(&prop)
            .is_ok()
        || A_NPLUS_BOF_SNOTATION_PSEUDO_CLASSES
            .binary_search(&prop)
            .is_ok()
        || LINGUISTIC_PSEUDO_CLASSES.binary_search(&prop).is_ok()
        || LOGICAL_COMBINATIONS_PSEUDO_CLASSES
            .binary_search(&prop)
            .is_ok()
        || RESOURCE_STATE_PSEUDO_CLASSES.binary_search(&prop).is_ok()
        || OTHER_PSEUDO_CLASSES.binary_search(&prop).is_ok()
}

pub fn is_known_properties(prop: &str) -> bool {
    KNOWN_PROPERTIES.binary_search(&prop).is_ok()
        || KNOWN_CHROME_PROPERTIES.binary_search(&prop).is_ok()
        || KNOWN_EDGE_PROPERTIES.binary_search(&prop).is_ok()
        || KNOWN_EXPLORER_PROPERTIES.binary_search(&prop).is_ok()
        || KNOWN_FIREFOX_PROPERTIES.binary_search(&prop).is_ok()
        || KNOWN_SAFARI_PROPERTIES.binary_search(&prop).is_ok()
        || KNOWN_SAMSUNG_INTERNET_PROPERTIES
            .binary_search(&prop)
            .is_ok()
        || KNOWN_US_BROWSER_PROPERTIES.binary_search(&prop).is_ok()
}

pub fn vendor_prefixed(props: &str) -> bool {
    props.starts_with("-webkit-")
        || props.starts_with("-moz-")
        || props.starts_with("-ms-")
        || props.starts_with("-o-")
}

/// Check if the input string is a media feature name.
pub fn is_media_feature_name(prop: &str) -> bool {
    if MEDIA_FEATURE_NAMES
        .binary_search_by(|item| item.cmp_ignore_ascii_case(prop))
        .is_ok()
    {
        return true;
    }
    let has_vendor_prefix = strip_vendor_prefix_ignore_ascii_case(prop).len() != prop.len();
    has_vendor_prefix
        && MEDIA_FEATURE_NAMES.iter().any(|feature_name| {
            prop.len() >= feature_name.len()
                && prop.as_bytes()[prop.len() - feature_name.len()..]
                    .eq_ignore_ascii_case(feature_name.as_bytes())
        })
}

pub fn get_longhand_sub_properties(shorthand_property: &str) -> &'static [&'static str] {
    if let Ok(index) = SHORTHAND_PROPERTIES.binary_search(&shorthand_property) {
        return LONGHAND_SUB_PROPERTIES_OF_SHORTHAND_PROPERTIES[index];
    }

    &[]
}

pub fn get_reset_to_initial_properties(shorthand_property: &str) -> &'static [&'static str] {
    match shorthand_property {
        "border" => &RESET_TO_INITIAL_PROPERTIES_BY_BORDER,
        "font" => &RESET_TO_INITIAL_PROPERTIES_BY_FONT,
        _ => &[],
    }
}

fn is_custom_element(prop: &str) -> bool {
    prop.contains('-') && prop.eq(prop.to_lowercase_cow().as_ref())
}

/// Check if the input string is a known type selector.
pub fn is_known_type_selector(prop: &str) -> bool {
    HTML_TAGS
        .binary_search_by(|item| item.cmp_ignore_ascii_case(prop))
        .is_ok()
        || SVG_TAGS.binary_search(&prop).is_ok()
        || MATH_ML_TAGS
            .binary_search_by(|item| item.cmp_ignore_ascii_case(prop))
            .is_ok()
        || is_custom_element(prop)
}

/// Check if the input string is a CSS module pseudo-class.
///
/// CSS modules support special pseudo-classes like `:global` and `:local` for
/// scoping control.
/// These are only valid when CSS modules are enabled.
///
/// See https://github.com/css-modules/css-modules for more details.
pub fn is_css_module_pseudo_class(prop: &str) -> bool {
    CSS_MODULE_PSEUDO_CLASSES.binary_search(&prop).is_ok()
}

declare_node_union! {
    /// A statement that sets a property: either a declaration, such as
    /// `transition: all 1s;`, or an SCSS group of nested properties, such as
    /// `transition: { duration: 1s; }`.
    ///
    /// Declarations in a condition, such as `@supports (transition: all 1s)`,
    /// aren't statements. They only test for browser support.
    pub AnyPropertyStatement = CssDeclarationWithSemicolon | ScssNestingDeclaration
}

impl AnyPropertyStatement {
    /// Returns the token of the property name, or `None` if the name isn't a
    /// plain identifier.
    pub fn name(&self) -> Option<CssSyntaxToken> {
        let name = match self {
            Self::CssDeclarationWithSemicolon(statement) => statement
                .declaration()
                .ok()?
                .property()
                .ok()?
                .as_css_generic_property()?
                .name(),
            Self::ScssNestingDeclaration(group) => group.name(),
        };
        name.ok()?.declaration().ok()
    }

    /// Returns the SCSS group of nested properties whose block contains this
    /// statement.
    ///
    /// Sass emits the properties in an `@if`, `@else`, `@each`, `@for`,
    /// `@while`, or `@include` block as part of the group around it, so those
    /// blocks are looked through. Returns `None` if the statement isn't in a
    /// group, or if a nested rule or any other at-rule, such as `@media`, is
    /// between them.
    pub fn group(&self) -> Option<Self> {
        Self::from_contained_list(&CssDeclarationOrRuleList::cast(self.syntax().parent()?)?)
    }

    /// Returns the SCSS group of nested properties whose block contains
    /// `list`, looking through the same blocks as [Self::group].
    pub fn from_contained_list(list: &CssDeclarationOrRuleList) -> Option<Self> {
        list.syntax()
            .ancestors()
            .find(|ancestor| {
                !matches!(
                    ancestor.kind(),
                    CssSyntaxKind::CSS_DECLARATION_OR_RULE_LIST
                        | CssSyntaxKind::CSS_DECLARATION_OR_RULE_BLOCK
                        | CssSyntaxKind::CSS_AT_RULE
                        | CssSyntaxKind::SCSS_IF_AT_RULE
                        | CssSyntaxKind::SCSS_ELSE_CLAUSE
                        | CssSyntaxKind::SCSS_EACH_AT_RULE
                        | CssSyntaxKind::SCSS_FOR_AT_RULE
                        | CssSyntaxKind::SCSS_WHILE_AT_RULE
                        | CssSyntaxKind::SCSS_INCLUDE_AT_RULE
                )
            })
            .and_then(ScssNestingDeclaration::cast)
            .map(Self::from)
    }
}

/// Whether the value of `declaration` calls Tailwind's `--value()` or `--modifier()`.
///
/// In a `@utility`, Tailwind leaves out a declaration whose `--value()` or `--modifier()` doesn't
/// resolve, so repeating a property with these calls is how a utility lists fallbacks.
pub fn is_tailwind_utility_fallback(declaration: &CssDeclarationWithSemicolon) -> bool {
    calls_tailwind_value_fn(declaration.syntax())
}

/// Whether `node` contains a call to Tailwind's `--value()` or `--modifier()`.
pub fn calls_tailwind_value_fn(node: &CssSyntaxNode) -> bool {
    node.descendants()
        .filter_map(CssFunction::cast)
        .filter_map(|function| {
            function
                .name()
                .ok()?
                .as_css_identifier()?
                .value_token()
                .ok()
        })
        .any(|name| matches!(name.text_trimmed(), "--value" | "--modifier"))
}

/// Returns the name Sass emits for the property `name` nested in `group`.
///
/// Sass joins the name of a nested property to the names of the groups
//
```

### Core Architecture Module: `crates/biome_css_formatter/src/css/any/container_scroll_state_and_combinable_query.rs`
```
//! This is a generated file. Don't modify it by hand! Run 'cargo codegen formatter' to re-generate the file.

use crate::prelude::*;
use biome_css_syntax::AnyCssContainerScrollStateAndCombinableQuery;
#[derive(Debug, Clone, Default)]
pub(crate) struct FormatAnyCssContainerScrollStateAndCombinableQuery;
impl FormatRule<AnyCssContainerScrollStateAndCombinableQuery>
    for FormatAnyCssContainerScrollStateAndCombinableQuery
{
    type Context = CssFormatContext;
    fn fmt(
        &self,
        node: &AnyCssContainerScrollStateAndCombinableQuery,
        f: &mut CssFormatter,
    ) -> FormatResult<()> {
        match node {
            AnyCssContainerScrollStateAndCombinableQuery::CssContainerScrollStateAndQuery(node) => {
                node.format().fmt(f)
            }
            AnyCssContainerScrollStateAndCombinableQuery::CssContainerScrollStateInParens(node) => {
                node.format().fmt(f)
            }
        }
    }
}

```

### Core Architecture Module: `crates/biome_css_formatter/src/css/any/container_scroll_state_in_parens.rs`
```
//! This is a generated file. Don't modify it by hand! Run 'cargo codegen formatter' to re-generate the file.

use crate::prelude::*;
use biome_css_syntax::AnyCssContainerScrollStateInParens;
#[derive(Debug, Clone, Default)]
pub(crate) struct FormatAnyCssContainerScrollStateInParens;
impl FormatRule<AnyCssContainerScrollStateInParens> for FormatAnyCssContainerScrollStateInParens {
    type Context = CssFormatContext;
    fn fmt(
        &self,
        node: &AnyCssContainerScrollStateInParens,
        f: &mut CssFormatter,
    ) -> FormatResult<()> {
        match node {
            AnyCssContainerScrollStateInParens::AnyCssContainerScrollStateQuery(node) => {
                node.format().fmt(f)
            }
            AnyCssContainerScrollStateInParens::AnyCssValue(node) => node.format().fmt(f),
        }
    }
}

```

### Core Architecture Module: `crates/biome_css_formatter/src/css/any/container_scroll_state_or_combinable_query.rs`
```
//! This is a generated file. Don't modify it by hand! Run 'cargo codegen formatter' to re-generate the file.

use crate::prelude::*;
use biome_css_syntax::AnyCssContainerScrollStateOrCombinableQuery;
#[derive(Debug, Clone, Default)]
pub(crate) struct FormatAnyCssContainerScrollStateOrCombinableQuery;
impl FormatRule<AnyCssContainerScrollStateOrCombinableQuery>
    for FormatAnyCssContainerScrollStateOrCombinableQuery
{
    type Context = CssFormatContext;
    fn fmt(
        &self,
        node: &AnyCssContainerScrollStateOrCombinableQuery,
        f: &mut CssFormatter,
    ) -> FormatResult<()> {
        match node {
            AnyCssContainerScrollStateOrCombinableQuery::CssContainerScrollStateInParens(node) => {
                node.format().fmt(f)
            }
            AnyCssContainerScrollStateOrCombinableQuery::CssContainerScrollStateOrQuery(node) => {
                node.format().fmt(f)
            }
        }
    }
}

```

### Core Architecture Module: `crates/biome_css_formatter/src/css/any/container_scroll_state_query.rs`
```
//! This is a generated file. Don't modify it by hand! Run 'cargo codegen formatter' to re-generate the file.

use crate::prelude::*;
use biome_css_syntax::AnyCssContainerScrollStateQuery;
#[derive(Debug, Clone, Default)]
pub(crate) struct FormatAnyCssContainerScrollStateQuery;
impl FormatRule<AnyCssContainerScrollStateQuery> for FormatAnyCssContainerScrollStateQuery {
    type Context = CssFormatContext;
    fn fmt(
        &self,
        node: &AnyCssContainerScrollStateQuery,
        f: &mut CssFormatter,
    ) -> FormatResult<()> {
        match node {
            AnyCssContainerScrollStateQuery::AnyCssQueryFeature(node) => node.format().fmt(f),
            AnyCssContainerScrollStateQuery::CssContainerScrollStateAndQuery(node) => {
                node.format().fmt(f)
            }
            AnyCssContainerScrollStateQuery::CssContainerScrollStateInParens(node) => {
                node.format().fmt(f)
            }
            AnyCssContainerScrollStateQuery::CssContainerScrollStateNotQuery(node) => {
                node.format().fmt(f)
            }
            AnyCssContainerScrollStateQuery::CssContainerScrollStateOrQuery(node) => {
                node.format().fmt(f)
            }
        }
    }
}

```

### Core Architecture Module: `crates/biome_css_formatter/src/css/any/declaration_or_statement_block.rs`
```
//! This is a generated file. Don't modify it by hand! Run 'cargo codegen formatter' to re-generate the file.

use crate::prelude::*;
use biome_css_syntax::AnyCssDeclarationOrStatementBlock;
#[derive(Debug, Clone, Default)]
pub(crate) struct FormatAnyCssDeclarationOrStatementBlock;
impl FormatRule<AnyCssDeclarationOrStatementBlock> for FormatAnyCssDeclarationOrStatementBlock {
    type Context = CssFormatContext;
    fn fmt(
        &self,
        node: &AnyCssDeclarationOrStatementBlock,
        f: &mut CssFormatter,
    ) -> FormatResult<()> {
        match node {
            AnyCssDeclarationOrStatementBlock::CssBogusBlock(node) => node.format().fmt(f),
            AnyCssDeclarationOrStatementBlock::CssDeclarationBlock(node) => node.format().fmt(f),
            AnyCssDeclarationOrStatementBlock::CssDeclarationOrAtRuleBlock(node) => {
                node.format().fmt(f)
            }
        }
    }
}

```

### Core Architecture Module: `crates/biome_css_formatter/src/css/auxiliary/container_scroll_state_and_query.rs`
```
use crate::prelude::*;
use biome_css_syntax::{CssContainerScrollStateAndQuery, CssContainerScrollStateAndQueryFields};
use biome_formatter::write;
#[derive(Debug, Clone, Default)]
pub(crate) struct FormatCssContainerScrollStateAndQuery;
impl FormatNodeRule<CssContainerScrollStateAndQuery> for FormatCssContainerScrollStateAndQuery {
    fn fmt_fields(
        &self,
        node: &CssContainerScrollStateAndQuery,
        f: &mut CssFormatter,
    ) -> FormatResult<()> {
        let CssContainerScrollStateAndQueryFields {
            left,
            and_token,
            right,
        } = node.as_fields();

        write!(
            f,
            [
                left.format(),
                space(),
                and_token.format()?.with_text_case(CssCase::Preserve),
                space(),
                right.format()
            ]
        )
    }
}

```

### Core Architecture Module: `crates/biome_css_formatter/src/css/auxiliary/container_scroll_state_in_parens.rs`
```
use crate::prelude::*;
use biome_css_syntax::{CssContainerScrollStateInParens, CssContainerScrollStateInParensFields};
use biome_formatter::{format_args, write};
#[derive(Debug, Clone, Default)]
pub(crate) struct FormatCssContainerScrollStateInParens;
impl FormatNodeRule<CssContainerScrollStateInParens> for FormatCssContainerScrollStateInParens {
    fn fmt_fields(
        &self,
        node: &CssContainerScrollStateInParens,
        f: &mut CssFormatter,
    ) -> FormatResult<()> {
        let CssContainerScrollStateInParensFields {
            l_paren_token,
            query,
            r_paren_token,
        } = node.as_fields();

        write!(
            f,
            [group(&format_args![
                l_paren_token.format(),
                &soft_block_indent(&query.format()),
                r_paren_token.format()
            ])]
        )
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #13888** (2026-12-27): **editorconfig::convert_glob overflows isize on {start..isize::MAX}**
  *Symptoms*: ### Summary In `crates/biome_glob/src/editorconfig.rs:321-334` (at `9d40061188820ff128565f6cddddd88249a17b51`), `convert_glob` constructs `range: start..(end + 1)` using unchecked addition on `isize`. For `{0..9223372036854775807}` (`isize::MAX`), `end + 1` panics with integer overflow in debug builds (and wraps to `isize::MIN`, producing an empty range, in release builds). Using `RangeInclusive<isize>` (`start..=end`) avoids the overflow entirely.  ### Affected Code `crates/biome_glob/src/editorconfig.rs:331-334`: ```rust changes.push(StrOp::ConvertNumericRange {     indexes: (alternation_start + 1)..(i),     range: start..(end + 1), }); ```  ### Reproduction Command: `rustc +1.88.0-x86_64-pc-windows-msvc biome_repro.rs -o biome_repro.exe && ./biome_repro.exe`  Actual output: ```text thread 'main' panicked at biome_repro.rs:7:25: attempt to add with overflow ```  ### Suggested Fix Change `StrOp::ConvertNumericRange::range` from `std::ops::Range<isize>` to `std::ops::RangeInclusive<isize>` (`start..=end`) so `isize::MAX` does not overflow. 

- **Issue #13872** (2026-12-27): **fix(type_info): keep getter signature function types non-optional**
  *Symptoms*: ## Summary  Fixes #13706.  Biome was missing unawaited promises behind getter signatures because it was treating them as optional. Have removed the optional wrapper on one line in local_inference.rs. Have added tests and a patch changeset.  AI disclosure: Used an AI to locate the bug, write the tests and changes.   I ran checks locally myself and reviewed the diff before opening.  ## Test Plan - cargo test -p biome_js_analyze --test spec_tests no_floating_promises (98 passed) - cargo test -p biome_js_type_info (139 passed)  - cargo fmt -p biome_js_type_info -- --check - cargo clippy -p biome_js_type_info --lib --no-deps -- -D warnings  ## Docs No doc changes needed, patch changeset added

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

### Incident Patch 1: `5eebad47` (2026-12-25)
**Commit Message**: fix(migrate): don't accept extends entries with quotes, and add security policy (#13857)

**File**: `.changeset/quoted-migrate-specifiers.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@biomejs/biome": patch
+---
+
+Fixed `biome migrate eslint` and `biome migrate stylelint` failing to load `extends` entries that contain a single quote. Biome now passes these entries to Node.js as data instead of evaluating them as JavaScript.
```

**File**: `SECURITY.md` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+# Security Policy
+
+## Supported versions
+
+Security fixes are released in the latest stable version of `@biomejs/biome`. Check that you can reproduce the issue with that version before you report it.
+
+## Reporting a vulnerability
+
+Report vulnerabilities privately through [GitHub Security Advisories](https://github.com/biomejs/biome/security/advisories/new). Don't open a public issue, discussion, or pull request for them.
+
+**Reports must come from real-world cases.** Show how the problem affects someone in realistic use of Biome. We don't accept reports that are based only on analysis of the codebase.
+
+Include:
+
+- the output of `biome rage`, after you check it for information that you don't want to share;
+- the smallest configuration, source files, and command that reproduce the issue;
+- who the attacker is, what they control, and what they gain that they couldn't already do.
+
+If you used AI assistance, say so, and reproduce the issue yourself before you submit it.
+
+Biome is maintained by volunteers, so we can't commit to a response time.
+
+## Threat model
+
+Biome is a developer tool that runs with the permissions of the user who invokes it. **Biome trusts the project it runs on, including its configuration files, plugins, and dependencies.** If you don't trust a project, run Biome on it in a sandbox, without access to secrets.
+
+Biome may use Node.js for limited code execution, such as `biome migrate`.
+
+## Out of scope
+
+We don't treat the following as vulnerabilities:
+
+- Code execution, file reads, or file writes that require control over the project's configuration, plugins, dependencies, or symbolic links.
+- Crashes, hangs, or excessive memory use caused by a source file or configuration file.
+- Lint rules that miss a problem, including rules in the `security` group. Lint rules help find mistakes, and they aren't a security boundary.
+- Antivirus detections without evidence that a published artifact was tampered with.
+
+If you think that one of these is a bug, report it in a [public issue](https://github.com/biomejs/biome/issues/new/choose).
+
+## In scope
+
+Examples of reports that we want to receive privately:
+
+- A compromised release artifact, npm package, or crate published by Biome.
+- A weakness in this repository's GitHub Actions workflows that exposes secrets or write access to untrusted contributors.
+- A way for someone who doesn't control the project, such as a remote website, to execute code or access files through Biome.
```

**File**: `crates/biome_cli/src/execute/migrate/node.rs` (modified, +8/-5)
```diff
@@ -8,12 +8,15 @@ use crate::{CliDiagnostic, diagnostics::MigrationDiagnostic};
 /// A default export that is a promise, or any object with a `then` method, is awaited.
 /// Cyclic references are replaced with `null`.
 pub(crate) fn load_config(specifier: &str) -> Result<Resolution, CliDiagnostic> {
+    // The scripts read `specifier` from `process.argv` because interpolating it
+    // would let a quote in the specifier end the string literal.
     let content_output = Command::new("node")
         .env("NODE_NO_WARNINGS", "1")
         .arg("--eval")
         .arg(format!(
-            "{STRINGIFY_FUNCTION} import('{specifier}').then((c) => c.default).then((c) => console.log(stringify(c)))"
+            "{STRINGIFY_FUNCTION} import(process.argv[1]).then((c) => c.default).then((c) => console.log(stringify(c)))"
         ))
+        .args(["--", specifier])
         .output();
     match content_output {
         Err(_) => {
@@ -25,9 +28,8 @@ pub(crate) fn load_config(specifier: &str) -> Result<Resolution, CliDiagnostic>
             let path_output = Command::new("node")
                 .env("NODE_NO_WARNINGS", "1")
                 .arg("--print")
-                .arg(format!(
-                    "require.resolve('{specifier}')"
-                ))
+                .arg("require.resolve(process.argv[1])")
+                .args(["--", specifier])
                 .output();
             let resolved_path = path_output.ok().map_or(String::new(), |path_output| String::from_utf8_lossy(&path_output.stdout).trim().to_string());
             if !output.stderr.is_empty() {
@@ -36,8 +38,9 @@ pub(crate) fn load_config(specifier: &str) -> Result<Resolution, CliDiagnostic>
                     .env("NODE_NO_WARNINGS", "1")
                     .arg("--eval")
                     .arg(format!(
-                        "{STRINGIFY_FUNCTION} {PROMISED_DEFAULT_FUNCTION} Promise.resolve(promisedDefault(require('{specifier}'))).then((c) => console.log(stringify(c)))"
+                        "{STRINGIFY_FUNCTION} {PROMISED_DEFAULT_FUNCTION} Promise.resolve(promisedDefault(require(process.argv[1]))).then((c) => console.log(stringify(c)))"
                     ))
+                    .args(["--", specifier])
                     .output();
                 if let Ok(output2) = output2
                     && output2.stderr.is_empty() {
```

---

### Incident Patch 2: `9d400611` (2026-12-27)
**Commit Message**: fix(daemon): start a single server on Windows (#13871)

**File**: `.changeset/cold-impalas-behave.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@biomejs/biome": patch
+---
+
+Fixed an issue on Windows where Biome started several `biome.exe` server processes when the first one was slow to start. Biome now starts one and waits for it.
```

**File**: `crates/biome_cli/Cargo.toml` (modified, +1/-0)
```diff
@@ -119,6 +119,7 @@ tokio = { workspace = true, features = ["process"] }
 # Not used directly; pins the allocator version pulled in by mimalloc.
 libmimalloc-sys = { workspace = true }
 mimalloc        = { workspace = true }
+tokio           = { workspace = true, features = ["process"] }
 
 [lints]
 workspace = true
```

**File**: `crates/biome_cli/src/service/windows.rs` (modified, +32/-20)
```diff
@@ -8,16 +8,15 @@ use std::{
     fs::read_dir,
     io::{self, ErrorKind},
     mem::swap,
-    os::windows::process::CommandExt,
     pin::Pin,
-    process::Command,
     sync::Arc,
     task::{Context, Poll},
     time::Duration,
 };
 use tokio::{
     io::{AsyncRead, AsyncWrite, ReadBuf},
     net::windows::named_pipe::{ClientOptions, NamedPipeClient, NamedPipeServer, ServerOptions},
+    process::{Child, Command},
     time,
 };
 use tracing::Instrument;
@@ -72,7 +71,7 @@ fn spawn_daemon(
     stop_on_disconnect: bool,
     watcher_options: WatcherOptions,
     log_options: LogOptions,
-) -> io::Result<()> {
+) -> io::Result<Child> {
     let binary = env::current_exe()?;
 
     let mut cmd = Command::new(binary);
@@ -97,9 +96,7 @@ fn spawn_daemon(
 
     cmd.creation_flags(CREATE_NEW_PROCESS_GROUP);
 
-    cmd.spawn()?;
-
-    Ok(())
+    cmd.spawn()
 }
 
 /// Open a connection to the daemon server process, returning [None] if the
@@ -191,25 +188,40 @@ pub(crate) async fn ensure_daemon(
     watcher_options: WatcherOptions,
     log_options: LogOptions,
 ) -> io::Result<bool> {
-    let mut did_spawn = false;
+    let mut current_child: Option<Child> = None;
 
     loop {
-        match open_socket().await {
-            Ok(Some(_)) => break,
-            Ok(None) => {
-                spawn_daemon(
-                    stop_on_disconnect,
-                    watcher_options.clone(),
-                    log_options.clone(),
-                )?;
-                did_spawn = true;
-                time::sleep(Duration::from_millis(50)).await;
+        if open_socket().await?.is_some() {
+            return Ok(current_child.is_some());
+        }
+
+        // Start a single server, then wait for its pipe. Starting can take
+        // longer than one round of this loop.
+        let Some(child) = &mut current_child else {
+            current_child = Some(spawn_daemon(
+                stop_on_disconnect,
+                watcher_options.clone(),
+                log_options.clone(),
+            )?);
+            continue;
+        };
+
+        tokio::select! {
+            status = child.wait() => {
+                let status = status?;
+                // Our server exits when one started by another client got the
+                // pipe first. That one is as good as ours.
+                if open_socket().await?.is_some() {
+                    return Ok(true);
+                }
+                return Err(io::Error::new(
+                    ErrorKind::ConnectionReset,
+                    format!("the server process exited before the connection could be established ({status})"),
+                ));
             }
-            Err(err) => return Err(err),
+            () = time::sleep(Duration::from_millis(50)) => {}
         }
     }
-
-    Ok(did_spawn)
 }
 
 /// Ensure the server daemon is running and ready to receive connections and
```

---

### Incident Patch 3: `f809dd68` (2026-12-27)
**Commit Message**: fix(lint/js): preserve class separators in useTailwindSortedClasses concatenations (#13758)

**File**: `.changeset/fruity-steaks-call.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@biomejs/biome": patch
+---
+
+Fixed [#13751](https://github.com/biomejs/biome/issues/13751) where the [`useTailwindSortedClasses`](https://biomejs.dev/linter/rules/use-tailwind-sorted-classes/) fix removed spaces between class names in strings joined with `+`. For example, it now sorts `"px-2 p-4 " + className` to `"p-4 px-2 " + className`.
```

**File**: `crates/biome_js_analyze/src/lint/nursery/use_tailwind_sorted_classes/sort.rs` (modified, +23/-22)
```diff
@@ -5,7 +5,7 @@ use biome_tailwind_logic::tailwind_v4::TailwindDesignSystem;
 use biome_tailwind_logic::use_tailwind_sorted_classes::sort_class_list;
 use biome_tailwind_parser::parse_tailwind_with_options;
 
-use crate::tailwind::AnyTailwindClassString;
+use crate::tailwind::{AnyTailwindClassString, concatenated_edges};
 
 /// Sorts the classes of the queried class string. Returns `None` when the
 /// classes can't be parsed.
@@ -15,14 +15,14 @@ pub(crate) fn sort_classes(
     template_literal_space_context: Option<&TemplateLiteralSpaceContext>,
     design: &TailwindDesignSystem,
 ) -> Option<String> {
-    let (ignore_prefix, ignore_postfix) =
-        template_literal_space_context.map_or((false, false), |ctx| ctx.get_ignore_flags());
+    let template = template_literal_space_context.copied().unwrap_or_default();
+    let (ignore_prefix, ignore_postfix) = template.get_ignore_flags();
 
     let mut result = if ignore_prefix || ignore_postfix {
         // A class glued to an interpolation can be a fragment, such as `bg-` in
         // `` `bg-${color}` ``, so it stays in place and only the classes between
         // the glued ones are parsed and sorted.
-        let mut classes = class_name.split_whitespace();
+        let mut classes = class_name.split_ascii_whitespace();
         let prefix = if ignore_prefix { classes.next() } else { None };
         let postfix = if ignore_postfix {
             classes.next_back()
@@ -52,26 +52,36 @@ pub(crate) fn sort_classes(
         sort_class_list(&query.tailwind_root(), design)
     };
 
-    // Edge space handling for template literals only
-    if let Some(ctx) = template_literal_space_context {
-        if ctx.keep_leading() {
+    // A space next to another operand or interpolation can separate two classes.
+    let (leading_space, trailing_space) = edge_whitespace(class_name);
+    if !result.is_empty() && (leading_space || trailing_space) {
+        let (leading, trailing) = concatenated_edges(query.node());
+        if leading_space && (leading || template.prefix_is_var) {
             result.insert(0, ' ');
         }
-        if ctx.keep_trailing() {
+        if trailing_space && (trailing || template.postfix_is_var) {
             result.push(' ');
         }
     }
 
     Some(result)
 }
 
+fn edge_whitespace(value: &str) -> (bool, bool) {
+    let bytes = value.as_bytes();
+    (
+        bytes.first().is_some_and(u8::is_ascii_whitespace),
+        bytes.last().is_some_and(u8::is_ascii_whitespace),
+    )
+}
+
 // Get the range of the class name to be sorted.
 pub fn get_sort_class_name_range(
     class_name: &TokenText,
     range: &TextRange,
     template_literal_space_context: &Option<TemplateLiteralSpaceContext>,
 ) -> Option<TextRange> {
-    let mut class_iter = class_name.split_whitespace();
+    let mut class_iter = class_name.split_ascii_whitespace();
     let first_class_len = class_iter.next().map_or(0, |s| s.len()) as u32;
     let last_class_len = class_iter.next_back().map_or(0, |s| s.len()) as u32;
 
@@ -103,7 +113,7 @@ impl TemplateLiteralSpaceContext {
     pub(crate) fn from_chunk(chunk: &JsTemplateChunkElement) -> Option<Self> {
         let token = chunk.template_chunk_token().ok()?;
         let value = token.text_trimmed();
-        if value.trim().is_empty() {
+        if value.trim_ascii().is_empty() {
             return None;
         }
 
@@ -115,11 +125,12 @@ impl TemplateLiteralSpaceContext {
             .next_sibling()
             .is_some_and(|s| JsTemplateElement::can_cast(s.kind()));
 
+        let (leading_space, trailing_space) = edge_whitespace(value);
         Some(Self {
             prefix_is_var,
             postfix_is_var,
-            leading_space: value.starts_with(' '),
-            trailing_space: value.ends_with(' '),
+            leading_space,
+            trailing_space,
         })
     }
 
@@ -133,16 +144,6 @@ impl TemplateLiteralSpaceContext {
     pub(crate) fn ignore_postfix(&self) -> bool {
         self.postfix_is_var && !self.trailing_space
     }
-    /// Preserve leading space to maintain variable boundary: `${var} p-2 m-4`
-    #[inline]
-    pub(crate) fn keep_leading(&self) -> bool {
-        self.prefix_is_var && self.leading_space
-    }
-    /// Preserve trailing space to maintain variable boundary: `p-2 m-4 ${var}`
-    #[inline]
-    pub(crate) fn keep_trailing(&self) -> bool {
-        self.postfix_is_var && self.trailing_space
-    }
 
     /// Returns (ignore_prefix, ignore_postfix) for sorting
     #[inline]
```

**File**: `crates/biome_js_analyze/src/tailwind.rs` (modified, +11/-4)
```diff
@@ -5,9 +5,11 @@ use biome_js_factory::make::{
     js_string_literal_single_quotes, js_template_chunk, js_template_chunk_element, jsx_string,
 };
 use biome_js_syntax::{
-    JsBinaryExpression, JsConditionalExpression, JsLanguage, JsLogicalExpression,
-    JsParenthesizedExpression, JsSyntaxKind, JsTemplateElement, JsTemplateElementList,
+    JsAssignmentExpression, JsAssignmentOperator, JsAwaitExpression, JsBinaryExpression,
+    JsConditionalExpression, JsLanguage, JsLogicalExpression, JsParenthesizedExpression,
+    JsSequenceExpression, JsSyntaxKind, JsTemplateElement, JsTemplateElementList,
     JsTemplateExpression, TsAsExpression, TsNonNullAssertionExpression, TsSatisfiesExpression,
+    TsTypeAssertionExpression,
 };
 use biome_rowan::{AstNode, BatchMutation, SyntaxKindSet, TextRange, TextSize};
 
@@ -73,7 +75,7 @@ pub(crate) fn apply_fixed_class_string(
 }
 
 /// Returns whether the start and the end of `node` touch other text of the
-/// same class string: another operand of a `+` expression, or the chunks around
+/// same class string through `+`, `+=`, or the chunks around
 /// a template substitution. Both do for `"b"` in `a + "b" + c`.
 pub(crate) fn concatenated_edges(node: &AnyTailwindClassString) -> (bool, bool) {
     let mut leading = false;
@@ -86,6 +88,8 @@ pub(crate) fn concatenated_edges(node: &AnyTailwindClassString) -> (bool, bool)
             } else {
                 leading = true;
             }
+        } else if let Some(assignment) = JsAssignmentExpression::cast_ref(&ancestor) {
+            leading |= assignment.operator().ok() == Some(JsAssignmentOperator::AddAssign);
         } else if JsTemplateElement::can_cast(ancestor.kind()) {
             return (true, true);
         } else if !CONCATENATION_WRAPPER_KINDS.matches(ancestor.kind()) {
@@ -99,13 +103,16 @@ pub(crate) fn concatenated_edges(node: &AnyTailwindClassString) -> (bool, bool)
 /// The nodes a class string can sit in while still being an operand of an outer
 /// `+` expression.
 const CONCATENATION_WRAPPER_KINDS: SyntaxKindSet<JsLanguage> = JsParenthesizedExpression::KIND_SET
+    .union(JsAwaitExpression::KIND_SET)
     .union(JsConditionalExpression::KIND_SET)
     .union(JsLogicalExpression::KIND_SET)
+    .union(JsSequenceExpression::KIND_SET)
     .union(JsTemplateExpression::KIND_SET)
     .union(JsTemplateElementList::KIND_SET)
     .union(TsAsExpression::KIND_SET)
     .union(TsSatisfiesExpression::KIND_SET)
-    .union(TsNonNullAssertionExpression::KIND_SET);
+    .union(TsNonNullAssertionExpression::KIND_SET)
+    .union(TsTypeAssertionExpression::KIND_SET);
 
 fn inner_text_start(node: &AnyTailwindClassString) -> Option<TextSize> {
     match node {
```

**File**: `crates/biome_js_analyze/tests/specs/nursery/useTailwindSortedClasses/concatenation_invalid.jsx` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+// should generate diagnostics
+<>
+  <button className={" px-2 p-4 " + myVar} />
+  <button className={myVar + " px-2 p-4"} />
+  <button className={before + " px-2 p-4 " + after} />
+  <button className={before + `  px-2 p-4
+${after}`} />
+</>
```

**File**: `crates/biome_js_analyze/tests/specs/nursery/useTailwindSortedClasses/concatenation_invalid.jsx.snap` (added, +132/-0)
```diff
@@ -0,0 +1,132 @@
+---
+source: crates/biome_js_analyze/tests/spec_tests.rs
+expression: concatenation_invalid.jsx
+---
+# Input
+```jsx
+// should generate diagnostics
+<>
+  <button className={" px-2 p-4 " + myVar} />
+  <button className={myVar + " px-2 p-4"} />
+  <button className={before + " px-2 p-4 " + after} />
+  <button className={before + `  px-2 p-4
+${after}`} />
+</>
+
+```
+
+# Diagnostics
+```
+concatenation_invalid.jsx:3:22 lint/nursery/useTailwindSortedClasses  FIXABLE  ━━━━━━━━━━━━━━━━━━━━━
+
+  i These CSS classes should be sorted.
+  
+    1 │ // should generate diagnostics
+    2 │ <>
+  > 3 │   <button className={" px-2 p-4 " + myVar} />
+      │                      ^^^^^^^^^^^^
+    4 │   <button className={myVar + " px-2 p-4"} />
+    5 │   <button className={before + " px-2 p-4 " + after} />
+  
+  i A consistent class order makes class lists easier to read and keeps changes to them small.
+  
+  i This rule belongs to the nursery group, which means it is not yet stable and may change in the future. Visit https://biomejs.dev/linter/#nursery for more information.
+  
+  i Unsafe fix: Sort the classes.
+  
+    1 1 │   // should generate diagnostics
+    2 2 │   <>
+    3   │ - ··<button·className={"·px-2·p-4·"·+·myVar}·/>
+      3 │ + ··<button·className={"p-4·px-2·"·+·myVar}·/>
+    4 4 │     <button className={myVar + " px-2 p-4"} />
+    5 5 │     <button className={before + " px-2 p-4 " + after} />
+  
+
+```
+
+```
+concatenation_invalid.jsx:4:30 lint/nursery/useTailwindSortedClasses  FIXABLE  ━━━━━━━━━━━━━━━━━━━━━
+
+  i These CSS classes should be sorted.
+  
+    2 │ <>
+    3 │   <button className={" px-2 p-4 " + myVar} />
+  > 4 │   <button className={myVar + " px-2 p-4"} />
+      │                              ^^^^^^^^^^^
+    5 │   <button className={before + " px-2 p-4 " + after} />
+    6 │   <button className={before + `  px-2 p-4
+  
+  i A consistent class order makes class lists easier to read and keeps changes to them small.
+  
+  i This rule belongs to the nursery group, which means it is not yet stable and may change in the future. Visit https://biomejs.dev/linter/#nursery for more information.
+  
+  i Unsafe fix: Sort the classes.
+  
+    2 2 │   <>
+    3 3 │     <button className={" px-2 p-4 " + myVar} />
+    4   │ - ··<button·className={myVar·+·"·px-2·p-4"}·/>
+      4 │ + ··<button·className={myVar·+·"·p-4·px-2"}·/>
+    5 5 │     <button className={before + " px-2 p-4 " + after} />
+    6 6 │     <button className={before + `  px-2 p-4
+  
+
+```
+
+```
+concatenation_invalid.jsx:5:31 lint/nursery/useTailwindSortedClasses  FIXABLE  ━━━━━━━━━━━━━━━━━━━━━
+
+  i These CSS classes should be sorted.
+  
+    3 │   <button className={" px-2 p-4 " + myVar} />
+    4 │   <button className={myVar + " px-2 p-4"} />
+  > 5 │   <button className={before + " px-2 p-4 " + after} />
+      │                               ^^^^^^^^^^^^
+    6 │   <button className={before + `  px-2 p-4
+    7 │ ${after}`} />
+  
+  i A consistent class order makes class lists easier to read and keeps changes to them small.
+  
+  i This rule belongs to the nursery group, which means it is not yet stable and may change in the future. Visit https://biomejs.dev/linter/#nursery for more information.
+  
+  i Unsafe fix: Sort the classes.
+  
+    3 3 │     <button className={" px-2 p-4 " + myVar} />
+    4 4 │     <button className={myVar + " px-2 p-4"} />
+    5   │ - ··<button·className={before·+·"·px-2·p-4·"·+·after}·/>
+      5 │ + ··<button·className={before·+·"·p-4·px-2·"·+·after}·/>
+    6 6 │     <button className={before + `  px-2 p-4
+    7 7 │   ${after}`} />
+  
+
+```
+
+```
+concatenation_invalid.jsx:6:32 lint/nursery/useTailwindSortedClasses  FIXABLE  ━━━━━━━━━━━━━━━━━━━━━
+
+  i These CSS classes should be sorted.
+  
+    4 │   <button className={myVar + " px-2 p-4"} />
+    5 │   <button className={before + " px-2 p-4 " + after} />
+  > 6 │   <button className={before + `  px-2 p-4
+      │                                ^^^^^^^^^^
+  > 7 │ ${after}`} />
+      │ 
+    8 │ </>
+    9 │ 
+  
+  i A consistent class order makes class lists easier to read and keeps changes to them small.
+  
+  i This rule belongs to the nursery group, which means it is not yet stable and may change in the future. Visit https://biomejs.dev/linter/#nursery for more information.
+  
+  i Unsafe fix: Sort the classes.
+  
+    4 4 │     <button className={myVar + " px-2 p-4"} />
+    5 5 │     <button className={before + " px-2 p-4 " + after} />
+    6   │ - ··<button·className={before·+·`··px-2·p-4
+    7   │ - ${after}`}·/>
+      6 │ + ··<button·className={before·+·`·p-4·px-2·${after}`}·/>
+    8 7 │   </>
+    9 8 │   
+  
+
+```
```

**File**: `crates/biome_js_analyze/tests/specs/nursery/useTailwindSortedClasses/concatenation_valid.jsx` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+// should not generate diagnostics
+<>
+  <button className={"tw:px-4 tw:py-2 " + myVar} />
+  <button className={myVar + " tw:px-4 tw:py-2"} />
+  <button className={before + " p-4 px-2 " + after} />
+  <button className={before + " " + after} />
+  <button className={"p-4 px-2" + suffix} />
+  <button className={`p-4 ${extra} px-2 ` + after} />
+  <button className={(saved = "p-4 ") + after} />
+  <button className={before + (update(), " px-2")} />
+  <button className={saved += " p-4"} />
+  <button className={"foo " + suffix} />
+</>
```

**File**: `crates/biome_js_analyze/tests/specs/nursery/useTailwindSortedClasses/concatenation_valid.jsx.snap` (added, +21/-0)
```diff
@@ -0,0 +1,21 @@
+---
+source: crates/biome_js_analyze/tests/spec_tests.rs
+expression: concatenation_valid.jsx
+---
+# Input
+```jsx
+// should not generate diagnostics
+<>
+  <button className={"tw:px-4 tw:py-2 " + myVar} />
+  <button className={myVar + " tw:px-4 tw:py-2"} />
+  <button className={before + " p-4 px-2 " + after} />
+  <button className={before + " " + after} />
+  <button className={"p-4 px-2" + suffix} />
+  <button className={`p-4 ${extra} px-2 ` + after} />
+  <button className={(saved = "p-4 ") + after} />
+  <button className={before + (update(), " px-2")} />
+  <button className={saved += " p-4"} />
+  <button className={"foo " + suffix} />
+</>
+
+```
```

#### Recent Merged Pull Requests:
- **PR #13872** (closed): fix(type_info): keep getter signature function types non-optional (@chiragjha1)
- **PR #13871** (2026-12-27): fix(daemon): start a single server on Windows (@vgerasymenko)
- **PR #13870** (2026-12-27): fix(daemon): exit a server that can't listen on Windows (@vgerasymenko)
- **PR #13861** (2026-12-26): fix(lint): preserve comments when converting type aliases to interfaces (@lm1sz)
- **PR #13860** (2026-12-25): ci: build coverage with the profile it runs with (@Hexay)
- **PR #13857** (2026-12-25): fix(migrate): don't accept extends entries with quotes, and add security policy (@dyc3)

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

## X. migrate): don't accept extends entries with quotes, and add security policy

**RULE**:
When implementing operations in `.changeset/quoted-migrate-specifiers.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in biomejs/biome. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5eebad47`: migrate): don't accept extends entries with quotes, and add security policy. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/quoted-migrate-specifiers.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
---
"@biomejs/biome": patch
---

Fixed `biome migrate eslint` and `biome migrate stylelint` failing to load `extends` entries that contain a single quote. Biome now passes these entries to Node.js as data instead of evaluating them as JavaScript.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5eebad47` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
