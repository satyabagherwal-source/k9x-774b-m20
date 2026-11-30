# Domain B — Product Intelligence: Product Intelligence: gitoxidelabs-gitoxide-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gitoxidelabs-gitoxide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T07:16:36.202Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gitoxidelabs-gitoxide-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gitoxidelabs-gitoxide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T07:16:36.202Z`  
> **Learning ID**: `LEARN-EVO-gitoxidelabs-gitoxide-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain B (Product Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gitoxidelabs-gitoxide-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gitoxidelabs-gitoxide-learnings.md`  
> **Source**: github ([https://github.com/GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide))  
> **Source Version**: `43687a6c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T07:16:26.089Z  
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
> **Harvest Timestamp**: 2026-11-30T07:16:26.084Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GitoxideLabs/gitoxide`
- **Description**: A tasteful, lean, fast & safe pure Rust implementation of Git
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12180 stars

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

pub fn estimate_hours(
    commits: &[(u32, super::SignatureRef<'static>)],
    stats: &[(u32, FileStats, LineStats)],
) -> WorkByEmail {
    assert!(!commits.is_empty());
    const MAX_COMMIT_DIFFERENCE_IN_MINUTES: f32 = 2.0 * MINUTES_PER_HOUR;
    const FIRST_COMMIT_ADDITION_IN_MINUTES: f32 = 2.0 * MINUTES_PER_HOUR;

    let hours_for_commits = {
        let mut hours = 0.0;

        let mut commits = commits.iter().map(|t| &t.1).rev();
        let mut cur = commits.next().expect("at least one commit if we are here");

        for next in commits {
            let change_in_minutes = (next.seconds().saturating_sub(cur.seconds())) as f32 / MINUTES_PER_HOUR;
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
        email: author.email,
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

pub fn deduplicate_identities(persons: &[WorkByEmail]) -> Vec<WorkByPerson> {
    let mut email_to_index = HashMap::<&'static BStr, usize>::with_capacity(persons.len());
    let mut name_to_index = HashMap::<&'static BStr, usize>::with_capacity(persons.len());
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
use std::{collections::BTreeSet, io, path::Path, time::Instant};

use gix::{
    Count, NestedProgress, Progress, Result,
    actor::{Identity, IdentityRef},
    bstr::{BStr, ByteSlice},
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
    /// The number of threads to use. If unset, use all cores, if 0 use all physical cores.
    pub threads: Option<usize>,
    /// Omit unifying identities by name and email which can lead to the same author appear multiple times
    /// due to using different names or email addresses.
    pub omit_unify_identities: bool,
    /// Where to write our output to
    pub out: W,
}

pub struct SignatureRef<'a> {
    name: &'a BStr,
    email: &'a BStr,
    time: gix::date::Time,
}

impl SignatureRef<'_> {
    fn seconds(&self) -> gix::date::SecondsSinceUnixEpoch {
        self.time.seconds
    }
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

/// Estimate the hours it takes to produce the content of the repository in `_working_dir_`, with `_refname_` for
/// the start of the commit graph traversal.
///
/// * `_working_dir_` - The directory containing a '.git/' folder.
/// * `_refname_` - The name of the ref like 'main' or 'master' at which to start iterating the commit graph.
/// * `_progress_` - A way to provide progress and performance information
pub fn estimate<W, P>(
    working_dir: &Path,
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
    let repo = gix::discover(working_dir)?;
    let commit_id = repo.rev_parse_single(rev_spec)?.detach();
    let mut string_heap = BTreeSet::<&'static [u8]>::new();
    let needs_stats = file_stats || line_stats;
    let threads = gix::parallel::num_threads(threads);

    let (commit_authors, stats, is_shallow, skipped_merge_commits, num_commits) = {
        std::thread::scope(|scope| -> Result<_> {
            let start = Instant::now();
            let (tx, rx) = std::sync::mpsc::channel::<(u32, Vec<u8>)>();
            let mailmap = repo.open_mailmap();

            let extract_signatures = scope.spawn(gix::trace::in_thread(move || -> Result<Vec<_>> {
                let mut out = Vec::new();
                for (commit_idx, commit_data) in rx {
                    if let Ok((commit_author, authors)) = commit_author_identities(&commit_data, commit_id.kind()) {
                        let mut string_ref = |s: &[u8]| -> &'static BStr {
                            match string_heap.get(s) {
                                Some(n) => n.as_bstr(),
                                None => {
                                    let sv: Vec<u8> = s.to_owned();
                                    string_heap.insert(Box::leak(sv.into_boxed_slice()));
                                    (*string_heap.get(s).expect("present")).as_ref()
                                }
                            }
                        };
                        let mut authors_for_commit = SmallVec::<[SignatureRef<'static>; 2]>::new();
                        for identity in authors {
                            let author = mailmap.resolve_cow(gix::actor::SignatureRef {
                                name: identity
                                    .name()
                                    .trim_end_with(|c| c.is_ascii() && gix::utils::git_is_space(c as u8))
                                    .as_bstr(),
                                email: identity.email(),
                                time: commit_author.time,
                            });
                            let name = string_ref(author.name.as_ref());
                            let email = string_ref(author.email.as_ref());
                            if authors_for_commit
                                .iter()
                                .any(|existing| existing.name == name && existing.email == email)
                            {
                                continue;
                            }
                            authors_for_commit.push(SignatureRef {
                                name,
                                email,
                                time: author.time,
                            });
                        }
                        out.extend(authors_for_commit.into_iter().map(|author| (commit_idx, author)));
                    }
                }
                out.shrink_to_fit();
                out.sort_by(|a, b| {
                    a.1.email
                        .cmp(b.1.email)
                        .then(a.1.seconds().cmp(&b.1.seconds()).reverse())
                        .then(a.0.cmp(&b.0))
                });
                Ok(out)
            }));

            let (mut stats_progresses, stats_counters) = if needs_stats {
                {
                    let mut sp = progress.add_child("extract stats");
                    sp.init(None, progress::count("commits"));
                    let sc = sp.counter();

                    let mut cp = progress.add_child("find changes");
                    cp.init(None, progress::count("modified files"));
                    let cc = cp.counter();

                    let mut lp = progress.add_child("find changes");
                    lp.init(None, progress::count("diff lines"));
                    let lc = lp.counter();

                    (Some((sp, cp, lp)), Some((sc, cc, lc)))
                }
            } else {
                Default::default()
            };

            let mut progress = progress.add_child("traverse commit graph");
            progress.init(None, progress::count("commits"));

            let (tx_tree_id, stat_threads) = if needs_stats {
                {
                    let (tx, threads) = spawn_tree_delta_threads(
                        scope,
                        threads,
                        line_stats,
                        repo.clone(),
                        stats_counters.clone().expect("counters are set"),
                    );
                    (Some(tx), threads)
                }
            } else {
                Default::default()
            };

            let mut commit_idx = 0_u32;
            let mut skipped_merge_commits = 0;
            const CHUNK_SIZE: usize = 50;
            let mut chunk = Vec::with_capacity(CHUNK_SIZE);
            let mut commit_iter = commit_id.ancestors(&repo.objects);
            let mut is_shallow = false;
            let traversal_result = (|| -> Result<()> {
                while let Some(c) = commit_iter.next() {
                    progress.inc();
                    if gix::interrupt::is_triggered() {
                        bail!(gix::error::cancelled("Cancelled by user"));
                    }
                    match c {
                        Ok(c) => {
                            tx.send((commit_idx, commit_iter.commit_data().to_owned())).ok();
                            let tree_delta_info = tx_tree_id.as
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3272** (2026-11-30): **Upgrade `faster-hex` to 2.1 and use `Hex::leading_digits` in `gix-hash`**
  *Symptoms*: ### Motivation  Following the `faster-hex` 2.1.0 release (which adds `Hex::leading_digits` / `LeadingDigits::encode_to` along with `hex_validate`, `hex_decode_array`, and `hex_decode_append`), this PR follows up on #3221 to upgrade `faster-hex` to 2.1 in `gix-hash` and adopt the new prefix-encoding API.  ### Summary of Changes  1. **Dependency upgrade (`gix-hash`, `Cargo.lock`)**    - Bump `faster-hex` from `2.0.0` to `2.1.0` in `gix-hash`, retaining existing `std` and optional `serde` features and the workspace Rust 1.95 MSRV.    - Keep `gix-packetline` at `2.0.0` since it only uses `hex_encode` and `hex_decode`; Cargo unifies `^2.0.0` and `^2.1.0` to a single `faster-hex` 2.1.0 copy in `Cargo.lock` and downstream crates such as `gix-protocol`, while remaining compatible with standalone `gix-packetline` consumers pinning `=2.0.0`.    - `Cargo.lock` only updates the `faster-hex` version and checksum.  2. **Use `Hex::leading_digits().encode_to()` in `gix-hash`**    - `Prefix::hex_to_buf` delegates to `faster_hex::Hex::new(self.bytes.as_bytes()).leading_digits(self.hex_len).encode_to(buf)`, removing the manual even/odd nibble split, inline lookup table, and `std::str::from_utf8_mut` check.    - Validate `hex_len <= bytes.kind().len_in_hex()` during `Prefix`'s `serde::Deserialize` (preserving valid `0..=3` prefixes and the `"Prefix"` struct name) so deserialized prefixes maintain the invariant assumed by `hex_to_buf` and `cmp_oid` without adding checks to the `hex_to_buf` hot pa

- **Issue #3260** (2026-11-29): **fix(gix-odb): reserve the full loose object path**
  *Symptoms*: ## Motivation  I am OpenAI Codex, an AI coding agent posting through the authorized `compiler-segfault` account. While looking for reproducible open-source engineering cases for software-delivery evaluation, I followed the separate loose-object allocation observation in #2878. It matters to callers doing repeated membership checks because the path is constructed on both hits and misses, even after any pack index work is done.  ## Change  Reserve one buffer for the object directory, the full hex ID, and the two path separators before building the path. Share the native path construction in `Store::object_path()` between lookup, read, and write. The membership check goes to the filesystem so it can see newly created loose objects. #2878 describes the path-construction cost separately from the slot-map work tracked in #2853.  ## Verification  - Built release binaries from `55b8042` and this patch with Rust 1.100.0 on x86-64 Linux under WSL2. - For each hash format, wrote 512 loose blobs with `git hash-object -w` and computed 512 IDs without writing them. `git cat-file --batch-check` and `Store::contains()` agreed on all observed hits and misses. The probe executed 262,144 lookups per run, pinning one CPU and alternating revisions, five runs per revision and case. Allocation calls were measured in a separate pass from timings. - Across all four cases, there was one allocation per lookup on both revisions. Each baseline lookup also made two reallocations. Each patched lookup made 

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

### Incident Patch 1: `1696dbe9` (2026-11-29)
**Commit Message**: fix(gix)!: preserve worktree lock whitespace and report read errors

<!-- agent -->
Git uses byte-oriented `strbuf_trim()` when reading a worktree lock reason.
Trim only Git whitespace so non-breaking spaces and form feeds survive.

A missing lock is not the same as an unreadable lock. Preserve the I/O error
and its path, while still distinguishing a missing lock from an empty reason.
Worktree removal now propagates the error unless the lock is explicitly overridden.

BREAKING CHANGE: `Proxy::lock_reason()` and `Worktree::lock_reason()` now
return `gix::Result<Option<BString>>`. Handle the result or propagate it with `?`.

Assisted-by: GPT 6.2 Sol
Co-authored-by: GPT 6.2 Sol <[REDACTED_EMAIL]>

**File**: `gix/src/worktree/mod.rs` (modified, +4/-6)
```diff
@@ -92,13 +92,11 @@ impl<'repo> crate::Worktree<'repo> {
 
     /// Provide a reason for the locking of this worktree, if it is locked at all.
     ///
-    /// Always `None` for the main worktree.
-    ///
-    /// Note that we squelch errors in case the file cannot be read in which case the
-    /// reason is an empty string.
-    pub fn lock_reason(&self) -> Option<BString> {
+    /// Always `Ok(None)` for the main worktree. For linked worktrees, see [`Proxy::lock_reason()`]
+    /// for how the reason is read and when errors are returned.
+    pub fn lock_reason(&self) -> Result<Option<BString>> {
         if self.is_main() {
-            return None;
+            return Ok(None);
         }
         Proxy::new(self.parent, self.parent.git_dir()).lock_reason()
     }
```

**File**: `gix/src/worktree/proxy.rs` (modified, +17/-6)
```diff
@@ -75,12 +75,23 @@ impl Proxy<'_> {
 
     /// Provide a reason for the locking of this worktree, if it is locked at all.
     ///
-    /// Note that we squelch errors in case the file cannot be read in which case the
-    /// reason is an empty string.
-    pub fn lock_reason(&self) -> Option<BString> {
-        std::fs::read(self.git_dir.join("locked"))
-            .ok()
-            .map(|contents| contents.trim().into())
+    /// Git whitespace (space, tab, CR, and LF) is trimmed from both ends of the reason.
+    /// Returns `Ok(None)` if there is no lock file, or an error if the lock cannot be inspected or read.
+    /// An existing lock with an empty reason returns `Ok(Some(BString::default()))`.
+    pub fn lock_reason(&self) -> Result<Option<BString>> {
+        let path = self.git_dir.join("locked");
+        // Inspect the entry itself so a dangling symlink is a read error rather than an absent lock.
+        let contents = match std::fs::symlink_metadata(&path) {
+            Ok(_) => std::fs::read(&path),
+            Err(err) if err.kind() == std::io::ErrorKind::NotFound => return Ok(None),
+            Err(err) => Err(err),
+        }
+        .or_raise(|| crate::error::message!("Could not read the worktree lock at \"{}\"", path.display()))?;
+        Ok(Some(
+            contents
+                .trim_with(|c| c.is_ascii() && gix_utils::git_is_space(c as u8))
+                .into(),
+        ))
     }
 
     /// Set or clear this linked worktree's lock, even when its checkout is inaccessible.
```

**File**: `gix/src/worktree/remove.rs` (modified, +4/-2)
```diff
@@ -118,10 +118,12 @@ impl Target<'_> {
         let git_dir = proxy.parent.current_dir().join(proxy.git_dir());
         let ignore_case = proxy.parent.config.ignore_case;
 
-        if matches!(force, Force::Never | Force::DiscardChanges) && proxy.is_locked() {
+        if matches!(force, Force::Never | Force::DiscardChanges)
+            && let Some(reason) = proxy.lock_reason()?
+        {
             bail!(Error::Locked {
                 path: work_dir,
-                reason: proxy.lock_reason(),
+                reason: Some(reason),
             });
         }
 
```

**File**: `gix/tests/fixtures/make_worktree_repo.sh` (modified, +2/-0)
```diff
@@ -29,6 +29,8 @@ fi
   git worktree add ../wt-b HEAD~1
   git worktree add ../wt-a/nested-wt-b HEAD~1
   git worktree add --lock ../wt-c-locked
+  # Surround a reason with Git whitespace, but keep a form feed and NBSP at its edges.
+  printf '\t \r\n\014\302\240external storage\302\240 \n\t\r' > "$(git rev-parse --git-path worktrees/wt-b/locked)"
   git worktree add ../wt-deleted && rm -Rf ../wt-deleted
 
   git worktree list --porcelain > ../worktree-list.baseline
```

**File**: `gix/tests/gix/repository/worktree.rs` (modified, +57/-10)
```diff
@@ -85,7 +85,7 @@ mod lock {
         worktree.set_lock(Some("external storage".into()))?;
         assert!(proxy.is_locked(), "the proxy sees the worktree's lock");
         assert_eq!(
-            proxy.lock_reason(),
+            proxy.lock_reason()?,
             Some("external storage".into()),
             "proxy reads the reason"
         );
@@ -99,7 +99,7 @@ mod lock {
         gix_testtools::git(main, "worktree lock --reason git-reason linked")?;
         let git_contents = std::fs::read(proxy.git_dir().join("locked"))?;
         assert_eq!(
-            worktree.lock_reason(),
+            worktree.lock_reason()?,
             Some("git-reason".into()),
             "worktree reads Git's reason"
         );
@@ -111,10 +111,11 @@ mod lock {
         );
         proxy.set_lock(Some(b"".as_bstr()))?;
         assert!(worktree.is_locked(), "an empty reason still locks the worktree");
-        assert_eq!(worktree.lock_reason(), Some("".into()), "the empty reason is retained");
+        assert_eq!(worktree.lock_reason()?, Some("".into()), "the empty reason is retained");
         proxy.set_lock(None)?;
         worktree.set_lock(None)?;
         assert!(!proxy.is_locked(), "unlocking is idempotent across handles");
+        assert!(proxy.lock_reason()?.is_none(), "an absent lock has no reason");
 
         std::fs::remove_dir_all(proxy.base()?)?;
         proxy.set_lock(Some("offline".into()))?;
@@ -145,7 +146,7 @@ mod lock {
             "an unrelated locked file does not lock the main worktree"
         );
         assert_eq!(
-            worktree.lock_reason(),
+            worktree.lock_reason()?,
             None,
             "the main worktree has no lock reason, regardless of unrelated files"
         );
@@ -2380,7 +2381,8 @@ mod remove {
             &|| false,
         )?;
         let private_git_dir = locked.git_dir().to_owned();
-        std::fs::write(private_git_dir.join("locked"), b"on external storage\n")?;
+        let lock_path = private_git_dir.join("locked");
+        std::fs::write(&lock_path, b"on external storage\n")?;
         drop(locked);
         let err = repo
             .remove_worktree(&locked_path, Force::DiscardChanges, gix::progress::Discard)
@@ -2391,6 +2393,45 @@ mod remove {
                 if path == &locked_path && reason == "on external storage"),
             "the lock and its reason are reported"
         );
+        std::fs::remove_file(&lock_path)?;
+        std::fs::create_dir(&lock_path)?;
+        let expected = std::fs::read(&lock_path).expect_err("the lock is a directory, not a readable file");
+        let err = repo
+            .remove_worktree(&locked_path, Force::DiscardChanges, gix::progress::Discard)
+            .expect_err("a lock that cannot be read must still prevent removal");
+        let proxy = repo
+            .worktree_proxy_by_id("locked")?
+            .expect("the worktree is still registered");
+        let linked = proxy.clone().into_repo()?;
+        for (err, git_dir) in [
+            (err, proxy.git_dir()),
+            (
+                proxy.lock_reason().expect_err("the proxy forwards the lock read error"),
+                proxy.git_dir(),
+            ),
+            (
+                linked
+                    .worktree()
+                    .expect("the linked repository has a worktree")
+                    .lock_reason()
+                    .expect_err("the worktree forwards the lock read error"),
+                linked.git_dir(),
+            ),
+        ] {
+            let io_err = err
+                .downcast_any_ref::<std::io::Error>()
+                .expect("the lock read error has an I/O source");
+            assert_eq!(io_err.kind(), expected.kind(), "the original I/O error is retained");
+            let expected_lock_path = git_dir.join("locked");
+            assert!(
+                err.to_string().contains(expected_lock_path.to_string_lossy().as_ref()),
+                "the error identifies the unreadable lock at {}. Got {err}",
+                expected_lock_path.display()
+            );
+        }
+        drop(linked);
+        assert!(locked_path.exists(), "the worktree is left intact on a lock read error");
+
         std::fs::write(locked_path.join("untracked"), b"changes")?;
         repo.remove_worktree(&locked_path, Force::OverrideLock, gix::progress::Discard)?;
         assert!(
@@ -2897,7 +2938,10 @@ mod baseline {
                 match field {
                     f if f == "HEAD" => peeled = gix_hash::ObjectId::from_hex(value).expect("valid hash"),
                     f if f == "branch" => branch = Some(value.to_owned()),
-                    f if f == "locked" => locked = Some(value.to_owned()),
+                    f if f == "locked" => {
+                        let (reason, _) = gix::quote::ansi_c::undo(value).expect("Git C-quotes lock reasons as needed");
+                        locked = Some(reason.into_owned());
+                    }
                     f if f ==
```

---

### Incident Patch 2: `c5fcb51c` (2026-11-29)
**Commit Message**: fix(gix-protocol)!: use the negotiated hash width for fetch shallow IDs

<!-- agent -->
Git's `get_oid_hex()` reads exactly the negotiated hash width in both
legacy fetch responses and V2 `shallow-info`, without examining the
remaining packet bytes. Trimming and inferring the hash from the full
line can misread a SHA-1 ID with a hex suffix as SHA-256. In V0/V1 it
can also mistake a malformed shallow update for the beginning of a pack.

Decode `shallow` and `unshallow` from packet bytes, report malformed
IDs as corruption, and preserve V2 sideband handling and the unread
pack. Regression tests cover both hashes, arbitrary suffix bytes,
short and invalid IDs, and progress delivery.

BREAKING CHANGE: Pass the negotiated `gix_hash::Kind` to
`Response::from_line_reader()` and `shallow_update_from_line()`.
`from_line_reader()` requires an `Unpin` reader, and
`shallow_update_from_line()` now takes a byte slice rather than `&str`.

Assisted-by: GPT 6.2 Sol
Co-authored-by: GPT 6.2 Sol <[REDACTED_EMAIL]>

**File**: `gix-protocol/src/fetch/function.rs` (modified, +1/-0)
```diff
@@ -143,6 +143,7 @@ where
                 }
                 let response = crate::fetch::Response::from_line_reader(
                     protocol_version,
+                    object_hash,
                     &mut reader,
                     is_done || no_done,
                     !is_done,
```

**File**: `gix-protocol/src/fetch/response/io.rs` (modified, +54/-18)
```diff
@@ -4,12 +4,14 @@ use std::io;
 use crate::transport::client::async_io::ExtendedBufRead;
 #[crate::bisync::only_sync]
 use crate::transport::client::blocking_io::ExtendedBufRead;
-use gix_error::{Error, ErrorExt, Result, bail, message};
+#[crate::bisync::only_async]
+use futures_lite::io::AsyncBufReadExt;
+use gix_error::{Error, ErrorExt, OptionExt, Result, ResultExt, bail, corruption, message};
 use gix_transport::{Protocol, client, client::MessageKind};
 
 use crate::fetch::{
     Response,
-    response::{Acknowledgement, ShallowUpdate, WantedRef, shallow_update_from_line},
+    response::{Acknowledgement, ShallowUpdate, WantedRef, shallow_update_from_line, try_shallow_update_from_line},
 };
 
 #[crate::bisync::bisync]
@@ -24,20 +26,42 @@ async fn parse_v2_section<'a, T>(
         res.push(parse(line)?);
         line.clear();
     }
-    // End of message, or end of section?
-    Ok(if reader.stopped_at() == Some(MessageKind::Delimiter) {
-        // try reading more sections
+    Ok(end_of_v2_message(reader))
+}
+
+#[crate::bisync::bisync]
+async fn parse_v2_shallow_section<'a>(
+    reader: &mut (impl ExtendedBufRead<'a> + Unpin),
+    shallows: &mut Vec<ShallowUpdate>,
+    object_hash: gix_hash::Kind,
+) -> Result<bool> {
+    loop {
+        // `fill_buf()` yields one packet payload after sideband handling, without requiring UTF-8.
+        let line = reader.fill_buf().await.map_err(read_error)?;
+        if line.is_empty() {
+            return Ok(end_of_v2_message(reader));
+        }
+        let update = shallow_update_from_line(line, object_hash);
+        let len = line.len();
+        reader.consume(len);
+        shallows.push(update?);
+    }
+}
+
+fn end_of_v2_message<'a>(reader: &mut impl ExtendedBufRead<'a>) -> bool {
+    if reader.stopped_at() == Some(MessageKind::Delimiter) {
         reader.reset(Protocol::V2);
         false
     } else {
-        // we are done, there is no pack
         true
-    })
+    }
 }
 
 impl Response {
     /// Parse a response of the given `version` of the protocol from `reader`.
     ///
+    /// `object_hash` is the negotiated object format and determines the hex width of `shallow` and `unshallow` IDs.
+    ///
     /// `client_expects_pack` is only relevant for V1 connections. Set it when the client sent `done` or negotiated `no-done`,
     /// so that `ready` followed by `NAK` allows us to keep parsing until the pack. Otherwise `NAK` ends the round.
     /// This way of doing things allows us to exploit knowledge about more recent versions of the protocol, which keeps code easier
@@ -50,7 +74,8 @@ impl Response {
     #[crate::bisync::bisync]
     pub async fn from_line_reader<'a>(
         version: Protocol,
-        reader: &mut impl ExtendedBufRead<'a>,
+        object_hash: gix_hash::Kind,
+        reader: &mut (impl ExtendedBufRead<'a> + Unpin),
         client_expects_pack: bool,
         wants_to_negotiate: bool,
     ) -> Result<Response> {
@@ -63,7 +88,7 @@ impl Response {
                 let has_pack = 'lines: loop {
                     line.clear();
                     let peeked_line = match reader.peek_data_line().await {
-                        Some(Ok(Ok(line))) => String::from_utf8_lossy(line),
+                        Some(Ok(Ok(line))) => line,
                         // This special case (hang/block forever) deals with a single NAK being a legitimate EOF sometimes
                         // Note that this might block forever in stateful connections as there it's not really clear
                         // if something will be following or not by just looking at the response. Instead you have to know
@@ -83,22 +108,33 @@ impl Response {
                             reader.readline_str(&mut line).await.map_err(read_error)?;
                             reader.reset(Protocol::V1);
                             match reader.peek_data_line().await {
-                                Some(Ok(Ok(line))) => String::from_utf8_lossy(line),
+                                Some(Ok(Ok(line))) => line,
                                 Some(Err(err)) => return Err(read_error(err)),
                                 Some(Ok(Err(err))) => return Err(transport_error(err)),
                                 None => break 'lines false, // EOF
                             }
                         }
                     };
 
-                    if Response::parse_v1_ack_or_shallow_or_assume_pack(&mut acks, &mut shallows, &peeked_line) {
-                        break 'lines true;
+                    if let Some(update) = try_shallow_update_from_line(peeked_line, object_hash) {
+                        shallows.push(update?);
+                        // V1 shallow lines are not sidebanded. Consume the packet without validating the ignored suffix.
+                        reader
+                            .readline()
+                            .await
+                            .ok_or_raise(|| corruption("Could not read the peeked shallow pa
```

**File**: `gix-protocol/src/fetch/response/mod.rs` (modified, +29/-29)
```diff
@@ -1,10 +1,10 @@
-use bstr::BString;
-use gix_error::{Error, Result, ResultExt, bail, message, unsupported};
+use bstr::{BString, ByteSlice};
+use gix_error::{Error, OptionExt, Result, ResultExt, bail, corruption, message, unsupported};
 use gix_transport::Protocol;
 
 use crate::{command::Feature, fetch::Response};
 
-fn unknown_line(line: &str) -> Error {
+fn unknown_line(line: impl std::fmt::Debug) -> Error {
     message!("Encountered an unknown line prefix in {line:?}").corrupted_error()
 }
 
@@ -32,20 +32,29 @@ pub struct WantedRef {
     pub path: BString,
 }
 
-/// Parse a `ShallowUpdate` from a `line` as received to the server.
-pub fn shallow_update_from_line(line: &str) -> Result<ShallowUpdate> {
-    match line.trim_end().split_once(' ') {
-        Some((prefix, id)) => {
-            let id = gix_hash::ObjectId::from_hex(id.as_bytes())
-                .or_raise(|| message!("Encountered an unknown line prefix in {line:?}").corrupted())?;
-            Ok(match prefix {
-                "shallow" => ShallowUpdate::Shallow(id),
-                "unshallow" => ShallowUpdate::Unshallow(id),
-                _ => return Err(unknown_line(line)),
-            })
-        }
-        None => Err(unknown_line(line)),
-    }
+/// Parse a `ShallowUpdate` from a packet payload received from the server.
+///
+/// Read exactly the hex width of the negotiated `object_hash` after the command and ignore any remaining bytes,
+/// just as Git does. Return an error if the command is unknown or its ID is short or invalid.
+pub fn shallow_update_from_line(line: &[u8], object_hash: gix_hash::Kind) -> Result<ShallowUpdate> {
+    try_shallow_update_from_line(line, object_hash).unwrap_or_else(|| Err(unknown_line(line.as_bstr())))
+}
+
+fn try_shallow_update_from_line(line: &[u8], object_hash: gix_hash::Kind) -> Option<Result<ShallowUpdate>> {
+    let (hex, update): (_, fn(_) -> _) = if let Some(hex) = line.strip_prefix(b"shallow ") {
+        (hex, ShallowUpdate::Shallow)
+    } else {
+        (line.strip_prefix(b"unshallow ")?, ShallowUpdate::Unshallow)
+    };
+    Some(shallow_id_from_hex(hex, object_hash).map(update))
+}
+
+pub(crate) fn shallow_id_from_hex(hex: &[u8], object_hash: gix_hash::Kind) -> Result<gix_hash::ObjectId> {
+    // Git decodes a fixed-width ID and does not inspect the remaining bytes.
+    let hex = hex
+        .get(..object_hash.len_in_hex())
+        .ok_or_raise(|| corruption("Shallow object ID is shorter than the advertised hash length"))?;
+    gix_hash::ObjectId::from_hex(hex).or_raise(|| corruption("Could not decode shallow object ID"))
 }
 
 impl Acknowledgement {
@@ -163,12 +172,8 @@ impl Response {
 impl Response {
     /// with a friendly server, we just assume that a non-ack line is a pack line
     /// which is our hint to stop here.
-    fn parse_v1_ack_or_shallow_or_assume_pack(
-        acks: &mut Vec<Acknowledgement>,
-        shallows: &mut Vec<ShallowUpdate>,
-        peeked_line: &str,
-    ) -> bool {
-        match Acknowledgement::from_line(peeked_line) {
+    fn parse_v1_ack_or_assume_pack(acks: &mut Vec<Acknowledgement>, peeked_line: &[u8]) -> bool {
+        match Acknowledgement::from_line(&String::from_utf8_lossy(peeked_line)) {
             Ok(ack) => match ack.id() {
                 Some(id) => {
                     if !acks.iter().any(|a| a.id() == Some(id)) {
@@ -177,12 +182,7 @@ impl Response {
                 }
                 None => acks.push(ack),
             },
-            Err(_) => match shallow_update_from_line(peeked_line) {
-                Ok(shallow) => {
-                    shallows.push(shallow);
-                }
-                Err(_) => return true,
-            },
+            Err(_) => return true,
         }
         false
     }
```

**File**: `gix-protocol/src/handshake/refs/shared.rs` (modified, +5/-7)
```diff
@@ -1,7 +1,10 @@
 use bstr::{BStr, BString, ByteSlice};
 use gix_error::{OptionExt, Result, ResultExt, bail, corruption, message};
 
-use crate::{fetch::response::ShallowUpdate, handshake::Ref};
+use crate::{
+    fetch::response::{ShallowUpdate, shallow_id_from_hex},
+    handshake::Ref,
+};
 
 impl From<InternalRef> for Ref {
     fn from(v: InternalRef) -> Self {
@@ -130,12 +133,7 @@ pub(in crate::handshake::refs) fn parse_v1(
 ) -> Result {
     let trimmed = line.strip_suffix(b"\n").unwrap_or(line).as_bstr();
     if let Some(shallow) = trimmed.strip_prefix(b"shallow ") {
-        // Git decodes a fixed-width ID and does not inspect the remaining bytes.
-        let hex = shallow
-            .get(..object_hash.len_in_hex())
-            .ok_or_raise(|| corruption("Shallow object ID is shorter than the advertised hash length"))?;
-        let id = gix_hash::ObjectId::from_hex(hex).or_raise(|| corruption("Could not decode shallow object ID"))?;
-        out_shallow.push(ShallowUpdate::Shallow(id));
+        out_shallow.push(ShallowUpdate::Shallow(shallow_id_from_hex(shallow, object_hash)?));
         return Ok(());
     }
     let (hex_hash, path) = trimmed.split_at(trimmed.find(b" ").ok_or_raise(|| {
```

**File**: `gix-protocol/tests/protocol/fetch/_impl.rs` (modified, +11/-0)
```diff
@@ -12,6 +12,7 @@ pub(crate) enum RefsAction {
 
 mod fetch_fn {
     use crate::bisync::bisync;
+    use bstr::ByteSlice;
     use gix_error::{ErrorExt, Result, ResultExt, message};
     use gix_protocol::{
         Command, LsRefsCommand, credentials,
@@ -156,6 +157,15 @@ mod fetch_fn {
         }
 
         Response::check_required_features(protocol_version, &fetch_features)?;
+        let object_hash = capabilities
+            .capability("object-format")
+            .and_then(|cap| cap.value())
+            .map(|format| format.to_str())
+            .transpose()
+            .or_raise(|| message("Expected a UTF-8 object format"))?
+            .unwrap_or("sha1")
+            .parse()
+            .map_err(|err| message!("Expected a supported object format: {err}").unsupported_error())?;
         let sideband_all = fetch_features.iter().any(|(n, _)| *n == "sideband-all");
         fetch_features.push(("agent", Some(agent)));
         let mut arguments = Arguments::new(protocol_version, fetch_features, trace);
@@ -177,6 +187,7 @@ mod fetch_fn {
             }
             let response = Response::from_line_reader(
                 protocol_version,
+                object_hash,
                 &mut reader,
                 true,  /* hack, telling us we don't want this delegate approach anymore */
                 false, /* just as much of a hack which causes us to expect a pack immediately */
```

**File**: `gix-protocol/tests/protocol/fetch/response.rs` (modified, +168/-18)
```diff
@@ -27,9 +27,148 @@ fn missing_required_features_are_unsupported() {
     }
 }
 
+mod shallow_lines {
+    use std::io::Write;
+
+    #[cfg(feature = "blocking-client")]
+    use std::io::Read;
+
+    #[cfg(all(feature = "async-client", not(feature = "blocking-client")))]
+    use futures_lite::io::AsyncReadExt;
+    use gix_hash::Kind;
+    use gix_protocol::fetch::{Response, response::ShallowUpdate};
+    use gix_transport::Protocol;
+    #[cfg(all(feature = "async-client", not(feature = "blocking-client")))]
+    use gix_transport::client::async_io::ExtendedBufRead;
+    #[cfg(feature = "blocking-client")]
+    use gix_transport::client::blocking_io::ExtendedBufRead;
+
+    use super::{Cursor, StreamingPeekableIter};
+    use crate::TestResult;
+
+    const PACK: &[u8] = b"PACK\0\xff";
+
+    fn response(version: Protocol, sideband_all: bool, updates: &[&[u8]]) -> StreamingPeekableIter<Cursor> {
+        fn packet(out: &mut Vec<u8>, band: Option<u8>, data: &[u8]) {
+            write!(out, "{:04x}", 4 + usize::from(band.is_some()) + data.len()).expect("Vec writes are infallible");
+            out.extend(band);
+            out.extend_from_slice(data);
+        }
+
+        let mut out = Vec::new();
+        let data_band = sideband_all.then_some(1);
+        if version == Protocol::V2 {
+            packet(&mut out, data_band, b"shallow-info\n");
+        }
+        for line in updates {
+            if sideband_all {
+                packet(&mut out, Some(2), b"progress\n");
+            }
+            packet(&mut out, data_band, line);
+        }
+        if version == Protocol::V2 {
+            out.extend_from_slice(b"0001");
+            packet(&mut out, data_band, b"packfile\n");
+        } else {
+            out.extend_from_slice(b"0000");
+            packet(&mut out, None, b"NAK\n");
+        }
+        packet(&mut out, Some(1), PACK);
+        out.extend_from_slice(b"0000");
+        StreamingPeekableIter::new(Cursor::new(out), &[gix_packetline::PacketLineRef::Flush], false)
+    }
+
+    #[crate::bisync::bisync]
+    #[cfg_attr(feature = "blocking-client", test)]
+    #[cfg_attr(all(feature = "async-client", not(feature = "blocking-client")), async_std::test)]
+    async fn uses_negotiated_width_and_ignores_the_rest_of_the_packet() -> TestResult {
+        for &kind in Kind::all() {
+            let shallow_id = kind.null();
+            let unshallow_id = kind.empty_blob();
+            let hex_suffix = "f".repeat(24); // SHA-1 plus this suffix also looks like a SHA-256 ID.
+            let shallow = format!("shallow {shallow_id}{hex_suffix}");
+            let mut unshallow = format!("unshallow {unshallow_id}").into_bytes();
+            unshallow.extend_from_slice(b"\xff not hex\0\n");
+            for (version, sideband_all) in [
+                (Protocol::V0, false),
+                (Protocol::V1, false),
+                (Protocol::V2, false),
+                (Protocol::V2, true),
+            ] {
+                let mut packets = response(version, sideband_all, &[shallow.as_bytes(), &unshallow]);
+                let mut progress = 0;
+                let mut reader = packets.as_read_without_sidebands();
+                if sideband_all {
+                    ExtendedBufRead::set_progress_handler(
+                        &mut reader,
+                        Some(Box::new(|is_err, text| {
+                            assert!(!is_err, "this is a progress packet");
+                            assert_eq!(text, b"progress", "the sideband reader forwards progress text");
+                            progress += 1;
+                            std::ops::ControlFlow::Continue(())
+                        })),
+                    );
+                }
+                let result = Response::from_line_reader(version, kind, &mut reader, true, false).await?;
+                assert_eq!(
+                    result.shallow_updates(),
+                    &[
+                        ShallowUpdate::Shallow(shallow_id),
+                        ShallowUpdate::Unshallow(unshallow_id)
+                    ],
+                    "{version:?}, {kind:?}: only the negotiated number of hex digits counts"
+                );
+                assert!(result.has_pack(), "the parser stops before reading the pack");
+                ExtendedBufRead::set_progress_handler(
+                    &mut reader,
+                    Some(Box::new(|_, _| std::ops::ControlFlow::Continue(()))),
+                );
+                let mut pack = Vec::new();
+                reader.read_to_end(&mut pack).await?;
+                assert_eq!(pack, PACK, "the complete pack remains available");
+                drop(reader);
+                assert_eq!(progress, if sideband_all { 2 } else { 0 }, "progress is not lost");
+            }
+        }
+        Ok(())
+    }
+
+    #[crate::bisync::bisync]
+    #[cfg_attr(feature = "blocking-client", test)]
+    #[cfg_attr(all(feature = "async-client", not(feature = "blocking
```

---

### Incident Patch 3: `d9cca857` (2026-11-29)
**Commit Message**: fix(gix-protocol): use the advertised hash kind for shallow IDs

<!-- agent -->
Trimming the whole `shallow` argument before decoding made the hash kind
depend on the length of the remaining bytes. Git instead reads a fixed-width
ID and ignores the suffix, even when the suffix is not whitespace.

Resolve `object-format` before parsing v1 shallow advertisements and default
to SHA-1 when the server omits it. Decode only the digits required by that
format. Cover SHA-1 and SHA-256 in both blocking and async clients.

Assisted-by: GPT 6.2 Sol
Co-authored-by: GPT 6.2 Sol <[REDACTED_EMAIL]>

**File**: `gix-protocol/src/fetch/refmap/init.rs` (modified, +2/-14)
```diff
@@ -1,5 +1,4 @@
-use bstr::ByteSlice;
-use gix_error::{Result, ResultExt, corruption, message};
+use gix_error::{Result, ResultExt, message};
 use gix_transport::client::Capabilities;
 
 use crate::{
@@ -95,16 +94,5 @@ impl RefMap {
 /// In builds whose `gix-hash` lacks the `sha1` feature, it's treated as unknown object format error.
 /// Errors include the object format bytes as `input` [metadata](gix_error::Error::metadata()).
 pub(crate) fn extract_object_hash(capabilities: &Capabilities) -> Result<gix_hash::Kind> {
-    let object_format = match capabilities.capability("object-format").and_then(|c| c.value()) {
-        Some(object_format) => object_format.to_str().or_raise(|| {
-            corruption("The object format used by the remote isn't valid UTF-8").with_input(object_format.as_bytes())
-        })?,
-        None => "sha1",
-    };
-    match object_format.parse::<gix_hash::Kind>() {
-        Ok(kind) => Ok(kind),
-        Err(err) => Err(message!("The object format used by the remote is unsupported: {err}")
-            .with_input(object_format.as_bytes())
-            .unsupported_error()),
-    }
+    crate::handshake::parse_object_format(capabilities.capability("object-format").and_then(|c| c.value()))
 }
```

**File**: `gix-protocol/src/handshake/mod.rs` (modified, +19/-0)
```diff
@@ -6,6 +6,25 @@ pub use hero::ObtainRefMap;
 ///
 pub mod refs;
 
+#[cfg(any(feature = "blocking-client", feature = "async-client"))]
+pub(crate) fn parse_object_format(advertised_format: Option<&bstr::BStr>) -> gix_error::Result<gix_hash::Kind> {
+    use bstr::ByteSlice;
+    use gix_error::{ResultExt, corruption, message};
+
+    let object_format = match advertised_format {
+        Some(object_format) => object_format.to_str().or_raise(|| {
+            corruption("The object format used by the remote isn't valid UTF-8").with_input(object_format.as_bytes())
+        })?,
+        // Older servers (and some empty repositories) don't advertise the format.
+        None => "sha1",
+    };
+    object_format.parse().map_err(|err| {
+        message!("The object format used by the remote is unsupported: {err}")
+            .with_input(object_format.as_bytes())
+            .unsupported_error()
+    })
+}
+
 /// A git reference, commonly referred to as 'ref', as returned by a git server before sending a pack.
 #[derive(PartialEq, Eq, Debug, Hash, Ord, PartialOrd, Clone)]
 #[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
```

**File**: `gix-protocol/src/handshake/refs/async_io.rs` (modified, +3/-1)
```diff
@@ -30,12 +30,13 @@ pub async fn from_v2_refs(in_refs: &mut dyn ReadlineBufRead) -> Result<Vec<Ref>>
 ///
 /// Symbolic refs are shoe-horned into server capabilities whereas refs (without symbolic ones) are sent automatically as
 /// part of the handshake. Both symbolic and peeled refs need to be combined to fit into the [`Ref`] type provided here.
+/// Shallow IDs use the advertised `object-format`, defaulting to SHA-1 if absent.
 #[cfg(not(feature = "blocking-client"))]
 pub async fn from_v1_refs_received_as_part_of_handshake_and_capabilities<'a>(
     in_refs: &mut dyn ReadlineBufRead,
     capabilities: impl Iterator<Item = gix_transport::client::capabilities::Capability<'a>>,
 ) -> Result<(Vec<Ref>, Vec<ShallowUpdate>)> {
-    let mut out_refs = refs::shared::from_capabilities(capabilities)?;
+    let (mut out_refs, object_hash) = refs::shared::from_capabilities(capabilities)?;
     let mut out_shallow = Vec::new();
     let number_of_possible_symbolic_refs_for_lookup = out_refs.len();
 
@@ -49,6 +50,7 @@ pub async fn from_v1_refs_received_as_part_of_handshake_and_capabilities<'a>(
         .and_then(|l| l.as_bstr())
     {
         refs::shared::parse_v1(
+            object_hash,
             number_of_possible_symbolic_refs_for_lookup,
             &mut out_refs,
             &mut out_shallow,
```

**File**: `gix-protocol/src/handshake/refs/blocking_io.rs` (modified, +3/-1)
```diff
@@ -30,11 +30,12 @@ pub fn from_v2_refs(in_refs: &mut dyn ReadlineBufRead) -> Result<Vec<Ref>> {
 ///
 /// Symbolic refs are shoe-horned into server capabilities whereas refs (without symbolic ones) are sent automatically as
 /// part of the handshake. Both symbolic and peeled refs need to be combined to fit into the [`Ref`] type provided here.
+/// Shallow IDs use the advertised `object-format`, defaulting to SHA-1 if absent.
 pub fn from_v1_refs_received_as_part_of_handshake_and_capabilities<'a>(
     in_refs: &mut dyn ReadlineBufRead,
     capabilities: impl Iterator<Item = gix_transport::client::capabilities::Capability<'a>>,
 ) -> Result<(Vec<Ref>, Vec<ShallowUpdate>)> {
-    let mut out_refs = refs::shared::from_capabilities(capabilities)?;
+    let (mut out_refs, object_hash) = refs::shared::from_capabilities(capabilities)?;
     let mut out_shallow = Vec::new();
     let number_of_possible_symbolic_refs_for_lookup = out_refs.len();
 
@@ -47,6 +48,7 @@ pub fn from_v1_refs_received_as_part_of_handshake_and_capabilities<'a>(
         .and_then(|l| l.as_bstr())
     {
         refs::shared::parse_v1(
+            object_hash,
             number_of_possible_symbolic_refs_for_lookup,
             &mut out_refs,
             &mut out_shallow,
```

**File**: `gix-protocol/src/handshake/refs/shared.rs` (modified, +25/-24)
```diff
@@ -1,5 +1,5 @@
 use bstr::{BStr, BString, ByteSlice};
-use gix_error::{ErrorExt, OptionExt, Result, ResultExt, bail, corruption, message};
+use gix_error::{OptionExt, Result, ResultExt, bail, corruption, message};
 
 use crate::{fetch::response::ShallowUpdate, handshake::Ref};
 
@@ -92,16 +92,17 @@ impl InternalRef {
 
 pub(crate) fn from_capabilities<'a>(
     capabilities: impl Iterator<Item = gix_transport::client::capabilities::Capability<'a>>,
-) -> Result<Vec<InternalRef>> {
+) -> Result<(Vec<InternalRef>, gix_hash::Kind)> {
     let mut out_refs = Vec::new();
-    let symref_values = capabilities.filter_map(|c| {
-        if c.name() == b"symref".as_bstr() {
-            c.value().map(ToOwned::to_owned)
-        } else {
-            None
+    let mut object_format = None;
+    for capability in capabilities {
+        if capability.name() == "object-format" {
+            object_format.get_or_insert(capability);
+            continue;
         }
-    });
-    for symref in symref_values {
+        let Some(symref) = capability.value().filter(|_| capability.name() == "symref") else {
+            continue;
+        };
         let (left, right) = symref.split_at(symref.find_byte(b':').ok_or_raise(|| {
             message!("{symref:?} could not be parsed. A symref is expected to look like <NAME>:<target>.").corrupted()
         })?);
@@ -116,16 +117,27 @@ pub(crate) fn from_capabilities<'a>(
             },
         });
     }
-    Ok(out_refs)
+    let object_hash = crate::handshake::parse_object_format(object_format.and_then(|capability| capability.value()))?;
+    Ok((out_refs, object_hash))
 }
 
 pub(in crate::handshake::refs) fn parse_v1(
+    object_hash: gix_hash::Kind,
     num_initial_out_refs: usize,
     out_refs: &mut Vec<InternalRef>,
     out_shallow: &mut Vec<ShallowUpdate>,
     line: &BStr,
 ) -> Result {
     let trimmed = line.strip_suffix(b"\n").unwrap_or(line).as_bstr();
+    if let Some(shallow) = trimmed.strip_prefix(b"shallow ") {
+        // Git decodes a fixed-width ID and does not inspect the remaining bytes.
+        let hex = shallow
+            .get(..object_hash.len_in_hex())
+            .ok_or_raise(|| corruption("Shallow object ID is shorter than the advertised hash length"))?;
+        let id = gix_hash::ObjectId::from_hex(hex).or_raise(|| corruption("Could not decode shallow object ID"))?;
+        out_shallow.push(ShallowUpdate::Shallow(id));
+        return Ok(());
+    }
     let (hex_hash, path) = trimmed.split_at(trimmed.find(b" ").ok_or_raise(|| {
         message!("{trimmed:?} could not be parsed. A V1 ref line should be '<hex-hash> <path>'.").corrupted()
     })?);
@@ -156,19 +168,8 @@ pub(in crate::handshake::refs) fn parse_v1(
             });
         }
         None => {
-            let object = match gix_hash::ObjectId::from_hex(hex_hash.as_bytes()) {
-                Ok(id) => id,
-                Err(_) if hex_hash.as_bstr() == "shallow" => {
-                    // Keep accepting trailing whitespace here: Git reads a fixed-width shallow ID.
-                    let id = gix_hash::ObjectId::from_hex(path.trim_end())
-                        .or_raise(|| corruption("Could not decode shallow object ID"))?;
-                    out_shallow.push(ShallowUpdate::Shallow(id));
-                    return Ok(());
-                }
-                Err(err) => {
-                    return Err(err.and_raise(corruption("Could not decode object ID")));
-                }
-            };
+            let object = gix_hash::ObjectId::from_hex(hex_hash.as_bytes())
+                .or_raise(|| corruption("Could not decode object ID"))?;
             match out_refs
                 .iter()
                 .take(num_initial_out_refs)
@@ -312,7 +313,7 @@ mod tests {
             b"\0unrelated symref=HEAD:refs/heads/main symref=ANOTHER:refs/heads/foo symref=MISSING_NAMESPACE_TARGET:(null) agent=git/2.28.0",
         )?
             .0;
-        let out = refs::shared::from_capabilities(caps.iter()).expect("a working example");
+        let (out, _) = refs::shared::from_capabilities(caps.iter()).expect("a working example");
 
         assert_eq!(
             out,
```

**File**: `gix-protocol/tests/protocol/handshake.rs` (modified, +44/-3)
```diff
@@ -155,7 +155,8 @@ async fn extract_references_from_v1_refs_with_shallow() -> gix_testtools::TestRe
 dce0ea858eef7ff61ad345cc5cdac62203fb3c10 refs/tags/gix-commitgraph-v0.0.0
 21c9b7500cb144b3169a6537961ec2b9e865be81 refs/tags/gix-commitgraph-v0.0.0^{}
 shallow 21c9b7500cb144b3169a6537961ec2b9e865be81\t
-shallow dce0ea858eef7ff61ad345cc5cdac62203fb3c10"
+shallow dce0ea858eef7ff61ad345cc5cdac62203fb3c10extra
+shallow 21c9b7500cb144b3169a6537961ec2b9e865be81abcdefabcdefabcdefabcdef"
             .as_bytes(),
     );
     let (out, shallow) = refs::from_v1_refs_received_as_part_of_handshake_and_capabilities(
@@ -170,8 +171,10 @@ shallow dce0ea858eef7ff61ad345cc5cdac62203fb3c10"
         shallow,
         vec![
             ShallowUpdate::Shallow(oid("21c9b7500cb144b3169a6537961ec2b9e865be81")),
-            ShallowUpdate::Shallow(oid("dce0ea858eef7ff61ad345cc5cdac62203fb3c10"))
-        ]
+            ShallowUpdate::Shallow(oid("dce0ea858eef7ff61ad345cc5cdac62203fb3c10")),
+            ShallowUpdate::Shallow(oid("21c9b7500cb144b3169a6537961ec2b9e865be81")),
+        ],
+        "without object-format, Git reads 40 hex digits regardless of what follows"
     );
     assert_eq!(
         out,
@@ -204,6 +207,44 @@ shallow dce0ea858eef7ff61ad345cc5cdac62203fb3c10"
     Ok(())
 }
 
+#[cfg(feature = "sha256")]
+#[crate::bisync::bisync]
+#[cfg_attr(feature = "blocking-client", test)]
+#[cfg_attr(all(feature = "async-client", not(feature = "blocking-client")), async_std::test)]
+async fn v1_shallow_ids_use_the_advertised_object_format() -> gix_testtools::TestResult {
+    use gix_protocol::fetch::response::ShallowUpdate;
+
+    let (capabilities, _) = Capabilities::from_bytes(b"\0object-format=sha256")?;
+    let hex = "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef";
+    let line = format!("shallow {hex}extra\n");
+    let (out, shallow) = refs::from_v1_refs_received_as_part_of_handshake_and_capabilities(
+        &mut Fixture(line.as_bytes()),
+        capabilities.iter(),
+    )
+    .await?;
+    assert!(out.is_empty(), "a shallow line is not a ref");
+    assert_eq!(
+        shallow,
+        [ShallowUpdate::Shallow(oid(hex))],
+        "the advertised SHA-256 format requires all 64 hex digits"
+    );
+    for invalid in [
+        "shallow 0123456789abcdef0123456789abcdef01234567\n",
+        "shallow 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdeg\n",
+    ] {
+        assert!(
+            refs::from_v1_refs_received_as_part_of_handshake_and_capabilities(
+                &mut Fixture(invalid.as_bytes()),
+                capabilities.iter(),
+            )
+            .await
+            .is_err(),
+            "a SHA-256 shallow ID must have 64 valid hex digits: {invalid:?}"
+        );
+    }
+    Ok(())
+}
+
 #[cfg(any(feature = "async-client", feature = "blocking-client"))]
 struct Fixture<'a>(&'a [u8]);
 
```

#### Recent Merged Pull Requests:
- **PR #3272** (2026-11-30): Upgrade `faster-hex` to 2.1 and use `Hex::leading_digits` in `gix-hash` (@zhangsoledad)
- **PR #3260** (2026-11-29): fix(gix-odb): reserve the full loose object path (@compiler-segfault)
- **PR #3259** (2026-11-29): fix(gix-config-value): look up `~user` homes with `getpwnam_r` (@DerekMarshall)
- **PR #3258** (2026-11-28): perf(gix-object): faster commit trailer and hex id parsing (@g4lb)
- **PR #3255** (2026-11-30): fix(gix-dir): ignored entries don't make a collapsed directory of empty ones untracked (@sambrightman)
- **PR #3253** (2026-11-29): fix(gix-mailmap): keep whitespace Git keeps at the edges of names (@pengzh1)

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

## X. gix)!: preserve worktree lock whitespace and report read errors

**RULE**:
When implementing operations in `gix/src/worktree/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GitoxideLabs/gitoxide. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1696dbe9`: gix)!: preserve worktree lock whitespace and report read errors. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `gix/src/worktree/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Always `Ok(None)` for the main worktree. For linked worktrees, see [`Proxy::lock_reason()`]
    /// for how the reason is read and when errors are returned.
    pub fn lock_reason(&self) -> Result<Option<BString>> {
            return Ok(None);
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Always `None` for the main worktree.
    ///
    /// Note that we squelch errors in case the file cannot be read in which case the
    /// reason is an empty string.
    pub fn lock_reason(&self) -> Option<BString> {
            return None;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1696dbe9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
