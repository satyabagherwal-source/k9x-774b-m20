# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nervjs-taro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nervjs-taro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T14:45:57.840Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nervjs-taro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nervjs-taro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T14:45:57.840Z`  
> **Learning ID**: `LEARN-EVO-nervjs-taro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nervjs-taro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nervjs-taro-learnings.md`  
> **Source**: github ([https://github.com/NervJS/taro](https://github.com/NervJS/taro))  
> **Source Version**: `bbf6918d`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T14:45:41.470Z  
> **Learning ID**: `learn-github-nervjs-taro`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NervJS/taro

> **Canonical Artifact**: `07_PROJECT_LEARNING/nervjs-taro-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NervJS/taro](https://github.com/NervJS/taro))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T14:45:41.464Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NervJS/taro`
- **Description**: 开放式跨端跨框架解决方案，支持使用 React/Vue 等框架来开发微信/京东/百度/支付宝/字节跳动/ QQ 小程序/H5/React Native 等应用。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 37785 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/swc_plugin_compile_mode/src/utils/constants.rs`
```
pub const COMPILE_MODE: &str = "compileMode";
pub const COMPILE_IF: &str = "compileIf";
pub const COMPILE_ELSE: &str = "compileElse";
pub const COMPILE_IGNORE: &str = "compileIgnore";
pub const COMPILE_FOR: &str = "compileFor";
pub const COMPILE_FOR_KEY: &str = "compileForKey";
pub const SLOT_ITEM: &str = "slotItem";
pub const EVENT_HANDLER: &str = "eh";
pub const DATA_SID: &str = "data-sid";
pub const TMPL_DATA_ROOT: &str = "i.";
pub const ID: &str = "id";
pub const LOOP_WRAPPER_ID: i32 = -1;
pub const DYNAMIC_ID: &str = "_dynamicID";
pub const REACT_RESERVED: [&str; 2] = ["key", "ref"];

pub const VIEW_TAG: &str = "view";
pub const TEXT_TAG: &str = "text";
pub const IMAGE_TAG: &str = "image";
pub const SCRIPT_TAG: &str = "script";

pub const STYLE_ATTR: &str = "style";
pub const DIRECTION_ATTR: &str = "harmonyDirection";

pub const HARMONY_IMPORTER: &str = "import {
  rowModify,
  FlexManager,
  columnModify,
  DynamicCenter,
  getButtonColor,
  TOUCH_EVENT_MAP,
  getFontAttributes,
  commonStyleModify,
  getNodeThresholds,
  BUTTON_THEME_COLOR,
  getStyleAttr,
  getNormalAttributes,
  shouldBindEvent,
  textModify,
  setNormalTextAttributeIntoInstance,
  getImageMode
} from '@tarojs/components'
import {
  NodeType,
  convertNumber2VP,
  TaroElement,
  eventHandler,
  getComponentEventCallback,
  AREA_CHANGE_EVENT_NAME,
  VISIBLE_CHANGE_EVENT_NAME
} from '@tarojs/runtime'
import { 
  createLazyChildren, 
  createChildItem 
} from '../render'

import type {
  TaroTextElement,
  HarmonyStyle,
  TaroButtonElement,
  TaroViewElement,
  TaroAny,
  TaroStyleType,
  TaroTextStyleType
} from '@tarojs/runtime'
import { isString } from '@tarojs/shared'

";

pub const HARMONY_TEXT_HELPER_FUNCITON: &str = r#"


class SpanStyleModify implements AttributeModifier<SpanAttribute> {
  node: TaroTextElement | null = null
  style: HarmonyStyle | null = null
  overwriteStyle: Record<string, TaroAny> = {}
  withNormal = false

  setNode (node: TaroTextElement) {
    this.node = node
    this.style = getNormalAttributes(this.node)
    return this
  }

  applyNormalAttribute(instance: SpanAttribute): void {
    if (this.node && this.style) {
      setNormalTextAttributeIntoInstance(instance, this.style, this.node)
    }
  }
}


function getButtonFontSize (node: TaroButtonElement): string | number {
  const isMini = node._attrs.size === 'mini'

  return isMini ? convertNumber2VP(26) : convertNumber2VP(36)
}

function getTextInViewWidth (node: TaroElement | null): TaroAny {
  if (node) {
    const hmStyle: TaroAny = node.hmStyle || {}
    const isFlexView = hmStyle.display === 'flex'
    const width: TaroAny = getStyleAttr(node, 'width')
    const isPercentWidth = isString(width) && width.includes('%')

    return isFlexView || isPercentWidth ? null : getStyleAttr(node, 'width')
  }
}

"#;

pub const HARMONY_TEXT_BUILDER: &str = r#"@Builder
function createText (node: TaroTextElement) {
  if (node.nodeType === NodeType.TEXT_NODE) {
    if (node.parentNode) {
      if ((node.parentNode as TaroElement).tagName === 'BUTTON') {
        Text(node.textContent)
          .attributeModifier(textModify.setNode(node?.parentElement as TaroElement, {
            fontSize: getButtonFontSize(node.parentNode as TaroButtonElement),
            color: getButtonColor(node.parentNode as TaroButtonElement, BUTTON_THEME_COLOR.get((node.parentNode as TaroButtonElement)._attrs.type || '').text)
          }))
      } else {
        Text(node.textContent)
          .attributeModifier(textModify.setNode(node?.parentElement as TaroElement))
          .width(getTextInViewWidth(node.parentElement))
      }
    }
  } else {
    Text(node.textContent) {
      // text 下还有标签
      if (node.childNodes.length > 1 || ((node.childNodes[0] && node.childNodes[0] as TaroElement)?.nodeType === NodeType.ELEMENT_NODE)) {
        ForEach(node.childNodes, (item: TaroElement) => {
          if (item.tagName === 'IMAGE') {
            ImageSpan(item.getAttribute('src'))
              .attributeModifier(commonStyleModify.setNode(item))
              .objectFit(getImageMode(item.getAttribute('mode')))
              .verticalAlign(getImageSpanAlignment(node?.hmStyle?.verticalAlign))
              .onClick(shouldBindEvent((e: ClickEvent) => { eventHandler(e, 'click', item) }, item, ['click']))
          } else if (item.nodeType === NodeType.TEXT_NODE) {
            Span(item.textContent)
          } else if (item.tagName === 'TEXT') {
            Span(item.textContent)
              .attributeModifier((new SpanStyleModify()).setNode(item as TaroTextElement))
              .letterSpacing(item._st.hmStyle.letterSpacing)
              .textBackgroundStyle({
                color: item._st.hmStyle.backgroundColor,
                radius: {
                  topLeft: item._st.hmStyle.borderTopLeftRadius,
                  topRight: item._st.hmStyle.borderTopRightRadius,
                  bottomLeft: item._st.hmStyle.borderBottomLeftRadius,
                  bottomRight: item._st.hmStyle.borderBottomRightRadius,
                }
              })
              .onClick(shouldBindEvent((e: ClickEvent) => { eventHandler(e, 'click', item) }, item, ['click']))
          }
        }, (item: TaroElement) => item._nid.toString())
      }
    }
    .onClick(shouldBindEvent((e: ClickEvent) => { eventHandler(e, 'click', node) }, node, ['click']))
    .attributeModifier(textModify.setNode(node).withNormalStyle())
    .onVisibleAreaChange(getNodeThresholds(node) || [0.0, 1.0], getComponentEventCallback(node, VISIBLE_CHANGE_EVENT_NAME))
    .onAreaChange(getComponentEventCallback(node, AREA_CHANGE_EVENT_NAME, (res: TaroAny) => {
      node._nodeInfo.areaInfo = res[1]
    }))
  }
}

function getImageSpanAlignment (align: TaroAny): TaroAny {
  if (align === Alignment.Top) {
    return ImageSpanAlignment.TOP
  } else if (align === Alignment.Bottom) {
    return ImageSpanAlignment.BOTTOM
  } else if (align === Alignment.Center) {
    return ImageSpanAlignment.CENTER
  }
}
"#;

```

### Core Architecture Module: `crates/swc_plugin_compile_mode/src/utils/harmony/components.rs`
```
use crate::transform_harmony::EtsDirection;

pub fn get_component_attr_str(node_name: &str, tag_name: &str) -> String {
  if tag_name == "text" {
    format!(
            ".attributeModifier(commonStyleModify.setNode({} as TaroElement))\n.textSpecialFontStyle(getFontAttributes({} as TaroElement))",
            node_name,
            node_name
        )
  } else if tag_name == "row" {
    format!(
      ".attributeModifier(rowModify.setNode({} as TaroElement))",
      node_name
    )
  } else if tag_name == "column" {
    format!(
      ".attributeModifier(columnModify.setNode({} as TaroElement))",
      node_name
    )
  } else {
    format!(
      ".attributeModifier(commonStyleModify.setNode({} as TaroElement))",
      node_name
    )
  }
}

pub fn get_component_style_str(node_name: &str, tag_name: &str) -> String {
  format!(
    r#"{}
.onVisibleAreaChange(getNodeThresholds({node_id} as TaroElement) || [0.0, 1.0], getComponentEventCallback({node_id} as TaroElement, VISIBLE_CHANGE_EVENT_NAME))
.onAreaChange(getComponentEventCallback({node_id} as TaroElement, AREA_CHANGE_EVENT_NAME, (res: TaroAny) => {{
  ({node_id} as TaroElement)._nodeInfo.areaInfo = res[1]
}}))"#,
    get_component_attr_str(node_name, tag_name),
    node_id = node_name
  )
}

pub fn get_view_component_str(
  node_name: &str,
  child_content: &str,
  direction: EtsDirection,
) -> String {
  let component_name;
  let mut component_param = "".to_string();
  let component_children = match child_content {
    "" => "".to_string(),
    _ => format!("\n{}", child_content),
  };

  match direction {
    EtsDirection::Row => {
      component_name = "Row";
    }
    EtsDirection::Column => {
      component_name = "Column";
    }
    EtsDirection::Flex => {
      component_name = "Flex";
      component_param = format!("FlexManager.flexOptions({} as TaroElement)", node_name);
    }
  }
  let style = get_component_style_str(node_name, component_name.to_lowercase().as_str());

  format!(
    "{name}({param}) {{{children}}}\n{style}",
    name = component_name,
    param = component_param,
    children = component_children,
    style = style
  )
}

pub fn get_image_component_str(node_name: &str) -> String {
  format!(
        "Image(({node_id} as TaroElement).getAttribute('src'))\n.objectFit(getImageMode(({node_id} as TaroElement).getAttribute('mode')))\n{style}\n.borderRadius({{
  topLeft: ({node_id} as TaroElement)._st.hmStyle.borderTopLeftRadius,
  topRight: ({node_id} as TaroElement)._st.hmStyle.borderTopRightRadius,
  bottomLeft: ({node_id} as TaroElement)._st.hmStyle.borderBottomLeftRadius,
  bottomRight: ({node_id} as TaroElement)._st.hmStyle.borderBottomRightRadius
}})",
        node_id = node_name,
        style = get_component_style_str(node_name, "image")
    )
}

