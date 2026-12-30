# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T02:43:25.122Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T02:43:25.122Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `1aef192f`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T02:42:28.082Z  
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
> **Harvest Timestamp**: 2026-12-30T02:42:27.877Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97654 stars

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
- **Issue #51676** (2026-12-23): **Vite 8 dev server crashes with \Cannot find package 'vite-module-runner:import-meta-resolve'\ because \
ode:module.register\ is a silent no-op**
  *Symptoms*: ### What version of Bun is running? 1.5.0+9749a871a  ### What platform is your computer? Microsoft Windows NT 10.0.26200.0 x64  ### What steps can reproduce the bug? Vite 8's bundled config/module runner (`src/module-runner/importMetaResolver.ts`) feature-detects Node's module loader hooks to rewrite `import.meta.resolve()` calls inside bundled `vite.config.ts` / plugins:  ```js if (module.registerHooks) {   module.registerHooks({ resolve: customizationHookResolve });   isHookRegistered = true;   return importMetaResolveWithCustomHook; } if (!module.register) return; try {   const hookModuleContent = `data:text/javascript,${encodeURI(customizationHooksModule)}`;   module.register(hookModuleContent); } catch (e) { ... } ```  Because `node:module`'s `Module.register` is exposed in Bun 1.5.0 as a silent no-op (`function register() { [native code] }` returning `undefined` without throwing or registering the hook), Vite's feature check thinks hook registration succeeded and emits `import.meta.resolve(vite-module-runner:import-meta-resolve/v1/...)`, which then throws `ERR_MODULE_NOT_FOUND` on any Vite 8 plugin/config that calls `import.meta.resolve(...)` during `vite dev`.  #### Minimal standalone reproduction (`repro.mjs`) ```js const mod = process.getBuiltinModule(node:module).Module; const ns = vite-module-runner:import-meta-resolve/v1/; const hookCode = ` export async function resolve(specifier, context, nextResolve) {   if (specifier.startsWith(${JSON.stringify(ns)})) {     co

- **Issue #51559** (2026-12-22): **bun test: importOriginal() of a builtin that a preload already imported throws ENOENT**
  *Symptoms*: ### What version of Bun is running?  1.5.0+9749a871a  ### What platform is your computer?  Linux 7.0.0 x86_64  ### What steps can reproduce the bug?  ```ts // preload.ts import 'node:fs' ```  ```ts // fs.test.ts import { expect, it, vi } from 'vitest'  vi.mock('node:fs', async importOriginal => ({   ...(await importOriginal<typeof import('node:fs')>()),   cpSync: vi.fn(), }))  it('mocks a builtin with its original exports', async () => {   const fs = await import('node:fs')   expect(vi.isMockFunction(fs.cpSync)).toBe(true) }) ```  ```sh bun test --preload ./preload.ts ./fs.test.ts ```  ### What is the expected behavior?  The test passes, as it does without the preload (`bun test ./fs.test.ts`): `importOriginal()` gives the builtin's real exports.  ### What do you see instead?  ``` error: Could not read "node:fs": No such file or directory (ENOENT) (fail) mocks a builtin with its original exports ```  The same happens with `--isolate`, and for `node:os`.  ### Additional information  It needs a builtin that is already loaded through a static ESM import. These preloads pass:  - one that imports only a different builtin - one that uses `require('node:fs')` - one that uses `process.getBuiltinModule('node:fs')`  A factory that doesn't call `importOriginal()` also passes.  Related pull requests and issues:  - #48305 describes this error and has a fix with tests. It was closed as stale without a review, and it notes that no issue exists. This is that issue. - #48702 has the same setu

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

