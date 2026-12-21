# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: cypress-io-cypress-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "cypress-io-cypress-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T19:15:34.483Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-cypress-io-cypress-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cypress-io-cypress-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T19:15:34.483Z`  
> **Learning ID**: `LEARN-EVO-cypress-io-cypress-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from cypress-io-cypress-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/cypress-io-cypress-learnings.md`  
> **Source**: github ([https://github.com/cypress-io/cypress](https://github.com/cypress-io/cypress))  
> **Source Version**: `ff0bba51`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T19:15:15.056Z  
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
> **Harvest Timestamp**: 2026-12-21T19:15:14.908Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `cypress-io/cypress`
- **Description**: Fast, easy and reliable testing for anything that runs in a browser.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 51084 stars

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
- **Issue #35885** (2026-12-21): **internal: document refusing confirms and removing cy.origin under the experimental driver**
  *Symptoms*: - Closes https://github.com/cypress-io/cypress-internal/issues/881  ### Additional details  Docs only, in `guides/experimental-driver.md`. Two intentional breaking changes in the experimental driver get migration guidance:  - **Dialogs:** a `window:confirm` handler that returns `false` can't refuse the confirm, since the server has already accepted it. Adds a before-and-after that stubs `window.confirm` to return `false` and asserts on the stub's calls. The stub works with both drivers when it's created after `cy.visit`. - **New `cy.origin` section:** `cy.origin()` throws under the experimental driver, and the fix is to remove the wrapper and run its commands in place. It covers what changes when the commands run in the spec: test variables instead of `args`, normal subjects instead of a serialized one, `cy.on` / `Cypress.on` handlers no longer scoped to the origin, relative URLs resolving against `baseUrl`, and imports instead of `Cypress.require`. The commands table's "Not available" row links to it.  The issue left one point unverified: how the legacy spec bridge resolves a relative `cy.visit`. In the spec bridge, `cy.visit` and `cy.request` qualify a relative URL with `originCommandBaseUrl`, which `cy.origin` sets to the URL it was given (`packages/driver/src/cy/commands/origin/index.ts`). Outside it they use `baseUrl`, so a visit to the other origin needs its full URL once the wrapper is removed.  ### Steps to test  Read the new "Dialogs" example and the `cy.origin` sect

- **Issue #35881** (2026-12-21): **chore: fix type errors in cdp and bidi_automation specs**
  *Symptoms*: - Closes N/A. This is a mechanical, test-only cleanup that works through the `TODO` exclude list in `packages/server/test/tsconfig.json`, so there’s no linked issue.  ### Additional details  `@packages/server`’s `check-ts` runs `tsc -p test/tsconfig.json`, but specs that still had type errors were excluded from it. This PR fixes two of them and removes each one from the exclude list, so they’re type-checked from now on:  - **`unit/automation/cookie/converters/cdp.spec.ts`** (1 error): Chrome removed `sameParty` from `Protocol.Network.Cookie`, so the fixture drops it. The converter never read it. - **`unit/browsers/bidi_automation.spec.ts`** (112 errors):   - **`onRequest` (104 errors):** `automationMiddleware` is typed as the shared `AutomationMiddleware` interface, where every hook is optional and nullable. A small `onRequest(instance)` helper narrows the hook with a guard that throws if it’s missing, in place of an `as` assertion. It’s used at all 63 call sites.   - **`timings` fixtures:** the three `timings: null` fixtures now use timing info captured from a real Firefox 149 session over WebDriver BiDi (`beforeRequestSent`, `responseCompleted` and a refused `fetchError`). The response and fetchError fixtures also get the `destination` and `initiatorType` that Firefox sent for the same requests. Neither handler reads those fields, so behavior is unchanged. Firefox also sends `tlsEnd`, which webdriver’s `NetworkFetchTimingInfo` leaves out, so the captures live in a constant 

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

### Incident Patch 1: `a2ef3858` (2026-12-20)
**Commit Message**: fix: dispose the proxy runtime when a project’s server fails to open (#35857)

* fix: dispose the proxy runtime when the server closes after a failed open

ServerBase.open builds the MITM proxy runtime before it listens, so when
_listen rejects (for example a port already in use) or createServer fails
later, isListening stays false and _close() returned early without
disposing it. The PreRequests sweep interval and the Http graph behind it
then leaked for every failed project open.

_close() now disposes the runtime on that early-return path too. The
listening path keeps its existing order, since the CDP Fetch swap still
publishes the MITM runtime before it is disposed.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01WUv8r1pHnjEu1R3SDWD9i6

* fix: close the server when ProjectBase.open fails to open it

ProjectBase.close() skips the server until _isServerOpen is set, which
only happens after ServerBase.open() resolves. After a failed open, such
as a port already in use, ServerBase.close() was never called, so the
_close() disposal from the previous commit never ran in the app and the
proxy runtime, file server and https proxy tha

**File**: `packages/server/lib/project-base.ts` (modified, +11/-1)
```diff
@@ -199,14 +199,24 @@ export class ProjectBase extends EE {
       })
     }
 
-    const [port, warning] = await this._server.open(cfg, {
+    const server = this._server
+    const [port, warning] = await server.open(cfg, {
       getCurrentBrowser: () => this.browser,
       getSpec: () => this.spec,
       onError: this.options.onError,
       onWarning: this.options.onWarning,
       shouldCorrelatePreRequests: this.shouldCorrelatePreRequests,
       testingType: this.testingType,
       SocketCtor: this.testingType === 'e2e' ? SocketE2E : SocketCt,
+    }).catch(async (err) => {
+      // close() skips the server until it has opened, so a failed open (for
+      // example a port already in use) would leak what open() had already
+      // started, such as the proxy runtime and its PreRequests sweep timer.
+      await server.close().catch((closeErr) => {
+        debug('closing server after failed open failed: %s', closeErr?.stack || closeErr)
+      })
+
+      throw err
     })
 
     this.ctx.actions.servers.setAppServerPort(port)
```

**File**: `packages/server/lib/server-base.ts` (modified, +4/-2)
```diff
@@ -1184,9 +1184,11 @@ export class ServerBase<TSocket extends SocketE2E | SocketCt> {
   }
 
   _close () {
-    // bail early we dont have a server or we're not
-    // currently listening
+    // open() builds the proxy runtime before it listens, so a failed open (for
+    // example a port already in use) still leaves one to dispose.
     if (!this._server || !this.isListening) {
+      this.disposeProxyRuntime()
+
       return Promise.resolve(true)
     }
 
```

**File**: `packages/server/test/unit/project-base.spec.ts` (modified, +46/-0)
```diff
@@ -8,6 +8,7 @@ import chokidar from 'chokidar'
 import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
 import pkg from '@packages/root'
 import Fixtures from '@tooling/system-tests'
+import { NetworkProxy } from '@packages/proxy'
 import { ServerBase } from '../../lib/server-base'
 import { ProjectBase } from '../../lib/project-base'
 import { Automation } from '../../lib/automation'
@@ -31,6 +32,16 @@ vi.mock('@packages/data-context/graphql', () => {
   return { remoteSchemaWrapped: {} }
 })
 
+// A real ServerBase.open calls graphqlWS, and its `ws` server import does not
+// load as a constructor in this worker. Nothing here asserts on the graphql-ws
+// handle, and `close()` skips it when nothing was returned.
+vi.mock('@packages/data-context/graphql/makeGraphQLServer', () => {
+  return {
+    graphqlWS: vi.fn(),
+    tapGraphQLHTTP: vi.fn(),
+  }
+})
+
 type CallRecorder = { mock: { calls: unknown[][] } }
 
 const callsMatching = (mock: CallRecorder, expected: unknown[]) => {
@@ -477,6 +488,41 @@ describe('lib/project-base', () => {
       })
     })
 
+    it('closes the server when it fails to open', async () => {
+      const portInUse = Object.assign(new Error('listen EADDRINUSE: address already in use :::2121'), { code: 'EADDRINUSE' })
+
+      vi.mocked(ServerBase.prototype.open).mockRejectedValue(portInUse)
+      const close = vi.spyOn(ServerBase.prototype, 'close').mockResolvedValue([])
+
+      await expect(project.open()).rejects.toBe(portInUse)
+
+      expect(close).toHaveBeenCalledOnce()
+      expect(project._isServerOpen).toBe(false)
+    })
+
+    it('rethrows the open error when closing the server also fails', async () => {
+      const portInUse = Object.assign(new Error('listen EADDRINUSE: address already in use :::2121'), { code: 'EADDRINUSE' })
+
+      vi.mocked(ServerBase.prototype.open).mockRejectedValue(portInUse)
+      vi.spyOn(ServerBase.prototype, 'close').mockRejectedValue(new Error('The server is not running'))
+
+      await expect(project.open()).rejects.toBe(portInUse)
+    })
+
+    it('disposes the proxy runtime of a real ServerBase when the port is already in use', async () => {
+      vi.mocked(ServerBase.prototype.open).mockRestore()
+
+      const portInUse = Object.assign(new Error('listen EADDRINUSE: address already in use :::2121'), { code: 'EADDRINUSE' })
+
+      vi.spyOn(ServerBase.prototype, '_listen').mockRejectedValue(portInUse)
+      const disposeNetworkProxy = vi.spyOn(NetworkProxy.prototype, 'dispose')
+
+      await expect(project.open()).rejects.toBe(portInUse)
+
+      expect(disposeNetworkProxy).toHaveBeenCalledOnce()
+      expect(project._isServerOpen).toBe(false)
+    })
+
     it('executes before:run if in interactive mode', () => {
       const sysInfo = {
         osName: 'darwin',
```

**File**: `packages/server/test/unit/server-base.spec.ts` (modified, +19/-0)
```diff
@@ -1576,6 +1576,25 @@ describe('lib/server-base', () => {
       expect(server._networkProxy).toBeUndefined()
       expect(server._proxyRuntime).toBeUndefined()
     })
+
+    it('disposes the standing MITM NetworkProxy when open failed to listen', async () => {
+      const portInUse = Object.assign(new Error('listen EADDRINUSE: address already in use :::2121'), { code: 'EADDRINUSE' })
+
+      vi.spyOn(server, '_listen').mockRejectedValue(portInUse)
+
+      await expect(server.open(config, getOpenOptions())).rejects.toBe(portInUse)
+
+      expect(server.isListening).toBe(false)
+
+      const runtime = server._proxyRuntime
+      const dispose = vi.spyOn(runtime.networkProxy, 'dispose')
+
+      await server.close()
+
+      expect(dispose).toHaveBeenCalledTimes(1)
+      expect(server._networkProxy).toBeUndefined()
+      expect(server._proxyRuntime).toBeUndefined()
+    })
   })
 
   describe('#proxyWebsockets', () => {
```

---

### Incident Patch 2: `3476c879` (2026-12-20)
**Commit Message**: fix: show the "Can't find a project" error when --project isn't a directory (#35870)

* chore: drop the sync stat in ProjectLifecycleManager's project root check

_setCurrentProject calls process.chdir(projectRoot) before
verifyProjectRoot, and chdir already throws ENOENT for a missing path
and ENOTDIR for a file. The statSync could never fail, and a bad root
surfaced as the raw chdir error instead of
NO_PROJECT_FOUND_AT_PROJECT_ROOT, whose message also read the previous
project root. Translate the chdir failure into that error, with the new
root, and remove verifyProjectRoot along with its
no-restricted-syntax disable.

refreshMetaState's readJsonSync stays sync: the ProjectLifecycleManager
constructor reaches it through _setCurrentProject and cannot await. Its
TODO becomes a disable with that reason. Converting it needs project
setup moved out of the constructor, which is a separate change.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01WUv8qzyGWfHBGp3PV2b6ec

* chore: cover project root and package.json handling in ProjectLifecycleManager specs

Test the paths around the project root check: a bad root leaves the
working direc

**File**: `packages/data-context/src/data/ProjectLifecycleManager.ts` (modified, +6/-17)
```diff
@@ -587,7 +587,11 @@ export class ProjectLifecycleManager {
   }
 
   private _setCurrentProject (projectRoot: string) {
-    process.chdir(projectRoot)
+    try {
+      process.chdir(projectRoot)
+    } catch {
+      throw getError('NO_PROJECT_FOUND_AT_PROJECT_ROOT', projectRoot)
+    }
 
     this._projectRoot = projectRoot
     this._initializedProject = undefined
@@ -629,8 +633,6 @@ export class ProjectLifecycleManager {
 
     this.ctx.clearLoadError()
 
-    this.verifyProjectRoot(projectRoot)
-
     if (this.readyToInitialize(this._projectRoot)) {
       this._configManager.initializeConfig().catch(this.onLoadError)
     }
@@ -800,8 +802,7 @@ export class ProjectLifecycleManager {
     }
 
     try {
-      // TODO: convert to async FS method
-      // eslint-disable-next-line no-restricted-syntax
+      // eslint-disable-next-line no-restricted-syntax -- the constructor reaches this through _setCurrentProject and can't await
       const pkgJson = this.ctx.fs.readJsonSync(this._pathToFile('package.json'))
 
       if (pkgJson.type === 'module') {
@@ -868,18 +869,6 @@ export class ProjectLifecycleManager {
     return path.isAbsolute(file) ? file : path.join(this.projectRoot, file)
   }
 
-  private verifyProjectRoot (root: string) {
-    try {
-      // TODO: convert to async fs call
-      // eslint-disable-next-line no-restricted-syntax
-      if (!fs.statSync(root).isDirectory()) {
-        throw new Error('NOT DIRECTORY')
-      }
-    } catch (err) {
-      throw getError('NO_PROJECT_FOUND_AT_PROJECT_ROOT', this.projectRoot)
-    }
-  }
-
   async destroy () {
     await this.resetInternalState()
   }
```

**File**: `packages/data-context/test/unit/data/ProjectLifecycleManager.spec.ts` (modified, +95/-0)
```diff
@@ -996,6 +996,70 @@ describe('ProjectLifecycleManager', () => {
     })
   })
 
+  describe('#setCurrentProject', () => {
+    let tmpDir: string
+
+    beforeEach(async () => {
+      tmpDir = await fs.mkdtemp(path.join(os.tmpdir(), 'cy-plm-root-'))
+    })
+
+    afterEach(async () => {
+      await fs.remove(tmpDir).catch(() => {})
+    })
+
+    it('throws NO_PROJECT_FOUND_AT_PROJECT_ROOT for a path that does not exist', async () => {
+      const projectRoot = path.join(tmpDir, 'missing-project')
+
+      await expect(ctx.lifecycleManager.setCurrentProject(projectRoot)).rejects.toMatchObject({
+        type: 'NO_PROJECT_FOUND_AT_PROJECT_ROOT',
+        messageMarkdown: expect.stringContaining(projectRoot),
+      })
+    })
+
+    it('throws NO_PROJECT_FOUND_AT_PROJECT_ROOT for a path that is a file', async () => {
+      const projectRoot = path.join(tmpDir, 'package.json')
+
+      await fs.writeFile(projectRoot, '{}\n')
+
+      await expect(ctx.lifecycleManager.setCurrentProject(projectRoot)).rejects.toMatchObject({
+        type: 'NO_PROJECT_FOUND_AT_PROJECT_ROOT',
+        messageMarkdown: expect.stringContaining(projectRoot),
+      })
+    })
+
+    it('leaves the working directory and current project unchanged for a bad root', async () => {
+      const cwdBefore = process.cwd()
+      const currentProjectBefore = ctx.coreData.currentProject
+
+      await expect(ctx.lifecycleManager.setCurrentProject(path.join(tmpDir, 'missing-project'))).rejects.toMatchObject({
+        type: 'NO_PROJECT_FOUND_AT_PROJECT_ROOT',
+      })
+
+      expect(process.cwd()).toBe(cwdBefore)
+      expect(ctx.coreData.currentProject).toBe(currentProjectBefore)
+      expect(ctx.lifecycleManager.projectRoot).toBe('foo')
+    })
+
+    it('changes into a project root that is a directory', async () => {
+      ctx = createDataContext(undefined, 'run')
+
+      await ctx.lifecycleManager.setCurrentProject(tmpDir)
+
+      expect(await fs.realpath(process.cwd())).toBe(await fs.realpath(tmpDir))
+      expect(ctx.lifecycleManager.projectRoot).toBe(tmpDir)
+      expect(ctx.coreData.currentProject).toBe(tmpDir)
+    })
+
+    it('throws NO_PROJECT_FOUND_AT_PROJECT_ROOT from the constructor for a --project that does not exist', () => {
+      const projectRoot = path.join(tmpDir, 'missing-project')
+
+      expect(() => createTestDataContext('run', { projectRoot })).toThrow(expect.objectContaining({
+        type: 'NO_PROJECT_FOUND_AT_PROJECT_ROOT',
+        messageMarkdown: expect.stringContaining(projectRoot),
+      }))
+    })
+  })
+
   describe('#refreshMetaState', () => {
     let tmpDir: string
 
@@ -1015,6 +1079,37 @@ describe('ProjectLifecycleManager', () => {
       await fs.remove(tmpDir).catch(() => {})
     })
 
+    it('detects ES modules from "type": "module" in package.json', async () => {
+      await fs.writeJson(path.join(tmpDir, 'package.json'), { name: 'storefront-web', version: '1.4.0', type: 'module' })
+
+      const metaState = ctx.lifecycleManager.refreshMetaState()
+
+      expect(metaState.isProjectUsingESModules).toBe(true)
+    })
+
+    it('does not detect ES modules from a package.json without "type": "module"', async () => {
+      await fs.writeJson(path.join(tmpDir, 'package.json'), { name: 'storefront-web', version: '1.4.0', type: 'commonjs' })
+
+      const metaState = ctx.lifecycleManager.refreshMetaState()
+
+      expect(metaState.isProjectUsingESModules).toBe(false)
+    })
+
+    it.each([
+      ['missing', null],
+      ['malformed', '{ "name": "storefront-web",\n'],
+    ])('falls back to the defaults when package.json is %s', async (_description, contents) => {
+      if (contents !== null) {
+        await fs.writeFile(path.join(tmpDir, 'package.json'), contents)
+      }
+
+      const metaState = ctx.lifecycleManager.refreshMetaState()
+
+      expect(metaState.isProjectUsingESModules).toBe(false)
+      expect(metaState.isUsingTypeScript).toBe(false)
+      expect(ctx.lifecycleManager.configFilePath).toEqual(path.join(tmpDir, 'cypress.config.js'))
+    })
+
     it.each(['ts', 'mts', 'cts', 'js', 'mjs', 'cjs'])('detects cypress.config.%s without --config-file', async (extension) => {
       const fileName = `cypress.config.${extension}`
 
```

**File**: `packages/server/test/unit/config.spec.ts` (modified, +0/-1)
```diff
@@ -68,7 +68,6 @@ describe('lib/config', () => {
       projectRoot = '/_test-output/path/to/project'
 
       vi.spyOn(process, 'chdir').mockImplementation(() => {})
-      vi.spyOn(ctx.lifecycleManager, 'verifyProjectRoot').mockReturnValue(undefined)
 
       await ctx.lifecycleManager.setCurrentProject(projectRoot)
       ctx.lifecycleManager.setCurrentTestingType('e2e')
```

---

### Incident Patch 3: `442e374b` (2026-12-20)
**Commit Message**: chore: fix type errors in the run, server and websockets integration specs (#35863)

* chore: fix type errors in run.spec.ts

Remove integration/run.spec.ts from the server spec type-check exclude
list and fix its errors:

- Return undefined from the ServerBase#reset mock to match its
  RemoteState | undefined return type.
- Set experimentalSingleTabRunMode via Object.assign, since the field
  is not on Cfg (run.ts reads it the same way, with a ts-expect-error).
- Widen BROWSER_CRASHED's `code` to string | number | null. The browser
  exit handler only reports a SIGTRAP/SIGABRT crash when `code === null`,
  so null is what production passes; the old type rejected it.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01WUv8r1kqB12zryY6qdGLE6

* chore: fix type errors in server.spec.ts

Remove integration/server.spec.ts from the server spec type-check
exclude list and fix its errors:

- Drop the `createRoutes` import and option. lib/routes has no such
  export, so it was undefined, and ServerBase#open never reads it.
- Return undefined from the ServerBase#reset mock to match its
  RemoteState | undefined return type.
- Default `req.url

**File**: `packages/errors/src/errors.ts` (modified, +1/-1)
```diff
@@ -814,7 +814,7 @@ export const AllCypressErrors = {
 
         https://on.cypress.io/renderer-process-crashed`
   },
-  BROWSER_CRASHED: (browserName: string, code: string | number, signal: string) => {
+  BROWSER_CRASHED: (browserName: string, code: string | number | null, signal: string) => {
     return errTemplate`\
         We detected that the ${fmt.highlight(browserName)} process just crashed with code '${fmt.highlight(code)}' and signal '${fmt.highlight(signal)}'.
 
```

**File**: `packages/server/test/integration/run.spec.ts` (modified, +3/-3)
```diff
@@ -388,9 +388,7 @@ describe('lib/modes/run', () => {
       vi.spyOn(ProjectBase.prototype, 'getConfig').mockImplementation(function (this: ProjectBase) {
         const config = realGetConfig.call(this)
 
-        config.experimentalSingleTabRunMode = true
-
-        return config
+        return Object.assign(config, { experimentalSingleTabRunMode: true })
       })
 
       // component testing starts a dev server to derive config.baseUrl; stub it so the
@@ -427,6 +425,8 @@ describe('lib/modes/run', () => {
 
       vi.spyOn(ServerBase.prototype, 'reset').mockImplementation(() => {
         teardownOrder.push('reset')
+
+        return undefined
       })
 
       options = { ...options, testingType: 'component' }
```

**File**: `packages/server/test/integration/server.spec.ts` (modified, +7/-5)
```diff
@@ -9,8 +9,8 @@ import * as httpsServer from '@packages/https-proxy/test/helpers/https_server'
 import Fixtures from '@tooling/system-tests'
 import * as config from '../../lib/config'
 import { ServerBase } from '../../lib/server-base'
+import type { Cfg } from '../../lib/project-base'
 import { SocketE2E } from '../../lib/socket-e2e'
-import { createRoutes } from '../../lib/routes'
 import { clearCtx, getCtx, makeDataContext, setCtx } from '../../lib/makeDataContext'
 import { GracefulExit } from '../../lib/util/graceful-exit'
 import { configureLongStackTraces } from '../../lib/environment'
@@ -70,7 +70,7 @@ describe('Server', () => {
   })
 
   beforeEach(() => {
-    vi.spyOn(ServerBase.prototype, 'reset').mockImplementation(() => {})
+    vi.spyOn(ServerBase.prototype, 'reset').mockImplementation(() => undefined)
   })
 
   describe('resolving url', () => {
@@ -144,11 +144,12 @@ describe('Server', () => {
             httpsServer.start(8443),
 
             // and open our cypress server
-            (server = new ServerBase(cfg)),
+            // Safe because ProjectBase#initializeConfig builds its Cfg the same way:
+            // the full resolved config plus testingType, cast to Cfg.
+            (server = new ServerBase({ ...cfg, testingType: 'e2e' } as Cfg)),
 
             server.open(cfg, {
               SocketCtor: SocketE2E,
-              createRoutes,
               testingType: 'e2e',
               getCurrentBrowser: () => null,
             })
@@ -412,7 +413,7 @@ describe('Server', () => {
 
         beforeEach(async () => {
           httpServer = http.createServer((req, res) => {
-            const [path, ms] = req.url.split('/').slice(1)
+            const [path, ms] = (req.url ?? '').split('/').slice(1)
 
             switch (path) {
               case 'pause-before-body':
@@ -433,6 +434,7 @@ describe('Server', () => {
                 },
                  Number(ms))
               default:
+                return undefined
             }
           })
 
```

**File**: `packages/server/test/integration/websockets.spec.ts` (modified, +19/-11)
```diff
@@ -1,3 +1,4 @@
+import type { Agent } from 'http'
 import ws from 'ws'
 import HttpsProxyAgent from 'https-proxy-agent'
 import evilDns from 'evil-dns'
@@ -12,7 +13,6 @@ import * as config from '../../lib/config'
 import { ServerBase } from '../../lib/server-base'
 import { SocketE2E } from '../../lib/socket-e2e'
 import { Automation } from '../../lib/automation'
-import { createRoutes } from '../../lib/routes'
 import { clearCtx, getCtx, makeDataContext, setCtx } from '../../lib/makeDataContext'
 import { GracefulExit } from '../../lib/util/graceful-exit'
 
@@ -30,6 +30,12 @@ const wssPort = 8443
 
 const originalEnv = { ...process.env }
 
+// Safe because ws and engine.io-client only hand the agent to http(s).request,
+// which agent-base agents like this one are built for. https-proxy-agent's own
+// typings declare an https.Agent, which @types/node rejects where ws expects an
+// http.Agent.
+const createProxyAgent = (opts: ConstructorParameters<typeof HttpsProxyAgent>[0]) => new HttpsProxyAgent(opts) as Agent
+
 let ctx
 
 describe('Web Sockets', () => {
@@ -79,7 +85,6 @@ describe('Web Sockets', () => {
 
     await server.open(cfg, {
       SocketCtor: SocketE2E,
-      createRoutes,
       testingType: 'e2e',
       getCurrentBrowser: () => null,
     })
@@ -116,7 +121,7 @@ describe('Web Sockets', () => {
 
   describe('proxying external websocket requests', () => {
     it('sends back ECONNRESET when error upgrading', async () => {
-      const agent = new HttpsProxyAgent(`http://localhost:${cyPort}`)
+      const agent = createProxyAgent(`http://localhost:${cyPort}`)
 
       server.remoteStates.set(`http://localhost:${otherPort}`)
 
@@ -133,8 +138,7 @@ describe('Web Sockets', () => {
     })
 
     it('proxies https messages', async () => {
-      const agent = new HttpsProxyAgent(`http://localhost:${cyPort}`, {
-      })
+      const agent = createProxyAgent(`http://localhost:${cyPort}`)
 
       wss.on('connection', (c) => {
         return c.on('message', (msg) => {
@@ -160,7 +164,7 @@ describe('Web Sockets', () => {
 
     it('proxies http messages through http proxy', async () => {
       // force node into legit proxy mode like a browser
-      const agent = new HttpsProxyAgent(`http://localhost:${cyPort}`)
+      const agent = createProxyAgent(`http://localhost:${cyPort}`)
 
       server.remoteStates.set(`http://localhost:${wsPort}`)
 
@@ -187,7 +191,7 @@ describe('Web Sockets', () => {
 
     it('proxies https messages through http', async () => {
       // force node into legit proxy mode like a browser
-      const agent = new HttpsProxyAgent({
+      const agent = createProxyAgent({
         host: 'localhost',
         port: cyPort,
         rejectUnauthorized: false,
@@ -227,7 +231,7 @@ describe('Web Sockets', () => {
       evilDns.add('ws.foobar.com', '127.0.0.1')
 
       // force node into legit proxy mode like a browser
-      const agent = new HttpsProxyAgent({
+      const agent = createProxyAgent({
         host: 'localhost',
         port: cyPort,
         rejectUnauthorized: false,
@@ -266,6 +270,7 @@ describe('Web Sockets', () => {
         cyNamespace: cfg.namespace,
         cookieNamespace: cfg.socketIoCookie,
         screenshotsFolder: cfg.screenshotsFolder,
+        onServiceWorkerClientEvent: vi.fn(),
       })
 
       return server.startWebsockets(automation, cfg, {})
@@ -275,14 +280,16 @@ describe('Web Sockets', () => {
       describe('behind Cy proxy', () => {
         beforeEach(async () => {
           // force node into legit proxy mode like a browser
-          const agent = new HttpsProxyAgent(`http://localhost:${cyPort}`)
+          const agent = createProxyAgent(`http://localhost:${cyPort}`)
 
           if (beforeFn != null) {
             beforeFn()
           }
 
           wsClient = socketIo.client(wsUrl || cfg.proxyUrl, {
-            agent,
+            // Safe because engine.io-client hands `agent` to ws in Node. It types the
+            // option as string | boolean only so browser-only builds keep compiling.
+            agent: agent as unknown as boolean,
             path: cfg.socketIoRoute,
             transports: ['websocket'],
             rejectUnauthorized: false,
@@ -381,13 +388,14 @@ describe('Web Sockets', () => {
         cyNamespace: cfg.namespace,
         cookieNamespace: cfg.socketIoCookie,
         screenshotsFolder: cfg.screenshotsFolder,
+        onServiceWorkerClientEvent: vi.fn(),
       })
 
       return server.startWebsockets(automation, cfg, {})
     })
 
     const openGraphqlWs = (origin?: string): Promise<{ opened: boolean, statusCode?: number }> => {
-      const agent = new HttpsProxyAgent(`http://localhost:${cyPort}`)
+      const agent = createProxyAgent(`http://localhost:${cyPort}`)
       const headers: Record<string, string> = {}
 
       if (origin !== undefined) {
```

**File**: `packages/server/test/tsconfig.json` (modified, +0/-3)
```diff
@@ -6,9 +6,6 @@
     "**/__snapshots__/**",
     // TODO: fix the type errors in these files, removing each one from this
     // list once it passes. Every file not listed here is type-checked.
-    "integration/run.spec.ts",
-    "integration/server.spec.ts",
-    "integration/websockets.spec.ts",
     "unit/adapters/serve-internal-routes.spec.ts",
     "unit/automation/commands/remote_aut_script.spec.ts",
     "unit/automation/commands/remote_snapshot.spec.ts",
```

#### Recent Merged Pull Requests:
- **PR #35885** (2026-12-21): internal: document refusing confirms and removing cy.origin under the experimental driver (@chrisbreiding)
- **PR #35881** (2026-12-21): chore: fix type errors in cdp and bidi_automation specs (@jennifer-shehane)
- **PR #35880** (2026-12-21): chore: upgrade ESLint to 10.17.0 (@jennifer-shehane)
- **PR #35879** (2026-12-21): docs: point agent instructions to the code instead of copying its lists (@jennifer-shehane)
- **PR #35878** (2026-12-21): chore: give each remaining no-restricted-syntax disable a reason (@jennifer-shehane)
- **PR #35877** (2026-12-21): chore: add noTypeAssertionsConfig and ban type assertions in @packages/types (@jennifer-shehane)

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

## X. dispose the proxy runtime when a project’s server fails to open

**RULE**:
When implementing operations in `packages/server/lib/project-base.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cypress-io/cypress. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a2ef3858`: dispose the proxy runtime when a project’s server fails to open. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/server/lib/project-base.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    const server = this._server
    const [port, warning] = await server.open(cfg, {
    }).catch(async (err) => {
      // close() skips the server until it has opened, so a failed open (for
      // example a port already in use) would leak what open() had already
      // started, such as the proxy runtime and its PreRequests sweep timer.
      await server.close().catch((closeErr) => {
        debug('closing server after failed open failed: %s', closeErr?.stack || closeErr)
      })

      throw err
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    const [port, warning] = await this._server.open(cfg, {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a2ef3858` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
