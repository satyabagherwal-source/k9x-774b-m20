# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T00:56:45.470Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T00:56:45.470Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `a2ad925a`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T00:56:26.825Z  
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
> **Harvest Timestamp**: 2026-12-09T00:56:26.817Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97385 stars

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
- **Issue #50221** (2026-12-08): **Linux x64 glibc: Bun 1.4.5 fails to load bunfig with StackOverflow under Landlock confinement**
  *Symptoms*: ### What version of Bun is running?  _No response_  ### What platform is your computer?  _No response_  ### What steps can reproduce the bug?  ### Environment  - Bun: v1.4.5 Linux x64 glibc baseline - OS: Ubuntu 24.04 / WSL2 - Kernel: 6.18.58.1 - Landlock ABI: 7  ### Observed behavior  Bun reports its version successfully but fails to load a verified bunfig.toml with:  `StackOverflow: failed to load bunfig`  The failure persists across two Ubuntu environments and with stack limits of 8 MiB and 32 MiB.  ### Diagnostic results  Before Landlock:  - pthread_getattr_np: 0 - pthread_attr_getstack: 0 - Stack bounds available: true - /proc/self/maps: OPENED  After Landlock:  - pthread_getattr_np: 13 (EACCES) - Stack bounds available: false - /proc/self/maps: EACCES  The bounded diagnostic completed successfully without executing Bun. All existing isolation controls remained active.  ### Expected behavior  Bun should either initialize valid stack bounds safely or report the actual initialization failure rather than a misleading configuration StackOverflow.  ### Maintainer assistance requested  Could you confirm whether the Linux glibc stack initialization path in Bun 1.4.5 explains this behavior?  Is there an existing upstream fix or supported patch release that addresses this failure while preserving stack overflow protection and the existing security boundary?  We can provide additional sanitized diagnostic evidence if required.  ### What is the expected behavior?  _No response_  ##

- **Issue #50219** (2026-12-08): **Windows: long-running Bun process accumulates committed libpas alignment padding**
  *Symptoms*: ## Summary  A long-running Happier daemon built with Bun on Windows grows to **8.40 GiB of private commit while its working set is 0.68 GiB**. Read-only inspection with matching private Bun symbols identifies **3.14 GiB of allocator-free alignment padding that is still `MEM_COMMIT`**.  This is a report about Windows **commit charge**, which consumes RAM/page-file backing capacity, rather than just resident memory. Windows Resource Exhaustion Detector repeatedly reported the process among the largest commit consumers.  ## Environment and reproduction status  - Bun **1.3.12**, embedded in a compiled Happier executable; verified from the loaded image's product/file version and matching `bun-profile.pdb` private symbols. - Windows **10, build 19045, x64**. - Happier CLI **0.2.21-local.2**, desktop **0.2.27**. The large allocation belongs to the background daemon, not the desktop WebView. - Long-running daemon with multiple Codex sessions. The daemon remained running throughout the measurements; it was not restarted or subjected to forced GC. - **No minimal standalone Bun reproducer yet. Latest Bun has not been tested.** This report provides allocator-level evidence from the affected process, not a claim that current Bun releases necessarily reproduce it.  The observed workflow is to run the daemon and connected coding sessions over an extended period. The exact application operation responsible for accumulating mappings has not been isolated.  ## Observed commit growth  Windows e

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

