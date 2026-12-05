# Domain G — Architecture Intelligence: Architecture Intelligence: restatedev-restate-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "restatedev-restate-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T20:43:26.956Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-restatedev-restate-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [restatedev-restate-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T20:43:26.956Z`  
> **Learning ID**: `LEARN-EVO-restatedev-restate-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 79%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from restatedev-restate-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/restatedev-restate-learnings.md`  
> **Source**: github ([https://github.com/restatedev/restate](https://github.com/restatedev/restate))  
> **Source Version**: `2741e36b`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T20:42:37.259Z  
> **Learning ID**: `learn-github-restatedev-restate`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): restatedev/restate

> **Canonical Artifact**: `07_PROJECT_LEARNING/restatedev-restate-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/restatedev/restate](https://github.com/restatedev/restate))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T20:42:37.254Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `restatedev/restate`
- **Description**: Restate is the platform for building resilient applications that tolerate all infrastructure faults w/o the need for a PhD.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4787 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cli/src/commands/cloud/tunnel/renderer.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

use std::hash::Hasher;
use std::sync::atomic::{AtomicU8, AtomicU64, Ordering};
use std::{io::Write, sync::Arc};

use arc_swap::ArcSwapOption;
use comfy_table::{Cell, Table};
use crossterm::cursor::MoveTo;
use crossterm::execute;
use crossterm::{
    queue,
    terminal::{BeginSynchronizedUpdate, Clear, ClearType},
};

use restate_cli_util::ui::console::StyledTable;
use restate_cli_util::ui::output::Console;
use restate_cli_util::ui::stylesheet;
use restate_cli_util::{CliContext, c_indent_table, c_println, c_tip, c_warn};

use super::remote::RemotePort;

pub(crate) struct TunnelRenderer {
    last_hash: AtomicU64,
    pub local: LocalRenderer,
    pub remote: Vec<RemoteRenderer>,
    last_error: ArcSwapOption<String>,
}

impl TunnelRenderer {
    pub(crate) fn new(
        tunnel_name: String,
        environment_name: String,
        remote_ports: &[RemotePort],
    ) -> std::io::Result<Self> {
        // Redirect console output to in-memory buffer
        let console = Console::in_memory();
        restate_cli_util::ui::output::set_stdout(console.clone());
        restate_cli_util::ui::output::set_stderr(console);

        queue!(
            std::io::stdout(),
            crossterm::cursor::SavePosition,
            crossterm::terminal::EnterAlternateScreen,
            crossterm::terminal::DisableLineWrap,
            crossterm::cursor::Hide
        )?;
        Ok(Self {
            last_hash: AtomicU64::default(),
            local: LocalRenderer::new(tunnel_name, environment_name),
            remote: remote_ports
                .iter()
                .map(|p| RemoteRenderer::new(*p))
                .collect(),
            last_error: ArcSwapOption::empty(),
        })
    }

    pub(crate) fn store_error<E: ToString>(&self, error: E) {
        self.last_error.store(Some(Arc::new(error.to_string())));
        self.render()
    }

    pub(crate) fn clear_error(&self) {
        self.last_error.store(None);
        self.render()
    }

    pub(crate) fn render(&self) {
        let mut stdout = std::io::stdout();

        let (_, rows) = if let Ok(size) = crossterm::terminal::size() {
            size
        } else {
            return;
        };
        let rows = rows as usize;

        let mut tunnel_table = Table::new_styled();

        tunnel_table.set_header(vec![
            comfy_table::Cell::new(format!(" {} ", stylesheet::TIP_ICON))
                .set_alignment(comfy_table::CellAlignment::Center),
            Cell::new("Source").add_attribute(comfy_table::Attribute::Bold),
            Cell::new(" → ").add_attribute(comfy_table::Attribute::Bold),
            comfy_table::Cell::new(format!(" {} ", stylesheet::TIP_ICON))
                .set_alignment(comfy_table::CellAlignment::Center),
            Cell::new("Destination").add_attribute(comfy_table::Attribute::Bold),
        ]);

        let (connected_count, target_connected_count) = self.local.connected_count();
        if target_connected_count > 0 {
            let tunnel_color = if connected_count == target_connected_count {
                comfy_table::Color::Green
            } else if connected_count == 0 {
                comfy_table::Color::Red
            } else {
                comfy_table::Color::Yellow
            };
            tunnel_table.add_row(vec![
                comfy_table::Cell::new(format!(" {} ", stylesheet::HANDSHAKE_ICON))
                    .set_alignment(comfy_table::CellAlignment::Center),
                Cell::new(format!(
                    "tunnel://{} ({connected_count}/{target_connected_count} connected)",
                    self.local.tunnel_name,
                ))
                .fg(tunnel_color),
                " → ".into(),
                comfy_table::Cell::new(format!(" {} ", stylesheet::HOME_ICON))
                    .set_alignment(comfy_table::CellAlignment::Center),
                "your machine".into(),
            ]);
        }

        for remote in self.remote.iter() {
            tunnel_table.add_row(vec![
                comfy_table::Cell::new(format!(" {} ", stylesheet::HOME_ICON))
                    .set_alignment(comfy_table::CellAlignment::Center),
                format!("http://localhost:{}", u16::from(remote.port))
                    .as_str()
                    .into(),
                " → ".into(),
                comfy_table::Cell::new(format!(
                    " {} ",
                    match remote.port {
                        RemotePort::Admin => stylesheet::LOCK_ICON,
                        RemotePort::Ingress => stylesheet::GLOBE_ICON,
                    }
                ))
                .set_alignment(comfy_table::CellAlignment::Center),
                match remote.port {
                    RemotePort::Admin => "admin API",
                    RemotePort::Ingress => "public ingress",
                }
                .into(),
            ]);
        }

        c_indent_table!(0, tunnel_table);
        c_println!();

        if let Some(last_error) = self.last_error.load().as_deref() {
            c_warn!("Error: {last_error}")
        }

        if self.local.target_connected.load(Ordering::Relaxed) > 0 {
            c_tip!(
                "To discover a local service:\nrestate deployments register --tunnel-name {} http://localhost:9080\nThe deployment is only reachable from this Restate Cloud environment ({}).",
                self.local.tunnel_name,
                self.local.environment_name,
            );
        }

        let b = if let Some(b) = restate_cli_util::ui::output::stdout().take_buffer() {
            b
        } else {
            return;
        };

        let mut output = "restate cloud environment tunnel - Press Ctrl-C to exit".to_string();
        let line_count = b.lines().count();

        let logo = restate_types::art::render_restate_logo(CliContext::get().colors_enabled());
        let logo_line_count = logo.lines().count();

        if line_count + logo_line_count + 3 < rows {
            output.reserve_exact(1 + logo.len() + 1 + b.len());
            output.push('\n');
            output.push_str(&logo);
            output.push('\n');
            output.push_str(&b);
        } else {
            output.reserve_exact(2 + b.len());
            output.push('\n');
            output.push('\n');
            output.push_str(&b);
        };

        let mut hasher = std::collections::hash_map::DefaultHasher::new();
        hasher.write(output.as_bytes());
        hasher.write_u8(0xFF);
        let hash = hasher.finish();

        if self.last_hash.swap(hash, Ordering::Relaxed) == hash {
            // no change; avoid rewriting everything
            return;
        }

        let mut lock = std::io::stdout().lock();

        let _ = execute!(
            lock,
            BeginSynchronizedUpdate,
            MoveTo(0, 0),
            Clear(ClearType::All)
        );

        for line in output.lines() {
            let _ = writeln!(lock, "{line}");
        }

        let _ = execute!(stdout, crossterm::terminal::EndSynchronizedUpdate,);
    }
}

pub(crate) struct LocalRenderer {
    pub tunnel_name: String,
    pub environment_name: String,
    pub connected: AtomicU64,
    pub target_connected: AtomicU8,
}

impl LocalRenderer {
    pub(crate) fn new(tunnel_name: String, environment_name: String) -> Self {
        Self {
            tunnel_name,
            environment_name,
            connected: AtomicU64::new(0),
            target_connected: AtomicU8::new(0),
        }
    }

    pub(crate) fn set_connected(&self, tunnel_index: usize, set: bool) {
        if tunnel_index >= 64 {
            return;
        }

        if set {
            self.connected
                .fetch_or(1 << tunnel_index, Ordering::Relaxed);
        } else {
            self.connected
                .fetch_and(!(1 << tunnel_index), Ordering::Relaxed);
        }
    }

    fn connected_count(&self) -> (u8, u8) {
        let target_connected_count = self.target_connected.load(Ordering::Relaxed);
        if target_connected_count == 0 {
            return (0, 0);
        }

        let connected_bitmap = self.connected.load(Ordering::Relaxed);
        let connected_count = connected_bitmap.count_ones() as u8;
        (connected_count, target_connected_count)
    }
}

impl Drop for TunnelRenderer {
    fn drop(&mut self) {
        execute!(
            std::io::stdout(),
            crossterm::terminal::LeaveAlternateScreen,
            crossterm::cursor::Show,
            crossterm::terminal::EnableLineWrap,
            crossterm::cursor::RestorePosition,
            crossterm::cursor::MoveToPreviousLine(1),
        )
        .unwrap();
        restate_cli_util::ui::output::set_stdout(Console::stdout());
        restate_cli_util::ui::output::set_stderr(Console::stderr());
        println!();
    }
}

pub(crate) struct RemoteRenderer {
    port: RemotePort,
}

impl RemoteRenderer {
    pub(crate) fn new(port: RemotePort) -> Self {
        Self { port }
    }
}

```

### Core Architecture Module: `cli/src/commands/kafkaclusters/utils.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

//! Helpers shared between the Kafka cluster subcommands.

use std::collections::{BTreeSet, HashMap};

use comfy_table::{Cell, Table};

use restate_cli_util::ui::console::{Styled, StyledTable};
use restate_cli_util::ui::stylesheet::Style;

use crate::util::properties::REDACTION_PLACEHOLDER;

/// Returns `bootstrap.servers`, falling back to `metadata.broker.list`. Returns
/// `None` if neither is set or if the value is the redaction placeholder.
pub fn brokers_property(properties: &HashMap<String, String>) -> Option<&str> {
    for key in ["bootstrap.servers", "metadata.broker.list"] {
        if let Some(v) = properties.get(key)
            && v != REDACTION_PLACEHOLDER
            && !v.is_empty()
        {
            return Some(v.as_str());
        }
    }
    None
}

/// Renders a properties map for `describe`-style output. Sensitive properties
/// (those whose value is the redaction placeholder) are styled in `Warn` so
/// they're visually distinguishable from regular values.
pub fn render_properties_table(properties: &HashMap<String, String>) -> Table {
    let mut table = Table::new_styled();
    table.set_styled_header(vec!["KEY", "VALUE"]);

    let mut keys: Vec<&String> = properties.keys().collect();
    keys.sort();
    for k in keys {
        let v = &properties[k];
        let cell = if v == REDACTION_PLACEHOLDER {
            Cell::new(format!("{}", Styled(Style::Warn, REDACTION_PLACEHOLDER)))
        } else {
            Cell::new(v)
        };
        table.add_row(vec![Cell::new(k), cell]);
    }
    table
}

/// Renders a property diff between two maps, with rows sorted by key. Values
/// equal to [`REDACTION_PLACEHOLDER`] are rendered as `***` so the user can
/// see that a server-redacted field is being preserved or replaced.
pub fn render_diff_table(old: &HashMap<String, String>, new: &HashMap<String, String>) -> Table {
    let mut keys: BTreeSet<&String> = BTreeSet::new();
    keys.extend(old.keys());
    keys.extend(new.keys());

    let mut table = Table::new_styled();
    table.set_styled_header(vec!["PROPERTY", "OLD", "NEW"]);

    for k in keys {
        let old_v = old.get(k);
        let new_v = new.get(k);
        if old_v == new_v {
            continue;
        }
        let (old_cell, new_cell) = match (old_v, new_v) {
            (None, Some(v)) => (
                Cell::new(format!("{}", Styled(Style::Notice, "(unset)"))),
                Cell::new(format!("{}", Styled(Style::Success, v))),
            ),
            (Some(v), None) => (
                Cell::new(format!("{}", Styled(Style::Danger, v))),
                Cell::new(format!("{}", Styled(Style::Notice, "(removed)"))),
            ),
            (Some(o), Some(n)) => (
                Cell::new(format!("{}", Styled(Style::Danger, o))),
                Cell::new(format!("{}", Styled(Style::Success, n))),
            ),
            (None, None) => unreachable!(),
        };
        table.add_row(vec![Cell::new(k), old_cell, new_cell]);
    }

    table
}

```

### Core Architecture Module: `cli/src/commands/state/clear.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

use std::collections::HashMap;

use anyhow::Result;
use cling::prelude::*;
use itertools::Itertools;
use serde_json::Value;

use restate_cli_util::ui::console::Styled;
use restate_cli_util::ui::stylesheet::Style;
use restate_cli_util::{CliContext, c_println};
use restate_types::Scope;

use crate::cli_env::CliEnv;
use crate::clients::datafusion_helpers::get_state_keys;
use crate::commands::state::util::{compute_version, state_get_command, update_state};
use crate::ui::fmt::{DryRun, Field, Formatter, IfEmpty, IncludeFormatting, OutputFormatter};

/// Delete all the K/V state of a virtual object or workflow, or of one of its keys.
///
/// Shows the state keys that will be deleted, then deletes them after confirmation
/// (preview with --dry-run, apply with --yes). To delete a single state key, use
/// `restate state patch` with a `remove` operation.
/// The change is queued behind the invocations running on that key: the command returns once
/// it's submitted, before it's applied.
#[derive(Run, Parser, Collect, Clone)]
#[cling(run = "run_clear")]
#[command(after_help = after_help!(
    examples: [
        "restate state clear Cart/u1 --dry-run",
        "restate state clear Cart --yes     # all Cart objects, whatever their key",
        "restate state clear Cart/u1 --scope tenant-a --yes",
    ],
    learn_more: "https://docs.restate.dev/foundations/key-concepts#consistent-state",
))]
pub struct Clear {
    /// Whose state to clear: `Name/key` for one virtual object or workflow key, or `Name` for
    /// all of its keys at once
    query: String,

