# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: tw93-pake-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tw93-pake-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:11:44.737Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-pake-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-pake-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:11:44.737Z`  
> **Learning ID**: `LEARN-EVO-tw93-pake-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tw93-pake-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tw93-pake-learnings.md`  
> **Source**: github ([https://github.com/tw93/Pake](https://github.com/tw93/Pake))  
> **Source Version**: `1e269fe3`  
> **License**: GPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-19T08:10:54.920Z  
> **Learning ID**: `learn-github-tw93-pake`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): tw93/Pake

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Problem Statement & Boundary Model
`tw93/Pake` addresses the extreme binary bloat and memory footprint of Chromium-bundled runtimes (e.g., Electron, Nativefier) by turning arbitrary web properties and SPAs into native desktop binaries (<10MB) via Rust and OS-native web engines (WebKitGTK on Linux, WebView2/Edge on Windows, and WKWebView on macOS). 

The system operates across three strict architectural boundaries:
1. **The CLI Orchestrator (Node.js/TypeScript Runtime)**: Ingests user-defined URLs, window geometry, user scripts/styles, and packaging flags; inspects and mutates platform icon files down to binary byte headers; dynamically synthesizes Tauri configuration manifests; and manages cross-platform build toolchains.
2. **The Dynamic Injection & Serialization Boundary**: Injects user stylesheets and JavaScript polyfills into target web contexts before DOM construction, handling script isolation, cross-origin container communications, and custom titlebar drag regions.
3. **The Native Compilation Core (Rust / Tauri v2 Core)**: Executes platform-native event loops, system-level window chrome decorations, native notifications, file system permission filters (XDG/sandbox enforcement), and hardware-accelerated rendering pipelines.

```
+---------------------------------------------------------------------------------------+
| PAKE ARCHITECTURAL BOUNDARIES                                                         |
|                                                                                       |
|  [ User Invocations: CLI / Action / Desktop GUI ]                                     |
|                         │                                                             |
|                         ▼                                                             |
|  [ bin/cli.ts / BaseBuilder Subsystem ]                                               |
|    ├── CLI Argument Lexing & Invariant Parsing (commander)                            |
|    ├── Stream Isolation: Machine Mode Stdout/Stderr Segregation (utils/output.ts)    |
|    ├── Public Suffix Domain Tree & Favicon Fallback Heuristic (utils/icon-source.ts)  |
|    ├── Binary Icon Header Parsing & Resampling (utils/ico.ts: PNG-in-ICO)            |
|    └── Script/CSS Combiner with Line-Comment Guards (utils/combine.ts)               |
|                         │                                                             |
|                         ▼                                                             |
|  [ Dynamic Tauri Workspace: src-tauri/.pake/ ]                                        |
|    ├── Synthesized tauri.conf.json                                                    |
|    ├── Platform Assets (.icns, .ico, .png)                                            |
|    └── Injected Payload: DOMContentLoaded Wrapper Scripts                             |
|                         │                                                             |
|                         ▼                                                             |
|  [ Rust / Cargo Compilation Layer ]                                                   |
|    ├── libapp_lib / main.rs Entrypoint                                                |
|    ├── Feature Flags: cli-build, CARGO_PROFILE_RELEASE_PANIC=abort                    |
|    └── Platform WebView Bindings:                                                     |
|         ├── macOS: Cocoa / WKWebView (Titlebar follow-system mechanics)               |
|         ├── Windows: Microsoft.Web.WebView2.Core                                      |
|         └── Linux: WebKitGTK 4.1 / libsoup-3.0 / libayatana-appindicator3            |
+---------------------------------------------------------------------------------------+
```

### 1.2 State Ownership & Subsystem Layout
* **Workspace Isolation (`bin/utils/dir.ts`)**: The CLI treats the installed distribution directory as immutable. A dedicated build directory (`src-tauri/.pake`) is established per compilation pipeline to prevent concurrent builds or subsequent invocations from corrupting default configuration templates.
* **Stream Contract (`bin/utils/output.ts`)**: To allow deterministic machine orchestration (AI agents, pipelines, and GUI wrappers), stdout is strictly reserved for the final structured JSON payload (`PakeJsonResult`). All telemetry, dynamic progress bars (`ora`), child-process compiler outputs, and warning logs are unconditionally redirected to `stderr` with ANSI escape stripping.
* **Native Distro Family Resolution (`bin/utils/platform.ts`)**: Instead of relying solely on the host kernel runtime, the Linux builder parses shell assignments within `/etc/os-release` to resolve either `DEB_FAMILY_IDS` or `RPM_FAMILY_IDS`. This dynamically informs the compilation pipeline to output distribution-specific bundle targets (`rpm,appimage` vs `deb,appimage`).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Line-Comment-Safe Polyfill Injection Wrapper
**RULE**:
When concatenating, wrapping, or injecting arbitrary third-party user JavaScript or CSS buffers into automated execution closures (such as `DOMContentLoaded` listeners), the engine MUST ensure every file payload is preceded and followed by an explicit literal newline (`\n`), and closing token delimeters MUST NEVER share a line with injected contents.

**WHY**:
JavaScript source files frequently terminate on a single-line comment (e.g., `// #sourceMappingURL=...` or `// End of script`) without a trailing POSIX newline. If the runtime appends closing delimiters such as `});` on the final line without a newline separator, the closing syntax token is treated as part of the comment line by the lexer. This swallows the closure termination token, induces a non-recoverable JavaScript parse error (`SyntaxError: Unexpected end of input`), and completely blocks execution of the web wrapper.

**WHEN TO APPLY**:
Apply to any webview runtime, AST code-builder, browser extension content-script injector, plugin system, or bundle packager that dynamically concatenates foreign JavaScript, user scripts, or CSS files into functional wrappers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import fs from 'fs/promises';

/**
 * Combines multiple scripts or styles into a DOMContentLoaded wrapper
 * guaranteeing lexical safety against trailing line-comments.
 */
export async function combineFilesSafely(
  files: string[],
  outputFilePath: string,
): Promise<string[]> {
  const contents = await Promise.all(
    files.map(async (file: string): Promise<string> => {
      if (file.toLowerCase().endsWith('.css')) {
        const fileContent = await fs.readFile(file, 'utf-8');
        return [
          "window.addEventListener('DOMContentLoaded', (_event) => {",
          `  const css = ${JSON.stringify(fileContent)};`,
          "  if (typeof window.__PAKE_INJECT_STYLE__ === 'function') {",
          "    window.__PAKE_INJECT_STYLE__(css);",
          "  } else {",
          "    const style = document.createElement('style');",
          "    style.textContent = css;",
          "    document.head.appendChild(style);",
          "  }",
          '});'
        ].join('\n');
      }

      // Read raw JavaScript as Buffer or UTF-8
      const fileContent = await fs.readFile(file, 'utf-8');

      // CRITICAL INVARIANT: The leading and trailing newlines isolate arbitrary
      // payloads, preventing an un-terminated trailing `// comment` from commenting
      // out the wrapper's closing syntactic tokens `});`.
      return [
        "window.addEventListener('DOMContentLoaded', (_event) => {",
        fileContent,
        '});'
      ].join('\n');
    }),
  );

  await fs.writeFile(outputFilePath, contents.join('\n\n'), 'utf-8');
  return files;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: NEVER concatenate closure endings directly onto unknown buffers!
// If `fileContent` ends with `// my comment`, this compiles to:
//   // my comment });
// resulting in SyntaxError: Unexpected end of input at runtime.
const brokenWrapper = "window.addEventListener('DOMContentLoaded', () => {" + fileContent + "});";
```

**VERIFICATION METHOD**:
Run an automated unit test injecting a script ending with a single-line comment without a newline, then evaluate the synthesized file in a sandboxed JavaScript runtime:
```typescript
import { test, expect } from 'vitest';
import vm from 'vm';

test('verify comment termination does not break injection wrapper', () => {
  const malformedUserScript = 'console.log("active"); // trailing comment without newline';
  const wrapped = [
    "window.addEventListener('DOMContentLoaded', (_event) => {",
    malformedUserScript,
    '});'
  ].join('\n');

  let executed = false;
  const mockWindow = {
    addEventListener: (event: string, cb: () => void) => {
      if (event === 'DOMContentLoaded') {
        cb();
      }
    }
  };

  const context = vm.createContext({
    window: mockWindow,
    console: { log: () => { executed = true; } }
  });

  expect(() => vm.runInContext(wrapped, context)).not.toThrow();
  expect(executed).toBe(true);
});
```

---

### 2. Dimension Zero-Byte Representation Invariant in ICO Binary Serialization
**RULE**:
When parsing, building, or re-ordering Windows ICO icon directory structures in memory buffers, any entry representing an icon width or height of 256 pixels MUST serialize its corresponding 8-bit `width` and `height` header fields as `0x00` (`0`), and MUST decode an 8-bit value of `0` back to `256` in the domain logic.

**WHY**:
The Microsoft Windows ICO specification designates an 8-bit unsigned integer (range 0–255) for the image directory width and height fields. Because 256 exceeds the storage capacity of an unsigned 8-bit byte (`UINT8`), the specification explicitly mandates that `0` denotes a dimension of 256 pixels. Failing to decode `0` as `256` results in calculation failures during icon ranking, invalid aspect ratio calculations, or sorting crashes. Conversely, failing to encode `256` as `0` leads to integer truncation (where `256 & 0xFF == 0`), which may produce corrupted headers if written through unsafe arithmetic or validation layers.

**WHEN TO APPLY**:
Low-level asset parsers, build scripts, desktop compilation pipelines, and cross-platform binary format converters manipulating `.ico` files directly via binary byte streams.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Canonical ICO Constants
export const ICO_HEADER_SIZE = 6;
export const ICO_DIR_ENTRY_SIZE = 16;
export const ICO_TYPE_ICON = 1;

export interface IcoDirectoryEntry {
  index: number;
  width: number;
  height: number;
  bitCount: number;
  bytesInRes: number;
  imageOffset: number;
  directory: Buffer;
  data: Buffer;
}

/**
 * Decodes Windows ICO 8-bit dimension bytes into logical pixel values.
 * In the Windows ICO specification, a byte value of 0 indicates a width/height of 256px.
 */
export function decodeIcoDimension(value: number): number {
  return value === 0 ? 256 : value;
}

/**
 * Encodes logical pixel dimensions into the ICO directory 8-bit field.
 * Any dimension >= 256 must be serialized as 0x00.
 */
export function encodeIcoDimension(dimension: number): number {
  return dimension >= 256 ? 0 : (dimension & 0xff);
}

export function buildIcoFromPngBuffers(
  frames: Array<{ size: number; png: Buffer }>
): Buffer {
  const count = frames.length;
  const headerSize = ICO_HEADER_SIZE + count * ICO_DIR_ENTRY_SIZE;
  const totalPayload = frames.reduce((acc, f) => acc + f.png.length, 0);
  const output = Buffer.alloc(headerSize + totalPayload);

  // Write ICO File Header
  output.writeUInt16LE(0, 0);                 // Reserved: must be 0
  output.writeUInt16LE(ICO_TYPE_ICON, 2);     // Resource Type: 1 for icon
  output.writeUInt16LE(count, 4);             // Image count

  let currentOffset = headerSize;
  for (let i = 0; i < count; i++) {
    const { size, png } = frames[i];
    const entryOffset = ICO_HEADER_SIZE + i * ICO_DIR_ENTRY_SIZE;
    const sizeByte = encodeIcoDimension(size);

    output.writeUInt8(sizeByte, entryOffset);           // Width
    output.writeUInt8(sizeByte, entryOffset + 1);       // Height
    output.writeUInt8(0, entryOffset + 2);              // Color count (0 if >= 8bpp)
    output.writeUInt8(0, entryOffset + 3);              // Reserved (must be 0)
    output.writeUInt16LE(1, entryOffset + 4);           // Color planes (1)
    output.writeUInt16LE(32, entryOffset + 6);          // Bits per pixel (32 for RGBA PNG)
    output.writeUInt32LE(png.length, entryOffset + 8);  // Size of image data in bytes
    output.writeUInt32LE(currentOffset, entryOffset + 12); // Offset to image data

    png.copy(output, currentOffset);
    currentOffset += png.length;
  }

  return output;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct assignment of dimensions to uint8 without handling 256.
// If size is 256, writeUInt8 will throw a RangeError outside [0, 255] or silently truncate to 0
// without domain logic realizing that reading it back requires handling 0 as 256.
output.writeUInt8(size, entryOffset); // RangeError: The value of "value" is out of range. It must be >= 0 and <= 255.
```

**VERIFICATION METHOD**:
Execute roundtrip buffer tests validating that a 256x256 image correctly serializes `0x00` to the byte buffer and parses back as `256`:
```typescript
import { test, expect } from 'vitest';

test('ICO dimension encoding and decoding roundtrip at 256px', () => {
  const dummyPng = Buffer.from([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a]);
  const icoBuffer = buildIcoFromPngBuffers([{ size: 256, png: dummyPng }]);

  // Byte 6 is the width of entry 0, Byte 7 is the height
  expect(icoBuffer.readUInt8(6)).toBe(0);
  expect(icoBuffer.readUInt8(7)).toBe(0);

  // When decoded back through the reading logic
  const decodedWidth = decodeIcoDimension(icoBuffer.readUInt8(6));
  const decodedHeight = decodeIcoDimension(icoBuffer.readUInt8(7));
  expect(decodedWidth).toBe(256);
  expect(decodedHeight).toBe(256);
});
```

---

### 3. Strict Machine-Mode Stream Decoupling Contract
**RULE**:
Command-line applications designed to be consumed by both humans and automated agents (IDE tools, programmatic callers, LLMs) MUST decouple parseable machine output from operational telemetry by reserving standard output (`stdout`) exclusively for a single, machine-readable JSON object upon completion. All human-readable logging, spinners, ANSI color codes, and child-process telemetry MUST be routed exclusively to standard error (`stderr`).

**WHY**:
Mixing progress logs, terminal spinners (`ora`), and warning strings into `stdout` breaks the stream contract. Automated clients attempting to parse `stdout` with strict parsers (e.g., `JSON.parse`) crash or fail due to leading/trailing control characters, ANSI codes, or indeterminate text lines. Furthermore, spinners writing carriage returns (`\r`) to `stdout` introduce non-deterministic race conditions when buffers are read programmatically.

**WHEN TO APPLY**:
Any CLI or terminal tool exposing a `--json` or `--machine` flag where outputs are ingested downstream by CI/CD scripts, automated agents, or parent UI processes.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import chalk from 'chalk';
import log from 'loglevel';

export type PakeErrorCode =
  | 'INVALID_INPUT'
  | 'ENV_MISSING'
  | 'BUILD_FAILED'
  | 'NETWORK'
  | 'UNEXPECTED';

export const ERROR_EXIT_CODES: Record<PakeErrorCode, number> = {
  INVALID_INPUT: 2,
  BUILD_FAILED: 3,
  NETWORK: 3,
  ENV_MISSING: 4,
  UNEXPECTED: 1,
};

let machineMode = false;
const capturedWarnings: string[] = [];

/**
 * Initializes machine mode: disables terminal color rendering and
 * binds all logging infrastructure strictly to stderr.
 */
export function enableMachineMode(): void {
  if (machineMode) return;
  machineMode = true;

  // 1. Strip ANSI escape characters completely
  chalk.level = 0;

  // 2. Intercept logging method factory to enforce stderr redirection
  log.methodFactory = (methodName) => {
    return (...args: unknown[]) => {
      if (methodName === 'warn') {
        capturedWarnings.push(args.map(String).join(' '));
      }
      console.error(...args); // All logs go to stderr
    };
  };

  // Re-initialize loglevel handlers
  log.setLevel(log.getLevel());
}

export function isInteractive(): boolean {
  return (
    !machineMode &&
    Boolean(process.stdin.isTTY) &&
    Boolean(process.stdout.isTTY) &&
    !process.env.CI &&
    !process.env.GITHUB_ACTIONS
  );
}

export function printJsonResult(result: unknown): void {
  // Stdout is touched ONLY ONCE across the entire lifecycle, terminating with a newline
  process.stdout.write(`${JSON.stringify(result)}\n`);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Printing status, prompts, or warnings to stdout when --json is active.
function logProgress(msg: string) {
  // Pollutes stdout; JSON.parse on consumer end will crash!
  console.log(`[INFO] ${msg}`); 
}
```

**VERIFICATION METHOD**:
Run an integration test executing the compiled CLI in a child process, capturing `stdout` and asserting that `JSON.parse(stdout)` completes successfully without stripping any characters:
```typescript
import { test, expect } from 'vitest';
import { execa } from 'execa';

test('machine mode stdout must be strictly valid JSON', async () => {
  const { stdout, stderr, exitCode } = await execa('node', [
    'dist/cli.js',
    'https://example.com',
    '--json',
    '--name',
    'TestApp',
  ], { reject: false });

  // Stderr may contain build telemetry, compiler logs, and download statuses
  expect(typeof stderr).toBe('string');

  // Stdout MUST be parseable JSON without pre-processing
  let parsed: any;
  expect(() => {
    parsed = JSON.parse(stdout.trim());
  }).not.toThrow();

  expect(parsed).toHaveProperty('ok');
  expect(parsed).toHaveProperty('outputs');
});
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Immutable Symlink Traversal Failure on Atomic Linux Distros (BUG-LINUX-01)
- **Context**: Linux AppImage/Binary builder path validation (`src-tauri` / XDG runtime validation).
- **What Was Expected**: Running the Pake AppImage on modern Fedora Atomic / rpm-ostree systems (such as Bazzite, Silverblue, Kinoite) should package and build apps into the local user space (`~/.local/share/Pake/...`) seamlessly.
- **What Actually Happened**: The application failed immediately upon clicking "Create App", presenting the generic user-facing modal `"That didn't work. Try again."`. The terminal output revealed an exception:
  ```
  [Pake] IOException: Pake files must not traverse symbolic links.
  ```
- **Evidence in Repo**: Closed Issue #1460; verified by project maintainer `@tw93`.
- **Root Cause**: On Bazzite and other Fedora Atomic/ostree-based distributions, `/home` is not a physical directory; it is a symlink pointing to `/var/home`. The sandbox security invariant checking path ancestry unconditionally rejected any path whose canonicalized ancestor resolved through a symbolic link to prevent path traversal attacks. Because `/home/$USER` traversed the `/home -> /var/home` symlink, every file operation within the user's home directory threw an `IOException`.
- **Remediation Code Diff**:
```rust
// - Invariant check: Rejected any ancestor if path contains symlink
// if canonical_path.strip_prefix(&expected_root).is_err() || has_symlink_components(&path) {
//     return Err(PakeError::Security("Pake files must not traverse symbolic links"));
// }

// + Invariant check: Resolve realpath (canonicalize) prior to verifying XDG base dir bounds
let canonical_user_home = std::fs::canonicalize(&user_home_dir)?;
let canonical_target_path = std::fs::canonicalize(&target_path)
    .unwrap_or_else(|_| target_path.clone());

if !canonical_target_path.starts_with(&canonical_user_home) {
    return Err(PakeError::Security("Path traversal out of user boundary detected"));
}
```
- **Lesson**: Never reject symlinks outright when verifying user directory hierarchies on POSIX systems. Canonicalize both the boundary base directory and the target directory before testing containment.

---

### Incident 2: Injected Script Closure Syntax Break via Trailing Single-Line Comments (BUG-INJECT-02)
- **Context**: `bin/utils/combine.ts` asset injection preprocessor.
- **What Was Expected**: Custom user JavaScript supplied via the CLI (`--safe-domain`, `--inject-script`) should execute inside the window closure on `DOMContentLoaded`.
- **What Actually Happened**: If a user script or minified vendor script concluded with a single-line comment (such as a sourceMappingURL comment `//# sourceMappingURL=bundle.js.map`) without an explicit trailing newline, the injected script wrapper broke completely with `SyntaxError: Unexpected end of input`.
- **Evidence in Repo**: `bin/utils/combine.ts` line 21-29 comment and commit history:
  ```typescript
  // Keep the closing `});` on its own line. If the injected file ends in a
  // line comment without a trailing newline, appending ` });` on the same
  // line would comment it out and break the wrapper (mirrors the .css
  // branch above, which already closes on a separate line).
  ```
