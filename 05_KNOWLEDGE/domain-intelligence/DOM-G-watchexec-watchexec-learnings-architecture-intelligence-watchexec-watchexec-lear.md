# Domain G — Architecture Intelligence: Architecture Intelligence: watchexec-watchexec-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "watchexec-watchexec-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T18:12:32.392Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-watchexec-watchexec-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [watchexec-watchexec-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T18:12:32.392Z`  
> **Learning ID**: `LEARN-EVO-watchexec-watchexec-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 86%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from watchexec-watchexec-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/watchexec-watchexec-learnings.md`  
> **Source**: github ([https://github.com/watchexec/watchexec](https://github.com/watchexec/watchexec))  
> **Source Version**: `2c6b4631`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T18:12:20.378Z  
> **Learning ID**: `learn-github-watchexec-watchexec`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): watchexec/watchexec

> **Canonical Artifact**: `07_PROJECT_LEARNING/watchexec-watchexec-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/watchexec/watchexec](https://github.com/watchexec/watchexec))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T18:12:20.373Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `watchexec/watchexec`
- **Description**: Executes commands in response to file modifications
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 7444 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/cli/src/state.rs`
```
use std::{
	env::var_os,
	io::Write,
	path::PathBuf,
	process::ExitCode,
	sync::{Arc, Mutex, OnceLock},
	time::Duration,
};

use tokio::{sync::watch, time::timeout};
use tracing::{debug, error};

use watchexec::Watchexec;
use watchexec_events::{
	filekind::{CreateKind, FileEventKind},
	Event, Priority, Source, Tag,
};

use miette::{IntoDiagnostic, Result};
use tempfile::NamedTempFile;

use crate::{
	args::Args,
	socket::{SocketSet, Sockets},
};

pub type State = Arc<InnerState>;

pub async fn new(args: &Args) -> Result<State> {
	let socket_set = if args.command.socket.is_empty() {
		None
	} else {
		let mut sockets = SocketSet::create(&args.command.socket).await?;
		sockets.serve();
		Some(sockets)
	};

	Ok(Arc::new(InnerState {
		emit_file: RotatingTempFile::default(),
		socket_set,
		exit_code: Mutex::new(ExitCode::SUCCESS),
		watchexec: OnceLock::new(),
		initial_paths: Mutex::new(None),
		rerun_timer: RerunTimer::new(args.events.rerun_after.map(|span| span.0)),
	}))
}

#[derive(Debug)]
pub struct InnerState {
	pub emit_file: RotatingTempFile,
	pub socket_set: Option<SocketSet>,
	pub exit_code: Mutex<ExitCode>,
	/// Reference to the Watchexec instance, set after creation.
	/// Used to send synthetic events (e.g., to trigger immediate quit on error).
	pub watchexec: OnceLock<Arc<Watchexec>>,
	pub initial_paths: Mutex<Option<Vec<PathBuf>>>,
	pub rerun_timer: RerunTimer,
}

/// The timer for `--rerun-after`.
#[derive(Debug)]
pub struct RerunTimer {
	after: Option<Duration>,
	cancel: watch::Sender<()>,
}

impl RerunTimer {
	fn new(after: Option<Duration>) -> Self {
		Self {
			after,
			cancel: watch::Sender::new(()),
		}
	}

	/// Stop the timer, as the command is about to run or has just started.
	pub fn cancel(&self) {
		self.cancel.send_replace(());
	}

	/// Start the timer over, and ask for a run each time it elapses until it is cancelled.
	///
	/// A run cancels the timer, so this only asks more than once if the request was ignored, such as
	/// when paused.
	pub async fn start(&self, watchexec: &Watchexec) {
		let Some(after) = self.after else {
			return;
		};

		self.cancel();
		let mut cancelled = self.cancel.subscribe();
		while timeout(after, cancelled.changed()).await.is_err() {
			debug!(?after, "command hasn't run for a while, asking for a run");
			let event = Event {
				tags: vec![Tag::Source(Source::Time)],
				metadata: Default::default(),
			};
			if let Err(err) = watchexec.send_event(event, Priority::Urgent).await {
				error!("failed to send timer event: {err}");
				return;
			}
		}
	}
}

impl InnerState {
	pub fn events_for_emit(&self, events: Arc<[Event]>) -> (Arc<[Event]>, usize) {
		let Some(paths) = self.initial_paths.lock().unwrap().take() else {
			return (events, 0);
		};
		if paths.is_empty() {
			return (events, 0);
		}

		let initial_count = paths.len();
		let mut emitted = Vec::with_capacity(initial_count + events.len());
		emitted.extend(paths.into_iter().map(|path| Event {
			tags: vec![
				Tag::Source(Source::Filesystem),
				Tag::FileEventKind(FileEventKind::Create(CreateKind::Any)),
				Tag::Path {
					path,
					file_type: None,
				},
			],
			metadata: Default::default(),
		}));
		emitted.extend(events.iter().cloned());
		(emitted.into(), initial_count)
	}
}

#[cfg(test)]
mod initial_event_tests {
	use super::*;

	fn state(paths: Option<Vec<PathBuf>>) -> InnerState {
		InnerState {
			emit_file: RotatingTempFile::default(),
			socket_set: None,
			exit_code: Mutex::new(ExitCode::SUCCESS),
			watchexec: OnceLock::new(),
			initial_paths: Mutex::new(paths),
			rerun_timer: RerunTimer::new(None),
		}
	}

	#[test]
	fn initial_events_leave_action_events_unchanged_and_emit_once() {
		let path = PathBuf::from("/watched/existing");
		let state = state(Some(vec![path.clone()]));
		let action_events: Arc<[Event]> = vec![Event::default()].into();
		let (emitted, initial_count) = state.events_for_emit(action_events.clone());
		assert_eq!(initial_count, 1);
		assert_eq!(action_events.as_ref(), &[Event::default()]);
		assert_eq!(emitted.len(), 2);
		assert_eq!(emitted[0].paths().next().unwrap().0, path.as_path());
		assert!(emitted[0]
			.tags
			.contains(&Tag::FileEventKind(FileEventKind::Create(CreateKind::Any))));
		let (again, initial_count) = state.events_for_emit(action_events.clone());
		assert_eq!(initial_count, 0);
		assert!(Arc::ptr_eq(&again, &action_events));
	}

	#[test]
	fn disabled_and_empty_initial_events_reuse_the_action_batch() {
		for paths in [None, Some(Vec::new())] {
			let state = state(paths);
			let action_events: Arc<[Event]> = vec![Event::default()].into();
			let (emitted, initial_count) = state.events_for_emit(action_events.clone());
			assert_eq!(initial_count, 0);
			assert!(Arc::ptr_eq(&emitted, &action_events));
		}
	}
}

#[derive(Debug, Default)]
pub struct RotatingTempFile(Mutex<Option<NamedTempFile>>);

impl RotatingTempFile {
	pub fn rotate(&self) -> Result<()> {
		// implicitly drops the old file
		*self.0.lock().unwrap() = Some(
			if let Some(dir) = var_os("WATCHEXEC_TMPDIR") {
				NamedTempFile::new_in(dir)
			} else {
				NamedTempFile::new()
			}
			.into_diagnostic()?,
		);
		Ok(())
	}

	pub fn write(&self, data: &[u8]) -> Result<()> {
		if let Some(file) = self.0.lock().unwrap().as_mut() {
			file.write_all(data).into_diagnostic()?;
		}

		Ok(())
	}

	pub fn path(&self) -> PathBuf {
		if let Some(file) = self.0.lock().unwrap().as_ref() {
			file.path().to_owned()
		} else {
			PathBuf::new()
		}
	}
}

```

### Core Architecture Module: `crates/lib/src/action/worker.rs`
```
use std::{
	collections::HashMap,
	mem::take,
	sync::Arc,
	time::{Duration, Instant},
};

use async_priority_channel as priority;
use tokio::{sync::mpsc, time::timeout};
use tracing::{debug, trace};
use watchexec_events::{Event, Priority};
use watchexec_supervisor::job::Job;

use super::{handler::Handler, quit::QuitManner};
use crate::{
	action::ActionReturn,
	error::{CriticalError, RuntimeError},
	filter::Filterer,
	id::Id,
	late_join_set::LateJoinSet,
	Config,
};

/// The main worker of a Watchexec process.
///
/// This is the main loop of the process. It receives events from the event channel, filters them,
/// debounces them, obtains the desired outcome of an actioned event, calls the appropriate handlers
/// and schedules processes as needed.
pub async fn worker(
	config: Arc<Config>,
	errors: mpsc::Sender<RuntimeError>,
	events: priority::Receiver<Event, Priority>,
) -> Result<(), CriticalError> {
	let mut jobtasks = LateJoinSet::default();
	let mut jobs = HashMap::<Id, Job>::new();

	while let Some(mut set) = throttle_collect(
		config.clone(),
		events.clone(),
		errors.clone(),
		Instant::now(),
	)
	.await?
	{
		let events: Arc<[Event]> = Arc::from(take(&mut set).into_boxed_slice());

		trace!("preparing action handler");
		let action = Handler::new(events.clone(), jobs.clone());

		debug!("running action handler");
		let action = match config.action_handler.call(action) {
			ActionReturn::Sync(action) => action,
			ActionReturn::Async(action) => Box::into_pin(action).await,
		};

		debug!("take control of new tasks");
		for (id, (job, task)) in action.new {
			trace!(?id, "taking control of new task");
			jobtasks.insert(task);
			jobs.insert(id, job);
		}

		if let Some(manner) = action.quit {
			debug!(?manner, "quitting worker");
			match manner {
				QuitManner::Abort => break,
				QuitManner::Graceful { signal, grace } => {
					debug!(?signal, ?grace, "quitting worker gracefully");
					let mut tasks = LateJoinSet::default();
					for (id, job) in jobs.drain() {
						trace!(?id, "quitting job");
						tasks.spawn(async move {
							job.stop_with_signal(signal, grace);
							job.delete().await;
						});
					}
					// TODO: spawn to process actions, and allow events to come in while
					//       waiting for graceful shutdown, e.g. a second Ctrl-C to hasten
					debug!("waiting for graceful shutdown tasks");
					tasks.join_all().await;
					debug!("waiting for job tasks to end");
					jobtasks.join_all().await;
					break;
				}
			}
		}

		let gc: Vec<Id> = jobs
			.iter()
			.filter_map(|(id, job)| {
				if job.is_dead() {
					trace!(?id, "job is dead, gc'ing");
					Some(*id)
				} else {
					None
				}
			})
			.collect();
		if !gc.is_empty() {
			debug!("garbage collect old tasks");
			for id in gc {
				jobs.remove(&id);
			}
		}

		debug!("action handler finished");
	}

	debug!("action worker finished");
	Ok(())
}

pub async fn throttle_collect(
	config: Arc<Config>,
	events: priority::Receiver<Event, Priority>,
	errors: mpsc::Sender<RuntimeError>,
	mut last: Instant,
) -> Result<Option<Vec<Event>>, CriticalError> {
	if events.is_closed() {
		trace!("events channel closed, stopping");
		return Ok(None);
	}

	let mut set: Vec<Event> = vec![];
	loop {
		let maxtime = if set.is_empty() {
			trace!("nothing in set, waiting forever for next event");
			Duration::from_secs(u64::MAX)
		} else {
			config.throttle.get().saturating_sub(last.elapsed())
		};

		if maxtime.is_zero() {
			if set.is_empty() {
				trace!("out of throttle but nothing to do, resetting");
				last = Instant::now();
				continue;
			}

			trace!("out of throttle on recycle");
		} else {
			trace!(?maxtime, "waiting for event");
			let maybe_event = timeout(maxtime, events.recv()).await;
			if events.is_closed() {
				trace!("events channel closed during timeout, stopping");
				return Ok(None);
			}

			match maybe_event {
				Err(_timeout) => {
					trace!("timed out, cycling");
					continue;
				}
				Ok(Err(_empty)) => return Ok(None),
				Ok(Ok((event, priority))) => {
					trace!(?event, ?priority, "got event");

					if priority == Priority::Urgent {
						trace!("urgent event, bypassing filters");
					} else if event.is_empty() {
						trace!("empty event, bypassing filters");
					} else {
						let filtered = config.filterer.check_event(&event, priority);
						match filtered {
							Err(err) => {
								trace!(%err, "filter errored on event");
								errors.send(err).await?;
								continue;
							}
							Ok(false) => {
								trace!("filter rejected event");
								continue;
							}
							Ok(true) => {
								trace!("filter passed event");
							}
						}
					}

					if set.is_empty() {
						trace!("event is the first, resetting throttle window");
						last = Instant::now();
					}

					set.push(event);

					if priority == Priority::Urgent {
						trace!("urgent event, bypassing throttle");
					} else {
						let elapsed = last.elapsed();
						if elapsed < config.throttle.get() {
							trace!(?elapsed, "still within throttle window, cycling");
							continue;
						}
					}
				}
			}
		}

		return Ok(Some(set));
	}
}

```

### Core Architecture Module: `crates/supervisor/src/job/state.rs`
```
use std::{sync::Arc, time::Instant};

#[cfg(not(test))]
use process_wrap::tokio::ChildWrapper;
use process_wrap::tokio::CommandWrap;
use tracing::trace;
use watchexec_events::ProcessEnd;

#[cfg(not(test))]
use super::task::Spawner;
use super::task::SpawnerSlot;
use crate::command::Command;

/// The state of the job's command / process.
///
/// This is used both internally to represent the current state (ready/pending, running, finished)
/// of the command, and can be queried via the [`JobTaskContext`](super::JobTaskContext) by hooks.
///
/// Technically, some operations can be done through a `&self` shared borrow on the running
/// command's [`ChildWrapper`], but this library recommends against taking advantage of this,
/// and prefer using the methods on [`Job`](super::Job) instead, so that the job can keep track of
/// what's going on.
#[derive(Debug)]
#[cfg_attr(test, derive(Clone))]
pub enum CommandState {
	/// The command is neither running nor has finished. This is the initial state.
	Pending,

	/// The command is currently running. Note that this is established after the process is spawned
	/// and not precisely synchronised with the process' aliveness: in some cases the process may be
	/// exited but still `Running` in this enum.
	Running {
		/// The child process (test version).
		#[cfg(test)]
		child: super::TestChild,

		/// The child process.
		#[cfg(not(test))]
		child: Box<dyn ChildWrapper>,

		/// The time at which the process was spawned.
		started: Instant,
	},

	/// The command has completed and its status was collected.
	Finished {
		/// The command's exit status.
		status: ProcessEnd,

		/// The time at which the process was spawned.
		started: Instant,

		/// The time at which the process finished, or more precisely, when its status was collected.
		finished: Instant,
	},
}

impl CommandState {
	/// Whether the command is pending, i.e. not running or finished.
	#[must_use]
	pub const fn is_pending(&self) -> bool {
		matches!(self, Self::Pending)
	}

	/// Whether the command is running.
	#[must_use]
	pub const fn is_running(&self) -> bool {
		matches!(self, Self::Running { .. })
	}

	/// Whether the command is finished.
	#[must_use]
	pub const fn is_finished(&self) -> bool {
		matches!(self, Self::Finished { .. })
	}

	#[cfg_attr(test, allow(unused_mut, unused_variables))]
	pub(super) fn spawn(
		&mut self,
		command: Arc<Command>,
		mut spawnable: CommandWrap,
		spawner: &SpawnerSlot,
	) -> std::io::Result<bool> {
		if let Self::Running { .. } = self {
			trace!("command running, not spawning again");
			return Ok(false);
		}

		trace!(?command, "spawning command");

		#[cfg(test)]
		let child = super::TestChild::new(command)?;

		#[cfg(all(target_os = "macos", not(test)))]
		crate::fork::prepare();

		#[cfg(not(test))]
		let child = match spawner.get() {
			Spawner::Default => spawnable.spawn()?,
			Spawner::Command(f) => spawnable.spawn_with(|cmd| f(cmd))?,
			Spawner::Child(f) => f(spawnable)?,
		};

		*self = Self::Running {
			child,
			started: Instant::now(),
		};
		Ok(true)
	}

	#[must_use]
	pub(crate) fn reset(&mut self) -> Self {
		trace!(?self, "resetting command state");
		match self {
			Self::Pending => Self::Pending,
			Self::Finished {
				status,
				started,
				finished,
				..
			} => {
				let copy = Self::Finished {
					status: *status,
					started: *started,
					finished: *finished,
				};

				*self = Self::Pending;
				copy
			}
			Self::Running { started, .. } => {
				let copy = Self::Finished {
					status: ProcessEnd::Continued,
					started: *started,
					finished: Instant::now(),
				};

				*self = Self::Pending;
				copy
			}
		}
	}

	/// Wait for the command to end.
	///
	/// While the command is being stopped, `stopping_group` is its process group. Then this waits for
	/// everything in the group: a shell usually dies of the signal at once, but what it runs can take
	/// longer.
	pub(crate) async fn wait(&mut self, stopping_group: Option<u32>) -> std::io::Result<bool> {
		if let Self::Running { child, started } = self {
			let end = child.wait().await?;
			if let Some(group) = stopping_group {
				trace!(%group, "command ended, waiting for the rest of its group");
				#[cfg(unix)]
				crate::group::wait_until_empty(group).await;
			}
			*self = Self::Finished {
				status: end.into(),
				started: *started,
				finished: Instant::now(),
			};
			Ok(true)
		} else {
			Ok(false)
		}
	}
}

```

### Core Architecture Module: `bin/dates.mjs`
```
#!/usr/bin/env node

const id = Math.floor(Math.random() * 100);
let n = 0;
const m = 5;
while (n < m) {
	n += 1;
	console.log(`[${id} : ${n}/${m}] ${new Date}`);
	await new Promise(done => setTimeout(done, 2000));
}

```

### Core Architecture Module: `crates/bosion/examples/clap/src/main.rs`
```
use clap::Parser;

include!(env!("BOSION_PATH"));

#[derive(Parser)]
#[clap(version, long_version = Bosion::LONG_VERSION)]
struct Args {
	#[clap(long)]
	extras: bool,

	#[clap(long)]
	features: bool,

	#[clap(long)]
	dates: bool,

	#[clap(long)]
	hashes: bool,
}

fn main() {
	let args = Args::parse();

	if args.extras {
		println!(
			"{}",
			Bosion::long_version_with(&[("extra", "field"), ("custom", "1.2.3"),])
		);
	} else if args.features {
		println!("Features: {}", Bosion::CRATE_FEATURE_STRING);
	} else if args.dates {
		println!("commit date: {}", Bosion::GIT_COMMIT_DATE);
		println!("commit datetime: {}", Bosion::GIT_COMMIT_DATETIME);
		println!("build date: {}", Bosion::BUILD_DATE);
		println!("build datetime: {}", Bosion::BUILD_DATETIME);
	} else if args.hashes {
		println!("commit hash: {}", Bosion::GIT_COMMIT_HASH);
		println!("commit shorthash: {}", Bosion::GIT_COMMIT_SHORTHASH);
	} else {
		println!("{}", Bosion::LONG_VERSION);
	}
}

```

### Core Architecture Module: `crates/bosion/examples/default/src/common.rs`
```
#[cfg(test)]
pub(crate) fn git_commit_info(format: &str) -> String {
	let output = std::process::Command::new("git")
		.arg("show")
		.arg("--no-notes")
		.arg("--no-patch")
		.arg(format!("--pretty=format:{format}"))
		.output()
		.expect("git");

	String::from_utf8(output.stdout)
		.expect("git")
		.trim()
		.to_string()
}

#[macro_export]
macro_rules! test_snapshot {
	($name:ident, $actual:expr) => {
		#[cfg(test)]
		#[test]
		fn $name() {
			use std::str::FromStr;
			let gittime = ::time::OffsetDateTime::from_unix_timestamp(
				i64::from_str(&crate::common::git_commit_info("%ct")).expect("git i64"),
			)
			.expect("git time");

			::snapbox::Assert::new().matches(
				::leon::Template::parse(
					std::fs::read_to_string(format!("../snapshots/{}.txt", stringify!($name)))
						.expect("read file")
						.trim(),
				)
				.expect("leon parse")
				.render(&[
					(
						"today date".to_string(),
						::time::OffsetDateTime::now_utc()
							.format(::time::macros::format_description!("[year]-[month]-[day]"))
							.unwrap(),
					),
					("git hash".to_string(), crate::common::git_commit_info("%H")),
					(
						"git shorthash".to_string(),
						crate::common::git_commit_info("%H").chars().take(8).collect(),
					),
					(
						"git date".to_string(),
						gittime
							.format(::time::macros::format_description!("[year]-[month]-[day]"))
							.expect("git date format"),
					),
					(
						"git datetime".to_string(),
						gittime
							.format(::time::macros::format_description!(
								"[year]-[month]-[day] [hour]:[minute]:[second]"
							))
							.expect("git time format"),
					),
				])
				.expect("leon render"),
				$actual,
			);
		}
	};
}

```

### Core Architecture Module: `crates/bosion/examples/default/src/main.rs`
```
include!(env!("BOSION_PATH"));

mod common;
fn main() {}

test_snapshot!(crate_version, Bosion::CRATE_VERSION);

test_snapshot!(crate_features, format!("{:#?}", Bosion::CRATE_FEATURES));

test_snapshot!(build_date, Bosion::BUILD_DATE);

test_snapshot!(build_datetime, Bosion::BUILD_DATETIME);

test_snapshot!(git_commit_hash, Bosion::GIT_COMMIT_HASH);

test_snapshot!(git_commit_shorthash, Bosion::GIT_COMMIT_SHORTHASH);

test_snapshot!(git_commit_date, Bosion::GIT_COMMIT_DATE);

test_snapshot!(git_commit_datetime, Bosion::GIT_COMMIT_DATETIME);

test_snapshot!(default_long_version, Bosion::LONG_VERSION);

test_snapshot!(
	default_long_version_with,
	Bosion::long_version_with(&[("extra", "field"), ("custom", "1.2.3")])
);

```

### Core Architecture Module: `crates/bosion/examples/no-git/src/main.rs`
```
include!(env!("BOSION_PATH"));

#[path = "../../default/src/common.rs"]
mod common;
fn main() {}

test_snapshot!(crate_version, Bosion::CRATE_VERSION);

test_snapshot!(crate_features, format!("{:#?}", Bosion::CRATE_FEATURES));

test_snapshot!(build_date, Bosion::BUILD_DATE);

test_snapshot!(build_datetime, Bosion::BUILD_DATETIME);

test_snapshot!(no_git_long_version, Bosion::LONG_VERSION);

test_snapshot!(
	no_git_long_version_with,
	Bosion::long_version_with(&[("extra", "field"), ("custom", "1.2.3")])
);

```

### Core Architecture Module: `crates/bosion/examples/no-std/src/main.rs`
```
#![cfg_attr(not(test), no_main)]
#![cfg_attr(not(test), no_std)]

#[cfg(not(test))]
use core::panic::PanicInfo;

#[cfg(not(test))]
#[panic_handler]
fn panic(_panic: &PanicInfo<'_>) -> ! {
    loop {}
}

include!(env!("BOSION_PATH"));

#[cfg(test)]
#[path = "../../default/src/common.rs"]
mod common;

#[cfg(test)]
mod test {
	use super::*;

	test_snapshot!(crate_version, Bosion::CRATE_VERSION);

	test_snapshot!(crate_features, format!("{:#?}", Bosion::CRATE_FEATURES));

	test_snapshot!(build_date, Bosion::BUILD_DATE);

	test_snapshot!(build_datetime, Bosion::BUILD_DATETIME);

	test_snapshot!(no_git_long_version, Bosion::LONG_VERSION);
}

```

### Core Architecture Module: `crates/bosion/src/info.rs`
```
use std::{
	env::var,
	path::{Path, PathBuf},
};

use time::{format_description::FormatItem, macros::format_description, OffsetDateTime};

/// Gathered build-time information
///
/// This struct contains all the information gathered by `bosion`. It is not meant to be used
/// directly under normal circumstances, but is public for documentation purposes and if you wish
/// to build your own frontend for whatever reason. In that case, note that no effort has been made
/// to make this usable outside of the build.rs environment.
///
/// The `git` field is only available when the `git` feature is enabled, and if there is a git
/// repository to read from. The repository is discovered by walking up the directory tree until one
/// is found, which means workspaces or more complex monorepos are automatically supported. If there
/// are any errors reading the repository, the `git` field will be `None` and a rustc warning will
/// be printed.
#[derive(Debug, Clone)]
pub struct Info {
	/// The crate version, as read from the `CARGO_PKG_VERSION` environment variable.
	pub crate_version: String,

	/// The crate features, as found by the presence of `CARGO_FEATURE_*` environment variables.
	///
	/// These are normalised to lowercase and have underscores replaced by hyphens.
	pub crate_features: Vec<String>,

	/// The build date, in the format `YYYY-MM-DD`, at UTC.
	///
	/// This is either current as of build time, or from the timestamp specified by the
	/// `SOURCE_DATE_EPOCH` environment variable, for
	/// [reproducible builds](https://reproducible-builds.org/).
	pub build_date: String,

	/// The build datetime, in the format `YYYY-MM-DD HH:MM:SS`, at UTC.
	///
	/// This is either current as of build time, or from the timestamp specified by the
	/// `SOURCE_DATE_EPOCH` environment variable, for
	/// [reproducible builds](https://reproducible-builds.org/).
	pub build_datetime: String,

	/// Git repository information, if available.
	pub git: Option<GitInfo>,
}

trait ErrString<T> {
	fn err_string(self) -> Result<T, String>;
}

impl<T, E> ErrString<T> for Result<T, E>
where
	E: std::fmt::Display,
{
	fn err_string(self) -> Result<T, String> {
		self.map_err(|e| e.to_string())
	}
}

const DATE_FORMAT: &[FormatItem<'static>] = format_description!("[year]-[month]-[day]");
const DATETIME_FORMAT: &[FormatItem<'static>] =
	format_description!("[year]-[month]-[day] [hour]:[minute]:[second]");

impl Info {
	/// Gathers build-time information
	///
	/// This is not meant to be used directly under normal circumstances, but is public if you wish
	/// to build your own frontend for whatever reason. In that case, note that no effort has been
	/// made to make this usable outside of the build.rs environment.
	pub fn gather() -> Result<Self, String> {
		let build_date = Self::build_date()?;

		Ok(Self {
			crate_version: var("CARGO_PKG_VERSION").err_string()?,
			crate_features: Self::features(),
			build_date: build_date.format(DATE_FORMAT).err_string()?,
			build_datetime: build_date.format(DATETIME_FORMAT).err_string()?,

			#[cfg(feature = "git")]
			git: GitInfo::gather()
				.map_err(|e| {
					println!("cargo:warning=git info gathering failed: {e}");
				})
				.ok(),
			#[cfg(not(feature = "git"))]
			git: None,
		})
	}

	fn build_date() -> Result<OffsetDateTime, String> {
		if cfg!(feature = "reproducible") {
			if let Ok(date) = var("SOURCE_DATE_EPOCH") {
				if let Ok(date) = date.parse::<i64>() {
					return OffsetDateTime::from_unix_timestamp(date).err_string();
				}
			}
		}

		Ok(OffsetDateTime::now_utc())
	}

	fn features() -> Vec<String> {
		let mut features = Vec::new();

		for (key, _) in std::env::vars() {
			if let Some(stripped) = key.strip_prefix("CARGO_FEATURE_") {
				features.push(stripped.replace('_', "-").to_lowercase().clone());
			}
		}

		features
	}

	pub(crate) fn set_reruns(&self) {
		if cfg!(feature = "reproducible") {
			println!("cargo:rerun-if-env-changed=SOURCE_DATE_EPOCH");
		}

		if let Some(git) = &self.git {
			let git_head = git.git_root.join("HEAD");
			println!("cargo:rerun-if-changed={}", git_head.display());
		}
	}
}

/// Git repository information
#[derive(Debug, Clone)]
pub struct GitInfo {
	/// The absolute path to the git repository's data folder.
	///
	/// In a normal repository, this is `.git`, _not_ the index or working directory.
	pub git_root: PathBuf,

	/// The full hash of the current commit.
	///
	/// Note that this makes no effore to handle dirty working directories, so it may not be
	/// representative of the current state of the code.
	pub git_hash: String,

	/// The short hash of the current commit.
	///
	/// This is truncated to 8 characters.
	pub git_shorthash: String,

	/// The date of the current commit, in the format `YYYY-MM-DD`, at UTC.
	pub git_date: String,

	/// The datetime of the current commit, in the format `YYYY-MM-DD HH:MM:SS`, at UTC.
	pub git_datetime: String,
}

#[cfg(feature = "git")]
impl GitInfo {
	fn gather() -> Result<Self, String> {
		Self::gather_from(Path::new("."))
	}

	fn gather_from(start: &Path) -> Result<Self, String> {
		let git_root =
			Self::find_git_dir(start).ok_or_else(|| "no git repository found".to_string())?;

		let common_dir = Self::find_common_dir(&git_root);

		let hash = Self::resolve_head(&git_root, &common_dir)
			.ok_or_else(|| "could not resolve HEAD".to_string())?;

		let timestamp = Self::read_commit_timestamp(&common_dir, &hash)
			.ok_or_else(|| "could not read commit timestamp".to_string())?;

		let timestamp = OffsetDateTime::from_unix_timestamp(timestamp).err_string()?;

		Ok(Self {
			git_root: git_root.canonicalize().err_string()?,
			git_shorthash: hash.chars().take(8).collect(),
			git_hash: hash,
			git_date: timestamp.format(DATE_FORMAT).err_string()?,
			git_datetime: timestamp.format(DATETIME_FORMAT).err_string()?,
		})
	}

	fn find_git_dir(start: &Path) -> Option<PathBuf> {
		use std::fs;

		let mut current = start.canonicalize().ok()?;
		loop {
			let git_dir = current.join(".git");
			if git_dir.is_dir() {
				return Some(git_dir);
			}
			// In linked worktrees and submodules, .git is a file containing "gitdir: <path>", where
			// the path can be relative to the folder that the file is in
			if git_dir.is_file() {
				let content = fs::read_to_string(&git_dir).ok()?;
				if let Some(path) = content.strip_prefix("gitdir: ") {
					return Some(current.join(path.trim()));
				}
			}
			if !current.pop() {
				return None;
			}
		}
	}

	/// Finds the folder with the objects and branches.
	///
	/// A linked worktree has its own git dir, with its own `HEAD`, but shares most of the rest with
	/// the main worktree. Its `commondir` file has the path to that, which can be relative.
	fn find_common_dir(git_dir: &Path) -> PathBuf {
		std::fs::read_to_string(git_dir.join("commondir"))
			.map_or_else(|_| git_dir.to_owned(), |path| git_dir.join(path.trim()))
	}

	fn resolve_head(git_dir: &Path, common_dir: &Path) -> Option<String> {
		use std::fs;

		let head_content = fs::read_to_string(git_dir.join("HEAD")).ok()?;
		let head_content = head_content.trim();

		if let Some(ref_path) = head_content.strip_prefix("ref: ") {
			Self::resolve_ref(git_dir, common_dir, ref_path)
		} else {
			// Detached HEAD - direct commit hash
			Some(head_content.to_string())
		}
	}

	fn resolve_ref(git_dir: &Path, common_dir: &Path, ref_path: &str) -> Option<String> {
		use std::fs;

		// Try loose ref first. A few kinds are specific to a worktree, but branches are shared
		for dir in [git_dir, common_dir] {
			if let Ok(content) = fs::read_to_string(dir.join(ref_path)) {
				return Some(content.trim().to_string());
			}
		}

		// Try packed-refs
		let packed_refs = common_dir.join("packed-refs");
		if let Ok(content) = fs::read_to_string(&packed_refs) {
			for line in content.lines() {
				if line.starts_with('#') || line.starts_with('^') {
					continue;
				}
				let parts: Vec<_> = line.split_whitespace().collect();
				if parts.len() >= 2 && parts[1] == ref_path {
					return Some(parts[0].to_string());
				}
			}
		}

		None
	}

	fn read_commit_timestamp(git_dir: &Path, hash: &str) -> Option<i64> {
		// Try loose object first
		if let Some(timestamp) = Self::read_loose_commit_timestamp(git_dir, hash) {
			return Some(timestamp);
		}

		// Try packfiles
		Self::read_packed_commit_timestamp(git_dir, hash)
	}

	fn read_loose_commit_timestamp(git_dir: &Path, hash: &str) -> Option<i64> {
		use flate2::read::ZlibDecoder;
		use std::{fs, io::Read};

		let (prefix, suffix) = hash.split_at(2);
		let object_path = git_dir.join("objects").join(prefix).join(suffix);

		let compressed = fs::read(&object_path).ok()?;
		let mut decoder = ZlibDecoder::new(&compressed[..]);
		let mut decompressed = Vec::new();
		decoder.read_to_end(&mut decompressed).ok()?;

		Self::parse_commit_timestamp(&decompressed)
	}

	fn read_packed_commit_timestamp(git_dir: &Path, hash: &str) -> Option<i64> {
		use std::fs;

		let pack_dir = git_dir.join("objects").join("pack");
		let entries = fs::read_dir(&pack_dir).ok()?;

		// Parse the hash into bytes for comparison
		let hash_bytes = Self::hex_to_bytes(hash)?;

		for entry in entries.flatten() {
			let path = entry.path();
			if path.extension().and_then(|e| e.to_str()) == Some("idx") {
				if let Some(offset) = Self::find_object_in_index(&path, &hash_bytes) {
					let pack_path = path.with_extension("pack");
					if let Some(data) = Self::read_pack_object(&pack_path, offset) {
						return Self::parse_commit_timestamp(&data);
					}
				}
			}
		}

		None
	}

	fn hex_to_bytes(hex: &str) -> Option<[u8; 20]> {
		let mut bytes = [0u8; 20];
		if hex.len() != 40 {
			return None;
		}
		for (i, chunk) in hex.as_bytes().chunks(2).enumerate() {
			let s = std::str::from_utf8(chunk).ok()?;
			bytes[i] = u8::from_str_radix(s, 16).ok()?;
		}
		Some(bytes)
	}

	fn find_object_in_index(idx_path: &Path, hash: &[u8; 20]) -> Option<u64> {
		use std::{
			fs::File,
			io::{Read, Seek, SeekFrom},
		};

		let mut file = File::open(idx_p
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1185** (2026-12-01): **macOS: changing `Config::pathset` can miss an event on a root that stays watched**
  *Symptoms*: ### Watchexec version  watchexec library 8.4.4 at 3e5e4d4, using notify 8.2.0 from Cargo.lock.  ### OS and version (if applicable)  macOS 27.2.1, arm64.  ### Problem you're having  On macOS, watchexec's action handler can miss a file event if the application changes its watch list immediately after the file operation. One observed sequence was:  1. Watchexec and an independent reference watcher were both watching directory A. 2. The test deleted `A/file-14`. 3. Immediately after the deletion, the test called `Config::pathset` to change watchexec's watch list from `[A]` to `[A, B]`. 4. The reference watcher received the deletion. Watchexec's action handler did not receive it during the test.  A remained in the watch list throughout. An application maintaining a file index from these events could therefore keep an entry for a file that has already been deleted.  ### Expected behavior  I would expect adding or removing B to preserve pending events for A. If continuity cannot be guaranteed, I would expect a way for the application to determine when A needs to be rescanned.  ### Steps to reproduce  At commit `3e5e4d4`, extract the attached `reconfigure_probe.rs` into `crates/lib/examples/`. From the repository root, I ran:  ```sh cargo run --locked -p watchexec --example reconfigure_probe -- wx "$PWD" "$PWD" ```  The probe creates two temporary directories under the supplied parents and waits until both watchers have received a marker event in A. It then creates and deletes 80 fil

- **Issue #1131** (2026-10-05): **Watching "jj log" with "less" as pager shows no output without "--wrap-process=none"**
  *Symptoms*: ### Watchexec version  watchexec 2.7.3 (2026-09-30) +pid1  ### OS and version (if applicable)  Debian 13.7 (aka. Trixie, slim)  ### Problem you're having  ## Setup  Start with a git repo and JJ (the Jujutsu VCS tool) installed. To set up something minimal and repeatable, I did this in a Debian/Rust container with:  ```console $ podman run --rmi --rm -it docker.io/rust:1.98.1-slim-trixie ```  Then I ran the following setup commands:  ```bash export DEBIAN_FRONTEND=noninteractive apt-get update -y -q apt-get -y -q --no-install-recommends install git less  cargo install --locked jj-cli watchexec-cli  mkdir ~/watchexec-test cd ~/watchexec-test jj git clone https://github.com/watchexec/watchexec.git . ```  ## Repro  (The attached log file starts from here and is just console output, not via `--log-file`, because there were multiple commands. I'd usually use `--clear --quiet` but have omitted those to keep the output.)  In the repository directory, if I do:  ```console $ watchexec -vvv --restart --wrap-process=none --shell=none --watch=.jj/repo --watch=. jj log ```  ...I see the `jj log` output as expected.  If I do:  ```console $ watchexec -vvv --restart --shell=none --watch=.jj/repo --watch=. jj log ```  There is no log output, and using <kbd>CTRL</kbd>-<kbd>C</kbd> to stop watching uses the 10s delay.  If I disable the pager in JJ, I see the output again:  ```console $ watchexec -vvv --restart --shell=none --watch=.jj/repo --watch=. jj log --no-pager ```  It might just be that c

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

### Incident Patch 1: `82125dad` (2026-12-29)
**Commit Message**: fix(lib): don't lose FSEvents events when the pathset changes just after a file is created

A path waiting to be looked at counted as one that had failed, so changing the pathset meanwhile replaced the watcher. The new one starts from now, and loses what the previous one had yet to deliver.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `crates/lib/CHANGELOG.md` (modified, +1/-0)
```diff
@@ -8,6 +8,7 @@
 - Add `Config::fs_every_event` to limit the memory that large bursts of changes take, when it only matters that something changed.
 - Fix: report files created in a new directory before it's watched, and files changed while the initial watches are being added, on platforms where each directory is watched separately.
 - Fix: skip a path which we aren't allowed to watch without recreating the watcher, and try it again when its permissions change.
+- Fix: keep the `FSEvents` watcher when the pathset changes while a new file is still being looked at, instead of losing pending events.
 ## v8.5.1 (2026-12-28)
 - Fix: ignore path events without a file event kind when reporting environment variables.
 - Fix: keep the `FSEvents` watcher when the pathset changes, preserving pending events on roots which stay watched ([#1185](https://github.com/watchexec/watchexec/issues/1185))
```

**File**: `crates/lib/src/sources/fs.rs` (modified, +8/-4)
```diff
@@ -136,14 +136,14 @@ const fn recursion_strategy(kind: notify::WatcherKind) -> RecursionStrategy {
 const fn strategy_requires_recreation(
 	strategy: RecursionStrategy,
 	roots_changed: bool,
-	needs_retry: bool,
+	needs_new_watcher: bool,
 ) -> bool {
 	match strategy {
 		RecursionStrategy::PerDirectory => false,
 		// Keep the watcher when the roots change: a new one would start from now, and lose the
 		// events that the previous one had yet to deliver for the roots which stay.
-		RecursionStrategy::RecursiveRoots => needs_retry,
-		RecursionStrategy::NotifyOwned => roots_changed || needs_retry,
+		RecursionStrategy::RecursiveRoots => needs_new_watcher,
+		RecursionStrategy::NotifyOwned => roots_changed || needs_new_watcher,
 	}
 }
 
@@ -422,10 +422,14 @@ impl WorkerState {
 			self.retained_generations.clear();
 		}
 		let needs_retry = self.recursor.as_ref().map_or(false, Recursor::needs_retry);
+		let needs_new_watcher = self
+			.recursor
+			.as_ref()
+			.map_or(false, Recursor::needs_new_watcher);
 		let recreate = self.applied.is_none()
 			|| watcher_changed
 			|| options_changed
-			|| strategy_requires_recreation(strategy, roots_changed, needs_retry);
+			|| strategy_requires_recreation(strategy, roots_changed, needs_new_watcher);
 
 		self.applied = Some(AppliedConfig {
 			pathset: normalized_pathset,
```

**File**: `crates/lib/src/sources/fs/recursor.rs` (modified, +22/-1)
```diff
@@ -474,10 +474,17 @@ impl Recursor {
 	}
 
 	pub(super) fn needs_retry(&self) -> bool {
+		self.needs_new_watcher() || !self.retry_candidates.is_empty()
+	}
+
+	/// Whether something failed that a new watcher could fix, if the backend can't be kept.
+	///
+	/// This leaves out candidates. They're also in `retry_candidates` while they're queued, and
+	/// aren't registered with the backends that this matters to, which only watch the roots.
+	pub(super) fn needs_new_watcher(&self) -> bool {
 		// Coverage which is still queued hasn't failed, and doesn't need a new watcher.
 		(self.coverage_pending && !self.coverage_work_pending)
 			|| !self.retry_roots.is_empty()
-			|| !self.retry_candidates.is_empty()
 			|| !self.replay_desired.is_empty()
 			|| self.resource_latched
 	}
@@ -4266,6 +4273,20 @@ mod tests {
 		assert!(!recursor.needs_retry());
 	}
 
+	#[test]
+	fn fsevents_a_queued_candidate_does_not_need_a_new_watcher() {
+		let (mut recursor, _backend, scanner) =
+			fixture_with_backend_kind(notify::WatcherKind::Fsevent);
+		directory(&scanner, "/root");
+		recursor.reconcile(&[WatchedPath::recursive("/root")], filter([]));
+		drain(&mut recursor);
+
+		// The pathset can change before the new file has been looked at.
+		recursor.topology_create("/root/file".into());
+		assert!(recursor.has_work());
+		assert!(!recursor.needs_new_watcher());
+	}
+
 	#[test]
 	fn fsevents_a_failed_removal_rebuilds_the_backend() {
 		let (mut recursor, backend, scanner) =
```

---

### Incident Patch 2: `be6862c5` (2026-12-29)
**Commit Message**: fix(cli): don't run again for changes that a run already covers (#1266)

**File**: `crates/cli/src/config.rs` (modified, +133/-51)
```diff
@@ -7,7 +7,7 @@ use std::{
 	fs::File,
 	io::{IsTerminal, Write},
 	iter::once,
-	mem::take,
+	mem::{replace, take},
 	path::Path,
 	process::{ExitCode, Stdio},
 	sync::{
@@ -319,9 +319,10 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 			.collect(),
 	);
 
-	let queued = Arc::new(AtomicBool::new(false));
-	// In the queue mode, events that no run has been told about yet.
-	let untold = Arc::new(Mutex::new(Vec::<Event>::new()));
+	let changes = Arc::new(Mutex::new(Changes::default()));
+	// Only in the modes where every change leads to a run, and if runs are told about them.
+	let keep_events = matches!(on_busy, OnBusyUpdate::Queue | OnBusyUpdate::Restart)
+		&& !matches!(emit_events_to, EmitEvents::None);
 	let quit_again = Arc::new(AtomicU8::new(0));
 	let paused = Arc::new(AtomicBool::new(false));
 	let should_quit = Arc::new(AtomicBool::new(false));
@@ -332,8 +333,7 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 		let add_envs = add_envs.clone();
 		let command = command.clone();
 		let state = state.clone();
-		let queued = queued.clone();
-		let untold = untold.clone();
+		let changes = changes.clone();
 		let quit_again = quit_again.clone();
 		let paused = paused.clone();
 		let should_quit = should_quit.clone();
@@ -346,7 +346,6 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 
 				let add_envs = add_envs.clone();
 				let command = command.clone();
-				let queued = queued.clone();
 				let quit_again = quit_again.clone();
 				let paused = paused.clone();
 				let should_quit = should_quit.clone();
@@ -358,13 +357,13 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 				let events = action.events.clone();
 				job.set_spawn_hook({
 					let state = state.clone();
-					let untold = untold.clone();
+					let changes = changes.clone();
 					let initial_display = initial_display.clone();
 					move |command, _| {
 						let add_envs = add_envs.clone();
 						let state = state.clone();
-						// A queued run stands for every action since the last one started.
-						let untold = take(&mut *untold.lock().unwrap());
+						// A run stands for every action since the last one started.
+						let untold = changes.lock().unwrap().starts();
 						let events = if untold.is_empty() {
 							events.clone()
 						} else {
@@ -677,9 +676,10 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 				show_events();
 				state.rerun_timer.cancel();
 
-				if matches!(on_busy, OnBusyUpdate::Queue) {
-					untold.lock().unwrap().extend(action.events.iter().cloned());
-				}
+				changes
+					.lock()
+					.unwrap()
+					.add(if keep_events { &action.events } else { &[] });
 
 				if let Some(delay) = delay_run {
 					trace!("delaying run by sleeping inside the job");
@@ -695,15 +695,23 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 					let job = job.clone();
 					let should_quit = should_quit.clone();
 					let state = state.clone();
+					let changes = changes.clone();
 					move |context| {
 						let job = job.clone();
+						let changes = changes.clone();
 						let should_quit = should_quit.clone();
 						let state = state.clone();
 						let is_running = matches!(context.current, CommandState::Running { .. });
 						Box::new(async move {
 							let innerjob = job.clone();
 							let should_quit = should_quit.clone();
 							let state = state.clone();
+							let starts_another = !is_running
+								|| matches!(on_busy, OnBusyUpdate::Queue | OnBusyUpdate::Restart);
+							if starts_another && !changes.lock().unwrap().need_a_run() {
+								debug!("a run that started since, or is about to, covers this");
+								return;
+							}
 							if is_running {
 								trace!(?on_busy, "job is running, decide what to do");
 								match on_busy {
@@ -720,7 +728,9 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 										job.run({
 											let should_quit = should_quit.clone();
 											let state = state.clone();
+											let changes = changes.clone();
 											move |context| {
+												changes.lock().unwrap().tried_to_start();
 												clear_screen(true);
 												setup_process(
 													innerjob.clone(),
@@ -742,7 +752,9 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 										job.run({
 											let should_quit = should_quit.clone();
 											let state = state.clone();
+											let changes = changes.clone();
 											move |context| {
+												changes.lock().unwrap().tried_to_start();
 												clear_screen(true);
 												setup_process(
 													innerjob.clone(),
@@ -758,44 +770,37 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 									}
 									OnBusyUpdate::Queue => {
 										let job = job.clone();
-										let already_queued =
-											queued.fetch_or(true, Ordering::SeqCst);
-										if already_queued {
-											debug!("next
```

**File**: `crates/cli/tests/queue.rs` (modified, +38/-0)
```diff
@@ -52,3 +52,41 @@ async fn a_queued_run_is_told_about_every_change_since_the_last() {
 		.collect();
 	assert_eq!(told, BTreeSet::from(["one", "two", "three"]));
 }
+
+#[tokio::test]
+async fn changes_during_a_slow_restart_lead_to_one_run() {
+	let dir = tempfile::tempdir().unwrap();
+	let watched = dir.path().join("watched");
+	let log = dir.path().join("log");
+	fs::create_dir(&watched).unwrap();
+	let _child = Command::new(env!("CARGO_BIN_EXE_watchexec"))
+		.current_dir(dir.path())
+		.args(["--restart", "--emit-events-to=file"])
+		.args(["--watch", "watched", "-n", "--", "sh", "-c"])
+		.arg(
+			"trap 'sleep 1; exit' TERM; echo start >>log; cat $WATCHEXEC_EVENTS_FILE >>log; \
+			for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15; do sleep 0.1; done; echo end >>log",
+		)
+		.stderr(fs::File::create(dir.path().join("stderr")).unwrap())
+		.kill_on_drop(true)
+		.spawn()
+		.unwrap();
+	wait_for(&log, "start", 1).await;
+
+	// While the first run is stopping, and far enough apart to be separate actions.
+	for name in ["one", "two", "three"] {
+		fs::write(watched.join(name), "").unwrap();
+		sleep(Duration::from_millis(150)).await;
+	}
+
+	let log = wait_for(&log, "end", 1).await;
+	let told: BTreeSet<_> = log
+		.lines()
+		.filter_map(|line| line.rsplit_once("/watched/"))
+		.map(|(_, name)| name)
+		.collect();
+	assert_eq!(told, BTreeSet::from(["one", "two", "three"]));
+	// Including runs that are stopped before they write anything.
+	let stderr = fs::read_to_string(dir.path().join("stderr")).unwrap();
+	assert_eq!(stderr.matches("[Running: ").count(), 2, "{stderr}");
+}
```

---

### Incident Patch 3: `a1383808` (2026-12-29)
**Commit Message**: fix(cli): don't run again for changes that a run already covers

With --restart, changes that arrived while the command was being stopped each
restarted it again, even though the next run had started after all of them. Those
runs were killed and repeated for nothing, and told about the last changes only,
so the others could be lost.

Start one run for all the changes before it, tell it about each, and only start
another for changes since. The queue mode already did so for a running command.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `crates/cli/src/config.rs` (modified, +133/-51)
```diff
@@ -7,7 +7,7 @@ use std::{
 	fs::File,
 	io::{IsTerminal, Write},
 	iter::once,
-	mem::take,
+	mem::{replace, take},
 	path::Path,
 	process::{ExitCode, Stdio},
 	sync::{
@@ -319,9 +319,10 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 			.collect(),
 	);
 
-	let queued = Arc::new(AtomicBool::new(false));
-	// In the queue mode, events that no run has been told about yet.
-	let untold = Arc::new(Mutex::new(Vec::<Event>::new()));
+	let changes = Arc::new(Mutex::new(Changes::default()));
+	// Only in the modes where every change leads to a run, and if runs are told about them.
+	let keep_events = matches!(on_busy, OnBusyUpdate::Queue | OnBusyUpdate::Restart)
+		&& !matches!(emit_events_to, EmitEvents::None);
 	let quit_again = Arc::new(AtomicU8::new(0));
 	let paused = Arc::new(AtomicBool::new(false));
 	let should_quit = Arc::new(AtomicBool::new(false));
@@ -332,8 +333,7 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 		let add_envs = add_envs.clone();
 		let command = command.clone();
 		let state = state.clone();
-		let queued = queued.clone();
-		let untold = untold.clone();
+		let changes = changes.clone();
 		let quit_again = quit_again.clone();
 		let paused = paused.clone();
 		let should_quit = should_quit.clone();
@@ -346,7 +346,6 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 
 				let add_envs = add_envs.clone();
 				let command = command.clone();
-				let queued = queued.clone();
 				let quit_again = quit_again.clone();
 				let paused = paused.clone();
 				let should_quit = should_quit.clone();
@@ -358,13 +357,13 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 				let events = action.events.clone();
 				job.set_spawn_hook({
 					let state = state.clone();
-					let untold = untold.clone();
+					let changes = changes.clone();
 					let initial_display = initial_display.clone();
 					move |command, _| {
 						let add_envs = add_envs.clone();
 						let state = state.clone();
-						// A queued run stands for every action since the last one started.
-						let untold = take(&mut *untold.lock().unwrap());
+						// A run stands for every action since the last one started.
+						let untold = changes.lock().unwrap().starts();
 						let events = if untold.is_empty() {
 							events.clone()
 						} else {
@@ -677,9 +676,10 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 				show_events();
 				state.rerun_timer.cancel();
 
-				if matches!(on_busy, OnBusyUpdate::Queue) {
-					untold.lock().unwrap().extend(action.events.iter().cloned());
-				}
+				changes
+					.lock()
+					.unwrap()
+					.add(if keep_events { &action.events } else { &[] });
 
 				if let Some(delay) = delay_run {
 					trace!("delaying run by sleeping inside the job");
@@ -695,15 +695,23 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 					let job = job.clone();
 					let should_quit = should_quit.clone();
 					let state = state.clone();
+					let changes = changes.clone();
 					move |context| {
 						let job = job.clone();
+						let changes = changes.clone();
 						let should_quit = should_quit.clone();
 						let state = state.clone();
 						let is_running = matches!(context.current, CommandState::Running { .. });
 						Box::new(async move {
 							let innerjob = job.clone();
 							let should_quit = should_quit.clone();
 							let state = state.clone();
+							let starts_another = !is_running
+								|| matches!(on_busy, OnBusyUpdate::Queue | OnBusyUpdate::Restart);
+							if starts_another && !changes.lock().unwrap().need_a_run() {
+								debug!("a run that started since, or is about to, covers this");
+								return;
+							}
 							if is_running {
 								trace!(?on_busy, "job is running, decide what to do");
 								match on_busy {
@@ -720,7 +728,9 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 										job.run({
 											let should_quit = should_quit.clone();
 											let state = state.clone();
+											let changes = changes.clone();
 											move |context| {
+												changes.lock().unwrap().tried_to_start();
 												clear_screen(true);
 												setup_process(
 													innerjob.clone(),
@@ -742,7 +752,9 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 										job.run({
 											let should_quit = should_quit.clone();
 											let state = state.clone();
+											let changes = changes.clone();
 											move |context| {
+												changes.lock().unwrap().tried_to_start();
 												clear_screen(true);
 												setup_process(
 													innerjob.clone(),
@@ -758,44 +770,37 @@ pub fn make_config(args: &Args, state: &State) -> Result<Config> {
 									}
 									OnBusyUpdate::Queue => {
 										let job = job.clone();
-										let already_queued =
-											queued.fetch_or(true, Ordering::SeqCst);
-										if already_queued {
-											debug!("next
```

**File**: `crates/cli/tests/queue.rs` (modified, +38/-0)
```diff
@@ -52,3 +52,41 @@ async fn a_queued_run_is_told_about_every_change_since_the_last() {
 		.collect();
 	assert_eq!(told, BTreeSet::from(["one", "two", "three"]));
 }
+
+#[tokio::test]
+async fn changes_during_a_slow_restart_lead_to_one_run() {
+	let dir = tempfile::tempdir().unwrap();
+	let watched = dir.path().join("watched");
+	let log = dir.path().join("log");
+	fs::create_dir(&watched).unwrap();
+	let _child = Command::new(env!("CARGO_BIN_EXE_watchexec"))
+		.current_dir(dir.path())
+		.args(["--restart", "--emit-events-to=file"])
+		.args(["--watch", "watched", "-n", "--", "sh", "-c"])
+		.arg(
+			"trap 'sleep 1; exit' TERM; echo start >>log; cat $WATCHEXEC_EVENTS_FILE >>log; \
+			for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15; do sleep 0.1; done; echo end >>log",
+		)
+		.stderr(fs::File::create(dir.path().join("stderr")).unwrap())
+		.kill_on_drop(true)
+		.spawn()
+		.unwrap();
+	wait_for(&log, "start", 1).await;
+
+	// While the first run is stopping, and far enough apart to be separate actions.
+	for name in ["one", "two", "three"] {
+		fs::write(watched.join(name), "").unwrap();
+		sleep(Duration::from_millis(150)).await;
+	}
+
+	let log = wait_for(&log, "end", 1).await;
+	let told: BTreeSet<_> = log
+		.lines()
+		.filter_map(|line| line.rsplit_once("/watched/"))
+		.map(|(_, name)| name)
+		.collect();
+	assert_eq!(told, BTreeSet::from(["one", "two", "three"]));
+	// Including runs that are stopped before they write anything.
+	let stderr = fs::read_to_string(dir.path().join("stderr")).unwrap();
+	assert_eq!(stderr.matches("[Running: ").count(), 2, "{stderr}");
+}
```

#### Recent Merged Pull Requests:
- **PR #1271** (2026-12-30): fix(bosion): find git info in linked worktrees and submodules (@Sprayer115)
- **PR #1270** (2026-12-30): feat(ignore-files): read the ignore files of Mercurial, Bazaar, Darcs, and Fossil (@passcod)
- **PR #1269** (2026-12-30): fix(supervisor): wait for the whole process group when stopping a command (@passcod)
- **PR #1268** (2026-12-30): feat(ignore-files): read ignore files with gix-ignore, like Git does (@passcod)
- **PR #1267** (2026-12-30): fix(ignore-files): find all ignore files (@passcod)
- **PR #1266** (2026-12-29): fix(cli): don't run again for changes that a run already covers (@passcod)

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

## X. lib): don't lose FSEvents events when the pathset changes just after a file is c

**RULE**:
When implementing operations in `crates/lib/CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in watchexec/watchexec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `82125dad`: lib): don't lose FSEvents events when the pathset changes just after a file is created. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/lib/CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Fix: keep the `FSEvents` watcher when the pathset changes while a new file is still being looked at, instead of losing pending events.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `82125dad` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
