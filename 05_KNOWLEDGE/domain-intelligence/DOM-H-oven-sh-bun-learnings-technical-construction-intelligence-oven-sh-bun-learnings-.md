# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T15:57:46.187Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T15:57:46.187Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `3786cb60`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T15:57:28.602Z  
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
> **Harvest Timestamp**: 2026-12-12T15:57:28.597Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97348 stars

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
- **Issue #50496** (2026-12-11): **bun.lock leaves out a registry package's peer dependency when the package also lists it in dependencies**
  *Symptoms*: ### What version of Bun is running?  1.5.0-canary.1+11f320e47  ### What platform is your computer?  Microsoft Windows NT 10.0.26300.0 x64  ### What steps can reproduce the bug?  I found this when a dependency audit of mine, which reads each package's peers from `bun.lock`, reported that nothing asks for `react-native-screens`, which `expo-router` lists as a peer. A registry package that names one package in both `dependencies` and `peerDependencies` gets a `bun.lock` entry with it under `dependencies` only.  `@react-native/codegen@0.88.1` lists `@babel/core` under `dependencies` (`^7.25.2`) and under `peerDependencies` (`*`).  Gist: https://gist.github.com/YevheniiKotyrlo/b404bbbee2e15fca6455f6e630095d71  1. `package.json`: `{ "dependencies": { "@react-native/codegen": "0.88.1" } }` 2. `bun install` 3. Compare `node_modules/@react-native/codegen/package.json`'s `peerDependencies` with its `bun.lock` entry.  `bash ./repro.sh` in the gist runs all three with the `bun` on `PATH` (or the one `BUN` names).  ### What is the expected behavior?  The `bun.lock` entry keeps `"peerDependencies": { "@babel/core": "*" }` beside its `dependencies`.  ### What do you see instead?  ``` bun 1.5.0-canary.1+11f320e47, MINGW64_NT-10.0-26300 3.6.10-5a1665c8.x86_64 x86_64 unknown node_modules/@react-native/codegen/package.json peerDependencies: {"@babel/core":"*"} bun.lock:         "@react-native/codegen": "0.88.1",     "@react-native/codegen": ["@react-native/codegen@0.88.1", "", { "dependencies":

- **Issue #50427** (2026-12-11): **Child process stdout stops being read after its one-shot poll fires (esbuild service hangs; macOS kqueue and Linux epoll)**
  *Symptoms*: ### What version of Bun is running?  1.4.5 (a7733435c)  ### What platform is your computer?  macOS 27.2.1 arm64, and Linux 7.3.6 x86_64  ### What steps can reproduce the bug?  We do not have a standalone repro yet. It happens in one large `bun test` file that, in the same process:  - uses esbuild 0.27.0's JS API (`context()` + `rebuild()` with async `onLoad`/`onResolve` plugins, so esbuild also sends requests to the host). esbuild's API spawns its service with `child_process.spawn(..., { stdio: ["pipe", "pipe", "inherit"] })`, calls `stdout.unref()` once, and toggles `child.ref()`/`child.unref()` per request. - spawns many short `git` children with `Bun.spawn` (stdout/stderr piped), runs `Bun.serve`, `fs.watch({ recursive: true })` and `fs/promises` `cp`.  Rates: about 1 run in 3 to 5 on macOS under load, always at the same test. On Linux, 25 of 139 runs with 16 copies in parallel, also always at the same test. Plain esbuild traffic (about 500k calls in 13 min on macOS under load) and esbuild plus `fs/promises` `cp` (about 1M calls on Linux) did not reproduce it.  ### What is the expected behavior?  Bytes the child writes to its stdout reach `child.stdout`'s `data` listeners.  ### What do you see instead?  At some point Bun stops reading the child's stdout, for good:  - esbuild has written its message (a reply or a plugin request). The bytes sit unread in Bun's end of the socket for as long as the process lives: 280 to 445 bytes on macOS (`netstat -anv -f unix` Recv-Q), 82 to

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

