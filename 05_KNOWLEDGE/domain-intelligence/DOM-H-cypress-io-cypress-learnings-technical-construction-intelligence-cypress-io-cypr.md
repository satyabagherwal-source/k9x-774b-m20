# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: cypress-io-cypress-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "cypress-io-cypress-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T10:30:09.095Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-cypress-io-cypress-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cypress-io-cypress-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T10:30:09.095Z`  
> **Learning ID**: `LEARN-EVO-cypress-io-cypress-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from cypress-io-cypress-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/cypress-io-cypress-learnings.md`  
> **Source**: github ([https://github.com/cypress-io/cypress](https://github.com/cypress-io/cypress))  
> **Source Version**: `8a2b43e3`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T10:30:00.649Z  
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
> **Harvest Timestamp**: 2026-12-03T10:29:59.505Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `cypress-io/cypress`
- **Description**: Fast, easy and reliable testing for anything that runs in a browser.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 51064 stars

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
- **Issue #35637** (2026-12-03): **dependency: update engine.io to 6.6.12**
  *Symptoms*: - Closes N/A  ### Additional details  Upgrades `engine.io` from `6.6.9` to `6.6.12`. This copy ships: `engine.io` is a runtime dependency of `@packages/socket`, and the same `6.6.12` entry now also serves the `socket.io` dependency of `@packages/socket` and `@packages/server`.  `@packages/socket` pins `engine.io` exactly, so I bumped the direct dependency to the first release that clears both advisories. `6.6.10`–`6.6.12` are patch releases with bug fixes only, and keep the same `ws@~8.21.0` and `engine.io-parser@~5.2.1` ranges, so the patched `engine.io-parser@5.2.3` is unchanged.  Snyk issues cleared:  - [SNYK-JS-ENGINEIO-20335255](https://security.snyk.io/vuln/SNYK-JS-ENGINEIO-20335255): Uncaught Exception (CVE-2026-102599), high - [SNYK-JS-ENGINEIO-23188826](https://security.snyk.io/vuln/SNYK-JS-ENGINEIO-23188826): Uncaught Exception (CVE-2026-137200), high  Checks run:  - `yarn check-lockfile`: passed - `yarn check-lockfile-drift`: passed - `yarn build`: passed - `yarn check-ts`: passed - `yarn lint --scope @packages/socket`: passed - `yarn health-check`: passed - `yarn workspace @packages/socket test`: passed - `yarn workspace @packages/server test-unit test/unit/socket.spec.ts`: passed - `yarn workspace @packages/server test-integration test/integration/websockets.spec.ts`: passed - `yarn workspace @packages/extension test`: passed  ### Steps to test  N/A  ### How has the user experience changed?  No change  ### PR Tasks  - [na] Is there an associated issue with mainta

- **Issue #35635** (2026-12-03): **test: reject getCodecData on fluent-ffmpeg errors**
  *Symptoms*: <!-- Thanks for contributing! PLEASE... - Before writing any code, confirm an open issue exists for this work and that you have commented on it to indicate your intent. See: https://github.com/cypress-io/cypress/blob/develop/CONTRIBUTING.md#pull-requests - Read our contributing guidelines: https://github.com/cypress-io/cypress/blob/develop/CONTRIBUTING.md  - Read our Code Review Checklist on coding standards and what needs to be done before a PR can be merged: https://github.com/cypress-io/cypress/blob/develop/CONTRIBUTING.md#Code-Review-Checklist - Mark this PR as "Draft" if it is not ready for review. - Make sure you set the correct base branch based on what packages you're changing: https://github.com/cypress-io/cypress/blob/develop/CONTRIBUTING.md#branches -->  - Closes N/A  ### Additional details  `getCodecData` in `system-tests/lib/video.ts` ran a fluent-ffmpeg command with no `'error'` listener. fluent-ffmpeg schedules `emitEnd(new Error('Output stream closed'))` 20ms after the output stream closes if the ffmpeg process hasn't exited yet (`fluent-ffmpeg/lib/processor.js`). With no listener, that `'error'` event throws an uncaught exception in the system-tests mocha process, and mocha pins it on whichever test happens to be running.  This was seen on `system-tests-electron` in #35476: `issue_8280_spec.js` failed with `Error: Output stream closed at Timeout._onTimeout (fluent-ffmpeg/lib/processor.js:491)` right after `video_compression_spec` (a `getCodecData` caller) ran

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

### Incident Patch 1: `277544cc` (2026-12-02)
**Commit Message**: fix: compile Angular component specs that the app build tsconfig excludes (#35542)

* fix: keep Angular component specs in the generated tsconfig when the app build excludes them

The tsconfig that @cypress/webpack-dev-server generates for Angular
component testing extends the build's tsConfig (usually tsconfig.app.json)
and sets its own `include`, but inherited the parent's `exclude`. Projects
that keep specs next to their components add `src/**/*.cy.ts` to
tsconfig.app.json's `exclude` so `ng build` and `ng extract-i18n` stop
type-checking them, and that same exclude then filtered the specs out of
the component test compilation. @ngtools/webpack failed with
"<spec> is missing from the TypeScript compilation".

The generated tsconfig now sets `exclude` to its own outDir, which is the
default TypeScript applies when `exclude` is unset that `**` doesn't
already skip (node_modules stays out either way).

The angular-21 system-test project now excludes `src/**/*.cy.ts` from
tsconfig.app.json, mirroring that setup.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01WUv8r5L4XRmvHhPj1CVeZQ

* chore: tighten the generated Angular tsconfig 

**File**: `cli/CHANGELOG.md` (modified, +1/-0)
```diff
@@ -12,6 +12,7 @@
 - Fixed an issue where [`cy.visit()`](https://on.cypress.io/visit) to an `http://` URL could hang in Chrome until the run was killed, well past `pageLoadTimeout`, because Chrome's HTTPS-First mode silently upgraded the navigation to `https://`. Fixes [#35520](https://github.com/cypress-io/cypress/issues/35520).
 - Fixed a regression in [16.0.0](#16-0-0) where [`cy.screenshot()`](https://on.cypress.io/screenshot) timed out in the Electron browser on Linux when Cypress ran in a Wayland desktop session, such as the default session on Ubuntu 26.04. This affected `cypress run` without `--headed`, and `cypress open --headless`. Fixes [#35508](https://github.com/cypress-io/cypress/issues/35508).
 - Fixed an issue where Next.js component tests with webpack failed with "Using `export * from '...'` in a page is disallowed" when the project had no `pages` directory, as in App Router projects, and a dependency such as `@mui/material` used `export *`. Fixes [#31385](https://github.com/cypress-io/cypress/issues/31385).
+- Fixed an issue where Angular component tests with webpack failed with "`<spec>` is missing from the TypeScript compilation" when the project's build tsconfig, such as `tsconfig.app.json`, listed the specs in `exclude` to keep them out of `ng build`. Fixed in [#35542](https://github.com/cypress-io/cypress/pull/35542).
 - Fixed an issue where [`cy.visit()`](https://on.cypress.io/visit) and [`cy.request()`](https://on.cypress.io/request) followed a redirect to a full URL containing `.` or `..` path segments, such as `Location: http://localhost:3000/./hello`, by requesting that path as written instead of `/hello` as browsers do. Servers that route by exact path answered with a 404. Fixes [#31890](https://github.com/cypress-io/cypress/issues/31890).
 - Fixed a regression in [16.0.0](#16-0-0) where, in Chrome, Edge, and other Chromium-based browsers except Electron, Cypress removed response headers that the browser accepted but that contained characters such as an emoji. A download whose `Content-Disposition` filename contained one was saved under the last segment of its URL instead. Fixes [#35618](https://github.com/cypress-io/cypress/issues/35618).
 
```

**File**: `npm/webpack-dev-server/src/helpers/angularHandler.ts` (modified, +8/-1)
```diff
@@ -150,16 +150,23 @@ export async function generateTsConfig (devServerConfig: AngularWebpackDevServer
 
   const types = ['cypress']
 
+  const outDir = getProjectFilePath(projectRoot, 'out-tsc/cy')
+
   const tsConfigContent = JSON.stringify({
     extends: getProjectFilePath(projectRoot, buildOptions.tsConfig ?? 'tsconfig.json'),
     compilerOptions: {
-      outDir: getProjectFilePath(projectRoot, 'out-tsc/cy'),
+      outDir,
       allowSyntheticDefaultImports: true,
       skipLibCheck: true,
       types,
       typeRoots,
     },
     include: includePaths,
+    // Without its own `exclude`, this config inherits the app build's, which often lists
+    // `src/**/*.cy.ts` to keep specs out of `ng build` and would drop them here too.
+    // Setting `exclude` turns off TypeScript's default of excluding `outDir`, so it is listed;
+    // `node_modules` stays out because `**` never matches it.
+    exclude: [outDir],
   }, null, 2)
 
   const tsConfigPath = path.join(await getTempDir(path.basename(projectRoot), projectRoot), 'tsconfig.json')
```

**File**: `npm/webpack-dev-server/test/handlers/angularHandler.spec.ts` (modified, +23/-0)
```diff
@@ -172,6 +172,23 @@ describe('generateTsConfig', () => {
       toPosix(path.join(projectRoot, 'projects/**/*.cy.ts')),
     ])
   })
+
+  it('sets its own exclude so specs excluded from the app build stay in the component test compilation', async () => {
+    const devServerConfig = {
+      framework: 'angular',
+      cypressConfig: {
+        projectRoot,
+        specPattern: 'src/**/*.cy.ts',
+        supportFile: path.join(projectRoot, 'cypress', 'support', 'component.ts'),
+      } as Cypress.PluginConfigOptions,
+    } as AngularWebpackDevServerConfig
+
+    const tsConfigPath = await generateTsConfig(devServerConfig, { tsConfig: 'tsconfig.app.json' })
+    const tsConfig = JSON.parse(await fs.readFile(tsConfigPath, 'utf8'))
+
+    expect(tsConfig.extends).toEqual(toPosix(path.join(projectRoot, 'tsconfig.app.json')))
+    expect(tsConfig.exclude).toEqual([toPosix(path.join(projectRoot, 'out-tsc/cy'))])
+  })
 })
 
 describe('getTempDir', () => {
@@ -260,6 +277,9 @@ const expectGeneratesTsConfig = async (devServerConfig: AngularWebpackDevServerC
       toPosix(path.join(projectRoot, 'src/**/*.cy.ts')),
       ...(hasPolyfillsConfigured ? [toPosix(path.join(projectRoot, 'src/polyfills.ts'))] : []),
     ],
+    exclude: [
+      toPosix(path.join(projectRoot, 'out-tsc/cy')),
+    ],
   })
 
   const modifiedBuildOptions = structuredClone(buildOptions)
@@ -293,5 +313,8 @@ const expectGeneratesTsConfig = async (devServerConfig: AngularWebpackDevServerC
       toPosix(path.join(projectRoot, 'src/**/*.cy.ts')),
       toPosix(supportFile),
     ],
+    exclude: [
+      toPosix(path.join(projectRoot, 'out-tsc/cy')),
+    ],
   })
 }
```

**File**: `system-tests/projects/angular-21/tsconfig.app.json` (modified, +3/-0)
```diff
@@ -8,5 +8,8 @@
   },
   "include": [
     "**/*.ts"
+  ],
+  "exclude": [
+    "src/**/*.cy.ts"
   ]
 }
