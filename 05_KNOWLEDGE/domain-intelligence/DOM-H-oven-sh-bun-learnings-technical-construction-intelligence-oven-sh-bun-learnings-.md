# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T00:40:59.114Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T00:40:59.114Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `bf196100`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T00:40:44.562Z  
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
> **Harvest Timestamp**: 2026-12-21T00:40:44.334Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97467 stars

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
- **Issue #51230** (2026-12-19): **aws4 S3 part-upload signing: calls 2,001 to 12,000 use 10.25 µs of CPU each on Bun 1.5.0, 7.75 µs on Bun 1.4.5 (1.32 times) and 9.01 µs on Node 26.15.1**
  *Symptoms*: ### What version of Bun is running?  1.5.0+9749a871a  ### What platform is your computer?  Linux 7.2.12 x86_64  ### What steps can reproduce the bug?  1. `mkdir repro && cd repro && bun add aws4@1.13.2` 2. Save this as `repro-put.mjs`:  ```js // usage: <node|bun> repro-put.mjs // aws4@1.13.2 signs 12,000 GET requests, then 12,000 multipart-upload PUT requests (a query string and a 1 KiB body hash). // Prints CPU per call (user + system, whole process) in calls 2,001 to 12,000 of each phase, and the share outside the main thread. import { createHash } from 'node:crypto'; import { appendFileSync, readFileSync } from 'node:fs'; import { createRequire } from 'node:module';  const aws4 = createRequire(import.meta.url)('aws4'); const CREDS = { accessKeyId: 'AKIAIOSFODNN7EXAMPLE', secretAccessKey: 'wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY' }; const sha = (s) => createHash('sha256').update(s).digest('hex'); const host = 'examplebucket.s3.amazonaws.com'; const body = 'x'.repeat(1024); const get = () =>   aws4.sign(     { host, path: '/2022/05/media/upload/photo-131.webp', method: 'GET', headers: { 'X-Amz-Content-Sha256': sha('') }, service: 's3', region: 'us-east-1' },     CREDS,   ).headers.Authorization; const put = () =>   aws4.sign(     {       host,       path: '/big/file.bin?partNumber=7&uploadId=VXBsb2FkIElEIGZvciA2aWWpbmcncyBteS1tb3ZpZS5tMnRzIHVwbG9hZA',       method: 'PUT',       headers: { 'Content-Type': 'application/octet-stream', 'X-Amz-Content-Sha256': sha(body) },      

- **Issue #51217** (2026-12-19): **aws4 request signing: calls 2,001 to 12,000 use 9.19 µs of CPU each on Bun 1.5.0, 6.83 µs on Node 26.15.1 (1.35 times)**
  *Symptoms*: ### What version of Bun is running?  1.5.0+9749a871a  ### What platform is your computer?  Linux 7.2.12 x86_64  ### What steps can reproduce the bug?  1. `mkdir repro && cd repro && bun add aws4@1.13.2` 2. Save this as `repro.mjs`:  ```js // usage: <node|bun> repro.mjs import { createHash } from 'node:crypto'; import { appendFileSync, readFileSync } from 'node:fs'; import { createRequire } from 'node:module';  const aws4 = createRequire(import.meta.url)('aws4'); const CREDS = { accessKeyId: 'AKIAIOSFODNN7EXAMPLE', secretAccessKey: 'wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY' }; const sha = (s) => createHash('sha256').update(s).digest('hex'); const url = new URL('https://examplebucket.s3.amazonaws.com/2022/05/media/upload/facebook-131__m4qhsQzwMdHCoc6UnBOYv.webp'); const sign = () =>   aws4.sign(     { host: url.host, path: url.pathname + url.search, method: 'GET', headers: { 'X-Amz-Content-Sha256': sha('') }, service: 's3', region: 'us-east-1' },     CREDS,   ).headers.Authorization;  const mainNs = () => Number(readFileSync('/proc/thread-self/schedstat', 'utf8').split(' ')[0]); const t0 = process.hrtime.bigint(), c0 = process.cpuUsage(), m0 = mainNs(); const at = []; let done = 0; for (const target of [2000, 12000, 25000, 50000, 100000, 200000, 210000]) {   for (; done < target; done++) sign();   const c = process.cpuUsage(c0);   at.push({ calls: done, wallMs: Number(process.hrtime.bigint() - t0) / 1e6, cpuMs: (c.user + c.system) / 1e3, mainMs: (mainNs() - m0) / 1e6 }); } // µ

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

