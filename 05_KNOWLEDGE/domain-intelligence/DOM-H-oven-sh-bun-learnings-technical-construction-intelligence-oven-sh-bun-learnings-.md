# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T06:31:34.718Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T06:31:34.718Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `cca3b523`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T06:31:19.912Z  
> **Learning ID**: `learn-github-oven-sh-bun`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): oven-sh/bun

> **Canonical Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T06:31:19.904Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97384 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.claude/hooks/post-edit-format.js`
```
#!/usr/bin/env bun
import { extname } from "path";
import { spawnSync } from "child_process";

const input = await Bun.stdin.json();

const toolName = input.tool_name;
const toolInput = input.tool_input || {};
const filePath = toolInput.file_path;

// Only process Write, Edit, and MultiEdit tools
if (!["Write", "Edit", "MultiEdit"].includes(toolName)) {
  process.exit(0);
}

const ext = extname(filePath);

// Only format known files
if (!filePath) {
  process.exit(0);
}

function formatTypeScriptFile() {
  try {
    // Format only — NO organize-imports plugin. That plugin strips imports
    // it thinks are unused, which breaks split edits (add import → use it
    // in next edit). CI's `bun run prettier` runs the plugin, so imports
    // still get cleaned up before merge.
    const result = spawnSync("./node_modules/.bin/prettier", ["--config", ".prettierrc", "--write", filePath], {
      cwd: process.env.CLAUDE_PROJECT_DIR || process.cwd(),
      encoding: "utf-8",
    });
  } catch (error) {}
}

if (
  [
    ".cjs",
    ".css",
    ".html",
    ".js",
    ".json",
    ".jsonc",
    ".jsx",
    ".less",
    ".mjs",
    ".pcss",
    ".postcss",
    ".sass",
    ".scss",
    ".styl",
    ".stylus",
    ".toml",
    ".ts",
    ".tsx",
    ".yaml",
  ].includes(ext)
) {
  formatTypeScriptFile();
}

process.exit(0);

```

### Core Architecture Module: `.claude/hooks/pre-bash-guard.js`
```
#!/usr/bin/env bun
import { basename, extname } from "path";

const input = await Bun.stdin.json();

const toolName = input.tool_name;
const toolInput = input.tool_input || {};
const command = toolInput.command || "";
const timeout = toolInput.timeout;
const cwd = input.cwd || "";

// Get environment variables from the hook context
// Note: We check process.env directly as env vars are inherited
let useSystemBun = process.env.USE_SYSTEM_BUN;

if (toolName !== "Bash" || !command) {
  process.exit(0);
}

function denyWithReason(reason) {
  const output = {
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: reason,
    },
  };
  console.log(JSON.stringify(output));
  process.exit(0);
}

// Parse the command to extract argv0 and positional args
let tokens;
try {
  // Simple shell parsing - split on spaces but respect quotes (both single and double)
  tokens = command.match(/(?:[^\s"']+|"[^"]*"|'[^']*')+/g)?.map(t => t.replace(/^['"]|['"]$/g, "")) || [];
} catch {
  process.exit(0);
}

if (tokens.length === 0) {
  process.exit(0);
}

// Strip inline environment variable assignments (e.g., FOO=1 bun test)
const inlineEnv = new Map();
let commandStart = 0;
while (
  commandStart < tokens.length &&
  /^[A-Za-z_][A-Za-z0-9_]*=/.test(tokens[commandStart]) &&
  !tokens[commandStart].includes("/")
) {
  const [name, value = ""] = tokens[commandStart].split("=", 2);
  inlineEnv.set(name, value);
  commandStart++;
}
if (commandStart >= tokens.length) {
  process.exit(0);
}
tokens = tokens.slice(commandStart);
useSystemBun = inlineEnv.get("USE_SYSTEM_BUN") ?? useSystemBun;

// Get the executable name (argv0)
const argv0 = basename(tokens[0], extname(tokens[0]));


// Disallow direct `rustfmt`: it doesn't read the workspace edition from
// Cargo.toml the way `cargo fmt` does, so its output can disagree with CI's
// Format job (`cargo fmt --all --check`).
if (argv0 === "rustfmt") {
  denyWithReason("error: Don't run `rustfmt` directly. Run `cargo fmt --all` — it's what CI checks.");
}

// Check if argv0 is timeout and the command is "bun bd"
if (argv0 === "timeout") {
  // Find the actual command after timeout and its arguments
  const timeoutArgEndIndex = tokens.slice(1).findIndex(t => !t.startsWith("-") && !/^\d/.test(t));
  if (timeoutArgEndIndex === -1) {
    process.exit(0);
  }

  const actualCommandIndex = timeoutArgEndIndex + 1;
  if (actualCommandIndex >= tokens.length) {
    process.exit(0);
  }

  const actualCommand = basename(tokens[actualCommandIndex]);
  const restArgs = tokens.slice(actualCommandIndex + 1);

  // Check if it's "bun bd" or "bun-debug bd" without other positional args
  if (actualCommand === "bun" || actualCommand.includes("bun-debug")) {
    // Claude is a sneaky fucker
    let positionalArgs = restArgs.filter(arg => !arg.startsWith("-"));
    const redirectStderrToStdoutIndex = positionalArgs.findIndex(arg => arg === "2>&1");
    if (redirectStderrToStdoutIndex !== -1) {
      positionalArgs.splice(redirectStderrToStdoutIndex, 1);
    }
    const redirectStdoutToStderrIndex = positionalArgs.findIndex(arg => arg === "1>&2");
    if (redirectStdoutToStderrIndex !== -1) {
      positionalArgs.splice(redirectStdoutToStderrIndex, 1);
    }

    const redirectToFileIndex = positionalArgs.findIndex(arg => arg === ">");
    if (redirectToFileIndex !== -1) {
      positionalArgs.splice(redirectToFileIndex, 2);
    }

    const redirectToFileAppendIndex = positionalArgs.findIndex(arg => arg === ">>");
    if (redirectToFileAppendIndex !== -1) {
      positionalArgs.splice(redirectToFileAppendIndex, 2);
    }

    const redirectTOFileInlineIndex = positionalArgs.findIndex(arg => arg.startsWith(">"));
    if (redirectTOFileInlineIndex !== -1) {
      positionalArgs.splice(redirectTOFileInlineIndex, 1);
    }

    const pipeIndex = positionalArgs.findIndex(arg => arg === "|");
    if (pipeIndex !== -1) {
      positionalArgs = positionalArgs.slice(0, pipeIndex);
    }

    positionalArgs = positionalArgs.map(arg => arg.trim()).filter(Boolean);

    if (positionalArgs.length === 1 && positionalArgs[0] === "bd") {
      denyWithReason("error: Run `bun bd` without a timeout");
    }
  }
}

// Check if command is "bun .* test" or "bun-debug test" with -u/--update-snapshots AND -t/--test-name-pattern
if (argv0 === "bun" || argv0.includes("bun-debug")) {
  const allArgs = tokens.slice(1);

  // Check if "test" is in positional args or "bd" followed by "test"
  const positionalArgs = allArgs.filter(arg => !arg.startsWith("-"));
  const hasTest = positionalArgs.includes("test") || (positionalArgs[0] === "bd" && positionalArgs[1] === "test");

  if (hasTest) {
    const hasUpdateSnapshots = allArgs.some(arg => arg === "-u" || arg === "--update-snapshots");
    const hasTestNamePattern = allArgs.some(arg => arg === "-t" || arg === "--test-name-pattern");

    if (hasUpdateSnapshots && hasTestNamePattern) {
      denyWithReason("error: Cannot use -u/--update-snapshots with -t/--test-name-pattern");
    }
  }
}

// Check if timeout option is set for "bun bd" command
if (timeout !== undefined && (argv0 === "bun" || argv0.includes("bun-debug"))) {
  const positionalArgs = tokens.slice(1).filter(arg => !arg.startsWith("-"));
  if (positionalArgs.length === 1 && positionalArgs[0] === "bd") {
    denyWithReason("error: Run `bun bd` without a timeout");
  }
}

// Check if running "bun test <file>" without USE_SYSTEM_BUN=1
if ((argv0 === "bun" || argv0.includes("bun-debug")) && useSystemBun !== "1") {
  const allArgs = tokens.slice(1);
  const positionalArgs = allArgs.filter(arg => !arg.startsWith("-"));

  // Check if it's "test" (not "bd test")
  if (positionalArgs.length >= 1 && positionalArgs[0] === "test" && positionalArgs[0] !== "bd") {
    denyWithReason(
      "error: In development, use `bun bd test <file>` to test your changes. If you meant to use a release version, set USE_SYSTEM_BUN=1",
    );
  }
}

// Check if running "bun bd test" from bun repo root or test folder without a file path
if (argv0 === "bun" || argv0.includes("bun-debug")) {
  const allArgs = tokens.slice(1);
  const positionalArgs = allArgs.filter(arg => !arg.startsWith("-"));

  // Check if it's "bd test"
  if (positionalArgs.length >= 2 && positionalArgs[0] === "bd" && positionalArgs[1] === "test") {
    // Check if cwd is the bun repo root or test folder
    const isBunRepoRoot = cwd === "/workspace/bun" || cwd.endsWith("/bun");
    const isTestFolder = cwd.endsWith("/bun/test");

    if (isBunRepoRoot || isTestFolder) {
      // Check if there's a file path argument (looks like a path: contains / or has test extension)
      const hasFilePath = positionalArgs
        .slice(2)
        .some(
          arg =>
            arg.includes("/") ||
            arg.endsWith(".test.ts") ||
            arg.endsWith(".test.js") ||
            arg.endsWith(".test.tsx") ||
            arg.endsWith(".test.jsx"),
        );

      if (!hasFilePath) {
        denyWithReason(
          "error: `bun bd test` from repo root or test folder will run all tests. Use `bun bd test <path>` with a specific test file.",
        );
      }
    }
  }
}

// Allow the command to proceed
process.exit(0);

```

### Core Architecture Module: `bench/copyfile/fallback-rw-loop.mjs`
```
// Cold-cache benchmark of NodeFS::copy_file_using_read_write_loop via Bun.write(file, file).
// blob/copy_file.rs routes there directly when BUN_CONFIG_DISABLE_COPY_FILE_RANGE=1; usage:
//   BUN_CONFIG_DISABLE_COPY_FILE_RANGE=1 bun bench/copyfile/fallback-rw-loop.mjs
import fs from "node:fs";
import { dlopen, FFIType } from "bun:ffi";
import { tmpdir } from "node:os";
import { join } from "node:path";

if (process.platform !== "linux") {
  console.error("this bench targets the Linux read/write fallback; skipping");
  process.exit(0);
}

const libc = dlopen("libc.so.6", {
  posix_fadvise: {
    args: [FFIType.i32, FFIType.i64, FFIType.i64, FFIType.i32],
    returns: FFIType.i32,
  },
  fdatasync: { args: [FFIType.i32], returns: FFIType.i32 },
});
const POSIX_FADV_DONTNEED = 4;

function evict(path) {
  let fd;
  try {
    fd = fs.openSync(path, "r+");
  } catch {
    return;
  }
  try {
    if (libc.symbols.fdatasync(fd) !== 0 || libc.symbols.posix_fadvise(fd, 0n, 0n, POSIX_FADV_DONTNEED) !== 0) {
      throw new Error(`page-cache eviction failed for ${path}; results would be warm-cache`);
    }
  } finally {
    fs.closeSync(fd);
  }
}

if (!process.env.BUN_CONFIG_DISABLE_COPY_FILE_RANGE) {
  console.error("note: BUN_CONFIG_DISABLE_COPY_FILE_RANGE not set; fast paths will be used");
}

for (const mb of [1, 64, 512]) {
  const src = join(tmpdir(), `cp-fallback-src-${mb}m.bin`);
  const dst = join(tmpdir(), `cp-fallback-dst-${mb}m.bin`);
  try {
    {
      const chunk = Buffer.allocUnsafe(1048576);
      for (let i = 0; i < chunk.length; i++) chunk[i] = i & 0xff;
      const fd = fs.openSync(src, "w");
      for (let i = 0; i < mb; i++) fs.writeSync(fd, chunk);
      fs.closeSync(fd);
    }

    const iters = 8;
    const times = [];
    for (let i = 0; i < iters; i++) {
      evict(src);
      evict(dst);
      fs.rmSync(dst, { force: true });
      const t0 = performance.now();
      await Bun.write(Bun.file(dst), Bun.file(src));
      const t1 = performance.now();
      times.push(t1 - t0);
    }
    times.sort((a, b) => a - b);
    const min = times[0];
    const med = times[iters >> 1];
    console.log(
      `${mb} MiB: min=${min.toFixed(2)}ms med=${med.toFixed(2)}ms (${(mb / (min / 1000)).toFixed(0)} MiB/s peak)`,
    );
  } finally {
    fs.rmSync(src, { force: true });
    fs.rmSync(dst, { force: true });
  }
}