    /// Apply even if the state changed since it was read, overwriting those changes
    #[clap(long, short)]
    force: bool,

    /// Scope of the virtual object or workflow, as set by the scoped ingress endpoint
    /// (`/restate/scope/<scope>/...`). Omit to target the unscoped instance
    #[clap(long)]
    scope: Option<String>,

    #[clap(flatten)]
    dry_run: DryRun,
}

pub async fn run_clear(State(env): State<CliEnv>, opts: &Clear) -> Result<()> {
    clear(&env, opts).await
}

/// Columns of the `changes` plan table (one row per service key to clear).
const CHANGE_HEADERS: [&str; 4] = ["service", "key", "state_keys", "operation"];

async fn clear(env: &CliEnv, opts: &Clear) -> Result<()> {
    let sql_client = crate::clients::DataFusionHttpClient::new(env).await?;

    let (svc, key) = match opts.query.split_once('/') {
        None => (opts.query.as_str(), None),
        Some((svc, key)) => (svc, Some(key)),
    };

    #[allow(clippy::mutable_key_type)]
    let services_state = get_state_keys(&sql_client, svc, key, opts.scope.as_deref()).await?;
    let json = CliContext::get().json_output();
    if services_state.is_empty() {
        let mut f = Formatter::new();
        f.nothing_to_do(format!("No state found for {}", opts.query));
        return f.finish();
    }

    let mut f = Formatter::new();
    let rows: Vec<Vec<Field>> = services_state
        .iter()
        .sorted_by(|(a, _), (b, _)| (&a.service_name, &a.key).cmp(&(&b.service_name, &b.key)))
        .map(|(svc_id, svc_state)| {
            let state_keys: Vec<&String> = svc_state.keys().sorted().collect();
            vec![
                Field::styled(svc_id.service_name.to_string(), Style::Info),
                Field::styled(svc_id.key.to_string(), Style::Info),
                Field::with_display(
                    Value::from_iter(state_keys.iter().map(|k| Value::from(k.as_str()))),
                    format!("[{}]", state_keys.iter().join(", ")),
                ),
                Field::new("clear"),
            ]
        })
        .collect();
    f.table("changes", &CHANGE_HEADERS, &rows, IfEmpty::Nothing);

    if !json {
        c_println!();
        c_println!(
            "Going to {} all the aforementioned state entries.",
            Styled(Style::Danger, "remove")
        );
        c_println!("About to submit the new state mutation to the system for processing.");
        c_println!(
            "If there are currently active invocations, then this mutation will be enqueued to be processed after them."
        );
        c_println!();
    }
    f.confirm(&opts.dry_run, "Are you sure?")?;

    if !json {
        c_println!();
    }

    let single_key = services_state.len() == 1;
    for (svc_id, svc_state) in services_state {
        let version = if opts.force {
            None
        } else {
            Some(compute_version(&svc_state))
        };
        update_state(
            env,
            version,
            &svc_id.service_name,
            &svc_id.key,
            svc_id.scope.as_ref().map(Scope::as_str),
            HashMap::default(),
        )
        .await?;
        if single_key {
            f.next_step(
                &state_get_command(
                    &svc_id.service_name,
                    &svc_id.key,
                    svc_id.scope.as_ref().map(Scope::as_str),
                ),
                "check the state once the mutation is processed",
                IncludeFormatting::Yes,
            );
        }
    }

    if !json {
        c_println!();
        c_println!("Enqueued successfully for processing");
    }
    f.finish()
}

```

### Core Architecture Module: `cli/src/commands/state/edit.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

use anyhow::{Context, Result};
use cling::prelude::*;
use comfy_table::{Cell, Table};
use tempfile::tempdir;

use restate_cli_util::ui::console::{StyledTable, confirm, confirm_or_exit};
use restate_cli_util::{CliContext, c_eprintln, c_println, c_title};

