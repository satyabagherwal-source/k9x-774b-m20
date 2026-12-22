# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T18:49:21.246Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T18:49:21.246Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 79%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `eb769f9e`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T18:48:32.109Z  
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
> **Harvest Timestamp**: 2026-12-22T18:48:32.105Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97562 stars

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
- **Issue #51559** (2026-12-22): **bun test: importOriginal() of a builtin that a preload already imported throws ENOENT**
  *Symptoms*: ### What version of Bun is running?  1.5.0+9749a871a  ### What platform is your computer?  Linux 7.0.0 x86_64  ### What steps can reproduce the bug?  ```ts // preload.ts import 'node:fs' ```  ```ts // fs.test.ts import { expect, it, vi } from 'vitest'  vi.mock('node:fs', async importOriginal => ({   ...(await importOriginal<typeof import('node:fs')>()),   cpSync: vi.fn(), }))  it('mocks a builtin with its original exports', async () => {   const fs = await import('node:fs')   expect(vi.isMockFunction(fs.cpSync)).toBe(true) }) ```  ```sh bun test --preload ./preload.ts ./fs.test.ts ```  ### What is the expected behavior?  The test passes, as it does without the preload (`bun test ./fs.test.ts`): `importOriginal()` gives the builtin's real exports.  ### What do you see instead?  ``` error: Could not read "node:fs": No such file or directory (ENOENT) (fail) mocks a builtin with its original exports ```  The same happens with `--isolate`, and for `node:os`.  ### Additional information  It needs a builtin that is already loaded through a static ESM import. These preloads pass:  - one that imports only a different builtin - one that uses `require('node:fs')` - one that uses `process.getBuiltinModule('node:fs')`  A factory that doesn't call `importOriginal()` also passes.  Related pull requests and issues:  - #48305 describes this error and has a fix with tests. It was closed as stale without a review, and it notes that no issue exists. This is that issue. - #48702 has the same setu

- **Issue #51518** (2026-12-21): **build(arm64): rustCpuTargetFlags() rejects -march=native and flags.ts has no CPU target override**
  *Symptoms*: ### What version of Bun is running?  Building from source: `bun-v1.5.0` (verified still present on `main` at `62afa8fb`  ### What platform is your computer?  Linux aarch64 and x86_64 (building from source with package-manager CPU flags such as `-march=native`)  ### What steps can reproduce the bug?  1. Replace the hardcoded ARM64 target flag `-march=armv8-a+crc` in `scripts/build/flags.ts` (line 86) with `-march=native` (for example, `HOMEBREW_OPTFLAGS` during `brew install --build-from-source` on Linux ARM64). 2. Run configure / `bun run build:release:local`.  ### What is the expected behavior?  `rustCpuTargetFlags()` in `scripts/build/rust.ts` should accept `-march=native` on ARM64 (translating it to `-Ctarget-cpu=native`, just as `-mcpu=native` already translates via `kind === "cpu"` and `-march=native` already translates on x64), and the build configuration should support a clean flag or option to override the default target CPU flags in `scripts/build/flags.ts` for source packagers.  ### What do you see instead?  `rustCpuTargetFlags()` in `scripts/build/rust.ts` (lines 140-161) fails during configure with:  ```text rustCpuTargetFlags() only knows how to spell -march=armv8-a, not -march=native ```  Relevant code on `main` (`scripts/build/rust.ts` lines 149-156):  ```ts     if (kind === "tune") {       rustflags.push(`-Ztune-cpu=${value}`);     } else if (kind === "cpu" || cfg.x64) {       rustflags.push(`-Ctarget-cpu=${value}`);     } else {       const [level, ...extensi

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