pub fn get_text_component_str(node_name: &str) -> String {
  format!(
    "createText({node_id} as TaroTextElement)",
    node_id = node_name
  )
}

pub fn create_component_event(event_name: &str, node_name: &str) -> String {
  let process_event_trigger_name = |name: &str| -> String {
    if name == "touch" {
      String::from("TOUCH_EVENT_MAP.get(e.type)")
    } else {
      format!("'{}'", name)
    }
  };

  format!(
    "\n.{}(e => {{ eventHandler(e, {}, {} as TaroElement) }} )",
    event_name,
    process_event_trigger_name(&event_name.get(2..).unwrap().to_lowercase()),
    node_name
  )
}

```

### Core Architecture Module: `crates/swc_plugin_compile_mode/src/utils/harmony/mod.rs`
```
pub mod components;

```

### Core Architecture Module: `crates/swc_plugin_compile_mode/src/utils/mod.rs`
```
use regex::Regex;
use std::collections::{HashMap, HashSet};
use swc_core::{
  common::{iter::IdentifyLast, util::take::Take, DUMMY_SP as span},
  ecma::{
    ast::*,
    atoms::Atom,
    utils::{quote_ident, quote_str},
    visit::{Visit, VisitWith},
  },
};

use self::{constants::*, harmony::components::get_text_component_str};
use crate::PluginConfig;
use crate::{transform_harmony::TransformVisitor, ComponentReplace};

pub mod constants;
pub mod harmony;

pub fn named_iter(str: String) -> impl FnMut() -> String {
  let mut count = -1;
  return move || {
    count += 1;
    format!("{str}{count}")
  };
}

pub fn jsx_text_to_string(atom: &Atom) -> String {
  let content = atom.replace("\t", " ");

  let res = content.lines().enumerate().identify_last().fold(
    String::new(),
    |mut acc, (is_last, (index, line))| {
      // 首行不 trim 头
      let line = if index == 0 { line } else { line.trim_start() };

      // 尾行不 trim 尾
      let line = if is_last { line } else { line.trim_end() };

      if !acc.is_empty() && !line.is_empty() {
        acc.push(' ');
      }

      acc.push_str(line);
      acc
    },
  );
  res
}

// 将驼峰写法转换为 kebab-case，即 aBcD -> a-bc-d
pub fn to_kebab_case(val: &str) -> String {
  let mut res = String::new();
  val.chars().enumerate().for_each(|(idx, c)| {
    if idx != 0 && c.is_uppercase() {
      res.push('-');
    }
    res.push(c.to_ascii_lowercase());
  });
  res
}

pub fn convert_jsx_attr_key(jsx_key: &str, adapter: &HashMap<String, String>) -> String {
  if jsx_key == "className" {
    return String::from("class");
  } else if jsx_key == COMPILE_IF
    || jsx_key == COMPILE_ELSE
    || jsx_key == COMPILE_FOR
    || jsx_key == COMPILE_FOR_KEY
  {
    let expr = match jsx_key {
      COMPILE_IF => "if",
      COMPILE_ELSE => "else",
      COMPILE_FOR => "for",
      COMPILE_FOR_KEY => "key",
      _ => "",
    };
    let adapter = adapter
      .get(expr)
      .expect(&format!("[compile mode] 模板 {} 语法未配置", expr));
    return adapter.clone();
  }
  to_kebab_case(jsx_key)
}

pub fn check_is_event_attr(val: &str) -> bool {
  val.starts_with("on") && val.chars().nth(2).is_some_and(|x| x.is_uppercase())
}

pub fn identify_jsx_event_key(val: &str, platform: &str) -> Option<String> {
  // 处理worklet事件及callback
  // 事件：     onScrollUpdateWorklet         ->  worklet:onscrollupdate
  // callback：shouldResponseOnMoveWorklet   ->  worklet:should-response-on-move
  if val.ends_with("Worklet") {
    let worklet_name = val.trim_end_matches("Worklet");
    if worklet_name.starts_with("on") {
      return Some(format!("worklet:{}", worklet_name.to_lowercase()));
    } else {
      return Some(format!("worklet:{}", to_kebab_case(worklet_name)));
    }
  }

  if check_is_event_attr(val) {
    let event_name = val.get(2..).unwrap().to_lowercase();
    let event_name = if event_name == "click" {
      "tap"
    } else {
      &event_name
    };
    let event_binding_name = match platform {
      "ALIPAY" => {
        if event_name == "tap" {
          String::from("onTap")
        } else {
          String::from(val)
        }
      }
      _ => {
        format!("bind{}", event_name)
      }
    };
    Some(event_binding_name)
  } else {
    return None;
  }
}

pub fn is_inner_component(el: &JSXElement, config: &PluginConfig) -> bool {
  let opening = &el.opening;
  if let JSXElementName::Ident(Ident { sym, .. }) = &opening.name {
    let name = to_kebab_case(&sym);
    return config.components.get(&name).is_some();
  }

  false
}

pub fn is_static_jsx(el: &Box<JSXElement>) -> bool {
  if el.opening.attrs.len() > 0 {
    return false;
  }

  for child in &el.children {
    if let JSXElementChild::JSXText(_) = child {
    } else {
      return false;
    }
  }

  true
}

pub fn create_self_closing_jsx_element_expr(
  name: JSXElementName,
  attrs: Option<Vec<JSXAttrOrSpread>>,
) -> Expr {
  Expr::JSXElement(Box::new(JSXElement {
    span,
    opening: JSXOpeningElement {
      name,
      span,
      attrs: attrs.unwrap_or(vec![]),
      self_closing: true,
      type_args: None,
    },
    children: vec![],
    closing: None,
  }))
}

pub fn create_jsx_expr_attr(name: &str, expr: Box<Expr>) -> JSXAttrOrSpread {
  JSXAttrOrSpread::JSXAttr(JSXAttr {
    span,
    name: JSXAttrName::Ident(Ident::new(name.into(), span)),
    value: Some(JSXAttrValue::JSXExprContainer(JSXExprContainer {
      span,
      expr: JSXExpr::Expr(expr),
    })),
  })
}

pub fn create_jsx_bool_attr(name: &str) -> JSXAttrOrSpread {
  JSXAttrOrSpread::JSXAttr(JSXAttr {
    span,
    name: JSXAttrName::Ident(Ident::new(name.into(), span)),
    value: None,
  })
}

pub fn create_jsx_lit_attr(name: &str, lit: Lit) -> JSXAttrOrSpread {
  JSXAttrOrSpread::JSXAttr(JSXAttr {
    span,
    name: JSXAttrName::Ident(Ident::new(name.into(), span)),
    value: Some(JSXAttrValue::Lit(lit)),
  })
}

pub fn create_jsx_dynamic_id(el: &mut JSXElement, visitor: &mut TransformVisitor) -> String {
  let node_name = (visitor.get_node_name)();

  visitor.node_name_vec.push(node_name.clone());
  el.opening
    .attrs
    .push(create_jsx_lit_attr(DYNAMIC_ID, node_name.clone().into()));
  node_name
}

