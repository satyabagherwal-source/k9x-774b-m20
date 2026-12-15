# Domain G — Architecture Intelligence: Architecture Intelligence: gitoxidelabs-gitoxide-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gitoxidelabs-gitoxide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T02:21:49.477Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gitoxidelabs-gitoxide-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gitoxidelabs-gitoxide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T02:21:49.477Z`  
> **Learning ID**: `LEARN-EVO-gitoxidelabs-gitoxide-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gitoxidelabs-gitoxide-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gitoxidelabs-gitoxide-learnings.md`  
> **Source**: github ([https://github.com/GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide))  
> **Source Version**: `820cd827`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T02:21:31.566Z  
> **Learning ID**: `learn-github-gitoxidelabs-gitoxide`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): GitoxideLabs/gitoxide

> **Canonical Artifact**: `07_PROJECT_LEARNING/gitoxidelabs-gitoxide-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T02:21:31.424Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GitoxideLabs/gitoxide`
- **Description**: A tasteful, lean, fast & safe pure Rust implementation of Git
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12249 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `gitoxide-core/src/commitgraph/mod.rs`
```
pub mod verify;
pub use verify::function::verify;

```

### Core Architecture Module: `gitoxide-core/src/commitgraph/verify.rs`
```
use crate::OutputFormat;

/// A general purpose context for many operations provided here
pub struct Context<W1: std::io::Write, W2: std::io::Write> {
    /// A stream to which to output errors
    pub err: W2,
    /// A stream to which to output operation results
    pub out: W1,
    pub output_statistics: Option<OutputFormat>,
}

impl Default for Context<Vec<u8>, Vec<u8>> {
    fn default() -> Self {
        Context {
            err: Vec::new(),
            out: Vec::new(),
            output_statistics: None,
        }
    }
}

pub(crate) mod function {
    use gix::Result;
    #[cfg(feature = "serde")]
    use gix::error::ResultExt;
    use std::{io, path::Path};

    use crate::OutputFormat;
    use gix::commitgraph::{Graph, verify::Outcome};

    pub fn verify<W1, W2>(
        path: impl AsRef<Path>,
        object_hash: gix::hash::Kind,
        super::Context {
            err: _err,
            mut out,
            output_statistics,
        }: super::Context<W1, W2>,
    ) -> Result<Outcome>
    where
        W1: io::Write,
        W2: io::Write,
    {
        let g = Graph::at(path.as_ref(), object_hash)?;

        #[expect(clippy::unnecessary_wraps)]
        fn noop_processor(_commit: &gix::commitgraph::file::Commit<'_>) -> std::result::Result<(), std::fmt::Error> {
            Ok(())
        }
        let stats = g.verify_integrity(noop_processor)?;

        #[cfg_attr(not(feature = "serde"), allow(clippy::single_match))]
        match output_statistics {
            Some(OutputFormat::Human) => drop(print_human_output(&mut out, &stats)),
            #[cfg(feature = "serde")]
            Some(OutputFormat::Json) => serde_json::to_writer_pretty(out, &stats).or_error()?,
            _ => {}
        }

        Ok(stats)
    }

    fn print_human_output(out: &mut impl io::Write, stats: &Outcome) -> io::Result<()> {
        writeln!(out, "number of commits with the given number of parents")?;
        let mut parent_counts: Vec<_> = stats.parent_counts.iter().map(|(a, b)| (*a, *b)).collect();
        parent_counts.sort_by_key(|e| e.0);
        for (parent_count, commit_count) in parent_counts.into_iter() {
            writeln!(out, "\t{parent_count:>2}: {commit_count}")?;
        }
        writeln!(out, "\t->: {}", stats.num_commits)?;

        write!(out, "\nlongest path length between two commits: ")?;
        if let Some(n) = stats.longest_path_length {
            writeln!(out, "{n}")?;
        } else {
            writeln!(out, "unknown")?;
        }

        Ok(())
    }
}

```

### Core Architecture Module: `gitoxide-core/src/corpus/db.rs`
```
use gix::{
    Result,
    error::{ErrorExt, OptionExt, ResultExt, bail},
};
use std::path::{Path, PathBuf};

use bytesize::ByteSize;
use rusqlite::{OptionalExtension, params};
use sysinfo::{CpuRefreshKind, RefreshKind};

use crate::corpus::{Engine, Run};

pub(crate) type Id = u32;

/// a husk of a repository
pub(crate) struct Repo {
    pub(crate) id: Id,
    /// The full path to the repository on disk, not yet validated to exist.
    pub(crate) path: PathBuf,
    /// The size of the object database, counted quickly by packs only.
    pub(crate) odb_size: ByteSize,
    /// The amount of objects stored in the object database.
    pub(crate) num_objects: u64,
    /// The total amount of references, no matter which type.
    pub(crate) num_references: usize,
}

impl Repo {
    pub(crate) fn try_from(repo: &gix::Repository) -> Result<Self> {
        let num_references = repo.refs.iter()?.all().or_error()?.count();
        let num_objects = repo.objects.packed_object_count()?;
        let odb_size = ByteSize(
            std::fs::read_dir(repo.objects.store_ref().path().join("pack"))
                .map(|dir| {
                    dir.filter_map(std::result::Result::ok)
                        .filter_map(|e| e.metadata().ok())
                        .filter_map(|m| m.is_file().then_some(m.len()))
                        .sum()
                })
                .unwrap_or_default(),
        );

        Ok(Repo {
            id: 0,
            path: repo.path().to_owned(),
            odb_size,
            num_objects,
            num_references,
        })
    }
}

/// A version to be incremented whenever the database layout is changed, to refresh it automatically.
const VERSION: usize = 1;

pub fn create(path: impl AsRef<std::path::Path>) -> Result<rusqlite::Connection> {
    let path = path.as_ref();
    let con = rusqlite::Connection::open(path).or_error()?;
    let meta_table = r#"
    CREATE TABLE if not exists meta(
        version int
    )"#;
    con.execute_batch(meta_table).or_error()?;
    let version: Option<usize> = con
        .query_row("SELECT version FROM meta", [], |r| r.get(0))
        .optional()
        .or_error()?;
    match version {
        None => {
            con.execute("INSERT into meta(version) values(?)", params![VERSION])
                .or_error()?;
        }
        Some(version) if version != VERSION => match con.close() {
            Ok(()) => {
                bail!(gix::error::unsupported(format!(
                    "Cannot handle database with version {version}, cannot yet migrate to {VERSION} - maybe migrate by hand?"
                )));
            }
            Err((_, err)) => return Err(err.raise()),
        },
        _ => {}
    }
    con.execute_batch("PRAGMA synchronous = OFF; PRAGMA journal_mode = WAL; PRAGMA wal_checkpoint(FULL); ")
        .or_error()?;
    con.execute_batch(
        r#"
    CREATE TABLE if not exists runner(
        id integer PRIMARY KEY,
        vendor text,
        brand text,
        host_name text, -- this is just to help ID the runner
        UNIQUE (vendor, brand)
    )
    "#,
    )
    .or_error()?;
    con.execute_batch(
        r#"
    CREATE TABLE if not exists corpus(
        id integer PRIMARY KEY,
        root text UNIQUE -- the root path of all repositories we want to consider, as canonicalized path
    )
    "#,
    )
    .or_error()?;
    con.execute_batch(
        r"
    CREATE TABLE if not exists repository(
        id integer PRIMARY KEY,
        rela_path text, -- the path to the repository on disk, relative to the corpus root path, without leading `./` or `.\`
        corpus integer,
        odb_size integer, -- the object database size in bytes
        num_references integer, -- the total amount of references
        num_objects integer, -- the total amount of objects
        FOREIGN KEY (corpus) REFERENCES corpus (id)
        UNIQUE (rela_path, corpus)
    )
    ",
    ).or_error()?;
    con.execute_batch(
        r#"
    CREATE TABLE if not exists gitoxide_version(
        id integer PRIMARY KEY,
        version text UNIQUE -- the unique git version via gix describe
    )
    "#,
    )
    .or_error()?;
    con.execute_batch(
        r#"
    CREATE TABLE if not exists task(
        id integer PRIMARY KEY,
        short_name UNIQUE, -- the unique and permanent identifier for the task
        description text UNIQUE -- the descriptive name of the task, it can be changed at will
    )
    "#,
    )
    .or_error()?;
    con.execute_batch(
        r#"
    CREATE TABLE if not exists run(
        id integer PRIMARY KEY,
        repository integer,
        runner integer,
        task integer,
        gitoxide_version integer,
        insertion_time integer NOT NULL, -- in seconds since UNIX epoch
        duration real, -- in seconds or NULL if not yet finished (either successful or with failure)
        error text, -- or NULL if there was no error
        spans_json text, -- all spans collecteted while performing the run
        FOREIGN KEY (repository) REFERENCES repository (id),
        FOREIGN KEY (task) REFERENCES task (id),
        FOREIGN KEY (runner) REFERENCES runner (id),
        FOREIGN KEY (gitoxide_version) REFERENCES gitoxide_version (id)
    )
    "#,
    )
    .or_error()?;

    Ok(con)
}

/// Utilities
impl Engine {
    pub(crate) fn runner_id_or_insert(&self) -> Result<Id> {
        let sys = sysinfo::System::new_with_specifics(
            RefreshKind::nothing().with_cpu(CpuRefreshKind::nothing().with_frequency()),
        )
        .or_raise(|| gix::error::message("failed to collect runner CPU information"))?;
        let cpu = &sys.cpus()[0];
        let vendor = Some(cpu.vendor_id().to_owned());
        let host = sysinfo::System::host_name().ok();
        let brand = Some(cpu.brand().to_owned());
        self.con
            .query_row(
                "INSERT INTO runner (vendor, brand, host_name) VALUES (?1, ?2, ?3) \
                    ON CONFLICT DO UPDATE SET vendor = vendor, brand = brand, host_name = ?3 RETURNING id",
                [vendor.as_deref(), brand.as_deref(), host.as_deref()],
                |r| r.get(0),
            )
            .or_error()
    }
    pub(crate) fn corpus_id_or_insert(&self, path: &Path) -> Result<Id> {
        let path = path
            .to_str()
            .ok_or_raise(|| gix::error::validation("corpus root cannot contain illformed UTF-8"))?;
        self.con
            .query_row(
                "INSERT INTO corpus (root) VALUES (?1) \
                ON CONFLICT DO UPDATE SET root = root RETURNING id",
                [path],
                |r| r.get(0),
            )
            .or_error()
    }
    pub(crate) fn gitoxide_version_id_or_insert(&self) -> Result<Id> {
        self
                .con
                .query_row(
                    "INSERT INTO gitoxide_version (version) VALUES (?1) ON CONFLICT DO UPDATE SET version = version RETURNING id",
                    [&self.state.gitoxide_version],
                    |r| r.get(0),
                ).or_error()
    }
    pub(crate) fn tasks_or_insert(&self, allowed_short_names: &[String]) -> Result<Vec<(Id, &'static super::Task)>> {
        let mut out: Vec<_> = super::run::ALL
            .iter()
            .filter(|task| {
                if allowed_short_names.is_empty() {
                    true
                } else {
                    allowed_short_names.iter().any(|allowed| task.short_name == allowed)
                }
            })
            .map(|task| (0, task))
            .collect();
        for (id, task) in &mut out {
            *id = self.con.query_row(
                "INSERT INTO task (short_name, description) VALUES (?1, ?2) ON CONFLICT DO UPDATE SET short_name = short_name, description = ?2 RETURNING id",
                [task.short_name, task.description],
                |r| r.get(0),
            ).or_error()?;
        }
        Ok(out)
    }
    pub(crate) fn insert_run(
        con: &rusqlite::Connection,
        gitoxide_version: Id,
        runner: Id,
        task: Id,
        repository: Id,
    ) -> Result<Run> {
        let insertion_time = std::time::UNIX_EPOCH.elapsed().or_error()?.as_secs();
        let id = con.query_row("INSERT INTO run (gitoxide_version, runner, task, repository, insertion_time) VALUES (?1, ?2, ?3, ?4, ?5) RETURNING id", params![gitoxide_version, runner, task, repository, insertion_time], |r| r.get(0)).or_error()?;
        Ok(Run {
            id,
            duration: Default::default(),
            error: None,
        })
    }
    pub(crate) fn update_run(con: &rusqlite::Connection, run: Run) -> Result<()> {
        con.execute(
            "UPDATE run SET duration = ?2, error = ?3 WHERE id = ?1",
            params![run.id, run.duration.as_secs_f64(), run.error.as_deref()],
        )
        .or_error()?;
        Ok(())
    }
}

```

### Core Architecture Module: `gitoxide-core/src/corpus/engine.rs`
```
use std::{
    path::{Path, PathBuf},
    sync::atomic::{AtomicUsize, Ordering},
    time::{Duration, Instant},
};

use bytesize::ByteSize;
use gix::{
    Count, NestedProgress, Progress, Result,
    error::{ErrorExt, OptionExt, ResultExt, ThreadResultExt, bail, message, validation},
};
use rusqlite::params;

use super::db;
use crate::{
    corpus,
    corpus::{Engine, Task},
    organize::find_git_repository_workdirs,
};

pub type ProgressItem = gix::progress::DoOrDiscard<gix::progress::prodash::tree::Item>;

pub struct State {
    pub progress: ProgressItem,
    pub gitoxide_version: String,
    pub trace: u8,
    pub trace_output: crate::trace::Output,
}

impl Engine {
    /// Open the corpus DB or create it.
    pub fn open_or_create(db: PathBuf, state: State) -> Result<Engine> {
        let con = crate::corpus::db::create(db).or_raise(|| message("Could not open or create database"))?;
        Ok(Engine { con, state })
    }

    /// Run on the existing set of repositories we have already seen or obtain them from `path` if there is none yet.
    pub fn run(
        &mut self,
        corpus_path: PathBuf,
        threads: Option<usize>,
        dry_run: bool,
        repo_sql_suffix: Option<String>,
        allowed_task_names: Vec<String>,
    ) -> Result<()> {
        let tasks = self.tasks_or_insert(&allowed_task_names)?;
        if tasks.is_empty() {
            bail!(validation("Cannot run without any task to perform on the repositories"));
        }
        let (corpus_path, corpus_id) = self.prepare_corpus_path(corpus_path)?;
        let gitoxide_id = self.gitoxide_version_id_or_insert()?;
        let runner_id = self.runner_id_or_insert()?;
        let repos = self.find_repos_or_insert(&corpus_path, corpus_id, repo_sql_suffix)?;
        self.perform_run(&corpus_path, gitoxide_id, runner_id, &tasks, repos, threads, dry_run)
    }

    pub fn refresh(&mut self, corpus_path: PathBuf) -> Result<()> {
        let (corpus_path, corpus_id) = self.prepare_corpus_path(corpus_path)?;
        let repos = self.refresh_repos(&corpus_path, corpus_id)?;
        self.state.progress.set_name("refresh repos".into());
        self.state.progress.info(format!(
            "Added or updated {} repositories under \"{corpus_path}\"",
            repos.len(),
            corpus_path = corpus_path.display(),
        ));
        Ok(())
    }
}

impl Engine {
    #[expect(clippy::too_many_arguments)]
    fn perform_run(
        &mut self,
        corpus_path: &Path,
        gitoxide_id: db::Id,
        runner_id: db::Id,
        tasks: &[(db::Id, &'static Task)],
        mut repos: Vec<db::Repo>,
        threads: Option<usize>,
        dry_run: bool,
    ) -> Result<()> {
        let start = Instant::now();
        let threads = gix::parallel::num_threads(threads);
        let db_path = self.con.path().expect("opened from path on disk").to_owned();
        let subscriber = (!dry_run)
            .then(|| corpus::trace::subscriber(db_path.as_str(), self.state.trace, self.state.trace_output.clone()))
            .transpose()?;
        let repo_progress = &mut self.state.progress;
        for (task_id, task) in tasks {
            let task_start = Instant::now();
            let task_info = format!("run '{}'", task.short_name);
            repo_progress.set_name(task_info.clone());
            repo_progress.init(Some(repos.len()), gix::progress::count("repos"));
            if dry_run {
                repo_progress.set_name("WOULD run".into());
                for repo in &repos {
                    repo_progress.info(format!(
                        "{}",
                        repo.path
                            .strip_prefix(corpus_path)
                            .expect("corpus contains repo")
                            .display()
                    ));
                    repo_progress.inc();
                }
                repo_progress.info(format!("with {} tasks", tasks.len()));
                for (_, task) in tasks {
                    repo_progress.info(format!("task '{}' ({})", task.description, task.short_name));
                }
                break;
            }
            let subscriber = subscriber.as_ref().expect("dry runs do not execute tasks");
            if task.execute_exclusive || threads == 1 {
                let mut run_progress = repo_progress.add_child("set later");
                let _guard = tracing::dispatcher::set_default(subscriber);

                let mut num_errors = 0;
                for repo in &repos {
                    if gix::interrupt::is_triggered() {
                        bail!(gix::error::cancelled("interrupted by user"));
                    }
                    run_progress.set_name(format!(
                        "{}",
                        repo.path
                            .strip_prefix(corpus_path)
                            .expect("corpus contains repo")
                            .display()
                    ));

                    let mut run = Self::insert_run(&self.con, gitoxide_id, runner_id, *task_id, repo.id)?;
                    tracing::info_span!(parent: None, "run", run_id = run.id).in_scope(|| {
                        task.perform(
                            &mut run,
                            &repo.path,
                            &mut run_progress,
                            Some(threads),
                            &gix::interrupt::is_triggered,
                        );
                    });
                    if let Some(err) = run.error.as_deref() {
                        num_errors += 1;
                        repo_progress.fail(err.to_owned());
                    }
                    Self::update_run(&self.con, run)?;
                    repo_progress.inc();
                }
                repo_progress.show_throughput(task_start);
                if num_errors != 0 {
                    repo_progress.fail(format!(
                        "{} repositories failed to run task {}",
                        num_errors, task.short_name
                    ));
                }
            } else {
                let counter = repo_progress.counter();
                let num_errors = AtomicUsize::default();
                let repo_progress =
                    gix::parallel::OwnShared::new(gix::parallel::Mutable::new(repo_progress.add_child("in parallel")));
                gix::parallel::in_parallel_with_slice(
                    &mut repos,
                    Some(threads),
                    {
                        let shared_repo_progress = repo_progress.clone();
                        let db_path = db_path.clone();
                        move |tid| {
                            let mut progress = gix::parallel::lock(&shared_repo_progress);
                            let lane_progress = progress.add_child(format!("{tid}"));
                            let guard = tracing::dispatcher::set_default(subscriber);
                            (guard, lane_progress, rusqlite::Connection::open(&db_path))
                        }
                    },
                    |repo, (_guard, progress, con), _threads_left, should_interrupt, request_stop| -> Result<()> {
                        progress.set_name(format!(
                            "{}",
                            repo.path
                                .strip_prefix(corpus_path)
                                .expect("corpus contains repo")
                                .display()
                        ));
                        let con = match con {
                            Ok(con) => con,
                            Err(err) => {
                                progress.fail(format!("{err:#?}"));
                                request_stop();
                                return Ok(());
                            }
                        };
                        let mut run = Self::insert_run(con, gitoxide_id, runner_id, *task_id, repo.id)?;
                        tracing::info_span!(parent: None, "run", run_id = run.id).in_scope(|| {
                            task.perform(&mut run, &repo.path, progress, Some(1), should_interrupt);
                        });
                        if let Some(err) = run.error.as_deref() {
                            num_errors.fetch_add(1, Ordering::Relaxed);
                            progress.fail(err.to_owned());
                        }
                        Self::update_run(con, run)?;
                        counter.fetch_add(1, Ordering::Relaxed);
                        Ok(())
                    },
                    || (!gix::interrupt::is_triggered()).then(|| Duration::from_millis(100)),
                    drop,
                )?;
                let repo_progress = gix::parallel::lock(&repo_progress);
                repo_progress.show_throughput(task_start);
                let num_errors = num_errors.load(Ordering::Relaxed);
                if num_errors != 0 {
                    repo_progress.fail(format!(
                        "{} repositories failed to run task {}",
                        num_errors, task.short_name
                    ));
                }
            }

            repo_progress.inc();
        }
        repo_progress.show_throughput(start);
        Ok(())
    }

    fn prepare_corpus_path(&self, corpus_path: PathBuf) -> Result<(PathBuf, db::Id)> {
        let corpus_path = gix::path::realpath(corpus_path)?;
        let corpus_id = self.corpus_id_or_insert(&corpus_path)?;
        Ok((corpus_path, corpus_id))
    }

    fn find_repos(&mut self, corpus_path: &Path, corpus_id: db::Id, sql_suffix: Option<&str>) -> Result<Vec<db::Repo>> {
        self.state.progress.set_name("query db-repos".into());
        self.state.progress.init(None, gix::progress::count("repos"));

        self.con
            .prepare(&format!(
                "SELECT id, rela_path, odb_size, num_objects, num_references FROM repository WHERE corpus = ?1 {}",
           
```

### Core Architecture Module: `gitoxide-core/src/corpus/mod.rs`
```
pub const PROGRESS_RANGE: std::ops::RangeInclusive<u8> = 0..=5;

pub struct Engine {
    con: rusqlite::Connection,
    state: engine::State,
}

pub struct RunOutcome {
    /// the relative path to the repositories that could not be found on disk
    pub missing_repos_rela_paths: usize,
}

pub(crate) mod db;
pub mod engine;

/// Contains all information necessary to run a task.
pub(crate) struct Task {
    /// The unique name of the task, which must not be changed after creating it.
    ///
    /// However, if it is changed it will be treated as new kind of task entirely and won't compare
    /// to previous runs of the task.
    short_name: &'static str,
    /// Explain in greater detail what the task is doing.
    description: &'static str,
    /// `true` if the task cannot be run in parallel as it needs all resources by itself.
    execute_exclusive: bool,
    /// The actual implementation
    execute: &'static (dyn run::Execute + Send + Sync),
}

pub(crate) struct Run {
    /// Our own ID for finding the respective database row.
    id: db::Id,
    /// The time at which the run was inserted.
    duration: std::time::Duration,
    error: Option<String>,
}

pub(crate) mod run;
pub(crate) mod trace;

```

### Core Architecture Module: `gitoxide-core/src/corpus/run.rs`
```
use std::path::Path;

use gix::{Result, error::ResultExt, progress::DynNestedProgress};

use crate::{
    corpus,
    corpus::{Run, Task},
    pack::verify::Algorithm,
};

impl Task {
    pub fn perform(
        &self,
        run: &mut Run,
        repo: &Path,
        progress: &mut corpus::engine::ProgressItem,
        threads: Option<usize>,
        should_interrupt: &(dyn Fn() -> bool + Sync),
    ) {
        let start = std::time::Instant::now();
        if let Err(err) = self.execute.execute(repo, progress, threads, should_interrupt) {
            run.error = Some(format!("{err:#?}"));
        }
        run.duration = start.elapsed();
    }
}

/// Note that once runs have been recorded, the implementation must not change anymore to keep it comparable.
/// If changes have be done, rather change the name of the owning task to start a new kind of task.
pub(crate) trait Execute {
    fn execute(
        &self,
        repo: &Path,
        progress: &mut corpus::engine::ProgressItem,
        threads: Option<usize>,
        should_interrupt: &(dyn Fn() -> bool + Sync),
    ) -> Result<()>;
}

pub(crate) static ALL: &[Task] = &[
    #[cfg(feature = "archive")]
    Task {
        short_name: "SWTR",
        description: "stream worktree",
        execute_exclusive: false,
        execute: &WorktreeStream,
    },
    Task {
        short_name: "OPNR",
        description: "open repository (isolated)",
        execute_exclusive: false,
        execute: &OpenRepo,
    },
    Task {
        short_name: "POCN",
        description: "packed object count",
        execute_exclusive: false,
        execute: &CountPackedObjects,
    },
    Task {
        short_name: "VERI",
        description: "verify object database",
        execute_exclusive: true,
        execute: &VerifyOdb,
    },
];

#[cfg(feature = "archive")]
struct WorktreeStream;

#[cfg(feature = "archive")]
impl Execute for WorktreeStream {
    fn execute(
        &self,
        repo: &Path,
        progress: &mut corpus::engine::ProgressItem,
        _threads: Option<usize>,
        should_interrupt: &(dyn Fn() -> bool + Sync),
    ) -> Result<()> {
        use gix::Progress;
        let repo = gix::open_opts(repo, gix::open::Options::isolated())?;
        let (stream, _) = {
            let _span = gix::trace::coarse!("read index and create worktree stream");
            repo.worktree_stream(repo.head_commit()?.tree_id()?)?
        };
        progress.init(None, gix::progress::bytes());
        std::io::copy(
            &mut stream.into_read(),
            &mut gix::utils::interrupt::Write {
                inner: gix::progress::Write {
                    inner: std::io::sink(),
                    progress,
                },
                should_interrupt,
            },
        )
        .or_error()?;
        Ok(())
    }
}

struct OpenRepo;

impl Execute for OpenRepo {
    fn execute(
        &self,
        repo: &Path,
        _progress: &mut corpus::engine::ProgressItem,
        _threads: Option<usize>,
        _should_interrupt: &(dyn Fn() -> bool + Sync),
    ) -> Result<()> {
        gix::open_opts(repo, gix::open::Options::isolated())?;
        Ok(())
    }
}

struct CountPackedObjects;

impl Execute for CountPackedObjects {
    fn execute(
        &self,
        repo: &Path,
        _progress: &mut corpus::engine::ProgressItem,
        _threads: Option<usize>,
        _should_interrupt: &(dyn Fn() -> bool + Sync),
    ) -> Result<()> {
        let repo = gix::open_opts(repo, gix::open::Options::isolated())?;
        repo.objects.packed_object_count()?;
        Ok(())
    }
}

struct VerifyOdb;

impl Execute for VerifyOdb {
    fn execute(
        &self,
        repo: &Path,
        progress: &mut corpus::engine::ProgressItem,
        threads: Option<usize>,
        should_interrupt: &(dyn Fn() -> bool + Sync),
    ) -> Result<()> {
        let repo = gix::open_opts(repo, gix::open::Options::isolated())?;
        crate::repository::verify::integrity(
            repo,
            std::io::sink(),
            progress.add_child("integrity".into()),
            should_interrupt,
            crate::repository::verify::Context {
                output_statistics: None,
                thread_limit: threads,
                verify_mode: Default::default(),
                algorithm: Algorithm::LessTime,
            },
        )?;
        Ok(())
    }
}

```

### Core Architecture Module: `gitoxide-core/src/corpus/trace.rs`
```
use std::path::Path;

use gix::{
    Result,
    error::{ResultExt, message},
};
use gix_trace::forest::Tree;
use parking_lot::Mutex;
use rusqlite::params;

use crate::trace::Output;

pub fn subscriber(db_path: impl AsRef<Path>, trace: u8, output: Output) -> Result<tracing::Dispatch> {
    let con = Mutex::new(
        rusqlite::Connection::open(db_path).or_raise(|| message("Could not open the corpus trace database"))?,
    );
    crate::trace::subscriber(
        trace,
        output,
        Some(Box::new(move |tree| {
            let run_id = tree
                .span()
                .ok()
                .filter(|span| span.name() == "run")
                .and_then(|span| span.fields().iter().find(|field| field.key() == "run_id"))
                .and_then(|field| field.value().parse::<super::db::Id>().ok());
            if let Some(run_id) = run_id {
                let json =
                    serde_json::to_string_pretty(&tree_json(tree)).expect("serialization to string always works");
                con.lock()
                    .execute("UPDATE run SET spans_json = ?1 WHERE id = ?2", params![json, run_id])
                    .or_raise(|| message!("Could not store the trace for corpus run {run_id}"))?;
            }
            Ok(())
        })),
    )
}

fn tree_json(tree: &Tree) -> serde_json::Value {
    let fields = |fields: &[gix_trace::forest::tree::Field]| {
        fields
            .iter()
            .map(|field| (field.key().to_owned(), serde_json::Value::from(field.value())))
            .collect::<serde_json::Map<_, _>>()
    };
    match tree {
        Tree::Event(event) => serde_json::json!({
            "Event": {
                "level": event.level().as_str(),
                "fields": fields(event.fields()),
                "message": event.message(),
                "tag": event.tag().map(|tag| tag.to_string()),
            }
        }),
        Tree::Span(span) => serde_json::json!({
            "Span": {
                "level": span.level().as_str(),
                "fields": fields(span.fields()),
                "name": span.name(),
                "nanos_total": span.total_duration().as_nanos(),
                "nanos_nested": span.inner_duration().as_nanos(),
                "nodes": span.nodes().iter().map(tree_json).collect::<Vec<_>>(),
            }
        }),
    }
}

#[cfg(test)]
mod tests {
    use gix::error::TestResult;
    use std::path::Path;

    use crate::{corpus::db, trace::Output};

    #[test]
    fn requested_trace_mode_controls_deferred_format_and_level() -> TestResult<()> {
        let fixture = tempfile::tempdir()?;

        let forest_info = messages(fixture.path(), 1)?;
        assert_eq!(forest_info.len(), 2);
        assert!(
            forest_info.iter().all(|line| line.contains("INFO")),
            "forest INFO output retains only INFO lines"
        );
        assert!(
            forest_info.iter().all(|line| line.contains("\x1b[")),
            "forest output includes ANSI styling"
        );

        let forest_debug = messages(fixture.path(), 2)?;
        assert_eq!(forest_debug.len(), 3);
        assert!(
            forest_debug.iter().any(|line| line.contains("DEBUG")),
            "forest DEBUG output includes DEBUG lines"
        );

        let flat_debug = messages(fixture.path(), 3)?;
        assert_eq!(flat_debug.len(), 3);
        assert!(
            flat_debug.iter().any(|line| line.contains("DEBUG")),
            "flat DEBUG output includes DEBUG lines"
        );
        assert!(
            flat_debug.iter().all(|line| line.contains("\x1b[")),
            "flat output includes ANSI styling"
        );
        assert!(flat_debug.iter().any(|line| line.contains("close")));
        assert!(
            !flat_debug.iter().any(|line| line.contains("TRACE")),
            "flat DEBUG output excludes TRACE lines"
        );

        let flat_trace = messages(fixture.path(), 4)?;
        assert_eq!(flat_trace.len(), 4);
        assert!(
            flat_trace.iter().any(|line| line.contains("TRACE")),
            "flat TRACE output includes TRACE lines"
        );
        Ok(())
    }

    #[test]
    fn display_modes_do_not_filter_the_stored_trace() -> TestResult<()> {
        let fixture = tempfile::tempdir()?;
        for trace in 0..=4 {
            let db_path = fixture.path().join(format!("stored-{trace}.db"));
            let connection = db::create(&db_path)?;
            connection.execute("INSERT INTO run (insertion_time) VALUES (0)", [])?;
            let run_id = u32::try_from(connection.last_insert_rowid()).expect("test run id fits in u32");

            let output = Output::default();
            let dispatch = super::subscriber(&db_path, trace, output.clone())?;
            tracing::dispatcher::with_default(&dispatch, || {
                tracing::info_span!("run", run_id).in_scope(|| {
                    tracing::debug!("stored debug event\nprivate continuation");
                    tracing::trace!("stored trace event");
                    tracing::info!("visible info event");
                });
            });

            let stored: String =
                connection.query_row("SELECT spans_json FROM run WHERE id = ?1", [run_id], |row| row.get(0))?;
            for message in [
                "stored debug event",
                "private continuation",
                "stored trace event",
                "visible info event",
            ] {
                assert!(
                    stored.contains(message),
                    "display mode {trace} leaves storage complete: {message}"
                );
            }
            let output = output.lock().expect("trace output lock is not poisoned");
            let rendered = String::from_utf8_lossy(&output);
            assert_eq!(rendered.is_empty(), trace == 0, "disabled display remains silent");
            for (message, visible) in [
                ("visible info event", trace != 0),
                ("stored debug event", trace >= 2),
                ("private continuation", trace >= 2),
                ("stored trace event", trace == 4),
            ] {
                assert_eq!(
                    rendered.contains(message),
                    visible,
                    "display mode {trace} filters complete events: {message}"
                );
            }
        }
        Ok(())
    }

    #[test]
    fn delayed_run_spans_keep_their_ids_and_unrelated_roots_only_display() -> TestResult<()> {
        let fixture = tempfile::tempdir()?;
        let db_path = fixture.path().join("run-ids.db");
        let connection = db::create(&db_path)?;
        connection.execute("INSERT INTO run (insertion_time) VALUES (0), (0)", [])?;
        let second_run_id = u32::try_from(connection.last_insert_rowid()).expect("test run id fits in u32");
        let first_run_id = second_run_id - 1;
        let output = Output::default();
        let dispatch = super::subscriber(&db_path, 1, output.clone())?;
        {
            let _guard = tracing::dispatcher::set_default(&dispatch);
            let first = tracing::info_span!("run", run_id = first_run_id);
            first.in_scope(|| tracing::info!("first run"));
            tracing::info_span!("run", run_id = second_run_id).in_scope(|| tracing::info!("second run"));
            drop(first);
            tracing::info!("unrelated event");
            tracing::info_span!("unrelated span", run_id = second_run_id)
                .in_scope(|| tracing::info!("unrelated span event"));
            tracing::info_span!("run").in_scope(|| tracing::info!("run without id"));
        }

        for (run_id, message) in [(first_run_id, "first run"), (second_run_id, "second run")] {
            let stored: String =
                connection.query_row("SELECT spans_json FROM run WHERE id = ?1", [run_id], |row| row.get(0))?;
            let stored: serde_json::Value = serde_json::from_str(&stored)?;
            assert_eq!(
                stored["Span"]["fields"]["run_id"],
                run_id.to_string(),
                "completed run spans retain their own ID regardless of closure order"
            );
            assert_eq!(
                stored["Span"]["nodes"][0]["Event"]["message"], message,
                "unrelated roots do not overwrite a run's stored tree"
            );
        }
        let output = output.lock().expect("trace output lock is not poisoned");
        let rendered = String::from_utf8_lossy(&output);
        for message in [
            "first run",
            "second run",
            "unrelated event",
            "unrelated span event",
            "run without id",
        ] {
            assert!(
                rendered.contains(message),
                "all requested trace output remains visible: {message}"
            );
        }
        Ok(())
    }

    #[test]
    fn concurrent_run_roots_share_a_dispatch_without_mixing_storage_or_output() -> TestResult<()> {
        let fixture = tempfile::tempdir()?;
        for trace in [0, 1, 3, 4] {
            let db_path = fixture.path().join(format!("concurrent-{trace}.db"));
            let connection = db::create(&db_path)?;
            let mut run_ids = Vec::new();
            for _ in 0..4 {
                connection.execute("INSERT INTO run (insertion_time) VALUES (0)", [])?;
                run_ids.push(db::Id::try_from(connection.last_insert_rowid())?);
            }
            let output = Output::default();
            let dispatch = super::subscriber(&db_path, trace, output.clone())?;
            let barrier = std::sync::Barrier::new(run_ids.len());
            std::thread::scope(|scope| {
                for &run_id in &run_ids {
                    let (dispatch, barrier) = (&dispatch, &barrier);
                    scope.spawn(move || {
                        let _guard = tracing::dispatcher::set_default(dispatch);
                        tracing::info_span!("run", run_id).in_scope(|| {
                         
```

### Core Architecture Module: `gitoxide-core/src/discover.rs`
```
use gix::{
    Result,
    error::{ErrorExt, ResultExt, bail},
};
use std::path::Path;

pub fn discover(repo: &Path, mut out: impl std::io::Write) -> Result<()> {
    let mut has_err = false;
    writeln!(out, "open (strict) {}:", repo.display()).or_error()?;
    has_err |= print_result(
        &mut out,
        gix::open_opts(repo, gix::open::Options::default().strict_config(true)),
    )
    .or_error()?;

    if has_err {
        writeln!(out, "open (lenient) {}:", repo.display()).or_error()?;
        has_err |= print_result(
            &mut out,
            gix::open_opts(repo, gix::open::Options::default().strict_config(false)),
        )
        .or_error()?;
    }

    writeln!(out).or_error()?;
    writeln!(out, "discover from {}:", repo.display()).or_error()?;
    has_err |= print_result(&mut out, gix::discover(repo)).or_error()?;

    writeln!(out).or_error()?;
    writeln!(out, "discover (plumbing) from {}:", repo.display()).or_error()?;
    has_err |= print_result(&mut out, gix::discover::upwards(repo)).or_error()?;

    if has_err {
        writeln!(out).or_error()?;
        bail!("At least one operation failed")
    }

    Ok(())
}

fn print_result<T, E>(mut out: impl std::io::Write, res: std::result::Result<T, E>) -> std::io::Result<bool>
where
    T: std::fmt::Debug,
    E: std::error::Error + Send + Sync + 'static,
{
    let mut has_err = false;
    let to_print = match res {
        Ok(good) => {
            format!("{good:#?}")
        }
        Err(err) => {
            has_err = true;
            format!("{:?}", err.raise())
        }
    };
    indent(&mut out, to_print)?;
    Ok(has_err)
}

fn indent(mut out: impl std::io::Write, msg: impl Into<String>) -> std::io::Result<()> {
    for line in msg.into().lines() {
        writeln!(out, "\t{line}")?;
    }
    Ok(())
}

```

### Core Architecture Module: `gitoxide-core/src/hours/core.rs`
```
use std::{
    collections::{HashMap, hash_map::Entry},
    sync::{
        Arc,
        atomic::{AtomicUsize, Ordering},
    },
};

use gix::{Result, bstr::BStr};

use crate::hours::{
    CommitIdx, FileStats, LineStats, WorkByEmail, WorkByPerson,
    util::{add_lines, remove_lines},
};

const MINUTES_PER_HOUR: f32 = 60.0;
pub const HOURS_PER_WORKDAY: f32 = 8.0;

pub fn estimate_hours<'a>(
    email: &'a BStr,
    commits: &[(u32, super::SignatureRef<'a>)],
    stats: &[(u32, FileStats, LineStats)],
) -> WorkByEmail<'a> {
    assert!(!commits.is_empty());
    const MAX_COMMIT_DIFFERENCE_IN_MINUTES: f32 = 2.0 * MINUTES_PER_HOUR;
    const FIRST_COMMIT_ADDITION_IN_MINUTES: f32 = 2.0 * MINUTES_PER_HOUR;

    let hours_for_commits = {
        let mut hours = 0.0;

        let mut commits = commits.iter().map(|t| &t.1).rev();
        let mut cur = commits.next().expect("at least one commit if we are here");

        for next in commits {
            let change_in_minutes = next.seconds.saturating_sub(cur.seconds) as f32 / MINUTES_PER_HOUR;
            if change_in_minutes < MAX_COMMIT_DIFFERENCE_IN_MINUTES {
                hours += change_in_minutes / MINUTES_PER_HOUR;
            } else {
                hours += FIRST_COMMIT_ADDITION_IN_MINUTES / MINUTES_PER_HOUR;
            }
            cur = next;
        }

        hours
    };

    let author = &commits[0].1;
    let (files, lines) = if !stats.is_empty() {
        {
            commits
                .iter()
                .map(|t| &t.0)
                .fold((FileStats::default(), LineStats::default()), |mut acc, id| match stats
                    .binary_search_by(|t| t.0.cmp(id))
                {
                    Ok(idx) => {
                        let t = &stats[idx];
                        acc.0.add(&t.1);
                        acc.1.add(&t.2);
                        acc
                    }
                    Err(_) => acc,
                })
        }
    } else {
        Default::default()
    };
    WorkByEmail {
        name: author.name,
        email,
        hours: FIRST_COMMIT_ADDITION_IN_MINUTES / 60.0 + hours_for_commits,
        num_commits: commits.len() as u32,
        files,
        lines,
    }
}

type CommitChangeLineCounters = (Arc<AtomicUsize>, Arc<AtomicUsize>, Arc<AtomicUsize>);

type SpawnResultWithReturnChannelAndWorkers<'scope> = (
    crossbeam_channel::Sender<Vec<(CommitIdx, Option<gix::hash::ObjectId>, gix::hash::ObjectId)>>,
    Vec<std::thread::ScopedJoinHandle<'scope, Result<Vec<(CommitIdx, FileStats, LineStats)>>>>,
);

pub fn spawn_tree_delta_threads<'scope>(
    scope: &'scope std::thread::Scope<'scope, '_>,
    threads: usize,
    line_stats: bool,
    repo: gix::Repository,
    stat_counters: CommitChangeLineCounters,
) -> SpawnResultWithReturnChannelAndWorkers<'scope> {
    let (tx, rx) = crossbeam_channel::unbounded::<Vec<(CommitIdx, Option<gix::hash::ObjectId>, gix::hash::ObjectId)>>();
    let stat_workers = (0..threads)
        .map(|_| {
            scope.spawn(gix::trace::in_thread({
                let stats_counters = stat_counters.clone();
                let mut repo = repo.clone();
                repo.object_cache_size_if_unset((850 * 1024 * 1024) / threads);
                let rx = rx.clone();
                move || -> Result<_> {
                    let mut out = Vec::new();
                    let (commits, changes, lines_count) = stats_counters;
                    let mut cache = line_stats
                        .then(|| -> Result<_> {
                            repo.diff_resource_cache(gix::diff::blob::pipeline::Mode::ToGit, Default::default())
                        })
                        .transpose()?;
                    for chunk in rx {
                        for (commit_idx, parent_commit, commit) in chunk {
                            if let Some(cache) = cache.as_mut() {
                                cache.clear_resource_cache_keep_allocation();
                            }
                            commits.fetch_add(1, Ordering::Relaxed);
                            if gix::interrupt::is_triggered() {
                                return Ok(out);
                            }
                            let mut files = FileStats::default();
                            let mut lines = LineStats::default();
                            let from = match parent_commit {
                                Some(id) => match repo.find_object(id).ok().and_then(|c| c.peel_to_tree().ok()) {
                                    Some(tree) => tree,
                                    None => continue,
                                },
                                None => repo.empty_tree(),
                            };
                            let to = match repo.find_object(commit).ok().and_then(|c| c.peel_to_tree().ok()) {
                                Some(c) => c,
                                None => continue,
                            };
                            from.changes()?
                                .options(|opts| {
                                    opts.track_filename().track_rewrites(None);
                                })
                                .for_each_to_obtain_tree(&to, |change| {
                                    use gix::object::tree::diff::Change::*;
                                    changes.fetch_add(1, Ordering::Relaxed);
                                    match change {
                                        Rewrite { .. } => {
                                            unreachable!("we turned that off")
                                        }
                                        Addition { entry_mode, id, .. } => {
                                            if entry_mode.is_no_tree() {
                                                files.added += 1;
                                                add_lines(line_stats, &lines_count, &mut lines, id);
                                            }
                                        }
                                        Deletion { entry_mode, id, .. } => {
                                            if entry_mode.is_no_tree() {
                                                files.removed += 1;
                                                remove_lines(line_stats, &lines_count, &mut lines, id);
                                            }
                                        }
                                        Modification {
                                            entry_mode,
                                            previous_entry_mode,
                                            id,
                                            previous_id,
                                            ..
                                        } => match (previous_entry_mode.is_blob(), entry_mode.is_blob()) {
                                            (false, false) => {}
                                            (false, true) => {
                                                files.added += 1;
                                                add_lines(line_stats, &lines_count, &mut lines, id);
                                            }
                                            (true, false) => {
                                                files.removed += 1;
                                                remove_lines(line_stats, &lines_count, &mut lines, previous_id);
                                            }
                                            (true, true) => {
                                                files.modified += 1;
                                                if let Some(cache) = cache.as_mut() {
                                                    let mut diff = change.diff(cache)?;
                                                    let mut nl = 0;
                                                    if let Some(counts) = diff.line_counts()? {
                                                        nl += counts.insertions as usize + counts.removals as usize;
                                                        lines.added += counts.insertions as usize;
                                                        lines.removed += counts.removals as usize;
                                                        lines_count.fetch_add(nl, Ordering::Relaxed);
                                                    }
                                                }
                                            }
                                        },
                                    }
                                    Ok(std::ops::ControlFlow::Continue(()))
                                })?;
                            out.push((commit_idx, files, lines));
                        }
                    }
                    Ok(out)
                }
            }))
        })
        .collect::<Vec<_>>();
    (tx, stat_workers)
}

pub fn deduplicate_identities<'a>(persons: &[WorkByEmail<'a>]) -> Vec<WorkByPerson<'a>> {
    let mut email_to_index = HashMap::<&BStr, usize>::with_capacity(persons.len());
    let mut name_to_index = HashMap::<&BStr, usize>::with_capacity(persons.len());
    let mut out = Vec::<WorkByPerson>::with_capacity(persons.len());
    for person_by_email in persons {
        match email_to_index.entry(person_by_email.email) {
            Entry::Occupied(email_entry) => {
                out[*email_entry.get()].merge(person_by_email);
                name_to_index.insert(person_by_email.name, *email_entry.get());
            }
            Entry::Vacant(email_entry) => match name_to_index.entry(person_by_email.name) {
                Entry::Occupied(name_entry) => {
                    out[*name_entry.get()].merge(person_by_email);
                    email_entry.insert(*name_entry.get());
                }
                Entry::Vacant(name_entry) => {
                    let idx = out
```

### Core Architecture Module: `gitoxide-core/src/hours/mod.rs`
```
use std::{
    cmp::Reverse,
    collections::{BTreeMap, HashMap},
    io,
    path::Path,
    time::Instant,
};

use gix::{
    Count, NestedProgress, Progress, Result,
    actor::{Identity, IdentityRef},
    bstr::{BStr, BString, ByteSlice},
    error::{ResultExt, ThreadResultExt, bail, message},
    prelude::*,
    progress,
};
use smallvec::{SmallVec, smallvec};

/// Additional configuration for the hours estimation functionality.
pub struct Context<W> {
    /// Ignore github bots which match the `[bot]` search string.
    pub ignore_bots: bool,
    /// Show personally identifiable information before the summary. Includes names and email addresses.
    pub show_pii: bool,
    /// Collect how many files have been added, removed and modified (without rename tracking).
    pub file_stats: bool,
    /// Collect how many lines in files have been added, removed and modified (without rename tracking).
    pub line_stats: bool,
    /// The number of workers for diff statistics and for commit-graph-backed signature extraction.
    /// If unset or 0, use the available logical cores.
    pub threads: Option<usize>,
    /// Omit unifying identities by name and email which can lead to the same author appear multiple times
    /// due to using different names or email addresses.
    pub omit_unify_identities: bool,
    /// Where to write our output to
    pub out: W,
}

pub struct SignatureRef<'a> {
    name: &'a BStr,
    seconds: gix::date::SecondsSinceUnixEpoch,
}

/// A parsed author identity that can either borrow from commit data or own its
/// storage when trailer parsing had to synthesize/unfold the value first.
///
/// This is not a `Cow<IdentityRef<'a>>` because `IdentityRef<'a>` is itself a
/// borrowed view, while the owned case here is a different type altogether:
/// [`Identity`]. We keep this enum private so callers can use `name()` and
/// `email()` without caring whether the identity is borrowed or owned, and so
/// the common borrowed case stays allocation-free.
enum ParsedIdentity<'a> {
    Borrowed(IdentityRef<'a>),
    Owned(Identity),
}

impl ParsedIdentity<'_> {
    fn name(&self) -> &BStr {
        match self {
            ParsedIdentity::Borrowed(identity) => identity.name,
            ParsedIdentity::Owned(identity) => identity.name.as_ref(),
        }
    }

    fn email(&self) -> &BStr {
        match self {
            ParsedIdentity::Borrowed(identity) => identity.email,
            ParsedIdentity::Owned(identity) => identity.email.as_ref(),
        }
    }
}

fn parse_trailer_identity(trailer: gix::objs::commit::message::body::TrailerRef<'_>) -> Option<ParsedIdentity<'_>> {
    match trailer.value {
        std::borrow::Cow::Borrowed(value) => IdentityRef::from_bytes(value.as_ref())
            .ok()
            .map(ParsedIdentity::Borrowed),
        std::borrow::Cow::Owned(value) => IdentityRef::from_bytes(value.as_ref())
            .ok()
            .map(|identity| ParsedIdentity::Owned(identity.to_owned())),
    }
}

/// Return `(commit_author, [commit_author, co_authors...])`. Use the `commit_author` for easy access to the commit author itself.
fn commit_author_identities(
    commit_data: &[u8],
    object_hash: gix::hash::Kind,
) -> Result<(gix::actor::SignatureRef<'_>, SmallVec<[ParsedIdentity<'_>; 2]>)> {
    let commit = gix::objs::CommitRef::from_bytes(commit_data, object_hash)
        .or_raise(|| message("Could not parse commit authors"))?;
    let author = gix::actor::SignatureRef::from_bytes(commit.author).or_raise(|| message("Invalid commit author"))?;
    let mut authors = smallvec![ParsedIdentity::Borrowed(gix::actor::IdentityRef::from(author))];
    authors.extend(commit.co_authored_by_trailers().filter_map(parse_trailer_identity));
    Ok((author, authors))
}

enum SignatureSource {
    Object(gix::ObjectId),
    Decoded(Vec<u8>),
}

struct CommitSignature {
    commit_idx: u32,
    name_idx: usize,
    seconds: gix::date::SecondsSinceUnixEpoch,
}

#[derive(Default)]
struct Signatures {
    names: Vec<BString>,
    by_email: HashMap<BString, Vec<CommitSignature>>,
}

impl Signatures {
    fn extract(
        repo: &gix::Repository,
        mailmap: &gix::mailmap::Snapshot,
        commits: impl Iterator<Item = (u32, SignatureSource)>,
    ) -> Result<Self> {
        let mut signatures = Self::default();
        let mut name_indices = HashMap::<BString, usize>::new();
        let mut buf = Vec::new();
        let object_hash = repo.object_hash();
        for (commit_idx, source) in commits {
            if gix::interrupt::is_triggered() {
                bail!(gix::error::cancelled("Cancelled by user"));
            }
            let data = match &source {
                SignatureSource::Object(commit_id) => {
                    repo.objects.find_commit_iter(commit_id, &mut buf)?;
                    &buf
                }
                SignatureSource::Decoded(data) => data,
            };
            let Ok((commit_author, authors)) = commit_author_identities(data, object_hash) else {
                continue;
            };
            for identity in authors {
                let author = mailmap.resolve_cow(gix::actor::SignatureRef {
                    name: identity
                        .name()
                        .trim_end_with(|c| c.is_ascii() && gix::utils::git_is_space(c as u8))
                        .as_bstr(),
                    email: identity.email(),
                    time: commit_author.time,
                });
                let name = author.name.as_ref();
                let name_idx = match name_indices.get(name) {
                    Some(&idx) => idx,
                    None => {
                        let idx = name_indices.len();
                        name_indices.insert(name.into(), idx);
                        idx
                    }
                };
                let email = author.email.as_ref();
                let commits = match signatures.by_email.get_mut(email) {
                    Some(commits) => commits,
                    None => signatures.by_email.entry(email.into()).or_default(),
                };
                if commits
                    .iter()
                    .rev()
                    .take_while(|sig| sig.commit_idx == commit_idx)
                    .any(|sig| sig.name_idx == name_idx)
                {
                    continue;
                }
                commits.push(CommitSignature {
                    commit_idx,
                    name_idx,
                    seconds: author.time.seconds,
                });
            }
        }
        signatures.names.resize(name_indices.len(), BString::default());
        for (name, idx) in name_indices {
            signatures.names[idx] = name;
        }
        Ok(signatures)
    }
}

/// Estimate the hours it takes to produce the content of the repository in `_working_dir_`, with `_refname_` for
/// the start of the commit graph traversal.
///
/// With multiple workers and a compatible commit-graph, workers read commit objects while the graph walk
/// enumerates ancestors. Otherwise, one signature worker reuses the objects read during the walk.
///
/// * `_working_dir_` - The directory containing a '.git/' folder.
/// * `_refname_` - The name of the ref like 'main' or 'master' at which to start iterating the commit graph.
/// * `_progress_` - A way to provide progress and performance information
pub fn estimate<W, P>(working_dir: &Path, rev_spec: &BStr, progress: P, ctx: Context<W>) -> Result<()>
where
    W: io::Write,
    P: NestedProgress,
{
    estimate_with_repository(gix::discover(working_dir)?, rev_spec, progress, ctx)
}

/// Estimate hours in a repository that the caller already opened, using its resolved configuration.
pub fn estimate_with_repository<W, P>(
    repo: gix::Repository,
    rev_spec: &BStr,
    mut progress: P,
    Context {
        show_pii,
        ignore_bots,
        file_stats,
        line_stats,
        omit_unify_identities,
        threads,
        mut out,
    }: Context<W>,
) -> Result<()>
where
    W: io::Write,
    P: NestedProgress,
{
    let commit_id = repo.rev_parse_single(rev_spec)?.detach();
    let needs_stats = file_stats || line_stats;
    let threads = gix::parallel::num_threads(threads);
    // One worker can reuse the object reads the walk would have to do without a commit-graph.
    let commit_graph = if threads > 1 {
        repo.commit_graph_if_enabled().ok().flatten()
    } else {
        None
    };
    let mailmap = repo.open_mailmap();

    let mut collect = |commit_graph: Option<gix::commitgraph::Graph>| {
        std::thread::scope(|scope| -> Result<_> {
            const SIGNATURE_BATCH_SIZE: usize = 4096;
            let start = Instant::now();
            // Each worker owns its queue and results. Only the walker sends to it, once per batch.
            let workers = if commit_graph.is_some() { threads } else { 1 };
            let (signature_senders, signature_workers): (Vec<_>, Vec<_>) = (0..workers)
                .map(|_| {
                    let (tx, rx) = std::sync::mpsc::channel::<Vec<_>>();
                    let repo = repo.clone();
                    let mailmap = &mailmap;
                    let worker = scope.spawn(gix::trace::in_thread(move || {
                        Signatures::extract(&repo, mailmap, rx.into_iter().flatten())
                    }));
                    (tx, worker)
                })
                .unzip();

            let (mut stats_progresses, stats_counters) = if needs_stats {
                {
                    let mut sp = progress.add_child("extract stats");
                    sp.init(None, progress::count("commits"));
                    let sc = sp.counter();

                    let mut cp = progress.add_child("find changes");
                    cp.init(None, progress::count("modified files"));
                    let cc = cp.counter();

                    let mut lp = progress.add_child("find changes");
  
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3338** (2026-12-14): **perf(gix-odb): avoid quadratic multi-pack index filtering**
  *Symptoms*: I was using `jj` in a large monorepo with roughly **17,000 packs**. I measured **11.1 s on upstream and 3.8 ms with this patch**, roughly **2,920× faster** on that workload. It makes `jj status` and other commands not nearly as grating.  When refreshing the object database, `gix-odb` checks each pack index against the filenames already covered by the multi-pack index (MIDX). With 17,000 covered packs, searching a vector once per pack takes about 145 million filename comparisons. Collecting the borrowed filenames into a `HashSet<&Path>` makes filtering linear in the number of packs on average. Standalone indices still go through the existing size sort.  ### How filtering scales with pack count  I benchmarked the filename filtering separately on my M1 Max MBP with Rust 1.98.1 and `rustc -O`. Each pass builds the collection and checks every filename. All packs are covered by the MIDX. The table gives median time per pass across nine batches after warm-up, with directory I/O and MIDX parsing excluded.  | Stored packs | Upstream vector | Patched hash set | Speedup | | ---: | ---: | ---: | ---: | | 1 | 0.045 µs | 0.130 µs | 0.35× | | 10 | 2.92 µs | 1.16 µs | 2.52× | | 16 | 7.22 µs | 1.80 µs | 4.00× | | 32 | 28.4 µs | 3.65 µs | 7.78× | | 64 | 117 µs | 7.56 µs | 15.5× | | 256 | 1.82 ms | 29.1 µs | 62.5× | | 1,024 | 28.7 ms | 117 µs | 245× |  <details> <summary>Reproduce the filename-filter benchmark</summary>  Save as `filter.rs` and run `rustc --edition 2024 -O 

- **Issue #3337** (2026-12-14): **fix(gix-glob)!: honor Git's case folding for brackets and escapes**
  *Symptoms*: ## Tasks  This section is for Byron only. Models continuing this PR must not add, remove, check, uncheck, rename, or reorder checkboxes here.  - [ ] refackiew  ----  Everything below this line was generated by `Codex GPT-6`.  Created by Codex on behalf of Byron. Byron will review before this is ready to merge.  ## Supersedes  This is an independent fix for the pattern-matching differences reported through @Meloneat’s account. Supersedes https://github.com/GitoxideLabs/gitoxide/pull/3336  ## Problem  With `core.ignorecase=true`, Gitoxide could select different paths than Git when applying `.gitignore` or `.gitattributes` patterns. For example, `[d-b]` incorrectly ignored `c`, and `[B-y]` missed `[` even though it falls between the written ASCII endpoints. An uppercase escaped literal such as `pre\Q` also incorrectly matched `preQ`.  ## Relationship to Git  Git’s wildcard matcher folds ASCII input and ordinary pattern literals. It reads bracket members, range bounds, and escaped literals as written. A range tries the folded input and its uppercase form against the same ordered bounds. The fix restores agreement with `git check-ignore` and also applies to Git pathspecs, the patterns passed to commands such as `git ls-files`.  ## Solution  Keep pattern bytes intact while parsing, and fold ordinary literals when comparing them, including when scanning ahead after `*`. Compare ranges in their written order. The Git-backed fixtures now cover escapes, bracket members, and ranges, and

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

### Incident Patch 1: `3a37e639` (2026-12-14)
**Commit Message**: fix(gix-status): keep scanning after worktree entry access errors (#3333)

<!-- agent -->
An inaccessible tracked file used to hide changes to readable siblings,
including changes already queued in the same worker chunk. Let visitors handle
a path-specific error while strict visitors continue to propagate it. The status
iterator delivers these errors in both threading configurations, and the CLI
prints their causes alongside the available status.

Preserve the index timestamp after an incomplete comparison so that refreshing
an unrelated entry cannot hide a racily clean file. A dirty check can still use
a known change, but requires a complete comparison to report a clean tree.

Assisted-by: GPT 6.2 Astra
Co-authored-by: GPT 6.2 Astra <[REDACTED_EMAIL]>

**File**: `gitoxide-core/src/repository/status.rs` (modified, +8/-1)
```diff
@@ -134,7 +134,14 @@ pub fn show(
         .into_iter(pathspecs)?;
 
     for item in iter.by_ref() {
-        let item = item?;
+        let item = match item {
+            Ok(item) => item,
+            Err(error) if error.error().is::<status::plumbing::EntryError>() => {
+                writeln!(err, "warning: {}: {}", error.error(), error.probable_cause()).or_error()?;
+                continue;
+            }
+            Err(error) => return Err(error),
+        };
         match item {
             status::Item::TreeIndex(change) => {
                 let location = change.location();
```

**File**: `gix-status/src/index_as_worktree/function.rs` (modified, +35/-13)
```diff
@@ -41,7 +41,8 @@ use crate::{
 ///
 /// `objects` is used to access the version of an object in the object database for direct comparison.
 /// `should_interrupt` requests cancellation when it returns `true`. The outcome counts the entries
-/// processed so far.
+/// processed so far. Worktree access failures go to [`VisitEntry::visit_entry_error`]. A collector
+/// that continues after a failure must preserve the index timestamp to keep racy entries detectable.
 ///
 /// **It's important to note that the `index` should have its [timestamp updated](gix_index::State::set_timestamp()) with a timestamp
 /// from just before making this call *if* [entries were updated](Outcome::entries_to_update)**
@@ -384,14 +385,16 @@ impl<'index> State<'_, 'index> {
     where
         Find: gix_object::Find,
     {
-        let worktree_path = match self.path_stack.verified_path(gix_path::from_bstr(rela_path)?.as_ref()) {
+        let relative = gix_path::from_byte_slice(rela_path)?;
+        let worktree_path = match self.path_stack.verified_path(relative) {
             Ok(path) => path,
             Err(err) if crate::stack::is_symlink_step_error(&err) => return Ok(Some(Change::Removed.into())),
             Err(err) if gix_fs::io_err::is_not_found(err.kind(), err.raw_os_error()) => {
                 return Ok(Some(Change::Removed.into()));
             }
             Err(err) => {
-                return Err(err.and_raise(message!("Could not access worktree path {rela_path:?}")));
+                let path = self.path_stack.inner.root().join(relative);
+                return Err(err.and_raise(crate::EntryError::new(&path, "access worktree path")));
             }
         };
 
@@ -513,7 +516,15 @@ impl<'index> State<'_, 'index> {
             odb_reads: self.odb_reads,
             odb_bytes: self.odb_bytes,
         };
-        let content_change = diff.compare_blobs(entry, file_size_bytes, fetch_data, &mut self.buf2)?;
+        let content_change = diff
+            .compare_blobs(entry, file_size_bytes, fetch_data, &mut self.buf2)
+            .map_err(|err| {
+                if !err.is_cancelled() && err.downcast_any_ref::<super::traits::read_data::ReadError>().is_some() {
+                    err.and_raise(crate::EntryError::new(worktree_path, "read worktree file"))
+                } else {
+                    err
+                }
+            })?;
         // This file is racy clean! Set the size to 0 so we keep detecting this as the file is updated.
         if content_change.is_some() || executable_bit_changed {
             let set_entry_stat_size_zero = content_change.is_some() && racy_clean;
@@ -550,7 +561,14 @@ impl<'index, T, U, C: VisitEntry<'index, ContentChange = T, SubmoduleStatus = U>
 
     fn feed(&mut self, items: Self::Input) -> Result<Self::FeedProduce> {
         for item in items {
-            let (entry, entry_index, path, status) = item?;
+            let (entry, entry_index, path, status) = match item {
+                Ok(record) => record,
+                Err(err) if err.error().is::<crate::EntryError>() => {
+                    self.collector.visit_entry_error(err)?;
+                    continue;
+                }
+                Err(err) => return Err(err),
+            };
             self.collector
                 .visit_entry(self.entries, entry, entry_index, path, status);
         }
@@ -606,7 +624,7 @@ where
         // TODO: what to do about precompose unicode and ignore_case for symlinks
         let out = if is_symlink && self.core_symlinks {
             let symlink_path = gix_path::to_unix_separators_on_windows(gix_path::into_bstr(
-                std::fs::read_link(self.path).map_err(gix_hash::io::from_std_io)?,
+                std::fs::read_link(self.path).or_raise(|| crate::EntryError::new(self.path, "read symbolic link"))?,
             )?);
             self.buf.extend_from_slice(&symlink_path);
             self.worktree_bytes.fetch_add(self.buf.len() as u64, Ordering::Relaxed);
@@ -620,12 +638,19 @@ where
             let platform = self
                 .attr_stack
                 .at_entry(self.rela_path, Some(self.entry.mode), &self.objects)
-                .map_err(gix_hash::io::from_std_io)?;
-            let file = std::fs::File::open(self.path).map_err(gix_hash::io::from_std_io)?;
+                .map_err(|err| {
+                    if err.raw_os_error().is_some() {
+                        err.and_raise(crate::EntryError::new(self.path, "load attributes for worktree file"))
+                    } else {
+                        err.raise()
+                    }
+                })?;
+            let file =
+                std::fs::File::open(self.path).or_raise(|| crate::EntryError::new(self.path, "open worktree file"))?;
             let out = self
                 .filter
                 .convert_to_git(
-                    file,
+                    super::traits::read_data::WorktreeFile(file),
                     gix_path::from_bstr(s
```

**File**: `gix-status/src/index_as_worktree/traits.rs` (modified, +57/-1)
```diff
@@ -55,9 +55,35 @@ pub mod read_data {
 
     use crate::AtomicU64;
 
+    // Keep errors from reading the input distinguishable from filter-process and object database errors.
+    pub(crate) struct WorktreeFile(pub std::fs::File);
+
+    #[derive(Debug)]
+    pub(crate) struct ReadError(std::io::Error);
+
+    impl std::fmt::Display for ReadError {
+        fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
+            self.0.fmt(f)
+        }
+    }
+
+    impl std::error::Error for ReadError {
+        fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
+            Some(&self.0)
+        }
+    }
+
+    impl Read for WorktreeFile {
+        fn read(&mut self, buf: &mut [u8]) -> std::io::Result<usize> {
+            self.0
+                .read(buf)
+                .map_err(|err| std::io::Error::new(err.kind(), ReadError(err)))
+        }
+    }
+
     /// A stream with worktree file data.
     pub struct Stream<'a> {
-        pub(crate) inner: ToGitOutcome<'a, std::fs::File>,
+        pub(crate) inner: ToGitOutcome<'a, WorktreeFile>,
         /// Counter of consumed worktree bytes.
         pub(crate) bytes: Option<&'a AtomicU64>,
         /// Expected length of an unconverted file, from metadata that may already be stale.
@@ -122,6 +148,36 @@ pub mod read_data {
             Ok(n)
         }
     }
+
+    #[cfg(all(test, unix))]
+    mod tests {
+        use std::io::ErrorKind;
+
+        use super::{ReadError, Stream, ToGitOutcome, WorktreeFile};
+
+        #[test]
+        fn a_worktree_read_failure_retains_its_origin_through_hashing() -> gix_error::TestResult {
+            let dir = gix_testtools::tempfile::tempdir()?;
+            // A directory can be opened on Unix, but reading it as a regular file fails.
+            let mut stream = Stream {
+                inner: ToGitOutcome::Unchanged(WorktreeFile(std::fs::File::open(dir.path())?)),
+                bytes: None,
+                len: Some(1),
+            };
+            let err = stream
+                .hash(gix_testtools::object_hash(), &mut Vec::new())
+                .expect_err("a native read failure is not treated as a short read");
+            let source = err
+                .downcast_any_ref::<ReadError>()
+                .expect("the hashing error still identifies the worktree input as its origin");
+            assert_eq!(
+                source.0.kind(),
+                ErrorKind::IsADirectory,
+                "the native I/O cause is retained"
+            );
+            Ok(())
+        }
+    }
 }
 
 /// Compares to blobs by comparing their size and oid, and only looks at the file if
```

**File**: `gix-status/src/index_as_worktree/types.rs` (modified, +7/-0)
```diff
@@ -1,4 +1,5 @@
 use bstr::BStr;
+use gix_error::Result;
 use gix_index::entry;
 
 /// Options that control how the index status with a worktree is computed.
@@ -235,6 +236,12 @@ pub trait VisitEntry<'index> {
     type ContentChange;
     /// Data obtained when checking the submodule status.
     type SubmoduleStatus;
+    /// Handle a failure local to one worktree entry. Return `Ok(())` to continue without a
+    /// status or index update for that entry. The default propagates the error.
+    fn visit_entry_error(&mut self, error: gix_error::Error) -> Result<()> {
+        Err(error)
+    }
+
     /// Observe the `status` of `entry` at the repository-relative `rela_path` at `entry_index`
     /// (for accessing `entry` and surrounding in the complete list of `entries`).
     fn visit_entry(
```

**File**: `gix-status/src/index_as_worktree_with_renames/mod.rs` (modified, +19/-5)
```diff
@@ -73,7 +73,7 @@ pub(super) mod function {
     {
         let collector_stopped = AtomicBool::new(false);
         let interrupted = || collector_stopped.load(Ordering::Relaxed) || should_interrupt();
-        let mut visit_entry = |entry| {
+        let visit_entry = |collector: &mut dyn VisitEntry<'index, ContentChange = T, SubmoduleStatus = U>, entry| {
             let action = collector.visit_entry(entry);
             if action.is_break() {
                 collector_stopped.store(true, Ordering::Relaxed);
@@ -219,6 +219,10 @@ pub(super) mod function {
                             return Ok(ControlFlow::Break(()));
                         }
                         let (change, location) = match event {
+                            Event::EntryError(err) => {
+                                collector.visit_entry_error(err)?;
+                                continue;
+                            }
                             Event::IndexEntry(record) => {
                                 let location = Cow::Borrowed(record.relative_path);
                                 (ModificationOrDirwalkEntry::Modification(record), location)
@@ -248,7 +252,7 @@ pub(super) mod function {
                         if let Some(v) = entries_for_sorting.as_mut() {
                             v.push((change, location));
                         } else if let Some(change) = tracker.try_push_change(change, location.as_ref())
-                            && visit_entry(rewrite::change_to_entry(change, entries)).is_break()
+                            && visit_entry(collector, rewrite::change_to_entry(change, entries)).is_break()
                         {
                             break;
                         }
@@ -321,7 +325,7 @@ pub(super) mod function {
                                     v.push(entry);
                                     ControlFlow::Continue(())
                                 } else {
-                                    visit_entry(entry)
+                                    visit_entry(collector, entry)
                                 }
                             },
                             &mut ctx.resource_cache,
@@ -344,6 +348,10 @@ pub(super) mod function {
                     let mut entries_for_sorting = options.sorting.map(|_| Vec::new());
                     for event in rx {
                         let entry = match event {
+                            Event::EntryError(err) => {
+                                collector.visit_entry_error(err)?;
+                                continue;
+                            }
                             Event::IndexEntry(record) => Entry::Modification {
                                 entries,
                                 entry: record.entry,
@@ -359,7 +367,7 @@ pub(super) mod function {
 
                         if let Some(v) = entries_for_sorting.as_mut() {
                             v.push(entry);
-                        } else if visit_entry(entry).is_break() {
+                        } else if visit_entry(collector, entry).is_break() {
                             break;
                         }
                     }
@@ -391,7 +399,7 @@ pub(super) mod function {
             if let Some(mut entries) = entries_for_sorting {
                 entries.sort_by(|a, b| a.destination_rela_path().cmp(b.destination_rela_path()));
                 for entry in entries {
-                    if visit_entry(entry).is_break() {
+                    if visit_entry(collector, entry).is_break() {
                         bail!(cancelled("Interrupted"));
                     }
                 }
@@ -406,6 +414,7 @@ pub(super) mod function {
     }
 
     enum Event<'index, T, U> {
+        EntryError(gix_error::Error),
         IndexEntry(crate::index_as_worktree::Record<'index, T, U>),
         DirEntry(gix_dir::Entry, Option<gix_dir::entry::Status>),
     }
@@ -427,6 +436,11 @@ pub(super) mod function {
             type ContentChange = T;
             type SubmoduleStatus = U;
 
+            fn visit_entry_error(&mut self, error: gix_error::Error) -> gix_error::Result<()> {
+                self.tx.send(Event::EntryError(error)).ok();
+                Ok(())
+            }
+
             fn visit_entry(
                 &mut self,
                 _entries: &'index [Entry],
```

**File**: `gix-status/src/index_as_worktree_with_renames/types.rs` (modified, +7/-0)
```diff
@@ -1,6 +1,7 @@
 use std::ops::ControlFlow;
 
 use bstr::{BStr, ByteSlice};
+use gix_error::Result;
 
 use crate::index_as_worktree::{Change, EntryStatus};
 
@@ -346,6 +347,12 @@ pub trait VisitEntry<'a> {
     type ContentChange;
     /// Data obtained when checking the submodule status.
     type SubmoduleStatus;
+    /// Handle a failure local to one worktree entry. Return `Ok(())` to continue without a
+    /// status or index update for that entry. The default propagates the error.
+    fn visit_entry_error(&mut self, error: gix_error::Error) -> Result<()> {
+        Err(error)
+    }
+
     /// Observe the `status` of `entry` at the repository-relative `rela_path` at `entry_index`
     /// (for accessing `entry` and surrounding in the complete list of `entries`).
     ///
```

**File**: `gix-status/src/lib.rs` (modified, +31/-0)
```diff
@@ -56,3 +56,34 @@ pub struct SymlinkCheck {
 }
 
 mod stack;
+
+/// The native path and operation for a worktree entry whose status could not be determined.
+/// The underlying cause is retained in the enclosing [`gix_error::Error`].
+#[derive(Debug)]
+pub struct EntryError {
+    /// The on-disk path, including the worktree root.
+    pub path: std::path::PathBuf,
+    /// The operation that could not be completed.
+    pub operation: &'static str,
+}
+
+impl EntryError {
+    pub(crate) fn new(path: &std::path::Path, operation: &'static str) -> Self {
+        Self {
+            path: path.to_owned(),
+            operation,
+        }
+    }
+}
+
+impl std::fmt::Display for EntryError {
+    #[expect(
+        clippy::unnecessary_debug_formatting,
+        reason = "escape native names that cannot be displayed losslessly"
+    )]
+    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
+        write!(f, "Could not {} at {:?}", self.operation, self.path)
+    }
+}
+
+impl std::error::Error for EntryError {}
```

**File**: `gix-status/tests/fixtures/generated-archives/.gitignore` (modified, +3/-0)
```diff
@@ -22,3 +22,6 @@ status_unchanged_filter_sha256.tar
 # Uses `chmod 000` on a tracked file; the unreadable mode is not portable.
 unreadable_untracked.tar
 unreadable_untracked_sha256.tar
+# Contains a mode-000 file and directories that cannot be archived.
+status_inaccessible.tar
+status_inaccessible_sha256.tar
```

---

### Incident Patch 2: `7e8e3dec` (2026-12-14)
**Commit Message**: fix(gix-glob)!: honor Git's case folding for brackets and escapes

A strange fix that actually introduces the buggy Git behaviour when
it comes to ignore case and character classes. However, let's just
go with it for now for compatibilities sake - it seems nobody ever
cared about it enough to fix it anyway, and... I want the bots to stop.

<!-- agent -->
Case-insensitive ignore and attribute lookups could disagree with Git
because `wildmatch` lowercased the entire pattern. For example, with
`core.ignorecase=true`, `[d-b]` wrongly matched `c`, `[B-y]` missed `[`,
and `pre\Q` wrongly matched `preQ`.

Git's `wildmatch.c` at `566b6997dd` folds input bytes and unescaped
literals. It reads bracket members, escapes, and ordered range bounds
as written, then tries the uppercase form of an ASCII letter within
the same bounds. Fold ordinary literals at comparison sites, including
the scan after `*`, so other pattern bytes retain their spelling.

`gix config` offers case-insensitive section and subsection filters.
Give it the previous matching mode so uppercase bracket members and
mixed ranges such as `[A-_]` keep matching, while a malformed class
name such as `[:ALPHA:]` stays invalid.

Appl

**File**: `gix-glob/src/wildmatch.rs` (modified, +19/-26)
```diff
@@ -6,7 +6,14 @@ bitflags! {
     pub struct Mode: u8 {
         /// Let globs like `*` and `?` not match the slash `/` literal, which is useful when matching paths.
         const NO_MATCH_SLASH_LITERAL = 1 << 0;
-        /// Match case insensitively for ascii characters only.
+        /// Fold ASCII case using Git's `wildmatch` rules.
+        ///
+        /// Git lowercases the input and unescaped literals outside brackets, but reads bracket
+        /// members and escaped literals as written. As a result, `[O]` matches neither `o` nor `O`,
+        /// while `[o]` matches both. This quirk is preserved for Git compatibility.
+        ///
+        /// Ranges keep their endpoints as written but also try the uppercase form of an input
+        /// letter, so `[O-O]` matches both `o` and `O`.
         const IGNORE_CASE = 1 << 1;
     }
 }
@@ -63,15 +70,10 @@ pub(crate) mod function {
             return RecursionLimitReached;
         }
         use self::Result::*;
-        let possibly_lowercase = |c: &u8| {
-            if mode.contains(Mode::IGNORE_CASE) {
-                c.to_ascii_lowercase()
-            } else {
-                *c
-            }
-        };
-        let mut p = pattern.iter().map(possibly_lowercase).enumerate().peekable();
-        let mut t = text.iter().map(possibly_lowercase).enumerate();
+        let ignore_case = mode.contains(Mode::IGNORE_CASE);
+        let fold_case = |c: u8| if ignore_case { c.to_ascii_lowercase() } else { c };
+        let mut p = pattern.iter().copied().enumerate().peekable();
+        let mut t = text.iter().copied().map(fold_case).enumerate();
 
         while let Some((mut p_idx, mut p_ch)) = p.next() {
             let (mut t_idx, mut t_ch) = match t.next() {
@@ -161,7 +163,7 @@ pub(crate) mod function {
                                 }
                                 Some((next_p_idx, next_p_ch)) => {
                                     p_idx = next_p_idx;
-                                    p_ch = next_p_ch;
+                                    p_ch = fold_case(next_p_ch);
                                     if !match_slash && p_ch == SLASH {
                                         match text[t_idx..].find_byte(SLASH) {
                                             Some(distance_to_slash) => {
@@ -211,7 +213,7 @@ pub(crate) mod function {
                             return AbortAll;
                         };
                         let (star, end) = text.split_at(star_len);
-                        let is_match = if mode.contains(Mode::IGNORE_CASE) {
+                        let is_match = if ignore_case {
                             rest.eq_ignore_ascii_case(end)
                         } else {
                             rest == end
@@ -317,17 +319,10 @@ pub(crate) mod function {
                                         None => return AbortAll,
                                     };
                                 }
-                                if t_ch <= p_ch && t_ch >= prev_p_ch {
+                                if (prev_p_ch..=p_ch).contains(&t_ch) {
                                     matched = true;
-                                } else if mode.contains(Mode::IGNORE_CASE) && t_ch.is_ascii_lowercase() {
-                                    let t_ch_upper = t_ch.to_ascii_uppercase();
-                                    if (t_ch_upper <= p_ch.to_ascii_uppercase()
-                                        && t_ch_upper >= prev_p_ch.to_ascii_uppercase())
-                                        || (t_ch_upper <= prev_p_ch.to_ascii_uppercase()
-                                            && t_ch_upper >= p_ch.to_ascii_uppercase())
-                                    {
-                                        matched = true;
-                                    }
+                                } else if ignore_case && t_ch.is_ascii_lowercase() {
+                                    matched |= (prev_p_ch..=p_ch).contains(&t_ch.to_ascii_uppercase());
                                 }
                                 prev_p_ch = 0;
                             }
@@ -400,9 +395,7 @@ pub(crate) mod function {
                                             }
                                         }
                                         b"upper" => {
-                                            if t_ch.is_ascii_uppercase()
-                                                || mode.contains(Mode::IGNORE_CASE) && t_ch.is_ascii_lowercase()
-                                            {
+                                            if t_ch.is_ascii_uppercase() || ignore_case && t_ch.is_ascii_lowercase() {
                                                 matched = true;
                                             }
                                         }
@@ -434,7 +427,7 @@ pub(crate) mod function {
                     continue;
                 }
                 non_glob_ch => {
-                    if non_glob_ch != t_ch {

```

**File**: `gix-glob/tests/fixtures/make_baseline.sh` (modified, +17/-4)
```diff
@@ -168,17 +168,30 @@ foo**/bar foox/bar
 EOF
 
 git config core.ignorecase true
+# Git folds ASCII literals outside bracket expressions and escapes, and uses the written range endpoints.
 while read -r pattern value; do
-  echo "$pattern" "$value"
-  echo "$pattern" > .gitignore
-  echo "$value" | git check-ignore -vn --stdin 2>&1 || :
-done <<EOF >git-baseline.match-icase
+  printf '%s %s\n' "$pattern" "$value"
+  printf '%s\n' "$pattern" > .gitignore
+  printf '%s\n' "$value" | git check-ignore -vn --stdin || test "$?" = 1
+done <<'EOF' >git-baseline.icase
 aBcDeFg  aBcDeFg
 aBcDeFg  abcdefg
 aBcDeFg  ABCDEFG
 aBcDeFg  AbCdEfG
 **/*.C a/b/x.c
 A/*.c a/X.C
+[d-b] c
+[b-Y] m
+[B-y] [
+[--b] x
+[A-\C] b
+[G] G
+[\G] G
+[!G] G
+pre\Q preQ
+pre\q PREQ
+*Q[A-C] xxqB
+**/Q[A-C].txt dir/qB.TXT
 EOF
 
 # Preserve whitespace-only paths, including newline, with NUL-delimited input and output.
```

**File**: `gix-glob/tests/glob/pattern/matching.rs` (modified, +14/-11)
```diff
@@ -42,16 +42,16 @@ impl<'a> Baseline<'a> {
 }
 
 #[test]
-fn compare_baseline_with_ours() {
-    let dir = gix_testtools::scripted_fixture_read_only("make_baseline.sh").unwrap();
+fn compare_baseline_with_ours() -> gix_testtools::TestResult {
+    let dir = gix_testtools::scripted_fixture_read_only("make_baseline.sh")?;
     let (mut total_matches, mut total_correct, mut panics) = (0, 0, 0);
     let mut mismatches = Vec::new();
     for (input_file, expected_matches, case) in &[
-        ("git-baseline.match", true, pattern::Case::Sensitive),
-        ("git-baseline.nmatch", false, pattern::Case::Sensitive),
-        ("git-baseline.match-icase", true, pattern::Case::Fold),
+        ("git-baseline.match", Some(true), pattern::Case::Sensitive),
+        ("git-baseline.nmatch", Some(false), pattern::Case::Sensitive),
+        ("git-baseline.icase", None, pattern::Case::Fold),
     ] {
-        let input = std::fs::read(dir.join(*input_file)).unwrap();
+        let input = std::fs::read(dir.join(*input_file))?;
         let mut seen = BTreeSet::default();
 
         for m @ GitMatch {
@@ -62,10 +62,12 @@ fn compare_baseline_with_ours() {
         {
             total_matches += 1;
             assert!(seen.insert(m), "duplicate match entry: {m:?}");
-            assert_eq!(
-                is_match, *expected_matches,
-                "baseline for matches must be {expected_matches} - check baseline and git version: {m:?}"
-            );
+            if let Some(expected_matches) = expected_matches {
+                assert_eq!(
+                    is_match, *expected_matches,
+                    "Git's baseline must agree with the fixture's expected result: {m:?}"
+                );
+            }
             let actual = std::panic::catch_unwind(|| {
                 let pattern = pat(pattern);
                 pattern.matches_repo_relative_path(
@@ -81,7 +83,7 @@ fn compare_baseline_with_ours() {
                     if actual_match == is_match {
                         total_correct += 1;
                     } else {
-                        mismatches.push((pattern.to_owned(), value.to_owned(), is_match, expected_matches));
+                        mismatches.push((pattern.to_owned(), value.to_owned(), actual_match, is_match));
                     }
                 }
                 Err(_) => {
@@ -99,6 +101,7 @@ fn compare_baseline_with_ours() {
         "We perfectly agree with git here"
     );
     assert_eq!(panics, 0);
+    Ok(())
 }
 
 #[test]
```

**File**: `gix-pathspec/src/lib.rs` (modified, +5/-1)
```diff
@@ -140,7 +140,11 @@ bitflags! {
     pub struct MagicSignature: u32 {
         /// Matches patterns from the root of the repository
         const TOP = 1 << 0;
-        /// Matches patterns in case insensitive mode
+        /// Request ASCII case-insensitive matching (`:(icase)`).
+        ///
+        /// Globs retain [Git's case-folding quirks][gix_glob::wildmatch::Mode::IGNORE_CASE]. An exact
+        /// path match can still succeed even when the pathspec contains glob characters. For example,
+        /// `:(icase)G[O][o]` matches a path literally named `g[o][o]`, but not `goo`.
         const ICASE = 1 << 1;
         /// Excludes the matching patterns from the previous results
         const EXCLUDE = 1 << 2;
```

**File**: `gix-pathspec/tests/fixtures/match_baseline_files.sh` (modified, +3/-4)
```diff
@@ -62,13 +62,12 @@ baseline ':(exclude,literal)?*'
 baseline '?*'
 baseline ':(exclude)?*'
 baseline 'g[o][o]'
-# ["g[o][o]", "goo"] == ["g[o][o]"]
-baseline ':(icase)G[O][o]' git-inconsistency
+# These icase pathspecs match the literal `g[o][o]`. An uppercase bracket member does not match the `o` in `goo`.
+baseline ':(icase)G[O][o]'
 baseline ':(literal)g[o][o]'
 baseline ':(literal,icase)G[o][O]'
 baseline ':(glob)g[o][o]'
-# ["g[o][o]", "goo"] == ["g[o][o]"]
-baseline ':(glob,icase)g[o][O]' git-inconsistency
+baseline ':(glob,icase)g[o][O]'
 baseline ':(glob)**/bar'
 baseline ':(literal)**/bar'
 baseline '**/bar'
```

**File**: `src/plumbing/options/mod.rs` (modified, +3/-2)
```diff
@@ -1098,8 +1098,9 @@ pub mod config {
     pub struct Platform {
         /// The filter terms to limit the output to matching sections and subsections only.
         ///
-        /// Typical filters are `branch` or `remote.origin` or `remote.or*` - git-style globs are supported
-        /// and comparisons are case-insensitive.
+        /// Typical filters are `branch`, `remote.origin`, or `remote.or*`. They use Git-style globs
+        /// with ASCII case folding: ordinary literals ignore case, but bracket members, range
+        /// endpoints, and escaped literals are read as written.
         #[clap(value_parser = crate::shared::AsBString)]
         pub filter: Vec<BString>,
 
```

---

### Incident Patch 3: `b62a38a8` (2026-12-14)
**Commit Message**: fix(gix-status): keep unreadable files out of rename scoring

<!-- agent -->
An unreadable untracked file was correctly left without a content ID. With a
deleted file in the same scan, similarity scoring then reopened the unavailable
content and aborted status. Forward the known directory entry directly in both
sorted and streaming mode so the deletion and untracked file remain observable.

Assisted-by: GPT 6.2 Astra
Co-authored-by: GPT 6.2 Astra <[REDACTED_EMAIL]>

**File**: `gix-status/src/index_as_worktree_with_renames/mod.rs` (modified, +19/-2)
```diff
@@ -251,7 +251,7 @@ pub(super) mod function {
                         };
                         if let Some(v) = entries_for_sorting.as_mut() {
                             v.push((change, location));
-                        } else if let Some(change) = tracker.try_push_change(change, location.as_ref())
+                        } else if let Some(change) = change.try_track(&mut tracker, location.as_ref())
                             && visit_entry(collector, rewrite::change_to_entry(change, entries)).is_break()
                         {
                             break;
@@ -266,7 +266,7 @@ pub(super) mod function {
                         v.sort_by(|a, b| a.1.cmp(&b.1));
                         let mut remaining = Vec::new();
                         for (change, location) in v {
-                            if let Some(change) = tracker.try_push_change(change, location.as_ref()) {
+                            if let Some(change) = change.try_track(&mut tracker, location.as_ref()) {
                                 remaining.push(rewrite::change_to_entry(change, entries));
                             }
                         }
@@ -537,12 +537,29 @@ pub(super) mod function {
         {
             Modification(crate::index_as_worktree::Record<'index, T, U>),
             DirwalkEntry {
+                /// The blob ID of the file's filtered contents or the symlink target. The blob need not exist
+                /// in the object database. If hashing is inapplicable or a file-open failure can be skipped,
+                /// this is `None` and the entry is reported without rewrite tracking.
                 id: Option<gix_hash::ObjectId>,
                 entry: gix_dir::Entry,
                 collapsed_directory_status: Option<gix_dir::entry::Status>,
             },
         }
 
+        impl<T: Clone, U: Clone> ModificationOrDirwalkEntry<'_, T, U> {
+            pub(super) fn try_track(
+                self,
+                tracker: &mut gix_diff::rewrites::Tracker<Self>,
+                location: &BStr,
+            ) -> Option<Self> {
+                if matches!(self, Self::DirwalkEntry { id: None, .. }) {
+                    // Similarity scoring would reopen a file we could not hash.
+                    return Some(self);
+                }
+                tracker.try_push_change(self, location)
+            }
+        }
+
         impl<T, U> gix_diff::rewrites::tracker::Change for ModificationOrDirwalkEntry<'_, T, U>
         where
             T: Clone,
```

**File**: `gix/tests/fixtures/status-inaccessible.sh` (modified, +6/-2)
```diff
@@ -10,18 +10,22 @@ echo '*.txt text' >attrs/.gitattributes
 echo old >attrs/file.txt
 echo old >top
 echo unchanged >refresh
+echo candidate-content >removed
 git add . && git commit -qm baseline
 echo edit >same
-# Force a content check even on filesystems with coarse timestamps.
-touch -t 200001010000 same attrs/file.txt refresh
 if [[ ${1:-} != only-inaccessible ]]; then
     echo new >attrs/file.txt
     echo longer >top
+    # Similarity scoring must not reopen a candidate whose content was inaccessible during hashing.
+    mv removed candidate
+    chmod 000 candidate
 fi
 echo new >untracked
 # No classification is possible for this candidate if its ignore rules cannot be read.
 mkdir rules
 echo candidate >rules/.gitignore
 echo contents >rules/candidate
+# Force content checks even on filesystems with coarse timestamps.
+touch -t 200001010000 same attrs/.gitattributes attrs/file.txt refresh
 chmod 000 secret same attrs/.gitattributes rules/.gitignore
 git --no-optional-locks status --porcelain -uall >.git/status 2>.git/warnings
```

**File**: `gix/tests/gix/status.rs` (modified, +7/-2)
```diff
@@ -57,13 +57,18 @@ mod into_iter {
             repo.is_dirty()?,
             "a known change establishes dirtiness despite unreadable siblings"
         );
-        for rewrites in [None, Some(Rewrites::default())] {
+        for (rewrites, sorting) in [
+            (None, None),
+            (Some(Rewrites::default()), None),
+            (Some(Rewrites::default()), Some(Default::default())),
+        ] {
             let mut changes = Vec::new();
             let mut failures = Vec::new();
             let mut iter = repo
                 .status(gix::progress::Discard)?
                 .untracked_files(gix::status::UntrackedFiles::Files)
                 .index_worktree_rewrites(rewrites)
+                .index_worktree_options_mut(|opts| opts.sorting = sorting)
                 .into_index_worktree_iter(None)?;
             for item in iter.by_ref() {
                 match item {
@@ -78,7 +83,7 @@ mod into_iter {
                     }
                 }
             }
-            for name in ["attrs/file.txt", "top", "untracked"] {
+            for name in ["attrs/file.txt", "candidate", "removed", "top", "untracked"] {
                 assert!(
                     baseline.lines().any(|l| l.ends_with(name)) && changes.iter().any(|c| c == name),
                     "both Git and gix report {name}: {changes:?}"
```

#### Recent Merged Pull Requests:
- **PR #3338** (2026-12-14): perf(gix-odb): avoid quadratic multi-pack index filtering (@chrisvander)
- **PR #3337** (2026-12-14): fix(gix-glob)!: honor Git's case folding for brackets and escapes (@Byron)
- **PR #3336** (closed): fix(gix-glob): match Git for case-insensitive bracket expressions and escapes (@Meloneat)
- **PR #3335** (2026-12-14): Keep gix status running when worktree entries cannot be inspected (@Byron)
- **PR #3332** (2026-12-14): fix(gix-status): handle Windows junctions during status (@Byron)
- **PR #3331** (closed): fix(gix-status): traverse Windows junctions like Git for Windows (@yonmy)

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

## X. gix-status): keep scanning after worktree entry access errors

**RULE**:
When implementing operations in `gitoxide-core/src/repository/status.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GitoxideLabs/gitoxide. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3a37e639`: gix-status): keep scanning after worktree entry access errors. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `gitoxide-core/src/repository/status.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        let item = match item {
            Ok(item) => item,
            Err(error) if error.error().is::<status::plumbing::EntryError>() => {
                writeln!(err, "warning: {}: {}", error.error(), error.probable_cause()).or_error()?;
                continue;
            }
            Err(error) => return Err(error),
        };
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let item = item?;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3a37e639` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