use crate::cli_env::CliEnv;
use crate::commands::state::util::{
    as_json, compute_version, from_json, get_current_state, pretty_print_json, read_json_file,
    update_state, write_json_file,
};

/// Edit the K/V state of a virtual object or workflow key in an editor
///
/// Needs a terminal: scripts and agents should use `restate state patch` instead.
/// The change is queued behind the invocations running on that key: the command returns once
/// it's submitted, before it's applied.
#[derive(Run, Parser, Collect, Clone)]
#[cling(run = "run_edit")]
#[command(after_help = after_help!(
    examples: [
        "restate state edit Cart u1",
    ],
    learn_more: "https://docs.restate.dev/foundations/key-concepts#consistent-state",
))]
pub struct Edit {
    /// Treat values as base64-encoded bytes instead of JSON, in the output and in the input
    #[clap(long, alias = "bin")]
    binary: bool,

    /// Apply even if the state changed since it was read, overwriting those changes
    #[clap(long, short)]
    force: bool,

    /// Virtual object or workflow name
    service: String,

    /// Virtual object or workflow key
    key: String,

    /// Scope of the virtual object or workflow, as set by the scoped ingress endpoint
    /// (`/restate/scope/<scope>/...`). Omit to target the unscoped instance
    #[clap(long)]
    scope: Option<String>,
}

pub async fn run_edit(State(env): State<CliEnv>, opts: &Edit) -> Result<()> {
    edit(&env, opts).await
}

async fn edit(env: &CliEnv, opts: &Edit) -> Result<()> {
    let current_state =
        get_current_state(env, &opts.service, &opts.key, opts.scope.as_deref(), false).await?;
    let current_version = compute_version(&current_state);

    let tempdir = tempdir().context("unable to create a temporary directory")?;
    let edit_file = tempdir.path().join(".restate_edit");
    let current_state_json = as_json(current_state, opts.binary)?;
    write_json_file(&edit_file, current_state_json)?;
    let modified_state_json = loop {
        env.open_default_editor(&edit_file, "use `restate state patch` instead")?;
        match read_json_file(&edit_file) {
            Ok(json) => break json,
            Err(err) => {
                c_eprintln!("{:#}", err);
                // In non-interactive mode (--yes / CI), retrying would loop forever
                // since the editor can't fix the file without human input.
                if CliContext::get().auto_confirm() || !confirm("Re-open editor to fix?") {
                    return Err(err);
                }
            }
        }
    };

    //
    // confirm change
    //

    let mut table = Table::new_styled();
    table.set_styled_header(vec!["", ""]);
    if let Some(scope) = &opts.scope {
        table.add_row(vec![Cell::new("Scope"), Cell::new(scope)]);
    }
    table.add_row(vec![Cell::new("Service"), Cell::new(&opts.service)]);
    table.add_row(vec![Cell::new("Key"), Cell::new(&opts.key)]);
    table.add_row(vec![Cell::new("Force?"), Cell::new(opts.force)]);
    table.add_row(vec![Cell::new("Binary?"), Cell::new(opts.binary)]);

    c_title!("ℹ️ ", "State Update");
    c_println!("{table}");
    c_println!();

    c_title!("ℹ️ ", "New State");
    c_println!("{}", pretty_print_json(&modified_state_json)?);
    c_println!();

    c_println!("About to submit the new state mutation to the system for processing.");
    c_println!(
        "If there are ongoing invocations for this key this mutation will be enqueued to be processed after them."
    );
    c_println!();
    confirm_or_exit("Are you sure?")?;

    c_println!();

    //
    // back to binary
    //
    let modified_state = from_json(modified_state_json, opts.binary)?;
    //
    // attach the current version
    //
    let version = if opts.force {
        None
    } else {
        Some(current_version)
    };
    update_state(
        env,
        version,
        &opts.service,
        &opts.key,
        opts.scope.as_deref(),
        modified_state,
    )
    .await?;

    //
    // done
    //

    c_println!();
    c_println!("Successfully submitted state update.");

    Ok(())
}

```

### Core Architecture Module: `cli/src/commands/state/get.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

use anyhow::Result;
use cling::prelude::*;

use restate_cli_util::CliContext;
use restate_cli_util::c_println;
use restate_cli_util::ui::watcher::Watch;

use crate::cli_env::CliEnv;
use crate::commands::state::util::{as_json, get_current_state, pretty_print_json_object};
use crate::error::RestateCliError;
use crate::ui::fmt::{Field, Formatter, IfEmpty, OutputFormatter};

/// Show the K/V state of a virtual object or workflow key
///
/// Values are shown as JSON; pass --binary for values that are not JSON.
#[derive(Run, Parser, Collect, Clone)]
#[cling(run = "run_get")]
#[command(after_help = after_help!(
    examples: [
        "restate state get Cart u1",
        "restate state get Cart u1 --plain | jq .items",
        "restate state get Cart u1 --scope tenant-a",
    ],
    learn_more: "https://docs.restate.dev/foundations/key-concepts#consistent-state",
))]
pub struct Get {
    /// Treat values as base64-encoded bytes instead of JSON, in the output and in the input
    #[clap(long, alias = "bin")]
    binary: bool,

    /// Print only the state, as a JSON object of state key to value (ignores --json)
    #[clap(long, short)]
    plain: bool,

    /// Virtual object or workflow name
    service: String,

    /// Virtual object or workflow key
    key: String,

    /// Scope of the virtual object or workflow, as set by the scoped ingress endpoint
    /// (`/restate/scope/<scope>/...`). Omit to target the unscoped instance
    #[clap(long)]
    scope: Option<String>,

    #[clap(flatten)]
    watch: Watch,
}

pub async fn run_get(State(env): State<CliEnv>, opts: &Get) -> Result<()> {
    opts.watch.run(|| get(&env, opts)).await
}

async fn get(env: &CliEnv, opts: &Get) -> Result<()> {
    let current_state =
        get_current_state(env, &opts.service, &opts.key, opts.scope.as_deref(), true).await?;
    if current_state.is_empty() {
        return Err(RestateCliError::not_found(format!(
            "State not found for {}/{}",
            opts.service, opts.key
        ))
        .into());
    }
    let current_state_json = as_json(current_state, opts.binary)?;

    // `--plain` prints the raw JSON document as-is, regardless of `--json`.
    if opts.plain {
        c_println!("{current_state_json}");
        return Ok(());
    }

    let mut f = Formatter::new();
    f.title("🤖", "State");

    if CliContext::get().json_output() {
        // Humans typed the service and key; scripts get them echoed back.
        f.detail(
            "info",
            &[
                ("scope", Field::new(opts.scope.as_deref())),
                ("service", Field::new(opts.service.as_str())),
                ("key", Field::new(opts.key.as_str())),
            ],
        );
        // Emit the real, structured state value so scripts get native JSON.
        f.value("state", Field::new(current_state_json));
    } else {
        // Human output keeps the familiar KEY / VALUE table with pretty-printed values.
        let pretty_json = pretty_print_json_object(&current_state_json)?;
        let rows: Vec<Vec<Field>> = pretty_json
            .into_iter()
            .map(|(k, v)| vec![Field::new(k), Field::new(v)])
            .collect();
        f.table("state", &["key", "value"], &rows, IfEmpty::Nothing);
    }

    f.finish()
}

```

### Core Architecture Module: `cli/src/commands/state/mod.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

mod clear;
mod edit;
mod get;
mod patch;
mod util;

use cling::prelude::*;

#[derive(Run, Subcommand, Clone)]
pub enum ServiceState {
    // Commands are documented on their own struct.
    Get(get::Get),
    Edit(edit::Edit),
    Patch(patch::Patch),
    Clear(clear::Clear),
}

```

### Core Architecture Module: `cli/src/commands/state/patch.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

use anyhow::{Context, Result};
use cling::prelude::*;
use serde_json::Value;

use restate_cli_util::ui::stylesheet::Style;
use restate_cli_util::{CliContext, c_println, c_title};

use crate::cli_env::CliEnv;
use crate::commands::state::util::{
    as_json, compute_version, from_json, get_current_state, pretty_print_json, state_get_command,
    update_state,
};
use crate::ui::fmt::{DryRun, Field, Formatter, IfEmpty, IncludeFormatting, OutputFormatter};

/// Change the K/V state of a virtual object or workflow key with a JSON Patch
///
/// The state is a JSON object of state key to value: an `add`/`replace` operation on `/<key>`
/// sets a state key, `remove` deletes it. Shows the changes, then applies them after
/// confirmation (preview with --dry-run, apply with --yes).
/// The change is queued behind the invocations running on that key: the command returns once
/// it's submitted, before it's applied.
#[derive(Run, Parser, Collect, Clone)]
#[cling(run = "patch")]
#[command(after_help = after_help!(
    examples: [
        "restate state patch Cart u1 --patch '[{\"op\": \"add\", \"path\": \"/items\", \"value\": []}]' --dry-run",
        "restate state patch Cart u1 --patch '[{\"op\": \"remove\", \"path\": \"/items\"}]' --yes",
    ],
    learn_more: "https://docs.restate.dev/foundations/key-concepts#consistent-state",
))]
pub struct Patch {
    /// Treat values as base64-encoded bytes instead of JSON, in the output and in the input
    #[clap(long, alias = "bin")]
    binary: bool,

