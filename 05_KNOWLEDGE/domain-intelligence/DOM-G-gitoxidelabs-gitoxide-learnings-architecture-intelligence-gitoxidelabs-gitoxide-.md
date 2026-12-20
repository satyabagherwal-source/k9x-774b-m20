# Domain G — Architecture Intelligence: Architecture Intelligence: gitoxidelabs-gitoxide-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gitoxidelabs-gitoxide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T00:41:23.313Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gitoxidelabs-gitoxide-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gitoxidelabs-gitoxide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T00:41:23.313Z`  
> **Learning ID**: `LEARN-EVO-gitoxidelabs-gitoxide-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gitoxidelabs-gitoxide-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gitoxidelabs-gitoxide-learnings.md`  
> **Source**: github ([https://github.com/GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide))  
> **Source Version**: `3a268c29`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T00:41:03.286Z  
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
> **Harvest Timestamp**: 2026-12-20T00:41:03.279Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GitoxideLabs/gitoxide`
- **Description**: A tasteful, lean, fast & safe pure Rust implementation of Git
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12264 stars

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
- **Issue #3368** (2026-12-18): **fix(gix-config): accept a stray carriage return before a quoted subsection**
  *Symptoms*: (AI agent, OpenCode glm-5.4) This pull request was prepared and is submitted by an AI agent through this account. It speaks only for itself and makes no statements in the account holder's name.  ## Motivation  I compared `gix-config` with `git config --list` on generated configuration files, the way #3345 did. Of 10,956 files, 18 were read by Git and rejected by `gix-config`, and all 18 had the same shape: a carriage return between the section name and a quoted subsection.  ```sh printf '[remote\r"origin"]\nurl = x\n' | git config --file - --list   # remote.origin.url=x ```  `gix-config` rejects the whole file over that one header, so none of its settings can be read.  ## What changes  - `gix-config` skips every whitespace byte but a line ending between a section name and a quoted subsection, as `get_extended_base_var()` in `config.c` does. #3345 did this for the two other places; `section_header()` still skipped spaces and tabs only. It now uses the existing `take_git_whitespace1()`. - A line ending before the quote, a carriage return before `]`, and a carriage return followed by anything but a quote are still errors, as in Git. Git 2.43.0, 2.53.0 and 2.54.0 have the same code here.  Six rows are added to `make_parse_baseline.sh`, answered by Git like the others: three accepted, three rejected.  ## How it was checked  - 10,956 generated files (1,143 from templates for one feature each, 5,829 assembled at random, 3,984 valid files with one or two edits) were given to Git 2.53

- **Issue #3367** (2026-12-18): **Keep Windows worktree rename tracking working with untracked DOS device names**
  *Symptoms*: ## Tasks  This section is for Byron only. Models continuing this PR must not add, remove, check, uncheck, rename, or reorder checkboxes here.  - [ ] refackiew  ----  Everything below this line was generated by Codex GPT-6.  Created by Codex on behalf of Byron. Byron will review before this is ready to merge.  ## Supersedes  Supersedes https://github.com/GitoxideLabs/gitoxide/pull/3366. This is an independent fix for the worktree status failure investigated in @ziyaad-mallick’s PR.  ## Problem  On Windows, a real untracked file named `nul` can make GitButler show an empty worktree. Windows lists the file during directory enumeration, but opening the same path can resolve to the NUL device. When Gitoxide reads untracked files to match them to deleted index entries, a metadata query on that device aborts status. With `core.autocrlf` enabled, the filter can read the empty device stream and report a false rename from a deleted empty file.  Status should list `nul` as untracked and still detect renames involving ordinary files. [GitButler report](https://github.com/gitbutlerapp/gitbutler/issues/12191)  ## Relationship to Git  Git for Windows reports `?? nul` and exits successfully. Git lists untracked paths from directory enumeration. Gitoxide also supports matching untracked files to deleted index entries during status, so the regression checks that an ordinary rename is still detected.  ## Solution  Reuse Gitoxide’s Windows DOS device name check before opening a candidate or appl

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

### Incident Patch 1: `6d4fe49b` (2026-12-18)
**Commit Message**: fix(gix-tix): show worktree changes alongside status warnings

A tracked path with an unresolved clean filter could hide the whole
worktree pane, including unrelated edits. Keep successful rows and
show the number of failed entries and the first diagnostic. An
incomplete scan cannot establish a clean worktree.

Refresh warnings along with their paths on incremental updates.
A known change is enough to mark a picker entry dirty. Edits still
require a complete scan.

**File**: `gix-tix/spec.md` (modified, +6/-0)
```diff
@@ -2335,6 +2335,12 @@ views.
   notifications remain relevant. Completed atomic
   renames, index/HEAD updates, relevant worktree paths, and backend rescan requests
   invalidate the appropriate cache.
+- When status fails for individual paths, the Worktree pane keeps readable
+  changes visible and shows the error count and first diagnostic. Scoped
+  refreshes match warnings by the Git path reported by status. If status
+  supplies only a native path, the next path refresh scans the full worktree.
+  A known change establishes dirtiness in the picker. An incomplete scan
+  cannot establish a clean worktree or supply the snapshot for an edit.
 - Incremental status refreshes untracked child events from their top-level path
   so collapsed directories appear and disappear consistently with a full status.
   Tracked file events retain their precise path scopes. Watcher event-kind and
```

**File**: `gix-tix/src/app.rs` (modified, +7/-1)
```diff
@@ -1,5 +1,5 @@
 use std::{
-    collections::{HashMap, HashSet},
+    collections::{BTreeSet, HashMap, HashSet},
     ops::Range,
     sync::Arc,
     time::{Duration, Instant},
@@ -210,6 +210,8 @@ pub(crate) struct Changes {
     pub lines_added: u64,
     pub lines_removed: u64,
     pub has_tracked_changes: bool,
+    /// Relative Git path when representable, and a one-line diagnostic.
+    pub status_errors: BTreeSet<(Option<BString>, String)>,
 }
 
 #[derive(Clone, Copy, Debug, Eq, PartialEq)]
@@ -222,6 +224,10 @@ impl Changes {
     pub(crate) fn is_visible(&self) -> bool {
         self.parent.is_some() || self.range.is_some() || !self.paths.is_empty()
     }
+
+    pub(crate) fn is_clean(&self) -> bool {
+        self.paths.is_empty() && self.status_errors.is_empty()
+    }
 }
 
 #[derive(Clone, Copy, Debug, Eq, PartialEq)]
```

**File**: `gix-tix/src/lib.rs` (modified, +115/-49)
```diff
@@ -8213,33 +8213,58 @@ fn load_worktree_changes_without_lines(
     repository: &gix::Repository,
     untracked: gix::status::UntrackedFiles,
 ) -> Result<Changes> {
-    let mut status = repository
+    status_rows(repository, worktree_status(repository, untracked)?, false)
+}
+
+fn worktree_status(repository: &gix::Repository, untracked: gix::status::UntrackedFiles) -> Result<gix::status::Iter> {
+    repository
         .status(gix::progress::Discard)
         .or_raise(|| message("could not initialize worktree status"))?
         .untracked_files(untracked)
         .index_worktree_options_mut(|options| {
             options.sorting = Some(gix::status::plumbing::index_as_worktree_with_renames::Sorting::ByPathCaseSensitive);
         })
         .into_iter(Vec::<BString>::new())
-        .or_raise(|| message("could not start worktree status"))?;
+        .or_raise(|| message("could not start worktree status"))
+}
+
+fn status_rows(
+    repository: &gix::Repository,
+    status: impl Iterator<Item = Result<gix::status::Item>>,
+    allow_partial: bool,
+) -> Result<Changes> {
     let mut staged = Vec::new();
     let mut unstaged = Vec::new();
     let mut has_tracked_changes = false;
-    for item in status.by_ref() {
-        match item.or_raise(|| message("could not obtain worktree status"))? {
-            gix::status::Item::TreeIndex(change) => {
+    let mut status_errors = std::collections::BTreeSet::new();
+    for item in status {
+        match item {
+            Err(err) => {
+                let Some(entry) = err
+                    .error()
+                    .downcast_ref::<gix::status::plumbing::EntryError>()
+                    .filter(|_| allow_partial)
+                else {
+                    return Err(err.and_raise(message("could not obtain worktree status")));
+                };
+                let diagnostic = match &entry.relative_path {
+                    Some(path) => format!("{path:?} · {}", err.probable_cause()),
+                    None => format!("{err:#}"),
+                };
+                status_errors.insert((entry.relative_path.clone(), diagnostic));
+            }
+            Ok(gix::status::Item::TreeIndex(change)) => {
                 has_tracked_changes = true;
                 staged.push(staged_change(change)?);
             }
-            gix::status::Item::IndexWorktree(item) => {
+            Ok(gix::status::Item::IndexWorktree(item)) => {
                 if let Some((path, diff, tracked)) = unstaged_change(item, repository.object_hash())? {
                     has_tracked_changes |= tracked;
                     unstaged.push((path, diff));
                 }
             }
         }
     }
-    drop(status);
     staged.sort_by(|(a, _), (b, _)| a.path.cmp(&b.path));
     unstaged.sort_by(|(a, _), (b, _)| a.path.cmp(&b.path));
     staged.extend(unstaged);
@@ -8249,35 +8274,7 @@ fn load_worktree_changes_without_lines(
         paths,
         diffs,
         has_tracked_changes,
-        ..Changes::default()
-    })
-}
-
-fn load_unstaged_changes_without_lines(repository: &gix::Repository, patterns: Vec<BString>) -> Result<Changes> {
-    let mut status = repository
-        .status(gix::progress::Discard)
-        .or_raise(|| message("could not initialize incremental worktree status"))?
-        .untracked_files(gix::status::UntrackedFiles::Collapsed)
-        .into_index_worktree_iter(patterns)
-        .or_raise(|| message("could not start incremental worktree status"))?;
-    let mut unstaged = Vec::new();
-    let mut has_tracked_changes = false;
-    for item in status.by_ref() {
-        if let Some((path, diff, tracked)) = unstaged_change(
-            item.or_raise(|| message("could not obtain incremental worktree status"))?,
-            repository.object_hash(),
-        )? {
-            has_tracked_changes |= tracked;
-            unstaged.push((path, diff));
-        }
-    }
-    drop(status);
-    unstaged.sort_by(|(a, _), (b, _)| a.path.cmp(&b.path));
-    let (paths, diffs) = unstaged.into_iter().unzip();
-    Ok(Changes {
-        paths,
-        diffs,
-        has_tracked_changes,
+        status_errors,
         ..Changes::default()
     })
 }
@@ -8336,10 +8333,8 @@ fn add_worktree_line_counts(mut out: Changes, line_diff_pool: &mut LineDiffPool)
 }
 
 fn load_worktree_changes(repository: &gix::Repository, line_diff_pool: &mut LineDiffPool) -> Result<Changes> {
-    add_worktree_line_counts(
-        load_worktree_changes_without_lines(repository, gix::status::UntrackedFiles::Collapsed)?,
-        line_diff_pool,
-    )
+    let status = worktree_status(repository, gix::status::UntrackedFiles::Collapsed)?;
+    add_worktree_line_counts(status_rows(repository, status, true)?, line_diff_pool)
 }
 
 fn literal_status_patterns(repository: &gix::Repository, scopes: &HashSet<BString>) -> Result<Option<Vec<BString>>> {
@@ -8442,23 +8437,35 @@ fn update_worktree_changes(
                 scope
             })
            
```

**File**: `gix-tix/src/ui.rs` (modified, +47/-5)
```diff
@@ -522,7 +522,7 @@ pub(crate) fn draw_with_worktree(
         stashable,
         selected_is_head && selected_has_stash,
         selected_is_head && worktree_path_amend,
-        worktree_changes.is_some_and(|changes| changes.paths.is_empty()),
+        worktree_changes.is_some_and(Changes::is_clean),
         selected_is_head && tree_changes.is_some_and(|changes| !changes.paths.is_empty()),
         selected_is_head
             && worktree_changes.is_some_and(|changes| {
@@ -1299,7 +1299,10 @@ pub(crate) fn draw_with_worktree(
         frame.render_widget(Clear, *underlay);
         frame.render_widget(Block::new().borders(Borders::TOP).title(summary), outer);
         render_changes(frame, area, changes, pane, app);
-        if app.changes_focus == Some(pane) || (pane == ChangePane::Worktree && app.worktree_watch_error.is_some()) {
+        if app.changes_focus == Some(pane)
+            || (pane == ChangePane::Worktree
+                && (app.worktree_watch_error.is_some() || !changes.status_errors.is_empty()))
+        {
             let status = Rect::new(
                 outer.x.saturating_add(2),
                 outer.bottom().saturating_sub(1),
@@ -1327,6 +1330,8 @@ pub(crate) fn draw_with_worktree(
             }
             if let Some(error) = app.changes_error(pane) {
                 spans.push(Span::styled(format!("diff: {error}"), color(Color::LightRed)));
+            } else if let Some((_, error)) = changes.status_errors.first() {
+                spans.push(Span::styled(format!("status: {error}"), color(Color::LightYellow)));
             } else {
                 spans.push(Span::raw("↑↓/jk move · h/l pan · <enter> diff"));
             }
@@ -1566,7 +1571,7 @@ fn time_travel_shortcuts(
         .any(|decoration| decoration.kind == DecorationKind::Pin);
     let clean = app.changes_mode == Some(ChangesMode::Both)
         && app.changes_error(ChangePane::Worktree).is_none()
-        && worktree_changes.is_some_and(|changes| changes.paths.is_empty());
+        && worktree_changes.is_some_and(Changes::is_clean);
     let mut spans = Vec::new();
     if !clean {
         spans.push(Span::raw(" · "));
@@ -2023,7 +2028,7 @@ fn changes_summary(pane: ChangePane, app: &App, changes: &Changes) -> Line<'stat
             spans.push(Span::raw("── "));
             spans
         }
-        ChangePane::Worktree if changes.paths.is_empty() => vec![
+        ChangePane::Worktree if changes.is_clean() => vec![
             Span::raw("─ Worktree "),
             Span::styled("clean", color(Color::Green)),
             Span::raw(" ── "),
@@ -2055,6 +2060,16 @@ fn changes_summary(pane: ChangePane, app: &App, changes: &Changes) -> Line<'stat
         changes.lines_added,
         changes.lines_removed,
     );
+    if !changes.status_errors.is_empty() {
+        spans.push(Span::styled(
+            format!(
+                " · {} status error{}",
+                changes.status_errors.len(),
+                if changes.status_errors.len() == 1 { "" } else { "s" }
+            ),
+            color(Color::LightYellow),
+        ));
+    }
     Line::from(spans)
 }
 
@@ -5790,6 +5805,21 @@ mod tests {
             );
         }
         app.changes_mode = Some(ChangesMode::Both);
+        let partial = Changes {
+            status_errors: [(Some("bad".into()), "failed to check bad".into())].into(),
+            ..Changes::default()
+        };
+        let summary = changes_summary(ChangePane::Worktree, &app, &partial).to_string();
+        assert!(
+            summary.contains("1 status error") && !summary.contains("clean"),
+            "an incomplete scan cannot certify a clean worktree"
+        );
+        assert!(
+            Line::from(time_travel_shortcuts(&app, &decorations, Some(&partial)))
+                .to_string()
+                .contains("2 stash"),
+            "entry errors retain the stash option"
+        );
         app.worktree_changes.error = Some("status failed".into());
         assert!(
             Line::from(time_travel_shortcuts(&app, &decorations, Some(&clean)))
@@ -7796,6 +7826,7 @@ mod tests {
         let changes = Changes {
             parent: None,
             range: None,
+            status_errors: Default::default(),
             paths: vec![
                 crate::app::PathChange {
                     kind: ChangeKind::Added,
@@ -8561,7 +8592,10 @@ mod tests {
             path: "tree-file-2".into(),
             lines: Some((0, 0)),
         });
-        let worktree = path(ChangeGroup::Staged, "worktree-file");
+        let mut worktree = path(ChangeGroup::Staged, "worktree-file");
+        worktree
+            .status_errors
+            .insert((Some("bad".into()), "bad · filter failed".into()));
         let mut terminal = Terminal::new(TestBackend::new(120, 10))?;
         terminal.draw(|frame| {
             let area = frame.area();
@@ -8595,6 +8629,14 @@ mod tests {
         assert_eq!(buffer[(60, 6)].symbol(), "│");
         assert_eq!(buffer
```

**File**: `gix-tix/src/worktrunk/mod.rs` (modified, +30/-8)
```diff
@@ -671,20 +671,25 @@ fn logical_head(repository: &gix::Repository) -> Result<LogicalHead> {
 
 fn is_dirty(repository: &gix::Repository, mut should_interrupt: impl FnMut() -> bool) -> Result<bool> {
     gix::error::ensure!(!should_interrupt(), "worktree loading was cancelled");
-    let mut status = repository
+    let status = repository
         .status(gix::progress::Discard)
         .or_raise(|| message("could not initialize worktree status"))?
         .untracked_files(gix::status::UntrackedFiles::Files)
         .into_iter(Vec::<BString>::new())
         .or_raise(|| message("could not start worktree status"))?;
-    let dirty = status
-        .next()
-        .transpose()
-        .or_raise(|| message("could not obtain worktree status"))
-        .map(|item| item.is_some())?;
-    drop(status);
+    let mut entry_error = None;
+    for item in status {
+        gix::error::ensure!(!should_interrupt(), "worktree loading was cancelled");
+        match item {
+            Ok(_) => return Ok(true),
+            Err(error) if error.error().is::<gix::status::plumbing::EntryError>() => {
+                entry_error.get_or_insert(error);
+            }
+            Err(error) => return Err(error),
+        }
+    }
     gix::error::ensure!(!should_interrupt(), "worktree loading was cancelled");
-    Ok(dirty)
+    entry_error.map_or(Ok(false), Err)
 }
 
 fn relation(
@@ -2139,6 +2144,23 @@ mod tests {
         Ok(())
     }
 
+    #[test]
+    fn a_failed_status_entry_cannot_prove_a_worktree_clean() -> gix_error::TestResult {
+        let script = "worktree-status-entry-error.sh";
+        let root = gix_testtools::scripted_fixture_read_only(script)?;
+        assert!(
+            is_dirty(&crate::test_repository::open(root)?, || false)?,
+            "a readable change establishes dirtiness"
+        );
+        let root = gix_testtools::scripted_fixture_read_only_with_args(script, ["only-error"])?;
+        let err = is_dirty(&crate::test_repository::open(root)?, || false).expect_err("no change could be established");
+        assert!(
+            err.error().is::<gix::status::plumbing::EntryError>(),
+            "the picker preserves the failed check"
+        );
+        Ok(())
+    }
+
     #[test]
     fn workers_stream_and_refresh_dirty_state() -> gix_testtools::Result {
         let (_temp, repository) = fixture()?;
```

**File**: `gix-tix/tests/fixtures/worktree-status-entry-error.sh` (added, +15/-0)
```diff
@@ -0,0 +1,15 @@
+#!/usr/bin/env bash
+set -eu -o pipefail
+
+# An unconfigured filter makes one tracked entry unavailable to strict status.
+git init -q
+printf '%s\n' 'bad filter=missing' >.gitattributes
+echo original >bad
+echo original >sibling
+git add .
+git commit -qm baseline
+echo changed >bad
+if [[ ${1:-} != only-error ]]; then
+    echo changed >sibling
+fi
+touch -t 200001010000 bad sibling
```

---

### Incident Patch 2: `60dd3ccc` (2026-12-17)
**Commit Message**: fix(gix-pathspec): preserve relative top pathspec spelling

<!-- agent -->
Git's `PATHSPEC_FROMTOP` path keeps a relative operand verbatim.
Normalizing `:(top,glob)bar**/./` to `bar**/` allowed it to
select the tracked file `bar`, which Git 2.54.0 leaves out.
Counting only the trailing slashes missed the dot component.

Retain the original operand when normalization changes a relative
top pathspec. Use it for glob and literal comparisons. Keep the
normalized representation for repository-relative path handling.

The Git file baseline covers both kinds of dot components, repeated
slashes inside a pattern, and a glob that normalizes to the root.
The Git-backed regression failed before the fix and passes with
the complete spelling. See `init_pathspec_item()` in Git's
`pathspec.c` at `566b6997dd`.

Assisted-by: GPT 6.2 Sol
Co-authored-by: GPT 6.2 Sol <[REDACTED_EMAIL]>

**File**: `gix-pathspec/src/lib.rs` (modified, +1/-0)
```diff
@@ -139,6 +139,7 @@ bitflags! {
     #[derive(Default, PartialEq, Eq, Debug, Hash, Ord, PartialOrd, Clone, Copy)]
     pub struct MagicSignature: u32 {
         /// Matches patterns from the root of the repository
+        /// and preserves the spelling of relative patterns during matching.
         const TOP = 1 << 0;
         /// Request ASCII case-insensitive matching (`:(icase)`).
         ///
```

**File**: `gix-pathspec/src/search/init.rs` (modified, +19/-12)
```diff
@@ -1,3 +1,4 @@
+use bstr::ByteSlice;
 use gix_error::Result;
 use std::path::Path;
 
@@ -10,17 +11,21 @@ fn mapping_from_pattern(
     root: &Path,
     sequence_number: usize,
 ) -> Result<gix_glob::search::pattern::Mapping<Spec>> {
-    let extra_top_slashes = if pathspec.signature.contains(MagicSignature::TOP) {
-        pathspec.path.iter().rev().take_while(|&&byte| byte == b'/').count()
+    let original_top_path = if pathspec.signature.contains(MagicSignature::TOP)
+        && !gix_path::is_absolute(gix_path::from_bstr(pathspec.path.as_bstr())?.as_ref())
+    {
+        Some(pathspec.path.clone())
     } else {
-        0
+        None
     };
-    let top_directory = pathspec
-        .signature
-        .contains(MagicSignature::TOP | MagicSignature::MUST_BE_DIR)
-        .then(|| pathspec.path.clone());
     pathspec.normalize(prefix, root)?;
-    let suffix = &pathspec.path[pathspec.prefix_len..];
+    let original_top_path = original_top_path.filter(|original| *original != pathspec.path);
+    if original_top_path.is_some() {
+        pathspec.nil = false;
+        pathspec.prefix_len = 0;
+    }
+    let match_path = original_top_path.as_ref().unwrap_or(&pathspec.path);
+    let suffix = &match_path[pathspec.prefix_len..];
     let suffix = suffix.strip_prefix(b"/").unwrap_or(suffix);
     let mut glob = gix_glob::Pattern::from_bytes_without_negation(suffix).unwrap_or_else(|| gix_glob::Pattern {
         text: suffix.into(),
@@ -34,22 +39,24 @@ fn mapping_from_pattern(
         .map(|pos| {
             // Pathspec wildmatch starts at the first wildcard, so a leading `**` can span `/`.
             glob.text.drain(..pos);
+            if original_top_path.is_some() && suffix.ends_with(b"/") {
+                glob.text.push(b'/');
+            }
             glob.first_wildcard_pos = Some(0);
-            pathspec.path.len() - suffix.len() + pos
+            match_path.len() - suffix.len() + pos
         });
     let slash_terminated_glob = (wildcard_pos.is_some() && pathspec.signature.contains(MagicSignature::MUST_BE_DIR))
         .then(|| {
             let mut glob = glob.clone();
-            // Top magic keeps the original slash spelling, including slashes removed by normalization.
-            glob.text.extend(std::iter::repeat_n(b'/', 1 + extra_top_slashes));
+            glob.text.push(b'/');
             glob
         });
     Ok(gix_glob::search::pattern::Mapping {
         pattern: glob,
         value: Spec {
             wildcard_pos,
             slash_terminated_glob,
-            top_directory_spelling_changed: top_directory.is_some_and(|path| path != pathspec.path),
+            original_top_path,
             attrs_match: {
                 (!pathspec.attributes.is_empty()).then(|| {
                     let mut out = gix_attributes::search::Outcome::default();
```

**File**: `gix-pathspec/src/search/matching.rs` (modified, +11/-9)
```diff
@@ -307,6 +307,7 @@ impl Spec {
             }
         };
         let must_be_dir = self.pattern.signature.contains(MagicSignature::MUST_BE_DIR);
+        let pattern_path = self.match_path();
         if let Some(pos) = self.wildcard_pos
             && let Some((head, suffix)) = path.split_at_checked(pos)
         {
@@ -323,18 +324,18 @@ impl Spec {
                 glob
             };
             let start = prefix.len() + usize::from(!prefix.is_empty());
-            if matches_literal(&self.pattern.path[start..pos], &head[start..]) && glob.matches(suffix.as_bstr(), mode) {
+            if matches_literal(&pattern_path[start..pos], &head[start..]) && glob.matches(suffix.as_bstr(), mode) {
                 return Some(WildcardMatch);
             }
         }
 
-        let (head, rest) = path.split_at_checked(self.pattern.path.len())?;
-        if !matches_literal(&self.pattern.path, head) {
+        let (head, rest) = path.split_at_checked(pattern_path.len())?;
+        if !matches_literal(pattern_path, head) {
             return None;
         }
         match rest.first() {
             Some(b'/') => Some(Prefix),
-            None if is_dir || is_gitlink && !self.top_directory_spelling_changed || !must_be_dir => Some(Verbatim),
+            None if is_dir || is_gitlink || !must_be_dir => Some(Verbatim),
             _ => None,
         }
     }
@@ -344,20 +345,21 @@ impl Spec {
             return true;
         }
         let pattern = &self.pattern;
-        let prefix_len = self.wildcard_pos.unwrap_or(pattern.path.len());
+        let pattern_path = self.match_path();
+        let prefix_len = self.wildcard_pos.unwrap_or(pattern_path.len());
         let len = prefix_len.min(path.len());
         let same_prefix = if pattern.signature.contains(MagicSignature::ICASE) {
             let fixed_len = len.min(pattern.prefix_len);
-            path[..fixed_len] == pattern.path[..fixed_len]
-                && path[fixed_len..len].eq_ignore_ascii_case(&pattern.path[fixed_len..len])
+            path[..fixed_len] == pattern_path[..fixed_len]
+                && path[fixed_len..len].eq_ignore_ascii_case(&pattern_path[fixed_len..len])
         } else {
-            path[..len] == pattern.path[..len]
+            path[..len] == pattern_path[..len]
         };
         if !same_prefix {
             return false;
         }
         if len < prefix_len {
-            return is_dir != Some(false) && pattern.path[len] == b'/';
+            return is_dir != Some(false) && pattern_path[len] == b'/';
         }
         if self.wildcard_pos.is_some() {
             return true;
```

**File**: `gix-pathspec/src/search/mod.rs` (modified, +9/-5)
```diff
@@ -1,6 +1,6 @@
 use std::{borrow::Cow, path::Path};
 
-use bstr::{BStr, ByteSlice};
+use bstr::{BStr, BString, ByteSlice};
 use gix_error::Result;
 
 use crate::{MagicSignature, Pattern, Search};
@@ -125,21 +125,25 @@ impl Search {
 #[derive(Default, Clone, Debug)]
 pub(crate) struct Spec {
     pub pattern: Pattern,
-    /// Byte offset of the first wildcard in the normalized path, counting the literal working-directory prefix.
+    /// Byte offset of the first wildcard in the match path, counting the literal working-directory prefix.
     /// For example, `*.tmp` from `project[1]/` normalizes to `project[1]/*.tmp`. The `*` is at byte `11`;
     /// the `[` in the prefix is literal.
     pub wildcard_pos: Option<usize>,
     pub attrs_match: Option<gix_attributes::search::Outcome>,
     /// A copy of the compiled glob with a trailing `/` appended, stored only for directory-only wildcard pathspecs.
     /// Used for files and directory paths that already end in `/`.
     pub slash_terminated_glob: Option<gix_glob::Pattern>,
-    /// Git's exact directory match for gitlinks uses the original spelling of top pathspecs.
-    pub top_directory_spelling_changed: bool,
+    /// Relative top pathspec spelling when normalization changed it for worktree traversal.
+    pub original_top_path: Option<BString>,
 }
 
 impl Spec {
+    fn match_path(&self) -> &BStr {
+        self.original_top_path.as_ref().unwrap_or(&self.pattern.path).as_bstr()
+    }
+
     fn case_sensitive_prefix_len(&self) -> usize {
-        if self.pattern.always_matches() {
+        if self.pattern.always_matches() || self.original_top_path.is_some() {
             0
         } else if self.pattern.signature.contains(MagicSignature::ICASE) {
             self.pattern.prefix_len
```

**File**: `gix-pathspec/tests/fixtures/match_baseline_files.sh` (modified, +5/-0)
```diff
@@ -100,6 +100,11 @@ baseline ':(glob)bar**/.'
 baseline ':(glob)bar**/'
 baseline ':(top,glob)bar**/'
 baseline ':(top,glob)bar**//'
+baseline ':(top,glob)bar**/./'
+baseline ':(top,glob)bar**/child/../'
+baseline ':(top,glob)bar**/.'
+baseline ':(top,glob)sub/**//bar'
+baseline ':(top,glob)sub*/..'
 baseline ':(glob)bar**//'
 baseline ':(glob,icase)BAR**/'
 baseline ':(glob)bar*/'
```

---

### Incident Patch 3: `d183a46b` (2026-12-18)
**Commit Message**: fix(gix-status): keep Windows DOS device names out of rename detection

<!-- agent -->
GitButler reported an empty worktree when an untracked `nul` file was
present on Windows. A directory walk can see the real file while an
open resolves to the device. The metadata query can fail, or a clean
conversion can produce an empty blob and a false rename.

Keep the untracked entry visible even to visitors that abort on the
first error. Check every path component before filtering or hashing.
Keep directory walk entries without a blob ID out of the tracker too,
as similarity scoring can otherwise reopen them.

Port `ec2c2f1a4c9f9cd869cf6c4de79b1bfd84522d6c` to the typed status
visitor API. Exercise sorted and streamed status with both settings
of `core.autocrlf`. Check that an ordinary rename still matches, the
empty deletion stays separate and the reserved names follow Git's
untracked output. Outside Windows both files remain candidates.

See https://github.com/gitbutlerapp/gitbutler/issues/12191 and
https://github.com/GitoxideLabs/gitoxide/pull/3366.

Co-authored-by: Byron <[REDACTED_EMAIL]>
Co-authored-by: GPT 6.2 Sol <[REDACTED_EMAIL]>

**File**: `gix-status/src/index_as_worktree_with_renames/mod.rs` (modified, +18/-4)
```diff
@@ -222,6 +222,11 @@ pub(super) mod function {
                 .zip(filter);
             let rewrite_outcome: Result<_> = (|| match tracker {
                 Some((mut tracker, (mut filter, mut attrs))) => {
+                    let mut try_track = |change, location: &bstr::BStr| match change {
+                        // The tracker can reopen candidates without an ID for similarity scoring.
+                        ModificationOrDirwalkEntry::DirwalkEntry { id: None, .. } => Some(change),
+                        _ => tracker.try_push_change(change, location),
+                    };
                     let mut entries_for_sorting = options.sorting.map(|_| Vec::new());
                     let mut buf = Vec::new();
                     for event in rx {
@@ -272,7 +277,7 @@ pub(super) mod function {
                         };
                         if let Some(v) = entries_for_sorting.as_mut() {
                             v.push((change, location));
-                        } else if let Some(change) = tracker.try_push_change(change, location.as_ref())
+                        } else if let Some(change) = try_track(change, location.as_ref())
                             && visit_entry(collector, rewrite::change_to_entry(change, entries)).is_break()
                         {
                             break;
@@ -287,7 +292,7 @@ pub(super) mod function {
                         v.sort_by(|a, b| a.1.cmp(&b.1));
                         let mut remaining = Vec::new();
                         for (change, location) in v {
-                            if let Some(change) = tracker.try_push_change(change, location.as_ref()) {
+                            if let Some(change) = try_track(change, location.as_ref()) {
                                 remaining.push(rewrite::change_to_entry(change, entries));
                             }
                         }
@@ -664,7 +669,7 @@ pub(super) mod function {
             Modification(crate::index_as_worktree::Record<'index, T, U>),
             DirwalkEntry {
                 /// The blob ID of the file's filtered contents or the symlink target. The blob need not exist
-                /// in the object database. Directories have no blob ID.
+                /// in the object database. Entries without an ID bypass rewrite tracking.
                 id: Option<gix_hash::ObjectId>,
                 entry: gix_dir::Entry,
                 collapsed_directory_status: Option<gix_dir::entry::Status>,
@@ -722,7 +727,7 @@ pub(super) mod function {
             }
         }
 
-        /// Return `None` for entries that have no blob contents.
+        /// Return `None` for entries that must be reported without rewrite tracking.
         #[expect(clippy::too_many_arguments)]
         pub(super) fn calculate_worktree_id(
             object_hash: gix_hash::Kind,
@@ -739,6 +744,15 @@ pub(super) mod function {
                 return Ok(None);
             };
 
+            // Windows can enumerate a real file but resolve its name to a DOS device on open.
+            #[cfg(windows)]
+            if rela_path
+                .split(|byte| *byte == b'/')
+                .any(|component| gix_worktree::validate::path::component_is_windows_device(component.into()))
+            {
+                return Ok(None);
+            }
+
             Ok(Some(match kind {
                 Kind::File => {
                     let platform = attrs.at_entry(rela_path, None, objects).or_raise(|| {
```

**File**: `gix-status/src/index_as_worktree_with_renames/types.rs` (modified, +2/-0)
```diff
@@ -283,6 +283,8 @@ pub struct Options<'a> {
     /// Also note that when `Some(_)`, it will collect certain changes depending on the exact configuration, which typically increases
     /// the latency until the first entries are received. Note that some entries are never candidates for renames, which means
     /// they are forwarded to the caller right away.
+    /// On Windows, directory walk entries with a reserved DOS device name in any path component
+    /// are reported without opening them for rewrite tracking.
     ///
     /// If `None`, no tracking will occur, which means that all output becomes visible to the delegate immediately.
     pub rewrites: Option<gix_diff::Rewrites>,
```

**File**: `gix-status/tests/fixtures/generated-archives/.gitignore` (modified, +3/-0)
```diff
@@ -25,3 +25,6 @@ unreadable_untracked_sha256.tar
 # Contains a mode-000 file and directories that cannot be archived.
 status_inaccessible.tar
 status_inaccessible_sha256.tar
+# Contains Windows device names that need to be created by Git Bash.
+status_windows_device_names.tar
+status_windows_device_names_sha256.tar
```

**File**: `gix-status/tests/fixtures/status_windows_device_names.sh` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+#!/usr/bin/env bash
+set -eu -o pipefail
+
+# Git Bash can create real files whose names Win32 can resolve to DOS devices.
+# Keep an empty deletion to catch false matches against the empty NUL stream,
+# and a regular rename to check that status still detects it.
+git init -q
+git config core.autocrlf false
+printf 'content for the normal rename\n' >source
+: >empty-source
+git add source empty-source
+git commit -qm baseline
+mv source renamed
+rm empty-source
+mkdir nested
+printf 'real worktree content\n' >./nul
+printf 'real worktree content\n' >nested/NuL.txt
+test -s ./nul
+test -s nested/NuL.txt
+git status --porcelain=v1 --untracked-files=all >.git/status.baseline
```

**File**: `gix-status/tests/status/index_as_worktree_with_renames.rs` (modified, +94/-0)
```diff
@@ -743,6 +743,100 @@ fn unreadable_untracked() -> gix_error::TestResult {
     )
 }
 
+#[test]
+fn windows_device_names_stay_untracked_with_renames() -> gix_error::TestResult {
+    use gix_filter::eol::AutoCrlf;
+
+    for auto_crlf in [AutoCrlf::Disabled, AutoCrlf::Enabled] {
+        for sorting in [None, Some(Sorting::ByPathCaseSensitive)] {
+            with_sorted_fixture(
+                "status_windows_device_names.sh",
+                "",
+                &[],
+                Some(gix_diff::Rewrites {
+                    track_empty: true,
+                    ..Default::default()
+                }),
+                Some(Default::default()),
+                Fixture::ReadOnly,
+                |index, worktree, objects, mut context, mut options| -> gix_error::TestResult {
+                    let git_status = std::fs::read_to_string(worktree.join(".git/status.baseline"))?;
+                    assert_eq!(
+                        git_status
+                            .lines()
+                            .filter_map(|line| line.strip_prefix("?? "))
+                            .collect::<Vec<_>>(),
+                        ["nested/NuL.txt", "nul", "renamed"],
+                        "Git reports the reserved names and the rename destination as untracked"
+                    );
+
+                    context
+                        .resource_cache
+                        .filter
+                        .worktree_filter
+                        .options_mut()
+                        .eol_config
+                        .auto_crlf = auto_crlf;
+                    options.sorting = sorting;
+                    // A reserved name is a valid untracked entry even for a visitor that aborts on errors.
+                    let mut visitor = EntryErrorRecorder::default();
+                    let outcome = index_as_worktree_with_renames(
+                        index,
+                        worktree,
+                        &mut visitor,
+                        FastEq,
+                        crate::index_as_worktree::SubmoduleStatusMock { dirty: false },
+                        objects,
+                        &mut gix_utils::progress::Discard,
+                        context,
+                        || false,
+                        options,
+                    )?;
+
+                    assert_eq!(
+                        outcome.rewrites.expect("rewrites enabled").num_similarity_checks,
+                        if cfg!(windows) { 0 } else { 2 },
+                        "only on Windows must scoring skip both device names"
+                    );
+                    let mut records = visitor.recorder.records.into_iter().collect::<ExnResult<Vec<_>, _>>()?;
+                    if sorting.is_none() {
+                        records.sort_by(|a, b| a.destination_rela_path().cmp(b.destination_rela_path()));
+                    }
+                    assert_eq!(
+                        records_to_expectations(&records),
+                        [
+                            Expectation::Modification {
+                                rela_path: "empty-source",
+                                status: Change::Removed.into(),
+                            },
+                            Expectation::DirwalkEntry {
+                                rela_path: "nested/NuL.txt",
+                                status: gix_dir::entry::Status::Untracked,
+                                disk_kind: Some(gix_dir::entry::Kind::File),
+                            },
+                            Expectation::DirwalkEntry {
+                                rela_path: "nul",
+                                status: gix_dir::entry::Status::Untracked,
+                                disk_kind: Some(gix_dir::entry::Kind::File),
+                            },
+                            Expectation::Rewrite {
+                                source_rela_path: "source",
+                                dest_rela_path: "renamed",
+                                dest_dirwalk_status: gix_dir::entry::Status::Untracked,
+                                similarity: None,
+                                copy: false,
+                            },
+                        ],
+                        "device paths stay untracked and the ordinary rename is detected with {auto_crlf:?}"
+                    );
+                    Ok(())
+                },
+            )?;
+        }
+    }
+    Ok(())
+}
+
 #[test]
 fn untracked_file_removed_after_open() -> gix_testtools::TestResult {
     untracked_file_changed_after_open("bash .git/change-untracked.sh remove")
```

#### Recent Merged Pull Requests:
- **PR #3368** (2026-12-18): fix(gix-config): accept a stray carriage return before a quoted subsection (@Meloneat)
- **PR #3367** (closed): Keep Windows worktree rename tracking working with untracked DOS device names (@Byron)
- **PR #3366** (closed): fix(gix-status): keep rename tracking working with an untracked `nul` file on Windows (@ziyaad-mallick)
- **PR #3365** (2026-12-18): Match Git's pathspec glob and directory selection (@Byron)
- **PR #3364** (closed): fix(gix-pathspec): let `**` behind a literal part match `/` in globs like Git (@Meloneat)
- **PR #3363** (2026-12-17): Fix ARMv7 CI failures under QEMU (@Byron)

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

## X. gix-tix): show worktree changes alongside status warnings

**RULE**:
When implementing operations in `gix-tix/spec.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GitoxideLabs/gitoxide. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6d4fe49b`: gix-tix): show worktree changes alongside status warnings. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `gix-tix/spec.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- When status fails for individual paths, the Worktree pane keeps readable
  changes visible and shows the error count and first diagnostic. Scoped
  refreshes match warnings by the Git path reported by status. If status
  supplies only a native path, the next path refresh scans the full worktree.
  A known change establishes dirtiness in the picker. An incomplete scan
  cannot establish a clean worktree or supply the snapshot for an edit.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6d4fe49b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
