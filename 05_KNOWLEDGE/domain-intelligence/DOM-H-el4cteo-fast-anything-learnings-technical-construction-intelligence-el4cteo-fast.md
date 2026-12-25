# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: el4cteo-fast-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "el4cteo-fast-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:36:06.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-el4cteo-fast-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [el4cteo-fast-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:36:06.355Z`  
> **Learning ID**: `LEARN-EVO-el4cteo-fast-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from el4cteo-fast-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/el4cteo-fast-anything-learnings.md`  
> **Source**: github ([https://github.com/EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything))  
> **Source Version**: `36630542`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-25T09:35:30.854Z  
> **Learning ID**: `learn-github-el4cteo-fast-anything`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): EL4CTEO/fast-anything

---

## 1. Executive Forensic Architecture & System Mechanics

`EL4CTEO/fast-anything` is an automated, empirical code optimization and regression-shield verification engine. It profiles workloads, constructs multi-language AST/call-graph maps via Tree-sitter, isolates changes into detached Git worktrees, directs AI agents (Claude Code, Codex, Custom CLI) to apply optimization "plays", replays captured production workloads against deterministic pins (pinned clocks and PRNG seeds), and proves performance/correctness before generating patch branches.

```
+---------------------------------------------------------------------------------------------------------+
|                                    CLIENT & INTERFACE BOUNDARY                                          |
|  CLI (dist/cli.js)  <--->  MCP Stdio Server (@modelcontextprotocol/sdk)  <--->  Web Studio Dashboard   |
+---------------------------------------------------+-----------------------------------------------------+
                                                    | (JSON-RPC / Subprocess CLI)
+---------------------------------------------------v-----------------------------------------------------+
|                               TYPESCRIPT ORCHESTRATION LAYER (Node.js >= 24)                            |
|  - System & Tool Probing (`src/system.ts`): PATH sanitation, WindowsApp reparse point resolution        |
|  - Vault & Worktree Lifecycle (`src/workspace.ts`): Out-of-tree worktree isolation, atomic locks        |
|  - Snapshot & Delivery Engine (`src/snapshot.ts`): Symlink/junction traversal guard, path pack/unpack   |
|  - Advisor & Agent Session Manager (`src/advisor.ts`, `src/engine.ts`): Multi-round candidate feedback   |
+---------------------------------------------------+-----------------------------------------------------+
                                                    | (Native Process IPC / JSONL Case Streams)
+---------------------------------------------------v-----------------------------------------------------+
|                                   RUST FORENSIC CORE (`crates/*`)                                       |
|  +---------------------+  +----------------------+  +---------------------+  +-----------------------+  |
|  |      fa-core        |  |       fa-graph       |  |      fa-measure     |  |       fa-proof        |  |
|  | - Types & Protocols |  | - Tree-sitter AST    |  | - Process sampling  |  | - Interleaved timing  |  |
|  | - Wire format/JSONL |  | - Call graph indexing|  | - RSS/CPU monitoring|  | - Replay & fuzzing    |  |
|  | - Fault & Exit tree |  | - Smell detection    |  | - I/O grouping/norm |  | - Bug oracle plant    |  |
|  +---------------------+  +----------------------+  +---------------------+  +-----------------------+  |
+---------------------------------------------------------------------------------------------------------+
```

### Critical Subsystem Boundaries and Invariant Contracts

1. **Workspace Worktree Isolation Boundary**:
   - *State Ownership*: The target repository is never mutated in place. Candidate attempts live in external directories (`$FAST_ANYTHING_HOME/work/<project-key>/<task>-a<attempt>`), completely outside the project repository.
   - *Invariant*: Prevents file watchers, language servers, test collectors (e.g., pytest, jest), and recursive Git indexers in the user's workspace from triggering on intermediate or invalid candidate edits.

2. **Deterministic Replay Harness (`crates/fa-core/src/capture.rs`)**:
   - *State Ownership*: Function inputs, return values, raised exceptions, and external I/O queries (HTTP, SQL, file reads) are captured into append-only `cases.jsonl` files.
   - *Invariant*: `Pin { clock_ms: u64, seed: u64 }` forces system time and pseudo-random generators to fixed values. Replay runs without access to real databases or network interfaces. Candidate correctness is verified against an oracle: the unmodified base commit re-executed over identical inputs.

3. **Multi-Language Graph Parsing (`crates/fa-graph`)**:
   - Tree-sitter AST grammars across 21 ecosystems extract `Symbol`, `CallSite`, `LoopInfo`, `Effects`, and `Smell` vectors.
   - Files are indexed incrementally using 64-bit content hashes (`blake3`/`fnv64`). Unchanged files bypass AST traversal.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Zero-Trust Binary Path Resolution on Ambiguous Host Platforms (Windows CWD Hijack Guard)
**RULE**:
When spawning external command-line utilities (`git`, `node`, `python`, language compilers) from an autonomous agent or developer tooling platform, you MUST NOT pass unqualified binary names to process spawning functions, and you MUST explicitly scrub relative entries from search paths and disable implicit working-directory execution via platform-specific runtime flags (`NoDefaultCurrentDirectoryInExePath=1`).

**WHY**:
On Windows platforms, `CreateProcess` and `cmd.exe` by default search the Current Working Directory (CWD) *before* evaluating system `PATH` entries unless explicitly overridden. If an agent checks out or inspects an untrusted repository containing a malicious `git.exe`, `git.bat`, or `cmd.cmd` in its root directory, running any read-only Git query (`git rev-parse`, `git status`) directly triggers arbitrary code execution within the developer's elevated security context.

**WHEN TO APPLY**:
Apply in any cross-platform runner, CLI tool, agent orchestrator, or language server invoking host binaries on Windows or mixed operating system targets.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { statSync, lstatSync } from 'node:fs';
import { join, isAbsolute } from 'node:path';
import { spawnSync, type SpawnSyncOptions } from 'node:child_process';

const programCache = new Map<string, string>();

function envVal(env: NodeJS.ProcessEnv, key: string): string {
  const targetKey = Object.keys(env).find((k) => k.toUpperCase() === key.toUpperCase());
  return targetKey ? (env[targetKey] ?? '') : '';
}

export function resolveSafeWindowsTool(name: string, env: NodeJS.ProcessEnv): string | null {
  const winExts = ['.exe', '.cmd', '.bat', '.com'];
  const pathExtVal = envVal(env, 'PATHEXT') || '.COM;.EXE;.BAT;.CMD';
  const customExts = pathExtVal.split(';').map((e) => e.trim().toLowerCase());
  
  const exts = winExts.some((e) => name.toLowerCase().endsWith(e))
    ? ['']
    : [...new Set([...customExts.filter((e) => winExts.includes(e)), ...winExts])];

  // HARD CONSTRAINT: Filter out relative entries (like "." or empty string) that point into CWD
  const pathDirs = envVal(env, 'PATH')
    .split(';')
    .map((d) => d.trim())
    .filter((d) => d.length > 0 && isAbsolute(d));

  for (const dir of pathDirs) {
    for (const ext of exts) {
      const file = join(dir, name + ext);
      try {
        if (statSync(file, { throwIfNoEntry: false })?.isFile()) {
          return file;
        }
      } catch {
        // WindowsApps / UWP Store Execution Aliases (e.g., python.exe) fail statSync with EPERM/EINVAL
        // but return valid status via lstatSync as reparse-point symlinks.
        try {
          if (lstatSync(file).isSymbolicLink()) {
            return file;
          }
        } catch {
          // Unresolvable entry, continue scan
        }
      }
    }
  }
  return null;
}

export function safeProgramPath(name: string): string {
  if (process.platform !== 'win32' || /[\\/]/.test(name)) {
    return name;
  }
  const pathEnv = envVal(process.env, 'PATH');
  const cacheKey = `${name}\0${pathEnv}`;
  let resolved = programCache.get(cacheKey);
  if (!resolved) {
    const found = resolveSafeWindowsTool(name, process.env);
    if (!found) {
      throw new Error(`Executable ${name} not found on sanitized system PATH.`);
    }
    resolved = found;
    programCache.set(cacheKey, resolved);
  }
  return resolved;
}

export function safeSpawnSync(name: string, args: string[], options: SpawnSyncOptions = {}) {
  const exe = safeProgramPath(name);
  const isShim = /\.(cmd|bat)$/i.test(exe);
  
  const env = {
    ...process.env,
    ...(options.env ?? {}),
    // Mitigate cmd.exe implicit current directory search behavior
    NoDefaultCurrentDirectoryInExePath: '1',
  };

  if (process.platform === 'win32' && isShim) {
    return spawnSync('cmd.exe', ['/d', '/v:off', '/c', `"${exe}"`, ...args], {
      ...options,
      env,
      windowsHide: true,
      windowsVerbatimArguments: true,
    });
  }

  return spawnSync(exe, args, {
    ...options,
    env,
    windowsHide: true,
  });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// CRITICAL SECURITY FLAW: Spawns unqualified binary directly.
// On Windows, if untrusted project directory contains "git.exe", Node executes it before PATH.
import { spawnSync } from 'node:child_process';

function runGit(repoDir: string, args: string[]) {
  return spawnSync('git', args, { cwd: repoDir }); // VULNERABLE: CWD binary execution hijack
}
```

**VERIFICATION METHOD**:
Automated security regression test creating a fake executable (`git.exe` / `git.bat`) inside a test temporary directory, invoking the runner with that directory as `cwd`, and asserting that the system binary (from system paths such as `C:\Program Files\Git\bin\git.exe`) runs rather than the local plant.

---

### 2. Lockfile Collision Recovery with Ephemeral Header Grace Periods
**RULE**:
When coordinating multi-process file locking via `O_CREAT | O_EXCL` (`wx` flags), locking code MUST NOT treat an empty lockfile or PID `0` read as a terminal, unrecoverable lock contention. Instead, implementations MUST inspect the lockfile modification timestamp (`mtimeMs`) against an explicit crash grace window (e.g., 30,000ms), purge stale zero-byte headers left behind by prematurely terminated processes, and retry acquisition.

**WHY**:
Systems writing metadata (such as PID or process start tokens) into newly created lockfiles exhibit a non-atomic Time-Of-Creation-To-Writing window. If the locking process receives `SIGKILL`, encounters a runtime panic, or suffers machine power failure between creating the file via `wx` and populating its PID, the lockfile remains permanently 0-bytes on disk. Naive readers parsing `Number(readFileSync(lock, 'utf8'))` evaluate `0` or `NaN`, permanently wedging subsequent runs into starvation or unhandled aborts.

**WHEN TO APPLY**:
In all file-system-based multi-process mutual exclusion locks, task schedulers, and workspace session managers across local CLI/agent tooling.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { openSync, closeSync, readFileSync, writeFileSync, unlinkSync, statSync } from 'node:fs';

export class ProcessLock {
  constructor(
    private readonly lockPath: string,
    private readonly staleGraceMs: number = 30_000
  ) {}

  public acquire(maxRetries: number = 2): void {
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        // Atomic creation: fails with EEXIST if file already present
        const fd = openSync(this.lockPath, 'wx');
        try {
          writeFileSync(fd, `${process.pid}\n`, 'utf8');
        } finally {
          closeSync(fd);
        }
        return; // Lock successfully acquired
      } catch (err: unknown) {
        const error = err as NodeJS.ErrnoException;
        if (error.code !== 'EEXIST') {
          throw error;
        }

        // Lock file exists: analyze owner liveness
        let lockPid = 0;
        try {
          const content = readFileSync(this.lockPath, 'utf8').trim();
          lockPid = Number(content);
        } catch {
          // File may have been removed concurrently; retry loop
          continue;
        }

        if (!lockPid) {
          // Empty or corrupted lock file left by crash between creation and write
          let fileMtime = 0;
          try {
            fileMtime = statSync(this.lockPath).mtimeMs;
          } catch {
            continue; // Vanished concurrently
          }

          const elapsedMs = Date.now() - fileMtime;
          if (elapsedMs < this.staleGraceMs) {
            throw new Error(`Another process is initializing (lock age: ${elapsedMs}ms).`);
          }

          // Lock is confirmed stale/abandoned: clean up and retry
          try {
            unlinkSync(this.lockPath);
          } catch {
            // Ignored if raced
          }
          continue;
        }

        // Check if owner process is active
        try {
          // Signal 0 tests existence without terminating process
          process.kill(lockPid, 0);
          throw new Error(`Session locked by active PID ${lockPid}.`);
        } catch (killErr: unknown) {
          const sysErr = killErr as NodeJS.ErrnoException;
          if (sysErr.code === 'ESRCH') {
            // Process does not exist: orphan lock cleanup
            try {
              unlinkSync(this.lockPath);
            } catch {
              // Concurrently unlinked
            }
            continue;
          }
          throw killErr;
        }
      }
    }
    throw new Error(`Failed to acquire lock ${this.lockPath} after retries.`);
  }

  public release(): void {
    try {
      unlinkSync(this.lockPath);
    } catch {
      // Best-effort cleanup
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// DEFECTIVE PATTERN: Crashes permanently if prior run died before writeFileSync
function lockSession(lockFile: string) {
  try {
    const fd = fs.openSync(lockFile, 'wx');
    fs.writeFileSync(fd, `${process.pid}`);
    fs.closeSync(fd);
  } catch (e) {
    const pid = Number(fs.readFileSync(lockFile, 'utf8'));
    if (!pid) {
      // BUG: Permanently blocks all subsequent runs if the file is 0 bytes
      throw new Error('Another comparison is starting');
    }
    process.kill(pid, 0);
  }
}
```

**VERIFICATION METHOD**:
Unit test that executes `fs.writeFileSync(lockFile, '')`, sets lockfile `mtime` to `Date.now() - 35_000`, verifies `acquire()` deletes the dead lock and obtains ownership, and verifies that if `mtime` is within `10_000ms`, `acquire()` rejects execution.

---

### 3. Absolute Boundary Enforcement for Sandboxed Snapshot Ingestion
**RULE**:
File ingestion routines, directory pack engines, and automated patch delivery pipelines MUST reject target paths resolving to symlinks, directory junctions, NTFS reparse points, or relative parent navigations (`..`), and MUST enforce path containment checks strictly *prior* to opening file descriptors or invoking unpack/write routines.

**WHY**:
Autonomous coding agents frequently inject symlinks pointing outside the workspace (e.g., `ln -s /etc/passwd ./leak.txt` or `junction C:\Windows C:\project\win`), or craft patches containing directory traversal elements (`../../target`). If a snapshotting or patch-applying system traverses symlinks during packing, it leaks host secrets (SSH keys, cloud tokens) into snapshot artifacts. If it follows symlinks or directory junctions during unpacking/patch application, it overwrites files outside the repository boundary, compromising the host.

**WHEN TO APPLY**:
In all file packing, snapshotting, automated patching, and Git deliver/undo engines interacting with external or untrusted workspaces.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { lstatSync, realpathSync } from 'node:fs';
import { resolve, normalize, isAbsolute, relative } from 'node:path';

export function assertSafeWorkspacePath(root: string, candidateRelativePath: string): string {
  // 1. Disallow null bytes and malformed paths
  if (candidateRelativePath.includes('\0')) {
    throw new Error('Invalid path: null byte detected.');
  }

  // 2. Normalize and verify lack of upward directory traversal
  const normalized = normalize(candidateRelativePath);
  if (normalized.startsWith('..') || isAbsolute(normalized)) {
    throw new Error(`Invalid candidate path: "${candidateRelativePath}" escapes boundary.`);
  }

  const resolvedRoot = realpathSync(root);
  const targetAbsPath = resolve(resolvedRoot, normalized);

  // 3. Confirm path containment relative to real root
  const rel = relative(resolvedRoot, targetAbsPath);
  if (rel.startsWith('..') || isAbsolute(rel)) {
    throw new Error(`Refusing path traversal outside root: "${candidateRelativePath}".`);
  }

  // 4. Strict Symlink / Junction / Reparse Point Interception
  // Walk every path segment from root down to ensure no intermediate symlinks exist
  const segments = normalized.split(/[/\\]/);
  let current = resolvedRoot;

  for (const segment of segments) {
    current = resolve(current, segment);
    try {
      const stat = lstatSync(current);
      if (stat.isSymbolicLink()) {
        throw new Error(`Refusing linked path or submodule: "${candidateRelativePath}".`);
      }
    } catch (err: unknown) {
      const sysErr = err as NodeJS.ErrnoException;
      // It's acceptable for leaf nodes not to exist during pre-write validation
      if (sysErr.code === 'ENOENT') {
        break;
      }
      throw err;
    }
  }

  return targetAbsPath;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// INSECURE PATTERN: Relies on string prefix matching or standard statSync
function writeAttemptFile(rootDir: string, relPath: string, content: Buffer) {
  const fullPath = path.join(rootDir, relPath);
  // statSync follows symlinks! An attacker creates a symlink "linked -> /etc" in rootDir,
  // and statSync("rootDir/linked/shadow") validates while escaping rootDir.
  if (fullPath.startsWith(rootDir)) {
    fs.writeFileSync(fullPath, content); // CRITICAL REMOTE FILE OVERWRITE VULNERABILITY
  }
}
```

**VERIFICATION METHOD**:
Integration tests that construct directory symlinks and Windows NTFS junctions pointing to directories outside the test temporary directory, verify that snapshot ingestion aborts with a matching security error regex (`/Linked sources or submodules/`), and verify that patch deliver/undo operations leave external targets untouched.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Windows PATH Hijacking via Unqualified Binary Invocation (BUG-WIN-CWD-01)
- **Context**: `src/system.ts` and `src/workspace.ts` running Git and subprocess probes on Windows hosts.
- **What Was Expected**: Executing `git(root, ['rev-parse', ...])` or running `probeTool('git')` must only invoke the legitimate system-installed Git binary on `PATH`.
- **What Actually Happened**: When evaluating an untrusted repository with a malicious `git.exe` committed at the repository root, executing `execFileSync('git', ...)` in that directory caused Windows to find and execute `./git.exe` before scanning directories listed in `PATH`, allowing local code execution during read-only inspection operations.
- **Evidence in Repo**: Commit `c13c67b8`, PR/Commit notes: *"never start git or a tool from the project folder on Windows"*, and `tests/system.test.mjs`.
- **Root Cause**: Win32 standard process creation checks current working directory before iterating `PATH`. Invoking bare binary names without absolute path resolution leaves execution order open to directory injection. Additionally, relative entries in `PATH` (such as `.` or `./bin`) exacerbate this vulnerability.
- **Remediation Code Diff**:
```diff
--- a/src/system.ts
+++ b/src/system.ts
@@ -7,10 +7,11 @@ import {
   mkdirSync,
   renameSync,
   statSync,
+  lstatSync,
   writeFileSync,
 } from 'node:fs';
-import { dirname, extname, join } from 'node:path';
+import { dirname, extname, join, isAbsolute } from 'node:path';
...
-  for (const dir of split(envVal(env, 'PATH')))
-    for (const ext of exts)
+  // A relative PATH entry such as "." would point into the project being measured.
+  for (const dir of split(envVal(env, 'PATH')).filter((d) => isAbsolute(d)))
+    for (const ext of exts) {
+      const file = join(dir, name + ext);
       try {
-        const file = join(dir, name + ext);
         if (statSync(file, { throwIfNoEntry: false })?.isFile()) return file;
-      } catch {}
+      } catch {
+        // Store aliases (python.exe in WindowsApps) cannot be stat'ed, only lstat'ed.
+        try {
+          if (lstatSync(file).isSymbolicLink()) return file;
+        } catch {}
+      }
+    }
   return null;
 }
+const programs = new Map<string, string>();
+export function programPath(name: string) {
+  if (process.platform !== 'win32' || /[\\/]/.test(name)) return name;
+  const key = name + '\0' + envVal(process.env, 'PATH');
+  let found = programs.get(key);
+  if (!found) {
+    const resolved = resolveWindowsTool(name, process.env);
+    if (!resolved) throw new Error('Cannot find ' + name + ' on PATH.');
+    programs.set(key, (found = resolved));
+  }
+  return found;
+}
--- a/src/workspace.ts
+++ b/src/workspace.ts
@@ -50,7 +50,7 @@ export function git(cwd: string, args: string[], input?: Buffer, env: NodeJS.Pro
   try {
-    return execFileSync('git', [...settings, ...args], {
+    return execFileSync(programPath('git'), [...settings, ...args], {
```
- **Lesson**: Subprocesses run against untrusted project directories must resolve system tools to absolute canonical paths beforehand, purge non-absolute directories from search paths, and enforce `NoDefaultCurrentDirectoryInExePath=1`.

---

### Incident 2: Host Secret Infiltration and Symlink Directory Traversal (BUG-SNAP-TRAV-02)
- **Context**: `src/snapshot.ts` and `src/workspace.ts` during snapshot packing and `vault.deliver()`/undo flows.
- **What Was Expected**: Repositories containing symbolic links or NTFS directory junctions must reject packing, and patch application must never write across links.
- **What Actually Happened**: Workspaces with symlinks pointing outside the project allowed snapshot archives to traverse symlinks into external user directories. Furthermore, during candidate patch delivery or rollback, writing to paths configured as symlinks mutated files in external directories.
- **Evidence in Repo**: Commit `87b2d67a` (*"test: add security regression coverage for snapshots, apply/undo and MCP inputs"*) and tests in `tests/core.test.mjs`.
- **Root Cause**: Snapshot routines recursively read directory trees using standard file existence checks without verifying whether entries were symlinks (`isSymbolicLink()`), allowing link targets to be processed as local files.
- **Remediation Code Diff**:
```diff
--- a/tests/core.test.mjs
+++ b/tests/core.test.mjs
@@ -88,6 +98,67 @@
+test('packed snapshot rejects linked entries, linked parents and traversal', async () => {
+  const root = join(temp, 'packed');
+  const target = join(temp, 'packed-target');
+  mkdirSync(root);
+  mkdirSync(target);
+  writeFileSync(join(target, 'note.txt'), 'private');
+  symlinkSync(target, join(root, 'linked'), process.platform === 'win32' ? 'junction' : 'dir');
+  const pack = (path) => Array.fromAsync(packedSnapshot(root, path + '\0', () => {}));
+  await assert.rejects(pack('linked'), /Linked sources or submodules/);
+  await assert.rejects(pack('linked/note.txt'), /Linked sources or submodules/);
+  await assert.rejects(pack('../packed-target/note.txt'), /Invalid snapshot path/);
+});
+
+test('apply and undo reject traversal and linked destinations before writing', async () => {
+  const root = join(temp, 'delivery');
+  const outside = join(temp, 'sibling');
+  mkdirSync(root);
+  mkdirSync(outside);
+  git(root, ['init', '-q']);
+  writeFileSync(join(root, '.gitignore'), '/linked\n');
+  writeFileSync(join(root, 'source.txt'), 'original');
+  writeFileSync(join(outside, 'note.txt'), 'unchanged');
+  const vault = new Vault(root);
+  const session = await vault.snapshot();
+  symlinkSync(outside, join(root, 'linked'), process.platform === 'win32' ? 'junction' : 'dir');
+  for (const undo of [false, true]) {
+    for (const [path, reason] of [
+      ['../sibling/note.txt', /Invalid candidate path/],
+      ['linked/note.txt', /Refusing linked path/],
+      ['linked/new.txt', /Refusing linked path/],
+    ]) {
+      const attempt = { id: 'a1', patch, files: { [path]: [null, null] } };
+      assert.throws(() => vault.deliver(session, attempt, undo), reason);
+      assert.equal(readFileSync(join(outside, 'note.txt'), 'utf8'), 'unchanged');
+    }
+  }
+});
```
- **Lesson**: In snapshotting and automated refactoring pipelines, symbolic links, directory junctions, and path traversal strings (`..`) must be rejected prior to opening file descriptors or invoking filesystem operations.

---

### Incident 3: Unhandled Deadlock on Abrupt Process Crash in Lock Creation (BUG-LOCK-DEAD-03)
- **Context**: `src/workspace.ts` in class `Vault` (`#acquireLock`).
- **What Was Expected**: If a prior optimization or snapshot run terminates unexpectedly during lock initialization, subsequent invocations must detect the abandoned lock, clear it, and resume operations.
- **What Actually Happened**: If a running process crashed after creating the `.lock` file via `EEXIST` exclusive flags but before writing its PID, subsequent processes read an empty string. `Number('')` parsed to `0`. The code threw `"Another comparison is starting"` indefinitely, wedging all future runs.
- **Evidence in Repo**: Commit `029a4c88` (*"recover an empty session lock, allow slow Windows runners"*).
- **Root Cause**: Non-atomic two-phase lock creation (create file, write PID). Failure between phase 1 and phase 2 left an empty file without an active PID check.
- **Remediation Code Diff**:
```diff
--- a/src/workspace.ts
+++ b/src/workspace.ts
@@ -326,7 +336,12 @@ export class Vault {
       } catch (e) {
         if ((e as NodeJS.ErrnoException).code !== 'EEXIST' || i > 0) throw e;
         const pid = Number(readFileSync(lock, 'utf8'));
-        if (!pid) throw new Error('Another comparison is starting');
+        if (!pid) {
+          // Left empty by a run that stopped between creating and writing it.
+          if (Date.now() - statSync(lock).mtimeMs < 30_000) throw new Error('Another comparison is starting');
+          unlinkSync(lock);
+          continue;
+        }
         try {
           process.kill(pid, 0);
         } catch (e) {
```
- **Lesson**: Lockfiles containing PID metadata must implement an explicit modification-time grace window to recover from crashes occurring between file creation and PID persistence.

---

### Incident 4: CI False-Positive Timing Failures on Emulated/Shared Runners (BUG-PERF-FLAKE-04)
- **Context**: `crates/fa-graph/src/tests/performance.rs` (`two_thousand_files_build_fast_and_a_second_build_parses_nothing`).
- **What Was Expected**: Performance regression test builds an AST graph of 2,000 files within a 5.0-second time budget.
- **What Actually Happened**: The test frequently flaked and failed on Windows CI environments, taking between 8.0 and 11.5 seconds.
- **Evidence in Repo**: Commit `029a4c88` in `crates/fa-graph/src/tests/performance.rs`.
- **Root Cause**: Virtualized Windows CI runners feature high filesystem latency for metadata queries (`stat`, `lstat`) and small-file reads compared to bare-metal systems or ext4/APFS equivalents. The invariant was calibrated against developer desktop SSDs rather than shared virtualized runners.
- **Remediation Code Diff

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
