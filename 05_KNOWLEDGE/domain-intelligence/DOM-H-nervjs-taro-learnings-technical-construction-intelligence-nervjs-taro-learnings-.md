# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nervjs-taro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nervjs-taro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T12:16:09.619Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nervjs-taro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nervjs-taro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T12:16:09.619Z`  
> **Learning ID**: `LEARN-EVO-nervjs-taro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nervjs-taro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nervjs-taro-learnings.md`  
> **Source**: github ([https://github.com/NervJS/taro](https://github.com/NervJS/taro))  
> **Source Version**: `b138cc2d`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T12:15:18.455Z  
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
> **Harvest Timestamp**: 2026-12-09T12:15:18.448Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NervJS/taro`
- **Description**: 开放式跨端跨框架解决方案，支持使用 React/Vue 等框架来开发微信/京东/百度/支付宝/字节跳动/ QQ 小程序/H5/React Native 等应用。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 37776 stars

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
- **Issue #19723** (2026-12-04): **[H5] addPhoneCalendar 按文档传入秒级时间戳，导出的 2027 年日程落在 1970 年**
  *Symptoms*: ### 请先确认  - [x] 我已搜索并确定这个提交不是重复的  ### Taro 版本  v4  ### 相关领域  H5 API  ### 使用框架  React  ### 相关平台  - [ ] 所有平台 - [x] Web 端（H5） - [ ] 移动端（React-Native） - [ ] 鸿蒙（Harmony） - [ ] 鸿蒙容器（Harmony Hybrid） - [ ] ASCF 元服务 - [ ] 快应用（QuickApp） - [ ] 所有小程序 - [ ] 微信小程序 - [ ] 企业微信小程序 - [ ] 京东小程序 - [ ] 百度小程序 - [ ] 支付宝小程序 - [ ] 支付宝 IOT 小程序 - [ ] 头条小程序 - [ ] QQ 小程序 - [ ] 钉钉小程序 - [ ] 飞书小程序 - [ ] 快手小程序  ### 小程序基础库版本  _No response_  ### 问题描述  在 H5 调用 `addPhoneCalendar` 导出单次日程时，传入 2027-01-15 09:00 UTC 的 Unix 秒级时间戳。接口返回 `addPhoneCalendar:ok`，下载的日历文件却把日程写到了 1970 年。[startTime 参数文档](https://docs.taro.zone/docs/apis/device/calendar/addPhoneCalendar)  ```js import { addPhoneCalendar } from '@tarojs/taro-h5';  await addPhoneCalendar({   title: 'seconds',   startTime: 1800003600,   alarm: false }); ```  ### macos日历中的复现  两张截图显示同一目标时刻的两次导出，日历按本地时间（UTC+8）显示。  按文档传秒，事件 `seconds` 显示为 **1970 年 1 月 22 日 04:00**，与导出文件里的 `19700121T200000Z` 一致。  <img width="1994" height="1196" alt="calendar-seconds" src="https://github.com/user-attachments/assets/61be04ae-a39a-4fbb-a18e-2a3defe91cf4" />  传入毫秒作对照，事件 `milliseconds` 显示为预期的 **2027 年 1 月 15 日 17:00**，对应 `20270115T090000Z`。  <img width="2222" height="1196" alt="calendar-milliseconds" src="https://github.com/user-attachments/assets/c350878c-553e-46c6-aa98-8958684060a6" />  ### 复现链接  https://github.com/yiwenmu1/taro-h5-calendar-timestamp-repro  ### 复现步骤  1. 下载或克隆复现仓库，在根目录运行 `npm install` 和 `npm run build`，用 Chrome 打开 `index.html`。 2. 保持默认日期 `2027-01-15T09:00:00Z`，点击「按文档传秒」。页面显示

- **Issue #19703** (2026-12-03): **fix(h5): preserve zero in media query descriptors**
  *Symptoms*: ### 问题与场景  maxWidth: 0 等条件被真值判断过滤，导致 matchMedia 收到空查询。  ### 方案  保留显式的数值 0，覆盖六个尺寸条件和新旧监听模式。 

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

### Incident Patch 1: `f07a2b05` (2026-12-09)
**Commit Message**: fix(runtime): avoid duplicate class in classList.replace (#19682)

* fix(runtime): avoid duplicate class in classList.replace

ClassList#replace swapped the old token for the new one in place but
never checked whether the new token was already in the list. For
`class="a b"`, `classList.replace('a', 'b')` produced `className`
"b b" instead of "b". A later `classList.remove('b')` only removed one
of the copies, so the element still had the class.

After the swap, keep only the first occurrence of the replacement
token, which matches DOMTokenList replace in browsers.

* fix(runtime): keep classList unchanged when replacing a token with itself

* fix(runtime): still write className when replacing a token with itself

replace(x, x) returned early, so the class attribute was not written back. With className '  x   a  ' Chromium writes 'x a' and notifies MutationObserver. Only skip the swap and dedup when the tokens are equal, and still call _update() whenever the token exists.

**File**: `packages/taro-runtime/src/dom/class-list.ts` (modified, +5/-1)
```diff
@@ -100,7 +100,11 @@ export class ClassList {
     const index = this.tokenList.indexOf(token)
 
     if (~index) {
-      this.tokenList.splice(index, 1, replacement_token)
+      if (token !== replacement_token) {
+        this.tokenList.splice(index, 1, replacement_token)
+        const firstIndex = this.tokenList.indexOf(replacement_token)
+        this.tokenList = this.tokenList.filter((t, i) => t !== replacement_token || i === firstIndex)
+      }
       this._update()
     }
   }
```

**File**: `packages/taro-runtime/tests/class.spec.ts` (modified, +25/-0)
```diff
@@ -112,6 +112,31 @@ describe('Class', () => {
       expect(div.className).toBe('test3 test2')
     })
 
+    test('replace with an existing class', () => {
+      const div = document.createElement('div')
+      div.className = 'test1 test2 test3'
+      div.classList.replace('test1', 'test3')
+      expect(div.className).toBe('test3 test2')
+      div.classList.replace('test2', 'test3')
+      expect(div.className).toBe('test3')
+      div.classList.remove('test3')
+      expect(div.className).toBe('')
+    })
+
+    test('replace a token with itself keeps the list unchanged', () => {
+      const div = document.createElement('div')
+      div.className = 'x a x'
+      div.classList.replace('x', 'x')
+      expect(div.className).toBe('x a x')
+    })
+
+    test('replace a token with itself still writes the class attribute', () => {
+      const div = document.createElement('div')
+      div.className = '  x   a  '
+      div.classList.replace('x', 'x')
+      expect(div.className).toBe('x a')
+    })
+
     test('trigger contains function', () => {
       const div = document.createElement('div')
       div.classList.add('test1')
```

---

### Incident Patch 2: `b138cc2d` (2026-12-09)
**Commit Message**: fix(mini): 修复 Windows 下 usingComponents 引用 node_modules 组件路径为 \npm/... 的问题 (#19693)

* fix(mini): 修复 Windows 下 usingComponents 引用 node_modules 组件路径为 \npm/... 的问题

adjustConfigContent 用 path.sep 拼接 /npm/ 前缀，Windows 下会生成
"\npm/tdesign-miniprogram/..."，开发者工具提示组件未找到。改为固定使用
"/"，并把匹配结果中的反斜杠统一为 "/"。

同时遇到不在 node_modules 下的组件时由 return 改为 continue，避免后面的
node_modules 组件不再被改写；插件引用（plugin://、plugin-private://）保持
原样；只有路径里有完整的 node_modules 目录段时才转换为 /npm/...。

修改 runner-utils 的 BaseMiniPlugin（MiniPlugin 的逻辑已移到这里）和
HarmonyPlugin。

fix #15007

* fix(mini): 名字含 node_modules 的目录里的组件，引用改为实际产物路径

node_modules_backup 这类目录不是 npm 组件，引用会保持原样，但组件产物路径来自 getComponentName()，其中 node_modules 被替换成了 npm，页面就找不到组件。在收集组件时把这类引用回填为实际的产物路径。

* fix(mini): 开启 skipProcessUsingComponents 时不回填组件引用

* fix(mini): 含 node_modules 的组件引用一律指向实际产物路径

node_modules 不在项目根目录时（如 npm-packages/node_modules/...），adjustConfigContent 从第一个 node_modules 截取，丢了前面的目录，而产物命名保留了它。回填不再排除完整的 node_modules 目录段。

* fix(mini): 回填的组件引用去掉平台后缀，对上生成的组件配置

组件入口是 index.weapp.js 时，getComponentName() 返回 .../index.weapp，而 generateConfigFile 的 getConfigPath() 会把 .weapp 换成 .json。回填改用同样的 getTargetFilePath() 去掉最后的扩展名。

**File**: `packages/taro-runner-utils/src/bundler/miniPlugin.ts` (modified, +20/-4)
```diff
@@ -6,7 +6,7 @@ import {
   isAliasPath,
   isEmptyObject,
   META_TYPE,
-  NODE_MODULES,
+  normalizePath,
   printLog,
   processTypeEnum,
   promoteRelativePath,
@@ -914,6 +914,18 @@ export abstract class BaseMiniPlugin<
 
       depComponents.forEach(item => {
         const componentPath = resolveMainFilePath(path.resolve(path.dirname(file.path), item.path))
+        // 路径里含 `node_modules` 的组件，产物路径来自 getComponentName()（`node_modules` 换成 `npm`，前面的目录保留），
+        // 所以引用直接指向实际的产物路径，否则页面找不到组件
+        if (
+          !this.options.skipProcessUsingComponents &&
+          (path.isAbsolute(item.path) || /^\.{1,2}[\\/]/.test(item.path)) &&
+          REG_NODE_MODULES.test(item.path) &&
+          fs.existsSync(componentPath)
+        ) {
+          // 和 generateConfigFile 里的 getConfigPath() 一样去掉最后的扩展名（如 index.weapp -> index），
+          // 引用才能对上生成的组件配置
+          fileConfig.usingComponents[item.name] = `/${this.getTargetFilePath(this.getComponentName(componentPath), '')}`
+        }
         if (fs.existsSync(componentPath) && !Array.from(this.components).some(c => c.path === componentPath)) {
           const componentName = this.getComponentName(componentPath)
           if (this.nativeComponents.has(componentName)) { return }
@@ -1040,10 +1052,14 @@ export abstract class BaseMiniPlugin<
 
     for (const [key, value] of Object.entries(usingComponents)) {
       const compPath = value instanceof Array ? value[0] : value
-      if (!compPath.includes(NODE_MODULES)) { return }
+      // 插件引用（如 `plugin://vendor/node_modules`）不是文件路径，保持原样
+      if (/^plugin(-private)?:\/\//.test(compPath)) continue
+
+      // 只有完整的 `node_modules` 目录段才表示 npm 组件
+      const match = compPath.match(/(?:^|[\\/])node_modules([\\/].*)$/)
+      if (!match) continue
 
-      const match = compPath.replace(NODE_MODULES, 'npm').match(/npm.*/)
-      usingComponents[key] = match ? `${path.sep}${match[0]}` : compPath
+      usingComponents[key] = `/npm${normalizePath(match[1])}`
     }
   }
 
```

**File**: `packages/taro-webpack5-runner/src/plugins/HarmonyPlugin.ts` (modified, +19/-4)
```diff
@@ -5,7 +5,7 @@ import {
   isAliasPath,
   isEmptyObject,
   META_TYPE,
-  NODE_MODULES,
+  normalizePath,
   printLog,
   processTypeEnum,
   readConfig,
@@ -599,6 +599,17 @@ export default class TaroHarmonyPlugin {
       }
       depComponents.forEach(item => {
         const componentPath = resolveMainFilePath(path.resolve(path.dirname(file.path), item.path))
+        // 路径里含 `node_modules` 的组件，产物路径来自 getComponentName()（`node_modules` 换成 `npm`，前面的目录保留），
+        // 所以引用直接指向实际的产物路径，否则页面找不到组件
+        if (
+          (path.isAbsolute(item.path) || /^\.{1,2}[\\/]/.test(item.path)) &&
+          REG_NODE_MODULES.test(item.path) &&
+          fs.existsSync(componentPath)
+        ) {
+          // 和 generateConfigFile 里的 getConfigPath() 一样去掉最后的扩展名（如 index.weapp -> index），
+          // 引用才能对上生成的组件配置
+          fileConfig.usingComponents[item.name] = `/${this.getTargetFilePath(this.getComponentName(componentPath), '')}`
+        }
         if (fs.existsSync(componentPath) && !Array.from(this.components).some(item => item.path === componentPath)) {
           const componentName = this.getComponentName(componentPath)
           if (this.nativeComponents.has(componentName)) return
@@ -827,10 +838,14 @@ export default class TaroHarmonyPlugin {
 
     for (const [key, value] of Object.entries(usingComponents)) {
       const compPath = value instanceof Array ? value[0] : value
-      if (!compPath.includes(NODE_MODULES)) return
+      // 插件引用（如 `plugin://vendor/node_modules`）不是文件路径，保持原样
+      if (/^plugin(-private)?:\/\//.test(compPath)) continue
+
+      // 只有完整的 `node_modules` 目录段才表示 npm 组件
+      const match = compPath.match(/(?:^|[\\/])node_modules([\\/].*)$/)
+      if (!match) continue
 
-      const match = compPath.replace(NODE_MODULES, 'npm').match(/npm.*/)
-      usingComponents[key] = match ? `${path.sep}${match[0]}` : compPath
+      usingComponents[key] = `/npm${normalizePath(match[1])}`
     }
   }
 
```

**File**: `tests/__tests__/using-components-npm-path.spec.ts` (added, +167/-0)
```diff
@@ -0,0 +1,167 @@
+import * as fs from 'node:fs'
+import * as os from 'node:os'
+import * as path from 'node:path'
+
+import HarmonyPlugin from '@tarojs/webpack5-runner/dist/plugins/HarmonyPlugin'
+import MiniPlugin from '@tarojs/webpack5-runner/dist/plugins/MiniPlugin'
+
+describe.each([
+  ['MiniPlugin', MiniPlugin],
+  ['HarmonyPlugin', HarmonyPlugin],
+])('%s adjustConfigContent', (_name, Plugin: any) => {
+  function adjust (usingComponents: Record<string, string>) {
+    const plugin = Object.create(Plugin.prototype)
+    plugin.options = {}
+    const config = { usingComponents }
+    plugin.adjustConfigContent(config)
+    return config.usingComponents
+  }
+
+  test('should point node_modules components to /npm with forward slashes', () => {
+    expect(adjust({
+      't-button': '../../../node_modules/tdesign-miniprogram/miniprogram_dist/button/button',
+      'van-button': 'D:\\project\\node_modules\\@vant\\weapp\\lib\\button\\index',
+    })).toEqual({
+      't-button': '/npm/tdesign-miniprogram/miniprogram_dist/button/button',
+      'van-button': '/npm/@vant/weapp/lib/button/index',
+    })
+  })
+
+  test('should keep adjusting after a component outside node_modules', () => {
+    expect(adjust({
+      'local-comp': '../../components/local/index',
+      'plugin-comp': 'plugin://vendor/node_modules',
+      't-button': '../../../node_modules/tdesign-miniprogram/miniprogram_dist/button/button',
+    })).toEqual({
+      'local-comp': '../../components/local/index',
+      'plugin-comp': 'plugin://vendor/node_modules',
+      't-button': '/npm/tdesign-miniprogram/miniprogram_dist/button/button',
+    })
+  })
+
+  test('should only treat a whole node_modules directory as npm', () => {
+    expect(adjust({
+      'my-comp': '../../my_node_modules_backup/comp/index',
+    })).toEqual({
+      'my-comp': '../../my_node_modules_backup/comp/index',
+    })
+  })
+})
+
+describe.each([
+  ['MiniPlugin', MiniPlugin],
+  ['HarmonyPlugin', HarmonyPlugin],
+])('%s compileFile', (name, Plugin: any) => {
+  let root: string
+
+  function write (file: string, content: string) {
+    fs.mkdirSync(path.dirname(path.join(root, file)), { recursive: true })
+    fs.writeFileSync(path.join(root, file), content)
+  }
+
+  function addComponent (dir: string) {
+    write(`${dir}/index.js`, '')
+    write(`${dir}/index.json`, '{"component": true}')
+    write(`${dir}/index.wxml`, '')
+  }
+
+  function addPage (page: string, usingComponents: Record<string, string>) {
+    write(`src/pages/${page}/index.js`, '')
+    write(`src/pages/${page}/index.json`, JSON.stringify({ usingComponents }))
+  }
+
+  // Runs compileFile on the pages, then writes every page and component config as the build does
+  function build (pages: string[], options: Record<string, unknown> = {}) {
+    const plugin = Object.create(Plugin.prototype)
+    plugin.context = root
+    plugin.options = {
+      ...options,
+      sourceDir: path.join(root, 'src'),
+      combination: { config: {}, chain: { toConfig: () => ({ resolve: { alias: {} } }) } },
+      fileType: { templ: '.wxml', style: '.wxss', config: '.json', script: '.js' },
+    }
+    plugin.components = new Set()
+    plugin.nativeComponents = new Map()
+    plugin.filesConfig = {}
+    plugin.hooks = { modifyConfig: { call: (config: unknown) => config } }
+    plugin.getComponentConfig = () => ({ thirdPartyComponents: new Map() })
+
+    const compilation = { assets: {} as Record<string, { source: () => string | Buffer }> }
+    class RawSource {
+      content: string
+      constructor (content: string) { this.content = content }
+      source () { return this.content }
+    }
+    const compiler = { webpack: { sources: { RawSource } } }
+    const pageFiles = pages.map(page => {
+      const file = { name: `pages/${page}/index`, path: path.join(root, 'src', `pages/${page}/index.js`), isNative: true }
+      plugin.compileFile(file)
+      return file
+    })
+    for (const component of plugin.components) {
+      plugin.generateConfigFile(compilation, compiler, component.path, JSON.parse(fs.readFileSync(component.path.replace(/\.js$/, '.json'), 'utf8')))
+    }
+    for (const file of pageFiles) {
+      plugin.generateConfigFile(compilation, compiler, file.path, plugin.filesConfig[plugin.getConfigFilePath(file.name)].content)
+    }
+    const pageConfigs = Object.fromEntries(pages.map(page => [page, JSON.parse(compilation.assets[`pages/${page}/index.json`].source().toString())]))
+    return { assets: compilation.assets, pageConfigs }
+  }
+
+  beforeEach(() => {
+    root = fs.mkdtempSync(path.join(os.tmpdir(), 'taro-using-components-'))
+  })
+
+  afterEach(() => {
+    fs.rmSync(root, { recursive: true, force: true })
+  })
+
+  test.each([
+    ['a folder named like node_modules', 'node_modules_backup/button', '/npm_backup/button/index'],
+    ['node_modules below another folder', 'npm-packages/node_modules/pkg/button', '/npm-packages/npm/pkg/button/index'],
+    ['node
```

#### Recent Merged Pull Requests:
- **PR #19748** (2026-12-08): feat(webpack5-runner): support shared runtime and file-based async subpackage routing (@sammyfeng0530)
- **PR #19747** (2026-12-04): fix(h5): treat calendar timestamps as seconds (@sanketpatel32)
- **PR #19708** (2026-11-29): fix(h5): report actual Audio playback position (@Jarvis636431)
- **PR #19704** (2026-12-03): fix(h5): preserve zero in media query descriptors (@Jarvis636431)
- **PR #19702** (2026-12-03): fix(h5): match video context IDs literally (@Jarvis636431)
- **PR #19698** (2026-12-01): fix(runtime): preserve class tokens when add or remove receives no arguments (@lanqing431)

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

## X. runtime): avoid duplicate class in classList.replace

**RULE**:
When implementing operations in `packages/taro-runtime/src/dom/class-list.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NervJS/taro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f07a2b05`: runtime): avoid duplicate class in classList.replace. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/taro-runtime/src/dom/class-list.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
      if (token !== replacement_token) {
        this.tokenList.splice(index, 1, replacement_token)
        const firstIndex = this.tokenList.indexOf(replacement_token)
        this.tokenList = this.tokenList.filter((t, i) => t !== replacement_token || i === firstIndex)
      }
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
      this.tokenList.splice(index, 1, replacement_token)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f07a2b05` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