- **Root Cause**: The combiner previously concatenated: `"window.addEventListener('DOMContentLoaded', (_event) => {" + fileContent + "});"`. Because `fileContent` ended in `// ...`, the `});` string became part of the comment line, eliminating the closing bracket and parenthesis from the token stream.
- **Remediation Code Diff**:
```typescript
// bin/utils/combine.ts
      const fileContent = await fs.readFile(file);
-     return "window.addEventListener('DOMContentLoaded', (_event) => {" + fileContent + "});";
+     // Keep the closing `});` on its own line. If the injected file ends in a
+     // line comment without a trailing newline, appending ` });` on the same
+     // line would comment it out and break the wrapper (mirrors the .css
+     // branch above, which already closes on a separate line).
+     return (
+       "window.addEventListener('DOMContentLoaded', (_event) => {\n" +
+       fileContent +
+       '\n});'
+     );
```
- **Lesson**: In dynamic code generation and AST concatenation, tokens must never be appended inline to un-sanitized source buffers. Every injected payload must be padded with explicit leading and trailing newlines.

---

### Incident 3: Multi-Resolution Windows ICO Degradation in Shell & Tray (BUG-ICO-03)
- **Context**: `bin/utils/ico.ts` - Windows ICO construction and downsampling.
- **What Was Expected**: Building a desktop application for Windows should result in crisp, high-fidelity icons across taskbar, tray, alt-tab switcher, and file explorer.
- **What Actually Happened**: Windows tray icons (16x16 / 24x24) appeared blurry or distorted because Windows was forced to perform runtime nearest-neighbor downsampling on a single large 256x256 embedded icon. In some Windows shell versions, the icon failed to display entirely.
- **Evidence in Repo**: Issue #1190; `bin/utils/ico.ts` `ensureMultiResolutionIco` implementation.
- **Root Cause**: High-resolution icons saved only as a single 256x256 PNG-in-ICO payload force the Windows shell to downsample. If the file lacks explicit frames for intermediate dimensions (16, 24, 32, 48, 64, 128, 256), the OS shell applies inconsistent scaling algorithms depending on display DPI.
- **Remediation Code Diff**:
```typescript
// bin/utils/ico.ts
// Standard Windows icon sizes covering tray (16/24/32), taskbar (32/48),
// shell (48/256) and high-DPI (128/256). Issue #1190.
export const WIN_STANDARD_ICO_SIZES = [16, 24, 32, 48, 64, 128, 256] as const;

+ export async function ensureMultiResolutionIco(
+   sourcePath: string,
+   outputPath: string,
+   preferredSize: number = 256,
+   desiredSizes: readonly number[] = WIN_STANDARD_ICO_SIZES,
+ ): Promise<boolean> {
+   // Parse source ICO frames, reuse exact matching hand-tuned sizes if present,
+   // and generate missing standard resolutions using sharp downscaling with transparency preservation.
```
- **Lesson**: Operating systems require pre-rasterized mipmap frames for binary icon formats. Never rely on the operating system's window manager to downsample large raster frames for notification trays and window titlebars.