### Incident Patch 1: `00feebc7` (2026-12-21)
**Commit Message**: Bump WebKit: fix bun compile aborts and slow for-of over typed arrays (#51472)

<!-- claude-projects-attribution: {"github_login":"sosukesuzuki"} -->

### What does this PR do?

Fixes #51275
Fixes #51197

Moves WebKit from 98ba5155 to 2835cb4e, a build of its `main`. Nothing
under `src/` changes.

- **`bun compile` on two or more threads** sometimes aborted with
`Stopped while compiling in scan and Link.`, crashed or didn't end
(oven-sh/WebKit#1217). For each `{ ...record }` the compiler makes a
type, and it did so on every thread, in a table that is meant for one.
- **`for...of` over a typed array** made an object at each step in loops
that optimized code enters while they run (oven-sh/WebKit#1226). Bun
1.5.0 enters that code earlier than 1.4.5, so it was slower.

The range also has:

- oven-sh/WebKit#1222: `--aot` builds take about 5-10% less time on 16
cores, with the same output.
- oven-sh/WebKit#1218: nine fixes for wrong answers and crashes with
`--aot`. Their whole-program tests are in #51388.
- oven-sh/WebKit#1225: thenable jobs, errors of Proxy calls and
`f.arguments` use the right realm.

This replaces #51389 and #51267, which pin preview builds. Their tests
are here. 23 

**File**: `scripts/build/deps/webkit.sha256` (modified, +58/-58)
```diff
@@ -1,58 +1,58 @@
-d029f3aa5d6817e3e07620a3568860efafdf9129359c8fa4395948da4eed8243  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-aot-sources.tar.gz
-0393d46c7fabb12b7767cc8dd2522fde20fe2a74ca0d4564277a85191199e97a  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-freebsd-amd64-debug.tar.gz
-e6220aa7b060b6b97885e66f7f36820dc1082c53dfe388ebc198e642c06a31e4  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-freebsd-amd64-lto.tar.gz
-59e569b0253b42f51643a46766e90839993d18dd2487822132b066027eb5d6b7  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-freebsd-amd64.tar.gz
-46947fdbc44bc17271c4a5796ec5e8009bcea4a062c48ddd8aefe433387ba338  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-freebsd-arm64-debug.tar.gz
-43d8c8c5f15745026767f21f7606592bc99c1ebd4461764d51b2dadabe9ad5a0  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-freebsd-arm64-lto.tar.gz
-d5f58e19f7776e959b3f9a69992ab734d5066b2bac7106a8b997c964036beb06  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-freebsd-arm64.tar.gz
-52dd73b14622a85c45e3d187f42b8d67b29c5e7b12f0efb0d1ce916280d655bd  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-android-debug.tar.gz
-daf7a38d53bc131de8cc7716e72a0da44167e2545a4096eeadc263bf13a058d1  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-android-lto.tar.gz
-597eab2fcdde87f6175cf2e94de1815ed651eb59d0c0221db890f2b75611ee60  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-android.tar.gz
-ba0801316cf23f0f0c9e868ef61c08a4d000c72123a4f73c092816f007828746  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-asan.tar.gz
-ee4201487ef89f29493f8bf35f186fe30a2e845ef51d3908caf0525a7ceccefa  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-assertions-coverage.tar.gz
-84414d41c89ef570c47abeac4597dfef233f41ba2b447cd0da8c8003081c5a88  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-assertions.tar.gz
-3ad5872a588d5383a0aaa66a82920949da89b71201bad7b509edca9c6b3ec793  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-coverage.tar.gz
-22075e286995ad04a9a89a1093ce6209ebe41040fd0b3a6a7e3e0575e1216165  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-debug-asan.tar.gz
-483c45159f17a3ff71e1f23bccd61387e0542df51273bc5326bd407c4e0c6f2e  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-debug.tar.gz
-59c7dab4baadccfb0da33e1ad56b1c2ec32a5db56feee550df2b8ba7cad69074  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-hardened.tar.gz
-97c386331e1d66a089ec448f11b4d832fa608d80051ee4d0a49c8fd94999e4f7  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-lto-hardened-hardened-malloc.tar.gz
-c82ef89f519fed16f90b9f552626209536cd3a4e9f7e368483be32c662c7fd74  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-lto-hardened-no-webassembly-hardened-malloc.tar.gz
-5d2713e95fcda24bdc02dc143518743e7cd59287a707f4c8b7bfc838b6fb7c66  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-lto-hardened-no-webassembly.tar.gz
-5282554f13347a4a1a1aa25fe3eeff786adddb16300647e22176a8b4f074b754  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-lto-hardened.tar.gz
-0082cf1a03ccb8586bb845153c95c763c4b8961d60e6ab9be14ac90fdf9a041e  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-lto.tar.gz
-5d38b352b2f9c1628776279cc69679fb2c0ca7a5b7e8faafbcc08bbbe6d2a4a5  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-musl-debug.tar.gz
-b041b4c055ca3da1de7d55ab5e6221e0a0748ec4dcf68069523972ca9e10370a  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-musl-lto.tar.gz
-cc20059eea15316bfc9e59f7660bee204b1be57b0072281409c570804a76bdb9  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64-musl.tar.gz
-d2d400108438ced173a3d24868c749cc1bc056ec98be67ec3b414bc8b5d45bac  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-amd64.tar.gz
-1109fd982150caffe450a39ba5c6d65df421ee206262d978f8919f86861e29bc  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-arm64-android-debug.tar.gz
-5b0afadaf55c8fb40c35bacd7e44488f358d9547df6eef6c06812dc842a73d39  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-arm64-android-lto.tar.gz
-7fea531feecb79591734098601ab41c287ec274131b551b3d9b564d550fcf014  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-arm64-android.tar.gz
-79309ec4b5a9aa6207723184e36bc5dd65d41f15bcd3d051750e8cf86f97fcbb  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-arm64-asan.tar.gz
-324901d525fdc6ac83ec8b5ac4220c8ffb39da4eadae411f1f52502911fe1f3b  autobuild-98ba5155977261a0fdb17431816ab17b7fff031b/bun-webkit-linux-arm64-assertions-coverage.tar.gz
-c2493521790806b59452ea836f8d792082b31f82d5a3a7f4e0f012
```

**File**: `scripts/build/deps/webkit.ts` (modified, +1/-1)
```diff
@@ -6,7 +6,7 @@
  * After changing it, run `bun run pin-webkit`: webkit.sha256 pins the sha256
  * of this version's tarballs, and a build refuses one that is not in there.
  */
-export const WEBKIT_VERSION = "autobuild-98ba5155977261a0fdb17431816ab17b7fff031b";
+export const WEBKIT_VERSION = "autobuild-2835cb4ec3883183e65e556c213ca99840a0697c";
 
 /**
  * The commit that the tarballs of a preview are built from. Its tag, `autobuild-preview-pr-<N>-<sha8>`, only has the
```

**File**: `test/aot/builds-on-one-thread-and-on-several-give-the-same-bytes.test.ts` (modified, +75/-0)
```diff
@@ -151,6 +151,48 @@ console.log(run());
   };
 }
 
+// `{ ...record }` keeps the layouts of `record` where it holds only literals, and the build lists them for each copy, as a type. Each function here copies a pair that no other type names.
+// The threads that looked for the copies once made those types themselves, all in the one table of the build: a build on two threads or more ended with `panic: abort() called`,
+// with `Segmentation fault`, or not at all (#51275). The method laid on a second prototype makes the build unite two sets of layouts when the copies are listed, which is where it aborted.
+function writeCopiesOfRecords() {
+  const files: Record<string, string> = {};
+  const imports: string[] = [];
+  const calls: string[] = [];
+  for (let module = 0; module < 12; module++) {
+    const functions: string[] = [];
+    for (let index = 0; index < 50; index++) {
+      const id = `${module}_${index}`;
+      functions.push(`export function copy${id}(flag) {
+  const record = flag ? { a${id}: 1, b${id}: "x" } : { c${id}: 2, d${id}: true };
+  const copied = { ...record };
+  return Object.keys(copied).length;
+}`);
+      calls.push(`count += m${module}.copy${id}(flag);`);
+    }
+    files[`m${module}.mjs`] = functions.join("\n") + "\n";
+    imports.push(`import * as m${module} from "./m${module}.mjs";`);
+  }
+  files["entry.mjs"] = `${imports.join("\n")}
+const flag = process.argv.length > 2;
+let count = 0;
+${calls.join("\n")}
+// A pair of literals that is a type before the copies are listed.
+function pair(flag) {
+  return flag ? { first1: 1, first2: "x" } : { second1: 2, second2: true };
+}
+class Mixin {
+  constructor() { this.name = "mixin"; }
+  hello() { return "hello " + this.name; }
+}
+class Subject {
+  constructor() { this.name = "subject"; this.size = 1; }
+}
+Subject.prototype.hello = Mixin.prototype.hello;
+console.log(count, Object.keys(pair(flag)).length, new Mixin().hello(), new Subject().hello());
+`;
+  return files;
+}
+
 describe.skipIf(!!unsupported)("compile/aot/builds-on-one-thread-and-on-several-give-the-same-bytes", () => {
   const folder = String(tempDir("aot-same-bytes-by-threads", sources));
   const folderOfNamedTypes = String(tempDir("aot-same-bytes-by-threads-named-types", sourcesOfNamedTypes));
@@ -165,6 +207,7 @@ describe.skipIf(!!unsupported)("compile/aot/builds-on-one-thread-and-on-several-
   );
   const folderOfVariances = String(tempDir("aot-same-bytes-by-threads-variances", writeRingOfVariances()));
   const folderOfComparators = String(tempDir("aot-same-bytes-by-threads-comparators", writeComparators()));
+  const folderOfCopies = String(tempDir("aot-same-bytes-by-threads-copies", writeCopiesOfRecords()));
   afterAll(() => {
     for (const each of [
       folder,
@@ -174,6 +217,7 @@ describe.skipIf(!!unsupported)("compile/aot/builds-on-one-thread-and-on-several-
       folderOfOwnAlias,
       folderOfVariances,
       folderOfComparators,
+      folderOfCopies,
     ])
       rmSync(each, { recursive: true, force: true });
   });
@@ -274,6 +318,37 @@ describe.skipIf(!!unsupported)("compile/aot/builds-on-one-thread-and-on-several-
     });
   }, 600_000);
 
+  test("builds of 600 functions that each copy a record of their own are equal on one thread and on many", async () => {
+    await slot(async () => {
+      const hashes = await hashBuilds(folderOfCopies, "./entry.mjs", [1, 2, 4, 8]);
+      expect(hashes).toEqual(hashes.map(() => hashes[0]));
+      const executable = join(folderOfCopies, isWindows ? "copies.exe" : "copies");
+      built(
+        await spawned(
+          [
+            bunExe(),
+            "build",
+            "--compile",
+            ...withoutDebugInformation,
+            "--aot",
+            "--aot-threads=8",
+            "./entry.mjs",
+            "--outfile",
+            executable,
+          ],
+          folderOfCopies,
+          bunEnv,
+        ),
+      );
+      const run = await spawned([executable], folderOfCopies, bunEnv);
+      expect({ stdout: run.stdout, stderr: run.stderr, exitCode: run.exitCode }).toEqual({
+        stdout: "1200 2 hello mixin hello subject\n",
+        stderr: "",
+        exitCode: 0,
+      });
+    });
+  });
+
   test("an alias that a package declares is trusted through no value, on any number of threads", async () => {
     await slot(async () => {
       const hashes = await hashBuilds(folderOfUnionFirst, "./entry.ts", [1, 4, 16, 32]);
```

**File**: `test/bundler/bundler_bytecode_portable.test.ts` (modified, +23/-23)
```diff
@@ -450,7 +450,7 @@ describe("bytecode cache portability", () => {
       {
         "builtin corpus": {
           "bytes": 4744,
-          "sha256": "82b07ffc7a5874206a37411c67045b605056db16aca42692885b688f7c6c06c1",
+          "sha256": "50c2d84876652dfe65bec6d84de3abbe692a4037302ec05f75bf8cc6b81e989f",
         },
         "builtin corpus strings": {
           "bytes": 1044,
@@ -460,35 +460,35 @@ describe("bytecode cache portability", () => {
           "js": "6127a6bdc29cf2ae7ff6e8aa21221d3b85a1d8ac603f8e95c6d6d11fc05ac786",
           "jsc": {
             "bytes": 1725360,
-            "sha256": "dc4333e6374410a7837f23f07c41e99e84075e4a75a72d63f90a8ce9e1b81eec",
+            "sha256": "55d2ed24bc59124a283f36b8a8b7df166d91ddb0dda332482bea7eeb8034ac76",
           },
         },
         "bun build --bytecode --minify features.js": {
           "js": "54215b4dab8fa07ac92e10166af03ed082cd3f74c1e53325973b30455af1b8da",
           "jsc": {
             "bytes": 41304,
-            "sha256": "7794d32a98058afc72990cc6d2ef7b415d09d244eaaa9b49e3fb0e056af94d0b",
+            "sha256": "8c2c77516e56d5380425f5a08fdeb070751d17c69391bc3139a5bea7153dc3dc",
           },
         },
         "bun build --bytecode --minify records.js": {
           "js": "6a54da95a1cfb9cad179d3e19c9ed5f41844e5f08d6332f949d8e79640d5fa07",
           "jsc": {
             "bytes": 78096,
-            "sha256": "f29ff53aeee31d741ceece98823d2213391bb92e4768d5a3baa22f171bb91cdf",
+            "sha256": "78f80c6b08a9f5ec444f7ca1bf82c3f940750fc2562635e28df08a35dfc3b2fe",
           },
         },
         "bun build --bytecode acorn/dist/acorn.mjs": {
           "js": "b2f4f79f111709ad69273585341b56aea68c254c3f125b96273ba225446e363e",
           "jsc": {
             "bytes": 236216,
-            "sha256": "15f4d344ba002649c283de90f13da9ae29af963795e46002fe59db1f54c35c7f",
+            "sha256": "16d5e0967628888dff0db0f4bcc6e4fb4513153a88a33db461e8528e73a37c7a",
           },
         },
         "bun build --bytecode all.js": {
           "js": "3fd14cb8a974dc1337986df74012a93f2fdaf6dedc9735591aaa51f243ab9b88",
           "jsc": {
             "bytes": 1869656,
-            "sha256": "d7a93d7a99a45c1c3d8f582b77d0fc7305b2c9ba6ca9764795e4bb2fbceccef0",
+            "sha256": "9e2a5c537b1d8a41284b462e91c896e8dd7b6354fd3c904c36e95516ad324cfb",
           },
         },
         "bun build --bytecode big.js": {
@@ -502,70 +502,70 @@ describe("bytecode cache portability", () => {
           "js": "858d66db317f680c47ed1772acb6bbfb2d6db1e5a11d66b73f285f810e393fa9",
           "jsc": {
             "bytes": 43192,
-            "sha256": "9224e624dd257b0d318345cd518156d38ca94e0f7310ffbb8e7fd461087e5089",
+            "sha256": "7dd14f1ead8f0463370e7f306e02696371ed0dc4a3e7f95ffca505732a43f3eb",
           },
         },
         "bun build --bytecode happy-dom/lib/index.js": {
           "js": "719c591e7a84c3b3edcd86d1c96f5c946ea5fb68621b7b2a1a82055577b7e620",
           "jsc": {
             "bytes": 2207280,
-            "sha256": "90d8f2ffe13b42e5e7943d32dccd6e555e93703e78fa9da4ebfbff5877f0cbfd",
+            "sha256": "9959f91c7f71f0f6359fb3ddb45a51c3a5163ce9d9aab9c4c58d3070d3392b20",
           },
         },
         "bun build --bytecode immutable/dist/immutable.es.js": {
           "js": "c569e7268d977222d0ed9c379749dc1fd86a058c738def01b0c8d2517aced510",
           "jsc": {
             "bytes": 238600,
-            "sha256": "3a81af7ff84169c4c154bf51f53b253556859e2ae3035f459a9d8b3a47bc9a1d",
+            "sha256": "aeceb08d785c35485d205f7b4eb11539bbd8ca6ff0014e5b88208be1a4b9078d",
           },
         },
         "bun build --bytecode libraries.js": {
           "js": "0253a5c6257de3564f8385864fe2f3bcd664bd186fb9d545b493c3ead2294295",
           "jsc": {
             "bytes": 20932488,
-            "sha256": "3db63ea89c1c41cef036b919a55b5acb0406a9ca013903d793d7d924d8dd4717",
+            "sha256": "4e35f3bc63bb06fbd724b31dd8cb68fbb470970b86ec665a579474d4bfa28b9a",
           },
         },
         "bun build --bytecode lodash/lodash.js": {
           "js": "e5c9b71bffb639e273ad82b0e8c4804c6dc5d9f79ebf63fa3be9ecbf4d2a734f",
           "jsc": {
             "bytes": 303280,
-            "sha256": "9085ddf270dfae41be6b547ff74a84d3dd3c119d0973275995a27b16acb34679",
+            "sha256": "3300f243375747393e7f4f7af2fbac969cce5569d9032cba663d430d5b09a466",
           },
         },
         "bun build --bytecode react-dom/cjs/react-dom.development.js": {
           "js": "17b4df4e96cb4ebb2f393bedd0561c79b2cb50b4c855a7d26dd5d6346c894718",
           "jsc": {
             "bytes": 827080,
-            "sha256": "07412f0ec1b87b58148252751e8a93e3c719d9a112ad3b3dce171346d9a28748",
+            "sha256": "136b2f385d09c151cc986f01394dff5b627c6b0293ea6305fd3082ff3821eac1",
           },
         },
         "bun build --bytecode records.js": {
           "js": "6eeca8b5faabbd73967a595e32d09d6d8608de839da65beb8fa5c77113c92472",
           "jsc": {
   
```

**File**: `test/js/bun/jsc-stress/fixtures/array-iterator-next-in-loop-entered-by-osr.js` (added, +110/-0)
```diff
@@ -0,0 +1,110 @@
+// @bun
+//@ runDefault("--useConcurrentJIT=0", "--thresholdForJITAfterWarmUp=10", "--thresholdForOptimizeAfterWarmUp=100", "--thresholdForFTLOptimizeAfterWarmUp=1000")
+
+// Each loop below runs in a function that is called once, so optimized code is entered at the loop (OSR entry) with
+// the for-of and %ArrayIteratorPrototype%.next inlined into it. The paths of next() that the loop takes late, or
+// once, have to give the same results there: the exhausted iterator, the other kinds, and the detached view.
+
+function shouldBe(actual, expected) {
+    if (actual !== expected)
+        throw new Error(`bad value: ${String(actual)}, expected: ${String(expected)}`);
+}
+
+const outerCount = testLoopCount * 2;
+
+function sumOf(iterable) {
+    let sum = 0;
+    for (const value of iterable)
+        sum += value;
+    return sum;
+}
+
+function sumInLoop(view) {
+    let total = 0;
+    for (let i = 0; i < outerCount; ++i)
+        total += sumOf(view);
+    return total;
+}
+
+function exhaustedInLoop(view) {
+    let total = 0;
+    let doneCount = 0;
+    for (let i = 0; i < outerCount; ++i) {
+        const iterator = view.values();
+        for (let result = iterator.next(); !result.done; result = iterator.next())
+            total += result.value;
+        if (i >= outerCount - 3) {
+            const result = iterator.next();
+            if (result.done && result.value === undefined)
+                ++doneCount;
+        }
+    }
+    shouldBe(doneCount, 3);
+    return total;
+}
+
+function kindsInLoop(view) {
+    let total = 0;
+    for (let i = 0; i < outerCount; ++i) {
+        total += sumOf(view);
+        if (i >= outerCount - 3) {
+            total += sumOf(view.keys());
+            for (const [index, value] of view.entries())
+                total += index * value;
+            const [first, , third] = view;
+            total += first + third;
+        }
+    }
+    return total;
+}
+
+function sumOfDetachingAt(view, detachAt) {
+    let sum = 0;
+    let step = 0;
+    for (const value of view) {
+        sum += value;
+        if (++step === detachAt)
+            view.buffer.transfer();
+    }
+    return sum;
+}
+
+// The view is detached between two steps of the last for-of, so that next() is what throws.
+function detachedInLoop(view) {
+    let total = 0;
+    let error;
+    try {
+        for (let i = 0; i < outerCount; ++i)
+            total += sumOfDetachingAt(view, i === outerCount - 1 ? 3 : -1);
+    } catch (e) {
+        error = e;
+    }
+    shouldBe(error instanceof TypeError, true);
+    shouldBe(error.message, "Underlying ArrayBuffer has been detached from the view or out-of-bounds");
+    shouldBe(view.length, 0);
+    return total;
+}
+
+function shrunkInLoop(buffer, view) {
+    let total = 0;
+    for (let i = 0; i < outerCount; ++i) {
+        if (i === outerCount - 2)
+            buffer.resize(2);
+        total += sumOf(view);
+    }
+    return total;
+}
+
+const elements = [1, 2, 3, 4, 5, 6, 7, 8];
+const sum = 36;
+
+shouldBe(sumInLoop(new Uint32Array(elements)), sum * outerCount);
+shouldBe(sumInLoop(new Float64Array(elements)), sum * outerCount);
+shouldBe(exhaustedInLoop(new Uint8Array(elements)), sum * outerCount);
+shouldBe(kindsInLoop(new Int16Array(elements)), sum * outerCount + 3 * (28 + 168 + 4));
+shouldBe(detachedInLoop(new Uint32Array(elements)), sum * (outerCount - 1));
+
+const buffer = new ArrayBuffer(8, { maxByteLength: 8 });
+const tracking = new Uint8Array(buffer);
+tracking.set(elements);
+shouldBe(shrunkInLoop(buffer, tracking), sum * (outerCount - 2) + 3 * 2);
```

**File**: `test/js/bun/jsc-stress/fixtures/array-iterator-next-typed-array-detached-or-exhausted.js` (added, +190/-0)
```diff
@@ -0,0 +1,190 @@
+// @bun
+function shouldBe(actual, expected) {
+    if (actual !== expected)
+        throw new Error(`bad value: ${String(actual)}, expected: ${String(expected)}`);
+}
+
+function shouldBeResult(result, value, done) {
+    shouldBe(typeof result, "object");
+    shouldBe(Object.getPrototypeOf(result), Object.prototype);
+    shouldBe(Object.keys(result).join(), "value,done");
+    shouldBe(result.value, value);
+    shouldBe(result.done, done);
+}
+
+function shouldThrowDetached(func) {
+    let error;
+    try {
+        func();
+    } catch (e) {
+        error = e;
+    }
+    if (!(error instanceof TypeError))
+        throw new Error(`bad error: ${String(error)}`);
+    shouldBe(error.message, "Underlying ArrayBuffer has been detached from the view or out-of-bounds");
+}
+
+const next = Object.getPrototypeOf([][Symbol.iterator]()).next;
+
+// An exhausted iterator does not look at its typed array again, so a view that is detached later does not throw.
+function exhaustedThenDetached() {
+    const view = new Uint8Array([1, 2]);
+    const iterator = view.values();
+    shouldBeResult(iterator.next(), 1, false);
+    shouldBeResult(iterator.next(), 2, false);
+    shouldBeResult(iterator.next(), undefined, true);
+    view.buffer.transfer();
+    shouldBe(view.length, 0);
+    shouldBeResult(iterator.next(), undefined, true);
+    shouldBeResult(next.call(iterator), undefined, true);
+}
+noInline(exhaustedThenDetached);
+
+// A view that is detached between two steps throws, and the iterator stays where it was.
+function detachedBetweenSteps(method) {
+    const view = new Uint16Array([1, 2, 3]);
+    const iterator = view[method]();
+    shouldBe(iterator.next().done, false);
+    view.buffer.transfer();
+    shouldThrowDetached(() => iterator.next());
+    shouldThrowDetached(() => iterator.next());
+}
+noInline(detachedBetweenSteps);
+
+// A view that is detached before the first step throws.
+function detachedBeforeFirstStep() {
+    const view = new Float64Array(4);
+    const iterator = view.values();
+    view.buffer.transfer();
+    shouldThrowDetached(() => iterator.next());
+    shouldThrowDetached(() => {
+        for (const value of view)
+            throw new Error(`bad value: ${value}`);
+    });
+}
+noInline(detachedBeforeFirstStep);
+
+// A view of a fixed length that the buffer no longer covers is out of bounds: it throws, until the buffer grows again.
+function outOfBoundsBetweenSteps() {
+    const buffer = new ArrayBuffer(8, { maxByteLength: 16 });
+    const view = new Uint8Array(buffer, 4, 4);
+    view.set([1, 2, 3, 4]);
+    const iterator = view.values();
+    shouldBeResult(iterator.next(), 1, false);
+    buffer.resize(6);
+    shouldThrowDetached(() => iterator.next());
+    buffer.resize(8);
+    shouldBeResult(iterator.next(), 2, false);
+    shouldBeResult(iterator.next(), 0, false);
+    shouldBeResult(iterator.next(), 0, false);
+    shouldBeResult(iterator.next(), undefined, true);
+    buffer.resize(0);
+    shouldBeResult(iterator.next(), undefined, true);
+}
+noInline(outOfBoundsBetweenSteps);
+
+// A view that tracks the length of its buffer reads the length again at every step.
+function lengthTrackingView() {
+    const buffer = new ArrayBuffer(2, { maxByteLength: 8 });
+    const view = new Uint8Array(buffer);
+    view.set([1, 2]);
+    const iterator = view.values();
+    shouldBeResult(iterator.next(), 1, false);
+    buffer.resize(4);
+    view.set([3, 4], 2);
+    shouldBeResult(iterator.next(), 2, false);
+    shouldBeResult(iterator.next(), 3, false);
+    buffer.resize(3);
+    shouldBeResult(iterator.next(), undefined, true);
+    buffer.resize(8);
+    shouldBeResult(iterator.next(), undefined, true);
+}
+noInline(lengthTrackingView);
+
+// An array-like whose length getter exhausts the iterator during the step: that step still returns a value.
+function reentrantLength() {
+    let iterator;
+    let calls = 0;
+    const arrayLike = {
+        get length() {
+            if (++calls === 2) {
+                while (!iterator.next().done);
+            }
+            return 3;
+        },
+        0: "a",
+        1: "b",
+        2: "c",
+    };
+    iterator = Array.prototype.values.call(arrayLike);
+    shouldBeResult(iterator.next(), "a", false);
+    shouldBeResult(iterator.next(), "b", false);
+    shouldBeResult(iterator.next(), undefined, true);
+}
+noInline(reentrantLength);
+
+function kinds() {
+    const view = new Int32Array([7, 8]);
+    const keys = view.keys();
+    shouldBeResult(keys.next(), 0, false);
+    shouldBeResult(keys.next(), 1, false);
+    shouldBeResult(keys.next(), undefined, true);
+    shouldBeResult(keys.next(), undefined, true);
+
+    const entries = view.entries();
+    let entry = entries.next();
+    shouldBe(entry.done, false);
+    shouldBe(entry.value.join(), "0,7");
+    entry = entries.next();
+    shouldBe(entry.done, false);
+    shouldBe(entry.value.join(), "1,8");
+    shouldBeResult(
```

**File**: `test/js/bun/jsc-stress/jsc-stress.test.ts` (modified, +2/-0)
```diff
@@ -195,6 +195,8 @@ const jsFixtures = [
   "array-prototype-flat-trailing-holes-and-empty-arrays.js",
   "big-int-to-string-small.js",
   "typedarray-constructor-iterator-before-length.js",
+  "array-iterator-next-typed-array-detached-or-exhausted.js",
+  "array-iterator-next-in-loop-entered-by-osr.js",
   // Reoptimization: after a watchpoint fires, and after exits at the entry of optimized code
   "recompile-after-watchpoints-fire-one-after-another.js",
   "repeated-entry-exits-accumulate-baseline-time.js",
```

**File**: `test/js/bun/jsc/for-of-typed-array-in-loop-entered-by-osr.test.ts` (added, +71/-0)
```diff
@@ -0,0 +1,71 @@
+import { expect, test } from "bun:test";
+import { bunEnv, bunExe, tempDir } from "harness";
+
+// The loop of each program runs once, so optimized code enters it at its header (OSR entry) with work() and
+// %ArrayIteratorPrototype%.next inlined into it. There the { value, done } object of each step must not be allocated,
+// as it is not when work() is compiled alone. BUN_JSC_logGC prints "Requesting GC" each time the allocations of the
+// program fill the heap, which these programs do not do unless each step allocates.
+const tierUpSoon = {
+  BUN_JSC_useConcurrentJIT: "0",
+  BUN_JSC_thresholdForJITAfterWarmUp: "10",
+  BUN_JSC_thresholdForOptimizeAfterWarmUp: "100",
+  BUN_JSC_thresholdForFTLOptimizeAfterWarmUp: "1000",
+};
+
+const setup = `
+  const values = new Uint32Array(1024);
+  for (let i = 0; i < values.length; i++) values[i] = i;
+`;
+const loop = `
+  let checksum = 0;
+  for (let i = 0; i < 20000; i++) checksum += work();
+  console.log(checksum);
+`;
+
+const programs: Record<string, [source: string, output: string]> = {
+  "for-of over a typed array": [
+    `${setup} function work() { let sum = 0; for (const value of values) sum += value; return sum; } ${loop}`,
+    "10475520000",
+  ],
+  "for-of over the keys of a typed array": [
+    `${setup} function work() { let sum = 0; for (const key of values.keys()) sum += key; return sum; } ${loop}`,
+    "10475520000",
+  ],
+  "for-of over a Buffer": [
+    `const values = Buffer.alloc(1024, 3);
+     function work() { let sum = 0; for (const value of values) sum += value; return sum; } ${loop}`,
+    "61440000",
+  ],
+  "for-of over the values of an array-like": [
+    `const values = { length: 1024 }; for (let i = 0; i < 1024; i++) values[i] = i;
+     function work() { let sum = 0; for (const value of Array.prototype.values.call(values)) sum += value; return sum; }
+     ${loop}`,
+    "10475520000",
+  ],
+  "for-of over a typed array after an exhausted iterator was stepped": [
+    `${setup} const exhausted = values.values(); for (const value of exhausted); exhausted.next();
+     function work() { let sum = 0; for (const value of values) sum += value; return sum; } ${loop}`,
+    "10475520000",
+  ],
+};
+
+for (const [name, [source, output]] of Object.entries(programs)) {
+  test.concurrent(`${name} allocates no iterator result in a loop entered by OSR`, async () => {
+    using dir = tempDir("for-of-osr-entry", { "program.mjs": source });
+
+    await using proc = Bun.spawn({
+      cmd: [bunExe(), "program.mjs"],
+      env: { ...bunEnv, ...tierUpSoon, BUN_JSC_logGC: "1" },
+      cwd: String(dir),
+      stdout: "pipe",
+      stderr: "pipe",
+    });
+    const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
+    const lines = (stdout + stderr).split("\n");
+
+    expect(lines.filter(line => /^\d+$/.test(line))).toEqual([output]);
+    // With 32 bytes allocated at each of the 20,480,000 steps, a run requests 40 to 78 collections.
+    expect(lines.filter(line => line.startsWith("Requesting GC")).length).toBeLessThan(5);
+    expect(exitCode).toBe(0);
+  });
+}
```

---

### Incident Patch 2: `1be6586e` (2026-12-22)
**Commit Message**: bun build: Fix regressions in bundles that use `exports` (#51485)

<!-- claude-projects-attribution: {"github_login":"sosukesuzuki"} -->

### What does this PR do?

#51228 broke code that works in Bun 1.5.0. It had two separate halves: a fix for `--aot` (#51171), and a change to builds without `--aot`. This PR takes out the second half and repairs the first.

I built main with each half reverted to see which one causes what:

| Regression since 1.5.0 | Caused by |
|---|---|
| With `--splitting`, the chunk of a `"sideEffects": false` barrel that uses `exports` doesn't load: it exports a name that it doesn't declare | `bun build` half |
| Wrong `Ambiguous import` error for a TypeScript type that two barrels re-export | `bun build` half |
| A bundled TypeScript file with `if (typeof exports !== "undefined") exports.a = a` also crashes when only another name is imported from it | `bun build` half |
| 40,000 lines of `if (c) exports.n1 = 1` take 15 s to build instead of 0.3 s | `bun build` half |
| `foo is not a function` with `--aot` when a file stores a name on `exports` that its `export *` also brings | `--aot` half |

**The `bun build` half** is reverted: `src/js_parser`, `src/bundl

**File**: `src/aot/load/stores_to_exports.rs` (modified, +206/-14)
```diff
@@ -1,17 +1,20 @@
-//! `exports.name = value` in a file with `export` statements. `bun build` takes `exports` for the namespace of such a
-//! file, so the name becomes one of its exports.
+//! `exports.name = value` in a file with `export` statements. With `--aot`, `exports` is the namespace of such a file, so
+//! the name becomes one of its exports. `bun build` without `--aot` does not do this.
 
 use bun_sema::atom::{Atom, Interner, known};
-use bun_sema::bind::{Binding, Bound, CommonJsVariable, Parent};
+use bun_sema::bind::{Binding, BindingKind, Bound, CommonJsVariable, Parent};
 use bun_sema::fold::Decisions;
 use bun_sema::hir::{
     BinOp, Chain, Export, ExportId, ExportSpec, ExprId, ExprKind, File, FileBuilder, Flags,
     PatKind, ResolutionMode, Span, StmtId, StmtKind, TextRange, TypeNodeId, UnOp, VarDecl, VarKind,
 };
 use bun_sema::resolve::TreeChange;
 use bun_sema::session::Arena;
+use bun_sort::SortByNumber;
+use rustc_hash::{FxHashMap, FxHashSet};
 
 use crate::load::react_compiler::module_items::finish_file;
+use core::ops::Range;
 
 /// No name in the text of a file begins with it.
 const VARIABLE_PREFIX: &[u8] = b"%exports:";
@@ -29,6 +32,8 @@ struct Uses {
     /// `typeof exports`, `typeof module` and `typeof module.exports`, with what each gives in other builds. What the
     /// first two guard exports nothing.
     checks: Vec<(ExprId, Atom)>,
+    /// Where else the text has `exports` or `module`, sorted.
+    used_at: Vec<u32>,
 }
 
 fn find_uses(hir: &File<'_>, bound: &Bound<'_>, decisions: &Decisions<'_>) -> Uses {
@@ -60,6 +65,7 @@ fn find_uses(hir: &File<'_>, bound: &Bound<'_>, decisions: &Decisions<'_>) -> Us
         let of_object = object
             .filter(|&it| it != ident)
             .map(|it| (it, known::object));
+        let check_count = uses.checks.len();
         for (operand, answer) in [Some((ident, known::undefined)), of_object]
             .into_iter()
             .flatten()
@@ -76,7 +82,11 @@ fn find_uses(hir: &File<'_>, bound: &Bound<'_>, decisions: &Decisions<'_>) -> Us
                 uses.checks.push((check, answer));
             }
         }
+        if uses.checks.len() == check_count {
+            uses.used_at.push(hir[ident].pos);
+        }
     }
+    uses.used_at.sort_by_u32(|&at| at);
     uses
 }
 
@@ -87,22 +97,113 @@ fn find_stored_names(hir: &File<'_>, bound: &Bound<'_>, members: &[Member]) -> V
         matches!(bound.parent_of_expr(access), Parent::Expr(parent)
             if matches!(hir[parent].kind, ExprKind::Unary { op: UnOp::Delete, .. }))
     };
+    let deleted = members.iter().filter(|member| is_deleted(member.access));
+    let mut left_out: FxHashSet<Atom> = deleted.map(|member| member.name).collect();
+    left_out.insert(known::__proto__);
     let mut names: Vec<Atom> = Vec::new();
     for member in members {
-        if member.name != known::__proto__
-            && !names.contains(&member.name)
-            && bound.get_assignment_target(hir, member.access).is_some()
+        if bound.get_assignment_target(hir, member.access).is_some()
             && bound.lookup(exports, member.name).is_none()
+            && left_out.insert(member.name)
         {
             names.push(member.name);
         }
     }
-    names.retain(|&name| {
-        !(members.iter()).any(|member| member.name == name && is_deleted(member.access))
-    });
     names
 }
 
+/// `check` decides about code that uses `exports` or `module` itself, as in `if (check) exports.name = value`. Another
+/// check, as in `const isCommonJs = () => check`, may guard any store of the file.
+fn guards_uses(hir: &File<'_>, bound: &Bound<'_>, check: ExprId, used_at: &[u32]) -> bool {
+    let mut tested = check;
+    let mut left = check;
+    let guarded = loop {
+        match bound.parent_of_expr(tested) {
+            Parent::Expr(parent) => match hir[parent].kind {
+                ExprKind::Unary { .. } | ExprKind::Binary { .. } => {
+                    left = std::mem::replace(&mut tested, parent);
+                }
+                ExprKind::Cond { test, .. } if test == tested => {
+                    break hir[tested].end..hir[parent].end;
+                }
+                _ => return false,
+            },
+            Parent::Stmt(statement) => {
+                let start = match hir[statement].kind {
+                    StmtKind::If { .. } => hir[tested].end,
+                    StmtKind::Expr(_) => hir[left].end,
+                    _ => return false,
+                };
+                break start..hir[statement].loc.end;
+            }
+            _ => return false,
+        }
+    };
+    has_any_in(used_at, guarded)
+}
+
+fn has_any_in(sorted: &[u32], range: Range<u32>) -> bool {
+    let first = sorted.partition_point(|&at| at < range.start);
+    sorted.get(first).is_some_and(|at| range.contains(at))
+}
+
+/// Where the text has a variable of the file, other than an import, or `exports` or `module`. Sorted.
+fn find_own_variable
```

**File**: `src/ast/ast_result.rs` (modified, +0/-6)
```diff
@@ -39,10 +39,6 @@ pub struct Ast<'a> {
     /// `force_cjs_to_esm` for a file with no ES module syntax: its exports were
     /// lifted from `exports.foo = ...`, so its `module.exports` is the namespace.
     pub commonjs_lifted_to_esm: bool,
-    /// An ES module whose code may store names on `exports`, its namespace object, at run time.
-    pub stores_on_own_namespace: bool,
-    /// An ES module that reads more from `exports` than the names in `commonjs_named_exports`.
-    pub reads_any_own_export: bool,
     pub exports_kind: ExportsKind,
 
     // This is a list of ES6 features. They are ranges instead of booleans so
@@ -131,8 +127,6 @@ impl<'a> Ast<'a> {
             commonjs_module_exports_assigned_deoptimized: false,
             force_cjs_to_esm: false,
             commonjs_lifted_to_esm: false,
-            stores_on_own_namespace: false,
-            reads_any_own_export: false,
             exports_kind: ExportsKind::None,
             export_keyword: Range::NONE,
             top_level_await_keyword: Range::NONE,
```

**File**: `src/bundler/bundled_ast.rs` (modified, +0/-6)
```diff
@@ -131,13 +131,9 @@ bitflags::bitflags! {
         const USES_MODULE_REF = 1 << 1;
         // const USES_REQUIRE_REF = 1 << 2;
         const USES_EXPORT_KEYWORD = 1 << 2;
-        /// See `Ast::stores_on_own_namespace`.
-        const STORES_ON_OWN_NAMESPACE = 1 << 3;
         const FORCE_CJS_TO_ESM = 1 << 4;
         const HAS_LAZY_EXPORT = 1 << 5;
         const COMMONJS_MODULE_EXPORTS_ASSIGNED_DEOPTIMIZED = 1 << 6;
-        /// See `Ast::reads_any_own_export`.
-        const READS_ANY_OWN_EXPORT = 1 << 7;
         /// See `Ast::commonjs_lifted_to_esm`.
         const COMMONJS_LIFTED_TO_ESM = 1 << 9;
         // _padding: u6 fills the rest
@@ -202,8 +198,6 @@ impl<'arena> BundledAst<'arena> {
         flags.set(Flags::USES_MODULE_REF, ast.uses_module_ref);
         // flags.set(Flags::USES_REQUIRE_REF, ast.uses_require_ref);
         flags.set(Flags::USES_EXPORT_KEYWORD, ast.export_keyword.len > 0);
-        flags.set(Flags::STORES_ON_OWN_NAMESPACE, ast.stores_on_own_namespace);
-        flags.set(Flags::READS_ANY_OWN_EXPORT, ast.reads_any_own_export);
         flags.set(Flags::FORCE_CJS_TO_ESM, ast.force_cjs_to_esm);
         flags.set(Flags::COMMONJS_LIFTED_TO_ESM, ast.commonjs_lifted_to_esm);
         flags.set(Flags::HAS_LAZY_EXPORT, ast.has_lazy_export);
```

**File**: `src/bundler/linker_context/scanImportsAndExports.rs` (modified, +0/-23)
```diff
@@ -119,20 +119,6 @@ pub(crate) fn scan_imports_and_exports(
                 continue;
             }
 
-            // An ES module can read its own exports through `exports`.
-            if ast.exports_kind[id] == ExportsKind::Esm
-                && ast.flags[id].contains(AstFlags::USES_EXPORTS_REF)
-            {
-                let names = ast.commonjs_named_exports[id].keys();
-                if names.is_empty() || ast.flags[id].contains(AstFlags::READS_ANY_OWN_EXPORT) {
-                    dyn_ref_aliases[id].merge_all();
-                }
-                for name in names {
-                    // The AST's heap owns the name, and nothing changes the map while linking.
-                    dyn_ref_aliases[id].insert(bun_ast::StoreStr::new(&name[..]).slice());
-                }
-            }
-
             // Named static imports contribute exactly their aliases to the
             // importee's observable-export set (see below); `* as ns` and
             // `export * from` make everything observable.
@@ -442,15 +428,6 @@ pub(crate) fn scan_imports_and_exports(
         // bundle time.
         {
             let _trace = perf::trace("Bundler.WrapDependencies");
-            for source_index in &reachable {
-                let id = source_index.get() as usize;
-                if id < ast.flags.len()
-                    && ast.flags[id].contains(AstFlags::STORES_ON_OWN_NAMESPACE)
-                    && ast.exports_kind[id] == ExportsKind::Esm
-                {
-                    ast.exports_kind[id] = ExportsKind::EsmWithDynamicFallback;
-                }
-            }
             let mut dependency_wrapper = DependencyWrapper {
                 flags: meta.flags,
                 import_records: ast.import_records,
```

**File**: `src/js_parser/commonjs_variables.rs` (modified, +2/-53)
```diff
@@ -2,12 +2,11 @@
 
 use bun_ast::G::Decl;
 use bun_ast::b::B as BData;
-use bun_ast::symbol::{Kind, Use, follow_symbols};
-use bun_ast::{Expr, ExprData, Loc, OpCode, Part, Range, Ref, Stmt, StmtData};
+use bun_ast::symbol::{Kind, follow_symbols};
+use bun_ast::{Expr, ExprData, Loc, OpCode, Range, Ref, Stmt, StmtData};
 use bun_core::strings;
 
 use crate::p::P;
-use crate::parser::UsedAs;
 
 impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
     pub(crate) fn declare_exports_and_module(&mut self) {
@@ -227,30 +226,6 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
         }
     }
 
-    /// An ES module stores `exports.foo` on its namespace object unless a top-level statement declares the export, so
-    /// the parts that name it need that object.
-    pub(crate) fn use_exports_for_undeclared_names(&mut self, parts: &mut [Part]) {
-        // A named use does not count as one of the object.
-        self.reads_any_own_export = self.passes_exports_as_this
-            || self.symbols[self.exports_ref.inner_index() as usize].use_count_estimate > 0;
-        for export in self.commonjs_named_exports.values() {
-            if !export.needs_decl {
-                continue;
-            }
-            for part in parts.iter_mut() {
-                let Some(uses) = part.symbol_uses.get(&export.loc_ref.ref_) else {
-                    continue;
-                };
-                let count = uses.count_estimate();
-                (part.symbol_uses)
-                    .get_or_put_value(self.exports_ref, Use::default())
-                    .value_ptr
-                    .merge(Use::unscoped(count));
-                self.symbols[self.exports_ref.inner_index() as usize].use_count_estimate += count;
-            }
-        }
-    }
-
     /// "typeof exports" => "typeof undefined" in a bundled ES module, and the same for "module"
     pub(crate) fn fold_commonjs_check_in_esm(&mut self, operand: &mut Expr) {
         // CommonJS that is written in TypeScript has "export" too, if only for its types.
@@ -308,32 +283,6 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
         (!is_declared).then_some((name, Range { loc: root.loc, len }))
     }
 
-    /// "exports.foo = ...", "exports[foo] = ..." and "module.exports.foo = ..."
-    pub(crate) fn note_store_on_exports_in_esm(&mut self, assign_target: Expr) {
-        if self.options.bundle
-            && !self.stores_on_exports_in_esm
-            && !self.is_control_flow_dead
-            && self.why_es_module().is_some()
-        {
-            let object = match assign_target.data {
-                ExprData::EDot(dot) => dot.target,
-                ExprData::EIndex(index) => index.target,
-                _ => return,
-            };
-            self.stores_on_exports_in_esm = self.root_of_exports(object).is_some();
-        }
-    }
-
-    pub(crate) fn note_use_of_exports_object(&mut self, used_as: UsedAs) {
-        self.exports_escape |= !self.is_control_flow_dead
-            && !used_as.is_object()
-            && used_as != UsedAs::ObjectKeysArgument;
-    }
-
-    pub(crate) fn may_store_on_exports(&self) -> bool {
-        self.stores_on_exports_in_esm || self.exports_escape
-    }
-
     /// "module.exports = ...", "exports.foo = ..." and "module.exports.foo = ..."
     pub(crate) fn warn_about_commonjs_export_in_esm(&mut self, assign_target: Expr) {
         if !TYPESCRIPT
```

**File**: `src/js_parser/p.rs` (modified, +0/-17)
```diff
@@ -212,13 +212,6 @@ pub struct P<'a, 'log, const TYPESCRIPT: bool> {
 
     pub(crate) has_top_level_return: bool,
     pub(crate) did_warn_about_commonjs_in_esm: bool,
-    pub(crate) stores_on_exports_in_esm: bool,
-    /// The file uses `exports` other than to access a property, so any code may store names on it.
-    pub(crate) exports_escape: bool,
-    /// A call of `exports.foo()` passes the whole object as `this`.
-    pub(crate) passes_exports_as_this: bool,
-    /// See `Ast::reads_any_own_export`.
-    pub(crate) reads_any_own_export: bool,
     pub(crate) has_commonjs_check_in_esm: bool,
     pub(crate) latest_return_had_semicolon: bool,
     pub(crate) has_import_meta: bool,
@@ -5301,7 +5294,6 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
             export.assign_count = export.assign_count.saturating_add(1);
         }
         if used_as.is_callee() {
-            self.passes_exports_as_this = true;
             self.symbols[ref_.inner_index() as usize].set_called_as_method(true);
             let call = self
                 .import_symbol_property_uses
@@ -5501,7 +5493,6 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
                 // do it at compile time using expression substitution here.
                 let exports_ref = self.exports_ref;
                 self.record_usage(exports_ref);
-                self.exports_escape = true;
                 self.deoptimize_common_js_named_exports();
                 return Some(self.new_expr(
                     E::Identifier {
@@ -8349,10 +8340,6 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
             require_ref,
 
             force_cjs_to_esm,
-            stores_on_own_namespace: exports_kind == js_ast::ExportsKind::Esm
-                && uses_exports_ref
-                && self.may_store_on_exports(),
-            reads_any_own_export: self.reads_any_own_export,
             commonjs_lifted_to_esm: force_cjs_to_esm && !self.has_es_module_syntax,
             uses_module_ref,
             uses_exports_ref,
@@ -8644,10 +8631,6 @@ impl<'a, 'log, const TYPESCRIPT: bool> P<'a, 'log, TYPESCRIPT> {
             allow_private_identifiers: false,
             has_top_level_return: false,
             did_warn_about_commonjs_in_esm: false,
-            stores_on_exports_in_esm: false,
-            exports_escape: false,
-            passes_exports_as_this: false,
-            reads_any_own_export: false,
             has_commonjs_check_in_esm: false,
             latest_return_had_semicolon: false,
             has_import_meta: false,
```

**File**: `src/js_parser/parse/parse_entry.rs` (modified, +0/-1)
```diff
@@ -1820,7 +1820,6 @@ impl<'a, 'log> Parser<'a, 'log> {
                             || p.has_es_module_syntax
                         {
                             if needs_decl_count == export_names_len {
-                                p.use_exports_for_undeclared_names(&mut parts);
                                 force_esm = true;
                                 break 'break_optimize;
                             }
```

**File**: `src/js_parser/visit/visit_expr.rs` (modified, +3/-13)
```diff
@@ -73,12 +73,9 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
             return;
         }
 
-        if used_as.is_assigned() {
-            if !self.is_valid_assignment_target(e) {
-                self.log()
-                    .add_error(Some(self.source), e.loc, b"Invalid assignment target");
-            }
-            self.note_store_on_exports_in_esm(*e);
+        if used_as.is_assigned() && !self.is_valid_assignment_target(e) {
+            self.log()
+                .add_error(Some(self.source), e.loc, b"Invalid assignment target");
         }
 
         // Explicit match over the tags that have a visitor defined below.
@@ -261,9 +258,6 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
 
         let mut e_ = Self::resolve_identifier(p, expr.loc, name, used_as);
         let mut out = ExprOut::default();
-        if p.exports_ref.eql(e_.ref_) {
-            p.note_use_of_exports_object(used_as);
-        }
 
         // Substitute user-specified defines for unbound symbols
         if p.symbols[e_.ref_.inner_index() as usize].kind == js_ast::symbol::Kind::Unbound
@@ -1020,11 +1014,7 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
         match e_.op {
             Op::UnTypeof => {
                 let id_before = matches!(e_.value.data, Data::EIdentifier(..));
-                let exports_escape = p.exports_escape;
                 p.visit_expr(&mut e_.value);
-                if matches!(e_.value.data, Data::EIdentifier(id) if id.ref_.eql(p.exports_ref)) {
-                    p.exports_escape = exports_escape;
-                }
                 p.fold_commonjs_check_in_esm(&mut e_.value);
                 let id_after = matches!(e_.value.data, Data::EIdentifier(..));
                 p.ignore_namespace_local_test_use(&e_.value);
```

---

### Incident Patch 3: `26ff16b5` (2026-12-21)
**Commit Message**: bun build: Fix crash when an ES module also sets names on `exports` (#51228)

<!-- claude-projects-attribution: {"github_login":"sosukesuzuki"} -->

### What does this PR do?

Fixes #51171.

The ES module build of `@coral-xyz/anchor` mixes `export` statements
with conditional CommonJS stores:

```js
import { isBrowser } from "./utils/common.js";
export { default as BN } from "bn.js";
if (!isBrowser) {
  exports.Wallet = require("./nodewallet.js").default;
}
```

`bun run` loads the `"main"` file of the package, so it works. `bun
build` loads the `"module"` file, and the executable crashed at startup:

- `--aot`: `ReferenceError: exports is not defined`. The compiler
treated `exports` as an unknown global.
- `--compile` and `bun build`: `ReferenceError: exports_esm is not
defined`. The bundler treats `exports` in an ES module as its namespace
object, but did not record that such a store uses the object, so it was
not declared. When it was declared for another reason, `ns.Wallet` was
still `undefined` and `import { Wallet }` was a build error. A comment
on #42664 reports this one.

**`--aot`** (`src/aot/load/stores_to_exports.rs`): a name that a
JavaScript ES module stores on `export

**File**: `src/aot/load/host.rs` (modified, +21/-0)
```diff
@@ -94,6 +94,7 @@ use crate::load::sources::{
     FileWithQuery, JSON_PARSE_ERROR_FOR_BLANK_TEXT, ParsedSource, PluginModuleName, SourceKind,
     parsed_source_mut,
 };
+use crate::load::stores_to_exports;
 use crate::load::test_runner_names;
 use crate::load::text_for_json_parse::is_taken_by_json_parse;
 use crate::load::top_level_constants::declare_constants;
@@ -2426,6 +2427,26 @@ impl CodeHost for LoadHost<'_> {
         }
     }
 
+    fn export_stored_names<'s>(
+        &self,
+        arena: &'s Arena,
+        atoms: &Interner<'s>,
+        hir: &mut File<'s>,
+        bound: &Bound<'s>,
+        decisions: &Decisions<'s>,
+        payload: &mut Option<HostPayload>,
+    ) -> TreeChange {
+        // `bun run` and `bun test` leave `exports` undefined in an ES module.
+        let options = self.input.options;
+        if options.load.runs_tests()
+            || options.aot.runs_in_place
+            || parsed_source_mut(payload).kind != SourceKind::Program
+        {
+            return TreeChange::Unchanged;
+        }
+        stores_to_exports::export_stored_names(arena, atoms, hir, bound, decisions)
+    }
+
     fn copy_factories<'s>(
         &self,
         arena: &'s Arena,
```

**File**: `src/aot/load/mod.rs` (modified, +1/-0)
```diff
@@ -38,6 +38,7 @@ pub(crate) mod runtime_types;
 #[cfg(test)]
 pub mod source_provider;
 pub mod sources;
+mod stores_to_exports;
 pub(crate) mod test_runner_names;
 mod text_for_json_parse;
 pub(crate) mod top_level_constants;
```

**File**: `src/aot/load/stores_to_exports.rs` (added, +294/-0)
```diff
@@ -0,0 +1,294 @@
+//! `exports.name = value` in a file with `export` statements. `bun build` takes `exports` for the namespace of such a
+//! file, so the name becomes one of its exports.
+
+use bun_sema::atom::{Atom, Interner, known};
+use bun_sema::bind::{Binding, Bound, CommonJsVariable, Parent};
+use bun_sema::fold::Decisions;
+use bun_sema::hir::{
+    BinOp, Chain, Export, ExportId, ExportSpec, ExprId, ExprKind, File, FileBuilder, Flags,
+    PatKind, ResolutionMode, Span, StmtId, StmtKind, TextRange, TypeNodeId, UnOp, VarDecl, VarKind,
+};
+use bun_sema::resolve::TreeChange;
+use bun_sema::session::Arena;
+
+use crate::load::react_compiler::module_items::finish_file;
+
+/// No name in the text of a file begins with it.
+const VARIABLE_PREFIX: &[u8] = b"%exports:";
+
+struct Member {
+    access: ExprId,
+    name: Atom,
+}
+
+/// What a file does with `exports`, `module.exports` and `module`.
+#[derive(Default)]
+struct Uses {
+    /// `exports.name`
+    members: Vec<Member>,
+    /// `typeof exports`, `typeof module` and `typeof module.exports`, with what each gives in other builds. What the
+    /// first two guard exports nothing.
+    checks: Vec<(ExprId, Atom)>,
+}
+
+fn find_uses(hir: &File<'_>, bound: &Bound<'_>, decisions: &Decisions<'_>) -> Uses {
+    let member_of = |object: ExprId| match bound.parent_of_expr(object) {
+        Parent::Expr(access) => match hir[access].kind {
+            ExprKind::Dot {
+                obj,
+                name,
+                chain: Chain::No,
+                ..
+            } if obj == object => Some(Member { access, name }),
+            _ => None,
+        },
+        _ => None,
+    };
+    let mut uses = Uses::default();
+    for &(ident, binding) in bound.ident_bindings() {
+        let object = match binding {
+            Binding::CommonJs(CommonJsVariable::Exports) => Some(ident),
+            Binding::CommonJs(CommonJsVariable::Module) => member_of(ident)
+                .filter(|member| member.name == known::exports)
+                .map(|member| member.access),
+            _ => continue,
+        };
+        if decisions.is_dead_expr(ident) {
+            continue;
+        }
+        uses.members.extend(object.and_then(member_of));
+        let of_object = object
+            .filter(|&it| it != ident)
+            .map(|it| (it, known::object));
+        for (operand, answer) in [Some((ident, known::undefined)), of_object]
+            .into_iter()
+            .flatten()
+        {
+            if let Parent::Expr(check) = bound.parent_of_expr(operand)
+                && matches!(
+                    hir[check].kind,
+                    ExprKind::Unary {
+                        op: UnOp::Typeof,
+                        ..
+                    }
+                )
+            {
+                uses.checks.push((check, answer));
+            }
+        }
+    }
+    uses
+}
+
+/// The names that the file stores to, in the order of the text, without those that it exports already.
+fn find_stored_names(hir: &File<'_>, bound: &Bound<'_>, members: &[Member]) -> Vec<Atom> {
+    let exports = bound.symbol(bound.file_symbol).exports;
+    let is_deleted = |access: ExprId| {
+        matches!(bound.parent_of_expr(access), Parent::Expr(parent)
+            if matches!(hir[parent].kind, ExprKind::Unary { op: UnOp::Delete, .. }))
+    };
+    let mut names: Vec<Atom> = Vec::new();
+    for member in members {
+        if member.name != known::__proto__
+            && !names.contains(&member.name)
+            && bound.get_assignment_target(hir, member.access).is_some()
+            && bound.lookup(exports, member.name).is_none()
+        {
+            names.push(member.name);
+        }
+    }
+    names.retain(|&name| {
+        !(members.iter()).any(|member| member.name == name && is_deleted(member.access))
+    });
+    names
+}
+
+/// `variable = class {}` gives the class a name, and `exports.name = class {}` does not.
+fn keep_function_unnamed(file: &mut FileBuilder, assignment: ExprId) {
+    let ExprKind::Assign { op, target, value } = file[assignment].kind else {
+        return;
+    };
+    if !matches!(file[value].kind, ExprKind::Fn(_) | ExprKind::Class(_)) {
+        return;
+    }
+    let (pos, end) = (file[value].pos, file[value].end);
+    let zero = file.number(0.0);
+    let zero = file.expr(ExprKind::Number(zero), pos, pos);
+    let unnamed = ExprKind::Binary {
+        op: BinOp::Comma,
+        left: zero,
+        right: value,
+    };
+    let value = file.expr(unnamed, pos, end);
+    file[assignment].kind = ExprKind::Assign { op, target, value };
+}
+
+fn declare_variables(file: &mut FileBuilder, variables: &[(Atom, Atom)], at: u32) -> StmtId {
+    let mut declarations = Vec::with_capacity(variables.len());
+    for &(_, variable) in variables {
+        declarations.push(VarDecl {
+            pat: file.pat(PatKind::Ident(variable), at, at),
+            ty: TypeNodeId::NONE,
+            init: ExprId::NO
```

**File**: `src/ast/ast_result.rs` (modified, +6/-0)
```diff
@@ -39,6 +39,10 @@ pub struct Ast<'a> {
     /// `force_cjs_to_esm` for a file with no ES module syntax: its exports were
     /// lifted from `exports.foo = ...`, so its `module.exports` is the namespace.
     pub commonjs_lifted_to_esm: bool,
+    /// An ES module whose code may store names on `exports`, its namespace object, at run time.
+    pub stores_on_own_namespace: bool,
+    /// An ES module that reads more from `exports` than the names in `commonjs_named_exports`.
+    pub reads_any_own_export: bool,
     pub exports_kind: ExportsKind,
 
     // This is a list of ES6 features. They are ranges instead of booleans so
@@ -127,6 +131,8 @@ impl<'a> Ast<'a> {
             commonjs_module_exports_assigned_deoptimized: false,
             force_cjs_to_esm: false,
             commonjs_lifted_to_esm: false,
+            stores_on_own_namespace: false,
+            reads_any_own_export: false,
             exports_kind: ExportsKind::None,
             export_keyword: Range::NONE,
             top_level_await_keyword: Range::NONE,
```

**File**: `src/bundler/bundled_ast.rs` (modified, +6/-0)
```diff
@@ -131,9 +131,13 @@ bitflags::bitflags! {
         const USES_MODULE_REF = 1 << 1;
         // const USES_REQUIRE_REF = 1 << 2;
         const USES_EXPORT_KEYWORD = 1 << 2;
+        /// See `Ast::stores_on_own_namespace`.
+        const STORES_ON_OWN_NAMESPACE = 1 << 3;
         const FORCE_CJS_TO_ESM = 1 << 4;
         const HAS_LAZY_EXPORT = 1 << 5;
         const COMMONJS_MODULE_EXPORTS_ASSIGNED_DEOPTIMIZED = 1 << 6;
+        /// See `Ast::reads_any_own_export`.
+        const READS_ANY_OWN_EXPORT = 1 << 7;
         /// See `Ast::commonjs_lifted_to_esm`.
         const COMMONJS_LIFTED_TO_ESM = 1 << 9;
         // _padding: u6 fills the rest
@@ -198,6 +202,8 @@ impl<'arena> BundledAst<'arena> {
         flags.set(Flags::USES_MODULE_REF, ast.uses_module_ref);
         // flags.set(Flags::USES_REQUIRE_REF, ast.uses_require_ref);
         flags.set(Flags::USES_EXPORT_KEYWORD, ast.export_keyword.len > 0);
+        flags.set(Flags::STORES_ON_OWN_NAMESPACE, ast.stores_on_own_namespace);
+        flags.set(Flags::READS_ANY_OWN_EXPORT, ast.reads_any_own_export);
         flags.set(Flags::FORCE_CJS_TO_ESM, ast.force_cjs_to_esm);
         flags.set(Flags::COMMONJS_LIFTED_TO_ESM, ast.commonjs_lifted_to_esm);
         flags.set(Flags::HAS_LAZY_EXPORT, ast.has_lazy_export);
```

**File**: `src/bundler/linker_context/scanImportsAndExports.rs` (modified, +23/-0)
```diff
@@ -119,6 +119,20 @@ pub(crate) fn scan_imports_and_exports(
                 continue;
             }
 
+            // An ES module can read its own exports through `exports`.
+            if ast.exports_kind[id] == ExportsKind::Esm
+                && ast.flags[id].contains(AstFlags::USES_EXPORTS_REF)
+            {
+                let names = ast.commonjs_named_exports[id].keys();
+                if names.is_empty() || ast.flags[id].contains(AstFlags::READS_ANY_OWN_EXPORT) {
+                    dyn_ref_aliases[id].merge_all();
+                }
+                for name in names {
+                    // The AST's heap owns the name, and nothing changes the map while linking.
+                    dyn_ref_aliases[id].insert(bun_ast::StoreStr::new(&name[..]).slice());
+                }
+            }
+
             // Named static imports contribute exactly their aliases to the
             // importee's observable-export set (see below); `* as ns` and
             // `export * from` make everything observable.
@@ -428,6 +442,15 @@ pub(crate) fn scan_imports_and_exports(
         // bundle time.
         {
             let _trace = perf::trace("Bundler.WrapDependencies");
+            for source_index in &reachable {
+                let id = source_index.get() as usize;
+                if id < ast.flags.len()
+                    && ast.flags[id].contains(AstFlags::STORES_ON_OWN_NAMESPACE)
+                    && ast.exports_kind[id] == ExportsKind::Esm
+                {
+                    ast.exports_kind[id] = ExportsKind::EsmWithDynamicFallback;
+                }
+            }
             let mut dependency_wrapper = DependencyWrapper {
                 flags: meta.flags,
                 import_records: ast.import_records,
```

**File**: `src/js_parser/commonjs_variables.rs` (modified, +53/-2)
```diff
@@ -2,11 +2,12 @@
 
 use bun_ast::G::Decl;
 use bun_ast::b::B as BData;
-use bun_ast::symbol::{Kind, follow_symbols};
-use bun_ast::{Expr, ExprData, Loc, OpCode, Range, Ref, Stmt, StmtData};
+use bun_ast::symbol::{Kind, Use, follow_symbols};
+use bun_ast::{Expr, ExprData, Loc, OpCode, Part, Range, Ref, Stmt, StmtData};
 use bun_core::strings;
 
 use crate::p::P;
+use crate::parser::UsedAs;
 
 impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
     pub(crate) fn declare_exports_and_module(&mut self) {
@@ -226,6 +227,30 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
         }
     }
 
+    /// An ES module stores `exports.foo` on its namespace object unless a top-level statement declares the export, so
+    /// the parts that name it need that object.
+    pub(crate) fn use_exports_for_undeclared_names(&mut self, parts: &mut [Part]) {
+        // A named use does not count as one of the object.
+        self.reads_any_own_export = self.passes_exports_as_this
+            || self.symbols[self.exports_ref.inner_index() as usize].use_count_estimate > 0;
+        for export in self.commonjs_named_exports.values() {
+            if !export.needs_decl {
+                continue;
+            }
+            for part in parts.iter_mut() {
+                let Some(uses) = part.symbol_uses.get(&export.loc_ref.ref_) else {
+                    continue;
+                };
+                let count = uses.count_estimate();
+                (part.symbol_uses)
+                    .get_or_put_value(self.exports_ref, Use::default())
+                    .value_ptr
+                    .merge(Use::unscoped(count));
+                self.symbols[self.exports_ref.inner_index() as usize].use_count_estimate += count;
+            }
+        }
+    }
+
     /// "typeof exports" => "typeof undefined" in a bundled ES module, and the same for "module"
     pub(crate) fn fold_commonjs_check_in_esm(&mut self, operand: &mut Expr) {
         // CommonJS that is written in TypeScript has "export" too, if only for its types.
@@ -283,6 +308,32 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
         (!is_declared).then_some((name, Range { loc: root.loc, len }))
     }
 
+    /// "exports.foo = ...", "exports[foo] = ..." and "module.exports.foo = ..."
+    pub(crate) fn note_store_on_exports_in_esm(&mut self, assign_target: Expr) {
+        if self.options.bundle
+            && !self.stores_on_exports_in_esm
+            && !self.is_control_flow_dead
+            && self.why_es_module().is_some()
+        {
+            let object = match assign_target.data {
+                ExprData::EDot(dot) => dot.target,
+                ExprData::EIndex(index) => index.target,
+                _ => return,
+            };
+            self.stores_on_exports_in_esm = self.root_of_exports(object).is_some();
+        }
+    }
+
+    pub(crate) fn note_use_of_exports_object(&mut self, used_as: UsedAs) {
+        self.exports_escape |= !self.is_control_flow_dead
+            && !used_as.is_object()
+            && used_as != UsedAs::ObjectKeysArgument;
+    }
+
+    pub(crate) fn may_store_on_exports(&self) -> bool {
+        self.stores_on_exports_in_esm || self.exports_escape
+    }
+
     /// "module.exports = ...", "exports.foo = ..." and "module.exports.foo = ..."
     pub(crate) fn warn_about_commonjs_export_in_esm(&mut self, assign_target: Expr) {
         if !TYPESCRIPT
```

**File**: `src/js_parser/p.rs` (modified, +17/-0)
```diff
@@ -212,6 +212,13 @@ pub struct P<'a, 'log, const TYPESCRIPT: bool> {
 
     pub(crate) has_top_level_return: bool,
     pub(crate) did_warn_about_commonjs_in_esm: bool,
+    pub(crate) stores_on_exports_in_esm: bool,
+    /// The file uses `exports` other than to access a property, so any code may store names on it.
+    pub(crate) exports_escape: bool,
+    /// A call of `exports.foo()` passes the whole object as `this`.
+    pub(crate) passes_exports_as_this: bool,
+    /// See `Ast::reads_any_own_export`.
+    pub(crate) reads_any_own_export: bool,
     pub(crate) has_commonjs_check_in_esm: bool,
     pub(crate) latest_return_had_semicolon: bool,
     pub(crate) has_import_meta: bool,
@@ -5294,6 +5301,7 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
             export.assign_count = export.assign_count.saturating_add(1);
         }
         if used_as.is_callee() {
+            self.passes_exports_as_this = true;
             self.symbols[ref_.inner_index() as usize].set_called_as_method(true);
             let call = self
                 .import_symbol_property_uses
@@ -5493,6 +5501,7 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
                 // do it at compile time using expression substitution here.
                 let exports_ref = self.exports_ref;
                 self.record_usage(exports_ref);
+                self.exports_escape = true;
                 self.deoptimize_common_js_named_exports();
                 return Some(self.new_expr(
                     E::Identifier {
@@ -8340,6 +8349,10 @@ impl<'a, const TYPESCRIPT: bool> P<'a, '_, TYPESCRIPT> {
             require_ref,
 
             force_cjs_to_esm,
+            stores_on_own_namespace: exports_kind == js_ast::ExportsKind::Esm
+                && uses_exports_ref
+                && self.may_store_on_exports(),
+            reads_any_own_export: self.reads_any_own_export,
             commonjs_lifted_to_esm: force_cjs_to_esm && !self.has_es_module_syntax,
             uses_module_ref,
             uses_exports_ref,
@@ -8631,6 +8644,10 @@ impl<'a, 'log, const TYPESCRIPT: bool> P<'a, 'log, TYPESCRIPT> {
             allow_private_identifiers: false,
             has_top_level_return: false,
             did_warn_about_commonjs_in_esm: false,
+            stores_on_exports_in_esm: false,
+            exports_escape: false,
+            passes_exports_as_this: false,
+            reads_any_own_export: false,
             has_commonjs_check_in_esm: false,
             latest_return_had_semicolon: false,
             has_import_meta: false,
```

#### Recent Merged Pull Requests:
- **PR #51592** (2026-12-22): init, create: Don't wipe your files or hide a failure (@alii)
- **PR #51575** (closed): ci: Test the stripped Bun on Ubuntu (@alii)
- **PR #51553** (closed): ci: Put temporary files of Windows tests on the local disk (@alii)
- **PR #51551** (closed): ci: Check the repository out faster on Windows (@alii)
- **PR #51549** (closed): test/aot: Read and check a program once for three of its builds (@alii)
- **PR #51548** (2026-12-22): compile: Write Windows executables faster (@alii)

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
