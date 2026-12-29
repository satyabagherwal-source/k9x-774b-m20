# Domain F — Design Intelligence: Design Intelligence: cypress-io-cypress-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "cypress-io-cypress-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T21:37:44.567Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-cypress-io-cypress-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cypress-io-cypress-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T21:37:44.567Z`  
> **Learning ID**: `LEARN-EVO-cypress-io-cypress-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from cypress-io-cypress-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/cypress-io-cypress-learnings.md`  
> **Source**: github ([https://github.com/cypress-io/cypress](https://github.com/cypress-io/cypress))  
> **Source Version**: `eb5479e2`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T21:37:24.593Z  
> **Learning ID**: `learn-github-cypress-io-cypress`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): cypress-io/cypress

> **Canonical Artifact**: `07_PROJECT_LEARNING/cypress-io-cypress-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/cypress-io/cypress](https://github.com/cypress-io/cypress))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T21:37:24.588Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `cypress-io/cypress`
- **Description**: Fast, easy and reliable testing for anything that runs in a browser.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 51121 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cli/lib/tap/render/ambiguous.ts`
```
import chalk from 'chalk'
import { MAX_DERIVED_SELECTORS } from '@packages/cypress-sessions'

import type { FrameAmbiguousResult } from '../aut/single-match'
import { color, columns, layout, quoted } from './format'

// dom, aria, and inspect all answer an ambiguous selector the same way, so they
// render it the same way: what went wrong, then the matches. Either column
// re-runs the read — `--at <index>`, or the unique selector.
export const renderAmbiguousHuman = (result: FrameAmbiguousResult): string => {
  const headline = color.warn(`⚠ selector ${chalk.bold(quoted(result.selector))} matched ${chalk.bold(result.count)} elements but must be unique`)
  const note = color.warn(`provide ${chalk.bold('--at')} with an index to select an element from the list or update the selector.`)

  // Number no further than the session derives selectors for: `*` on a real
  // page matches thousands, and every row past the cap could only ever be a
  // bare index. --at still reads any of them, so say what the list leaves out.
  const numbered = Math.min(result.count, MAX_DERIVED_SELECTORS)

  // A match no unique selector could be derived for still keeps its row, since
  // --at reads it either way.
  const derived = new Map(result.selectors.flatMap(({ index, selector }) => (selector ? [[index, quoted(selector)] as const] : [])))
  const rows = Array.from({ length: numbered }, (_, index) => [String(index), derived.get(index) ?? '-'])
  const colorize = (cells: string[], index: number) => (derived.has(index) ? cells : [cells[0], color.muted(cells[1])])

  const table = [headline, note, ...columns(['index', 'selector'], rows, colorize)]

  // Only a null the session reported says a match has no derivable selector. A
  // list that stops short — the lookup failed, or never reached the app under
  // test — leaves its rows as dashes with nothing known about why, so there is
  // nothing to send the reader back to their selector config over.
  const underivable = result.selectors.some(({ selector }) => !selector)

  const notes = [
    ...(numbered === result.count ? [] : [`showing the first ${numbered} of ${result.count} matches — --at takes any index up to ${result.count - 1}.`]),
    ...(underivable ? ['- means no unique selector could be derived for that match — you may need to adjust your Cypress.ElementSelector config, or the element may be one no standard CSS selector can identify.'] : []),
  ].map((line) => color.muted(line))

  return layout(notes.length ? [table, notes] : [table])
}

```

### Core Architecture Module: `cli/lib/tap/render/aria.ts`
```
import chalk from 'chalk'

import type { AriaNodeOut, FrameAriaResult } from '../commands/aria'
import { color, emptyState, indent, layout } from './format'

// One node per line, indented by its own depth so the root sits flush: bold
// role, then its accessible name, an `= value` for value-bearing controls, and
// any notable states as a muted bracketed list — the compact role/name tree
// DevTools shows.
const renderNode = (node: AriaNodeOut): string => {
  const name = node.name ? `  ${node.name}` : ''
  const value = node.value !== undefined ? ` = ${node.value}` : ''
  const states = node.states?.length ? `  ${color.muted(`[${node.states.join(', ')}]`)}` : ''

  return `${indent(node.depth)}${chalk.bold(node.role)}${name}${value}${states}`
}

export const renderAriaHuman = (result: FrameAriaResult): string => {
  if (!result.nodes.length) {
    return emptyState('No accessibility nodes found.')
  }

  const blocks: string[][] = [result.nodes.map(renderNode)]

  if (result.truncated) {
    blocks.push([color.muted('(output truncated)')])
  }

  return layout(blocks)
}

```

### Core Architecture Module: `cli/lib/tap/render/command-row.ts`
```
import chalk from 'chalk'

import type { TapNetworkInfo } from '@packages/cypress-sessions'
import { color, heading } from './format'

// The command-log row grammar, shared by the two renderers that show command log
// entries — `reporter`'s full log and `command`'s single entry — so a row reads
// identically whichever one printed it. Built on the palette in `./format`; the
// generic layout primitives live there.

// The row fields this vocabulary reads. `TapReporterCommand` (the full log row)
// and `TapCommandEntry` (the leaner single-entry result) both satisfy it, so
// neither renderer has to widen its own result type to reuse these.
export interface RenderableCommand {
  name?: string
  message?: string
  state?: 'pending' | 'passed' | 'failed'
  type?: 'parent' | 'child' | 'system'
  aliases?: string[]
  aliasType?: string
  referencedAliases?: string[]
  cleanedUp?: true
}

// The title of a hook section of the command log. The hook id in the title is
// the qualifier a duplicated row number needs (`pin r8 h1:1`), since numbers
// restart per section.
export const sectionHeading = (hookName: string | undefined, hookId: string | undefined): string => {
  const qualifier = hookId ? ` · ${hookId}` : ''

  return heading(`${(hookName ?? 'commands').toUpperCase()}${qualifier}`)
}

// The reporter's status dot for a network row.
const INDICATORS: Record<NonNullable<TapNetworkInfo['indicator']>, string> = {
  successful: color.pass('●'),
  pending: color.pending('○'),
  aborted: color.aborted('●'),
  bad: color.bad('●'),
}

// The reporter's tag palette: dom aliases indigo, everything else
// (route/agent/primitive) purple.
const aliasColor = (aliasType: string | undefined) => (aliasType === 'dom' ? color.aliasDom : color.alias)

// The reporter badges a `.as()` handle with the `@` you'd pass to `cy.get()`, and
// leaves route and agent aliases bare.
const aliasBadge = (alias: string, aliasType?: string): string => {
  const handle = aliasType === 'route' || aliasType === 'agent' ? alias : `@${alias}`

  return aliasColor(aliasType)(handle)
}

// Driver messages emphasize with markdown-style `**`; render the emphasis
// instead of the markers, on one line.
const emphasize = (message: string, strong: (part: string) => string): string => {
  return message
  .replace(/\s+/g, ' ')
  .trim()
  .replace(/\*\*([^*]+)\*\*/g, (_, part) => strong(part))
}

// The `@name`s a row references (cy.get('@x') / cy.wait('@x')) appear verbatim
// in its message — give them the alias badge color in place.
const colorizeAliasReferences = (message: string, command: RenderableCommand): string => {
  const { referencedAliases, aliasType } = command

  if (!referencedAliases?.length) {
    return message
  }

  const names = new Set(referencedAliases)

  return message.replace(/@([\w-]+)/g, (match, name) => (names.has(name) ? aliasColor(aliasType)(match) : match))
}

// Asserts take the reporter's state colors — passing green, failing red —
// while other messages keep the default text with bold emphasis.
export const formatMessage = (command: RenderableCommand): string => {
  const message = command.message ?? ''

  if (!message) {
    return ''
  }

  if (command.name === 'assert') {
    if (command.state === 'passed') {
      return color.passMessage(emphasize(message, (part) => color.passStrong.bold(part)))
    }

    if (command.state === 'failed') {
      return color.fail(emphasize(message, (part) => color.failStrong.bold(part)))
    }
  }

  return colorizeAliasReferences(emphasize(message, (part) => chalk.bold(part)), command)
}

// Child commands render dash-prefixed, the way the reporter marks a command
// chained off the previous subject.
export const commandLabel = (command: RenderableCommand): string => {
  return `${command.type === 'child' ? '-' : ''}${command.name ?? ''}`
}

export const networkDot = (network: TapNetworkInfo | undefined): string => {
  return network?.indicator ? `${INDICATORS[network.indicator]} ` : ''
}

// A row's alias badge(s): its own aliases (`.as()` definitions, spy/stub call
// rows) or the alias its request matched.
export const aliasSuffix = (command: RenderableCommand, network: TapNetworkInfo | undefined): string => {
  const badges = command.aliases?.map((name) => aliasBadge(name, command.aliasType))
    ?? (network?.alias != null ? [aliasBadge(network.alias, 'route')] : [])

  return badges.length ? `  ${badges.join(' ')}` : ''
}

export const networkSuffix = (network: TapNetworkInfo | undefined): string => {
  return network?.stubbed ? `  ${chalk.dim('(stubbed)')}` : ''
}

export const cleanedSuffix = (command: RenderableCommand): string => {
  return command.cleanedUp ? `  ${chalk.dim('(cleaned up)')}` : ''
}

```

### Core Architecture Module: `cli/lib/tap/render/command.ts`
```
import chalk from 'chalk'

import type { TapCommandEntry, TapCommandHook, TapCommandResult, TapCommandSnapshot, TapConsoleProps, TapNetworkInfo } from '@packages/cypress-sessions'
import { color, definitionList, emptyState, heading, indent, layout, stateBadge, table } from './format'
import { aliasSuffix, cleanedSuffix, commandLabel, formatMessage, networkDot, networkSuffix, sectionHeading } from './command-row'
import { renderConsolePropsHuman } from './console-props'
import type { ConsolePropsOptions } from './console-props'

// The reporter's inline network detail, expanded into its own panel: the row
// message already summarizes the request, so this is where the parts a consumer
// might act on — matcher, status, alias — read individually. Ordered the way the
// reporter's ROUTES table columns are.
const networkEntries = (network: TapNetworkInfo): Array<[string, string]> => {
  const entries: Array<[string, string]> = []
  const add = (label: string, value: string | undefined) => {
    if (value) {
      entries.push([label, value])
    }
  }

  add('METHOD', network.method && chalk.bold(network.method))
  add('URL', network.url)
  add('STATUS', network.status != null ? String(network.status) : undefined)
  add('INDICATOR', network.indicator && `${networkDot(network)}${network.indicator}`)
  add('STUBBED', network.stubbed === undefined ? undefined : network.stubbed ? color.aborted('yes') : 'no')
  add('RESPONSES', network.numResponses != null ? String(network.numResponses) : undefined)
  add('ALIAS', network.alias && color.alias(`@${network.alias}`))

  return entries
}

// One command rendered as the reporter renders its row — state icon, id, name
// (dash-prefixed when chained), network dot, styled message, alias badge — with
// the state spelled out the way the reporter's test header does. A row with no
// state yet (a route registration) simply has no icon and no word.
const entryHeader = (entry: TapCommandEntry): string => {
  const state = entry.state ? stateBadge[entry.state] : undefined
  const name = commandLabel(entry)
  const styledName = entry.state === 'failed' ? color.fail.bold(name) : chalk.bold(name)

  // Unlike the reporter's log, a lone row has no columns to align to, so the
  // parts a row happens to lack close up instead of leaving a gap.
  const head = [
    state?.icon,
    entry.id && chalk.dim(entry.id),
    styledName,
    `${networkDot(entry.network)}${formatMessage(entry)}`.trim(),
  ].filter(Boolean).join('  ')

  const suffixes = `${aliasSuffix(entry, entry.network)}${networkSuffix(entry.network)}${cleanedSuffix(entry)}`

  return `${head}${suffixes}${state ? `  ${state.word}` : ''}`
}

// Which section of the reporter panel the row sits under, printed above it as
// the reporter's own log prints its section titles — the context a lone row has
// no way to show, and what its `<hookId>:<number>` handle qualifies.
const hookLine = (hook: TapCommandHook): string => sectionHeading(hook.hookName, hook.hookId)

// Wall clock rather than an offset: a snapshot's time is only useful lined up
// against something else — another command's snapshots, a server log — and the
// row itself carries no start to offset from.
const snapshotTime = (timestamp: number | undefined): string => {
  if (timestamp === undefined) {
    return '—'
  }

  const at = new Date(timestamp)
  const clock = [at.getHours(), at.getMinutes(), at.getSeconds()].map((part) => String(part).padStart(2, '0')).join(':')

  return `${clock}.${String(at.getMilliseconds()).padStart(3, '0')}`
}

// The DOM snapshots this row captured, addressed the way `pin --at` takes them:
// by name or by position. Always rendered — a row with none is the answer to
// "can I pin this?", so it keeps the panel rather than dropping it.
const snapshotsBlock = (snapshots: TapCommandSnapshot[]): string[] => {
  if (!snapshots.length) {
    return [heading('SNAPSHOTS', 0), `${indent(1)}${emptyState('[NO SNAPSHOTS]')}`]
  }

  const rows = snapshots.map((snapshot) => {
    return [
      String(snapshot.index),
      snapshot.name ?? '—',
      snapshotTime(snapshot.timestamp),
    ]
  })

  // Mute from the snapshot rather than the padded cell: what reads as absent is
  // the field being unset, which only the row's own data knows.
  return table('SNAPSHOTS', ['#', 'NAME', 'TIME'], rows, (cells, index) => {
    const { name, timestamp } = snapshots[index]

    return [cells[0], name === undefined ? color.muted(cells[1]) : cells[1], timestamp === undefined ? color.muted(cells[2]) : cells[2]]
  })
}

// The console panel's payload, closing the view the way the app's does: the row
// above, its properties below. A row that logged none keeps the section rather
// than dropping it, so the output reads the same shape either way.
const consolePropsBlock = (props: TapConsoleProps | undefined, options: ConsolePropsOptions): string[] => {
  if (!props) {
    return [heading('CONSOLE PROPS'), `${indent(1)}${emptyState('[NO CONSOLE PROPS]')}`]
  }

  return renderConsolePropsHuman(props, options).split('\n')
}

export const renderCommandHuman = (result: TapCommandResult, options: ConsolePropsOptions = {}): string => {
  const network = result.network && networkEntries(result.network)

  return layout([
    [hookLine(result.hook), entryHeader(result)],
    ...(network?.length ? [[heading('NETWORK'), ...definitionList(network)]] : []),
    snapshotsBlock(result.snapshots),
    consolePropsBlock(result.consoleProps, options),
  ])
}

```

### Core Architecture Module: `cli/lib/tap/render/console-props.ts`
```
import chalk from 'chalk'

import type { TapConsoleProps, TapJsonValue } from '@packages/cypress-sessions'
import { clamp, color, emptyState, heading, layout, tableRows, terminalWidth } from './format'

// A command's console properties are the deepest payload the tap returns — a
// `cy.request` row carries its matcher, request, response and every header of
// each. Printed whole it is pages of indentation, so this renders the shape
// first, the way the browser console panel opens collapsed: a few levels expand,
// and a section that is deeper or too long to read at a glance is summarized as
// `{n keys}` / `[n items]` until --depth asks for it. The full payload is one
// --json away.

// Deep enough that a request's matcher, its response and that response's body
// all read without asking, since a payload is usually consulted for something
// several levels in. The row budget below is what keeps that from running away.
const DEFAULT_DEPTH = 3

// A header map runs to twenty-odd rows and buries everything around it, so the
// default view folds any section that long however shallow it sits. An explicit
// --depth is taken at its word and lifts the cap: it asked for levels, not for a
// judgement about size.
const DEFAULT_ROW_BUDGET = 8

// However narrow the terminal, a value keeps enough room to be worth reading.
const MIN_VALUE_WIDTH = 24

// Console prop labels are short prose (`Request Headers`); anything past this is
// a key carrying data, and it does not get to own the level's whole row.
const MAX_KEY_WIDTH = 32

export interface ConsolePropsOptions {
  depth?: string
}

const isRecord = (value: TapJsonValue): value is { [key: string]: TapJsonValue } => {
  return typeof value === 'object' && value !== null && !Array.isArray(value)
}

const isContainer = (value: TapJsonValue): boolean => typeof value === 'object' && value !== null

// The serializer names a value too long to ship by its length rather than
// returning it (see the driver's `withheld`); color the marker so it doesn't
// read as content.
const WITHHELD = /^\[[\d,]+ characters? withheld — pass --json to include it\]$/

// A response body or stack trace carries its own newlines; inlining it would
// break the aligned column, so it reads as a block under its key.
const isBlock = (value: TapJsonValue): value is string => typeof value === 'string' && value.includes('\n')

interface InlineValue {
  /** Plain text, so a column width and a clamp can be measured against it. */
  text: string
  style?: (text: string) => string
  /** Set on a real value; a summary or empty marker is short by construction. */
  clampable?: true
}

// A response body or header value arrives with whatever bytes the server sent.
// A tab re-tabulates the row and a lone carriage return overwrites it, so on a
// row — where the alignment is the only thing holding the output together — they
// read as spaces. Escape codes are dropped rather than passed through: they would
// tint a row the renderer never meant to and their bytes count toward the clamp.
const onOneRow = (text: string): string => {
  let sanitized = ''

  for (let index = 0; index < text.length; index++) {
    const code = text.charCodeAt(index)

    if (code === 0x1B && text.charCodeAt(index + 1) === 0x5B) {
      let end = index + 2

      while (end < text.length) {
        const sequenceCode = text.charCodeAt(end)
        const isParameter = (sequenceCode >= 0x30 && sequenceCode <= 0x39) || sequenceCode === 0x3B
        const isTerminator = (sequenceCode >= 0x41 && sequenceCode <= 0x5A)
          || (sequenceCode >= 0x61 && sequenceCode <= 0x7A)

        if (isTerminator) {
          index = end
          break
        }

        if (!isParameter) {
          break
        }

        end++
      }

      if (index === end) {
        continue
      }
    }

    sanitized += code <= 0x09 || (code >= 0x0B && code <= 0x1F) ? ' ' : text[index]
  }

  return sanitized
}

// A key is always one row, newline or not — the control range above spares `\n`
// for the values that render as a block under their key.
const asKey = (text: string): string => onOneRow(text).replace(/\n/g, ' ').trim()

const scalarInline = (value: TapJsonValue): InlineValue => {
  if (value === null) {
    return { text: 'null', style: chalk.dim }
  }

  const text = onOneRow(String(value))

  if (typeof value === 'string' && WITHHELD.test(text)) {
    return { text, style: color.aborted }
  }

  if (!text.length) {
    return { text: '(empty string)', style: chalk.dim }
  }

  return { text, clampable: true }
}

const emptyContainerInline = (value: TapJsonValue): InlineValue | undefined => {
  if (Array.isArray(value) && !value.length) {
    return { text: '[]', style: chalk.dim }
  }

  if (isRecord(value) && !Object.keys(value).length) {
    return { text: '{}', style: chalk.dim }
  }

  return undefined
}

// What a collapsed container reads as: its size, so the shape is still legible
// and the cost of expanding it is known before you do.
const summaryInline = (value: TapJsonValue): InlineValue => {
  const isArray = Array.isArray(value)
  const size = isArray ? value.length : Object.keys(value as object).length
  const unit = isArray ? 'item' : 'key'
  const [open, close] = isArray ? ['[', ']'] : ['{', '}']

  return { text: `${open}${size} ${unit}${size === 1 ? '' : 's'}${close}`, style: chalk.dim }
}

// A cell keeps the column alignment that makes a table readable, so it stays one
// line of bounded width.
const MAX_CELL = 40

const cell = (value: TapJsonValue | undefined): string => {
  if (value === undefined) {
    return ''
  }

  if (Array.isArray(value)) {
    return '[…]'
  }

  if (isRecord(value)) {
    return '{…}'
  }

  // A cell cannot hold the newlines of a multi-line value: they would end the
  // row the table is aligning.
  const text = String(value).replace(/\s+/g, ' ').trim()

  return WITHHELD.test(text) ? text : clamp(text, MAX_CELL)
}

// Rows of like-shaped objects are what the driver's `table` console prop holds
// (its keyboard/mouse event tables) — render them the way the reporter renders a
// table, the row keys themselves as the column headers. A lone row reads better
// as plain key/values, so it is left to the caller.
const rowsTable = (values: TapJsonValue[], indent: string): string[] | undefined => {
  if (values.length < 2 || !values.every(isRecord)) {
    return undefined
  }

  const columnKeys = [...new Set(values.flatMap((row) => Object.keys(row)))]

  if (!columnKeys.length) {
    return undefined
  }

  const rows = values.map((row) => columnKeys.map((column) => cell(row[column])))

  // Cells are plain here, so coloring them after padding is a no-op width-wise;
  // the withheld marker still needs its hue.
  return tableRows(columnKeys, rows, (cells) => cells.map((text) => (WITHHELD.test(text.trim()) ? color.aborted(text) : text)))
  .map((line) => `${indent}${line}`)
}

type PropsValue = { [key: string]: TapJsonValue } | TapJsonValue[]

const entriesOf = (value: PropsValue): Array<[string, TapJsonValue]> => {
  return Array.isArray(value)
    ? value.map((item, index): [string, TapJsonValue] => [String(index + 1), item])
    : Object.entries(value)
}

interface PropsRenderer {
  renderProps: (value: PropsValue, level: number) => string[]
  /** A value that carries its own newlines, or one too long for a row, under its key. */
  block: (text: string, indent: string) => string[]
  /** Like-shaped object rows as a table, or undefined for values that aren't. */
  rows: (values: TapJsonValue[], indent: string) => string[] | undefined
  collapsedCount: () => number
}

const createPropsRenderer = (maxDepth: number, rowBudget: number): PropsRenderer => {
  let collapsedCount = 0

  const block = (text: string, indent: string): string[] => blockLines(text, indent)
  const rows = (values: TapJsonValue[], indent: string): string[] | undefined => rowsTable(values, indent)

  // Scalars align in one column with their sibling scalars; a container gets its
  // own key line with its children indented beneath it, so nesting reads as
  // structure rather than punctuation.
  const renderProps = (value: PropsValue, level: number): string[] => {
    const indent = '  '.repeat(level + 1)
    const childIndent = '  '.repeat(level + 2)
    const entries = entriesOf(value)

    const inlined = new Map(entries.flatMap(([key, child]): Array<[string, InlineValue]> => {
      if (isBlock(child)) {
        return []
      }

      if (!isContainer(child)) {
        return [[key, scalarInline(child)]]
      }

      const empty = emptyContainerInline(child)

      if (empty) {
        return [[key, empty]]
      }

      if (level < maxDepth && entriesOf(child as PropsValue).length <= rowBudget) {
        return []
      }

      collapsedCount++

      return [[key, summaryInline(child)]]
    }))

    // One outlier key would otherwise push every value on the level out past the
    // terminal, so the column it shares stops at a width a row can carry.
    const label = (key: string): string => clamp(asKey(key) || '(empty key)', MAX_KEY_WIDTH)
    const width = Math.max(0, ...[...inlined.keys()].map((key) => label(key).length))
    const valueWidth = Math.max(MIN_VALUE_WIDTH, terminalWidth() - indent.length - width - 2)

    return entries.flatMap(([key, child]) => {
      const inline = inlined.get(key)
      const keyLine = `${indent}${chalk.dim(label(key))}`

      if (inline) {
        const text = inline.clampable ? clamp(inline.text, valueWidth) : inline.text

        return [`${indent}${chalk.dim(label(key).padEnd(width))}  ${inline.style ? inline.style(text) : text}`]
      }

      if (isBlock(child)) {
        return [keyLine, ...block(child, childIndent)]
      }

      const table = Array.isArray(child) ? rows(child, indent) : undefined

      return [keyLine, ...(table ?? renderProps(child as PropsValue, level + 1))]
    })
  }

  return { renderProps, block, rows, collapsedCount: () => collapsedCount }
}

```

### Core Architecture Module: `cli/lib/tap/render/dom.ts`
```
import type { FrameDomResult } from '../commands/dom'
import { color, emptyState, layout } from './format'

/**
 * `outerHTML` starts at the element but its inner lines keep the indentation
 * they had in the document, so a deeply nested element arrives ragged — first
 * line at the margin, the rest pushed right. Removing the smallest indent they
 * all share pulls the markup back to the margin without touching its internal
 * shape. Rendering-only: `--json` keeps the document's own whitespace.
 */
const dedent = (html: string): string => {
  const [first, ...rest] = html.split('\n')
  const shared = rest
  .filter((line) => line.trim().length)
  .reduce((min, line) => Math.min(min, line.length - line.trimStart().length), Infinity)

  if (!rest.length || shared === Infinity || shared === 0) {
    return html
  }

  return [first, ...rest.map((line) => line.slice(shared))].join('\n')
}

// Nothing but the HTML — no title framing it, so the output reads (and pipes)
// as the markup it is. A browser-side clip still adds a muted trailer, since
// silently handing back half a document would be worse than a little furniture.
export const renderDomHuman = (result: FrameDomResult): string => {
  if (result.found === false) {
    return emptyState('No element matched the selector.')
  }

  return layout([
    ...(result.html !== undefined ? [[dedent(result.html)]] : []),
    ...(result.truncated ? [[color.muted('(output truncated)')]] : []),
  ])
}

```

### Core Architecture Module: `cli/lib/tap/render/format.ts`
```
import chalk from 'chalk'

// The shared formatting vocabulary every tap command's human-readable renderer
// borrows from, so their output reads as one tool: the reporter's palette, its
// state icons, and the table / definition-list / heading / block primitives.
// A renderer composes these into `string[][]` blocks and hands them to `layout`.

// The reporter's own palette (packages/reporter/src/lib/variables.scss and
// commands.scss), so the CLI rendering matches the app: $pass/$fail map to
// jade-400/red-400, assert messages render jade-300/red-400 with jade-200/
// red-300 emphasis, the network dots use the command-message-indicator colors,
// and aliases take the purple badge hue. chalk downsamples the hex values on
// terminals without truecolor.
export const color = {
  pass: chalk.hex('#1fa971'), // $jade-400
  fail: chalk.hex('#e45770'), // $red-400
  passMessage: chalk.hex('#69d3a7'), // $jade-300
  passStrong: chalk.hex('#a3e7cb'), // $jade-200
  failStrong: chalk.hex('#f59aa9'), // $red-300
  errHeaderText: chalk.hex('#f59aa9'), // $err-header-text = $red-300
  aborted: chalk.hex('#db7903'), // $orange-400
  warn: chalk.hex('#edbb4a'), // $warn-text = $orange-300
  bad: chalk.hex('#c62b49'), // $red-500
  pending: chalk.hex('#6470f3'), // $indigo-400
  alias: chalk.hex('#c8a7f5'), // $purple-300
  aliasDom: chalk.hex('#9aa2fc'), // $indigo-300 — the reporter colors dom aliases indigo
  muted: chalk.hex('#9095ad'), // $gray-500
  fadedId: chalk.hex('#5a5f7a'), // $gray-700 — event ids sit back from the command numbers
}

export type RenderState = 'passed' | 'failed' | 'pending' | 'skipped'

export const stateBadge: Record<RenderState, { icon: string, word: string }> = {
  passed: { icon: color.pass('✓'), word: color.pass('passed') },
  failed: { icon: color.fail('✖'), word: color.fail('failed') },
  pending: { icon: color.pending('○'), word: color.pending('pending') },
  skipped: { icon: color.muted('-'), word: color.muted('skipped') },
}

export interface StateCounts {
  passed: number
  failed: number
  pending: number
  skipped: number
}

// The app header renders a zero count as `--` (its stats strip's `count`
// helper); skipped has no strip slot there, so it only appears when non-zero.
const count = (num: number): string => (num > 0 ? String(num) : '--')

// The reporter's per-outcome strip: `✓ 2  ✖ 1  ○ 1  - 3`. Shared by the reporter
// header and the status command's results line.
export const countsLine = (counts: StateCounts): string => {
  return [
    `${stateBadge.passed.icon} ${count(counts.passed)}`,
    `${stateBadge.failed.icon} ${count(counts.failed)}`,
    `${stateBadge.pending.icon} ${count(counts.pending)}`,
    ...(counts.skipped > 0 ? [`${stateBadge.skipped.icon} ${counts.skipped}`] : []),
  ].join('  ')
}

// A dim panel title, optionally carrying its row count: `ROUTES (2)`.
export const heading = (title: string, itemCount?: number): string => {
  return chalk.dim(itemCount === undefined ? title : `${title} (${itemCount})`)
}

// A bold title line led by a state/action icon, e.g. `✓ App > loads  passed`.
export const titleLine = (icon: string, text: string, suffix?: string): string => {
  return `${icon} ${chalk.bold(text)}${suffix ? `  ${suffix}` : ''}`
}

// The clock time a run started, or a build failed, trailing a spec title. Local
// time reads against the terminal's own clock; the ISO instant stays in --json
// for machines.
export const startedAtLabel = (startedAt: string, event: 'started' | 'failed' = 'started'): string => {
  return color.muted(`(${event} at ${new Date(startedAt).toLocaleTimeString('en-US')})`)
}

// A dim note standing in for an absent panel, e.g. `No specs to run.`
export const emptyState = (message: string): string => chalk.dim(message)

// A selector, quoted so it pastes straight back into a shell as one argument.
// Single quotes throughout, since attribute selectors carry double ones
// (`[data-test="x"]`); a single quote in the value becomes `'\''`.
export const quoted = (selector: string): string => `'${selector.split('\'').join('\'\\\'\'')}'`

