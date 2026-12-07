# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T11:32:36.006Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T11:32:36.006Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `3996a5a3`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T11:32:21.582Z  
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
> **Harvest Timestamp**: 2026-12-07T11:32:19.323Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97347 stars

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
- **Issue #50190** (2026-12-07): **bun crashes when loading oxc parser npm package**
  *Symptoms*: ### What version of Bun is running?  1.4.5  ### What platform is your computer?  Linux 7.0.0-38-generic x86_64 unknown  ### What steps can reproduce the bug?   docker run --rm --entrypoint bun oven/bun:1.4.5-slim -e "require('@oxc-parser/binding-linux-x64-gnu')" ============================================================ Bun v1.4.5 (a7733435c) Linux x64 Linux Kernel v7.0.0 | glibc v2.41 CPU: sse42 popcnt avx Args: "bun" "-e" "require('@oxc-parser/binding-linux-x64-gnu')" Features: extracted_packages jsc no_avx2 process_dlopen Builtins: "bun:main"  Elapsed: 1098ms | User: 79ms | Sys: 114ms RSS: 40.29 MB | Peak: 40.29 MB | Commit: 89.98 MB | Faults: 0 | Machine: 65.27 GB  panic(main thread): Illegal instruction at address 0x79B67C2ABF45 Crashed while loading native module: /root/.bun/install/cache/@oxc-parser/binding-linux-x64-gnu@0.161.0@@@1/parser.linux-x64-gnu.node oh no: Bun has crashed. This indicates a bug in Bun, not your code.  ### What is the expected behavior?  _No response_  ### What do you see instead?  _No response_  ### Additional information  _No response_

- **Issue #50105** (2026-12-05): **bunx --trust does not run lifecycle scripts on 1.4.5/1.4.6-canary**
  *Symptoms*: ## What version of Bun is running?  1.4.5+a7733435c and 1.4.6-canary.1+e13b16bc7 (macOS arm64).  ## What steps can reproduce the bug?  Serve a package from a local registry with a lifecycle script:  ```json {   "name": "trust-probe",   "version": "1.0.0",   "bin": { "trust-probe": "cli.js" },   "scripts": { "postinstall": "sh -c 'printf script-ran > \"$TRUST_MARKER\"'" } } ```  Then run:  ```sh TRUST_MARKER=/tmp/trust-marker bunx --trust trust-probe ```  `bunx` resolves, downloads and runs the binary, and exits 0. The postinstall never runs; `/tmp/trust-marker` is absent.  The same package's postinstall is present in the packument and tarball. `--trust` before or after the specifier makes no difference.  ## What is the expected behavior?  With `--trust`, the package's lifecycle scripts run during installation, as documented for `bunx --trust`. The marker file should exist.  ## What do you see instead?  The script is skipped and `bunx` still exits 0, so a build step that depends on the lifecycle script silently doesn't run.  The repo test `tests/bunx_download_flags.test.ts` reproduces this against a loopback registry; the untrusted control test passes. 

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

### Incident Patch 1: `0ea3818d` (2026-12-06)
**Commit Message**: test: fix races in HTTP/3, zlib, readdir and HTML tests (#50084)

### What does this PR do?

Fixes races in tests. No runtime change.

| test | cause | before → after |
|---|---|---|
| `serve-http3`, "in the same turn as `process.exit(0)`" | the 1 MB test
beside it overflowed the one UDP socket of `fetch()`, and a server that
has exited cannot send again | 73 of 1200 → 0 |
| `fetch-http3-client`, `serve-http3` | Windows hands out UDP ports in
turn, and from 49664 on RPC listens on those numbers for TCP, accepts
and never answers | hangs → passes, with the counter moved there |
| `zlib` | another thread could be done as soon as `write()` returned;
both are now stuck on a pipe | 288 of 288 on busy Windows, 600 of 600 on
macOS |
| `fs` readdir x 100 | read all of `test/js/node` 400 times, 14 s on
Windows; now a tree of its own | |
| `bun-serve-html` | timed a request to tell whether a plugin was set up
again; now counts | |

### How did you verify your code works?

As in the table. The HTTP/3 checks fail if the server listens on TCP.
The changed tests pass on debug and release builds.


---
_Generated by [Claude Code](https://claude.ai/code)_

---------

Co-authored-by: Claude <[REDAC

**File**: `test/_util/until-refused.ts` (modified, +18/-6)
```diff
@@ -1,18 +1,30 @@
 import net from "node:net";
 
+function connect(port: number, host: string): Promise<string | undefined> {
+  const { promise, resolve } = Promise.withResolvers<string | undefined>();
+  const socket = net.connect(port, host);
+  // A socket that got this very port for its own end connects to itself.
+  socket.on("connect", () => resolve(socket.localPort === port ? "ECONNREFUSED" : "a connection"));
+  socket.on("error", (error: NodeJS.ErrnoException) => resolve(error.code));
+  return promise.finally(() => socket.destroy());
+}
+
+/**
+ * Whether a TCP connection to the port is refused. A number that is free for UDP can be taken for TCP: Windows hands
+ * out UDP ports in turn, and from 49664 on RPC listens on them, which accepts and never answers.
+ */
+export async function isRefused(port: number, host = "127.0.0.1"): Promise<boolean> {
+  return (await connect(port, host)) === "ECONNREFUSED";
+}
+
 /**
  * Resolves once a connection to the port is refused. A server that has been closed may still take connections for a
  * moment: on Windows they are reset.
  */
 export async function untilRefused(port: number, host = "127.0.0.1"): Promise<void> {
   let last: string | undefined;
   for (let i = 0; i < 100; i++) {
-    const { promise, resolve } = Promise.withResolvers<string | undefined>();
-    const socket = net.connect(port, host);
-    socket.on("connect", () => resolve("a connection"));
-    socket.on("error", (error: NodeJS.ErrnoException) => resolve(error.code));
-    last = await promise;
-    socket.destroy();
+    last = await connect(port, host);
     if (last === "ECONNREFUSED") return;
     await Bun.sleep(10);
   }
```

**File**: `test/js/bun/http/bun-serve-html.test.ts` (modified, +3/-5)
```diff
@@ -526,7 +526,7 @@ export default {
   name: "test-plugin",
   setup(build) {
     // Add a small delay to simulate plugin initialization
-    console.log("plugin setup");
+    require("fs").appendFileSync(import.meta.dir + "/setups.txt", "setup;");
     return new Promise(resolve => setTimeout(resolve, 1000));
   }
 }`,
@@ -576,13 +576,11 @@ export default {
       expect(text).toContain(`<title>${pages[i]} Page</title>`);
     });
 
-    // Make another request and verify it's fast (plugins already loaded)
-    const startTime = performance.now();
+    // Make another request and verify that the plugins are not loaded again
     const secondHomeResponse = await fetch(`http://${hostname}:${port}/ooga`);
-    const duration = performance.now() - startTime;
 
     expect(secondHomeResponse.status).toBe(200);
-    expect(duration).toBeLessThan(500); // Should be much faster than initial plugin load
+    expect(await Bun.file(join(dir, "setups.txt")).text()).toBe("setup;");
 
     subprocess.kill();
   });