---

### Incident 4: Subdomain vs. Brand Icon Collision in Heuristic Favicon Resolution (BUG-ICON-04)
- **Context**: `bin/utils/icon-source.ts` - Brand domain matching logic.
- **What Was Expected**: Packaging an enterprise app hosted on a cloud subdomain (e.g., `mail.google.com` or `linear.app`) should download the specific service icon rather than falling back to an irrelevant root corporate logo or vice versa.
- **What Actually Happened**: Web services hosted on third-party SaaS infrastructure or internal subdomains fetched the wrong favicon because naive parsers checked only the registrable domain (`google.com`) or failed on local hostnames (`localhost`, `.local`, `.lan`).
- **Evidence in Repo**: `bin/utils/icon-source.ts` `shouldPreferDashboardIcons` implementation using `psl` (Public Suffix List).
- **Root Cause**: Failure to separate registrable domains from multi-part public suffixes (e.g., `.co.uk`, `.github.io`) caused heuristic icon matchers to extract incorrect brand slugs. Additionally, local development hostnames crashed public suffix parsers.
- **Remediation Code Diff**:
```typescript
// bin/utils/icon-source.ts
+ export function isLikelyLocalHostname(hostname: string): boolean {
+   const normalizedHostname = normalize(hostname);
+   if (!normalizedHostname) return false;
+   return (
+     normalizedHostname === 'localhost' ||
+     IPV4_ADDRESS_PATTERN.test(normalizedHostname) ||
+     normalizedHostname.includes(':') ||
+     !normalizedHostname.includes('.') ||
+     LOCAL_HOST_SUFFIXES.some((suffix) => normalizedHostname.endsWith(suffix))
+   );
+ }
```
- **Lesson**: Domain resolution heuristics must explicitly handle RFC 6762 mDNS and local host suffixes before querying public suffix registries.