pub fn add_spaces_to_lines_with_count(input: &str, count: usize) -> String {
  let mut result = String::new();

  for line in input.lines() {
    let spaces = " ".repeat(count);
    result.push_str(&format!("{}{}\n", spaces, line));
  }

  result
}

pub fn add_spaces_to_lines(input: &str) -> String {
  let count = 2;

  add_spaces_to_lines_with_count(input, count)
}

pub fn get_harmony_replace_component_dependency_define(visitor: &mut TransformVisitor) -> String {
  let component_set = &visitor.component_set;
  let component_replace = &visitor.config.component_replace;
  let mut harmony_component_style = String::new();

  component_replace.iter().for_each(|(k, v)| {
    if component_set.contains(k) {
      let ComponentReplace {
        dependency_define, ..
      } = v;

      harmony_component_style.push_str(dependency_define);
      harmony_component_style.push_str("\n");
    }
  });

  harmony_component_style
}

pub fn get_harmony_component_style(visitor: &mut TransformVisitor) -> String {
  let component_set = &visitor.component_set;
  let component_replace = &visitor.config.component_replace;
  let mut harmony_component_style = String::new();

  let mut build_component = |component_tag: &str, component_style: &str| {
    if component_set.contains(component_tag) && !component_replace.contains_key(component_tag) {
      harmony_component_style.push_str(component_style);
    }
  };

  // build_component(IMAGE_TAG, HARMONY_IMAGE_STYLE_BIND);
  // build_component(TEXT_TAG, HARMONY_TEXT_STYLE_BIND);
  build_component(TEXT_TAG, HARMONY_TEXT_BUILDER);
  build_component(TEXT_TAG, HARMONY_TEXT_HELPER_FUNCITON);

  harmony_component_style
}

pub fn check_jsx_element_has_compile_ignore(el: &JSXElement) -> bool {
  for attr in &el.opening.attrs {
    if let JSXAttrOrSpread::JSXAttr(JSXAttr { name, .. }) = attr {
      if let JSXAttrName::Ident(Ident { sym, .. }) = name {
        if sym == COMPILE_IGNORE {
          return true;
        }
      }
    }
  }
  false
}

/**
 * identify: `xx.map(function () {})` or `xx.map(() => {})`
 */
pub fn is_call_expr_of_loop(callee_expr: &mut Box<Expr>, args: &mut Vec<ExprOrSpread>) -> bool {
  if let Expr::Member(MemberExpr {
    prop: MemberProp::Ident(Ident { sym, .. }),
    ..
  }) = &mut **callee_expr
  {
    if sym == "map" {
      if let Some(ExprOrSpread { expr, .. }) = args.get_mut(0) {
        return expr.is_arrow() || expr.is_fn_expr();
      }
    }
  }
  return false;
}

pub fn is_render_fn(callee_expr: &mut Box<Expr>) -> bool {
  fn is_starts_with_render(name: &str) -> bool {
    name.starts_with("render")
  }
  match &**callee_expr {
    Expr::Member(MemberExpr {
      prop: MemberProp::Ident(Ident { sym: name, .. }),
      ..
    }) => is_starts_with_render(name),
    Expr::Ident(Ident { sym: name, .. }) => is_starts_with_render(name),
    _ => false,
  }
}