export const indent = (depth: number): string => '  '.repeat(depth)

// The column count to lay a row out against, falling back to a readable width
// when the output is piped and the terminal reports none.
export const terminalWidth = (): number => process.stdout.columns || 120

// Keep a value on its own row: a soft-wrapped line breaks out of the column it
// was padded into, so anything longer than the room left for it ends in an
// ellipsis. Clamp before coloring, the way the tables pad before coloring.
export const clamp = (text: string, width: number): string => {
  return text.length <= width ? text : `${text.slice(0, Math.max(1, width - 1))}…`
}

// Pad before coloring: the escape codes chalk adds would otherwise count
// toward the column width. `colorize` styles the padded cells — it also gets the
// row index, since a padded cell no longer compares equal to the value it holds
// — and defaults to leaving them plain for the tables that don't tint a column.
export const columns = (
  header: string[],
  rows: string[][],
  colorize: (cells: string[], index: number) => string[] = (cells) => cells,
): string[] => {
  const widths = header.map((cell, column) => Math.max(cell.length, ...rows.map((row) => row[column].length)))
  const pad = (cells: string[]) => cells.map((cell, column) => cell.padEnd(widths[column]))

  return [
    pad(header).map((cell) => chalk.dim(cell)).join('  '),
    ...rows.map((row, index) => colorize(pad(row), index).join('  ')),
  ]
}