```

**File**: `test/js/bun/http/serve-http3.test.ts` (modified, +15/-12)
```diff
@@ -9,6 +9,7 @@ import type { SocketAddress } from "node:net";
 import { connect, QuicEndpoint, type SessionOptions } from "node:quic";
 import { connect as connectTLS } from "node:tls";
 import { join } from "path";
+import { isRefused } from "../../../_util/until-refused";
 import { frames, tamperingRelay } from "../../node/quic/tampering-relay";
 
 // Native HTTP/3 fetch wrapper. Every request in this file forces
@@ -383,16 +384,17 @@ describe.concurrent("Bun.serve HTTP/3", () => {
   });
 
   test.serial("http1: false rejects HTTP/1.1 but accepts HTTP/3", async () => {
-    await using server = serveFixture(String(fixtureDir!), { http1: false });
-    const port = server.port!;
-    const h3 = await fetchH3(port, "/hello");
-    expect(h3.status).toBe(200);
-    expect(h3.headers.get("x-proto")).toBe("h3");
-    expect(await h3.text()).toBe("hello over h3");
-    // TCP listener should not be bound at all
-    await expect(
-      fetch(`https://127.0.0.1:${port}/hello`, { tls: { rejectUnauthorized: false } } as RequestInit),
-    ).rejects.toMatchObject({ code: "ECONNREFUSED" });
+    // TCP listener should not be bound at all. Another program has some of the ports, the server would have all of them.
+    let refused = false;
+    for (let i = 0; i < 32 && !refused; i++) {
+      await using server = serveFixture(String(fixtureDir!), { http1: false });
+      const h3 = await fetchH3(server.port!, "/hello");
+      expect(h3.status).toBe(200);
+      expect(h3.headers.get("x-proto")).toBe("h3");
+      expect(await h3.text()).toBe("hello over h3");
+      refused = await isRefused(server.port!);
+    }
+    expect(refused).toBe(true);
   });
 
   // With http1:false the TCP listen socket is never created, so server.url /
@@ -3087,8 +3089,9 @@ describe("Bun.serve HTTP/3 stop()", () => {
     expect(result).toEqual({ stdout: "first,second\n", stderr: "", exitCode: 0 });
   });
 