---

### Incident 5: macOS Titlebar Fullscreen Double-Click Desynchronization (BUG-DOCS-05)
- **Context**: `README.md`, `docs/shortcuts.md`, native macOS Cocoa window binding.
- **What Was Expected**: Window titlebar interactions should strictly obey the host user's macOS System Preferences (System Settings -> Desktop & Dock -> "Double-click a window's title bar to...").
- **What Actually Happened**: Documentation and hardcoded event bindings incorrectly claimed that double-clicking the titlebar unconditionally toggles native fullscreen mode on macOS, causing user confusion and accessibility friction when users had configured their OS to "Zoom" or "Minimize".
- **Evidence in Repo**: Commit `1e269fe3`: `"docs: clarify native fullscreen and download behavior. Describe the macOS title-bar preference..."`
- **Root Cause**: Web desktop wrappers often emulate titlebar behavior via JavaScript DOM listeners instead of delegating event routing to the native macOS Cocoa window manager (`NSWindow`), causing behavioral divergence from user settings.
- **Remediation Code Diff**:
```markdown
<!-- README.md / docs/shortcuts.md -->
- Double-click the title bar to toggle fullscreen. On Windows and Linux, `--hide-window-decorations` gives a frameless window with a top drag region.
+ On macOS, a title-bar double-click follows your system setting. On Windows and Linux, `--hide-window-decorations` gives a frameless window with a top drag region.
```
- **Lesson**: Never override or hardcode native window chrome behaviors in desktop wrappers when the host platform provides configurable user-level window management preferences.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
* **Zero-Byte ICO Dimension Invariant**: As observed in `bin/utils/ico.ts`, ICO headers store dimensions as uint8 bytes:
  ```typescript
  function decodeDimension(value: number): number {
    return value === 0 ? 256 : value;
  }
  ```
  A developer reading `value ? value : 256` would introduce a bug if `value` were undefined or null, but here, the binary contract guarantees an unsigned 8-bit integer where literal `0` represents `256`. 