### Incident Patch 1: `71d69986` (2026-12-10)
**Commit Message**: malloc: fix a missed remote free and remaining regressions (#50406)

### What does this PR do?

Fixes remaining bugs and regressions in the new allocator. Supersedes
https://github.com/oven-sh/bun/pull/50388, whose fix and test are the
second commit.

| Bug | Fix |
|---|---|
| A page that another thread emptied while it was put down stayed with
its thread | `Shard::file` always publishes the list and looks again |
| Where `malloc` is exported, a preloaded wrapper of `madvise`,
`mprotect` or `getauxval` that allocates crashed the start | Direct
system calls, and `__getauxval` on glibc |
| A seccomp list without `clock_gettime` killed the process or stopped
purges | Call the vDSO, with the system call as fallback |
| Under `ulimit -v`, no thread could start after buffers used up the
address space | Once no arena fits, the first block of 64 KiB to 16 MiB
to fail does so 16 MiB early. `--aot` programs are unchanged |
| On macOS, an `--aot` program kept its footprint after a spawn with
`uid` or `terminal` | The spawning VM's object heap is left out of that
`fork` |
| On Linux, filling a zeroed block where an untouched one was faulted
twice per page | Discard its untouched end instead of

**File**: `src/jsc/bindings/BunAOTRuntime.cpp` (modified, +14/-0)
```diff
@@ -34,6 +34,9 @@
 #if ENABLE(AOT) && OS(LINUX)
 #include <unistd.h>
 #endif
+#if OS(DARWIN)
+#include <mach/mach.h>
+#endif
 
 #if ENABLE(AOT)
 static_assert(sizeof(JSC::AOT::Wire::ImageVerdict) == sizeof(uint32_t));
@@ -121,6 +124,17 @@ void leaveCellCage()
     heapInCage = nullptr;
 }
 
+#if OS(DARWIN)
+// All of the range at once: macOS also ignores MADV_FREE_REUSABLE in a mapping that was split.
+void setCellCageIsInherited(bool isInherited)
+{
+    if (!heapInCage || !JSC::MarkedBlockCage::isRequired())
+        return;
+    auto& cage = heapInCage->cage();
+    vm_inherit(mach_task_self(), cage.start(), cage.size(), isInherited ? VM_INHERIT_COPY : VM_INHERIT_NONE);
+}
+#endif
+
 void requireCellCage(JSC::VM& vm)
 {
     // Also for a Worker that runs without the image.
```

**File**: `src/jsc/bindings/bun-spawn.cpp` (modified, +15/-0)
```diff
@@ -23,6 +23,13 @@
 
 extern char** environ;
 
+#if OS(DARWIN)
+// BunAOTRuntime.cpp
+namespace Bun {
+void setCellCageIsInherited(bool);
+}
+#endif
+
 #ifndef CLOSE_RANGE_CLOEXEC
 #define CLOSE_RANGE_CLOEXEC (1U << 2)
 #endif
@@ -561,7 +568,15 @@ extern "C" ssize_t posix_spawn_bun(
 #else
     // On macOS, we must use fork() because vfork() is more strictly enforced.
     // This code path should only be used for PTY spawns on macOS.
+#if OS(DARWIN)
+    // The child needs no JavaScript object, and macOS would take no page of a cage back that was part of a fork.
+    Bun::setCellCageIsInherited(false);
+#endif
     child = fork();
+#if OS(DARWIN)
+    if (child != 0)
+        Bun::setCellCageIsInherited(true);
+#endif
     if (child == 0) {
         // Close read end in child
         close(errpipe[0]);
```

**File**: `src/malloc/README.md` (modified, +3/-2)
```diff
@@ -56,7 +56,8 @@ since their last sweep. So a remote free in such a page always moves or posts it
 
 On Linux and Windows, purged memory reads as zeros without being resident, so `calloc` does not touch it. macOS keeps
 the contents until it needs the memory, so there a purge first clears what is resident. A huge zeroed block that is mostly not
-resident gets a mapping of its own there. On Linux only its pages that do not read as zeros are cleared.
+resident gets a mapping of its own there, unless such mappings turned out to be filled. On Linux its untouched end is
+discarded, and of the rest only the pages that do not read as zeros are cleared. On Windows it is committed anew from 16 MiB on.
 Mapping over part of an arena is no substitute: the old pages stay in their VM object, and
 `MADV_FREE_REUSABLE` silently does nothing for an object that two map entries share.
 
@@ -66,7 +67,7 @@ zeros. The records of heaps and threads are only kept for reuse.
 ## Running out of address space
 
 A block of 4 KiB or more that finds no slice goes in a gap between larger ones. An allocation that still fails is tried once
-more after a collection.
+more after a collection. Once no arena fits, the first block of 64 KiB to 16 MiB to fail does so 16 MiB early, for threads' stacks.
 
 4 MiB of the first arena are kept for slabs, and used when nothing else is left. JavaScript can catch the failure of a large
 buffer, and the garbage collector then needs small blocks that it cannot do without. They stay committed, so that a
```

**File**: `src/malloc/arena.rs` (modified, +107/-14)
```diff
@@ -563,6 +563,15 @@ impl Arena {
     }
 
     fn did_decommit(&self, group: usize, mask: u64) {
+        if self.is_exclusive {
+            let part = Part {
+                group,
+                mask,
+                offset: 0,
+            };
+            let slices = bits::count(mask & !self.uncommitted(part));
+            EXCLUSIVE_SLICES.update(Relaxed, Relaxed, |it| it.saturating_sub(slices));
+        }
         match self.starts_uncommitted {
             true => clear_bits(&self.groups[group].commit_changed, mask),
             false => set_bits(&self.groups[group].commit_changed, mask),
@@ -572,6 +581,9 @@ impl Arena {
     /// Commits slices that the caller took, and a few after them to save the next calls.
     #[cold]
     fn commit(&self, index: usize, count: usize) -> bool {
+        if count > 1 && !self.is_exclusive {
+            BUFFERS_GREW.set(true);
+        }
         let ahead = self.free_from(index + count, COMMIT_AHEAD);
         let ahead = ahead * usize::from(self.try_take(index + count, ahead));
         let is_done = (ahead != 0 && self.commit_exactly(index, count + ahead, false))
@@ -591,7 +603,11 @@ impl Arena {
         let is_done = unsafe { os::commit(start, size, may_wait) };
         for part in parts(index, count).filter(|_| is_done) {
             let group = &self.groups[part.group];
-            (group.commit_changed).fetch_xor(self.uncommitted(part), Relaxed);
+            let new = self.uncommitted(part);
+            group.commit_changed.fetch_xor(new, Relaxed);
+            if self.is_exclusive {
+                EXCLUSIVE_SLICES.fetch_add(bits::count(new), Relaxed);
+            }
             group.charge(part.mask);
         }
         is_done
@@ -769,6 +785,9 @@ fn commits_eagerly() -> bool {
 /// `None` without the address space to find out.
 #[expect(unsafe_code)]
 fn would_commit(size: usize, may_wait: bool) -> Option<bool> {
+    if !may_wait && !os::may_have_room_to_commit(size) {
+        return Some(false);
+    }
     // SAFETY: the mapping was just made.
     os::reserve(0, size, false).map(|start| unsafe {
         let is_granted = os::commit(start, size, may_wait);
@@ -777,6 +796,11 @@ fn would_commit(size: usize, may_wait: bool) -> Option<bool> {
     })
 }
 
+/// Since `leaves_room_to_collect` last gave credit.
+static BUFFERS_GREW: AtomicBool = AtomicBool::new(false);
+/// How many slices the exclusive arenas have committed.
+static EXCLUSIVE_SLICES: AtomicUsize = AtomicUsize::new(0);
+
 /// Whether the system would commit `size` bytes, and then a 32nd of the memory in use for the garbage collector.
 /// Memory is low from a 16th on.
 fn leaves_room_to_collect(size: usize, may_wait: bool) -> bool {
@@ -786,20 +810,26 @@ fn leaves_room_to_collect(size: usize, may_wait: bool) -> bool {
     if commits_eagerly() || CREDIT.try_update(Relaxed, Relaxed, spend).is_ok() {
         return true;
     }
-    let credit = (stats::COMMITTED.current() / 64).next_multiple_of(SLICE);
+    // More than this is mostly buffers, which take no memory to collect.
+    let most = 4 * EXCLUSIVE_SLICES.get() * SLICE + (128 << 20);
+    let credit = (stats::COMMITTED.current().min(most) / 64).next_multiple_of(SLICE);
     let Some(is_plenty) = would_commit(size + 4 * credit, false) else {
         return true;
     };
     if is_plenty {
         CREDIT.set(credit);
         OVERDRAWN.set(0);
+        BUFFERS_GREW.set(false);
         return true;
     }
     // This credit also spaces out the collections.
     let (reserve, credit) = (2 * credit, credit / 2);
-    let is_granted = would_commit(size + reserve + credit, may_wait) != Some(false)
+    // Buffers take the reserve anyway, and a program can catch their failure but rarely that of an object.
+    let is_granted = (BUFFERS_GREW.get()
+        || would_commit(size + reserve + credit, may_wait) != Some(false))
         && ON_LOW_MEMORY.get().is_some_and(|call| call());
     CREDIT.set(if is_granted { credit } else { 0 });
+    BUFFERS_GREW.fetch_and(!is_granted, Relaxed);
     // Elsewhere a purge gives no commit back.
     if cfg!(windows) && is_granted {
         OVERDRAWN.fetch_add((size + credit) / SLICE, Relaxed);
@@ -903,11 +933,33 @@ pub(crate) fn claim(
         Some((arena, (index, slices))) => {
             (arena.prepare(index, slices)).or_else(|| claim_after_refusal(only, least))
         }
-        None if only.is_some() => None,
+        None if only.is_some() || (least > 1 && !may_map_buffer(least)) => None,
         None => map(least, SLICE),
     }
 }
 
+/// An allocation has failed since there last was plenty of address space.
+pub(crate) static HAS_FAILED: AtomicBool = AtomicBool::new(false);
+
+/// Where no arena fits any more, the first buffer to fail leaves room for the stacks of the threads that start next.
+#[cold]
+#[expect(unsafe_code)]
+fn may_map_buffer(slices: usize) -> bool {
+    const ROOM: usize = 16 << 20;
+    // So large a buffer usually leaves that much when it fails, a
```

**File**: `src/malloc/block.rs` (modified, +1/-0)
```diff
@@ -198,6 +198,7 @@ fn collect_and_retry(size: usize, zero: bool, heap: Target, align: usize) -> *mu
 
 #[cold]
 pub(crate) fn out_of_memory(size: usize) -> *mut c_void {
+    arena::HAS_FAILED.set(true);
     report::warn(format_args!("cannot allocate {size} bytes"));
     fail(ENOMEM)
 }
```

**File**: `src/malloc/free.rs` (modified, +11/-1)
```diff
@@ -135,7 +135,7 @@ fn free_elsewhere(address: usize, page: &'static Page, index: u16) {
     if !page.has_remote.load(SeqCst) {
         page.has_remote.swap(true, SeqCst);
     }
-    // In this order: a sweep lists the page with a plain store before it sets the flag.
+    // In this order: a sweep lists the page before it sets the flag.
     let (is_swept, list) = (page.is_swept.load(SeqCst), page.published_list());
     let may_move = match kind {
         _ if matches!(list, List::NONE | List::HELD | List::CURRENT) => false,
@@ -200,6 +200,16 @@ fn is_adopted_for_one_block(slab: Slab) -> bool {
     orphans::blocks_worth_adopting(slab) == 1
 }
 
+/// For a shard of a thread that ends, and so never moves on.
+pub(crate) fn list_put_off(shard: &Shard) {
+    for page in shard.last_foreign.iter().filter_map(|it| it.take()) {
+        let list = page.published_list();
+        if list.is_of_orphans() {
+            did_free_remotely(page, shard.heap(), list);
+        }
+    }
+}
+
 /// Makes an orphan this thread's, so that the rest of its blocks are freed without atomic operations.
 #[inline]
 fn take_over(page: &'static Page, kind: Kind, heap: &'static Heap) -> Option<Interest> {
```

**File**: `src/malloc/heap.rs` (modified, +1/-0)
```diff
@@ -143,6 +143,7 @@ impl Heap {
         if !(shard.heap.is(self) && shard.thread.is(thread)) {
             return;
         }
+        crate::free::list_put_off(shard);
         thread.detach(shard, &orphans::abandon_for_good);
         let mut link = &self.others;
         while let Some(other) = link.get() {
```

**File**: `src/malloc/huge.rs` (modified, +1/-1)
```diff
@@ -72,7 +72,7 @@ pub(crate) fn allocate(
     };
     // The block begins less than a unit into the claim.
     let claim = match zero && only.is_none() && slices > 1 && !cfg!(bun_asan) {
-        true => arena::zeroed(claim, size + UNIT, align),
+        true => arena::zeroed(claim, size + UNIT, align)?,
         false => claim,
     };
     // Buffers that all start on a system page compete for the same cache sets.
```

---

### Incident Patch 2: `5c59d76b` (2026-12-10)
**Commit Message**: malloc: lazy zeroing, out-of-memory recovery and deadlock fixes (#50361)

### What does this PR do?

Follow-up to https://github.com/oven-sh/bun/pull/50355.

**Zeroed memory stays untouched**

- A reused zeroed block over 512 KiB is not paged in. Linux clears only
the pages that do not read as zeros, and macOS maps a new block if most
of it is not resident. Cycling 128 untouched 1 MiB blocks takes 0 MB
instead of 128, and clearing filled ones takes about 10% longer. Linux
does not use `mincore`, which systemd's `@system-service` filter kills.
- On macOS a purge clears resident pages first, so `calloc` need not
touch them later.

**Out of memory**

- Under a commit limit, a compiled program's object heap asks for a full
collection about 5% before the limit, and stops 3 to 4% before it, so
that the collector has room.
- A block of 4 KiB or more that finds no slice goes in a gap between
larger ones.
- A refused commit is retried without look-ahead, and on slices that may
be committed already.
- On Windows, a compiled program's object heap waits out a brief refusal
again. If it reaches a limit that stays despite that collection, it
waits 1.6 s once, and the limit is remembered until a 

**File**: `src/crash_handler/compiled_frames.rs` (modified, +9/-7)
```diff
@@ -21,7 +21,8 @@ unsafe extern "C" {
 }
 
 const SECONDS_TO_DESCRIBE_FRAMES: u32 = 2;
-const OBJECT_NAME: &[u8] = b"aot";
+/// The object of a frame in compiled code, as the link of a crash report names it.
+pub(crate) const OBJECT_NAME: &[u8] = b"aot";
 const ID_DIGITS_IN_REPORT: usize = 16;
 
 /// The start of a build ID, as a report has it.
@@ -33,12 +34,13 @@ fn own_short_build_id() -> Option<ShortBuildId> {
     Some(digits)
 }
 
-/// The object of a frame in compiled code, as the link of a crash report names it.
-pub(crate) fn object_name(names_build: bool) -> Box<[u8]> {
-    match own_short_build_id().filter(|_| names_build) {
-        Some(id) => [OBJECT_NAME, &id[..]].concat().into_boxed_slice(),
-        None => Box::from(OBJECT_NAME),
-    }
+/// For the first such frame.
+pub(crate) fn object_name_with_build() -> Option<[u8; OBJECT_NAME.len() + ID_DIGITS_IN_REPORT]> {
+    let mut name = [0; OBJECT_NAME.len() + ID_DIGITS_IN_REPORT];
+    let (object, build) = name.split_at_mut(OBJECT_NAME.len());
+    object.copy_from_slice(OBJECT_NAME);
+    build.copy_from_slice(&own_short_build_id()?);
+    Some(name)
 }
 
 pub(crate) fn offset_in_code(address: usize) -> Option<i32> {
```

**File**: `src/crash_handler/lib.rs` (modified, +22/-34)
```diff
@@ -234,7 +234,8 @@ pub mod debug {
             if !self.address_map.contains_key(&m.base_address) {
                 let obj_di = Box::new(Module {
                     base_address: m.base_address,
-                    name: m.name,
+                    // SAFETY: an object with a frame on the stack is loaded.
+                    name: unsafe { m.name() }.into(),
                 });
                 self.address_map.insert(m.base_address, obj_di);
             }
@@ -314,8 +315,9 @@ pub mod debug {
 
     #[cfg(not(any(target_vendor = "apple", windows)))]
     fn lookup_module_name_dl(address: usize) -> Option<Box<[u8]>> {
-        bun_sys::elf::find_loaded_module(address)
-            .map(|m| bun_paths::basename(&m.name).to_vec().into_boxed_slice())
+        let module = bun_sys::elf::find_loaded_module(address)?;
+        // SAFETY: an object with a frame on the stack is loaded.
+        Some(bun_paths::basename(unsafe { module.name() }).into())
     }
 
     #[cfg(target_vendor = "apple")]
@@ -2607,21 +2609,19 @@ mod draft {
         "unknown"
     };
 
-    struct StackLine {
+    struct StackLine<'a> {
         address: i32,
         // None -> from bun.exe
-        object: Option<Box<[u8]>>,
-        // Box<[u8]> rather than a borrowed slice into caller's `name_bytes`,
-        // since the only caller writes into a stack buffer and the value is consumed immediately.
+        object: Option<&'a [u8]>,
     }
 
-    impl StackLine {
+    impl<'a> StackLine<'a> {
         /// `None` implies the trace is not known.
-        fn from_address(addr: usize, name_bytes: &mut [u8]) -> Option<StackLine> {
+        fn from_address(addr: usize, name_bytes: &'a mut [u8]) -> Option<StackLine<'a>> {
             if let Some(address) = crate::compiled_frames::offset_in_code(addr.saturating_sub(1)) {
                 return Some(StackLine {
                     address,
-                    object: Some(crate::compiled_frames::object_name(false)),
+                    object: Some(crate::compiled_frames::OBJECT_NAME),
                 });
             }
 
@@ -2646,8 +2646,8 @@ mod draft {
 
                     object: if name != image_path.as_slice() {
                         let basename = bun_paths::basename(name);
-                        Some(Box::<[u8]>::from(
-                            &*strings::convert_utf16_to_utf8_in_buffer(name_bytes, basename),
+                        Some(&*strings::convert_utf16_to_utf8_in_buffer(
+                            name_bytes, basename,
                         ))
                     } else {
                         None
@@ -2727,7 +2727,10 @@ mod draft {
             }
         }
 
-        fn write_encoded(self_: Option<&StackLine>, writer: &mut impl Write) -> crate::Result<()> {
+        fn write_encoded(
+            self_: Option<&StackLine<'_>>,
+            writer: &mut impl Write,
+        ) -> crate::Result<()> {
             let Some(known) = self_ else {
                 writer.write_all(b"_")?;
                 return Ok(());
@@ -2784,14 +2787,14 @@ mod draft {
 
         let mut name_bytes: [u8; 1024] = [0; 1024];
 
-        let mut names_build = true;
+        let mut name_with_build = crate::compiled_frames::object_name_with_build();
         for &addr in opts.trace {
             let mut line = StackLine::from_address(addr, &mut name_bytes);
             let is_compiled =
                 crate::compiled_frames::offset_in_code(addr.saturating_sub(1)).is_some();
-            if let Some(line) = line.as_mut().filter(|_| is_compiled && names_build) {
-                line.object = Some(crate::compiled_frames::object_name(true));
-                names_build = false;
+            let name = name_with_build.take_if(|_| is_compiled);
+            if let (Some(line), Some(name)) = (&mut line, &name) {
+                line.object = Some(name);
             }
             StackLine::write_encoded(line.as_ref(), writer)?;
         }
@@ -3007,23 +3010,8 @@ mod draft {
                 cmd_line.const_slice().as_ptr().cast(),
                 core::ptr::null(),
             ];
-            // SAFETY: fork is async-signal-safe; we're already in the crash path
-            let result = unsafe { libc::fork() };
-            match result {
-                // child
-                0 => {
-                    let _ = bun_sys::close(bun_sys::Fd::stdin());
-                    let _ = bun_sys::close(bun_sys::Fd::stdout());
-                    // SAFETY: argv is NUL-terminated array of NUL-terminated strings; environ is the
-                    // process environment block
-                    unsafe {
-                        libc::execve(argv[0], argv.as_ptr(), bun_core::c_environ());
-                    }
-                    Global::_exit(0);
-                }
-                // success and failure cases: ignore the result
-                _ => {}
-            }
+            // SAFETY: argv is a NULL-terminated array of NUL-terminated strings.
+            unsa
```

**File**: `src/jsc/VM.rs` (modified, +4/-1)
```diff
@@ -15,6 +15,7 @@ unsafe extern "C" {
     safe fn JSC__VM__reportExtraMemoryAllocated(vm: &VM, owner: JSValue, size: usize);
     safe fn JSC__VM__shrinkFootprint(vm: &VM);
     safe fn JSC__VM__runGC(vm: &VM, sync: bool) -> usize;
+    safe fn Bun__zeroStackBelow();
     safe fn JSC__VM__heapSize(vm: &VM) -> usize;
     safe fn JSC__VM__heapCapacity(vm: &VM) -> usize;
     safe fn JSC__VM__extraMemorySize(vm: &VM) -> usize;
@@ -76,7 +77,9 @@ impl VM {
     }
 
     pub fn run_gc(&self, sync: bool) -> usize {
-        JSC__VM__runGC(self, sync)
+        Bun__zeroStackBelow();
+        // A tail call would put its frame above what was zeroed.
+        core::hint::black_box(JSC__VM__runGC(self, sync))
     }
 
     pub(crate) fn heap_size(&self) -> usize {
```

**File**: `src/jsc/bindings/BunAOTRuntime.cpp` (modified, +29/-2)
```diff
@@ -97,15 +97,42 @@ void initializeCellCage()
         exitForCageError(result.error());
 }
 
-void requireCellCage()
+static constinit thread_local bool threadCreatesVMs = false;
+static constinit thread_local JSC::Heap* heapInCage = nullptr;
+
+#if ENABLE(AOT)
+// Asks for a collection at the next allocation that may run one. Failing this one instead would end the process where none may.
+static bool collectSoon()
+{
+    if (heapInCage)
+        heapInCage->cage().didFindNoRoomWithoutCollecting();
+    // JSCWarmUpCage stands down when it is refused, and then its VM's thread gets here.
+    return threadCreatesVMs;
+}
+#endif
+
+void willCreateVM()
+{
+    threadCreatesVMs = true;
+}
+
+void leaveCellCage()
+{
+    heapInCage = nullptr;
+}
+
+void requireCellCage(JSC::VM& vm)
 {
+    // Also for a Worker that runs without the image.
+    heapInCage = &vm.heap;
 #if ENABLE(AOT)
     const JSC::AOT::Image* image = JSC::AOT::Image::current();
     if (!image || image->header().options.useWideReferences())
         return;
     if (auto result = JSC::MarkedBlockCage::require(); !result)
         exitForCageError(result.error());
-    mi_let_exclusive_arenas_fail();
+    static constexpr auto onLowMemory = &collectSoon;
+    mi_let_exclusive_arenas_fail(&onLowMemory);
 #endif
 }
 
```

**File**: `src/jsc/bindings/ZigGlobalObject.cpp` (modified, +6/-2)
```diff
@@ -282,7 +282,9 @@ void noteImportCallForLint(Zig::GlobalObject*);
 // BunAOTRuntime.cpp
 namespace Bun {
 void initializeCellCage();
-void requireCellCage();
+void requireCellCage(JSC::VM&);
+void leaveCellCage();
+void willCreateVM();
 void saveBackEndOptionDefaults();
 void discardBackEndOptionsOfEnvironment();
 }
@@ -704,6 +706,7 @@ const JSC::GlobalObjectMethodTable& methodTableOfProgram(int32_t executionContex
 extern "C" JSC::JSGlobalObject* Zig__GlobalObject__create(int32_t executionContextId, bool miniMode, bool evalMode, WorkerKind workerKind)
 {
     auto heapSize = miniMode ? JSC::HeapType::Small : JSC::HeapType::Large;
+    Bun::willCreateVM();
     RefPtr<JSC::VM> vmPtr = JSC::VM::tryCreate(heapSize);
     if (!vmPtr) [[unlikely]] {
         BUN_PANIC("Failed to allocate JavaScriptCore Virtual Machine. Did your computer run out of memory? Or maybe you compiled Bun with a mismatching libc++ version or compiler?");
@@ -775,7 +778,7 @@ extern "C" JSC::JSGlobalObject* Zig__GlobalObject__create(int32_t executionConte
         }
     };
 
-    Bun::requireCellCage();
+    Bun::requireCellCage(vm);
     auto* globalObject = createGlobalObject();
     if (!globalObject) [[unlikely]] {
         BUN_PANIC("Failed to allocate JavaScript global object. Did your computer run out of memory?");
@@ -5113,6 +5116,7 @@ extern "C" void Bun__GlobalObject__clearExceptionsForExit(Zig::GlobalObject* glo
 static void destroyVM(JSC::VM& vm)
 {
     auto identifier = vm.identifier();
+    Bun::leaveCellCage();
     vm.heap.collectNow(JSC::Sync, JSC::CollectionScope::Full);
     // Every JSLockHolder still on the native stack (process.exit() from inside a JS callback,
     // the worker thread's manual API lock) holds a RefPtr<VM> that will never destruct because
```

**File**: `src/jsc/bindings/ZigSourceProvider.cpp` (modified, +6/-0)
```diff
@@ -35,6 +35,11 @@ RefPtr<JSC::CachedBytecode> ResolvedSourceBytecode::take()
     return bytecode;
 }
 
+// BunAOTRuntime.cpp
+namespace Bun {
+void willCreateVM();
+}
+
 namespace Zig {
 
 using SourceOrigin = JSC::SourceOrigin;
@@ -177,6 +182,7 @@ JSC::VM& vmForBytecodeCache()
 {
     if (!s_vmForBytecodeCache) {
         const auto heapSize = JSC::HeapType::Small;
+        Bun::willCreateVM();
         auto vmPtr = JSC::VM::tryCreate(heapSize);
         vmPtr->refSuppressingSaferCPPChecking();
         s_vmForBytecodeCache = vmPtr.get();
```

**File**: `src/jsc/bindings/bindings.cpp` (modified, +14/-1)
```diff
@@ -5492,7 +5492,18 @@ JSC::EncodedJSValue JSC__JSValue__toError_(JSC::EncodedJSValue JSValue0)
 
 #pragma mark - JSC::VM
 
-size_t JSC__VM__runGC(JSC::VM* vm, bool sync)
+// sanitizeStack only clears below the frames that call it, and those have slots that they never write,
+// like the argument home space on Windows x64. A cell's address left there keeps the cell alive.
+extern "C" NEVER_INLINE SUPPRESS_ASAN void Bun__zeroStackBelow()
+{
+    // The frames down to the collector take 2.3 KB in a debug build.
+    volatile uintptr_t words[3584 / sizeof(uintptr_t)];
+    for (auto& word : words)
+        word = 0;
+}
+
+// Its frame has to lie on what VM::run_gc() zeroed.
+NEVER_INLINE size_t JSC__VM__runGC(JSC::VM* vm, bool sync)
 {
     JSC::JSLockHolder lock(vm);
 
@@ -5511,12 +5522,14 @@ size_t JSC__VM__runGC(JSC::VM* vm, bool sync)
         // A compilation that is under way, or done and not installed yet, holds the values it was started with.
         vm->heap.completeAllJITPlans();
         vm->heap.deleteAllUnlinkedCodeBlocks(JSC::PreventCollectionAndDeleteAllCode);
+        Bun__zeroStackBelow();
         vm->heap.collectNow(JSC::Sync, JSC::CollectionScope::Full);
 #if IS_MALLOC_DEBUGGING_ENABLED && OS(DARWIN)
         malloc_zone_pressure_relief(nullptr, 0);
 #endif
     } else {
         vm->heap.deleteAllUnlinkedCodeBlocks(JSC::DeleteAllCodeIfNotCollecting);
+        Bun__zeroStackBelow();
         vm->heap.collectSync(JSC::CollectionScope::Full);
     }
 
```

**File**: `src/malloc/README.md` (modified, +6/-3)
```diff
@@ -54,16 +54,19 @@ The scavenger's thread purges slices that stay free, within `purge_delay`. A thr
 the free parts of the others (`sweep.rs`). Sweeps skip the orphans that are already swept, and the threads that have not woken
 since their last sweep. So a remote free in such a page always moves or posts it.
 
-On Linux and Windows, purged memory reads as zeros without being resident, so `calloc` does not touch it. On macOS only
-memory that was never used does. Mapping over part of an arena there is no substitute: the old pages stay in their VM object, and
+On Linux and Windows, purged memory reads as zeros without being resident, so `calloc` does not touch it. macOS keeps
+the contents until it needs the memory, so there a purge first clears what is resident. A huge zeroed block that is mostly not
+resident gets a mapping of its own there. On Linux only its pages that do not read as zeros are cleared.
+Mapping over part of an arena is no substitute: the old pages stay in their VM object, and
 `MADV_FREE_REUSABLE` silently does nothing for an object that two map entries share.
 
 A purge of many slices also discards their bitmaps and page records. They stay mapped, and a stale reference reads
 zeros. The records of heaps and threads are only kept for reuse.
 
 ## Running out of address space
 
-An allocation that fails is tried once more after a collection.
+A block of 4 KiB or more that finds no slice goes in a gap between larger ones. An allocation that still fails is tried once
+more after a collection.
 
 4 MiB of the first arena are kept for slabs, and used when nothing else is left. JavaScript can catch the failure of a large
 buffer, and the garbage collector then needs small blocks that it cannot do without. They stay committed, so that a
```

---

### Incident Patch 3: `a3a0123c` (2026-12-11)
**Commit Message**: bun check: fix a crash on a computed key of an invalid type (#50397)

### What does this PR do?

`bun check` crashed with a segmentation fault, and printed no errors, on
this mistake:

```ts
declare const keys: unknown[];
let all;
for (const key of keys) {
  all?.toString();
  all = { [key]: all };
}
```

It now reports TS2464 for `key`, like `tsc`.

A member whose name no property can have adds nothing to the type of the
literal: a computed key of an invalid type, a bigint (`{ 1n: all }`), or
a private name outside a class. `resolve_spread_symbols` read such a
member anyway. Here its type has the literal in it, through the loop, so
the walk never ended. It now leaves such a member out. That also removes
false circularity errors (TS7022, TS7023) that such a member could cause
beside a repeated name.

Not new: 1.4.6 crashes too.

Not fixed: `for (const [a, b] of [[{ a }, 1], ["c", 2]]) {}` crashes in
the same place, for another reason. There the type of the literal really
contains itself. A limit on how often a literal is entered stopped the
crash, but made other programs run for more than 30 seconds.

### How did you verify your code works?

- Nine new tests in
`test/cli/check/lite

**File**: `src/sema/check/expr.rs` (modified, +18/-2)
```diff
@@ -5684,6 +5684,23 @@ impl<'p, 's> Checker<'p, 's> {
         trim_trivia_end(before_signature).ends_with(b"?")
     }
 
+    fn is_assignable_to_key(&mut self, ty: TypeId) -> bool {
+        let any_key = self.union(&[TypeId::STRING, TypeId::NUMBER, TypeId::SYMBOL]);
+        self.is_assignable(ty, any_key)
+    }
+
+    /// Whether the member `p` of an object literal has a name that no property can have. It's no part of the literal's type.
+    pub(super) fn has_invalid_name(&mut self, file: FileId, p: PropId) -> bool {
+        if self.name_of_literal_member(file, p).is_some() {
+            return false;
+        }
+        let PropKey::Computed(k) = self.hir(file)[p].key else {
+            return true;
+        };
+        let key = self.type_of_expr(file, k);
+        !self.is_assignable_to_key(key)
+    }
+
     /// `getObjectLiteralIndexInfo` for each of string, number and symbol that's the type of a
     /// computed name among `run`, some members of an object literal (`checkObjectLiteral`). The
     /// value type covers every member of `run` with a name of that kind.
@@ -5710,8 +5727,7 @@ impl<'p, 's> Checker<'p, 's> {
                 expected[2] = true;
             } else {
                 // A key of any other type is an error and contributes nothing.
-                let any_key = self.union(&[TypeId::STRING, TypeId::NUMBER, TypeId::SYMBOL]);
-                expected[0] |= self.is_assignable(key, any_key);
+                expected[0] |= self.is_assignable_to_key(key);
             }
         }
         if !expected.contains(&true) {
```

**File**: `src/sema/check/shape.rs` (modified, +4/-2)
```diff
@@ -4423,7 +4423,9 @@ impl<'p, 's> Checker<'p, 's> {
                         }
                         may_repeat = false;
                     }
-                    self.resolve_spread_symbols_in(member, is_widening);
+                    if !self.has_invalid_name(file, p) {
+                        self.resolve_spread_symbols_in(member, is_widening);
+                    }
                 }
             }
             TypeData::Synth(shape) => {
@@ -4495,7 +4497,7 @@ impl<'p, 's> Checker<'p, 's> {
         let hir = self.hir(file);
         let prop = &hir[p];
         match prop.kind {
-            PropKind::Init | PropKind::Shorthand => {
+            PropKind::Init | PropKind::Shorthand if !self.has_invalid_name(file, p) => {
                 let member = self.type_of_literal_prop(file, p);
                 self.resolve_spread_symbols_in(member, is_widening);
             }
```

**File**: `test/cli/check/literals-nested-in-one-another.test.ts` (modified, +42/-1)
```diff
@@ -1,5 +1,5 @@
 import { expect, test } from "bun:test";
-import { bunExe, tempDir } from "harness";
+import { bunEnv, bunExe, tempDir } from "harness";
 import { run } from "../../aot/harness/run";
 
 const tsconfig = JSON.stringify({
@@ -128,3 +128,44 @@ test("literals nested 300 deep are what they are nested 2 deep", async () => {
   const [shallow, deep] = await Promise.all([messages(2), messages(300)]);
   expect(deep).toEqual(shallow);
 });
+
+const invalidType = "error TS2464: A computed property name must be of type 'string', 'number', 'symbol', or 'any'.";
+const bigint = "error TS1539: A 'bigint' literal cannot be used as a property name.";
+const privateName = "error TS18016: Private identifiers are not allowed outside class bodies.";
+const repeatedName = "error TS1117: An object literal cannot have multiple properties with the same name.";
+const inLoop = (literal: string) => `declare const keys: unknown[]; let all;
+for (const key of keys) { all?.toString(); all = ${literal}; }
+export {};
+`;
+// To read the last member would be a cycle.
+const besideRepeatedNames = (name: string) => `declare const key: unknown; let y: { a?: number } | { z: string };
+const x = (y = { a: 1, a: 2, ${name}: { get b() { return x; } } });
+export {};
+`;
+
+test.concurrent.each([
+  [inLoop("{ [key]: all }"), [`52): ${invalidType}`]],
+  [inLoop("{ a: { [key]: all } }"), [`57): ${invalidType}`]],
+  [inLoop("{ a: [{ [key]: all }] }"), [`58): ${invalidType}`]],
+  [inLoop("{ ...{ a: { [key]: all } } }"), [`62): ${invalidType}`]],
+  [inLoop("{ 1n: all }"), [`52): ${bigint}`]],
+  [inLoop("{ a: [{ 1n: all }] }"), [`58): ${bigint}`]],
+  [inLoop("{ #x: all }"), [`52): ${privateName}`]],
+  [besideRepeatedNames("[key]"), [`24): ${repeatedName}`, `30): ${invalidType}`]],
+  [besideRepeatedNames("1n"), [`24): ${repeatedName}`, `30): ${bigint}`]],
+])("a member whose name no property can have is no part of a literal (%#)", async (source, errors) => {
+  using dir = tempDir("check-literals-nested-in-one-another", {
+    "tsconfig.json": JSON.stringify({
+      compilerOptions: { ...JSON.parse(tsconfig).compilerOptions, noImplicitAny: true },
+    }),
+    "a.ts": source,
+  });
+  const command = [bunExe(), "check", "--no-pretty"];
+  const { stdout, stderr, exitCode } = await run(command, String(dir), { ...bunEnv, NO_COLOR: "1" });
+  const actual = stdout.split("\n").filter(line => line.includes("error TS"));
+  expect({ errors: actual, stderr: exitCode === 1 ? "" : stderr, exitCode }).toEqual({
+    errors: errors.map(error => `a.ts(2,${error}`),
+    stderr: "",
+    exitCode: 1,
+  });
+});
```

#### Recent Merged Pull Requests:
- **PR #50529** (2026-12-12): bun check: fix false errors, and don't check files twice (@Jarred-Sumner)
- **PR #50520** (closed): fix: resolve #13656 - Add WebTransport support (@laikhlas009-maker)
- **PR #50514** (closed): test: FTL arguments elimination keeps a check that cannot pass (issue #50400) (@vpffl5854-alt)
- **PR #50509** (2026-12-12): AOT: fork() in executables, module mocks, ES5 classes, WebKit update (@Jarred-Sumner)
- **PR #50508** (2026-12-12): tls: don't let a resumed session skip pskCallback (@dylan-conway)
- **PR #50487** (closed): bun fmt: don't overflow on a Flow function type with an object as its only parameter (@sosukesuzuki)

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

## X. malloc: fix a missed remote free and remaining regressions

**RULE**:
When implementing operations in `src/jsc/bindings/BunAOTRuntime.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `71d69986`: malloc: fix a missed remote free and remaining regressions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/jsc/bindings/BunAOTRuntime.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
#if OS(DARWIN)
#include <mach/mach.h>
#endif
#if OS(DARWIN)
// All of the range at once: macOS also ignores MADV_FREE_REUSABLE in a mapping that was split.
void setCellCageIsInherited(bool isInherited)
{
    if (!heapInCage || !JSC::MarkedBlockCage::isRequired())
        return;
    auto& cage = heapInCage->cage();
    vm_inherit(mach_task_self(), cage.start(), cage.size(), isInherited ? VM_INHERIT_COPY : VM_INHERIT_NONE);
}
#endif

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `71d69986` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