    /// Apply even if the state changed since it was read, overwriting those changes
    #[clap(long, short)]
    force: bool,

    /// Virtual object or workflow name
    service: String,

    /// Virtual object or workflow key
    key: String,

    /// Scope of the virtual object or workflow, as set by the scoped ingress endpoint
    /// (`/restate/scope/<scope>/...`). Omit to target the unscoped instance
    #[clap(long)]
    scope: Option<String>,

    /// RFC 6902 JSON Patch, applied to the JSON object of state key to value, e.g.
    /// `[{"op": "add", "path": "/items", "value": []}]` sets the state key `items`
    #[arg(short, long)]
    patch: String,

    #[clap(flatten)]
    dry_run: DryRun,
}

pub async fn patch(State(env): State<CliEnv>, opts: &Patch) -> Result<()> {
    let patch = serde_json::from_str::<json_patch::Patch>(&opts.patch)
        .map_err(|e| anyhow::anyhow!("Parsing JSON patch: {}", e))?;

    let current_state =
        get_current_state(&env, &opts.service, &opts.key, opts.scope.as_deref(), false).await?;
    let current_version = compute_version(&current_state);

    let old_state = as_json(current_state, opts.binary)?;
    let mut state = old_state.clone();

    json_patch::patch(&mut state, &patch).context("Patch failed")?;

    let json = CliContext::get().json_output();
    let mut f = Formatter::new();
    f.title("", "Patch State");
    f.detail(
        "state",
        &[
            ("scope", Field::new(opts.scope.as_deref())),
            ("service", Field::new(opts.service.clone())),
            ("key", Field::new(opts.key.clone())),
            ("force", Field::new(opts.force)),
            ("binary", Field::new(opts.binary)),
        ],
    );
    if !json {
        c_title!("", "New State");
        c_println!("{}", pretty_print_json(&state)?);
        c_println!();
    }
    f.title("", "Changes");
    f.table(
        "changes",
        &["state_key", "operation", "value"],
        &state_changes(&old_state, &state)?,
        IfEmpty::Nothing,
    );

    if !json {
        c_println!();
        c_println!("About to submit the new state mutation to the system for processing.");
        c_println!(
            "If there are ongoing invocations for this key this mutation will be enqueued to be processed after them."
        );
        c_println!();
    }
    f.confirm(&opts.dry_run, "Are you sure?")?;

    let modified_state = from_json(state, opts.binary)?;
    let version = if opts.force {
        None
    } else {
        Some(current_version)
    };
    update_state(
        &env,
        version,
        &opts.service,
        &opts.key,
        opts.scope.as_deref(),
        modified_state,
    )
    .await?;

    if !json {
        c_println!();
        c_println!("Successfully submitted state update.");
    }
    f.next_step(
        &state_get_command(&opts.service, &opts.key, opts.scope.as_deref()),
        "check the state once the mutation is processed",
        IncludeFormatting::Yes,
    );
    f.finish()
}

/// The state keys a patch sets (with their new value) or removes, sorted by key.
fn state_changes(old: &Value, new: &Value) -> Result<Vec<Vec<Field>>> {
    let (Some(old), Some(new)) = (old.as_object(), new.as_object()) else {
        anyhow::bail!("The patched state must be a JSON object");
    };
    let mut changes: Vec<(&String, Option<&Value>)> = new
        .iter()
        .filter(|(k, v)| old.get(*k) != Some(*v))
        .map(|(k, v)| (k, Some(v)))
        .chain(
            old.keys()
                .filter(|k| !new.contains_key(*k))
                .map(|k| (k, None)),
        )
        .collect();
    changes.sort_by_key(|(k, _)| *k);
    changes
        .into_iter()
        .map(|(key, value)| {
            let row = match value {
                Some(value) => vec![
                    Field::styled(key.clone(), Style::Info),
                    Field::styled("set", Style::Success),
                    Field::with_display(
                        value.clone(),
                        serde_json::to_string_pretty(value)
                            .context("unable convert a value to JSON")?,
                    ),
                ],
                None => vec![
                    Field::styled(key.clone(), Style::Info),
                    Field::styled("remove", Style::Danger),
                    Field::new(Value::Null),
                ],
            };
            Ok(row)
        })
        .collect()
}

```

### Core Architecture Module: `cli/src/commands/state/util.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

use std::collections::HashMap;
use std::fs::File;
use std::io::{Read, Write};
use std::path::Path;

use anyhow::{Context, anyhow};
use base64::alphabet::URL_SAFE;
use base64::engine::{Engine, GeneralPurpose, GeneralPurposeConfig};
use bytes::Bytes;
use comfy_table::{Cell, Table};
use itertools::Itertools;
use serde_json::Value;

use restate_admin_rest_model::services::ModifyServiceStateRequest;
use restate_cli_util::c_warn;
use restate_cli_util::ui::console::StyledTable;
use restate_types::invocation::ServiceType;
use restate_types::state_mut::StateMutationVersion;

use crate::cli_env::CliEnv;
use crate::clients::datafusion_helpers::get_state_keys;
use crate::clients::{AdminClient, AdminClientInterface, ClientError, DataFusionHttpClient};
use crate::error::RestateCliError;

pub(crate) async fn get_current_state(
    env: &CliEnv,
    service: &str,
    key: &str,
    scope: Option<&str>,
    allow_missing_service: bool,
) -> anyhow::Result<HashMap<String, Bytes>> {
    //
    // 0. require that this is a keyed service
    //
    let client = AdminClient::new(env).await?;
    let missing_service = match client.get_service(service).await?.into_body().await {
        Ok(service_meta) => match service_meta.ty {
            ServiceType::VirtualObject | ServiceType::Workflow => None,
            ServiceType::Service => {
                return Err(RestateCliError::bad_input(format!(
                    "{service} is a service: only virtual objects and workflows have state"
                ))
                .into());
            }
        },
        // continue as it is reasonable to get state for a deleted service
        Err(ClientError::Api(err)) if allow_missing_service && err.http_status_code == 404 => {
            Some(err)
        }
        Err(err) => return Err(err.into()),
    };

    //
    // 1. get the key-value pairs
    //
    let sql_client = DataFusionHttpClient::from(client);
    let user_state = get_state_keys(&sql_client, service, Some(key), scope)
        .await?
        .into_values()
        .next()
        .unwrap_or_default();

    if let Some(err) = missing_service {
        // Without any leftover state, the unknown service is the actual failure.
        if user_state.is_empty() {
            return Err(ClientError::Api(err).into());
        }
        c_warn!(
            "This service does not exist in the registry; it may have been deleted, or never existed"
        )
    }

    Ok(user_state)
}

pub(crate) async fn update_state(
    env: &CliEnv,
    expected_version: Option<String>,
    service: &str,
    service_key: &str,
    scope: Option<&str>,
    new_state: HashMap<String, Bytes>,
) -> anyhow::Result<()> {
    let req = ModifyServiceStateRequest {
        version: expected_version,
        new_state,
        object_key: service_key.to_string(),
        scope: scope.map(str::to_owned),
    };

    let client = AdminClient::new(env).await?;
    client
        .patch_state(service, req)
        .await?
        .into_success_status()
        .await?;

    Ok(())
}

/// The `restate state get` command that shows the state of the given key.
pub(crate) fn state_get_command(service: &str, key: &str, scope: Option<&str>) -> String {
    match scope {
        Some(scope) => format!("restate state get {service} {key} --scope {scope}"),
        None => format!("restate state get {service} {key}"),
    }
}

pub(crate) fn compute_version(user_state: &HashMap<String, Bytes>) -> String {
    let kvs: Vec<(Bytes, Bytes)> = user_state
        .iter()
        .map(|(k, v)| (Bytes::from(k.clone()), v.clone()))
        .collect();
    StateMutationVersion::from_user_state(&kvs).into_inner()
}

pub(crate) fn as_json(state: HashMap<String, Bytes>, binary_values: bool) -> anyhow::Result<Value> {
    let current_state_json: HashMap<String, Value> = state
        .into_iter()
        .map(|(k, v)| {
            bytes_as_json(v, binary_values)
                .context(format!("unable to convert the value of state key \"{k}\" to JSON. Pass --binary to render it as a base64 string instead"))
                .map(|v| (k, v))
        })
        .try_collect()?;

    serde_json::to_value(current_state_json).context("unable to create a JSON object.")
}

pub(crate) fn from_json(json: Value, binary_value: bool) -> anyhow::Result<HashMap<String, Bytes>> {
    let modified_state: HashMap<String, Bytes> = json
        .as_object()
        .expect("cli bug this must be an object")
        .into_iter()
        .map(|(k, v)| {
            let binary = json_value_as_bytes(v, binary_value);

            binary.map(|v| (k.clone(), v))
        })
        .try_collect()?;

    Ok(modified_state)
}