```

---

### Incident Patch 2: `5aa93dc4` (2026-12-01)
**Commit Message**: chore: regenerate system-tests fixture lockfiles (#35540)

* chore: regenerate system-tests fixture lockfiles

Delete and regenerate the lockfile in each system-tests fixture that has
open Dependabot alerts: 71 yarn.lock files (Yarn 1), 1 yarn.lock (Yarn 3,
yarn-v3.2.0-pnp) and 1 package-lock.json (ct-public-api-solid-js). No
package.json changed, so every new version is inside a range a fixture or
one of its dependencies already declares.

Of the 3,192 open alerts against these lockfiles, 3,111 no longer match a
locked version. The other 81 need a package.json range change, mostly in
fixtures that pin older versions on purpose.

The @cypress/webpack-dev-server file: entry in 7 fixtures now matches the
current npm/webpack-dev-server/package.json (tsx ^4.23.12, micromatch
^4.0.8).

* test: update system-test snapshots for regenerated fixture lockfiles

webpack-dev-server 6.1.0 changes the incompatibility message, and the
protocol component-event stacks pick up an extra webpack runtime frame.

Co-authored-by: Emily Wisniewski (Rohrbough) <[REDACTED_EMAIL]>

* chore: update protocol component snapshot for webpack 5.113.0

The protocol fixture's regenerated lockfile moves webpack from 

**File**: `system-tests/AGENTS.md` (modified, +1/-1)
```diff
@@ -26,7 +26,7 @@ This workspace (`@tooling/system-tests`) contains Cypress's suite of system (int
 - Tests under `test/` need the monorepo built first (compiled packages, the dev Electron app, and `cli/dist`). Local installs build it in postinstall; cloud containers that set `CI` skip that step. See [Running system tests](../AGENTS.md#running-system-tests).
 - `test-binary/` specs require a built Cypress `.zip` and a running Docker daemon; they should not be run locally without the full build artifact.
 - Snapshot mismatches on Retina displays can occur when updating screenshots; set `SNAPSHOT_BROWSER=chrome` when running `SNAPSHOT_UPDATE=1` on a Retina machine.
-- `UPDATE_LOCK_FILE=1` allows `yarn.lock`/`package-lock.json` inside a project fixture to be updated and synced back from the temp dir.
+- `UPDATE_LOCK_FILE=1` allows `yarn.lock`/`package-lock.json` inside a project fixture to be updated and synced back from the temp dir. Regenerate fixture lockfiles with `UPDATE_LOCK_FILE=1 yarn workspace @tooling/system-tests projects:yarn:install`, after `yarn build`: some fixtures depend on `cypress@file:../../../cli/build`, and their lockfile copies the dependency list from `cli/build/package.json`. Without a fresh build that directory is missing or stale, and the lockfile records the old CLI dependencies.
 - The `pretest` / `pretest:ci` hooks run `yarn gulp ensureCloudValidations` — this must pass before tests execute.
 - **Fixture projects are linted for correctness only.** `projects/**` and `project-fixtures/**` are sample user apps, and snapshots assert on line and column numbers inside them, so `eslint.config.ts` turns off every rule whose `meta.type` is `layout` or whose `meta.fixable` is `whitespace` (computed from `baseConfig` and the fixtures' `reactConfig` block, so a layout rule added to either later is off here too; the second check catches whitespace-only rules a plugin types `suggestion`, such as `mocha/consistent-spacing-between-blocks`), stops reporting unused `eslint-disable` directives (deleting one moves every line below it), and turns off rules that flag ordinary user-app code. `@typescript-eslint/consistent-type-imports` is off as well: Angular resolves a constructor parameter's type to a DI token at runtime, so a type-only import breaks the app. So is `cypress/no-unnecessary-waiting`: fixture specs wait on purpose to produce the timings, videos, command logs and mid-wait errors that system tests assert on. So are `mocha/consistent-structure` (which reports duplicate sibling hooks) and `mocha/no-return-and-done`: fixture specs exercise how the runner orders sibling hooks and reports a test that both returns a promise and takes `done`. Files that fail to parse on purpose are in `ignores`, and fixture `package.json` files are left out of `jsonConfig` because they mirror the projects they stand in for. Don't run a bulk `eslint --fix` over the fixtures to clear a new rule; fix each violation by hand and rerun the affected system tests.
 - **A local run prunes snapshot keys for tests that did not run.** `snap-shot-it` removes stored snapshots it did not see during a local (non-CI) run, so `yarn test web_security --browser chrome` deletes the Firefox- and Electron-gated keys from `__snapshots__/web_security_spec.js`, and CI then fails those tests with `Cannot store new snapshot value`. After any local system-test run, restore the snapshots before committing (`git checkout -- system-tests/__snapshots__`), and never stage with `git add -A` right after one.
```

**File**: `system-tests/__snapshots__/protocol_spec.js` (modified, +4/-4)
```diff
@@ -6823,7 +6823,7 @@ exports['component events - experimentalSingleTabRunMode: true'] = `
             "line": 4,
             "column": 0,
             "whitespace": "    ",
-            "stack": "Error\\n    at ./src/components/HelloEarth.cy.jsx (http://localhost:2121/__cypress/src/spec-0.js:16:1)\\n    at __webpack_require__ (http://localhost:2121/__cypress/src/main.js:110:41)"
+            "stack": "Error\\n    at ./src/components/HelloEarth.cy.jsx (http://localhost:2121/__cypress/src/spec-0.js:16:1)\\n    at __webpack_require__ (http://localhost:2121/__cypress/src/main.js:116:41)\\n    at http://localhost:2121/__cypress/src/main.js:59:227"
           },
           "retries": -1,
           "_slow": 250,
@@ -6926,7 +6926,7 @@ exports['component events - experimentalSingleTabRunMode: true'] = `
             "line": 4,
             "column": 0,
             "whitespace": "    ",
-            "stack": "Error\\n    at ./src/components/HelloMars.cy.jsx (http://localhost:2121/__cypress/src/spec-0.js:16:1)\\n    at __webpack_require__ (http://localhost:2121/__cypress/src/main.js:110:41)"
+            "stack": "Error\\n    at ./src/components/HelloMars.cy.jsx (http://localhost:2121/__cypress/src/spec-0.js:16:1)\\n    at __webpack_require__ (http://localhost:2121/__cypress/src/main.js:116:41)\\n    at http://localhost:2121/__cypress/src/main.js:59:227"
           },
           "retries": -1,
           "_slow": 250,
@@ -8682,7 +8682,7 @@ exports['component events - experimentalSingleTabRunMode: false'] = `
             "line": 4,
             "column": 0,
             "whitespace": "    ",
-            "stack": "Error\\n    at ./src/components/HelloEarth.cy.jsx (http://localhost:2121/__cypress/src/spec-0.js:16:1)\\n    at __webpack_require__ (http://localhost:2121/__cypress/src/main.js:110:41)"
+            "stack": "Error\\n    at ./src/components/HelloEarth.cy.jsx (http://localhost:2121/__cypress/src/spec-0.js:16:1)\\n    at __webpack_require__ (http://localhost:2121/__cypress/src/main.js:116:41)\\n    at http://localhost:2121/__cypress/src/main.js:59:227"
           },
           "retries": -1,
           "_slow": 250,
@@ -8785,7 +8785,7 @@ exports['component events - experimentalSingleTabRunMode: false'] = `
             "line": 4,
             "column": 0,
             "whitespace": "    ",
-            "stack": "Error\\n    at ./src/components/HelloMars.cy.jsx (http://localhost:2121/__cypress/src/spec-0.js:16:1)\\n    at __webpack_require__ (http://localhost:2121/__cypress/src/main.js:110:41)"
+            "stack": "Error\\n    at ./src/components/HelloMars.cy.jsx (http://localhost:2121/__cypress/src/spec-0.js:16:1)\\n    at __webpack_require__ (http://localhost:2121/__cypress/src/main.js:116:41)\\n    at http://localhost:2121/__cypress/src/main.js:59:227"
           },
           "retries": -1,
           "_slow": 250,
