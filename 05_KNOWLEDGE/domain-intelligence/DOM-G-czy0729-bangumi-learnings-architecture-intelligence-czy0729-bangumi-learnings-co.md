# Domain G — Architecture Intelligence: Architecture Intelligence: czy0729-bangumi-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "czy0729-bangumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T22:03:24.597Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-czy0729-bangumi-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [czy0729-bangumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T22:03:24.597Z`  
> **Learning ID**: `LEARN-EVO-czy0729-bangumi-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), I (Content & Information Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from czy0729-bangumi-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/czy0729-bangumi-learnings.md`  
> **Source**: github ([https://github.com/czy0729/Bangumi](https://github.com/czy0729/Bangumi))  
> **Source Version**: `79f03783`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T22:03:14.103Z  
> **Learning ID**: `learn-github-czy0729-bangumi`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): czy0729/Bangumi

> **Canonical Artifact**: `07_PROJECT_LEARNING/czy0729-bangumi-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/czy0729/Bangumi](https://github.com/czy0729/Bangumi))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-13T22:03:14.096Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `czy0729/Bangumi`
- **Description**: :electron: An unofficial https://bgm.tv ui first app client for Android and iOS, built with React Native. 一个无广告、以爱好为驱动、不以盈利为目的、专门做 ACG 的类似豆瓣的追番记录，bgm.tv 第三方客户端。为移动端重新设计，内置大量加强的网页端难以实现的功能，且提供了相当的自定义选项。 目前已适配 iOS / Android。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json
- **Stars / Engagement**: 6341 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.storybook/utils.js`
```
/*
 * @Author: czy0729
 * @Date: 2023-11-02 15:05:50
 * @Last Modified by: czy0729
 * @Last Modified time: 2024-01-13 22:06:46
 */
export function parseUrlParams() {
  const params = new URLSearchParams(window.location.search)
  const result = {}

  for (const [key, value] of params) {
    result[key] = value
  }
  return result
}

```

### Core Architecture Module: `eslint-rules/utils.js`
```
/*
 * @Description: ESLint 规则共享工具，定义所有 "computed" theme 值和函数的白名单
 *
 * COMPUTED_PROPS: _. 上随主题变化的属性（如 _.colorBg, _.wind, _.isDark）
 * COMPUTED_FNS:   _. 上返回动态值的函数（如 _.select(), _.portrait()）
 *
 * 这些值/函数被 forbid-computed-in-create 和 require-computed-in-memo-styles 两个规则共享，
 * 用于判断样式是否依赖主题状态。
 */

const COMPUTED_PROPS = new Set([
  '_colorBg',
  '_colorDarkModeLevel1',
  '_colorDarkModeLevel1Hex',
  '_colorDarkModeLevel1Raw',
  '_colorDarkModeLevel2',
  '_colorPlain',
  '_colorPlainHex',
  '_colorPlainRaw',
  '_colorWait',
  'autoColorScheme',
  'baseFontStyle',
  'colorAsk',
  'colorAvatar',
  'colorBg',
  'colorBgRaw',
  'colorBid',
  'colorBorder',
  'colorDanger',
  'colorDarkModeLevel1',
  'colorDarkModeLevel1Hex',
  'colorDarkModeLevel1Raw',
  'colorDarkModeLevel2',
  'colorDarkModeLevel2Raw',
  'colorDepthAsk',
  'colorDepthBid',
  'colorDesc',
  'colorDisabled',
  'colorHighLight',
  'colorIcon',
  'colorMain',
  'colorMainLight',
  'colorPlain',
  'colorPlainHex',
  'colorPlainRaw',
  'colorPrimary',
  'colorSub',
  'colorSuccess',
  'colorTinygrailActive',
  'colorTinygrailBg',
  'colorTinygrailBorder',
  'colorTinygrailContainer',
  'colorTinygrailContainerHex',
  'colorTinygrailIcon',
  'colorTinygrailPlain',
  'colorTinygrailPrimary',
  'colorTinygrailText',
  'colorTitle',
  'colorTitleRaw',
  'colorWait',
  'colorWarning',
  'colorYellow',
  'container',
  'customFontFamily',
  'deepDark',
  'fontBoldFamily',
  'fontBoldStyle',
  'fontFamily',
  'fontSize10',
  'fontSize11',
  'fontSize12',
  'fontSize13',
  'fontSize14',
  'fontSize15',
  'fontSize16',
  'fontSize17',
  'fontSize18',
  'fontSize19',
  'fontSize20',
  'fontSize21',
  'fontSize22',
  'fontSize23',
  'fontSize24',
  'fontSize25',
  'fontSize26',
  'fontSize27',
  'fontSize28',
  'fontSize29',
  'fontSize30',
  'fontSize31',
  'fontSize32',
  'fontSize33',
  'fontSize34',
  'fontSize35',
  'fontSize36',
  'fontSize37',
  'fontSize38',
  'fontSize39',
  'fontSize40',
  'fontSize41',
  'fontSize42',
  'fontSize43',
  'fontSize44',
  'fontSize45',
  'fontSize46',
  'fontSize47',
  'fontSize48',
  'fontSize49',
  'fontSize50',
  'fontSize51',
  'fontSize52',
  'fontSize53',
  'fontSize54',
  'fontSize6',
  'fontSize64',
  'fontSize7',
  'fontSize72',
  'fontSize8',
  'fontSize80',
  'fontSize9',
  'fontSize96',
  'fontSizeAdjust',
  'fontStyle',
  'isDark',
  'isGreen',
  'isLandscape',
  'isMobileLanscape',
  'isTinygrailDark',
  'isWeb',
  'landscapeWind',
  'landscapeWindSm',
  'landscapeWindow',
  'landscapeWindowSm',
  'letterSpacing',
  'mode',
  'orientation',
  'parallaxImageHeight',
  'tinygrailMode',
  'tinygrailThemeMode',
  'wind',
  'windSm',
  'window',
  'windowSm',
  'wsaLayoutChanged'
])

const COMPUTED_FNS = new Set(['deep', 'grid', 'num', 'portrait', 'select'])

module.exports = { COMPUTED_PROPS, COMPUTED_FNS }

```

### Core Architecture Module: `jest/mocks/expo-modules-core.js`
```
/*
 * @Author: czy0729
 * @Date: 2026-09-06 18:27:36
 * @Last Modified by:   czy0729
 * @Last Modified time: 2026-09-06 18:27:36
 */
module.exports = {
  requireNativeModule: jest.fn(() => ({})),
  requireOptionalNativeModule: jest.fn(() => ({}))
}

```

### Core Architecture Module: `scripts/babel-plugin-rerender.js`
```
/*
 * @Author: czy0729
 * @Date: 2026-12-08
 * @Last Modified by: czy0729
 * @Last Modified time: 2026-12-12 05:17:20
 *
 * 编译期按文件路径推导组件名, 注入 useRenderTrace / rtProvide
 */
const COMPONENT_FILE = /\.(tsx|jsx)$/
const PLATFORM_SUFFIX = /\.(web|android|ios|native)$/
const NOISE_SEGMENTS = new Set(['index', 'screens', 'components'])
const WRAPPER_CALLEES = new Set(['observer', 'memo', 'forwardRef', 'o'])
const WRAPPER_MEMBERS = new Set(['observer', 'memo', 'forwardRef'])
const IGNORE_MARK = '@rt-ignore'
const IMPORT_SOURCE = '@utils/dev'
const SKIP_PARTS = ['/node_modules/', '/src/utils/dev/', '/components/@/', '.stories.']

function toPascalCase(segment) {
  return segment
    .split(/[-_\s]+/)
    .filter(Boolean)
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join('')
}

function deriveKey(filename) {
  const marker = '/src/'
  const index = filename.indexOf(marker)
  if (index < 0) return ''

  return filename
    .slice(index + marker.length)
    .replace(COMPONENT_FILE, '')
    .replace(PLATFORM_SUFFIX, '')
    .split('/')
    .filter(segment => segment && !NOISE_SEGMENTS.has(segment))
    .filter(segment => /^[A-Za-z0-9][\w-]*$/.test(segment))
    .map(toPascalCase)
    .join('.')
}

function isComponentName(name) {
  return typeof name === 'string' && /^[A-Z][a-zA-Z0-9]*$/.test(name) && !/^[A-Z]+$/.test(name)
}

/** 按文件路径判定页面/组件: screens 下除共享目录 `_` 外都算页面 (含页面内组件) */
function deriveLayer(relative) {
  if (!relative.startsWith('src/screens/')) return 'component'
  if (relative.startsWith('src/screens/_/')) return 'component'

  return 'page'
}

/** 文件名推导出的末段与组件名一致时不再追加后缀 */
function toKey(baseKey, name, total) {
  if (total <= 1) return baseKey

  const tail = baseKey.split('.').pop()
  if (tail && tail.toLowerCase() === name.toLowerCase()) return baseKey

  return `${baseKey}.${name}`
}

function isFn(node, t) {
  return (
    t.isFunctionExpression(node) ||
    t.isArrowFunctionExpression(node) ||
    t.isFunctionDeclaration(node)
  )
}

function isWrapperCallee(callee, t) {
  if (t.isIdentifier(callee)) return WRAPPER_CALLEES.has(callee.name)
  if (t.isMemberExpression(callee) && !callee.computed && t.isIdentifier(callee.property)) {
    return WRAPPER_MEMBERS.has(callee.property.name)
  }

  return false
}

function unwrapComponentPath(nodePath, t) {
  let current = nodePath
  while (current && current.node) {
    const node = current.node
    if (
      t.isTSAsExpression(node) ||
      t.isTSTypeAssertion(node) ||
      t.isTSNonNullExpression(node) ||
      t.isParenthesizedExpression(node)
    ) {
      current = current.get('expression')
      continue
    }

    if (t.isCallExpression(node) && isWrapperCallee(node.callee, t) && node.arguments.length) {
      current = current.get('arguments.0')
      continue
    }

    break
  }

  return current
}

function hasJSX(fnPath, t) {
  const body = fnPath.node.body
  if (t.isJSXElement(body) || t.isJSXFragment(body)) return true

  let found = false
  fnPath.traverse({
    Function(inner) {
      inner.skip()
    },
    JSXElement(elementPath) {
      found = true
      elementPath.stop()
    },
    JSXFragment(fragmentPath) {
      found = true
      fragmentPath.stop()
    }
  })

  return found
}

function hasIgnoreMark(node) {
  return (node.leadingComments || []).some(comment => comment.value.includes(IGNORE_MARK))
}

/** 忽略标记可能落在包裹组件的外层语句上 */
function isIgnored(fnPath) {
  let current = fnPath
  for (let depth = 0; depth < 4 && current; depth += 1) {
    if (hasIgnoreMark(current.node)) return true
    if (!current.parentPath) return false

    const type = current.parentPath.node.type
    if (
      type !== 'ExportNamedDeclaration' &&
      type !== 'ExportDefaultDeclaration' &&
      type !== 'VariableDeclaration'
    ) {
      return false
    }

    current = current.parentPath
  }

  return false
}

function hasTraceCall(node, t) {
  const body = node.body && node.body.body
  if (!Array.isArray(body)) return false

  return body.some(statement => {
    if (!t.isVariableDeclaration(statement)) return false

    return statement.declarations.some(
      decl =>
        decl.init &&
        t.isCallExpression(decl.init) &&
        t.isIdentifier(decl.init.callee, { name: 'useRenderTrace' })
    )
  })
}

function collectTargets(programPath, t) {
  const targets = []
  const seen = new Set()

  const add = (fnPath, name) => {
    const node = fnPath && fnPath.node
    if (!node || seen.has(node)) return
    if (!isFn(node, t) || node.async || node.generator) return
    if (!hasJSX(fnPath, t)) return

    seen.add(node)
    targets.push({ path: fnPath, name: name || 'Default' })
  }

  programPath.traverse({
    FunctionDeclaration(fnPath) {
      const name = fnPath.node.id ? fnPath.node.id.name : ''
      if (!isComponentName(name)) return

      add(fnPath, name)
    },

    VariableDeclarator(varPath) {
      const name = varPath.node.id && varPath.node.id.name
      if (!isComponentName(name)) return

      const fnPath = unwrapComponentPath(varPath.get('init'), t)
      if (fnPath && isFn(fnPath.node, t)) add(fnPath, name)
    },

    ExpressionStatement(statementPath) {
      const expression = statementPath.node.expression
      if (!t.isCallExpression(expression) || !isWrapperCallee(expression.callee, t)) return

      const fnPath = unwrapComponentPath(statementPath.get('expression'), t)
      if (!fnPath || !isFn(fnPath.node, t)) return

      const id = fnPath.node.id
      if (!id || !isComponentName(id.name)) return

      add(fnPath, id.name)
    },

    ExportDefaultDeclaration(declarationPath) {
      const fnPath = unwrapComponentPath(declarationPath.get('declaration'), t)
      if (!fnPath || !isFn(fnPath.node, t)) return

      const id = fnPath.node.id
      add(fnPath, id && isComponentName(id.name) ? id.name : 'Default')
    }
  })

  return targets
}

function normalizeProps(fnPath, t) {
  const statements = []
  const params = fnPath.node.params
  if (!params.length) return { props: t.nullLiteral(), statements }

  const first = params[0]
  const pattern = t.isAssignmentPattern(first) ? first.left : first
  const fallback = t.isAssignmentPattern(first) ? first.right : null

  if (t.isIdentifier(pattern)) return { props: t.identifier(pattern.name), statements }
  if (!t.isObjectPattern(pattern)) return { props: t.nullLiteral(), statements }

  const id = fnPath.scope.generateUidIdentifier('rtProps')
  if (pattern.typeAnnotation) id.typeAnnotation = pattern.typeAnnotation

  statements.push(
    t.variableDeclaration('let', [
      t.variableDeclarator(t.objectPattern(pattern.properties), t.identifier(id.name))
    ])
  )
  params[0] = fallback ? t.assignmentPattern(id, fallback) : id

  return { props: t.identifier(id.name), statements }
}

/** wrapper: rtProvide(traceId, node) 或 rtMute(node) */
function wrapReturns(fnPath, wrapper, t, traceId) {
  fnPath.traverse({
    Function(inner) {
      inner.skip()
    },
    ReturnStatement(returnPath) {
      const argument = returnPath.get('argument')
      const node = argument.node
      if (!node) return
      if (t.isCallExpression(node) && t.isIdentifier(node.callee, { name: wrapper })) return

      const args = traceId ? [t.cloneNode(traceId), node] : [node]
      argument.replaceWith(t.callExpression(t.identifier(wrapper), args))
    }
  })
}

function injectTrace(target, key, location, layer, t) {
  const fnPath = target.path
  const node = fnPath.node
  if (!node.body) return false
  if (isIgnored(fnPath) || hasTraceCall(node, t)) return false

  if (!t.isBlockStatement(node.body)) {
    node.body = t.blockStatement([t.returnStatement(node.body)])
  }

  const { props, statements } = normalizeProps(fnPath, t)
  const traceId = fnPath.scope.generateUidIdentifier('rtPath')

  node.body.body.unshift(...statements)
  node.body.body.unshift(
    t.variableDeclaration('const', [
      t.variableDeclarator(
        traceId,
        t.callExpression(t.identifier('useRenderTrace'), [
          t.stringLiteral(key),
          props,
          t.stringLiteral(location),
          t.stringLiteral(layer)
        ])
      )
    ])
  )

  wrapReturns(fnPath, 'rtProvide', t, traceId)
  return true
}

function ensureImport(programPath, names, t) {
  let declaration = null
  programPath.node.body.forEach(item => {
    if (declaration) return
    if (!t.isImportDeclaration(item) || item.source.value !== IMPORT_SOURCE) return
    if (item.importKind === 'type') return

    declaration = item
  })

  if (declaration) {
    names.forEach(name => {
      const exists = declaration.specifiers.some(
        spec => t.isImportSpecifier(spec) && spec.imported.name === name
      )
      if (!exists) {
        declaration.specifiers.push(t.importSpecifier(t.identifier(name), t.identifier(name)))
      }
    })
    return
  }

  programPath.unshiftContainer(
    'body',
    t.importDeclaration(
      names.map(name => t.importSpecifier(t.identifier(name), t.identifier(name))),
      t.stringLiteral(IMPORT_SOURCE)
    )
  )
}

module.exports = function ({ types: t }) {
  return {
    name: 'render-trace-inject',
    visitor: {
      Program(programPath, state) {
        const filename = String(
          state.filename || (state.file && state.file.opts.filename) || ''
        ).replace(/\\/g, '/')
        if (!COMPONENT_FILE.test(filename)) return
        if (SKIP_PARTS.some(part => filename.includes(part))) return

        const comments = (state.file && state.file.ast && state.file.ast.comments) || []
        const ignored = comments.some(comment => comment.value.includes(`${IGNORE_MARK}-file`))

        const baseKey = deriveKey(filename)
        if (!baseKey) return

        const targets = collectTargets(programPath, t)
        if (!targets.length) return

        // 被忽略的文件不注入采集, 但仍包裹返回值让整棵子树静默
        if (ignored) {
          targets.forEach(target => {
            const node = target.path.node
            if (!t.isBlockStatement(node.body)) {
              node.body = 
```

### Core Architecture Module: `src/components/accordion/hooks.ts`
```
/*
 * @Author: czy0729
 * @Date: 2026-08-17 10:00:00
 * @Last Modified by: czy0729
 * @Last Modified time: 2026-09-10 12:00:00
 */
import { useCallback, useEffect, useRef, useState } from 'react'
import { useAnimatedStyle, useSharedValue, withTiming } from 'react-native-reanimated'
import { scheduleOnRN } from '@utils'
import {
  getExpandTarget,
  getHiddenTranslateY,
  getMeasuredHeight,
  INITIAL_HIDDEN_TRANSLATE_Y,
  shouldUpdateHeight
} from './utils'
import { DURATION } from './ds'

import type { LayoutChangeEvent } from 'react-native'
import type { AccordionAnimationOptions } from './types'

/** 首屏展开态 (共享值初值, 仅首帧使用, 提到模块级避免每次渲染重复构建) */
const INITIAL_EXPANDED = getExpandTarget(true, INITIAL_HIDDEN_TRANSLATE_Y)

/** 首屏收起态 (高度未知, 用兜底位移) */
const INITIAL_HIDDEN = getExpandTarget(false, INITIAL_HIDDEN_TRANSLATE_Y)

/**
 * 折叠/展开进出场动画 hook
 *
 * 展开/收起均为淡入淡出 + 位移 + 缩放, 动画对称;
 * 收起完成通过 scheduleOnRN 桥接 setShow 与 onAnimationEnd 到 JS 线程
 */
export const useAccordionAnimation = ({
  expand,
  lazy = true,
  onAnimationEnd,
  bottom
}: AccordionAnimationOptions) => {
  const [show, setShow] = useState(lazy ? expand : true)

  const heightRef = useRef(0)
  const unmountedRef = useRef(false)
  const expandRef = useRef(expand)

  /** 挂载首轮不回调 onAnimationEnd: 那轮动画没有用户可见过程 */
  const firstRunRef = useRef(true)

  /**
   * 用 ref 持有最新回调, 让下面的动画 effect 不随父组件重渲染而重跑
   * - 否则每次重渲染都会以完整时长从当前位置重播动画, 且结束时重复回调
   * - 写法对齐 useRefreshState
   */
  const onAnimationEndRef = useRef(onAnimationEnd)
  onAnimationEndRef.current = onAnimationEnd

  const initial = expand ? INITIAL_EXPANDED : INITIAL_HIDDEN
  const translateY = useSharedValue(initial.translateY)
  const scale = useSharedValue(initial.scale)
  const opacity = useSharedValue(initial.opacity)

  /** 稳定函数引用, 供动画 worklet 通过 scheduleOnRN 回调 */
  const handleAnimationEnd = useCallback(() => {
    if (unmountedRef.current) return
    onAnimationEndRef.current?.()
  }, [])

  /** 收起完成: 仅在仍处于收起态时销毁子内容, 避免展开竞态误销毁 */
  const finishHide = useCallback(() => {
    if (unmountedRef.current || expandRef.current) return
    setShow(false)
  }, [])

  const handleLayout = useCallback((evt: LayoutChangeEvent) => {
    // 防御: 非法布局数据直接丢弃, 避免 NaN 被当成高度写入并流向 withTiming
    const raw = evt?.nativeEvent?.layout?.height
    if (!Number.isFinite(raw)) return

    const newHeight = getMeasuredHeight(raw)
    if (!shouldUpdateHeight(heightRef.current, newHeight)) return // 忽略微小抖动

    heightRef.current = newHeight
  }, [])

  useEffect(() => {
    const target = getExpandTarget(expand, getHiddenTranslateY(heightRef.current, bottom))
    expandRef.current = expand
    if (expand) setShow(true)

    const isFirstRun = firstRunRef.current
    firstRunRef.current = false

    translateY.value = withTiming(target.translateY, { duration: DURATION }, finished => {
      if (!finished) return
      if (!expand && lazy) scheduleOnRN(finishHide)
      if (!isFirstRun) scheduleOnRN(handleAnimationEnd)
    })
    scale.value = withTiming(target.scale, { duration: DURATION })
    opacity.value = withTiming(target.opacity, { duration: DURATION })
  }, [expand, lazy, bottom, finishHide, handleAnimationEnd, translateY, scale, opacity])

  useEffect(() => {
    // 挂载时复位: 否则卸载清理跑过一次后标志位永久为 true, 收起不销毁子内容且回调不触发
    unmountedRef.current = false
    return () => {
      unmountedRef.current = true
    }
  }, [])

  /** 只保留逐帧变化的属性, 静态属性 (如 overflow) 交给组件层的静态样式 */
  const animatedStyles = useAnimatedStyle(
    () =>
      ({
        transform: [{ translateY: translateY.value }, { scale: scale.value }],
        opacity: opacity.value
      } as const),
    []
  )

  return {
    /** 是否渲染子内容（展开态为 true） */
    show,

    /** 内容容器的进出场动画样式 */
    animatedStyles,

    /** 内容布局回调，测量高度 */
    handleLayout
  }
}

```

### Core Architecture Module: `src/components/accordion/utils.ts`
```
/*
 * @Author: czy0729
 * @Date: 2026-08-17 10:00:00
 * @Last Modified by: czy0729
 * @Last Modified time: 2026-09-10 12:00:00
 */
import { MIN_HEIGHT } from './ds'

/** 隐藏态缩放, 与展开态 1 对称 */
export const HIDDEN_SCALE = 0.9

/** 首屏展开前隐藏态的位移兜底值 (高度未知, 取足够大的值) */
export const INITIAL_HIDDEN_TRANSLATE_Y = 1000

/**
 * 高度测量值收敛
 * - 下限收敛到 MIN_HEIGHT
 * - 非有限值 (NaN / Infinity / undefined) 兜底为 MIN_HEIGHT, 明确契约避免非法值流向动画
 */
export function getMeasuredHeight(height: number): number {
  return Number.isFinite(height) ? Math.max(height, MIN_HEIGHT) : MIN_HEIGHT
}

/** 微小抖动 (< 1px) 是否忽略 */
export function shouldUpdateHeight(prev: number, next: number): boolean {
  return Math.abs(prev - next) >= 1
}

/**
 * 收起时向下位移 = 自身高度 + 底部安全区
 * 非有限值按 0 处理: 位移会直接进入 withTiming, NaN 写到原生视图的 transform 上是崩溃级隐患
 */
export function getHiddenTranslateY(height: number, bottom: number): number {
  const h = Number.isFinite(height) ? Math.max(height, 0) : 0
  const b = Number.isFinite(bottom) ? Math.max(bottom, 0) : 0
  return h + b
}

/** 对称进出场目标值, 展开/收起动画共用同一来源 */
export function getExpandTarget(expand: boolean, hiddenTranslateY: number) {
  return {
    translateY: expand ? 0 : hiddenTranslateY,
    scale: expand ? 1 : HIDDEN_SCALE,
    opacity: expand ? 1 : 0
  } as const
}

```

### Core Architecture Module: `src/components/action-sheet/hooks.ts`
```
/*
 * @Author: czy0729
 * @Date: 2026-08-12 06:40:00
 * @Last Modified by: czy0729
 * @Last Modified time: 2026-11-22 00:14:19
 */
import { useCallback, useContext, useEffect, useRef, useState } from 'react'
import { interpolate, useAnimatedStyle, useSharedValue } from 'react-native-reanimated'
import { NavigationContext } from '@react-navigation/native'
import { _ } from '@stores'
import { isAnimationDisabled, scheduleOnRN, timing } from '@utils'
import { useBackHandler } from '@utils/hooks'

import type { ViewStyle } from 'react-native'

/** 动画时长 (ms) */
const DURATION = 240

/** 动作面板显示/收起动画状态 */
export const useActionSheet = (
  show: boolean,
  onClose?: () => void,
  height = 480,

  /** 面板背景色, 收进 animated style 由 Reanimated 管理, 避免动画中 re-render 时静态背景被丢帧 */
  contentBg?: string
) => {
  const progress = useSharedValue(show ? 1 : 0)
  const [showValue, setShow] = useState(show)

  /** 收起中 (关闭起点即为 true, 不等动画结束); 与 closingRef 双轨: state 驱动渲染, ref 做同步互斥 */
  const [closing, setClosing] = useState(false)
  const closingRef = useRef(false)

  const navigation = useContext(NavigationContext)

  const calcHeight = Math.min(
    Math.floor(height * _.device(1, 1.4)) || Math.floor(_.window.height * 0.5),
    Math.floor(_.window.height * _.web(0.92, 0.88))
  )

  const animateTo = useCallback((toValue: number, callback?: () => void) => {
    progress.value = timing(
      toValue,
      {
        duration: DURATION
      },
      finished => {
        if (finished && callback) scheduleOnRN(callback)
      }
    )
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [])

  const handleShow = useCallback(() => {
    // 收起动画进行中又要展开: 中断收起并回到展开态
    // (withTiming 被打断后 finished 为 false, 收起完成回调不会执行, 因此不会误调 onClose 也不会闪一下再展开)
    if (closingRef.current) {
      closingRef.current = false
      setClosing(false)
      animateTo(1)
      return
    }

    if (showValue) return

    // 仅当残留展开态 (收起归零动画被丢弃, progress 停在 ≈1) 时才归零;
    // 无条件归零会在 showValue 更新前的二次触发/竞态下把进行中的动画拽回 0 重播
    if (progress.value > 0.99) progress.value = 0

    setShow(true)
    requestAnimationFrame(() => animateTo(1))
  }, [animateTo, progress, showValue])

  const handleClose = useCallback(() => {
    if (!showValue || closingRef.current) return

    closingRef.current = true
    // 关闭起点同步提交触摸禁用: 若关闭动画途中发生 push, freezeOnBlur 会冻结本页 React 树,
    // 动画结束后的 setShow(false) (卸载) 会被推迟到解冻, 全屏遮罩以透明态残留并吃掉整个页面的触摸;
    // pointerEvents 在关闭起点 (尚未冻结时) 已落为 none, 残留遮罩不再拦截触摸 (仅 App 端生效)
    setClosing(true)
    animateTo(0, () => {
      // 收起途中被重新展开 (handleShow 已清掉标志) 时不再执行收起收尾, 避免刚展开又被卸载并误调 onClose
      if (!closingRef.current) return

      closingRef.current = false
      setClosing(false)
      setShow(false)
      onClose?.()
    })
  }, [animateTo, onClose, showValue])

  useEffect(() => {
    if (show) {
      // 兜底: 收起回调未执行时 closing 可能残留, 重新展开前复位, 否则面板会整层不可触摸
      setClosing(false)
      handleShow()
      return
    }

    handleClose()
  }, [show, handleShow, handleClose])

  /**
   * 用 ref 持有最新返回键逻辑, 交给 useBackHandler 一个稳定引用
   * - useBackHandler 依赖 handler 身份决定是否重订阅, 内联箭头会让每次渲染都先 remove 再 add
   * - RN 的 BackHandler 是「最后注册的最先调用」, 重订阅会让本面板插队抢在其他浮层之前
   */
  const backHandlerRef = useRef<() => boolean>(() => false)
  backHandlerRef.current = () => {
    // Android 的 hardwareBackPress 是全局广播, 被覆盖屏也会收到,
    // 只在所属 screen 聚焦时响应, 避免在新页面按返回时误关本页面板
    if (!showValue || !navigation?.isFocused()) return false

    // 收起动画进行中不吞返回键, 放行让页面正常返回
    if (closingRef.current) return false

    handleClose()
    return true
  }
  const handleBack = useCallback(() => backHandlerRef.current(), [])

  useBackHandler(handleBack)

  const contentStyle = useAnimatedStyle(() => ({
    transform: [
      {
        translateY: interpolate(progress.value, [0, 1], [calcHeight, 0])
      }
    ],
    backgroundColor: contentBg
  }))

  const maskStyle = useAnimatedStyle(() => ({
    opacity: progress.value
  }))

  /** 系统关闭动画: 由调用方静态渲染, 不经过 reanimated */
  const disabled = isAnimationDisabled()
  const staticContentStyle: ViewStyle = {
    transform: [{ translateY: 0 }],
    backgroundColor: contentBg
  }
  const staticMaskStyle: ViewStyle = { opacity: 1 }

  return {
    /** 是否处于展示态 */
    showValue,

    /** 关闭并处理收起动画 */
    handleClose,

    /** 是否处于收起中 (关闭起点即为 true, 卸载前恒为 true) */
    closing,

    /** 计算内容高度（用于进出场位移） */
    calcHeight,

    /** 内容容器进出场动画样式 */
    contentStyle,

    /** 遮罩进出场动画样式 */
    maskStyle,

    /** 系统是否已关闭动画 */
    disabled,

    /** 关闭动画时的内容与遮罩样式 (静态终值) */
    staticContentStyle,
    staticMaskStyle
  }
}

```

### Core Architecture Module: `src/components/action-sheet/utils.ts`
```
/*
 * @Author: czy0729
 * @Date: 2026-08-12 07:00:00
 * @Last Modified by:   czy0729
 * @Last Modified time: 2026-08-12 07:00:00
 */
/** 下拉时是否显示"松手收起"提示: 从顶部开始且向下拖超过阈值 */
export function shouldShowDragHint(dragStartY: number, dragDistance: number, threshold: number): boolean {
  return dragStartY <= 0 && dragDistance < 0 && -dragDistance > threshold
}

/** 结束拖动时是否触发收起: 仍处于顶部且下拉超过阈值 */
export function shouldCloseOnDragEnd(scrollY: number, dragDistance: number, threshold: number): boolean {
  return scrollY <= 0 && dragDistance < -threshold
}

```

### Core Architecture Module: `src/components/avatar/hooks.ts`
```
/*
 * @Author: czy0729
 * @Date: 2023-12-11 15:45:32
 * @Last Modified by: czy0729
 * @Last Modified time: 2026-08-18 11:00:00
 */
import { useCallback, useEffect, useRef, useState } from 'react'
import { systemStore, tinygrailStore } from '@stores'
import { navigationReference } from '@utils'
import { cacheManager } from '@utils/cache'
import { useMount } from '@utils/hooks'
import { API_V0 } from '@constants'
import { getOnPress, head } from './utils'

import type { ImageSourcePropType } from 'react-native'
import type { Props } from './types'

/**
 * 部分头像地址使用了官方用户头像 API，而 API 是直接跳转后返回图片。
 * 这样部分平台下很难缓存，而且可能会导致大量慢请求，阻塞整个 APP。
 * 所以使用了一些逻辑来消化 API 得到跳转后的具体地址，然后再正常渲染图片。
 */
export function useAvatar(src: Props['src'], userId: Props['userId']) {
  const key = `avatar|${userId}`

  const [url, setUrl] = useState(() => {
    let initUrl: string | ImageSourcePropType
    if (typeof src === 'string' && src.includes(API_V0)) {
      initUrl = cacheManager.get(key) || src
    } else {
      initUrl = src
    }
    if (typeof src === 'string' && src.indexOf('//') === 0) initUrl = `https:${initUrl}`

    return initUrl
  })
  const isFromApi = typeof url === 'string' && url.includes(API_V0)

  /** 最新外部地址, 供异步回填时判断是否已过期 */
  const srcRef = useRef(src)

  useMount(() => {
    if (!isFromApi) return

    if (cacheManager.has(key)) {
      setUrl(cacheManager.get(key))
      return
    }

    const requestSrc = src
    setTimeout(() => {
      ;(async () => {
        let responseURL = await head(url)
        if (typeof responseURL !== 'string') responseURL = url

        const resolved = cacheManager.set(key, responseURL)

        // 请求期间外部地址已更新, 丢弃本次回填, 避免覆盖新头像
        if (srcRef.current !== requestSrc) return

        setUrl(resolved)
      })()
    }, 0)
  })

  /** 外部头像地址变化时同步 (如用户修改了头像) */
  useEffect(() => {
    srcRef.current = src

    if (typeof src !== 'string') {
      setUrl(src)
      return
    }

    if (!src) {
      setUrl('')
      return
    }

    if (src.includes(API_V0)) {
      const cached = cacheManager.get(key)
      if (cached) setUrl(cached)
      return
    }

    setUrl(src.indexOf('//') === 0 ? `https:${src}` : src)
  }, [key, src])

  return url
}

/**
 * 头像点击逻辑
 * 没有 onPress 且无法跳转到用户空间时, canPress 为 false
 */
export function useAvatarPress({
  onPress,
  navigation,
  userId,
  event,
  src,
  name,
  params
}: Pick<Props, 'onPress' | 'navigation' | 'userId' | 'event' | 'name' | 'params'> & {
  src?: Props['src']
}) {
  const navigationRef = navigation || navigationReference()
  const canPress = !!onPress || (!!navigationRef && !!userId)

  const handlePress = useCallback(() => {
    getOnPress(onPress, {
      navigation,
      userId,
      event,
      src,
      name,
      params: params as Record<string, unknown>
    })?.()
  }, [onPress, navigation, userId, event, src, name, params])

  return {
    canPress,
    handlePress
  }
}

/**
 * 头像长按逻辑
 * 无 onLongPress 且未开启 tinygrail 资产提醒时返回 undefined
 */
export function useAvatarLongPress(
  onLongPress: Props['onLongPress'],
  userId: Props['userId'],
  name: Props['name']
) {
  const canLongPress =
    !!onLongPress ||
    (!!userId && systemStore.setting.tinygrail && systemStore.setting.avatarAlertTinygrailAssets)

  const handleLongPress = useCallback(() => {
    if (userId && systemStore.setting.tinygrail && systemStore.setting.avatarAlertTinygrailAssets) {
      tinygrailStore.alertUserAssets(userId, name)
    }
  }, [userId, name])

  return onLongPress || (canLongPress ? handleLongPress : undefined)
}

```

### Core Architecture Module: `src/components/avatar/utils.ts`
```
/*
 * @Author: czy0729
 * @Date: 2023-05-14 07:14:22
 * @Last Modified by: czy0729
 * @Last Modified time: 2026-09-16 05:27:20
 */
import { _, systemStore, usersStore, userStore } from '@stores'
import { getCover400, getCoverMedium, getTimestamp, navigationReference } from '@utils'
import { syncUserStore } from '@utils/async'
import { t } from '@utils/fetch'
import { axiosWithProxyRedirect, normalizeLainImageUrl } from '@utils/proxy'
import { axios } from '@utils/thirdParty'
import {
  HOST_CDN_AVATAR,
  HOST_IMAGE,
  IMG_AVATAR_DEFAULT,
  IMG_DEFAULT,
  UA,
  URL_DEFAULT_AVATAR,
  URL_DEFAULT_MONO
} from '@constants'

import type { Props } from './types'

/** 判断是否自己的头像, 一周才变化一次 */
const TS = Math.floor(getTimestamp() / 604800)

/** 大质量头像 */
const USER_LARGE = `${HOST_IMAGE}/pic/user/l/` as const

/**
 * 判断是否自己的头像, 若是不走 CDN, 保证最新
 * 注意头像后面 ?r=xxx 的参数不要去掉, 因头像地址每个人都唯一, 需要防止本地缓存
 */
function checkSelf<T>(src: T): T | string {
  if (typeof src !== 'string') return src

  const medium = getCoverMedium(src, true)

  let value: T | string = src
  if (typeof medium === 'string') {
    const { avatar } = userStore.usersInfo()
    if (avatar?.medium) {
      const a = medium.split('?')[0].split('/m/')
      const b = getCoverMedium(avatar.medium, true).split('?')[0].split('/m/')

      // 为自己
      if (a[1] && b[1] && a[1] === b[1]) {
        value =
          (medium.includes(URL_DEFAULT_AVATAR) ? '' : usersStore.customAvatar) ||
          `${medium}?r=${TS}`
      }
    }
  }

  return value
}

/** 判断是否空, 若是使用默认值 */
function checkNull<T>(src: T): T | string {
  if (typeof src !== 'string') return src
  return getCoverMedium(src, true)
}

/** 判断是否为默认头像, 若是直接使用本地的默认头像, 避免不必要的网络请求 */
function checkDefault<T>(src: T): T | string | number {
  if (typeof src === 'string') {
    if (src.includes(URL_DEFAULT_AVATAR)) return IMG_AVATAR_DEFAULT
    if (src.includes(URL_DEFAULT_MONO)) return IMG_DEFAULT
  }
  return src
}

/** 处理头像地址 */
export function getAvatar<T>(src: T): T | string | number {
  let avatar: T | string | number = checkSelf(src)
  if (!avatar) avatar = checkNull(src)
  avatar = checkDefault(avatar)

  return avatar
}

/** 判断是否使用 CDN */
export function getCDNAvatar<T>(
  src: T,
  prefix: 'bgm_poster_100' | 'bgm_poster_200' = 'bgm_poster_100'
): T | string {
  if (
    !systemStore.setting.cdn ||
    !systemStore.cdnAvatar ||
    typeof src !== 'string' ||
    !src.includes(`${HOST_IMAGE}/pic/user/`)
  ) {
    return src
  }

  let match = src.match(/(\d+)(?:_[^.]*)?\.jpg\?r=(\d+)/)
  if (!match) match = src.match(/(\d+)(?:_[^.]*)?\.jpg/)
  if (!match) return src

  const num1 = parseInt(match[1])
  const num2 = parseInt(match[2]) || 0
  if (!num1) return src

  return `${HOST_CDN_AVATAR}/pic/user/${num1}/${num2}.jpg${prefix ? `/${prefix}` : ''}`
}

/** 计算圆角参数值 */
export function getRadius(radius: Props['radius'], round: Props['round'], size: Props['size']) {
  let value: number
  if (radius === false) {
    value = 0
  } else if (round || systemStore.setting.avatarRound) {
    value = size
  } else if (typeof radius === 'boolean') {
    value = _.radiusSm
  } else {
    value = radius
  }
  return value
}

/** 计算点击回调函数 */
export function getOnPress(
  onPress: Props['onPress'],
  {
    navigation,
    userId,
    event,
    src,
    name,
    params
  }: {
    navigation?: Props['navigation']
    userId?: Props['userId']
    event?: Props['event']
    src?: Props['src']
    name?: Props['name']
    params?: Record<string, unknown>
  } = {}
) {
  const navigationRef = navigation || navigationReference()

  // 若既没有 onPress，也无法跳转，则无需返回函数
  if (!onPress && !(navigationRef && userId)) return

  return () => {
    if (onPress) return onPress()

    if (userId == 0) return false

    const { id, data = {} } = event || {}
    t(id, {
      to: 'Zone',
      userId,
      ...data
    })

    navigationRef?.push?.('Zone', {
      userId,
      _id: userId,
      _image: src as string,
      _name: name,
      ...params
    })
  }
}

/** 强制使用 /l/ */
function fixedLarge<T>(src: T): T | string {
  if (typeof src !== 'string') return src

  // 旧代理域名先归一化: 否则 /s/ /m/ 提升与后续 CDN / hd 判定都会因域名不匹配而整体失效
  return normalizeLainImageUrl(src).replace(/\/\/lain.bgm.tv\/pic\/user\/(m|s)\//g, USER_LARGE)
}

/**
 * 网页端新出的图片规则, 需要处理一下
 * 如果地址有 number x number 是必须使用 /l/ 的
 */
export function fixedSize<T>(src: T): T | string {
  return typeof src !== 'string'
    ? src
    : src.replace(/\/r\/(\d+)x(\d+)\/pic\/cover\/(s|c|m)\//g, '/r/$1x$2/pic/cover/l/')
}

/** 网页端新出的图片规则, 地址后接 hd=1 开启高清头像 */
export function fixedHD<T>(src: T): T | string {
  if (typeof src !== 'string') return src

  let value: string = src
  if (value.indexOf('//') === 0) value = `https:${value}`

  if (!value.includes(HOST_IMAGE) || value.includes('hd=') || !value.includes('r=')) {
    return value
  }

  return value.includes('?') ? `${value}&hd=1` : `${value}?hd=1`
}

/** 自动修复图片地址 */
export function fixedAll<T>(src: T, size: number): T | string {
  if (typeof src !== 'string') return src

  let result: string = fixedLarge(src)
  result = fixedSize(result)
  result = fixedHD(result)
  result = getCDNAvatar(result, size >= 100 ? 'bgm_poster_200' : 'bgm_poster_100')

  // 有时候 Avatar 组件也会被条目封面传入使用, 需要避免使用大图
  return getCover400(result, size >= 100 ? 200 : 100)
}

/** 获取头像 API 跳转后的地址 */
export async function head(url: string) {
  const { accessToken } = syncUserStore()

  try {
    const { redirectUrl } = await axiosWithProxyRedirect(axios, {
      method: 'get',
      url,
      headers: {
        Authorization: `${accessToken.token_type} ${accessToken.access_token}`,
        'User-Agent': UA
      },
      responseType: 'arraybuffer',
      withCredentials: false,
      timeout: 8000,
      maxRedirects: 0
    })
    return redirectUrl || IMG_AVATAR_DEFAULT
  } catch {
    return IMG_AVATAR_DEFAULT
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #426** (2026-11-29): **AltStore 源中的版本与实际版本不一致导致无法安装**
  *Symptoms*: The downloaded version of Bangumi does not match the version specified by the source. Expected version: 8.42.3 Found version: 8.42.2
  **Post-Mortem & Fix Analysis**:
  > 现在应该是好了，但是实际上登录问题在 IPA 里面我还没修好，请注意如果还能用别随意登出。

- **Issue #425** (2026-12-02): **希望每次发版都新建一个 Release**
  *Symptoms*: 我订阅了 GitHub 仓库的 Release 通知，依赖 GitHub 通知来更新软件，但新版经常没有通知。  比如上个版本 v8.42.2 收到了，但最新的 v8.42.3 又收不到。  看起来是直接改了旧 Release 造成的问题，希望之后每次发版都新建一个 Release。  <img width="579" height="476" alt="PixPin_2026-11-28_05-12-07" src="https://github.com/user-attachments/assets/04da9903-006b-4275-9b8b-4004599b240e" />  <img width="2141" height="435" alt="PixPin_2026-11-28_05-15-27" src="https://github.com/user-attachments/assets/1676bf55-b8f9-4d5f-9168-ad025283fe92" />
  **Post-Mortem & Fix Analysis**:
  > 偷懒了，其实是我 iOS 的 CI 没写好，如果发一个版他就给我自动打包 IPA 了，但是 iOS 那边我还没修好。。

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

### Incident Patch 1: `79f03783` (2026-12-13)
**Commit Message**: - [组件] 片假名测量缓存行坐标并在匹配回填后复用，TextLayoutLine 改由事件类型推导，收藏管理抽出标签子组件与稳定回调减少无效重渲染

**File**: `.claude/docs/component.md` (modified, +1/-1)
```diff
@@ -139,7 +139,7 @@ hold-menu/
 - 逻辑优先抽到 `hooks.ts` 自定义 hooks，组件体只做「hook 返回值组合 + 渲染」
 - 含 JSX 的 hook 文件用 `.tsx` 扩展名（如 `tabs-v2/hooks.tsx` 的 `useRenderTabBar`），纯逻辑 hooks 用 `.ts`
 - 一类状态机 / 一组回调封装一个 hook（如 `useScrollLock`），参数与返回值类型放 `./types.ts`（`useXxxOptions`）
-- 对外暴露的回调一律 `useCallback` 稳定引用，按真实依赖声明 deps
+- 对外暴露的回调一律 `useCallback` 稳定引用，按真实依赖声明 deps；仅作为事件回调传下去（依赖值可能被上层频繁重建）时，改用 `useStableFn`（`@utils/hooks`）——它调用时读最新实现，引用永久稳定。注意它覆盖不到延迟调用，`setTimeout` / 异步后再回调的函数需在触发时再取最新值
 - **渲染期不直读 `ref.current`**：ref 在渲染后才赋值，渲染期直读会得到 `null`。需要传给下层组件使用的值应暴露成「调用时懒读取 ref」的稳定函数（如 `useScrollViewRef` 返回 `scrollTo` 而非裸 ref）
 
 ## 样式规范
```

**File**: `src/components/header-v2/header-mode/index.tsx` (modified, +6/-6)
```diff
@@ -4,6 +4,7 @@
  * @Last Modified by: czy0729
  * @Last Modified time: 2026-09-09 01:30:00
  */
+import { useMemo } from 'react'
 import { observer } from 'mobx-react'
 import { stl } from '@utils'
 import { useInsets } from '@utils/hooks'
@@ -29,14 +30,13 @@ function HeaderMode({
   const { headerHeight, statusBarHeight } = useInsets()
 
   const backColor = color || colors[statusBarEventsType]?.(fixed)
+  const headerStyle = useMemo(
+    () => stl(styles.header, { height: headerHeight, paddingTop: statusBarHeight }),
+    [headerHeight, statusBarHeight]
+  )
 
   return (
-    <Flex
-      style={stl(styles.header, {
-        height: headerHeight,
-        paddingTop: statusBarHeight
-      })}
-    >
+    <Flex style={headerStyle}>
       <Transition fixed={fixed} title={title} headerTitle={headerTitle} />
       <Back style={styles.back} color={backColor} onPress={onBackPress} />
       {headerLeft}
```

**File**: `src/components/katakana/provider/__tests__/anchor.android.test.ts` (modified, +3/-3)
```diff
@@ -2,11 +2,11 @@
  * @Author: czy0729
  * @Date: 2026-08-17 10:00:00
  * @Last Modified by: czy0729
- * @Last Modified time: 2026-08-17 10:00:00
+ * @Last Modified time: 2026-12-13 05:29:53
  */
 import { computeRomajiTop } from '../anchor.android'
 
-import type { TextLayoutLine } from 'react-native'
+import type { TextLayoutLine } from '../types'
 
 const makeLine = (over: Partial<TextLayoutLine>): TextLayoutLine => ({
   x: 10,
@@ -48,4 +48,4 @@ describe('computeRomajiTop (Android)', () => {
     const b = computeRomajiTop(makeLine({ ascender: 17 }), 8, 14, 0)
     expect(a).toBeCloseTo(b, 5)
   })
-})
\ No newline at end of file
+})
```

**File**: `src/components/katakana/provider/__tests__/utils.test.ts` (modified, +1/-1)
```diff
@@ -7,7 +7,7 @@
 import { ROMAJI_WIDTH_RATIO } from '../../ds'
 import { getMeasuredMatches, shouldIncreaseLineHeight, shouldRenderKatakana } from '../utils'
 
-import type { TextLayoutLine } from 'react-native'
+import type { TextLayoutLine } from '../types'
 
 /** 估算罗马音宽度 */
 const rw = (en: string, size: number) => en.length * size * ROMAJI_WIDTH_RATIO
```

**File**: `src/components/katakana/provider/anchor.android.ts` (modified, +4/-6)
```diff
@@ -2,12 +2,12 @@
  * @Author: czy0729
  * @Date: 2026-08-17 10:00:00
  * @Last Modified by: czy0729
- * @Last Modified time: 2026-08-17 10:00:00
+ * @Last Modified time: 2026-12-13 05:26:54
  */
 import { ROMAJI_OVERLAP } from '../ds'
 import { getLineHeightCompensation } from './layout'
 
-import type { TextLayoutLine } from 'react-native'
+import type { TextLayoutLine } from './types'
 
 /**
  * 计算罗马音垂直位置 (Android)
@@ -21,7 +21,5 @@ export function computeRomajiTop(
   _baseSize: number,
   fullLineHeight: number
 ): number {
-  return (
-    line.y + ROMAJI_OVERLAP - size - getLineHeightCompensation(line, fullLineHeight)
-  )
-}
\ No newline at end of file
+  return line.y + ROMAJI_OVERLAP - size - getLineHeightCompensation(line, fullLineHeight)
+}
```

**File**: `src/components/katakana/provider/anchor.ts` (modified, +3/-3)
```diff
@@ -2,11 +2,11 @@
  * @Author: czy0729
  * @Date: 2026-08-17 10:00:00
  * @Last Modified by: czy0729
- * @Last Modified time: 2026-08-17 10:00:00
+ * @Last Modified time: 2026-12-13 05:27:00
  */
 import { getLineHeightCompensation } from './layout'
 
-import type { TextLayoutLine } from 'react-native'
+import type { TextLayoutLine } from './types'
 
 /**
  * 计算罗马音垂直位置 (iOS/默认)
@@ -26,4 +26,4 @@ export function computeRomajiTop(
     ((2 * line.ascender - line.descender - line.capHeight) * size) / baseSize -
     getLineHeightCompensation(line, fullLineHeight)
   )
-}
\ No newline at end of file
+}
```

**File**: `src/components/katakana/provider/hooks.ts` (modified, +28/-12)
```diff
@@ -8,14 +8,19 @@ import { useCallback, useEffect, useMemo, useRef, useState } from 'react'
 import { LINE_HEIGHT_INCREASE } from '../ds'
 import { getMeasuredMatches, shouldIncreaseLineHeight } from './utils'
 
-import type { TextLayoutEvent, TextLayoutLine } from 'react-native'
-import type { Matches } from './types'
+import type { TextLayoutEvent } from 'react-native'
+import type { Matches, TextLayoutLine } from './types'
+
+/** 行坐标指纹, 用于判定布局是否真的变化 */
+function signatureOf(lines: TextLayoutLine[]) {
+  return lines
+    .map(line => `${line.x},${line.y},${line.width},${line.height},${line.text}`)
+    .join('|')
+}
 
 /**
- * 片假名测量控制器, 由 Provider 消费
- *  - 收集匹配到的片假名, 并通过真实渲染 Text 的 onTextLayout 测量每行坐标
- *  - 按行内比例推算每个片假名出现的位置
- *  - 仅首行有罗马音时无需撑高整段文字 (lineHeightIncrease 收敛为 0)
+ * 片假名测量控制器
+ *
  * @param fullLineHeight 满行高态 (带 LINE_HEIGHT_INCREASE) 的行高, 用于行高收敛后的上移补偿
  */
 export function useKatakanaController(
@@ -27,28 +32,39 @@ export function useKatakanaController(
   const [matches, setMatches] = useState<Matches[]>([])
   const [lines, setLines] = useState<TextLayoutLine[]>([])
   const linesRef = useRef('')
+  const linesCacheRef = useRef<TextLayoutLine[]>([])
+  const matchesRef = useRef<Matches[]>([])
+  matchesRef.current = matches
   const [lineHeightIncrease, setLineHeightIncrease] = useState(0)
 
-  /** 收到匹配信号后, 记录片假名, 相同的只记录首个 */
   const onKatakana = useCallback(({ jp, en }: { jp: string; en: string }) => {
     setMatches(prev => {
       if (prev.findIndex(item => item.jp === jp) !== -1) return prev
       return [...prev, { jp, en }]
     })
   }, [])
 
-  /** 行布局有实际变化才更新, 避免循环 setState */
   const onTextLayout = useCallback(({ nativeEvent }: TextLayoutEvent) => {
-    const signature = nativeEvent.lines
-      .map(line => `${line.x},${line.y},${line.width},${line.height},${line.text}`)
-      .join('|')
+    linesCacheRef.current = nativeEvent.lines
+
+    if (!matchesRef.current.length) return
+
+    const signature = signatureOf(nativeEvent.lines)
     if (signature === linesRef.current) return
 
     linesRef.current = signature
     setLines(nativeEvent.lines)
   }, [])
 
-  /** 根据行坐标推算每个片假名出现的位置 */
+  // 匹配回填后直接用缓存的行坐标, 不能指望原生再发一次 onTextLayout
+  useEffect(() => {
+    if (!matches.length || lines.length) return
+    if (!linesCacheRef.current.length) return
+
+    linesRef.current = signatureOf(linesCacheRef.current)
+    setLines(linesCacheRef.current)
+  }, [matches.length, lines.length])
+
   const measured = useMemo(
     () => getMeasuredMatches(matches, lines, size, baseSize, fullLineHeight, numberOfLines),
     [matches, lines, size, baseSize, fullLineHeight, numberOfLines]
```

**File**: `src/components/katakana/provider/index.tsx` (modified, +12/-4)
```diff
@@ -2,14 +2,14 @@
  * @Author: czy0729
  * @Date: 2022-05-06 21:11:22
  * @Last Modified by: czy0729
- * @Last Modified time: 2026-08-15 08:00:04
+ * @Last Modified time: 2026-12-13 05:29:22
  */
 import { useMemo } from 'react'
 import { View } from 'react-native'
 import { observer } from 'mobx-react'
 import { systemStore } from '@stores'
-import { IOS } from '@constants'
 import { stl } from '@utils'
+import { IOS } from '@constants'
 import { LINE_HEIGHT_INCREASE, SIZE_DEFAULT, SIZE_MIN, SIZE_SUBTRACT } from '../ds'
 import { LineHeightIncreaseContext, Text } from '../../text'
 import { computedLineHeight } from '../../text/utils'
@@ -27,7 +27,14 @@ export type { KatakanaProviderProps }
  *  - 无需额外逐字符测量层
  */
 export const KatakanaProvider = observer(
-  ({ active = false, children, firstLineStyle, itemStyle, itemSecondStyle, ...other }: KatakanaProviderProps) => {
+  ({
+    active = false,
+    children,
+    firstLineStyle,
+    itemStyle,
+    itemSecondStyle,
+    ...other
+  }: KatakanaProviderProps) => {
     const enabled = active || systemStore.setting.katakana
     const numberOfLines = other.numberOfLines
     const baseSize = other.size || SIZE_DEFAULT
@@ -40,7 +47,8 @@ export const KatakanaProvider = observer(
       numberOfLines
     )
     const increase = enabled ? lineHeightIncrease : 0
-    const hasOnlyFirstLineRomaji = measured.length > 0 && measured.every(item => (item.lineIndex || 0) === 0)
+    const hasOnlyFirstLineRomaji =
+      measured.length > 0 && measured.every(item => (item.lineIndex || 0) === 0)
 
     const contextValue = useMemo(() => ({ enabled, onKatakana }), [enabled, onKatakana])
 
```

---

### Incident Patch 2: `a6be6862` (2026-12-12)
**Commit Message**: - [开发] 新增依赖槽位与页面索引校验脚本并接入 docs:screens / lint:deps，ESLint 禁止直引解析引擎与 worklets，Babel 按平台注入 reanimated 插件并纳入缓存 key，Jest 补齐 @utils 替身实现

**File**: `.claude/docs/api.md` (modified, +2/-2)
```diff
@@ -7,10 +7,10 @@
 
 ## HTML 解析引擎
 
-- 生产代码一律经 `src/utils/thirdParty/html`（`cheerio` / `cParse` / `cFind` / `cMap` / `cText` 等）使用，禁止直接 import 引擎包
+- 生产代码经 `src/utils/thirdParty/html` 的 `cParse` / `cFind` / `cMap` / `cText` 使用（直引引擎包由 `no-restricted-imports` 拦截）
 - 底层引擎固定为 `cheerio/slim`（1.0，纯 htmlparser2），`engines/slim.ts` 构造单例适配层，由 `resolveEngine()` 懒加载
 - 旧引擎 legacy（cheerio-without-node-native 0.20）仅测试对照用，生产代码不引用（不进 bundle）；双引擎基线稳定后删除
-- 根 package.json dependencies 里的 `htmlparser2@^3.9.0` 是给 legacy 引擎占提升位的：占住根 node_modules 的 htmlparser2 槽位（3.x），cheerio 1.x 需要的 htmlparser2 v9 会被嵌套安装到自身目录下，两引擎互不干扰；不要"清理"掉它，也不要恢复顶层 resolutions 的 htmlparser2（会降级 cheerio 1.x 的依赖导致解析失败）
+- 根 `devDependencies` 的 `htmlparser2@^3.9.0` 供 legacy 引擎占住 3.x 槽位，cheerio 1.x 所需 v9 嵌套在自身目录下；`npm run lint:deps` 校验该槽位（缺失、版本偏离或 `resolutions` 固定 htmlparser2 即失败）
 - formhash 提取统一用 `getFormhash(html)`（正则实现，引擎无关），不要再写 cheerio 选择器
 
 ## API 常量位置
```

**File**: `.claude/docs/code-style.md` (modified, +1/-0)
```diff
@@ -153,3 +153,4 @@
 - 同理避免 `.splice()`、`.push()`、`.pop()` 等原地修改 observable 数组的操作
 - 如果 `.filter()` / `.map()` 的源是 observable 数组，其返回值已经是新数组，可安全使用 `.sort()`；但如果源是其他 computed 返回值，需先 `.slice()`
 - **`computedFn` 统一从 `@utils/computed-fn` 导入**，禁止直接从 `mobx-utils` 导入。项目自定义的 `computedFn` 内部通过 Proxy 自动补齐可选参数，避免原版 DeepMap 因 `arguments.length` 不一致而崩溃（`DeepMap should be used with functions with a consistent length`）
+- **跨层传递 computed 结果时不要传数组 / 对象**：computed 内部读数组派生原始值（`some` / `length`）是正常的；把数组 / 对象原样传给下游 computed / 函数或作为 props 传出，上游引用重建会逐层穿透导致整链重算。先派生为 `boolean` / `string` 等原始值再传，集合类用 `join(',')` 输出。反例与自研 mobx 的缓存语义见 [store.md](./store.md)「computed 依赖与引用稳定」
```

**File**: `.claude/docs/compatibility.md` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@
 ## 兼容红线
 
 1. **React 19「ref 作为普通 prop 传递」在 React 18（Android）不成立**：依赖 cloneElement / 函数组件透传 ref 的写法在 Android 会丢 ref（`Function components cannot be given refs`），React 18 需要 `forwardRef`
-2. **不要直接用 react-native-worklets 的 `scheduleOnRN` / `scheduleOnUI`**，必须走 `@utils` 的 worklets 封装（内部按 IOS_IPA 降级到 reanimated 的 `runOnJS` / `runOnUI`），reanimated 3.6 没有这些新 API
+2. **跨线程调度走 `@utils/worklets`**（内部按 `IOS_IPA` 降级到 reanimated 的 `runOnJS` / `runOnUI`，3.6 无 `scheduleOnRN`）；直引 `react-native-worklets` 由 `no-restricted-imports` 拦截
 3. **只用两边都有的 reanimated 能力**（`useSharedValue` / `useAnimatedStyle` / `withTiming` / `withSpring` / `interpolate` / `runOnJS` 等），避免 reanimated 4 独有 API 与新架构专属特性
 4. **RN 0.72 与 0.88 差异**：新架构专属 prop 与较新的 RN API 要确认 0.72 是否支持（如 style 里的 `pointerEvents` 需 0.71+，可用）
 5. React 18/19 共有的 hooks 语法可放心使用；不要依赖 React 19 的 cleanup 语义差异
```

**File**: `.claude/docs/screens.md` (modified, +4/-4)
```diff
@@ -1,10 +1,10 @@
 # 页面索引
 
-> 新增或修改页面时，同步更新此文件。
+> 各分组页面列表由 `npm run docs:screens` 从 `src/screens` 生成，`npm run docs:screens -- --check` 校验。
 
 ## Discovery
 
-adv, anime, anitama, award, bi-weekly, blog, browser, calendar, catalog, catalog-detail, channel, character, dollars, game, hentai, like, manga, music, nsfw, pic, rank, recommend, search, series, staff, tags, users, vib, wenku, wiki, word-cloud, yearbook
+adv, album, anime, anitama, award, bi-weekly, blog, browser, calendar, catalog, catalog-detail, channel, character, dollars, game, hentai, like, manga, music, nsfw, pic, rank, real, recommend, search, series, staff, tags, users, vib, wenku, wiki, word-cloud, yearbook
 
 ## Home
 
@@ -52,7 +52,7 @@ assist, token, v2
 
 ## Rakuen
 
-blog, board, group, history, mine, notify, reviews, search, setting, topic, ugc-agree, v2
+blog, board, group, history, mine, notify, reviews, search, setting, topic, v2
 
 ## Timeline
 
@@ -68,4 +68,4 @@ actions, backup, blogs, catalogs, dev, friends, milestone, origin-setting, pm, q
 
 ## WebView
 
-bilibili-sync, douban-sync, information, log, playground, share, tips, versions, web-browser, webhook
+bilibili-sync, douban-sync, information, log, playground, proxy-help, share, tips, versions, web-browser, webhook
```

**File**: `.claude/docs/store.md` (modified, +26/-0)
```diff
@@ -62,3 +62,29 @@ store/
 | `usersStore` | 其他用户信息 |
 
 全局初始化：`src/stores/global.ts` → `GlobalStores.init()`
+
+## computed 依赖与引用稳定
+
+computed 的缓存条件是「依赖未变」，不是「输出值相同」：依赖一变就重算，重算出的新数组/对象与旧值引用不同，下游 props 会被判定为变化。项目自研 mobx（`src/utils/thirdParty/mobx`，生产构建恒用）与官方 v6.12.3 语义一致：
+
+- 依赖未变 → 返回同一引用；依赖变了 → 一定产生新引用，即使内容完全相同
+- 默认 `equals` 是 `Object.is`，对数组 / 对象必然判定不等
+- 无观察者时（`inBatch === 0 && observers_.size === 0`）不缓存，每次读取都重算
+
+因此：
+
+- **跨层传递时不要把数组 / 对象当作依赖**：computed 内部对数组做 `some` / `filter` / `length` 读取是正常的，只要自身产出原始值；问题出在把它**原样传给下游 computed / 函数，或作为 props 传出** —— 上游数组内容没变但引用重建（`state` 浅响应重新赋值、上游 `filter` / `map` 重建）就会逐层穿透，下游跟着重算。先在上游派生为原始值（`boolean` / `string` / `number`）再传：
+
+  ```typescript
+  // 反例: 内部只用 tags 判断里番、用 sites 过滤站点, 传数组导致引用变化就重算
+  getOnlineOrigins({ type, nsfw, tags: this.tags, sites: this.state.bangumiInfo.sites })
+
+  // 正例: 依赖收窄为原始值, 内容不变则值不变, computed 不会向外传播变化
+  getOnlineOrigins({ type, isHanime: this.isHanime, legalSites: this.legalSites })
+  ```
+
+- 判断标准：**返回值要作为 props 传给组件的 computed，它依赖链上的入参不应是数组 / 对象 / 元素**（自己内部读数组派生原始值不受此限）
+- 集合类数据用 `join(',')` 这类字符串化输出，比数组引用比较可靠
+- **不要为了「值相同复用引用」在 getter 里另加内容指纹缓存**（手写 `stable()` 之类），应把依赖收窄到原始值解决根因
+
+
```

**File**: `.claude/docs/testing.md` (modified, +1/-1)
```diff
@@ -89,7 +89,7 @@ describe('函数名', () => {                    // 具体的值验证
 5. **内容含中文用 `toContain`**：`cHtml` 返回 HTML 实体编码后的字符串，精确匹配可考虑使用 `toContain` 配合部分内容
 6. **每类边缘场景一个 it**：Re: 前缀拆分、`/` 分隔符、`icon.jpg` 默认头像、`&amp;` HTML 实体等各自独立成 it
 7. **`[类型定义问题]` 标注类型与实际不符**：如果函数运行时返回值结构与 TS 类型定义不一致（如 label 项缺少 `name`/`avatar`/`userId` 但类型标记为 required），可在注释中用 `[类型定义问题]` 标注
-8. **`@utils` 在 jest 中被 jest.setup.js 虚拟 mock**：mock 只覆盖部分导出，若解析函数用到 `@utils` 中 mock 未提供的工具，需先在 jest.setup.js 补充对应实现（与真实实现保持一致），否则运行时会是 undefined
+8. **`@utils` 在 jest 中是虚拟 mock（`jest/setup.js`）**：生产代码新增用到而替身未提供的成员，由 `src/utils/__tests__/barrel-import-parity.test.ts` 的快照基线报出，补齐实现后 `-u` 更新
 9. **`cText` / `cEach` / `cPagination` 等解析工具直接复用真实实现**：为避免 mock 与生产代码分叉，jest.setup.js 的 `@utils` mock 通过 `require(__dirname + '/src/utils/thirdParty/html/parse')` 直接复用 `parse.ts` 中抽离的解析函数，不要重复实现
 
 # src/styles 测试规范
```

**File**: `.eslintrc.js` (modified, +33/-2)
```diff
@@ -2,7 +2,7 @@
  * @Author: czy0729
  * @Date: 2019-03-13 05:15:36
  * @Last Modified by: czy0729
- * @Last Modified time: 2026-12-08 21:00:00
+ * @Last Modified time: 2026-12-12 21:24:19
  */
 module.exports = {
   root: true,
@@ -64,6 +64,12 @@ module.exports = {
         '@typescript-eslint/no-unsafe-member-access': 0,
         '@typescript-eslint/no-unsafe-return': 0
       }
+    },
+    {
+      files: ['src/utils/thirdParty/**', 'src/types/third-party/**', 'src/utils/worklets/**'],
+      rules: {
+        'no-restricted-imports': 0
+      }
     }
   ],
   rules: {
@@ -163,6 +169,31 @@ module.exports = {
     'bangumi/no-unused-style-key': 'warn',
 
     /** 样式值小数应取整 */
-    'bangumi/floor-decimal-in-styles': 'warn'
+    'bangumi/floor-decimal-in-styles': 'warn',
+
+    /** 禁止绕过封装直接引用 HTML 解析引擎 / worklets */
+    'no-restricted-imports': [
+      'error',
+      {
+        paths: [
+          {
+            name: 'cheerio',
+            message: 'HTML 解析统一走 @utils/thirdParty/html 的 cParse / cFind / cMap / cText'
+          },
+          {
+            name: 'cheerio/slim',
+            message: 'HTML 解析统一走 @utils/thirdParty/html 的 cParse / cFind / cMap / cText'
+          },
+          {
+            name: 'cheerio-without-node-native',
+            message: 'legacy 引擎仅测试对照用, 生产代码不引用'
+          },
+          {
+            name: 'react-native-worklets',
+            message: '跨线程调度统一走 @utils/worklets (Android reanimated 3.6 无此 API)'
+          }
+        ]
+      }
+    ]
   }
 }
```

**File**: `babel.config.js` (modified, +5/-4)
```diff
@@ -8,16 +8,17 @@ module.exports = function (api) {
   // Metro 0.76 的 transformer 不传 caller.isDev, 退回 NODE_ENV 会被 expo start --no-dev 误判;
   // 无 caller.isDev 时只认 RT_TRACE=1, 避免 release 打包被注入
   const callerIsDev = api.caller(caller => (caller ? caller.isDev : undefined))
+  const callerPlatform = api.caller(caller => (caller ? caller.platform : undefined))
   const tracingEnabled =
     typeof callerIsDev === 'boolean' ? callerIsDev : process.env.RT_TRACE === '1'
   const storybook = !!process.env.STORYBOOK
 
-  // 配置随注入开关 / storybook 变化, 必须进缓存 key, 否则会命中另一种模式产出的 transform
+  // 配置随注入开关 / storybook / 平台变化, 必须进缓存 key, 否则会命中另一种模式产出的 transform
   api.cache.using(
     () =>
       `${process.env.BABEL_ENV || ''}|${process.env.NODE_ENV || ''}|${
         tracingEnabled ? 'trace' : 'no-trace'
-      }|${storybook ? 'storybook' : ''}`
+      }|${storybook ? 'storybook' : ''}|${callerPlatform || ''}`
   )
 
   const config = {
@@ -36,8 +37,8 @@ module.exports = function (api) {
     )
   }
 
-  // reanimated 插件必须最后
-  config.plugins.push('react-native-reanimated/plugin')
+  // Android 走 reanimated 3.6, 插件必须显式注册且放最后; iOS 走 reanimated 4, 由 babel-preset-expo 注入 worklets 插件
+  if (callerPlatform !== 'ios') config.plugins.push('react-native-reanimated/plugin')
 
   return config
 }
```

#### Recent Merged Pull Requests:
- **PR #422** (2026-11-17): passkey登录全流程文档 (@Q16KBreak)
- **PR #419** (2026-11-11): - [登录] Passkey支持 (@Q16KBreak)
- **PR #412** (closed): feat: 将 unsigned IPA workflow 升级到 Expo 54 (@AvalonUltra)
- **PR #411** (2026-08-27): fix: 修复 IPA workflow 的 worklets 打包失败 (@AvalonUltra)
- **PR #398** (2026-07-27): 改正`buildVersion`类型，更新`alt_store.json`版本 (@BrandenXia)
- **PR #397** (2026-07-26): Update alt_store.json to 8.37.3 (@BrandenXia)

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

## X. - [组件] 片假名测量缓存行坐标并在匹配回填后复用，TextLayoutLine 改由事件类型推导，收藏管理抽出标签子组件与稳定回调减少无效重渲染

**RULE**:
When implementing operations in `.claude/docs/component.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in czy0729/Bangumi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `79f03783`: - [组件] 片假名测量缓存行坐标并在匹配回填后复用，TextLayoutLine 改由事件类型推导，收藏管理抽出标签子组件与稳定回调减少无效重渲染. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/docs/component.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- 对外暴露的回调一律 `useCallback` 稳定引用，按真实依赖声明 deps；仅作为事件回调传下去（依赖值可能被上层频繁重建）时，改用 `useStableFn`（`@utils/hooks`）——它调用时读最新实现，引用永久稳定。注意它覆盖不到延迟调用，`setTimeout` / 异步后再回调的函数需在触发时再取最新值
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
- 对外暴露的回调一律 `useCallback` 稳定引用，按真实依赖声明 deps
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `79f03783` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
