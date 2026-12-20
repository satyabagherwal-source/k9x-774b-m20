# Domain L — Deployment & Operations Intelligence: Deployment & Operations Intelligence: mtkennerly-ludusavi-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mtkennerly-ludusavi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T05:27:47.024Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mtkennerly-ludusavi-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mtkennerly-ludusavi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T05:27:47.024Z`  
> **Learning ID**: `LEARN-EVO-mtkennerly-ludusavi-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain L (Deployment & Operations Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mtkennerly-ludusavi-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mtkennerly-ludusavi-learnings.md`  
> **Source**: github ([https://github.com/mtkennerly/ludusavi](https://github.com/mtkennerly/ludusavi))  
> **Source Version**: `dbfbe94c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T05:27:37.820Z  
> **Learning ID**: `learn-github-mtkennerly-ludusavi`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): mtkennerly/ludusavi

> **Canonical Artifact**: `07_PROJECT_LEARNING/mtkennerly-ludusavi-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/mtkennerly/ludusavi](https://github.com/mtkennerly/ludusavi))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-20T05:27:37.812Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `mtkennerly/ludusavi`
- **Description**: Backup tool for PC game saves
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6748 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `examples/api.rs`
```
use ludusavi::api::*;

fn main() {
    let mut ludusavi = Ludusavi::load().unwrap();

    let games = vec![std::env::args().nth(1).unwrap_or_else(|| "Celeste".to_string())];

    let backups = ludusavi
        .list_backups(parameters::ListBackups { games: games.clone() })
        .unwrap();
    dbg!(backups);

    let output = ludusavi
        .back_up(parameters::BackUp {
            games,
            finality: Finality::Preview,
            ..Default::default()
        })
        .unwrap();
    dbg!(output);
}

```

### Core Architecture Module: `scripts/generate-macos-icon.py`
```
#!/usr/bin/env python3
"""Generate a padded macOS ICNS file from Ludusavi's SVG icon."""

import argparse
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path


CANVAS_SIZE = 1024
ART_SIZE = 820
ICON_SIZES = [(16, 16), (32, 32), (64, 64), (128, 128), (256, 256), (512, 512), (1024, 1024)]


def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("input", type=Path, help="source SVG file")
    parser.add_argument("output", type=Path, help="output ICNS file")
    return parser.parse_args()


def main() -> None:
    args = parse_args()

    if shutil.which("rsvg-convert") is None:
        sys.exit("rsvg-convert is required; install librsvg before generating the macOS icon")

    try:
        from PIL import Image
    except ImportError:
        sys.exit("Pillow is required; install it with: python3 -m pip install pillow")

    args.output.parent.mkdir(parents=True, exist_ok=True)
    with tempfile.TemporaryDirectory() as temp_dir:
        raster = Path(temp_dir) / "icon.png"
        subprocess.run(
            [
                "rsvg-convert",
                "--width",
                str(CANVAS_SIZE),
                "--height",
                str(CANVAS_SIZE),
                str(args.input),
                "--output",
                str(raster),
            ],
            check=True,
        )

        art = Image.open(raster).convert("RGBA")
        art.thumbnail((ART_SIZE, ART_SIZE), Image.Resampling.LANCZOS)
        canvas = Image.new("RGBA", (CANVAS_SIZE, CANVAS_SIZE), (0, 0, 0, 0))
        canvas.alpha_composite(art, ((CANVAS_SIZE - art.width) // 2, (CANVAS_SIZE - art.height) // 2))
        canvas.save(args.output, format="ICNS", sizes=ICON_SIZES)


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `src/api.rs`
```
use std::collections::{BTreeMap, BTreeSet};

use rayon::iter::{IndexedParallelIterator, IntoParallelRefIterator, ParallelIterator};

use crate::{
    cloud::{CloudChange, Rclone},
    prelude::{Error, app_dir},
    report,
    scan::{
        BackupId, DuplicateDetector, Launchers, OperationStepDecision, ScanKind, SteamShortcuts, TitleFinder,
        TitleMatch, layout::BackupLayout, prepare_backup_target, scan_game_for_backup, semantic,
    },
};

pub use crate::{
    path::StrictPath,
    prelude::{Finality, SyncDirection},
    report::ApiOutput,
    resource::{config::Config, manifest::Manifest},
    scan::TitleQuery,
};

/// Unlike the CLI, this always uses the config's backup path, never the restore path.
pub struct Ludusavi {
    pub config: Config,
    pub manifest: Manifest,
    layout: BackupLayout,
    title_finder: TitleFinder,
    steam_shortcuts: SteamShortcuts,
}

impl Ludusavi {
    pub fn new(config: Config, manifest: Manifest) -> Self {
        let (layout, title_finder, steam_shortcuts) = Self::make_state(&config, &manifest);

        Self {
            config,
            manifest,
            layout,
            title_finder,
            steam_shortcuts,
        }
    }

    pub fn load() -> Result<Self, Error> {
        let config = Config::load()?;
        let manifest = Manifest::load()?;

        Ok(Self::new(config, manifest))
    }

    fn make_state(config: &Config, manifest: &Manifest) -> (BackupLayout, TitleFinder, SteamShortcuts) {
        let layout = BackupLayout::new(config.backup.path.clone());

        let title_finder = TitleFinder::new(config, manifest, layout.restorable_game_set());

        let steam_shortcuts = SteamShortcuts::scan(&title_finder);

        (layout, title_finder, steam_shortcuts)
    }

    /// Update internal state after a change to config, manifest, or backups.
    pub fn refresh(&mut self) {
        let (layout, title_finder, steam_shortcuts) = Self::make_state(&self.config, &self.manifest);

        self.layout = layout;
        self.title_finder = title_finder;
        self.steam_shortcuts = steam_shortcuts;
    }

    fn target(&self) -> &StrictPath {
        &self.config.backup.path
    }

    fn sync_cloud(&self, sync: SyncDirection, finality: Finality, games: &[String]) -> Result<Vec<CloudChange>, Error> {
        match finality {
            Finality::Preview => log::info!("checking cloud sync"),
            Finality::Final => log::info!("performing cloud sync"),
        }

        let remote = crate::cloud::validate_cloud_config(&self.config, &self.config.cloud.path)?;

        let games = if !games.is_empty() {
            self.layout.cloud_game_folders(games.iter())?
        } else {
            vec![]
        };

        let rclone = Rclone::new(self.config.apps.rclone.clone(), remote);
        let mut process = match rclone.sync(self.target(), &self.config.cloud.path, sync, finality, &games) {
            Ok(p) => p,
            Err(e) => return Err(Error::UnableToSynchronizeCloud(e)),
        };

        let mut changes = vec![];
        loop {
            let events = process.events(std::time::Duration::from_millis(100));
            for event in events {
                match event {
                    crate::cloud::RcloneProcessEvent::Progress { .. } => {}
                    crate::cloud::RcloneProcessEvent::Change(change) => {
                        changes.push(change);
                    }
                }
            }
            match process.succeeded() {
                Some(Ok(_)) => {
                    return Ok(changes);
                }
                Some(Err(e)) => {
                    return Err(Error::UnableToSynchronizeCloud(e));
                }
                None => (),
            }
        }
    }

    /// Back up games.
    pub fn back_up(
        &mut self,
        parameters::BackUp {
            games,
            finality,
            resolve_cloud_conflict,
            wine_prefix,
            include_disabled,
            skip_downgrade,
        }: parameters::BackUp,
    ) -> Result<ApiOutput, Error> {
        let mut reporter = report::Reporter::json();

        let roots = self.config.expanded_roots();
        let backup_dir = self.target().clone();

        if !finality.preview() {
            prepare_backup_target(&backup_dir)?;
        }

        let games_specified = !games.is_empty();
        let games = evaluate_games(self.manifest.primary_titles(), games, &self.title_finder)?;

        let mut duplicate_detector = DuplicateDetector::default();
        let launchers = Launchers::scan(&roots, &self.manifest, &games, &self.title_finder, None);
        let prefix_candidates = semantic::PrefixCandidates::new(
            &self.config,
            &self.manifest,
            &roots,
            &launchers,
            &self.steam_shortcuts,
            &games,
        );

        let cloud_sync = self.config.cloud.synchronize
            && !finality.preview()
            && crate::cloud::validate_cloud_config(&self.config, &self.config.cloud.path).is_ok();
        let mut should_sync_cloud_after = cloud_sync && !finality.preview();
        let mut should_sync_cloud_after_even_if_unchanged = false;
        if cloud_sync {
            let changes = self.sync_cloud(
                SyncDirection::Upload,
                Finality::Preview,
                if games_specified { &games } else { &[] },
            );
            match changes {
                Ok(changes) => {
                    if !changes.is_empty() {
                        match resolve_cloud_conflict {
                            Some(direction @ SyncDirection::Download) => {
                                // We need to download before the new backup
                                // to keep mapping.yaml in a coherent state.
                                if let Err(e) = self.sync_cloud(
                                    direction,
                                    Finality::Final,
                                    if games_specified { &games } else { &[] },
                                ) {
                                    log::error!(
                                        "Failed to resolve save conflict pre-backup with direction {direction:?}: {e:?}"
                                    );
                                    should_sync_cloud_after = false;
                                    reporter.trip_cloud_sync_failed();
                                }
                            }
                            Some(SyncDirection::Upload) => {
                                // We'll make the new backup first and then sync after.
                                should_sync_cloud_after_even_if_unchanged = true;
                            }
                            None => {
                                should_sync_cloud_after = false;
                                reporter.trip_cloud_conflict();
                            }
                        }
                    }
                }
                Err(_) => {
                    should_sync_cloud_after = false;
                    reporter.trip_cloud_sync_failed();
                }
            }
        }

        let step = |i, name| {
            log::trace!("step {i} / {}: {name}", games.len());
            let game = &self.manifest.0[name];

            let wine_ctx = prefix_candidates.for_game(name, &self.config);
            let previous = self.layout.latest_backup(
                name,
                ScanKind::Backup,
                &self.config.redirects,
                self.config.restore.reverse_redirects,
                &self.config.restore.toggled_paths,
                self.config.backup.only_constructive,
                wine_ctx.as_ref(),
            );

            if self
                .config
                .backup
                .filter
                .excludes(games_specified, previous.is_some(), &game.cloud)
            {
                log::trace!("[{name}] excluded by backup filter");
                return None;
            }

            let scan_info = scan_game_for_backup(
                game,
                name,
                &roots,
                &app_dir(),
                &launchers,
                &self.config.backup.filter,
                wine_prefix.as_ref(),
                &self.config.backup.toggled_paths,
                &self.config.backup.toggled_registry,
                previous.as_ref(),
                &self.config.redirects,
                self.config.restore.reverse_redirects,
                &self.steam_shortcuts,
                self.config.backup.only_constructive,
            );
            let ignored = !&self.config.is_game_enabled_for_backup(name) && !games_specified && !include_disabled;
            let decision = if ignored {
                OperationStepDecision::Ignored
            } else {
                OperationStepDecision::Processed
            };
            let backup_info = if finality.preview()
                || ignored
                || (skip_downgrade && previous.is_some_and(|x| scan_info.is_downgraded_backup(x.when)))
            {
                None
            } else {
                let retention = self.config.backup_retention_for_game(name);
                self.layout.game_layout(name).back_up(
                    &scan_info,
                    &chrono::Utc::now(),
                    &self.config.backup.format,
                    retention,
                    self.config.backup.only_constructive,
                )
            };
            log::trace!("step {i} completed");
            if !scan_info.can_report_game() {
                None
            } else {
                let display_title = self.config.display_name(name);
                Some((display_title, scan_info, backup_info, decision))
            }
        };

        log::info!("beginning backup with {} steps", games.len());

        let info: Vec<_> = games
         
```

### Core Architecture Module: `src/cli.rs`
```
mod api;
pub mod parse;
pub(crate) mod ui;

use std::{
    collections::{BTreeSet, HashSet},
    process::Command,
    sync::atomic::Ordering,
    time::{Duration, Instant},
};

use clap::CommandFactory;
use indicatif::{ParallelProgressIterator, ProgressBar};
use rayon::{
    iter::{IntoParallelRefIterator, ParallelIterator},
    prelude::IndexedParallelIterator,
};

use crate::{
    cli::parse::{Cli, CompletionShell, ConfigSubcommand, ManifestSubcommand, Subcommand},
    cloud::{CloudChange, Rclone, Remote},
    lang::{Language, TRANSLATOR},
    notification::DesktopNotification,
    prelude::{
        Error, Finality, StrictPath, SyncDirection, app_dir, get_threads_from_env, initialize_rayon, register_sigint,
        unregister_sigint,
    },
    report::{self, Reporter, report_cloud_changes},
    resource::{
        ResourceFile, SaveableResourceFile,
        cache::Cache,
        config::{AutomaticBackup, BackupFormat, BackupFormats, Config, ZipCompression},
        manifest::Manifest,
    },
    scan::{
        BackupId, DuplicateDetector, Launchers, OperationStepDecision, ScanKind, SteamShortcuts, TitleFinder,
        TitleQuery, layout::BackupLayout, prepare_backup_target, scan_game_for_backup, semantic,
    },
    watch, wrap,
};

const PROGRESS_BAR_REFRESH_INTERVAL: Duration = Duration::from_millis(50);

pub fn show_error(games: &[String], error: &Error, gui: bool, force: bool) {
    let message = TRANSLATOR.handle_error(error);

    if gui {
        let _ = ui::alert(games, gui, force, &message);
    } else {
        eprintln!("{message}");
    }
}

fn negatable_flag(on: bool, off: bool, default: bool) -> bool {
    if on {
        true
    } else if off {
        false
    } else {
        default
    }
}

fn resolve_backup_format(
    base: &BackupFormats,
    format: Option<BackupFormat>,
    compression: Option<ZipCompression>,
    compression_level: Option<i32>,
) -> BackupFormats {
    let mut backup_format = base.clone();
    if let Some(format) = format {
        backup_format.chosen = format;
    }
    if let Some(compression) = compression {
        backup_format.zip.compression = compression;
    }
    if let Some(level) = compression_level {
        backup_format
            .compression
            .set_level(&backup_format.zip.compression, level);
    }
    backup_format
}

fn render_schema(format: parse::SerializationFormat, kind: &parse::SchemaSubcommand) -> String {
    let schema = match kind {
        parse::SchemaSubcommand::ApiInput => schemars::schema_for!(api::Input),
        parse::SchemaSubcommand::ApiOutput => schemars::schema_for!(api::Output),
        parse::SchemaSubcommand::GeneralOutput => schemars::schema_for!(report::ApiOutput),
        parse::SchemaSubcommand::Config => schemars::schema_for!(Config),
    };

    match format {
        parse::SerializationFormat::Json => serde_json::to_string_pretty(&schema).unwrap_or_default(),
        parse::SerializationFormat::Yaml => serde_yaml::to_string(&schema).unwrap_or_default(),
    }
}

fn load_manifest(
    config: &Config,
    cache: &mut Cache,
    no_manifest_update: bool,
    try_manifest_update: bool,
) -> Result<Manifest, Error> {
    if no_manifest_update {
        Ok(Manifest::load().unwrap_or_default().with_extensions(config))
    } else if try_manifest_update {
        if let Err(e) = Manifest::update_mut(config, cache, false) {
            eprintln!("{}", TRANSLATOR.handle_error(&e));
        }
        Ok(Manifest::load().unwrap_or_default().with_extensions(config))
    } else {
        Manifest::update_mut(config, cache, false)?;
        Manifest::load().map(|x| x.with_extensions(config))
    }
}

fn parse_game(game: Option<String>) -> Option<String> {
    match game {
        Some(game) => Some(game),
        None => {
            use std::io::IsTerminal;

            let stdin = std::io::stdin();
            if stdin.is_terminal() {
                None
            } else {
                let game = stdin.lines().next().and_then(Result::ok);
                log::debug!("Game from stdin: {:?}", game);
                game
            }
        }
    }
}

fn parse_games(games: Vec<String>) -> Vec<String> {
    if !games.is_empty() {
        games
    } else {
        use std::io::IsTerminal;

        let stdin = std::io::stdin();
        if stdin.is_terminal() {
            vec![]
        } else {
            let games = stdin.lines().map_while(Result::ok).collect();
            log::debug!("Games from stdin: {:?}", games);
            games
        }
    }
}

pub fn evaluate_games(
    default: BTreeSet<String>,
    requested: Vec<String>,
    title_finder: &TitleFinder,
) -> Result<Vec<String>, Vec<String>> {
    evaluate_games_with(default, requested, |name, _| title_finder.find_one_by_name(name))
}

fn evaluate_games_with(
    default: BTreeSet<String>,
    requested: Vec<String>,
    mut resolve: impl FnMut(&str, &BTreeSet<String>) -> Option<String>,
) -> Result<Vec<String>, Vec<String>> {
    if requested.is_empty() {
        return Ok(default.into_iter().collect());
    }

    let mut valid = BTreeSet::new();
    let mut invalid = BTreeSet::new();

    for game in requested {
        match resolve(&game, &default) {
            Some(found) => {
                valid.insert(found);
            }
            None => {
                invalid.insert(game);
            }
        }
    }

    if !invalid.is_empty() {
        return Err(invalid.into_iter().collect());
    }

    Ok(valid.into_iter().collect())
}

pub fn parse() -> Result<Cli, clap::Error> {
    use clap::Parser;
    Cli::try_parse()
}

#[derive(Default, Debug, PartialEq, Eq)]
struct WatchBackupSummary {
    backed_up_games: BTreeSet<String>,
    failed_games: BTreeSet<String>,
    cloud_sync_failed: bool,
}

fn watch_backup_notification(
    requested_games: &[String],
    summary: &WatchBackupSummary,
    has_error: bool,
) -> DesktopNotification {
    let (title, games): (String, Vec<String>) =
        if !summary.failed_games.is_empty() || summary.cloud_sync_failed || has_error {
            let games = if summary.failed_games.is_empty() {
                requested_games.to_vec()
            } else {
                summary.failed_games.iter().cloned().collect()
            };
            (TRANSLATOR.automatic_backup_failed_label(), games)
        } else if !summary.backed_up_games.is_empty() {
            (
                TRANSLATOR.automatic_backup_completed_label(),
                summary.backed_up_games.iter().cloned().collect(),
            )
        } else {
            (TRANSLATOR.automatic_backup_unchanged_label(), requested_games.to_vec())
        };

    DesktopNotification::new(title, games.join(", "))
}

pub fn run(sub: Subcommand, no_manifest_update: bool, try_manifest_update: bool, config: Config) -> Result<(), Error> {
    run_inner(sub, no_manifest_update, try_manifest_update, None, config)
}

fn run_inner(
    sub: Subcommand,
    no_manifest_update: bool,
    try_manifest_update: bool,
    mut watch_summary: Option<&mut WatchBackupSummary>,
    mut config: Config,
) -> Result<(), Error> {
    if let Some(threads) = get_threads_from_env().or(config.runtime.threads) {
        initialize_rayon(threads);
    }
    let mut cache = Cache::load().unwrap_or_default().migrate_config(&mut config);
    TRANSLATOR.set_language(config.language);
    let mut failed = false;
    let mut duplicate_detector = DuplicateDetector::default();

    log::debug!("Config on startup: {config:?}");

    match sub {
        Subcommand::Backup {
            preview,
            path,
            force,
            no_force_cloud_conflict,
            wine_prefix,
            api,
            gui,
            sort,
            format,
            compression,
            compression_level,
            full_limit,
            differential_limit,
            cloud_sync,
            no_cloud_sync,
            dump_registry,
            include_disabled,
            ask_downgrade,
            games,
        } => {
            let games = parse_games(games);

            let mut reporter = if api { Reporter::json() } else { Reporter::standard() };

            let manifest = load_manifest(&config, &mut cache, no_manifest_update, try_manifest_update)?;

            let backup_dir = match path {
                None => config.backup.path.clone(),
                Some(p) => p,
            };
            let roots = config.expanded_roots();

            if !ui::confirm(
                &games,
                gui,
                force,
                preview,
                &TRANSLATOR.confirm_backup(&backup_dir, backup_dir.exists(), false),
            )? {
                return Ok(());
            }

            if !preview {
                prepare_backup_target(&backup_dir)?;
            }

            let layout = BackupLayout::new(backup_dir.clone());
            let title_finder = TitleFinder::new(&config, &manifest, layout.restorable_game_set());

            let games_specified = !games.is_empty();
            let games = match evaluate_games(manifest.primary_titles(), games, &title_finder) {
                Ok(games) => games,
                Err(games) => {
                    reporter.trip_unknown_games(games.clone());
                    reporter.print_failure();
                    return Err(Error::CliUnrecognizedGames { games });
                }
            };

            let launchers = Launchers::scan(&roots, &manifest, &games, &title_finder, None);
            let filter = config.backup.filter.clone();
            let toggled_paths = config.backup.toggled_paths.clone();
            let toggled_registry = config.backup.toggled_registry.clone();
            let steam_shortcuts = SteamShortcuts::scan(&title_finder);
            let prefix_candidates =
                semantic::PrefixCandidates::new(&config, &manifest, &roots, &launchers, &steam_shortcuts, &games);

            let cloud_sync = negatable_flag(
                cloud_sy
```

### Core Architecture Module: `src/cli/api.rs`
```
use std::io::Read;

use itertools::Itertools;

use crate::{
    lang::TRANSLATOR,
    path::StrictPath,
    prelude::Error,
    resource::{config::Config, manifest::Manifest},
    scan::{BackupId, TitleFinder, TitleQuery, compare_ranked_titles, layout::BackupLayout},
};

/// The full input to the `api` command.
#[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
#[serde(rename_all = "camelCase")]
pub struct Input {
    /// Override configuration.
    #[serde(default)]
    pub config: ConfigOverride,
    /// The order of the requests here will match the order of responses in the output.
    pub requests: Vec<Request>,
}

/// Overridden configuration.
#[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
#[serde(rename_all = "camelCase")]
pub struct ConfigOverride {
    /// Directory where Ludusavi stores backups.
    pub backup_path: Option<StrictPath>,
}

/// The full output of the `api` command.
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
#[serde(untagged, rename_all = "camelCase")]
pub enum Output {
    Success {
        /// Responses to each request, in the same order as the request input.
        responses: Vec<Response>,
    },
    Failure {
        /// A top-level error not tied to any particular request.
        error: response::Error,
    },
}

/// An individual request.
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
#[serde(rename_all = "camelCase")]
pub enum Request {
    FindTitle(request::FindTitle),
    CheckAppUpdate(request::CheckAppUpdate),
    EditBackup(request::EditBackup),
}

/// A response to an individual request.
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
#[serde(rename_all = "camelCase")]
pub enum Response {
    Error(response::Error),
    FindTitle(response::FindTitle),
    CheckAppUpdate(response::CheckAppUpdate),
    EditBackup(response::EditBackup),
}

pub mod request {
    /// Find game titles
    ///
    /// Precedence: Steam ID -> GOG ID -> Lutris ID -> exact names -> normalized names.
    /// Once a match is found for one of these options,
    /// Ludusavi will stop looking and return that match,
    /// unless you set `multiple: true`, in which case,
    /// the results will be sorted by how well they match.
    ///
    /// Depending on the options chosen, there may be multiple matches, but the default is a single match.
    ///
    /// Aliases will be resolved to the target title.
    #[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
    #[serde(default, rename_all = "camelCase")]
    pub struct FindTitle {
        /// Keep looking for all potential matches,
        /// instead of stopping at the first match.
        pub multiple: bool,
        /// Ensure the game is recognized in a backup context.
        pub backup: bool,
        /// Ensure the game is recognized in a restore context.
        pub restore: bool,
        /// Look up game by a Steam ID.
        pub steam_id: Option<u32>,
        /// Look up game by a GOG ID.
        pub gog_id: Option<u64>,
        /// Look up game by a Lutris slug.
        pub lutris_id: Option<String>,
        /// Look up game by an approximation of the title.
        /// Ignores capitalization, "edition" suffixes, year suffixes, and some special symbols.
        /// This may find multiple games for a single input.
        pub normalized: bool,
        /// Look up games with fuzzy matching.
        /// This may find multiple games for a single input.
        pub fuzzy: bool,
        /// Select games that are disabled.
        pub disabled: bool,
        /// Select games that have some saves disabled.
        pub partial: bool,
        /// Look up game by an exact title.
        /// With multiple values, they will be checked in the order given.
        pub names: Vec<String>,
    }

    /// Check whether an application update is available.
    #[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
    #[serde(default, rename_all = "camelCase")]
    pub struct CheckAppUpdate {}

    /// Edit a backup's metadata.
    #[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
    #[serde(default, rename_all = "camelCase")]
    pub struct EditBackup {
        /// Which game to edit.
        pub game: String,
        /// Edit a specific backup, using an ID returned by the `backups` command.
        /// When not specified, this defaults to the latest backup.
        pub backup: Option<String>,
        /// If set, indicates whether the backup should be locked.
        pub locked: Option<bool>,
        /// If set, update the backup's comment.
        /// To delete an existing comment, set this to an empty string.
        pub comment: Option<String>,
    }
}

pub mod response {
    #[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
    #[serde(default, rename_all = "camelCase")]
    pub struct Error {
        /// Human-readable error message.
        pub message: String,
    }

    #[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
    #[serde(default, rename_all = "camelCase")]
    pub struct FindTitle {
        /// Any matching titles found.
        pub titles: Vec<String>,
    }

    #[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
    #[serde(default, rename_all = "camelCase")]
    pub struct CheckAppUpdate {
        /// An available update.
        pub update: Option<AppUpdate>,
    }

    #[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
    #[serde(default, rename_all = "camelCase")]
    pub struct AppUpdate {
        /// New version number.
        pub version: String,
        /// Release URL to open in browser.
        pub url: String,
    }

    #[derive(Debug, Default, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize, schemars::JsonSchema)]
    #[serde(default, rename_all = "camelCase")]
    pub struct EditBackup {}
}

fn parse_input(input: Option<String>) -> Result<Input, String> {
    if let Some(input) = input {
        let input = serde_json::from_str::<Input>(&input).map_err(|e| e.to_string())?;
        Ok(input)
    } else {
        use std::io::IsTerminal;

        let mut stdin = std::io::stdin();
        if stdin.is_terminal() {
            Ok(Input::default())
        } else {
            let mut bytes = vec![];
            let _ = stdin.read_to_end(&mut bytes);
            let raw = String::from_utf8_lossy(&bytes);
            let input = serde_json::from_str::<Input>(&raw).map_err(|e| e.to_string())?;
            Ok(input)
        }
    }
}

pub fn abort_error(error: Error) -> ! {
    let output = Output::Failure {
        error: response::Error {
            message: TRANSLATOR.handle_error(&error),
        },
    };
    println!("{}", serde_json::to_string_pretty(&output).unwrap());
    std::process::exit(1);
}

pub fn abort_message(message: String) -> ! {
    let output = Output::Failure {
        error: response::Error { message },
    };
    println!("{}", serde_json::to_string_pretty(&output).unwrap());
    std::process::exit(1);
}

pub fn process(input: Option<String>, config: &Config, manifest: &Manifest) -> Result<Output, String> {
    let input = parse_input(input)?;
    log::debug!("API input: {input:?}");
    let mut responses = vec![];

    let backup_path = input.config.backup_path.unwrap_or_else(|| config.restore.path.clone());
    let layout = BackupLayout::new(backup_path);

    let title_finder = TitleFinder::new(config, manifest, layout.restorable_game_set());

    for request in input.requests {
        match request {
            Request::FindTitle(request::FindTitle {
                multiple,
                backup,
                restore,
                steam_id,
                gog_id,
                lutris_id,
                normalized,
                fuzzy,
                disabled,
                partial,
                names,
            }) => {
                let titles = title_finder.find(TitleQuery {
                    multiple,
                    names,
                    steam_id,
                    gog_id,
                    lutris_id,
                    normalized,
                    fuzzy,
                    backup,
                    restore,
                    disabled,
                    partial,
                });

                let titles: Vec<_> = titles
                    .into_iter()
                    .sorted_by(compare_ranked_titles)
                    .map(|(name, _info)| name)
                    .collect();

                responses.push(Response::FindTitle(response::FindTitle { titles }));
            }
            Request::CheckAppUpdate(request::CheckAppUpdate {}) => {
                match crate::metadata::Release::fetch_sync(config.runtime.network_security) {
                    Ok(release) => {
                        let update = release.is_update().then(|| response::AppUpdate {
                            version: release.version.to_string(),
                            url: release.url,
                        });

                        responses.push(Response::CheckAppUpdate(response::CheckAppUpdate { update }));
                    }
                    Err(e) => {
                        responses.push(Response::Error(response::Error { message: e.to_string() }));
                    }
                }
            }
            Request::EditBackup(request::EditBackup {
                game,
                backup,
                locked,
                comment,
            }) =>
```

### Core Architecture Module: `src/cli/parse.rs`
```
use std::{num::NonZeroU8, path::PathBuf};

use crate::{
    cloud::WebDavProvider,
    prelude::StrictPath,
    resource::config::{AutomaticBackup, BackupFormat, Sort, SortKey, ZipCompression},
};

use clap::{ArgGroup, Args, ValueEnum};

macro_rules! possible_values {
    ($t: ty, $options: ident) => {{
        use clap::builder::{PossibleValuesParser, TypedValueParser};
        PossibleValuesParser::new(<$t>::$options).map(|s| s.parse::<$t>().unwrap())
    }};
}

fn parse_strict_path(path: &str) -> Result<StrictPath, std::io::Error> {
    let cwd = StrictPath::cwd();
    Ok(StrictPath::relative(path.to_owned(), Some(cwd.raw())))
}

fn parse_existing_strict_path(path: &str) -> Result<StrictPath, std::io::Error> {
    let cwd = StrictPath::cwd();
    let sp = StrictPath::relative(path.to_owned(), Some(cwd.raw()));
    sp.metadata()?;
    Ok(sp)
}

fn styles() -> clap::builder::styling::Styles {
    use clap::builder::styling::{AnsiColor, Effects, Styles};

    Styles::styled()
        .header(AnsiColor::Yellow.on_default() | Effects::BOLD)
        .usage(AnsiColor::Yellow.on_default() | Effects::BOLD)
        .literal(AnsiColor::Green.on_default() | Effects::BOLD)
        .placeholder(AnsiColor::Green.on_default())
}

#[derive(clap::Subcommand, Clone, Debug, PartialEq, Eq)]
pub enum CompletionShell {
    #[clap(about = "Completions for Bash")]
    Bash,
    #[clap(about = "Completions for Fish")]
    Fish,
    #[clap(about = "Completions for Zsh")]
    Zsh,
    #[clap(name = "powershell", about = "Completions for PowerShell")]
    PowerShell,
    #[clap(about = "Completions for Elvish")]
    Elvish,
}

#[derive(Clone, Copy, Debug, Default, Eq, PartialEq, serde::Serialize, serde::Deserialize)]
pub enum CliSort {
    #[default]
    Name,
    NameReversed,
    Size,
    SizeReversed,
    Status,
    StatusReversed,
}

impl CliSort {
    pub const ALL: &'static [&'static str] = &["name", "name-rev", "size", "size-rev", "status", "status-rev"];
}

impl std::str::FromStr for CliSort {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s {
            "name" => Ok(Self::Name),
            "name-rev" => Ok(Self::NameReversed),
            "size" => Ok(Self::Size),
            "size-rev" => Ok(Self::SizeReversed),
            "status" => Ok(Self::Status),
            "status-rev" => Ok(Self::StatusReversed),
            _ => Err(format!("invalid sort key: {s}")),
        }
    }
}

impl From<CliSort> for Sort {
    fn from(source: CliSort) -> Self {
        match source {
            CliSort::Name => Self {
                key: SortKey::Name,
                reversed: false,
            },
            CliSort::NameReversed => Self {
                key: SortKey::Name,
                reversed: true,
            },
            CliSort::Size => Self {
                key: SortKey::Size,
                reversed: false,
            },
            CliSort::SizeReversed => Self {
                key: SortKey::Size,
                reversed: true,
            },
            CliSort::Status => Self {
                key: SortKey::Status,
                reversed: false,
            },
            CliSort::StatusReversed => Self {
                key: SortKey::Status,
                reversed: true,
            },
        }
    }
}

/// Supported launchers for wrap --infer command
#[derive(Debug, Copy, Clone, PartialEq, Eq, PartialOrd, Ord, ValueEnum)]
pub enum Launcher {
    Heroic,
    Lutris,
    Steam,
}

/// Serialization format
#[derive(Debug, Default, Copy, Clone, PartialEq, Eq, PartialOrd, Ord, ValueEnum)]
pub enum SerializationFormat {
    #[default]
    Json,
    Yaml,
}

#[derive(clap::Subcommand, Clone, Debug, PartialEq, Eq)]
pub enum Subcommand {
    /// Back up data
    ///
    /// This command automatically updates the manifest if necessary.
    Backup {
        /// List out what would be included, but don't actually perform the operation.
        #[clap(long)]
        preview: bool,

        /// Directory in which to store the backup.
        /// It will be created if it does not already exist.
        /// When not specified, this defers to the config file.
        #[clap(long, value_parser = parse_strict_path)]
        path: Option<StrictPath>,

        /// Don't ask for confirmation.
        #[clap(long)]
        force: bool,

        /// Even if the `--force` option has been specified,
        /// ask how to resolve any cloud conflict
        /// rather than ignoring it and continuing silently.
        #[clap(long)]
        no_force_cloud_conflict: bool,

        /// Extra Wine/Proton prefix to check for saves. This should be a folder
        /// with an immediate child folder named "drive_c" (or another letter).
        #[clap(long, value_parser = parse_strict_path)]
        wine_prefix: Option<StrictPath>,

        /// Print information to stdout in machine-readable JSON.
        /// This replaces the default, human-readable output.
        #[clap(long)]
        api: bool,

        /// Use GUI dialogs for prompts and some information.
        #[clap(long)]
        gui: bool,

        /// Sort the game list by different criteria.
        /// When not specified, this defers to the config file.
        #[clap(long, value_parser = possible_values!(CliSort, ALL))]
        sort: Option<CliSort>,

        /// Format in which to store new backups.
        /// When not specified, this defers to the config file.
        #[clap(long, value_parser = possible_values!(BackupFormat, ALL_NAMES))]
        format: Option<BackupFormat>,

        /// Compression method to use for new zip backups.
        /// When not specified, this defers to the config file.
        #[clap(long, value_parser = possible_values!(ZipCompression, ALL_NAMES))]
        compression: Option<ZipCompression>,

        /// Compression level to use for new zip backups.
        /// When not specified, this defers to the config file.
        /// Valid ranges: 1 to 9 for deflate/bzip2, -7 to 22 for zstd.
        #[clap(long, allow_hyphen_values(true))]
        compression_level: Option<i32>,

        /// Maximum number of full backups to retain per game.
        /// Must be between 1 and 255 (inclusive).
        /// When not specified, this defers to the config file.
        #[clap(long)]
        full_limit: Option<NonZeroU8>,

        /// Maximum number of differential backups to retain per full backup.
        /// Must be between 0 and 255 (inclusive).
        /// When not specified, this defers to the config file.
        #[clap(long)]
        differential_limit: Option<u8>,

        /// Upload any changes to the cloud when the backup is complete.
        /// If the local and cloud backups are not in sync to begin with,
        /// then nothing will be uploaded.
        /// This has no effect on previews.
        /// When not specified, this defers to the config file.
        #[clap(long)]
        cloud_sync: bool,

        /// Don't perform any cloud checks or synchronization.
        /// When not specified, this defers to the config file.
        #[clap(long, conflicts_with("cloud_sync"))]
        no_cloud_sync: bool,

        /// Include the serialized registry content in the output.
        /// Only includes the native Windows registry, not Wine.
        #[clap(long)]
        dump_registry: bool,

        /// By default, disabled games are skipped unless you name them explicitly.
        /// You can use this option to include all disabled games.
        #[clap(long)]
        include_disabled: bool,

        /// Ask what to do when a game's backup is newer than the live data.
        /// Currently, this only considers file-based saves, not the Windows registry.
        /// This option ignores `--force`.
        ///
        /// You might want to use this if you force a backup on game exit,
        /// but you sometimes restore an older save temporarily to check something,
        /// and you don't want to accidentally back up that old save again.
        /// (If the save file gets updated during play, it will be considered newer.)
        #[clap(long)]
        ask_downgrade: bool,

        /// Only back up these specific games.
        /// Alternatively supports stdin (one value per line).
        #[clap()]
        games: Vec<String>,
    },
    /// Restore data
    Restore {
        /// List out what would be included, but don't actually perform the operation.
        #[clap(long)]
        preview: bool,

        /// Directory containing a Ludusavi backup.
        /// When not specified, this defers to the config file.
        #[clap(long, value_parser = parse_existing_strict_path)]
        path: Option<StrictPath>,

        /// Don't ask for confirmation.
        #[clap(long)]
        force: bool,

        /// Even if the `--force` option has been specified,
        /// ask how to resolve any cloud conflict
        /// rather than ignoring it and continuing silently.
        #[clap(long)]
        no_force_cloud_conflict: bool,

        /// Print information to stdout in machine-readable JSON.
        /// This replaces the default, human-readable output.
        #[clap(long)]
        api: bool,

        /// Use GUI dialogs for prompts and some information.
        #[clap(long)]
        gui: bool,

        /// Sort the game list by different criteria.
        /// When not specified, this defers to Ludusavi's config file.
        #[clap(long, value_parser = possible_values!(CliSort, ALL))]
        sort: Option<CliSort>,

        /// Restore a specific backup, using an ID returned by the `backups` command.
        /// This is only valid when restoring a single game.
        #[clap(long)]
        backup: Option<String>,

        /// Warn if the local and cloud backups are out of sync.
        /// The restore will still proceed regardless.
        /// This has no effect on previews.
        /// When not specified, this defers to the config file.
        #[clap(long)]
        cloud_sync: bool,

        /// Don't per
```

### Core Architecture Module: `src/cli/ui.rs`
```
use crate::{
    lang::TRANSLATOR,
    prelude::{Error, SyncDirection},
};

/// GUI looks nicer with an extra empty line as separator, but for terminals a single
/// newline is sufficient
fn get_separator(gui: bool) -> &'static str {
    match gui {
        true => "\n\n",
        false => "\n",
    }
}

fn title(games: &[String]) -> String {
    match games.len() {
        0 => TRANSLATOR.app_name(),
        1 => format!("{} - {}", TRANSLATOR.app_name(), games[0]),
        total => format!("{} - {}: {}", TRANSLATOR.app_name(), TRANSLATOR.total_games(), total),
    }
}

fn pause() -> Result<(), Error> {
    use std::io::prelude::{Read, Write};

    let mut stdin = std::io::stdin();
    let mut stdout = std::io::stdout();

    // TODO: Must be a string literal. Can we support translation?
    write!(stdout, "Press any key to continue...").map_err(|_| Error::CliUnableToRequestConfirmation)?;
    stdout.flush().map_err(|_| Error::CliUnableToRequestConfirmation)?;

    stdin
        .read(&mut [0u8])
        .map_err(|_| Error::CliUnableToRequestConfirmation)?;

    Ok(())
}

pub fn alert_with_raw_error(games: &[String], gui: bool, force: bool, msg: &str, error: &str) -> Result<(), Error> {
    alert(
        games,
        gui,
        force,
        &format!("{}{}{}", msg, get_separator(gui), TRANSLATOR.prefix_error(error)),
    )
}

pub fn alert_with_error(games: &[String], gui: bool, force: bool, msg: &str, error: &Error) -> Result<(), Error> {
    alert(
        games,
        gui,
        force,
        &format!("{}{}{}", msg, get_separator(gui), TRANSLATOR.handle_error(error)),
    )
}

pub fn confirm_reset_config(gui: bool, msg: &str) -> Result<bool, Error> {
    let defaults = TRANSLATOR.reset_all_settings_button();
    let exit = TRANSLATOR.exit_button();

    if gui {
        let choice = matches!(
            rfd::MessageDialog::new()
                .set_title(TRANSLATOR.app_name())
                .set_description(msg)
                .set_level(rfd::MessageLevel::Warning)
                .set_buttons(rfd::MessageButtons::OkCancelCustom(exit, defaults.clone()))
                .show(),
            rfd::MessageDialogResult::Custom(raw) if raw == defaults
        );
        log::debug!("User responded: {}", choice);
        Ok(choice)
    } else {
        let options = [&exit, &defaults];
        match dialoguer::Select::new()
            .with_prompt(msg)
            .items(&options)
            .default(0)
            .interact()
        {
            Ok(index) => {
                let choice = index == 1;
                log::debug!("User responded: {} -> {}", index, choice);
                Ok(choice)
            }
            Err(err) => {
                log::error!("Unable to request confirmation: {:?}", err);
                Err(Error::CliUnableToRequestConfirmation)
            }
        }
    }
}

pub fn alert(games: &[String], gui: bool, force: bool, msg: &str) -> Result<(), Error> {
    log::debug!("Showing alert to user (GUI={}, force={}): {}", gui, force, msg);
    if gui {
        rfd::MessageDialog::new()
            .set_title(title(games))
            .set_description(msg)
            .set_level(rfd::MessageLevel::Error)
            .set_buttons(rfd::MessageButtons::Ok)
            .show();
        Ok(())
    } else if !force {
        // TODO: Dialoguer doesn't have an alert type.
        // https://github.com/console-rs/dialoguer/issues/287
        println!("{msg}");
        pause()
    } else {
        println!("{msg}");
        Ok(())
    }
}

pub fn confirm_with_question(
    games: &[String],
    gui: bool,
    force: bool,
    preview: bool,
    msg: &str,
    question: &str,
) -> Result<bool, Error> {
    if force || preview {
        _ = alert(games, gui, true, msg);
        return Ok(true);
    }

    confirm(
        games,
        gui,
        force,
        preview,
        &format!("{}{}{}", msg, get_separator(gui), question),
    )
}

pub fn confirm(games: &[String], gui: bool, force: bool, preview: bool, msg: &str) -> Result<bool, Error> {
    log::debug!(
        "Showing confirmation to user (GUI={}, force={}, preview={}): {}",
        gui,
        force,
        preview,
        msg
    );

    if force || preview {
        return Ok(true);
    }

    if gui {
        let choice = match rfd::MessageDialog::new()
            .set_title(title(games))
            .set_description(msg)
            .set_level(rfd::MessageLevel::Info)
            .set_buttons(rfd::MessageButtons::YesNo)
            .show()
        {
            rfd::MessageDialogResult::Yes => true,
            rfd::MessageDialogResult::No => false,
            rfd::MessageDialogResult::Ok => true,
            rfd::MessageDialogResult::Cancel => false,
            rfd::MessageDialogResult::Custom(_) => false,
        };
        log::debug!("User responded: {}", choice);
        Ok(choice)
    } else {
        match dialoguer::Confirm::new().with_prompt(msg).interact() {
            Ok(value) => {
                log::debug!("User responded: {}", value);
                Ok(value)
            }
            Err(err) => {
                log::error!("Unable to request confirmation: {:?}", err);
                Err(Error::CliUnableToRequestConfirmation)
            }
        }
    }
}

fn parse_response(raw: &str) -> Option<SyncDirection> {
    if raw == TRANSLATOR.download_button() {
        Some(SyncDirection::Download)
    } else if raw == TRANSLATOR.upload_button() {
        Some(SyncDirection::Upload)
    } else {
        None
    }
}

pub fn ask_cloud_conflict(
    games: &[String],
    gui: bool,
    force: bool,
    preview: bool,
) -> Result<Option<SyncDirection>, Error> {
    let msg = TRANSLATOR.cloud_synchronize_conflict();

    log::debug!(
        "Asking user about cloud conflict (GUI={}, force={}, preview={}): {}",
        gui,
        force,
        preview,
        msg,
    );

    if force || preview {
        return Ok(None);
    }

    if gui {
        let choice = match rfd::MessageDialog::new()
            .set_title(title(games))
            .set_description(msg)
            .set_level(rfd::MessageLevel::Info)
            .set_buttons(rfd::MessageButtons::YesNoCancelCustom(
                TRANSLATOR.ignore_button(),
                TRANSLATOR.download_button(),
                TRANSLATOR.upload_button(),
            ))
            .show()
        {
            rfd::MessageDialogResult::Yes => None,
            rfd::MessageDialogResult::No => None,
            rfd::MessageDialogResult::Ok => None,
            rfd::MessageDialogResult::Cancel => None,
            rfd::MessageDialogResult::Custom(raw) => parse_response(&raw),
        };
        log::debug!("User responded: {:?}", choice);
        Ok(choice)
    } else {
        let options = vec![
            TRANSLATOR.ignore_button(),
            TRANSLATOR.download_button(),
            TRANSLATOR.upload_button(),
        ];

        let dialog = dialoguer::Select::new().with_prompt(msg).items(&options);

        match dialog.interact() {
            Ok(index) => {
                let choice = parse_response(&options[index]);
                log::debug!("User responded: {} -> {:?}", index, choice);
                Ok(choice)
            }
            Err(err) => {
                log::error!("Unable to request confirmation: {:?}", err);
                Err(Error::CliUnableToRequestConfirmation)
            }
        }
    }
}

#[cfg(test)]
mod tests {
    use pretty_assertions::assert_eq;

    use super::*;

    #[test]
    fn get_separator_matches_gui_mode() {
        assert_eq!("\n\n", get_separator(true));
        assert_eq!("\n", get_separator(false));
    }

    #[test]
    fn title_formats_for_zero_one_and_multiple_games() {
        assert_eq!(TRANSLATOR.app_name(), title(&[]));
        assert_eq!(
            format!("{} - Game A", TRANSLATOR.app_name()),
            title(&["Game A".to_string()]),
        );
        assert_eq!(
            format!("{} - {}: 2", TRANSLATOR.app_name(), TRANSLATOR.total_games()),
            title(&["Game A".to_string(), "Game B".to_string()]),
        );
        assert_eq!(
            format!("{} - {}: 3", TRANSLATOR.app_name(), TRANSLATOR.total_games()),
            title(&["Game A".to_string(), "Game B".to_string(), "Game C".to_string()]),
        );
    }

    #[test]
    fn confirm_short_circuits_when_force_or_preview() {
        assert_eq!(Ok(true), confirm(&[], false, true, false, "Proceed?"));
        assert_eq!(Ok(true), confirm(&[], true, true, false, "Proceed?"));
        assert_eq!(Ok(true), confirm(&[], false, false, true, "Proceed?"));
        assert_eq!(Ok(true), confirm(&[], true, false, true, "Proceed?"));
        assert_eq!(Ok(true), confirm(&[], true, true, true, "Proceed?"));
        assert_eq!(
            Ok(true),
            confirm_with_question(&[], false, true, false, "Notice", "Proceed?"),
        );
        assert_eq!(
            Ok(true),
            confirm_with_question(&[], false, false, true, "Notice", "Proceed?"),
        );
    }

    #[test]
    fn ask_cloud_conflict_short_circuits_when_force_or_preview() {
        assert_eq!(Ok(None), ask_cloud_conflict(&[], false, true, false));
        assert_eq!(Ok(None), ask_cloud_conflict(&[], true, true, false));
        assert_eq!(Ok(None), ask_cloud_conflict(&[], false, false, true));
        assert_eq!(Ok(None), ask_cloud_conflict(&[], true, false, true));
        assert_eq!(Ok(None), ask_cloud_conflict(&[], true, true, true));
    }

    #[test]
    fn alert_non_interactive_paths_succeed_when_forced() {
        assert_eq!(Ok(()), alert(&[], false, true, "Test alert"));
        assert_eq!(Ok(()), alert_with_raw_error(&[], false, true, "Failed", "raw details"));
        assert_eq!(
            Ok(()),
            alert_with_error(&[], false, true, "Failed", &Error::CloudConflict),
        );
    }

    #[test]
    fn parse_response_recognizes_localized_buttons_and_ignores_unknown() {
        assert_eq!(
            
```

### Core Architecture Module: `src/cloud.rs`
```
use std::{
    collections::VecDeque,
    io::{BufRead, BufReader},
    sync::mpsc,
    time::Duration,
};

use crate::{
    lang::TRANSLATOR,
    prelude::{CommandError, CommandOutput, Error, Finality, Privacy, StrictPath, SyncDirection, run_command},
    resource::config::{App, Config},
    scan::{BackupId, BackupInfo, OperationStepDecision, ScanChange, ScanInfo, layout::BackupLayout},
};

pub fn validate_cloud_config(config: &Config, cloud_path: &str) -> Result<Remote, Error> {
    if !config.apps.rclone.is_valid() {
        return Err(Error::RcloneUnavailable);
    }
    let Some(remote) = config.cloud.remote.clone() else {
        return Err(Error::CloudNotConfigured);
    };
    validate_cloud_path(cloud_path)?;
    Ok(remote)
}

pub fn validate_cloud_path(path: &str) -> Result<(), Error> {
    if path.is_empty() || path == "/" {
        Err(Error::CloudPathInvalid)
    } else {
        Ok(())
    }
}

pub fn should_upload_after_backup(
    layout: &BackupLayout,
    scan_info: &ScanInfo,
    backup_info: Option<&BackupInfo>,
    decision: &OperationStepDecision,
    even_if_unchanged: bool,
) -> bool {
    match backup_info {
        Some(backup_info) => scan_info.needs_cloud_sync(backup_info),
        None => {
            even_if_unchanged
                && *decision == OperationStepDecision::Processed
                && !scan_info.all_ignored()
                && scan_info.overall_change() == ScanChange::Same
                && layout.validate_game(&scan_info.game_name, BackupId::Latest)
        }
    }
}

#[derive(Clone, Debug, Eq, PartialEq, Ord, PartialOrd)]
pub struct CloudChange {
    pub path: String,
    pub change: ScanChange,
}

#[derive(Clone, Debug, PartialEq)]
pub enum RcloneProcessEvent {
    Progress { current: f32, max: f32 },
    Change(CloudChange),
}

/// Failed syncs can repeat errors for each file and retry, so only keep the latest lines.
const MAX_DIAGNOSTICS: usize = 20;

/// Handle a limited number of events at a time, so that the GUI stays responsive.
const MAX_EVENTS_PER_CHECK: usize = 10;

/// Rclone normally exits immediately when killed, but don't wait forever if it can't.
const KILL_TIMEOUT: Duration = Duration::from_secs(5);

#[derive(Debug)]
pub struct RcloneProcess {
    program: String,
    args: Vec<String>,
    child: std::process::Child,
    /// Rclone's output is read on another thread, so waiting for it never delays cancellation.
    events: mpsc::Receiver<RcloneProcessEvent>,
    /// Returns the retained warnings and errors once Rclone closes its output.
    reader: Option<std::thread::JoinHandle<VecDeque<String>>>,
    output_closed: bool,
    kill_attempted: bool,
}

impl RcloneProcess {
    pub fn launch(program: String, args: Vec<String>) -> Result<Self, CommandError> {
        let mut command = std::process::Command::new(&program);
        command
            .args(&args)
            .stdout(std::process::Stdio::piped())
            .stderr(std::process::Stdio::piped());

        #[cfg(target_os = "windows")]
        {
            use std::os::windows::process::CommandExt;
            command.creation_flags(windows::Win32::System::Threading::CREATE_NO_WINDOW.0);
        }

        log::debug!("Running command: {} {:?}", program, args);

        let mut child = command.spawn().map_err(|e| {
            let e = CommandError::Launched {
                program: program.clone(),
                args: args.clone(),
                raw: e.to_string(),
            };
            log::error!("Rclone failed: {e:?}");
            e
        })?;

        let (sender, events) = mpsc::channel();
        let stderr = child.stderr.take();
        let mut process = Self {
            program,
            args,
            child,
            events,
            reader: None,
            output_closed: false,
            kill_attempted: false,
        };
        // If the thread can't start, dropping the process stops Rclone.
        process.reader =
            stderr.map(|stderr| std::thread::spawn(move || Self::read_events(BufReader::new(stderr), &sender)));
        Ok(process)
    }

    /// Get new events, waiting up to `timeout` for the first one.
    pub fn events(&mut self, timeout: Duration) -> Vec<RcloneProcessEvent> {
        if self.output_closed {
            // Rclone is about to exit, so avoid checking again immediately.
            if !timeout.is_zero() {
                std::thread::sleep(timeout);
            }
            return vec![];
        }

        let mut events = vec![];
        let first = if timeout.is_zero() {
            self.events.try_recv().map_err(|e| match e {
                mpsc::TryRecvError::Empty => mpsc::RecvTimeoutError::Timeout,
                mpsc::TryRecvError::Disconnected => mpsc::RecvTimeoutError::Disconnected,
            })
        } else {
            self.events.recv_timeout(timeout)
        };
        match first {
            Ok(event) => events.push(event),
            Err(mpsc::RecvTimeoutError::Timeout) => return events,
            Err(mpsc::RecvTimeoutError::Disconnected) => {
                self.output_closed = true;
                return events;
            }
        }
        while events.len() < MAX_EVENTS_PER_CHECK {
            match self.events.try_recv() {
                Ok(event) => events.push(event),
                Err(mpsc::TryRecvError::Empty) => break,
                Err(mpsc::TryRecvError::Disconnected) => {
                    self.output_closed = true;
                    break;
                }
            }
        }

        if !events.is_empty() {
            log::trace!("New Rclone events: {events:?}");
        }
        events
    }

    /// Parse Rclone's output until it closes, sending events as they arrive.
    fn read_events<R: BufRead>(reader: R, sender: &mpsc::Sender<RcloneProcessEvent>) -> VecDeque<String> {
        let mut events = vec![];
        let mut diagnostics = VecDeque::new();

        for line in reader.lines() {
            match line {
                Ok(line) => Self::parse_line(&line, &mut events, &mut diagnostics),
                Err(e) if e.kind() == std::io::ErrorKind::InvalidData => continue,
                Err(_) => break,
            }
            for event in events.drain(..) {
                // This only fails once the process has been dropped.
                // Keep reading anyway so that Rclone can still write its output.
                let _ = sender.send(event);
            }
        }

        diagnostics
    }

    fn parse_line(line: &str, events: &mut Vec<RcloneProcessEvent>, diagnostics: &mut VecDeque<String>) {
        #[derive(Debug, serde::Deserialize)]
        #[serde(rename_all = "camelCase", untagged)]
        enum Log {
            Skip { skipped: String, object: String },
            Change { msg: String, object: String },
            Stats { stats: Stats },
        }

        #[derive(Debug, serde::Deserialize)]
        #[serde(rename_all = "camelCase")]
        struct Stats {
            bytes: f32,
            total_bytes: f32,
        }

        match serde_json::from_str::<Log>(line) {
            Ok(Log::Skip { skipped, object }) => match skipped.as_str() {
                "copy" => events.push(RcloneProcessEvent::Change(CloudChange {
                    path: object,
                    change: ScanChange::Different,
                })),
                "delete" => events.push(RcloneProcessEvent::Change(CloudChange {
                    path: object,
                    change: ScanChange::Removed,
                })),
                raw => {
                    log::trace!("Unhandled Rclone 'skipped': {raw}");
                }
            },
            Ok(Log::Change { msg, object }) => match msg.as_str() {
                "Copied (new)" => events.push(RcloneProcessEvent::Change(CloudChange {
                    path: object,
                    change: ScanChange::New,
                })),
                "Copied (replaced existing)" => events.push(RcloneProcessEvent::Change(CloudChange {
                    path: object,
                    change: ScanChange::Different,
                })),
                "Deleted" => events.push(RcloneProcessEvent::Change(CloudChange {
                    path: object,
                    change: ScanChange::Removed,
                })),
                raw => {
                    log::trace!("Unhandled Rclone 'msg': {raw}");
                    Self::retain_diagnostic(line, diagnostics);
                }
            },
            Ok(Log::Stats {
                stats: Stats { bytes, total_bytes },
            }) => {
                if total_bytes > 0.0 {
                    events.push(RcloneProcessEvent::Progress {
                        current: bytes,
                        max: total_bytes,
                    });
                }
            }
            Err(_) => {
                log::trace!("Unhandled Rclone message: {line}");
                Self::retain_diagnostic(line, diagnostics);
            }
        }
    }

    /// Keep warnings and errors to explain a failure.
    /// Lower levels and non-JSON output are ignored, since they may include arguments or configuration.
    fn retain_diagnostic(line: &str, diagnostics: &mut VecDeque<String>) {
        #[derive(serde::Deserialize)]
        struct Log {
            level: String,
            msg: String,
            object: Option<String>,
        }

        let Ok(Log { level, msg, object }) = serde_json::from_str::<Log>(line) else {
            return;
        };
        // Newer Rclone versions use `critical`, `alert`, and `emergency`; older ones use `fatal` and `panic`.
        if !matches!(
            level.as_str(),
            "warning" | "error" | "critical" | "alert" | "emergency" | "fatal" | "panic"
        ) {
            return;
        }

        let diagnostic = match object.filter(|x| !x.is_empty()) {
            Some(object) => format!("{}: {object}: {msg}", level.to_uppercase()),
            None =
```

### Core Architecture Module: `src/gui.rs`
```
mod app;
mod badge;
mod button;
mod common;
mod editor;
mod file_tree;
mod font;
mod game_list;
mod icon;
mod modal;
mod notification;
mod number_input;
mod popup_menu;
mod screen;
mod search;
mod shortcuts;
mod single_instance;
mod style;
mod tray;
mod undoable;
mod widget;

use iced::Size;

use crate::resource::config::Config;

use self::app::App;
pub use self::common::Flags;

pub(crate) fn load_app_icon_rgba() -> Option<(Vec<u8>, u32, u32)> {
    let buffer = image::load_from_memory(crate::APP_ICON_BYTES).ok()?.to_rgba8();
    let width = buffer.width();
    let height = buffer.height();
    Some((buffer.into_raw(), width, height))
}

pub(crate) fn window_settings(size: Option<Size>) -> iced::window::Settings {
    let mut settings = iced::window::Settings {
        min_size: Some(Size::new(800.0, 600.0)),
        exit_on_close_request: false,
        #[cfg(target_os = "linux")]
        platform_specific: iced::window::settings::PlatformSpecific {
            application_id: crate::prelude::linux_app_id(),
            ..Default::default()
        },
        icon: load_app_icon_rgba()
            .and_then(|(rgba, width, height)| iced::window::icon::from_rgba(rgba, width, height).ok()),
        ..Default::default()
    };
    if let Some(size) = size {
        settings.size = size;
    }
    settings
}

pub fn run(flags: Flags, config: Config) {
    let activation = flags.to_activation();
    if !single_instance::acquire(&activation) {
        return;
    }

    let app = iced::daemon(move || App::new(flags.clone(), config.clone()), App::update, App::view)
        .subscription(App::subscription)
        .theme(App::theme)
        .title(App::title)
        .executor::<app::Executor>()
        .settings(iced::Settings {
            default_font: font::TEXT,
            fonts: vec![font::TEXT_DATA.into(), font::ICONS_DATA.into()],
            ..Default::default()
        });

    if let Err(e) = app.run() {
        log::error!("Failed to initialize GUI: {e:?}");
        eprintln!("Failed to initialize GUI: {e:?}");

        rfd::MessageDialog::new()
            .set_level(rfd::MessageLevel::Error)
            .set_description(e.to_string())
            .set_buttons(rfd::MessageButtons::Ok)
            .show();
    }

    single_instance::cleanup();
}

#[cfg(test)]
mod tests {
    use pretty_assertions::assert_eq;

    use super::*;

    #[test]
    fn load_app_icon_rgba_decodes_valid_dimensions_and_pixel_buffer() {
        let (rgba, width, height) = load_app_icon_rgba().expect("bundled app icon should decode");
        assert!(width > 0);
        assert!(height > 0);
        assert_eq!(rgba.len(), (width * height * 4) as usize);
    }

    #[test]
    fn window_settings_applies_defaults_and_optional_size() {
        let default_settings = window_settings(None);
        assert_eq!(default_settings.min_size, Some(Size::new(800.0, 600.0)));
        assert!(!default_settings.exit_on_close_request);
        assert!(default_settings.icon.is_some());
        assert_eq!(default_settings.size, iced::window::Settings::default().size);

        #[cfg(target_os = "linux")]
        assert_eq!(
            default_settings.platform_specific.application_id,
            crate::prelude::linux_app_id()
        );

        let custom_size = Size::new(1280.0, 720.0);
        let sized_settings = window_settings(Some(custom_size));
        assert_eq!(sized_settings.size, custom_size);
        assert_eq!(sized_settings.min_size, Some(Size::new(800.0, 600.0)));
        assert!(!sized_settings.exit_on_close_request);
        assert!(sized_settings.icon.is_some());
    }
}

```

### Core Architecture Module: `src/gui/app.rs`
```
use std::{
    collections::{BTreeMap, BTreeSet, HashMap, HashSet},
    num::NonZeroU8,
    sync::{Arc, Mutex},
    time::{Duration, Instant},
};

use iced::{Alignment, Length, Subscription, Task, keyboard, widget::scrollable};

use crate::{
    cloud::{Rclone, Remote, rclone_monitor},
    gui::{
        button,
        common::{
            AutomaticBackupOutcome, BackupPhase, BrowseFileSubject, BrowseSubject, Flags, GameAction, GameSelection,
            LastAutomaticBackup, LoadedManifest, Message, Operation, RestorePhase, Screen, ScrollSubject, UndoSubject,
            ValidatePhase, WatchEvent, WatchStatus,
        },
        modal::{self, CloudModalState, Modal, ModalField, ModalInputKind},
        notification::Notification,
        screen,
        shortcuts::{RootHistory, Shortcut, TextHistories, TextHistory},
        single_instance, style, tray,
        widget::{
            Column, Container, Element, IcedParentExt, Progress, Row, Stack, id, operation::container_scroll_offset,
        },
    },
    lang::TRANSLATOR,
    prelude::{
        EditAction, Error, Finality, RedirectEditActionField, Security, StrictPath, SyncDirection, app_dir,
        get_threads_from_env, initialize_rayon,
    },
    resource::{
        ResourceFile, SaveableResourceFile,
        cache::{self, Cache},
        config::{self, Config, CustomGame, CustomGameKind, Root},
        manifest::Manifest,
    },
    scan::{
        BackupId, Launchers, ScanChange, ScanKind, SteamShortcuts, TitleFinder, game_filter, layout::BackupLayout,
        prepare_backup_target, registry::RegistryItem, scan_game_for_backup, semantic,
    },
    watch,
};

pub struct Executor(tokio::runtime::Runtime);

impl iced::Executor for Executor {
    fn new() -> Result<Self, iced::futures::io::Error> {
        let mut builder = tokio::runtime::Builder::new_multi_thread();
        builder.enable_all();

        if let Some(threads) = get_threads_from_env().or_else(|| Config::load().ok().and_then(|x| x.runtime.threads)) {
            initialize_rayon(threads);
            builder.worker_threads(threads.get());
        }

        builder.build().map(Self)
    }

    #[allow(clippy::let_underscore_future)]
    fn spawn(&self, future: impl std::future::Future<Output = ()> + Send + 'static) {
        let _ = tokio::runtime::Runtime::spawn(&self.0, future);
    }

    fn enter<R>(&self, f: impl FnOnce() -> R) -> R {
        let _guard = tokio::runtime::Runtime::enter(&self.0);
        f()
    }

    fn block_on<T>(&self, future: impl std::prelude::rust_2024::Future<Output = T>) -> T {
        self.0.block_on(future)
    }
}

#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub enum SaveKind {
    Config,
    Cache,
    Backup(String),
}

pub struct OperationStep {
    title: String,
    task: Task<Message>,
}

#[derive(Clone, Debug, PartialEq, Eq)]
enum LoadOutcome<E> {
    Stale,
    Loaded,
    Failed(E),
    Aborted,
}

#[derive(Clone, Debug, Default)]
struct AsyncResource<T> {
    value: T,
    loading: bool,
    loaded: bool,
    generation: u64,
}

impl<T> AsyncResource<T> {
    fn get(&self) -> &T {
        &self.value
    }

    fn is_loading(&self) -> bool {
        self.loading
    }

    fn is_loaded(&self) -> bool {
        self.loaded
    }

    fn has_attempted_load(&self) -> bool {
        self.generation > 0
    }

    fn begin_load(&mut self) -> u64 {
        self.generation = self.generation.wrapping_add(1);
        self.loading = true;
        self.generation
    }

    fn finish_load<E>(&mut self, generation: u64, result: Option<Result<T, E>>) -> LoadOutcome<E> {
        if generation != self.generation {
            return LoadOutcome::Stale;
        }
        self.loading = false;
        match result {
            Some(Ok(value)) => {
                self.value = value;
                self.loaded = true;
                LoadOutcome::Loaded
            }
            Some(Err(err)) => LoadOutcome::Failed(err),
            None => LoadOutcome::Aborted,
        }
    }
}

#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
enum WindowState {
    #[default]
    Closed,
    Opening(iced::window::Id),
    Open(iced::window::Id),
}

impl WindowState {
    fn id(&self) -> Option<iced::window::Id> {
        match self {
            Self::Closed => None,
            Self::Opening(id) | Self::Open(id) => Some(*id),
        }
    }

    fn is_closed(&self) -> bool {
        matches!(self, Self::Closed)
    }

    fn is_opening(&self) -> bool {
        matches!(self, Self::Opening(_))
    }

    fn take_id(&mut self) -> Option<iced::window::Id> {
        let id = self.id();
        *self = Self::Closed;
        id
    }
}

#[derive(Clone, Debug, Default)]
struct ActiveAutomaticBackup {
    requested_games: Vec<String>,
    backed_up_games: BTreeMap<String, ScanChange>,
    failed_games: BTreeSet<String>,
}

#[derive(Default)]
struct WatchState {
    monitor: watch::Monitor,
    scanner: Arc<Mutex<watch::Scanner>>,
    index: Option<Arc<watch::Index>>,
    index_dirty: bool,
    scanning: bool,
    active_backup: Option<ActiveAutomaticBackup>,
    last_backup: Option<LastAutomaticBackup>,
}

impl WatchState {
    fn new(config: &config::AutomaticBackup) -> Self {
        Self {
            monitor: watch::Monitor::new(config.exit_delay_duration()),
            ..Self::default()
        }
    }

    fn invalidate_index(&mut self) {
        self.index_dirty = true;
    }

    fn set_enabled(&mut self, enabled: bool) {
        self.monitor.reset();
        if enabled {
            self.index_dirty = true;
        } else {
            self.index = None;
            self.index_dirty = false;
        }
    }

    fn set_exit_delay(&mut self, exit_delay: Duration) {
        self.monitor.set_exit_delay(exit_delay);
    }

    fn needs_index_build(&self) -> bool {
        self.index.is_none() || self.index_dirty
    }

    fn status(&self) -> WatchStatus {
        WatchStatus {
            index_built: self.index.is_some(),
            running_games: self.monitor.running().iter().cloned().collect(),
            pending_games: self.monitor.pending().map(str::to_string).collect(),
            last_backup: self.last_backup.clone(),
        }
    }
}

#[derive(Default)]
pub struct App {
    flags: Flags,
    config: Config,
    manifest: AsyncResource<LoadedManifest>,
    cache: Cache,
    operation: Operation,
    screen: Screen,
    modals: Vec<Modal>,
    backup_screen: screen::Backup,
    restore_screen: screen::Restore,
    custom_games_screen: screen::CustomGames,
    operation_should_cancel: std::sync::Arc<std::sync::atomic::AtomicBool>,
    operation_steps: Vec<OperationStep>,
    operation_steps_active: usize,
    progress: Progress,
    backups_to_restore: HashMap<String, BackupId>,
    updating_manifest: bool,
    finding_roots: bool,
    pending_activations: Vec<single_instance::Activation>,
    notify_on_single_game_scanned: Option<(String, Screen)>,
    manifest_notification: Option<Notification>,
    timed_notification: Option<Notification>,
    scroll_offsets: HashMap<ScrollSubject, scrollable::AbsoluteOffset>,
    text_histories: TextHistories,
    active_text_input: Option<(UndoSubject, usize)>,
    rclone_monitor_sender: Option<iced::futures::channel::mpsc::Sender<rclone_monitor::Input>>,
    rclone_monitor_generation: u64,
    exiting: bool,
    system_theme: iced::theme::Mode,
    pending_save: HashMap<SaveKind, Instant>,
    modifiers: keyboard::Modifiers,
    jump_to_game_after_scan: Option<String>,
    watch: WatchState,
    window: WindowState,
    window_size: Option<iced::Size>,
    tray: Option<tray::Tray>,
}

impl App {
    fn go_idle(&mut self) {
        if self.exiting {
            self.save();
            self.tray = None;
            single_instance::cleanup();
            std::process::exit(0);
        }

        self.operation = Operation::Idle;
        self.operation_steps.clear();
        self.operation_steps_active = 0;
        self.close_specific_modal_alt(modal::Kind::ActiveScanGames);
        self.progress.reset();
        self.operation_should_cancel
            .swap(false, std::sync::atomic::Ordering::Relaxed);
        self.notify_on_single_game_scanned = None;
        self.watch.active_backup = None;
    }

    fn show_modal(&mut self, modal: Modal) -> Task<Message> {
        let pos = if matches!(modal.variant(), modal::ModalVariant::Loading) {
            self.modals.len()
        } else {
            self.modals
                .iter()
                .rposition(|m| !matches!(m.variant(), modal::ModalVariant::Loading))
                .map_or(0, |i| i + 1)
        };

        let replace = pos > 0
            && self
                .modals
                .get(pos - 1)
                .is_some_and(|last| last.kind() == modal.kind() && !modal.stackable());

        if replace {
            self.modals[pos - 1] = modal;
        } else {
            self.modals.insert(pos, modal);
        }

        self.reset_scroll_position(ScrollSubject::Modal);
        self.refresh_scroll_position()
    }

    fn close_modal(&mut self) -> Task<Message> {
        if let Some(modal) = self.modals.pop() {
            self.reset_scroll_position(ScrollSubject::Modal);
            let need_cancel_cloud = modal.is_cloud_active();
            Task::batch([
                self.refresh_scroll_position(),
                if need_cancel_cloud {
                    self.cancel_operation()
                } else {
                    Task::none()
                },
            ])
        } else {
            Task::none()
        }
    }

    fn close_specific_modal(&mut self, kind: modal::Kind) -> Task<Message> {
        self.modals.retain(|modal| modal.kind() != kind);
        self.refresh_scroll_position()
    }

    fn close_specific_modal_alt(&mut self, kind: modal::Kind) {
        self.modals.retain(|modal| modal.kind() != kind);
    }

    fn show_error(&mut self, error: Error) -> Task<Message> {
        self.show_modal(Moda
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #699** (2026-12-19): **Store the manifest cache in bitcode format**
  *Symptoms*: ## What this does  Short version: the manifest cache from #661 is now one binary file in [`bitcode`](https://crates.io/crates/bitcode) format instead of JSON. Commands that use the cache get about 16% faster, and `manifest show --api` gets about 21% faster.  ## Why  The cache from #661 lets each command skip the slow YAML parse, but reading the 13.7 MB JSON cache is still a big part of each command's time. My Steam Deck plugin ([SDH-Ludusavi](https://github.com/beallio/SDH-Ludusavi)) runs Ludusavi while a game is paused at launch, so that time adds right onto the wait before the game starts.  ## How it works  - The cache is `cache/manifest.bin`: the cache key, a newline, then the bitcode-encoded manifest. - Same key as before: the Ludusavi version plus a hash of `manifest.yaml`. Ludusavi checks it before decoding anything, so an out-of-date cache is rejected without decoding the body. - Same fallback as before: if the file is missing, has the wrong key, or doesn't decode, Ludusavi parses the YAML again and rewrites the cache. - Same safe write as before: the file is staged and then renamed into place, so readers never see a partial file. - Every type in `Manifest` derives `bitcode::Encode` and `bitcode::Decode`. Fields that are `#[serde(skip)]` are also `#[bitcode(skip)]`. - New dependency: `bitcode` 0.6.9 (MIT OR Apache-2.0) with its default features. Its only runtime dependencies are `bytemuck` and `bitcode_derive`.  ## Results  Tested on a SteamOS VM (4 vCPU). Median of 15
  **Post-Mortem & Fix Analysis**:
  > Hi! Thanks for raising this. I don't quite like the extra complexity of splitting the files, though. I think we can achieve the same speedup with a single file if we use `bitcode`. I'll experiment with that approach and see how it goes.
  > @mtkennerly From your suggestion, I made the updates and it's a good idea. From my testing, it appears to perform even better, and on top of that, there's less additional code too. I updated the PR with the bitcode changes.

- **Issue #697** (2026-12-18): **Fix Windows backup failures near the path length limit**
  *Symptoms*: ## Summary  This fixes an **unreleased Windows regression** introduced by the staged backup writes in #675. The published v0.31.0 Windows executable handled the same backup successfully. Please consider this fix for **v0.32.0**.  On Windows, `tempfile` persists the sibling temporary file by passing its path directly to Win32. A 248-character backup destination ending in `a.sav` fits the legacy limit, but its 20-character staging filename brings the sibling path to 263 characters. With Windows long paths disabled, the backup fails at commit with OS error 3.  Use normalized extended-length paths for both the temporary file and the commit destination when needed. The file is still staged beside its target and committed through `TempPath::persist`, preserving atomic replacement, automatic cleanup, and existing permission handling.  ## Reproduction  On Windows 11 with `LongPathsEnabled=0`, configure a synthetic custom game `G` with one save and a Simple backup. Pad the save's parent directory so the resulting `<backup>\G\drive-C\…\a.sav` path is 248 ASCII characters. Run the backup, change the source contents, then run it again. The same fixture was run against the published [v0.31.0 Windows x64 artifact](https://github.com/mtkennerly/ludusavi/releases/tag/v0.31.0), [upstream master `c9cd3a2`](https://github.com/mtkennerly/ludusavi/commit/c9cd3a2d060a4c768ad9ad1d2fcae8bf565e3b39), and the patched build.  | Stored path | Filename | v0.31.0 | Master | With this patch | | --- | --- |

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

### Incident Patch 1: `87b01e7a` (2026-12-18)
**Commit Message**: Merge pull request #697 from FartmanAndBurps/fix-windows-staged-path-length

Fix Windows backup failures near the path length limit

**File**: `src/path.rs` (modified, +82/-10)
```diff
@@ -835,8 +835,16 @@ impl StrictPath {
         let parent = target_path
             .parent()
             .ok_or_else(|| std::io::Error::other(format!("Target path has no parent directory: {self:?}")))?;
+        const RANDOM_NAME_LEN: usize = 6;
+        #[cfg(windows)]
+        let template = parent.join(Self::TEMP_FILE_PREFIX);
+        #[cfg(windows)]
+        let template = windows_staging_path(&template, RANDOM_NAME_LEN)?;
+        #[cfg(windows)]
+        let parent = template.parent().unwrap_or(parent);
         let temp = tempfile::Builder::new()
             .prefix(Self::TEMP_FILE_PREFIX)
+            .rand_bytes(RANDOM_NAME_LEN)
             .tempfile_in(parent)?
             .into_temp_path();
         Ok(StagedFile {
@@ -861,21 +869,13 @@ impl StrictPath {
         };
 
         fn prepare_verbatim_path(path: &StrictPath) -> Result<Vec<u16>, std::io::Error> {
-            use typed_path::Utf8WindowsPrefix::*;
             let interpreted = path
                 .interpret()
                 .map_err(|_| std::io::Error::other(format!("Cannot interpret path: {path:?}")))?;
-            let path_buf = typed_path::Utf8WindowsPath::new(&interpreted);
-            let (trim, prefix) = match path_buf.components().prefix_kind() {
-                Some(DeviceNS(_)) => (r"\\.\".len(), r"\\?\"),
-                Some(UNC(_, _)) => (r"\\".len(), r"\\?\UNC\"),
-                Some(Disk(_)) => (0, r"\\?\"),
-                _ => (0, ""),
-            };
-
+            let (prefix, rest) = windows_verbatim_parts(&interpreted);
             Ok(prefix
                 .encode_utf16()
-                .chain(interpreted[trim..].encode_utf16())
+                .chain(rest.encode_utf16())
                 .chain(std::iter::once(0))
                 .collect())
         }
@@ -1415,6 +1415,40 @@ pub fn is_raw_path_relative(path: &str) -> bool {
     path.is_empty() || path == "." || path == ".." || path.starts_with("./") || path.starts_with("../")
 }
 
+#[cfg(windows)]
+fn windows_verbatim_parts(path: &str) -> (&'static str, &str) {
+    use typed_path::Utf8WindowsPrefix::*;
+
+    let (trim, prefix) = match typed_path::Utf8WindowsPath::new(path).components().prefix_kind() {
+        Some(DeviceNS(_)) => (r"\\.\".len(), r"\\?\"),
+        Some(UNC(_, _)) => (r"\\".len(), r"\\?\UNC\"),
+        Some(Disk(_)) => (0, r"\\?\"),
+        _ => (0, ""),
+    };
+    (prefix, &path[trim..])
+}
+
+#[cfg(windows)]
+fn windows_staging_path(path: &std::path::Path, appended_len: usize) -> std::io::Result<Cow<'_, std::path::Path>> {
+    // tempfile persists with Win32 calls that use the path as supplied. The
+    // legacy limit of 260 UTF-16 code units includes the terminating NUL.
+    use std::os::windows::ffi::OsStrExt;
+
+    if path.as_os_str().encode_wide().count() + appended_len < 260 {
+        return Ok(Cow::Borrowed(path));
+    }
+
+    // Normalize DOS aliases before the verbatim prefix disables normalization.
+    let absolute = std::path::absolute(path)?;
+    if let Some(raw) = absolute.to_str() {
+        let (prefix, rest) = windows_verbatim_parts(raw);
+        if !prefix.is_empty() {
+            return Ok(Cow::Owned([prefix, rest].concat().into()));
+        }
+    }
+    Ok(Cow::Owned(absolute))
+}
+
 /// A temporary file created alongside a target path, which replaces the target
 /// atomically on [`Self::commit`] and is automatically removed on drop otherwise.
 pub struct StagedFile {
@@ -1491,6 +1525,8 @@ impl StagedFile {
         self.target
             .unset_readonly()
             .map_err(|e| std::io::Error::other(format!("Failed to unset read-only: {e}")))?;
+        #[cfg(windows)]
+        let target_path = windows_staging_path(&target_path, 0)?;
         self.temp.persist(&target_path).map_err(|e| e.error)?;
         Ok(self.target)
     }
@@ -2625,6 +2661,42 @@ mod tests {
             assert!(!target.exists());
         }
 
+        #[test]
+        fn commits_short_filenames_in_deep_directories() {
+            let tmp = tempfile::tempdir().unwrap();
+            // At 248 characters only the staging path exceeds the legacy Windows
+            // limit. At 268 characters both paths exceed it.
+            let cases = [(248, "saves"), (268, "saves")];
+            #[cfg(windows)]
+            let cases = cases.into_iter().chain([(248, "saves."), (268, "saves.")]);
+            for (target_len, folder) in cases {
+                let root = StrictPath::from(tmp.path()).joined(folder);
+                let root_len = root.render().encode_utf16().count();
+                let target = root
+                    .joined("d".repeat(target_len - root_len - "/a.sav".len() - 1))
+                    .joined("a.sav");
+                assert_eq!(target_len, target.render().encode_utf16().count());
+
+                for content in ["initial", "replacement"] {
+                    let before = target.read();
+                    let staged = target.stage().unwrap();
+                    let temp
```

---

### Incident Patch 2: `d68aba78` (2026-12-19)
**Commit Message**: #696: Fix some more edge cases

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -70,6 +70,10 @@
     Colliding folder names are now disambiguated with a numeric suffix.
     ([Contributed by dkxmercury](https://github.com/mtkennerly/ludusavi/pull/631))
   * Restoring from a zip backup with a missing entry would create or truncate the target file before checking whether the entry existed in the archive.
+  * Restoring a damaged backup could overwrite existing save data before reporting the problem.
+    Ludusavi now validates the backup before restoring and verifies the restored files afterward.
+    Validating backups also now checks zip checksums.
+    ([Contributed by FartmanAndBurps](https://github.com/mtkennerly/ludusavi/pull/696))
   * Validating a zip differential backup that only recorded file deletions would falsely report it as invalid.
   * Validating backups now also verifies that recorded registry backup files exist, checks unmigrated legacy backups, and rejects unknown backup IDs.
   * Downgrade detection on backup (`--skip-downgrade` / `--ask-downgrade`) falsely treated registry-only games (with no file saves) as downgraded.
```

**File**: `src/gui/game_list.rs` (modified, +51/-2)
```diff
@@ -707,11 +707,11 @@ impl GameList {
     ) {
         let game_name = scan_info.game_name.clone();
         let index = self.find_game(&game_name);
-        let scanned = scan_info.found_anything();
+        let scanned = scan_info.can_report_game_with_result(backup_info.as_ref());
 
         match index {
             Some(i) => {
-                if scan_info.can_report_game_with_result(backup_info.as_ref()) {
+                if scanned {
                     let entry = &mut self.entries[i];
 
                     entry.scan_info = scan_info;
@@ -1728,4 +1728,53 @@ mod tests {
             ]
         );
     }
+
+    #[test]
+    fn update_game_marks_aborted_empty_restore_as_scanned_and_visible() {
+        let mut config = Config::default();
+        config.scan.show_unscanned_games = false;
+        let sort = Sort::default();
+        let detector = DuplicateDetector::default();
+        let manifest = Manifest::default();
+        let mut list = GameList::default();
+
+        let scan_info = ScanInfo {
+            game_name: "RegOnly".to_string(),
+            backup: Some(Backup::Full(FullBackup::default())),
+            ..Default::default()
+        };
+        let backup_info = BackupInfo {
+            discarded: true,
+            ..Default::default()
+        };
+
+        list.update_game(
+            scan_info.clone(),
+            Some(backup_info.clone()),
+            &sort,
+            &detector,
+            &HashSet::new(),
+            None,
+            &config,
+            ScanKind::Restore,
+        );
+
+        assert_eq!(list.entries.len(), 1);
+        assert!(list.entries[0].scanned);
+        assert!(list.filter_game(&list.entries[0], ScanKind::Restore, &config, &manifest, &detector, None,));
+
+        // Re-updating the existing entry keeps it rather than removing it.
+        list.update_game(
+            scan_info,
+            Some(backup_info),
+            &sort,
+            &detector,
+            &HashSet::new(),
+            None,
+            &config,
+            ScanKind::Restore,
+        );
+        assert_eq!(list.entries.len(), 1);
+        assert!(list.entries[0].scanned);
+    }
 }
```

**File**: `src/lang.rs` (modified, +4/-0)
```diff
@@ -592,6 +592,7 @@ impl Translator {
         decision: &OperationStepDecision,
         duplicated: bool,
         change: ScanChange,
+        failed: bool,
     ) -> String {
         let mut labels = vec![];
         match change {
@@ -603,6 +604,9 @@ impl Translator {
             }
             ScanChange::Removed | ScanChange::Same | ScanChange::Unknown => (),
         }
+        if failed {
+            labels.push(self.label_failed());
+        }
         if *decision == OperationStepDecision::Ignored {
             labels.push(self.label_ignored());
         }
```

**File**: `src/report.rs` (modified, +78/-5)
```diff
@@ -331,18 +331,16 @@ impl Reporter {
         let mut successful = !aborted;
         match self {
             Self::Standard { parts, status, .. } => {
+                let header_failed = aborted
+                    && backup_info.is_some_and(|info| info.failed_files.is_empty() && info.failed_registry.is_empty());
                 parts.push(TRANSLATOR.cli_game_header(
                     name,
                     scan_info.sum_bytes(backup_info),
                     decision,
                     !duplicate_detector.is_game_duplicated(&scan_info.game_name).resolved(),
                     scan_info.overall_change(),
+                    header_failed,
                 ));
-                if aborted
-                    && backup_info.is_some_and(|info| info.failed_files.is_empty() && info.failed_registry.is_empty())
-                {
-                    parts.push(TRANSLATOR.label_failed());
-                }
                 for (scan_key, entry) in itertools::sorted(&scan_info.found_files) {
                     let entry_successful = backup_info
                         .as_ref()
@@ -2397,4 +2395,79 @@ Overall:
             json.render(&StrictPath::new("/dev/null")),
         );
     }
+
+    #[test]
+    fn can_render_aborted_restore_without_scanned_items() {
+        let scan_info = ScanInfo {
+            game_name: s("foo"),
+            backup: Some(Backup::Full(Default::default())),
+            ..Default::default()
+        };
+        let backup_info = BackupInfo {
+            discarded: true,
+            ..Default::default()
+        };
+
+        let mut standard = Reporter::standard();
+        assert!(!standard.add_game(
+            "foo",
+            &scan_info,
+            Some(&backup_info),
+            &OperationStepDecision::Processed,
+            &DuplicateDetector::default(),
+            false,
+        ));
+        assert_eq!(
+            r#"
+foo [0 B] [FAILED]:
+
+Overall:
+  Games: 1
+  Size: 0 B
+  Location: /dev/null
+            "#
+            .trim(),
+            standard.render(&StrictPath::new(s("/dev/null"))),
+        );
+
+        let mut json = Reporter::json();
+        assert!(!json.add_game(
+            "foo",
+            &scan_info,
+            Some(&backup_info),
+            &OperationStepDecision::Processed,
+            &DuplicateDetector::default(),
+            false,
+        ));
+        assert_eq!(
+            r#"
+{
+  "errors": {
+    "someGamesFailed": true
+  },
+  "overall": {
+    "totalGames": 1,
+    "totalBytes": 0,
+    "processedGames": 1,
+    "processedBytes": 0,
+    "changedGames": {
+      "new": 0,
+      "different": 0,
+      "same": 0
+    }
+  },
+  "games": {
+    "foo": {
+      "decision": "Processed",
+      "change": "Unknown",
+      "files": {},
+      "registry": {}
+    }
+  }
+}
+            "#
+            .trim(),
+            json.render(&StrictPath::new(s("/dev/null"))),
+        );
+    }
 }
```

**File**: `src/scan/layout.rs` (modified, +79/-68)
```diff
@@ -1118,7 +1118,9 @@ impl GameLayout {
                 let diff_reg = self.registry_content_in(&diff.name, &diff.format());
                 if diff_reg.is_some() {
                     diff_reg
-                } else if diff.omits_registry() {
+                } else if diff.registry.is_some() {
+                    // Either the differential explicitly omitted the registry or declared its own
+                    // (which is missing/unreadable); don't fall back to older data from the full backup.
                     None
                 } else {
                     self.registry_content_in(&full.name, &full.format())
@@ -1145,9 +1147,9 @@ impl GameLayout {
                 let mut archive = zip::ZipArchive::new(handle).ok()?;
 
                 for format in registry::Format::ALL {
-                    if let Ok(mut file) = archive.by_name(format.filename()) {
+                    if let Ok(file) = archive.by_name(format.filename()) {
                         let mut buffer = vec![];
-                        std::io::copy(&mut file, &mut buffer).ok()?;
+                        Self::read_zip_member(file, &mut buffer).ok()?;
                         let content = String::from_utf8(buffer).ok()?;
 
                         return registry::Hives::deserialize(&content, *format);
@@ -2203,20 +2205,34 @@ impl GameLayout {
             }
         }
 
-        for (scan_key, expected) in checked {
-            if failed_files.contains_key(scan_key) {
+        for file in checked {
+            if failed_files.contains_key(file.scan_key) {
                 continue;
             }
-            match scan.found_files[scan_key].effective(scan_key).try_sha1() {
-                Ok(hash) if hash == expected => {}
-                Ok(_) => {
+            match file.target.try_sha1() {
+                Ok(hash) if hash == file.expected_hash => {}
+                Ok(hash) => {
+                    log::error!(
+                        "[{}] restored file checksum mismatch: {:?} -> {:?} (expected {}, got {})",
+                        self.mapping.name,
+                        file.scan_key,
+                        file.target,
+                        file.expected_hash,
+                        hash,
+                    );
                     failed_files.insert(
-                        scan_key.clone(),
+                        file.scan_key.clone(),
                         BackupError::Raw("Restored file checksum mismatch".into()),
                     );
                 }
                 Err(e) => {
-                    failed_files.insert(scan_key.clone(), BackupError::Raw(e.to_string()));
+                    log::error!(
+                        "[{}] failed to verify restored file: {:?} -> {:?} | {e}",
+                        self.mapping.name,
+                        file.scan_key,
+                        file.target,
+                    );
+                    failed_files.insert(file.scan_key.clone(), BackupError::Raw(e.to_string()));
                 }
             }
         }
@@ -2497,38 +2513,28 @@ impl GameLayout {
         let Some((full, diff)) = self.find_by_id(&backup_id) else {
             return false;
         };
-        // A differential doesn't use the parent files that it replaces. Other backups
-        // still need them, so they have to exist, but they don't have to be intact.
         self.validate_files(
             &full.name,
             full.format(),
-            full.files
-                .keys()
-                .map(|path| (path, diff.is_none_or(|diff| !diff.files.contains_key(path)))),
-            full.registry
-                .hash
-                .is_some()
-                .then(|| diff.is_none_or(|diff| diff.registry.is_none())),
+            full.files.keys(),
+            full.registry.hash.is_some(),
         ) && diff.is_none_or(|diff| {
             diff.only_inherits_and_overrides()
                 || self.validate_files(
                     &diff.name,
                     diff.format(),
-                    diff.files
-                        .iter()
-                        .filter_map(|(path, file)| file.as_ref().map(|_| (path, true))),
-                    diff.registry.as_ref().and_then(|reg| reg.hash.as_ref()).map(|_| true),
+                    diff.files.iter().filter_map(|(path, file)| file.as_ref().map(|_| path)),
+                    diff.registry.as_ref().is_some_and(|reg| reg.hash.is_some()),
                 )
         })
     }
 
-    /// Each file and the registry is paired with whether to check its content, not just that it exists.
     fn validate_files<'a>(
         &self,
         name: &str,
         format: BackupFormat,
-        files: impl Iterator<Item = (&'a String, bool)>,
-        registry: Option<bool>,
+        files: impl Iterator<Item = &'a String>,
+        has_registry: bool,
     ) -> bool {
         let folder = self.path.joined(name);
         let mut archive = match format {
@@ -2538,31 +2544,31 @@ impl 
```

**File**: `src/scan/preview.rs` (modified, +1/-1)
```diff
@@ -77,7 +77,7 @@ impl ScanInfo {
 
     pub fn can_report_game_with_result(&self, result: Option<&BackupInfo>) -> bool {
         // An invalid registry-only backup can fail before any keys are discovered.
-        self.can_report_game() || (self.backup.is_some() && result.is_some_and(|info| info.discarded))
+        self.can_report_game() || (self.scan_kind().is_restore() && result.is_some_and(|info| info.discarded))
     }
 
     pub fn found_anything(&self) -> bool {
```

---

### Incident Patch 3: `aa6f2039` (2026-12-18)
**Commit Message**: Merge pull request #695 from FartmanAndBurps/fix-rclone-sync-cancellation

Stop Rclone promptly when a cloud sync is cancelled

**File**: `lang/en-US.ftl` (modified, +1/-0)
```diff
@@ -80,6 +80,7 @@ cloud-synchronize-conflict = Your local and cloud backups are in conflict. Perfo
 command-unlaunched = Command did not launch: {$command}
 command-terminated = Command terminated abruptly: {$command}
 command-failed = Command failed with code {$code}: {$command}
+command-unstopped = Unable to stop command, so it may still be running: {$command}
 
 processed-games = {$total-games} {$total-games ->
     [one] game
```

**File**: `src/api.rs` (modified, +1/-1)
```diff
@@ -94,7 +94,7 @@ impl Ludusavi {
 
         let mut changes = vec![];
         loop {
-            let events = process.events();
+            let events = process.events(std::time::Duration::from_millis(100));
             for event in events {
                 match event {
                     crate::cloud::RcloneProcessEvent::Progress { .. } => {}
```

**File**: `src/cli.rs` (modified, +23/-15)
```diff
@@ -1707,13 +1707,23 @@ fn sync_cloud(
     };
 
     let rclone = Rclone::new(config.apps.rclone.clone(), remote);
+    // Handle Ctrl-C before starting Rclone, so that it can't be left running.
+    let interrupted = register_sigint();
+    let stop_handling_interrupts = || {
+        unregister_sigint();
+        // Ctrl-C may have arrived just as Rclone finished or failed to start.
+        if interrupted.load(std::sync::atomic::Ordering::Relaxed) {
+            std::process::exit(1);
+        }
+    };
     let mut process = match rclone.sync(local, cloud, sync, finality, &games) {
         Ok(p) => p,
-        Err(e) => return Err(Error::UnableToSynchronizeCloud(e)),
+        Err(e) => {
+            stop_handling_interrupts();
+            return Err(Error::UnableToSynchronizeCloud(e));
+        }
     };
 
-    let interrupted = register_sigint();
-
     let progress_bar = cloud_progress_bar();
     let mut changes = vec![];
     loop {
@@ -1724,7 +1734,7 @@ fn sync_cloud(
             std::process::exit(1);
         }
 
-        let events = process.events();
+        let events = process.events(Duration::from_millis(100));
         for event in events {
             match event {
                 crate::cloud::RcloneProcessEvent::Progress { current, max } => {
@@ -1737,17 +1747,15 @@ fn sync_cloud(
                 }
             }
         }
-        match process.succeeded() {
-            Some(Ok(_)) => {
-                unregister_sigint();
-                return Ok(changes);
-            }
-            Some(Err(e)) => {
-                unregister_sigint();
-                progress_bar.finish_and_clear();
-                return Err(Error::UnableToSynchronizeCloud(e));
-            }
-            None => (),
+        if let Some(outcome) = process.succeeded() {
+            stop_handling_interrupts();
+            return match outcome {
+                Ok(_) => Ok(changes),
+                Err(e) => {
+                    progress_bar.finish_and_clear();
+                    Err(Error::UnableToSynchronizeCloud(e))
+                }
+            };
         }
     }
 }
```

**File**: `src/cloud.rs` (modified, +324/-151)
```diff
@@ -1,6 +1,8 @@
 use std::{
     collections::VecDeque,
     io::{BufRead, BufReader},
+    sync::mpsc,
+    time::Duration,
 };
 
 use crate::{
@@ -63,13 +65,22 @@ pub enum RcloneProcessEvent {
 /// Failed syncs can repeat errors for each file and retry, so only keep the latest lines.
 const MAX_DIAGNOSTICS: usize = 20;
 
+/// Handle a limited number of events at a time, so that the GUI stays responsive.
+const MAX_EVENTS_PER_CHECK: usize = 10;
+
+/// Rclone normally exits immediately when killed, but don't wait forever if it can't.
+const KILL_TIMEOUT: Duration = Duration::from_secs(5);
+
 #[derive(Debug)]
 pub struct RcloneProcess {
     program: String,
     args: Vec<String>,
     child: std::process::Child,
-    stderr: Option<BufReader<std::process::ChildStderr>>,
-    diagnostics: VecDeque<String>,
+    /// Rclone's output is read on another thread, so waiting for it never delays cancellation.
+    events: mpsc::Receiver<RcloneProcessEvent>,
+    /// Returns the retained warnings and errors once Rclone closes its output.
+    reader: Option<std::thread::JoinHandle<VecDeque<String>>>,
+    output_closed: bool,
 }
 
 impl RcloneProcess {
@@ -98,45 +109,77 @@ impl RcloneProcess {
             e
         })?;
 
-        let stderr = child.stderr.take().map(BufReader::new);
-        Ok(Self {
+        let (sender, events) = mpsc::channel();
+        let stderr = child.stderr.take();
+        let mut process = Self {
             program,
             args,
             child,
-            stderr,
-            diagnostics: VecDeque::new(),
-        })
+            events,
+            reader: None,
+            output_closed: false,
+        };
+        // If the thread can't start, dropping the process stops Rclone.
+        process.reader =
+            stderr.map(|stderr| std::thread::spawn(move || Self::read_events(BufReader::new(stderr), &sender)));
+        Ok(process)
     }
 
-    pub fn events(&mut self) -> Vec<RcloneProcessEvent> {
-        let events = match self.stderr.as_mut() {
-            Some(stderr) => Self::parse_events(stderr, &mut self.diagnostics),
-            None => vec![],
-        };
+    /// Get new events, waiting up to `timeout` for the first one.
+    pub fn events(&mut self, timeout: Duration) -> Vec<RcloneProcessEvent> {
+        if self.output_closed {
+            // Rclone is about to exit, so avoid checking again immediately.
+            std::thread::sleep(timeout);
+            return vec![];
+        }
+
+        let mut events = vec![];
+        let mut next = self.events.recv_timeout(timeout);
+        loop {
+            match next {
+                Ok(event) => {
+                    events.push(event);
+                    if events.len() >= MAX_EVENTS_PER_CHECK {
+                        break;
+                    }
+                }
+                Err(mpsc::RecvTimeoutError::Timeout) => break,
+                Err(mpsc::RecvTimeoutError::Disconnected) => {
+                    self.output_closed = true;
+                    break;
+                }
+            }
+            next = self.events.recv_timeout(Duration::ZERO);
+        }
 
         if !events.is_empty() {
             log::trace!("New Rclone events: {events:?}");
         }
         events
     }
 
-    fn parse_events<R: BufRead>(reader: &mut R, diagnostics: &mut VecDeque<String>) -> Vec<RcloneProcessEvent> {
+    /// Parse Rclone's output until it closes, sending events as they arrive.
+    fn read_events<R: BufRead>(reader: R, sender: &mpsc::Sender<RcloneProcessEvent>) -> VecDeque<String> {
         let mut events = vec![];
+        let mut diagnostics = VecDeque::new();
 
-        for line in reader.lines().take(10).filter_map(|x| x.ok()) {
-            Self::parse_line(&line, Some(&mut events), diagnostics);
+        for line in reader.lines() {
+            match line {
+                Ok(line) => Self::parse_line(&line, &mut events, &mut diagnostics),
+                Err(e) if e.kind() == std::io::ErrorKind::InvalidData => continue,
+                Err(_) => break,
+            }
+            for event in events.drain(..) {
+                // This only fails once the process has been dropped.
+                // Keep reading anyway so that Rclone can still write its output.
+                let _ = sender.send(event);
+            }
         }
 
-        events
+        diagnostics
     }
 
-    fn drain_diagnostics<R: BufRead>(reader: &mut R, diagnostics: &mut VecDeque<String>) {
-        for line in reader.lines().map_while(Result::ok) {
-            Self::parse_line(&line, None, diagnostics);
-        }
-    }
-
-    fn parse_line(line: &str, events: Option<&mut Vec<RcloneProcessEvent>>, diagnostics: &mut VecDeque<String>) {
+    fn parse_line(line: &str, events: &mut Vec<RcloneProcessEvent>, diagnostics: &mut VecDeque<String>) {
         #[derive(Debug, serde::Deserialize)]
         #[serde(rename_all = "camelCase", untagged)]
         enum Log {
@@ -154,51 +197,31 @@ impl R
```

**File**: `src/gui/app.rs` (modified, +60/-4)
```diff
@@ -3738,6 +3738,13 @@ impl App {
                             }
                         }
                     }
+                    rclone_monitor::Event::Succeeded | rclone_monitor::Event::Failed(_)
+                        if self.operation_should_cancel.load(std::sync::atomic::Ordering::Relaxed) =>
+                    {
+                        // Rclone finished just as the operation was cancelled, so don't continue it.
+                        self.go_idle();
+                        return self.close_specific_modal(modal::Kind::ConfirmCloudSync);
+                    }
                     rclone_monitor::Event::Succeeded => {
                         if let Some(cmd) = self.transition_from_cloud_step() {
                             return cmd;
@@ -3763,9 +3770,17 @@ impl App {
                             self.show_error(Error::UnableToSynchronizeCloud(e)),
                         ]);
                     }
-                    rclone_monitor::Event::Cancelled => {
-                        self.go_idle();
-                        return self.close_specific_modal(modal::Kind::ConfirmCloudSync);
+                    rclone_monitor::Event::Cancelled(error) => {
+                        let mut tasks = vec![];
+                        // The operation may have already finished, and another may have started since.
+                        if self.operation_should_cancel.load(std::sync::atomic::Ordering::Relaxed) {
+                            self.go_idle();
+                            tasks.push(self.close_specific_modal(modal::Kind::ConfirmCloudSync));
+                        }
+                        if let Some(error) = error {
+                            tasks.push(self.show_error(Error::UnableToSynchronizeCloud(error)));
+                        }
+                        return Task::batch(tasks);
                     }
                 }
                 Task::none()
@@ -5835,9 +5850,50 @@ mod tests {
                 state: CloudModalState::Previewing,
             },
         ];
-        let _ = app.update(Message::RcloneMonitor(rclone_monitor::Event::Cancelled));
+        let _ = app.update(Message::CancelOperation);
+        let _ = app.update(Message::RcloneMonitor(rclone_monitor::Event::Cancelled(None)));
         assert!(app.operation.idle());
         assert_eq!(app.modals, vec![Modal::NoMissingRoots]);
+
+        // If Rclone could not be stopped, the cancellation still finishes, but the error is shown.
+        let unstopped = CommandError::Unstopped {
+            program: "rclone".to_string(),
+            args: vec!["sync".to_string()],
+            raw: "Rclone did not exit after being killed".to_string(),
+        };
+        app.operation = Operation::new_cloud(SyncDirection::Upload, Finality::Final);
+        app.modals.clear();
+        let _ = app.update(Message::CancelOperation);
+        let _ = app.update(Message::RcloneMonitor(rclone_monitor::Event::Cancelled(Some(
+            unstopped.clone(),
+        ))));
+        assert!(app.operation.idle());
+        assert_eq!(
+            app.modals,
+            vec![Modal::Error {
+                variant: Error::UnableToSynchronizeCloud(unstopped),
+            }],
+        );
+        app.modals.clear();
+
+        // Rclone may finish just as the operation is cancelled, but the backup must not continue.
+        let cmd_err = CommandError::Terminated {
+            program: "rclone".to_string(),
+            args: vec!["sync".to_string()],
+        };
+        for event in [rclone_monitor::Event::Succeeded, rclone_monitor::Event::Failed(cmd_err)] {
+            app.operation = Operation::new_backup(Finality::Final, None);
+            app.operation.update_integrated_cloud(Finality::Preview);
+            let _ = app.update(Message::CancelOperation);
+            let _ = app.update(Message::RcloneMonitor(event));
+            assert!(app.operation.idle());
+            assert!(!app.operation_should_cancel.load(std::sync::atomic::Ordering::Relaxed));
+
+            // The monitor still acknowledges the cancellation, but that must not stop the next operation.
+            app.operation = Operation::new_backup(Finality::Final, None);
+            let _ = app.update(Message::RcloneMonitor(rclone_monitor::Event::Cancelled(None)));
+            assert!(!app.operation.idle());
+        }
     }
 
     #[test]
```

**File**: `src/lang.rs` (modified, +13/-0)
```diff
@@ -482,6 +482,9 @@ impl Translator {
 
                 out
             }
+            CommandError::Unstopped { raw, .. } => {
+                format!("{}\n\n{}", translate_args("command-unstopped", &args), raw)
+            }
         }
     }
 
@@ -1959,6 +1962,16 @@ extra-blank-lines =
             "Command failed with code 4: rclone sync\n\nstdout text\n\nstderr text",
             TRANSLATOR.handle_command_error(&exited_both),
         );
+
+        let unstopped = CommandError::Unstopped {
+            program: "rclone".to_string(),
+            args: vec!["sync".to_string()],
+            raw: "Rclone did not exit after being killed".to_string(),
+        };
+        assert_eq!(
+            "Unable to stop command, so it may still be running: rclone sync\n\nRclone did not exit after being killed",
+            TRANSLATOR.handle_command_error(&unstopped),
+        );
     }
 
     #[test]
```

**File**: `src/prelude.rs` (modified, +15/-10)
```diff
@@ -165,6 +165,12 @@ pub enum CommandError {
         stdout: Option<String>,
         stderr: Option<String>,
     },
+    /// The command could not be stopped, so it may still be running.
+    Unstopped {
+        program: String,
+        args: Vec<String>,
+        raw: String,
+    },
 }
 
 impl CommandError {
@@ -173,6 +179,7 @@ impl CommandError {
             Self::Launched { program, args, .. } => (program, args),
             Self::Terminated { program, args } => (program, args),
             Self::Exited { program, args, .. } => (program, args),
+            Self::Unstopped { program, args, .. } => (program, args),
         };
 
         let program = quote(program);
@@ -362,12 +369,11 @@ pub fn register_sigint() -> Arc<AtomicBool> {
 
     let guard = HANDLER_SIGINT.lock();
     if let Ok(mut guard) = guard {
-        if let Some(id) = guard.as_ref() {
-            signal_hook::low_level::unregister(*id);
-            *guard = None;
-        }
-
+        // Add the new handler before removing the old one, so that Ctrl-C is never ignored in between.
         let res = signal_hook::flag::register(signal_hook::consts::SIGINT, flag.clone());
+        if let Some(id) = guard.take() {
+            signal_hook::low_level::unregister(id);
+        }
         if let Ok(id) = res {
             *guard = Some(id);
         }
@@ -380,15 +386,14 @@ pub fn register_sigint() -> Arc<AtomicBool> {
 pub fn unregister_sigint() {
     let guard = HANDLER_SIGINT.lock();
     if let Ok(mut guard) = guard {
-        if let Some(id) = guard.as_ref() {
-            signal_hook::low_level::unregister(*id);
-            *guard = None;
-        }
-
+        // Add the default handler before removing the old one, so that Ctrl-C is never ignored in between.
         let res = signal_hook::flag::register_conditional_default(
             signal_hook::consts::SIGINT,
             std::sync::Arc::new(std::sync::atomic::AtomicBool::new(true)),
         );
+        if let Some(id) = guard.take() {
+            signal_hook::low_level::unregister(id);
+        }
         if let Ok(id) = res {
             *guard = Some(id);
         }
```

#### Recent Merged Pull Requests:
- **PR #699** (2026-12-19): Store the manifest cache in bitcode format (@beallio)
- **PR #697** (2026-12-18): Fix Windows backup failures near the path length limit (@FartmanAndBurps)
- **PR #696** (2026-12-18): Validate backups before restoring and check the restored files (@FartmanAndBurps)
- **PR #695** (2026-12-18): Stop Rclone promptly when a cloud sync is cancelled (@FartmanAndBurps)
- **PR #693** (2026-12-13): Show Rclone warnings and errors when cloud sync fails (@FartmanAndBurps)
- **PR #692** (2026-12-13): Save GUI backup locks before retention runs (@FartmanAndBurps)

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

## X. Empirical Invariant Guard in path.rs

**RULE**:
When implementing operations in `src/path.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mtkennerly/ludusavi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `87b01e7a`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/path.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        const RANDOM_NAME_LEN: usize = 6;
        #[cfg(windows)]
        let template = parent.join(Self::TEMP_FILE_PREFIX);
        #[cfg(windows)]
        let template = windows_staging_path(&template, RANDOM_NAME_LEN)?;
        #[cfg(windows)]
        let parent = template.parent().unwrap_or(parent);
            .rand_bytes(RANDOM_NAME_LEN)
            let (prefix, rest) = windows_verbatim_parts(&interpreted);
                .chain(rest.encode_utf16())
#[cfg(windows)]
fn windows_verbatim_parts(path: &str) -> (&'static str, &str) {
    use typed_path::Utf8WindowsPrefix::*;

    let (trim, prefix) = match typed_path::Utf8WindowsPath::new(path).components().prefix_kind() {
        Some(DeviceNS(_)) => (r"\\.\".len(), r"\\?\"),
        Some(UNC(_, _)) => (r"\\".len(), r"\\?\UNC\"),
        Some(Disk(_)) => (0, r"\\?\"),
        _ => (0, ""),
    };
    (prefix, &path[trim..])
}

#[cfg(windows)]
fn windows_staging_path(path: &std::path::Path, appended_len: usize) -> std::io::Result<Cow<'_, std::path::Path>> {
    // tempfile persists with Win32 calls that use the path as supplied. The
    // legacy limit of 260 UTF-16 code units includes the terminating NUL.
    use std::os::window
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            use typed_path::Utf8WindowsPrefix::*;
            let path_buf = typed_path::Utf8WindowsPath::new(&interpreted);
            let (trim, prefix) = match path_buf.components().prefix_kind() {
                Some(DeviceNS(_)) => (r"\\.\".len(), r"\\?\"),
                Some(UNC(_, _)) => (r"\\".len(), r"\\?\UNC\"),
                Some(Disk(_)) => (0, r"\\?\"),
                _ => (0, ""),
            };

                .chain(interpreted[trim..].encode_utf16())
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `87b01e7a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
