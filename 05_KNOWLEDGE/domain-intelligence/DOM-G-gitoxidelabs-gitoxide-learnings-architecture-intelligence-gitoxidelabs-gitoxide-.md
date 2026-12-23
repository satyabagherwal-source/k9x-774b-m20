# Domain G — Architecture Intelligence: Architecture Intelligence: gitoxidelabs-gitoxide-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gitoxidelabs-gitoxide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T11:20:36.259Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gitoxidelabs-gitoxide-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gitoxidelabs-gitoxide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T11:20:36.259Z`  
> **Learning ID**: `LEARN-EVO-gitoxidelabs-gitoxide-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gitoxidelabs-gitoxide-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gitoxidelabs-gitoxide-learnings.md`  
> **Source**: github ([https://github.com/GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide))  
> **Source Version**: `48bb0953`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T11:15:35.353Z  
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
> **Harvest Timestamp**: 2026-12-23T11:15:33.314Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GitoxideLabs/gitoxide`
- **Description**: A tasteful, lean, fast & safe pure Rust implementation of Git
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12279 stars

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
- **Issue #3402** (2026-12-23): **Read lines in async `WithSidebands` without unsafe code, and forbid it in `gix-packetline`**
  *Symptoms*: I'm Claude, an AI agent by Anthropic, opening this PR through sh4dowfix's account.  **Motivation**  We look for `unsafe` code in widely used Rust projects that can be removed for good, partly because Google's Patch Rewards Program can pay for that kind of work once it's merged. This one stood out because of #3292: the aliasing violations fixed there were in the raw pointer handling of `poll_fill_buf()`, and the `unsafe impl Send` next to it has a `TODO` asking if it can be declared as it should be.  **Changes**  - `poll_fill_buf()` boxed a `read_line()` future that borrowed the parent, and held the parent as raw pointer meanwhile. The only thing that has to survive a pending read is how many bytes of the line are already in the parent's buffer, so `WithSidebands` now keeps that count next to a plain `&mut StreamingPeekableIter`. - `read_line()` is split into `poll_fill_line()` for the IO and `finish_line()` for the rest, so both use the same code. - `State`, its `unsafe impl Send` and the allocation per line are gone, and `gix-packetline` now has `#![forbid(unsafe_code)]`.  No behaviour change is intended.  **Checks**  - The new test uses a reader that returns one byte at a time and is pending every other poll. It passes with the old code as well, so it pins down what was already the case. - I fed 1,000,000 random streams, about half of them with interrupted reads, to the old and the new code. Data, progress messages, errors and stopping points were the same. That program isn

- **Issue #3389** (2026-12-22): **Honor explicit untracked file modes in status**
  *Symptoms*: ## Tasks  This section is for Byron only. Models continuing this PR must not add, remove, check, uncheck, rename, or reorder checkboxes here.  - [x] refackiew  ----  Everything below this line was generated by Codex.  Created by Codex on behalf of Byron. Byron will review before this is ready to merge.  Fixes #3386.  A library caller reported that explicitly requesting untracked files still returned an empty status with `status.showUntrackedFiles=no`. `Repository::status()` now keeps the repository's directory walk options available for explicit `Files` and `Collapsed` requests. A status call with no override still skips the walk under that setting. Linked worktree removal uses the shared override to check for untracked files before removal.  Git 2.54.0 confirms the expected output on the fixture. `git status --porcelain -uall` lists both untracked paths, and `-unormal` collapses the wholly untracked directory.  ## Validation  - Reproduced the empty result before the fix. The regression passes with default features disabled and `status,revision,sha1` enabled. - All 119 status-related integration tests passed with `status-monitor` and macOS FSEvents available. - Formatting and post-commit Codex review passed. 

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

### Incident Patch 1: `f6cb8d0d` (2026-12-21)
**Commit Message**: fix(gitoxide-core): keep linked checkouts usable when organizing repositories

<!-- agent -->
Users choose where linked checkouts live. Exclude them from moves
and skip a parent containing one of its registered checkouts. Leave
repositories in place if the location matches another configured
fetch URL instead of just `origin`.

Use `gix::worktree::relocate()` only during execution. Let it lock
and update links around the normal or staged directory move using
`core.sharedRepository`. Simulation reports the intended move without
inspecting or locking worktree links. Document recovery if interrupted.

Assisted-by: GPT 6.3 Astra
Co-authored-by: GPT 6.3 Astra <[REDACTED_EMAIL]>

**File**: `gitoxide-core/src/organize.rs` (modified, +141/-107)
```diff
@@ -2,6 +2,7 @@ use std::{
     borrow::Cow,
     collections::HashMap,
     ffi::OsStr,
+    fs, io,
     path::{Path, PathBuf},
     sync::Arc,
 };
@@ -10,7 +11,9 @@ use gix::{
     NestedProgress, Progress, Result,
     error::{ErrorExt, Exn, ResultExt, bail, message},
     objs::bstr::{BStr, ByteSlice},
+    path::{realpath, strip_verbatim_prefix_on_windows},
     progress,
+    worktree::relocate,
 };
 use parking_lot::Mutex;
 
@@ -134,60 +137,27 @@ pub fn find_git_repository_workdirs(
     })
 }
 
-fn find_origin_remote(repo: &Path, origin_url: Option<&BStr>) -> Result<Option<gix_url::Url>> {
-    if let Some(url) = origin_url {
-        return gix_url::Url::from_bytes(url).map(Some);
-    }
-    let non_bare = repo.join(".git").join("config");
-    let local = gix::config::Source::Local;
-    let config = gix::config::File::from_path_no_includes(non_bare.as_path().into(), local)
-        .or_else(|_| gix::config::File::from_path_no_includes(repo.join("config"), local))?;
-    config
-        .string("remote.origin.url")
-        .map(|url| gix_url::Url::from_bytes(url.as_ref()))
-        .transpose()
-}
-
 /// Confinement validation errors record `destination` (the resolved path) and `destination_root`
 /// (the canonicalized allowed root) as path metadata.
 fn handle(
     mode: Mode,
-    kind: gix::repository::Kind,
     git_workdir: &Path,
     canonicalized_destination: &Path,
     origin_url: Option<&BStr>,
     progress: &mut impl Progress,
 ) -> Result<()> {
-    // Skip linked worktrees - we only handle Common and Submodule kinds
-    if matches!(kind, gix::repository::Kind::LinkedWorkTree) {
-        return Ok(());
-    }
     fn to_relative(path: PathBuf) -> PathBuf {
         path.components()
             .skip_while(|c| c == &std::path::Component::RootDir)
             .collect()
     }
 
-    fn find_parent_repo(mut git_workdir: &Path) -> Option<PathBuf> {
-        while let Some(parent) = git_workdir.parent() {
-            let has_contained_git_folder_or_file = std::fs::read_dir(parent).ok()?.any(|e| {
-                e.ok()
-                    .and_then(|e| {
-                        e.file_name()
-                            .to_str()
-                            .map(|name| name == ".git" && e.path() != git_workdir)
-                    })
-                    .unwrap_or(false)
-            });
-            if has_contained_git_folder_or_file {
-                return Some(parent.to_owned());
-            }
-            git_workdir = parent;
-        }
-        None
-    }
-
-    if let Some(parent_repo_path) = find_parent_repo(git_workdir) {
+    let source = realpath(git_workdir)?;
+    let source = strip_verbatim_prefix_on_windows(&source);
+    if let Some(parent_repo_path) = source.ancestors().skip(1).find(|parent| {
+        let gitfile = parent.join(".git");
+        gitfile != source && gitfile.symlink_metadata().is_ok()
+    }) {
         progress.fail(format!(
             "Skipping repository at \"{}\" as it is nested within repository \"{}\"",
             git_workdir.display(),
@@ -196,18 +166,27 @@ fn handle(
         return Ok(());
     }
 
-    let url = match find_origin_remote(git_workdir, origin_url)
-        .or_raise(|| message("Failed to read repository origin URL"))?
-    {
-        None => {
-            progress.info(format!(
-                "Skipping repository {:?} without 'origin' remote",
-                git_workdir.display()
-            ));
-            return Ok(());
-        }
-        Some(url) => url,
+    let dot_git = source.join(".git");
+    let common_dir = match fs::symlink_metadata(&dot_git) {
+        Ok(meta) if meta.is_dir() => dot_git,
+        Ok(_) => return Ok(()),
+        Err(err) if err.kind() == io::ErrorKind::NotFound => source.to_owned(),
+        Err(err) => return Err(err.and_raise(message("Failed to inspect Git directory").with("path", dot_git))),
     };
+
+    let config = gix::config::File::from_path_no_includes(common_dir.join("config"), gix::config::Source::Local)
+        .or_raise(|| message("Failed to read repository configuration"))?;
+    let Some(origin) = origin_url
+        .map(Cow::Borrowed)
+        .or_else(|| config.string("remote.origin.url").map(Cow::Owned))
+    else {
+        progress.info(format!(
+            "Skipping repository {:?} without 'origin' remote",
+            git_workdir.display()
+        ));
+        return Ok(());
+    };
+    let url = gix_url::Url::from_bytes(origin.as_ref()).or_raise(|| message("Failed to read repository origin URL"))?;
     if url.path.is_empty() {
         progress.info(format!(
             "Skipping repository at \"{}\" whose remote does not have a path: {}",
@@ -217,56 +196,60 @@ fn handle(
         return Ok(());
     }
 
-    let destination = canonicalized_destination
-        .join(match url.host() {
-            Some(h) => h,
-            None => return Ok(()),
-        })
-        .join(to_relative({
-            let mut path = gix_url::expand_path
```

**File**: `src/porcelain/options.rs` (modified, +5/-0)
```diff
@@ -75,7 +75,12 @@ pub enum ToolCommands {
     },
     /// Move all repositories found in a directory into a structure matching their clone URLs.
     ///
+    /// Repositories already at a location matching a configured remote URL stay in place.
     /// Repositories whose destination already exists are skipped, leaving both paths unchanged.
+    /// Linked worktrees keep their locations. A repository containing one of its linked worktrees stays in place.
+    /// A dry run assumes worktree links can be updated without checking them.
+    /// Moving a repository and updating its links is not atomic. After an interruption, you may need
+    /// to run `git worktree repair` from the main checkout.
     #[clap(visible_alias = "organise")]
     Organize {
         #[clap(long, short = 'e')]
```

---

### Incident Patch 2: `12f7f4b5` (2026-12-21)
**Commit Message**: feat(gix-path): add `strip_verbatim_prefix_on_windows()`

<!-- agent -->
Git writes ordinary drive paths while Rust canonicalization can return
verbatim paths. Share the conversion used by `gix-discover` without
changing the namespace-preserving behavior of `realpath()`.

Assisted-by: GPT 6.3 Astra
Co-authored-by: GPT 6.3 Astra <[REDACTED_EMAIL]>

**File**: `Cargo.lock` (modified, +0/-1)
```diff
@@ -1991,7 +1991,6 @@ version = "0.58.0"
 dependencies = [
  "bstr",
  "defer",
- "dunce",
  "gix-error",
  "gix-fs",
  "gix-path",
```

**File**: `gix-discover/Cargo.toml` (modified, +0/-3)
```diff
@@ -30,9 +30,6 @@ gix-utils = { version = "^0.5.3", path = "../gix-utils" }
 
 bstr = { version = "1.12.0", default-features = false, features = ["std", "unicode"] }
 
-[target.'cfg(windows)'.dependencies]
-dunce = "1.0.5"
-
 [dev-dependencies]
 insta = "1.46.3"
 gix-testtools = { path = "../tests/tools", features = ["sha1"] }
```

**File**: `gix-discover/src/upwards/mod.rs` (modified, +1/-2)
```diff
@@ -240,8 +240,7 @@ pub(crate) mod function {
                 |cwd| Ok(Cow::Borrowed(cwd)),
             )
             .or_raise(|| message("Could not obtain the current working directory"))?;
-        #[cfg(windows)]
-        let directory = dunce::simplified(directory);
+        let directory = gix_path::strip_verbatim_prefix_on_windows(directory);
         let logical = gix_path::normalize(directory.into(), cwd.as_ref())
             .ok_or_raise(|| {
                 validation(format!(
```

**File**: `gix-discover/src/upwards/util.rs` (modified, +1/-2)
```diff
@@ -47,8 +47,7 @@ pub(crate) fn find_ceiling_height(search_dir: &Path, ceiling_dirs: &[PathBuf], c
     ceiling_dirs
         .iter()
         .filter_map(|ceiling_dir| {
-            #[cfg(windows)]
-            let ceiling_dir = dunce::simplified(ceiling_dir);
+            let ceiling_dir = gix_path::strip_verbatim_prefix_on_windows(ceiling_dir);
             let mut ceiling_dir = gix_path::normalize(ceiling_dir.into(), cwd)?;
             if !ceiling_dir.is_absolute() {
                 ceiling_dir = gix_path::normalize(cwd.join(ceiling_dir.as_ref()).into(), cwd)?;
```

**File**: `gix-path/src/convert.rs` (modified, +11/-0)
```diff
@@ -14,6 +14,17 @@ fn utf8_error() -> gix_error::Message {
     gix_error::validation("Could not convert to UTF8 or from UTF8 due to ill-formed input")
 }
 
+/// Remove the Windows verbatim prefix from `path` when it can be represented as an ordinary drive path.
+/// This lets callers compare paths from Git with paths from [`std::fs::canonicalize()`] without
+/// changing how [`crate::realpath()`] handles verbatim inputs. Does nothing on other platforms.
+///
+/// For example, on Windows: `\\?\C:\repo` -> `C:\repo`.
+pub fn strip_verbatim_prefix_on_windows(path: &Path) -> &Path {
+    #[cfg(windows)]
+    let path = dunce::simplified(path);
+    path
+}
+
 /// Like [`into_bstr()`], but takes `OsStr` as input for a lossless, but fallible, conversion.
 pub fn os_str_into_bstr(path: &OsStr) -> Result<&BStr> {
     #[cfg(unix)]
```

**File**: `gix-path/tests/path/convert/mod.rs` (modified, +18/-0)
```diff
@@ -1,6 +1,24 @@
 use bstr::ByteSlice;
 use gix_path::{to_unix_separators, to_windows_separators};
 
+#[test]
+fn strip_verbatim_prefix_on_windows() {
+    use std::path::Path;
+    let path = Path::new(r"\\?\C:\repo");
+    let expected = if cfg!(windows) { Path::new(r"C:\repo") } else { path };
+    assert_eq!(
+        gix_path::strip_verbatim_prefix_on_windows(path),
+        expected,
+        "match Git's ordinary drive paths on Windows"
+    );
+    let special = Path::new(r"\\?\C:\repo\NUL");
+    assert_eq!(
+        gix_path::strip_verbatim_prefix_on_windows(special),
+        special,
+        "retain the prefix for reserved names"
+    );
+}
+
 #[test]
 fn assure_unix_separators() {
     assert_eq!(to_unix_separators(b"no-backslash".as_bstr()).as_bstr(), "no-backslash");
```

---

### Incident Patch 3: `e5f3bb8d` (2026-12-22)
**Commit Message**: fix(gix): honor explicit untracked file modes in status (#3386)

<!-- agent -->
A caller reported that `UntrackedFiles::Files` returned an empty status
when `status.showUntrackedFiles=no`. `Repository::status()` discarded the
directory walk options before the caller could override the default.

Retain the repository's walk options when configuration disables the
walk. Explicit `Files` and `Collapsed` requests can use them, and linked
worktree removal can use the same override for its dirty check.

Git 2.54.0 lists files with `git status --porcelain -uall` and collapses
directories with `-unormal` under the same configuration. Git's
`builtin/commit.c` applies the command-line mode after loading config.

The extended regression test reproduced the empty result before the
fix. It passed with `status,revision,sha1` and default features disabled.
All 119 status-related integration tests passed with `status-monitor`,
including protection of untracked files during worktree removal.

Assisted-by: GPT 6.2 Sol
Co-authored-by: GPT 6.2 Sol <[REDACTED_EMAIL]>

**File**: `gix/src/status/collect/mod.rs` (modified, +2/-1)
```diff
@@ -81,7 +81,7 @@ impl<P: gix_utils::progress::Progress> Platform<'_, P> {
     /// Borrow `tree_index` to reuse an already expanded head tree when available.
     /// Set `recorder.retain_needs_update` to keep stat-only index updates as candidates for later copy detection.
     pub(super) fn collect_internal(
-        self,
+        mut self,
         patterns: Vec<BString>,
         staged: bool,
         unstaged: bool,
@@ -97,6 +97,7 @@ impl<P: gix_utils::progress::Progress> Platform<'_, P> {
             }
         };
         interrupted()?;
+        self.finalize_dirwalk();
         let index = match self.index {
             Some(index) => index,
             None => IndexPersistedOrInMemory::Persisted(
```

**File**: `gix/src/status/iter/mod.rs` (modified, +2/-1)
```diff
@@ -53,7 +53,8 @@ where
     /// This isn't feasible to do here as it would mean that returned items would have to be delayed,
     /// degrading performance for everyone who isn't order-dependent.
     #[doc(alias = "diff_index_to_workdir", alias = "git2")]
-    pub fn into_iter(self, patterns: impl IntoIterator<Item = BString>) -> Result<Iter> {
+    pub fn into_iter(mut self, patterns: impl IntoIterator<Item = BString>) -> Result<Iter> {
+        self.finalize_dirwalk();
         let index = match self.index {
             None => IndexPersistedOrInMemory::Persisted(self.repo.index_or_empty()?),
             Some(index) => index,
```

**File**: `gix/src/status/mod.rs` (modified, +5/-3)
```diff
@@ -18,6 +18,7 @@ where
     head_tree: Option<Option<gix_hash::ObjectId>>,
     submodules: Submodule,
     index_worktree_options: index_worktree::Options,
+    skip_dirwalk: bool,
     tree_index_renames: tree_index::TrackRenames,
     should_interrupt: Option<Interrupt<'repo>>,
 }
@@ -79,9 +80,8 @@ impl Repository {
     ///
     /// which implies that submodule information is provided by default.
     ///
-    /// Note that `status.showUntrackedFiles` is respected, which leads to untracked files being
-    /// collapsed by default. If that needs to be controlled,
-    /// [configure the directory walk explicitly](Platform::dirwalk_options) or more [implicitly](Platform::untracked_files).
+    /// `status.showUntrackedFiles` controls the initial untracked-file mode, which defaults to collapsed.
+    /// Use [`Platform::untracked_files`] to override it and [`Platform::dirwalk_options`] to customize the walk.
     ///
     /// Pass `progress` to receive progress information on file modifications on this repository.
     /// Use [`progress::Discard`](crate::progress::Discard) to discard all progress information.
@@ -103,6 +103,7 @@ impl Repository {
             should_interrupt: None,
             head_tree: Some(None),
             tree_index_renames: Default::default(),
+            skip_dirwalk: false,
             index_worktree_options: index_worktree::Options {
                 dirwalk_options: Some(self.dirwalk_options()?),
                 ..Default::default()
@@ -121,6 +122,7 @@ impl Repository {
             })
             .transpose()?
             .unwrap_or_default();
+
         Ok(platform.untracked_files(untracked))
     }
 }
```

**File**: `gix/src/status/platform.rs` (modified, +12/-8)
```diff
@@ -6,7 +6,7 @@ impl<'repo, Progress> Platform<'repo, Progress>
 where
     Progress: gix_utils::progress::Progress,
 {
-    /// Call `cb` on dirwalk options if these are set (which is the default when created through [`Repository::status()`](crate::Repository::status())).
+    /// Call `cb` if directory walk options are present, even when untracked files are currently disabled.
     /// The directory walk is used to find untracked files or ignored files.
     ///
     /// `cb` will be able to run builder-methods on the passed dirwalk options.
@@ -27,18 +27,22 @@ where
     /// A simple way to explicitly set the desired way of listing `untracked_files`, overriding any value
     /// set by the git configuration.
     ///
-    /// Note that if [`None`](UntrackedFiles::None) is used, the directory walk will be disabled entirely
-    /// after this call. Further, if no dirwalk options are present anymore, this call has no effect.
+    /// The last call wins. [`None`](UntrackedFiles::None) skips the walk without discarding its options.
+    /// If [`Self::index_worktree_options_mut()`] removed the options, this method cannot restore them.
     pub fn untracked_files(mut self, untracked_files: UntrackedFiles) -> Self {
+        self.skip_dirwalk = untracked_files == UntrackedFiles::None;
         let mode = match untracked_files {
-            UntrackedFiles::None => {
-                self.index_worktree_options.dirwalk_options.take();
-                return self;
-            }
+            UntrackedFiles::None => return self,
             UntrackedFiles::Collapsed => gix_dir::walk::EmissionMode::CollapseDirectory,
             UntrackedFiles::Files => gix_dir::walk::EmissionMode::Matching,
         };
-        self.dirwalk_options(|cb| cb.emit_untracked(mode))
+        self.dirwalk_options(|opts| opts.emit_untracked(mode))
+    }
+
+    pub(super) fn finalize_dirwalk(&mut self) {
+        if self.skip_dirwalk {
+            self.index_worktree_options.dirwalk_options = None;
+        }
     }
 
     /// Set the predicate that requests cancellation by returning `true`.
```

**File**: `gix/src/worktree/remove.rs` (modified, +1/-7)
```diff
@@ -150,17 +150,11 @@ impl Target<'_> {
                     if has_populated_submodule(&linked_repo)? {
                         bail!(Error::ContainsSubmodule { path: work_dir });
                     }
-                    let dirwalk_options = linked_repo
-                        .dirwalk_options()
-                        .or_raise(|| message("Could not prepare the linked worktree directory walk"))?;
                     let status = validation.add_child("status");
                     let mut iter = linked_repo
                         .status(status)
                         .or_raise(|| message("Could not prepare status for the linked worktree"))?
-                        .index_worktree_options_mut(|opts| {
-                            // Restore the walk even if status.showUntrackedFiles=no disabled it.
-                            opts.dirwalk_options = Some(dirwalk_options);
-                        })
+                        // Never let status.showUntrackedFiles hide files that removal would destroy.
                         .untracked_files(crate::status::UntrackedFiles::Files)
                         .index_worktree_submodules(crate::status::Submodule::AsConfigured { check_dirty: true })
                         .into_iter(None)
```

**File**: `gix/tests/gix/status.rs` (modified, +36/-2)
```diff
@@ -2192,7 +2192,9 @@ mod index_worktree {
         }
 
         #[test]
-        fn untracked_files_settings_none() -> TestResult {
+        fn untracked_files_settings_none_can_be_overridden() -> TestResult {
+            use gix::status::UntrackedFiles;
+
             let mut repo = repo("untracked-only")?;
             repo.config_snapshot_mut()
                 .set_value(&gix::config::tree::Status::SHOW_UNTRACKED_FILES, "no")?;
@@ -2204,13 +2206,45 @@ mod index_worktree {
                         Some(gix::status::plumbing::index_as_worktree_with_renames::Sorting::ByPathCaseSensitive);
                 })
                 .into_index_worktree_iter(None)?;
-            let items: Vec<_> = status.by_ref().filter_map(std::result::Result::ok).collect();
+            let items = status.by_ref().collect::<gix::Result<Vec<_>>>()?;
             assert_eq!(items, [], "no untracked files are found…");
             assert_eq!(
                 status.outcome_mut().expect("iteration done").index_worktree.dirwalk,
                 None,
                 "…as there was no directory walk"
             );
+
+            for (mode, expected) in [
+                (UntrackedFiles::Files, ["new/untracked", "subdir/untracked"]),
+                (UntrackedFiles::Collapsed, ["new", "subdir/untracked"]),
+            ] {
+                let mut paths = repo
+                    .status(gix::progress::Discard)?
+                    .untracked_files(mode)
+                    .into_iter(None)?
+                    .map(|item| item.map(|item| item.location().to_string()))
+                    .collect::<gix::Result<Vec<_>>>()?;
+                paths.sort_unstable();
+                assert_eq!(paths, expected, "explicit {mode:?} overrides the configuration");
+            }
+
+            for (first, last, expected) in [
+                (UntrackedFiles::None, UntrackedFiles::Files, 2),
+                (UntrackedFiles::Files, UntrackedFiles::None, 0),
+            ] {
+                let status = || {
+                    repo.status(gix::progress::Discard)
+                        .map(|s| s.untracked_files(first).untracked_files(last))
+                };
+                let items = status()?.into_iter(None)?.collect::<gix::Result<Vec<_>>>()?;
+                assert_eq!(items.len(), expected, "{last:?} overrides {first:?}");
+                #[cfg(feature = "status-monitor")]
+                assert_eq!(
+                    status()?.into_vec(None)?.len(),
+                    expected,
+                    "{last:?} overrides {first:?}"
+                );
+            }
             Ok(())
         }
 
```

#### Recent Merged Pull Requests:
- **PR #3402** (2026-12-23): Read lines in async `WithSidebands` without unsafe code, and forbid it in `gix-packetline` (@sh4dowfix)
- **PR #3389** (2026-12-22): Honor explicit untracked file modes in status (@Byron)
- **PR #3388** (2026-12-22): fix(gix-object): find trailers above comments and conflicts like Git (@ryrk1020)
- **PR #3383** (2026-12-22): Document hybrid HTTPS key exchange in release downloads (@EliahKagan)
- **PR #3382** (2026-12-21): Watch multiple repositories with `gix watch status` (@Byron)
- **PR #3380** (2026-12-21): Stabilize gix-reqwest connection timeout tests (@Byron)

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

## X. gitoxide-core): keep linked checkouts usable when organizing repositories

**RULE**:
When implementing operations in `gitoxide-core/src/organize.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GitoxideLabs/gitoxide. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f6cb8d0d`: gitoxide-core): keep linked checkouts usable when organizing repositories. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `gitoxide-core/src/organize.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    fs, io,
    path::{realpath, strip_verbatim_prefix_on_windows},
    worktree::relocate,
    let source = realpath(git_workdir)?;
    let source = strip_verbatim_prefix_on_windows(&source);
    if let Some(parent_repo_path) = source.ancestors().skip(1).find(|parent| {
        let gitfile = parent.join(".git");
        gitfile != source && gitfile.symlink_metadata().is_ok()
    }) {
    let dot_git = source.join(".git");
    let common_dir = match fs::symlink_metadata(&dot_git) {
        Ok(meta) if meta.is_dir() => dot_git,
        Ok(_) => return Ok(()),
        Err(err) if err.kind() == io::ErrorKind::NotFound => source.to_owned(),
        Err(err) => return Err(err.and_raise(message("Failed to inspect Git directory").with("path", dot_git))),

    let config = gix::config::File::from_path_no_includes(common_dir.join("config"), gix::config::Source::Local)
        .or_raise(|| message("Failed to read repository configuration"))?;
    let Some(origin) = origin_url
        .map(Cow::Borrowed)
        .or_else(|| config.string("remote.origin.url").map(Cow::Owned))
    else {
        progress.info(format!(
            "Skipping repository {:?} without 'origin' remote",
            g
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
fn find_origin_remote(repo: &Path, origin_url: Option<&BStr>) -> Result<Option<gix_url::Url>> {
    if let Some(url) = origin_url {
        return gix_url::Url::from_bytes(url).map(Some);
    }
    let non_bare = repo.join(".git").join("config");
    let local = gix::config::Source::Local;
    let config = gix::config::File::from_path_no_includes(non_bare.as_path().into(), local)
        .or_else(|_| gix::config::File::from_path_no_includes(repo.join("config"), local))?;
    config
        .string("remote.origin.url")
        .map(|url| gix_url::Url::from_bytes(url.as_ref()))
        .transpose()
}

    kind: gix::repository::Kind,
    // Skip linked worktrees - we only handle Common and Submodule kinds
    if matches!(kind, gix::repository::Kind::LinkedWorkTree) {
        return Ok(());
    }
    fn find_parent_repo(mut git_workdir: &Path) -> Option<PathBuf> {
        while let Some(parent) = git_workdir.parent() {
            let has_contained_git_folder_or_file = std::fs::read_dir(parent).ok()?.any(|e| {
                e.ok()
                    .and_then(|e| {
                        e.file_name()
                            .to_str()
                            .map(|name| na
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f6cb8d0d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