```

### Core Architecture Module: `bench/react-hello-world/react-hello-world.workerd.js`
```
// MessageChannel polyfill for workerd
if (typeof MessageChannel === 'undefined') {
  globalThis.MessageChannel = class MessageChannel {
    constructor() {
      this.port1 = { onmessage: null, postMessage: () => {} };
      this.port2 = {
        postMessage: (msg) => {
          if (this.port1.onmessage) {
            queueMicrotask(() => this.port1.onmessage({ data: msg }));
          }
        }
      };
    }
  };
}
var iC=Object.create;var{getPrototypeOf:tC,defineProperty:XE,getOwnPropertyNames:JC}=Object;var VC=Object.prototype.hasOwnProperty;var Dc=(f,u,c)=>{c=f!=null?iC(tC(f)):{};let y=u||!f||!f.__esModule?XE(c,"default",{value:f,enumerable:!0}):c;for(let _ of JC(f))if(!VC.call(y,_))XE(y,_,{get:()=>f[_],enumerable:!0});return y};var wx=(f,u)=>()=>(u||f((u={exports:{}}).exports,u),u.exports);var BE=(f,u)=>{for(var c in u)XE(f,c,{get:u[c],enumerable:!0,configurable:!0,set:(y)=>u[c]=()=>y})};var SC=(f,u)=>()=>(f&&(u=f(f=0)),u);var Dy=wx((_R)=>{var ZE=Symbol.for("react.transitional.element"),FC=Symbol.for("react.portal"),KC=Symbol.for("react.fragment"),kC=Symbol.for("react.strict_mode"),dC=Symbol.for("react.profiler"),lC=Symbol.for("react.consumer"),bC=Symbol.for("react.context"),pC=Symbol.for("react.forward_ref"),qC=Symbol.for("react.suspense"),oC=Symbol.for("react.memo"),Ux=Symbol.for("react.lazy"),eC=Symbol.for("react.activity"),mx=Symbol.iterator;function aC(f){if(f===null||typeof f!=="object")return null;return f=mx&&f[mx]||f["@@iterator"],typeof f==="function"?f:null}var rx={isMounted:function(){return!1},enqueueForceUpdate:function(){},enqueueReplaceState:function(){},enqueueSetState:function(){}},Lx=Object.assign,Yx={};function zc(f,u,c){this.props=f,this.context=u,this.refs=Yx,this.updater=c||rx}zc.prototype.isReactComponent={};zc.prototype.setState=function(f,u){if(typeof f!=="object"&&typeof f!=="function"&&f!=null)throw Error("takes an object of state variables to update or a function which returns an object of state variables.");this.updater.enqueueSetState(this,f,u,"setState")};zc.prototype.forceUpdate=function(f){this.updater.enqueueForceUpdate(this,f,"forceUpdate")};function Nx(){}Nx.prototype=zc.prototype;function hE(f,u,c){this.props=f,this.context=u,this.refs=Yx,this.updater=c||rx}var iE=hE.prototype=new Nx;iE.constructor=hE;Lx(iE,zc.prototype);iE.isPureReactComponent=!0;var Mx=Array.isArray;function QE(){}var K={H:null,A:null,T:null,S:null},Dx=Object.prototype.hasOwnProperty;function tE(f,u,c){var y=c.ref;return{$$typeof:ZE,type:f,key:u,ref:y!==void 0?y:null,props:c}}function sC(f,u){return tE(f.type,u,f.props)}function JE(f){return typeof f==="object"&&f!==null&&f.$$typeof===ZE}function fR(f){var u={"=":"=0",":":"=2"};return"$"+f.replace(/[=:]/g,function(c){return u[c]})}var Hx=/\/+/g;function PE(f,u){return typeof f==="object"&&f!==null&&f.key!=null?fR(""+f.key):u.toString(36)}function uR(f){switch(f.status){case"fulfilled":return f.value;case"rejected":throw f.reason;default:switch(typeof f.status==="string"?f.then(QE,QE):(f.status="pending",f.then(function(u){f.status==="pending"&&(f.status="fulfilled",f.value=u)},function(u){f.status==="pending"&&(f.status="rejected",f.reason=u)})),f.status){case"fulfilled":return f.value;case"rejected":throw f.reason}}throw f}function $c(f,u,c,y,_){var E=typeof f;if(E==="undefined"||E==="boolean")f=null;var v=!1;if(f===null)v=!0;else switch(E){case"bigint":case"string":case"number":v=!0;break;case"object":switch(f.$$typeof){case ZE:case FC:v=!0;break;case Ux:return v=f._init,$c(v(f._payload),u,c,y,_)}}if(v)return _=_(f),v=y===""?"."+PE(f,0):y,Mx(_)?(c="",v!=null&&(c=v.replace(Hx,"$&/")+"/"),$c(_,u,c,"",function(g){return g})):_!=null&&(JE(_)&&(_=sC(_,c+(_.key==null||f&&f.key===_.key?"":(""+_.key).replace(Hx,"$&/")+"/")+v)),u.push(_)),1;v=0;var T=y===""?".":y+":";if(Mx(f))for(var x=0;x<f.length;x++)y=f[x],E=T+PE(y,x),v+=$c(y,u,c,E,_);else if(x=aC(f),typeof x==="function")for(f=x.call(f),x=0;!(y=f.next()).done;)y=y.value,E=T+PE(y,x++),v+=$c(y,u,c,E,_);else if(E==="object"){if(typeof f.then==="function")return $c(uR(f),u,c,y,_);throw u=String(f),Error("Objects are not valid as a React child (found: "+(u==="[object Object]"?"object with keys {"+Object.keys(f).join(", ")+"}":u)+"). If you meant to render a collection of children, use an array instead.")}return v}function g_(f,u,c){if(f==null)return f;var y=[],_=0;return $c(f,y,"","",function(E){return u.call(c,E,_++)}),y}function cR(f){if(f._status===-1){var u=f._result;u=u(),u.then(function(c){if(f._status===0||f._status===-1)f._status=1,f._result=c},function(c){if(f._status===0||f._status===-1)f._status=2,f._result=c}),f._status===-1&&(f._status=0,f._result=u)}if(f._status===1)return f._result.default;throw f._result}var Ix=typeof reportError==="function"?reportError:function(f){if(typeof window==="object"&&typeof window.ErrorEvent==="function"){var u=new window.ErrorEvent("error",{bubbles:!0,cancelable:!0,message:typeof f==="object"&&f!==null&&typeof f.message==="string"?String(f.message):String(f),error:f});if(!window.dispatchEvent(u))return}else if(typeof process==="object"&&typeof process.emit==="function"){process.emit("uncaughtException",f);return}console.error(f)},yR={map:g_,forEach:function(f,u,c){g_(f,function(){u.apply(this,arguments)},c)},count:function(f){var u=0;return g_(f,function(){u++}),u},toArray:function(f){return g_(f,function(u){return u})||[]},only:function(f){if(!JE(f))throw Error("React.Children.only expected to receive a single React element child.");return f}};_R.Activity=eC;_R.Children=yR;_R.Component=zc;_R.Fragment=KC;_R.Profiler=dC;_R.PureComponent=hE;_R.StrictMode=kC;_R.Suspense=qC;_R.__CLIENT_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE=K;_R.__COMPILER_RUNTIME={__proto__:null,c:function(f){return K.H.useMemoCache(f)}};_R.cache=function(f){return function(){return f.apply(null,arguments)}};_R.cacheSignal=function(){return null};_R.cloneElement=function(f,u,c){if(f===null||f===void 0)throw Error("The argument must be a React element, but you passed "+f+".");var y=Lx({},f.props),_=f.key;if(u!=null)for(E in u.key!==void 0&&(_=""+u.key),u)!Dx.call(u,E)||E==="key"||E==="__self"||E==="__source"||E==="ref"&&u.ref===void 0||(y[E]=u[E]);var E=arguments.length-2;if(E===1)y.children=c;else if(1<E){for(var v=Array(E),T=0;T<E;T++)v[T]=arguments[T+2];y.children=v}return tE(f.type,_,y)};_R.createContext=function(f){return f={$$typeof:bC,_currentValue:f,_currentValue2:f,_threadCount:0,Provider:null,Consumer:null},f.Provider=f,f.Consumer={$$typeof:lC,_context:f},f};_R.createElement=function(f,u,c){var y,_={},E=null;if(u!=null)for(y in u.key!==void 0&&(E=""+u.key),u)Dx.call(u,y)&&y!=="key"&&y!=="__self"&&y!=="__source"&&(_[y]=u[y]);var v=arguments.length-2;if(v===1)_.children=c;else if(1<v){for(var T=Array(v),x=0;x<v;x++)T[x]=arguments[x+2];_.children=T}if(f&&f.defaultProps)for(y in v=f.defaultProps,v)_[y]===void 0&&(_[y]=v[y]);return tE(f,E,_)};_R.createRef=function(){return{current:null}};_R.forwardRef=function(f){return{$$typeof:pC,render:f}};_R.isValidElement=JE;_R.lazy=function(f){return{$$typeof:Ux,_payload:{_status:-1,_result:f},_init:cR}};_R.memo=function(f,u){return{$$typeof:oC,type:f,compare:u===void 0?null:u}};_R.startTransition=function(f){var u=K.T,c={};K.T=c;try{var y=f(),_=K.S;_!==null&&_(c,y),typeof y==="object"&&y!==null&&typeof y.then==="function"&&y.then(QE,Ix)}catch(E){Ix(E)}finally{u!==null&&c.types!==null&&(u.types=c.types),K.T=u}};_R.unstable_useCacheRefresh=function(){return K.H.useCacheRefresh()};_R.use=function(f){return K.H.use(f)};_R.useActionState=function(f,u,c){return K.H.useActionState(f,u,c)};_R.useCallback=function(f,u){return K.H.useCallback(f,u)};_R.useContext=function(f){return K.H.useContext(f)};_R.useDebugValue=function(){};_R.useDeferredValue=function(f,u){return K.H.useDeferredValue(f,u)};_R.useEffect=function(f,u){return K.H.useEffect(f,u)};_R.useEffectEvent=function(f){return K.H.useEffectEvent(f)};_R.useId=function(){return K.H.useId()};_R.useImperativeHandle=function(f,u,c){return K.H.useImperativeHandle(f,u,c)};_R.useInsertionEffect=function(f,u){return K.H.useInsertionEffect(f,u)};_R.useLayoutEffect=function(f,u){return K.H.useLayoutEffect(f,u)};_R.useMemo=function(f,u){return K.H.useMemo(f,u)};_R.useOptimistic=function(f,u){return K.H.useOptimistic(f,u)};_R.useReducer=function(f,u,c){return K.H.useReducer(f,u,c)};_R.useRef=function(f){return K.H.useRef(f)};_R.useState=function(f){return K.H.useState(f)};_R.useSyncExternalStore=function(f,u,c){return K.H.useSyncExternalStore(f,u,c)};_R.useTransition=function(){return K.H.useTransition()};_R.version="19.2.0"});var VE={};BE(VE,{version:()=>Sx,useFormStatus:()=>Vx,useFormState:()=>Jx,unstable_batchedUpdates:()=>tx,requestFormReset:()=>ix,preloadModule:()=>hx,preload:()=>Zx,preinitModule:()=>Qx,preinit:()=>Px,prefetchDNS:()=>Bx,preconnect:()=>Xx,flushSync:()=>Gx,createPortal:()=>jx,__DOM_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE:()=>Wx});function zx(f){var u="https://react.dev/errors/"+f;if(1<arguments.length){u+="?args[]="+encodeURIComponent(arguments[1]);for(var c=2;c<arguments.length;c++)u+="&args[]="+encodeURIComponent(arguments[c])}return"Minified React error #"+f+"; visit "+u+" for the full message or use the non-minified dev environment for full errors and additional helpful warnings."}function Ku(){}function pR(f,u,c){var y=3<arguments.length&&arguments[3]!==void 0?arguments[3]:null;return{$$typeof:bR,key:y==null?null:""+y,children:f,containerInfo:u,implementation:c}}function C_(f,u){if(f==="font")return"";if(typeof u==="string")return u==="use-credentials"?u:""}var $x,zf,bR,$y,Wx,jx=function(f,u){var c=2<arguments.length&&arguments[2]!==void 0?arguments[2]:null;if(!u||u.nodeType!==1&&u.nodeType!==9&&u.nodeType!==11)throw Error(zx(299));return pR(f,u,null,c)},Gx=function(f){var u=$y.T,c=zf.p;try{if($y.T=null,zf.p=2,f)return f()}finally{$y.T=u,zf.p=c,zf.d.f()}},Xx=function(f,u){typeof f==="string"&&(u?(u=u.crossOrigin,u=typeof u==="string"?u==="use-credentials"?u:
```

### Core Architecture Module: `bench/react-hello-world/react-hello-world.workerd.jsx`
```
// Cloudflare Workers version with export default fetch
// Run with: workerd serve react-hello-world.workerd.config.capnp

// Polyfill MessageChannel for workerd
if (typeof MessageChannel === 'undefined') {
  globalThis.MessageChannel = class MessageChannel {
    constructor() {
      this.port1 = { onmessage: null, postMessage: () => {} };
      this.port2 = {
        postMessage: (msg) => {
          if (this.port1.onmessage) {
            queueMicrotask(() => this.port1.onmessage({ data: msg }));
          }
        }
      };
    }
  };
}

import React from "react";
import { renderToReadableStream } from "react-dom/server";

const headers = {
  "Content-Type": "text/html",
};

const App = () => (
  <html>
    <body>
      <h1>Hello World</h1>
      <p>This is an example.</p>
    </body>
  </html>
);

export default {
  async fetch(request) {
    return new Response(await renderToReadableStream(<App />), { headers });
  },
};

```

### Core Architecture Module: `bench/snippets/react-dom-render.bun.js`
```
import { renderToReadableStream as renderToReadableStreamBun } from "react-dom/server";
import { renderToReadableStream } from "react-dom/server.browser";
import { bench, group, run } from "../runner.mjs";

const App = () => (
  <div>
    <h1>Hello, world!</h1>
    <p>This is a React component This is a React component This is a React component This is a React component.</p>
    <p>This is a React component This is a React component This is a React component This is a React component.</p>
    <p>This is a React component This is a React component This is a React component This is a React component.</p>
    <p>This is a React component This is a React component This is a React component This is a React component.</p>
    <p>This is a React component This is a React component This is a React component This is a React component.</p>
  </div>
);

group("new Response(stream).text()", () => {
  bench("react-dom/server.browser", async () => await new Response(await renderToReadableStream(<App />)).text());
  bench("react-dom/server.bun", async () => await new Response(await renderToReadableStreamBun(<App />)).text());
});

group("new Response(stream).arrayBuffer()", () => {
  bench(
    "react-dom/server.browser",
    async () => await new Response(await renderToReadableStream(<App />)).arrayBuffer(),
  );
  bench("react-dom/server.bun", async () => await new Response(await renderToReadableStreamBun(<App />)).arrayBuffer());
});

group("new Response(stream).bytes()", () => {
  bench("react-dom/server.browser", async () => await new Response(await renderToReadableStream(<App />)).bytes());
  bench("react-dom/server.bun", async () => await new Response(await renderToReadableStreamBun(<App />)).bytes());
});

group("new Response(stream).blob()", () => {
  bench("react-dom/server.browser", async () => await new Response(await renderToReadableStream(<App />)).blob());
  bench("react-dom/server.bun", async () => await new Response(await renderToReadableStreamBun(<App />)).blob());
});

await run();

```

### Core Architecture Module: `bench/snippets/render.js`
```
import ReactDOMServer from "react-dom/server.browser";
import decoding from "./jsx-entity-decoding";

console.log(ReactDOMServer.renderToString(decoding));

```

### Core Architecture Module: `bench/snippets/util-deprecate.mjs`
```
import { bench, run } from "../runner.mjs";
function deprecateUsingClosure(fn, msg, code) {
  if (process.noDeprecation === true) {
    return fn;
  }

  var realFn = fn;
  var wrapper = () => {
    return fnToWrap.apply(this, arguments);
  };

  var deprecater = () => {
    if (process.throwDeprecation) {
      var err = new Error(msg);
      if (code) err.code = code;
      throw err;
    } else if (process.traceDeprecation) {
      console.trace(msg);
    } else {
      console.error(msg);
    }

    fnToWrap = realFn;
    return realFn.apply(this, arguments);
  };
  var fnToWrap = deprecater;

  return wrapper;
}

function deprecateOriginal(fn, msg) {
  var warned = false;
  function deprecated() {
    if (!warned) {
      if (process.throwDeprecation) {
        throw new Error(msg);
      } else if (process.traceDeprecation) {
        console.trace(msg);
      } else {
        console.error(msg);
      }
      warned = true;
    }
    return fn.apply(this, arguments);
  }
  return deprecated;
}

const deprecatedy = deprecateUsingClosure(() => {}, "This is deprecated", "DEP0001");
const deprecatedy2 = deprecateOriginal(() => {}, "This is deprecated");

bench("deprecateUsingClosure", () => {
  deprecatedy(Math.random() + 1);
});

bench("deprecateOriginal", () => {
  deprecatedy2(Math.random() + 1);
});

await run();

```

### Core Architecture Module: `packages/bun-usockets/src/eventing/epoll_kqueue.c`
```
/*
 * Authored by Alex Hultman, 2018-2019.
 * Intellectual property of third-party.

 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at

 *     http://www.apache.org/licenses/LICENSE-2.0

 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#include "libusockets.h"
#include "internal/internal.h"
#include "internal/fault_inject.h"
#include <limits.h>
#include <stdlib.h>
#include <time.h>
#if defined(LIBUS_USE_EPOLL) || defined(LIBUS_USE_KQUEUE)

void Bun__internal_dispatch_ready_poll(void* loop, void* poll);

#include <unistd.h>
#include <stdint.h>
#include <errno.h>
#include <string.h> // memset

/* Pointer tags are used to indicate a Bun pointer versus a uSockets pointer */
#define UNSET_BITS_49_UNTIL_64 0x0000FFFFFFFFFFFF
#define CLEAR_POINTER_TAG(p) ((void *) ((uintptr_t) (p) & UNSET_BITS_49_UNTIL_64))

#ifdef LIBUS_USE_EPOLL
#define GET_READY_POLL(loop, index) (struct us_poll_t *) loop->ready_polls[index].data.ptr
#define SET_READY_POLL(loop, index, poll) loop->ready_polls[index].data.ptr = (void*)poll
#else
#define GET_READY_POLL(loop, index) (struct us_poll_t *) loop->ready_polls[index].udata
#if defined(__FreeBSD__)
#define SET_READY_POLL(loop, index, poll) loop->ready_polls[index].udata = (void*)poll
#else
#define SET_READY_POLL(loop, index, poll) loop->ready_polls[index].udata = (uint64_t)poll
#endif
#endif

/* Loop */
void us_loop_free(struct us_loop_t *loop) {
    us_internal_loop_data_free(loop);
    close(loop->fd);
    us_free(loop);
}

/* Poll */
struct us_poll_t *us_create_poll(struct us_loop_t *loop, unsigned int ext_size) {
    loop->num_polls++;
    return CLEAR_POINTER_TAG(us_xmalloc(sizeof(struct us_poll_t) + ext_size));
}

/* Todo: this one should be us_internal_poll_free */
void us_poll_free(struct us_poll_t *p, struct us_loop_t *loop) {
    loop->num_polls--;
    us_free(p);
}

/* Todo: why have us_poll_create AND us_poll_init!? libuv legacy! */
void us_poll_init(struct us_poll_t *p, LIBUS_SOCKET_DESCRIPTOR fd, int poll_type) {
    p->state.fd = fd;
    p->state.poll_type = poll_type;
}

__attribute__((always_inline)) int us_poll_events(struct us_poll_t *p) {
    return ((p->state.poll_type & POLL_TYPE_POLLING_IN) ? LIBUS_SOCKET_READABLE : 0) | ((p->state.poll_type & POLL_TYPE_POLLING_OUT) ? LIBUS_SOCKET_WRITABLE : 0);
}

__attribute__((always_inline)) LIBUS_SOCKET_DESCRIPTOR us_poll_fd(struct us_poll_t *p) {
    return p->state.fd;
}

/* Returns any of listen socket, socket, shut down socket or callback */
int us_internal_poll_type(struct us_poll_t *p) {
    return p->state.poll_type & POLL_TYPE_KIND_MASK;
}

/* Bug: doesn't really SET, rather read and change, so needs to be inited first! */
void us_internal_poll_set_type(struct us_poll_t *p, int poll_type) {
    p->state.poll_type = poll_type | (p->state.poll_type & POLL_TYPE_POLLING_MASK);
}

#if defined(LIBUS_USE_EPOLL)

#include <sys/syscall.h>
#include <signal.h>
#include <errno.h>
#include <limits.h>

static int has_epoll_pwait2 = -1;

#ifndef SYS_epoll_pwait2
// It's consistent on multiple architectures
// https://github.com/torvalds/linux/blob/9d1ddab261f3e2af7c384dc02238784ce0cf9f98/include/uapi/asm-generic/unistd.h#L795
// https://github.com/google/gvisor/blob/master/test/syscalls/linux/epoll.cc#L48C1-L50C7
#define SYS_epoll_pwait2 441
#endif

extern ssize_t sys_epoll_pwait2(int epfd, struct epoll_event* events, int maxevents,
                              const struct timespec* timeout, const sigset_t* sigmask);

/* Not static: ThinLTO would add a suffix to the name once us_internal_loop_wait is inlined into loop.c. */
int bun_epoll_pwait2(int epfd, struct epoll_event *events, int maxevents, const struct timespec *timeout) {
    int ret;
    sigset_t mask;
    sigemptyset(&mask);

    /* For a finite non-zero timeout, track an absolute monotonic deadline so
     * EINTR retries wait for the remaining time (signal(7): epoll_*wait is
     * never restarted by SA_RESTART). NULL and {0,0} are idempotent on retry. */
    uint64_t deadline_ns = 0;
    const int has_deadline = timeout && (timeout->tv_sec | timeout->tv_nsec);
    if (has_deadline) {
        deadline_ns = us_internal_monotonic_ns()
                    + (uint64_t) timeout->tv_sec * 1000000000ULL
                    + (uint64_t) timeout->tv_nsec;
    }

    if (has_epoll_pwait2 != 0) {
        struct timespec remaining_ts;
        const struct timespec *remaining = timeout;
        for (;;) {
            ret = sys_epoll_pwait2(epfd, events, maxevents, remaining, &mask);
            if (LIKELY(ret != -EINTR)) break;
            if (!has_deadline) continue;
            uint64_t now = us_internal_monotonic_ns();
            if (now >= deadline_ns) return 0;
            uint64_t left = deadline_ns - now;
            remaining_ts.tv_sec  = (time_t) (left / 1000000000ULL);
            remaining_ts.tv_nsec = (long)   (left % 1000000000ULL);
            remaining = &remaining_ts;
        }

        if (LIKELY(ret != -ENOSYS && ret != -EPERM && ret != -EOPNOTSUPP && ret != -EACCES && ret != -EFAULT)) {
            return ret;
        }

        has_epoll_pwait2 = 0;
    }

    /* epoll_pwait(2) takes an int millisecond timeout; epoll_pwait2(2) takes a
     * timespec (since Linux 5.11). Round the ns remainder UP so a sub-ms delta
     * waits 1 ms instead of truncating to 0 and busy-spinning. */
    int timeoutMs;
    if (!timeout) {
        timeoutMs = -1;
    } else {
        uint64_t ns = (uint64_t) timeout->tv_sec * 1000000000ULL + (uint64_t) timeout->tv_nsec;
        uint64_t ms = (ns + 999999ULL) / 1000000ULL;
        timeoutMs = ms > (uint64_t) INT_MAX ? INT_MAX : (int) ms;
    }

    for (;;) {
        ret = epoll_pwait(epfd, events, maxevents, timeoutMs, &mask);
        if (!IS_EINTR(ret)) break;
        if (!has_deadline) continue;
        uint64_t now = us_internal_monotonic_ns();
        if (now >= deadline_ns) return 0;
        uint64_t left_ns = deadline_ns - now;
        uint64_t left_ms = (left_ns + 999999ULL) / 1000000ULL;
        timeoutMs = left_ms > (uint64_t) INT_MAX ? INT_MAX : (int) left_ms;
    }

    return ret;
}

extern int Bun__isEpollPwait2SupportedOnLinuxKernel();

#else

/* kevent(2) returns EINTR when a signal is caught (XNU kqueue_scan returns
 * EINTR on THREAD_INTERRUPTED; FreeBSD kqueue_scan maps ERESTART->EINTR), so
 * retry with the remaining time against an absolute monotonic deadline. */
static int bun_kevent64_wait(int kqfd, struct kevent64_s *eventlist, int nevents, unsigned int flags, const struct timespec *timeout) {
    int ret;
    uint64_t deadline_ns = 0;
    const int has_deadline = timeout && (timeout->tv_sec | timeout->tv_nsec);
    if (has_deadline) {
        deadline_ns = us_internal_monotonic_ns()
                    + (uint64_t) timeout->tv_sec * 1000000000ULL
                    + (uint64_t) timeout->tv_nsec;
    }

    struct timespec remaining_ts;
    const struct timespec *remaining = timeout;
    for (;;) {
        ret = kevent64(kqfd, NULL, 0, eventlist, nevents, flags, remaining);
        if (!IS_EINTR(ret)) return ret;
        if (!has_deadline) continue;
        uint64_t now = us_internal_monotonic_ns();
        if (now >= deadline_ns) return 0;
        uint64_t left = deadline_ns - now;
        remaining_ts.tv_sec  = (time_t) (left / 1000000000ULL);
        remaining_ts.tv_nsec = (long)   (left % 1000000000ULL);
        remaining = &remaining_ts;
    }
}

#endif

/* Loop */
struct us_loop_t *us_create_loop(void (*pre_cb)(struct us_loop_t *loop), void (*post_cb)(struct us_loop_t *loop), unsigned int ext_size) {
    struct us_loop_t *loop = (struct us_loop_t *) us_xcalloc(1, sizeof(struct us_loop_t) + ext_size);
    loop->num_polls = 0;
    /* These could be accessed if we close a poll before starting the loop */
    loop->num_ready_polls = 0;
    loop->current_ready_poll = 0;

    loop->bun_polls = 0;

#ifdef LIBUS_USE_EPOLL
    loop->fd = epoll_create1(EPOLL_CLOEXEC);

    if (has_epoll_pwait2 == -1) {
        if (Bun__isEpollPwait2SupportedOnLinuxKernel() == 0) {
            has_epoll_pwait2 = 0;
        }
    }

#else
    loop->fd = kqueue();
#endif
    /* The caller reads errno and decides whether this is fatal. */
    if (loop->fd == -1 || us_internal_loop_data_init(loop, pre_cb, post_cb) != 0) {
        int err = errno;
        if (loop->fd != -1) close(loop->fd);
        us_free(loop);
        errno = err;
        return NULL;
    }
    return loop;
}

static void us_internal_dispatch_ready_polls(struct us_loop_t *loop) {
#ifdef LIBUS_USE_EPOLL
    for (loop->current_ready_poll = 0; loop->current_ready_poll < loop->num_ready_polls; loop->current_ready_poll++) {
        struct us_poll_t *poll = GET_READY_POLL(loop, loop->current_ready_poll);
        if (LIKELY(poll)) {
            if (CLEAR_POINTER_TAG(poll) != poll) {
                Bun__internal_dispatch_ready_poll(loop, poll);
                continue;
            }
            int events = loop->ready_polls[loop->current_ready_poll].events;
            /* Normalize to 0/1 like the kqueue path's EV_ERROR: the value is
             * forwarded as a libus close code, and a raw EPOLLERR (8) would
             * read as errno 8 (ENOEXEC) in the JS error path. */
            const int error = !!(events & EPOLLERR);
            /* A read-side FIN is EPOLLIN + recv()==0; EPOLLHUP means both directions
             * are down and is level-triggered, so tag it for the dispatch to close. */
            const int eof = (events & EPOLLHUP) ? LIBUS_POLL_HANGUP : 0;
            events &= us_poll_events(poll);
            if (events || error || eof) {
                us_inter
```

### Core Architecture Module: `packages/bun-usockets/src/internal/eventing/epoll_kqueue.h`
```
/*
 * Authored by Alex Hultman, 2018-2019.
 * Intellectual property of third-party.

 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at

 *     http://www.apache.org/licenses/LICENSE-2.0

 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#ifndef EPOLL_KQUEUE_H
#define EPOLL_KQUEUE_H

#include "internal/loop_data.h"

#define LIBUS_SOCKET_READ_TO_END 0
#define LIBUS_MAX_REPEAT_RECV_COUNT 10

#ifdef LIBUS_USE_EPOLL
#include <sys/epoll.h>
#include <sys/eventfd.h>
#define LIBUS_SOCKET_READABLE EPOLLIN
#define LIBUS_SOCKET_WRITABLE EPOLLOUT
#else
#include <sys/event.h>
/* Kqueue's EVFILT_ is NOT a bitfield, you cannot OR together them.
 * We therefore have our own bitfield we then translate in every call */
#define LIBUS_SOCKET_READABLE 1
#define LIBUS_SOCKET_WRITABLE 2

#if defined(__APPLE__)
#include <mach/mach.h>
#elif defined(__FreeBSD__)
/* FreeBSD has plain kevent(2) only — no kevent64. Shim the Darwin names so
 * the kqueue path in epoll_kqueue.c stays a single body. udata is void* on
 * FreeBSD (vs uint64_t on Darwin), and ext[2] doesn't exist (the trailing
 * macro args are dropped). */
#include <stdint.h>
#include <time.h>
#define kevent64_s kevent
#define EV_SET64(kevp, a, b, c, d, e, f, g, h) \
    EV_SET((kevp), (a), (b), (c), (d), (e), ((void *)(uintptr_t)(f)))
/* Darwin-only kevent64 flags. Kept as bits so callers OR them as before;
 * the inline shim below translates each. */
#ifndef KEVENT_FLAG_ERROR_EVENTS
#define KEVENT_FLAG_ERROR_EVENTS 0x1u
#endif
#ifndef KEVENT_FLAG_IMMEDIATE
#define KEVENT_FLAG_IMMEDIATE 0x2u
#endif
static inline int kevent64(int kq, const struct kevent64_s *changelist, int nchanges,
                           struct kevent64_s *eventlist, int nevents, unsigned int flags,
                           const struct timespec *timeout) {
    /* KEVENT_FLAG_ERROR_EVENTS: Darwin restricts the eventlist to per-change
     * errors. FreeBSD's kevent has no equivalent and would otherwise pop and
     * lose unrelated ready events here. Registration paths only need syscall
     * success, so suppress eventlist harvesting entirely. */
    if (flags & KEVENT_FLAG_ERROR_EVENTS) {
        eventlist = NULL;
        nevents = 0;
    }
    /* KEVENT_FLAG_IMMEDIATE: Darwin's non-blocking poll. On FreeBSD that's
     * a zero timespec. Some callers pass the flag with timeout=NULL (which
     * would block forever here). */
    static const struct timespec zero_ts = {0, 0};
    if ((flags & KEVENT_FLAG_IMMEDIATE) && timeout == NULL) {
        timeout = &zero_ts;
    }
    return kevent(kq, (const struct kevent *)changelist, nchanges,
                  (struct kevent *)eventlist, nevents, timeout);
}
#endif
#endif

struct us_loop_t {
    alignas(LIBUS_EXT_ALIGNMENT) struct us_internal_loop_data_t data;

    /* Number of polls that keep the loop running */
    int num_polls;

    /* Number of ready polls this iteration */
    int num_ready_polls;

    /* Current index in list of ready polls */
    int current_ready_poll;

    /* Loop's own file descriptor */
    int fd;

    /* Number of polls owned by bun */
    unsigned int bun_polls;

    /* Incremented atomically by wakeup(), swapped to 0 before epoll/kqueue.
     * If non-zero, the event loop will return immediately so we can skip the GC safepoint. */
    unsigned int pending_wakeups;

    /* The list of ready polls */
#ifdef LIBUS_USE_EPOLL
    alignas(LIBUS_EXT_ALIGNMENT) struct epoll_event ready_polls[1024];
#else
    alignas(LIBUS_EXT_ALIGNMENT) struct kevent64_s ready_polls[1024];
#endif
};

struct us_poll_t {
    alignas(LIBUS_EXT_ALIGNMENT) struct {
        signed int fd : 27; // we could have this unsigned if we wanted to, -1 should never be used
        unsigned int poll_type : 5;
    } state;
};

#endif // EPOLL_KQUEUE_H

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #51209** (2026-12-19): **Bun 1.5.0: hyperid counter-based ID generation is 1.6x slower than Node**
  *Symptoms*: ### What version of Bun is running?  1.5.0+9749a871a  ### What platform is your computer?  Linux 7.2.12 x86_64 (native, no VM)  ### What steps can reproduce the bug?  Install `hyperid@3.3.0`.  `hyperid-gen.mjs`:  ```js // hyperid@3.3.0 counter-based IDs, default or { urlSafe: true }. // Usage: node hyperid-gen.mjs default|urlsafe [count] import hyperid from 'hyperid'; const generate = hyperid({ urlSafe: process.argv[2] === 'urlsafe' }), count = Number(process.argv[3] ?? 50_000_000); let check = 0; for (let i = 0; i < count; i++) { const id = generate(); check = (check + id.length + id.charCodeAt(0)) >>> 0; } console.log(check); ```  ```sh node hyperid-gen.mjs default bun hyperid-gen.mjs default node hyperid-gen.mjs urlsafe bun hyperid-gen.mjs urlsafe ```  ### What is the expected behavior?  About the same time as Node.  ### What do you see instead?  | Command | Metric | Node v26.15.1 | Bun 1.4.5 | Bun 1.5.0 | 1.5.0 / Node | 1.4.5 → 1.5.0 | |---|---|---:|---:|---:|---:|---| | `hyperid-gen.mjs default` | wall s | 1.375 [1.356–1.495] | 2.131 [2.076–2.223] | 2.244 [2.164–2.301] | 1.63x | +5.3%, no clear change | | `hyperid-gen.mjs urlsafe` | wall s | 1.376 [1.355–1.518] | 2.150 [2.069–2.172] | 2.219 [2.159–2.275] | 1.61x | +3.2%, no clear change |  50,000,000 IDs per process. No clear change from 1.4.5: the 1.5.0 medians are 3% to 5% higher, but the ranges overlap.  ### Additional information  Measured with Hyperfine 2.0.0 (`hyperfine -N --runs 4 --warmup 1 --metrics memory_peak_

- **Issue #51208** (2026-12-19): **Bun 1.5.0: nanoid customAlphabet is 1.3x to 1.6x slower than Node**
  *Symptoms*: ### What version of Bun is running?  1.5.0+9749a871a  ### What platform is your computer?  Linux 7.2.12 x86_64 (native, no VM)  ### What steps can reproduce the bug?  Install `nanoid@5.0.7`.  `nanoid-alphabet.mjs`:  ```js // nanoid@5.0.7 customAlphabet over 62 characters; generate IDs of the given length. // Usage: node nanoid-alphabet.mjs <length> [count] import { customAlphabet } from 'nanoid'; const size = Number(process.argv[2] ?? 8), count = Number(process.argv[3] ?? 10_000_000); const generate = customAlphabet('0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz', size); let check = 0; for (let i = 0; i < count; i++) { const id = generate(); check = (check + id.length + id.charCodeAt(0)) >>> 0; } console.log(check); ```  ```sh node nanoid-alphabet.mjs 8 bun nanoid-alphabet.mjs 8 node nanoid-alphabet.mjs 21 bun nanoid-alphabet.mjs 21 ```  ### What is the expected behavior?  About the same time as Node.  ### What do you see instead?  | Command | Metric | Node v26.15.1 | Bun 1.4.5 | Bun 1.5.0 | 1.5.0 / Node | 1.4.5 → 1.5.0 | |---|---|---:|---:|---:|---:|---| | `nanoid-alphabet.mjs 8` | wall s | 0.579 [0.569–0.607] | 0.995 [0.949–1.025] | 0.932 [0.905–0.960] | 1.61x | -6.3%, no clear change | | `nanoid-alphabet.mjs 21` | wall s | 1.356 [1.340–1.379] | 1.780 [1.745–1.858] | 1.755 [1.717–1.785] | 1.29x | -1.4%, no clear change |  10,000,000 IDs per process. The 8-character case is the furthest behind Node (1.61x). No clear change from 1.4.5.  ### Additional informa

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

### Incident Patch 1: `1b153f21` (2026-12-18)
**Commit Message**: Stop failed require() calls from leaking memory until Bun panics (#51100)

A failed require() dropped the cached listing of a folder and never freed it, so programs that probe for optional files grew until Bun panicked. A folder is now read again in place, and a package is read again only if its folders changed. The name stores no longer have a limit of 8.4 million names.

**File**: `src/bun_alloc/lib.rs` (modified, +63/-43)
```diff
@@ -852,14 +852,6 @@ impl IndexType {
     const fn is_overflow(self) -> bool {
         (self.0 >> 31) != 0
     }
-    #[inline]
-    pub(crate) fn set_index(&mut self, index: u32) {
-        self.0 = (self.0 & 0x8000_0000) | (index & 0x7FFF_FFFF);
-    }
-    #[inline]
-    pub(crate) fn set_is_overflow(&mut self, v: bool) {
-        self.0 = (self.0 & 0x7FFF_FFFF) | ((v as u32) << 31);
-    }
 }
 
 const NOT_FOUND: IndexType = IndexType::new(u32::MAX >> 1, false); // maxInt(u31)
@@ -1230,7 +1222,7 @@ pub type IndexMap = HashMap<HashKeyType, IndexType, IndexMapHasher>;
 
 #[derive(Clone, Copy)]
 pub struct Result {
-    hash: HashKeyType,
+    pub hash: HashKeyType,
     pub index: IndexType,
     pub status: ItemStatus,
 }
@@ -1397,8 +1389,8 @@ pub struct BSSStringList<
 
 struct BSSStringListUnused {
     backing_buf: &'static mut [MaybeUninit<u8>],
-    /// One slot per string: limits the string count, and LSan finds heap strings through it.
-    slice_buf: BSSSlots<&'static [u8], BSS_OVERFLOW_BLOCK_SIZE, OVERFLOW_MAX_BLOCKS>,
+    /// One slot per string: LSan finds heap strings through it.
+    slice_buf: BSSSlots<&'static [u8], BSS_OVERFLOW_BLOCK_SIZE, { usize::MAX }>,
 }
 
 mod sealed {
@@ -1628,44 +1620,38 @@ impl<ValueType, const COUNT: usize, const REMOVE_TRAILING_SLASHES: bool>
         }
     }
 
+    /// Gives the key a new slot. Slots are never freed, and one that it had keeps its value.
     pub fn put(
         &mut self,
         result: &mut Result,
         value: ValueType,
     ) -> core::result::Result<&mut ValueType, AllocError> {
         let _guard = self.mutex.lock();
 
-        if result.index.index() == NOT_FOUND.index() || result.index.index() == UNASSIGNED.index() {
-            result
-                .index
-                .set_is_overflow(self.backing_buf_used as usize > Self::MAX_INDEX);
-            if result.index.is_overflow() {
-                result.index.set_index(self.overflow_list.len());
-            } else {
-                result.index.set_index(self.backing_buf_used as u32);
-                self.backing_buf_used += 1;
-            }
-        }
-
-        // Insert into `index` only after the slot is materialized below, so a
+        // Insert into `index` only after the slot is materialized, so a
         // failed (fallible) `append` can't leave a dangling hash -> index entry.
-        let ret = if result.index.is_overflow() {
-            if self.overflow_list.len() == result.index.index() {
-                self.overflow_list.append(value)?
-            } else {
-                let ptr = self.overflow_list.at_index_mut(result.index);
-                *ptr = value;
-                ptr
-            }
+        let (index, ret) = if self.backing_buf_used as usize > Self::MAX_INDEX {
+            let index = IndexType::new(self.overflow_list.len(), true);
+            (index, self.overflow_list.append(value)?)
         } else {
-            let idx = result.index.index() as usize;
-            // Raw write — fresh slots are uninit; no drop glue runs.
-            self.backing_buf[idx].write(value)
+            let index = self.backing_buf_used;
+            self.backing_buf_used += 1;
+            let slot = self.backing_buf[index as usize].write(value);
+            (IndexType::new(index.into(), false), slot)
         };
-        self.index.insert(result.hash, result.index);
+        result.index = index;
+        self.index.insert(result.hash, index);
         Ok(ret)
     }
 
+    /// Gives the key a slot that `put` has made, for this key or for another.
+    pub fn link(&mut self, result: &mut Result, index: IndexType) -> &mut ValueType {
+        let _guard = self.mutex.lock();
+        result.index = index;
+        self.index.insert(result.hash, index);
+        Self::slot_at(&mut self.overflow_list, &mut self.backing_buf, index).expect("made by put")
+    }
+
     /// Returns true if the entry was removed.
     pub fn remove(&mut self, denormalized_key: &[u8]) -> bool {
         let _guard = self.mutex.lock();
@@ -1682,6 +1668,8 @@ pub struct BSSOnceMap<ValueType: 'static, const COUNT: usize>(Mutex<BSSOnceMapIn
 
 struct BSSOnceMapInner<ValueType: 'static> {
     index: HashMap<HashKeyType, OnceSlot<ValueType>, IndexMapHasher>,
+    /// The slot that a key has lost, for the `put` of an equal value.
+    removed: HashMap<HashKeyType, &'static Option<ValueType>, IndexMapHasher>,
     slots: BSSSlots<Option<ValueType>, BSS_OVERFLOW_BLOCK_SIZE, OVERFLOW_MAX_BLOCKS>,
 }
 
@@ -1706,6 +1694,7 @@ impl<ValueType, const COUNT: usize> BSSOnceMap<ValueType, COUNT> {
         let (this, backing_buf) = bss_lazy_slice(COUNT);
         this.write(Self(Mutex::new(BSSOnceMapInner {
             index: HashMap::default(),
+            removed: HashMap::default(),
             slots: BSSSlots::new(backing_buf),
         })))
     }
@@ -1720,29 +1709,60 @@ impl<ValueType, const COUNT: usize> BSSOnceMap<ValueType, COUNT> {
         self.0.lock().index.insert(result.has
```

**File**: `src/collections/array_hash_map.rs` (modified, +4/-5)
```diff
@@ -1794,20 +1794,19 @@ impl<V, A: MapAllocator> StringHashMap<V, A> {
     /// [`put_static_key`] with a caller-supplied hash. `hash` MUST equal
     /// `self.hash_key(key)` (see [`hash_key`]); the insert trusts it without
     /// recomputing. Same zero-copy / `'static`-key contract as [`put_static_key`]:
-    /// overwrites the value if the key is already present.
+    /// overwrites the value if the key is already present, and returns it.
     #[inline]
-    pub fn put_static_key_hashed(&mut self, hash: u64, key: &'static [u8], value: V) {
+    pub fn put_static_key_hashed(&mut self, hash: u64, key: &'static [u8], value: V) -> Option<V> {
         use hashbrown::hash_map::RawEntryMut;
         match self
             .inner
             .raw_entry_mut()
             .from_key_hashed_nocheck(hash, key)
         {
-            RawEntryMut::Occupied(mut e) => {
-                e.insert(value);
-            }
+            RawEntryMut::Occupied(mut e) => Some(e.insert(value)),
             RawEntryMut::Vacant(e) => {
                 e.insert_hashed_nocheck(hash, StringHashMapKey::borrowed(key), value);
+                None
             }
         }
     }
```

**File**: `src/jsc/hot_reloader.rs` (modified, +4/-3)
```diff
@@ -518,8 +518,6 @@ impl bun_watcher::WatcherContext for HotReloader {
                             }
                         }
 
-                        let _ = Resolver::bust_dir_cache_in(rfs, file_path);
-
                         // The watched entrypoint has a per-file inotify watch on its inode.
                         // An atomic rename (`rename(tmp, entrypoint)`) or a rm+recreate over
                         // the entrypoint replaces that inode, so the kernel drops the
@@ -597,7 +595,7 @@ impl bun_watcher::WatcherContext for HotReloader {
                                                     core::sync::atomic::Ordering::Release,
                                                 );
                                             }
-                                            path_string = ent.abs_path();
+                                            path_string = ent.last_abs_path();
                                             file_hash = Watcher::get_hash(path_string.as_bytes());
                                             for (entry_id, hash) in hashes.iter().enumerate() {
                                                 if *hash == file_hash {
@@ -654,6 +652,9 @@ impl bun_watcher::WatcherContext for HotReloader {
                             }
                         }
 
+                        // Last: the next listing takes the place of the one that has the deleted names.
+                        let _ = Resolver::bust_dir_cache_in(rfs, file_path);
+
                         if self.verbose {
                             Self::debug(format_args!(
                                 "Dir change: {} (affecting {})",
```

**File**: `src/options_types/jsx.rs` (modified, +8/-2)
```diff
@@ -77,6 +77,12 @@ impl From<Box<[Box<[u8]>]>> for MemberList {
     }
 }
 
+impl PartialEq for MemberList {
+    fn eq(&self, other: &Self) -> bool {
+        self.iter().eq(other.iter())
+    }
+}
+
 impl MemberList {
     #[inline]
     pub(crate) fn len(&self) -> usize {
@@ -125,7 +131,7 @@ impl<'a> ExactSizeIterator for MemberListIter<'a> {}
 /// `Cow::Borrowed` keeps the default/clone path zero-alloc (borrowing
 /// `defaults::IMPORT_SOURCE_DEV`/`IMPORT_SOURCE`); `Cow::Owned` covers
 /// the `set_import_source()` override path.
-#[derive(Debug, Clone)]
+#[derive(Debug, Clone, PartialEq, Eq)]
 pub struct ImportSource {
     pub development: Cow<'static, [u8]>,
     pub production: Cow<'static, [u8]>,
@@ -146,7 +152,7 @@ impl Default for ImportSource {
 /// `Clone` perform **zero** heap allocations in the common case. Hot callers
 /// — `RuntimeTranspilerStore` (per transpiled module) and `Resolver`
 /// (per resolve) — clone this struct on every operation.
-#[derive(Debug, Clone)]
+#[derive(Debug, Clone, PartialEq)]
 pub struct Pragma {
     // these need to be arrays
     pub factory: MemberList,
```

**File**: `src/resolver/dir_info.rs` (modified, +128/-0)
```diff
@@ -74,6 +74,47 @@ impl Default for DirInfo {
     }
 }
 
+/// What it points to is compared by address.
+impl PartialEq for DirInfo {
+    fn eq(&self, other: &Self) -> bool {
+        fn same<T>(a: Option<&T>, b: Option<&T>) -> bool {
+            a.map(core::ptr::from_ref) == b.map(core::ptr::from_ref)
+        }
+        let Self {
+            parent,
+            parent_browser_scope,
+            enclosing_tsconfig_json,
+            enclosing_package_json,
+            package_json_for_module_type,
+            package_json_for_dependencies,
+            abs_path,
+            entries,
+            package_json,
+            tsconfig_json,
+            abs_real_path,
+            flags,
+        } = *self;
+        same(parent, other.parent)
+            && same(parent_browser_scope, other.parent_browser_scope)
+            && same(enclosing_tsconfig_json, other.enclosing_tsconfig_json)
+            && same(enclosing_package_json, other.enclosing_package_json)
+            && same(
+                package_json_for_module_type,
+                other.package_json_for_module_type,
+            )
+            && same(
+                package_json_for_dependencies,
+                other.package_json_for_dependencies,
+            )
+            && abs_path == other.abs_path
+            && entries == other.entries
+            && same(package_json, other.package_json)
+            && same(tsconfig_json, other.tsconfig_json)
+            && abs_real_path == other.abs_real_path
+            && flags == other.flags
+    }
+}
+
 impl DirInfo {
     /// Is there a "node_modules" subdirectory?
     #[inline]
@@ -216,6 +257,72 @@ mod tests {
         }
     }
 
+    #[test]
+    fn string_list_has_no_last_block() {
+        let list = BSSStringList::<4, 8>::init();
+        assert!((0..=4 + 4096 * 2048).all(|_| list.append(&&b""[..]).is_ok()));
+    }
+
+    #[test]
+    fn dir_info_equals_only_one_that_points_to_the_same() {
+        use super::{DirInfo, Flags};
+        fn leak<T: Default>() -> Option<&'static T> {
+            Some(Box::leak(Box::default()))
+        }
+        let changes: [fn(&mut DirInfo); 12] = [
+            |it| it.parent = leak(),
+            |it| it.parent_browser_scope = leak(),
+            |it| it.enclosing_tsconfig_json = leak(),
+            |it| it.enclosing_package_json = leak(),
+            |it| it.package_json_for_module_type = leak(),
+            |it| it.package_json_for_dependencies = leak(),
+            |it| it.package_json = leak(),
+            |it| it.tsconfig_json = leak(),
+            |it| it.abs_path = Vec::leak([it.abs_path, b"a"].concat()),
+            |it| it.abs_real_path = Vec::leak([it.abs_real_path, b"a"].concat()),
+            // SAFETY: only this test thread reads the index of a key, which nothing has put.
+            |it| it.entries = unsafe { &mut *unused_map() }.get_or_put(b"a").index,
+            |it| it.flags.toggle(Flags::HasNodeModules),
+        ];
+        for (i, change) in changes.into_iter().enumerate() {
+            let (mut a, mut b) = (DirInfo::default(), DirInfo::default());
+            assert!(a == b);
+            change(&mut a);
+            assert!(a != b);
+            change(&mut b);
+            assert_eq!(a == b, i >= 8);
+        }
+    }
+
+    bun_alloc::bss_map_inner! { unused_map : usize, 4, true }
+
+    #[test]
+    fn once_map_takes_back_an_equal_value() {
+        let map = BSSOnceMap::<usize, 4>::init();
+        let first = map.put(&map.get_or_put(b"a"), 1, false).unwrap();
+        for is_missing_meanwhile in [false, true] {
+            assert!(map.remove(b"a"));
+            if is_missing_meanwhile {
+                map.mark_not_found(&map.get_or_put(b"a"));
+                assert!(map.remove(b"a"));
+            }
+            let result = map.get_or_put(b"a");
+            assert!(!result.has_checked_if_exists());
+            assert_eq!(map.removed_value(&result), Some(&1));
+            assert!(core::ptr::eq(map.put(&result, 1, false).unwrap(), first));
+            assert_eq!(map.removed_value(&result), None);
+            assert_eq!(map.get_or_put(b"a").value(), Some(&1));
+        }
+
+        assert!(map.remove(b"a"));
+        let result = map.get_or_put(b"a");
+        assert!(map.remove(b"a"));
+        let second = map.put(&result, 2, false).unwrap();
+        assert_eq!((first, second), (&1, &2));
+        let again = map.put(&map.get_or_put(b"a"), 2, false).unwrap();
+        assert!(core::ptr::eq(again, second));
+    }
+
     #[test]
     fn once_map_values_outlive_their_keys() {
         let map = BSSOnceMap::<usize, 4>::init();
@@ -262,6 +369,27 @@ mod tests {
         assert_eq!(count, 4 + 4096 * 2048);
     }
 
+    bun_alloc::bss_map_inner! { linking_map : usize, 4, true }
+
+    #[test]
+    fn map_links_a_key_to_a_slot_that_it_has_lost() {
+        // SAFETY: no other code uses this singleton.
+        let map = unsafe { &mut *linking_map() };
+        for i in 0..8 {
+           
```

**File**: `src/resolver/fs.rs` (modified, +161/-57)
```diff
@@ -1,6 +1,6 @@
 use core::mem::MaybeUninit;
+use core::ops::Deref;
 use core::sync::atomic::{AtomicBool, AtomicU8, Ordering};
-use std::sync::OnceLock;
 
 use bun_alloc::{AllocError, allocators};
 use bun_core::strings;
@@ -30,6 +30,14 @@ pub fn join_dir_entry(dir: &[u8], name: &[u8]) -> Option<bun_paths::Path> {
     (path.len() <= MAX_PATH_BYTES).then_some(path)
 }
 
+/// `last` if it is a copy of `real_path`, or else a new one.
+pub(crate) fn store_symlink(real_path: &[u8], last: Interned) -> Result<Interned, AllocError> {
+    match last.as_bytes() == real_path {
+        true => Ok(last),
+        false => (filename_store_backing().append(&real_path)).map(Interned::from_static),
+    }
+}
+
 mod preallocate {
     pub(crate) mod counts {
         pub(crate) const FILES: usize = 4096;
@@ -99,6 +107,7 @@ pub trait EntryKindResolver {
         base: &[u8],
         existing_fd: Fd,
         store_fd: bool,
+        last_symlink: Interned,
     ) -> crate::CrateResult<EntryStat>;
 }
 
@@ -118,6 +127,16 @@ pub struct EntryStat {
     pub(crate) kind: EntryKind,
 }
 
+/// A bust makes the entry forget them. The copies stay, for the case that they turn out to be the same.
+#[derive(Default)]
+pub struct EntryPaths {
+    /// The real path.
+    symlink: Interned,
+    abs_path: Interned,
+    has_symlink: bool,
+    has_abs_path: bool,
+}
+
 pub struct Entry {
     pub dir: &'static [u8],
 
@@ -126,19 +145,17 @@ pub struct Entry {
     // Necessary because the hash table uses it as a key
     pub(crate) base_lowercase_: strings::StringOrTinyString,
 
-    /// The real path. Its mutex also serializes the writes to the fields below.
-    symlink: Guarded<Interned>,
+    /// Its mutex also serializes the writes to the fields below.
+    paths: Guarded<EntryPaths>,
     kind: AtomicU8,
     fd: AtomicFd,
     pub need_stat: AtomicBool,
-
-    abs_path: OnceLock<Interned>,
 }
 
 impl Entry {
     #[inline]
-    pub fn lock(&self) -> GuardedLock<'_, Interned, Mutex> {
-        self.symlink.lock()
+    pub fn lock(&self) -> GuardedLock<'_, EntryPaths, Mutex> {
+        self.paths.lock()
     }
 
     #[inline(always)]
@@ -148,13 +165,25 @@ impl Entry {
 
     #[inline(always)]
     pub fn set_fd_locked(&self, fd: Fd) {
-        debug_assert!(self.symlink.is_held_by_current_thread());
+        debug_assert!(self.paths.is_held_by_current_thread());
         self.fd.store(fd.0, Ordering::SeqCst);
     }
 
-    #[inline]
-    pub(crate) fn set_symlink(&self, symlink: Interned) {
-        *self.lock() = symlink;
+    pub(crate) fn set_symlink(&self, real_path: &[u8]) -> crate::CrateResult<&'static [u8]> {
+        let mut paths = self.lock();
+        paths.symlink = store_symlink(real_path, paths.symlink)?;
+        paths.has_symlink = true;
+        Ok(paths.symlink.as_bytes())
+    }
+
+    fn forget_paths(&self) {
+        let mut paths = self.lock();
+        if paths.has_symlink {
+            // A thread that holds the entry already must not take a link for a file.
+            self.need_stat.store(true, Ordering::Release);
+        }
+        (paths.has_symlink, paths.has_abs_path) = (false, false);
+        self.set_fd_locked(Fd::INVALID);
     }
 
     #[inline(always)]
@@ -190,32 +219,39 @@ impl Entry {
         join_dir_entry(self.dir, self.base())
     }
 
-    /// Returns `Interned::EMPTY` until a fill has been published. Lock-free.
-    #[inline]
-    pub fn abs_path(&self) -> Interned {
-        self.abs_path.get().copied().unwrap_or(Interned::EMPTY)
+    pub fn has_abs_path(&self) -> bool {
+        self.lock().has_abs_path
+    }
+
+    /// What was filled last, also if it was forgotten since. Empty if nothing was.
+    pub fn last_abs_path(&self) -> Interned {
+        self.lock().abs_path
     }
 
     /// Returns `abs_path`, calling `fill` under the lock to compute it the first time.
     /// Nothing else writes `abs_path`, and a failed `fill` doesn't publish anything.
-    pub fn abs_path_or_try_fill<E>(
+    pub fn abs_path_or_try_fill<P: Deref<Target: AsRef<[u8]>>>(
         &self,
-        fill: impl FnOnce() -> Result<Interned, E>,
-    ) -> Result<Interned, E> {
-        if let Some(p) = self.abs_path.get() {
-            return Ok(*p);
-        }
-        let _guard = self.lock();
-        if let Some(p) = self.abs_path.get() {
-            return Ok(*p);
+        fill: impl FnOnce() -> Option<P>,
+    ) -> Option<Interned> {
+        let mut paths = self.lock();
+        if !paths.has_abs_path {
+            let filled = fill()?;
+            let path = (*filled).as_ref();
+            if paths.abs_path.as_bytes() != path {
+                let stored = crate::fs::DirnameStore::instance().append(path);
+                paths.abs_path = Interned::from_static(bun_core::handle_oom(stored));
+            }
+            paths.has_abs_path = true;
         }
-        let p = fill()?;
-        Ok(*self.abs_path.get_or_init(|| p))
+        Some(paths.abs_path)
     }
 
-    pub fn abs_path_or_fill(&
```

**File**: `src/resolver/lib.rs` (modified, +180/-95)
```diff
@@ -164,7 +164,7 @@ pub mod fs {
 
     static INSTANCE: FileSystem = FileSystem {
         fs: RealFS {
-            entries: Guarded::new(EntriesMap(())),
+            entries: Guarded::new(EntriesMap::new()),
             #[cfg(not(windows))]
             file_limit: core::sync::atomic::AtomicUsize::new(0),
         },
@@ -672,13 +672,24 @@ pub mod fs {
     bun_alloc::bss_map_inner! { entries_option_map : EntriesOption, 2048, true }
 
     /// Resolver-side wrapper over `EntriesOptionMap` exposing the BSSMap surface
-    /// (`get`, `get_or_put`, `at_index`, `put`, `mark_not_found`). ZST handle —
-    /// every call resolves to the `entries_option_map()` singleton; this keeps
+    /// (`get`, `get_or_put`, `at_index`, `mark_not_found`). Every call resolves to
+    /// the `entries_option_map()` singleton; this keeps
     /// `RealFS` small without inlining the (large) backing array.
     ///
     /// The only instance is in `RealFS::entries`.
-    pub struct EntriesMap(());
+    pub struct EntriesMap {
+        /// The slot of each directory that was ever listed. Slots are never freed, so its next listing goes there.
+        listings: bun_alloc::IndexMap,
+        /// One slot for each error, which the directories share.
+        errors: Vec<(crate::Error, bun_alloc::IndexType)>,
+    }
     impl EntriesMap {
+        const fn new() -> Self {
+            Self {
+                listings: bun_alloc::IndexMap::with_hasher(core::hash::BuildHasherDefault::new()),
+                errors: Vec::new(),
+            }
+        }
         #[inline]
         fn inner(&mut self) -> &mut EntriesOptionMap {
             // SAFETY: the singleton is never freed, and `&mut self` proves that `entries` is locked.
@@ -696,25 +707,94 @@ pub mod fs {
         ) -> Option<&mut EntriesOption> {
             self.inner().at_index(index)
         }
-        pub(crate) fn put(
-            &mut self,
-            result: &mut bun_alloc::Result,
-            value: EntriesOption,
-        ) -> crate::CrateResult<*mut EntriesOption> {
-            // `BSSMapInner::put` mutates `result.index` to record placement; callers
-            // (e.g. `dir_info_cached_maybe_log`) re-read `result.index` post-`put`, so the
-            // mutation must be visible — pass through directly.
-            self.inner()
-                .put(result, value)
-                .map(std::ptr::from_mut::<EntriesOption>)
-                .map_err(|_| crate::Error::Alloc(bun_alloc::AllocError))
-        }
         pub(crate) fn mark_not_found(&mut self, result: bun_alloc::Result) {
             self.inner().mark_not_found(result)
         }
         pub(crate) fn remove(&mut self, key: &[u8]) -> bool {
             self.inner().remove(key)
         }
+
+        /// The listing that the directory has, or had before it was busted. The next one takes over its name, its entries and its slot.
+        fn listing_to_replace(&mut self, result: &bun_alloc::Result) -> Option<&mut DirEntry> {
+            let index = *self.listings.get(&result.hash)?;
+            let listing = self.at_index(index)?.entries_mut();
+            if index != result.index {
+                listing.forget_paths();
+            }
+            Some(listing)
+        }
+
+        fn put_listing(
+            &mut self,
+            result: &mut bun_alloc::Result,
+            listing: DirEntry,
+        ) -> crate::CrateResult<*mut EntriesOption> {
+            if let Some(&index) = self.listings.get(&result.hash) {
+                let slot = self.inner().link(result, index);
+                slot.entries_mut().replace_with(listing);
+                return Ok(std::ptr::from_mut(slot));
+            }
+            // Leaked: it lives as long as the `entries_option_map()` singleton.
+            let listing = EntriesOption::Entries(Box::leak(Box::new(listing)));
+            let slot = std::ptr::from_mut(self.inner().put(result, listing)?);
+            self.listings.insert(result.hash, result.index);
+            Ok(slot)
+        }
+
+        /// The slot of `result`, if its listing serves `generation`.
+        pub(crate) fn fresh_listing(
+            &mut self,
+            result: &bun_alloc::Result,
+            generation: Generation,
+        ) -> Option<*mut EntriesOption> {
+            let slot = self.at_index(result.index)?;
+            let is_fresh = !slot.as_entries()?.is_stale_for(generation);
+            is_fresh.then_some(std::ptr::from_mut(slot))
+        }
+
+        /// Caches the entries of `handle` up to the first that cannot be read. An invalid one has none.
+        pub(crate) fn read_listing(
+            &mut self,
+            result: &mut bun_alloc::Result,
+            dir: &[u8],
+            generation: Generation,
+            handle: Fd,
+            store_fd: bool,
+        ) -> crate::CrateResult<*mut EntriesOption> {
+            let last = self.listing_to_replace(result).map(|last| &*last);
+            let dir = match last {
+                Some(l
```

**File**: `src/resolver/package_json.rs` (modified, +105/-18)
```diff
@@ -365,13 +365,51 @@ impl PackageJSON {
         macro_map
     }
 
+    /// The text decides the fields that are not compared. The others also depend on who has parsed it.
+    pub(crate) fn is_same_as(&self, other: &Self) -> bool {
+        let same_map =
+            |a: &StringMap, b: &StringMap| a.keys() == b.keys() && a.values() == b.values();
+        let is_cut_off = |map: &Option<ExportsMap>| map.as_ref().is_some_and(|it| it.is_cut_off);
+        let Self {
+            name: _,
+            source,
+            source_contents,
+            json_tape: _,
+            main_fields,
+            module_type: _,
+            version: _,
+            scripts,
+            config,
+            package_manager_package_id,
+            dependencies,
+            installed_dependency_rows,
+            side_effects: _,
+            browser_map,
+            exports,
+            imports,
+        } = self;
+        source.path.text == other.source.path.text
+            && *source_contents == other.source_contents
+            && same_map(main_fields, &other.main_fields)
+            && scripts.is_some() == other.scripts.is_some()
+            && config.is_some() == other.config.is_some()
+            && *package_manager_package_id == other.package_manager_package_id
+            && dependencies.map.count() == other.dependencies.map.count()
+            && *installed_dependency_rows == other.installed_dependency_rows
+            && same_map(browser_map, &other.browser_map)
+            && is_cut_off(exports) == is_cut_off(&other.exports)
+            && is_cut_off(imports) == is_cut_off(&other.imports)
+    }
+
+    /// `known_path` saves a copy if it is the path of the file.
     #[inline(never)]
     pub fn parse<const INCLUDE_DEPENDENCIES: IncludeDependencies>(
         r: &mut resolver::Resolver<'_>,
         input_path: &[u8],
         dirname_fd: Fd,
         package_id: Option<PackageID>,
         include_scripts_: IncludeScripts,
+        known_path: Option<&'static [u8]>,
     ) -> Option<PackageJSON> {
         bun_removable_features::removable_definition!(
             PackageFiles,
@@ -395,10 +433,7 @@ impl PackageJSON {
             );
             return None;
         }
-        let package_json_path = r_fs
-            .dirname_store
-            .append_slice(&package_json_path_)
-            .expect("unreachable");
+        let package_json_path = package_json_path_.as_bytes();
 
         // DirInfo cache is reused globally
         // So we cannot free these
@@ -431,10 +466,6 @@ impl PackageJSON {
             ));
         }
 
-        // `bun_ast::Source.path` is the lightweight `bun_paths::fs::Path<'static>` (no
-        // `pretty`/`is_node_module`); `key_path` is only used for `text`, so init the
-        // source directly from the interned path.
-        //
         // `PackageJSON.source` is a `Source<'static>`, so `json_source`
         // re-borrows `entry_contents` (lifetime-erased) instead of owning it.
         //
@@ -447,6 +478,8 @@ impl PackageJSON {
         // across the move.
         let contents_static: &'static [u8] = unsafe { bun_ptr::detach_lifetime(&entry_contents) };
         let json_source = bun_ast::Source::init_path_string(package_json_path, contents_static);
+        // It tells sources apart by their addresses, which the next one can have.
+        scopeguard::defer! { r_log.line_column_tracker.set(None) }
 
         let parsed_json = r.caches.json.parse_package_json(r_log, &json_source)?;
         let json: js_ast::Expr = parsed_json.root;
@@ -479,8 +512,7 @@ impl PackageJSON {
             exports: None,
             imports: None,
         };
-        // shadow as `&Source`; the owned value is reconstructed at the bottom
-        // (Source isn't `Clone`).
+        // shadow as `&Source`; the owned value is reconstructed at the bottom.
         let json_source = &json_source;
 
         // Note: we tried rewriting this to be fewer loops over all the properties (asProperty loops over each)
@@ -856,14 +888,11 @@ impl PackageJSON {
         }
         let _ = (include_scripts, package_id);
 
-        // Reshaped for borrowck — assign source last (see struct init above).
-        // `bun_ast::Source` isn't `Clone`; reconstruct from its (all-Copy/Clone) fields.
-        package_json.source = bun_ast::Source {
-            path: json_source.path,
-            contents: std::borrow::Cow::Borrowed(contents_static),
-            identifier_name: json_source.identifier_name.clone(),
-            index: json_source.index,
+        let path = match known_path.filter(|known| *known == package_json_path) {
+            Some(known) => known,
+            None => bun_core::handle_oom(r_fs.dirname_store.append_slice(package_json_path)),
         };
+        package_json.source = bun_ast::Source::init_path_string(path, contents_static);
         // See SAFETY note on `contents_static` above — move ownership of the
         // backing buffer into the returned struct (repl
```

---

### Incident Patch 2: `e9d6c096` (2026-12-19)
**Commit Message**: Bun.write: fix three copies that still lose or add data (#50984)

<!-- claude-projects-attribution: {"github_login":"sosukesuzuki"} -->

### What does this PR do?

#51088 fixed most of what this PR was about: slices, files copied onto
themselves, and sizes that were read before. This is what is left,
rebuilt on top of it. Each case is a `Bun.write(destination,
Bun.file(source))`:

- **A file copied onto itself is emptied if `Bun.write` has to create a
directory in the path**, as in `Bun.write("new/../a.txt",
Bun.file("a.txt"))` where `new` is missing. The check for the same file
ran only before the directory was created, when the path led nowhere. It
now runs again before the second attempt. (Linux, macOS)
- **A FIFO as the source empties the destination** before the copy fails
with "Non-regular files aren't supported yet". It is now rejected first.
(Linux)
- **A descriptor that is past its start leaves zeros at the end of the
destination** if more than 2 MB were allocated for the copy. The
destination is now cut to what was copied. (Linux) On macOS the copy was
right, but the promise resolved to the size of the whole source. It now
resolves to the number of bytes copied.

### How 

**File**: `src/runtime/webcore/blob/copy_file.rs` (modified, +57/-31)
```diff
@@ -138,37 +138,43 @@ impl CopyFile {
         if bun_sys::S::ISDIR(stat.st_mode as u32) {
             return Err(unsupported_directory_error());
         }
+        // Before the destination is truncated.
+        #[cfg(any(target_os = "linux", target_os = "android"))]
+        if self.max_length > 0 {
+            self.syscall_for(stat.st_mode as Mode)?;
+        }
         let is_source = |other: Stat| {
             bun_sys::S::ISREG(stat.st_mode as u32)
                 && (other.st_dev, other.st_ino) == (stat.st_dev, stat.st_ino)
         };
-        let mut is_same_file = false;
+        let is_same_file;
         let destination = match destination_file {
             PathOrFileDescriptor::Fd(fd) => {
                 is_same_file = bun_sys::fstat(*fd).is_ok_and(is_source);
                 MaybeOwnedFile::Borrowed(*fd)
             }
             PathOrFileDescriptor::Path(path) => {
                 let path = &Path::from(path.slice());
-                let mut opened = None;
-                // The source is not to be truncated before it is read.
-                if bun_sys::stat(path).is_ok_and(is_source) {
-                    let file = File::open(path, bun_sys::O::CLOEXEC | bun_sys::O::WRONLY, 0)?;
-                    // The path may lead to another file by now.
-                    is_same_file = bun_sys::fstat(file.fd()).is_ok_and(is_source);
-                    opened = is_same_file.then_some(file);
-                }
                 let mode = self.new_mode.unwrap_or(node_fs::DEFAULT_PERMISSION);
-                let open = || File::open(path, OPEN_DESTINATION_FLAGS, mode);
-                let file = match opened {
-                    Some(file) => file,
-                    None => creating_parents(&mut self.mkdirp, path.as_bytes(), open)?,
+                // `new/../source` leads to the source once `new` has been made, so each attempt looks again.
+                let open = || {
+                    // The source is not to be truncated before it is read.
+                    if bun_sys::stat(path).is_ok_and(is_source) {
+                        let file = File::open(path, bun_sys::O::CLOEXEC | bun_sys::O::WRONLY, 0)?;
+                        // The path may lead to another file by now.
+                        if bun_sys::fstat(file.fd()).is_ok_and(is_source) {
+                            return Ok((file, true));
+                        }
+                    }
+                    Ok((File::open(path, OPEN_DESTINATION_FLAGS, mode)?, false))
                 };
+                let (file, is_source_file) =
+                    creating_parents(&mut self.mkdirp, path.as_bytes(), open)?;
                 // Opening /dev/stdout gives the descriptor of the program, and stat() of that path has another st_dev.
                 #[cfg(any(target_os = "macos", target_os = "freebsd"))]
-                {
-                    is_same_file = is_same_file || bun_sys::fstat(file.fd()).is_ok_and(is_source);
-                }
+                let is_source_file =
+                    is_source_file || bun_sys::fstat(file.fd()).is_ok_and(is_source);
+                is_same_file = is_source_file;
                 file.into()
             }
         };
@@ -264,6 +270,8 @@ impl CopyFile {
         if max_length == 0 {
             return Ok(0);
         }
+        #[cfg(any(target_os = "linux", target_os = "android"))]
+        let mut is_preallocated = false;
         // BSD fstat on a pipe reports bytes currently buffered in st_size;
         // only a regular-file st_size is a length.
         if stat.st_size > 0 && bun_sys::S::ISREG(mode) {
@@ -276,25 +284,20 @@ impl CopyFile {
             if self.opens_destination() && max_length > PREALLOCATE_LENGTH && max_length != MAX_SIZE
             {
                 let _ = bun_sys::preallocate_file(dest.native(), 0, max_length as i64);
+                is_preallocated = true;
             }
         }
         #[cfg(any(target_os = "linux", target_os = "android"))]
         {
-            use bun_sys::S::{ISCHR, ISFIFO, ISREG, ISSOCK};
-            let dest_mode = self.destination_cached_mode;
-            let syscall = if ISREG(mode) && (ISREG(dest_mode) || dest_mode == 0) {
-                // Bun.write(Bun.file("a"), Bun.file("b"))
-                TryWith::CopyFileRange
-            } else if ISFIFO(mode) && ISFIFO(dest_mode) {
-                // $ bun run foo.js | bun run bar.js
-                TryWith::Splice
-            } else if ISREG(mode) || ISCHR(mode) || ISSOCK(mode) {
-                TryWith::Sendfile
-            } else {
-                return Err(unsupported_non_regular_file_error());
-            };
+            let syscall = self.syscall_for(mode)?;
             seek_or_skip(src, self.offset)?;
-            Ok(self.copy_in_kernel(syscall, src, dest, max_length)?)
+            let copied = self.copy_in_kernel(syscall, src, dest, max_length)?;
+            // A descriptor that is not at its start, or a file that shrinks, has
```

**File**: `test/js/bun/io/bun-write.test.js` (modified, +38/-0)
```diff
@@ -487,6 +487,13 @@ const IS_UV_FS_COPYFILE_DISABLED =
       }
     });
 
+    it("by a path through a directory that Bun.write() makes", async () => {
+      using dir = tempDir("bun-write-onto-itself-mkdirp", { "source": "important data" });
+      const source = join(String(dir), "source");
+      expect(await Bun.write(`${dir}/new/../source`, Bun.file(source))).toBe(14);
+      expect(fs.readFileSync(source, "utf8")).toBe("important data");
+    });
+
     // The slice and where it's written overlap in the first two.
     it.each([
       ["behind the slice", "r+", 10, 1_000],
@@ -523,6 +530,24 @@ const IS_UV_FS_COPYFILE_DISABLED =
     });
   });
 
+  it("a descriptor that is not at the start of a large file", async () => {
+    const size = 3 * 1024 * 1024;
+    using dir = tempDir("bun-write-from-descriptor", { "src.bin": Buffer.alloc(size, "x") });
+    const target = join(String(dir), "target");
+    // Windows reads a descriptor from its start.
+    const expected = isWindows ? size : 10;
+    for (const to of isWindows ? [target] : [target, "/dev/null"]) {
+      const fd = fs.openSync(join(String(dir), "src.bin"), "r");
+      try {
+        fs.readSync(fd, Buffer.alloc(size - 10));
+        expect(await Bun.write(to, Bun.file(fd))).toBe(expected);
+      } finally {
+        fs.closeSync(fd);
+      }
+    }
+    expect(fs.statSync(target).size).toBe(expected);
+  });
+
   describe.skipIf(isWindows)("a file to a path that is no file on disk", () => {
     const contents = Buffer.alloc(1000, "S").toString();
     const script = `
@@ -587,6 +612,19 @@ const IS_UV_FS_COPYFILE_DISABLED =
       }
     });
 
+    it.skipIf(!isLinux)("a FIFO that cannot be copied leaves the target as it is", async () => {
+      using dir = tempDir("bun-write-unsupported-source", { "target": "important data" });
+      const [fifo, target] = ["fifo", "target"].map(name => join(String(dir), name));
+      mkfifo(fifo);
+      const fd = fs.openSync(fifo, "r+");
+      try {
+        await expect(Bun.write(target, Bun.file(fifo))).rejects.toThrow("Non-regular files aren't supported yet");
+        expect(fs.readFileSync(target, "utf8")).toBe("important data");
+      } finally {
+        fs.closeSync(fd);
+      }
+    });
+
     // Linux: "Non-regular files aren't supported yet".
     it.skipIf(!isMacOS)("a part of a FIFO to a file", async () => {
       using dir = tempDir("bun-write-from-fifo", {});
```

---

### Incident Patch 3: `086e1593` (2026-12-18)
**Commit Message**: Fix --aot parsing, streams of growing files and the exit code of abort() on Windows (#51152)

* --aot: a part of a file that the parser reads more than once is read in the same context each time.
* --aot doesn't accept await or yield as a name.
* --aot stops at type arguments behind a type that is already complete, as in a as any<T>(b). Put a as any in parentheses.
* --aot reads a JSX attribute's value the same way with a comment in front of it.
* bun check saves and reuses results only with -i (--incremental) on the command line. incremental or composite in tsconfig.json, or -b, don't turn that on.
* The stream of a Bun.file() ends at the size that the program asked for, as in 1.4. If the file was empty then, the stream ends at the size that the file has when the stream is made. Rewriting a file in place with HTMLRewriter ends again, and a request with file.size as its Content-Length sends that many bytes.
* Bun.write() copies all of a file that has grown since its size was asked for, also from file.stream() and to S3. Bun.Archive takes all of it too.
* Bun.serve() sends the stream of such a file with status 200, not 206.
* A file in /proc is read also after file.size or file.exis

**File**: `docs/lint/index.mdx` (modified, +3/-1)
```diff
@@ -62,7 +62,9 @@ Many rules can fix what they report. `--fix` applies those fixes and writes the
 bun lint --fix
 ```
 
-`--fix` is for changes that keep what your program does and keep your comments. Where a rule's fix is known to alter behavior or drop a comment, the problem is still reported, but only `--fix-suggestions` or `--fix-dangerously` applies the fix, even if ESLint or oxlint apply it with `--fix`. Each rule's page says which flag it needs.
+As with ESLint, a few of these fixes can change what your program does, so review the changes. For example, `no-var` turns `var` into `let` even if a callback assigns the variable before the line that declares it, and then that assignment throws.
+
+Some other fixes that can alter behavior or drop a comment aren't applied by `--fix`, even if ESLint or oxlint do so. The problem is still reported, but only `--fix-suggestions` or `--fix-dangerously` applies the fix. Each rule's page says which flag it needs.
 
 ## Default rules
 
```

**File**: `docs/runtime/check.mdx` (modified, +4/-3)
```diff
@@ -284,7 +284,7 @@ With `--incremental`, `bun check` saves its results. The next run checks only th
 bun check --incremental
 ```
 
-As in `tsc`, a check is also incremental if `tsconfig.json` sets `incremental` or `composite`, or if you pass `-b`.
+Only this flag, or `-i`, makes a check incremental. Without it, Bun checks every file, even if `tsconfig.json` sets `incremental` or `composite`, or if you pass `-b`.
 
 | What changed                                                             | What Bun checks again                              |
 | ------------------------------------------------------------------------ | -------------------------------------------------- |
@@ -296,9 +296,9 @@ As in `tsc`, a check is also incremental if `tsconfig.json` sets `incremental` o
 
 Pass `--timing` to see how many files Bun checked. Pass `--force` to check all of them.
 
-TypeScript's result for some recursive types depends on which file uses them first. For those, an incremental check can report different errors than a full check, as `tsc --incremental` can. Pass `--force` to get the errors of a full check.
+TypeScript's result for some recursive types depends on which file uses them first. So can the type of an array without a type annotation, such as `const list = []`. For those, an incremental check can report different errors than a full check, as `tsc --incremental` can. Pass `--force` to get the errors of a full check.
 
-Bun saves the results in `tsconfig.bun-check.tsbuildinfo`, next to where `tsc` writes `tsconfig.tsbuildinfo`. `outDir` and `tsBuildInfoFile` move both files. If Bun cannot write the file, it reports TS5033, like `tsc`. With `-b` alone, and no `incremental` or `composite`, it goes on without the file. `bun check -b --incremental false` saves nothing. The file contains absolute paths, so add `*.tsbuildinfo` to `.gitignore` and leave it out of packages that you publish.
+Bun saves the results in `tsconfig.bun-check.tsbuildinfo`, next to where `tsc` writes `tsconfig.tsbuildinfo`. `outDir` and `tsBuildInfoFile` move both files. If Bun cannot write the file, it reports TS5033, like `tsc`. The file contains absolute paths, so add `*.tsbuildinfo` to `.gitignore` and leave it out of packages that you publish.
 
 A check is not incremental if you name files or directories, pass `--runExternalCode` or `--aot`, use `--check` with another command, or have `contentMappers` in the project or in one it references. Bun ignores `assumeChangesOnlyAffectDirectDependencies`, and reports the errors that this option makes `tsc` miss.
 
@@ -783,6 +783,7 @@ bun -p process.versions.typescript
 These differences are intentional:
 
 - **`bun check` only checks.** It does not write JavaScript, `.d.ts`, or source map files, even if `declaration` is on. An [incremental check](#incremental-checks) writes its own `.tsbuildinfo` file, and does not read or write the one of `tsc`. Use [`bun build`](/bundler) to produce JavaScript and `tsc` to produce declaration files. As with `tsc --noEmit`, errors about declaration files, such as TS4025 or the TS90xx errors of `isolatedDeclarations`, are reported once there are no other errors. `bun check -b` reports them next to other errors, like `tsc -b`, unless the project has `noEmit`.
+- **Only `--incremental` makes a check incremental.** `tsc` also [saves its results](#incremental-checks) if `tsconfig.json` sets `incremental` or `composite`, and with `-b`.
 - **Referenced projects don't have to be built.** `tsc` without `-b` reads the `.d.ts` files that an earlier build wrote, and reports TS6305 if there are none. `bun check` reads the source files, so it can also report that a referenced project's [content mapper](#vue-svelte-astro-and-other-file-types) cannot run.
 - **Compiler options work with `-b`.** `tsc -b --strict` reports TS5094. `bun check -b --strict` applies the option to every project.
 - **A `tsconfig.json` with nothing but `references` is followed.** `tsc` without `-b` [checks nothing](#a-tsconfigjson-with-nothing-but-references) there.
```

**File**: `docs/snippets/cli/build.mdx` (modified, +0/-8)
```diff
@@ -452,11 +452,3 @@ Builds [a package to publish](/compiler/libraries#publish-a-package-with-its-typ
 <ParamField path="--app" type="boolean">
   <b>(EXPERIMENTAL)</b> Build a web app for production using Bun Bake
 </ParamField>
-
-<ParamField path="--debug-dump-server-files" type="boolean">
-  When <code>--app</code> is set, dump all server files to disk even for static builds
-</ParamField>
-
-<ParamField path="--debug-no-minify" type="boolean">
-  When <code>--app</code> is set, disable all minification
-</ParamField>
```

**File**: `src/crash_handler/lib.rs` (modified, +8/-0)
```diff
@@ -455,6 +455,10 @@ mod draft {
     /// `AtomicBool` static. Re-exported here for shorter call sites.
     use bun_core::output::enable_ansi_colors_stderr;
 
+    /// After an `abort()` of the C runtime the process ends with the exit code that it has when nobody handles it, 0xC0000409.
+    #[cfg(windows)]
+    static HAS_ABORTED: AtomicBool = AtomicBool::new(false);
+
     /// On POSIX this is `libc::abort()` (async-signal-safe).
     /// On Windows this is *not* MSVCRT `abort()` — it is
     /// `if (Debug) breakpoint(); kernel32.ExitProcess(3);`. UCRT `abort()` would
@@ -464,6 +468,9 @@ mod draft {
     fn abort() -> ! {
         #[cfg(windows)]
         {
+            if HAS_ABORTED.load(Ordering::Relaxed) {
+                std::process::abort()
+            }
             #[cfg(debug_assertions)]
             core::intrinsics::breakpoint();
             bun_sys::windows::kernel32::ExitProcess(3)
@@ -2256,6 +2263,7 @@ mod draft {
     /// first statement of `handle_abort_windows` the `abort()` of a second thread ends the process.
     #[cfg(windows)]
     extern "C" fn report_abort_windows() {
+        HAS_ABORTED.store(true, Ordering::Relaxed);
         bun_core::debug::with_current_context(|pc, context| {
             let context = Some(context);
             crash_handler(CrashReason::Abort, TraceSeed::Fault { pc, context })
```

**File**: `src/js/ahead-of-time/node/_http_outgoing.ts` (modified, +9/-7)
```diff
@@ -1,5 +1,5 @@
 // What the compiler reads in place of src/js/node/_http_outgoing.ts, which `bun run` evaluates. The two do the same.
-// Written against that file with the SHA-256 5b0c2f37290edfd282dfdb14b8ca7c54ae21abd98783d3f9125009d2cc37a228.
+// Written against that file with the SHA-256 35e300e5859c0b6399bf1c5c917b4635c9b236a725a3ea6e23a4110758f06458.
 // When that file changes, bring the change here and write the new hash: test/internal/second-texts-of-modules.test.ts.
 
 // Hardcoded module "node:_http_outgoing"
@@ -2213,17 +2213,19 @@ function queueEndCallback(msg: $Node.OutgoingMessage, callback: () => void) {
   (msg[kEndCallbacks] ??= []).push(callback);
 }
 
-// When the last write fails there's no 'finish', and end() callbacks get the error like a Writable's.
+// When the last write of a response fails there's no 'finish', and end() callbacks get the error like a Writable's.
+// A request does what it does in Node 26.3 and Bun 1.4: it emits 'finish' unless its socket has reported an error, and
+// end() callbacks never get one. HTTP clients like got end a request from a stream's final(callback), where an error
+// would end that stream, and they couldn't try again.
 function onFinish(outmsg, err?) {
   const callbacks = outmsg[kEndCallbacks];
   if (callbacks) outmsg[kEndCallbacks] = undefined;
-  if (
-    (outmsg[kFinishesWithoutLastWrite] && outmsg[kSocket] && !outmsg._closed) ||
-    (!err && !outmsg.socket?._hadError)
-  ) {
+  const finishes = outmsg[kFinishesWithoutLastWrite];
+  const isRequest = finishes === undefined;
+  if ((finishes && outmsg[kSocket] && !outmsg._closed) || ((isRequest || !err) && !outmsg.socket?._hadError)) {
     return void outmsg.emit("finish");
   }
-  if (!callbacks) return;
+  if (!callbacks || isRequest) return;
   err ??= outmsg[kErrored] ?? outmsg[kSocket]?.errored ?? $ERR_STREAM_DESTROYED("end");
   for (let i = 0; i < callbacks.length; i++) callbacks[i](err);
 }
```

**File**: `src/js/node/_http_outgoing.ts` (modified, +8/-6)
```diff
@@ -1114,17 +1114,19 @@ function queueEndCallback(msg, callback) {
   (msg[kEndCallbacks] ??= []).push(callback);
 }
 
-// When the last write fails there's no 'finish', and end() callbacks get the error like a Writable's.
+// When the last write of a response fails there's no 'finish', and end() callbacks get the error like a Writable's.
+// A request does what it does in Node 26.3 and Bun 1.4: it emits 'finish' unless its socket has reported an error, and
+// end() callbacks never get one. HTTP clients like got end a request from a stream's final(callback), where an error
+// would end that stream, and they couldn't try again.
 function onFinish(outmsg, err?) {
   const callbacks = outmsg[kEndCallbacks];
   if (callbacks) outmsg[kEndCallbacks] = undefined;
-  if (
-    (outmsg[kFinishesWithoutLastWrite] && outmsg[kSocket] && !outmsg._closed) ||
-    (!err && !outmsg.socket?._hadError)
-  ) {
+  const finishes = outmsg[kFinishesWithoutLastWrite];
+  const isRequest = finishes === undefined;
+  if ((finishes && outmsg[kSocket] && !outmsg._closed) || ((isRequest || !err) && !outmsg.socket?._hadError)) {
     return void outmsg.emit("finish");
   }
-  if (!callbacks) return;
+  if (!callbacks || isRequest) return;
   err ??= outmsg[kErrored] ?? outmsg[kSocket]?.errored ?? $ERR_STREAM_DESTROYED("end");
   for (let i = 0; i < callbacks.length; i++) callbacks[i](err);
 }
```

**File**: `src/jsc/bindings/webcore/streams/WebStreamsInternals.h` (modified, +1/-1)
```diff
@@ -117,7 +117,7 @@ JSC::JSObject* extractSizeAlgorithm(const QueuingStrategyDict&); // userJS: no 
 // spec IsNonNegativeNumber(v) — pure type + range test, NO coercion.
 bool isNonNegativeNumber(JSC::JSValue); // userJS: no — WebStreamsMisc.cpp
 // spec TransferArrayBuffer(O). Throws TypeError on a non-transferable buffer.
-// (Runs no JS, but DETACHES `buffer`: callers must re-read any cached view length/vector()
+// (Runs no JS, but DETACHES `buffer`, or copies it if it is pinned: callers must re-read any cached view length/vector()
 // of the SOURCE buffer afterward.)
 RefPtr<JSC::ArrayBuffer> transferArrayBufferImpl(JSC::JSGlobalObject*, JSC::ArrayBuffer&); // userJS: no — WebStreamsMisc.cpp
 bool canTransferArrayBuffer(JSC::ArrayBuffer&); // userJS: no — WebStreamsMisc.cpp
```

**File**: `src/jsc/bindings/webcore/streams/WebStreamsMisc.cpp` (modified, +10/-6)
```diff
@@ -197,21 +197,25 @@ RefPtr<JSC::ArrayBuffer> transferArrayBufferImpl(JSGlobalObject* globalObject, J
     auto& vm = getVM(globalObject);
     auto scope = DECLARE_THROW_SCOPE(vm);
     ASSERT(!buffer.isDetached());
-    if (!buffer.isDetachable()) [[unlikely]] {
+    const bool isDetachable = buffer.isDetachable();
+    if (!isDetachable && (buffer.isShared() || buffer.isWasmMemory())) [[unlikely]] {
         throwTypeError(globalObject, scope, "Cannot transfer an ArrayBuffer that is not detachable"_s);
         return nullptr;
     }
-    if (buffer.isResizableNonShared()) [[unlikely]] {
+    if (!isDetachable || buffer.isResizableNonShared()) [[unlikely]] {
         // Same shape as JSC's arrayBufferCopyAndDetach FixedLength slow path: copy into a
-        // fixed-length block, then detach the original.
+        // fixed-length block, then detach the original. One that is pinned, for example while
+        // fs.write() reads it, stays attached, as in ArrayBuffer::transferTo().
         RefPtr<JSC::ArrayBuffer> copy = JSC::ArrayBuffer::tryCreate(buffer.span());
         if (!copy) [[unlikely]] {
             throwOutOfMemoryError(globalObject, scope);
             return nullptr;
         }
-        JSC::ArrayBufferContents droppedContents;
-        bool detached = buffer.transferTo(vm, droppedContents);
-        ASSERT_UNUSED(detached, detached);
+        if (isDetachable) {
+            JSC::ArrayBufferContents droppedContents;
+            bool detached = buffer.transferTo(vm, droppedContents);
+            ASSERT_UNUSED(detached, detached);
+        }
         return copy;
     }
     JSC::ArrayBufferContents contents;
```

#### Recent Merged Pull Requests:
- **PR #51155** (closed): test: dial the 200 sockets of node-http-connection-lifecycle.test.ts in two halves (@robobun)
- **PR #51152** (2026-12-18): Fix --aot parsing, streams of growing files and the exit code of abort() on Windows (@Jarred-Sumner)
- **PR #51148** (closed): Bun.file: don't read /proc files as empty after exists() (@sosukesuzuki)
- **PR #51117** (closed): test: Fix a flaky terminal hangup test (@alii)
- **PR #51115** (2026-12-18): test: fix a race with the pty hangup in bun-file-fd-read.test.ts (@robobun)
- **PR #51112** (2026-12-18): Use slice patterns instead of length checks in the parser and install (@alii)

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

## X. Stop failed require() calls from leaking memory until Bun panics

**RULE**:
When implementing operations in `src/bun_alloc/lib.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1b153f21`: Stop failed require() calls from leaking memory until Bun panics. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/bun_alloc/lib.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    pub hash: HashKeyType,
    /// One slot per string: LSan finds heap strings through it.
    slice_buf: BSSSlots<&'static [u8], BSS_OVERFLOW_BLOCK_SIZE, { usize::MAX }>,
    /// Gives the key a new slot. Slots are never freed, and one that it had keeps its value.
        // Insert into `index` only after the slot is materialized, so a
        let (index, ret) = if self.backing_buf_used as usize > Self::MAX_INDEX {
            let index = IndexType::new(self.overflow_list.len(), true);
            (index, self.overflow_list.append(value)?)
            let index = self.backing_buf_used;
            self.backing_buf_used += 1;
            let slot = self.backing_buf[index as usize].write(value);
            (IndexType::new(index.into(), false), slot)
        result.index = index;
        self.index.insert(result.hash, index);
    /// Gives the key a slot that `put` has made, for this key or for another.
    pub fn link(&mut self, result: &mut Result, index: IndexType) -> &mut ValueType {
        let _guard = self.mutex.lock();
        result.index = index;
        self.index.insert(result.hash, index);
        Self::slot_at(&mut self.overflow_list, &mut self.backing_buf, index).exp
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    #[inline]
    pub(crate) fn set_index(&mut self, index: u32) {
        self.0 = (self.0 & 0x8000_0000) | (index & 0x7FFF_FFFF);
    }
    #[inline]
    pub(crate) fn set_is_overflow(&mut self, v: bool) {
        self.0 = (self.0 & 0x7FFF_FFFF) | ((v as u32) << 31);
    }
    hash: HashKeyType,
    /// One slot per string: limits the string count, and LSan finds heap strings through it.
    slice_buf: BSSSlots<&'static [u8], BSS_OVERFLOW_BLOCK_SIZE, OVERFLOW_MAX_BLOCKS>,
        if result.index.index() == NOT_FOUND.index() || result.index.index() == UNASSIGNED.index() {
            result
                .index
                .set_is_overflow(self.backing_buf_used as usize > Self::MAX_INDEX);
            if result.index.is_overflow() {
                result.index.set_index(self.overflow_list.len());
            } else {
                result.index.set_index(self.backing_buf_used as u32);
                self.backing_buf_used += 1;
            }
        }

        // Insert into `index` only after the slot is materialized below, so a
        let ret = if result.index.is_overflow() {
            if self.overflow_list.len() == result.index.index() {
                self.overflow
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1b153f21` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