### Incident Patch 1: `1aef192f` (2026-12-30)
**Commit Message**: Fix slowdowns and an ignored import type since atoms are shared by threads (#51863)

<!-- claude-projects-attribution: {"github_login":"sosukesuzuki"} -->

### What does this PR do?

Fixes what got slower or wrong when #51583 made the atom table the
process's. It upgrades WebKit to 862c6c58de1b, which adds
oven-sh/WebKit#1273.

- **Latin-1 property names are 8-bit on every thread.** After one thread
had used a 16-bit string as a key, `JSON.stringify()` of objects with
that key was 7 times slower on all of them. The fix is in WebKit. Here
`URLSearchParams` and `FormData` keep such names as 8-bit strings, and
`serialize()` narrows such a string without making an atom (it now
always writes it as Latin-1). It also throws for a Latin-1 string of
2^30 - 1 characters or more, in place of returning bytes that
`deserialize()` rejects.
- **A name that Rust drops can become immortal.** The port of
`StringImpl::deref()` never noticed contention, so Workers that all ran
`new Response("Hello world")` kept writing one count.
- **An import's `type` attribute is no longer ignored when it is a
16-bit string**, in statements, `import()` and `require()`.
- **`postMessage()` no longer hashes a string**

**File**: `scripts/build/deps/webkit.sha256` (modified, +58/-58)
```diff
@@ -1,58 +1,58 @@
-cc7c4f9a4ecc758c71cbb561534078bc0f4c0642b9fee6325a99c9512e9f21e2  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-aot-sources.tar.gz
-1a50c7734c531f06339d2532bcdc81fe96a47ce48965f571402f9dd97f7f30c9  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-freebsd-amd64-debug.tar.gz
-d110802ad075d908321b446235dafd10742300c602d032a2f11f6a39ee7f576c  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-freebsd-amd64-lto.tar.gz
-d4879a607d2d03731245ecf07d3a9c0323a87e28e8a68e195891716059b4777f  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-freebsd-amd64.tar.gz
-e7048dd8a5a3b51fd4e332da1f3f9a3cec615d1a8147d7bec1d55509a620851c  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-freebsd-arm64-debug.tar.gz
-9c1e73ef9c4a4e4be5aa70e9dac6ccf5e5825b81da27fe06cdfd6cf13b1da0d9  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-freebsd-arm64-lto.tar.gz
-12ab085b25f4e5e4cd5e926c13c22e91c7818bc78b36d242f17cf3519a39324f  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-freebsd-arm64.tar.gz
-be267ccf8740f224f5460552038e572706c5ae556637d8858bafd1643b4b2c95  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-android-debug.tar.gz
-7c14bd5a370be0ca92ab1ef15b109f8e3ea18e48fff0275b336fa6975c427ab3  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-android-lto.tar.gz
-890de458f578828d1a46bb77a7c9952d1c8f814faced35a2893f2c79e841246d  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-android.tar.gz
-618079b2cd16fb82d3e1daf621c3eb8eb8140dee68d798a6b6ec37bec4589875  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-asan.tar.gz
-979bca8f08a68ebd0a81ac26f6d5e3cd55658433556d7909e059d7c2696391cc  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-assertions-coverage.tar.gz
-7f19ad3ca0be03013f73516aae0053d650dcd0b09931a9f75ffec00c8b510ca5  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-assertions.tar.gz
-673c9ac5ecf38277ff43ed39afb4c453b19d71a4edbe2d729d7934b0da340805  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-coverage.tar.gz
-c2464d8c4a07decfe8cde874a481634f34a6ee8be1b7ca744e38370d6e6b4a97  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-debug-asan.tar.gz
-a1316508415d7a6d1c5536f8150d944a27e4b557dee1e240c43d7d0a3a6ca73f  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-debug.tar.gz
-67d1271822acab1d2024f626369a6ce6ffb834826aef8ac6de913860a8de5940  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-hardened.tar.gz
-77c2b95ee2441d3287e472f248332bdbb04d9f37d48e0b42ca236721dd6a8ed5  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-lto-hardened-hardened-malloc.tar.gz
-db30d954aaf06f591619aa57ffa94af9e9be51a8db258d83be656548aa2e3848  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-lto-hardened-no-webassembly-hardened-malloc.tar.gz
-f45d99a82ace097e2266a5ff7a87a3cbb31db3aa9410bec9a569b3fbc7d2170f  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-lto-hardened-no-webassembly.tar.gz
-d446c1675a1541dc8bb93b9332f7ebf2281232e2ca68299b643f735e7125b15b  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-lto-hardened.tar.gz
-e2f4d7cb317b0972e5c45e00ea7aadd3230aefa5bec3d5773ca01c5cf44b646a  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-lto.tar.gz
-449c955b9f09bb60647a08724cf9309577cce26d347cede45d43d509d91e1aff  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-musl-debug.tar.gz
-745c7acd83ec6dfbd49701ecbd60c5e80c0c689bc8586e82a8bc96b9e0316bda  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-musl-lto.tar.gz
-b03a5bc56ec960fa4294c050349854416788aa2c3bba277aeaea4ad5bc333b36  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64-musl.tar.gz
-1d5b7bef950173a5eb47e4bb051b6a8c27e1d4178ad5776bb9fd246698db475b  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-amd64.tar.gz
-f5365ff24056d52b222722d36d21d32d682033eb09277fd41d19785138e30ac6  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-arm64-android-debug.tar.gz
-65e69a30f9271b6e806d2b304787565af231cfc4d7c9e8ab497c8cb0b59a726e  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-arm64-android-lto.tar.gz
-832dba5cd50992980743687c77b8fa83a337466ebea975a18aacd7be823caaef  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-arm64-android.tar.gz
-e0703e2bd2bc582dabc5479cad290c0bb0fb04fa409ebc07288f4fa53ecd67e0  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-arm64-asan.tar.gz
-ff1fb03e7030b4ab0a7577b8271950baeec722488e35d90f6c5ae6a35416cc70  autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac/bun-webkit-linux-arm64-assertions-coverage.tar.gz
-66b3d24dced783f3d4eaba84669ce10febb733bd28bec6229f6336
```

**File**: `scripts/build/deps/webkit.ts` (modified, +1/-1)
```diff
@@ -6,7 +6,7 @@
  * After changing it, run `bun run pin-webkit`: webkit.sha256 pins the sha256
  * of this version's tarballs, and a build refuses one that is not in there.
  */
-export const WEBKIT_VERSION = "autobuild-868f90a05182b474054ccd2e50bf3ecd817992ac";
+export const WEBKIT_VERSION = "autobuild-862c6c58de1b43ebc778193f712bb3ca22456f46";
 
 /**
  * The commit that the tarballs of a preview are built from. Its tag, `autobuild-preview-pr-<N>-<sha8>`, only has the
```

**File**: `src/bun_alloc/lib.rs` (modified, +62/-56)
```diff
@@ -608,9 +608,6 @@ impl WTFStringImplStruct {
     pub(crate) const S_HASH_FLAG_8BIT_BUFFER: u32 = 1 << 2;
     pub(crate) const S_HASH_FLAG_STRING_KIND_IS_ATOM: u32 = 1 << 4;
     pub(crate) const S_HASH_FLAG_STRING_KIND_IS_SYMBOL: u32 = 1 << 5;
-    /// `s_hashMaskStringKind`: both flags are clear in a string that is in neither the atom table nor the symbol registry.
-    const S_HASH_MASK_STRING_KIND: u32 =
-        Self::S_HASH_FLAG_STRING_KIND_IS_ATOM | Self::S_HASH_FLAG_STRING_KIND_IS_SYMBOL;
     /// The bottom bit in the ref count indicates a static (immortal) string.
     pub(crate) const S_REF_COUNT_FLAG_IS_STATIC_STRING: u32 = 0x1;
     /// This allows us to ref / deref without disturbing the static string flag.
@@ -677,38 +674,27 @@ impl WTFStringImplStruct {
                 || old & Self::S_REF_COUNT_FLAG_IS_STATIC_STRING != 0
         );
     }
-    /// Inline port of `WTF::StringImpl::deref()`, with a subtract where that has a compare-exchange:
-    /// this does not notice contention, so it never makes a name immortal.
+    /// Inline port of `WTF::StringImpl::deref()`, for a reference that is not the last one.
     ///
-    /// At most one `lock xadd`; only the last-ref branch crosses FFI
-    /// to `StringImpl::destroy`. `Release` matches WebKit's `m_state.exchangeSub<MemoryOrder::Release>(s_refCountIncrementBits)`, which `hasOneRef()` and `~StringImpl()` acquire.
+    /// The write is a compare-exchange and not a subtract because its failure tells that another thread is at the same count. WTF makes a name that threads keep meeting at immortal, and it has to see the meetings for that.
+    /// `Release` matches WebKit's compare-exchange, which `hasOneRef()` and `~StringImpl()` acquire.
     #[inline]
     pub fn deref(&self) {
-        // One load: the count and the kind of the string are in the same word.
         let state = self.m_state.load(Ordering::Relaxed);
         let count = Self::ref_count_half(state);
         if count & Self::S_REF_COUNT_FLAG_IS_STATIC_STRING != 0 {
             return;
         }
-        // The only reference to a string that is neither an atom nor a symbol is not subtracted: the string is in no table, and only
-        // a thread that holds a reference can put it into one, so nobody else can reach it any more.
-        // The atom table and the symbol registry hold their strings without a reference, and `tryRef()` takes one on any thread until
-        // the count is zero. So an atom or a symbol is counted down atomically, as in `StringImpl::derefSlowCase()`.
-        let is_atom_or_symbol = (state as u32 & Self::S_HASH_MASK_STRING_KIND) != 0;
-        if count != Self::S_REF_COUNT_INCREMENT || is_atom_or_symbol {
-            let old = Self::ref_count_half(
-                self.m_state
-                    .fetch_sub(Self::S_REF_COUNT_INCREMENT_BITS, Ordering::Release),
-            );
-            debug_assert!(old > 0); // hasAtLeastOneRef
-            if old != Self::S_REF_COUNT_INCREMENT {
-                return;
-            }
+        debug_assert!(count > 0); // hasAtLeastOneRef
+        let less = state.wrapping_sub(Self::S_REF_COUNT_INCREMENT_BITS);
+        if count == Self::S_REF_COUNT_INCREMENT
+            || (self.m_state)
+                .compare_exchange(state, less, Ordering::Release, Ordering::Relaxed)
+                .is_err()
+        {
+            // SAFETY: the caller's reference is still counted, and this gives it up. `self` is not touched again after this call.
+            unsafe { Bun__WTFStringImpl__derefSlowCase(self) };
         }
-        // Last reference dropped — hand the impl to C++ for
-        // destruction (handles substring/symbol/external buffer ownership).
-        // SAFETY: no thread holds a reference or can get one: the count is zero, or it is one and no table has the string. `self` is not touched again after this call.
-        unsafe { Bun__WTFStringImpl__destroy(self) };
     }
     /// Borrow `len` raw bytes from `m_ptr`. The `latin1` arm of the `repr(C)`
     /// union is a valid byte pointer regardless of encoding (both arms share
@@ -781,10 +767,10 @@ unsafe extern "C" {
     // `m_state`, which is interior-mutable, so writes through
     // a `&`-derived pointer are sound. The type encodes the only validity
     // precondition, so `safe fn` discharges the link-time proof.
-    // `ref`/`deref` are inlined in Rust above; only the cold last-ref
-    // `destroy` path crosses FFI. `*const` + `unsafe`: it frees the
+    // `ref`/`deref` are inlined in Rust above; only the last reference and a
+    // contended count cross FFI. `*const` + `unsafe`: it can free the
     // allocation backing the pointer.
-    pub fn Bun__WTFStringImpl__destroy(this: *const WTFStringImplStruct);
+    fn Bun__WTFStringImpl__derefSlowCase(this: *const WTFStringImplStruct);
     safe fn WTFStringImpl__isThreadIsolated(this: &WTFStringImplStruct) -> bool;
     safe fn WTFStringImpl__isThreadShareable(this: &WTFStringImplS
```

**File**: `src/bun_core/string/code_units.rs` (modified, +4/-1)
```diff
@@ -426,7 +426,10 @@ impl<'a> EncodedSlice<'a> {
     pub fn is_latin1(self) -> bool {
         match self.code_units() {
             CodeUnits::U8(_) => true,
-            CodeUnits::U16(units) => units.iter().fold(0, |all, unit| all | unit) < 0x100,
+            // In chunks, so that a long text is not read to its end once it is known not to be.
+            CodeUnits::U16(units) => {
+                (units.chunks(256)).all(|it| it.iter().fold(0, |all, unit| all | unit) < 0x100)
+            }
         }
     }
 
```

**File**: `src/bun_core/string/mod.rs` (modified, +2/-2)
```diff
@@ -551,7 +551,7 @@ impl String {
         debug_assert!(copy.is_thread_isolated());
         copy
     }
-    /// For a WTF-backed impl that several threads/VMs will hold: copies an atom/symbol/substring, and pre-hashes; hand it out with `clone()`. A holder's property key makes it an atom in place, at any moment. Copy an addon's external string first.
+    /// For a WTF-backed impl that several threads/VMs will hold: copies an atom/symbol/substring; hand it out with `clone()`. A holder's property key makes it an atom in place, at any moment. Copy an addon's external string first.
     pub fn make_thread_shareable(&mut self) {
         if self.tag == Tag::WTFStringImpl {
             BunString__makeThreadShareable(self)
@@ -568,7 +568,7 @@ impl String {
     pub(crate) fn is_thread_isolated(&self) -> bool {
         self.tag != Tag::WTFStringImpl || self.as_wtf().is_thread_isolated()
     }
-    /// What [`make_thread_shareable`] yields: pre-hashed, and no symbol or substring. It can be an atom: a holder's property key makes it one.
+    /// What [`make_thread_shareable`] yields: no symbol or substring. It can be an atom: a holder's property key makes it one.
     #[inline]
     pub(crate) fn is_thread_shareable(&self) -> bool {
         self.tag != Tag::WTFStringImpl || self.as_wtf().is_thread_shareable()
```

**File**: `src/bun_core/string/wtf.rs` (modified, +17/-0)
```diff
@@ -31,6 +31,7 @@ unsafe extern "C" {
     /// SAFETY: as above.
     fn WTFStringImpl__tryCreateUninitialized16(length: usize) -> Option<WTFString>;
     safe fn WTFStringImpl__costDuringGC(this: &WTFStringImplStruct) -> usize;
+    safe fn WTFStringImpl__ownsCharacters(this: &WTFStringImplStruct) -> bool;
     safe fn WTFStringImpl__toWellFormed(this: WTFString) -> WTFString;
 }
 
@@ -251,6 +252,22 @@ impl WTFString {
         }
         WTFStringImpl__toWellFormed(self)
     }
+
+    /// For a string that is kept and can be used as a property name many times. A 16-bit one with a Latin-1 text cannot
+    /// become the atom, so each use would look that up: it gives way to an 8-bit copy.
+    #[inline]
+    pub fn into_name(self) -> Self {
+        // To release a string that does not own its characters can run the finalizer of an addon.
+        if self.is_8bit() || !WTFStringImpl__ownsCharacters(&self) {
+            return self;
+        }
+        let text = EncodedSlice::utf16(self.utf16_slice());
+        if !text.is_latin1() {
+            return self;
+        }
+        let fill = |to: BorrowedCursor<'_, u8>| bun_highway::copy_u16_to_u8(self.utf16_slice(), to);
+        Self::try_latin1_with(text.len, fill).unwrap_or(self)
+    }
 }
 
 fn append_widened(to: BorrowedCursor<'_, u16>, latin1: &[u8]) {
```

**File**: `src/js/internal-for-testing.ts` (modified, +1/-0)
```diff
@@ -1017,6 +1017,7 @@ export const BunString_makeThreadShareableRefCountDelta: () => number = $newCppF
 /** Makes a new string thread-shareable, then makes it an atom as a property key does. `was..` is the string before the key, `is..` after it; `..InPlace` is whether that step kept the same string. */
 export const BunString_makeThreadShareableThenAtomize: () => {
   sharedInPlace: boolean;
+  wasHashed: boolean;
   wasAtom: boolean;
   wasThreadShareable: boolean;
   atomizedInPlace: boolean;
```

**File**: `src/jsc/JSString.rs` (modified, +0/-9)
```diff
@@ -408,10 +408,6 @@ unsafe extern "C" {
         value: JsLocal<'_>,
         global: &JSGlobalObject,
     ) -> Option<WTFString>;
-    safe fn JSC__Identifier__latin1AtomFor(
-        heap: &JsHeap<'_>,
-        string: &WTFStringImplStruct,
-    ) -> Option<WTFString>;
 }
 
 impl<'a> JsLocal<'a, JSString> {
@@ -686,11 +682,6 @@ impl<'a> JsHeap<'a> {
             _ => WTFString::try_copy(text).map(PreparedString::ToCreate),
         }
     }
-
-    /// The atom for a 16-bit string that could be an 8-bit one.
-    pub fn latin1_atom_for(&self, string: &WTFStringImplStruct) -> Option<WTFString> {
-        JSC__Identifier__latin1AtomFor(self, string)
-    }
 }
 
 type StringCell = Cell<Option<WTFString>>;
```

---

### Incident Patch 2: `900bce29` (2026-12-29)
**Commit Message**: Fix lost writes, hangs and wrong output in the runtime and tools (#51662)

### What does this PR do?

Assorted bug fixes in the runtime, bundler, package manager, formatter
and linter.

### How did you verify your code works?

Added tests.

---
_Generated by [Claude Code](https://claude.ai/code)_

---------

Co-authored-by: Jarred Sumner <[REDACTED_EMAIL]>

**File**: `docs/runtime/networking/fetch.mdx` (modified, +2/-2)
```diff
@@ -503,7 +503,7 @@ bun --fetch-preconnect https://bun.com ./my-script.ts
 
 Bun automatically reuses connections to the same host. This is called **connection pooling**, and it can significantly reduce the time spent establishing connections.
 
-An idle connection is reused for about 5 minutes. If the response has a `Keep-Alive: timeout=N` header, Bun stops reusing the connection 2 seconds before the server's timeout runs out, or halfway through it when `N` is less than 4. `timeout=0` means the connection isn't pooled. A request that reaches the server just as it closes an idle connection fails with `ECONNRESET`, and Bun only retries idempotent methods (`GET`, `HEAD`, `PUT`, `DELETE`, ...), never a `POST`. If your server closes idle connections early and doesn't send that header, set a shorter `keepAlive.idleTimeout` on a fetch session.
+An idle connection is reused for 5 minutes, including time that the computer sleeps. If the response has a `Keep-Alive: timeout=N` header, Bun stops reusing the connection 2 seconds before the server's timeout runs out, or halfway through it when `N` is less than 4. `timeout=0` means the connection isn't pooled. A request that reaches the server just as it closes an idle connection fails with `ECONNRESET`, and Bun only retries idempotent methods (`GET`, `HEAD`, `PUT`, `DELETE`, ...), never a `POST`. If your server closes idle connections early and doesn't send that header, set a shorter `keepAlive.idleTimeout` on a fetch session.
 
 Each process has one pool of idle connections for plain HTTP, one for HTTPS, and one for each custom `tls` configuration. A pool holds up to 64 connections, including connections through a proxy and HTTP/2 sessions. When it's full, Bun closes the connection that has been idle the longest. `BUN_CONFIG_MAX_HTTP_REQUESTS` limits simultaneous requests and doesn't change the pool size.
 
@@ -533,7 +533,7 @@ An option given on the request takes precedence over the session's, `proxy: fals
 
 The constructor throws for a `proxy` or a `tls.checkServerIdentity` that it cannot use, such as `proxy: 8080`, a `proxy` object without a `url`, or a `checkServerIdentity` that is not a function. For `proxy`, only `undefined`, `null` and `""` mean no option. On a request, `fetch` ignores such a `proxy` (`true` throws), and the request keeps the proxy of its session or of the environment.
 
-A connection that has been idle for `idleTimeout` seconds (rounded up to a whole second) is never reused. A server's `Keep-Alive: timeout=N` header can only shorten that. Bun checks socket timers every 4 seconds, so the connection itself can stay open up to 4 seconds longer. If you don't set `idleTimeout`, only that timer enforces the 5 minute default.
+A connection that has been idle for `idleTimeout` seconds (rounded up to a whole second) is never reused. A server's `Keep-Alive: timeout=N` header can only shorten that. Bun checks socket timers every 4 seconds, so the connection itself can stay open up to 4 seconds longer. Time asleep counts as idle, and the timers fall behind by it.
 
 Without `maxIdleSockets` a session has no limit of its own. The idle connections of all sessions and of plain `fetch` share one bounded pool per kind. When that pool is full, Bun closes the longest-idle connection in it, whichever session it belongs to. A `maxIdleSockets` above the size of the pool has no effect.
 
```

**File**: `docs/runtime/s3.mdx` (modified, +2/-0)
```diff
@@ -179,6 +179,8 @@ for (let i = 0; i < 10; i++) {
 await writer.end();
 ```
 
+If the upload fails, the pending `flush()` and `end()` calls reject. If none is pending, the next one rejects. The error is reported once: a later `end()` returns 0.
+
 ---
 
 ## Presigning URLs
```

**File**: `docs/runtime/sql.mdx` (modified, +1/-1)
```diff
@@ -1597,7 +1597,7 @@ const { count } = await query; // 2
 - Both streams apply backpressure, so memory use stays flat however large the table is.
 - `COPY` takes no `${value}` parameters. `sql("name")` identifiers work.
 - Call `writable()` or `readable()` before the query starts. Both start it.
-- The connection runs nothing else until the `COPY` ends, so always close or abort the `WritableStream`.
+- The connection runs nothing else until the `COPY` ends, so always close or abort the `WritableStream`. On a pool with `max` above 1, the `COPY` waits for an idle connection, and other queries use the other connections.
 - Bun aborts a stream that is still open when its transaction, savepoint or reservation ends. Nothing of the `COPY` is stored, and `sql.begin` rolls back and rejects with the error of the `COPY`. Await `writer.close()` or `pipeTo()`, or read the stream to its end, before the callback returns or you call `release()`.
 - `query.cancel()`, `reader.cancel()` and leaving a `for await` loop end the `COPY`.
 - For Node.js streams, wrap them with `Readable.fromWeb()` and `Writable.fromWeb()`.
```

**File**: `mordant-baseline/tested_then_indexed/src.shell_parser.parse.rs.toml` (modified, +1/-1)
```diff
@@ -1,2 +1,2 @@
 [bun_shell_parser]
-"tested_then_indexed:src/shell_parser/parse.rs" = 4
+"tested_then_indexed:src/shell_parser/parse.rs" = 3
```

**File**: `patches/boringssl/pem-byte-order-mark.patch` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+Skip a UTF-8 byte order mark where a PEM read starts, as OpenSSL does
+(sanitize_line in crypto/pem/pem_lib.c).
+
+Some Windows tools write one. BoringSSL does not take the line for a BEGIN line
+then, and passes over the whole block.
+
+--- a/crypto/pem/pem_lib.cc
++++ b/crypto/pem/pem_lib.cc
+@@ -571,13 +571,18 @@
+   char buf[256];  // 254 characters + newline + \0.
+   buf[254] = '\0';
+   // Invariant: buf[254] < ' '. It may get overwritten by '\n' or '\0' only.
+-  for (;;) {
++  for (bool first_line = true;; first_line = false) {
+     int i = BIO_gets(bp, buf, 254);
+     if (i <= 0) {
+       OPENSSL_PUT_ERROR(PEM, PEM_R_NO_START_LINE);
+       return 0;
+     }
+ 
++    if (first_line && strncmp(buf, "\xef\xbb\xbf", 3) == 0) {
++      i -= 3;
++      OPENSSL_memmove(buf, buf + 3, i + 1);
++    }
++
+     while ((i >= 0) && (buf[i] <= ' ')) {
+       i--;
+     }
```

**File**: `patches/boringssl/prefer-issuer-in-date.patch` (added, +43/-0)
```diff
@@ -0,0 +1,43 @@
+Prefer an issuer that is in date, as OpenSSL's X509_STORE_CTX_get1_issuer does.
+
+Without X509_V_FLAG_IGNORE_EXPIRED_TRUST_ANCHORS BoringSSL takes the first
+match, so the chain that it completes for a lone leaf can hold an expired
+intermediate although the store has its renewal too. Verification of a peer has
+the flag, and does not change.
+
+--- a/crypto/x509/x509_lu.cc
++++ b/crypto/x509/x509_lu.cc
+@@ -735,8 +735,8 @@
+   return impl->lazy_cert_sets.Push(UpRef(FromOpaque(set))) ? 1 : 0;
+ }
+ 
+-int X509_STORE_CTX_get1_issuer(X509 **out_issuer, X509_STORE_CTX *ctx,
+-                               const X509 *x) {
++static int get1_first_issuer(X509 **out_issuer, X509_STORE_CTX *ctx,
++                             const X509 *x) {
+   X509_OBJECT obj;
+   X509_NAME *xn = X509_get_issuer_name(x);
+   if (!X509_STORE_CTX_get_by_subject(ctx, X509_LU_X509, xn, &obj)) {
+@@ -780,6 +780,22 @@
+   return 0;
+ }
+ 
++int X509_STORE_CTX_get1_issuer(X509 **out_issuer, X509_STORE_CTX *ctx,
++                               const X509 *x) {
++  if (!(ctx->param->flags & X509_V_FLAG_IGNORE_EXPIRED_TRUST_ANCHORS)) {
++    // Prefer an issuer that is in date. `param` is not shared with the store.
++    ctx->param->flags |= X509_V_FLAG_IGNORE_EXPIRED_TRUST_ANCHORS;
++    int found = get1_first_issuer(out_issuer, ctx, x);
++    X509_VERIFY_PARAM_clear_flags(ctx->param,
++                                  X509_V_FLAG_IGNORE_EXPIRED_TRUST_ANCHORS);
++    ctx->ignored_anchor_error = 0;
++    if (found) {
++      return 1;
++    }
++  }
++  return get1_first_issuer(out_issuer, ctx, x);
++}
++
+ int X509_STORE_set_flags(X509_STORE *ctx, unsigned long flags) {
+   auto *impl = FromOpaque(ctx);
+   return X509_VERIFY_PARAM_set_flags(impl->param.get(), flags);
```

**File**: `scripts/build/deps/boringssl.ts` (modified, +2/-0)
```diff
@@ -43,6 +43,8 @@ export const boringssl: Dependency = {
     "patches/boringssl/credentials-inherit-sigalgs.patch",
     "patches/boringssl/record-buffer-allocator.patch",
     "patches/boringssl/psk-cipher-aliases.patch",
+    "patches/boringssl/pem-byte-order-mark.patch",
+    "patches/boringssl/prefer-issuer-in-date.patch",
   ],
 
   build: cfg => {
```

**File**: `src/aot/lower/switch/loops_by_case.rs` (modified, +8/-10)
```diff
@@ -99,22 +99,15 @@ impl FunctionLowering<'_, '_, '_, '_, '_> {
         Some(comparisons)
     }
 
-    fn is_stored_in(&self, variable: SymbolId, statement: StmtId) -> bool {
-        let hir = self.file.hir;
-        let (start, end) = (hir[statement].start, hir[statement].loc.end);
-        let stores = self.file.bound.stores_to(variable);
-        stores
-            .iter()
-            .any(|store| (start..end).contains(&hir[store.target].pos))
-    }
-
     /// The variable whose cases an innermost loop over elements tells apart, and a comparison with each constant.
     fn find_cases_of_loop(&mut self, statement: StmtId) -> Option<Vec<Comparison>> {
         let (hir, bound) = (self.file.hir, self.file.bound);
         let mut pending = Vec::new();
         push_children(hir, TreeNode::Stmt(statement), &mut pending);
         let mut comparisons = Vec::new();
         let mut declared = Vec::new();
+        // Not by their places: a loop that the React Compiler has written has no range.
+        let mut stored = Vec::new();
         let mut accesses_element = false;
         while let Some(node) = pending.pop() {
             match node {
@@ -130,6 +123,9 @@ impl FunctionLowering<'_, '_, '_, '_, '_> {
                     | ExprKind::TaggedTemplate(_)
                     | ExprKind::Regex { .. }
                     | ExprKind::ImportCall { .. } => return None,
+                    ExprKind::Ident(_) if bound.is_store_target(expression) => {
+                        stored.push(expression);
+                    }
                     ExprKind::Index { index, .. } => {
                         accesses_element |=
                             !matches!(hir[index].kind, ExprKind::Number(_) | ExprKind::String(_));
@@ -165,7 +161,9 @@ impl FunctionLowering<'_, '_, '_, '_, '_> {
             }
         }
         for variable in variables {
-            if declared.contains(&variable) || self.is_stored_in(variable, statement) {
+            let stores = bound.stores_to(variable);
+            let find = |it| stores.binary_search_by_key(it, |store| store.target);
+            if declared.contains(&variable) || stored.iter().any(|it| find(it).is_ok()) {
                 continue;
             }
             let mut cases: Vec<Comparison> = Vec::new();
```

#### Recent Merged Pull Requests:
- **PR #51863** (2026-12-30): Fix slowdowns and an ignored import type since atoms are shared by threads (@sosukesuzuki)
- **PR #51862** (closed): [DO NOT MERGE] ci: Reproduce a verify-baseline hang on Windows (@sosukesuzuki)
- **PR #51860** (2026-12-29): crypto: Align JWK wrapping and unwrapping with the spec (@sosukesuzuki)
- **PR #51821** (closed): docs: mention --dts in bundler 'Why bundle?' note (@k1yr5)
- **PR #51800** (2026-12-26): Pin the WebKit preview of oven-sh/WebKit#1257, and fix a mordant finding (@sosukesuzuki)
- **PR #51799** (2026-12-27): malloc: Make large buffers and Workers faster on macOS (@Jarred-Sumner)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