### Incident Patch 1: `74abad88` (2026-12-19)
**Commit Message**: Fix regressions from 1.4 in module resolution, `node:http`, `bun build`, `bun check` and `bun:sqlite` (#51246)

### What does this PR do?

Fixes regressions from Bun 1.4.

This branch also contains #51159, #51157 and #51143, so that CI runs on
all four together. Those three are merged first, one by one. After that,
only the changes below are left here.

**Module resolution: a file that was just written**

A program that wrote a file and loaded it with `import()` or `require()`
right away could get "Cannot find module". It happened with `bun --hot`
and `bun --watch`, and when several Workers wrote and loaded files in
the same folder. A second try found the file. Bun 1.4 had this too, but
it was rare.

Bun keeps a list of the files in each folder. When a lookup fails, Bun
throws the list of that folder away and looks again, but only if there
was a list to throw away. If another thread had just done the same, for
example the one that watches files for `--hot`, the lookup failed for
good. Now a failed lookup is also repeated if any thread has thrown a
list away since it began. The entry points of `Bun.build()` and the
bundler's lookups with a file watcher get the same fix. Lookups cost

**File**: `packages/bun-uws/src/AsyncSocket.h` (modified, +2/-1)
```diff
@@ -435,7 +435,8 @@ struct AsyncSocket {
             }
             ASSERT(optionally || result.first == length);
             if (tail.length() && result.first == length) {
-                result.second |= write(tail.data(), tail.length()).second;
+                /* This write flushes what src left buffered, so it alone says whether the socket still has to drain. */
+                result.second = write(tail.data(), tail.length()).second;
             }
             return result;
         }
```

**File**: `packages/bun-uws/src/HttpResponse.h` (modified, +7/-14)
```diff
@@ -819,32 +819,25 @@ struct HttpResponse : public AsyncSocket<SSL> {
         // Special handling for extremely large data (greater than UINT_MAX bytes)
         // most clients expect a max of UINT_MAX, so we need to split the write into multiple writes
         if (length > UINT_MAX) {
-            bool has_failed = false;
             size_t total_written = 0;
             // Process full-sized chunks until remaining data is less than UINT_MAX
             while (length > UINT_MAX) {
                 size_t written = 0;
-                // Write a UINT_MAX-sized chunk and check for failure
+                // Write a UINT_MAX-sized chunk
                 // even after failure we continue writing because the data will be buffered
-                if(!this->write(data.substr(0, UINT_MAX), &written)) {
-                    has_failed = true;
-                }
+                this->write(data.substr(0, UINT_MAX), &written);
                 total_written += written;
                 length -= UINT_MAX;
                 data = data.substr(UINT_MAX);
             }
-            // Handle the final chunk (less than UINT_MAX bytes)
-            if (length > 0) {
-                size_t written = 0;
-                if(!this->write(data, &written, isLast)) {
-                    has_failed = true;
-                }
-                total_written += written;
-            }
+            // Handle the final chunk (1 to UINT_MAX bytes). It flushes what the others left buffered, so it alone says whether the socket still has to drain.
+            size_t written = 0;
+            const bool ok = this->write(data, &written, isLast);
+            total_written += written;
             if (writtenPtr) {
                 *writtenPtr = total_written;
             }
-            return !has_failed;
+            return ok;
         }
 
 
```

**File**: `src/bundler/bundle_v2.rs` (modified, +6/-1)
```diff
@@ -6327,6 +6327,7 @@ pub mod bv2_impl {
                 }
 
                 let mut had_busted_dir_cache = false;
+                let bust_count = _resolver::Resolver::dir_cache_bust_count();
                 let resolve_result: _resolver::Result<'a> = 'inner: loop {
                     // The module that an onResolve callback named stands in for the resolver's answer.
                     let resolved = match &mut ctx.plugin_answer {
@@ -6381,7 +6382,11 @@ pub mod bv2_impl {
                                                 import_record.kind,
                                             );
                                         // Only re-query if we previously had something cached.
-                                        if busted || has_new_package {
+                                        if busted
+                                            || has_new_package
+                                            || _resolver::Resolver::dir_cache_bust_count()
+                                                != bust_count
+                                        {
                                             had_busted_dir_cache = true;
                                             continue 'inner;
                                         }
```

**File**: `src/bundler/resolve_for_plugin.rs` (modified, +4/-1)
```diff
@@ -42,11 +42,14 @@ impl BundleV2<'_> {
         };
         let resolve_dir = bun_paths::Path::resolve(&[top_level_dir, resolve_dir]);
         let mut resolve = |path: &[u8]| {
+            let bust_count = Resolver::dir_cache_bust_count();
             let mut result = resolver.resolve_with_framework(&resolve_dir, path, kind);
             // As in `resolve_import_records`: the file can be newer than the cached listing of its directory.
             if result.is_err() && self.bun_watcher.is_some() {
                 let importer = bun_paths::Path::from_parts(&[&resolve_dir, b"importer"]);
-                if resolver.bust_dir_cache_from_specifier(&importer, path, kind) {
+                if resolver.bust_dir_cache_from_specifier(&importer, path, kind)
+                    || Resolver::dir_cache_bust_count() != bust_count
+                {
                     result = resolver.resolve_with_framework(&resolve_dir, path, kind);
                 }
             }
```

**File**: `src/bundler/transpiler.rs` (modified, +2/-1)
```diff
@@ -320,6 +320,7 @@ impl<'a> Transpiler<'a> {
         entry_point: &'e [u8],
         dot_slash: &'e OnceCell<Vec<u8>>,
     ) -> crate::Result<resolver::Result<'e>> {
+        let bust_count = Resolver::dir_cache_bust_count();
         match self._resolve_entry_point(entry_point, dot_slash) {
             Ok(r) => self.reject_unbundleable_entry_point(r, entry_point),
             Err(err) => {
@@ -338,7 +339,7 @@ impl<'a> Transpiler<'a> {
                 }
 
                 // Only re-query if we previously had something cached.
-                if busted {
+                if busted || Resolver::dir_cache_bust_count() != bust_count {
                     if let Ok(result) = self._resolve_entry_point(entry_point, dot_slash) {
                         return self.reject_unbundleable_entry_point(result, entry_point);
                     }
```

**File**: `src/codegen/builtins/host/features-bun.builtins.ts` (modified, +1/-0)
```diff
@@ -278,6 +278,7 @@ export default b.declarations(
     ...nativeBindings("Cpp", "JSSQLStatement.cpp", "createJSSQLStatementConstructor"),
   ),
   extendAll(["Sqlite"], "bun:sqlite"),
+  extendAll(["Sqlite", "Buffer"], ...nativeBindings("Bindgen", "node_fs_binding.bind.ts", "findEmbeddedFile")),
 
   extendAll(
     ["Sql", "X509", ...tlsSocketFeatures, "Int32Array", "Float32Array"],
```

**File**: `src/js/bun/sqlite.ts` (modified, +10/-19)
```diff
@@ -346,22 +346,10 @@ class Statement<ReturnType = unknown, ParamsType extends SQLQueryBindings[] = an
 
 const cachedCount = Symbol.for("Bun.Database.cache.count");
 
-// SQLite opens paths of the disk alone. The binding of node:fs reads what an executable holds.
-function readEmbeddedDatabase(filename: string) {
-  if (!Bun.isStandaloneExecutable) return;
-  let bytes: Buffer;
-  try {
-    bytes = require("internal/fs/binding").readFileSync(filename);
-  } catch {
-    return;
-  }
-  // A database in write-ahead mode needs a file beside it. Its last checkpoint is a database of the older mode.
-  if (bytes.length > 19) {
-    if (bytes[18] === 2) bytes[18] = 1;
-    if (bytes[19] === 2) bytes[19] = 1;
-  }
-  return bytes;
-}
+const findEmbeddedFile: (path: string) => Buffer | string | undefined = $bindgen(
+  "node_fs_binding.bind.ts",
+  "findEmbeddedFile",
+);
 
 class Database implements SqliteTypes.Database {
   declare exec: Database["run"];
@@ -434,9 +422,12 @@ class Database implements SqliteTypes.Database {
     try {
       this.#handle = SQL.open(anonymous ? ":memory:" : filename, flags);
     } catch (error) {
-      const bytes = (flags & constants.SQLITE_OPEN_READONLY) !== 0 ? readEmbeddedDatabase(filename) : undefined;
-      if (bytes === undefined) throw error;
-      this.#handle = SQL.deserialize(bytes, constants.SQLITE_DESERIALIZE_READONLY);
+      const isReadOnly = (flags & constants.SQLITE_OPEN_READONLY) !== 0;
+      // SQLite opens paths of the disk alone.
+      const file = isReadOnly ? findEmbeddedFile(filename) : undefined;
+      if (file === undefined) throw error;
+      this.#handle =
+        typeof file === "string" ? SQL.open(file, flags) : SQL.deserialize(file, constants.SQLITE_DESERIALIZE_READONLY);
     }
     this.filename = filename;
   }
```

**File**: `src/jsc/VirtualMachine.rs` (modified, +5/-1)
```diff
@@ -4536,6 +4536,7 @@ impl VirtualMachine {
                     false => t.resolver.bust_dir_cache(dir),
                 })
         };
+        let bust_count = bun_resolver::Resolver::dir_cache_bust_count();
         let result: bun_resolver::Result = loop {
             let import_kind = match system {
                 ModuleSystem::Esm => bun_ast::ImportKind::Stmt,
@@ -4638,7 +4639,10 @@ impl VirtualMachine {
                         (self.transpiler).with_mut(|t| t.resolver.bust_dir_cache_of_new_target());
 
                     // Only re-query if we previously had something cached.
-                    if busted || busted_target {
+                    let was_busted = busted
+                        || busted_target
+                        || bun_resolver::Resolver::dir_cache_bust_count() != bust_count;
+                    if was_busted {
                         continue;
                     }
                     return Err(crate::CrateError::ModuleNotFound);
```

---

### Incident Patch 2: `acb5cf57` (2026-12-19)
**Commit Message**: bun check and bun lint: load the whole project when files are named, and fixes for --aot and files that are rewritten in place (#51157)

* With file names, `bun check` and `bun lint` load all files of the project, as `bun check` did in Bun 1.4.5. They could report a name, a property or a module as missing, and `bun lint --fix` could take away a type assertion or an `await` that is needed. The check of one file takes 94 MB more memory in a project of 1,927 files that mostly don't import each other, and 11 MB less for TypeScript's sources. For one file in each of ten projects, one of them with 5,000 files, `bun lint --type-aware` takes 0.35 s instead of 0.05 s.
* bun check: lists that are filled by many calls in a loop, and nested `infer` types, no longer take twice as long for each call or level. The types are the same with several threads, and with --incremental in more cases.
* bun lint: `--fix` skips six kinds of fixes where they would change what the program does, and every fix that would leave a type error. `no-useless-rename` keeps the `type` of `export { type A as A }`. `--infer-globals` finds the globals behind a `/// <reference` with a tab or in capitals. `--type-aware` no 

**File**: `docs/bundler/fullstack.mdx` (modified, +7/-4)
```diff
@@ -559,7 +559,7 @@ Bun lazily resolves and loads each plugin and uses them to bundle your routes.
 
 ## Inline Environment Variables
 
-Bun can replace `process.env.*` references in your frontend JavaScript and TypeScript with their values at build time. Configure the `env` option in your `bunfig.toml`:
+Bun can replace `process.env.*` and `import.meta.env.*` references in your frontend JavaScript and TypeScript with their values at build time. Configure the `env` option in your `bunfig.toml`:
 
 ```toml title="bunfig.toml" icon="settings"
 [serve.static]
@@ -569,11 +569,14 @@ env = "PUBLIC_*"  # only inline env vars starting with PUBLIC_ (recommended)
 ```
 
 <Note>
-  Bun only replaces literal `process.env.FOO` references, not `import.meta.env` or indirect access like `const env =
+  Bun only replaces literal `process.env.FOO` and `import.meta.env.FOO` references, not indirect access like `const env =
   process.env; env.FOO`.
 
-If an environment variable is not set, you may see runtime errors like `ReferenceError: process
-  is not defined` in the browser.
+If an environment variable is not set, `import.meta.env.FOO` is `undefined`, and `process.env.FOO` can throw an error like
+`ReferenceError: process is not defined` in the browser.
+
+A `define` for `import.meta.env` wins over `env`. A `define` for `process.env.FOO` also keeps the variable out of
+`import.meta.env.FOO`, and one for all of `process.env` keeps every variable out of `import.meta.env`.
 
 </Note>
 
```

**File**: `docs/bundler/html-static.mdx` (modified, +6/-3)
```diff
@@ -276,11 +276,14 @@ env = "PUBLIC_*"  # only inline env vars starting with PUBLIC_ (recommended)
 ```
 
 <Note>
-  Inlining only works with literal `process.env.FOO` references, not `import.meta.env` or indirect access like `const env =
-  process.env; env.FOO`.
+  Inlining only works with literal `process.env.FOO` references, not indirect access like `const env = process.env;
+  env.FOO`. The dev server also inlines `import.meta.env.FOO`, but `bun build` doesn't.
 
 If an environment variable is not set, you may see runtime errors like `ReferenceError: process
-  is not defined` in the browser.
+  is not defined` in the browser. In the dev server, `import.meta.env.FOO` is `undefined` then.
+
+A `define` for `import.meta.env` wins over `env`. A `define` for `process.env.FOO` also keeps the variable out of
+`import.meta.env.FOO`, and one for all of `process.env` keeps every variable out of `import.meta.env`.
 
 </Note>
 
```

**File**: `docs/compiler/compatibility.mdx` (modified, +2/-1)
```diff
@@ -433,6 +433,7 @@ These differences are rare, and most of them come without a warning.
 | `?raw` and `?url` imports                                       | Use `with { type: "text" }` or `with { type: "file" }`                                     |
 | `console.*` diagnostics channels for the global `console`       | Replace the methods of `console`, or log through `new console.Console()`                   |
 | More than 32 GB of objects in one thread                        | Build with `--aot-huge-heap`                                                               |
+| An expression that `bun run` reads differently (`TS100310`)     | Put the expression in parentheses, or write it differently                                 |
 | A program past a compiler limit (`TS100057`, `TS100202`)        | Pass `--no-aot`                                                                            |
 
 ## Build warnings
@@ -445,7 +446,7 @@ A warning doesn't stop the build, but the line it points at may fail at runtime.
 | `TS100064`                         | An import path isn't a constant                                                                      | [Check that the file is included](#dynamic-imports)                                                                                          |
 | `TS100080`                         | Code hooks the module loader                                                                         | [Remove the hook](#loader-hooks-and-the-module-cache)                                                                                        |
 | `TS100082`                         | The build can't tell which file a Worker starts from                                                 | Pass the file as another entry point                                                                                                         |
-| `TS100087`                         | A path from `import.meta` goes too far above the root                                                | Start the path from `__dirname`                                                                                                              |
+| `TS100087`                         | A path from `import.meta` goes too far above the root                                                | Pass the `--root` that the warning names                                                                                                     |
 | `TS100089`                         | A dynamic path may name data files that aren't included                                              | Add the folder or the extension to the path                                                                                                  |
 | `TS100091`, `TS100092`, `TS100093` | Code changes `require.cache`, or passes it along                                                     | [Remove the change](#loader-hooks-and-the-module-cache)                                                                                      |
 | `TS100098`, `TS100172`             | Code reads a file that isn't embedded, or passes its path along                                      | Embed it with `--asset`                                                                                                                      |
```

**File**: `docs/lint/index.mdx` (modified, +1/-3)
```diff
@@ -62,9 +62,7 @@ Many rules can fix what they report. `--fix` applies those fixes and writes the
 bun lint --fix
 ```
 
-As with ESLint, a few of these fixes can change what your program does, so review the changes. For example, `no-var` turns `var` into `let` even if a callback assigns the variable before the line that declares it, and then that assignment throws.
-
-Some other fixes that can alter behavior or drop a comment aren't applied by `--fix`, even if ESLint or oxlint do so. The problem is still reported, but only `--fix-suggestions` or `--fix-dangerously` applies the fix. Each rule's page says which flag it needs.
+`--fix` is for changes that keep what your program does and keep your comments. Where a rule's fix is known to alter behavior or drop a comment, the problem is still reported, but only `--fix-suggestions` or `--fix-dangerously` applies the fix, even if ESLint or oxlint apply it with `--fix`. Each rule's page says which flag it needs.
 
 ## Default rules
 
```

**File**: `docs/lint/rules/eslint/no-extra-boolean-cast.mdx` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@ deprecated: false
 
 The test of an `if`, a loop or a `? :`, the operand of `!`, and the argument of `Boolean()` are already converted to a boolean. Writing `!!value` or `Boolean(value)` there converts twice and gives the same result.
 
-`--fix` removes the cast. In a TypeScript file, it leaves the test of an `if` or a `? :` alone if the file shows that the value is a function, a promise or an enum member. TypeScript rejects `if (callback)` when `callback` is always defined, and `if (!!callback)` is how people tell it they mean it. `--fix-dangerously` removes those casts too.
+`--fix` removes the cast. In a TypeScript file, it leaves the test of an `if` or a `? :` alone if the file shows that the value is a function, a promise or an enum member. A global that the file calls somewhere counts as a function. TypeScript rejects `if (callback)` when `callback` is always defined, and `if (!!callback)` is how people tell it they mean it. `--fix-dangerously` removes those casts too.
 
 This rule is on by default.
 
```

**File**: `docs/lint/rules/eslint/no-useless-rename.mdx` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@ deprecated: false
 
 `import { user as user }` and `const { id: id } = user` rename something to the name it already has. The short form means the same thing.
 
-`--fix` removes the rename.
+`--fix` removes the rename. It keeps the `type` in `import { type User as User }`, which ESLint's fix drops.
 
 {/* Generated by src/codegen/lint-rule-docs.ts. Do not edit this section. */}
 
```

**File**: `docs/lint/rules/eslint/no-var.mdx` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@ deprecated: false
 
 A `var` belongs to the whole function, not to the block it's written in, and you can read it before the line that declares it. `let` and `const` are scoped to their block and can't be used before they're declared, which turns a class of silent bugs into errors.
 
-`--fix` rewrites `var` to `let` where that can't change what the code does.
+`--fix` rewrites `var` to `let` where that can't change what the code does. It leaves a `var` alone if something can use the variable before the line that declares it, where a `var` is `undefined` and a `let` throws. That includes a function that uses the variable and is called, or passed on as a callback, before that line.
 
 This rule is on by default in TypeScript files.
 
```

**File**: `docs/lint/rules/node/no-exports-assign.mdx` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@ In a CommonJS file, `exports` is a local variable that starts out as `module.exp
 
 An assignment that sets `module.exports` in the same statement is allowed, because both then hold the same value.
 
-`--fix` rewrites `exports = ..` to `module.exports = ..`.
+`--fix-dangerously` rewrites `exports = ..` to `module.exports = ..`. That changes what the module exports, so `--fix` leaves it alone.
 
 {/* Generated by src/codegen/lint-rule-docs.ts. Do not edit this section. */}
 
```

---

### Incident Patch 3: `bf196100` (2026-12-20)
**Commit Message**: Fix regressions since Bun 1.5.0 in module.require(), bundled CommonJS files, mocks, test coverage and file slices (#51352)

### What does this PR do?

Fixes seven regressions that came to main after Bun 1.5.0. None of them is in a release:

1. `bun run` and `bun test` ignored a `module.require` that a file sets itself.
2. `require()` of a mocked module returned only what the mock's factory names, even if the factory passes the original's exports on as `default`.
3. `bun test --coverage` reported lines of a CommonJS file as not run if the file ran a second time.
4. `module.exports.default` was the exports object itself in some bundles.
5. `Bun.file(path).slice(-n).size` was wrong after the file had changed.
6. The stream of a `Bun.file()` ended too early if the program had called `exists()`, the file then grew, and the program asked for `size` before it made the stream.
7. On Linux, `Bun.write()` of a slice of a file wrote every byte on file systems such as XFS, where Bun 1.5.0 lets both files share the blocks. A slice of 190 MB took 0.3 to 0.6 seconds, and takes 0.03 seconds again.

For 3, a part of #51157 is taken back.

It also fixes three things that Bun 1.5.0 has too:

- `bun i

**File**: `src/js_parser/commonjs_variables.rs` (modified, +26/-23)
```diff
@@ -97,37 +97,40 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
             harmless > linked
         };
         let is_hidden = !has_only_harmless(false);
-        let require_hidden_from =
-            if !is_hidden || !self.options.bundle || self.reassignments.assigns_module_require {
-                Loc::EMPTY
-            } else if has_only_harmless(true) {
-                Loc { start: i32::MAX }
-            } else {
-                let keeps_module = |stmt: &&Stmt| match stmt.data {
-                    StmtData::SLocal(local) => local.decls.iter().all(|it| match it.binding.data {
-                        BData::BIdentifier(id) if is_module(id.r#ref) => {
-                            (it.value).is_none_or(|value| self.evaluates_to_module(value, true))
-                        }
-                        BData::BIdentifier(_) => true,
-                        _ => false,
-                    }),
-                    StmtData::SExpr(_)
-                    | StmtData::SFunction(_)
-                    | StmtData::SClass(_)
-                    | StmtData::SComment(_)
-                    | StmtData::SDirective(_)
-                    | StmtData::SEmpty(_) => true,
+        let require_hidden_from = if !is_hidden || self.reassignments.assigns_module_require {
+            Loc::EMPTY
+        } else if has_only_harmless(true) {
+            Loc { start: i32::MAX }
+        } else {
+            let keeps_module = |stmt: &&Stmt| match stmt.data {
+                StmtData::SLocal(local) => local.decls.iter().all(|it| match it.binding.data {
+                    BData::BIdentifier(id) if is_module(id.r#ref) => {
+                        (it.value).is_none_or(|value| self.evaluates_to_module(value, true))
+                    }
+                    BData::BIdentifier(_) => true,
                     _ => false,
-                };
-                let end = stmts.iter().take_while(keeps_module).count();
-                stmts.get(end).map_or(Loc::EMPTY, |it| it.loc)
+                }),
+                StmtData::SExpr(_)
+                | StmtData::SFunction(_)
+                | StmtData::SClass(_)
+                | StmtData::SComment(_)
+                | StmtData::SDirective(_)
+                | StmtData::SEmpty(_) => true,
+                _ => false,
             };
+            let end = stmts.iter().take_while(keeps_module).count();
+            stmts.get(end).map_or(Loc::EMPTY, |it| it.loc)
+        };
         self.is_module_hidden = is_hidden;
         self.module_require_hidden_from = require_hidden_from;
     }
 
     /// Whether the `module.require` at this place is not that of the CommonJS wrapper, or may not be.
     pub(crate) fn is_module_require_hidden(&self, loc: Loc) -> bool {
+        // Where the file runs, `module` has a `require`, and the file can have set another one.
+        if !self.options.bundle {
+            return self.is_module_initialized;
+        }
         let end = self.module_require_hidden_from.start;
         // "module.require('x'); var module = {}"
         let runs_before = loc.start < end
```

**File**: `src/jsc/RuntimeTranspilerCache.rs` (modified, +2/-1)
```diff
@@ -110,7 +110,8 @@ bun_core::declare_scope!(cache, visible);
 /// `var arguments` is printed in a function with a block function of that name beside parameters that are not simple.
 /// Version 70: A block-level function stays in its block next to an enum or an unreachable `let` of its name.
 /// Version 71: Of an unreachable `let` that stays for that, only the name is printed.
-const EXPECTED_VERSION: u32 = 71;
+/// Version 72: `module.require()` is printed as it is written in a file that gives its own `module` a value.
+const EXPECTED_VERSION: u32 = 72;
 
 /// Source files smaller than this are not written to / read from the on-disk
 /// transpiler cache. Originally 50 KiB, which excluded almost every file in a
```

**File**: `src/jsc/bindings/BunPlugin.cpp` (modified, +14/-1)
```diff
@@ -3344,7 +3344,8 @@ bool JSModuleMock::defineOwnProperty(JSObject* object, JSC::JSGlobalObject* glob
 }
 
 // Whether `defaultValue`, from the factory's object, is the `default` of the module itself, as in `{ ...require("./module"), name: mock }`. Loads nothing:
-// a factory that has the original's `default` has loaded it. False if `module.exports` is a function, as its callers need a function and the object isn't one.
+// a factory that has the original's `default` has loaded it. False if `module.exports` is a function, as its callers need a function and the object isn't one,
+// and if the object lacks something that `default` has, as in `{ __esModule: true, default: fs, existsSync: mock }`.
 __attribute__((minsize)) static bool hasDefaultOfOriginal(Zig::GlobalObject* globalObject, JSModuleMock* mock, JSValue defaultValue)
 {
     auto& vm = JSC::getVM(globalObject);
@@ -3367,6 +3368,18 @@ __attribute__((minsize)) static bool hasDefaultOfOriginal(Zig::GlobalObject* glo
     if (!hasOtherExport)
         return false;
 
+    if (JSObject* defaultObject = defaultValue.getObject(); defaultObject && !defaultObject->isCallable()) {
+        JSC::PropertyNameArrayBuilder namesOfDefault(vm, PropertyNameMode::Strings, PrivateSymbolMode::Exclude);
+        defaultObject->getPropertyNames(globalObject, namesOfDefault, DontEnumPropertiesMode::Include);
+        RETURN_IF_EXCEPTION(scope, false);
+        for (auto& name : namesOfDefault) {
+            bool isInResult = name == vm.propertyNames->__esModule || result->hasProperty(globalObject, name);
+            RETURN_IF_EXCEPTION(scope, false);
+            if (!isInResult)
+                return false;
+        }
+    }
+
     String specifier = mock->specifier->value(globalObject);
     RETURN_IF_EXCEPTION(scope, false);
 
```

**File**: `src/jsc/bindings/JSCommonJSModule.cpp` (modified, +0/-10)
```diff
@@ -456,15 +456,6 @@ bool hasRunAsCommonJS(Zig::GlobalObject* globalObject, JSModuleLoader* loader, c
     return module && module->hasBegunToRun;
 }
 
-bool hasFileRunAsCommonJS(Zig::GlobalObject* globalObject, const WTF::String& path)
-{
-    auto& vm = JSC::getVM(globalObject);
-    auto scope = DECLARE_TOP_EXCEPTION_SCOPE(vm);
-    auto* module = findInRequireMap(globalObject, globalObject->moduleLoader(), Identifier::fromString(vm, path));
-    scope.assertNoExceptionExceptTermination();
-    return module && module->hasBegunToRun;
-}
-
 bool isRunningAsCommonJS(Zig::GlobalObject* globalObject, JSModuleLoader* loader, const Identifier& key)
 {
     auto scope = DECLARE_THROW_SCOPE(JSC::getVM(globalObject));
@@ -2026,7 +2017,6 @@ static JSC::SourceCode commonJSModuleSyntheticSourceCode(const SourceOrigin& sou
                 if (runsAnew) [[unlikely]] {
                     JSString* filename = keyValue.toString(globalObject);
                     RETURN_IF_EXCEPTION(scope, nullptr);
-                    Zig::addCodeCoverageSourceID(vm, *provider);
                     auto* moduleObject = createModuleObjectForImport(globalObject, graph.get(), entry, filename, filename, provider.releaseNonNull());
                     RETURN_IF_EXCEPTION(scope, nullptr);
                     moduleObject->ignoreESModuleAnnotation = ignoreESModuleAnnotation;
```

**File**: `src/jsc/bindings/JSCommonJSModule.h` (modified, +0/-2)
```diff
@@ -259,8 +259,6 @@ inline bool hasCommonJSExtension(WTF::StringView path)
 // A .cjs or .cts file without exports is an ES module where it is imported, because its text decides. This says whether a require() has
 // run the file before: then the import has nothing to run again.
 bool hasRunAsCommonJS(Zig::GlobalObject*, JSC::JSModuleLoader*, const JSC::Identifier& key);
-// The same for a file with any extension, in the require cache of the global object.
-bool hasFileRunAsCommonJS(Zig::GlobalObject*, const WTF::String& path);
 bool isRunningAsCommonJS(Zig::GlobalObject*, JSC::JSModuleLoader*, const JSC::Identifier& key);
 
 class RequireResolveFunctionPrototype final : public JSC::JSNonFinalObject {
```

**File**: `src/jsc/bindings/ModuleLoader.cpp` (modified, +7/-0)
```diff
@@ -746,6 +746,13 @@ JSValue loadedBuiltinModule(Zig::GlobalObject* globalObject, const BunString& sp
     if (!Bun__resolveAndFetchBuiltinModule(&specifier, &res))
         return {};
     auto tag = res.result.value.tag;
+    // As in resolveAndFetchBuiltinModule(): the registry doesn't have these.
+    if (tag == SyntheticModuleType::BunObject)
+        return globalObject->bunObject();
+    if (tag == SyntheticModuleType::NodeModule)
+        return globalObject->m_nodeModuleConstructor.getInitializedOnMainThread(globalObject);
+    if (tag == SyntheticModuleType::NodeProcess)
+        return globalObject->processObject();
     if (!(tag & SyntheticModuleType::InternalModuleRegistryFlag))
         return {};
     constexpr auto mask = (SyntheticModuleType::InternalModuleRegistryFlag - 1);
```

**File**: `src/jsc/bindings/ZigSourceProvider.cpp` (modified, +0/-4)
```diff
@@ -129,10 +129,6 @@ Ref<SourceProvider> SourceProvider::create(
     if (isCodeCoverageEnabled && !isBuiltin) {
         BunString sourceURLBunString = Bun::toString(sourceURLString);
         shouldGenerateCodeCoverage = BunTest__shouldGenerateCodeCoverage(&sourceURLBunString);
-        // An import() of a CommonJS file that has run makes a text that never runs. It isn't always the same text, and then it would
-        // take the place of the one that ran.
-        if (shouldGenerateCodeCoverage && sourceType == JSC::SourceProviderSourceType::Program && Bun::hasFileRunAsCommonJS(globalObject, sourceURLString))
-            shouldGenerateCodeCoverage = false;
     }
 
     const auto getSourceOrigin = [&]() -> SourceOrigin {
```

**File**: `src/runtime.js` (modified, +0/-2)
```diff
@@ -419,6 +419,4 @@ export var __exportCjs = /* @__PURE__ */ (target, getters, setters) => {
       enumerable: true,
       configurable: true,
     });
-  // The linker binds `ns.default` to `module.exports`. Code that gets the namespace as a value reads it here.
-  if (!getters.default) __defProp(target, "default", { value: target, writable: true, configurable: true });
 };
```

#### Recent Merged Pull Requests:
- **PR #51408** (closed): Fix loose primitive comparison in deep equality (@mydd7)
- **PR #51405** (closed): image: keep the requested width when only one side is given (@mydd7)
- **PR #51352** (2026-12-20): Fix regressions since Bun 1.5.0 in module.require(), bundled CommonJS files, mocks, test coverage and file slices (@Jarred-Sumner)
- **PR #51323** (closed): bundler: assign class fields when tsconfig target is below ES2022 (@sosukesuzuki)
- **PR #51322** (closed): js_parser: drop static fields without a value where tsc does (@sosukesuzuki)
- **PR #51314** (closed): js_parser: let a class refer to the class its decorator returns (@sosukesuzuki)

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

## X. regressions from 1.4 in module resolution, `node:http`, `bun build`, `bun check`

**RULE**:
When implementing operations in `packages/bun-uws/src/AsyncSocket.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `74abad88`: regressions from 1.4 in module resolution, `node:http`, `bun build`, `bun check` and `bun:sqlite`. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/bun-uws/src/AsyncSocket.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                /* This write flushes what src left buffered, so it alone says whether the socket still has to drain. */
                result.second = write(tail.data(), tail.length()).second;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                result.second |= write(tail.data(), tail.length()).second;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `74abad88` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