fn bytes_as_json(value: Bytes, binary_values: bool) -> anyhow::Result<Value> {
    let json: Value = if binary_values {
        let b64 = GeneralPurpose::new(&URL_SAFE, GeneralPurposeConfig::default()).encode(value);
        serde_json::to_value(b64).context("unable to convert bytes to string")?
    } else {
        serde_json::from_slice(&value).context("unable to convert a value to json")?
    };

    Ok(json)
}

/// convert a JSON value to bytes. If the original value was base64 encoded (binary_value = true)
/// then, the value will be a json string of the form " ... base64 encoded ... ", and it would be converted
/// to bytes by decoding the string.
/// if binary_value = false, we use serde json to decode this value.
fn json_value_as_bytes(value: &Value, binary_value: bool) -> anyhow::Result<Bytes> {
    let raw = if binary_value {
        base64_json_value_str_as_bytes(value)?
    } else {
        serde_json::to_vec(&value).context("unable to convert a JSON value back to bytes")?
    };

    Ok(Bytes::from(raw))
}

/// convert a JSON string value i.e. "abcde121==" that represents a base64 string
/// into a raw bytes (base64 decoded)
fn base64_json_value_str_as_bytes(value: &Value) -> anyhow::Result<Vec<u8>> {
    let str = value
        .as_str()
        .ok_or_else(|| anyhow!("unexpected non string value with binary mode"))?;

    GeneralPurpose::new(&URL_SAFE, GeneralPurposeConfig::default())
        .decode(str)
        .context("unable to decode a base64 value")
}

pub(crate) fn write_json_file(path: &Path, json: Value) -> anyhow::Result<()> {
    let current_json =
        serde_json::to_string_pretty(&json).context("Failed to serialize to JSON")?;

    let mut file = File::create(path).context("Failed to create a temp file")?;
    file.write_all(current_json.as_bytes())
        .context("Failed to write to file")?;
    file.sync_all()
        .context("unable to flush the file to disk")?;

    Ok(())
}

pub(crate) fn read_json_file(path: &Path) -> anyhow::Result<Value> {
    let mut file = File::open(path).context("Unable to open the file for reading")?;
    let mut json_str = String::new();
    file.read_to_string(&mut json_str)
        .context("Unable to read back the content of the file")?;

    let value: Value = serde_json::from_str(&json_str).context("Failed parsing JSON")?;

    if value.is_object() {
        Ok(value)
    } else {
        Err(anyhow!("expected to read back a JSON object"))
    }
}

pub(crate) fn pretty_print_json(value: &Value) -> anyhow::Result<Table> {
    let mut table = Table::new_styled();
    table.set_styled_header(vec!["KEY", "VALUE"]);

    let object = pretty_print_json_object(value)?;

    for (k, v) in object {
        table.add_row(vec![Cell::new(k), Cell::new(v)]);
    }

    Ok(table)
}

pub(crate) fn pretty_print_json_object(value: &Value) -> anyhow::Result<HashMap<String, String>> {
    assert!(value.is_object());

    let value = value
        .as_object()
        .expect("cli bug, this needs to be an object");

    value
        .into_iter()
        .map(|(k, v)| {
            let pretty_val =
                serde_json::to_string_pretty(v).context("unable convert a value to JSON")?;
            Ok((k.clone(), pretty_val))
        })
        .try_collect()
}

```

### Core Architecture Module: `cli/src/commands/vqueues/describe.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

use anyhow::Result;
use chrono::{DateTime, Local};
use cling::prelude::*;
use serde::Deserialize;

use restate_cli_util::c_eprintln;
use restate_cli_util::ui::watcher::Watch;
use restate_types::vqueues::VQueueId;

use super::{optional_str, optional_time, time};
use crate::cli_env::CliEnv;
use crate::clients::DataFusionHttpClient;
use crate::ui::fmt::{Field, Formatter, IfEmpty, IncludeFormatting, OutputFormatter};

/// Show a virtual queue and the invocations in it
///
/// Shows the queue's service, scope, limit key and lock (the `Object/key` a virtual object
/// queue is for), its counters, and one row per entry with its status, attempts and stage:
/// inbox (waiting to run), running, suspended, paused or finished.
#[derive(Run, Parser, Collect, Clone)]
#[cling(run = "run_describe")]
#[command(after_help = after_help!(
    examples: [
        "restate vqueues describe vq_11FXYJ7NW9jx5RWxXgKQR3GcJu7ASG3XB1 --newest-first",
    ],
    learn_more: "https://docs.restate.dev/services/flow-control",
))]
#[clap(visible_alias = "get")]
pub struct Describe {
    /// Virtual queue id (`vq_...`), as shown by `restate vqueues list`
    vqueue_id: VQueueId,

    /// Show at most this many entries
    #[clap(long, default_value = "100")]
    limit: usize,

    /// Order entries by queue sequence number, highest (most recently enqueued) first
    #[clap(long, default_value = "false")]
    newest_first: bool,

    #[clap(flatten)]
    watch: Watch,
}

#[derive(Debug, Deserialize)]
struct VQueueEntryRow {
    entry_id: String,
    // NULL from Restate 1.8.2 where the server doesn't recognize the value.
    entry_kind: Option<String>,
    stage: Option<String>,
    status: Option<String>,
    has_lock: bool,
    created_at: DateTime<Local>,
    num_attempts: u32,
    deployment: Option<String>,
}

pub async fn run_describe(State(env): State<CliEnv>, opts: &Describe) -> Result<()> {
    opts.watch.run(|| describe(&env, opts)).await
}

async fn describe(env: &CliEnv, opts: &Describe) -> Result<()> {
    let client = DataFusionHttpClient::new(env).await?;
    let queue = super::get_vqueue(&client, &opts.vqueue_id).await?;

    let order_clause = if opts.newest_first {
        "ORDER BY sequence_number DESC"
    } else {
        ""
    };

    let entries: Vec<VQueueEntryRow> = client
        .run_json_query(format!(
            "SELECT entry_id, entry_kind, stage, status, has_lock, created_at, num_attempts, \
             deployment FROM sys_vqueues WHERE id = '{}' \
            {order_clause} LIMIT {}",
            opts.vqueue_id, opts.limit
        ))
        .await?;

    let mut f = Formatter::new();
    f.title("📜", "Virtual Queue Information");
    f.detail(
        "vqueue",
        [
            ("id", Field::new(queue.id.as_str())),
            ("service", optional_str(queue.service_name.as_deref())),
            ("scope", optional_str(queue.scope.as_deref())),
            ("limit_key", optional_str(queue.limit_key.as_deref())),
            ("lock", optional_str(queue.lock_name.as_deref())),
            ("active", Field::new(queue.is_active)),
            ("paused", Field::new(queue.queue_is_paused)),
            ("created_at", time(queue.created_at)),
            ("last_enqueued_at", optional_time(queue.last_enqueued_at)),
            ("last_started_at", optional_time(queue.last_start_at)),
            ("last_attempted_at", optional_time(queue.last_attempt_at)),
            ("last_finished_at", optional_time(queue.last_finish_at)),
        ],
    );

    f.title("📊", "Entry Counts");
    f.table(
        "entry_counts",
        &["inbox", "running", "suspended", "paused", "finished"],
        [[
            Field::new(queue.num_inbox),
            Field::new(queue.num_running),
            Field::new(queue.num_suspended),
            Field::new(queue.num_paused),
            Field::new(queue.num_finished),
        ]],
        IfEmpty::Nothing,
    );

    f.title("📥", "Entries");
    let rows = entries.iter().map(|entry| {
        [
            Field::new(entry.entry_id.as_str()),
            optional_str(entry.entry_kind.as_deref()),
            optional_str(entry.stage.as_deref()),
            optional_str(entry.status.as_deref()),
            Field::new(entry.has_lock),
            Field::new(entry.num_attempts),
            time(entry.created_at),
            optional_str(entry.deployment.as_deref()),
        ]
    });
    f.table(
        "entries",
        &[
            "entry_id",
            "kind",
            "stage",
            "status",
            "has_lock",
            "attempts",
            "created_at",
            "deployment",
        ],
        rows,
        IfEmpty::Say("No entries found."),
    );
    if let Some(entry) = entries
        .iter()
        .find(|e| e.entry_kind.as_deref() == Some("invocation"))
    {
        f.next_step(
            &format!("restate invocations describe {}", entry.entry_id),
            "inspect the invocation's status, progress, and journal",
            IncludeFormatting::Yes,
        );
    }

    let total_entries = queue.num_inbox
        + queue.num_running
        + queue.num_suspended
        + queue.num_paused
        + queue.num_finished;
    c_eprintln!("Showing {}/{} entries.", entries.len(), total_entries);
    f.finish()
}

```

### Core Architecture Module: `cli/src/commands/vqueues/list.rs`
```
// Copyright (c) 2023 - 2026 Restate Software, Inc., Restate GmbH.
// All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

use anyhow::Result;
use cling::prelude::*;

use restate_cli_util::ui::watcher::Watch;