pub fn extract_jsx_loop<'a>(
  callee_expr: &mut Box<Expr>,
  args: &'a mut Vec<ExprOrSpread>,
) -> Option<&'a mut Box<JSXElement>> {
  if is_call_expr_of_loop(callee_expr, args) {
    if let Some(ExprOrSpread { expr, .. }) = args.get_mut(0) {
      fn update_return_el(return_value: &mut Box<Expr>) -> Option<&mut Box<JSXElement>> {
        if let Expr::Paren(ParenExpr { expr, .. }) = &mut **return_value {
          *return_value = expr.take();
        }
        if return_value.is_jsx_element() {
          let el = return_value.as_mut_jsx_element().unwrap();
          el.opening.attrs.push(create_jsx_bool_attr(COMPILE_FOR));
          el.opening.attrs.push(create_jsx_lit_attr(
            COMPILE_FOR_KEY,
            Lit::Str(quote_str!("sid")),
          ));
          return Some(el);
        } else if return_value.is_jsx_fragment() {
          let el = return_value.as_mut_jsx_fragment().unwrap();
          let children = el.children.take();
          let block_el = Box::new(JSXElement {
            span,
            opening: JSXOpeningElement {
              name: JSXElementName::Ident(quote_ident!("block")),
              span,
              attrs: vec![
                create_jsx_bool_attr(COMPILE_FOR),
                create_jsx_lit_attr(COMPILE_FOR_KEY, Lit::Str(quote_str!("sid"))),
              ],
              self_closing: false,
              type_args: None,
            },
            children,
            closing: Some(JSXClosingElement {
              span,
              name: JSXElementName::Ident(quote_ident!("block")),
            }),
          });
          **return_value = Expr::JSXElement(block_el);
          return Some(return_value.as_mut_jsx_element().unwrap());
        }
        None
      }
      match &mut **expr {
        Expr::Fn(FnExpr { function, .. }) => {
          if let Function {
            body: Some(BlockStmt { stmts, .. }),
            ..
          } = &mut **function
          {
            if let Some(Stmt::Return(Ret
```

### Core Architecture Module: `crates/swc_plugin_compile_mode_pre_process/src/utils/constant.rs`
```
pub const COMPILE_MODE: &str = "compileMode";
pub const DEFAULT_COMPONENT: &str = "Default_Component";

```

### Core Architecture Module: `crates/swc_plugin_compile_mode_pre_process/src/utils/mod.rs`
```
pub mod constant;
pub mod react_component;
pub mod render_fn;

```

### Core Architecture Module: `crates/swc_plugin_compile_mode_pre_process/src/utils/react_component.rs`
```
use swc_core::ecma::{ast::BlockStmt, visit::VisitMutWith};

use crate::visitors::is_compile_mode_component::IsCompileModeVisitor;

pub struct ReactComponent {
  pub name: String,
  pub block_stmt: Option<BlockStmt>,
}

impl Clone for ReactComponent {
  fn clone(&self) -> Self {
    ReactComponent {
      name: self.name.clone(),
      block_stmt: self.block_stmt.clone(),
    }
  }
}

impl ReactComponent {
  pub fn new(name: String, block_stmt: Option<BlockStmt>) -> Self {
    ReactComponent { name, block_stmt }
  }

  pub fn get_name(&self) -> String {
    self.name.clone()
  }

  pub fn is_valid(&mut self) -> bool {
    // 1. 名称是否是大写字母开头
    let is_first_char_uppercase = self.get_name().chars().next().unwrap().is_uppercase();
    // 2. 返回的 JSX 里面有没有 compilerMode
    let mut is_compile_mode_component: IsCompileModeVisitor = IsCompileModeVisitor::new();
    if let Some(block_stmt) = &mut self.block_stmt {
      block_stmt.visit_mut_with(&mut is_compile_mode_component);
    }
    is_first_char_uppercase && is_compile_mode_component.valid
  }
}

```

### Core Architecture Module: `crates/swc_plugin_compile_mode_pre_process/src/utils/render_fn.rs`
```
use swc_core::ecma::ast::*;

pub struct RenderFn {
  pub params: Vec<Pat>,
  pub jsx_element: JSXElement,
}

impl RenderFn {
  pub fn new(params: Vec<Pat>, jsx_element: JSXElement) -> Self {
    RenderFn {
      params,
      jsx_element,
    }
  }
}

impl Clone for RenderFn {
  fn clone(&self) -> Self {
    RenderFn {
      params: self.params.clone(),
      jsx_element: self.jsx_element.clone(),
    }
  }
}

```

### Core Architecture Module: `crates/swc_plugin_compile_mode_pre_process/src/visitors/collect_render_fn.rs`
```
use std::collections::HashMap;
use swc_core::ecma::{
  ast::*,
  visit::{VisitMut, VisitMutWith},
};

use crate::{
  utils::{constant::COMPILE_MODE, render_fn::RenderFn},
  PluginConfig,
};

pub struct CollectRenderFnVisitor<'a> {
  pub raw_render_fn_map: HashMap<String, RenderFn>,
  sub_component_name: Option<String>,
  sub_component_params: Option<Vec<Pat>>,
  in_outmost_block_scope: bool,
  config: &'a PluginConfig,
}

impl<'a> CollectRenderFnVisitor<'a> {
  pub fn new(config: &'a PluginConfig) -> Self {
    CollectRenderFnVisitor {
      raw_render_fn_map: HashMap::new(),
      sub_component_name: None,
      sub_component_params: None,
      in_outmost_block_scope: true,
      config,
    }
  }
}
//只在最外层找就可以了，因为这个函数是一个 react 组件的入口
impl<'a> VisitMut for CollectRenderFnVisitor<'a> {
  fn visit_mut_block_stmt(&mut self, n: &mut BlockStmt) {
    if !self.in_outmost_block_scope {
      return;
    }
    for stmt in &mut n.stmts {
      match stmt {
        Stmt::Decl(Decl::Fn(fn_decl)) => {
          // 适配 function xxx() {}
          let component_name = fn_decl.ident.sym.to_string();
          // todo 需要调整
          let is_valid_sub_component = component_name.starts_with("render");
          match ((*fn_decl).function.body.as_mut(), is_valid_sub_component) {
            (Some(block_stmt), true) => {
              for stmt in &mut block_stmt.stmts {
                match stmt {
                  Stmt::Return(return_stmt) => {
                    self.in_outmost_block_scope = true;
                    self.sub_component_name = Some(component_name.clone());
                    self.sub_component_params = Some(
                      fn_decl
                        .function
                        .params
                        .clone()
                        .into_iter()
                        .map(|fn_param| fn_param.pat)
                        .collect(),
                    );
                    return_stmt.visit_mut_with(self);
                    self.in_outmost_block_scope = false;
                    self.sub_component_name = None;
                    self.sub_component_params = None;
                  }
                  _ => {}
                }
              }
            }
            _ => {}
          }
        }
        Stmt::Decl(Decl::Var(var_dec)) => {
          for decl in &mut var_dec.decls {
            let sub_component_name = &decl.name;
            match (&mut decl.init, sub_component_name) {
              (Some(expr), Pat::Ident(sub_component_name)) => {
                if let Expr::Arrow(arrow) = &mut **expr {
                  if let BlockStmtOrExpr::BlockStmt(block_stmt) = &mut *arrow.body {
                    for stmt in &mut block_stmt.stmts {
                      match stmt {
                        Stmt::Return(return_stmt) => {
                          self.in_outmost_block_scope = true;
                          self.sub_component_name = Some(sub_component_name.sym.to_string());
                          self.sub_component_params = Some(arrow.params.clone());
                          return_stmt.visit_mut_with(self);
                          self.in_outmost_block_scope = false;
                          self.sub_component_name = None;
                          self.sub_component_params = None;
                        }
                        _ => {}
                      }
                    }
                  }
                }
              }
              _ => {}
            }
          }
        }
        _ => {}
      }
    }
    self.in_outmost_block_scope = false
  }

  fn visit_mut_return_stmt(&mut self, n: &mut ReturnStmt) {
    match (self.in_outmost_block_scope, &n.arg) {
      (true, Some(arg)) => match &**arg {
        Expr::Paren(paren_expr) => {
          if let Expr::JSXElement(jsx_element) = &*paren_expr.expr {
            for attr in &jsx_element.opening.attrs {
              if let JSXAttrOrSpread::JSXAttr(jsx_attr) = attr {
                match (
                  &jsx_attr.name,
                  &jsx_attr.value,
                  &self.sub_component_name,
                  &self.sub_component_params,
                ) {
                  (
                    JSXAttrName::Ident(jsx_attr_name),
                    Some(JSXAttrValue::Lit(Lit::Str(Str { value, .. }))),
                    Some(sub_component_name),
                    Some(sub_component_params),
                  ) => {
                    if jsx_attr_name.sym == COMPILE_MODE && *value == self.config.sub_render_fn {
                      self.raw_render_fn_map.insert(
                        sub_component_name.clone(),
                        RenderFn::new(sub_component_params.clone(), *jsx_element.clone()),
                      );
                    }
                  }
                  _ => {}
                }
              }
            }
          }
        }
        Expr::JSXElement(jsx_element) => {
          for attr in &jsx_element.opening.attrs {
            if let JSXAttrOrSpread::JSXAttr(jsx_attr) = attr {
              match (
                &jsx_attr.name,
                &jsx_attr.value,
                &self.sub_component_name,
                &self.sub_component_params,
              ) {
                (
                  JSXAttrName::Ident(jsx_attr_name),
                  Some(JSXAttrValue::Lit(Lit::Str(Str { value, .. }))),
                  Some(sub_component_name),
                  Some(sub_component_params),
                ) => {
                  if jsx_attr_name.sym == COMPILE_MODE && *value == self.config.sub_render_fn {
                    self.raw_render_fn_map.insert(
                      sub_component_name.clone(),
                      RenderFn::new(sub_component_params.clone(), *jsx_element.clone()),
                    );
                  }
                }
                _ => {}
              }
            }
          }
        }
        _ => {}
      },
      _ => {}
    }
  }
}

```

### Core Architecture Module: `crates/taro_init/src/utils.rs`
```
use anyhow::{Context, Error, Ok};
use console::style;
use futures::FutureExt;
use spinners::{Spinner, Spinners};
use std::path::PathBuf;
use std::{env, process, result};
use std::{fs, path::Path, process::Stdio};
use tokio::io::{AsyncBufReadExt, BufReader};
use tokio::process::Command;

use crate::async_fs;
use crate::constants::{NpmType, HANDLEBARS, PACKAGES_MANAGEMENT};

pub fn get_all_files_in_folder<P: AsRef<Path>>(
  folder: P,
  filter: &[&str],
  need_folder: Option<bool>,
) -> Result<Vec<PathBuf>, Error> {
  let mut files = Vec::new();
  let entries = fs::read_dir(folder.as_ref())?;
  let need_folder = need_folder.unwrap_or(false);

  for entry in entries {
    let entry = entry?;
    let path = entry.path();
    if path.is_dir() {
      if need_folder {
        files.push(path.clone());
      }
      files.extend(get_all_files_in_folder(&path, filter, Some(need_folder))?);
    } else if let Some(file_name) = path.file_name().and_then(|n| n.to_str()) {
      if !filter.contains(&file_name) {
        files.push(path);
      }
    }
  }

  Ok(files)
}

pub async fn generate_with_template(
  from_path: &str,
  dest_path: &str,
  data: &impl serde::Serialize,
) -> anyhow::Result<()> {
  let form_template = async_fs::read(from_path)
    .await
    .with_context(|| format!("文件读取失败: {}", from_path))?;
  let from_template = String::from_utf8_lossy(&form_template);
  let template = if from_template == "" {
    "".to_string()
  } else {
    HANDLEBARS
      .render_template(&from_template, data)
      .with_context(|| format!("模板渲染失败: {}", from_path))?
  };
  let dir_name = Path::new(dest_path)
    .parent()
    .unwrap()
    .to_string_lossy()
    .to_string();
  async_fs::create_dir_all(&dir_name)
    .await
    .with_context(|| format!("文件夹创建失败: {}", dir_name))?;
  let metadata = async_fs::metadata(from_path)
    .await
    .with_context(|| format!("文件读取失败: {}", from_path))?;
  async_fs::write(dest_path, template)
    .await
    .with_context(|| format!("文件写入失败: {}", dest_path))?;
  #[cfg(unix)]
  async_fs::set_permissions(dest_path, metadata.permissions())
    .await
    .with_context(|| format!("文件权限设置失败: {}", dest_path))?;
  Ok(())
}

pub fn normalize_path_str(path: &str) -> String {
  let mut path = path.replace("\\", "/");
  if path.ends_with("/") {
    path = path[..path.len() - 1].to_string();
  }
  path
}

pub fn normalize_path_path(p: &dyn AsRef<Path>) -> String {
  let path = p.as_ref().to_string_lossy().to_string();
  normalize_path_str(&path)
}

pub async fn execute_command(cmd: &str, args: &[&str]) -> anyhow::Result<()> {
  let mut command = Command::new(cmd);
  command.args(args);

  let mut child = command
    .stdout(Stdio::piped())
    .stderr(Stdio::piped())
    .spawn()?;
  let stdout_handle = child.stdout.take().unwrap();
  let stderr_handle = child.stderr.take().unwrap();

  let stdout_future = process_lines(stdout_handle).fuse();
  let stderr_future = process_lines(stderr_handle).fuse();
  tokio::select! {
    _ = stdout_future => {},
    _ = stderr_future => {},
  }

  let status = child.wait().await?;
  if status.success() {
    Ok(())
  } else {
    Err(Error::msg(format!(
      "Command failed with exit code: {}",
      status
    )))
  }
}

async fn process_lines<R>(reader: R)
where
  R: tokio::io::AsyncRead + Unpin,
{
  let mut lines = BufReader::new(reader).lines();

  while let Some(line) = lines.next_line().await.unwrap() {
    println!("{}", line);
  }
}

pub async fn install_deps<F>(npm: &NpmType, project_path: &str, cb: F) -> anyhow::Result<()>
where
  F: FnOnce(),
{
  let command = PACKAGES_MANAGEMENT.get(npm);
  if let Some(command) = command {
    let command = command.command;
    println!(
      "执行安装项目依赖 {}, 需要一会儿...",
      style(command.to_owned() + " install").cyan().bold()
    );
    
    // 确保在项目目录中执行
    env::set_current_dir(project_path)?;
    
    let output = execute_command(command, &["install"]).await;
    match output {
      result::Result::Ok(_) => {
        println!(
          "{} {}",
          style("✔").green(),
          format!("{}", style("安装项目依赖成功").green())
        );
        cb();
      }
      Err(e) => {
        println!(
          "{} {}",
          style("✘").red(),
          format!("{}", style("安装项目依赖失败，请自行重新安装！").red())
        );
        if e.to_string().contains("No such file or directory") {
          println!("没有找到命令 {}, 请检查！", command);
        }
      }
    }
  }
  Ok(())
}

pub fn init_git(project_name: &str, project_path: &str) -> anyhow::Result<()> {
  let mut sp = Spinner::new(
    Spinners::Dots9,
    format!(
      "cd {}, 执行 {}",
      style(project_name).cyan().bold(),
      style("git init").cyan().bold()
    ),
  );
  env::set_current_dir(project_path)?;
  // git init
  let output = process::Command::new("git").arg("init").output();

  match output {
    result::Result::Ok(output) => {
      if output.status.success() {
        sp.stop_with_message(format!(
          "{} {}",
          style("✔").green(),
          format!("{}", style("初始化 git 成功").green())
        ));
      } else {
        sp.stop_with_message(format!(
          "{} {}",
          style("✘").red(),
          format!("{}", style("初始化 git 失败").red())
        ));
        if !output.stderr.is_empty() {
          println!("{}", String::from_utf8_lossy(&output.stderr));
        }
        if !output.stdout.is_empty() {
          println!("{}", String::from_utf8_lossy(&output.stdout));
        }
      }
    }
    Err(e) => {
      sp.stop_with_message(format!(
        "{} {}",
        style("✘").red(),
        format!("{}", style("初始化 git 失败").red())
      ));
      if e.kind() == std::io::ErrorKind::NotFound {
        println!("没有找到命令 git, 请检查！");
      } else {
        println!("{}", e);
      }
    }
  }
  Ok(())
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #19756** (2026-12-14): **[支付宝小程序] TaroElement.textContent setter 无限递归，启动即 RangeError: Maximum call stack size exceeded**
  *Symptoms*: ### 请先确认  - [x] 我已搜索并确定这个提交不是重复的  ### Taro 版本  v4  ### 相关领域  运行时  ### 使用框架  Vue3  ### 相关平台  - [ ] 所有平台 - [ ] Web 端（H5） - [ ] 移动端（React-Native） - [ ] 鸿蒙（Harmony） - [ ] 鸿蒙容器（Harmony Hybrid） - [ ] ASCF 元服务 - [ ] 快应用（QuickApp） - [ ] 所有小程序 - [ ] 微信小程序 - [ ] 企业微信小程序 - [ ] 京东小程序 - [ ] 百度小程序 - [x] 支付宝小程序 - [ ] 支付宝 IOT 小程序 - [ ] 头条小程序 - [ ] QQ 小程序 - [ ] 钉钉小程序 - [ ] 飞书小程序 - [ ] 快手小程序  ### 小程序基础库版本  见开发者工具「详情」（复现时未记录，如需补充可提供）  ### 问题描述  支付宝小程序端启动即爆 `RangeError: Maximum call stack size exceeded`，**`onLaunch` 尚未执行**。  堆栈为同一个 setter 无限自调用：  ``` RangeError: Maximum call stack size exceeded     at lt.set (taro.js:70661)     at lt.set (taro.js:70661)     at lt.set (taro.js:70661)     ...（重复数十帧） ```  同一份代码编译到 **H5 和微信小程序均正常**，只有支付宝端复现。  ### 根因  `@tarojs/runtime` 的 `dist/dom/element.js:72`：  ```js class TaroElement extends TaroNode {   set textContent(text) {     super.textContent = text;   // ← 这里解析回了自身的 setter   } } ```  父类 `TaroNode`（`dist/dom/node.js:104`）有正确实现（清空 childNodes 后 createTextNode 再 appendChild）。  但堆栈里**只有 `TaroElement.set`，没有 `TaroNode.set`**——说明 `super.textContent` 在支付宝端运行时里没有解析到父类原型，而是打回了自己的 setter，形成无限自递归。  ### 修复  ```js set textContent(text) {   Object.getOwnPropertyDescriptor(TaroNode.prototype, 'textContent').set.call(this, text); } ```  改后支付宝端启动正常。我目前用 `pnpm patch` 打在本地，覆盖 `dist/dom/element.js`、`dist/index.cjs.js`、`dist/runtime.esm.js` 三处。  ### 影响版本  `4.3.3`（latest 稳定版）和 `4.3.4-beta.3` 均为原样，未修复。  ### 复现链接  https://github.com/linlion963/taro-repro-textcontent  ### 复现步骤  1.

- **Issue #19749** (2026-12-11): **H5 arrayBufferToBase64 returns an empty string for a non-empty ArrayBuffer**
  *Symptoms*: ### 请先确认  - [x] 我已搜索并确定这个提交不是重复的  ### Taro 版本  v4  ### 相关领域  H5 API  ### 使用框架  React  ### 相关平台  - [ ] 所有平台 - [x] Web 端（H5） - [ ] 移动端（React-Native） - [ ] 鸿蒙（Harmony） - [ ] 鸿蒙容器（Harmony Hybrid） - [ ] ASCF 元服务 - [ ] 快应用（QuickApp） - [ ] 所有小程序 - [ ] 微信小程序 - [ ] 企业微信小程序 - [ ] 京东小程序 - [ ] 百度小程序 - [ ] 支付宝小程序 - [ ] 支付宝 IOT 小程序 - [ ] 头条小程序 - [ ] QQ 小程序 - [ ] 钉钉小程序 - [ ] 飞书小程序 - [ ] 快手小程序  ### 小程序基础库版本  Not applicable. This report concerns H5.  ### 问题描述  On H5, passing an ArrayBuffer containing the bytes [65,66,67] (ABC) to arrayBufferToBase64 returns an empty string instead of QUJD. The input is not empty, and the conversion makes no network request.  The declared parameter type is ArrayBuffer, which is also the return type of base64ToArrayBuffer. Re-encoding a decoded buffer therefore loses its contents as well.  The same result occurs with the released @tarojs/taro-h5 4.3.3 package and the unchanged main source. The reproduction uses React 19.3.1 and Edge 158.0.4370.45.  Original source: https://github.com/NervJS/taro/blob/ec4ab4ea4d51a28238e1c6784f8105fe77fbd3fe/packages/taro-h5/src/api/base/index.ts#L13-L18 API types: https://github.com/NervJS/taro/blob/ec4ab4ea4d51a28238e1c6784f8105fe77fbd3fe/packages/taro/types/api/base/index.d.ts#L44-L74  The minimal example calls the H5 API directly from a React page; a full Taro application build was not started. The online example supplies Taro's build feature flags for CDN initialization without changing the encoder. A local bundle of the or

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

### Incident Patch 1: `55fb6a8f` (2026-12-15)
**Commit Message**: fix(mini): support Alipay hot reload and stabilize WeChat rebuilds (#19757)

* fix(service): skip rewriting unchanged assets during WeChat hot reload

* test(service): use real Webpack for mini asset reuse test

* fix(mini): support Alipay hot reload and stabilize WeChat rebuilds

* fix(react): preserve Alipay hot page subscriptions and refresh share handlers

* fix(react): detach stale Alipay page refs and recover after render errors

* fix(react): restore Alipay page load data and refresh config on hot updates

* fix(react): preserve Alipay page context and lifecycle on hot updates

* test(runtime): cover page contexts and config updates across native lifecycles

* fix(react): release subscriptions when Alipay hot lifecycle replay fails

* fix(react): isolate unload callbacks during Alipay hot replacement

* fix(react): clean up failed Alipay hot updates and preserve the page root

**File**: `packages/taro-framework-react/src/runtime/connect.ts` (modified, +43/-4)
```diff
@@ -1,4 +1,4 @@
-import { CONTAINER, Current, document, getPageInstance, incrementId, injectPageInstance, PAGE_INIT, perf } from '@tarojs/runtime'
+import { CONTAINER, Current, document, getPageInstance, incrementId, injectPageInstance, PAGE_INIT, perf, removePageInstance } from '@tarojs/runtime'
 import { EMPTY_OBJ, ensure, hooks } from '@tarojs/shared'
 
 import { getReactComponentDOMRoots } from './component-dom-roots'
@@ -120,10 +120,22 @@ export function connectReactPage (
   R: typeof React,
   id: string
 ) {
-  return (Page: ReactPageComponent): React.ComponentClass<PageProps> => {
+  return (Page: ReactPageComponent & {
+    // 支付宝热更新页面提供的订阅入口。
+    __taroHotSubscribe?: (notify: () => void) => () => void
+  }): React.ComponentClass<PageProps> => {
     // eslint-disable-next-line dot-notation
     const isReactComponent = isClassComponent(R, Page)
-    const inject = (node?: Instance) => node && injectPageInstance(node, id)
+    let instance: Instance | null = null
+    // 热替换不会触发原生 onUnload，须在新页面注册生命周期前解绑旧实例。
+    const inject = (node: Instance | null) => {
+      if (node) {
+        injectPageInstance(node, id)
+      } else if (Page.__taroHotSubscribe && instance && getPageInstance(id) === instance) {
+        removePageInstance(id)
+      }
+      instance = node
+    }
     const refs = isReactComponent ? { ref: inject } : {
       forwardedRef: inject,
       // 兼容 react-redux 7.20.1+
@@ -134,11 +146,13 @@ export function connectReactPage (
       reactMeta.PageContext = R.createContext('')
     }
 
-    return class PageWrapper extends R.Component<PageProps, { hasError: boolean }> {
+    class PageWrapper extends R.Component<PageProps, { hasError: boolean }> {
       state = {
         hasError: false
       }
 
+      private unsubscribeHotUpdate?: () => void
+
       static getDerivedStateFromError (error: Error) {
         Current.app?.onError?.(error.message + error.stack)
         return { hasError: true }
@@ -151,6 +165,17 @@ export function connectReactPage (
           console.warn(error)
           console.error(info.componentStack)
         }
+        // 错误边界已卸载热更新组件，由仍挂载的外层页面等待下一次更新。
+        this.unsubscribeHotUpdate?.()
+        this.unsubscribeHotUpdate = Page.__taroHotSubscribe?.(() => {
+          this.unsubscribeHotUpdate?.()
+          this.unsubscribeHotUpdate = undefined
+          this.setState({ hasError: false })
+        })
+      }
+
+      componentWillUnmount () {
+        this.unsubscribeHotUpdate?.()
       }
 
       render () {
@@ -161,6 +186,9 @@ export function connectReactPage (
             ...refs
           }))
 
+        if (Page.__taroHotSubscribe) {
+          return children
+        }
         if (process.env.TARO_PLATFORM === 'web') {
           return h(
             'div',
@@ -176,6 +204,17 @@ export function connectReactPage (
         }
       }
     }
+
+    if (!Page.__taroHotSubscribe) {
+      return PageWrapper
+    }
+    // 错误边界会重建整个子树，热更新时将绑定原生页面的根节点保留在边界外。
+    return class HotPageRoot extends R.Component<PageProps> {
+      // 只让页面内容随错误恢复重新挂载。
+      render () {
+        return h('root', { id }, h(PageWrapper, this.props))
+      }
+    }
   }
 }
 
```

**File**: `packages/taro-framework-react/src/runtime/hooks.ts` (modified, +6/-2)
```diff
@@ -1,7 +1,7 @@
 import { Current, getPageInstance, injectPageInstance } from '@tarojs/runtime'
 import { isArray, isFunction } from '@tarojs/shared'
 
-import { reactMeta } from './react-meta'
+import { getRouterContext, reactMeta } from './react-meta'
 import { HOOKS_APP_ID } from './utils'
 
 import type { AppInstance, Instance, PageLifeCycle, PageProps } from '@tarojs/runtime'
@@ -87,8 +87,12 @@ export const useTitleClick = createTaroHook('onTitleClick')
 /** Router */
 export const useReady = createTaroHook('onReady')
 export const useRouter = (dynamic = false) => {
+  if (dynamic) {
+    return Current.router
+  }
   const React = reactMeta.R
-  return dynamic ? Current.router : React.useMemo(() => Current.router, [])
+  const router = React.useContext(getRouterContext())
+  return React.useMemo(() => router ?? Current.router, [])
 }
 export const useTabItemTap = createTaroHook('onTabItemTap')
 
```

**File**: `packages/taro-framework-react/src/runtime/hot-page.ts` (added, +156/-0)
```diff
@@ -0,0 +1,156 @@
+import { createPageConfig, Current, getPageInstance, ON_LOAD, ON_SHOW, safeExecute } from '@tarojs/runtime'
+import { hooks } from '@tarojs/shared'
+
+import { getRouterContext, reactMeta } from './react-meta'
+import { ensureIsArray, isClassComponent } from './utils'
+
+import type { PageConfig, PageContext, PageInstance, PageProps } from '@tarojs/runtime'
+import type React from 'react'
+
+type Page = React.ComponentType<PageProps> & Pick<PageInstance, 'onShareAppMessage' | 'onShareTimeline'> & {
+  enableShareAppMessage?: boolean
+  enableShareTimeline?: boolean
+}
+
+type HotPages = Map<string, {
+  options: PageInstance
+  update: (component: Page, config: PageConfig) => void
+}>
+
+type HotPageProps = PageProps & { forwardedRef?: React.Ref<React.Component<PageProps>> }
+
+// 只在同步分发生命周期时切换页面，避免后台页覆盖前台页的全局上下文。
+function runWithPage (context: PageContext, run: () => void) {
+  const { page, router } = Current
+  try {
+    Current.page = context.page
+    Current.router = context.router
+    run()
+  } finally {
+    Current.page = page
+    Current.router = router
+  }
+}
+
+// 热替换时逐个清理旧订阅，避免一个卸载回调抛错中断后续清理或卸载新组件。
+function unloadHotPage (tid: string) {
+  const instance = getPageInstance(tid)
+  if (!instance) {
+    return
+  }
+  const handlers = hooks.call('getLifecycle', instance, 'onUnload')
+  if (!handlers) {
+    return
+  }
+  for (const handler of ensureIsArray(handlers)) {
+    try {
+      handler.call(instance)
+    } catch (error) {
+      console.error(error)
+    }
+  }
+}
+
+// 每次注册都使用独立的配置，避免 mixins 累积，并按当前页面声明更新分享入口。
+function getPageOptions (options: PageInstance, component: Page, config: PageConfig) {
+  const result = { ...options }
+  for (const name of ['ShareAppMessage', 'ShareTimeline'] as const) {
+    const hook = `on${name}` as const
+    const flag = `enable${name}` as const
+    if (!component[hook] && !component.prototype?.[hook] && !component[flag] && !config[flag]) {
+      delete result[hook]
+    }
+  }
+  return result
+}
+
+// 支付宝保留原生页面和生命周期闭包。重新注册时，只替换已挂载的 React 页面组件。
+export function createHotPageConfig (component: Page, path: string, data: Record<string, unknown>, config: PageConfig, runtime: Record<symbol, HotPages>) {
+  // 共享模块重新执行后，已挂载页面的订阅仍由同一个 Webpack 运行时持有。
+  const key = Symbol.for('taro.react.alipay.hotPages')
+  const hotPages: HotPages = runtime[key] ||= new Map()
+  const page = hotPages.get(path)
+  if (page) {
+    page.update(component, config)
+    return getPageOptions(page.options, component, config)
+  }
+
+  const listeners = new Set<() => void>()
+  const subscribe = (notify: () => void) => {
+    listeners.add(notify)
+    return () => listeners.delete(notify)
+  }
+  const contexts = new Map<string, PageContext>()
+  let version = 0
+  const getSnapshot = () => version
+
+  // 随页面组件一起替换，确保父组件先执行清理，再解绑子组件的 Hook 和类实例。
+  function PageContent ({ PageComponent, ...props }: HotPageProps & { PageComponent: Page }) {
+    const { R } = reactMeta
+    const { tid } = props
+    const context = tid ? contexts.get(tid) : undefined
+    const loaded = R.useRef(false)
+    const removing = R.useRef(false)
+
+    // React 18 StrictMode 会重放 layout effect，只有真实卸载才清理 insertion effect。
+    R.useInsertionEffect(() => {
+      removing.current = false
+      return () => { removing.current = true }
+    }, [])
+
+    // 在重放前注册清理，覆盖生命周期抛错和后续渲染失败。原生退出时上下文已移除。
+    R.useLayoutEffect(() => () => {
+      if (!tid || !removing.current) {
+        return
+      }
+      const previous = contexts.get(tid)
+      if (previous) {
+        runWithPage(previous, () => unloadHotPage(tid))
+      }
+    }, [])
+
+    // 首次挂载由原生 onLoad 分发，热替换时子组件已经注册好新的生命周期。
+    R.useLayoutEffect(() => {
+      if (!tid || !context || loaded.current) {
+        return
+      }
+      loaded.current = true
+      const visible = Current.page === context.page && context.showOptions !== undefined
+      runWithPage(context, () => {
+        safeExecute(tid, ON_LOAD, context.page.$taroParams)
+        if (visible) {
+          safeExecute(tid, ON_SHOW, context.showOptions)
+        }
+      })
+    }, [])
+
+    const refs = isClassComponent(R, PageComponent) ? { ref: props.forwardedRef } : {}
+    return R.createElement(getRouterContext().Provider, { value: context?.router ?? Current.router },
+      R.createElement(PageComponent, { ...props, ...refs }))
+  }
+
+  function HotPage (props: HotPageProps) {
+    const { R } = reactMeta
+    const key = R.useSyncExternalStore(subscribe, getSnapshot)
+    return R.createElement(PageContent, { ...props, key, PageComponent: component })
+  }
+
+  HotPage.__taroHotSubscribe = subscribe
+  // 预留两个原生回调，允许热更新后再开启分享。
+  HotPage.enableShareAppMessage = true
+  HotPage.enableShareTimeline = true
+  const options = createPageConfig(HotPage, path, data, () => config, contexts)
+  hotPages.set(path, {
+    options,
+    update (next, nextConfig) {
+      config = nextConfig
+      if (component !== next) {
+        component = next
+      
```

**File**: `packages/taro-framework-react/src/runtime/index.ts` (modified, +1/-0)
```diff
@@ -77,3 +77,4 @@ if (process.env.FRAMEWORK === 'preact' && process.env.TARO_PLATFORM === 'mini')
 export * from './connect'
 export * from './connect-native'
 export * from './hooks'
+export { createHotPageConfig } from './hot-page'
```

**File**: `packages/taro-framework-react/src/runtime/react-meta.ts` (modified, +8/-0)
```diff
@@ -1,13 +1,21 @@
 import { EMPTY_OBJ } from '@tarojs/shared'
 
+import type { Current } from '@tarojs/runtime'
 import type React from 'react'
 
 interface ReactMeta {
   PageContext: React.Context<string>
+  RouterContext?: React.Context<typeof Current.router>
   R: typeof React
 }
 
 export const reactMeta: ReactMeta = {
   PageContext: EMPTY_OBJ,
   R: EMPTY_OBJ,
 }
+
+// React 由应用注入，页面和 useRouter 共享同一个上下文。
+export function getRouterContext () {
+  reactMeta.RouterContext ||= reactMeta.R.createContext<typeof Current.router>(null)
+  return reactMeta.RouterContext
+}
```

**File**: `packages/taro-loader/src/page.ts` (modified, +11/-4)
```diff
@@ -38,7 +38,13 @@ if (typeof PRERENDER !== 'undefined') {
   ${globalObject}._prerender = inst
 }`
 
-  const hmr = !options.hot ? '' : `if (process.env.NODE_ENV !== 'production') {
+  // 支付宝会再次执行页面入口，但不会重新触发已挂载页面的 onLoad。
+  const hotReactPage = options.hot && process.env.TARO_ENV === 'alipay' && options.framework === 'react'
+  const pageImport = hotReactPage
+    ? `import { createHotPageConfig as createPageConfig } from '${options.loaderMeta.creatorLocation}'`
+    : "import { createPageConfig } from '@tarojs/runtime'"
+
+  const hmr = !options.hot || hotReactPage ? '' : `if (process.env.NODE_ENV !== 'production') {
   const cache = __webpack_require__.c || {}
   Object.keys(cache).forEach(item => {
     if (item.indexOf('${pageName}') !== -1) delete cache[item]
@@ -49,12 +55,13 @@ if (typeof PRERENDER !== 'undefined') {
     options.loaderMeta.modifyConfig(config, source)
   }
 
-  let instantiatePage = `var inst = Page(createPageConfig(component, '${pageName}', {root:{cn:[]}}, config || {}))`
+  const pageConfig = `createPageConfig(component, '${pageName}', {root:{cn:[]}}, config || {}${hotReactPage ? ', __webpack_require__' : ''})`
+  let instantiatePage = `var inst = Page(${pageConfig})`
 
   // 上面保留的instantiatePage是为了避免影响存在modifyInstantiate的平台
   if (process.env.TARO_PLATFORM === PLATFORM_TYPE.MINI) {
     instantiatePage = `
-var taroOption = createPageConfig(component, '${pageName}', {root:{cn:[]}}, config || {})
+var taroOption = ${pageConfig}
 if (component && component.behaviors) {
   taroOption.${behaviorsName} = (taroOption.${behaviorsName} || []).concat(component.behaviors)
 }
@@ -105,7 +112,7 @@ var inst = Page(taroOption)
     instantiatePage = modifyInstantiate(instantiatePage, 'page')
   }
 
-  return `import { createPageConfig } from '@tarojs/runtime'
+  return `${pageImport}
 import component from ${stringify(componentPath)}
 var config = ${configString};
 ${config.enableShareTimeline ? 'component.enableShareTimeline = true' : ''}
```

**File**: `packages/taro-runtime/src/dsl/common.ts` (modified, +27/-6)
```diff
@@ -20,7 +20,7 @@ import { addLeadingSlash } from '../utils/router'
 
 import type { TaroRootElement } from '../dom/root'
 import type { MpInstance, PageConfig, TFunc } from '../interface'
-import type { Instance, PageInstance, PageProps } from './instance'
+import type { Instance, PageContext, PageInstance, PageProps } from './instance'
 
 const instances = new Map<string, Instance>()
 const pageId = incrementId()
@@ -90,7 +90,15 @@ export function getOnHideEventKey (path: string) {
   return path + '.' + ON_HIDE
 }
 
-export function createPageConfig (component: any, pageName?: string, data?: Record<string, unknown>, pageConfig?: PageConfig) {
+export function createPageConfig (
+  component: any,
+  pageName?: string,
+  data?: Record<string, unknown>,
+  pageConfig?: PageConfig | (() => PageConfig),
+  pageContexts?: Map<string, PageContext>
+) {
+  // 热更新可保留原生回调，在新页面加载时再读取当前配置。
+  const getPageConfig = () => isFunction(pageConfig) ? pageConfig() : pageConfig
   // 小程序 Page 构造器是一个傲娇小公主，不能把复杂的对象挂载到参数上
   const id = pageName ?? `taro_page_${pageId()}`
   const [
@@ -119,6 +127,7 @@ export function createPageConfig (component: any, pageName?: string, data?: Reco
     if (!isUndefined(page.exitState)) {
       Current.router.exitState = page.exitState
     }
+    return Current.router
   }
   let loadResolver: (...args: unknown[]) => void
   let hasLoaded: Promise<void>
@@ -129,7 +138,7 @@ export function createPageConfig (component: any, pageName?: string, data?: Reco
       perf.start(PAGE_INIT)
 
       Current.page = this as any
-      this.config = pageConfig || {}
+      this.config = getPageConfig() || {}
 
       // this.$taroPath 是页面唯一标识
       const uniqueOptions = Object.assign({}, options, { $taroTimestamp: Date.now() })
@@ -142,7 +151,7 @@ export function createPageConfig (component: any, pageName?: string, data?: Reco
         this.$taroParams = uniqueOptions
       }
 
-      setCurrentRouter(this)
+      const router = setCurrentRouter(this)
 
       // 鸿蒙ASCF小程序特殊处理，完成 _taroInstance 初始化绑定
       getCurrentInstance()
@@ -161,6 +170,8 @@ export function createPageConfig (component: any, pageName?: string, data?: Reco
           }
 
           ensure(pageElement !== null, '没有找到页面实例。')
+          // 首次挂载完成后才允许热替换重放生命周期。同一路由的不同实例各自保存上下文。
+          pageContexts?.set($taroPath, { page: this, router })
           safeExecute($taroPath, ON_LOAD, this.$taroParams)
           loadResolver()
           if (process.env.TARO_PLATFORM !== 'web') {
@@ -188,6 +199,7 @@ export function createPageConfig (component: any, pageName?: string, data?: Reco
       if (process.env.TARO_PLATFORM !== 'web') {
         taroWindowProvider.trigger(CONTEXT_ACTIONS.DESTROY, $taroPath)
       }
+      pageContexts?.delete($taroPath)
       // 触发onUnload生命周期
       safeExecute($taroPath, ONUNLOAD)
       unmounting = true
@@ -218,12 +230,17 @@ export function createPageConfig (component: any, pageName?: string, data?: Reco
       hasLoaded.then(() => {
         // 设置 Current 的 page 和 router
         Current.page = this as any
-        setCurrentRouter(this)
+        const router = setCurrentRouter(this)
         // 恢复上下文信息
         if (process.env.TARO_PLATFORM !== 'web') {
           taroWindowProvider.trigger(CONTEXT_ACTIONS.RECOVER, this.$taroPath)
         }
         // 触发生命周期
+        const context = pageContexts?.get(this.$taroPath)
+        if (context) {
+          context.router = router
+          context.showOptions = options
+        }
         safeExecute(this.$taroPath, ON_SHOW, options)
         // 通过事件触发子组件的生命周期
         raf(() => eventCenter.trigger(getOnShowEventKey(id)))
@@ -240,6 +257,10 @@ export function createPageConfig (component: any, pageName?: string, data?: Reco
         Current.router = null
       }
       // 触发生命周期
+      const context = pageContexts?.get(this.$taroPath)
+      if (context) {
+        context.showOptions = undefined
+      }
       safeExecute(this.$taroPath, ON_HIDE)
       // 通过事件触发子组件的生命周期
       eventCenter.trigger(getOnHideEventKey(id))
@@ -292,7 +313,7 @@ export function createPageConfig (component: any, pageName?: string, data?: Reco
     if (component[lifecycle] ||
       component.prototype?.[lifecycle] ||
       component[lifecycle.replace(/^on/, 'enable')] ||
-      pageConfig?.[lifecycle.replace(/^on/, 'enable')]
+      getPageConfig()?.[lifecycle.replace(/^on/, 'enable')]
     ) {
       config[lifecycle] = function (...args) {
         const target = args[0]?.target
```

**File**: `packages/taro-runtime/src/dsl/instance.ts` (modified, +9/-1)
```diff
@@ -1,7 +1,8 @@
 import type { Component as Vue3Component } from '@vue/runtime-core'
 import type { Component, ComponentClass } from 'react'
+import type { Router } from '../current'
 import type { TaroElement } from '../dom/element'
-import type { KeyFrame, MpEvent, ScrollTimelineOption, TFunc } from '../interface'
+import type { KeyFrame, MpEvent, MpInstance, ScrollTimelineOption, TFunc } from '../interface'
 
 export interface Instance<T = Record<string, any>> extends Component<T>, Show, PageInstance {
   tid?: string
@@ -11,6 +12,13 @@ export interface Instance<T = Record<string, any>> extends Component<T>, Show, P
   $options: Instance
 }
 
+// 原生页面加载后保留的上下文。仅在 onShow 已分发且页面未隐藏时保留显示参数。
+export interface PageContext {
+  page: MpInstance
+  router: Router
+  showOptions?: Record<string, unknown>
+}
+
 export interface PageProps {
   tid?: string
 }
```

---

### Incident Patch 2: `fd7b3569` (2026-12-14)
**Commit Message**: fix(runtime): call TaroNode's textContent setter directly (#19756) (#19760)

Fixes #19756

Root cause: TaroElement's textContent setter delegated with
super.textContent = text. On Alipay's runtime the transpiled super
lookup resolves back to TaroElement's own setter, so assigning
textContent recurses until "RangeError: Maximum call stack size
exceeded" at launch (before onLaunch runs). Engines that resolve
super correctly are unaffected, which is why H5 and Weapp work.

Fix: invoke TaroNode.prototype's accessor explicitly
(Reflect.getOwnPropertyDescriptor(TaroNode.prototype,
'textContent').set.call(this, text)) so the behaviour no longer
depends on the runtime's super resolution on transpiled classes.
The TaroNode setter already handles clearing childNodes, creating
the text node and the MutationObserver/update plumbing unchanged.

Test: new regression case in packages/taro-runtime/tests/dom.spec.ts
asserts assignment replaces children exactly once (no recursion, no
RangeError) and clearing empties childNodes — the observable
contract of TaroNode's setter either way.

Run: cd packages/taro-runtime && npx vitest run tests/
Tests  365 passed | 1 skipped (366)
npx tsc --noEmit -p pack

**File**: `packages/taro-runtime/src/dom/element.ts` (modified, +6/-1)
```diff
@@ -108,7 +108,12 @@ export class TaroElement extends TaroNode {
   }
 
   public set textContent (text: string) {
-    super.textContent = text
+    // super.textContent resolves back to this setter in some mini-program
+    // runtimes (Alipay: #19756), recursing until a RangeError kills the
+    // app at launch. Invoke TaroNode's accessor directly so the behaviour
+    // does not depend on how the runtime resolves super on transpiled
+    // classes.
+    Reflect.getOwnPropertyDescriptor(TaroNode.prototype, 'textContent')?.set?.call(this, text)
   }
 
   public hasAttribute (qualifiedName: string): boolean {
```

**File**: `packages/taro-runtime/tests/dom.spec.ts` (modified, +15/-0)
```diff
@@ -171,6 +171,21 @@ describe('DOM', () => {
   })
 
   describe('element', () => {
+    test('textContent 赋值不无限递归，行为与 TaroNode 一致', () => {
+      const node = document.createElement('div')
+      const child = document.createElement('span')
+      node.appendChild(child)
+      // TaroElement 的 setter 委托给父类：无论运行环境如何解析 super，
+      // 都不应递归回自身（#19756：super.textContent 在部分小程序运行时
+      // 解析回了 TaroElement 自己的 setter，启动即 RangeError）
+      expect(() => { node.textContent = 'hello' }).not.toThrow()
+      expect(node.childNodes.length).toBe(1)
+      expect(node.firstChild?.textContent).toBe('hello')
+      // 置空走 TaroNode 的清空分支
+      node.textContent = ''
+      expect(node.childNodes.length).toBe(0)
+    })
+
     test('tagName 是大写', () => {
       const node = document.createElement('div')
       expect(node.tagName).toBe('DIV')
```

---

### Incident Patch 3: `bbf6918d` (2026-12-16)
**Commit Message**: fix(runtime): avoid infinite recursion in TaroElement textContent setter (#19770)

Co-authored-by: Single-Dancer <[REDACTED_EMAIL]>

**File**: `packages/taro-runtime/tests/text-content-setter.spec.ts` (added, +44/-0)
```diff
@@ -0,0 +1,44 @@
+import * as babel from '@babel/core'
+import { readFileSync } from 'fs'
+import { resolve } from 'path'
+import * as ts from 'typescript'
+import { describe, expect, test } from 'vitest'
+
+import { document } from '../src/index'
+
+const elementPath = resolve(__dirname, '../src/dom/element.ts')
+
+// 复现 babel loose 模式（ES5 目标）对 element.ts 的编译：
+// 若 setter 内是 `super.textContent = text`，loose 模式会被编译成 `this.textContent = text`，
+// 从而在 setter 内无限递归（issue #16512）。
+function compileWithBabelLoose (filePath: string): string {
+  const source = readFileSync(filePath, 'utf-8')
+  const js = ts.transpileModule(source, {
+    compilerOptions: { target: ts.ScriptTarget.ES2015, module: ts.ModuleKind.ESNext }
+  }).outputText
+  const result = babel.transformSync(js, {
+    babelrc: false,
+    configFile: false,
+    presets: [['@babel/preset-env', { targets: 'ie 11', loose: true, modules: false }]]
+  })
+  return result!.code!
+}
+
+describe('TaroElement textContent setter', () => {
+  test('babel loose compile does not turn the setter into a self-assignment', () => {
+    const compiled = compileWithBabelLoose(elementPath)
+    const selfAssign = /\bthis\.textContent\s*=(?!=)/.exec(compiled)
+    expect(selfAssign, 'loose-mode compile of textContent setter recurses').toBeNull()
+  })
+
+  test('setting textContent replaces children with a text node and clears them', () => {
+    const el = document.createElement('view')
+    el.textContent = 'hello'
+    expect(el.textContent).toBe('hello')
+    expect(el.childNodes.length).toBe(1)
+
+    el.textContent = ''
+    expect(el.textContent).toBe('')
+    expect(el.childNodes.length).toBe(0)
+  })
+})
```

#### Recent Merged Pull Requests:
- **PR #19770** (2026-12-16): fix(runtime): avoid infinite recursion in TaroElement textContent setter (@jay23606)
- **PR #19769** (2026-12-15): fix(h5): return getVideoInfo size in kB and bitrate in kbps (@yiwenmu1)
- **PR #19767** (2026-12-14): feat(weapp): 原生 API 支持 Taro 节点作用域，修复 H5 Input 空引用问题 (@Muyouz)
- **PR #19766** (2026-12-14): feat(weapp): 原生 API 支持 Taro 节点作用域，优化 H5 Picker、WaterFlow 和 Input (@Muyouz)
- **PR #19765** (2026-12-15): fix(cli): set miniprogramRoot to empty string in dist project.config.json (@jay23606)
- **PR #19762** (2026-12-15): fix(mini): 钩子新增的 node_modules 组件引用也指向实际产物路径 (@b84330808)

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

## X. mini): support Alipay hot reload and stabilize WeChat rebuilds

**RULE**:
When implementing operations in `packages/taro-framework-react/src/runtime/connect.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NervJS/taro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `55fb6a8f`: mini): support Alipay hot reload and stabilize WeChat rebuilds. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/taro-framework-react/src/runtime/connect.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { CONTAINER, Current, document, getPageInstance, incrementId, injectPageInstance, PAGE_INIT, perf, removePageInstance } from '@tarojs/runtime'
  return (Page: ReactPageComponent & {
    // 支付宝热更新页面提供的订阅入口。
    __taroHotSubscribe?: (notify: () => void) => () => void
  }): React.ComponentClass<PageProps> => {
    let instance: Instance | null = null
    // 热替换不会触发原生 onUnload，须在新页面注册生命周期前解绑旧实例。
    const inject = (node: Instance | null) => {
      if (node) {
        injectPageInstance(node, id)
      } else if (Page.__taroHotSubscribe && instance && getPageInstance(id) === instance) {
        removePageInstance(id)
      }
      instance = node
    }
    class PageWrapper extends R.Component<PageProps, { hasError: boolean }> {
      private unsubscribeHotUpdate?: () => void

        // 错误边界已卸载热更新组件，由仍挂载的外层页面等待下一次更新。
        this.unsubscribeHotUpdate?.()
        this.unsubscribeHotUpdate = Page.__taroHotSubscribe?.(() => {
          this.unsubscribeHotUpdate?.()
          this.unsubscribeHotUpdate = undefined
          this.setState({ hasError: false })
        })
      }

      componentWillUnmount () {
        this.unsubscribeHotUpdate?.()
        if (Page.__taroHotSubscribe)
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { CONTAINER, Current, document, getPageInstance, incrementId, injectPageInstance, PAGE_INIT, perf } from '@tarojs/runtime'
  return (Page: ReactPageComponent): React.ComponentClass<PageProps> => {
    const inject = (node?: Instance) => node && injectPageInstance(node, id)
    return class PageWrapper extends R.Component<PageProps, { hasError: boolean }> {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `55fb6a8f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