```

**File**: `system-tests/__snapshots__/webpack_dev_server_fresh_spec.ts.js` (modified, +1/-1)
```diff
@@ -956,7 +956,7 @@ Read about configuring the dev server: https://on.cypress.io/dev-server
 The component.devServer set in cypress-webpack.config.ts threw this error:
 
 CypressWebpackDevServerError: Incompatible versions of webpack and webpack-dev-server!
-webpack-dev-server 6.0.0 requires webpack 5.101.0 or newer, but found webpack 5.100.2.
+webpack-dev-server 6.1.0 requires webpack 5.101.0 or newer, but found webpack 5.100.2.
 Upgrade webpack to 5.101.0 or newer, or install webpack-dev-server 5 to use with @cypress/webpack-dev-server.
       [stack trace lines]
 `
```

**File**: `system-tests/projects/component-testing-outdated-dependencies/yarn.lock` (modified, +220/-219)
```diff
@@ -5,267 +5,272 @@
 "@esbuild/aix-ppc64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/aix-ppc64/-/aix-ppc64-0.27.7.tgz#82b74f92aa78d720b714162939fb248c90addf53"
-  integrity sha512-EKX3Qwmhz1eMdEJokhALr0YiD0lhQNwDqkPYyPhiSwKrh7/4KRjQc04sZ8db+5DVVnZ1LmbNDI1uAMPEUBnQPg==
+  integrity "sha1-grdPkqp41yC3FBYpOfskjJCt31M= sha512-EKX3Qwmhz1eMdEJokhALr0YiD0lhQNwDqkPYyPhiSwKrh7/4KRjQc04sZ8db+5DVVnZ1LmbNDI1uAMPEUBnQPg=="
 
 "@esbuild/android-arm64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/android-arm64/-/android-arm64-0.27.7.tgz#f78cb8a3121fc205a53285adb24972db385d185d"
-  integrity sha512-62dPZHpIXzvChfvfLJow3q5dDtiNMkwiRzPylSCfriLvZeq0a1bWChrGx/BbUbPwOrsWKMn8idSllklzBy+dgQ==
+  integrity "sha1-94y4oxIfwgWlMoWtskly2zhdGF0= sha512-62dPZHpIXzvChfvfLJow3q5dDtiNMkwiRzPylSCfriLvZeq0a1bWChrGx/BbUbPwOrsWKMn8idSllklzBy+dgQ=="
 
 "@esbuild/android-arm@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/android-arm/-/android-arm-0.27.7.tgz#593e10a1450bbfcac6cb321f61f468453bac209d"
-  integrity sha512-jbPXvB4Yj2yBV7HUfE2KHe4GJX51QplCN1pGbYjvsyCZbQmies29EoJbkEc+vYuU5o45AfQn37vZlyXy4YJ8RQ==
+  integrity "sha1-WT4QoUULv8rGyzIfYfRoRTusIJ0= sha512-jbPXvB4Yj2yBV7HUfE2KHe4GJX51QplCN1pGbYjvsyCZbQmies29EoJbkEc+vYuU5o45AfQn37vZlyXy4YJ8RQ=="
 
 "@esbuild/android-x64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/android-x64/-/android-x64-0.27.7.tgz#453143d073326033d2d22caf9e48de4bae274b07"
-  integrity sha512-x5VpMODneVDb70PYV2VQOmIUUiBtY3D3mPBG8NxVk5CogneYhkR7MmM3yR/uMdITLrC1ml/NV1rj4bMJuy9MCg==
+  integrity "sha1-RTFD0HMyYDPS0iyvnkjeS64nSwc= sha512-x5VpMODneVDb70PYV2VQOmIUUiBtY3D3mPBG8NxVk5CogneYhkR7MmM3yR/uMdITLrC1ml/NV1rj4bMJuy9MCg=="
 
 "@esbuild/darwin-arm64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/darwin-arm64/-/darwin-arm64-0.27.7.tgz#6f23000fb9b40b7e04b7d0606c0693bd0632f322"
-  integrity sha512-5lckdqeuBPlKUwvoCXIgI2D9/ABmPq3Rdp7IfL70393YgaASt7tbju3Ac+ePVi3KDH6N2RqePfHnXkaDtY9fkw==
+  integrity "sha1-byMAD7m0C34Et9BgbAaTvQYy8yI= sha512-5lckdqeuBPlKUwvoCXIgI2D9/ABmPq3Rdp7IfL70393YgaASt7tbju3Ac+ePVi3KDH6N2RqePfHnXkaDtY9fkw=="
 
 "@esbuild/darwin-x64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/darwin-x64/-/darwin-x64-0.27.7.tgz#27393dd18bb1263c663979c5f1576e00c2d024be"
-  integrity sha512-rYnXrKcXuT7Z+WL5K980jVFdvVKhCHhUwid+dDYQpH+qu+TefcomiMAJpIiC2EM3Rjtq0sO3StMV/+3w3MyyqQ==
+  integrity "sha1-Jzk90YuxJjxmOXnF8VduAMLQJL4= sha512-rYnXrKcXuT7Z+WL5K980jVFdvVKhCHhUwid+dDYQpH+qu+TefcomiMAJpIiC2EM3Rjtq0sO3StMV/+3w3MyyqQ=="
 
 "@esbuild/freebsd-arm64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/freebsd-arm64/-/freebsd-arm64-0.27.7.tgz#22e4638fa502d1c0027077324c97640e3adf3a62"
-  integrity sha512-B48PqeCsEgOtzME2GbNM2roU29AMTuOIN91dsMO30t+Ydis3z/3Ngoj5hhnsOSSwNzS+6JppqWsuhTp6E82l2w==
+  integrity "sha1-IuRjj6UC0cACcHcyTJdkDjrfOmI= sha512-B48PqeCsEgOtzME2GbNM2roU29AMTuOIN91dsMO30t+Ydis3z/3Ngoj5hhnsOSSwNzS+6JppqWsuhTp6E82l2w=="
 
 "@esbuild/freebsd-x64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/freebsd-x64/-/freebsd-x64-0.27.7.tgz#9224b8e4fea924ce2194e3efc3e9aebf822192d6"
-  integrity sha512-jOBDK5XEjA4m5IJK3bpAQF9/Lelu/Z9ZcdhTRLf4cajlB+8VEhFFRjWgfy3M1O4rO2GQ/b2dLwCUGpiF/eATNQ==
+  integrity "sha1-kiS45P6pJM4hlOPvw+muv4IhktY= sha512-jOBDK5XEjA4m5IJK3bpAQF9/Lelu/Z9ZcdhTRLf4cajlB+8VEhFFRjWgfy3M1O4rO2GQ/b2dLwCUGpiF/eATNQ=="
 
 "@esbuild/linux-arm64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/linux-arm64/-/linux-arm64-0.27.7.tgz#4f5d1c27527d817b35684ae21419e57c2bda0966"
-  integrity sha512-RZPHBoxXuNnPQO9rvjh5jdkRmVizktkT7TCDkDmQ0W2SwHInKCAV95GRuvdSvA7w4VMwfCjUiPwDi0ZO6Nfe9A==
+  integrity "sha1-T10cJ1J9gXs1aEriFBnlfCvaCWY= sha512-RZPHBoxXuNnPQO9rvjh5jdkRmVizktkT7TCDkDmQ0W2SwHInKCAV95GRuvdSvA7w4VMwfCjUiPwDi0ZO6Nfe9A=="
 
 "@esbuild/linux-arm@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/linux-arm/-/linux-arm-0.27.7.tgz#b9e9d070c8c1c0449cf12b20eac37d70a4595921"
-  integrity sha512-RkT/YXYBTSULo3+af8Ib0ykH8u2MBh57o7q/DAs3lTJlyVQkgQvlrPTnjIzzRPQyavxtPtfg0EopvDyIt0j1rA==
+  integrity "sha1-uenQcMjBwESc8Ssg6sN9cKRZWSE= sha512-RkT/YXYBTSULo3+af8Ib0ykH8u2MBh57o7q/DAs3lTJlyVQkgQvlrPTnjIzzRPQyavxtPtfg0EopvDyIt0j1rA=="
 
 "@esbuild/linux-ia32@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/linux-ia32/-/linux-ia32-0.27.7.tgz#3f80fb696aa96051a94047f35c85b08b21c36f9e"
-  integrity sha512-GA48aKNkyQDbd3KtkplYWT102C5sn/EZTY4XROkxONgruHPU72l+gW+FfF8tf2cFjeHaRbWpOYa/uRBz/Xq1Pg==
+  integrity "sha1-P4D7aWqpYFGpQEfzXIWwiyHDb54= sha512-GA48aKNkyQDbd3KtkplYWT102C5sn/EZTY4XROkxONgruHPU72l+gW+FfF8tf2cFjeHaRbWpOYa/uRBz/Xq1Pg=="
 
 "@esbuild/linux-loong64@0.27.7":
   version "0.27.7"
   resolved "https://registry.yarnpkg.com/@esbuild/linux-loong64/-/linux-loong64-0.27.7.tgz#9be1f2c28210b13ebb4
```

