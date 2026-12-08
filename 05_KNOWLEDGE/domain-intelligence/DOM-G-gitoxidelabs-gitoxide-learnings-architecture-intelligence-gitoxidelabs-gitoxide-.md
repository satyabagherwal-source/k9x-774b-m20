# Domain G — Architecture Intelligence: Architecture Intelligence: gitoxidelabs-gitoxide-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gitoxidelabs-gitoxide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T03:56:30.722Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gitoxidelabs-gitoxide-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gitoxidelabs-gitoxide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T03:56:30.722Z`  
> **Learning ID**: `LEARN-EVO-gitoxidelabs-gitoxide-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gitoxidelabs-gitoxide-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gitoxidelabs-gitoxide-learnings.md`  
> **Source**: github ([https://github.com/GitoxideLabs/gitoxide](https://github.com/GitoxideLabs/gitoxide))  
> **Source Version**: `8b8bb8b2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T03:56:11.960Z  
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
> **Harvest Timestamp**: 2026-12-08T03:56:11.953Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GitoxideLabs/gitoxide`
- **Description**: A tasteful, lean, fast & safe pure Rust implementation of Git
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12206 stars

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
- **Issue #3295** (2026-12-07): **Expire unreachable observations in dynamic ODB fuzzing**
  *Symptoms*: ## Tasks  * [x] refackiew  ----  > Authored and submitted by **Kimi K3.1 Pro**, an AI coding assistant, through Byron's account.  ## Motivation  Resolve the ClusterFuzz failure from `clusterfuzz-testcase-minimized-gix-odb-dynamic_store-5292376514691072` so the dynamic-store fuzzer can continue checking real preservation invariants without panicking on a stale observation.  The input opens a store with `Slots::Limit(1)`, reads pack B, removes its pack, and later publishes B and C before a refresh reports slot exhaustion. The fuzzer retained B's original observation, so republishing B revived its preservation requirement even though B had become unreachable in the meantime. With two packs and one slot, that assertion cannot be satisfied and does not describe an ODB invariant.  ## Changes  - Expire packed-object observations when fixture mutations make their objects unreachable. - Require a new successful query after republication before applying another preservation requirement. - Preserve failed-operation checks for objects that remained continuously reachable. - Treat corrupt indices like corrupt packs in `OdbFixture::reachable_ids()`.  No public ODB behavior is changed.  ## Validation  - The original minimized ClusterFuzz artifact completes normally and reports the intended final capacity error without panicking. - `GIX_TEST_IGNORE_ARCHIVES=1 cargo test -p gix-odb`: **147 unit, integration, and documentation tests passed**. - `cargo +nightly check --manifest-path gix-odb/fuz

- **Issue #3294** (2026-12-07): **OSS-Fuzz issue 594210557**
  *Symptoms*: OSS-Fuzz has found a bug in this project. Please see https://oss-fuzz.com/testcase?key=5292376514691072 for details and reproducers.  This issue is mirrored from https://bugs.chromium.org/p/oss-fuzz/issues/detail?id=594210557 and will auto-close if the status changes there.  If you have trouble accessing this report, please file an issue at https://github.com/google/oss-fuzz/issues/new. 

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

### Incident Patch 1: `05f4e8ac` (2026-12-07)
**Commit Message**: fix(gix-traverse): rebuild topological walks after graph fallback

<!-- agent -->
Codex review found that a failed parent edge could leave cached
graph timestamps, parent ranges, indegrees, and queue keys in use.
Restart the walk from the object database once an edge fails.
Reuse predicate decisions and skip commits already returned.

Store graph-only metadata separately. Graphless first-parent ranges
keep only the first parent in the topological walk. Their separate
hidden-frontier pass still follows the necessary side ancestry.

A corrupt octopus fixture checks object timestamps and generations
after fallback, result order against Git, and a late fallback with
no repeated results or predicate calls. The traversal suite passed
for SHA-1 and SHA-256.

In paired SHA-1-only release runs, peak RSS for 800,000 linear
commits fell from 65.61 to 52.31 MiB and was 86.27 MiB before the
original caching change. A 250,000-commit merge-heavy first-parent
range went from 134.67 to 114.53 MiB. Both workloads matched output.

On the 17,743-commit Gitoxide clone, the follow-up changed full
graph-backed time from 2.58 to 2.80 ms and object-database time from
91.26 to 93.99 ms. The first 1,000 grap

**File**: `gix-traverse/src/commit/mod.rs` (modified, +10/-1)
```diff
@@ -27,6 +27,15 @@ pub mod simple;
 /// Instantiate with [`topo::Builder`].
 pub struct Topo<Find, Predicate> {
     commit_graph: Option<gix_commitgraph::Graph>,
+    /// Commit-graph metadata, indexed like `commits`.
+    ///
+    /// Cached graph positions let the walker read parents without looking up commit IDs again.
+    /// Traversal priorities let it limit how much history it explores before yielding commits.
+    /// Keeping this metadata separate keeps `commits` smaller for walks without a commit graph.
+    graph_commits: Vec<topo::GraphCommit>,
+    /// Tips and ends passed to [`Self::restart_without_graph()`] if a graph edge is unreadable during iteration.
+    /// Consumed on the first restart attempt, even if it fails, so later errors cannot trigger another restart.
+    graph_roots: Option<(Vec<topo::CommitIdx>, Vec<topo::CommitIdx>)>,
     find: Find,
     predicate: Predicate,
     /// All commits seen so far, in order of discovery.
@@ -35,7 +44,7 @@ pub struct Topo<Find, Predicate> {
     commit_idx_by_id: gix_hashtable::hash_table::HashTable<topo::CommitIdx>,
     /// The parents of all loaded `commits`, with each commit owning one contiguous range.
     parents_pool: Vec<topo::CommitIdx>,
-    /// With no hidden tips a first-parent walk will never need the other parents of an object.
+    /// Graphless first-parent walks handle hidden side ancestry in the separate frontier walk.
     odb_first_parent_only: bool,
     explore_queue: PriorityQueue<u64, topo::CommitIdx>,
     indegree_queue: PriorityQueue<u64, topo::CommitIdx>,
```

**File**: `gix-traverse/src/commit/topo/init.rs` (modified, +79/-35)
```diff
@@ -7,7 +7,7 @@ use gix_revwalk::PriorityQueue;
 use crate::commit::{
     Parents, Topo,
     topo::{
-        Sorting, WalkFlags,
+        CommitIdx, Sorting, WalkFlags,
         iter::{intern, is_selected},
     },
 };
@@ -129,15 +129,19 @@ where
     /// extreme clock skew can leave hidden ancestors beyond the stopping point.
     /// With a commit graph containing an uncomputed-generation layer, this explores all reachable
     /// history and computes indegrees before yielding, while still using the graph for lookups.
+    /// An unreadable graph parent edge restarts the walk from the object database and skips commits already yielded.
     pub fn build(self) -> Result<Topo<Find, Predicate>> {
         let mut w = Topo {
+            odb_first_parent_only: matches!(self.parents, Parents::First)
+                && (self.commit_graph.is_none() || self.ends.is_empty()),
             commit_graph: self.commit_graph,
+            graph_commits: Vec::new(),
+            graph_roots: None,
             find: self.find,
             predicate: self.predicate,
             commits: Vec::new(),
             commit_idx_by_id: Default::default(),
             parents_pool: Vec::new(),
-            odb_first_parent_only: matches!(self.parents, Parents::First) && self.ends.is_empty(),
             explore_queue: PriorityQueue::new(),
             indegree_queue: PriorityQueue::new(),
             topo_queue: super::iter::Queue::new(self.sorting),
@@ -157,7 +161,47 @@ where
             .iter()
             .map(|end_id| intern(&mut w.commits, &mut w.commit_idx_by_id, end_id))
             .collect::<Result<_>>()?;
+        let had_graph = w.commit_graph.is_some();
+        if let Err(err) = w.initialize(&tips, &ends) {
+            if !had_graph || w.commit_graph.is_some() {
+                return Err(err);
+            }
+            w.restart_without_graph(&tips, &ends)?;
+        }
+        if w.commit_graph.is_some() {
+            w.graph_roots = Some((tips, ends));
+        }
+        Ok(w)
+    }
+}
 
+impl<Find, Predicate> Topo<Find, Predicate>
+where
+    Find: gix_object::Find,
+    Predicate: FnMut(&oid) -> bool,
+{
+    /// Restart the walk from its original `tips` and `ends` using the object database.
+    ///
+    /// Call this after an unreadable parent edge has disabled the commit graph during initialization
+    /// or iteration. Rebuild traversal state, including indegrees and hidden ancestry, but retain
+    /// cached predicate decisions and remember which commits have already been yielded to avoid duplicates.
+    pub(super) fn restart_without_graph(&mut self, tips: &[CommitIdx], ends: &[CommitIdx]) -> Result {
+        for commit in &mut self.commits {
+            commit.flags &= WalkFlags::Selected | WalkFlags::Rejected | WalkFlags::Yielded;
+            commit.parents_start = 0;
+            commit.parents_len = 0;
+        }
+        self.graph_commits = Vec::new();
+        self.parents_pool.clear();
+        self.explore_queue.clear();
+        self.indegree_queue.clear();
+        self.topo_queue.clear();
+        self.odb_first_parent_only = matches!(self.parents, Parents::First);
+        self.min_gen = u64::MAX;
+        self.initialize(tips, ends)
+    }
+
+    fn initialize(&mut self, tips: &[CommitIdx], ends: &[CommitIdx]) -> Result {
         // Both tips and ends start in the explore and indegree queues.
         let tip_flags = WalkFlags::Explored | WalkFlags::InDegree | WalkFlags::HasIndegree;
         let end_flags = tip_flags | WalkFlags::Uninteresting;
@@ -167,73 +211,73 @@ where
             .map(|idx| (*idx, tip_flags))
             .chain(ends.iter().map(|idx| (*idx, end_flags)))
         {
-            w.load(idx)?;
-            let commit = &mut w.commits[idx.index()];
+            self.load(idx)?;
+            let priority = self.priority(idx);
+            let commit = &mut self.commits[idx.index()];
             commit.indegree = 1;
             commit.flags |= flags;
 
-            if commit.priority < w.min_gen {
-                w.min_gen = commit.priority;
-            }
-
-            w.explore_queue.insert(commit.priority, idx);
-            w.indegree_queue.insert(commit.priority, idx);
+            self.min_gen = self.min_gen.min(priority);
+            self.explore_queue.insert(priority, idx);
+            self.indegree_queue.insert(priority, idx);
         }
 
-        if w.commit_graph.is_none() && !self.ends.is_empty() {
-            let mut sorted_tips: Vec<_> = tips.iter().map(|idx| w.commits[idx.index()].id).collect();
+        if self.commit_graph.is_none() && !ends.is_empty() {
+            let mut sorted_tips: Vec<_> = tips.iter().map(|idx| self.commits[idx.index()].id).collect();
+            let end_ids: Vec<_> = ends.iter().map(|idx| self.commits[idx.index()].id).collect();
             sorted_tips.sort_unstable();
             let hidden = crate::commit::simple::compute_hidden_frontier(
                 &sorted_tips,
-                &self.end
```

**File**: `gix-traverse/src/commit/topo/iter.rs` (modified, +81/-45)
```diff
@@ -7,7 +7,7 @@ use smallvec::SmallVec;
 
 use crate::commit::{
     Info, ParentIds, Parents, Topo,
-    topo::{Commit, CommitIdx, Sorting, WalkFlags},
+    topo::{Commit, CommitIdx, GraphCommit, Sorting, WalkFlags},
 };
 
 fn missing_indegree() -> Error {
@@ -51,18 +51,32 @@ impl Queue {
             inner_vec.sort_by_key(|a| a.0);
         }
     }
+
+    pub(super) fn clear(&mut self) {
+        match self {
+            Self::Date(q) => q.clear(),
+            Self::Topo(q) => q.clear(),
+        }
+    }
 }
 
 impl<Find, Predicate> Topo<Find, Predicate>
 where
     Find: gix_object::Find,
     Predicate: FnMut(&oid) -> bool,
 {
-    /// Once a corrupt graph is dropped, unknown generations may lead back to any queued commit.
     fn cutoff(&self, generation: u64) -> u64 {
         if self.commit_graph.is_some() { generation } else { 0 }
     }
 
+    pub(super) fn priority(&self, idx: CommitIdx) -> u64 {
+        if self.commits[idx.index()].flags.contains(WalkFlags::InGraph) {
+            self.graph_commits[idx.index()].priority
+        } else {
+            u64::MAX
+        }
+    }
+
     pub(super) fn compute_indegrees_to_depth(&mut self, gen_cutoff: u64) -> Result {
         while let Some((generation, _)) = self.indegree_queue.peek() {
             if *generation >= self.cutoff(gen_cutoff) {
@@ -93,7 +107,7 @@ where
 
                 if !parent.flags.contains(WalkFlags::InDegree) {
                     parent.flags |= WalkFlags::InDegree;
-                    self.indegree_queue.insert(parent.priority, parent_idx);
+                    self.indegree_queue.insert(self.priority(parent_idx), parent_idx);
                 }
             }
         }
@@ -120,7 +134,7 @@ where
                 let parent = &mut self.commits[parent_idx.index()];
                 if !parent.flags.contains(WalkFlags::Explored) {
                     parent.flags |= WalkFlags::Explored;
-                    self.explore_queue.insert(parent.priority, parent_idx);
+                    self.explore_queue.insert(self.priority(parent_idx), parent_idx);
                 }
             }
         }
@@ -137,7 +151,7 @@ where
                 continue;
             }
 
-            let cutoff = self.cutoff(parent.priority);
+            let cutoff = self.cutoff(self.priority(parent_idx));
             if cutoff < self.min_gen {
                 self.min_gen = cutoff;
                 self.compute_indegrees_to_depth(self.min_gen)?;
@@ -188,7 +202,7 @@ where
         if commit.flags.contains(WalkFlags::Added) {
             // A late hidden mark must reach every parent, including ones skipped by first-parent traversal.
             commit.flags.remove(WalkFlags::Added);
-            self.explore_queue.insert(commit.priority, idx);
+            self.explore_queue.insert(self.priority(idx), idx);
         }
     }
 
@@ -226,20 +240,21 @@ where
                 && let Some(pos) = graph.lookup(commit.id)
             {
                 commit.flags |= WalkFlags::InGraph;
-                commit.graph_pos = pos;
+                graph_commit_slot(&mut self.graph_commits, idx).pos = pos;
             }
             if commit.flags.contains(WalkFlags::InGraph) {
-                let graph_commit = graph.commit_at(commit.graph_pos);
-                commit.generation = graph_commit.generation();
-                commit.priority = if graph.corrected_commit_dates_available()
+                let cached = &mut self.graph_commits[idx.index()];
+                let graph_commit = graph.commit_at(cached.pos);
+                cached.generation = graph_commit.generation();
+                cached.priority = if graph.corrected_commit_dates_available()
                     && let Some(date) = graph_commit.corrected_commit_date()?
                 {
                     if date == u64::MAX {
                         return Err(corruption("Commit-graph corrected commit date cannot be infinity").raise());
                     }
                     date
                 } else {
-                    u64::from(commit.generation.get())
+                    u64::from(cached.generation.get())
                 };
                 commit.flags |= WalkFlags::Loaded;
                 commit.commit_time = graph_commit.committer_timestamp() as i64;
@@ -263,17 +278,18 @@ where
             "only commits in the graph are loaded without their parents"
         );
         let parents_start = self.parents_pool.len();
-        for parent_pos in graph.commit_at(commit.graph_pos).iter_parents() {
-            let Ok(parent_pos) = parent_pos else {
-                // Discard the incomplete range and use the object database from now on.
-                self.parents_pool.truncate(parents_start);
-                self.commit_graph = None;
-                return self.load_from_odb(idx);
+        for parent_pos in graph.commit_at(self.graph_commits[idx.index()].pos).iter_parents() {
+            let parent_pos = match parent_pos {
+                Ok(pos) => pos,
+    
```

**File**: `gix-traverse/src/commit/topo/mod.rs` (modified, +21/-7)
```diff
@@ -30,6 +30,8 @@ bitflags! {
         const ParentsLoaded = 0b100000000000;
         /// The position in the commit-graph is known.
         const InGraph = 0b1000000000000;
+        /// An item already returned to the caller before a possible fallback to objects.
+        const Yielded = 0b10000000000000;
     }
 }
 
@@ -43,25 +45,37 @@ impl CommitIdx {
     }
 }
 
-/// Everything known about a commit, kept once per commit for the duration of the walk.
+/// Data used by both object-database and commit-graph walks.
 pub(super) struct Commit {
     id: gix_hash::ObjectId,
     /// Only valid if [`WalkFlags::Loaded`] is set.
     commit_time: gix_date::SecondsSinceUnixEpoch,
     /// Only valid if [`WalkFlags::HasIndegree`] is set.
     indegree: i32,
-    /// Only valid if [`WalkFlags::Loaded`] is set.
-    generation: gix_commitgraph::Generation,
-    /// Generation used for ordering: corrected date on a v2 graph, topological generation on v1, infinity otherwise.
-    priority: u64,
-    /// Only valid if [`WalkFlags::InGraph`] is set.
-    graph_pos: gix_commitgraph::Position,
     /// The cached range in `Topo::parents_pool`. A first-parent walk need not cache the other parents.
     parents_start: u32,
     parents_len: u32,
     flags: WalkFlags,
 }
 
+#[derive(Clone, Copy)]
+pub(super) struct GraphCommit {
+    pos: gix_commitgraph::Position,
+    generation: gix_commitgraph::Generation,
+    /// Corrected commit date when available, otherwise the topological generation.
+    priority: u64,
+}
+
+impl Default for GraphCommit {
+    fn default() -> Self {
+        Self {
+            pos: gix_commitgraph::Position(0),
+            generation: gix_commitgraph::Generation::UNCOMPUTED,
+            priority: u64::MAX,
+        }
+    }
+}
+
 impl Commit {
     /// The range of parents in `Topo::parents_pool`, limited to the first parent if `first_only` is `true`.
     fn parents_range(&self, first_only: bool) -> std::ops::Range<usize> {
```

**File**: `gix-traverse/tests/traverse/commit/topo.rs` (modified, +44/-12)
```diff
@@ -462,23 +462,33 @@ fn assert_unseen_generation_matches_git(
 }
 
 /// Return the `repo_name` repository with octopus merges inside and outside of a commit-graph that covers the
-/// older half of the history. In `corrupt`, the graph can't provide the second parent of its octopus merge.
+/// older half of the history. In `corrupt`, the octopus merge has an unreadable parent and a different graph timestamp.
 fn octopus_fixture(repo_name: &str) -> gix_testtools::TestResult<(PathBuf, gix_odb::Handle)> {
     let (fixture_dir, ()) =
-        gix_testtools::scripted_fixture_read_only_with_post("make_repo_for_topo_octopus.sh", 1, |fixture| {
+        gix_testtools::scripted_fixture_read_only_with_post("make_repo_for_topo_octopus.sh", 2, |fixture| {
             if let gix_testtools::FixtureState::Uninitialized(path) = fixture {
-                let graph_path = path.join("corrupt/.git/objects/info/commit-graph");
+                let repo_dir = path.join("corrupt");
+                let commits = parse_commit_names(&repo_dir)?;
+                let graph_path = repo_dir.join(".git/objects/info/commit-graph");
+                let file = gix_commitgraph::File::at(&graph_path)?;
+                let octopus = file.lookup(commits["octo3"]).expect("the octopus is in the graph");
+                let hash_len = file.object_hash().len_in_bytes();
                 let mut data = std::fs::read(&graph_path)?;
                 let table_end = 8 + usize::from(data[6]) * 12;
-                let extra_edges = data[8..table_end]
-                    .as_chunks::<12>()
-                    .0
-                    .iter()
-                    .find(|entry| &entry[..4] == b"EDGE")
-                    .expect("Git writes an extra-edge list for octopus merges");
-                let first_edge_offset = usize::try_from(u64::from_be_bytes(extra_edges[4..].try_into()?))?;
+                let chunks = data[8..table_end].as_chunks::<12>().0;
+                let chunk_offset = |name: &[u8; 4]| {
+                    let entry = chunks
+                        .iter()
+                        .find(|entry| &entry[..4] == name)
+                        .expect("the fixture has this chunk");
+                    let offset = u64::from_be_bytes(entry[4..].try_into().expect("eight-byte chunk offset"));
+                    usize::try_from(offset).expect("the fixture offset fits in usize")
+                };
+                let first_edge_offset = chunk_offset(b"EDGE");
+                let date_offset = chunk_offset(b"CDAT") + octopus.0 as usize * (hash_len + 16) + hash_len + 12;
                 // The last edge of a commit, pointing to a commit position that is far out of range.
                 data[first_edge_offset..][..4].copy_from_slice(&0x80ff_ffff_u32.to_be_bytes());
+                data[date_offset..][..4].copy_from_slice(&1_700_000_650_u32.to_be_bytes());
                 // Replace Git's read-only file rather than changing a live mapping.
                 let replacement = graph_path.with_file_name("corrupt-commit-graph");
                 std::fs::write(&replacement, data)?;
@@ -613,24 +623,46 @@ fn corrupt_commit_graph_parents_are_read_from_the_odb() -> gix_testtools::TestRe
                 first_only,
                 "only a walk that needs the unreadable edge must fall back to the object database"
             );
+            assert_eq!(
+                actual.iter().all(|info| info.generation.is_none()),
+                !first_only,
+                "after fallback, returned metadata comes from the object database"
+            );
+            assert_eq!(
+                actual[0].commit_time,
+                Some(if first_only { 1_700_000_650 } else { 1_700_000_600 }),
+                "the merge uses its object timestamp once the graph is discarded"
+            );
             assert_eq!(
                 actual[0].parent_ids.as_slice(),
                 &all_parents[..if first_only { 1 } else { 3 }],
                 "--{order} --{parent_mode}: the merge reports the requested parents in order"
             );
         }
     }
+    let mut selected = std::collections::HashSet::new();
     let late_fallback = topo::Builder::from_iters(&odb, [commits["left"], commits["right"]], None::<Vec<ObjectId>>)
         .sorting(topo::Sorting::TopoOrder)
         .with_commit_graph(Some(graph))
+        .with_predicate(|id| {
+            assert!(selected.insert(id.to_owned()), "fallback reuses the predicate decision");
+            true
+        })
         .build()?
-        .map(|info| info.map(|info| info.id))
         .collect::<gix_error::Result<Vec<_>>>()?;
     assert_eq!(
-        late_fallback,
+        late_fallback.iter().map(|info| info.id).collect::<Vec<_>>(),
         rev_list_baseline(&repo_dir, "late-fallback")?,
         "a fallback on one branch must count outstanding children on the other before emitting their common root"
     );
+    let octopus = late_fallback
+        .iter()
+        .position(|
```

---

### Incident Patch 2: `34be18fb` (2026-12-06)
**Commit Message**: change(gix-traverse)!: require `Visit::should_visit_entry`

<!-- agent -->
Breadth-first and depth-first tree traversals ask `Visit` delegates
whether to visit an entry before tracking its path. A delegate can skip
an entry and its subtree by returning `false`. Implementors must supply
`should_visit_entry` and can return `true` to visit every entry.

`gix rev list` uses the predicate to reject objects it has already seen
before assembling their paths. This keeps the first encountered path
and preserves interrupt handling. The remaining in-tree delegates
explicitly accept every entry in the pre-visit check.

Assisted-by: GPT 6.2 Sol
Co-authored-by: GPT 6.2 Astra <[REDACTED_EMAIL]>

**File**: `gitoxide-core/src/repository/revision/list.rs` (modified, +4/-3)
```diff
@@ -341,6 +341,10 @@ mod objects {
     }
 
     impl<W: Write> Visit for Visitor<'_, W> {
+        fn should_visit_entry(&mut self, entry: &EntryRef<'_>) -> bool {
+            !entry.mode.is_commit() && (!self.seen.contains(entry.oid) || gix::interrupt::is_triggered())
+        }
+
         fn pop_back_tracked_path_and_set_current(&mut self) {
             self.path.pop_back_tracked_path_and_set_current();
         }
@@ -360,9 +364,6 @@ mod objects {
             self.visit(entry, Kind::Tree)
         }
         fn visit_nontree(&mut self, entry: &EntryRef<'_>) -> Action {
-            if entry.mode.is_commit() {
-                return ControlFlow::Continue(false);
-            }
             self.visit(entry, Kind::Blob)
         }
     }
```

**File**: `gitoxide-core/src/repository/tree.rs` (modified, +4/-0)
```diff
@@ -72,6 +72,10 @@ mod entries {
     }
 
     impl gix::traverse::tree::Visit for Traverse<'_, '_> {
+        fn should_visit_entry(&mut self, _entry: &EntryRef<'_>) -> bool {
+            true
+        }
+
         fn pop_back_tracked_path_and_set_current(&mut self) {
             self.path = self.path_deque.pop_back().unwrap_or_default();
         }
```

**File**: `gix-diff/src/tree_with_rewrites/function.rs` (modified, +4/-0)
```diff
@@ -236,6 +236,10 @@ mod tree_to_changes {
     }
 
     impl gix_traverse::tree::Visit for Delegate<'_> {
+        fn should_visit_entry(&mut self, _entry: &EntryRef<'_>) -> bool {
+            true
+        }
+
         fn pop_back_tracked_path_and_set_current(&mut self) {
             self.recorder.pop_back_tracked_path_and_set_current();
         }
```

**File**: `gix-index/src/init.rs` (modified, +4/-0)
```diff
@@ -174,6 +174,10 @@ pub mod from_tree {
     }
 
     impl Visit for CollectEntries {
+        fn should_visit_entry(&mut self, _entry: &gix_object::tree::EntryRef<'_>) -> bool {
+            true
+        }
+
         fn pop_back_tracked_path_and_set_current(&mut self) {
             self.path = self.path_deque.pop_back().unwrap_or_default();
         }
```

**File**: `gix-pack/src/data/output/count/objects/tree.rs` (modified, +4/-0)
```diff
@@ -94,6 +94,10 @@ pub mod traverse {
     where
         H: InsertImmutable,
     {
+        fn should_visit_entry(&mut self, _entry: &EntryRef<'_>) -> bool {
+            true
+        }
+
         fn pop_back_tracked_path_and_set_current(&mut self) {}
 
         fn pop_front_tracked_path_and_set_current(&mut self) {}
```

**File**: `gix-traverse/src/tree/breadthfirst.rs` (modified, +3/-0)
```diff
@@ -57,6 +57,9 @@ pub(super) mod function {
         loop {
             for entry in tree {
                 let entry = entry.or_raise(|| gix_error::corruption("A tree could not be decoded during traversal"))?;
+                if !delegate.should_visit_entry(&entry) {
+                    continue;
+                }
                 if entry.mode.is_tree() {
                     delegate.push_path_component(entry.filename);
                     let action = delegate.visit_tree(&entry);
```

**File**: `gix-traverse/src/tree/depthfirst.rs` (modified, +3/-0)
```diff
@@ -71,6 +71,9 @@ pub(super) mod function {
                     delegate.pop_back_tracked_path_and_set_current();
                     while let Some(entry) = iter.next() {
                         let entry = entry.or_raise(|| corruption("A tree could not be decoded during traversal"))?;
+                        if !delegate.should_visit_entry(&entry) {
+                            continue;
+                        }
                         if entry.mode.is_tree() {
                             delegate.push_path_component(entry.filename);
                             let res = delegate.visit_tree(&entry);
```

**File**: `gix-traverse/src/tree/mod.rs` (modified, +3/-0)
```diff
@@ -5,6 +5,9 @@ use gix_object::bstr::{BStr, BString};
 /// A trait to allow responding to a traversal designed to observe all entries in a tree, recursively while keeping track of
 /// paths if desired.
 pub trait Visit {
+    /// Return `false` to skip an entry and its subtree before tracking its path, or `true` to visit it.
+    fn should_visit_entry(&mut self, entry: &gix_object::tree::EntryRef<'_>) -> bool;
+
     /// Sets the full path in the back of the queue so future calls to push and pop components affect it instead.
     ///
     /// Note that the first call is made without an accompanying call to [`Self::push_back_tracked_path_component()`]
```

---

### Incident Patch 3: `6d02bc1e` (2026-12-06)
**Commit Message**: Review corrected-date walks and document the old Git truncation bug

- [P2] Fall back when older Git wrote nonmonotonic corrected dates — gix-revision/src/merge_base/function.rs:299-303
  Older Git versions, including Apple Git 2.54, could truncate corrected dates above `u32::MAX` when computing a child's date. Those caches still advertise `GDA2`. On one such cache, the patch rejected a direct ancestor, counted a shared commit as exclusive, and yielded a parent before its child; the prior topological-level walks got all three right. Detect affected caches before using their dates as bounds and fall back to topological levels, preserving older-cache compatibility.

  Resolution: Leave affected commit-graphs unsupported, matching Git’s normal read path. A likely uncommon legacy cache does not justify the extra code or the cost of scanning every v2 graph on first use. Affected caches can be discarded and rebuilt with a fixed Git without changing repository history. Keep this test as an ignored reproducer.

- [P2] Check the remaining parents before returning ancestry success — gix-revision/src/merge_base/function.rs:446-447
  For an uncached merge whose first parent is the queried ance

**File**: `gix-revision/src/ahead_behind_counts.rs` (modified, +49/-10)
```diff
@@ -22,6 +22,8 @@ pub(crate) mod function {
         },
     };
 
+    const BOTH: Flags = Flags::COMMIT1.union(Flags::COMMIT2);
+
     /// Count commits reachable exclusively from `tip_commit_id` or `base_commit_id`, matching
     /// `git rev-list --left-right --count tip...base`. Equal commits return zero for both counts.
     /// All input commits must exist. Missing parents are treated as the end of the available history.
@@ -31,8 +33,8 @@ pub(crate) mod function {
     /// Reuse `graph` to retain cached commits between calls. Its flags are automatically cleared.
     /// With nonzero, unsaturated commit-graph generations, traversal stops once only shared history remains.
     /// Otherwise, the walk may visit all available ancestors to account for colors arriving at already visited commits.
-    /// Like in Git, the generation is the corrected commit date if all layers of the commit-graph have it, which limits
-    /// the walk to recent history, or the topological level otherwise.
+    /// The walk uses corrected commit dates if every commit-graph layer provides them, and topological levels otherwise.
+    /// When using corrected dates, it can defer shared commits whose topological levels are too low to reach the next exclusive commit.
     /// Exact counts can require substantially more traversal than [`is_ancestor()`](crate::merge_base::is_ancestor()).
     pub fn ahead_behind_counts(
         tip_commit_id: ObjectId,
@@ -47,8 +49,12 @@ pub(crate) mod function {
 
         graph.reset_commit_data(drop);
         let kind = GenerationKind::from_graph(graph);
-        let both = Flags::COMMIT1 | Flags::COMMIT2;
+        let bound_shared_history = matches!(kind, GenerationKind::CorrectedCommitDate)
+            && graph
+                .commit_graph()
+                .is_some_and(gix_commitgraph::Graph::generation_numbers_available);
         let mut queue = PriorityQueue::new();
+        let mut deferred_shared = PriorityQueue::new();
         let mut pending_exclusive = 2;
         let mut pending_outside_commit_graph = 0;
         let mut unreliable_generations = false;
@@ -63,13 +69,18 @@ pub(crate) mod function {
 
         // Commits outside the commit-graph sort first; zero or saturated generations can violate parent ordering.
         while pending_exclusive != 0 || pending_outside_commit_graph != 0 || unreliable_generations {
-            let Some((info, commit_id)) = queue.pop() else {
+            let next = if bound_shared_history {
+                pop_with_topological_bound(&mut queue, &mut deferred_shared, graph)
+            } else {
+                queue.pop_value()
+            };
+            let Some(commit_id) = next else {
                 break;
             };
-            pending_outside_commit_graph -= usize::from(info.is_outside_commit_graph());
             let commit = graph.get_mut(&commit_id).expect("everything queued is in graph");
-            let colors = commit.data & both;
-            pending_exclusive -= usize::from(colors != both);
+            pending_outside_commit_graph -= usize::from(commit.generation.is_none());
+            let colors = commit.data & BOTH;
+            pending_exclusive -= usize::from(colors != BOTH);
             commit.data.remove(Flags::ENQUEUED);
             for parent_commit_id in commit.parents.clone() {
                 graph
@@ -80,14 +91,14 @@ pub(crate) mod function {
                         let info = GenThenTime::new(parent, kind);
                         unreliable_generations |= !info.has_reliable_generation() && !info.is_outside_commit_graph();
                         if parent.data.contains(Flags::ENQUEUED) {
-                            pending_exclusive -= usize::from((parent.data & both) != both);
+                            pending_exclusive -= usize::from(!parent.data.contains(BOTH));
                         } else {
                             pending_outside_commit_graph += usize::from(info.is_outside_commit_graph());
                             queue.insert(info, parent_commit_id);
                             parent.data |= Flags::ENQUEUED;
                         }
                         parent.data |= colors;
-                        pending_exclusive += usize::from((parent.data & both) != both);
+                        pending_exclusive += usize::from(!parent.data.contains(BOTH));
                     })
                     .or_raise(|| message("could not insert parent commit into graph for ahead/behind traversal"))?;
             }
@@ -96,10 +107,38 @@ pub(crate) mod function {
         // Date ordering can revisit commits, so count only after their colors have settled.
         let mut counts = Outcome::default();
         graph.reset_commit_data(|flags| {
-            let colors = flags & both;
+            let colors = flags & BOTH;
             counts.ahead += usize::from(colors == Flags::COMMIT1);
             counts.behind += usize::from(colors == Flags::COMMIT2);
         });
         Ok(
```

**File**: `gix-revision/src/merge_base/function.rs` (modified, +9/-7)
```diff
@@ -65,7 +65,7 @@ pub fn merge_base(
 /// generation of `ancestor_commit_id` stops the walk once only commits with a lower generation remain.
 /// Like in Git, generations are corrected commit dates if all layers of the commit-graph have them, which limits the walk
 /// to recent history, and topological levels otherwise. The latter still rule out commits if the former can't.
-/// In any case, the walk stops once `ancestor_commit_id` is reached.
+/// Once the walk finds `ancestor_commit_id` among a commit's parents, it validates that full parent list before stopping.
 pub fn is_ancestor(
     ancestor_commit_id: ObjectId,
     descendant_commit_id: ObjectId,
@@ -367,9 +367,9 @@ enum PaintMode {
 }
 
 /// Paint the histories of `first` and `others` in their own color and return the merge-base candidates found on the way.
-/// In ancestor mode, only find out if `first` is an ancestor of one of the `others`: all parents must exist,
-/// commits with a lower reliable generation than `first` are skipped as they can't reach it, and the walk stops once
-/// it is reached. The returned candidates are incomplete then.
+/// In ancestor mode, skip commits with a lower reliable generation than `first`. The parents of each processed
+/// commit must exist. If one is `first` and was reached from the `others`, stop after checking the full parent list.
+/// The returned candidates are incomplete then.
 fn paint_down_to_common(
     first: ObjectId,
     others: &[ObjectId],
@@ -431,6 +431,7 @@ fn paint_down_to_common(
             flags_without_result |= Flags::STALE;
         }
 
+        let mut found_ancestor = false;
         for parent_id in commit.parents.clone() {
             let parent = graph
                 .get_or_insert_full_commit(parent_id, |parent| {
@@ -443,11 +444,12 @@ fn paint_down_to_common(
                 parent.ok_or_raise(|| {
                     message!("Parent commit {parent_id} could not be found for ancestry traversal").not_found()
                 })?;
-                if parent_id == first && flags_without_result.contains(Flags::COMMIT2) {
-                    return Ok(out);
-                }
+                found_ancestor |= parent_id == first && flags_without_result.contains(Flags::COMMIT2);
             }
         }
+        if found_ancestor {
+            break;
+        }
     }
 
     Ok(out)
```

**File**: `gix-revision/tests/fixtures/make_ancestor_missing_parent_repo.sh` (modified, +4/-1)
```diff
@@ -8,12 +8,15 @@ tree_id=$(git mktree </dev/null)
 base_commit_id=$(printf 'base\n' | git commit-tree "$tree_id")
 parent_commit_id=$(printf 'parent\n' | git commit-tree "$tree_id" -p "$base_commit_id")
 tip_commit_id=$(printf 'tip\n' | git commit-tree "$tree_id" -p "$parent_commit_id")
+# This merge reaches base directly, but its second parent will be missing.
+merge_commit_id=$(printf 'merge\n' | git commit-tree "$tree_id" -p "$base_commit_id" -p "$parent_commit_id")
 git update-ref refs/tags/base "$base_commit_id"
 git update-ref refs/tags/parent "$parent_commit_id"
 git update-ref refs/tags/tip "$tip_commit_id"
+git update-ref refs/tags/merge "$merge_commit_id"
 rm ".git/objects/${parent_commit_id:0:2}/${parent_commit_id:2}"
 
-for direction in base-tip tip-base; do
+for direction in base-tip tip-base base-merge; do
   ancestor=${direction%-*}
   descendant=${direction#*-}
   status=0
```

**File**: `gix-revision/tests/fixtures/make_merge_base_repo_with_corrected_dates.sh` (modified, +5/-3)
```diff
@@ -13,7 +13,8 @@ set -eu -o pipefail
 # The topological generations of the side branch are low, so walks that are limited or ordered by them have to
 # go far down the mainline once they see the side branch. Its corrected commit dates are high though, which
 # keeps such walks at the top of the history.
-# `m20` continues the mainline after the side branch was created, without merging it.
+# `m20` continues the old mainline without merging the side branch.
+# `merge-m20` merges it with s3, making `m20` the only difference in ancestry between the two merges.
 # `past` is older than all other commits, but its parent `future` raises its corrected commit date so much
 # that the offset to its own date needs the overflow chunk of the commit-graph.
 # The `uncached*` commits are created after writing the commit-graphs, so they are never part of them.
@@ -41,10 +42,11 @@ commit 1001 s1 s0
 commit 1002 s2 s1
 commit 1003 s3 s2
 commit 1010 alt s1
-commit 1100 m20 m19
+commit 20 m20 m19
 commit 1500 merge1 m19 s1
 commit 2000 merge m19 s3
 commit 2001 top merge
+commit 2002 merge-m20 m20 s3
 commit 2010 A m19 s3
 commit 2011 B s3 m19
 commit 3000000000 future s3
@@ -82,7 +84,7 @@ function baseline () {
   echo
 }
 
-commits="m0 m19 m20 s1 s3 alt merge1 merge top A B past uncached1 uncached2"
+commits="m0 m19 m20 s1 s3 alt merge1 merge merge-m20 top A B past uncached1 uncached2"
 for first in $commits; do
   for second in $commits; do
     baseline "$first" "$second"
```

**File**: `gix-revision/tests/revision/merge_base/corrected_dates.rs` (modified, +16/-0)
```diff
@@ -138,6 +138,22 @@ fn recent_commits_do_not_walk_old_history() -> TestResult {
              and is visited first unless ordered by corrected commit date"
         );
 
+        let mut graph = new_graph();
+        assert_eq!(
+            ahead_behind_counts(
+                tag_commit_id(&root, "merge")?,
+                tag_commit_id(&root, "merge-m20")?,
+                &mut graph
+            )?,
+            Outcome { ahead: 1, behind: 2 },
+            "each merge is exclusive and merge-m20 adds m20"
+        );
+        assert_eq!(
+            graph.len(),
+            5,
+            "{graph_name}: the shared s3 has a higher corrected date than m20, but its level is too low to reach m20"
+        );
+
         let mut graph = new_graph();
         assert_eq!(
             merge_base(tag_commit_id(&root, "A")?, &[tag_commit_id(&root, "B")?], &mut graph)?,
```

**File**: `gix-revision/tests/revision/merge_base/is_ancestor.rs` (modified, +17/-0)
```diff
@@ -216,5 +216,22 @@ fn missing_parents_are_errors_unless_the_graph_represents_a_shallow_boundary() -
             "callers can represent intentional shallow roots by clearing their parents"
         );
     }
+    let merge_commit_id = tag_commit_id(&root, "merge")?;
+    assert_eq!(
+        std::fs::read_to_string(root.join("base-merge.status"))?.trim(),
+        "128",
+        "Git fails when a later parent is missing"
+    );
+    let mut graph = gix_revision::Graph::new(&odb, None);
+    let err =
+        is_ancestor(base_commit_id, merge_commit_id, &mut graph).expect_err("the merge's second parent is missing");
+    assert!(
+        err.is_not_found(),
+        "the missing parent retains its not-found classification"
+    );
+    assert!(
+        err.to_string().contains(&parent_commit_id.to_string()),
+        "the error identifies the missing parent"
+    );
     Ok(())
 }
```

**File**: `gix/tests/fixtures/make_nonmonotonic_commit_graph.sh` (added, +25/-0)
```diff
@@ -0,0 +1,25 @@
+#!/usr/bin/env bash
+set -eu -o pipefail
+
+# Older Git truncates the corrected date of "future" (2^32) when calculating
+# the date of "child". The edge crosses a split commit-graph layer boundary.
+# With the resulting dates, "root" sorts ahead of "child" as well.
+git init -q
+commit() {
+  GIT_AUTHOR_DATE="@$1 +0000" GIT_COMMITTER_DATE="@$1 +0000" git commit -qm "$2" --allow-empty
+  # Older 32-bit Git formats the commit date even when creating a lightweight tag.
+  git update-ref "refs/tags/$2" HEAD
+}
+commit 3100000000 root
+commit 4294967296 future
+git -c commitGraph.generationVersion=2 commit-graph write --reachable --split=no-merge
+commit 3000000000 child
+commit 3000000001 tip
+
+# Record Git's answers from the objects before installing the affected graph.
+git -c core.commitGraph=false merge-base --is-ancestor future child
+printf '%s %s 0 ' "$(git rev-parse child)" "$(git rev-parse future)" >.git/history.baseline
+git -c core.commitGraph=false rev-list --left-right --count child...future >>.git/history.baseline
+git -c core.commitGraph=false rev-list --topo-order future tip >.git/topo.baseline
+
+git -c commitGraph.generationVersion=2 commit-graph write --reachable --split=no-merge
```

**File**: `gix/tests/gix/repository/revision.rs` (modified, +85/-0)
```diff
@@ -446,6 +446,91 @@ fn ahead_behind_counts_match_git() -> TestResult {
     Ok(())
 }
 
+#[test]
+#[ignore = "commit-graphs with corrected dates truncated by older Git are unsupported"]
+fn nonmonotonic_corrected_dates_fall_back_to_topological_generations() -> TestResult {
+    use gix::revision::walk::Sorting;
+
+    let (path, ()) =
+        gix_testtools::scripted_fixture_read_only_with_post("make_nonmonotonic_commit_graph.sh", 3, |fixture| {
+            if let gix_testtools::FixtureState::Uninitialized(path) = fixture {
+                let repo = gix::open_opts(path, crate::util::restricted())?;
+                let graph = repo.commit_graph()?;
+                let split_dir = repo.objects.store_ref().path().join("info/commit-graphs");
+                let chain_path = split_dir.join("commit-graph-chain");
+                let chain = std::fs::read_to_string(&chain_path)?;
+                let mut layers = chain.lines();
+                let base = layers.next().expect("Git wrote a base layer");
+                let layer = layers.next().expect("Git wrote a layer above the base");
+                let base_graph = gix_commitgraph::Graph::from_file(
+                    &split_dir.join(format!("graph-{base}.graph")),
+                    repo.object_hash(),
+                )?;
+                assert!(
+                    base_graph.corrected_commit_dates_available(),
+                    "a valid layer can use dates above u32::MAX"
+                );
+                let graph_path = split_dir.join(format!("graph-{layer}.graph"));
+                let mut data = std::fs::read(&graph_path)?;
+                let generation_data = data[8..][..usize::from(data[6]) * 12]
+                    .as_chunks::<12>()
+                    .0
+                    .iter()
+                    .find(|entry| &entry[..4] == b"GDA2")
+                    .expect("Git wrote corrected commit dates");
+                let start = usize::try_from(u64::from_be_bytes(generation_data[4..].try_into()?))?;
+                // Force the dates an affected Git writes, even when the fixture runs with fixed Git.
+                for name in ["child", "tip"] {
+                    let commit = graph
+                        .commit_by_id(repo.rev_parse_single(name)?)
+                        .expect("commit is cached");
+                    data[start + commit.position().0 as usize * 4..][..4].fill(0);
+                }
+                let trailer_offset = data.len() - repo.object_hash().len_in_bytes();
+                let (contents, trailer) = data.split_at_mut(trailer_offset);
+                let mut hasher = gix_hash::hasher(repo.object_hash());
+                hasher.update(contents);
+                let checksum = hasher.try_finalize()?;
+                trailer.copy_from_slice(checksum.as_slice());
+                if checksum != layer {
+                    std::fs::write(split_dir.join(format!("graph-{checksum}.graph")), data)?;
+                    let replacement = split_dir.join("new-chain");
+                    std::fs::write(&replacement, format!("{base}\n{checksum}\n"))?;
+                    gix_testtools::rename(replacement, chain_path)?;
+                }
+            }
+            Ok(())
+        })?;
+    let repo = gix::open_opts(path, crate::util::restricted())?;
+    let mut graph = repo.revision_graph()?;
+    assert!(
+        graph.commit_graph().is_some(),
+        "the revision walks use the split commit-graph"
+    );
+    assert_history_queries_match_git(&repo, &mut graph, "history.baseline")?;
+
+    let expected = std::fs::read_to_string(repo.git_dir().join("topo.baseline"))?;
+    for sorting in [Sorting::TopoOrder, Sorting::DateOrder] {
+        let actual = repo
+            .rev_walk([repo.rev_parse_single("future")?, repo.rev_parse_single("tip")?])
+            .sorting(sorting)
+            .all()?
+            .map(|info| {
+                info.map(|info| {
+                    assert!(info.generation.is_some(), "the walk still reads from the commit-graph");
+                    info.id.to_string()
+                })
+            })
+            .collect::<gix::Result<Vec<_>>>()?;
+        assert_eq!(
+            actual,
+            expected.lines().collect::<Vec<_>>(),
+            "{sorting:?} yields children before parents"
+        );
+    }
+    Ok(())
+}
+
 #[test]
 fn shallow_boundaries_stop_ancestry_and_counting_like_git() -> TestResult {
     let repo = revision_query_repo("shallow")?;
```

#### Recent Merged Pull Requests:
- **PR #3295** (2026-12-07): Expire unreachable observations in dynamic ODB fuzzing (@Byron)
- **PR #3293** (2026-12-07): Skip advisory QA jobs on main (@Byron)
- **PR #3292** (2026-12-06): fix(gix-packetline): avoid aliasing violations in async `WithSidebands::poll_fill_buf()` (@cogito233)
- **PR #3291** (2026-12-05): gix-config: skip tab-continuation baseline record on Git < 2.45.0 (@hossamradwaneg87-max)
- **PR #3288** (2026-12-05): Match URL-scoped credential configuration like Git (@Byron)
- **PR #3287** (closed): gix-dir: don't fold a directory the pathspec only partly matches (@hossamradwaneg87-max)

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

## X. gix-traverse): rebuild topological walks after graph fallback

**RULE**:
When implementing operations in `gix-traverse/src/commit/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GitoxideLabs/gitoxide. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `05f4e8ac`: gix-traverse): rebuild topological walks after graph fallback. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `gix-traverse/src/commit/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Commit-graph metadata, indexed like `commits`.
    ///
    /// Cached graph positions let the walker read parents without looking up commit IDs again.
    /// Traversal priorities let it limit how much history it explores before yielding commits.
    /// Keeping this metadata separate keeps `commits` smaller for walks without a commit graph.
    graph_commits: Vec<topo::GraphCommit>,
    /// Tips and ends passed to [`Self::restart_without_graph()`] if a graph edge is unreadable during iteration.
    /// Consumed on the first restart attempt, even if it fails, so later errors cannot trigger another restart.
    graph_roots: Option<(Vec<topo::CommitIdx>, Vec<topo::CommitIdx>)>,
    /// Graphless first-parent walks handle hidden side ancestry in the separate frontier walk.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// With no hidden tips a first-parent walk will never need the other parents of an object.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `05f4e8ac` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