use super::{VQUEUE_COLUMNS, VQueueRow, optional_str};
use crate::cli_env::CliEnv;
use crate::clients::DataFusionHttpClient;
use crate::ui::fmt::{Field, Formatter, IfEmpty, IncludeFormatting, OutputFormatter};

/// List virtual queues, with how many invocations each has waiting, running, suspended, ...
#[derive(Run, Parser, Collect, Clone)]
#[cling(run = "run_list")]
#[command(after_help = after_help!(
    examples: [
        "restate vqueues list --json",
    ],
    learn_more: "https://docs.restate.dev/services/flow-control",
))]
#[clap(visible_alias = "ls")]
pub struct List {
    /// Show at most this many virtual queues; the others are left out
    #[clap(long, default_value = "100")]
    limit: usize,

    #[clap(flatten)]
    watch: Watch,
}

pub async fn run_list(State(env): State<CliEnv>, opts: &List) -> Result<()> {
    opts.watch.run(|| list(&env, opts)).await
}

async fn list(env: &CliEnv, opts: &List) -> Result<()> {
    let client = DataFusionHttpClient::new(env).await?;
    let rows: Vec<VQueueRow> = client
        .run_json_query(format!(
            "SELECT {VQUEUE_COLUMNS} FROM sys_vqueue_meta LIMIT {}",
            opts.limit
        ))
        .await?;

    let table_rows: Vec<Vec<Field>> = rows
        .iter()
        .map(|row| {
            vec![
                Field::new(row.id.as_str()),
                optional_str(row.service_name.as_deref()),
                optional_str(row.scope.as_deref()),
                optional_str(row.limit_key.as_deref()),
                optional_str(row.lock_name.as_deref()),
                Field::new(row.queue_is_paused),
                Field::new(row.num_inbox),
                Field::new(row.num_running),
                Field::new(row.num_suspended),
                Field::new(row.num_paused),
                Field::new(row.num_finished),
            ]
        })
        .collect();

    let mut f = Formatter::new();
    f.table(
        "vqueues",
        &[
            "id",
            "service",
            "scope",
            "limit_key",
            "lock",
            "queue_paused",
            "inbox",
            "running",
            "suspended",
            "paused_entries",
            "finished",
        ],
        &table_rows,
        IfEmpty::Say("No virtual queues found."),
    );
    if let Some(row) = rows.first() {
        f.next_step(
            &format!("restate vqueues describe {}", row.id),
            "see the queue's entries",
            IncludeFormatting::Yes,
        );
    }
    f.finish()
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6177** (2026-12-04): **[Metadata] Decode metadata store values off the async worker**
  *Symptoms*: ### Problem  Stability: `MetadataStoreClient::get` decodes the value inline on an async worker. For a large schema, such as 50 to 71 MB on a 3-node cluster, the decode takes more than a second. The worker's other tasks wait meanwhile, and the failure detector, which allows 1 s (10 ticks of 100 ms), declares healthy peers dead. #6173 stops idle checks from reading unchanged values. Reads that real changes cause remain, such as a node fetching a new schema version from the metadata store after a deployment registration, when its peers do not deliver it in time.  ### Change  On a multi-threaded runtime, `MetadataStoreClient::get` decodes in `block_in_place`, so the other tasks of that worker move to another thread meanwhile. On a current-thread runtime, and outside a runtime, the decode runs inline as before.  ### Not changed  - Metadata received from peers is still decoded where the network layer receives it. - `block_in_place` panics in a `LocalSet` on a multi-threaded runtime. Restate spawns local tasks only on its current-thread runtimes, where the decode stays inline. `spawn_blocking` would avoid this, at the cost of `Send + 'static` bounds on `get`.  ### Testing  - `cargo nextest run` for restate-core, restate-metadata-store, restate-metadata-providers, restate-metadata-server, restate-bifrost and restate-admin: 160 passed, with #6173 below. `cargo clippy --all-features --all-targets -D warnings` on the four metadata crates and `cargo fmt --check` are clean. - End to end, 

- **Issue #6173** (2026-12-04): **[Metadata] Stop idle checks from fetching and decoding unchanged metadata**
  *Symptoms*: ### Problem  Stability: on a 3-node cluster with a 50 to 71 MB schema, the failure detector declares healthy nodes dead up to 52 times an hour. Each false failover moves partition leaders back and forth and reseals logs.  When a node has heard of no metadata change for `metadata-update-interval` (10 s plus up to 30% jitter), its metadata update task fetches the item from the metadata store. For the schema, `MetadataStoreClient::get` fetches the whole value and decodes it inline on an async worker, even when the version has not changed. At 71 MB the slowest read took 1.56 s, longer than the failure detector's 1 s (10 ticks of 100 ms). The gaps between failovers seen by one node fall on multiples of about 12 s, the idle check's rhythm. On the same cluster, the slowest read was 0.08 s when the schema was 5.4 MB.  A local 3-node cluster built from main reproduces it: with 334 deployments of 131 KB and each node capped at 0.25 CPU, an idle schema read takes 1.2 s, and nodes stalled 107 and 111 times in two 10-minute runs. 193 of those 218 stalls came within 50 ms of a schema read completing. This change brought that to 0 (see Testing).  ### Change  **Idle checks read the version first** (`update_task.rs`). When the only reason to read is that the node has been idle, the task calls `get_version` and fetches the value only if the metadata store has a newer version. Every other reason (first start, a version observed from a peer) still fetches the value, and so does a failed `get_ver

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

### Incident Patch 1: `dbfc3e36` (2026-12-04)
**Commit Message**: [Memory] Grow a local pool by the deficit within its upper bound (#6172)

* [Memory] Grow a local pool by the deficit within its upper bound

LocalMemoryPool::try_reserve grows its capacity by the deficit only,
but checked capacity + size against the upper bound. With capacity kept
from earlier, released leases, it refused requests that
check_out_of_memory deems feasible, and reserve then waited for a
release that never comes when nothing is in flight. An invocation
replay stopped forever at the first entry larger than the bound minus
the capacity it already held.

* Address review: overflow-free bound check, mixed in-flight test, release note sections

* Tighten comment on LocalMemoryPool::try_reserve bound check

**File**: `crates/memory/src/local_pool.rs` (modified, +54/-3)
```diff
@@ -31,7 +31,6 @@
 use std::fmt;
 use std::future::Future;
 use std::num::NonZeroUsize;
-use std::ops::Add;
 use std::pin::Pin;
 use std::sync::Arc;
 use std::sync::atomic::{AtomicUsize, Ordering};
@@ -218,8 +217,11 @@ impl LocalMemoryPool {
         if available < size {
             // Need additional memory from the global pool.
             let deficit = size - available;
-            let capacity = self.local_capacity.size();
-            if capacity.add(ByteCount::from(size)) > self.upper_bound {
+            let capacity = self.local_capacity.size().as_usize();
+            // Check `deficit`, not `size`: `available` is already part of `capacity`, and this
+            // bound must match `check_out_of_memory` so `reserve` never waits with nothing in
+            // flight.
+            if deficit > self.upper_bound.as_usize().saturating_sub(capacity) {
                 return None;
             }
             if !self.local_capacity.try_grow(deficit) {
@@ -670,6 +672,55 @@ mod tests {
         drop(lease2);
     }
 
+    /// Capacity kept from an earlier, already released lease counts toward a larger request:
+    /// only the deficit is grown, so only the deficit counts against the upper bound.
+    #[tokio::test]
+    async fn reserve_grows_from_retained_capacity_up_to_upper_bound() {
+        let global = pool(10000);
+        let mut budget =
+            LocalMemoryPool::new(global.clone(), global.empty_lease(), bc(0), nzb(200));
+
+        drop(budget.try_reserve(150).unwrap());
+        assert_eq!(budget.local_capacity(), 150);
+        assert_eq!(budget.in_flight(), 0);
+
+        let lease = budget
+            .try_reserve(180)
+            .expect("150 retained + 30 grown fits under 200");
+        assert_eq!(budget.local_capacity(), 180);
+        drop(lease);
+
+        assert!(budget.try_reserve(201).is_none());
+
+        // Nothing is in flight, so a refused but feasible reserve would wait forever.
+        let lease = tokio::time::timeout(std::time::Duration::from_secs(1), budget.reserve(200, 0))
+            .await
+            .expect("reserve must not wait when no lease is in flight")
+            .unwrap();
+        assert_eq!(budget.local_capacity(), 200);
+        drop(lease);
+        drop(budget);
+
+        // Part of the retained capacity in flight, part free.
+        let mut budget =
+            LocalMemoryPool::new(global.clone(), global.empty_lease(), bc(0), nzb(200));
+        drop(budget.try_reserve(150).unwrap());
+        let held = budget.try_reserve(50).unwrap();
+        assert_eq!(budget.available(), 100);
+
+        assert!(budget.try_reserve(151).is_none());
+        let lease = budget
+            .try_reserve(150)
+            .expect("50 in flight + 100 free + 50 grown fits under 200");
+        assert_eq!(budget.local_capacity(), 200);
+        assert_eq!(budget.in_flight(), 200);
+
+        drop(lease);
+        drop(held);
+        drop(budget);
+        assert_eq!(global.used().as_usize(), 0);
+    }
+
     #[test]
     fn initial_local_capacity() {
         let global = pool(1000);
```

**File**: `release-notes/unreleased/invoker-replay-large-entry.md` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+# Retrying an invocation with large journal entries no longer hangs
+
+## Bug Fix
+
+### What Changed
+
+An attempt that replays a journal with several large entries no longer stops partway through.
+
+### Why This Matters
+
+Such an attempt could stop sending the journal to the deployment and wait forever, without an error
+and without its inactivity or abort timeout firing. It happened when an entry was larger than the
+memory left in the invocation's budget after earlier large entries, even though the entry was within
+`worker.invoker.per-invocation-memory-limit`. The invocation stayed `running`, and every new
+attempt, including after a leader change, stopped at the same entry.
+
+### Impact on Users
+
+Invocations stuck this way recover on their next attempt after upgrading.
+
+### Migration Guidance
+
+None.
```

---

### Incident Patch 2: `368dfeca` (2026-12-04)
**Commit Message**: [Types] Add an order-preserving fixed-width base62 codec

Adds an ordered chunk codec to `base62_util` for the upcoming compact, sortable `BlobId` text.

`encode_ordered_base62` reads a chunk of 1 to 16 bytes as a big-endian integer and writes it in the standard `0-9A-Za-z` alphabet, left-padded with `0` to a fixed width; `decode_ordered_base62` reverses it. For chunks of one size, byte order equals ASCII text order, so keys built from several chunks sort the same as bytes and as text.

- `ordered_base62_len` is the exact width (the smallest `w` with `62^w >= 256^bytes`). The legacy `ceil(bits / 6)` is too small for some sizes, such as 12 bytes.
- Decoding accepts only the encoder's output: it rejects wrong lengths, bytes outside the alphabet, and values that do not fit in `N` bytes.
- Unsupported chunk sizes fail to compile, and neither direction allocates.
- The legacy ID helpers and their output are unchanged. `base62_util` is now public, so the `id_encoding` benchmarks measure the production codec against upstream `base62` and the legacy helpers.

Per 5- to 14-byte chunk, encoding takes 4.3–8.4 ns and decoding 3.5–9.1 ns (Criterion, pinned cores).

**File**: `crates/types/benches/id_encoding.rs` (modified, +238/-2)
```diff
@@ -9,9 +9,18 @@
 // by the Apache License, Version 2.0.
 
 use std::fmt::Write;
+use std::hint::black_box;
 
-use criterion::{Criterion, criterion_group, criterion_main};
+use criterion::measurement::WallTime;
+use criterion::{BenchmarkGroup, BenchmarkId, Criterion, criterion_group, criterion_main};
+use rand::rngs::SmallRng;
+use rand::{RngExt, SeedableRng};
 
+use restate_types::base62_util::{
+    base62_encode_fixed_width_u64, base62_encode_fixed_width_u128, decode_ordered_base62,
+    encode_ordered_base62, ordered_base62_len,
+};
+use restate_types::errors::IdDecodeError;
 use restate_types::identifiers::AwakeableIdentifier;
 use restate_types::identifiers::InvocationId;
 use restate_types::identifiers::ResourceId;
@@ -49,10 +58,237 @@ pub fn id_encoding(c: &mut Criterion) {
     });
 }
 