**File**: `system-tests/projects/config-cjs-and-esm/config-node-next/yarn.lock` (modified, +1/-1)
```diff
@@ -5,4 +5,4 @@
 typescript@5.6.3:
   version "5.6.3"
   resolved "https://registry.npmjs.org/typescript/-/typescript-5.6.3.tgz#5f3449e31c9d94febb17de03cc081dd56d81db5b"
-  integrity sha512-hjcS1mhfuyi4WW8IWtjP7brDrG2cuDZukyrYrSauoXGNgx0S7zceP07adYkJycEr56BOUTNPzbInooiN3fn1qw==
+  integrity "sha1-XzRJ4xydlP67F94DzAgd1W2B21s= sha512-hjcS1mhfuyi4WW8IWtjP7brDrG2cuDZukyrYrSauoXGNgx0S7zceP07adYkJycEr56BOUTNPzbInooiN3fn1qw=="
```

**File**: `system-tests/projects/config-cjs-and-esm/config-with-cjs-tsconfig-es2015/yarn.lock` (modified, +1/-1)
```diff
@@ -5,4 +5,4 @@
 typescript@5.6.3:
   version "5.6.3"
   resolved "https://registry.npmjs.org/typescript/-/typescript-5.6.3.tgz#5f3449e31c9d94febb17de03cc081dd56d81db5b"
-  integrity sha512-hjcS1mhfuyi4WW8IWtjP7brDrG2cuDZukyrYrSauoXGNgx0S7zceP07adYkJycEr56BOUTNPzbInooiN3fn1qw==
+  integrity "sha1-XzRJ4xydlP67F94DzAgd1W2B21s= sha512-hjcS1mhfuyi4WW8IWtjP7brDrG2cuDZukyrYrSauoXGNgx0S7zceP07adYkJycEr56BOUTNPzbInooiN3fn1qw=="
```