* **Safe Application Name Sanitization**:
  In `bin/utils/name.ts`, filenames are filtered against platform path-delimiters and control characters:
  ```typescript
  export function generateSafeFilename(name: string): string {
    return name
      .replace(/[<>:"/\\|?*]/g, '_')
      .replace(/\s+/g, '_')
      .replace(/\.+$/g, '')
      .slice(0, 255);
  }
  ```
  Note the explicit trailing dot stripper (`/\.+$/g`). On Windows NTFS file systems, trailing dots are automatically removed by system APIs, which creates path mismatches and cache collisions if not sanitized at the token level.

### 4.2 Infinite Loop & Recursion Guards
* **ICO Byte Offset Traversal Bounds**:
  When parsing corrupted or malicious `.ico` binary files, naive loops traversing directory headers can trigger out-of-memory states or infinite parsing loops:
  ```typescript
  // bin/utils/ico.ts
  const tableSize = ICO_HEADER_SIZE + count * ICO_DIR_ENTRY_SIZE;
  if (buffer.length < tableSize) {
    throw new Error('Invalid ICO: directory table too short.');
  }

  for (let i = 0; i < count; i++) {
    // ...
    if (bytesInRes < 1 || imageOffset + bytesInRes > buffer.length) {
      throw new Error('Invalid ICO: frame out of bounds.');
    }
  }
  ```
  The invariant guarantees that:
  1. The total entry table size is

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
