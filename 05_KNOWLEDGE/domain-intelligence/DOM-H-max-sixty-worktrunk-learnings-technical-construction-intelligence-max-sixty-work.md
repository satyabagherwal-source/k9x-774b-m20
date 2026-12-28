# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: max-sixty-worktrunk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T15:05:50.076Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T15:05:50.076Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from max-sixty-worktrunk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/max-sixty-worktrunk-learnings.md`  
> **Source**: github ([https://github.com/max-sixty/worktrunk](https://github.com/max-sixty/worktrunk))  
> **Source Version**: `68e0e4af`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T15:05:30.465Z  
> **Learning ID**: `learn-github-max-sixty-worktrunk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): max-sixty/worktrunk

> **Canonical Artifact**: `07_PROJECT_LEARNING/max-sixty-worktrunk-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/max-sixty/worktrunk](https://github.com/max-sixty/worktrunk))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T15:05:30.337Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `max-sixty/worktrunk`
- **Description**: Worktrunk is a CLI for Git worktree management, designed for parallel AI agent workflows
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 13173 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `dev/omp-hook.ts`
```
// Worktrunk activity tracking hook for oh-my-pi (`omp`).
//
// Tracks agent activity per branch, showing status markers in `wt list`:
//   🤖 — agent is working
//   💬 — agent is waiting for input
//
// Installed globally via: wt config plugins omp install
//
// oh-my-pi loads user hooks from `hooks/pre/*.ts` and exposes `HookAPI`.
// earendil-works Pi is a different agent with a different loader and API —
// see `dev/pi-extension.ts` and `wt config plugins pi install`.

import { lstatSync } from "node:fs";
import { delimiter, join } from "node:path";

import type { HookAPI } from "@oh-my-pi/pi-coding-agent/extensibility/hooks";

// The worktrunk binary, chosen as `plugins/worktrunk/hooks/wt.sh` chooses it.
// On Windows, `wt` is usually Windows Terminal's app-execution alias, which
// accepts any arguments, exits 0, and reports the unknown program in a popup
// window. So prefer `git-wt.exe` there, and never run a `wt` from WindowsApps.
// `lstat` rather than `exists`: the alias is a reparse point, and it has to be
// seen for the lookup to stop where Windows' own PATH search would.
// `undefined` means no worktrunk binary was found.
function worktrunkBin(): string | undefined {
  if (process.env.WORKTRUNK_BIN) return process.env.WORKTRUNK_BIN;
  if (process.platform !== "win32") return "wt";
  const dirs = (process.env.PATH ?? "").split(delimiter).filter(Boolean);
  const find = (name: string) =>
    dirs
      .map((dir) => join(dir, name))
      .find((path) => {
        try {
          lstatSync(path);
          return true;
        } catch {
          return false;
        }
      });
  if (find("git-wt.exe")) return "git-wt.exe";
  const wt = find("wt.exe");
  return wt && !/[\\/]WindowsApps[\\/]/i.test(wt) ? "wt" : undefined;
}

export default function worktrunkActivity(pi: HookAPI): void {
  const run = async (
    ctx: { cwd: string },
    args: ["set", string] | ["clear"],
  ): Promise<void> => {
    const bin = worktrunkBin();
    if (!bin) return;
    try {
      await pi.exec(bin, ["config", "state", "marker", ...args], {
        cwd: ctx.cwd,
      });
    } catch {
      // Activity tracking must never interrupt the host Pi session.
    }
  };

  pi.on("agent_start", async (_event, ctx) => {
    await run(ctx, ["set", "🤖"]);
  });

  pi.on("agent_end", async (_event, ctx) => {
    await run(ctx, ["set", "💬"]);
  });

  pi.on("session_shutdown", async (_event, ctx) => {
    await run(ctx, ["clear"]);
  });
}

```

### Core Architecture Module: `plugins/worktrunk/hooks/patch.ts`
```
import type { FileDiff } from '../types'

/**
 * Splits a `git diff` patch into its files, keeping each file's hunks as the
 * source a `Code` element draws under `format: 'diff'`.
 *
 * Reads the headers git writes with `--no-color --no-ext-diff`, the `a/` and
 * `b/` prefixes and `core.quotePath=false`: `diff --git a/<old> b/<new>`, then
 * `new file`, `deleted file`, `rename to`, `Binary files` or `---`/`+++`
 * lines, then hunks. Git ends a `---`/`+++` name holding a space with a tab,
 * and still C-quotes one holding a tab, newline, quote or backslash.
 */
export function parsePatch(patch: string): FileDiff[] {
  const files: FileDiff[] = []
  for (const chunk of patch.split(/^(?=diff --git )/m)) {
    if (!chunk.startsWith('diff --git ')) {
      continue
    }
    const lines = chunk.split('\n')
    const first = lines[0] ?? ''
    const hunkAt = lines.findIndex(line => line.startsWith('@@'))
    const header = hunkAt === -1 ? lines : lines.slice(0, hunkAt)
    const body = hunkAt === -1 ? [] : lines.slice(hunkAt)
    const named = (prefix: string) => {
      const rest = header.find(line => line.startsWith(prefix))?.slice(prefix.length)
      return rest === undefined ? undefined : unquote(rest)
    }
    // A `---` or `+++` name without its side's prefix; `/dev/null` has none.
    const side = (prefix: string, at: string) => {
      const name = named(prefix)
      return name?.startsWith(at) === true ? name.slice(at.length) : undefined
    }
    const has = (prefix: string) => header.some(line => line.startsWith(prefix))

    // `+++ b/<path>` names the file after the change; a deletion has
    // `+++ /dev/null` and names it on `---`. A file with no hunks (binary,
    // mode-only, pure rename) names it only on `diff --git`.
    const quoted = / ("(?:[^"\\]|\\.)*")$/.exec(first)?.[1]
    const path =
      named('rename to ') ??
      side('+++ ', 'b/') ??
      side('--- ', 'a/') ??
      (quoted === undefined
        ? first.replace(/^diff --git a\/.* b\//, '')
        : unquote(quoted).replace(/^b\//, ''))

    let added = 0
    let deleted = 0
    for (const line of body) {
      if (line.startsWith('+')) {
        added += 1
      } else if (line.startsWith('-')) {
        deleted += 1
      }
    }

    const status: FileDiff['status'] = has('Binary files ')
      ? 'binary'
      : has('new file mode')
        ? 'added'
        : has('deleted file mode')
          ? 'deleted'
          : has('rename to ')
            ? 'renamed'
            : 'modified'

    const from = named('rename from ')
    const modes = [named('old mode '), named('new mode ')]
    const notes = [
      from === undefined ? null : `from ${from}`,
      modes[0] === undefined ? null : `mode ${modes[0]} → ${modes[1]}`,
    ].filter(note => note !== null)

    files.push({
      path: printable(path),
      status,
      added,
      deleted,
      note: notes.length === 0 ? null : printable(notes.join(', ')),
      hunks: printable(body.join('\n').replace(/\n+$/, '')),
    })
  }
  return files
}

const ESCAPES: Record<string, string> = {
  a: String.fromCharCode(7),
  b: '\b',
  f: '\f',
  n: '\n',
  r: '\r',
  t: '\t',
  v: '\v',
}

/**
 * A name as git wrote it on a header line: C-quoted and escaped, or bare and
 * ended with a tab when it holds a space.
 */
function unquote(name: string): string {
  if (!name.startsWith('"')) {
    return name.replace(/\t$/, '')
  }
  return name
    .slice(1, name.lastIndexOf('"'))
    .replace(/\\([0-7]{3}|.)/g, (_, code: string) =>
      code.length === 3 ? String.fromCharCode(Number.parseInt(code, 8)) : (ESCAPES[code] ?? code),
    )
}

/**
 * Replaces the control characters a drawn text refuses (all but tab and
 * newline: a CRLF file's `\r`, an escape sequence in a fixture) with U+FFFD.
 */
export function printable(text: string): string {
  return text.replace(/[\u0000-\u0008\u000b-\u001f\u007f-\u009f]/g, '�')
}

```

### Core Architecture Module: `plugins/worktrunk/hooks/register.tsx`
```
import { atom, read, update } from 'claude-code'
import type { EngineInterface, Register, Timer } from 'claude-code'

import type { DiffView, FileDiff, Row, Touched } from '../types'
import { parsePatch, printable } from './patch'

/**
 * `/wt-diff`: a pane showing `wt step diff` for each worktree this session
 * worked in. Claude Code only; it is the plugin's one hooks module.
 *
 * Until the pane opens, the hooks only note directories: the session's own,
 * each directory Edit, Write or NotebookEdit wrote a file in, and each one a
 * Bash call ran in or changed a file in, subagents' calls included. Nothing
 * runs git or `wt`, and nothing is drawn. A hook reads `$.session.cwd()` as its
 * own loop's directory, so the session's directory, which the pane marks `@`,
 * is read only in hooks of the main loop: at the session's start, after each
 * of its turns and of its tool calls that were not read-only, and on a press.
 *
 * While the pane is open, each refresh resolves the noted directories to
 * worktrees with `git rev-parse`, cached per directory, and Worktrunk computes
 * everything shown: `wt list --format=json` the rows, one call per repository,
 * and `wt step diff` the selected worktree's files. It refreshes when the pane
 * opens, when a worktree is selected, after tool calls that were not
 * read-only (once a burst of them goes quiet) and at the end of each turn.
 */

const PANE = 'wt-diff'
// Characters of hunks drawn at once; a drawing draws its first 100,000.
const BUDGET = 80_000
// `wt list` JSON in the envelope this module reads, whatever schema the
// person's config picks.
const LIST_JSON = ['--config-set', 'list.json-schema=2', 'list', '--format=json']
// `git -c core.quotePath=false`, through git's environment spelling of `-c`.
const QUOTE_PATH_OFF = {
  GIT_CONFIG_COUNT: '1',
  GIT_CONFIG_KEY_0: 'core.quotePath',
  GIT_CONFIG_VALUE_0: 'false',
}

const seen = atom({ plugin: 'worktrunk', key: 'seen' } as const, [], {
  shape: 'seen-1',
})
const here = atom({ plugin: 'worktrunk', key: 'here' } as const, null)
const touched = atom({ plugin: 'worktrunk', key: 'touched' } as const, [], {
  shape: 'touched-1',
})
const rows = atom({ plugin: 'worktrunk', key: 'rows' } as const, [], {
  shape: 'rows-1',
})
const current = atom({ plugin: 'worktrunk', key: 'current' } as const, null)
const selected = atom({ plugin: 'worktrunk', key: 'selected' } as const, null)
const diffs = atom({ plugin: 'worktrunk', key: 'diffs' } as const, {}, {
  shape: 'diffs-1',
})
// -1 while the pane shows its top, so the first `j` reaches the first file.
const cursor = atom({ plugin: 'worktrunk', key: 'cursor' } as const, -1)

type Located = { root: string; commonDir: string }

// Per load: a reload asks git again and drops a pending refresh.
const located = new Map<string, Located | null>()
let refreshTimer: Timer | undefined
let refreshing: Promise<void> = Promise.resolve()

export const register: Register = on => {
  on('session.start', async ($, e, next) => {
    await $.command.register({
      name: 'wt-diff',
      description: 'Show `wt step diff` for the worktrees this session worked in',
      argumentHint: '[branch]',
      immediate: true,
    })
    const started = await next(e)
    await note($, [await noteHere($)])
    return started
  })

  on('command.run', { command: 'wt-diff' }, async ($, e) => {
    const branch = e.args.trim()
    const cwd = await $.session.cwd()
    // Bare on an open pane, it gives the pane the keys and keeps what it shows.
    const shown = branch === '' && (await isPaneOpen($)) ? await read($, selected) : null
    const root =
      shown ??
      (branch === ''
        ? ((await locate($, cwd))?.root ?? null)
        : await worktreeOf($, cwd, branch))
    if (root === null) {
      return {
        text:
          branch === ''
            ? `wt-diff: ${cwd} is in no git worktree`
            : `wt-diff: no worktree for branch ${branch}`,
      }
    }
    await note($, [await noteHere($), root])
    if (shown === null) {
      await select($, root)
    }
    const opened = await $.ui.open({ id: PANE, title: 'wt step diff', focus: true })
    await refresh($)
    return opened.isPlaced ? {} : { text: 'wt-diff: the pane is open but not shown here.' }
  })

  // It judges nothing: where it fails, the call goes on as it ran.
  on('tool.call', async ($, e, next) => {
    const ran = await next(e)
    // A call the tool ran read-only changed no file and no directory.
    if (ran.deny !== undefined || ran.isReadOnly === true) {
      return ran
    }
    const dirs: string[] = []
    if (e.tool === 'Edit' || e.tool === 'Write') {
      dirs.push(parentOf(e.file_path))
    } else if (e.tool === 'NotebookEdit') {
      dirs.push(parentOf(e.notebook_path))
    } else if (e.tool === 'Bash') {
      // Where the command ran: a subagent's own directory, in its calls.
      dirs.push(await $.session.cwd(), ...changedFiles(ran.result).map(parentOf))
    }
    if (e.agentId === undefined) {
      dirs.push(await noteHere($))
    }
    await note($, dirs)
    // What the call changed shows once a burst of calls goes quiet.
    if (await isPaneOpen($)) {
      refreshTimer?.cancel()
      refreshTimer = $.clock.after(400, () => {
        void refresh($)
      })
    }
    return ran
  })

  on('turn.complete', async ($, e, next) => {
    const done = await next(e)
    if (e.agentId === undefined) {
      await note($, [await noteHere($)])
      void refresh($)
    }
    return done
  })

  on('ui.render', { component: 'Pane', requestId: PANE }, async ($, e) => {
    const { Box, Button, Code, Text } = $.ui.resolve(e)
    const [list, known, own, root, all, at] = await Promise.all([
      read($, touched),
      read($, rows),
      read($, current),
      read($, selected),
      read($, diffs),
      read($, cursor),
    ])

    // The session's own worktree first, then the most recently worked in.
    const ordered = [...list].sort(
      (a, b) =>
        Number(b.root === own) - Number(a.root === own) || b.lastAt - a.lastAt,
    )
    const rowOf = (one: string) => known.find(row => row.root === one)
    const view = root === null ? undefined : all[root]
    const row = root === null ? undefined : rowOf(root)
    const files = view?.files ?? []
    // At the top, the first file is the one shown first.
    const drawn = drawnFiles(files, Math.max(at, 0))

    return (
      <Box flexDirection="column">
        <Text bold>Worktrees this session worked in</Text>
        {ordered.length === 0 && <Text dimColor>None yet.</Text>}
        {ordered.map((one, index) => {
          const info = rowOf(one.root)
          return (
            <Button
              key={`wt:${one.root}`}
              plain
              hotkey={index < 9 ? String(index + 1) : undefined}
              onPress={() => pick($, one.root)}
            >
              {one.root === root ? '▸ ' : '  '}
              {info?.branch ?? baseName(one.root)}
              {one.root === own ? ' @' : ''}{' '}
              <Text dimColor>{info === undefined ? '' : summary(info)}</Text>
            </Button>
          )
        })}
        <Text dimColor>{'─'.repeat(Math.max(10, e.props.bodyColumns))}</Text>
        {root === null ? (
          <Text dimColor>Select a worktree.</Text>
        ) : (
          <Box flexDirection="column">
            <Text>
              <Text bold>{row?.branch ?? baseName(root)}</Text>
              <Text dimColor>
                {' '}
                vs {row?.target ?? 'default branch'} · {files.length} files ·{' '}
              </Text>
              <Text color="diffAdded">+{sum(files, 'added')}</Text>{' '}
              <Text color="diffRemoved">-{sum(files, 'deleted')}</Text>
            </Text>
            <Box flexDirection="row" gap={2}>
              <Button key="refresh" plain hotkey="r" label="refresh" onPress={() => reload($)} />
              {/* j and k as in Claude Code's diff dialog; the `action` also
                  presses each from the prompt by the person's chord for the
                  diff panel's file list (ctrl+↓ and ctrl+↑ by default). */}
              <Button
                key="next"
                plain
                hotkey="j"
                action="app:diffFileListDown"
                label="next file"
                onPress={() => move($, 1)}
              />
              <Button
                key="prev"
                plain
                hotkey="k"
                action="app:diffFileListUp"
                label="previous"
                onPress={() => move($, -1)}
              />
              {/* The keys above reach the pane only while it holds the keyboard. */}
              <Text dimColor>
                {e.props.isFocused ? '↑↓ scroll · esc: prompt' : 'ctrl+x tab: focus'}
              </Text>
            </Box>
            {view === undefined && <Text dimColor>Loading…</Text>}
            {view?.isTruncated === true && (
              <Text color="warning">
                The diff passed 4 MiB; the files after these are not shown.
              </Text>
            )}
            {view !== undefined && view.error !== null && (
              <Text color="error">{view.error}</Text>
            )}
            {view !== undefined && view.error === null && files.length === 0 && (
              <Text dimColor>No changes since the merge base.</Text>
            )}
            {files.map((file, index) => (
              <Button
                key={`file:${file.path}`}
                plain
                dimColor={index !== at}
                onPress={() => jump($, index, file.path)}
              >
                {glyph(file)} {file.path}{' '}
                <Text color="diffAdded">+{file.added}</Text>{' '}
                <Text color="diffRemoved">-{file.deleted}</Text>
              </Button>
            ))}
            {files.map((file, index) => (
              <Box key={`box:${file.path}`} flexDirection="column" marginTop={1}>
            
```

### Core Architecture Module: `src/cli/hook.rs`
```
//! `wt hook` CLI surface.
//!
//! Hook invocations share a single `#[command(external_subcommand)]` catch-all
//! ([`HookCommand::Run`]) that captures everything after `wt hook <type>` as
//! raw argv — including the `--` literal-forward separator, which clap eats
//! in a trailing_var_arg positional but preserves in external_subcommand.
//! [`HookOptions::parse`] walks the argv with the same smart-routing rule as
//! `AliasOptions::parse`: `--KEY=VALUE` binds `{{ KEY }}` when any hook
//! template references it; otherwise the token forwards to `{{ args }}`.
//!
//! The collapse mirrors the alias pattern. Completion for hook type names
//! and help-rendering of `wt hook --help` / `wt hook <type> --help` both go
//! through `completion::inject_hook_subcommands`, which grafts stub
//! subcommands onto an augmented `Command` tree used only for those two
//! surfaces — the real parser still dispatches through `HookCommand::Run`.
//!
//! # External interface: hooks vs. aliases
//!
//! Both surfaces share the core smart-routing rule (`--KEY=VALUE` binds if
//! referenced, else forwards to `{{ args }}`), post-`--` literal forwarding,
//! hyphen-to-underscore key canonicalization, and the `ShellArgs` rendering
//! of `{{ args }}`. Where they diverge:
//!
//! | Axis | Hooks | Aliases |
//! |------|-------|---------|
//! | Invocation | `wt hook <type> [args...]` — nested external_subcommand under the `hook` built-in | `wt <name> [args...]` — top-level external_subcommand (`Cli::Custom`) |
//! | Bare positionals | **Filter names** (`wt hook pre-merge test build` runs only `test` and `build`) | Forwarded to `{{ args }}` |
//! | Reach `{{ args }}` from positionals | Must use `--` (`wt hook pre-merge -- extra`) | Any bare positional lands there |
//! | Approval skip flag | Post-subcommand `--yes` / `-y` recognized by [`HookOptions::parse`] | Only the global form (`wt -y <alias>`); post-alias `--yes` falls through to `{{ args }}` |
//! | Source discrimination | `user:` / `project:` / `user:name` / `project:name` filter syntax | Aliases run user first, then project; no filter syntax |
//! | Force-bind escape | `--var KEY=VALUE` (deprecated; emits warning; still binds unconditionally) | No equivalent — smart routing is the only path |
//! | Name validation | [`parse_hook_type`] validates the hook type with a did-you-mean hint | No validation — unknown alias falls through to `wt-<name>` PATH binary lookup |
//! | `--help` | Clap-rendered via injected stubs (both `wt hook --help` and `wt hook <type> --help`) | Aliases that reference `args` or `help` parse help flags like other arguments. Other aliases show inspection guidance. |
//! | Inspection | `wt hook show [type] [--expanded]` | `wt config alias show <name>` / `dry-run <name>` |
//! | Trust / approval | User hooks trusted; project hooks require approval per-hook-type | User aliases trusted; project aliases require approval per-alias |
//! | Hook-specific flags | `--dry-run`, `--foreground`, `--var` parsed by [`HookOptions::parse`] | None — aliases have no CLI-level knobs beyond smart routing |
//! | Template-context extras | `hook_type`, `hook_name`, per-type operation vars (`base`, `target`, `pr_number`, …) | `args` only, on top of the shared base vars |

use std::ffi::OsString;

use anyhow::{Context, bail};
use clap::Subcommand;
use clap::builder::PossibleValuesParser;
use worktrunk::HookType;

use super::config::ApprovalsCommand;

/// Canonical list of hook type names accepted after `wt hook`. Shared by
/// [`parse_hook_type`], `completion::inject_hook_subcommands`, and (via
/// `hook_show_possible_values`) the `wt hook show` value parser, so drift
/// is caught by tests rather than at runtime. `pre-create`/`post-create` are
/// silent aliases for `pre-start`/`post-start`: not listed here, so
/// help and completion advertise only the canonical names, but accepted by
/// [`parse_hook_type`] and by `wt hook show` as hidden aliases.
pub const HOOK_TYPE_NAMES: &[&str] = &[
    "pre-switch",
    "post-switch",
    "pre-start",
    "post-start",
    "pre-commit",
    "post-commit",
    "pre-merge",
    "post-merge",
    "pre-remove",
    "post-remove",
];

/// `PossibleValue` set for the `wt hook show` type argument: the canonical
/// names from [`HOOK_TYPE_NAMES`], with `pre-create`/`post-create` attached as
/// hidden aliases. `wt hook show post-create` keeps working through the
/// transition without the alias names showing up in help or completion.
fn hook_show_possible_values() -> Vec<clap::builder::PossibleValue> {
    use clap::builder::PossibleValue;
    HOOK_TYPE_NAMES
        .iter()
        .map(|&name| match name {
            "pre-start" => PossibleValue::new(name).alias("pre-create"),
            "post-start" => PossibleValue::new(name).alias("post-create"),
            _ => PossibleValue::new(name),
        })
        .collect()
}

// Ordering: `show` first (read-only introspection), then the external
// subcommand catch-all, then hidden commands. Hook types aren't listed
// as clap variants — `Run` catches them.
/// Run configured hooks
#[derive(Subcommand)]
pub enum HookCommand {
    /// Show configured hooks
    ///
    /// Lists user and project hooks. Project hooks show approval status (`❯` = requires approval).
    Show {
        /// Hook type to show (default: all)
        #[arg(value_parser = PossibleValuesParser::new(hook_show_possible_values()))]
        hook_type: Option<String>,

        /// Show expanded commands with current variables
        #[arg(long)]
        expanded: bool,

        /// Output format
        ///
        /// JSON prints structured result to stdout — one record per configured command.
        #[arg(long, default_value = "text", help_heading = "Automation")]
        format: crate::cli::SwitchFormat,
    },

    /// Internal: run a serialized pipeline from stdin
    #[command(hide = true, name = "run-pipeline")]
    RunPipeline,

    /// Deprecated: use `wt config approvals` instead
    #[command(hide = true)]
    Approvals {
        #[command(subcommand)]
        action: ApprovalsCommand,
    },

    /// Captures `wt hook <type> [ARGS...]` as raw argv. First element is the
    /// hook type name (clap doesn't validate — [`HookOptions::parse`] does,
    /// with a did-you-mean error for typos). External_subcommand preserves
    /// the `--` literal-forward separator, which a `trailing_var_arg`
    /// positional would eat.
    #[command(external_subcommand)]
    Run(Vec<OsString>),
}

/// Parsed form of `wt hook <type> [ARGS...]` — hook type plus every flag,
/// filter name, shorthand binding, and forwarded arg, routed per the alias
/// smart-routing model. `run_hook` consumes this.
#[derive(Debug)]
pub struct HookOptions {
    pub hook_type: HookType,
    pub yes: bool,
    pub dry_run: bool,
    /// `Some(true)` forces foreground for `post-*` hooks that normally run
    /// in the background. `None` defers to the hook type's default.
    pub foreground: Option<bool>,
    /// Positional filter names (`wt hook pre-merge test build`).
    pub name_filters: Vec<String>,
    /// Explicit `--var KEY=VALUE` bindings (deprecated force-bind).
    pub explicit_vars: Vec<(String, String)>,
    /// Raw `--KEY=VALUE` shorthand tokens, stored as `KEY=VALUE` (the
    /// original hyphenated key is preserved for forwarding to `{{ args }}`
    /// when unreferenced).
    pub shorthand_vars: Vec<String>,
    /// Tokens after `--` that forward to `{{ args }}` verbatim.
    pub forwarded_args: Vec<String>,
}

/// Map a hook type name to its [`HookType`] variant. Emits a did-you-mean
/// hint on typos (same `did_you_mean` helper used for unknown subcommands).
///
/// `pre-create`/`post-create` are silent aliases for `pre-start`/`post-start`,
/// accepted here so scripted invocations using the future canonical names
/// keep working. They map silently — no warning.
pub fn parse_hook_type(name: &str) -> anyhow::Result<HookType> {
    match name {
        "pre-switch" => Ok(HookType::PreSwitch),
        "post-switch" => Ok(HookType::PostSwitch),
        "pre-create" | "pre-start" => Ok(HookType::PreCreate),
        "post-create" | "post-start" => Ok(HookType::PostCreate),
        "pre-commit" => Ok(HookType::PreCommit),
        "post-commit" => Ok(HookType::PostCommit),
        "pre-merge" => Ok(HookType::PreMerge),
        "post-merge" => Ok(HookType::PostMerge),
        "pre-remove" => Ok(HookType::PreRemove),
        "post-remove" => Ok(HookType::PostRemove),
        other => {
            let candidates = HOOK_TYPE_NAMES.iter().map(|s| s.to_string());
            let suggestions = worktrunk::utils::did_you_mean(other, candidates);
            if let Some(suggestion) = suggestions.first() {
                bail!("unknown hook type: `{other}` (did you mean `{suggestion}`?)");
            }
            bail!(
                "unknown hook type: `{other}` (expected one of: {})",
                HOOK_TYPE_NAMES.join(", ")
            );
        }
    }
}

impl HookOptions {
    /// Parse `args` as `<hook-type> [FLAGS...] [NAME...] [--KEY=VALUE...] [-- TOKENS...]`.
    ///
    /// First element is the hook type name. Remaining tokens are walked
    /// left-to-right under this grammar:
    ///
    /// - `--yes` / `-y` — set `yes` (equivalent to the global `-y` flag,
    ///   supported post-type so `wt hook pre-merge --yes` works).
    /// - `--dry-run` — set `dry_run`.
    /// - `--foreground` — set `foreground = Some(true)` (post-* hooks).
    /// - `--var KEY=VALUE` / `--var=KEY=VALUE` — explicit force-bind;
    ///   appended to `explicit_vars`. Deprecated; dispatch warns.
    /// - `--KEY=VALUE` (other `--` flag with `=`) — captured as shorthand
    ///   for `run_hook` to smart-route (bind if referenced, else forward).
    /// - `--` — literal-forward escape; every later token goes into
    ///   `forwarded_args`.
    /// - Anything else — positional filter name.
    pub fn parse(args: &[OsString]) -> anyhow::Result<Self> {
        let first = a
```

### Core Architecture Module: `src/commands/config/state.rs`
```
//! State management commands.
//!
//! Commands for getting, setting, and clearing stored state. State lives in
//! git config (under `worktrunk.*`) and in the `.git/wt/` directory tree.
//!
//! # `state get` ↔ `state clear` parity
//!
//! The aggregate `wt config state get` (`handle_state_show`) MUST surface every
//! category that the aggregate `wt config state clear` (`handle_state_clear_all`)
//! removes. A user should never be able to run `state clear` and have something
//! disappear that `state get` never mentioned.
//!
//! Categories split into two buckets by whether they are regenerable:
//!
//! **Authoritative** (hand-authored or override state; lost permanently if
//! cleared). `state clear` prompts before removing these unless `--yes`:
//!
//! - Default branch override (git config `worktrunk.default-branch`)
//! - Branch markers (git config `worktrunk.state.<branch>.marker`)
//! - Vars (git config `worktrunk.state.<branch>.vars.*`)
//! - Logs (`.git/wt/logs/`)
//! - Trash (`.git/wt/trash/`)
//!
//! **Regenerable caches** — also surfaced by `wt config state cache get`
//! (`handle_cache_get`) and dropped by `wt config state cache clear`
//! (`handle_cache_clear`), which needs no prompt:
//!
//! - Previous branch (`.git/wt/switch-history.json`)
//! - CI status cache (`.git/wt/cache/ci-status/`, plus the PR-number width
//!   ratchet in `.git/wt/cache/pr-number/`)
//! - Summary cache (`.git/wt/cache/summary/`)
//! - Git commands cache (`.git/wt/cache/{merge-tree,is-ancestor,picker-preview,…}/`)
//!   — one user-facing category covering every SHA-keyed disk cache, even
//!   when implementation lives in different modules (`sha_cache` for parsed
//!   results, `commands::picker::preview_cache` for rendered previews)
//! - Status explanations (`.git/wt/cache/status-explanations/shown.json`)
//! - Hints (git config `worktrunk.hints.*`)
//!
//! Each category has a `clear_*_reported` helper that clears it and prints its
//! message; `handle_state_clear_all` composes all of them and
//! `handle_cache_clear` composes the regenerable subset, so the two entry
//! points report identically. The `ci-status`, `hints`, and `previous-branch`
//! subcommands are `hide`-deprecated in favour of `cache` but still resolve to
//! the same state.
//!
//! When adding a new category, update BOTH `handle_state_show` and
//! `handle_state_clear_all` (and `handle_cache_*` if it is a cache), plus the
//! `after_long_help` blocks for `state get`, `state clear`, and `state cache`
//! in `src/cli/config.rs`, in the same change.
//!
//! # Reading vs resolving
//!
//! The aggregate `state get` is pure inspection: it reports stored values
//! read-only and never detects, fetches, or persists (`default-branch` via
//! `cached_default_branch()`, CI via `CachedCiStatus::list_all`). A per-key
//! `get` for a *derived* value resolves it and caches the result
//! (`default-branch get` -> `default_branch()`, `ci-status get` ->
//! `PrStatus::detect`); for stored-only values (`previous-branch`, `marker`)
//! it is a plain read. So a `clear` followed by the aggregate `get` shows the
//! value gone, while the per-key `get` would re-resolve it.
//!
//! # Log layout invariant
//!
//! Inside `wt_logs_dir()`, top-level *files* are shared logs (`commands.jsonl*`,
//! `internal-*.log`, `trace.log`, `trace.jsonl`, `subprocess.log`,
//! `diagnostic.md`) and top-level *directories* are per-branch log trees
//! (`{branch}/{source|internal}/{hook-type}/{name}.log`).
//! Categorization
//! relies on this file-vs-directory distinction: new top-level shared entries
//! must remain files. If a future category needs multiple files, it should live
//! under a single reserved subdirectory rather than adding sibling top-level dirs.

use std::collections::HashMap;
use std::fmt::Write as _;
use std::path::{Path, PathBuf};

use crate::commands::picker::preview_cache;
use anyhow::Context;
use color_print::cformat;
use path_slash::PathExt as _;
use worktrunk::git::{BranchRef, CommandError, Repository, resolve_input_path, sha_cache};
use worktrunk::path::{format_path_for_display, sanitize_for_filename};
use worktrunk::progress::Progress;
use worktrunk::remove_dir::remove_dir_with_progress;
use worktrunk::styling::{
    eprintln, format_heading, format_with_gutter, hint_message, info_message, println,
    success_message, warning_message,
};

use crate::cli::{OutputFormat, SwitchFormat};
use crate::output::print_json;
use crate::output::prompt::{PromptResponse, prompt_yes_no_preview};
use worktrunk::utils::epoch_now;

use super::super::list::ci_status::{CachedCiStatus, CiBranchName, MaxPrNumber};
use super::super::list::{ShownExplanations, status_explanations_path};
use crate::display::format_relative_time_short;
use crate::help_pager::show_help_in_pager;
use crate::summary::CachedSummary;

// ==================== Log Management ====================

/// Top-level files created by `-vv` under `wt_logs_dir()`.
const DIAGNOSTIC_FILES: &[&str] = &[
    "trace.log",
    "trace.jsonl",
    "subprocess.log",
    "diagnostic.md",
];

/// Whether a top-level file is a diagnostic log.
///
/// Covers the fixed `-vv` files and repo-wide internal-operation logs
/// (`internal-{op}.log`, e.g. `internal-trash-sweep.log`) — both are
/// branch-agnostic shared files, distinct from the per-branch hook-output
/// subtrees and the `commands.jsonl` audit log.
fn is_diagnostic_file(name: &str) -> bool {
    DIAGNOSTIC_FILES.contains(&name) || (name.starts_with("internal-") && name.ends_with(".log"))
}

/// Truncate a string for a display cell, counting by Unicode scalars.
///
/// Returns a shortened copy ending in `"..."` when the input exceeds
/// `max_chars` scalars, otherwise the input verbatim. Byte-slicing
/// (`&s[..n]`) panics on a multi-byte boundary — this helper is safe
/// for any UTF-8 string.
fn truncate_display(s: &str, max_chars: usize) -> String {
    if s.chars().count() <= max_chars {
        return s.to_string();
    }
    let truncated: String = s.chars().take(max_chars.saturating_sub(3)).collect();
    format!("{truncated}...")
}

/// Check if a top-level file belongs to the command audit log
/// (`commands.jsonl`, rotated to `commands.jsonl.old`).
///
/// Matched by exact name, not a `.jsonl` suffix: `trace.jsonl` is a diagnostic
/// file (see [`DIAGNOSTIC_FILES`]), not part of the audit log.
fn is_command_log_file(name: &str) -> bool {
    name == "commands.jsonl" || name == "commands.jsonl.old"
}

/// A hook-output log file discovered by walking the per-branch subtree.
struct HookOutputEntry {
    path: PathBuf,
    /// Path relative to `wt_logs_dir()`, used for display and JSON output.
    /// Always forward-slashed for cross-platform stability.
    relative_display: String,
    metadata: std::fs::Metadata,
}

/// Walk every per-branch log file under `log_dir`.
///
/// Top-level *directories* are treated as branch dirs; each is walked
/// recursively for `.log` files. Non-directory top-level entries are ignored
/// (those belong to command audit / diagnostic categories).
///
/// Returns entries sorted by modification time (newest first), with name as a
/// tie-breaker for stable ordering.
fn walk_hook_output_files(log_dir: &Path) -> anyhow::Result<Vec<HookOutputEntry>> {
    let mut out = Vec::new();
    if !log_dir.exists() {
        return Ok(out);
    }
    for entry in std::fs::read_dir(log_dir)? {
        let entry = entry?;
        if !entry.file_type()?.is_dir() {
            continue;
        }
        walk_branch_dir(log_dir, &entry.path(), &mut out)?;
    }
    sort_hook_entries(&mut out);
    Ok(out)
}

/// Recursively collect `.log` files under a branch directory.
fn walk_branch_dir(
    log_dir: &Path,
    current: &Path,
    out: &mut Vec<HookOutputEntry>,
) -> anyhow::Result<()> {
    for entry in std::fs::read_dir(current)? {
        let entry = entry?;
        let file_type = entry.file_type()?;
        let path = entry.path();
        if file_type.is_dir() {
            walk_branch_dir(log_dir, &path, out)?;
        } else if file_type.is_file() && path.extension().and_then(|e| e.to_str()) == Some("log") {
            let metadata = entry.metadata()?;
            let relative = path.strip_prefix(log_dir).unwrap_or(&path);
            out.push(HookOutputEntry {
                relative_display: relative.to_slash_lossy().into_owned(),
                path,
                metadata,
            });
        }
    }
    Ok(())
}

/// Sort hook entries by mtime (newest first), then by relative path for stability.
fn sort_hook_entries(entries: &mut [HookOutputEntry]) {
    entries.sort_by(|a, b| {
        let a_time = a.metadata.modified().ok();
        let b_time = b.metadata.modified().ok();
        b_time
            .cmp(&a_time)
            .then_with(|| a.relative_display.cmp(&b.relative_display))
    });
}

/// A top-level entry staged under `wt_trash_dir()`.
///
/// Worktree removal renames directories into `.git/wt/trash/<name>-<timestamp>`
/// and a background trash drain deletes them; entries still present here are
/// awaiting (or escaped) that sweep.
struct TrashEntry {
    /// Filename, e.g. `myproject.feature-1234567890`.
    name: String,
    /// Absolute path, forward-slashed for cross-platform display.
    path: String,
    metadata: std::fs::Metadata,
}

/// List top-level entries under `wt_trash_dir()`.
///
/// Only the first level matters — each entry is one staged worktree (a
/// directory) or a stray file. Sorted by mtime (newest first) with name as
/// tie-breaker. Individual dirent/metadata failures are skipped: `state get`
/// is a read-only inspector and can race with the background trash drain, so a
/// partial listing is more useful than a hard failure.
fn list_trash_entries(repo: &Repository) -> anyhow::Result<Vec<TrashEntry>> {
    let trash_dir = repo.wt_trash_dir();
    if !trash_dir.exists() {
        return Ok(Vec::new());
    }

    let mut out: Vec<TrashEntry> = std::fs::read_dir(&trash_dir)?
        .filter_map(|entr
```

### Core Architecture Module: `src/commands/hook_announcement.rs`
```
//! # Hook announcement format
//!
//! Background hook execution emits a single `Running ...` line covering every
//! hook type that fires from one event in one directory; hooks running in a
//! different directory get their own line, since the `@ <path>` suffix
//! covers the whole line. Separators form a precedence hierarchy
//! from tightest to loosest:
//!
//! ```text
//! &  : concurrent commands within a step          (tightest)
//! ,  : serial steps within a pipeline
//! ;  : source pipelines within a hook type, AND   (loosest)
//!      hook-type clauses within an announce
//! ```
//!
//! `;` is overloaded across the two outermost tiers. The reader disambiguates
//! by lookahead — `;` followed by a `<hook-type>:` (e.g. `post-start:`) is a
//! cross-type boundary; otherwise it's a cross-source boundary within the
//! current hook-type clause. In practice the two often coexist on one line.
//!
//! ## Grammar
//!
//! ```text
//! Running <clauses> [@ <path>]
//!
//! <clauses>     := <hook-clause> ("; " <hook-clause>)*
//! <hook-clause> := <hook-type> [" for " <branch>] ": " <pipelines>
//! <pipelines>   := <pipeline> | <labeled> ("; " <labeled>)*
//! <labeled>     := <pipeline> " (" <source> ")"       # all-named or mixed
//!               |  <source> [" ×" N]                  # all-unnamed (no parens)
//! <pipeline>    := <step> (", " <step>)*
//! <step>        := <command> (" & " <command>)*
//! <command>     := <name>                             # named
//!               |  "…"                                # unnamed run of 1
//!               |  "…×" N                             # unnamed run of N≥2
//! ```
//!
//! The source label appears **once per pipeline** as a suffix annotation
//! (`sync, push (user)`), not once per command. The all-unnamed degenerate
//! case has no body to attach the suffix to, so it stays bare (`user` or
//! `user ×N`).
//!
//! ## Examples
//!
//! | Pipeline shape (single source) | Output |
//! |---|---|
//! | one named command | `notify (user)` |
//! | two serial named | `sync, push (user)` |
//! | one concurrent step | `build & lint (user)` |
//! | serial then concurrent | `install, build & lint (user)` |
//! | mixed unnamed + named | `…, bg (user)` (or `…×2, bg (user)`) |
//! | all unnamed | `user ×2` |
//!
//! Multi-source for one hook type: `sync, push (user); build (project)`.
//!
//! Multi-type bundle (e.g., `wt merge` firing three hook types):
//! `Running post-remove: cleanup (user); post-switch: notify (user); post-merge: sync (user) @ ~/repo`.
//!
//! Split by path (`wt merge --no-remove`, where `post-commit` runs in the
//! feature worktree and `post-merge` in the target):
//! `Running post-commit: mark (user)` then `Running post-merge: sync (user) @ ~/repo`.
//!
//! ## Implementation
//!
//! - [`format_pipeline_summary_from_names`] produces the bare `<pipeline>`
//!   body (handles `&` / `,` and unnamed-flush). Shared with alias announces.
//! - [`format_pipeline_summary`] wraps it with the per-pipeline source label,
//!   collapsing the all-unnamed case to the bare `<source>` / `<source> ×N`
//!   form.
//! - `run_hooks_background` (in `hooks.rs`) groups pipelines by display path;
//!   for each group it joins source summaries with `;` within each hook-type
//!   clause, then joins clauses with `;` into one announce line with the path
//!   suffix at the end.

use color_print::cformat;

use super::command_executor::PreparedStep;
use worktrunk::config::HookSource;

/// A pipeline step with source information, for pipeline-aware execution.
///
/// Used by both hook and alias dispatch as the source-tagged shape that feeds
/// `sourced_steps_to_foreground`. Per-pipeline metadata (`hook_type`,
/// `display_path` for hooks; `name` for aliases) lives on `PipelineKind`,
/// supplied at conversion time so this struct stays neutral. `source` is
/// genuinely per-step: alias flows mix steps from both sources into one flat
/// vec.
pub struct SourcedStep {
    pub step: PreparedStep,
    pub source: HookSource,
}

/// Extract the per-step command name lists from a `CommandConfig`.
///
/// Shared by the formatters that describe alias / hook pipelines — `Single`
/// steps become one-element inner vecs, `Concurrent` steps become multi-element
/// vecs, each slot carrying the optional command name. Feeds directly into
/// [`format_pipeline_summary_from_names`].
pub(crate) fn step_names_from_config(
    cfg: &worktrunk::config::CommandConfig,
) -> Vec<Vec<Option<&str>>> {
    cfg.steps()
        .iter()
        .map(|step| match step {
            worktrunk::config::HookStep::Single(cmd) => vec![cmd.name.as_deref()],
            worktrunk::config::HookStep::Concurrent(cmds) => {
                cmds.iter().map(|c| c.name.as_deref()).collect()
            }
        })
        .collect()
}

/// Format the bare `<pipeline>` body from per-step command names — see the
/// module-level grammar.
///
/// `step_names[i]` is the list of commands in step `i`; `Some(name)` for named
/// commands, `None` for unnamed. Serial steps join with `, `; concurrent
/// commands within a step join with ` & `. Contiguous runs of unnamed commands
/// (across steps, until the next named command) collapse into a single
/// `label_unnamed(count)` entry; return `None` from that closure to drop
/// unnamed commands entirely.
///
/// Shared by hook and alias announcements. The caller wraps the body with any
/// surrounding context (source prefix for hooks, alias name for aliases).
///
/// Note: unnamed commands within a `Concurrent` step aren't reachable from
/// config today — TOML named tables always produce all-named commands, and
/// anonymous strings only appear as `Single` steps. The unnamed-flush logic
/// therefore only fires across step boundaries in practice.
pub(crate) fn format_pipeline_summary_from_names(
    step_names: &[Vec<Option<&str>>],
    label_named: impl Fn(&str) -> String,
    label_unnamed: impl Fn(usize) -> Option<String>,
) -> String {
    let mut parts: Vec<String> = Vec::new();
    let mut unnamed_count: usize = 0;

    for step in step_names {
        let mut named = Vec::new();
        for entry in step {
            match entry {
                Some(name) => named.push(label_named(name)),
                None => unnamed_count += 1,
            }
        }

        if !named.is_empty() {
            // Flush any pending unnamed count before named labels.
            if unnamed_count > 0
                && let Some(s) = label_unnamed(unnamed_count)
            {
                parts.push(s);
            }
            unnamed_count = 0;
            parts.push(named.join(" & "));
        }
    }

    // Flush trailing unnamed count.
    if unnamed_count > 0
        && let Some(s) = label_unnamed(unnamed_count)
    {
        parts.push(s);
    }

    parts.join(", ")
}

/// Format a `<labeled>` source pipeline for the announce line — see the
/// module-level grammar.
///
/// Returns `<body> (<source>)` for named/mixed pipelines, or the bare
/// `<source>` / `<source> ×N` form when every command is unnamed (no body to
/// attach the suffix to). Unnamed runs inside a mixed pipeline render as `…`
/// (1) or `…×N` (≥2).
pub(crate) fn format_pipeline_summary(steps: &[SourcedStep]) -> String {
    // All steps in a group share the same source.
    let source_label = steps[0].source.to_string();

    let step_names: Vec<Vec<Option<&str>>> = steps
        .iter()
        .map(|step| match &step.step {
            PreparedStep::Single(cmd) => vec![cmd.name.as_deref()],
            PreparedStep::Concurrent(cmds) => cmds.iter().map(|c| c.name.as_deref()).collect(),
        })
        .collect();

    let total_unnamed: usize = step_names.iter().flatten().filter(|n| n.is_none()).count();
    let any_named = step_names.iter().flatten().any(|n| n.is_some());

    // All-unnamed degenerate case: no names to list, so skip the colon.
    if !any_named {
        return if total_unnamed == 1 {
            source_label
        } else {
            format!("{source_label} ×{total_unnamed}")
        };
    }

    let body = format_pipeline_summary_from_names(
        &step_names,
        |name| cformat!("<bold>{name}</>"),
        |count| {
            Some(if count == 1 {
                "…".to_string()
            } else {
                format!("…×{count}")
            })
        },
    );
    format!("{body} ({source_label})")
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::commands::command_executor::PreparedCommand;
    use ansi_str::AnsiStr;
    use insta::assert_snapshot;

    fn make_sourced_step(step: PreparedStep) -> SourcedStep {
        SourcedStep {
            step,
            source: HookSource::User,
        }
    }

    fn make_cmd(name: Option<&str>, template: &str) -> PreparedCommand {
        let label = match name {
            Some(n) => format!("user:{n}"),
            None => "user".to_string(),
        };
        PreparedCommand {
            name: name.map(String::from),
            template: template.to_string(),
            context: worktrunk::config::TemplateContext::default(),
            hook_head: None,
            template_name: label.clone(),
            label,
        }
    }

    #[test]
    fn test_format_pipeline_summary_named() {
        let steps = vec![
            make_sourced_step(PreparedStep::Single(make_cmd(
                Some("install"),
                "npm install",
            ))),
            make_sourced_step(PreparedStep::Concurrent(vec![
                make_cmd(Some("build"), "npm run build"),
                make_cmd(Some("lint"), "npm run lint"),
            ])),
        ];
        let summary = format_pipeline_summary(&steps);
        assert_snapshot!(summary.ansi_strip(), @"install, build & lint (user)");
    }

    #[test]
    fn test_format_pipeline_summary_unnamed() {
        let steps = vec![
            make_sourced_step(PreparedStep::Single(make_cmd(None, "npm install"))),
            make_sourced_step(PreparedStep::Sin
```

### Core Architecture Module: `src/commands/hook_commands.rs`
```
//! Hook commands for `wt hook` subcommand.
//!
//! This module contains:
//! - `run_hook` - Execute a specific hook type
//! - `handle_hook_show` - Display configured hooks

use std::fmt::Write as _;

use anyhow::Context;
use color_print::cformat;
use strum::IntoEnumIterator;
use worktrunk::HookType;
use worktrunk::config::{
    ALIAS_ARGS_KEY, Approvals, CommandConfig, ProjectConfig, ProjectId, UserConfig, binds_cli_var,
    referenced_vars_for_config,
};
use worktrunk::git::Repository;
use worktrunk::path::format_path_for_display;
use worktrunk::styling::{
    INFO_SYMBOL, PROMPT_SYMBOL, eprintln, format_bash_with_gutter, format_heading, info_message,
    println, warning_message,
};

use crate::output::print_json;

use super::command_approval::approve_hooks_filtered;
use super::command_executor::{
    CommandContext, PreparedStep, prepare_steps, render_template_preview,
};
use super::context::CommandEnv;
use super::hook_filter::{ParsedFilter, selected_hook_configs};
use super::hooks::{
    HookAnnouncer, prepare_selected, run_hooks_foreground, run_post_hooks_foreground,
};
use super::project_config::command_label;
use super::template_vars::TemplateVars;
use worktrunk::config::HookSource;

/// Validate that every named filter matches at least one configured command in
/// its source scope.
///
/// Bare source filters (`user:`, `project:`) match zero commands without error;
/// named filters must each match, even when another filter in the same
/// invocation matched.
fn check_missing_named_filters(
    name_filters: &[String],
    user_config: Option<&CommandConfig>,
    project_config: Option<&CommandConfig>,
) -> anyhow::Result<()> {
    let missing: Vec<(&str, ParsedFilter<'_>)> = name_filters
        .iter()
        .filter_map(|raw| {
            let filter = ParsedFilter::parse(raw);
            (!filter.name.is_empty()
                && selected_hook_configs(user_config, project_config, std::slice::from_ref(raw))
                    .is_empty())
            .then_some((raw.as_str(), filter))
        })
        .collect();

    if missing.is_empty() {
        return Ok(());
    }

    let mut available = Vec::new();
    for (source, config) in [
        (HookSource::User, user_config),
        (HookSource::Project, project_config),
    ] {
        let Some(config) = config else { continue };
        // Include this source if any missing filter targets it
        if !missing.iter().any(|(_, f)| f.matches_source(source)) {
            continue;
        }
        available.extend(config.commands().filter_map(|c| {
            c.name
                .as_deref()
                .map(|name| source.command_label(Some(name)))
        }));
    }

    Err(worktrunk::git::GitError::HookCommandNotFound {
        name: missing
            .iter()
            .map(|(raw, _)| *raw)
            .collect::<Vec<_>>()
            .join(", "),
        available,
    }
    .into())
}

/// Format the warning when an unfiltered or bare-source `wt hook <type>`
/// selection matches no configured hooks.
fn empty_hook_selection_warning(hook_type: HookType, name_filters: &[String]) -> String {
    let parsed: Vec<_> = name_filters
        .iter()
        .map(|f| ParsedFilter::parse(f))
        .collect();
    let source = parsed
        .first()
        .and_then(|f| f.source)
        .filter(|&s| parsed.iter().all(|f| f.source == Some(s)));
    match source {
        Some(source) => format!("No {source} {hook_type} hooks configured"),
        None => format!("No {hook_type} hooks configured"),
    }
}

/// Build best-effort directional vars for manual `wt hook` invocation.
///
/// When hooks run during real operations (switch, merge, remove), each call site
/// builds precise vars from the actual source/destination context. When invoked
/// manually via `wt hook <type>`, we only have the current worktree — so each
/// hook type gets the directional vars its real call site sets, filled in from
/// that worktree. The merge and remove hooks bind `target` and
/// `target_worktree_path` to it; the switch and start hooks also bind `base`
/// and `base_worktree_path`, naming the source a real switch starts from,
/// which manually is that same worktree; the commit hooks bind `target` to the
/// default branch as a stand-in for the target their real callers pass — the
/// merge target from `wt merge`, the integration target from `wt step squash`
/// — since `wt step commit` itself passes none.
///
/// The directional *path* vars apply either way, since the worktree exists
/// whether or not it is on a branch. The directional *branch* vars follow
/// `branch` itself: a detached worktree leaves them unset rather than naming
/// the literal `HEAD` (issue #4009).
///
/// This is the single source of truth for manual hook context — both `run_hook`
/// (execution + dry-run) and [`hook_command_rows`] (`hook show --expanded`) use
/// this function. Returns a `TemplateVars` so callers can extend with
/// additional bindings (e.g. CLI shorthand) before materializing.
fn build_manual_hook_template_vars(ctx: &CommandContext, hook_type: HookType) -> TemplateVars {
    let branch = ctx.branch;
    let worktree_path = ctx.worktree_path;
    match hook_type {
        // Commit hooks: target = default branch. Only this arm needs it, and
        // resolving it can cost a `git ls-remote` on a fresh clone — so it is
        // fetched here rather than up front.
        HookType::PreCommit | HookType::PostCommit => ctx
            .repo
            .default_branch()
            .map_or_else(TemplateVars::new, |t| TemplateVars::new().with_target(&t)),
        // Merge hooks: target = current branch
        HookType::PreMerge | HookType::PostMerge => TemplateVars::new()
            .with_target_opt(branch)
            .with_target_worktree_path(worktree_path),
        // Switch hooks: base = current (we're "switching from" here)
        HookType::PreSwitch | HookType::PreCreate | HookType::PostCreate | HookType::PostSwitch => {
            TemplateVars::new()
                .with_base(branch, worktree_path)
                .with_target_opt(branch)
                .with_target_worktree_path(worktree_path)
        }
        // Remove hooks: target = where user ends up (current worktree is the best guess)
        HookType::PreRemove | HookType::PostRemove => TemplateVars::new()
            .with_target_opt(branch)
            .with_target_worktree_path(worktree_path),
    }
}

/// Parse a raw `KEY=VALUE` shorthand token into a canonicalized
/// `(canonical_key, original_key, value)` triple.
///
/// Canonicalization replaces `-` with `_` in the key to match the template
/// naming convention (minijinja parses `{{ my-var }}` as subtraction), the
/// same rule `parse_key_val` applies to `--var`. The original key is preserved
/// for reconstructing `--KEY=VALUE` when forwarding to `{{ args }}`.
fn parse_shorthand_token(raw: &str) -> anyhow::Result<(String, String, String)> {
    let (key, value) = raw
        .split_once('=')
        .ok_or_else(|| anyhow::anyhow!("invalid shorthand (missing `=`): {raw}"))?;
    if key.is_empty() {
        anyhow::bail!("invalid shorthand (empty key): {raw}");
    }
    Ok((key.replace('-', "_"), key.to_string(), value.to_string()))
}

/// Union of top-level variables referenced by selected commands.
/// A reference in any selected step makes the variable a binding candidate.
fn referenced_vars_union(
    selected: &[(HookSource, CommandConfig)],
    hook_type: HookType,
) -> anyhow::Result<std::collections::BTreeSet<String>> {
    let mut out = std::collections::BTreeSet::new();
    for (source, config) in selected {
        out.extend(referenced_vars_for_config(config, |name| {
            source.hook_label(hook_type, name)
        })?);
    }
    Ok(out)
}

/// CLI-origin arguments to a manual `wt hook <type>` invocation. Bundled so
/// the call sites in `main.rs` don't balloon past clippy's
/// `too_many_arguments` threshold as the shorthand/forwarding surface grows.
pub struct HookCliArgs<'a> {
    /// Positional name filters: `wt hook pre-merge test build` → `["test", "build"]`.
    pub name_filters: &'a [String],
    /// Explicit `--var KEY=VALUE` bindings (deprecated force-bind).
    pub explicit_vars: &'a [(String, String)],
    /// Raw `KEY=VALUE` tokens from the `--KEY=VALUE` shorthand. Smart-routed:
    /// bind if a selected template references KEY, else forward to `{{ args }}`.
    pub shorthand_vars: &'a [String],
    /// Tokens after `--` that forward to `{{ args }}` verbatim.
    pub forwarded_args: &'a [String],
}

/// Handle `wt hook` command
///
/// Runs configured user and project hooks selected by optional source/name filters.
///
/// Works in detached HEAD state - the `{{ branch }}` template variable (and the
/// `{{ base }}` / `{{ target }}` names derived from it) is simply unset there.
///
/// Template variables come from three sources in [`HookCliArgs`], routed per
/// alias semantics:
/// - `shorthand_vars` (`--KEY=VALUE`): binds `{{ KEY }}` if a selected hook template
///   references it; otherwise forwards `--KEY=VALUE` into `{{ args }}`.
/// - `forwarded_args` (tokens after `--`): forwards into `{{ args }}` verbatim.
/// - `explicit_vars` (`--var KEY=VALUE`): deprecated force-bind. Always binds,
///   regardless of whether any template references the key.
///
/// The `foreground` parameter controls execution mode for hooks that normally run
/// in background (every post-* hook):
/// - `None` = use default behavior for this hook type
/// - `Some(true)` = run in foreground (for debugging)
/// - `Some(false)` = run in background (the post-* default)
pub fn run_hook(
    hook_type: HookType,
    yes: bool,
    foreground: Option<bool>,
    dry_run: bool,
    cli: HookCliArgs<'_>,
) -> anyhow::Result<()> {
    let HookCliArgs {
        name_filters,
        explicit_vars,
        shorthand_vars,
        forwarded_args,
    } = cli;
    // `config` isn't in hand here, so let the repository supply its c
```

### Core Architecture Module: `src/commands/hook_filter.rs`
```
//! Hook filter types for command filtering by source and name.

use worktrunk::config::{CommandConfig, HookSource};

/// A parsed name filter, optionally scoped to a specific source.
///
/// Supports formats:
/// - `"foo"` - matches commands named "foo" from any source
/// - `"user:foo"` - matches only user's command named "foo"
/// - `"project:foo"` - matches only project's command named "foo"
/// - `"user:"` or `"project:"` - matches all commands from that source
pub struct ParsedFilter<'a> {
    pub source: Option<HookSource>,
    pub name: &'a str,
}

impl<'a> ParsedFilter<'a> {
    pub fn parse(filter: &'a str) -> Self {
        if let Some(name) = filter.strip_prefix("user:") {
            Self {
                source: Some(HookSource::User),
                name,
            }
        } else if let Some(name) = filter.strip_prefix("project:") {
            Self {
                source: Some(HookSource::Project),
                name,
            }
        } else {
            Self {
                source: None,
                name: filter,
            }
        }
    }

    /// Check if this filter matches the given source.
    pub(crate) fn matches_source(&self, source: HookSource) -> bool {
        self.source.is_none() || self.source == Some(source)
    }

    /// Check if this filter matches a command from the given source.
    pub(crate) fn matches_command(&self, source: HookSource, name: Option<&str>) -> bool {
        self.matches_source(source)
            && (self.name.is_empty() || name.is_some_and(|n| n == self.name))
    }
}

/// Select commands before template parsing, preparation, or execution.
/// Shared by manual-hook argument routing and pipeline preparation.
pub(crate) fn selected_hook_configs(
    user_config: Option<&CommandConfig>,
    project_config: Option<&CommandConfig>,
    name_filters: &[String],
) -> Vec<(HookSource, CommandConfig)> {
    let filters: Vec<_> = name_filters
        .iter()
        .map(|name| ParsedFilter::parse(name))
        .collect();
    [
        (HookSource::User, user_config),
        (HookSource::Project, project_config),
    ]
    .into_iter()
    .filter_map(|(source, config)| {
        let config = config?.filtered(|command| {
            filters.is_empty()
                || filters
                    .iter()
                    .any(|filter| filter.matches_command(source, command.name.as_deref()))
        });
        let has_commands = config.commands().next().is_some();
        has_commands.then_some((source, config))
    })
    .collect()
}

```

### Core Architecture Module: `src/commands/hook_plan.rs`
```
//! The frozen, approved command plan that closes the approval-boundary TOCTOU.
//!
//! # The invariant
//!
//! `AGENTS.md` → "Project Commands Run Only After Approval". Project-defined
//! hook commands are arbitrary code shipped in a repo the user may have just
//! cloned; they run only after the approval gate clears them.
//!
//! # Why this type exists
//!
//! Selection (*which* `(source, hook_type, name, template)` tuples run),
//! authorization (project templates ∈ [`Approvals`]) and rendering
//! (template → shell string, needs live git) are three separate concerns.
//! Operation-driven hooks (`pre-merge`, `post-merge`, `pre-remove`,
//! `post-remove`, `post-switch`, `pre-start`, `post-start`) are gated *before*
//! a state mutation (auto-rebase rewrites the feature `.config/wt.toml`; a
//! merge moves the target ref; a removal scrubs the worktree; `git worktree
//! add` materializes a `--create` worktree) and executed *after* it. When
//! selection runs a second time at execution (`load_project_config()` again),
//! the mutated on-disk config can yield an *unapproved* command. On a fresh
//! clone that is remote code execution.
//!
//! The structural fix: **the gate performs selection exactly once and freezes
//! it into an [`ApprovedHookPlan`]. Executors consume only that value.** They
//! hold no [`ProjectConfig`] and call no `load_project_config()` for the
//! covered hook types — re-derivation is a compile error, not a review check.
//! The `Repository` an executor still holds is used only for *rendering*
//! ([`prepare_selected`] takes the frozen [`CommandConfig`] list, never config),
//! so it cannot re-select.
//!
//! The frozen unit is the *selected, source-tagged [`CommandConfig`] list* per
//! `(HookType, anchor)` — the anchor being the worktree the hook runs in.
//! Rendering stays deferred (post-`*` hooks legitimately need post-operation
//! context like the merge commit), but it consumes
//! `&[(HookSource, CommandConfig)]`, so it cannot change the set. The
//! authorization-relevant artifact is the template set, which is exactly what
//! [`Approvals`] stores and the prompt shows.
//!
//! `ApprovedHookPlan` is obtainable *only* via [`HookPlan::approve`] (the
//! interactive / `--yes` gate) or `HookPlan::approve_readonly` (the picker and
//! `wt step prune`, which run only already-approved commands rather than
//! prompt). [`HookPlanBuilder::add`] — the sole
//! config→commands step for the covered hooks — is the only place
//! `load_project_config()`'s result is selected from.

use std::collections::BTreeSet;
use std::path::{Path, PathBuf};

use anyhow::Context as _;
use worktrunk::HookType;
use worktrunk::config::{
    Approvals, Command, CommandConfig, ProjectConfig, ProjectId, UserConfig,
    referenced_vars_for_templates,
};
use worktrunk::git::add_hook_skip_hint;

use super::command_approval::approve_command_batch;
use super::command_executor::{CommandContext, PipelineKind, execute_pipeline_foreground};
use super::hooks::{HookAnnouncer, prepare_selected, sourced_steps_to_foreground};
use super::project_config::{ApprovableCommand, Phase};
use worktrunk::config::HookSource;

/// One `(hook_type, anchor)`'s frozen, source-tagged selection.
///
/// `User` entries precede `Project` so the flat render order matches the
/// existing background grouping (a user-hook failure must not abort project
/// hooks). Each `CommandConfig` is an owned clone — frozen data, no config
/// handle to re-resolve from.
type Selection = Vec<(HookSource, CommandConfig)>;

/// One frozen entry: the hook type, the anchor worktree (the worktree the hook
/// runs in — stored as the caller provides it; the gate and executor both
/// derive it from the same value, so equality holds without canonicalization),
/// and that pair's source-tagged selection.
struct PlanEntry {
    hook_type: HookType,
    anchor: PathBuf,
    selection: Selection,
}

/// A selected-but-not-yet-authorized plan. Built only by [`HookPlanBuilder`].
pub struct HookPlan {
    entries: Vec<PlanEntry>,
}

/// Accumulates per-anchor selections from the invoking worktree's resolved
/// config.
///
/// `add` is the only place `load_project_config()`'s result feeds command
/// selection for the covered hook types, and it is called only from command
/// gates.
pub struct HookPlanBuilder<'a> {
    entries: Vec<PlanEntry>,
    project_config: Option<&'a ProjectConfig>,
    user: &'a UserConfig,
    project_id: Option<&'a ProjectId>,
}

impl<'a> HookPlanBuilder<'a> {
    /// The gate resolves the selection context once: `project_config` (the
    /// gate's snapshot) plus `user` config supply every `add`'s command lookup,
    /// and `project_id` scopes the user-config hooks. Every covered hook selects
    /// from the invoking worktree's config — the same context — so `add` only
    /// names the anchor and the hook types.
    pub fn new(
        project_config: Option<&'a ProjectConfig>,
        user: &'a UserConfig,
        project_id: Option<&'a ProjectId>,
    ) -> Self {
        Self {
            entries: Vec::new(),
            project_config,
            user,
            project_id,
        }
    }

    /// Select `hook_types` anchored at `anchor` from the builder's resolved
    /// config context. Source identity is preserved so source-scoped behavior
    /// survives into execution.
    pub fn add(&mut self, anchor: &Path, hook_types: &[HookType]) -> &mut Self {
        let user_hooks = self.user.hooks(self.project_id);
        for &hook_type in hook_types {
            let user_cfg = user_hooks.get(hook_type);
            let proj_cfg = self.project_config.and_then(|c| c.hooks.get(hook_type));
            let mut selection: Selection = Vec::new();
            if let Some(cfg) = user_cfg {
                selection.push((HookSource::User, cfg.clone()));
            }
            if let Some(cfg) = proj_cfg {
                selection.push((HookSource::Project, cfg.clone()));
            }
            if selection.is_empty() {
                continue;
            }
            match self
                .entries
                .iter_mut()
                .find(|e| e.hook_type == hook_type && e.anchor == anchor)
            {
                Some(e) => {
                    // A repeated `(hook_type, anchor)` add must not interleave
                    // sources: `into_source_groups` requires User entries
                    // contiguous before Project ones. Stable sort by
                    // `HookSource` (User < Project) keeps that structurally,
                    // not by caller convention.
                    e.selection.extend(selection);
                    e.selection.sort_by_key(|(source, _)| *source);
                }
                None => self.entries.push(PlanEntry {
                    hook_type,
                    anchor: anchor.to_path_buf(),
                    selection,
                }),
            }
        }
        self
    }

    pub fn finish(self) -> HookPlan {
        HookPlan {
            entries: self.entries,
        }
    }
}

impl HookPlan {
    /// The project-source templates the prompt must show, deduped by template
    /// so the same command across several anchors prompts once (the common
    /// case: every removal in a batch lands in the same primary worktree).
    fn approvable(&self) -> Vec<ApprovableCommand> {
        let mut seen = std::collections::HashSet::new();
        let mut out = Vec::new();
        for entry in &self.entries {
            for (source, cfg) in &entry.selection {
                if *source != HookSource::Project {
                    continue;
                }
                for cmd in cfg.commands() {
                    if seen.insert(cmd.template.clone()) {
                        out.push(ApprovableCommand {
                            phase: Phase::Hook(entry.hook_type),
                            command: Command::new(cmd.name.clone(), cmd.template.clone()),
                        });
                    }
                }
            }
        }
        out
    }

    /// Interactive / `--yes` gate. The interactive path reuses
    /// [`approve_command_batch`] for its prompt and for the approvals it
    /// saves. `Ok(None)` means the user declined: the caller prints its own
    /// "continuing without hooks" message and proceeds with
    /// [`ApprovedHookPlan::empty`].
    ///
    /// `Approvals` is loaded only on the interactive path. Two paths skip the
    /// load. When nothing project-sourced needs the gate (no project config,
    /// or only user hooks) the frozen plan returns at once. `--yes` also
    /// approves every project command unconditionally and persists nothing, so
    /// it has no approval state to read. A malformed `approvals.toml` therefore
    /// never aborts a command that would not consult it. `project_id` is
    /// `Option` only because that no-approvable fast path needs none; every
    /// path that has something to approve requires it.
    pub fn approve(
        self,
        project_id: Option<&ProjectId>,
        yes: bool,
    ) -> anyhow::Result<Option<ApprovedHookPlan>> {
        let approvable = self.approvable();
        if approvable.is_empty() {
            return Ok(Some(ApprovedHookPlan {
                entries: self.entries,
            }));
        }
        let project_id =
            project_id.context("project identifier is required to approve project commands")?;
        let approved = approve_command_batch(&approvable, project_id, yes)?;
        if !approved {
            return Ok(None);
        }
        Ok(Some(ApprovedHookPlan {
            entries: self.entries,
        }))
    }

    /// Build an approved plan without prompting: project pipelines whose
    /// commands are already approved survive, the rest are dropped (user
    /// pipelines always survive). Strictly the AGENTS.md "consult the
    /// approval state read-only and run only the already-approved commands,
    /// skipping the rest" rule
```

### Core Architecture Module: `src/commands/hooks.rs`
```
//! Hook config loading, step preparation, and execution.
//!
//! See [`super::hook_announcement`] for the announcement format / grammar that
//! the background path emits before spawning pipelines.
//!
//! # Which `.config/wt.toml` a hook reads
//!
//! Every hook resolves its commands from the **invoking** worktree's
//! `.config/wt.toml` — the worktree `wt` ran in, read from its working tree.
//! That holds regardless of which worktree the hook is *about*: `post-merge`
//! runs in the merge target and `post-start` in the newly created worktree,
//! but both select their commands from the invoking worktree's config — the
//! same file `wt config show` reads. When the file the user-config
//! `project-config` template names exists, it replaces every worktree's
//! `.config/wt.toml`, so all of them select from that one file.
//!
//! Two execution models split on whether a state mutation separates the
//! approval gate from execution.
//!
//! **Plan-backed (the TOCTOU-covered set):** `pre-merge`, `post-merge`,
//! `pre-remove`, `post-remove`, `post-switch`, `pre-start`, `post-start`. A
//! merge, rebase, removal, or `git worktree add` runs between the gate and
//! these hooks; a rebase can even rewrite the invoking worktree's own
//! `.config/wt.toml`, so a second config read could select a command the user
//! never approved. Each command gate calls `load_project_config()` on the
//! invoking worktree once, selects the commands, and freezes them into a
//! [`super::hook_plan::ApprovedHookPlan`]; the executor renders and runs only
//! that frozen value via [`super::hook_plan::execute_planned_hook`] /
//! [`super::hook_plan::register_planned`], holding no `ProjectConfig` to
//! re-derive from. See the [`super::hook_plan`] module spec.
//!
//! | Plan-backed hook | Runs in (the anchor) | Gate |
//! |---|---|---|
//! | `pre-merge`, `pre-remove`, `post-remove` | the feature/removed worktree | `merge::approve_merge_plan`, `remove::handle_remove_command`'s `approve_remove`, `step::prune::step_prune`'s `build_pessimistic_plan` approval |
//! | `post-merge`, `post-switch` (after a removal) | the merge/removal destination | the same gates |
//! | `pre-start`, `post-start`, `post-switch` (on switch) | the new/destination worktree | `worktree::switch::approve_switch_hooks` |
//!
//! "Runs in" is the *anchor* — the executor's plan lookup key and render root,
//! not a config source. `post-remove` is the exception: its anchor (the
//! removed worktree) is only the plan key, and it runs and renders in the
//! removal destination. A `pre-start`'s new worktree need not exist when the
//! gate runs; the config came from the invoking worktree regardless. A
//! background pipeline anchored on a worktree the command removed is dropped
//! and reported rather than spawned (see [`report_dropped_pipelines`]); only
//! `wt merge` reaches that, since it removes `post-commit`'s anchor before the
//! flush.
//!
//! **Invocation-resolved (no gate→exec mutation):** `pre-commit`,
//! `post-commit`, `pre-switch`, `wt hook <type>`, aliases. They resolve config
//! from `ctx.repo.load_project_config()` at invocation; manual hooks pass the
//! loaded configs directly to preparation. Two facts make a re-read safe, and a new
//! call site must preserve **both**: (1) nothing between the gate and the
//! executor mutates the worktree `.config/wt.toml`; (2) the executor reads
//! through the **same `Repository` instance** the gate used —
//! `load_project_config` reads the working-tree file and memoizes it in a
//! never-invalidated `OnceCell` (`RepoCache::project_config`), so the
//! executor's call is a cache hit returning the gate's exact bytes. A
//! refactor that runs an uncovered executor through a fresh `Repository::at()`
//! (empty cache) breaks (2) and silently reintroduces the TOCTOU even if (1)
//! still holds — there is no compile-time guard here, unlike the plan-backed
//! set. (Aliases get the property structurally instead: the body is frozen
//! into `AliasEntry` before the gate, like `ApprovedHookPlan`.)
//!
//! `ctx.repo` is the invoking worktree — except `wt step commit --branch <b>`,
//! `wt merge --branch <b>`, and `wt -C <path>` re-root the whole command (the commit, its hooks, and
//! `ctx.repo` are all `<b>`), so "the invoking worktree" follows them.
//!
//! A present-but-malformed config aborts the operation rather than silently
//! running something else. `WORKTRUNK_PROJECT_CONFIG_PATH` overrides the path
//! (test isolation); user config (`~/.config/worktrunk/config.toml`) is global
//! and unaffected.

use crate::commands::command_executor::ForegroundStdin;

use std::path::{Path, PathBuf};

use anyhow::Context;
use color_print::cformat;
use worktrunk::HookType;
use worktrunk::config::{CommandConfig, format_hook_variables};
use worktrunk::git::{ErrorExt, Repository, WorktrunkError, add_hook_skip_hint};
use worktrunk::path::format_path_for_display;
use worktrunk::styling::{
    eprintln, format_with_gutter, hint_message, info_message, progress_message, verbosity,
    warning_message,
};

use super::command_executor::{
    CommandContext, ForegroundStep, PipelineKind, alias_error_wrapper, execute_pipeline_foreground,
    hook_error_wrapper, prepare_steps,
};
use super::hook_announcement::{SourcedStep, format_pipeline_summary};
use crate::commands::process::{HookLog, LogTarget, spawn_detached_exec};
use crate::output::DirectivePassthrough;
use crate::output::concurrent::render_prefixes;

use super::hook_filter::selected_hook_configs;
use worktrunk::config::HookSource;

/// Prepare frozen source/config selections without reading configuration.
pub(crate) fn prepare_selected(
    entries: &[(HookSource, CommandConfig)],
    ctx: &CommandContext<'_>,
    extra_vars: &[(&str, &str)],
    hook_type: HookType,
) -> anyhow::Result<Vec<SourcedStep>> {
    let mut out = Vec::new();
    for (source, config) in entries {
        let steps =
            prepare_steps(config, ctx, extra_vars, hook_type, *source)?.validated(ctx.repo)?;
        out.extend(steps.into_iter().map(|step| SourcedStep {
            step,
            source: *source,
        }));
    }
    Ok(out)
}

/// Coordinates background hook announcements within a single `wt` command.
///
/// The principle: one `◎ Running …` line per command and directory. Sites that
/// would have individually spawned background hooks instead `register` their
/// pipelines here, and the command `flush`es once after all phases have been
/// resolved — every registered hook type sharing a display path ends up on the
/// same combined announce line, in registration order, with `;` between
/// clauses (see module spec).
///
/// Just-in-time honesty: registration happens at each phase's normal moment,
/// so if an earlier phase fails (e.g. pre-merge errors before post-merge is
/// queued), the announce only describes hooks that actually ran. The line is
/// emitted at `flush`, not at registration time.
pub struct HookAnnouncer<'a> {
    pending: Vec<PendingPipeline>,
    removed_worktrees: Vec<PathBuf>,
    repo: &'a Repository,
    show_branch: bool,
}

/// One registered background hook pipeline, owned so the announcer can outlive
/// any short-lived `CommandContext`s at the registration site. Background flow
/// only ever sees hook pipelines, so `hook_type` and `display_path` live on
/// this struct directly rather than wrapped in a `PipelineKind` variant.
/// `steps` is non-empty by construction (see [`HookAnnouncer::add_steps`]).
struct PendingPipeline {
    worktree_path: PathBuf,
    branch: Option<String>,
    hook_type: HookType,
    display_path: Option<PathBuf>,
    steps: Vec<SourcedStep>,
}

impl<'a> HookAnnouncer<'a> {
    /// `show_branch=true` includes the branch name for disambiguation in batch
    /// contexts (e.g., prune removing multiple worktrees):
    /// `Running post-remove for feature: docs (user); post-switch for feature: zellij-tab (user)`
    pub fn new(repo: &'a Repository, show_branch: bool) -> Self {
        Self {
            pending: Vec::new(),
            removed_worktrees: Vec::new(),
            repo,
            show_branch,
        }
    }

    /// Register one independent background pipeline per source.
    /// Grouping here keeps user and project failures and logs separate.
    pub fn add_steps(
        &mut self,
        ctx: &CommandContext<'_>,
        hook_type: HookType,
        display_path: Option<&Path>,
        steps: Vec<SourcedStep>,
    ) {
        for steps in into_source_groups(steps) {
            self.pending.push(PendingPipeline {
                worktree_path: ctx.worktree_path.to_path_buf(),
                branch: ctx.branch.map(String::from),
                hook_type,
                display_path: display_path.map(Path::to_path_buf),
                steps,
            });
        }
    }

    /// Prepare and add user+project pipelines for a single hook type, reading
    /// the project config from `ctx.repo.load_project_config()` — the worktree
    /// this hook acts on. Used by invocation-resolved `post-commit` hooks,
    /// where nothing mutates config between approval and execution. The
    /// plan-backed hooks use [`super::hook_plan::register_planned`] instead.
    ///
    /// Each source's steps become an independent pipeline so a user hook
    /// failure doesn't abort project hooks.
    pub fn register(
        &mut self,
        ctx: &CommandContext<'_>,
        hook_type: HookType,
        extra_vars: &[(&str, &str)],
        display_path: Option<&Path>,
    ) -> anyhow::Result<()> {
        let project_config = ctx.repo.load_project_config()?;
        let user_hooks = ctx.config.hooks(ctx.project_id().as_ref());
        let selected = selected_hook_configs(
            user_hooks.get(hook_type),
            project_config.as_ref().and_then(|c| c.hooks.get(hook_type)),
            &[],
        );
        let flat = prepare_selected(&selected, ctx, extra_vars, hook_type)?;
        self.add_steps(ctx, hook_type, display_path
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2837** (2026-05-21): **`wt switch` interactive picker with `cd = false` skips switch hooks**
  *Symptoms*: ## Bug  With `[switch] cd = false` (or `--no-cd`), the interactive picker prints the selected branch and exits without firing any switch hooks. The same `wt switch <branch> --no-cd` invocation with a branch arg fires hooks normally, so the picker path is inconsistent with the direct-arg path.  Surfaced in #2796 — @endigma's working cmux recipe needs a `wt pick` alias that runs the picker twice to force hooks to fire:  ```toml [aliases] pick = """ b=$(wt switch) [ -n "$b" ] && wt switch "$b" """ ```  ## Reproduce  `wt.toml`:  ```toml [switch] cd = false  [pre-switch] trace = "echo pre-switch fired for {{ branch }} >&2" ```  - `wt switch other-branch` → prints `pre-switch fired for other-branch` ✓ - `wt switch` (picker, select `other-branch`) → prints `other-branch`, no hook output ✗  `post-switch`, `pre-start`, `post-start` are also skipped on the picker path.  ## Cause  [`src/commands/picker/mod.rs:767-777`](https://github.com/max-sixty/worktrunk/blob/5c87bf22ca77ec9846e799e5a45d66d8526619d2/src/commands/picker/mod.rs#L767-L777) early-returns on `!change_dir`, before `run_pre_switch_hooks` / `plan_switch` / `execute_switch` / the background-hook spawn that the `change_dir = true` branch flows into.  Comment on the branch says "read-only, no side effects" — that was the intent when #1330 added `--no-cd` support to the picker, but the same shape later bit #1704 (`alt-r` removal in the picker skipping `pre-remove` / `post-remove`).  ## Constraint  Pre-switch hooks can't run whil

- **Issue #2334** (2026-04-20): **Flaky: test_switch_picker_preview_panel_main_diff on macOS**
  *Symptoms*: `test_switch_picker_preview_panel_main_diff` failed on macOS in PR #2333 (a docs-only change — 6 files, -137 lines, only markdown and `after_long_help` strings), suggesting an intermittent environment-dependent issue.  **Snapshot diff:**  The expected output has one branch row (`feature`); the actual output has an extra `main` row appearing below it — as if the picker's branch-list rendering reached a different state than the test expects.  ```     1     1 │ > [QUERY]     2     2 │     Branch   Status        HEAD±    main↕  Remote⇅  Commit     3       │-> + feature      ↑                 ↑2               [HASH]..           3 │+> + feature      ↑                 ↑2               [HASH]..           4 │+  @ main         ^                                  [HASH] ```  **Run:** https://github.com/max-sixty/worktrunk/actions/runs/24653821440/job/72082401646  macOS passed on the latest main CI run (24652863009, same SHA `1a0a3e2f` this PR branched from), so this is intermittent. Related (closed): #1592, same family of flakes in `switch_picker` preview tests on macOS.  > _This was written by Claude Code on behalf of Maximilian Roos_
  **Post-Mortem & Fix Analysis**:
  > Looked at this without being able to reproduce on Linux, so this is code reading rather than a verified diagnosis.  One plausible mechanism for the extra `main` row:  - Pressing `3` is bound to `execute-silent(echo 3 > …)+refresh-preview` ([picker/mod.rs:558-561](https://github.com/max-sixty/worktrunk/blob/1043726fd98f6c7accc1da4794cac6c9927fd531/src/commands/picker/mod.rs#L558-L561)). It refreshes the preview but does not touch the query, so the list should stay filtered to `feature`. - The test waits for `diff --git` via `wait_for_stable_with_content` ([switch_picker.rs:802](https://github.com/max-sixty/worktrunk/blob/1043726fd98f6c7accc1da4794cac6c9927fd531/tests/integration_tests/switch_picker.rs#L802)). That helper has a `content_found_at` fallback ([switch_picker.rs:458-462](https://github.com/max-sixty/worktrunk/blob/1043726fd98f6c7accc1da4794cac6c9927fd531/tests/integration_tests/switch_picker.rs#L458-L462)) that returns once the expected string has been continuously present fo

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

### Incident Patch 1: `1b5a3ddc` (2026-12-28)
**Commit Message**: fix(config): retry config.lock contention in Repository::write_config (#5280)

Move `config.lock` retry down into the single canonical
`Repository::write_config` boundary in `src/git/repository/config.rs`,
deleting caller-side `plugins::retry_on_config_lock` and its wrappers in
`state.rs` (rework of reverted #5260).

Previously only Claude Code marker writes and `wt config state marker
set/clear` retried on `config.lock` contention, leaving `wt config state
vars`, `wt switch pr:N` branch-tracking setup, default-branch caching,
hints, and `remove_branch_config` failing immediately on Git <2.56 under
concurrent async marker hooks.

Changes:
- Route all 3 `git config` write sites (`set_config_value`,
`unset_config_value`, and `remove_branch_config`) through
`Repository::write_config` (`write_config_within`).
- Delete `plugins::retry_on_config_lock`, its mock tests, and its
`state.rs` wrappers (~150 lines removed).
- Zero happy-path syscalls: on `255 | -1` (plus Windows transient `4` /
`128` config-replacement races, excluding `128` for `--remove-section`),
the retry loop checks `signal_forwarder::check_cancelled()?` (Unix),
probes parent-directory writability once via `rustix::fs::acc

**File**: `src/commands/config/plugins.rs` (modified, +15/-136)
```diff
@@ -5,7 +5,7 @@ use std::path::{Path, PathBuf};
 
 use anyhow::{Context, bail};
 use color_print::cformat;
-use worktrunk::git::{CommandError, Repository, WorktrunkError};
+use worktrunk::git::{Repository, WorktrunkError};
 use worktrunk::path::paths_match;
 use worktrunk::shell_exec::{Cmd, program_installed};
 use worktrunk::styling::{eprintln, info_message, println, progress_message, success_message};
@@ -352,11 +352,11 @@ fn print_allow_decision() -> anyhow::Result<()> {
 /// Returns `true` when `dir` resolved to a Git repository (even if detached),
 /// and `false` otherwise. Marker failures never fail a hook.
 ///
-/// Claude Code runs the marker events as async hooks, so it no longer waits for
-/// one write before starting the next event's hook, and every worktree's
-/// sessions share the repository's `config.lock`. A write that finds the lock
-/// held retries briefly instead of dropping the marker. Writes are not
-/// ordered: within a session the events arrive far apart, and an
+/// Claude Code runs the marker events as async hooks, so it does not wait for
+/// one write before starting the next event's hook, and sessions across
+/// worktrees share the repository's `config.lock` (handled by
+/// [`Repository::set_config`] and [`Repository::unset_config`]). Writes are
+/// not ordered: within a session the events arrive far apart, and an
 /// out-of-order write is corrected by the next event.
 pub(super) fn set_marker(dir: &Path, marker: Option<&str>) -> bool {
     let Ok(repo) = Repository::at(dir) else {
@@ -367,59 +367,19 @@ pub(super) fn set_marker(dir: &Path, marker: Option<&str>) -> bool {
             return Ok(());
         };
         let key = format!("worktrunk.state.{branch}.marker");
-        retry_on_config_lock(|| {
-            if let Some(marker) = marker {
-                let value = serde_json::json!({
-                    "marker": marker,
-                    "set_at": worktrunk::utils::epoch_now(),
-                });
-                repo.set_config(&key, &value.to_string())
-            } else {
-                repo.unset_config(&key).map(|_| ())
-            }
-        })
+        if let Some(marker) = marker {
+            let value = serde_json::json!({
+                "marker": marker,
+                "set_at": worktrunk::utils::epoch_now(),
+            });
+            repo.set_config(&key, &value.to_string())
+        } else {
+            repo.unset_config(&key).map(|_| ())
+        }
     })();
     true
 }
 
-/// Runs a `git config` write, retrying while another writer holds
-/// `config.lock`. Git exits with -1 when it cannot take the lock (255 on Unix).
-///
-/// Git 2.56 waits for the lock itself, for `core.configLockTimeout` (1s by
-/// default); older Gits fail at once. Retrying until the same 1s deadline gives
-/// older Gits Git's own default and adds no wait on top of a newer Git's.
-///
-/// Every agent integration's marker write goes through this: Claude Code's and
-/// Antigravity's via [`set_marker`], and the Codex, Copilot CLI, OpenCode, Pi
-/// and oh-my-pi hooks via `wt config state marker set` / `clear`.
-pub(super) fn retry_on_config_lock(
-    write: impl FnMut() -> anyhow::Result<()>,
-) -> anyhow::Result<()> {
-    retry_on_config_lock_within(std::time::Duration::from_secs(1), write)
-}
-
-fn retry_on_config_lock_within(
-    budget: std::time::Duration,
-    mut write: impl FnMut() -> anyhow::Result<()>,
-) -> anyhow::Result<()> {
-    const DELAY: std::time::Duration = std::time::Duration::from_millis(25);
-    let deadline = std::time::Instant::now() + budget;
-    loop {
-        match write() {
-            Err(err)
-                if std::time::Instant::now() < deadline
-                    && err
-                        .chain()
-                        .find_map(|e| e.downcast_ref::<CommandError>())
-                        .is_some_and(|e| matches!(e.exit_code, Some(255 | -1))) =>
-            {
-                std::thread::sleep(DELAY);
-            }
-            result => return result,
-        }
-    }
-}
-
 /// The running `wt` binary, which the hook runs again for each action.
 fn wt_binary() -> anyhow::Result<String> {
     let exe = std::env::current_exe().context("Failed to resolve wt binary path")?;
@@ -569,84 +529,3 @@ fn require_claude_cli() -> anyhow::Result<()> {
     }
     bail!("claude CLI not found. Install Claude Code first: https://code.claude.com/docs/en/setup");
 }
-
-#[cfg(test)]
-mod tests {
-    use super::*;
-    use std::time::{Duration, Instant};
-
-    fn git_failure(exit_code: i32) -> anyhow::Error {
-        anyhow::Error::from(CommandError {
-            program: "git".into(),
-            args: vec!["config".into()],
-            stderr: String::new(),
-            stdout: String::new(),
-            exit_code: Some(exit_code),
-            signal: None,
-        })
-        .context("Failed to set config")
-    }
-
-    #[test]
-    fn retries_a_locked_write_until_it_succeeds() {
-        le
```

**File**: `src/commands/config/state.rs` (modified, +2/-11)
```diff
@@ -938,11 +938,8 @@ pub fn handle_state_set(key: &str, value: String, branch: Option<String>) -> any
                 "set_at": now
             });
 
-            // Agent hooks call this on every turn, and sessions in other
-            // worktrees share the repository's `config.lock`.
             let config_key = format!("worktrunk.state.{branch_name}.marker");
-            let stored = json.to_string();
-            super::plugins::retry_on_config_lock(|| repo.set_config(&config_key, &stored))?;
+            repo.set_config(&config_key, &json.to_string())?;
 
             eprintln!(
                 "{}",
@@ -1028,14 +1025,8 @@ pub fn handle_state_clear(key: &str, branch: Option<String>, all: bool) -> anyho
                 let branch_name =
                     repo.require_selected_branch(branch.as_deref().unwrap_or("@"), "clear marker")?;
 
-                // `SessionEnd` hooks call this; see the lock wait in `set` above.
                 let config_key = format!("worktrunk.state.{branch_name}.marker");
-                let mut cleared = false;
-                super::plugins::retry_on_config_lock(|| {
-                    cleared = repo.unset_config(&config_key)?;
-                    Ok(())
-                })?;
-                if cleared {
+                if repo.unset_config(&config_key)? {
                     eprintln!(
                         "{}",
                         success_message(cformat!("Cleared marker for <bold>{branch_name}</>"))
```

**File**: `src/git/repository/config.rs` (modified, +368/-4)
```diff
@@ -1,7 +1,8 @@
 //! Git config, hints, marker, and default branch operations for Repository.
 
 use std::path::{Path, PathBuf};
-use std::time::Duration;
+use std::process::Output;
+use std::time::{Duration, Instant};
 
 use anyhow::Context;
 use color_print::cformat;
@@ -24,6 +25,14 @@ use super::{DefaultBranchName, GitError, Repository, Selector};
 /// two cases without a judgement call.
 const REMOTE_DETECTION_TIMEOUT: Duration = Duration::from_secs(10);
 
+/// How long [`Repository::write_config`] retries while another process holds
+/// `config.lock`. Matches Git 2.56+'s default `core.configLockTimeout` (1 s)
+/// so older Gits get the same wait and newer Gits do not wait twice.
+const CONFIG_LOCK_BUDGET: Duration = Duration::from_secs(1);
+
+/// Pause between `config.lock` retry attempts.
+const CONFIG_LOCK_RETRY_DELAY: Duration = Duration::from_millis(25);
+
 /// Outcome of the remote half of default-branch detection.
 enum RemoteDetection {
     /// The remote — or git's local `<remote>/HEAD` cache for it — named a branch.
@@ -44,6 +53,25 @@ enum RemoteDetection {
     TimedOut,
 }
 
+/// Exit codes Git returns on transient config-file contention.
+///
+/// Every platform exits `-1` (`255` on Unix) when `config.lock` is held. On
+/// Windows, replacing `.git/config` via `commit_lock_file` also fails
+/// concurrent processes with exit `4` (`CONFIG_NO_WRITE`) or `128` (`unable to
+/// access '.git/config': Permission denied`; see `src/git/ref_deletion.rs`).
+/// `--remove-section` also exits `128` when a branch has no config section, so
+/// it skips the `128` retry to avoid stalling unpushed branch deletions for the
+/// full budget.
+#[cfg(windows)]
+fn is_retryable_config_write_exit(code: Option<i32>, args: &[&str]) -> bool {
+    matches!(code, Some(255 | -1 | 4)) || (code == Some(128) && !args.contains(&"--remove-section"))
+}
+
+#[cfg(not(windows))]
+fn is_retryable_config_write_exit(code: Option<i32>, _args: &[&str]) -> bool {
+    matches!(code, Some(255 | -1))
+}
+
 /// Whether a command failed by exceeding its [`crate::shell_exec::Cmd::timeout`].
 ///
 /// `Cmd::run` reports the kill as an [`std::io::Error`], which `anyhow`
@@ -92,12 +120,101 @@ impl Repository {
     /// key `config_last` looks up. Without this, a later `--list -z`
     /// populate would emit the canonical form while this insert would leave
     /// behind a stale duplicate under the literal form.
+    ///
+    /// Waits while another process holds `config.lock` (see
+    /// [`Self::write_config`]).
     pub(super) fn set_config_value(&self, key: &str, value: &str) -> anyhow::Result<()> {
-        self.run_command(&["config", key, value])?;
+        self.write_config_ok(&["config", key, value])?;
         self.cache_config_value(key, Some(value));
         Ok(())
     }
 
+    /// Run a `git config` write through [`Self::write_config`], failing if
+    /// git exits nonzero.
+    fn write_config_ok(&self, args: &[&str]) -> anyhow::Result<()> {
+        let output = self.write_config(args)?;
+        if !output.status.success() {
+            return Err(CommandError::from_failed_output("git", args, &output).into());
+        }
+        Ok(())
+    }
+
+    /// Run a `git config` write, retrying while another process holds
+    /// `config.lock`.
+    fn write_config(&self, args: &[&str]) -> anyhow::Result<Output> {
+        self.write_config_within(args, CONFIG_LOCK_BUDGET)
+    }
+
+    /// Run a `git config` write, retrying on transient config-file contention
+    /// until `budget` elapses.
+    ///
+    /// Git exits with `-1` (`255` on Unix) when it cannot take `config.lock` —
+    /// both when another writer holds the lock and when the target directory is
+    /// not writable. On Windows, replacing `.git/config` via `commit_lock_file`
+    /// can also fail a concurrent writer opening or committing the file with
+    /// exit `128` (`unable to access '.git/config': Permission denied`; see
+    /// `src/git/ref_deletion.rs`) or `4` (`CONFIG_NO_WRITE`).
+    ///
+    /// The happy path runs one command with no extra filesystem probes. Only
+    /// after a retryable failure does the loop check cancellation and (once, on
+    /// Unix) whether the target config's parent directory is writable,
+    /// returning immediately on read-only repositories instead of retrying
+    /// until `budget` expires.
+    fn write_config_within(&self, args: &[&str], budget: Duration) -> anyhow::Result<Output> {
+        let deadline = Instant::now() + budget;
+        let mut checked_writable = false;
+        loop {
+            let output = self.run_command_output(args)?;
+            if !is_retryable_config_write_exit(output.status.code(), args) {
+                return Ok(output);
+            }
+            #[cfg(unix)]
+            crate::signal_forwarder::check_cancelled()?;
+            let remaining = deadline.saturating_duration_since(Instant::now());
+            if remaining.is_zero() {
+                return Ok(output
```

**File**: `src/signal_forwarder.rs` (modified, +7/-0)
```diff
@@ -826,6 +826,13 @@ mod tests {
             .unwrap();
         assert_eq!(error.interrupt_signal(), Some(SIGINT));
         test.run_git(&["rev-parse", "--verify", "refs/heads/candidate"]);
+        // Nor does a locked config write retry once cancelled.
+        test.run_git(&["config", "core.configLockTimeout", "0"]);
+        let lock = repo.git_common_dir().join("config.lock");
+        std::fs::write(&lock, "").unwrap();
+        let error = repo.set_config("worktrunk.test", "value").unwrap_err();
+        std::fs::remove_file(&lock).unwrap();
+        assert_eq!(error.interrupt_signal(), Some(SIGINT));
         drop(operation);
 
         let next = CommandOperation::start().unwrap();
```

**File**: `tests/integration_tests/config_state.rs` (modified, +23/-0)
```diff
@@ -2731,6 +2731,29 @@ fn test_vars_clear_single_key(repo: TestRepo) {
     assert_eq!(String::from_utf8_lossy(&output.stdout).trim(), "");
 }
 
+/// Hooks set and clear variables, and hooks of worktrees created at once share
+/// the repository's `config.lock`, so these writes wait for it as marker writes
+/// do.
+#[rstest]
+#[case::set("set", &["env=staging"], "staging")]
+#[case::clear("clear", &["env"], "")]
+fn test_vars_writes_wait_for_config_lock(
+    repo: TestRepo,
+    #[case] action: &str,
+    #[case] args: &[&str],
+    #[case] stored: &str,
+) {
+    repo.run_git(&["config", "worktrunk.state.main.vars.env", "dev"]);
+    let output =
+        output_with_config_lock_held(&repo, wt_state_cmd(&repo, "vars", action, args), b"");
+    assert!(output.status.success(), "{output:?}");
+
+    let output = wt_state_cmd(&repo, "vars", "get", &["env"])
+        .output()
+        .unwrap();
+    assert_eq!(String::from_utf8_lossy(&output.stdout).trim(), stored);
+}
+
 #[rstest]
 fn test_vars_clear_requires_key_or_all(repo: TestRepo) {
     let output = wt_state_cmd(&repo, "vars", "clear", &[]).output().unwrap();
```

---

### Incident Patch 2: `f0e8dab0` (2026-12-27)
**Commit Message**: fix(plugin): drop the ignored async flag from Claude Code's Interrupt hook, list /wt-diff in the plugin README (#5271)

Two small corrections to the Claude Code plugin, found in tonight's
survey of `plugins/`.

- **The `Interrupt` hook's `"async": true` did nothing.** Claude Code's
[hooks
reference](https://code.claude.com/docs/en/hooks#command-hook-fields)
lists `async` as "Ignored on `Interrupt`". It also says you can send
your next prompt while an `Interrupt` hook runs, so the hook never held
the session up anyway. The flag stays out of `hooks.json` now.
`plugins/worktrunk/AGENTS.md` and the comment in
`test_plugin_layout_is_consolidated` said every marker-only event runs
async; they now name `Interrupt` as the exception, and the test expects
it to be synchronous. Hook behavior doesn't change. The home-manager
module PR (nix-community/home-manager#10286) already registers
`Interrupt` synchronously for this reason, so the two copies now agree.
- **The plugin README's feature list didn't mention `/wt-diff`.** The
pane shipped in 0.82.0, and `.claude-plugin/plugin.json`'s description
already advertises it. The README now lists it, with a link to its docs
section.

`test_plugin_layo

**File**: `plugins/worktrunk/AGENTS.md` (modified, +1/-1)
```diff
@@ -22,7 +22,7 @@ Repo-root skills/ is the authored set. plugins/worktrunk/skills/ is a generated,
 
 ## Activity markers
 
-Claude hooks mark working on UserPromptSubmit, waiting on Notification, AskUserQuestion, PermissionRequest, Stop, StopFailure (a turn ending on an API error, which skips Stop), and Interrupt (an interrupted turn, which skips Stop), and clear on SessionEnd. The marker-only events run as async hooks so Claude Code does not wait on the write; PermissionRequest stays synchronous because its output approves EnterWorktree, which Claude Code ignores from an async hook. Async writes are unordered, and a write that finds config.lock held retries for up to a second. Claude resolves markers from CLAUDE_PROJECT_DIR, which also leaves EnterWorktree sessions marked on their launch worktree.
+Claude hooks mark working on UserPromptSubmit, waiting on Notification, AskUserQuestion, PermissionRequest, Stop, StopFailure (a turn ending on an API error, which skips Stop), and Interrupt (an interrupted turn, which skips Stop), and clear on SessionEnd. The marker-only events run as async hooks so Claude Code does not wait on the write, except Interrupt, where Claude Code ignores async and does not hold the next prompt for the hook; PermissionRequest stays synchronous because its output approves EnterWorktree, which Claude Code ignores from an async hook. Async writes are unordered, and a write that finds config.lock held retries for up to a second. Claude resolves markers from CLAUDE_PROJECT_DIR, which also leaves EnterWorktree sessions marked on their launch worktree.
 
 Antigravity hooks mark working on PreInvocation, waiting on PreToolUse (`ask_question`) and Stop (including user cancellation). Antigravity has no SessionEnd event, so the marker rests at 💬 after a session closes until another session runs or `wt config state marker clear`. Antigravity resolves the worktree from the stdin payload's `cwd` (falling back through `workspacePaths` until one resolves to a Git repository), never the hook process working directory (which is the plugin root).
 
```

**File**: `plugins/worktrunk/README.md` (modified, +1/-0)
```diff
@@ -9,6 +9,7 @@ Requires `wt` v0.81.0 or later ([worktrunk.dev](https://worktrunk.dev)).
 1. **Configuration skill** — Guides LLM-powered commit message setup, project hooks (pre-start, pre-merge), and worktree path customization
 2. **Activity tracking** — Shows which branches have active Claude sessions via indicators in `wt list`
 3. **`/wt-switch-create` command** — Creates a worktrunk worktree and moves the current Claude session into it
+4. **`/wt-diff` pane** — Lists the worktrees the session has worked in, beside the conversation, with the selected one's `wt step diff` ([docs](https://worktrunk.dev/claude-code/#wt-diff-pane-claude-code-only))
 
 ## What the hooks run
 
```

**File**: `plugins/worktrunk/hooks/hooks.json` (modified, +1/-2)
```diff
@@ -74,8 +74,7 @@
         "hooks": [
           {
             "type": "command",
-            "command": "bash \"$CLAUDE_PLUGIN_ROOT/hooks/wt.sh\" config plugins claude hook || true",
-            "async": true
+            "command": "bash \"$CLAUDE_PLUGIN_ROOT/hooks/wt.sh\" config plugins claude hook || true"
           }
         ]
       }
```

**File**: `tests/integration_tests/config_show.rs` (modified, +7/-10)
```diff
@@ -6002,10 +6002,12 @@ fn test_plugin_layout_is_consolidated() {
     // or stop. The worktree events must fail when `wt` does.
     //
     // Events that only set a marker run async, so Claude Code doesn't wait on
-    // the write. PermissionRequest stays synchronous because its output
-    // approves an EnterWorktree, and Claude Code drops an async hook's
-    // decision. SessionEnd and the worktree events stay synchronous too:
-    // Claude Code uses the worktree events' output and exit status.
+    // the write. Interrupt is the exception: Claude Code ignores `async` there
+    // and doesn't hold the next prompt for the hook anyway. PermissionRequest
+    // stays synchronous because its output approves an EnterWorktree, and
+    // Claude Code drops an async hook's decision. SessionEnd and the worktree
+    // events stay synchronous too: Claude Code uses the worktree events'
+    // output and exit status.
     const HOOK: &str = r#"bash "$CLAUDE_PLUGIN_ROOT/hooks/wt.sh" config plugins claude hook"#;
     let mut events: Vec<&str> = commands.iter().map(|(event, ..)| *event).collect();
     events.sort_unstable();
@@ -6033,12 +6035,7 @@ fn test_plugin_layout_is_consolidated() {
         assert_eq!(*command, expected, "{event} hook command drifted");
         let expected_async = matches!(
             *event,
-            "UserPromptSubmit"
-                | "Notification"
-                | "PreToolUse"
-                | "Stop"
-                | "StopFailure"
-                | "Interrupt"
+            "UserPromptSubmit" | "Notification" | "PreToolUse" | "Stop" | "StopFailure"
         );
         assert_eq!(*is_async, expected_async, "{event} hook async drifted");
     }
```

---

### Incident Patch 3: `5237df9f` (2026-12-28)
**Commit Message**: Fix six broken documented recipes and help claims (#5287)

Fixes six broken documented recipes and help claims across `README.md`,
`docs/`, and CLI help (`src/cli/mod.rs`, `src/cli/step.rs`), plus their
synced skill and plugin mirrors:

- **Nested `vars.config` default (`src/cli/mod.rs`, `hook.md`)**: uses
`{{ (vars.config | default({})).port | default('3000') }}` so the
example works when `vars.config` is unset under `SemiStrict`.
- **`npm run dev` argument forwarding (`src/cli/mod.rs`, `hook.md`)**:
adds `--` before `--port` in the concatenated `hash_port` example.
- **`wt step copy-ignored` common patterns (`src/cli/step.rs`,
`step.md`)**: removes `.venv/` from the copyable dependencies row
(matching the Python guidance that virtualenvs cannot be copied across
paths).
- **`wt step commit` quick-start comment (`README.md`,
`worktrunk.md`)**: clarifies that `wt step commit` stages and commits
all changes by default.
- **`post-merge` target caveat (`tips-patterns.md`)**: notes that a
target branch without a worktree runs `post-merge` in the primary
worktree rather than checking out the merged target.
- **`move-changes` alias rollback (`extending.md`)**: restores stashed
changes if 

**File**: `README.md` (modified, +1/-1)
```diff
@@ -186,7 +186,7 @@ When done, either:
 **PR workflow** — commit, push, open a PR, merge via GitHub/GitLab, then clean up:
 
 ```bash
-wt step commit                    # commit staged changes
+wt step commit                    # stage and commit all changes
 gh pr create                      # or glab mr create
 wt remove                         # after PR is merged
 ```
```

**File**: `docs/src/content/docs/extending.md` (modified, +10/-3)
```diff
@@ -160,16 +160,23 @@ if git diff --quiet HEAD && test -z "$(git ls-files --others --exclude-standard)
   wt switch --create {{ to }} --execute sh -- -c \
     'if [ "$#" -gt 0 ]; then exec "$@"; fi' worktrunk-move {{ args }}
 else
+  older=$(git rev-parse --verify --quiet refs/stash)
   git stash push --include-untracked --quiet || exit
+  stash=$(git rev-parse --verify --quiet refs/stash)
+  if [ "$stash" = "$older" ]; then echo 'git stash saved nothing' >&2; exit 1; fi
   wt switch --create {{ to }} --execute sh -- -c \
-    'git stash pop --index || exit; if [ "$#" -gt 0 ]; then exec "$@"; fi' worktrunk-move {{ args }}
+    'git stash pop --index || exit; if [ "$#" -gt 0 ]; then exec "$@"; fi' worktrunk-move {{ args }} || {
+    status=$?
+    if [ "$(git rev-parse --verify --quiet refs/stash)" = "$stash" ]; then git stash pop --index --quiet; fi
+    exit $status
+  }
 fi
 '''
 ```
 
-Run with `wt move-changes --to=feature-xyz`. The guard skips the stash when nothing is in flight; otherwise `git stash push` captures everything and the explicit `sh -c` step pops it in the new worktree with the staged/unstaged split intact. Anything after `--` is forwarded as argv and runs in the new worktree after pop. For example, `wt move-changes --to=feature-xyz -- claude` opens Claude there.
+Run with `wt move-changes --to=feature-xyz`. The guard skips the stash when nothing is in flight; otherwise `git stash push` captures everything and the explicit `sh -c` step pops it in the new worktree with the staged/unstaged split intact. If the switch or the pop fails, for example because the branch exists, the changes go back where they were. Anything after `--` is forwarded as argv and runs in the new worktree after pop. For example, `wt move-changes --to=feature-xyz -- claude` opens Claude there.
 
-To copy instead of move, add `git stash apply --index --quiet` right after the push.
+To copy instead of move, add `git stash apply --index --quiet` after the `if` line that follows the push, and in the last block run `git stash drop --quiet` in place of the pop.
 
 ### Recipe: tail a specific hook log
 
```

**File**: `docs/src/content/docs/hook.md` (modified, +3/-3)
```diff
@@ -183,12 +183,12 @@ A detached worktree has no branch, so `branch` — and a `base` or `target` that
 
 Run any hook-firing command with `-v` to see the resolved variables for the actual invocation — each hook prints a `template variables:` block showing every in-scope variable and its value (`(unset)` for conditional vars that didn't populate, like `target_worktree_path` during `wt switch -`). Aliases do the same under `-v`: `wt -v <alias>` prints the alias's in-scope variables before the pipeline runs.
 
-Variables use dot access and the `default` filter for missing keys. JSON object/array values are parsed automatically, so `{{ vars.config.port }}` works when the value is `{"port": 3000}`:
+Variables use dot access and the `default` filter for missing keys. JSON object/array values are parsed automatically, so `{{ vars.config.port }}` works when the value is `{"port": 3000}`. Reading a key of a variable that is itself unset is an error, so give the variable a default too:
 
 ```toml
 # .config/wt.toml
 [post-start]
-dev = "ENV={{ vars.env | default('development') }} npm start -- --port {{ vars.config.port | default('3000') }}"
+dev = "ENV={{ vars.env | default('development') }} npm start -- --port {{ (vars.config | default({})).port | default('3000') }}"
 ```
 
 The `tojson` filter renders a whole object or array as JSON, for commands that take JSON input:
@@ -262,7 +262,7 @@ Hash any string, including concatenations:
 # .config/wt.toml
 # Unique port per repo+branch combination
 [post-start]
-dev = "npm run dev --port {{ (repo ~ '-' ~ branch) | hash_port }}"
+dev = "npm run dev -- --port {{ (repo ~ '-' ~ branch) | hash_port }}"
 ```
 
 Variables are shell-escaped automatically — quotes around `{{ ... }}` are unnecessary and can cause issues with special characters.
```

**File**: `docs/src/content/docs/step.md` (modified, +1/-1)
```diff
@@ -521,7 +521,7 @@ Without either, the command is a no-op (it reports that nothing was copied and w
 
 | Type | Patterns |
 |------|----------|
-| Dependencies | `node_modules/`, `.venv/`, `target/`, `vendor/`, `Pods/` |
+| Dependencies | `node_modules/`, `target/`, `vendor/`, `Pods/` |
 | Build caches | `.cache/`, `.next/`, `.parcel-cache/`, `.turbo/` |
 | Generated assets | Images, ML models, binaries too large for git |
 | Environment files | `.env` (if not generated per-worktree) |
```

**File**: `docs/src/content/docs/tips-patterns.md` (modified, +1/-1)
```diff
@@ -196,7 +196,7 @@ fi
 """
 ```
 
-`{{ target }}` is the branch being merged into. `post-merge` runs in the target's worktree (or the primary worktree if target has none), so deploy commands see the merged code.
+`{{ target }}` is the branch being merged into. `post-merge` runs in the target's worktree, so deploy commands see the merged code. A target without a worktree gets no checkout: the hook runs in the primary worktree, on whatever that has checked out. Create a worktree for each branch you deploy this way (`wt switch staging`).
 
 ## Per-worktree services
 
```

**File**: `docs/src/content/docs/worktrunk.md` (modified, +1/-1)
```diff
@@ -207,7 +207,7 @@ When done, either:
 **PR workflow** — commit, push, open a PR, merge via GitHub/GitLab, then clean up:
 
 ```bash
-wt step commit                    # commit staged changes
+wt step commit                    # stage and commit all changes
 gh pr create                      # or glab mr create
 wt remove                         # after PR is merged
 ```
```

**File**: `plugins/worktrunk/skills/worktrunk/reference/extending.md` (modified, +10/-3)
```diff
@@ -156,16 +156,23 @@ if git diff --quiet HEAD && test -z "$(git ls-files --others --exclude-standard)
   wt switch --create {{ to }} --execute sh -- -c \
     'if [ "$#" -gt 0 ]; then exec "$@"; fi' worktrunk-move {{ args }}
 else
+  older=$(git rev-parse --verify --quiet refs/stash)
   git stash push --include-untracked --quiet || exit
+  stash=$(git rev-parse --verify --quiet refs/stash)
+  if [ "$stash" = "$older" ]; then echo 'git stash saved nothing' >&2; exit 1; fi
   wt switch --create {{ to }} --execute sh -- -c \
-    'git stash pop --index || exit; if [ "$#" -gt 0 ]; then exec "$@"; fi' worktrunk-move {{ args }}
+    'git stash pop --index || exit; if [ "$#" -gt 0 ]; then exec "$@"; fi' worktrunk-move {{ args }} || {
+    status=$?
+    if [ "$(git rev-parse --verify --quiet refs/stash)" = "$stash" ]; then git stash pop --index --quiet; fi
+    exit $status
+  }
 fi
 '''
 ```
 
-Run with `wt move-changes --to=feature-xyz`. The guard skips the stash when nothing is in flight; otherwise `git stash push` captures everything and the explicit `sh -c` step pops it in the new worktree with the staged/unstaged split intact. Anything after `--` is forwarded as argv and runs in the new worktree after pop. For example, `wt move-changes --to=feature-xyz -- claude` opens Claude there.
+Run with `wt move-changes --to=feature-xyz`. The guard skips the stash when nothing is in flight; otherwise `git stash push` captures everything and the explicit `sh -c` step pops it in the new worktree with the staged/unstaged split intact. If the switch or the pop fails, for example because the branch exists, the changes go back where they were. Anything after `--` is forwarded as argv and runs in the new worktree after pop. For example, `wt move-changes --to=feature-xyz -- claude` opens Claude there.
 
-To copy instead of move, add `git stash apply --index --quiet` right after the push.
+To copy instead of move, add `git stash apply --index --quiet` after the `if` line that follows the push, and in the last block run `git stash drop --quiet` in place of the pop.
 
 ### Recipe: tail a specific hook log
 
```

**File**: `plugins/worktrunk/skills/worktrunk/reference/hook.md` (modified, +3/-3)
```diff
@@ -177,12 +177,12 @@ A detached worktree has no branch, so `branch` — and a `base` or `target` that
 
 Run any hook-firing command with `-v` to see the resolved variables for the actual invocation — each hook prints a `template variables:` block showing every in-scope variable and its value (`(unset)` for conditional vars that didn't populate, like `target_worktree_path` during `wt switch -`). Aliases do the same under `-v`: `wt -v <alias>` prints the alias's in-scope variables before the pipeline runs.
 
-Variables use dot access and the `default` filter for missing keys. JSON object/array values are parsed automatically, so `{{ vars.config.port }}` works when the value is `{"port": 3000}`:
+Variables use dot access and the `default` filter for missing keys. JSON object/array values are parsed automatically, so `{{ vars.config.port }}` works when the value is `{"port": 3000}`. Reading a key of a variable that is itself unset is an error, so give the variable a default too:
 
 ```toml
 # .config/wt.toml
 [post-start]
-dev = "ENV={{ vars.env | default('development') }} npm start -- --port {{ vars.config.port | default('3000') }}"
+dev = "ENV={{ vars.env | default('development') }} npm start -- --port {{ (vars.config | default({})).port | default('3000') }}"
 ```
 
 The `tojson` filter renders a whole object or array as JSON, for commands that take JSON input:
@@ -256,7 +256,7 @@ Hash any string, including concatenations:
 # .config/wt.toml
 # Unique port per repo+branch combination
 [post-start]
-dev = "npm run dev --port {{ (repo ~ '-' ~ branch) | hash_port }}"
+dev = "npm run dev -- --port {{ (repo ~ '-' ~ branch) | hash_port }}"
 ```
 
 Variables are shell-escaped automatically — quotes around `{{ ... }}` are unnecessary and can cause issues with special characters.
```

#### Recent Merged Pull Requests:
- **PR #5298** (2026-12-28): refactor(plugin): drop the unread fetchedAt field from /wt-diff's DiffView state (@worktrunk-bot)
- **PR #5297** (2026-12-28): chore: bump the flake-inputs group with 2 updates (@dependabot[bot])
- **PR #5296** (2026-12-28): chore: bump taiki-e/install-action from 2.91.6 to 2.91.8 (@dependabot[bot])
- **PR #5295** (2026-12-28): chore: bump codecov/codecov-action from 7.1.1 to 7.2.0 (@dependabot[bot])
- **PR #5294** (2026-12-28): chore: bump jdx/packslip from 1.12.1 to 1.12.2 (@dependabot[bot])
- **PR #5293** (2026-12-28): chore: bump the docs-site group in /docs with 2 updates (@dependabot[bot])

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

## X. config): retry config.lock contention in Repository::write_config

**RULE**:
When implementing operations in `src/commands/config/plugins.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in max-sixty/worktrunk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1b5a3ddc`: config): retry config.lock contention in Repository::write_config. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/commands/config/plugins.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use worktrunk::git::{Repository, WorktrunkError};
/// Claude Code runs the marker events as async hooks, so it does not wait for
/// one write before starting the next event's hook, and sessions across
/// worktrees share the repository's `config.lock` (handled by
/// [`Repository::set_config`] and [`Repository::unset_config`]). Writes are
/// not ordered: within a session the events arrive far apart, and an
        if let Some(marker) = marker {
            let value = serde_json::json!({
                "marker": marker,
                "set_at": worktrunk::utils::epoch_now(),
            });
            repo.set_config(&key, &value.to_string())
        } else {
            repo.unset_config(&key).map(|_| ())
        }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use worktrunk::git::{CommandError, Repository, WorktrunkError};
/// Claude Code runs the marker events as async hooks, so it no longer waits for
/// one write before starting the next event's hook, and every worktree's
/// sessions share the repository's `config.lock`. A write that finds the lock
/// held retries briefly instead of dropping the marker. Writes are not
/// ordered: within a session the events arrive far apart, and an
        retry_on_config_lock(|| {
            if let Some(marker) = marker {
                let value = serde_json::json!({
                    "marker": marker,
                    "set_at": worktrunk::utils::epoch_now(),
                });
                repo.set_config(&key, &value.to_string())
            } else {
                repo.unset_config(&key).map(|_| ())
            }
        })
/// Runs a `git config` write, retrying while another writer holds
/// `config.lock`. Git exits with -1 when it cannot take the lock (255 on Unix).
///
/// Git 2.56 waits for the lock itself, for `core.configLockTimeout` (1s by
/// default); older Gits fail at once. Retrying until the same 1s deadline gives
/// older Gits Git's own default and adds no wait on to
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1b5a3ddc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