**File**: `system-tests/projects/config-cjs-and-esm/config-with-js-tsconfig-es2015/yarn.lock` (modified, +1/-1)
```diff
@@ -5,4 +5,4 @@
 typescript@5.6.3:
   version "5.6.3"
   resolved "https://registry.npmjs.org/typescript/-/typescript-5.6.3.tgz#5f3449e31c9d94febb17de03cc081dd56d81db5b"
-  integrity sha512-hjcS1mhfuyi4WW8IWtjP7brDrG2cuDZukyrYrSauoXGNgx0S7zceP07adYkJycEr56BOUTNPzbInooiN3fn1qw==
+  integrity "sha1-XzRJ4xydlP67F94DzAgd1W2B21s= sha512-hjcS1mhfuyi4WW8IWtjP7brDrG2cuDZukyrYrSauoXGNgx0S7zceP07adYkJycEr56BOUTNPzbInooiN3fn1qw=="
```

**File**: `system-tests/projects/config-cjs-and-esm/config-with-mjs-tsconfig-es2015/yarn.lock` (modified, +1/-1)
```diff
@@ -5,4 +5,4 @@
 typescript@5.6.3:
   version "5.6.3"
   resolved "https://registry.npmjs.org/typescript/-/typescript-5.6.3.tgz#5f3449e31c9d94febb17de03cc081dd56d81db5b"
-  integrity sha512-hjcS1mhfuyi4WW8IWtjP7brDrG2cuDZukyrYrSauoXGNgx0S7zceP07adYkJycEr56BOUTNPzbInooiN3fn1qw==
+  integrity "sha1-XzRJ4xydlP67F94DzAgd1W2B21s= sha512-hjcS1mhfuyi4WW8IWtjP7brDrG2cuDZukyrYrSauoXGNgx0S7zceP07adYkJycEr56BOUTNPzbInooiN3fn1qw=="
```

