# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: minglink-dsh-infinite-gen-5-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "minglink-dsh-infinite-gen-5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T11:02:28.324Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-minglink-dsh-infinite-gen-5-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [minglink-dsh-infinite-gen-5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T11:02:28.324Z`  
> **Learning ID**: `LEARN-EVO-minglink-dsh-infinite-gen-5-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from minglink-dsh-infinite-gen-5-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/minglink-dsh-infinite-gen-5-learnings.md`  
> **Source**: github ([https://github.com/Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5))  
> **Source Version**: `1c023464`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-05T11:01:41.721Z  
> **Learning ID**: `learn-github-minglink-dsh-infinite-gen-5`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): Minglink/dsh-infinite-gen-5

---

## 1. Executive Forensic Architecture & System Mechanics

```
+----------------------------------------------------------------------------------------------------+
|                                    AGENT HOST ECOSYSTEM LAYER                                      |
|  [DeepSeek Harness (Cordis)]   [Google Antigravity (Sidecar)]   [Claude Code (MCP)]   [Codex CLI]   |
+-------------------------------------------------+--------------------------------------------------+
                                                  | Stdio MCP (NDJSON / Content-Length) / IPC
                                                  v
+----------------------------------------------------------------------------------------------------+
|                          CORE RUNTIME BRIDGE & WORKBENCH ROUTER (Node.js ESM)                      |
|  * engine_runtime.js: TOCTOU-safe validator, Policy 4551 auditor, multi-engine lifter              |
|  * source/mcp_host_bridge.js: Schema normalization, tools lazy-registry (Core 8 vs Full 44)        |
|  * client.js / assets/mcp-workbench.html: 10-tab Pro RE IDE (ASM/CFG, ImHex, Hex-Entropy, Unpack) |
+-----------------------+---------------------------------+------------------------------------------+
                        |                                 |
        Child Process   | stdin/stdout (JSONL)            | Dynamic C ABI (.dll / .so / .dylib)
        Worker Boundary v                                 v
+------------------------------------+   +-----------------------------------------------------------+
|    ISOLATED PYTHON/JVM WORKER      |   |            NATIVE EMBEDDED ENGINE BRIDGES                 |
| (adapters/ghidra/worker.py)        |   |-----------------------------------------------------------|
| - os.dup2 redirect (FD 1 -> FD 2)  |   | [Native Sleigh Engine (ig5_sleigh.cpp)]                   |
| - Dedicated Protocol FD (saved FD) |   |   - Direct .sla parsing, zero-copy instruction decoding   |
| - Win32 Job Object Kill-On-Close   |   |   - Sanitized AddrSpace pointers, strict instruction cap  |
| - CPython 3.12 + JPype 1.5.2       |   |-----------------------------------------------------------|
| - Relative Classpath Unicode CWD   |   | [Native Decompiler Core (ig5_decompiler.cpp)]             |
| - Ghidra 12.1.4 Headless Core      |   |   - OwnedLoadImage bounds verification, binary search     |
|   * switch_analysis.py             |   |   - BoundedStream output budget (4MB / 16MB)              |
|   * deobfuscation_analysis.py      |   |   - No-exception C ABI error boundaries                   |
|   * deobfuscation_symbolic.py      |   |-----------------------------------------------------------|
+------------------------------------+   | [BYO L3 Hypervisor / HyperDbg (adapters/hyperdbg/)]       |
                                         |   - EPT hidden exec hooks (!epthook2), VMCS interception  |
                                         +-----------------------------------------------------------+
```

### Problem Statement & Operational Envelope
`dsh-infinite-gen-5` (IG5) solves the impedance mismatch between autonomous LLM agents (Claude Code, DeepSeek Harness, Antigravity, OpenAI Codex) and heavy, brittle, GUI-dependent native binary reverse-engineering tools (Ghidra, x64dbg, Unicorn, HyperDbg, xdec). 

Standard RE toolchains rely on interactive GUIs, fragile IDA Pro Python bridges, or heavy, stateful Java processes that easily corrupt LLM context windows with multi-megabyte disassemblies and non-deterministic terminal output. 

IG5 unifies these disparate tools behind an **"One Core, Four Hosts" ("一核四端")** architecture:
1. **Host-Agnostic Context Sharding**: Switches between token-optimized `Core 8` (1,890 tokens, keeping LLM prefix caches at 94%–97%) and `Full 44` tool topologies via MCP protocol notifications (`notifications/tools/list_changed`).
2. **Subprocess Sanitization & Strict Protocol Multiplexing**: Decouples Java/JVM and C++ runtime diagnostic noise from protocol JSON streams using raw OS file-descriptor reassignment (`os.dup`/`os.dup2`).
3. **In-Process Micro-Decompilation**: Implements direct C ABI wrappers over Ghidra's native C++ Sleigh and decompiler cores (`ig5_sleigh.cpp`, `ig5_decompiler.cpp`), bypassing JVM initialization costs for single-function disassembly and intermediate p-code representations.
4. **Guarded State Mutation & Reversible Proof Engine**: Treats binary analysis as an immutable state machine where all binary patches, renames, and dynamic execution steps register in transactional journals with cryptographic validation before execution.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. TOCTOU-Free File Invariant Pinning via Dual Inode/Timestamp Verification
**RULE**:
When validating, parsing, or loading external, security-sensitive binaries, plugins, or configurations from untrusted disk paths, implementations MUST verify file system metadata (`dev`, `ino`, `size`, `mtimeNs`, `ctimeNs`) immediately BEFORE and AFTER opening and reading the file descriptor. Implementations MUST NOT rely on path-based stat checks prior to `open()`.

**WHY**:
Path-based validation prior to reading creates a Time-of-Check to Time-of-Use (TOCTOU) race condition. An unprivileged attacker or concurrent thread can replace an authorized target binary or configuration file with a malicious symlink or altered payload after the path check has succeeded, but before the file stream is consumed. Verifying file descriptor metadata against pre-open `lstat` guarantees atomicity.

**WHEN TO APPLY**:
Apply in all runtimes loading BYO (Bring-Your-Own) binaries, dynamic libraries (`.dll`, `.so`, `.dylib`), decompiler plugins, or cached analysis manifests where symlink spoofing or concurrent modification presents an escalation or poisoning hazard.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Sourced from engine_runtime.js
import fs from 'node:fs';
import path from 'node:path';

function sameFileIdentity(a, b) {
  return ['dev', 'ino', 'size', 'mtimeNs', 'ctimeNs'].every((key) => a[key] === b[key]);
}

export function readStableRegularFile(filename, maximumBytes) {
  const resolved = path.resolve(filename);
  
  // 1. Initial pre-check on path to disallow symbolic links
  const before = fs.lstatSync(resolved, { bigint: true });
  if (before.isSymbolicLink() || !before.isFile()) {
    throw new Error(`Target is not a regular file: ${resolved}`);
  }
  if (before.size > BigInt(maximumBytes)) {
    throw new Error(`File exceeds maximum bounded size of ${maximumBytes} bytes`);
  }

  // 2. Open file descriptor directly
  const fd = fs.openSync(resolved, 'r');
  try {
    // 3. Post-open verification: Verify FD matches the pre-check lstat
    const fdStat = fs.fstatSync(fd, { bigint: true });
    if (!sameFileIdentity(before, fdStat)) {
      throw new Error(`TOCTOU race detected: file changed before open`);
    }

    const data = Buffer.alloc(Number(before.size));
    let offset = 0;
    while (offset < data.length) {
      const bytesRead = fs.readSync(fd, data, offset, data.length - offset, null);
      if (bytesRead === 0) {
        throw new Error(`File unexpectedly truncated during read operations`);
      }
      offset += bytesRead;
    }

    // 4. Post-read verification: Ensure file was not altered while reading
    const after = fs.lstatSync(resolved, { bigint: true });
    const postFdStat = fs.fstatSync(fd, { bigint: true });
    if (!sameFileIdentity(before, postFdStat) || !sameFileIdentity(before, after)) {
      throw new Error(`TOCTOU race detected: file modified concurrently during read`);
    }

    return data;
  } finally {
    fs.closeSync(fd);
  }
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Prone to TOCTOU and symlink race attacks
function readUnsafeFile(filename) {
  const resolved = path.resolve(filename);
  // Vulnerable window starts here:
  if (fs.existsSync(resolved) && !fs.lstatSync(resolved).isSymbolicLink()) {
    // Attacker replaces resolved with a symlink or malicious payload right here!
    return fs.readFileSync(resolved);
  }
  throw new Error('Invalid file');
}
```

**VERIFICATION METHOD**:
Execute concurrency stress tests using an active file replacer thread:
1. Spin up an asynchronous worker loop that swaps a benign target file with a symlink pointing outside the root.
2. Call `readStableRegularFile` concurrently in a test harness.
3. Assert that every single read either succeeds with authentic bytes or throws `TOCTOU race detected` / `Target is not a regular file`, with zero leaks or reads from the target of the symlink.

---

### 2. Standard Protocol Stream Preservation via Dedicated File Descriptor Duplication
**RULE**:
Subprocesses communicating structured protocols (JSON-RPC, JSONL, MCP) over `stdout` MUST duplicate their initial standard output file descriptor to a private, non-inherited file descriptor before initializing heavy, third-party, or native foreign runtimes (JVM, Python C-Extensions, LLVM). The process MUST then redirect standard output (`stdout`, FD 1) directly into standard error (`stderr`, FD 2). Protocol messages MUST only be written to the duplicated descriptor.

**WHY**:
Third-party native libraries, JVM wrappers (such as JPype/PyGhidra), and shared C extensions routinely write unsolicited initialization banners, garbage collection statistics, memory warnings, or debug messages directly to file descriptor 1 (`stdout`). When communicating structured frames with an AI orchestrator or parent process, ANY unformatted byte written to standard output will corrupt the transport stream, triggering JSON parser crashes and terminating the session.

**WHEN TO APPLY**:
Mandatory in all CLI workers, language-server backends, MCP servers, and worker processes where an external VM (Java, JVM, CLR, Python) runs inside an IPC worker intended to emit machine-readable framing over standard streams.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Sourced from adapters/ghidra/worker.py
import os
import sys
import json

# 1. Duplicate the clean stdout descriptor (FD 1) into a dedicated protocol stream
PROTOCOL_FD = os.dup(sys.stdout.fileno())
PROTOCOL = os.fdopen(PROTOCOL_FD, 'w', encoding='utf-8', buffering=1)

# 2. Redirect system stdout (FD 1) to point to standard error (FD 2)
os.dup2(sys.stderr.fileno(), sys.stdout.fileno())

# 3. Re-assign Python's internal sys.stdout to prevent internal prints from leaking
sys.stdout = sys.stderr

# 4. Strict encoding barriers
if hasattr(sys.stderr, 'reconfigure'):
    sys.stderr.reconfigure(encoding='utf-8', errors='replace')
if hasattr(sys.stdin, 'reconfigure'):
    sys.stdin.reconfigure(encoding='utf-8', errors='strict')

def emit_protocol_message(payload: dict) -> None:
    """Emits JSON-RPC/JSONL frame strictly to the duplicated descriptor."""
    PROTOCOL.write(json.dumps(payload, ensure_ascii=False, separators=(',', ':')) + '\n')
    PROTOCOL.flush()

# Third-party JVM / C initialization safely lands in stderr:
# import pyghidra
# pyghidra.start() -> Any stdout print goes to stderr, protocol stream remains 100% clean
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unsafe protocol communication prone to stream corruption
import sys
import json

def emit_protocol_message(payload: dict) -> None:
    # ANY print() from imported third-party libraries, JVM C-code, or C-extensions
    # writes directly to sys.stdout and corrupts the IPC channel!
    print(json.dumps(payload))
```

**VERIFICATION METHOD**:
Implement a CI test harness that wraps the worker:
1. Inject arbitrary native stdout prints (`printf("JVM INITIALIZING...\n")` via `ctypes.CDLL(None).printf` or `sys.stdout.write`).
2. Run an MCP/JSONL framing parser against the process output pipe.
3. Assert that the parent process captures the native print on its `stderr` listener while the `stdout` stream parses strictly as valid line-delimited JSON without framing errors.

---

### 3. Non-Leaking C ABI Native Engine Boundaries with Explicit Pre-Sized Buffers
**RULE**:
C/C++ native dynamic libraries exported to higher-level orchestrators (Python, Node.js) MUST NOT throw C++ exceptions across the foreign function interface (FFI) boundary, MUST NOT expose raw host pointers (e.g., internal pointer representations of address spaces), and MUST enforce output size bounds using a two-pass capacity query and atomic buffer fill mechanism (`required_capacity` pattern).

**WHY**:
Unhandled C++ exceptions crossing the C ABI barrier cause undefined behavior, process crashes (`std::terminate`), and core dumps that bypass managed catch blocks. Exposing internal host pointer values via JSON strings causes non-deterministic fingerprints, memory layout disclosure (ASLR bypass), and pointer forgery vulnerabilities.

**WHEN TO APPLY**:
All C/C++ native acceleration extensions bridging native tools (Sleigh, Ghidra Decompiler, LLVM, Capstone, Unicorn) to managed runtimes (Python `ctypes`, Node.js `node-addon-api` / FFI).

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Sourced from adapters/ghidra/native-core/ig5_sleigh.cpp
#include <cstring>
#include <string>
#include <mutex>
#include <cstdint>

extern "C" int ig5_sleigh_decode(
    const uint8_t *code, size_t code_size,
    char *output_buf, size_t capacity, size_t *required_size) noexcept 
{
    if (!required_size) return 2; // Invalid arguments

    std::string serialized_json;
    try {
        // Enforce input bounded budgets
        if (!code || code_size == 0 || code_size > 1024 * 1024) {
            serialized_json = "{\"ok\":false,\"error\":\"Input buffer bounds exceeded\"}";
        } else {
            // Emulate decoding while preventing host pointer leakage
            // BAD:  json += std::to_string(reinterpret_cast<uintptr_t>(space_ptr));
            // GOOD: Use deterministic identifiers or abstract names:
            std::string space_name = "ram"; // Abstract space name
            serialized_json = "{\"ok\":true,\"space\":\"" + space_name + "\"}";
        }
    } catch (const std::exception &ex) {
        serialized_json = std::string("{\"ok\":false,\"error\":\"") + ex.what() + "\"}";
    } catch (...) {
        serialized_json = "{\"ok\":false,\"error\":\"Native unexpected fatal error\"}";
    }

    *required_size = serialized_json.size() + 1;
    if (!output_buf || capacity < *required_size) {
        return 1; // Insufficient buffer capacity: caller queries required size and reallocates
    }

    std::memcpy(output_buf, serialized_json.c_str(), *required_size);
    return 0; // Success
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Leaks exceptions, leaks host pointer addresses, unsafe unchecked memory copies
extern "C" const char* unsafe_decode(const uint8_t *code, size_t size, void* internal_obj) {
    // If an exception is thrown here, the managed host crashes unconditionally!
    std::string result = do_heavy_cxx_work(code, size);
    
    // Pointer disclosure vulnerability:
    result += ",\"host_ptr\":" + std::to_string((uintptr_t)internal_obj);
    
    // Returning raw pointer to stack or string internal buffer leads to use-after-free
    return result.c_str(); 
}
```

**VERIFICATION METHOD**:
Run automated memory and fuzzing suites using Google Sanitizers (`ASan`, `UBSan`):
1. Call `ig5_sleigh_decode` passing `nullptr`, zero capacity, and corrupt code bytes.
2. Assert the return code is strictly `1` (buffer query) or `2`/`3` (error code).
3. Throw an artificial internal exception (`throw std::runtime_error("Simulated Fault")`) within the native logic and verify the managed caller receives a JSON error payload with clean process execution and zero core dumps.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Host Pointer Disclosure and Non-Deterministic Hash Invalidation in Sleigh P-Code Lifter
- **Context**: `adapters/ghidra/native-core/ig5_sleigh.cpp` during Sleigh instruction lifting into structured p-code JSON for AI consumption.
- **What Was Expected**: Sleigh opcode translation for `CPUI_LOAD` and `CPUI_STORE` requires decoding the target address space. The generated JSON needed to represent the address space deterministically across different runs so that AI agents could compute consistent verification hashes.
- **What Actually Happened**: Native Sleigh stores an internal pointer (`const AddrSpace*`) inside the `VarnodeData.offset` union for the first operand of load/store operations. The bridge was stringifying `inputs[i].offset` directly, emitting raw, ASLR-randomized host 64-bit memory addresses (`0x7fff89ab1200`) into the JSON string. This broke deterministic output hashes and leaked host process memory layouts to LLM clients.
- **Evidence in Repo**: Commit `d76f9fee`, lines 65–77 in `adapters/ghidra/native-core/ig5_sleigh.cpp`.
- **Root Cause**: Failure to account for native Sleigh's overloaded semantics: when `opcode == CPUI_LOAD || opcode == CPUI_STORE`, `inputs[0].offset` does not hold an offset constant, but an internal engine pointer (`AddrSpace*`).
- **Remediation Code Diff**:
```cpp
// adapters/ghidra/native-core/ig5_sleigh.cpp
- std::string input = varnode(inputs[i]);
- value += (i ? "," : "") + input;
+ std::string input;
+ if (i == 0 && (opcode == CPUI_LOAD || opcode == CPUI_STORE)) {
+     // Native Sleigh encodes this operand as an internal AddrSpace*
+     // token, never a target constant/address. Do not expose a host
+     // pointer or use it in architecture-independent fingerprints.
+     const auto space = reinterpret_cast<const AddrSpace *>(inputs[i].offset);
+     input = "{\"kind\":\"address-space\",\"space\":" + json_string(space->getName()) + ",\"spaceId\":" + std::to_string(space->getIndex()) + "}";
+ } else input = varnode(inputs[i]);
+ value += (i ? "," : "") + input;
```
- **Lesson**: Never serialize low-level C++ union or pointer-overloaded fields directly without checking the operation's discriminators. Abstract internal engine pointer handles into stable, non-leaking symbolic names.

---

### Incident 2: Invalidation of Solved Deobfuscation Proofs by Unresolved Indirect Branches
- **Context**: `adapters/ghidra/deobfuscation_analysis.py` in Control-Flow Flattening (CFF) solver graph analysis.
- **What Was Expected**: When analyzing VM dispatchers or OLLVM control-flow flattening, proven local constant propagation and state route solutions should be surfaced to the AI agent even if the function contains tail indirect jumps (`BRANCHIND`).
- **What Actually Happened**: The global `partial` flag evaluated `bool(self.graph.get('partial') or self.graph.get('truncated') or self.exhausted or indirect)`. When `BRANCHIND` was encountered anywhere in the function, `partial` was set to `True`, which caused the solver to completely wipe and discard all proven local branch simplifications, routes, and constants, returning an empty proof set.
- **Evidence in Repo**: Commit `d76f9fee`, `adapters/ghidra/deobfuscation_analysis.py` lines 436–465.
- **Root Cause**: Overly conservative binary classification of solver completeness. It treated local SSA block proofs as completely invalid if the global graph contained an unresolved indirect branch.
- **Remediation Code Diff**:
```python
# adapters/ghidra/deobfuscation_analysis.py
- partial = bool(self.graph.get('partial') or self.graph.get('truncated') or self.exhausted or indirect)
+ graph_incomplete = bool(self.graph.get('partial') or self.graph.get('truncated') or self.exhausted)
+ partial = bool(graph_incomplete or indirect)
+ # Preserve proven local-subgraph evidence when BRANCHIND is the sole reason
+ # for partiality (VMP/SP/OLLVM dispatchers) while keeping top-level strictness.
+ partial_subgraph_evidence = None
+ if partial and indirect and not graph_incomplete:
+     partial_subgraph_evidence = {
+         'scope': 'partial-subgraph-before-unresolved-indirect',
+         'constants': list(constants),
+         'simplifications': list(simplifications),
+         'branchDecisions': list(decisions),
+         'dispatcherRoutes': list(routes),
+     }
```
- **Lesson**: Do not let global graph incompleteness discard verified local sub-graph mathematical proofs. Partition proofs into `strictGlobalProofs` and `partialSubgraphEvidence` to maintain forward progression in iterative reverse engineering.

---

### Incident 3: JPype 1.5.2 JVM Boot Failure under Non-ASCII / Unicode Installation Paths
- **Context**: `adapters/ghidra/worker.py` launching PyGhidra and JVM on Windows when the user or project path contains Unicode characters (e.g., Chinese, accented characters).
- **What Was Expected**: Headless PyGhidra launcher starts the JVM smoothly across all valid Windows file system paths.
- **What Actually Happened**: JPype 1.5.2 on Windows rejected classpaths containing non-ASCII Unicode characters when initializing the system classloader. Because JPype resolves its internal bootstrap JAR relative to `_core.__file__`, non-ASCII path characters resulted in fatal JVM boot crashes with no fallback.
- **Evidence in Repo**: Commit `d76f9fee`, `adapters/ghidra/worker.py` lines 105–158.
- **Root Cause**: JPype's C++ initialization converts classpaths using the Windows ANSI code page (`CP_ACP`), which corrupts arbitrary Unicode paths that cannot be represented in the current system code page.
- **Remediation Code Diff**:
```python
# adapters/ghidra/worker.py
def start_launcher(launcher, jpype):
+   if os.name != 'nt':
+       launcher.start()
+       return 'native'
+   original_classpath = launcher.class_path
+   original_vm_args = launcher.vm_args[:]
+   import jpype._core as core
+   core_file = core.__file__
+   if jpype.__version__ != '1.5.2' and all(str(v).isascii() for v in [core_file, *original_classpath]):
+       launcher.start()
+       return 'native'
+   package_root = Path(core_file).resolve().parent.parent
+   cwd = os.getcwd()
+   classpath = [os.path.relpath(value, package_root) for value in original_classpath]
+   relative_core = os.path.relpath(core_file, package_root)
+   try:
+       os.chdir(package_root)
+       core.__file__ = relative_core
+       launcher.class_path = classpath
+       launcher.vm_args.append('-Dig5.jpype.native_filename=_jpype.cp312-win_amd64.pyd')
+       launcher.start()
+   finally:
+       core.__file__ = core_file
+       launcher.class_path = original_classpath
+       launcher.vm_args[:] = original_vm_args
+       os.chdir(cwd)
```
- **Lesson**: If an underlying native C/C++ engine cannot handle Unicode paths in its initialization parameters, temporarily pivot the process working directory (`os.chdir`) to the target package root, feed purely ASCII-relative paths to the initializer, and restore state in a strict `finally` block.

---

### Incident 4: Symlink Traversal and TOCTOU Vulnerability in Bring-Your-Own (BYO) Tool Validator
- **Context**: `engine_runtime.js` inside `validateXdecManifest` and path resolution routines.
- **What Was Expected**: Verify that user-supplied third-party engine roots (`xdecRoot`) and manifest-listed files adhere to safe bounds and contain no path traversal escapes or symlink exploits.
- **What Actually Happened**: Initial checks used simple string prefix checks and `fs.existsSync`. An attacker could introduce symlinks inside subdirectories (e.g. `specDir` or `files[i].path`) that escaped the designated sandbox root, allowing arbitrary file read and hash leakage.
- **Evidence in Repo**: Commit `d76f9fee`, `engine_runtime.js` lines 38–75.
- **Root Cause**: Testing only the root directory for symlinks rather than iteratively asserting that every segment of every relative sub-path is a genuine regular directory/file with zero symlink transitions.
- **Remediation Code Diff**:
```javascript
// engine_runtime.js
+ function assertXdecNoSymlinkChain(rootReal, relNormalized) {
+   let current = rootReal;
+   for (const part of relNormalized.split('/')) {
+     current = path.join(current, part);
+     let stat;
+     try {
+       stat = fs.lstatSync(current);
+     } catch (error) {
+       xdecFail('XDEC_DIST_INCOMPLETE', `Required file missing: ${relNormalized}`);
+     }
+     if (stat.isSymbolicLink()) {
+       xdecFail('XDEC_SYMLINK_REJECTED', `Symbolic link rejected: ${relNormalized}`);
+     }
+   }
+   const resolved = fs.realpathSync(current);
+   const rel = path.relative(rootReal, resolved);
+   if (rel && (rel.startsWith('..' + path.sep) || rel === '..' || path.isAbsolute(rel))) {
+     xdecFail('XDEC_PATH_TRAVERSAL', `Resolved path escapes root: ${relNormalized}`);
+   }
+   return resolved;
+ }
```
- **Lesson**: Checking `realpath` at the leaf node is insufficient if symlinks are forbidden. You must

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