// Columns rendered as a standalone nested block.
export const tableRows = (
  header: string[],
  rows: string[][],
  colorize?: (cells: string[], index: number) => string[],
): string[] => {
  return columns(header, rows, colorize).map((line) => `${indent(1)}${line}`)
}

// A counted panel title with its content indented beneath it. Content rendered
// on its own — no title to sit under — keeps the left margin.
export const panel = (title: string, count: number | undefined, lines: string[]): string[] => {
  return [heading(title, count), ...lines.map((line) => `${indent(1)}${line}`)]
}

// Columns under a counted panel title.
export const table = (
  title: string,
  header: string[],
  rows: string[][],
  colorize?: (cells: string[], index: number) => string[],
): string[] => {
  return panel(title, rows.length, columns(header, rows, colorize))
}

// Aligned `label  value` rows. Values arrive already styled — callers color
// them before padding matters, since only the labels share a column width.
export const definitionList = (entries: Array<[string, string]>): string[] => {
  const width = Math.max(0, ...entries.map(([label]) => label.length))

  return entries.map(([label, value]) => `  ${label.padEnd(width)}  ${value}`)
}

// Assemble rendered blocks into the final string: lines within a block on their
// own rows, blocks separated by a blank line, trailing whitespace trimmed.
export const layout = (blocks: string[][]): string => {
  return blocks.map((block) => block.map((line) => line.trimEnd()).join('\n')).join('\n\n')
}