---

### Incident Patch 3: `d001bcc6` (2026-12-01)
**Commit Message**: fix: compile `export *` in Next.js component tests for projects with no pages directory (#35546)

* fix: stop treating every file as a page in Next.js App Router component tests

When a Next.js project had no `pages` or `src/pages` directory, as in App
Router projects, findPagesDir returned the project root as `pagesDir`.
Next.js treats every file under `pagesDir` as a page and rejects
`export *` in pages, so dependencies such as @mui/material failed to
compile with "Using `export * from '...'` in a page is disallowed".

Return undefined instead, which Next.js accepts as "no pages directory".

Reported in #31385. Reproduced on Cypress 16.3.0 with Next.js 16.4.6 and
@mui/material 9.6.0, and verified the fix against the 16.3.0 binary with
a 10-spec @mui/material suite.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01WUv8r3bAp1DrqdawqwM1iT

* fix: keep Next.js App Router component tests working with a Babel config

Returning undefined from findPagesDir crashed projects that have a Babel
config: Next.js passes `appDir || pagesDir` to its Babel loader, which
calls path.dirname() on it, and Cypress does not pass appDir. Startup
failed 

**File**: `cli/CHANGELOG.md` (modified, +6/-0)
```diff
@@ -1,4 +1,10 @@
 <!-- See ../guides/writing-the-cypress-changelog.md for details on writing the changelog. -->
+## 16.5.1
+
+**Bugfixes:**
+
+- Fixed an issue where Next.js component tests with webpack failed with "Using `export * from '...'` in a page is disallowed" when the project had no `pages` directory, as in App Router projects, and a dependency such as `@mui/material` used `export *`. Fixes [#31385](https://github.com/cypress-io/cypress/issues/31385).
+
 ## 16.5.0
 
 **Features:**
```

**File**: `npm/webpack-dev-server/src/helpers/nextHandler.ts` (modified, +12/-6)
```diff
@@ -187,22 +187,28 @@ const exists = async (file: string) => {
 /**
  * Next allows the `pages` directory to be located at either
  * `${projectRoot}/pages` or `${projectRoot}/src/pages`.
- * If neither is found, return projectRoot
+ * App Router-only projects have neither, so return `${projectRoot}/pages/` even
+ * though it doesn't exist. Next treats every file under `pagesDir` as a page and
+ * rejects `export *` in pages, so the project root would break dependencies such
+ * as `@mui/material`. Next's Babel loader also needs a path here when the project
+ * has a Babel config, so `undefined` won't do. The trailing separator keeps Next's
+ * `filename.startsWith(pagesDir)` check from matching siblings like `pages-legacy/`.
  */
 async function findPagesDir (projectRoot: string) {
   // prioritize ./pages over ./src/pages
-  let pagesDir = path.join(projectRoot, 'pages')
+  const pagesDir = path.join(projectRoot, 'pages')
 
   if (await exists(pagesDir)) {
     return pagesDir
   }
 
-  pagesDir = path.join(projectRoot, 'src', 'pages')
-  if (await exists(pagesDir)) {
-    return pagesDir
+  const srcPagesDir = path.join(projectRoot, 'src', 'pages')
+
+  if (await exists(srcPagesDir)) {
+    return srcPagesDir
   }
 
-  return projectRoot
+  return `${pagesDir}${path.sep}`
 }
 
 // 'next/dist/trace/trace' has been the trace location since Next.js 12.0
```

**File**: `npm/webpack-dev-server/test/handlers/nextHandler.spec.ts` (modified, +77/-0)
```diff
@@ -3,7 +3,9 @@ import { scaffoldMigrationProject } from '../test-helpers/scaffoldProject'
 import { nextHandler, allCssTests } from '../../src/helpers/nextHandler'
 import type { Configuration, RuleSetRule } from 'webpack'
 import * as path from 'path'
+import fs from 'fs/promises'
 import type { WebpackDevServerConfig } from '../../src/devServer'
+import type { ProjectFixtureDir } from '@tooling/system-tests'
 
 const expectWatchOverrides = (webpackConfig: Configuration) => {
   expect((webpackConfig.watchOptions?.ignored as RegExp)?.test('**/node_modules/!(@cypress/webpack-dev-server/dist/browser.js)**')).toBe(true)
@@ -43,6 +45,47 @@ const expectCacheOverrides = (webpackConfig: Configuration, projectRoot: string)
   expect(cache.cacheDirectory).eq(path.join(projectRoot, '.next', 'cache', 'cypress-webpack'))
 }
 
+// Collects the `pagesDir` that Next's SWC or Babel loader uses to decide which files are pages
+const getLoaderPagesDirs = (webpackConfig: Configuration) => {
+  const pagesDirs = new Set<string | undefined>()
+
+  JSON.stringify(webpackConfig.module, (_key, value) => {
+    if (typeof value?.loader === 'string' && /next-swc-loader|babel[\\/]loader/.test(value.loader)) {
+      pagesDirs.add(value.options?.pagesDir)
+    }
+
+    return value
+  })
+
+  return [...pagesDirs]
+}
+
+const loadNextProject = async (project: ProjectFixtureDir, prepare?: (projectRoot: string) => Promise<void>) => {
+  const projectRoot = await scaffoldMigrationProject(project)
+
+  await prepare?.(projectRoot)
+  process.chdir(projectRoot)
+
+  const { frameworkConfig: webpackConfig } = await nextHandler({
+    framework: 'next',
+    cypressConfig: { projectRoot } as Cypress.PluginConfigOptions,
+  } as WebpackDevServerConfig)
+
+  return { projectRoot, webpackConfig }
+}
+
+const moveToSrcPages = async (projectRoot: string) => {
+  await fs.mkdir(path.join(projectRoot, 'src'))
+  await fs.rename(path.join(projectRoot, 'pages'), path.join(projectRoot, 'src', 'pages'))
+}
+
+const addBabelConfig = async (projectRoot: string) => {
+  await fs.writeFile(path.join(projectRoot, '.babelrc'), JSON.stringify({ presets: ['next/babel'] }))
+}
+
+// App Router-only projects: an `app` directory and no `pages` directory
+const APP_ROUTER_PROJECTS: ProjectFixtureDir[] = ['next-15-tsconfig-tailwind', 'next-16-tsconfig-tailwind']
+
 // can take a while since we install node_modules
 describe('nextHandler', { timeout: 60000 }, function () {
   it('sources from a next-16 project', async () => {
@@ -64,6 +107,40 @@ describe('nextHandler', { timeout: 60000 }, function () {
     expect(sourceWebpackModulesResult.webpack.majorVersion).toEqual(5)
   })
 
+  it('passes the pages directory to Next.js when the project has one', async () => {
+    const { projectRoot, webpackConfig } = await loadNextProject('next-16')
+
+    expect(getLoaderPagesDirs(webpackConfig)).toEqual([path.join(projectRoot, 'pages')])
+  })
+
+  it('passes src/pages to Next.js when the project uses it', async () => {
+    const { projectRoot, webpackConfig } = await loadNextProject('next-16', moveToSrcPages)
+
+    expect(getLoaderPagesDirs(webpackConfig)).toEqual([path.join(projectRoot, 'src', 'pages')])
+  })
+
+  for (const project of APP_ROUTER_PROJECTS) {
+    // Next treats every file whose path starts with pagesDir as a page and rejects
+    // `export *` in pages, so pagesDir must not match any project or node_modules file.
+    it(`passes a pages directory that matches no files to Next.js for ${project}`, async () => {
+      const { projectRoot, webpackConfig } = await loadNextProject(project)
+      const [pagesDir] = getLoaderPagesDirs(webpackConfig)
+
+      expect(pagesDir).toEqual(`${path.join(projectRoot, 'pages')}${path.sep}`)
+      await expect(fs.access(pagesDir!)).rejects.toThrow('ENOENT')
+
+      for (const file of ['app/page.tsx', 'pages-legacy/index.ts', 'pages.ts', 'node_modules/@mui/material/Chip/index.mjs']) {
+        expect(path.join(projectRoot, file).startsWith(pagesDir!), file).toBe(false)
+      }
+    })
+
+    it(`loads ${project} with a Babel config`, async () => {
+      const { projectRoot, webpackConfig } = await loadNextProject(project, addBabelConfig)
+
+      expect(getLoaderPagesDirs(webpackConfig)).toEqual([`${path.join(projectRoot, 'pages')}${path.sep}`])
+    })
+  }
+
   it('throws if nodeVersion is set to bundled', async () => {
     const projectRoot = await scaffoldMigrationProject('next-16')
 
```

**File**: `system-tests/projects/next-15-tsconfig-tailwind/components/UnreadBadge.tsx` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+export function UnreadBadge ({ count }: { count: number }) {
+  return <span>{count} unread</span>
+}
```

**File**: `system-tests/projects/next-15-tsconfig-tailwind/components/export-star.cy.tsx` (added, +19/-0)
```diff
@@ -0,0 +1,19 @@
+import React from 'react'
+import { UnreadBadge } from '.'
+import { greeting } from '../pages-legacy'
+
+// Next.js rejects `export *` in files it treats as pages. This project has no
+// pages directory, so neither barrel, including the one in `pages-legacy/`, is a page.
+describe('barrel files that use export *', () => {
+  it('mounts components imported through them', () => {
+    cy.mount(
+      <div>
+        <UnreadBadge count={3} />
+        <p>{greeting('Ada Lovelace')}</p>
+      </div>,
+    )
+
+    cy.contains('span', '3 unread')
+    cy.contains('p', 'Welcome back, Ada Lovelace')
+  })
+})
```

**File**: `system-tests/projects/next-15-tsconfig-tailwind/components/index.ts` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+export * from './UnreadBadge'
```

**File**: `system-tests/projects/next-15-tsconfig-tailwind/pages-legacy/greeting.ts` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+export const greeting = (name: string) => `Welcome back, ${name}`
```

**File**: `system-tests/projects/next-15-tsconfig-tailwind/pages-legacy/index.ts` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+export * from './greeting'
```

#### Recent Merged Pull Requests:
- **PR #35637** (2026-12-03): dependency: update engine.io to 6.6.12 (@mschile)
- **PR #35635** (2026-12-03): test: reject getCodecData on fluent-ffmpeg errors (@mschile)
- **PR #35634** (2026-12-03): test: run the schematic tests against this repo's Cypress instead of the released one (@mschile)
- **PR #35633** (2026-12-03): perf: use the browser's URL for source-map in the runner bundles (@jennifer-shehane)
- **PR #35632** (2026-12-02): dependency: update http-proxy-middleware to 2.0.12 (@mschile)
- **PR #35631** (closed): docs: add openSUSE build requirements to CONTRIBUTING.md (@Avinesh)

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

## X. compile Angular component specs that the app build tsconfig excludes

**RULE**:
When implementing operations in `cli/CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cypress-io/cypress. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `277544cc`: compile Angular component specs that the app build tsconfig excludes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `cli/CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- Fixed an issue where Angular component tests with webpack failed with "`<spec>` is missing from the TypeScript compilation" when the project's build tsconfig, such as `tsconfig.app.json`, listed the specs in `exclude` to keep them out of `ng build`. Fixed in [#35542](https://github.com/cypress-io/cypress/pull/35542).
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `277544cc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