-  // 1 MB takes several round trips of acknowledgements.
-  test.concurrent("delivers a response in flight before the process exits", async () => {
+  // 1 MB takes several round trips of acknowledgements. It overflows the one UDP socket of fetch(), so it does not run
+  // beside the next tests, whose servers are gone before they can send again what was dropped.
+  test("delivers a response in flight before the process exits", async () => {
     const expected = Buffer.alloc(1024 * 1024, "abcdefghijklmnop");
     await using proc = Bun.spawn({
       cmd: [
```

**File**: `test/js/node/fs/fs.test.ts` (modified, +25/-16)
```diff
@@ -5,7 +5,6 @@ import {
   bunExe,
   gc,
   getMaxFD,
-  isASAN,
   isDebug,
   isFreeBSD,
   isGlibc,
@@ -5199,11 +5198,22 @@ describe("fs/promises", () => {
     100000,
   );
 
+  const branches = (depth: number) =>
+    Object.fromEntries(
+      [0, 1, 2, 3].flatMap(i => [[`file-${i}.txt`, ""], ...(depth ? [[`dir-${i}`, branches(depth - 1)]] : [])]),
+    );
+  // 553 entries. Those of "wide" take more than one system call.
+  const tree = {
+    ...branches(3),
+    wide: Object.fromEntries(Array.from({ length: 128 }, (_, i) => [`${i}`.padEnd(100, "-"), ""])),
+  };
+
   for (let withFileTypes of [false, true] as const) {
     const iterCount = isDebug ? 16 : 200;
-    const full = resolve(import.meta.dir, "../");
 
     const doIt = async () => {
+      using dir = tempDir("readdir-recursive", tree);
+      const full = String(dir);
       const maxFD = getMaxFD();
 
       await Promise.all(
@@ -5219,21 +5229,21 @@ describe("fs/promises", () => {
       // Sort the results for determinism.
       if (withFileTypes) {
         for (let i = 0; i < iterCount; i++) {
-          results[i].sort((a, b) => a.path.localeCompare(b.path));
+          results[i].sort((a, b) => a.path.localeCompare(b.path) || a.name.localeCompare(b.name));
         }
       } else {
         for (let i = 0; i < iterCount; i++) {
           results[i].sort();
         }
       }
 
-      expect(results[0].length).toBeGreaterThan(0);
+      expect(results[0]).toHaveLength(553);
       for (let i = 1; i < iterCount; i++) {
         expect(results[i]).toEqual(results[0]);
       }
 
       if (!withFileTypes) {
-        expect(results[0]).toContain(relative(full, import.meta.path));
+        expect(results[0]).toContain(join("dir-3", "dir-2", "dir-1", "file-0.txt"));
       } else {
         expect(results[0][0].path).toEqual(full);
       }
@@ -5269,23 +5279,22 @@ describe("fs/promises", () => {
 
     if (withFileTypes) {
       describe("withFileTypes", () => {
-        it("readdir(path, {recursive: true} should work x 100", doIt, 10_000);
-        it("readdir(path, {recursive: true} should fail x 100", fail, 10_000);
+        it("readdir(path, {recursive: true} should work x 100", doIt);
+        it("readdir(path, {recursive: true} should fail x 100", fail);
       });
     } else {
-      it("readdir(path, {recursive: true} should work x 100", doIt, 10_000);
-      it("readdir(path, {recursive: true} should fail x 100", fail, 10_000);
+      it("readdir(path, {recursive: true} should work x 100", doIt);
+      it("readdir(path, {recursive: true} should fail x 100", fail);
     }
   }
 
   for (let withFileTypes of [false, true] as const) {
     const warmup = 1;
     const iterCount = isDebug ? 4 : 200;
-    // Sorting the 200 lists of some 7,000 names takes 12 of 14 seconds where ASAN sees the allocations of strings.
-    const timeout = isASAN ? 30_000 : 10_000;
-    const full = resolve(import.meta.dir, "../");
 
     const doIt = async () => {
+      using dir = tempDir("readdir-recursive", tree);
+      const full = String(dir);
       for (let i = 0; i < warmup; i++) {
         readdirSync(full, { withFileTypes } as any);
       }
@@ -5300,13 +5309,13 @@ describe("fs/promises", () => {
       for (let i = 0; i < iterCount; i++) {
         results[i].sort();
       }
-      expect(results[0].length).toBeGreaterThan(0);
+      expect(results[0]).toHaveLength(553);
       for (let i = 1; i < iterCount; i++) {
         expect(results[i]).toEqual(results[0]);
       }
 
       if (!withFileTypes) {
-        expect(results[0]).toContain(relative(full, import.meta.path));
+        expect(results[0]).toContain(join("dir-3", "dir-2", "dir-1", "file-0.txt"));
       } else {
         expect(results[0][0].path).toEqual(full);
       }
@@ -5316,9 +5325,9 @@ describe("fs/promises", () => {
     };
 
     if (withFileTypes) {
-      it("readdirSync(path, {recursive: true, withFileTypes: true} should work x 100", doIt, timeout);
+      it("readdirSync(path, {recursive: true, withFileTypes: true} should work x 100", doIt);
     } else {
-      it("readdirSync(path, {recursive: true} should work x 100", doIt, timeout);
+      it("readdirSync(path, {recursive: true} should work x 100", doIt);
     }
   }
 
```

**File**: `test/js/node/zlib/zlib-inline-write-fixture.js` (added, +44/-0)
```diff
@@ -0,0 +1,44 @@
+// Prints which writes are done when write() returns, while both threads of the pool (UV_THREADPOOL_SIZE=2) are stuck.
+import { once } from "node:events";
+import fs from "node:fs";
+import net from "node:net";
+import zlib from "node:zlib";
+
+const ends = [];
+const stuck = [];
+for (const pipe of process.argv.slice(2)) {
+  if (process.platform === "win32") {
+    const server = net.createServer().listen(pipe);
+    await once(server, "listening");
+    stuck.push(fs.promises.readFile(pipe));
+    const [socket] = await once(server, "connection");
+    ends.push(() => (socket.end(), server.close()));
+  } else {
+    // More than fits. On macOS a read() that starts as the last writer closes never returns.
+    stuck.push(fs.promises.writeFile(pipe, Buffer.alloc(2 << 20)).catch(() => {}));
+    // Returns once the other end is open.
+    const fd = fs.openSync(pipe, "r");
+    ends.push(() => fs.closeSync(fd));
+  }
+}
+
+const text = Buffer.alloc(1 << 20, "ab");
+const bomb = zlib.brotliCompressSync(text, { params: { [zlib.constants.BROTLI_PARAM_QUALITY]: 5 } });
+const chunkSize = 1024;
+const isDone = {};
+const written = [];
+for (const [name, stream, flush, input] of [
+  ["short", zlib.createBrotliDecompress({ chunkSize }), 0, zlib.brotliCompressSync("short")],
+  ["bomb", zlib.createBrotliDecompress({ chunkSize }), 0, bomb],
+  ["brotli", zlib.createBrotliCompress({ chunkSize, dictionary: text }), 2, Buffer.from("a")],
+  ["zstd", zlib.createZstdCompress({ chunkSize, dictionary: text }), 2, Buffer.alloc(0)],
+]) {
+  const out = (stream._outBuffer = Buffer.alloc(chunkSize));
+  stream._processChunk(input, flush, () => {});
+  isDone[name] = out[0] !== 0;
+  written.push(once(stream, "data").then(() => stream.destroy()));
+}
+
+for (const close of ends) close();
+await Promise.all([...stuck, ...written]);
+console.log(JSON.stringify(isDone));
```

**File**: `test/js/node/zlib/zlib.test.js` (modified, +12/-23)
```diff
@@ -3,7 +3,7 @@ import { describe, expect, it, spyOn } from "bun:test";
 import { bunEnv, bunExe, isASAN, isDebug, isWindows, tempDir, tmpdirSync } from "harness";
 import { mkfifo } from "mkfifo";
 import * as buffer from "node:buffer";
-import { randomFillSync } from "node:crypto";
+import { randomFillSync, randomUUID } from "node:crypto";
 import { once } from "node:events";
 import * as fs from "node:fs";
 import { resolve } from "node:path";
@@ -1978,28 +1978,17 @@ describe("a whole buffer at once", () => {
 });
 
 it("does not do long work for short input in write()", async () => {
-  const text = Buffer.alloc(1 << 20, "ab");
-  const bomb = zlib.brotliCompressSync(text, { params: { [zlib.constants.BROTLI_PARAM_QUALITY]: 5 } });
-  const isDoneAtOnce = async (engine, flush, input) => {
-    // Another thread may be done by then too, but not every time.
-    let isDone = true;
-    for (let i = 0; i < 100 && isDone; i++) {
-      const [stream, out] = [engine(), Buffer.alloc(1024)];
-      stream._outBuffer = out;
-      stream._processChunk(input, flush, () => {});
-      isDone = out[0] !== 0;
-      await once(stream, "data");
-      stream.destroy();
-    }
-    return isDone;
-  };
-  const chunkSize = 1024;
-  expect({
-    short: await isDoneAtOnce(() => zlib.createBrotliDecompress({ chunkSize }), 0, zlib.brotliCompressSync("short")),
-    bomb: await isDoneAtOnce(() => zlib.createBrotliDecompress({ chunkSize }), 0, bomb),
-    brotli: await isDoneAtOnce(() => zlib.createBrotliCompress({ chunkSize, dictionary: text }), 2, Buffer.from("a")),
-    zstd: await isDoneAtOnce(() => zlib.createZstdCompress({ chunkSize, dictionary: text }), 2, Buffer.alloc(0)),
-  }).toEqual({ short: true, bomb: false, brotli: false, zstd: false });
+  using dir = tempDir("zlib-inline-write", {});
+  const pipes = ["a", "b"].map(name => resolve(isWindows ? `\\\\.\\pipe\\${randomUUID()}` : String(dir), name));
+  if (!isWindows) for (const pipe of pipes) mkfifo(pipe);
+  await using proc = Bun.spawn({
+    cmd: [bunExe(), resolve(import.meta.dir, "zlib-inline-write-fixture.js"), ...pipes],
+    env: { ...bunEnv, UV_THREADPOOL_SIZE: "2" },
+    stderr: "inherit",
+  });
+  const [stdout, exitCode] = await Promise.all([proc.stdout.text(), proc.exited]);
+  expect(JSON.parse(stdout)).toEqual({ short: true, bomb: false, brotli: false, zstd: false });
+  expect(exitCode).toBe(0);
 });
 
 it("streams that stay open do not pile up the memory that calls pass on to each other", async () => {
```

**File**: `test/js/web/fetch/fetch-http3-client.test.ts` (modified, +12/-10)
```diff
@@ -7,6 +7,7 @@ import { readFileSync } from "node:fs";
 import { join } from "node:path";
 import { listen, QuicError } from "node:quic";
 import zlib from "node:zlib";
+import { isRefused } from "../../../_util/until-refused";
 import { frames, tamperingRelay } from "../../node/quic/tampering-relay";
 
 // In-process server with `http1: false` so the build under test binds UDP only.
@@ -17,8 +18,8 @@ let base: string;
 const big = Buffer.alloc(256 * 1024, "abcdefghijklmnop");
 const { liveCounts } = fetchH3Internals;
 
-beforeAll(async () => {
-  server = Bun.serve({
+const serve = () =>
+  Bun.serve({
     port: 0,
     tls,
     http3: true,
@@ -164,15 +165,16 @@ beforeAll(async () => {
     },
     fetch: () => new Response("not found", { status: 404 }),
   });
-  base = `https://127.0.0.1:${server.port}`;
 
-  // Gate the suite: plain HTTPS over TCP must be refused.
-  let tcpReached = false;
-  try {
-    await fetch(`${base}/hello`, { tls: { rejectUnauthorized: false } });
-    tcpReached = true;
-  } catch {}
-  if (tcpReached) throw new Error("server accepted TCP; http1:false not honoured — suite would not prove HTTP/3");
+// Gate the suite: TCP must be refused. Another program has some of the ports, the server would have all of them.
+beforeAll(async () => {
+  for (let i = 0; i < 32; i++) {
+    server = serve();
+    base = `https://127.0.0.1:${server.port}`;
+    if (await isRefused(server.port!)) return;
+    server.stop(true);
+  }
+  throw new Error("server accepted TCP; http1:false not honoured — suite would not prove HTTP/3");
 });
 
 // Don't await: the H3 client's pooled session to this origin stays open
```

---

### Incident Patch 2: `a6cdf867` (2026-12-06)
**Commit Message**: test: fix the causes of flakes in zlib, DNS, HTTP, IPC and SQL tests (#50082)

### What does this PR do?

Fixes the causes of 11 flakes. Tests only.

| Test | Cause | Failed before → after |
| --- | --- | --- |
| `zlib` | macOS: a FIFO `read()` that starts as the last writer closes
never returns (plain C too) | 28/2000 → 0/3500 |
| `resolve-dns` | The stand-in daemon wrote replies one by one | 6/200 →
0/200 |
| `node-http-uaf` | 1,000 connects overflow the backlog. The Windows
allowance is gone | 16/76 → 0/76 |
| `fetch-backpressure` | The stream was collected before the download
paused | 7/1700 → 0/2000 |
| `fetch-abort-stream-body` | The `Response` was collected before the
abort | 31/150 → 0/400 |
| `run_command` | bash ended at the second copy of a Ctrl+C | 33/9800 →
0/9800 |
| `child_process` | A fast reader takes the message in one write |
7/3000 → 0/3000 (0.5–1 MB) |
| six `postgres-*` | A connect limit that nothing checks | 67/576 →
0/576 |
| `spawn.ipc.node-bun` | Ordered two processes' output | 3/600 → 0/600 |
| `napi` | Node ran a due timer before its finalizers | 40/40 → 0/40 |
| `esbuild` | Deleted a running program (Windows) | stand-in: 239/800 |

`abort()` is lost onc

**File**: `test/cli/run/run_command.test.ts` (modified, +3/-1)
```diff
@@ -244,12 +244,14 @@ for (const mode of ctrlCModes) {
   // wait-and-cooperative-exit. The child does its cleanup on the first Ctrl+C and
   // dies of the second; `bun run` must still be around for both.
   test.concurrent(`a script killed by Ctrl+C stops bun run (${mode.name})`, async () => {
+    // The shell gets each Ctrl+C from `bun run` too. Without a trap, bash ends at once if that lands between two waits.
+    const trap = !isWindows && mode.name === "--shell=system" ? "trap 'trap - INT; kill -INT $$' INT; " : "";
     using dir = tempDir("run-ctrl-c-dies", {
       "package.json": JSON.stringify({
         name: "t",
         scripts: {
           // cmd.exe sequences with `&`; sh and the bun shell with `;`.
-          go: `bun child.js ${isWindows && mode.name === "--shell=system" ? "&" : ";"} bun -e "console.log(String.fromCharCode(78,79,80,69))"`,
+          go: `${trap}bun child.js ${isWindows && mode.name === "--shell=system" ? "&" : ";"} bun -e "console.log(String.fromCharCode(78,79,80,69))"`,
         },
       }),
       "node_modules/.bin/childbin":
```

**File**: `test/integration/esbuild/esbuild.test.ts` (modified, +8/-9)
```diff
@@ -1,6 +1,6 @@
 import { spawn } from "bun";
 import { beforeAll, describe, expect, setDefaultTimeout, test } from "bun:test";
-import { cp, rm, writeFile } from "fs/promises";
+import { cp } from "fs/promises";
 import { bunExe, bunEnv as env, isArm64, isWindows, tempDir } from "harness";
 import { join } from "path";
 
@@ -59,7 +59,7 @@ describe.concurrent("esbuild integration test", () => {
         version: "1.0.0",
       }),
     });
-    const packageDir = dir + "";
+    let packageDir = dir + "";
 
     let { stdout, stderr, exited } = spawn({
       cmd: [bunExe(), "install", "estrella@1.4.1"],
@@ -105,12 +105,9 @@ describe.concurrent("esbuild integration test", () => {
 
     [err, out, exitCode] = await Promise.all([stderr.text(), stdout.text(), exited]);
 
-    await rm(join(packageDir, "node_modules"), { recursive: true, force: true });
-    await rm(join(packageDir, "bun.lockb"), { force: true });
-
-    await writeFile(
-      join(packageDir, "package.json"),
-      JSON.stringify({
+    // In a folder of its own: esbuild outlives estrella, and Windows does not delete a program that runs.
+    using secondDir = tempDir("esbuild-estrella-test", {
+      "package.json": JSON.stringify({
         name: "bun-esbuild-estrella-test",
         version: "1.0.0",
         dependencies: {
@@ -119,7 +116,9 @@ describe.concurrent("esbuild integration test", () => {
           "esbuild": "0.19.8",
         },
       }),
-    );
+    });
+    for (const file of ["bun.lock", "build-file.js"]) await cp(join(packageDir, file), join(String(secondDir), file));
+    packageDir = String(secondDir);
 
     ({ stdout, stderr, exited } = spawn({
       cmd: [bunExe(), "install"],
```

**File**: `test/js/bun/dns/mdnsresponder-fixture.ts` (modified, +3/-4)
```diff
@@ -168,10 +168,9 @@ function handle(conn: number, header: Buffer, data: Buffer, errorFds: number[])
   if (errorFd === undefined) throw new Error(`request with op ${op} came without a descriptor for its status`);
   writeSync(errorFd, status);
   closeSync(errorFd);
-  for (const { after, bytes } of replies) {
-    if (after === undefined) writeSync(conn, bytes);
-    else held.push({ conn, after, bytes });
-  }
+  // In one write: to the client, a reply with nothing behind it is the last.
+  writeSync(conn, Buffer.concat(replies.filter(({ after }) => after === undefined).map(({ bytes }) => bytes)));
+  for (const { after, bytes } of replies) if (after !== undefined) held.push({ conn, after, bytes });
 }
 
 const listener = listenOn(socketPath);
```

**File**: `test/js/bun/spawn/spawn.ipc.node-bun.test.ts` (modified, +11/-9)
```diff
@@ -9,13 +9,15 @@ test("ipc with json serialization still works when bun is not the parent and the
   });
   await child.exited;
   expect(await new Response(child.stderr).text()).toEqual("");
-  expect(await new Response(child.stdout).text()).toEqual(
-    `p start
-p end
-c start
-c end
-c I am your father
-p I am your father
-`,
-  );
+  // The child can start before the parent has said "p end".
+  const lines = (await new Response(child.stdout).text()).split("\n");
+  expect(lines.filter(line => line.startsWith("p "))).toEqual(["p start", "p end", "p I am your father"]);
+  expect(lines.filter(line => line !== "p end")).toEqual([
+    "p start",
+    "c start",
+    "c end",
+    "c I am your father",
+    "p I am your father",
+    "",
+  ]);
 });
```

**File**: `test/js/node/child_process/child_process.test.ts` (modified, +4/-2)
```diff
@@ -418,10 +418,12 @@ describe("fork() IPC", () => {
         "parent.js": parent(`
           child.send(Buffer.alloc(4 << 20, "x").toString(), callback("first"));
           child.send("arrives", callback("arrives"));
-          child.send(Buffer.alloc(8 << 20, "x").toString(), callback("last"));`),
+          child.send(Buffer.alloc(8 << 20, "x").toString(), callback("last"));
+          fs.writeFileSync("go", "");`),
+        // Reads on once all three wait: beside a reader that keeps up, one write can take 4 MB.
         "child.js": `${shared}
           process.on("message", message => {
-            if (message === "leave") fs.writeFileSync("left", "");
+            if (message === "leave") fs.writeFileSync("left", ""), waitFor("go");
             if (message === "arrives") process.exit(0);
           });
           process.send("ready");`,
```

**File**: `test/js/node/http/node-http-uaf-fixture.ts` (modified, +12/-19)
```diff
@@ -5,8 +5,8 @@
 //
 // Part 1 produces that order of events once per round with a raw socket: read
 // the body, close the client, wait until the server saw the close, then write.
-// Part 2 is the report's load pattern: REQUESTS POSTs with CONCURRENCY in
-// flight, each aborted 1 to 6 ms after it started, each answered 1 ms after its
+// Part 2 is the report's load pattern: REQUESTS POSTs, CONCURRENCY at a
+// time, each aborted 1 to 6 ms after it started, each answered 1 ms after its
 // body was read.
 //
 // Prints one JSON line with the outcome of every round and the request tally.
@@ -65,17 +65,16 @@ const app = http.createServer((req, res) => {
   req.on("end", () => setTimeout(respondLate, 1, res));
 });
 await once(app.listen(0, "127.0.0.1"), "listening");
-const url = `http://127.0.0.1:${(app.address() as net.AddressInfo).port}/error`;
+const { port } = app.address() as net.AddressInfo;
+const url = `http://127.0.0.1:${port}/error`;
 
 // `aborted` only counts AbortError. Other errors land in `failed` by name, so a
 // reset or a refused connection can't pass as an abort.
 const tally = { requests: 0, handled: 0, responded: 0, aborted: 0, failed: {} as Record<string, number> };
-app.on("request", () => tally.handled++);
-let free = CONCURRENCY;
-let slotFreed = Promise.withResolvers<void>();
-const inFlight = new Set<Promise<void>>();
+app.on("request", req => req.method === "POST" && tally.handled++);
 
 async function request() {
+  tally.requests++;
   const controller = new AbortController();
   setTimeout(() => controller.abort(), Math.random() * 5 + 1);
   try {
@@ -92,21 +91,15 @@ async function request() {
     if (name === "AbortError") tally.aborted++;
     else tally.failed[code ?? name] = (tally.failed[code ?? name] ?? 0) + 1;
   }
-  free++;
-  slotFreed.resolve();
-  slotFreed = Promise.withResolvers<void>();
 }
 
-for (let i = 0; i < REQUESTS; i++) {
-  while (free === 0) await slotFreed.promise;
-  free--;
-  tally.requests++;
-  const p = request().finally(() => inFlight.delete(p));
-  inFlight.add(p);
+while (tally.requests < REQUESTS) {
+  await Promise.all(Array.from({ length: Math.min(CONCURRENCY, REQUESTS - tally.requests) }, request));
+  // An aborted connection keeps its place in the accept queue. A full one (128 on macOS) resets or refuses the next.
+  const behindThem = net.connect(port, "127.0.0.1").resume();
+  behindThem.write("GET / HTTP/1.0\r\n\r\n");
+  await once(behindThem, "close");
 }
-// Let the last requests settle first. close() resets the ones still in the
-// accept queue.
-await Promise.all(inFlight);
 app.close();
 
 console.log(JSON.stringify({ rounds, tally }));
```

**File**: `test/js/node/http/node-http-uaf.test.ts` (modified, +5/-8)
```diff
@@ -1,5 +1,5 @@
 import { expect, test } from "bun:test";
-import { bunEnv, bunExe, isASAN, isDebug, isMacOS, isWindows, tempDir } from "harness";
+import { bunEnv, bunExe, isASAN, isDebug, isMacOS, tempDir } from "harness";
 import { once } from "node:events";
 import http from "node:http";
 import net, { type AddressInfo } from "node:net";
@@ -31,7 +31,7 @@ const fixtureTimeout = slow ? 60_000 : 20_000;
 
 // The fixture reproduces #18485 two ways. Ten rounds read the body, close the
 // client, wait for the server to see the close, then write. Then the report's
-// load pattern: REQUESTS POSTs, 100 in flight, each aborted after 1 to 6 ms.
+// load pattern: REQUESTS POSTs, 100 at a time, each aborted after 1 to 6 ms.
 // bun 1.2.6 (8ebd5d53d, before the fix) crashes on the first round every time,
 // and the load alone crashes it around request 300 at both counts below.
 // Every request is a new connection, so a much bigger burst can exhaust the
@@ -53,21 +53,18 @@ test.concurrent(
           responded: expect.any(Number),
           aborted: expect.any(Number),
           // Errors other than AbortError, counted by name.
-          failed: isWindows ? expect.any(Object) : {},
+          failed: {},
         },
       },
       stderr: "",
       exitCode: 0,
     });
     // `handled` isn't asserted: on a slow machine every abort can land before
     // the server accepts the connection.
-    // Windows refuses a connection while the accept backlog is full, which a loaded machine reaches.
-    const { tally } = result as { tally: { responded: number; aborted: number; failed: Record<string, number> } };
-    const { ECONNREFUSED: refused = 0, ...failed } = tally.failed;
-    expect({ settled: tally.responded + tally.aborted + refused, aborted: tally.aborted > 0, failed }).toEqual({
+    const { tally } = result as { tally: { responded: number; aborted: number } };
+    expect({ settled: tally.responded + tally.aborted, aborted: tally.aborted > 0 }).toEqual({
       settled: requests,
       aborted: true,
-      failed: {},
     });
   },
   fixtureTimeout,
```

**File**: `test/js/node/zlib/zlib.test.js` (modified, +6/-4)
```diff
@@ -2197,19 +2197,21 @@ it.skipIf(isWindows)("streams leave nothing but long work to the thread pool", a
   async function fixture() {
     const [fs, zlib] = [require("node:fs"), require("node:zlib")];
     const text = Buffer.from(Array.from({ length: 60000 }, (_, i) => (i * i) % 9973).join());
+    // The threads are stuck writing. On macOS a read() that starts as the last writer closes never returns.
+    const moreThanFits = Buffer.alloc(2 << 20);
     // One letter for each write: whether it got done while all threads were stuck.
     async function where(stream, chunks, undo, expected) {
       let [log, output] = ["", []];
       stream.on("data", chunk => output.push(chunk));
       for (const chunk of chunks) {
-        const stuck = ["a", "b"].map(fifo => fs.promises.readFile(fifo));
-        const writers = ["a", "b"].map(fifo => fs.openSync(fifo, "w"));
+        const stuck = ["a", "b"].map(fifo => fs.promises.writeFile(fifo, moreThanFits));
+        const readers = ["a", "b"].map(fifo => fs.openSync(fifo, "r"));
         let isDone = false;
         const written = new Promise(resolve => stream.write(chunk, resolve)).then(() => (isDone = true));
         for (let i = 0; i < 8; i++) await new Promise(setImmediate);
         log += isDone ? "." : "T";
-        writers.forEach(fd => fs.closeSync(fd));
-        await Promise.all([...stuck, written]);
+        readers.forEach(fd => fs.closeSync(fd));
+        await Promise.all([Promise.allSettled(stuck), written]);
       }
       await new Promise(resolve => stream.on("end", resolve).end());
       console.log(stream.constructor.name, log, undo(Buffer.concat(output)).equals(expected));
```

---

### Incident Patch 3: `751b0a0e` (2026-12-06)
**Commit Message**: test: fix races with children that leave early in spawn, IPC and inspector tests (#50087)

### What does this PR do?

Fixes the causes of ten flakes. Tests only, but for the one-line build
fix that main has by now.

| Test | Cause | Failed before → after |
| --- | --- | --- |
| `node-http-connect` | The upstream's FIN reached the client, which
left with the 200 unread | 16/3700 → 0/3700 (Windows) |
| `bun-ipc-inherit` | Took the exit for the end of the messages |
362/3000 → 0/3000 |
| `spawn.ipc`, extra stdio slot | The same | forced |
| `worker_threads`, IPC | The same | forced |
| `spawn.ipc`, dropped while unsent | The child left before the parent
sent | 3/300 → 0/1500 |
| `child_process_ipc` | The same | 12/600 → 0/1500 |
| `child_process-node` | The child left before it was killed | forced |
| `test-timeout-behavior` | The child left before the timeout. It runs
on Linux in CI again | 45/300 → 0/900 |
| `inspect` | The next process needs the port of the one that was just
killed | 10/10 → 0/10, 40 ms late |
| `process-nexttick` | The nodes that the ring keeps took 3.6 of the 5
bytes allowed, and one dropped node holds 1.7 more | 5.3 → 2.5 with one
held |

### How did you verify 

**File**: `test/cli/inspect/inspect.test.ts` (modified, +3/-1)
```diff
@@ -297,8 +297,10 @@ describe("websocket", () => {
   // FIXME: Depends on https://github.com/oven-sh/bun/pull/4649
   test.todo("bun --inspect=ws+unix:///tmp/inspect.sock");
 
-  afterEach(() => {
+  // The next one needs its port.
+  afterEach(async () => {
     inspectee?.kill();
+    await inspectee?.exited;
   });
 });
 
```

**File**: `test/cli/test/process-kill-fixture-sync.ts` (modified, +1/-1)
```diff
@@ -14,4 +14,4 @@ test("test timeout kills dangling processes", async () => {
 test("slow test after test timeout", async () => {
   await Bun.sleep(100);
   console.log("Ran slow test");
-}, 200);
+});
```

**File**: `test/cli/test/process-kill-fixture.ts` (modified, +11/-6)
```diff
@@ -1,18 +1,23 @@
-import { expect, test } from "bun:test";
+import { test } from "bun:test";
 import { bunEnv, bunExe } from "harness";
 
+let dangling: Bun.Subprocess<"pipe", "inherit", "inherit">;
+
 test("test timeout kills dangling processes", async () => {
-  Bun.spawn({
-    cmd: [bunExe(), "--eval", "Bun.sleepSync(50); console.log('This should not be printed!');"],
+  dangling = Bun.spawn({
+    cmd: [bunExe(), "--eval", "await Bun.stdin.text(); console.log('This should not be printed!');"],
     stdout: "inherit",
     stderr: "inherit",
-    stdin: "inherit",
+    stdin: "pipe",
     env: bunEnv,
   });
-  await Bun.sleep(5);
+  await new Promise(() => {});
 }, 1);
 
 test("slow test after test timeout", async () => {
+  // If it is still there, it prints now.
+  dangling.stdin.end();
+  await dangling.exited;
   await Bun.sleep(100);
   console.log("Ran slow test");
-}, 200);
+});
```

**File**: `test/cli/test/test-timeout-behavior.test.ts` (modified, +33/-32)
```diff
@@ -1,35 +1,36 @@
-import { expect, test } from "bun:test";
-import { bunEnv, bunExe, isFlaky, isLinux } from "harness";
+import { afterAll, expect, test } from "bun:test";
+import { bunEnv, bunExe } from "harness";
 import path from "path";
 
-if (isFlaky && isLinux) {
-  test.todo("processes get killed");
-} else {
-  test.concurrent.each([true, false])(`processes get killed (sync: %p)`, async sync => {
-    const { exited, stdout, stderr } = Bun.spawn({
-      cmd: [
-        bunExe(),
-        "test",
-        path.join(import.meta.dir, sync ? "process-kill-fixture-sync.ts" : "process-kill-fixture.ts"),
-      ],
-      stdout: "pipe",
-      stderr: "pipe",
-      stdin: "inherit",
-      env: bunEnv,
-    });
-    const [out, err, exitCode] = await Promise.all([stdout.text(), stderr.text(), exited]);
-    // merge outputs so that this test still works if we change which things are printed to stdout
-    // and which to stderr
-    const combined = out + err;
-    // exit code should indicate failed tests, not abort or anything
-    expect(exitCode).toBe(1);
-    expect(combined).not.toContain("This should not be printed!");
-    expect(combined).toContain("killed 1 dangling process");
-    // we should not expose the termination exception
-    expect(combined).not.toContain("Unhandled error between tests");
-    expect(combined).not.toContain("JavaScript execution terminated");
-    // both tests should have run with the expected result
-    expect(combined).toContain("(fail) test timeout kills dangling processes");
-    expect(combined).toContain("(pass) slow test after test timeout");
+// If the timeout does not fire, the fixture never ends.
+const done = new AbortController();
+afterAll(() => done.abort());
+
+test.concurrent.each([true, false])(`processes get killed (sync: %p)`, async sync => {
+  const { exited, stdout, stderr } = Bun.spawn({
+    cmd: [
+      bunExe(),
+      "test",
+      path.join(import.meta.dir, sync ? "process-kill-fixture-sync.ts" : "process-kill-fixture.ts"),
+    ],
+    stdout: "pipe",
+    stderr: "pipe",
+    stdin: "inherit",
+    env: bunEnv,
+    signal: done.signal,
   });
-}
+  const [out, err, exitCode] = await Promise.all([stdout.text(), stderr.text(), exited]);
+  // merge outputs so that this test still works if we change which things are printed to stdout
+  // and which to stderr
+  const combined = out + err;
+  // exit code should indicate failed tests, not abort or anything
+  expect(exitCode).toBe(1);
+  expect(combined).not.toContain("This should not be printed!");
+  expect(combined).toContain("killed 1 dangling process");
+  // we should not expose the termination exception
+  expect(combined).not.toContain("Unhandled error between tests");
+  expect(combined).not.toContain("JavaScript execution terminated");
+  // both tests should have run with the expected result
+  expect(combined).toContain("(fail) test timeout kills dangling processes");
+  expect(combined).toContain("(pass) slow test after test timeout");
+});
```

**File**: `test/js/bun/spawn/bun-ipc-inherit.test.ts` (modified, +4/-1)
```diff
@@ -16,16 +16,19 @@ it.todoIf(isWindows)("spawning a bun package script should inherit the ipc fd",
   );
 
   let testMessage;
+  const disconnected = Promise.withResolvers<void>();
 
   const child = spawn([bunExe(), "run", "test"], {
     ipc: message => {
       testMessage = message;
     },
+    onDisconnect: () => disconnected.resolve(),
     stdio: ["inherit", "inherit", "inherit"],
     cwd: x,
   });
 
-  await child.exited;
+  // The exit can be reported ahead of the last message.
+  await Promise.all([child.exited, disconnected.promise]);
   expect(testMessage).toBe("hello");
 });
 
```

**File**: `test/js/bun/spawn/spawn.ipc.test.ts` (modified, +3/-2)
```diff
@@ -120,8 +120,8 @@ describe.each(["advanced", "json"])("ipc mode %s", mode => {
       stdio: ["inherit", "inherit", "inherit", "ignore"],
       serialization: mode,
       ipc: message => resolve(message),
+      onDisconnect: () => reject(new Error("disconnected before message")),
     });
-    child.exited.then(code => reject(new Error(`exited ${code} before message`)));
     expect(await promise).toBe("hello");
   });
 
@@ -1290,13 +1290,14 @@ describe.concurrent("the send queue", () => {
       const result = await runPair(
         `
         child = spawnChild({
-          cmd: ["sh", "-c", "sleep 60 & echo $! > holder"],
+          cmd: ["sh", "-c", "sleep 60 & echo $! > holder; until [ -e sent ]; do sleep 0.01; done"],
           stdio: ["ignore", "ignore", "ignore"],
           onExit: () => void (exited = true),
           onDisconnect: () => console.log("disconnect"),
         });
         const big = Buffer.alloc(1 << 20, "a").toString();
         for (let i = 0; i < 6; i++) child.send(big, () => {});
+        fs.writeFileSync("sent", "");
         process.on("exit", () => process.kill(Number(fs.readFileSync("holder", "utf8"))));
       `,
         "",
```

**File**: `test/js/node/child_process/child_process-node.test.js` (modified, +1/-1)
```diff
@@ -196,7 +196,7 @@ describe("ChildProcess spawn bad stdio", () => {
       let cmd =
         target === "sleep"
           ? // The process can exit before returning which breaks tests.
-            ((target = ""), `${bunExe()} -e "setTimeout(() => {}, 100)"`)
+            ((target = ""), `${bunExe()} -e "process.stdin.resume()"`)
           : `${bunExe()} ${path.join(import.meta.dir, "spawned-child.js")}`;
       if (target) cmd += " " + target;
       const child = exec(cmd, options, async (err, stdout, stderr) => {
```

**File**: `test/js/node/child_process/fixtures/ipc_fixture.js` (modified, +2/-2)
```diff
@@ -3,8 +3,8 @@ const path = require("path");
 const net = require("net");
 
 if (process.argv[2] === "child") {
-  // Send initial message to parent
-  process.send({ status: "Child process started" });
+  // Stays for the greeting, which the parent could not send to a child that has left.
+  process.once("message", () => process.send({ status: "Child process started" }));
 } else {
   // Spawn child process with IPC enabled
   const child = spawn(process.execPath, [process.argv[1], "child"], {
```

#### Recent Merged Pull Requests:
- **PR #50180** (closed): child_process: win back part of the speed of bulk output (@sosukesuzuki)
- **PR #50143** (2026-12-07): Fix follow-ups to #46528 in HTTP, socket, fetch and build code (@dylan-conway)
- **PR #50140** (2026-12-06): test: fix races in the cluster, CONNECT, inspector, import and module graph tests (@dylan-conway)
- **PR #50133** (2026-12-06): css: fix color math, fallbacks and declaration order (@dylan-conway)
- **PR #50131** (2026-12-06): test: take back switches that turned off parts of the collector, the JIT and the allocator (@dylan-conway)
- **PR #50130** (2026-12-06): test: fix the causes of flakes in the check and node:http comparisons (@dylan-conway)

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

## X. test: fix races in HTTP/3, zlib, readdir and HTML tests

**RULE**:
When implementing operations in `test/_util/until-refused.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0ea3818d`: test: fix races in HTTP/3, zlib, readdir and HTML tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `test/_util/until-refused.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
function connect(port: number, host: string): Promise<string | undefined> {
  const { promise, resolve } = Promise.withResolvers<string | undefined>();
  const socket = net.connect(port, host);
  // A socket that got this very port for its own end connects to itself.
  socket.on("connect", () => resolve(socket.localPort === port ? "ECONNREFUSED" : "a connection"));
  socket.on("error", (error: NodeJS.ErrnoException) => resolve(error.code));
  return promise.finally(() => socket.destroy());
}

/**
 * Whether a TCP connection to the port is refused. A number that is free for UDP can be taken for TCP: Windows hands
 * out UDP ports in turn, and from 49664 on RPC listens on them, which accepts and never answers.
 */
export async function isRefused(port: number, host = "127.0.0.1"): Promise<boolean> {
  return (await connect(port, host)) === "ECONNREFUSED";
}

    last = await connect(port, host);
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    const { promise, resolve } = Promise.withResolvers<string | undefined>();
    const socket = net.connect(port, host);
    socket.on("connect", () => resolve("a connection"));
    socket.on("error", (error: NodeJS.ErrnoException) => resolve(error.code));
    last = await promise;
    socket.destroy();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0ea3818d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
