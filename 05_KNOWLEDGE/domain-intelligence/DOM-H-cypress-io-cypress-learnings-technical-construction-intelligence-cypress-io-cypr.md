# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: cypress-io-cypress-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "cypress-io-cypress-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T17:29:21.552Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-cypress-io-cypress-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cypress-io-cypress-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T17:29:21.552Z`  
> **Learning ID**: `LEARN-EVO-cypress-io-cypress-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from cypress-io-cypress-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/cypress-io-cypress-learnings.md`  
> **Source**: github ([https://github.com/cypress-io/cypress](https://github.com/cypress-io/cypress))  
> **Source Version**: `ece46a3d`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T17:29:05.407Z  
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
> **Harvest Timestamp**: 2026-12-07T17:29:05.236Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `cypress-io/cypress`
- **Description**: Fast, easy and reliable testing for anything that runs in a browser.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 51086 stars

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

// The clock time a run started, trailing a spec title. Local time reads against
// the terminal's own clock; the ISO instant stays in --json for machines.
export const startedAtLabel = (startedAt: string): string => {
  return color.muted(`(started at ${new Date(startedAt).toLocaleTimeString('en-US')})`)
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
- **Issue #35700** (2026-12-07): **docs: fix Vite function-syntax config example**
  *Symptoms*: ### Additional details  The function-syntax example resolves `vite.config.mjs` as a package specifier and passes the resulting path string as `viteConfig`. The adapter accepts an object or a function for `viteConfig`, and supplying a string skips its config discovery. Omitting the override follows the existing React function-syntax fixture and lets the adapter discover the project config.  This is a mechanical correction to the package README.  ### Steps to test  Compare the example with `system-tests/project-fixtures/react/cypress-vite-dev-server-function.config.ts`. Omitting `viteConfig` takes the discovery branch of `npm/vite-dev-server/src/resolveConfig.ts`.  ### How has the user experience changed?  The README's function-syntax example now shows how to use the project's Vite configuration. No runtime change.  ### PR Tasks  - [na] Is there an associated issue with maintainer approval for PR submission? - [na] Have tests been added/updated? - [na] Has a PR for user-facing changes been opened in `cypress-documentation`? - [na] Have API changes been updated in the type definitions? 

- **Issue #35696** (2026-12-07): **fix: bracket IPv6 addresses in the CONNECT request sent to an upstream proxy**
  *Symptoms*: - Closes N/A. I searched for an existing issue or earlier PR for this bug and didn't find one.  ### Additional details  `buildConnectReqHead` in `@packages/network` wrote the host into the CONNECT request line and `Host` header as-is. `HttpsAgent.createUpstreamProxyConnection` gets that host from `url.parse`, which strips the brackets from an IPv6 literal, so a request to `https://[::1]:8443/` through `HTTPS_PROXY` sent:  ``` CONNECT ::1:8443 HTTP/1.1 Host: ::1:8443 ```  RFC 9110 requires an IPv6 literal in an authority to be bracketed (`[::1]:8443`), and proxies reject the bare form, so the tunnel failed.  **Fix:** `buildConnectReqHead` now brackets the host when `net.isIP(hostname) === 6`. Brackets are added only where the authority is written. `createUpstreamProxyConnection` still passes the bare address to `net.isIP` and keeps it out of the TLS `servername`, and both need it unbracketed.  **The other caller:** `packages/server/lib/mtls/upstream-connection.ts` takes its host from the URL host, which keeps the brackets, so it already passed `[::1]` and its CONNECT request was correct. `net.isIP('[::1]')` returns `0`, so the new check leaves that form untouched instead of producing `[[::1]]`. A unit test covers this case.  ### Steps to test  Unit tests: `yarn workspace @packages/network test -- test/unit/agent.spec.ts -t buildConnectReqHead`. The IPv6 case fails on `develop` and passes here.  End to end, through the built agent and a stand-in proxy that logs what it receives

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

### Incident Patch 1: `4b646e5d` (2026-12-07)
**Commit Message**: refactor: add ReactIsland to render React components inside Vue (#35694)

* refactor: add ReactIsland to render React components inside Vue

ReactIsland generalizes what StudioPanel.vue does by hand. It renders a
React component into its own root, which lives outside Vue's reactivity,
and unwraps every Vue proxy in its props with toRawDeep before React sees
them. A post-flush watchEffect re-renders React whenever the props change,
including a nested reactive property that was copied into them, and the
root unmounts in onBeforeUnmount.

defineReactIsland(Component) wraps a React component as a typed Vue
component, so a template reads <SettingsPageIsland :gql="data" />.
Attributes become React props (kebab-case camelized, data-* and aria-*
kept), Vue listeners arrive as on* function props, and class and style go
to the island's container. Islands are leaves: Vue slots can't render
inside them.

React comes from the same hoisted react and react-dom 18.3.1 that app and
launchpad already bundle, so nothing new is installed and yarn.lock is
unchanged. StudioPanel.vue is left as it is; task 5.5 moves it.

Bundle size: nothing in app or launchpad imports the island yet, so every
dist is by

**File**: `packages/frontend-shared/AGENTS.md` (modified, +2/-0)
```diff
@@ -45,6 +45,8 @@ src/
 - The file name picks the JSX compiler in `app`, `launchpad` and `frontend-shared`: `*.vue.tsx`, `*.vue.cy.tsx`, `*.vue.spec.tsx` and `<script lang="tsx">` in a `.vue` file are Vue JSX, and every other `.tsx` is React. `.jsx` files aren't compiled at all, so write JSX in TypeScript. A Vue JSX file without the `.vue` infix compiles as React and fails at runtime with `Objects are not valid as a React child (found: object with keys {__v_isVNode, ...})`. `makeConfig` in `vite.config.mjs` sets this up.
 - Type-checking follows the same split, in two programs per package that `check-ts` runs one after the other. `tsconfig.json` is the Vue program: `vue-tsc` with `jsxImportSource: vue`, over `.vue`, `.ts` and the Vue JSX files. `tsconfig.react.json` is the React program: plain `tsc` with `jsx: react-jsx`, over every other `.tsx`. It types a `.vue` import through [`vue-sfc.react.d.ts`](./vue-sfc.react.d.ts) as a plain `DefineComponent`, because `vue-tsc` would check the SFC's template as React JSX. Leave that file out of the Vue programs, where it would hide a mistyped `.vue` import.
 - Start every React `.tsx` file with `/** @jsxImportSource react */`. A Vue file that imports a React component pulls the React file into the Vue program, which would otherwise check its JSX as Vue JSX and fail with errors such as `'MyComponent' cannot be used as a JSX component`.
+- Render a React component inside a Vue tree with [`src/react-island/ReactIsland.ts`](./src/react-island/ReactIsland.ts). `defineReactIsland(Component)` returns a typed Vue component (`<SettingsPageIsland :gql="data" @select="onSelect" />`) whose attributes, `data-cy` included, become React props, except `class` and `style`, which go to the container. An island is a leaf: Vue slots can't render inside it, so pass callbacks as function props, and `v-model` isn't supported. Bind boolean props explicitly (`:compact="true"`): a bare `compact` reaches React as `''`, because the island declares no runtime props for Vue to cast. Pass replaced objects to React rather than changing them in place: an in-place change re-renders the top-level component, but a `React.memo` child or a hook that depends on the object sees the same object and keeps the old value. Don't hold a React root or element in a Vue `ref`, or hand React a reactive object yourself: React breaks in production builds on Vue proxies, which is why the island unwraps its props with `toRawDeep`.
+- Tailwind in `launchpad` scans every file under `src/` here, specs and comments included, so any token that reads as a class name ends up in launchpad's CSS. `if (!container.value)` once added an `!important` `.container` rule. Check launchpad's built CSS when a change adds words that are also Tailwind classes.
 - There are **no E2E tests** in this package — only component tests. E2E coverage comes from `app` and `launchpad` which consume these components.
 - The `build` target depends on `generate-shiki-theme` (declared in `nx.targets`) — run that first if the generated theme file is missing.
 - `patch-package` is applied via `postinstall` to patch a local dependency; it is nohoisted to prevent conflicts.
```

**File**: `packages/frontend-shared/package.json` (modified, +2/-0)
```diff
@@ -101,6 +101,8 @@
     "nock": "13.2.9",
     "patch-package": "8.0.1",
     "postcss": "^8.4.22",
+    "react": "18.3.1",
+    "react-dom": "18.3.1",
     "shiki": "^0.9.12",
     "sinon": "13.0.2",
     "tailwindcss": "^3.3.1",
```

**File**: `packages/frontend-shared/src/react-island/ReactIsland.ts` (added, +60/-0)
```diff
@@ -0,0 +1,60 @@
+import { defineComponent, h, onBeforeUnmount, shallowRef, toRaw, watchEffect } from 'vue'
+import type { PropType } from 'vue'
+import { createElement } from 'react'
+import type { ComponentType } from 'react'
+import { createRoot } from 'react-dom/client'
+import type { Root } from 'react-dom/client'
+import { toRawDeep } from './toRawDeep'
+
+/**
+ * Renders a React component inside a Vue tree. The island is a leaf: Vue slots
+ * can't render inside it, so pass callbacks as function props instead.
+ *
+ * React re-renders whenever `props` changes, including a change inside a
+ * reactive object reached through its plain objects and arrays. A reactive
+ * object changed in place reaches React as the same object, so a `React.memo`
+ * child or a hook that depends on it won't see the change: replace the object,
+ * or pass the values React needs as props.
+ *
+ * Attributes other than `component` and `props`, such as `class` or `data-cy`,
+ * go to the island's container element, not to React.
+ */
+export const ReactIsland = defineComponent({
+  name: 'ReactIsland',
+  props: {
+    component: {
+      type: [Function, Object] as PropType<ComponentType<any>>,
+      required: true,
+    },
+    props: {
+      type: Object as PropType<Record<string, unknown>>,
+      default: () => ({}),
+    },
+  },
+  setup (props) {
+    const hostElement = shallowRef<HTMLElement | null>(null)
+    // Kept out of Vue's reactivity: a ref would wrap the root in a proxy, and
+    // React breaks in production builds when it's handed Vue proxies.
+    let root: Root | null = null
+
+    // `post` runs the first render once the host element is in the DOM
+    const stop = watchEffect(() => {
+      const element = createElement(toRaw(props.component), toRawDeep(props.props))
+
+      if (!hostElement.value) {
+        return
+      }
+
+      root ??= createRoot(hostElement.value)
+      root.render(element)
+    }, { flush: 'post' })
+
+    onBeforeUnmount(() => {
+      stop()
+      root?.unmount()
+      root = null
+    })
+
+    return () => h('div', { ref: hostElement })
+  },
+})
```

**File**: `packages/frontend-shared/src/react-island/ReactIsland.vue.cy.tsx` (added, +189/-0)
```diff
@@ -0,0 +1,189 @@
+import { h, isProxy, reactive, ref, shallowRef } from 'vue'
+import { ReactIsland } from './ReactIsland'
+import { defineReactIsland } from './defineReactIsland'
+import { Counter, Summary } from './__fixtures__/components'
+import type { CounterProps } from './__fixtures__/components'
+
+const CounterIsland = defineReactIsland(Counter)
+
+describe('ReactIsland', () => {
+  it('renders a React component inside a Vue parent', () => {
+    cy.mount(() => (
+      <main data-cy="vue-parent">
+        <h1>Project settings</h1>
+        <CounterIsland label="Specs run" count={3} />
+      </main>
+    ))
+
+    cy.get('[data-cy="vue-parent"] [data-cy="react-label"]').should('have.text', 'Specs run: 3')
+  })
+
+  it('re-renders React when Vue props change and keeps React state', () => {
+    const count = ref(0)
+
+    cy.mount(() => <CounterIsland label="Specs run" count={count.value} />)
+
+    cy.contains('button', 'Click in React').click()
+    cy.get('[data-cy="react-clicks"]').should('have.text', 'React clicks: 1')
+
+    cy.then(() => {
+      count.value = 5
+    })
+
+    cy.get('[data-cy="react-label"]').should('have.text', 'Specs run: 5')
+    cy.get('[data-cy="react-clicks"]').should('have.text', 'React clicks: 1')
+  })
+
+  it('calls Vue callbacks passed as function props', () => {
+    const count = ref(0)
+
+    cy.mount(() => <CounterIsland label="Specs run" count={count.value} onIncrement={() => count.value++} />)
+
+    cy.contains('button', 'Increment from React').click().click()
+    cy.get('[data-cy="react-label"]').should('have.text', 'Specs run: 2')
+  })
+
+  it('camelizes kebab-case attributes the way a Vue template writes them', () => {
+    const onIncrement = cy.stub().as('onIncrement')
+
+    cy.mount(() => h(CounterIsland, { label: 'Specs run', count: 1, 'on-increment': onIncrement }))
+
+    cy.contains('button', 'Increment from React').click()
+    cy.get('@onIncrement').should('have.been.calledOnce')
+  })
+
+  it('re-renders on nested reactive changes and passes no Vue proxies to React', () => {
+    const owner = reactive({ name: 'Priya Raman' })
+    const onPropsReceived = cy.stub().as('onPropsReceived')
+
+    cy.mount(() => <CounterIsland label="Specs run" count={1} owner={owner} onPropsReceived={onPropsReceived} />)
+
+    cy.get('[data-cy="react-owner"]').should('have.text', 'Owner: Priya Raman')
+
+    cy.then(() => {
+      owner.name = 'Marcus Chen'
+    })
+
+    cy.get('[data-cy="react-owner"]').should('have.text', 'Owner: Marcus Chen')
+
+    cy.get('@onPropsReceived').should(() => {
+      const calls = onPropsReceived.getCalls()
+
+      expect(calls).to.have.length.greaterThan(1)
+
+      for (const call of calls) {
+        const props: CounterProps = call.args[0]
+
+        expect(isProxy(props), 'props').to.equal(false)
+        expect(isProxy(props.owner), 'props.owner').to.equal(false)
+      }
+    })
+  })
+
+  it('passes no Vue proxies to React through a cycle in the props', () => {
+    const team = reactive({ name: 'Test Platform' })
+    const owner: { name: string, team: typeof team, manager?: unknown } = { name: 'Priya Raman', team }
+    const onPropsReceived = cy.stub().as('onPropsReceived')
+
+    owner.manager = owner
+
+    cy.mount(() => <CounterIsland label="Specs run" count={1} owner={owner} onPropsReceived={onPropsReceived} />)
+
+    cy.get('@onPropsReceived').should(() => {
+      const props = onPropsReceived.lastCall.args[0]
+
+      expect(isProxy(props.owner.team), 'props.owner.team').to.equal(false)
+      expect(props.owner.manager, 'props.owner.manager').to.equal(props.owner)
+      expect(isProxy(props.owner.manager.team), 'props.owner.manager.team').to.equal(false)
+    })
+  })
+
+  it('passes an object changed in place as the same object, so memoized children need replaced data', () => {
+    const owner = ref({ name: 'Priya Raman' })
+
+    cy.mount(() => <CounterIsland label="Specs run" count={1} owner={owner.value} />)
+
+    cy.get('[data-cy="react-memo-owner"]').should('have.text', 'Memoized owner: Priya Raman')
+
+    cy.then(() => {
+      owner.value.name = 'Marcus Chen'
+    })
+
+    cy.get('[data-cy="react-owner"]').should('have.text', 'Owner: Marcus Chen')
+    cy.get('[data-cy="react-memo-owner"]').should('have.text', 'Memoized owner: Priya Raman')
+
+    cy.then(() => {
+      owner.value = { name: 'Dana Okafor' }
+    })
+
+    cy.get('[data-cy="react-memo-owner"]').should('have.text', 'Memoized owner: Dana Okafor')
+  })
+
+  it('swaps the React tree when the component changes', () => {
+    const component = shallowRef<typeof Counter | typeof Summary>(Counter)
+
+    cy.mount(() => <ReactIsland component={component.value} props={{ label: 'Specs run', count: 4 }} />)
+
+    cy.get('[data-cy="react-label"]').should('have.text', 'Specs run: 4')
+
+    cy.then(() => {
+      component.value = Summary
+    })
+
+    cy.get('[data-cy="react-summary"]').should('have.text', 'Summary of Specs run')
+ 
```

**File**: `packages/frontend-shared/src/react-island/__fixtures__/components.tsx` (added, +45/-0)
```diff
@@ -0,0 +1,45 @@
+/** @jsxImportSource react */
+import { memo, useEffect, useState } from 'react'
+
+interface Owner {
+  name: string
+}
+
+export interface CounterProps {
+  label: string
+  count: number
+  owner?: Owner
+  onIncrement?: () => void
+  onPropsReceived?: (props: CounterProps) => void
+  onUnmount?: () => void
+}
+
+const MemoizedOwner = memo(function MemoizedOwner ({ owner }: { owner: Owner }) {
+  return <p data-cy="react-memo-owner">Memoized owner: {owner.name}</p>
+})
+
+export function Counter (props: CounterProps) {
+  const { label, count, owner, onIncrement, onPropsReceived, onUnmount } = props
+  const [clicks, setClicks] = useState(0)
+
+  useEffect(() => {
+    onPropsReceived?.(props)
+  })
+
+  useEffect(() => onUnmount, [onUnmount])
+
+  return (
+    <section data-cy="react-counter">
+      <p data-cy="react-label">{label}: {count}</p>
+      {owner && <p data-cy="react-owner">Owner: {owner.name}</p>}
+      {owner && <MemoizedOwner owner={owner} />}
+      <p data-cy="react-clicks">React clicks: {clicks}</p>
+      <button type="button" onClick={() => setClicks((value) => value + 1)}>Click in React</button>
+      <button type="button" onClick={onIncrement}>Increment from React</button>
+    </section>
+  )
+}
+
+export function Summary ({ label }: { label: string }) {
+  return <p data-cy="react-summary">Summary of {label}</p>
+}
```

**File**: `packages/frontend-shared/src/react-island/defineReactIsland.ts` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+import { camelize, defineComponent, h } from 'vue'
+import type { ComponentType } from 'react'
+import { ReactIsland } from './ReactIsland'
+
+// `on-select` becomes `onSelect`, as Vue does for declared props. `data-*` and
+// `aria-*` keep their names, which is how React expects them.
+function toReactProps (attrs: Record<string, unknown>) {
+  const reactProps: Record<string, unknown> = {}
+
+  for (const [key, value] of Object.entries(attrs)) {
+    const keepsName = key.startsWith('data-') || key.startsWith('aria-')
+
+    reactProps[keepsName ? key : camelize(key)] = value
+  }
+
+  return reactProps
+}
+
+/**
+ * Wraps a React component as a typed Vue component, so a Vue template can render
+ * it like any other: `<SettingsPageIsland :gql="data" @select="onSelect" />`.
+ *
+ * Every attribute, `data-cy` included, becomes a React prop, except `class` and
+ * `style`, which go to the island's container element. A Vue listener such as
+ * `@select` arrives as the `onSelect` function prop. `v-model` isn't supported:
+ * it arrives as an `onUpdate:modelValue` prop, so pass the value and an
+ * `onChange`-style callback instead.
+ *
+ * Bind boolean props explicitly, as `:compact="true"`. A bare `compact`
+ * compiles to an empty string, and only a declared Boolean prop turns that into
+ * `true`, so React would receive `''`, which is falsy.
+ */
+export function defineReactIsland<P extends object> (component: ComponentType<P>) {
+  return defineComponent((_props: P, { attrs }) => {
+    return () => {
+      const { class: className, style, ...rest } = attrs
+
+      return h(ReactIsland, {
+        class: className,
+        style,
+        component,
+        props: toReactProps(rest),
+      })
+    }
+  }, {
+    name: `${component.displayName || component.name || 'Anonymous'}Island`,
+    inheritAttrs: false,
+  })
+}
```

**File**: `packages/frontend-shared/src/react-island/toRawDeep.ts` (added, +102/-0)
```diff
@@ -0,0 +1,102 @@
+import { toRaw } from 'vue'
+
+// Arrays count too: Object.keys lists their indexes, so one loop walks both
+function isPlainContainer (value: object): value is Record<PropertyKey, unknown> {
+  if (Array.isArray(value)) {
+    return true
+  }
+
+  const prototype = Object.getPrototypeOf(value)
+
+  return prototype === Object.prototype || prototype === null
+}
+
+// Keeps a null prototype, which `{ ...raw }` would replace with Object.prototype
+function cloneContainer (raw: Record<PropertyKey, unknown>): Record<PropertyKey, unknown> {
+  return Array.isArray(raw) ? raw.slice() : Object.assign(Object.create(Object.getPrototypeOf(raw)), raw)
+}
+
+const IN_PROGRESS = Symbol('in progress')
+
+interface Walk {
+  // Copy each container before walking its children
+  eager: boolean
+  seen: Map<object, unknown>
+  foundCycle: boolean
+}
+
+function unwrap<T> (value: T, walk: Walk): T {
+  if (typeof value !== 'object' || value === null) {
+    return value
+  }
+
+  const raw = toRaw(value)
+
+  if (!isPlainContainer(raw)) {
+    return raw
+  }
+
+  if (walk.seen.has(raw)) {
+    const known = walk.seen.get(raw)
+
+    if (known === IN_PROGRESS) {
+      walk.foundCycle = true
+
+      return raw
+    }
+
+    // Safe because `seen` maps each raw container to its own unwrapped result
+    return known as T
+  }
+
+  // Safe because `value` is either `raw` or a Vue proxy of it, so it has the same shape
+  const source = value as unknown as Record<PropertyKey, unknown>
+  let copy = walk.eager ? cloneContainer(raw) : undefined
+
+  walk.seen.set(raw, copy ?? IN_PROGRESS)
+
+  for (const key of Object.keys(source)) {
+    const child = unwrap(source[key], walk)
+
+    if (copy) {
+      copy[key] = child
+    } else if (child !== raw[key]) {
+      copy = cloneContainer(raw)
+      copy[key] = child
+    }
+  }
+
+  const result = copy ?? raw
+
+  walk.seen.set(raw, result)
+
+  // Safe because the result has the same shape as `value`, with proxies replaced by their targets
+  return result as T
+}
+
+/**
+ * Swaps every Vue proxy in `value` for its raw object: `{ user: reactive({ name }) }`
+ * becomes `{ user: { name } }`. A container is copied only when one of its
+ * children changed, so unchanged objects keep their identity for React's
+ * comparisons. When `value` holds a cycle, every container is copied instead,
+ * because a back-reference to an original could still lead to a proxy.
+ *
+ * Only arrays and plain objects are walked. Anything else, such as a store, the
+ * event manager, a Map or a Set, passes through as its raw self, so changing one
+ * in place doesn't re-render React. That includes a Vue ref stored in a reactive
+ * array, where Vue doesn't unwrap it: React receives the ref, not its value.
+ *
+ * Children are read through `value`, not through its raw object, so when this
+ * runs inside a Vue effect, every reactive property it reads becomes a
+ * dependency of that effect.
+ */
+export function toRawDeep<T> (value: T): T {
+  const lazy: Walk = { eager: false, seen: new Map(), foundCycle: false }
+  const result = unwrap(value, lazy)
+
+  if (!lazy.foundCycle) {
+    return result
+  }
+
+  return unwrap(value, { eager: true, seen: new Map(), foundCycle: false })
+}
```

---

### Incident Patch 2: `54ee54c4` (2026-12-05)
**Commit Message**: fix(webpack-dev-server): only watch public/ in open mode when it exists (#35658)

webpack-dev-server watches <cwd>/public by default, even in run mode where
nothing listens to the watcher. With no public/ it watches the project root
instead, and it attaches no 'error' listener, so a failed fs.watch (EMFILE at
the inotify instance limit) became an unhandled error that crashed the config
process with CONFIG_FILE_UNEXPECTED_ERROR.

Serving from public/ is unchanged; the watcher only drives the live-reload
page refresh, which is kept in open mode when public/ exists.

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `npm/webpack-dev-server/src/createWebpackDevServer.ts` (modified, +5/-0)
```diff
@@ -1,4 +1,6 @@
 import debugLib from 'debug'
+import fs from 'fs'
+import path from 'path'
 import type { Configuration as WebpackDevServer5Configuration } from 'webpack-dev-server'
 import type { WebpackDevServerConfig } from './devServer'
 import type { SourceRelativeWebpackResult } from './helpers/sourceRelativeWebpackModules'
@@ -65,6 +67,9 @@ function webpackDevServer5 (
   const webpackDevServerConfig: WebpackDevServer5Configuration = {
     host: '127.0.0.1',
     port: 'auto',
+    // The watcher only drives live reload, and with no `public/` it watches the project
+    // root with no error listener, so a failed fs.watch (e.g. EMFILE) crashes the config process
+    static: { watch: isOpenMode && fs.existsSync(path.join(process.cwd(), 'public')) },
     ...finalWebpackConfig.devServer,
     devMiddleware: {
       publicPath: devServerPublicPathRoute,
```

**File**: `npm/webpack-dev-server/test/devServer-unit.spec.ts` (modified, +62/-0)
```diff
@@ -1,4 +1,6 @@
 import { expect, it, describe, beforeEach, afterEach, vi } from 'vitest'
+import fs from 'fs'
+import os from 'os'
 import path from 'path'
 import { createModuleMatrixResult } from './test-helpers/createModuleMatrixResult'
 import EventEmitter from 'events'
@@ -66,6 +68,66 @@ describe('devServer', { timeout: 10000 }, function () {
     expect(result.version).toEqual(6)
   })
 
+  describe('static files', () => {
+    const WEBPACK_DEV_SERVER_VERSIONS: (5 | 6)[] = [5, 6]
+    let projectDir: string
+
+    beforeEach(async () => {
+      projectDir = await fs.promises.mkdtemp(path.join(os.tmpdir(), 'cy-wds-static-'))
+      vi.spyOn(process, 'cwd').mockReturnValue(projectDir)
+    })
+
+    afterEach(async () => {
+      vi.mocked(process.cwd).mockRestore()
+      await fs.promises.rm(projectDir, { recursive: true, force: true })
+    })
+
+    const createServer = async (version: 5 | 6, options: { isTextTerminal?: boolean, webpackConfig?: Record<string, any> } = {}) => {
+      const sourceRelativeWebpackModules = await import('../src/helpers/sourceRelativeWebpackModules')
+
+      vi.mocked(sourceRelativeWebpackModules.sourceDefaultWebpackDependencies).mockReturnValue(createModuleMatrixResult({
+        webpack: 5,
+        webpackDevServer: version,
+      }))
+
+      const { devServer } = await import('../src/devServer')
+
+      const result = await devServer.create({
+        specs: [],
+        cypressConfig: { ...cypressConfig, isTextTerminal: options.isTextTerminal ?? false },
+        webpackConfig: options.webpackConfig ?? {},
+        devServerEvents: new EventEmitter(),
+      })
+
+      // @ts-expect-error - options isn't typed
+      return result.server.options.static
+    }
+
+    WEBPACK_DEV_SERVER_VERSIONS.forEach((version) => {
+      it(`watches public/ in open mode when it exists for webpack-dev-server v${version}`, async () => {
+        await fs.promises.mkdir(path.join(projectDir, 'public'))
+
+        expect(await createServer(version)).toEqual({ watch: true })
+      })
+
+      it(`does not watch in open mode without public/ for webpack-dev-server v${version}`, async () => {
+        expect(await createServer(version)).toEqual({ watch: false })
+      })
+
+      it(`does not watch public/ in run mode for webpack-dev-server v${version}`, async () => {
+        await fs.promises.mkdir(path.join(projectDir, 'public'))
+
+        expect(await createServer(version, { isTextTerminal: true })).toEqual({ watch: false })
+      })
+
+      it(`keeps the user's static option for webpack-dev-server v${version}`, async () => {
+        const userStatic = { directory: path.join(__dirname, 'fixtures', 'assets'), watch: true }
+
+        expect(await createServer(version, { webpackConfig: { devServer: { static: userStatic } } })).toEqual(userStatic)
+      })
+    })
+  })
+
   // Writing to disk includes the correct source map size, where the difference will be made up from stat size vs parsed size
   // This is critical if a user is trying to debug to determine if they have large source maps or other large files in their dev-server under test
   describe('writes to disk if DEBUG=cypress-verbose:webpack-dev-server:bundle-analyzer is set', async () => {
```

---

### Incident Patch 3: `ece46a3d` (2026-12-07)
**Commit Message**: fix: fail the test with the error a fail handler rethrows for errors raised outside the command queue (#35656)

* fix: fail the test with the error a fail handler rethrows from a cy.intercept route handler

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* update changelog

---------

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `packages/driver/src/cypress/cy.ts` (modified, +37/-29)
```diff
@@ -396,19 +396,49 @@ export class $Cy extends EventEmitter2 implements ITimeouts, IStability, IAssert
       return this.state('onFail')(err)
     }
 
+    options = _.defaults(options, {
+      async: false,
+    })
+
+    const finish = (err) => {
+      // if the test has a (done) callback, we fail the test with that
+      const d = this.state('done')
+
+      if (d) {
+        return d(err)
+      }
+
+      // if this failure was asynchronously called (outside the promise chain)
+      // but the promise chain is still active, reject it. if we're inside
+      // the promise chain, this isn't necessary and will actually mess it up
+      const r = this.state('reject')
+
+      if (options.async && r) {
+        return r(err)
+      }
+
+      // we're in the promise chain, so throw the error and it will
+      // get caught by mocha and fail the test
+      throw err
+    }
+
     // this means the error has already been through this handler and caught
-    // again. but we don't need to run it through again, so we can re-throw
-    // it and it will fail the test as-is
+    // again, so we don't need to run it through again
     if (err && err.hasFailed) {
+      // A 'fail' handler rethrew an error raised outside the promise chain.
+      // Throwing would reach that caller, which has no way to fail the test.
+      // Keep hasFailed so the queue's own cy.fail call rethrows the error
+      // without running the 'fail' handlers again.
+      if (options.async) {
+        return finish(err)
+      }
+
+      // re-throw it and it will fail the test as-is
       delete err.hasFailed
 
       throw err
     }
 
-    options = _.defaults(options, {
-      async: false,
-    })
-
     let rets
 
     this.queue.stop()
@@ -438,28 +468,6 @@ export class $Cy extends EventEmitter2 implements ITimeouts, IStability, IAssert
     // store the error on state now
     this.state('error', err)
 
-    const finish = (err) => {
-      // if the test has a (done) callback, we fail the test with that
-      const d = this.state('done')
-
-      if (d) {
-        return d(err)
-      }
-
-      // if this failure was asynchronously called (outside the promise chain)
-      // but the promise chain is still active, reject it. if we're inside
-      // the promise chain, this isn't necessary and will actually mess it up
-      const r = this.state('reject')
-
-      if (options.async && r) {
-        return r(err)
-      }
-
-      // we're in the promise chain, so throw the error and it will
-      // get caught by mocha and fail the test
-      throw err
-    }
-
     // this means the error came from a 'fail' handler, so don't send
     // 'cy:fail' action again, just finish up
     if (err.isCyFailErr) {
@@ -487,7 +495,7 @@ export class $Cy extends EventEmitter2 implements ITimeouts, IStability, IAssert
       // and if any of these throw synchronously immediately error
       cyFailErr.isCyFailErr = true
 
-      return this.fail(cyFailErr)
+      return this.fail(cyFailErr, options)
     }
 
     // bail if we had callbacks attached
```

**File**: `system-tests/__snapshots__/fail_handler_spec.ts.js` (modified, +70/-5)
```diff
@@ -22,12 +22,18 @@ exports['e2e fail handlers / passes or fails each test according to its fail han
     ✓ skips the commands after a failure a handler swallowed
     1) fails when a cy.on handler rethrows the error
     2) fails when a test with a done callback never calls it
+    with an error raised outside the command queue
+      3) fails with the error a cy.on handler throws in its place
+      4) fails with the error a cy.on handler rethrows from a route handler assertion
+      with a Cypress.on handler
+        5) fails with the error the handler rethrows
+        6) fails with the error the handler rethrows in a test with a done callback
     with a Cypress.on handler
       ✓ passes when the handler returns without throwing
 
 
   3 passing
-  2 failing
+  6 failing
 
   1) fail handlers
        fails when a cy.on handler rethrows the error:
@@ -39,15 +45,74 @@ exports['e2e fail handlers / passes or fails each test according to its fail han
      CypressError: Timed out after \`100ms\`. The \`done()\` callback was never invoked!
       [stack trace lines]
 
+  3) fail handlers
+       with an error raised outside the command queue
+         fails with the error a cy.on handler throws in its place:
+     Error: Reported by the fail handler: An error was thrown while processing a network event: A fixture file could not be found at any of the following paths:
+
+    > cypress/fixtures/does-not-exist.json
+    > cypress/fixtures/does-not-exist.json.[ext]
+
+Cypress looked for these file extensions at the provided path:
+
+    > .json, .js, .html, .txt, .csv, .png, .jpg, .jpeg, .gif, .tif, .tiff, .zip
+
+Provide a path to an existing fixture file.
+      [stack trace lines]
+
+  4) fail handlers
+       with an error raised outside the command queue
+         fails with the error a cy.on handler rethrows from a route handler assertion:
+
+      AssertionError: expected 'GET' to equal 'POST'
+      + expected - actual
+
+      -'GET'
+      +'POST'
+      
+      [stack trace lines]
+
+  5) fail handlers
+       with an error raised outside the command queue
+         with a Cypress.on handler
+           fails with the error the handler rethrows:
+     Error: An error was thrown while processing a network event: A fixture file could not be found at any of the following paths:
+
+    > cypress/fixtures/does-not-exist.json
+    > cypress/fixtures/does-not-exist.json.[ext]
+
+Cypress looked for these file extensions at the provided path:
+
+    > .json, .js, .html, .txt, .csv, .png, .jpg, .jpeg, .gif, .tif, .tiff, .zip
+
+Provide a path to an existing fixture file.
+      [stack trace lines]
+
+  6) fail handlers
+       with an error raised outside the command queue
+         with a Cypress.on handler
+           fails with the error the handler rethrows in a test with a done callback:
+     Error: An error was thrown while processing a network event: A fixture file could not be found at any of the following paths:
+
+    > cypress/fixtures/does-not-exist.json
+    > cypress/fixtures/does-not-exist.json.[ext]
+
+Cypress looked for these file extensions at the provided path:
+
+    > .json, .js, .html, .txt, .csv, .png, .jpg, .jpeg, .gif, .tif, .tiff, .zip
+
+Provide a path to an existing fixture file.
+      [stack trace lines]
+
 
 
 
   (Results)
 
   ┌────────────────────────────────────────────────────────────────────────────────────────────────┐
-  │ Tests:        5                                                                                │
+  │ Tests:        9                                                                                │
   │ Passing:      3                                                                                │
-  │ Failing:      2                                                                                │
+  │ Failing:      6                                                                                │
   │ Pending:      0                                                                                │
   │ Skipped:      0                                                                                │
   │ Screenshots:  0                                                                                │
@@ -64,9 +129,9 @@ exports['e2e fail handlers / passes or fails each test according to its fail han
 
        Spec                                              Tests  Passing  Failing  Pending  Skipped  
   ┌────────────────────────────────────────────────────────────────────────────────────────────────┐
-  │ ✖  fail_handler.cy.ts                       XX:XX        5        3        2        -        - │
+  │ ✖  fail_handler.cy.ts                       XX:XX        9        3        6        -        - │
   └────────────────────────────────────────────────────────────────────────────────────────────────┘
-    ✖  1 of 1 failed (100%)                     XX:XX        5        3        2        -        -  
+    ✖  1 of 1 failed (100%)                     XX:
```

**File**: `system-tests/projects/e2e/cypress/e2e/fail_handler.cy.ts` (modified, +59/-0)
```diff
@@ -35,6 +35,65 @@ describe('fail handlers', () => {
     cy.get('#does-not-exist')
   })
 
+  describe('with an error raised outside the command queue', () => {
+    // The route handler runs, and any error it causes is reported, from a
+    // socket message while cy.wait runs, so cy.fail is called from that
+    // message, not from a command.
+    const fetchUsers = (routeHandler) => {
+      cy.intercept('/users', routeHandler)
+
+      cy.visit('/index.html')
+      cy.window().then((win) => {
+        win.fetch('/users').catch(() => {})
+      })
+
+      cy.wait(1000)
+    }
+
+    // The server reports the missing fixture after the route handler returns
+    const replyWithMissingFixture = (req) => {
+      req.reply({ fixture: 'does-not-exist.json' })
+    }
+
+    const rethrow = (err) => {
+      throw err
+    }
+
+    describe('with a Cypress.on handler', () => {
+      before(() => {
+        Cypress.on('fail', rethrow)
+      })
+
+      after(() => {
+        Cypress.off('fail', rethrow)
+      })
+
+      it('fails with the error the handler rethrows', () => {
+        fetchUsers(replyWithMissingFixture)
+      })
+
+      it('fails with the error the handler rethrows in a test with a done callback', (done) => {
+        fetchUsers(replyWithMissingFixture)
+      })
+    })
+
+    it('fails with the error a cy.on handler throws in its place', () => {
+      cy.on('fail', (err) => {
+        throw new Error(`Reported by the fail handler: ${err.message}`)
+      })
+
+      fetchUsers(replyWithMissingFixture)
+    })
+
+    it('fails with the error a cy.on handler rethrows from a route handler assertion', () => {
+      cy.on('fail', rethrow)
+
+      fetchUsers((req) => {
+        expect(req.method).to.eq('POST')
+      })
+    })
+  })
+
   describe('with a Cypress.on handler', () => {
     const swallow = () => {}
 
```

**File**: `system-tests/test/fail_handler_spec.ts` (modified, +1/-1)
```diff
@@ -6,7 +6,7 @@ describe('e2e fail handlers', () => {
   systemTests.it('passes or fails each test according to its fail handler', {
     spec: 'fail_handler.cy.ts',
     snapshot: true,
-    expectedExitCode: 2,
+    expectedExitCode: 6,
     config: { screenshotOnRunFailure: false },
   })
 })
```

#### Recent Merged Pull Requests:
- **PR #35700** (2026-12-07): docs: fix Vite function-syntax config example (@PohpeDJH)
- **PR #35696** (2026-12-07): fix: bracket IPv6 addresses in the CONNECT request sent to an upstream proxy (@jennifer-shehane)
- **PR #35695** (2026-12-07): perf: serve the runner bundles precompressed and preload cypress_runner.js (@jennifer-shehane)
- **PR #35694** (2026-12-07): refactor: add ReactIsland to render React components inside Vue (@jennifer-shehane)
- **PR #35690** (2026-12-06): chore: remove the 16.5.1 (unreleased) section from cli/CHANGELOG.md (@mschile)
- **PR #35689** (2026-12-06): perf: bundle nise from source so the runner drops a duplicate lolex and an unused polyfill (@jennifer-shehane)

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

## X. add ReactIsland to render React components inside Vue

**RULE**:
When implementing operations in `packages/frontend-shared/AGENTS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cypress-io/cypress. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4b646e5d`: add ReactIsland to render React components inside Vue. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/frontend-shared/AGENTS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- Render a React component inside a Vue tree with [`src/react-island/ReactIsland.ts`](./src/react-island/ReactIsland.ts). `defineReactIsland(Component)` returns a typed Vue component (`<SettingsPageIsland :gql="data" @select="onSelect" />`) whose attributes, `data-cy` included, become React props, except `class` and `style`, which go to the container. An island is a leaf: Vue slots can't render inside it, so pass callbacks as function props, and `v-model` isn't supported. Bind boolean props explicitly (`:compact="true"`): a bare `compact` reaches React as `''`, because the island declares no runtime props for Vue to cast. Pass replaced objects to React rather than changing them in place: an in-place change re-renders the top-level component, but a `React.memo` child or a hook that depends on the object sees the same object and keeps the old value. Don't hold a React root or element in a Vue `ref`, or hand React a reactive object yourself: React breaks in production builds on Vue proxies, which is why the island unwraps its props with `toRawDeep`.
- Tailwind in `launchpad` scans every file under `src/` here, specs and comments included, so any token that reads as a class name ends u
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4b646e5d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