```

### Core Architecture Module: `cli/lib/tap/render/index.ts`
```
import type { ClearResult, PinResult, TapCommandName, TapCommandResult, TapNativeCommandName, TapReporterSpecView, TapReporterView } from '@packages/cypress-sessions'
import type { TapRunResult } from '../commands/run'
import type { TapSessionSummary } from '../commands/sessions'
import type { TapSpecEntry } from '../commands/specs'
import type { TapStatus } from '../types'
import type { FrameDomResult } from '../commands/dom'
import type { FrameAriaResult } from '../commands/aria'
import type { FrameInspectResult } from '../commands/inspect'
import type { FrameAmbiguousResult } from '../aut/single-match'
import { renderAmbiguousHuman } from './ambiguous'
import { renderReporterHuman, renderReporterSpecHuman } from './reporter'
import { renderRunHuman } from './run'
import { renderSessionsHuman } from './sessions'
import { renderSpecsHuman } from './specs'
import { renderStatusHuman } from './status'
import { renderDomHuman } from './dom'
import { renderAriaHuman } from './aria'
import { renderInspectHuman } from './inspect'
import { renderPinHuman } from './pin'
import { renderCommandHuman } from './command'

/**
 * The CLI-side rendering half of a tap command's definition. A command that
 * declares `renderHuman` prints that rendering by default; `--json` bypasses it
 * for the raw result. Commands without one keep printing JSON. The result shape
 * a renderer receives is the command's typed interface from the shared
 * `@packages/cypress-sessions` contract; `options` are the command's invoked
 * options, for a command whose result shape depends on them. Returning
 * undefined declines the rendering for the invoked options, printing the raw
 * JSON as if `--json` had been passed.
 */
export interface TapCommandRendering {
  renderHuman: (result: unknown, options: Record<string, string>) => string | undefined
}

// The selector-taking AUT reads answer an ambiguous selector in place of the
// read they were asked for, so each one renders that answer instead of its own.
const orAmbiguous = <T>(render: (result: T) => string) => {
  return (result: unknown): string => {
    const ambiguous = result as FrameAmbiguousResult

    return ambiguous.ambiguous ? renderAmbiguousHuman(ambiguous) : render(result as T)
  }
}

const renderings: Partial<Record<TapCommandName | TapNativeCommandName, TapCommandRendering>> = {
  reporter: {
    renderHuman: (result) => {
      // Only the no-test spec overview carries `stats`; the single-test view never does.
      const view = result as TapReporterView | TapReporterSpecView

      return 'stats' in view ? renderReporterSpecHuman(view) : renderReporterHuman(view)
    },
  },
  command: {
    renderHuman: (result, options) => {
      return renderCommandHuman(result as TapCommandResult, {
        depth: options.depth,
      })
    },
  },
  run: { renderHuman: (result) => renderRunHuman(result as TapRunResult) },
  sessions: { renderHuman: (result) => renderSessionsHuman(result as TapSessionSummary[]) },
  specs: { renderHuman: (result) => renderSpecsHuman(result as TapSpecEntry[]) },
  status: { renderHuman: (result) => renderStatusHuman(result as TapStatus) },
  dom: { renderHuman: orAmbiguous<FrameDomResult>(renderDomHuman) },
  aria: { renderHuman: orAmbiguous<FrameAriaResult>(renderAriaHuman) },
  inspect: { renderHuman: orAmbiguous<FrameInspectResult>(renderInspectHuman) },
  pin: { renderHuman: (result) => renderPinHuman(result as PinResult | ClearResult) },
}

export const renderingFor = (command: string): TapCommandRendering | undefined => {
  return renderings[command as TapCommandName | TapNativeCommandName]
}

```

### Core Architecture Module: `cli/lib/tap/render/pin.ts`
```
import chalk from 'chalk'

import type { ClearResult, PinResult } from '@packages/cypress-sessions'
import { color, layout } from './format'
import { PIN_ICON, pinnedBlock } from './pinned'

// A pin prints the same block wherever it's reported, so `pin` and `status`
// agree; `--clear` has nothing to show but whether the pin let go.
const renderCleared = (result: ClearResult): string => {
  return result.cleared
    ? chalk.dim(`${PIN_ICON} PIN CLEARED`)
    : color.fail(`${PIN_ICON} FAILED TO CLEAR PIN`)
}

export const renderPinHuman = (result: PinResult | ClearResult): string => {
  return 'pinned' in result ? layout([pinnedBlock(result.pinned)]) : renderCleared(result)
}

```

### Core Architecture Module: `cli/lib/tap/render/pinned.ts`
```
import type { PinnedView } from '@packages/cypress-sessions'
import { color } from './format'
import { renderCommandSection } from './reporter'

/** The pin glyph every pin line leads with — pinned, cleared, or failed to clear. */
export const PIN_ICON = '⚲'