### Incident Patch 1: `81c4a351` (2026-12-08)
**Commit Message**: Fix operator new with a small alignment returning null to system libraries on macOS (#49416)

### Problem
- On macOS a system framework aborts inside Bun with `LLVM ERROR: out of
memory`, then `panic: abort() called`. The stack is
`llvm::DenseMap::grow`, `llvm::allocate_buffer`,
`llvm::report_bad_alloc_error`. A MetalFX temporal scaler or a load of
Homebrew's `libLLVM.dylib` triggers it. Bun 1.4.5 is not affected.
- The cause is the aligned `operator new` at
`src/jsc/bindings/MimallocOverrideDarwin.cpp:205`. For a caller outside
the executable it passes the alignment to `malloc_zone_memalign`
unchanged, which returns null below `sizeof(void*)`.
- `llvm::allocate_buffer` (LLVM 20 to 23) calls `operator new(size,
std::align_val_t(alignof(Bucket)), std::nothrow)`. The alignment is 4
for a `DenseMap` of ints.

### Fix
- Raise the alignment to `sizeof(void*)` in one helper for the four
aligned forms. libc++ does the same.
- The two throwing forms fell back to a mimalloc block. They now return
a block of the system allocator.
- Verified on macOS CI: `test/napi/addon-allocations.test.ts` and a
`libLLVM.dylib` load in `test/js/bun/util/system-library-calls.test.ts`.
Both fail on main (#494

**File**: `src/jsc/bindings/MimallocOverrideDarwin.cpp` (modified, +10/-4)
```diff
@@ -58,6 +58,12 @@ NEVER_INLINE void* moveSystemBlock(void* block, size_t newSize)
     return result;
 }
 
+// malloc_zone_memalign returns null for an alignment below sizeof(void*), which llvm::allocate_buffer passes.
+ALWAYS_INLINE void* allocateAlignedSystemBlock(size_t size, std::align_val_t alignment)
+{
+    return malloc_zone_memalign(malloc_default_zone(), std::max(static_cast<size_t>(alignment), sizeof(void*)), size);
+}
+
 // Where the executable's code is: it starts with the Mach-O header. `bun build --compile --trim` removes unused code and
 // keeps the rest at its address, which splits the code into several segments. Another image can be mapped into a gap
 // between them, so gapEdges records where each gap starts and ends, as ascending offsets from the header.
@@ -186,30 +192,30 @@ BUN_OPERATOR_NEW operator new(size_t size, std::align_val_t alignment)
 {
     if (BUN_CALLED_FROM_EXECUTABLE) [[likely]]
         return mi_new_aligned(size, static_cast<size_t>(alignment));
-    void* block = malloc_zone_memalign(malloc_default_zone(), static_cast<size_t>(alignment), size);
+    void* block = allocateAlignedSystemBlock(size, alignment);
     return block ? block : mi_new_aligned(size, static_cast<size_t>(alignment));
 }
 
 BUN_OPERATOR_NEW operator new[](size_t size, std::align_val_t alignment)
 {
     if (BUN_CALLED_FROM_EXECUTABLE) [[likely]]
         return mi_new_aligned(size, static_cast<size_t>(alignment));
-    void* block = malloc_zone_memalign(malloc_default_zone(), static_cast<size_t>(alignment), size);
+    void* block = allocateAlignedSystemBlock(size, alignment);
     return block ? block : mi_new_aligned(size, static_cast<size_t>(alignment));
 }
 
 BUN_OPERATOR_NEW operator new(size_t size, std::align_val_t alignment, const std::nothrow_t&) noexcept
 {
     if (BUN_CALLED_FROM_EXECUTABLE) [[likely]]
         return mi_new_aligned_nothrow(size, static_cast<size_t>(alignment));
-    return malloc_zone_memalign(malloc_default_zone(), static_cast<size_t>(alignment), size);
+    return allocateAlignedSystemBlock(size, alignment);
 }
 
 BUN_OPERATOR_NEW operator new[](size_t size, std::align_val_t alignment, const std::nothrow_t&) noexcept
 {
     if (BUN_CALLED_FROM_EXECUTABLE) [[likely]]
         return mi_new_aligned_nothrow(size, static_cast<size_t>(alignment));
-    return malloc_zone_memalign(malloc_default_zone(), static_cast<size_t>(alignment), size);
+    return allocateAlignedSystemBlock(size, alignment);
 }
 
 #undef BUN_CALLED_FROM_EXECUTABLE
```

**File**: `test/js/bun/util/system-library-calls.test.ts` (modified, +28/-1)
```diff
@@ -1,13 +1,19 @@
 import { describe, expect, test } from "bun:test";
-import { bunEnv, bunExe, isASAN, isDebug, isMacOS, strictSystemAllocatorEnv } from "harness";
+import { existsSync } from "fs";
+import { bunEnv, bunExe, isArm64, isASAN, isDebug, isMacOS, strictSystemAllocatorEnv } from "harness";
 import { join } from "path";
+import { pins } from "../../../../scripts/build/ci-images/spec.ts";
 import { groups } from "./system-library-calls-fixture";
 
 const fixture = join(import.meta.dir, "system-library-calls-fixture.ts");
 const divisor = isDebug || isASAN ? "10" : "1";
 // The frameworks behind these write logs of their own to stdout and stderr.
 const logsOnMacOS = ["images", "web views", "secrets"];
 const complaint = /malloc|alloc|freed|corrupt|panic|crash|abort|signal|fault/i;
+// Homebrew's LLVM, which builds Bun on macOS. The static initializers of LLVM 23 call
+// operator new(size, std::align_val_t(4), std::nothrow), and LLVM aborts with "LLVM ERROR: out of memory" on null.
+const libLLVM = `${isArm64 ? "/opt/homebrew" : "/usr/local"}/opt/llvm@${pins.llvm.version.split(".")[0]}/lib/libLLVM.dylib`;
+const hasLLVM = isMacOS && existsSync(libLLVM);
 
 describe.each([
   ["the system allocator as it is", { MallocDebugReport: "crash" }],
@@ -47,4 +53,25 @@ describe.each([
     },
     180_000,
   );
+
+  test.concurrent.skipIf(!hasLLVM)("a library that calls operator new with an alignment of 4 loads", async () => {
+    await using child = Bun.spawn({
+      cmd: [
+        bunExe(),
+        "-e",
+        `require("bun:ffi").dlopen(process.argv[1], { LLVMContextCreate: { returns: "ptr" } }); console.log("done");`,
+        libLLVM,
+      ],
+      env: { ...bunEnv, ...env },
+      stdout: "pipe",
+      stderr: "pipe",
+    });
+    const [stdout, stderr, exitCode] = await Promise.all([child.stdout.text(), child.stderr.text(), child.exited]);
+    expect({ stdout, stderr, exitCode, signalCode: child.signalCode }).toEqual({
+      stdout: "done\n",
+      stderr: "",
+      exitCode: 0,
+      signalCode: null,
+    });
+  });
 });
```

**File**: `test/napi/addon-allocations/addon.cpp` (modified, +56/-2)
```diff
@@ -23,6 +23,10 @@
 #include <unistd.h>
 #include <vector>
 
+#ifdef __APPLE__
+#include <malloc/malloc.h>
+#endif
+
 namespace {
 
 void writeLine(int fd, const char* first, const char* second)
@@ -33,11 +37,28 @@ void writeLine(int fd, const char* first, const char* second)
     static_cast<void>(written);
 }
 
-void reportDamage(const char* owner, const char* kind)
+void reportBlock(const char* owner, const char* kind, const char* fault)
 {
     char line[256];
     snprintf(line, sizeof(line), "%s: the block from %s", owner, kind);
-    writeLine(2, line, " does not hold the bytes that were written to it");
+    writeLine(2, line, fault);
+}
+
+void reportDamage(const char* owner, const char* kind)
+{
+    reportBlock(owner, kind, " does not hold the bytes that were written to it");
+}
+
+// On macOS the runtime's operator new serves the whole process, and an addon has to get a block of the system allocator
+// from it. That allocator knows the size of its own blocks and of no others.
+bool systemAllocatorOwns(const void* block)
+{
+#ifdef __APPLE__
+    return malloc_size(block) > 0;
+#else
+    static_cast<void>(block);
+    return true;
+#endif
 }
 
 void announceRelease(const char* place) { writeLine(1, "released by ", place); }
@@ -138,6 +159,15 @@ class Blocks {
         for (int i = 0; i < 3; i++)
             fill(m_alignedNewArray[i].bytes, sizeof(Aligned::bytes), seed + i);
 
+        m_smallAlignment[0] = ::operator new(m_size, smallAlignment);
+        m_smallAlignment[1] = ::operator new[](m_size, smallAlignment);
+        m_smallAlignment[2] = ::operator new(m_size, smallAlignment, std::nothrow);
+        m_smallAlignment[3] = ::operator new[](m_size, smallAlignment, std::nothrow);
+        for (void* block : m_smallAlignment) {
+            if (block)
+                fill(block, m_size, seed);
+        }
+
         // Members of std::string that the C++ library defines out of line.
         m_string.clear();
         m_string.shrink_to_fit();
@@ -223,6 +253,26 @@ class Blocks {
         check(!(reinterpret_cast<uintptr_t>(m_alignedNewArray) % 128) && holds(m_alignedNewArray[2].bytes, sizeof(Aligned::bytes), seed + 2), "aligned new[]");
         delete[] m_alignedNewArray;
 
+        static const char* const smallAlignmentKinds[] = {
+            "operator new with an alignment of 4",
+            "operator new[] with an alignment of 4",
+            "operator new (std::nothrow) with an alignment of 4",
+            "operator new[] (std::nothrow) with an alignment of 4",
+        };
+        for (size_t i = 0; i < std::size(m_smallAlignment); i++) {
+            void* block = m_smallAlignment[i];
+            if (!block)
+                reportBlock(m_owner, smallAlignmentKinds[i], " is null");
+            else if (!systemAllocatorOwns(block))
+                reportBlock(m_owner, smallAlignmentKinds[i], " is not the system allocator's");
+            else
+                check(holds(block, m_size, seed), smallAlignmentKinds[i]);
+        }
+        ::operator delete(m_smallAlignment[0], smallAlignment);
+        ::operator delete[](m_smallAlignment[1], smallAlignment);
+        ::operator delete(m_smallAlignment[2], smallAlignment);
+        ::operator delete[](m_smallAlignment[3], smallAlignment);
+
         check(m_string.size() == m_stringLength && !m_string.compare(0, m_text.size(), m_text), "std::string");
         std::string().swap(m_string);
         check(m_strings.size() == 40 && m_strings[39] == makeText(39 * 9, seed) + "39", "std::vector<std::string>");
@@ -246,6 +296,9 @@ class Blocks {
 
 private:
     static constexpr size_t largeSize = 3 * 1024 * 1024 + 100;
+    // What llvm::allocate_buffer passes for the buckets of a DenseMap of ints. operator new takes an alignment below
+    // sizeof(void*), and posix_memalign and malloc_zone_memalign refuse one.
+    static constexpr std::align_val_t smallAlignment { 4 };
 
     static bool isZero(const void* block, size_t size)
     {
@@ -287,6 +340,7 @@ class Blocks {
     unsigned char* m_nothrowNew = nullptr;
     Aligned* m_alignedNew = nullptr;
     Aligned* m_alignedNewArray = nullptr;
+    void* m_smallAlignment[4] = {};
     std::string m_text;
     std::string m_string;
     std::string m_streamed;
```

---

### Incident Patch 2: `707db323` (2026-12-09)
**Commit Message**: bun check: smaller, faster with threads, and fixes for a crash and a hang (#50280)

`bun check` gets about 400 KB smaller, faster with several threads, and
no longer crashes or hangs on two kinds of broken files.

## Summary
- **Threads:** since #49934, checking 1,000 generated files with 8
threads took 6% more instructions. Now it's 0.2% more than before it.
- **Size:** the type checker's parser is compiled twice instead of three
times, and several generic functions once instead of once per type.
- **Crash and hang:** #49934 made `bun check` crash on some unfinished
files with a top-level `await`, and hang on files that import a missing
name from each other twice.
- **Quadratic time:** rings of functions with loops and classes with
many private names no longer take it. `Exclude`, `Extract` and `Omit` of
large unions are faster too.
- **Errors:** a name that isn't declared is always reported, even if
TypeScript happens to lose it in another error's message. A misspelled
method on services that share a context is reported again.

## Test plan
New and changed tests in `test/cli/check` and
`src/sema/check/task_tests.rs`, run by CI. The size and the instructions
were measured on earlie

**File**: `src/format/CLAUDE.md` (modified, +1/-1)
```diff
@@ -240,7 +240,7 @@ The algorithm is Prettier's, not oxc's. Before printing starts, every comment is
 | the parser    | the enclosing, preceding and following node                                                                                                                 |
 
 - The parser finds the three nodes while it parses (`src/sema/parser/parser/comments.rs`). Each time a node is finished, its range is compared with the closest comments that are still pending. Nothing walks the tree afterwards.
-- This only happens with `Options::attach_comments`, which only the formatter sets. The hooks are behind the parameter `COMMENTS` of the `Parser`, so `bun lint` and `bun check` run a parser that is compiled without them. One comparison per node was 0.1% of the instructions of `bun check` on vscode.
+- This only happens with `Options::attach_comments`, which only the formatter sets. The hooks are behind the parameter `GENERAL` of the `Parser`, so `bun lint` and `bun check` run a parser that is compiled without them. One comparison per node was 0.1% of the instructions of `bun check` on vscode.
 - `bun_lint::ast::comments::Comment<'a>` is the handle to the record, `Copy` like `Expr<'a>`.
 - The formatter stores only what it decides itself, by comment id (`js/comments.rs`): placement and marker, the table from a node to its comment ids (`js/owners.rs`), and one "printed" bit.
 - `hir::File::detached_semicolons` lists each `;` that ends a statement but does not directly follow the previous token. `File::without_semicolon(span)` uses it to give Prettier's `locEnd` without looking at the text. It is recorded with `attach_comments` too.
```

**File**: `src/sema/check/call.rs` (modified, +3/-4)
```diff
@@ -1941,7 +1941,7 @@ impl<'p, 's> Checker<'p, 's> {
             if !s.type_args.is_empty() || !self.has_correct_arity(s, candidate, &params) {
                 return None;
             }
-            if !self.is_signature_applicable(s, candidate, relation, CheckMode::empty(), false) {
+            if !self.is_signature_applicable(s, candidate, relation, CheckMode::empty(), None) {
                 s.candidates_for_argument_error.push(candidate);
                 return None;
             }
@@ -1994,8 +1994,7 @@ impl<'p, 's> Checker<'p, 's> {
                     }
                 }
             }
-            if !self.is_signature_applicable(s, check_candidate, relation, s.arg_check_mode, false)
-            {
+            if !self.is_signature_applicable(s, check_candidate, relation, s.arg_check_mode, None) {
                 s.candidates_for_argument_error.push(check_candidate);
                 continue;
             }
@@ -2022,7 +2021,7 @@ impl<'p, 's> Checker<'p, 's> {
                     check_candidate,
                     relation,
                     CheckMode::empty(),
-                    false,
+                    None,
                 ) {
                     s.candidates_for_argument_error.push(check_candidate);
                     continue;
```

**File**: `src/sema/check/check_source_file.rs` (modified, +5/-5)
```diff
@@ -126,10 +126,10 @@ impl<'s> Checker<'_, 's> {
             .flat_map(|&tag| index.of(tag).iter().copied())
             .filter(|&e| (self.p.deferred_nodes.get(&self.task, &(file, e))).is_some())
             .collect();
-        for e in self.nodes_of_later_visits_found_earlier(file) {
-            if !earlier.contains(&e) {
-                earlier.push(e);
-            }
+        let found = self.nodes_of_later_visits_found_earlier(file);
+        if !found.is_empty() {
+            let known: crate::util::FxHashSet<ExprId> = earlier.iter().copied().collect();
+            earlier.extend(found.into_iter().filter(|e| !known.contains(e)));
         }
         earlier.shared_sort_unstable_by_key(|&e| hir[e].pos);
         for e in earlier {
@@ -375,7 +375,7 @@ impl<'s> Checker<'_, 's> {
         if (self.task.file).is_none_or(|visited| files.rank_of_file(visited) < rank) {
             (self.p.deferred_nodes).insert(&self.task, (file, e), (), Stored::new());
         } else if !self.is_checked_for_good(file) {
-            self.nodes_deferred_in_earlier_files.push((file, e));
+            self.nodes_deferred_in_earlier_files.insert((file, e));
         }
     }
 
```

**File**: `src/sema/check/commit.rs` (modified, +16/-8)
```diff
@@ -790,6 +790,10 @@ impl<'s> Program<'s> {
         let mut table = claims.table.lock();
         {
             let mut serial = self.serial_variances.lock();
+            // If another task has measured one of them differently, those that depend on it are different too.
+            let conflicts =
+                |&(sym, own): &(Sym, &[u8])| serial.get(&sym).is_some_and(|it| *it != own);
+            let may_share = may_share && !measured.iter().any(conflicts);
             for &(sym, variances) in measured {
                 match serial.get(&sym) {
                     Some(&first) if first == variances => {}
@@ -974,13 +978,16 @@ impl<'s> Checker<'_, 's> {
         let hidden_since = numbers.hidden_since.lock().get(&file.0).copied();
         let (ranks, began) = (numbers.ranks.lock(), numbers.began.lock());
         let seen = ranks.len().min(view.snapshot_of(file) as usize + 1);
-        let is_found = |commit: u32| {
-            (commit as usize + 1..seen).any(|at| {
-                may_reach(ranks[at]) && hidden_since.is_none_or(|hidden| began[at] <= hidden)
-            })
+        let is_reached = |at: usize| {
+            may_reach(ranks[at]) && hidden_since.is_none_or(|hidden| began[at] <= hidden)
+        };
+        let first = noted.values().map(|&commit| commit as usize + 1).min();
+        let mut later = first.unwrap_or(seen)..seen;
+        let Some(last) = later.rfind(|&at| is_reached(at)) else {
+            return Vec::new();
         };
-        let found = noted.iter().filter(|&&(_, commit)| is_found(commit));
-        found.map(|it| it.0).collect()
+        let found = noted.iter().filter(|it| (*it.1 as usize) < last);
+        found.map(|it| *it.0).collect()
     }
 
     /// True if no task can report another error in a type of `file`, which only `file` and the files that import it can
@@ -1427,8 +1434,9 @@ impl<'s> Checker<'_, 's> {
         }
         if !self.nodes_deferred_in_earlier_files.is_empty() {
             let mut noted = p.nodes_deferred_by_later_files.lock();
-            for (file, e) in self.nodes_deferred_in_earlier_files.drain(..) {
-                noted.entry(file).or_default().push((e, number));
+            for (file, e) in self.nodes_deferred_in_earlier_files.drain() {
+                let first = noted.entry(file).or_default().entry(e).or_insert(number);
+                *first = number.min(*first);
             }
         }
         p.commits.numbers.ranks.lock().push(rank);
```

**File**: `src/sema/check/context.rs` (modified, +2/-2)
```diff
@@ -2544,8 +2544,8 @@ impl<'p, 's> Checker<'p, 's> {
 
     #[inline]
     pub(super) fn takes_context(&self, file: FileId, func: FnId) -> Option<ExprId> {
-        let f = &self.hir(file)[func];
-        match (f.kind, self.bound(file).fns[func.idx()].owner) {
+        let trees = self.trees_of_any_file(file);
+        match (trees.hir[func].kind, trees.bound.fns[func.idx()].owner) {
             (FnKind::Expr | FnKind::Arrow | FnKind::Method, FnOwner::Expr(owner)) => Some(owner),
             _ => None,
         }
```

**File**: `src/sema/check/decl.rs` (modified, +15/-8)
```diff
@@ -3106,7 +3106,7 @@ impl<'p, 's> Checker<'p, 's> {
             self.taint_from(pushed_at);
         }
         if in_flow_loop {
-            self.quick_initializers.pop();
+            self.pop_quick_initializer();
         }
         if let Some(raw) = provisional {
             return TypeId(raw as u32);
@@ -3572,7 +3572,7 @@ impl<'p, 's> Checker<'p, 's> {
                 let resolutions = self.resolutions_below_type_node();
                 self.quick_initializers.push(resolutions);
                 let narrowed = self.type_of_expr(file, expr);
-                self.quick_initializers.pop();
+                self.pop_quick_initializer();
                 let narrowed = self.get_widened_type(narrowed);
                 // `checkPropertyAccessExpressionOrQualifiedName`: the missing name of `typeof a.`
                 // doesn't resolve to a property, so the result is the error type.
@@ -4693,7 +4693,11 @@ impl<'p, 's> Checker<'p, 's> {
             SigData::Synth(SynthSig { type_params, .. }) => return List::Permanent(type_params),
             SigData::WithReturn { sig: inner, .. } => return self.sig_type_params(*inner),
             // Most functions have none.
-            SigData::Decl { file, func, .. } if self.hir(*file)[*func].type_params.is_empty() => {
+            SigData::Decl { file, func, .. }
+                if self.trees_of_any_file(*file).hir[*func]
+                    .type_params
+                    .is_empty() =>
+            {
                 // `assignContextualParameterTypes`: `sig.typeParameters = context.typeParameters`
                 // It isn't final until the function is checked, so it isn't cached.
                 return match self.takes_context(*file, *func) {
@@ -5064,7 +5068,9 @@ impl<'p, 's> Checker<'p, 's> {
     ) {
         let (file, func, mapper) = match *self.types().sig(sig) {
             SigData::Decl { file, func, mapper }
-                if !self.hir(file)[func].type_params.is_empty() =>
+                if !self.trees_of_any_file(file).hir[func]
+                    .type_params
+                    .is_empty() =>
             {
                 (file, func, mapper)
             }
@@ -5172,7 +5178,7 @@ impl<'p, 's> Checker<'p, 's> {
         count: usize,
         (file, func, mapper): (FileId, FnId, MapperId),
     ) -> List<'p, SigParam> {
-        let trees = self.module_trees(file);
+        let trees = self.trees_of_any_file(file);
         let may_infer = trees.bound.fns[func.idx()].may_infer_parameter_types;
         let (count, is_counted) = match count {
             TO_COUNT if may_infer && self.has_type_to_request(file, func) => (0, true),
@@ -5917,7 +5923,8 @@ impl<'p, 's> Checker<'p, 's> {
             SigData::Decl { file, func, mapper } => (file, func, mapper),
             _ => return None,
         };
-        let declaration = &self.hir(file)[func];
+        let trees = self.trees_of_any_file(file);
+        let declaration = &trees.hir[func];
         if declaration.this_param.is_some() {
             let this_parameter = declaration.this_param;
             let declared = self.type_of_this_parameter(file, func);
@@ -5951,7 +5958,7 @@ impl<'p, 's> Checker<'p, 's> {
             let declared_by = self.sig_of_fn(of, other);
             return Some((self.instantiate(declared, mapper), declared_by));
         }
-        let takes_one_from_context = match self.bound(file).fns[func.idx()].owner {
+        let takes_one_from_context = match trees.bound.fns[func.idx()].owner {
             crate::bind::FnOwner::Expr(owner) => self.is_context_sensitive(file, owner),
             _ => false,
         };
@@ -5994,7 +6001,7 @@ impl<'p, 's> Checker<'p, 's> {
             SigData::Decl { file, func, mapper } => (file, func, mapper),
             _ => return None,
         };
-        let hir = self.hir(file);
+        let hir = &self.trees_of_any_file(file).hir;
         let f = &hir[func];
         if f.ret.is_none() {
             return self.inferred_predicate(file, func).map(|mut p| {
```

**File**: `src/sema/check/errors.rs` (modified, +12/-110)
```diff
@@ -354,9 +354,7 @@ impl Checker<'_, '_> {
         self.aliases_of_properties.0 = FileId(u32::MAX);
         self.find_left_out_ranges(file);
         self.clear_dead_code_ranges();
-        self.unknown_symbols.clear();
         self.discards_errors_of_export_equals = None;
-        self.functions_marked_in_messages.clear();
         self.aliases_looked_up.clear();
         self.alias_targets_reported.clear();
         self.signatures_resolved_with_errors_discarded.clear();
@@ -1606,10 +1604,9 @@ impl Checker<'_, '_> {
 
     // ───────────────────────────── unresolved names ─────────────────────────────
 
-    /// `getResolvedSymbol`, where `resolveName` finds nothing for the identifier `e`. The error is created on the first
-    /// call, so that call's state determines whether `addDiagnostic` discards it. For an identifier in another file
-    /// that would depend on the order of the checks, so that file's `check_file` decides, unless the check of an earlier file
-    /// got to it first and discarded it (`Program::errors_met_by_earlier_files`).
+    /// `getResolvedSymbol`, where `resolveName` finds nothing for the identifier `e`. The check of the file that `e` is in
+    /// always reports it. TypeScript 7.0 reports it on the first call, and loses it if that's while a type is printed two
+    /// messages deep.
     pub(super) fn note_unresolved_identifier(&mut self, file: FileId, e: ExprId, name: Atom) {
         // `checkExportAssignment` doesn't check the expression if the statement is misplaced.
         let (hir, bound) = (self.hir(file), self.bound(file));
@@ -1624,25 +1621,18 @@ impl Checker<'_, '_> {
         }
         self.keep_unreached_jsdoc_until_checked(file, hir[e].pos);
         self.note_look_for_identifier(file, e, name);
-        if self.task.file == Some(file) {
-            let is_discarded = self.serialization_level >= MAX_SERIALIZATION_LEVEL;
-            let key = (file, hir[e].pos);
-            let is_discarded = is_discarded || self.was_discarded_by_earlier_file(key);
-            if *self.unknown_symbols.entry(e).or_insert(is_discarded) {
-                // The check of an earlier file may have printed this type, and then this one doesn't get here.
-                self.discard_task_unless_first();
-                return;
-            }
-        } else {
+        if self.task.file != Some(file) {
             self.note_error_in(file);
-            self.note_error_met_in_later_file(file, hir[e].pos);
             // `checkWithStatement` doesn't check the body, so that file's `check_file` only evaluates `e` if it's told.
             if hir.is_in_with(hir[e].pos) {
                 (self.p.deferred_nodes).insert(&self.task, (file, e), (), Stored::new());
             }
         }
         self.unresolved_identifiers.push((file, e, name));
-        self.resolve_aliases_in_reach(file, e, name);
+        // Inside two messages, the errors of the aliases would be discarded.
+        if self.serialization_level < MAX_SERIALIZATION_LEVEL {
+            self.resolve_aliases_in_reach(file, e, name);
+        }
     }
 
     /// `getSuggestedSymbolForNonexistentSymbol` resolves the aliases in reach of the identifier `e`, while the query
@@ -2116,7 +2106,7 @@ impl Checker<'_, '_> {
             && !self.was_discarded_by_earlier_file((file, hir[e].pos))
     }
 
-    /// True if the check of an earlier file got to an unresolved identifier first, and discarded the error.
+    /// True if the check of an earlier file got to the error at this position first, and discarded it.
     #[cold]
     pub(super) fn was_discarded_by_earlier_file(&self, name: (FileId, u32)) -> bool {
         let met = self
@@ -2129,9 +2119,9 @@ impl Checker<'_, '_> {
             .is_some_and(|it| it.1)
     }
 
-    /// Records how the check of an earlier file gets to an error at `pos` in `file`: an unresolved identifier, or an error
-    /// in a JSDoc type that `checkSourceFile` doesn't reach. tsc drops the error if it gets there two messages deep, and
-    /// the check of `file` then doesn't report it.
+    /// Records how the check of an earlier file gets to an error at `pos` in `file`: a misplaced `export =` of a name that
+    /// isn't found, or an error in a JSDoc type that `checkSourceFile` doesn't reach. tsc drops the error if it gets there
+    /// two messages deep, and the check of `file` then doesn't report it.
     #[cold]
     pub(super) fn note_error_met_in_later_file(&mut self, file: FileId, pos: u32) {
         let ranks = |f: FileId| self.p.files.rank_of_file(f);
@@ -2433,7 +2423,6 @@ impl Checker<'_, '_> {
             if let ExprKind::Ident(name) = hir[e].kind
                 && is_never_checked(self, e)
                 && bound.get_assignment_target_kind(hir, e) != AssignmentKind::None
-                && self.unknown_symbols.get(&e) != Some(&true)
                 && matches!(self.resolve_identifier(file, e, name, true), Ok(None))
                 && !(name == known::arguments && bou
```

**File**: `src/sema/check/errors_access.rs` (modified, +26/-1)
```diff
@@ -746,7 +746,8 @@ impl<'p> Checker<'p, '_> {
         member: MemberId,
         name: Atom,
     ) -> Option<(FileId, u32)> {
-        let (hir, bound) = (self.hir(file), self.bound(file));
+        let trees = self.trees_of_any_file(file);
+        let (hir, bound) = (&trees.hir, &trees.bound);
         let type_params = match bound.member_owner[member.idx()] {
             MemberOwner::Class(c) => hir[c].type_params,
             MemberOwner::Interface(i) => hir[i].type_params,
@@ -1200,6 +1201,10 @@ impl<'p> Checker<'p, '_> {
     ) -> Option<(ClassId, MemberId)> {
         let hir = self.hir(file);
         let &class = self.bound(file).private_class.get(&e)?;
+        const FEW_MEMBERS: usize = 32;
+        if hir[class].members.len() > FEW_MEMBERS {
+            return Some((class, self.private_member(file, class, name)?));
+        }
         let declared = |is_static: bool| {
             hir[class].members.iter().find(|&m| {
                 hir[m].key == PropKey::Private(name)
@@ -1209,6 +1214,26 @@ impl<'p> Checker<'p, '_> {
         Some((class, declared(false).or_else(|| declared(true))?))
     }
 
+    /// The member of `class` that `this.#name` refers to.
+    fn private_member(&self, file: FileId, class: ClassId, name: Atom) -> Option<MemberId> {
+        let mut known = self.private_members.borrow_mut();
+        if known.0 != Some((file, class)) {
+            let hir = self.hir(file);
+            known.0 = Some((file, class));
+            known.1.clear();
+            for is_static in [true, false] {
+                for m in hir[class].members.iter().rev() {
+                    if let PropKey::Private(name) = hir[m].key
+                        && hir[m].flags.contains(Flags::STATIC) == is_static
+                    {
+                        known.1.insert(name, m);
+                    }
+                }
+            }
+        }
+        known.1.get(&name).copied()
+    }
+
     /// The class that declares the first property of `ty` whose private name has the same source text as `name`.
     fn class_of_private_property(&mut self, ty: TypeId, name: Atom) -> Option<(FileId, ClassId)> {
         let ty = self.apparent_type(ty);
```

---

### Incident Patch 3: `276e4a58` (2026-12-07)
**Commit Message**: build: track generator reads, write-free configure, pinned Mac SDK (#50138)

### What does this PR do?

Three improvements to the build.

- **Generators rerun when a file they read changes.** Editing a shared
helper left generated code stale. `report-reads.ts` loads in front of
each generator and lists what it read, as a compiler does with `-MD`. It
does not see child processes or `Bun.Glob`.
- **Configure writes nothing.** `-t` and `-n` take no lock, so they
answer during a running build.
- **Release builds on a Mac take the pinned SDK (26.5) when the
installed one is newer.** The link warned wherever it differed from the
prebuilt WebKit's. If 26.5 is not installed, the build downloads it from
Apple once (60 MB) and accepts its license, as cross builds do. If that
fails, it uses the installed one. `MACOS_SDK_PATH` overrides.

Cost: a new non-source file in `src/`, `src/runtime`, `src/js` or
`src/jsc/bindings` reruns generators once (7–11 s).

### How did you verify your code works?

- Against main, in 13 configurations, only the generators' commands
differ. The rewritten generators' output is byte-identical.
- `strace` shows no writes from `-t` or `-n`.
- A cold build under Node r

**File**: `CONTRIBUTING.md` (modified, +8/-0)
```diff
@@ -349,6 +349,14 @@ If you see this error when compiling, run:
 $ xcode-select --install
 ```
 
+### macOS release builds download an SDK
+
+A release build links with WebKit's LLVM bitcode, which names the macOS SDK it was compiled against. If your SDK is newer, the build downloads that version from Apple once (about 60 MB, needs `xz`), because the link warns wherever the two versions meet. To use your own:
+
+```bash
+$ export MACOS_SDK_PATH=$(xcrun --show-sdk-path)
+```
+
 ### Cannot find `libatomic.a`
 
 Bun defaults to linking `libatomic` statically, as not all systems have it. If you are building on a distro that does not have a static libatomic available, you can run the following command to enable dynamic linking:
```

**File**: `docs/project/contributing.mdx` (modified, +8/-0)
```diff
@@ -353,6 +353,14 @@ If you see this error when compiling, run:
 xcode-select --install
 ```
 
+### macOS release builds download an SDK
+
+A release build links with WebKit's LLVM bitcode, which names the macOS SDK it was compiled against. If your SDK is newer, the build downloads that version from Apple once (about 60 MB, needs `xz`), because the link warns wherever the two versions meet. To use your own:
+
+```bash
+export MACOS_SDK_PATH=$(xcrun --show-sdk-path)
+```
+
 ### Cannot find `libatomic.a`
 
 Bun defaults to linking `libatomic` statically, as not all systems have it. If you are building on a distro that does not have a static libatomic available, enable dynamic linking with:
```

**File**: `scripts/build.ts` (modified, +32/-38)
```diff
@@ -23,7 +23,7 @@
  */
 
 import { spawnSync } from "node:child_process";
-import { existsSync, readFileSync, writeFileSync } from "node:fs";
+import { existsSync, writeFileSync } from "node:fs";
 import { availableParallelism, constants } from "node:os";
 import { join, relative } from "node:path";
 import { validateBunConfig } from "./build/bun.ts";
@@ -44,12 +44,12 @@ import {
   configure,
   configureCodegen,
   modeOf,
-  optionsOf,
+  provision,
+  summaryFiles,
   type ConfigureInput,
 } from "./build/configure.ts";
 import { BuildError } from "./build/error.ts";
 import { build } from "./build/execute.ts";
-import { writeIfChanged } from "./build/fs.ts";
 import type { Graph } from "./build/graph.ts";
 import { inspector } from "./build/inspect.ts";
 import { lockBuildDir } from "./build/lock.ts";
@@ -93,27 +93,15 @@ async function main(): Promise<void> {
   const configureOnly = args.configureOnly || inspect !== undefined;
   // Only the build's commands use the network, and behind a silent-drop
   // firewall the probe takes its whole 2s.
-  if (!configureOnly) {
+  if (!configureOnly && !args.dryRun) {
     await maybeBypassProxyForCratesIo();
   }
 
   const input: ConfigureInput = { profile: args.profile, overrides: args.overrides };
-  const optionsFile = (cfg: { buildDir: string }) => join(cfg.buildDir, ".options");
-  // To answer, it would be configured with these, and the next build would have that to undo.
-  const refuseOtherOptions = (cfg: { buildDir: string }) => {
-    if (inspect === undefined || !existsSync(optionsFile(cfg))) return;
-    const last = readFileSync(optionsFile(cfg), "utf8");
-    if (last === optionsOf(input)) return;
-    throw new BuildError(`${cfg.buildDir} was configured with other options: ${last}`, {
-      hint: "Give the same ones, in front of -t, or configure it with these: --configure-only",
-    });
-  };
-  const lock = async (cfg: { buildDir: string }) => {
-    refuseOtherOptions(cfg);
-    const unlock = await lockBuildDir(cfg.buildDir, status);
-    refuseOtherOptions(cfg);
-    return unlock;
-  };
+  // A question changes nothing, so it waits for nobody.
+  const asking = inspect !== undefined || args.dryRun;
+  const lock = async (cfg: { buildDir: string }) => (asking ? () => {} : lockBuildDir(cfg.buildDir, status));
+  const writeFiles = (graph: Graph) => (asking ? graph.unwritten() : graph.writeFiles());
 
   // Quiet mode: suppress build output unless the build fails. Enabled by
   // --quiet or automatically when positionals are present (you want to see
@@ -140,7 +128,12 @@ async function main(): Promise<void> {
       failedCommandLines: isCI,
     });
     try {
-      const exitCode = await build(first, () => (graph = again()), args.targets, { ...args, env, progress });
+      const configureAgain = () => {
+        graph = again();
+        if (!asking) graph.writeFiles();
+        return graph;
+      };
+      const exitCode = await build(first, configureAgain, args.targets, { ...args, env, progress });
       return { exitCode, output, graph };
     } catch (error) {
       if (!(error instanceof BuildError)) throw error;
@@ -158,11 +151,8 @@ async function main(): Promise<void> {
     const cfg = codegenConfigOf(input);
     const unlock = await lock(cfg);
     const graph = configureCodegen(cfg);
-    writeIfChanged(optionsFile(cfg), optionsOf(input));
-    if (inspect !== undefined) {
-      unlock();
-      return void process.stdout.write(inspect(graph));
-    }
+    if (inspect !== undefined) return void process.stdout.write(inspect(graph));
+    writeFiles(graph);
     if (!args.quiet) {
       process.stderr.write(`codegen only → ${cfg.codegenDir} (configured in ${Math.round(performance.now())}ms)\n`);
     }
@@ -172,22 +162,26 @@ async function main(): Promise<void> {
   }
 
   const lockAndConfigure = async () => {
-    const { cfg, toolchain } = configOf(input);
+    const { cfg: wanted, toolchain } = configOf(input);
     // First: it refuses a build directory that is another checkout's.
-    validateBunConfig(cfg);
-    const unlock = await lock(cfg);
-    const result = await configure(cfg, toolchain);
-    writeIfChanged(optionsFile(cfg), optionsOf(input));
-    return { ...result, cfg, unlock, env: commandEnv(result.env, cfg.windows && cfg.host.os !== "windows") };
+    validateBunConfig(wanted);
+    const unlock = await lock(wanted);
+    const cfg = asking ? wanted : await provision(wanted);
+    const result = configure(cfg, toolchain);
+    const written = writeFiles(result.graph);
+    return {
+      ...result,
+      cfg,
+      unlock,
+      env: commandEnv(result.env, cfg.windows && cfg.host.os !== "windows"),
+      changed: Object.values(summaryFiles(cfg)).some(file => written.has(file)),
+      elapsed: Math.round(performance.now()),
+    };
   };
 
-  if (inspect !== undefined) {
-    const { graph, unlock } = await lockAndConfigure();
-    unlock();
-    return void process.stdout.write(inspect(graph));
-
```

**File**: `scripts/build/CLAUDE.md` (modified, +16/-12)
```diff
@@ -30,7 +30,9 @@ The `dep` pool (depth 4) throttles concurrent fetches.
 
 ## Configure time vs build time
 
-Configure time is Phase 1 below — resolve tools, compute flags, glob sources, make the graph, write constant manifests, validate, pre-create output dirs. Build time is running the edges: turning source files into outputs.
+Configure time is Phase 1 below — resolve tools, compute flags, glob sources, make the graph, validate. Build time is running the edges: turning source files into outputs.
+
+**Configure writes nothing.** A file whose content it knows (a unified source, a manifest) is `n.file(path, content)`, and one that an earlier configuration left in the way is `n.remove(path)`. `build.ts` applies them with `graph.writeFiles()`, under the lock. That is what lets `-t` and `-n` answer while a build is running.
 
 **The smell:** if configure code calls `spawnSync` to compile something, or compares mtimes with `statSync`, it's doing `execute.ts`'s job. Make it a build edge — `n.rule()` + `n.build()`. Size doesn't matter; a 1-file compile is still a build edge.
 
@@ -69,6 +71,8 @@ Edge dependency types:
 
 **`depfile` / `showIncludes`** — the compiler says which headers it read. The list goes into the log, and each of those files is an input of the edge from then on. One that is missing reruns the edge.
 
+**`reportsReads`** — the same for a generator that bun or node runs. `report-reads.ts`, loaded in front of it, lists the modules it loaded, what it read through `node:fs` or `Bun.file()`, what `Bun.build()` bundled, and the directories it listed and found one of those under. It does not see what a child process or a worker reads, or `Bun.Glob`. A file that an edge writes still has to be an input, to be there the first time.
+
 **`earlyOutputs`** — a command can announce an output as complete while it is still running, and what reads that output starts then (a crate's `.rmeta`).
 
 **`followsFrom(file)`** — configure reads `file` to make the graph, and an edge writes it (cargo's plan, the stamp of the WebKit tarball). When that edge changes the file, configure makes the graph again and the build goes on with the new one; the commands that are running are taken over. An edge that would come out differently must wait for that edge. Call it before reading the file. A target the graph does not have is looked for again once those files are up to date.
@@ -77,13 +81,13 @@ Edge dependency types:
 
 ## What runs, and when (`execute.ts`)
 
-- **Up to date** means: `<buildDir>/.build-log` has this edge succeeding with this command (directory, environment and response file included) on files with these names, mtimes and sizes, and its outputs exist. Equal, not older: a file that goes back in time reruns its readers. What a compiler wrote (an edge with `depfile` or `showIncludes`) has to be as it left it too. Other outputs are not compared, so a generated file edited by hand stays until its generator's inputs change.
+- **Up to date** means: `<buildDir>/.build-log` has this edge succeeding with this command (directory, environment and response file included) on files with these names, mtimes and sizes, and its outputs exist. Equal, not older: a file that goes back in time reruns its readers. A directory counts by the names in it, without dotfiles and what the build puts there. What a compiler wrote (an edge with `depfile` or `showIncludes`) has to be as it left it too. Other outputs are not compared, so a generated file edited by hand stays until its generator's inputs change.
 - **It is asked when the edge could start**, after everything it waits for has run, of the files as they are then. So what a fetch or a generator writes without declaring it is seen, in the same build, by every edge ordered after it.
 - **The log is written as commands start and end**, and a start withdraws what vouched for those outputs. A build can be killed at any point. Deleting the log rebuilds everything.
 - **Order:** the longest remaining chain first, by how long each command last took (a crate up to its `.rmeta`). What the graph follows from goes before everything. With no log, as in CI, every other command counts the same; ties go by emission order.
 - **Priority:** the C and C++ compiles, and the links of the test programs, are niced, so that the Rust crate chain and bun's link do not share their cores with work that can wait.
 - **One build per build directory at a time** (`lock.ts`): a second one says so and waits, until the first exits or, without being suspended, has stopped touching the lock.
-- **What the build keeps for itself** in the build directory: `.build-log`, `.build-lock/`, `.build-clock` (touched to read the filesystem's time), `.options` and `.configured` (what it was last configured with), and each edge's `.rsp`.
+- **What the build keeps for itself** in the build directory: `.build-log`, `.build-lock/`, `.build-clock` (touched to read the filesystem's time), `.configured` (what it was last configured with
```

**File**: `scripts/build/buildOptionsRs.ts` (modified, +4/-6)
```diff
@@ -21,10 +21,9 @@
  * `cargo-config.ts` — it's a constant manifest, not a build edge.
  */
 
-import { mkdirSync } from "node:fs";
 import { resolve } from "node:path";
 import type { CodegenFields } from "./config.ts";
-import { writeIfChanged } from "./fs.ts";
+import type { Graph } from "./graph.ts";
 
 /** Rust string literal for `s`. JSON escaping is a strict subset of Rust's. */
 const rstr = (s: string): string => JSON.stringify(s);
@@ -36,7 +35,7 @@ const rstr = (s: string): string => JSON.stringify(s);
  */
 const rbstr = (s: string): string => `${JSON.stringify(s)}.as_bytes()`;
 
-export function generateBuildOptionsRs(cfg: CodegenFields): string {
+export function generateBuildOptionsRs(n: Graph, cfg: CodegenFields): string {
   const outPath = resolve(cfg.codegenDir, "build_options.rs");
   const [major, minor, patch] = cfg.version.split(".");
 
@@ -78,7 +77,6 @@ export function generateBuildOptionsRs(cfg: CodegenFields): string {
   const allow = "#[allow(dead_code, unreachable_pub, unused)]";
   const withAllow = lines.flatMap(l => (l.startsWith("pub const ") ? [allow, l] : [l]));
 
-  mkdirSync(cfg.codegenDir, { recursive: true });
-  writeIfChanged(outPath, withAllow.join("\n"));
-  return outPath;
+  if (cfg.revisionPin !== undefined && cfg.revision !== "unknown") n.file(cfg.revisionPin, cfg.revision + "\n");
+  return n.file(outPath, withAllow.join("\n"));
 }
```

**File**: `scripts/build/bun.ts` (modified, +10/-10)
```diff
@@ -35,7 +35,6 @@ import {
   usesIcuOfLinuxSystem,
   versionScriptPaths,
 } from "./flags.ts";
-import { writeIfChanged } from "./fs.ts";
 import type { Graph } from "./graph.ts";
 import { emitRust, windowsShimPath, type RustOutputs } from "./rust.ts";
 import { quote, slash } from "./shell.ts";
@@ -219,7 +218,7 @@ export function emitBun(n: Graph, cfg: Config, sources: Sources): BunOutput {
   // bun_dependency_versions.h — written at configure time, not by an edge.
   // BunProcess.cpp includes it for process.versions. writeIfNotChanged
   // semantics so bumping an unrelated dep doesn't recompile everything.
-  generateDepVersionsHeader(cfg);
+  generateDepVersionsHeader(n, cfg);
 
   const flags = computeFlags(cfg);
 
@@ -256,7 +255,7 @@ export function emitBun(n: Graph, cfg: Config, sources: Sources): BunOutput {
   // separate — those are already large single TUs and bundling them would
   // serialize work. Always called so stale bundles are pruned even with
   // --unifiedSources=false.
-  const split = generateUnifiedSources(cfg, sources.cxx);
+  const split = generateUnifiedSources(n, cfg, sources.cxx);
   const cxxSources = [...split.unified, ...split.standalone];
   const cSources = [...sources.c];
 
@@ -397,7 +396,7 @@ export function emitBun(n: Graph, cfg: Config, sources: Sources): BunOutput {
     libs: depLibs,
     lazyObjects: depLink.lazy,
     flags: ldflags,
-    implicitInputs: [...linkImplicitInputs(cfg), ...shimInputs],
+    implicitInputs: [...linkImplicitInputs(n, cfg), ...shimInputs],
     // Declare the maps the release link writes as side-products (`perf`
     // symbolication on linux; the order file tracer's symbol table on windows).
     linkerMapOutputs: linkerMapOutputs(cfg),
@@ -441,6 +440,7 @@ function emitJscPrograms(
 ): void {
   const testPrograms: string[] = [];
   for (const program of jscPrograms(cfg)) {
+    for (const [path, content] of Object.entries(program.files)) n.file(path, content);
     const orderOnlyInputs = [headersReady];
     const prefixes: Array<{ prefix: PrecompiledHeader; files: RegExp | undefined }> = [];
     for (const { header, files } of program.pch ?? []) {
@@ -635,7 +635,7 @@ function emitBinaryVerify(
   const tools = binaryVerifyTools(cfg);
   if (stamp === undefined || tools === undefined) return [];
   const spec = resolve(cfg.buildDir, `${exeName}.verify.json`);
-  writeIfChanged(spec, JSON.stringify({ name: exeName, exe, tools, expect: binaryExpectations(cfg) }, null, 2) + "\n");
+  n.file(spec, JSON.stringify({ name: exeName, exe, tools, expect: binaryExpectations(cfg) }, null, 2) + "\n");
   const q = (p: string) => quote(p, cfg.windows);
   n.rule("binary_verify", {
     command: `${cfg.jsRuntime} ${q(verifyBinaryPath)}${binaryChecksWarnOnly(cfg) ? " --warn-only" : ""} binary $spec`,
@@ -672,7 +672,7 @@ function emitStrippedVerify(n: Graph, cfg: Config, strippedExe: string | undefin
   if (strippedExe === undefined || stamp === undefined || tools === undefined || expect === undefined) return [];
   const name = "bun";
   const spec = resolve(cfg.buildDir, `${name}.verify.json`);
-  writeIfChanged(spec, JSON.stringify({ name, exe: strippedExe, tools, expect }, null, 2) + "\n");
+  n.file(spec, JSON.stringify({ name, exe: strippedExe, tools, expect }, null, 2) + "\n");
   const q = (p: string) => quote(p, cfg.windows);
   n.rule("stripped_verify", {
     command: `${cfg.jsRuntime} ${q(verifyBinaryPath)}${binaryChecksWarnOnly(cfg) ? " --warn-only" : ""} binary $spec`,
@@ -706,7 +706,7 @@ function emitShimVerify(n: Graph, cfg: Config): string[] {
   const exe = windowsShimPath(cfg);
   const stamp = resolve(cfg.buildDir, `${name}.binary-verified`);
   const spec = resolve(cfg.buildDir, `${name}.verify.json`);
-  writeIfChanged(spec, JSON.stringify({ name, exe, tools, expect: shimExpectations() }, null, 2) + "\n");
+  n.file(spec, JSON.stringify({ name, exe, tools, expect: shimExpectations() }, null, 2) + "\n");
   const q = (p: string) => quote(p, cfg.windows);
   n.rule("shim_verify", {
     command: `${cfg.jsRuntime} ${q(verifyBinaryPath)}${binaryChecksWarnOnly(cfg) ? " --warn-only" : ""} binary $spec`,
@@ -936,7 +936,7 @@ function emitWindowsResources(n: Graph, cfg: Config): string {
     .replace(/@BUN_ICO_PATH@/g, slash(ico))
     .replace(/@BUN_MANIFEST_PATH@/g, slash(manifest));
   const rcFile = resolve(cfg.buildDir, "windows-app-info.rc");
-  writeIfChanged(rcFile, rcOut);
+  n.file(rcFile, rcOut);
 
   // ─── Compile .rc → .res (build time) ───
   const resFile = resolve(cfg.buildDir, "windows-app-info.res");
@@ -963,9 +963,9 @@ function emitWindowsResources(n: Graph, cfg: Config): string {
  * (The Windows manifest is no longer a link input — it's embedded by the
  * resource compiler; see emitWindowsResources.)
  */
-function linkImplicitInputs(cfg: Config): string[] {
+function linkImplicitInputs(n: Graph, cfg: Config): string[] {
   // The ELF export list is the version scripts' `global:` blocks, written here so the 
```

**File**: `scripts/build/cargo-config.ts` (modified, +3/-6)
```diff
@@ -20,10 +20,9 @@
  * trigger a spurious rust-analyzer / cargo reanalysis.
  */
 
-import { mkdirSync } from "node:fs";
 import { resolve } from "node:path";
 import type { Config } from "./config.ts";
-import { writeIfChanged } from "./fs.ts";
+import type { Graph } from "./graph.ts";
 import { allRustTargets, rustTarget } from "./rust.ts";
 
 /** OS component of a Rust target triple (`x86_64-unknown-linux-gnu` → `"linux"`). */
@@ -64,7 +63,7 @@ function linkerFor(triple: string, cfg: Config): string {
  * doesn't take `-fuse-ld=lld`; that path is handled entirely in `rust.ts`
  * (`-C linker=<cfg.msvcLinker>` on the rustc edges).
  */
-export function generateCargoConfig(cfg: Config): string {
+export function generateCargoConfig(n: Graph, cfg: Config): string {
   const outPath = resolve(cfg.cwd, ".cargo", "config.toml");
   const host = rustTarget(cfg);
 
@@ -102,7 +101,5 @@ export function generateCargoConfig(cfg: Config): string {
   }
   lines.push("");
 
-  mkdirSync(resolve(cfg.cwd, ".cargo"), { recursive: true });
-  writeIfChanged(outPath, lines.join("\n"));
-  return outPath;
+  return n.file(outPath, lines.join("\n"));
 }
```

**File**: `scripts/build/codegen.ts` (modified, +19/-14)
```diff
@@ -21,14 +21,14 @@
  * reached through the PCH.
  */
 
-import { existsSync, mkdirSync, readFileSync } from "node:fs";
+import { existsSync, readFileSync } from "node:fs";
 import { basename, dirname, relative, resolve } from "node:path";
+import { pathToFileURL } from "node:url";
 import type { Sources } from "../glob-sources.ts";
 import { builtinUsesArguments, emitAotCodegen, guardInputs, hashTableInputs, type EngineSources } from "./aot.ts";
 import { generateBuildOptionsRs } from "./buildOptionsRs.ts";
 import { webkitVersionName, type CodegenFields } from "./config.ts";
 import { BuildError, assert } from "./error.ts";
-import { writeIfChanged } from "./fs.ts";
 import type { Graph } from "./graph.ts";
 import { generateJsonByteClass } from "./jsonByteClass.ts";
 import { quote, quoteArgs } from "./shell.ts";
@@ -90,6 +90,13 @@ function codegenTarget(cfg: CodegenFields): { platform: string; arch: string } {
   return { platform, arch };
 }
 
+/** The arguments that make the command of a rule with `reportsReads`. */
+export function reportingReads(cfg: Pick<CodegenFields, "host">, runtime: "bun" | "node"): string {
+  const script = resolve(import.meta.dirname, "report-reads.ts");
+  // A URL, or node takes `C:` for a scheme.
+  return shJoin(cfg, [runtime === "node" ? `--import=${pathToFileURL(script).href}` : `--preload=${script}`]);
+}
+
 export function registerCodegenRules(n: Graph, cfg: CodegenFields): void {
   // Shell syntax: HOST platform, not target; these rules run on the host.
   const hostWin = cfg.host.os === "windows";
@@ -101,15 +108,16 @@ export function registerCodegenRules(n: Graph, cfg: CodegenFields): void {
   // `codegen` runs the script with cfg.jsRuntime, the runtime that runs
   // configure (node in CI, bun for `bun bd`). So its scripts must run
   // under both. `codegen_bun` is for the scripts that still need bun.
-  // Its $args can start with a bun subcommand (`run`, `build`).
   //
   // TARGET_PLATFORM/ARCH: scripts that inline process.platform into the
   // bundled JS modules (replacements.ts, bundle-modules.ts,
   // create-hash-table.ts) read these so a cross-compiled binary doesn't
   // ship with the build host's platform baked in.
   const env = { TARGET_PLATFORM: platform, TARGET_ARCH: arch };
-  n.rule("codegen", { command: `${cfg.jsRuntime} $args`, description: "gen $desc", cwd: "$cwd", env });
-  n.rule("codegen_bun", { command: `${bun} $args`, description: "gen $desc", cwd: "$cwd", env });
+  const generator = { description: "gen $desc", cwd: "$cwd", env, reportsReads: true };
+  const runtime = process.versions.bun === undefined ? "node" : "bun";
+  n.rule("codegen", { command: `${cfg.jsRuntime} ${reportingReads(cfg, runtime)} $args`, ...generator });
+  n.rule("codegen_bun", { command: `${bun} ${reportingReads(cfg, "bun")} $args`, ...generator });
 
   // npm's launcher on Windows is a batch file, which only cmd runs.
   n.rule("esbuild", {
@@ -253,17 +261,17 @@ export function emitCodegen(n: Graph, cfg: CodegenFields, sources: Sources, engi
   // Configure-time write (not an edge — it's a constant manifest like
   // depVersionsHeader). bun_core `include!`s it, and bun_core/build.rs emits the
   // matching `rerun-if-changed`.
-  const buildOptionsRs = generateBuildOptionsRs(cfg);
+  const buildOptionsRs = generateBuildOptionsRs(n, cfg);
   o.all.push(buildOptionsRs);
   o.rustInputs.push(buildOptionsRs);
 
   // Same shape: the JSON byte-classification tables, consumed by both the
   // Highway kernel (.h) and the Rust scalar indexer (.rs).
-  const jsonByteClass = generateJsonByteClass(cfg);
+  const jsonByteClass = generateJsonByteClass(n, cfg);
   o.all.push(jsonByteClass.h, jsonByteClass.rs);
   o.rustInputs.push(jsonByteClass.rs);
   o.cppHeaders.push(jsonByteClass.h);
-  const xmlByteClass = generateXmlByteClass(cfg);
+  const xmlByteClass = generateXmlByteClass(n, cfg);
   o.all.push(xmlByteClass.h, xmlByteClass.rs);
   o.rustInputs.push(xmlByteClass.rs);
   o.cppHeaders.push(xmlByteClass.h);
@@ -347,7 +355,7 @@ export function debugFlag(cfg: CodegenFields): string {
 /**
  * Quote args for a codegen rule command string, the way the HOST reads one.
  */
-export function shJoin(cfg: CodegenFields, args: string[]): string {
+export function shJoin(cfg: Pick<CodegenFields, "host">, args: string[]): string {
   return quoteArgs(args, cfg.host.os === "windows");
 }
 
@@ -535,8 +543,7 @@ function emitNodeFallbacks({ n, cfg, sources, o }: Ctx): void {
     vars: {
       cwd: sourceDir,
       desc: "node-fallbacks/*.js",
-      // `bun run build-fallbacks` resolves to `./build-fallbacks.ts` in cwd
-      args: shJoin(cfg, ["run", "build-fallbacks", outDir, ...sources.nodeFallbacks]),
+      args: shJoin(cfg, ["run", script, outDir, ...sources.nodeFallbacks]),
     },
   });
 
@@ -668,11 +675,9 @@ function emitCppBind({ n, cfg, sources, o }: Ctx): void {
   // Written at CONFIGURE time (not by an edge): it's a derived
   // manifest from our glob, and 
```

#### Recent Merged Pull Requests:
- **PR #50280** (2026-12-09): bun check: smaller, faster with threads, and fixes for a crash and a hang (@Jarred-Sumner)
- **PR #50279** (closed): Decode `// @bun` module text as UTF-8 in the loader and the `.jsc` generator (@robobun)
- **PR #50264** (2026-12-08): codegen: stop rewriting text inside regexes and templates of src/js (@dylan-conway)
- **PR #50237** (2026-12-09): aot: keep exports that a program reads, fix --obfuscate regressions (@Jarred-Sumner)
- **PR #50235** (2026-12-08): build: drop the Perl requirement (@dylan-conway)
- **PR #50233** (2026-12-08): Fix bun bake --help, and @ in plugin namespaces under --aot (@dylan-conway)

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

## X. operator new with a small alignment returning null to system libraries on macOS

**RULE**:
When implementing operations in `src/jsc/bindings/MimallocOverrideDarwin.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `81c4a351`: operator new with a small alignment returning null to system libraries on macOS. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/jsc/bindings/MimallocOverrideDarwin.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// malloc_zone_memalign returns null for an alignment below sizeof(void*), which llvm::allocate_buffer passes.
ALWAYS_INLINE void* allocateAlignedSystemBlock(size_t size, std::align_val_t alignment)
{
    return malloc_zone_memalign(malloc_default_zone(), std::max(static_cast<size_t>(alignment), sizeof(void*)), size);
}

    void* block = allocateAlignedSystemBlock(size, alignment);
    void* block = allocateAlignedSystemBlock(size, alignment);
    return allocateAlignedSystemBlock(size, alignment);
    return allocateAlignedSystemBlock(size, alignment);
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    void* block = malloc_zone_memalign(malloc_default_zone(), static_cast<size_t>(alignment), size);
    void* block = malloc_zone_memalign(malloc_default_zone(), static_cast<size_t>(alignment), size);
    return malloc_zone_memalign(malloc_default_zone(), static_cast<size_t>(alignment), size);
    return malloc_zone_memalign(malloc_default_zone(), static_cast<size_t>(alignment), size);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `81c4a351` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