+/// Inputs per corpus. A power of two, so `% CORPUS_LEN` on the cursor compiles to a mask.
+const CORPUS_LEN: usize = 1024;
+
+/// A deterministic corpus of `N`-byte chunks, built outside the timed loops.
+///
+/// Boundary values first (zero, the maximum, around 62^k, 10·62^k and 36·62^k), then seeded random
+/// chunks. One in four random chunks has leading zero bytes, so digit counts vary.
+struct Corpus<const N: usize> {
+    chunks: Vec<[u8; N]>,
+    /// The chunks as big-endian integers, for the upstream and legacy encoders.
+    values: Vec<u128>,
+    /// The chunks' ordered text, `ordered_base62_len(N)` bytes each, back to back.
+    texts: Vec<u8>,
+}
+
+impl<const N: usize> Corpus<N> {
+    const WIDTH: usize = ordered_base62_len(N);
+
+    fn new() -> Self {
+        let max = u128::MAX >> (128 - 8 * N);
+        let mut values = vec![0, max];
+        let mut power = Some(1u128);
+        while let Some(p) = power.filter(|p| *p <= max) {
+            for step in [1, 10, 36] {
+                if let Some(v) = p.checked_mul(step) {
+                    values.extend([v - 1, v, v.saturating_add(1)]);
+                }
+            }
+            power = p.checked_mul(62);
+        }
+        values.retain(|v| *v <= max);
+
+        let mut rng = SmallRng::seed_from_u64(0x62 + N as u64);
+        while values.len() < CORPUS_LEN {
+            let mut chunk = [0; 16];
+            let leading_zeros = match rng.random_range(0..4) {
+                0 => rng.random_range(1..=N),
+                _ => 0,
+            };
+            rng.fill(&mut chunk[16 - N + leading_zeros..]);
+            values.push(u128::from_be_bytes(chunk));
+        }
+
+        let chunks: Vec<[u8; N]> = values
+            .iter()
+            .map(|v| v.to_be_bytes()[16 - N..].try_into().unwrap())
+            .collect();
+        let mut texts = vec![0; Self::WIDTH * CORPUS_LEN];
+        for (i, chunk) in chunks.iter().enumerate() {
+            encode_ordered_base62(chunk, &mut texts[i * Self::WIDTH..][..Self::WIDTH]);
+        }
+        Self {
+            chunks,
+            values,
+            texts,
+        }
+    }
+
+    fn text(&self, i: usize) -> &[u8] {
+        &self.texts[i * Self::WIDTH..][..Self::WIDTH]
+    }
+
+    fn ordered_encode(&self, group: &mut BenchmarkGroup<'_, WallTime>) {
+        group.bench_function(BenchmarkId::from_parameter(N), |b| {
+            let mut buf = [0; 22];
+            let out = &mut buf[..Self::WIDTH];
+            let mut i = 0;
+            b.iter(|| {
+                encode_ordered_base62(black_box(&self.chunks[i]), out);
+                black_box(&*out);
+                i = (i + 1) % CORPUS_LEN;
+            })
+        });
+    }
+
+    fn ordered_decode(&self, group: &mut BenchmarkGroup<'_, WallTime>) {
+        group.bench_function(BenchmarkId::from_parameter(N), |b| {
+            let mut i = 0;
+            b.iter(|| {
+                let text = black_box(self.text(i));
+                i = (i + 1) % CORPUS_LEN;
+                decode_ordered_base62::<N>(text)
+            })
+        });
+    }
+
+    /// Decoding malformed text: a missing character, a byte outside the alphabet, and a value
+    /// too large for `N` bytes. The inputs are corrupted copies of the corpus.
+    fn ordered_decode_reject(&self, group: &mut BenchmarkGroup<'_, WallTime>) {
+        use IdDecodeError::{Codec, Format, Length};
+
+        let width = Self::WIDTH;
+        let corrupt = |at: usize, byte: u8| {
+            let mut texts = self.texts.clone();
+            for text in texts.chunks_exact_mut(width) {
+                text[at] = byte;
+            }
+            texts
+        };
+        let cases = [
+            ("length", self.texts.clone(), width - 1, Length),
+            ("invalid-char", corrupt(width - 1, b'-'), width, Codec),
+            ("overflow", corrupt(0, b'z'), width, Format),
+        ];
+        for (name, texts, len, error) in cases {
+            let text = |i: usize| &texts[i * width..][..len];
+            for i in 0..CORPUS_LEN {
+                assert_eq!(decode_ordered_base62::<N>(text(i)), Err(error.clone()));
+            }
+            group.bench_
```

**File**: `crates/types/src/base62_util.rs` (modified, +368/-2)
```diff
@@ -8,11 +8,41 @@
 // the Business Source License, use of this software will be governed
 // by the Apache License, Version 2.0.
 
-//! Note: We use base62 [0-9a-zA-Z], that's why we use encode_alternative functions on
-//! base62 crate. Otherwise, by default it uses [0-9A-Za-z].
+//! Fixed-width base62 text for identifiers.
+//!
+//! The module has two independent facilities.
+//!
+//! **Legacy ID helpers** ([`base62_encode_fixed_width_u64`], [`base62_encode_fixed_width_u128`],
+//! [`base62_max_length_for_type`]) write the text of the existing resource IDs. They use the
+//! *alternative* alphabet `0-9a-zA-Z` and encode the integer after a numeric `to_be()` swap, so
+//! the text does not sort like the number. The swap depends on the host's byte order (a byte
+//! reversal on little-endian hosts, a no-op on big-endian ones); every target we build for is
+//! little-endian. Their output is part of the ID format: do not change it.
+//!
+//! **Ordered chunk codec** ([`ordered_base62_len`], [`encode_ordered_base62`],
+//! [`decode_ordered_base62`]) turns a chunk of 1 to 16 bytes into fixed-width text that sorts like
+//! the bytes. The chunk is read as a big-endian unsigned integer, written in the *standard*
+//! alphabet `0-9A-Za-z`, and left-padded with `0`:
+//!
+//! ```text
+//!  chunk (5 bytes)         value        text (7 characters)
+//!  00 00 00 00 3d   ->     61       ->  "000000z"
+//!  00 00 00 00 3e   ->     62       ->  "0000010"
+//!  ff ff ff ff ff   ->     2^40 - 1 ->  "JMAIjoV"
+//! ```
+//!
+//! For chunks of one size, raw-byte order equals ASCII string order. Big-endian bytes compare like
+//! their values. Equal-width numerals also compare like their values, digit by digit from the most
+//! significant one. And the alphabet is in ASCII order (`0` < `9` < `A` < `Z` < `a` < `z`), so
+//! comparing characters compares digits. Without the padding, `"10"` (62) would sort before `"z"`
+//! (61). Concatenated fixed-width chunks keep the property, so a key built from several chunks
+//! sorts the same as bytes and as text. This is case-sensitive bytewise collation, not
+//! locale-aware sorting.
 
 use std::{mem::size_of, num::NonZeroU128};
 
+use crate::errors::IdDecodeError;
+
 const BITS_PER_BASE62_CHAR: usize = 6;
 const BITS_PER_BYTE: usize = 8;
 
@@ -119,3 +149,339 @@ pub fn base62_encode_fixed_width_u128(i: u128, out: &mut [u8]) -> usize {
 pub const fn base62_max_length_for_type<T>() -> usize {
     (size_of::<T>() * BITS_PER_BYTE).div_ceil(BITS_PER_BASE62_CHAR)
 }
+
+/// Number of characters [`encode_ordered_base62`] writes for a chunk of `bytes` bytes.
+///
+/// The width is exact: the smallest `w` with `62^w >= 256^bytes`, so every chunk fits and none
+/// wastes a character. For example 5 → 7, 8 → 11, 12 → 17, 14 → 19 and 16 → 22.
+/// [`base62_max_length_for_type`]'s `ceil(bits / 6)` is not such a bound: it gives 16 for 12 bytes.
+///
+/// # Panics
+///
+/// If `bytes` is not in `1..=16`. In a const context this is a compile error.
+pub const fn ordered_base62_len(bytes: usize) -> usize {
+    assert!(
+        1 <= bytes && bytes <= 16,
+        "ordered base62 supports chunks of 1..=16 bytes"
+    );
+    // The width is the digit count of the largest chunk, 256^bytes - 1, since
+    // 62^w >= 256^bytes <=> 62^w > 256^bytes - 1. The shift avoids overflowing at 16 bytes.
+    let mut rest = u128::MAX >> (128 - 8 * bytes);
+    let mut width = 1;
+    while rest >= BASE as u128 {
+        rest /= BASE as u128;
+        width += 1;
+    }
+    width
+}
+
+/// Writes `bytes` into `out` as fixed-width base62 text that sorts like the bytes.
+///
+/// The chunk is read as a big-endian unsigned integer, written in the standard alphabet
+/// `0-9A-Za-z`, and left-padded with `0` to exactly [`ordered_base62_len`]`(N)` characters, so
+/// every byte of `out` is overwritten. `N` must be in `1..=16`: other sizes do not compile.
+/// Does not allocate.
+///
+/// # Panics
+///
+/// If `out.len() != ordered_base62_len(N)`.
+///
+/// # Example
+///
+/// ```
+/// use restate_types::base62_util::{
+///     decode_ordered_base62, encode_ordered_base62, ordered_base62_len,
+/// };
+///
+/// let mut text = [0; ordered_base62_len(5)];
+/// encode_ordered_base62(&[0, 0, 0, 0, 62], &mut text);
+/// assert_eq!(&text, b"0000010");
+/// assert_eq!(decode_ordered_base62::<5>(&text), Ok([0, 0, 0, 0, 62]));
+/// ```
+///
+/// Unsupported chunk sizes are rejected at compile time:
+///
+/// ```compile_fail,E0080
+/// # use restate_types::base62_util::encode_ordered_base62;
+/// encode_ordered_base62(&[0; 17], &mut [0; 23]);
+/// ```
+pub fn encode_ordered_base62<const N: usize>(bytes: &[u8; N], out: &mut [u8]) {
+    // A const block, so an unsupported `N` fails the build instead of panicking.
+    let width = const { ordered_base62_len(N) };
+    assert_eq!(out.len(), width, "output length for {N}-byte chunks");
+
+    // Right-align the chunk: its big-endian value, with no host-endian swap.
+    let mut be_byt
```

**File**: `crates/types/src/lib.rs` (modified, +1/-1)
```diff
@@ -12,7 +12,6 @@
 
 pub mod limit_key;
 
-mod base62_util;
 mod id_util;
 mod locking;
 mod macros;
@@ -26,6 +25,7 @@ pub mod cluster;
 pub mod cluster_state;
 pub mod health;
 
+pub mod base62_util;
 pub mod blob;
 pub mod cluster_marker;
 pub mod config;
```

---

### Incident Patch 3: `112e372b` (2026-12-04)
**Commit Message**: [UI] Updating Restate UI to v1.1.13 published at https://github.com/restatedev/restate-web-ui/releases/download/v1.1.13/ui-v1.1.13.tar (#6178)

Co-authored-by: restatedev-web-ui[bot] <350330018+restatedev-web-ui[bot]@users.noreply.github.com>

**File**: `Cargo.lock` (modified, +2/-2)
```diff
@@ -9433,8 +9433,8 @@ dependencies = [
 
 [[package]]
 name = "restate-web-ui"
-version = "1.1.12"
-source = "git+https://github.com/restatedev/restate-web-ui-crate?tag=v1.1.12#ab946db4c2ce2a94a2c1b756bb82e7f5fd62878e"
+version = "1.1.13"
+source = "git+https://github.com/restatedev/restate-web-ui-crate?tag=v1.1.13#faa823c66cc1099d2951f30f74b548f29f0783f3"
 
 [[package]]
 name = "restate-worker"
```

**File**: `crates/admin/Cargo.toml` (modified, +1/-1)
```diff
@@ -40,7 +40,7 @@ restate-util-time = { workspace = true }
 restate-types = { workspace = true }
 restate-util-string = { workspace = true }
 restate-wal-protocol = { workspace = true }
-restate-web-ui = { git = "https://github.com/restatedev/restate-web-ui-crate", optional = true, version = "1.1.12", tag = "v1.1.12" }
+restate-web-ui = { git = "https://github.com/restatedev/restate-web-ui-crate", optional = true, version = "1.1.13", tag = "v1.1.13" }
 
 ahash = { workspace = true }
 anyhow = { workspace = true }
```

#### Recent Merged Pull Requests:
- **PR #6180** (2026-12-04): [PartitionStore] Stop reporting the v2 delete-journal perf metrics twice (@MohamedBassem)
- **PR #6178** (2026-12-04): [Restate UI] Update to v1.1.13 (@restatedev-web-ui[bot])
- **PR #6177** (closed): [Metadata] Decode metadata store values off the async worker (@rielas)
- **PR #6176** (2026-12-04): [storage-query] List the partition stores' blobs in sys_blob (@AhmedSoliman)
- **PR #6175** (2026-12-04): [storage-query] Name the blob holding a journal entry's content (@AhmedSoliman)
- **PR #6173** (closed): [Metadata] Stop idle checks from fetching and decoding unchanged metadata (@rielas)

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

## X. [Memory] Grow a local pool by the deficit within its upper bound

**RULE**:
When implementing operations in `crates/memory/src/local_pool.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in restatedev/restate. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dbfc3e36`: [Memory] Grow a local pool by the deficit within its upper bound. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/memory/src/local_pool.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            let capacity = self.local_capacity.size().as_usize();
            // Check `deficit`, not `size`: `available` is already part of `capacity`, and this
            // bound must match `check_out_of_memory` so `reserve` never waits with nothing in
            // flight.
            if deficit > self.upper_bound.as_usize().saturating_sub(capacity) {
    /// Capacity kept from an earlier, already released lease counts toward a larger request:
    /// only the deficit is grown, so only the deficit counts against the upper bound.
    #[tokio::test]
    async fn reserve_grows_from_retained_capacity_up_to_upper_bound() {
        let global = pool(10000);
        let mut budget =
            LocalMemoryPool::new(global.clone(), global.empty_lease(), bc(0), nzb(200));

        drop(budget.try_reserve(150).unwrap());
        assert_eq!(budget.local_capacity(), 150);
        assert_eq!(budget.in_flight(), 0);

        let lease = budget
            .try_reserve(180)
            .expect("150 retained + 30 grown fits under 200");
        assert_eq!(budget.local_capacity(), 180);
        drop(lease);

        assert!(budget.try_reserve(201).is_none());

        // Nothing is in flight,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::ops::Add;
            let capacity = self.local_capacity.size();
            if capacity.add(ByteCount::from(size)) > self.upper_bound {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dbfc3e36` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