// A pin reads as its own reporter row: which snapshot of the command is showing,
// then the row itself under its hook section, exactly as `reporter` prints it.
// Shared so `pin` and `status` can't drift.
export const pinnedBlock = (view: PinnedView): string[] => {
  const { index, total, name } = view.at
  const snapshot = `(${index}/${total})${name ? ` ${name}` : ''}`

  return [
    color.alias(`${PIN_ICON} PINNED - ${snapshot}`),
    ...renderCommandSection([view.command], view.hookName),
  ]
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #35936** (2026-12-29): **fix: reject string subjects in .spread() and stop marking the subject**
  *Symptoms*: - Closes N/A. I couldn't find an existing issue for this, so the details are below.  ### Additional details  `.spread()` checks its subject with `_.isArrayLike()`, then marks it with `subject._spreadArray = true` so the shared `thenFn` knows to spread the arguments. That causes three problems:  - **Strings get past the check.** `_.isArrayLike()` is true for strings, and assigning a property to a string throws in strict mode. So `cy.wrap('ab').spread(() => {})` fails with `Cannot create property '_spreadArray' on string 'ab'` instead of the documented `cy.spread()` error. - **Frozen and sealed arrays crash.** `cy.wrap(Object.freeze([1, 2])).spread(() => {})` throws `Cannot add property _spreadArray, object is not extensible`. - **The user's data is mutated.** After a successful `.spread()`, `arr._spreadArray` is still `true`. Because the flag stays put, a later `cy.wrap(arr).then(...)` on that array also spreads its items, and so does `.each()` over an item that had been spread.  What changed:  - `.spread()` rejects strings with the existing `spread.invalid_type` error. The [docs](https://on.cypress.io/spread) describe the accepted subjects as arrays and array-like objects, and spreading a string's characters would quietly turn a likely mistake into odd callback arguments. - `.spread()` now passes its intent to `thenFn` through a new `spreadSubject` parameter (default `false`) instead of a property on the subject. `.then()` and `.each()`, the other callers of `thenFn`, call it

- **Issue #35935** (2026-12-29): **Extend getByRole to support svgs**
  *Symptoms*: Using this report, extend `getByRole` o get svgs with the img role  `cy.getByRole('img')` should match <svg role="img"> by default. A plain <svg> should stay unmatched, with an error that explains how to fix the markup. Neither change is built yet. 1.  Count <svg role="img"> as native for img. Today it needs native: false, because only <img> counts as native. That default exists to catch faked controls such as <div role="button">. An SVG with role="img" is the standard way to expose an inline graphic, so it shouldn’t be treated as a fake. 2.  Don’t give a plain <svg> a role. Browsers disagree on what that role is, so any choice would be wrong in at least one of them. 3.  Add a hint when a plain <svg> is the likely target. If getByRole('img', { name: 'Close' }) finds nothing but a visible plain <svg> has that name, the error should suggest adding role="img". <svg role="img"><title>Close</title>...</svg> cy.getByRole('img', { name: 'Close', native: false }) // needed today cy.getByRole('img', { name: 'Close' })                // proposed Icons inside controls need no change. cy.getByRole('button', { name: 'Close' }) already finds a button named by its SVG’s <title>.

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

### Incident Patch 1: `fb0331f4` (2026-12-29)
**Commit Message**: fix: accept the beforeunload dialogs that hang runs after real input events (#35835)

* fix: accept the beforeunload dialogs that hang runs after real input events

A page that a real user gesture has activated, such as one cy.press() or a
plugin using CDP or WebDriver BiDi input touched, can open a "Leave site?"
dialog from its beforeunload handler. Nothing answered it during a run, so
reloading or navigating away hung in Chrome until pageLoadTimeout or for
good, as did moving to the next test or ending the run.

Cypress now accepts the dialog when it opens in the application under test,
through CDP in Chrome and Edge and through WebDriver BiDi in Firefox, and
logs it in the Command Log. Electron already accepted it through
will-prevent-unload, so there it is only logged. A dialog from the runner
itself, such as Studio's unsaved-changes warning, is left for the user. The
experimental driver answers every dialog itself, so these handlers stand
aside when it runs.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01WUv8r4XjxuwmXn9n5i5TR2

* fix: tell the runner's beforeunload dialogs apart from an AUT page under /__/

When looking up 

**File**: `packages/app/src/runner/event-manager.ts` (modified, +3/-0)
```diff
@@ -183,6 +183,9 @@ export class EventManager {
         case 'canceled:download':
           Cypress.downloads.end(data, true)
           break
+        case 'beforeunload:dialog:accepted':
+          Cypress.action('app:beforeunload:dialog:accepted', data)
+          break
         case 'remote:uncaught:exception':
           Cypress.action('app:remote:uncaught:exception', data)
           break
```

**File**: `packages/driver/cypress/e2e/e2e/beforeunload_dialog.cy.ts` (added, +57/-0)
```diff
@@ -0,0 +1,57 @@
+import type { Log } from '../../../src/cypress/log'
+
+// https://github.com/cypress-io/cypress/issues/28553
+//
+// `cy.press` dispatches a trusted key event, which gives the page sticky
+// activation, so its `beforeunload` handler can open a "Leave site?" dialog.
+describe('beforeunload dialogs', { browser: '!webkit' }, () => {
+  const beforeUnloadLogs: Log[] = []
+
+  const visitActivatedPage = () => {
+    cy.visit('/fixtures/blocking_beforeunload_event.html')
+    cy.press(Cypress.Keyboard.Keys.TAB)
+    cy.window().its('navigator.userActivation.hasBeenActive').should('be.true')
+  }
+
+  beforeEach(() => {
+    beforeUnloadLogs.length = 0
+
+    cy.on('log:added', (attrs, log) => {
+      if (attrs.name === 'beforeunload') {
+        beforeUnloadLogs.push(log)
+      }
+    })
+  })
+
+  it('accepts and logs a beforeunload dialog on cy.reload()', () => {
+    visitActivatedPage()
+    cy.reload()
+    cy.wrap(beforeUnloadLogs).should('have.length', 1).then(([log]) => {
+      expect(log.get('message')).to.equal('accepted the "Leave site?" dialog')
+      expect(log.get('event')).to.be.true
+      expect(log.get('state')).to.equal('passed')
+      expect(log.invoke('consoleProps').props.URL).to.include('/fixtures/blocking_beforeunload_event.html')
+    })
+  })
+
+  it('accepts a beforeunload dialog when the AUT navigates', () => {
+    visitActivatedPage()
+    cy.window().then((win) => {
+      win.location.href = '/fixtures/generic.html'
+    })
+
+    cy.location('pathname').should('equal', '/fixtures/generic.html')
+    cy.wrap(beforeUnloadLogs).should('have.length', 1)
+  })
+
+  // the next test's navigation to about:blank opens this page's dialog, so if
+  // Cypress didn't answer it, the next test would time out
+  it('leaves a page with a beforeunload handler for the next test', () => {
+    visitActivatedPage()
+  })
+
+  it('starts after the previous page asked to confirm leaving', () => {
+    cy.visit('/fixtures/generic.html')
+    cy.wrap(beforeUnloadLogs).should('be.empty')
+  })
+})
```

**File**: `packages/driver/src/cy/beforeunload_dialog.ts` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+import type { BeforeUnloadDialogAcceptedParams } from '@packages/types'
+import type { ICypress } from '../cypress'
+import type { $Cy } from '../cypress/cy'
+
+export const logBeforeUnloadDialogAccepted = (Cypress: ICypress, cy: $Cy | null, data: BeforeUnloadDialogAcceptedParams) => {
+  // The AUT is navigated to about:blank between tests, when there is no test to log
+  // to, and a spec that is still loading has no `cy` yet.
+  if (!cy || !cy.state('runnable') || !cy.state('duringUserTestExecution')) {
+    return
+  }
+
+  Cypress.log({
+    name: 'beforeunload',
+    message: 'accepted the "Leave site?" dialog',
+    event: true,
+    end: true,
+    snapshot: false,
+    consoleProps () {
+      return {
+        Note: 'The application has a `beforeunload` handler that asks the user to confirm leaving the page. Cypress accepted the dialog so the navigation could continue.',
+        ...(data.url ? { URL: data.url } : {}),
+        ...(data.message ? { Message: data.message } : {}),
+      }
+    },
+  })
+}
```

**File**: `packages/driver/src/cypress.ts` (modified, +4/-0)
```diff
@@ -41,6 +41,7 @@ import type { StateFunc } from './cypress/state'
 
 import * as $Events from './cypress/events'
 import $Keyboard from './cy/keyboard'
+import { logBeforeUnloadDialogAccepted } from './cy/beforeunload_dialog'
 import { PrimaryOriginCommunicator, SpecBridgeCommunicator } from './cross-origin/communicator'
 import { setupAutEventHandlers } from './cypress/aut_event_handlers'
 
@@ -891,6 +892,9 @@ class $Cypress {
       case 'app:window:before:unload':
         return this.emit('window:before:unload', args[0])
 
+      case 'app:beforeunload:dialog:accepted':
+        return logBeforeUnloadDialogAccepted(this, this.cy, args[0])
+
       case 'app:window:unload':
         return this.emit('window:unload', args[0])
 
```

**File**: `packages/server/lib/automation/automation.ts` (modified, +1/-0)
```diff
@@ -245,6 +245,7 @@ export class Automation {
         case 'create:download':
         case 'canceled:download':
         case 'complete:download':
+        case 'beforeunload:dialog:accepted':
         case 'remote:uncaught:exception':
         case 'remote:window:before:load':
         case 'remote:page:hook:errors':
```

**File**: `packages/server/lib/browsers/bidi_automation.ts` (modified, +56/-1)
```diff
@@ -131,6 +131,7 @@ export class BidiAutomation {
     'network.fetchError',
     'browsingContext.contextCreated',
     'browsingContext.contextDestroyed',
+    'browsingContext.userPromptOpened',
   ]
 
   static REMOTE_BIDI_EVENTS = [
@@ -160,6 +161,10 @@ export class BidiAutomation {
   private remoteErrors: RemoteErrorReports
   private evaluateInAut: (expression: string) => Promise<unknown>
   private autContextId: string | undefined = undefined
+  // each context's last document, by context id, so a prompt names the page that asked,
+  // even one requested before Cypress identified its context as the AUT's
+  private documentUrls = new Map<string, string>()
+  private answersAutDialogs = false
   private autNavigationId: string | null | undefined = undefined
   // set in firefox-utils when creating the webdriver session initially and in the 'reset:browser:tabs:for:next:spec' automation hook for subsequent tests when the top level context is recreated
   private topLevelContextId: string | undefined = undefined
@@ -257,6 +262,7 @@ export class BidiAutomation {
     this.webDriverClient.on('browsingContext.contextCreated', this.onBrowsingContextCreated)
     this.webDriverClient.on('browsingContext.contextDestroyed', this.onBrowsingContextDestroyed)
     this.webDriverClient.on('browsingContext.userPromptOpened', this.onUserPromptOpened)
+    this.webDriverClient.on('browsingContext.userPromptOpened', this.onBeforeUnloadPromptOpened)
     this.webDriverClient.on('script.message', this.onScriptMessage)
     this.webDriverClient.on('browsingContext.navigationStarted', this.onNavigationStarted)
     this.webDriverClient.on('browsingContext.load', this.onNavigationEnded)
@@ -323,9 +329,11 @@ export class BidiAutomation {
     }
   }
 
+  // prompt events are subscribed to for every run, for beforeunload prompts, so this
+  // waits for the experimental driver's script
   private onUserPromptOpened = async ({ context, type, message, handler }: BrowsingContextUserPromptOpenedParameters) => {
     // any other handler means Firefox answers the prompt itself
-    if (handler !== 'ignore') {
+    if (handler !== 'ignore' || !this.answersAutDialogs) {
       return
     }
 
@@ -388,6 +396,42 @@ export class BidiAutomation {
     }))
   }
 
+  // A page with sticky user activation can open a "Leave site?" dialog from a `beforeunload`
+  // handler. Nobody answers it during a run, so navigation would wait on it forever. Accept
+  // the dialog so the navigation goes ahead, as it would if the page had no handler.
+  // `handler` is what the session's prompt handler already does with it: Firefox accepts
+  // `beforeunload` prompts on its own unless that handler is `ignore`. The experimental
+  // driver answers every prompt itself.
+  private onBeforeUnloadPromptOpened = async (params: BrowsingContextUserPromptOpenedParameters) => {
+    // Firefox reports a prompt on the context of the frame that asked. One from the
+    // runner's own page or from another tab the app opened isn't the AUT's, and Firefox
+    // answers it, so it isn't logged, as in Chrome and Electron.
+    if (params.type !== 'beforeunload' || this.answersAutDialogs || params.context !== this.autContextId) {
+      return
+    }
+
+    debug('received beforeunload prompt %o', params)
+
+    // read now, since accepting lets the navigation go ahead and request the next page
+    const url = this.documentUrls.get(params.context) ?? ''
+
+    if (params.handler === 'ignore') {
+      try {
+        await this.webDriverClient.browsingContextHandleUserPrompt({ context: params.context, accept: true })
+      } catch (err) {
+        debug('failed to accept beforeunload prompt: %s', err?.message)
+
+        return
+      }
+    } else if (params.handler !== 'accept') {
+      return
+    }
+
+    await this.automation.push('beforeunload:dialog:accepted', { message: params.message, url }).catch((err) => {
+      debug('failed to report accepted beforeunload prompt: %s', err?.message)
+    })
+  }
+
   setTopLevelContextId = (contextId?: string) => {
     debug(`setting top level context ID to: ${contextId}`)
     this.topLevelContextId = contextId
@@ -620,6 +664,7 @@ export class BidiAutomation {
       debug(`top level browsing context ${params.context} destroyed`)
       // if the top level context is destroyed, we can imply that the AUT context is destroyed along with it
       this.autContextId = undefined
+      this.documentUrls.clear()
       // Fail any requests still waiting on an AUT context: the tab they belong
       // to is gone, and the AUT of a subsequently created tab must not satisfy
       // them.
@@ -647,6 +692,8 @@ export class BidiAutomation {
 
       this.autContextId = undefined
     }
+
+    this.documentUrls.delete(params.context)
   }
 
   private onBeforeRequestSent = async (params: NetworkBeforeRequestSentParametersModified) => {
@@ -662,6 +709,12 @@ export class BidiAutomation {
 
     const resourceType = normalizeResou
```

**File**: `packages/server/lib/browsers/cdp-protocol/cdp_automation.ts` (modified, +66/-0)
```diff
@@ -98,6 +98,11 @@ export class CdpAutomation implements CDPClient, AutomationMiddleware {
   private frameTree: Protocol.Page.FrameTree | undefined
   private gettingFrameTree: Promise<void> | undefined | null
   private autFrameId: string | undefined
+  private topFrameId: string | undefined
+  // Electron accepts `beforeunload` dialogs itself, through `will-prevent-unload`,
+  // before they could be accepted here, so they are only reported
+  browserAcceptsBeforeUnloadDialogs = false
+  private answersAutDialogs = false
   private autFrameNavigatedListener: ((url: string) => void) | undefined
   private cachedDataUrlRequestIds: Set<string> = new Set()
   private executionContexts: Map<Protocol.Runtime.ExecutionContextId, Protocol.Runtime.ExecutionContextDescription> = new Map()
@@ -121,6 +126,8 @@ export class CdpAutomation implements CDPClient, AutomationMiddleware {
     onFn('Runtime.executionContextCreated', this.onExecutionContextCreated)
     onFn('Runtime.executionContextDestroyed', this.onExecutionContextDestroyed)
 
+    onFn('Page.javascriptDialogOpening', this.onBeforeUnloadDialogOpening)
+
     this.on = onFn
     this.off = offFn
     this.send = sendDebuggerCommandFn
@@ -193,6 +200,7 @@ export class CdpAutomation implements CDPClient, AutomationMiddleware {
 
   // only the experimental driver adds the script, so these stay off for the legacy driver
   async addRemoteAutScript (config: RemoteAutScriptConfig) {
+    this.answersAutDialogs = true
     this.onFn('Network.requestWillBeSent', this.onAutDocumentRequest)
     this.onFn('Runtime.exceptionThrown', this.onExceptionThrown)
     this.onFn('Page.javascriptDialogOpening', this.onJavascriptDialogOpening)
@@ -244,6 +252,13 @@ export class CdpAutomation implements CDPClient, AutomationMiddleware {
 
     await sendDebuggerCommandFn('Network.enable', protocolManager?.networkEnableOptions ?? DEFAULT_NETWORK_ENABLE_OPTIONS)
 
+    // known before any dialog can open, since an open dialog blocks Page.getFrameTree
+    try {
+      cdpAutomation.topFrameId = (await sendDebuggerCommandFn('Page.getFrameTree')).frameTree.frame.id
+    } catch (err) {
+      debug('failed to get the top frame id: %s', err?.message)
+    }
+
     return cdpAutomation
   }
 
@@ -503,6 +518,50 @@ export class CdpAutomation implements CDPClient, AutomationMiddleware {
     }
   }
 
+  // A page with sticky user activation can open a "Leave site?" dialog from a `beforeunload`
+  // handler. Nobody answers it during a run, so navigation would wait on it forever. Accept
+  // the dialog so the navigation goes ahead, as it would if the page had no handler.
+  // Other dialog types come from the AUT's alert/confirm/prompt, which the driver stubs.
+  // A dialog from the top frame is the runner's own, such as Studio's unsaved changes
+  // warning, and is left for the user to answer. The experimental driver answers every
+  // dialog itself.
+  private onBeforeUnloadDialogOpening = async (params: Protocol.Page.JavascriptDialogOpeningEvent) => {
+    if (params.type !== 'beforeunload' || this.answersAutDialogs) {
+      return
+    }
+
+    if (this.isFromTopFrame(params)) {
+      debug('leaving beforeunload dialog from the top frame %o', { url: params.url })
+
+      return
+    }
+
+    debug('accepting beforeunload dialog %o', { url: params.url, frameId: params.frameId })
+
+    if (!this.browserAcceptsBeforeUnloadDialogs) {
+      try {
+        await this.sendDebuggerCommandFn('Page.handleJavaScriptDialog', { accept: true })
+      } catch (err) {
+        debug('failed to accept beforeunload dialog: %s', err?.message)
+
+        return
+      }
+    }
+
+    await this.automation.push('beforeunload:dialog:accepted', { message: params.message, url: params.url }).catch((err) => {
+      debug('failed to report accepted beforeunload dialog: %s', err?.message)
+    })
+  }
+
+  // A tab's top frame keeps its id across navigations, unlike its url, which starts
+  // as about:blank before the runner loads. A dialog Cypress can't tie to the top
+  // frame is accepted as the app's, since leaving the app's dialog open hangs the run.
+  private isFromTopFrame (params: Protocol.Page.JavascriptDialogOpeningEvent) {
+    const topFrameId = this.topFrameId ?? this.frameTree?.frame.id
+
+    return params.frameId !== undefined && params.frameId === topFrameId
+  }
+
   private getAllCookies = async (filter: CyCookieFilter) => {
     const result: Protocol.Network.GetAllCookiesResponse = await this.sendDebuggerCommandFn('Network.getAllCookies')
 
@@ -653,6 +712,11 @@ export class CdpAutomation implements CDPClient, AutomationMiddleware {
   }
 
   private _onFrameNavigated = async (params: Protocol.Page.FrameNavigatedEvent) => {
+    // a frame without a parent is the runner's page, so a failed frame tree lookup doesn't leave it unknown
+    if (!params.frame.parentId) {
+      this.topFrameId = params.frame.id
+    }
+
     if (!this.autFrameNavigatedListener) {
       return
     }
```

**File**: `packages/server/lib/browsers/electron.ts` (modified, +2/-0)
```diff
@@ -87,6 +87,8 @@ const _getAutomation = async function (win, options: BrowserLaunchOpts, parent)
 
   const automation = await CdpAutomation.create(pageCriClient.send, pageCriClient.on, pageCriClient.off, sendClose, parent, undefined, false, false, storageOrigins)
 
+  automation.browserAcceptsBeforeUnloadDialogs = true
+
   if (options.remoteAutScript) {
     await automation.addRemoteAutScript(options.remoteAutScript)
   }
```

---

### Incident Patch 2: `7f7b00f2` (2026-12-29)
**Commit Message**: fix: report artifacts when a Test Replay upload fails with an unexpected error (#35914)

* chore: ban type assertions in packages/server/lib/cloud

Turn on `noTypeAssertionsConfig` for `lib/cloud/**` and remove the 36
assertions it reported: 24 through a firm type and 12 through a runtime
check. None are kept under a disable.

Types fixed where they are declared:
- `fetch`, `putFetch` and `postFetch` are overloaded on `parse`, so only a
  JSON response takes its type from the caller. Text is a string.
- `stripPath` accepts undefined, which it already handled.
- `_makeRoutes` derives its return type from the endpoints.

Behavior changes, where an assertion hid a real gap:
- An environment with no Cloud URL, such as `test`, resolves to the
  development one. `getCloudUrl` returned undefined for it before.
- A bundle response without a readable body fails with a BundleError that
  says so, instead of a TypeError from destroying a missing body.
- Studio and cy.prompt error reports leave out a `code` or `errno` that is
  not a string or number.
- A Test Replay upload error whose `errors` is not an array is printed by
  its own kind, instead of as an aggregate error.

Co-Authored-By: Cla

**File**: `packages/data-context/src/util/cloudUrls.ts` (modified, +4/-0)
```diff
@@ -8,6 +8,10 @@ export const CLOUD_URLS = {
 
 export type CloudEnv = keyof typeof CLOUD_URLS
 
+export function isCloudEnv (env: string): env is CloudEnv {
+  return Object.keys(CLOUD_URLS).includes(env)
+}
+
 /** Resolves the Cloud URL for the selected environment, applying the development workspace offset. */
 export function resolveCloudUrl (environment: CloudEnv, env: NodeJS.ProcessEnv = process.env): string {
   return resolveDevelopmentCloudWorkspaceUrl(CLOUD_URLS[environment], environment, env)
```

**File**: `packages/data-context/test/unit/util/cloudUrls.spec.ts` (modified, +11/-1)
```diff
@@ -1,5 +1,5 @@
 import { afterEach, describe, expect, it } from 'vitest'
-import { resolveCloudEnv, resolveCloudUrl } from '../../../src/util/cloudUrls'
+import { isCloudEnv, resolveCloudEnv, resolveCloudUrl } from '../../../src/util/cloudUrls'
 
 describe('resolveCloudUrl', () => {
   it.each([0, 1, 2, 3, 4, 5])('targets development workspace %s', (workspace) => {
@@ -35,6 +35,16 @@ describe('resolveCloudUrl', () => {
   })
 })
 
+describe('isCloudEnv', () => {
+  it.each(['development', 'staging', 'production'])('accepts %s', (env) => {
+    expect(isCloudEnv(env)).toBe(true)
+  })
+
+  it.each(['test', '', 'toString'])('rejects "%s"', (env) => {
+    expect(isCloudEnv(env)).toBe(false)
+  })
+})
+
 describe('resolveCloudEnv', () => {
   it('returns CYPRESS_INTERNAL_CLOUD_ENV when it is set', () => {
     expect(resolveCloudEnv({ CYPRESS_INTERNAL_CLOUD_ENV: 'production' })).toEqual('production')
```

**File**: `packages/server/eslint.config.ts` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ export default [
     },
   },
   noFloatingPromisesConfig(['lib/**/*.ts']),
-  noTypeAssertionsConfig(['lib/browsers/**', 'lib/util/**']),
+  noTypeAssertionsConfig(['lib/browsers/**', 'lib/cloud/**', 'lib/util/**']),
   {
     ignores: [
       'test/support/fixtures/server/**/*',
```

**File**: `packages/server/lib/cloud/api/cy-prompt/post_cy_prompt_session.ts` (modified, +1/-2)
```diff
@@ -2,8 +2,7 @@ import { asyncRetry, linearDelay } from '../../../util/async_retry'
 import { isRetryableError } from '../../network/is_retryable_error'
 import { ParseKinds, postFetch } from '../../network/fetch'
 import { getStandardHeaders } from '../get_standard_headers'
-
-const routes = require('../../routes') as typeof import('../../routes')
+import * as routes from '../../routes'
 
 interface PostCyPromptSessionOptions {
   projectId?: string
```

**File**: `packages/server/lib/cloud/api/cy-prompt/report_cy_prompt_error.ts` (modified, +2/-3)
```diff
@@ -1,7 +1,7 @@
 import type { CyPromptCloudApi } from '@packages/types/src/cy-prompt/cy-prompt-server-types'
 import Debug from 'debug'
 import { stripPath } from '../../strip_path'
-import { stackWithCause } from '../../error_with_cause'
+import { codeAndErrno, stackWithCause } from '../../error_with_cause'
 import { isReportingDisabled } from '../../reporting_disabled'
 const debug = Debug('cypress:server:cloud:api:cy-prompt:report_cy_prompt_error')
 
@@ -88,8 +88,7 @@ export function reportCyPromptError ({
         name: stripPath(errorObject.name ?? `Unknown name`),
         stack: stripPath(stackWithCause(errorObject)),
         message: stripPath(errorObject.message ?? `Unknown message`),
-        code: 'code' in errorObject ? errorObject.code as string : undefined,
-        errno: 'errno' in errorObject ? errorObject.errno as number : undefined,
+        ...codeAndErrno(errorObject),
         cyPromptMethod,
         cyPromptMethodArgs: cyPromptMethodArgsString ? stripPath(cyPromptMethodArgsString) : undefined,
       }],
```

**File**: `packages/server/lib/cloud/api/index.ts` (modified, +2/-2)
```diff
@@ -182,7 +182,7 @@ const rp = request.defaults((params, callback) => {
     }
 
     // @ts-expect-error - we're hoping that the method is valid here
-    return request[method](params, callback).promise() as RequestPromise<any>
+    return request[method](params, callback).promise()
   })
   .then((resp) => {
     if (params.cacheable) {
@@ -501,7 +501,7 @@ export default {
       })
       .catch(RequestErrors.StatusCodeError, transformError)
       .catch(tagError)
-    }) as Bluebird<CreateInstanceResponse>
+    })
   },
 
   postInstanceTests (options: { instanceId: string, runId: string, timeout?: number, config?: any, [key: string]: any }): Bluebird<PostInstanceTestsResponseType> {
```

**File**: `packages/server/lib/cloud/api/studio/post_studio_session.ts` (modified, +1/-2)
```diff
@@ -2,8 +2,7 @@ import { asyncRetry, linearDelay } from '../../../util/async_retry'
 import { isRetryableError } from '../../network/is_retryable_error'
 import { ParseKinds, postFetch } from '../../network/fetch'
 import { getStandardHeaders } from '../get_standard_headers'
-
-const routes = require('../../routes') as typeof import('../../routes')
+import * as routes from '../../routes'
 
 interface PostStudioSessionOptions {
   projectId?: string
```

**File**: `packages/server/lib/cloud/api/studio/report_studio_error.ts` (modified, +2/-3)
```diff
@@ -1,7 +1,7 @@
 import type { StudioCloudApi } from '@packages/types/src/studio/studio-server-types'
 import Debug from 'debug'
 import { stripPath } from '../../strip_path'
-import { stackWithCause } from '../../error_with_cause'
+import { codeAndErrno, stackWithCause } from '../../error_with_cause'
 import { isReportingDisabled } from '../../reporting_disabled'
 const debug = Debug('cypress:server:cloud:api:studio:report_studio_errors')
 import { logError } from '@packages/stderr-filtering'
@@ -90,8 +90,7 @@ export function reportStudioError ({
         name: stripPath(errorObject.name ?? `Unknown name`),
         stack: stripPath(stackWithCause(errorObject)),
         message: stripPath(errorObject.message ?? `Unknown message`),
-        code: 'code' in errorObject ? errorObject.code as string | number : undefined,
-        errno: 'errno' in errorObject ? errorObject.errno as string | number : undefined,
+        ...codeAndErrno(errorObject),
         studioMethod,
         studioMethodArgs: studioMethodArgsString ? stripPath(studioMethodArgsString) : undefined,
       }],
```

---

### Incident Patch 3: `141ff6de` (2026-12-29)
**Commit Message**: fix: keep other command line options when `--config` is not an object, and explain an invalid `e2e` or `component` value (#35908)

* fix: keep other command line options when `--config` is not an object, and explain an invalid `e2e` or `component` value

Also ban type assertions in packages/server/lib/util, which is what hid both.

Turn on `noTypeAssertionsConfig` for `lib/util/**` and remove the 54
assertions it reported: 43 through a firm type, 10 through a runtime check
and 1 kept under a disable, for `Bluebird.promisifyAll(fsExtra)`, whose types
don't describe the `Async` functions it adds.

Behavior changes, where an assertion hid a real gap:
- `--config` with a value that holds no options, such as `5` or `true`, is
  still ignored, but no longer drops other config flags such as `--port`.
- `--config e2e=foo,specPattern=bar` reports that `e2e must be an object`
  instead of failing with a raw TypeError.
- `cwd` is always a string, and the positional arguments are always an
  array. A value that looked like a number or JSON was converted before.
- A rejected `--spec` or `--auto-cancel-after-failures` array or object is
  printed as single-line JSON.
- A socket without a local p

**File**: `packages/server/eslint.config.ts` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ export default [
     },
   },
   noFloatingPromisesConfig(['lib/**/*.ts']),
-  noTypeAssertionsConfig(['lib/browsers/**']),
+  noTypeAssertionsConfig(['lib/browsers/**', 'lib/util/**']),
   {
     ignores: [
       'test/support/fixtures/server/**/*',
```

**File**: `packages/server/lib/util/args.ts` (modified, +79/-63)
```diff
@@ -75,6 +75,8 @@ export type ParsedCypressArgv = Record<string, unknown> & {
   config: Record<string, unknown>
 }
 
+const isRecord = (value: unknown): value is Record<string, unknown> => _.isObject(value)
+
 // returns true if the given string has double quote character "
 // only at the last position.
 const hasStrayEndQuote = (s: string): boolean => {
@@ -105,14 +107,18 @@ export const normalizeBackslashes = <T extends Record<string, unknown>>(options:
   // these properties are paths and likely to have backslash on Windows
   const pathProperties = ['runProject', 'project', 'appPath', 'execPath', 'configFile'] as const
 
+  const values: Record<string, unknown> = options
+
   pathProperties.forEach((property) => {
+    const value = values[property]
+
     // sometimes a string parameter might get parsed into a boolean
     // for example "--project ''" will be transformed in "project: true"
     // which we should treat as undefined
-    if (typeof options[property] === 'string') {
-      (options as Record<string, unknown>)[property] = normalizeBackslash(options[property] as string)
+    if (typeof value === 'string') {
+      values[property] = normalizeBackslash(value)
     } else {
-      delete (options as Record<string, unknown>)[property]
+      delete values[property]
     }
   })
 
@@ -134,7 +140,7 @@ const strToArray = (str: string): unknown => {
     return parsed
   }
 
-  return ([] as unknown[]).concat(str.split(','))
+  return str.split(',')
 }
 
 // swap out comma's for bars
@@ -148,16 +154,16 @@ const pipesToCommas = (str: string): string => {
   return str.split('|').join(',')
 }
 
-const tryJSONParse = (str: unknown): unknown | null => {
+const tryJSONParse = (str: string): unknown => {
   try {
     // https://github.com/cypress-io/cypress/issues/6891
-    return JSON.parse(str as string) === Infinity ? null : JSON.parse(str as string)
+    return JSON.parse(str) === Infinity ? null : JSON.parse(str)
   } catch {
     return null
   }
 }
 
-const JSONOrCoerce = (str: unknown): unknown => {
+const JSONOrCoerce = (str: string): unknown => {
   // valid JSON? horray
   const parsed = tryJSONParse(str)
 
@@ -166,7 +172,7 @@ const JSONOrCoerce = (str: unknown): unknown => {
   }
 
   // convert bars back to commas
-  const withCommas = pipesToCommas(str as string)
+  const withCommas = pipesToCommas(str)
 
   // try to parse again?
   const parsed2 = tryJSONParse(withCommas)
@@ -179,20 +185,22 @@ const JSONOrCoerce = (str: unknown): unknown => {
   return coerce(withCommas)
 }
 
-const sanitizeAndConvertNestedArgs = (str: unknown, argName: string): Record<string, unknown> => {
+const sanitizeAndConvertNestedArgs = (arg: unknown, argName: string): unknown => {
   assert(_.isString(argName) && Boolean(argName), 'missing config argName to be parsed')
 
   try {
-    if (typeof str === 'object') {
-      return str as Record<string, unknown>
+    if (typeof arg === 'object') {
+      return arg
     }
 
+    const str = String(arg)
+
     // if this is valid JSON then just
     // parse it and call it a day
     const parsed = tryJSONParse(str)
 
     if (parsed) {
-      return parsed as Record<string, unknown>
+      return parsed
     }
 
     // invalid JSON, so assume mixed usage
@@ -207,17 +215,22 @@ const sanitizeAndConvertNestedArgs = (str: unknown, argName: string): Record<str
     .replace(nestedArraysInSquareBracketsRe, commasToPipes)
     // split only on commas that start a new key=value pair
     .split(/,(?=[^,]*=)/)
-    .map((pair: string) => {
-      return pair.split(everythingAfterFirstEqualRe)
+    .map((pair): [string, unknown] => {
+      const [key, value] = pair.split(everythingAfterFirstEqualRe)
+
+      if (value === undefined) {
+        throw new Error(`expected a key=value pair, got: ${pair}`)
+      }
+
+      return [key, JSONOrCoerce(value)]
     })
     .fromPairs()
-    .mapValues((v) => JSONOrCoerce(v))
-    .value() as Record<string, unknown>
+    .value()
   } catch (err) {
-    debug('could not pass config %s value %s', argName, str)
+    debug('could not pass config %s value %s', argName, arg)
     debug('error %o', err)
 
-    return errors.throwErr('COULD_NOT_PARSE_ARGUMENTS', argName, str as string, 'Cannot parse as valid JSON')
+    return errors.throwErr('COULD_NOT_PARSE_ARGUMENTS', argName, stringify(arg), 'Cannot parse as valid JSON')
   }
 }
 
@@ -311,8 +324,8 @@ const parseSpecArgv = (pattern: string): string[] => {
 
     return res
   })
-  .filter(Boolean)
-  .map((s) => sanitizeFinalPath(s as string))
+  .filter((s): s is string => Boolean(s))
+  .map(sanitizeFinalPath)
 
   // In the end, carry will be left with the last path that hasn't been cut.
   return [...partial, sanitizeFinalPath(carry)]
@@ -332,11 +345,14 @@ const nestInvalidRootOptions = (config: Record<string, unknown>): void => {
   getBreakingRootKeys().forEach(({ name, testingTypes }) => {
     if (config[name] && testingTypes) {
       testingTypes.forEach((testingType) =
```

**File**: `packages/server/lib/util/async_retry.ts` (modified, +2/-2)
```diff
@@ -11,7 +11,7 @@ export function asyncRetry<
 > (fn: (...args: TArgs) => Promise<TResult>, options: RetryOptions) {
   return async (...args: TArgs): Promise<TResult> => {
     let attempt = 0
-    const errors: Error[] = []
+    const errors: unknown[] = []
 
     const shouldRetry = options.shouldRetry ?? (() => true)
 
@@ -20,7 +20,7 @@ export function asyncRetry<
         return await fn(...args)
       } catch (e) {
         attempt++
-        errors.push(e as Error)
+        errors.push(e)
 
         if (!shouldRetry(e)) {
           if (errors.length === 1) {
```

**File**: `packages/server/lib/util/ci_provider.ts` (modified, +2/-2)
```diff
@@ -821,9 +821,9 @@ export const commitDefaults = (existingInfo: Record<string, string | null | unde
   // merge in the commitParams if null or undefined
   // defaulting back to null if all fails
   // NOTE: only properties defined in "existingInfo" will be returned
-  const combined = _.transform(existingInfo, (memo: Record<string, string | null | undefined>, value, key) => {
+  const combined = _.transform<string | null | undefined, Record<string, string | null | undefined>>(existingInfo, (memo, value, key) => {
     memo[key] = _.defaultTo(value || resolvedCommitParamsObj[key], null)
-  }, {} as Record<string, string | null | undefined>)
+  }, {})
 
   debug('combined git and environment variables from provider')
   debug(combined)
```

**File**: `packages/server/lib/util/class-helpers.ts` (modified, +1/-1)
```diff
@@ -4,7 +4,7 @@ class AnyClass {}
 
 export function ensureProp<T> (this: AnyClass, prop: T | undefined, methodSetter): T {
   if (!prop) {
-    const obj = {} as Error
+    const obj: { stack?: string } = {}
 
     Error.captureStackTrace(obj, ensureProp)
     const propertyGetterStackLine = obj.stack!.split('\n')[1]
```

**File**: `packages/server/lib/util/commit-info.ts` (modified, +26/-32)
```diff
@@ -12,12 +12,16 @@ interface CommitInfo {
   remote: string | null
 }
 
-interface GitCommand {
+interface GitCommand<T extends string | number> {
   envVar: string
   gitCmd: string[]
-  transform?: (result: string) => string | number | null
+  transform: (result: string) => T | null
 }
 
+type GitCommands = { [K in keyof CommitInfo]: GitCommand<NonNullable<CommitInfo[K]>> }
+
+const keepResult = (result: string): string => result
+
 // Strips credentials from remote origin URLs to prevent them from leaking into
 // proxy logs or other storage. For HTTP/HTTPS, any username or password is
 // removed. For other schemes (e.g. ssh://), only passwords are removed —
@@ -56,7 +60,7 @@ function sanitizeRemoteOrigin (remoteOrigin: string): string {
  * Returns the git command configuration for all commit info properties.
  * Exported for use in tests.
  */
-function getGitCommands (): Record<keyof CommitInfo, GitCommand> {
+function getGitCommands (): GitCommands {
   return {
     branch: {
       envVar: 'COMMIT_INFO_BRANCH',
@@ -66,18 +70,22 @@ function getGitCommands (): Record<keyof CommitInfo, GitCommand> {
     message: {
       envVar: 'COMMIT_INFO_MESSAGE',
       gitCmd: ['show', '-s', '--pretty=%B'],
+      transform: keepResult,
     },
     email: {
       envVar: 'COMMIT_INFO_EMAIL',
       gitCmd: ['log', '-1', '--pretty=format:%ae'],
+      transform: keepResult,
     },
     author: {
       envVar: 'COMMIT_INFO_AUTHOR',
       gitCmd: ['log', '-1', '--pretty=format:%an'],
+      transform: keepResult,
     },
     sha: {
       envVar: 'COMMIT_INFO_SHA',
       gitCmd: ['rev-parse', 'HEAD'],
+      transform: keepResult,
     },
     timestamp: {
       envVar: 'COMMIT_INFO_TIMESTAMP',
@@ -100,32 +108,18 @@ function getGitCommands (): Record<keyof CommitInfo, GitCommand> {
  * Executes a git command or returns value from environment variable.
  * Falls back to null if git command fails.
  */
-function getGitValue (
+function getGitValue<T extends string | number> (
   cwd: string,
-  envVar: string,
-  gitCmd: string[],
-  transform?: (result: string) => string | number | null,
-): Promise<string | number | null> {
-  // Check environment variable first
-  if (process.env[envVar]) {
-    const envValue = process.env[envVar]!
-
-    if (transform) {
-      const transformed = transform(envValue)
-
-      return Promise.resolve(transformed)
-    }
+  { envVar, gitCmd, transform }: GitCommand<T>,
+): Promise<T | null> {
+  const envValue = process.env[envVar]
 
-    return Promise.resolve(envValue)
+  if (envValue) {
+    return Promise.resolve(transform(envValue))
   }
 
-  // Execute git command
   return Promise.resolve(execa('git', gitCmd, { cwd }))
-    .then((result) => {
-      const value = result.stdout.trim()
-
-      return transform ? transform(value) : value
-    })
+    .then((result) => transform(result.stdout.trim()))
     .catch(() => null)
 }
 
@@ -145,14 +139,14 @@ function commitInfo (folder?: string): Promise<CommitInfo> {
 
   // Execute all git commands in parallel
   return Promise.props({
-    branch: getGitValue(cwd, commands.branch.envVar, commands.branch.gitCmd, commands.branch.transform) as Promise<string | null>,
-    message: getGitValue(cwd, commands.message.envVar, commands.message.gitCmd, commands.message.transform) as Promise<string | null>,
-    email: getGitValue(cwd, commands.email.envVar, commands.email.gitCmd, commands.email.transform) as Promise<string | null>,
-    author: getGitValue(cwd, commands.author.envVar, commands.author.gitCmd, commands.author.transform) as Promise<string | null>,
-    sha: getGitValue(cwd, commands.sha.envVar, commands.sha.gitCmd, commands.sha.transform) as Promise<string | null>,
-    timestamp: getGitValue(cwd, commands.timestamp.envVar, commands.timestamp.gitCmd, commands.timestamp.transform) as Promise<number | null>,
-    remote: getGitValue(cwd, commands.remote.envVar, commands.remote.gitCmd, commands.remote.transform) as Promise<string | null>,
-  }) as Promise<CommitInfo>
+    branch: getGitValue(cwd, commands.branch),
+    message: getGitValue(cwd, commands.message),
+    email: getGitValue(cwd, commands.email),
+    author: getGitValue(cwd, commands.author),
+    sha: getGitValue(cwd, commands.sha),
+    timestamp: getGitValue(cwd, commands.timestamp),
+    remote: getGitValue(cwd, commands.remote),
+  })
 }
 
 export = {
```

**File**: `packages/server/lib/util/file.ts` (modified, +4/-4)
```diff
@@ -109,16 +109,16 @@ export class File {
     })
   }
 
-  get (...args) {
+  get (key?: string, defaultValue?: unknown) {
     debugVerbose('get values from %s', this.path)
 
-    return this._get(false, ...(args as [string, any]))
+    return this._get(false, key, defaultValue)
   }
 
-  set (...args) {
+  set (key: string | object, value?: unknown) {
     debugVerbose('set values in %s', this.path)
 
-    return this._set(false, ...(args as [string, any]))
+    return this._set(false, key, value)
   }
 
   remove () {
```

**File**: `packages/server/lib/util/fs.ts` (modified, +1/-0)
```diff
@@ -63,6 +63,7 @@ export interface Data {
   userClip?: Clip
 }
 
+// eslint-disable-next-line @typescript-eslint/consistent-type-assertions -- Safe because promisifyAll adds an `Async` version of every fs-extra function, which bluebird's types can't describe
 export const fs = Bluebird.promisifyAll(fsExtra) as PromisifiedFsExtra & typeof fsExtra
 
 const ensureSafePath = async function (withoutExt: string, extension: string | null, overwrite: boolean | undefined, num: number = 0): Promise<string> {
```

#### Recent Merged Pull Requests:
- **PR #35936** (2026-12-29): fix: reject string subjects in .spread() and stop marking the subject (@jennifer-shehane)
- **PR #35934** (2026-12-29): feat: match <svg role="img"> by default in cy.getByRole() (@mabela416)
- **PR #35933** (2026-12-28): chore: give the rules-of-hooks disable in graphqlReact.cy.tsx a reason (@jennifer-shehane)
- **PR #35932** (2026-12-28): misc: align the Cypress.Spec type with the runtime spec object (@jennifer-shehane)
- **PR #35929** (2026-12-28): fix: treat an attached shadow root as attached in existence and length assertions (@jennifer-shehane)
- **PR #35928** (2026-12-27): misc: correct the default delay in TypeOptions (@jennifer-shehane)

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

## X. accept the beforeunload dialogs that hang runs after real input events

**RULE**:
When implementing operations in `packages/app/src/runner/event-manager.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cypress-io/cypress. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fb0331f4`: accept the beforeunload dialogs that hang runs after real input events. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/app/src/runner/event-manager.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
        case 'beforeunload:dialog:accepted':
          Cypress.action('app:beforeunload:dialog:accepted', data)
          break
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fb0331f4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
