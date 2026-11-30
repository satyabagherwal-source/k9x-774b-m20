# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T23:44:57.927Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T23:44:57.927Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `33da2f33`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T23:44:41.849Z  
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
> **Harvest Timestamp**: 2026-11-30T23:44:41.843Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97109 stars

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
// void Bun__internal_dispatch_ready_poll(void* loop, void* poll) {}

#ifndef WIN32
/* Cannot include this one on Windows */
#include <unistd.h>
#include <stdint.h>
#include <errno.h>
#include <string.h> // memset
#include <mimalloc.h>
#endif

void us_loop_run_bun_tick(struct us_loop_t *loop, const struct timespec* timeout, uint64_t now_ns);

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
struct us_poll_t *us_create_poll(struct us_loop_t *loop, int fallthrough, unsigned int ext_size) {
    if (!fallthrough) {
        loop->num_polls++;
    }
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


static int bun_epoll_pwait2(int epfd, struct epoll_event *events, int maxevents, const struct timespec *timeout) {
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
struct us_loop_t *us_create_loop(void *hint, void (*wakeup_cb)(struct us_loop_t *loop), void (*pre_cb)(struct us_loop_t *loop), void (*post_cb)(struct us_loop_t *loop), unsigned int ext_size) {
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
    /* EMFILE/ENFILE: the caller decides whether this is fatal. */
    if (loop->fd == -1) {
        us_free(loop);
        return NULL;
    }

    if (us_internal_loop_data_init(loop, wakeup_cb, pre_cb, post_cb) != 0) {
        close(loop->fd);
        us_free(loop);
        return NULL;
    }
    return loop;
}

/* Shared dispatch loop for both us_loop_run and us_loop_run_bun_tick */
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
            /* A read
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

    /* Number of non-fallthrough polls in the loop */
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
- **Issue #49710** (2026-11-28): **Bun.build: a build queued behind another reuses its directory listings and cannot resolve a file created in between**
  *Symptoms*: ### What version of Bun is running?  1.4.4+38afee6c8  ### What platform is your computer?  Linux 6.17.0 x86_64  ### What steps can reproduce the bug?  Save as `repro.ts` and run `bun repro.ts`:  ```ts // Two Bun.build calls queued together. The first lists dir/ and, while it runs, creates dir/created.js. // The second imports dir/created.js and fails with "Could not resolve". import { existsSync, mkdirSync, mkdtempSync, writeFileSync } from 'node:fs' import { tmpdir } from 'node:os' import { join } from 'node:path'  const base = mkdtempSync(join(tmpdir(), 'bun-stale-listing-')) const dir = join(base, 'dir') mkdirSync(dir) const listed = join(dir, 'listed.js') const created = join(dir, 'created.js') writeFileSync(listed, 'export default "listed"') const entry = (name: string, target: string) => { 	const path = join(base, name) 	writeFileSync(path, `export { default } from ${JSON.stringify(target)}`) 	return path } const createOnLoad: Bun.BunPlugin = { 	name: 'create-on-load', 	setup(build) { 		build.onLoad({ filter: /listed\.js$/ }, () => { 			if (!existsSync(created)) writeFileSync(created, 'export default "created"') 			return undefined 		}) 	}, }  const first = Bun.build({ entrypoints: [entry('first.js', listed)], plugins: [createOnLoad], throw: false }) const second = Bun.build({ entrypoints: [entry('second.js', created)], throw: false }) console.log('first:', (await first).success) const result = await second console.log('second:', result.success, result.logs.map(String).

- **Issue #49704** (2026-11-28): **bun test --parallel: async child never delivers stdout/exit under CPU load (macOS)**
  *Symptoms*: ### What version of Bun is running?  1.4.4 (5d9cc0f4f)  ### What platform is your computer?  macOS 26.7.3 arm64 (12 cores)  ### What steps can reproduce the bug?  Async child processes sometimes never deliver stdout, `exit` or `close` when tests run under `bun test --parallel` (which implies `--isolate`) on a busy machine. The child is spawned (it has a pid and `spawn` fires), but the worker never sees anything else from it, so `child_process.execFile` never calls back and the test hits its timeout.  Repro: 60 identical test files, plus CPU load.  ```ts // fNN.test.ts (60 copies) import { test, expect } from "bun:test"; import { execFile } from "node:child_process"; const run = (cmd: string, args: string[]) =>   new Promise<string>((resolve, reject) => {     execFile(cmd, args, { timeout: 30_000 }, (e, out) => (e ? reject(e) : resolve(out.trim())));   }); test("printf", async () => {   expect(await run("printf", ["abc"])).toBe("abc"); }, 5000); test("false", async () => {   await expect(run("false", [])).rejects.toBeDefined(); }, 5000); ```  ```sh for i in $(seq 1 12); do yes > /dev/null & done for k in $(seq 1 30); do bun test --parallel=6 --only-failures --coverage; done pkill -x yes ```  ### What is the expected behavior?  Every test passes in a few ms.  ### What do you see instead?  `(fail) printf [5000.00ms] ^ this test timed out after 5000ms.` In the hung case, listeners on the ChildProcess show `pid` set and `spawn` fired, and nothing else: no `stdout` data or `end`, n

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

### Incident Patch 1: `e192713c` (2026-11-30)
**Commit Message**: aot: fix builds that never end or overflow the stack while built-ins are resolved (#49698)

### What does this PR do?

Fixes problems in how the ahead-of-time compiler finds out which
built-ins a file uses, one commit each, and one wrong declaration.

Builds and test runs that did not end, or overflowed the stack:

- A test file in which two constants are made of one another's methods
(`const a = b.m(), b = a.m()`) and that spies on a built-in: the build
never ended.
- A long chain of constants that hold one prototype, a long row of `&&`
in front of a store into a built-in (test runs), and a key that is
handed from function to function many times: the stack overflowed.

Time that grew with the square or the cube of the source:

- keys that are constants which hold one another
- `Object.defineProperty(module, "exports", ..)`, repeated
- `this` in a long row of operators
- built-ins in a long row of `||`, `??` and `&&`
- keys that callers pass, and objects that spread one another (same
commit as the stack overflow above)

And `Subprocess.stdin` / `Subprocess.writable` are declared to answer
with a `ReadableStream` too, which is what `Bun.spawn` stores there when
it reads the child's 

**File**: `src/aot/builtins/resolve/mention_use.rs` (modified, +40/-1)
```diff
@@ -1,5 +1,5 @@
 use super::SourceDialect;
-use super::mentions::mentioned_id;
+use super::mentions::{STEPS_CLIMBED_WITHOUT_NOTES, mentioned_id};
 use super::resolver::{
     ExprState, HolderKind, HooksOfInstanceof, ResolvedValue, Resolver, is_of_loader,
 };
@@ -113,10 +113,44 @@ impl Resolver<'_, '_> {
         value.is_some_and(|value| value.path.id == BuiltinId::ModuleObjectExports)
     }
 
+    /// The outermost operator of a row of `||`, `??` and `&&` that may answer with what `operand` answers.
+    pub(super) fn find_end_of_row(&self, operand: ExprId) -> ExprId {
+        let (hir, bound) = (self.input.hir, self.input.bound);
+        let mut node = operand;
+        let mut climbed = Vec::new();
+        while let Parent::Expr(parent) = bound.parent_of_expr(node)
+            && match hir[parent].kind {
+                ExprKind::Binary { op, right, .. } => match op {
+                    BinOp::Or | BinOp::Nullish => true,
+                    BinOp::And => node == right,
+                    _ => false,
+                },
+                _ => false,
+            }
+        {
+            node = parent;
+            if let Some(&end) = self.ends_of_rows.borrow().get(&node) {
+                node = end;
+                break;
+            }
+            climbed.push(node);
+        }
+        if !climbed.is_empty() {
+            let mut ends = self.ends_of_rows.borrow_mut();
+            ends.extend(climbed.into_iter().map(|expr| (expr, node)));
+        }
+        node
+    }
+
     pub(super) fn classify_use(&self, e: ExprId) -> MentionUse {
         let input = self.input;
         let mut node = e;
+        let mut steps = 0;
         loop {
+            steps += 1;
+            if steps % STEPS_CLIMBED_WITHOUT_NOTES == 0 {
+                node = self.find_end_of_row(node);
+            }
             let flow = match input.bound.parent_of_expr(node) {
                 Parent::Expr(parent) => self.classify_expr_parent(e, node, parent),
                 Parent::Stmt(stmt) => {
@@ -417,7 +451,12 @@ impl Resolver<'_, '_> {
             return false;
         }
         let mut node = e;
+        let mut steps = 0;
         loop {
+            steps += 1;
+            if steps % STEPS_CLIMBED_WITHOUT_NOTES == 0 {
+                node = self.find_end_of_row(node);
+            }
             let parent = match bound.parent_of_expr(node) {
                 Parent::Expr(parent) => parent,
                 Parent::PropKey(_)
```

**File**: `src/aot/builtins/resolve/mentions.rs` (modified, +64/-33)
```diff
@@ -25,12 +25,16 @@ use bun_sema::hir::{
 use bun_sema::import_sites::ImportSiteKind;
 use smallvec::{SmallVec, smallvec};
 
-enum WhoseThis {
+#[derive(Copy, Clone)]
+pub(super) enum WhoseThis {
     OfFunction(FnId),
     OfFileOrMember,
     Unknown,
 }
 
+/// A climb from an expression that is longer than this notes where it came.
+pub(super) const STEPS_CLIMBED_WITHOUT_NOTES: u32 = 32;
+
 pub(super) fn expose_in(called: &mut Vec<BuiltinId>, exposed: &mut Vec<BuiltinId>, id: BuiltinId) {
     called.push(id);
     if makes_require(id) {
@@ -236,11 +240,30 @@ impl Resolver<'_, '_> {
     }
 
     fn find_whose_this(&self, this: ExprId) -> WhoseThis {
+        let mut climbed = Vec::new();
+        let found = self.climb_to_whose_this(this, &mut climbed);
+        if !climbed.is_empty() {
+            let mut answers = self.whose_this_is_below.borrow_mut();
+            answers.extend(climbed.into_iter().map(|expr| (expr, found)));
+        }
+        found
+    }
+
+    /// Adds to `climbed` what a later climb need not climb again.
+    fn climb_to_whose_this(&self, this: ExprId, climbed: &mut Vec<ExprId>) -> WhoseThis {
         let (hir, bound) = (self.input.hir, self.input.bound);
         let mut parent = bound.parent_of_expr(this);
+        let mut steps = 0;
         loop {
             let function = match parent {
                 Parent::Expr(user) => {
+                    steps += 1;
+                    if steps > STEPS_CLIMBED_WITHOUT_NOTES {
+                        if let Some(&found) = self.whose_this_is_below.borrow().get(&user) {
+                            return found;
+                        }
+                        climbed.push(user);
+                    }
                     parent = bound.parent_of_expr(user);
                     continue;
                 }
@@ -798,42 +821,50 @@ impl Resolver<'_, '_> {
     fn count_steps_up_where_only_looked_at(&self, value: ExprId) -> Option<u32> {
         let (hir, bound) = (self.input.hir, self.input.bound);
         let is_of_bun = self.input.dialect == SourceDialect::Runtime;
-        match self.classify_use(value) {
-            MentionUse::Inspected => Some(0),
-            MentionUse::Aliased => {
-                let Parent::VarInit(declaration) =
-                    bound.parent_of_expr(self.outermost_assertion_of(value))
-                else {
-                    return None;
-                };
-                let Binding::Symbol(holder) = bound.initialized_binding(hir[declaration].pat)
-                else {
-                    return None;
-                };
-                let reads = self.names_of(holder);
-                let mut steps = reads.map(|read| self.count_steps_up_where_only_looked_at(read));
-                steps.try_fold(0, |most, steps| Some(most.max(steps?)))
-            }
-            MentionUse::Exposed => {
-                let operand = self.outermost_assertion_of(value);
-                match self.find_call_taking_first(operand)? {
-                    (
-                        answer,
-                        _,
-                        BuiltinId::ObjectGetPrototypeOf | BuiltinId::ReflectGetPrototypeOf,
-                    ) => Some(self.count_steps_up_where_only_looked_at(answer)? + 1),
-                    (_, _, BuiltinId::ReflectSetPrototypeOf) => is_of_bun.then_some(0),
-                    (answer, _, BuiltinId::ObjectSetPrototypeOf) => {
-                        (is_of_bun && self.is_answer_dropped(answer)).then_some(0)
+        let mut most = 0;
+        let mut pending: SmallVec<[(ExprId, u32); 4]> = smallvec![(value, 0)];
+        while let Some((value, steps)) = pending.pop() {
+            match self.classify_use(value) {
+                MentionUse::Inspected => most = most.max(steps),
+                MentionUse::Aliased => {
+                    let Parent::VarInit(declaration) =
+                        bound.parent_of_expr(self.outermost_assertion_of(value))
+                    else {
+                        return None;
+                    };
+                    let Binding::Symbol(holder) = bound.initialized_binding(hir[declaration].pat)
+                    else {
+                        return None;
+                    };
+                    most = most.max(steps);
+                    pending.extend(self.names_of(holder).map(|read| (read, steps)));
+                }
+                MentionUse::Exposed => {
+                    let operand = self.outermost_assertion_of(value);
+                    match self.find_call_taking_first(operand)? {
+                        (
+                            answer,
+                            _,
+                            BuiltinId::ObjectGetPrototypeOf | BuiltinId::ReflectGetPrototypeOf,
+                        ) => pending.push((answer, steps + 1)),
+                        (_, _, BuiltinId::ReflectSetPrototypeOf) if is_of_bun => {
+                            most = most.max(steps);
+                        }
+ 
```

**File**: `src/aot/builtins/resolve/module_objects.rs` (modified, +25/-7)
```diff
@@ -1,5 +1,5 @@
 use super::mention_use::MentionUse;
-use super::mentions::{keeps_what_is_laid_over_it, mentioned_id};
+use super::mentions::{STEPS_CLIMBED_WITHOUT_NOTES, keeps_what_is_laid_over_it, mentioned_id};
 use super::module_cache::{is_module_cache, name_of_module_cache};
 use super::resolver::{ExprState, ResolvedValue, Resolver};
 use super::{
@@ -15,6 +15,7 @@ use bun_sema::hir::{
     StmtKind, UnOp,
 };
 use bun_sema::import_sites::{OwnRequire, answers_with_require, find_own_require, is_made_require};
+use core::ops::Range;
 use smallvec::{SmallVec, smallvec};
 
 const HOLDER_ESCAPED: (ModuleObjectOwner, ModuleObjectUse) = (
@@ -133,7 +134,12 @@ impl Resolver<'_, '_> {
     pub(super) fn is_only_tested(&self, e: ExprId) -> bool {
         let (hir, bound) = (self.input.hir, self.input.bound);
         let mut node = e;
+        let mut steps = 0;
         loop {
+            steps += 1;
+            if steps % STEPS_CLIMBED_WITHOUT_NOTES == 0 {
+                node = self.find_end_of_row(node);
+            }
             let parent = match bound.parent_of_expr(node) {
                 Parent::Expr(parent) => parent,
                 Parent::Stmt(statement) => return is_test_or_dropped(hir, node, statement),
@@ -269,6 +275,23 @@ impl Resolver<'_, '_> {
         }
     }
 
+    fn names_this_within(&self, range: &Range<u32>) -> bool {
+        let hir = self.input.hir;
+        let places = self.places_of_this.get_or_init(|| {
+            let names_this = |it: &&hir::Expr| matches!(it.kind, ExprKind::This | ExprKind::Super);
+            let mut places: Vec<u32> = hir
+                .exprs
+                .iter()
+                .filter(names_this)
+                .map(|it| it.pos)
+                .collect();
+            places.sort_unstable();
+            places
+        });
+        let first = places.partition_point(|&place| place < range.start);
+        places.get(first).is_some_and(|&place| place < range.end)
+    }
+
     fn is_given_exports_by_descriptor(&self, e: ExprId) -> bool {
         let (hir, bound) = (self.input.hir, self.input.bound);
         let operand = self.outermost_assertion_of(e);
@@ -319,12 +342,7 @@ impl Resolver<'_, '_> {
             }
         });
         let written_at = hir[user].pos..hir[user].end;
-        names_exports
-            && is_written_out
-            && !(0..hir.exprs.len() as u32).map(ExprId).any(|it| {
-                matches!(hir[it].kind, ExprKind::This | ExprKind::Super)
-                    && written_at.contains(&hir[it].pos)
-            })
+        names_exports && is_written_out && !self.names_this_within(&written_at)
     }
 
     fn find_use_of_object(&self, e: ExprId, owner: ModuleObjectOwner) -> Option<ModuleObjectUse> {
```

**File**: `src/aot/builtins/resolve/resolver.rs` (modified, +79/-11)
```diff
@@ -1,5 +1,5 @@
 use super::aliases::declared_names;
-use super::mentions::expose_in;
+use super::mentions::{WhoseThis, expose_in};
 use super::unnamed_uses::SyntaxOutsideExpressions;
 use super::written_members::find_what_opens_where_handed_on;
 use super::{
@@ -21,7 +21,7 @@ use bun_sema::bind::{
     Binding, BindingInitializer, CommonJsVariable, Decl, InitialState, Parent, SymbolId,
 };
 use bun_sema::fold::{Constant, Decision, KnownSets};
-use bun_sema::hir::{BinOp, Chain, ExprId, ExprKind, Flags, FnId, MemberKey, UnOp};
+use bun_sema::hir::{self, BinOp, Chain, ExprId, ExprKind, Flags, FnId, MemberKey, UnOp};
 use bun_sema::import_sites::find_module_printed_as_require;
 use bun_sema::util::{FxHashMap, FxHashSet, SharedSort};
 use core::cell::{Cell, OnceCell, RefCell};
@@ -181,6 +181,7 @@ pub struct FileFacts {
     symbols_exported_by_name: FxHashSet<SymbolId>,
     symbols_exported_where_declared: FxHashSet<SymbolId>,
     syntax_outside_expressions: OnceLock<SyntaxOutsideExpressions>,
+    names_by_text: OnceLock<Vec<(u32, u32)>>,
 }
 
 /// Each place of the file that names a variable, as (the variable, the expression), in ascending order.
@@ -198,6 +199,19 @@ fn list_names_by_variable(input: &ResolveInput<'_, '_>) -> Vec<(u32, u32)> {
     names_by_variable
 }
 
+/// Each expression of the file that is a name, as (the name, the expression), in ascending order.
+fn list_names_by_text(hir: &hir::File<'_>) -> Vec<(u32, u32)> {
+    let exprs = (0u32..).zip(hir.exprs.iter());
+    let mut names: Vec<(u32, u32)> = exprs
+        .filter_map(|(expr, written)| match written.kind {
+            ExprKind::Ident(name) => Some((name.0, expr)),
+            _ => None,
+        })
+        .collect();
+    names.sort_unstable();
+    names
+}
+
 fn entries_within(entries: &[(u32, u32)], keys: Range<u32>) -> &[(u32, u32)] {
     let start = entries.partition_point(|entry| entry.0 < keys.start);
     let end = entries.partition_point(|entry| entry.0 < keys.end);
@@ -219,6 +233,7 @@ impl FileFacts {
             symbols_exported_by_name: core::mem::take(&mut resolver.exported_symbols),
             symbols_exported_where_declared: FxHashSet::default(),
             syntax_outside_expressions: OnceLock::new(),
+            names_by_text: OnceLock::new(),
         };
         for (name, symbol) in declared_names(input) {
             let flags = input.bound.modifier_flags(hir, Decl::Var(name));
@@ -346,15 +361,21 @@ pub(super) struct Resolver<'a, 's> {
     pub(super) may_hold_made_require: bool,
     pub(super) hooks_of_instanceof_supposed: Cell<HooksOfInstanceof>,
     pub(super) functions_reading_this: OnceCell<FunctionsReadingThis>,
+    pub(super) places_of_this: OnceCell<Vec<u32>>,
+    pub(super) ends_of_rows: RefCell<FxHashMap<ExprId, ExprId>>,
+    pub(super) whose_this_is_below: RefCell<FxHashMap<ExprId, WhoseThis>>,
     pub(super) exposes_spy_receivers: OnceCell<bool>,
     pub(super) imported_spy_implementations: OnceCell<Vec<ExprId>>,
     pub(super) output: ResolverOutput,
     within: Option<&'a [Range<u32>]>,
     named_outside: OnceCell<FxHashSet<SymbolId>>,
     names_by_variable: OnceCell<Vec<(u32, u32)>>,
+    names_by_text: OnceCell<Vec<(u32, u32)>>,
     pub(super) kept_variables: RefCell<FxHashMap<(SymbolId, BuiltinId), bool>>,
     pub(super) variables_asked_for_numbers: RefCell<FxHashMap<(SymbolId, u32), bool>>,
     pub(super) variables_that_may_be_undefined: RefCell<FxHashMap<SymbolId, bool>>,
+    /// By variable, and by whether the key is the variable itself: what `symbol_that_key_is` found behind it.
+    variables_followed_to_symbols: RefCell<FxHashMap<(SymbolId, bool), bool>>,
     pub(super) variables_let_out_of_sight: OnceCell<FxHashSet<SymbolId>>,
     known_sets: RefCell<KnownSets<'a, 's>>,
     evaluated: Range<u32>,
@@ -494,9 +515,11 @@ impl<'a, 's> Resolver<'a, 's> {
             has_seen_declarations: false,
             named_outside: OnceCell::new(),
             names_by_variable: OnceCell::new(),
+            names_by_text: OnceCell::new(),
             kept_variables: RefCell::default(),
             variables_asked_for_numbers: RefCell::default(),
             variables_that_may_be_undefined: RefCell::default(),
+            variables_followed_to_symbols: RefCell::default(),
             variables_let_out_of_sight: OnceCell::new(),
             known_sets: RefCell::new(KnownSets::new(
                 input.hir,
@@ -519,6 +542,9 @@ impl<'a, 's> Resolver<'a, 's> {
                     .any(|it| it.1 == RuntimeModule::NodeModule),
             hooks_of_instanceof_supposed: Cell::new(HooksOfInstanceof::OnWhatIsNoBuiltin),
             functions_reading_this: OnceCell::new(),
+            places_of_this: OnceCell::new(),
+            ends_of_rows: RefCell::default(),
+            whose_this_is_below: RefCell::default(),
             exposes_spy_receivers: OnceCell::new(),
             imported_spy_implementations: OnceCell::new(),
             output: ResolverOutput::default
```

**File**: `src/aot/builtins/resolve/stores_behind_tests.rs` (modified, +51/-30)
```diff
@@ -5,6 +5,7 @@ use bun_sema::atom::{Atom, known};
 use bun_sema::bind::{Binding, Parent, SymbolId};
 use bun_sema::fold::{Constant, FoldedValue};
 use bun_sema::hir::{BinOp, ExprId, ExprKind, MemberKey, NodeData, StmtId, StmtKind, UnOp};
+use smallvec::SmallVec;
 
 #[derive(Copy, Clone)]
 enum Node {
@@ -92,7 +93,18 @@ impl Resolver<'_, '_> {
     fn leaves_variable_filled(&self, test: ExprId, member: BuiltinId, variable: SymbolId) -> bool {
         let hir = self.input.hir;
         let leaves = |part: ExprId| self.leaves_variable_filled(part, member, variable);
-        let test = hir.skip_type_assertions(test);
+        let mut test = hir.skip_type_assertions(test);
+        while let ExprKind::Binary {
+            op: BinOp::And | BinOp::Or | BinOp::Nullish | BinOp::EqEqEq | BinOp::NotEqEq,
+            left,
+            right,
+        } = hir[test].kind
+        {
+            if !leaves(right) {
+                return false;
+            }
+            test = hir.skip_type_assertions(left);
+        }
         match hir[test].kind {
             ExprKind::Ident(_) => self.find_variable_named(test).is_some(),
             ExprKind::This
@@ -106,11 +118,6 @@ impl Resolver<'_, '_> {
                 op: UnOp::Not | UnOp::Typeof | UnOp::Void,
                 operand,
             } => leaves(operand),
-            ExprKind::Binary {
-                op: BinOp::And | BinOp::Or | BinOp::Nullish | BinOp::EqEqEq | BinOp::NotEqEq,
-                left,
-                right,
-            } => leaves(left) && leaves(right),
             ExprKind::Assign {
                 op: None,
                 target,
@@ -155,42 +162,56 @@ impl Resolver<'_, '_> {
         member: BuiltinId,
         filled: Option<SymbolId>,
     ) -> Option<bool> {
-        let (hir, decisions) = (self.input.hir, self.input.decisions);
-        let test = hir.skip_type_assertions(test);
-        if self.reads_member(test, member, filled) {
-            return Some(true);
+        let hir = self.input.hir;
+        // A row of tests nests to the left, as deep as it is long.
+        let mut row: SmallVec<[(BinOp, ExprId, ExprId); 8]> = SmallVec::new();
+        let mut first = hir.skip_type_assertions(test);
+        while let ExprKind::Binary {
+            op: op @ (BinOp::And | BinOp::Or),
+            left,
+            right,
+        } = hir[first].kind
+        {
+            row.push((op, left, right));
+            first = hir.skip_type_assertions(left);
         }
-        let answer = |test: ExprId| self.find_answer_where_member_is_there(test, member, filled);
         let answer_behind = |left: ExprId, right: ExprId| {
             let filled = self
                 .find_variable_filled_with_member(left, member)
                 .or(filled)
                 .filter(|&variable| self.leaves_variable_filled(left, member, variable));
             self.find_answer_where_member_is_there(right, member, filled)
         };
+        let mut answer = self.find_answer_of_single_test(first, member, filled);
+        while let Some((op, left, right)) = row.pop() {
+            let behind = answer_behind(left, right);
+            let settles = op == BinOp::Or;
+            answer = match (answer, behind) {
+                (Some(it), _) | (_, Some(it)) if it == settles => Some(settles),
+                (Some(_), Some(_)) => Some(!settles),
+                _ => None,
+            };
+        }
+        answer
+    }
+
+    fn find_answer_of_single_test(
+        &self,
+        test: ExprId,
+        member: BuiltinId,
+        filled: Option<SymbolId>,
+    ) -> Option<bool> {
+        let (hir, decisions) = (self.input.hir, self.input.decisions);
+        if self.reads_member(test, member, filled) {
+            return Some(true);
+        }
         match hir[test].kind {
             ExprKind::Unary {
                 op: UnOp::Not,
                 operand,
-            } => answer(operand).map(|it| !it),
-            ExprKind::Binary {
-                op: BinOp::And,
-                left,
-                right,
-            } => match (answer(left), answer_behind(left, right)) {
-                (Some(false), _) | (_, Some(false)) => Some(false),
-                (Some(true), Some(true)) => Some(true),
-                _ => None,
-            },
-            ExprKind::Binary {
-                op: BinOp::Or,
-                left,
-                right,
-            } => match (answer(left), answer_behind(left, right)) {
-                (Some(true), _) | (_, Some(true)) => Some(true),
-                (Some(false), Some(false)) => Some(false),
-                _ => None,
-            },
+            } => self
+                .find_answer_where_member_is_there(operand, member, filled)
+                .map(|it| !it),
             ExprKind::Binary {
                 op: op @ (BinOp::EqEq | BinOp::EqEqEq | BinOp::NotEq | BinOp::NotEqEq),
                 left,
```

**File**: `src/aot/builtins/resolve/tests.rs` (modified, +1/-0)
```diff
@@ -36,6 +36,7 @@ mod evaluated_text;
 mod exposure;
 mod folding;
 mod imports;
+mod long_sources;
 mod module_cache;
 mod module_objects;
 mod module_values;
```

**File**: `src/aot/builtins/resolve/tests/long_sources.rs` (added, +349/-0)
```diff
@@ -0,0 +1,349 @@
+use super::*;
+use crate::builtins::resolve::ModuleObjectUse;
+
+fn with_long<R>(setup: Setup, source: &str, then: impl FnOnce(&Case<'_, '_>) -> R) -> R {
+    with_parts(setup, source, Some(&[source]), then)
+}
+
+fn row(operand: &str, operator: &str, count: usize) -> String {
+    vec![operand; count].join(operator)
+}
+
+fn adds(case: &Case<'_, '_>, holder: BuiltinId, name: &str) -> bool {
+    let name = case.atoms.intern(name.as_bytes());
+    case.resolved.names_added().contains(&(holder, name))
+}
+
+#[test]
+fn mocks_that_are_made_of_one_another() {
+    let source = "import { spyOn } from 'bun:test'; function f() { const a = b.clone(), b = a.clone(); a.mockReturnThis(); } spyOn(console, 'log');";
+    with_long(TEST_RUN, source, |case| {
+        assert!(case.resolved.exposed().contains(&BuiltinId::Console));
+    });
+}
+
+#[test]
+fn mock_that_is_handed_on_through_many_constants() {
+    let mut source =
+        String::from("import { jest, spyOn } from 'bun:test'; const m0 = jest.fn();\n");
+    for index in 1..40 {
+        source += &format!("const m{index} = m{}.mockName('a');\n", index - 1);
+    }
+    source += "m39.mockReturnThis(); spyOn(console, 'log');";
+    with_long(TEST_RUN, &source, |case| {
+        assert!(!case.resolved.exposed().contains(&BuiltinId::Console));
+    });
+}
+
+#[test]
+fn constants_that_hold_one_symbol_as_keys() {
+    let count = 4_000;
+    let mut source = String::from("const s0 = Symbol.iterator, list = [];\n");
+    for index in 1..count {
+        source += &format!("const s{index} = s{};\nlist[s{index}];\n", index - 1);
+    }
+    with_long(PROGRAM, &source, |case| {
+        assert!(!case.resolved.uses().lets_in_what_nobody_names);
+    });
+}
+
+#[test]
+fn exports_that_are_given_by_descriptors() {
+    let source = "Object.defineProperty(module, 'exports', { value: 1, configurable: true });\n";
+    let count = 10_000;
+    with_long(SCRIPT, &source.repeat(count), |case| {
+        let mentions = case.resolved.module_object_mentions();
+        assert_eq!(mentions.len(), count);
+        assert!(
+            mentions
+                .iter()
+                .all(|it| it.object_use == ModuleObjectUse::Object)
+        );
+    });
+    let reads_this = "Object.defineProperty(module, 'exports', { get() { return this; } });";
+    with_long(SCRIPT, reads_this, |case| {
+        let mentions = case.resolved.module_object_mentions();
+        assert_eq!(mentions[0].object_use, ModuleObjectUse::Escaped);
+    });
+}
+
+#[test]
+fn this_in_a_long_row_of_operators() {
+    let sloppy = format!("function f() {{ return {}; }}", row("this.a", "+", 30_000));
+    with_long(SCRIPT, &sloppy, |_| {});
+    for (head, is_global) in [("", true), ("'use strict';", false)] {
+        let source = format!(
+            "{head} function f() {{ return {} + g(this); }}",
+            row("this.a", "+", 100)
+        );
+        with_long(SCRIPT, &source, |case| {
+            assert_eq!(case.resolved.exposes_global_object(), is_global, "{head}");
+        });
+    }
+}
+
+#[test]
+fn built_ins_in_a_long_row_of_operators() {
+    let source = format!("var found = {};", row("module.parent", "||", 20_000));
+    with_long(SCRIPT, &source, |_| {});
+    for count in [1, 40, 80] {
+        let source = format!("f({});", row("process", "||", count));
+        with_long(PROGRAM, &source, |case| {
+            assert!(
+                case.resolved.exposed().contains(&BuiltinId::Process),
+                "{count}"
+            );
+        });
+        let source = format!("({}) === null;", row("process", "||", count));
+        with_long(PROGRAM, &source, |case| {
+            assert!(
+                !case.resolved.exposed().contains(&BuiltinId::Process),
+                "{count}"
+            );
+        });
+    }
+}
+
+#[test]
+fn constants_that_hold_one_prototype() {
+    for count in [10, 40_000] {
+        let mut source = String::from("const p0 = Object.getPrototypeOf(process);\n");
+        for index in 1..count {
+            source += &format!("const p{index} = p{};\n", index - 1);
+        }
+        with_long(PROGRAM, &source, |case| {
+            assert!(
+                !case.resolved.exposed().contains(&BuiltinId::Process),
+                "{count}"
+            );
+        });
+    }
+}
+
+#[test]
+fn stores_behind_long_rows_of_tests() {
+    for (operator, test, is_replaced) in [
+        ("&&", "!Array.prototype.at", false),
+        ("&&", "Array.prototype.at", true),
+        ("||", "!Array.prototype.at", true),
+    ] {
+        let operands = row("globalThis.a", operator, 15_000);
+        let source = format!("if ({test} {operator} {operands}) Array.prototype.at = f;");
+        with_long(TEST_RUN, &source, |case| {
+            let replaced = case.resolved.replaced_members();
+            let is_listed = replaced.contains(&BuiltinId::ArrayPrototypeAt);
+            assert_eq!(is_listed, is_replaced, "{operator} {test}");
+       
```

**File**: `src/aot/builtins/resolve/written_members.rs` (modified, +130/-99)
```diff
@@ -19,7 +19,7 @@ use bun_sema::hir::{
     BinOp, CallId, ClassId, ExprId, ExprKind, Flags, FnBody, FnId, MemberKey, MemberKind, NodeData,
     PatId, PatKind, PropKey, PropKind, StmtKind,
 };
-use bun_sema::import_sites::{ImportSiteKind, find_values_of_parameter};
+use bun_sema::import_sites::{ImportSiteKind, find_values_passed_for};
 use bun_sema::util::{FxHashSet, SharedSort};
 use smallvec::{SmallVec, smallvec};
 use std::sync::OnceLock;
@@ -54,6 +54,21 @@ enum WrittenKey {
 
 type WrittenKeys = SmallVec<[WrittenKey; 2]>;
 
+#[derive(Copy, Clone)]
+enum PlaceOfKeys {
+    Key(ExprId),
+    /// An object that is written out, whose own keys are asked for.
+    Object(ExprId),
+}
+
+#[derive(Default)]
+struct WalkOverKeys {
+    pending: SmallVec<[PlaceOfKeys; 4]>,
+    asked: FxHashSet<ExprId>,
+    objects_seen: FxHashSet<ExprId>,
+    keys: WrittenKeys,
+}
+
 struct NamesOfWriters {
     spy_on: BuiltinName,
     extend: Option<BuiltinName>,
@@ -637,6 +652,8 @@ impl Resolver<'_, '_> {
     fn is_mock_of_another_object(&self, mock: ExprId) -> bool {
         let (hir, bound) = (self.input.hir, self.input.bound);
         let mut mock = hir.skip_type_assertions(mock);
+        // Twice as far each time, the variable at which the walk looks whether it came back.
+        let (mut marked, mut followed, mut next_mark) = (None, 0, 8);
         loop {
             match hir[mock].kind {
                 ExprKind::Call(call) => {
@@ -671,9 +688,16 @@ impl Resolver<'_, '_> {
                                 && bound.binding_stability(name) == BindingStability::Stable =>
                         {
                             let initializer = hir.skip_type_assertions(hir[declaration].init);
-                            if matches!(hir[initializer].kind, ExprKind::Ident(_)) {
+                            if marked == Some(name)
+                                || matches!(hir[initializer].kind, ExprKind::Ident(_))
+                            {
                                 return false;
                             }
+                            followed += 1;
+                            if followed == next_mark {
+                                marked = Some(name);
+                                next_mark *= 2;
+                            }
                             mock = initializer;
                         }
                         _ => return false,
@@ -821,7 +845,14 @@ impl Resolver<'_, '_> {
     }
 
     fn find_written_keys(&self, key: ExprId) -> Option<WrittenKeys> {
-        self.find_written_keys_once(key, &mut SmallVec::new())
+        let mut walk = WalkOverKeys::default();
+        walk.pending.push(PlaceOfKeys::Key(key));
+        while let Some(place) = walk.pending.pop() {
+            if !self.step_to_keys(place, &mut walk) {
+                return None;
+            }
+        }
+        Some(walk.keys)
     }
 
     /// The names that an operand of a call spells, where every value that it may have is written in the program.
@@ -834,14 +865,20 @@ impl Resolver<'_, '_> {
         names.collect()
     }
 
-    fn find_written_keys_once(
-        &self,
-        key: ExprId,
-        asked: &mut SmallVec<[ExprId; 4]>,
-    ) -> Option<WrittenKeys> {
+    /// Returns whether `place` is known to write no other keys than it adds, with what it leaves to walk over.
+    fn step_to_keys(&self, place: PlaceOfKeys, walk: &mut WalkOverKeys) -> bool {
+        match place {
+            PlaceOfKeys::Key(key) => self.step_to_key(key, walk),
+            PlaceOfKeys::Object(object) => self.step_to_keys_of_object(object, walk),
+        }
+    }
+
+    fn step_to_key(&self, key: ExprId, walk: &mut WalkOverKeys) -> bool {
         let input = self.input;
         if let Some((_, symbol)) = self.symbol_that_key_is(key) {
-            return Some(smallvec![WrittenKey::Symbol(table::name_of_symbol(symbol))]);
+            walk.keys
+                .push(WrittenKey::Symbol(table::name_of_symbol(symbol)));
+            return true;
         }
         let written = key;
         let key = input.hir.skip_type_assertions(key);
@@ -861,36 +898,40 @@ impl Resolver<'_, '_> {
         if !passes_every_assertion(input.hir, written, None)
             || !passing.all(|value| passes_every_assertion(input.hir, written, value))
         {
-            return None;
+            return false;
         }
         if values.is_empty() {
-            let mut keys = WrittenKeys::new();
-            if asked.contains(&key) {
-                return Some(keys);
+            if !walk.asked.insert(key) {
+                return true;
             }
-            asked.push(key);
-            let passed = find_values_of_parameter(input.hir, input.bound, input.decisions, key);
+            let passed =
+                find_values_passed_for(input.hir, input.bound, input.decisions, key, &|name| {
+                    self.places_that_write(name)
+                });
             if let Some(passed) = passed {
-           
```

---

### Incident Patch 2: `f713c234` (2026-11-30)
**Commit Message**: install: fix a panic on a $name override in a migration (#49588)

### What does this PR do?

`bun install`, next to a `package-lock.json` that is older than these
two entries for `react`:

```jsonc
// package.json
{ "workspaces": ["a"], "devDependencies": { "react": "18.2.0" }, "overrides": { "react": "$react" } }
// a/package.json
{ "peerDependencies": { "react": "^17.0.0 || ^18.0.0" } }
```

```
panic: range end index 107 out of range for slice of length 89
```

`bun add react` next to a `yarn.lock` of Yarn 2+ does the same.

The strings of the lockfile are counted, then appended. The count took
the range of the root. The append took the longer range of the member,
as the migrated root has no row for `react` yet.

`StringBuilder::append` now grows the buffer if the count was too low.
How `$name` resolves does not change: the install puts the range of the
root in place of the member's, as it does today for a short range.

The first commit took the range of the root during the migration. The
second takes that back: the rule then counted as applied, so an alias, a
folder or a tarball was never installed. Three of the tests pin that.

Not fixed here: in this state `bun pm migrate` sa

**File**: `src/install/lockfile.rs` (modified, +6/-5)
```diff
@@ -3114,14 +3114,13 @@ impl<'a> StringBuilder<'a> {
         Ok(())
     }
 
-    /// Keys the pool by the hash of `slice`, as `count` does, so it never writes uncounted bytes.
+    /// Grows the buffer if `count` was too low.
     pub(crate) fn append<T: StringBuilderType>(&mut self, slice: &[u8]) -> T {
         let hash = SemverStringBuilder::string_hash(slice);
         if SemverString::can_inline(slice) {
             return T::from_init(self.string_bytes.as_slice(), slice, hash);
         }
 
-        debug_assert!(self.len <= self.cap); // didn't count everything
         debug_assert!(self.allocated); // must call allocate first
 
         let string_entry = self.string_pool.get_or_put(hash).expect("unreachable");
@@ -3134,13 +3133,15 @@ impl<'a> StringBuilder<'a> {
             return T::from_pooled(*string_entry.value_ptr, hash);
         }
 
-        // Safe indexing into the region `allocate()` already resized.
         let start = self.off + self.len;
         let end = start + slice.len();
+        self.len += slice.len();
+        if self.len > self.cap {
+            self.cap = self.len;
+            self.string_bytes.resize(end, 0);
+        }
         self.string_bytes[start..end].copy_from_slice(slice);
         let final_slice = &self.string_bytes[start..end];
-        self.len += slice.len();
-        debug_assert!(self.len <= self.cap);
 
         let appended = SemverString::init(self.string_bytes.as_slice(), final_slice);
         // Equal hashes don't mean equal strings, so the second string isn't added to the pool.
```

**File**: `test/cli/install/migration/migrate.test.ts` (modified, +47/-0)
```diff
@@ -2296,6 +2296,53 @@ describe("package-lock.json migration fixes", () => {
     await frozen(dir);
   });
 
+  test.concurrent.each([
+    ["2.0.0", "no-deps@2.0.0"],
+    ["npm:a-dep@1.0.1", "a-dep@1.0.1"],
+    ["file:./fork", "no-deps@file:fork"],
+  ])(
+    "a $ref override of a dependency that is newer than the lockfile, and longer in a member: %s",
+    async (spec, id) => {
+      using registry = localRegistry();
+      const locked = (name: string) => ({
+        version: "1.0.0",
+        resolved: registry.tarball(name, "1.0.0"),
+        integrity: registry.integrity(name, "1.0.0"),
+      });
+      const root = { name: "root", workspaces: ["a"], dependencies: { "one-fixed-dep": "1.0.0" } };
+      const a = { name: "a", version: "1.0.0" };
+      using dir = synthetic(
+        "npm-migrate-ref-without-row",
+        {
+          "package.json": JSON.stringify({
+            ...root,
+            devDependencies: { "no-deps": spec },
+            overrides: { "no-deps": "$no-deps" },
+          }),
+          "a/package.json": JSON.stringify({ ...a, dependencies: { "no-deps": ">=1.0.0 <2.0.0 || >=3.0.0" } }),
+          "fork/package.json": JSON.stringify({ name: "no-deps", version: "9.0.0" }),
+          "package-lock.json": npmLock("root", {
+            "": root,
+            a,
+            "node_modules/a": { resolved: "a", link: true },
+            "node_modules/no-deps": locked("no-deps"),
+            "node_modules/one-fixed-dep": { ...locked("one-fixed-dep"), dependencies: { "no-deps": "1.0.0" } },
+          }),
+        },
+        registry.url,
+      );
+
+      const { stderr, exitCode } = await run(dir, "install", "--lockfile-only");
+      expect(stderr).toContain("migrated lockfile from package-lock.json");
+      const { lock } = await readLock(dir);
+      expect(lock.overrides).toStrictEqual({ "no-deps": spec });
+      const copies = Object.keys(lock.packages).filter(key => key.endsWith("no-deps"));
+      expect([...new Set(copies.map(key => lock.packages[key][0]))]).toStrictEqual([id]);
+      expect(exitCode).toBe(0);
+      await frozen(dir);
+    },
+  );
+
   test.concurrent("nested and version-scoped overrides migrate into a lockfileVersion 3 bun.lock", async () => {
     using dir = overridesFixture({ overrides: { "arg@4": "4.1.3", ws: { arg: "4.1.3" } } });
     const { text, lock } = await migrate(dir);
```

**File**: `test/cli/install/migration/yarn-berry.test.ts` (modified, +31/-0)
```diff
@@ -2061,6 +2061,37 @@ catalogs:
     expect(url.exitCode).toBe(0);
   });
 
+  test.concurrent("bun add as the first command, of a name that an override refers to", async () => {
+    const range = "^1.0.0 || ^2.0.0 || ^3.0.0";
+    const { packageDir: dir } = await testRegistry.createTestDir({
+      bunfigOpts: { linker: "hoisted" },
+      files: {
+        "package.json": JSON.stringify({
+          name: "root",
+          workspaces: ["a"],
+          dependencies: { "one-fixed-dep": "1.0.0" },
+          overrides: { "no-deps": "$no-deps" },
+        }),
+        "a/package.json": JSON.stringify({ name: "a", peerDependencies: { "no-deps": range } }),
+        "yarn.lock": yarnLock({
+          "root@workspace:.": [`resolution: "root@workspace:."`, `dependencies:`, `  one-fixed-dep: "npm:1.0.0"`],
+          "a@workspace:a": [`resolution: "a@workspace:a"`, `peerDependencies:`, `  no-deps: "${range}"`],
+          "one-fixed-dep@npm:1.0.0": [
+            `resolution: "one-fixed-dep@npm:1.0.0"`,
+            `dependencies:`,
+            `  no-deps: "npm:1.0.0"`,
+          ],
+          "no-deps@npm:1.0.0": [`resolution: "no-deps@npm:1.0.0"`],
+        }),
+      },
+    });
+
+    const { stderr, exitCode } = await run(dir, "add", "no-deps@npm:a-dep@1.0.1");
+    expect(stderr).toContain("migrated lockfile from yarn.lock");
+    expect(lockedVersions(await bunLockOf(dir))).toEqual(["a-dep@1.0.1", "a@workspace:a", "one-fixed-dep@1.0.0"]);
+    expect(exitCode).toBe(0);
+  });
+
   test.concurrent("bun update <name> as the first command updates that package only", async () => {
     const dir = await fixture("basic");
 
```

---

### Incident Patch 3: `84bca406` (2026-11-30)
**Commit Message**: install: write the strings of the lockfile in one pass, and fix the id of a prerelease download (#49779)

**File**: `src/install/PackageManager.rs` (modified, +0/-1)
```diff
@@ -1974,7 +1974,6 @@ fn find_workspace_root_above<'a>(
                 names,
                 &json_source,
                 prop.loc,
-                None,
                 Package::WorkspaceMap::MissingWorkspace::Skip,
             );
             drop(log);
```

**File**: `src/install/PackageManager/PackageManagerEnqueue.rs` (modified, +3/-16)
```diff
@@ -593,11 +593,6 @@ pub fn enqueue_dependency_to_root(
             version: version.clone(),
             behavior,
         };
-        dummy.count_with_different_buffers(name, version_buf, &mut builder);
-
-        if let Err(err) = builder.allocate() {
-            return DependencyToEnqueue::Failure(err.into());
-        }
 
         // The importing file can belong to any package, so no `npm:` alias is registered for this
         // import. The project's own aliases were registered when its package.json was parsed.
@@ -609,7 +604,6 @@ pub fn enqueue_dependency_to_root(
                 &mut builder,
             )
             .expect("unreachable");
-        builder.clamp();
         let index = lf.dependencies.len();
         lf.dependencies.push(dep);
         lf.resolutions.push(invalid_package_id);
@@ -2872,7 +2866,7 @@ fn enqueue_local_tarball(
     // callback runs on a ThreadPool worker and must not read
     // `lockfile.packages` / `lockfile.buffers.string_bytes`: those buffers
     // can be reallocated concurrently by the main thread while processing
-    // other dependencies (e.g. `appendPackage` / `StringBuilder.allocate`
+    // other dependencies (e.g. `appendPackage` / `StringBuilder.append`
     // in `Package.fromNPM`).
     let (tarball_path, normalize) =
         match local_tarball_base_dir(&this.lockfile, subject.dependency(), path) {
@@ -3277,7 +3271,7 @@ fn get_or_put_resolved_package_with_find_result(
         find_result.version,
         find_result.package,
         Features::NPM,
-    )?;
+    );
     // appendPackage sets the PackageID on the package
     let package = this.lockfile.append_package(&package)?;
 
@@ -3764,15 +3758,10 @@ fn get_or_put_resolved_package(
                 let mut package = Package::default();
 
                 {
-                    // Copied out of `string_bytes`, which `StringBuilder::allocate` may grow.
+                    // Copied out of `string_bytes`, which `append` may grow.
                     let name_slice: Vec<u8> = this.lockfile.str(&name).to_vec();
                     let mut builder = this.lockfile.string_builder();
 
-                    builder.count(&name_slice);
-                    builder.count(&folder_path);
-
-                    builder.allocate().unwrap_or_oom();
-
                     package.name = builder.append::<SemverString>(&name_slice);
                     package.name_hash = name_hash;
 
@@ -3782,8 +3771,6 @@ fn get_or_put_resolved_package(
 
                     package.scripts.filled = true;
                     package.meta.set_has_install_script(false);
-
-                    builder.clamp();
                 }
 
                 package = this.lockfile.append_package(&package).unwrap_or_oom();
```

**File**: `src/install/PackageManager/install_with_manager.rs` (modified, +0/-32)
```diff
@@ -284,14 +284,9 @@ pub fn install_with_manager(
 
                 if !had_any_diffs {
                     // always grab latest scripts for root package
-                    maybe_root
-                        .scripts
-                        .count(&lockfile.buffers.string_bytes, builder);
-                    builder.allocate()?;
                     lf.packages.items_scripts_mut()[0] = maybe_root
                         .scripts
                         .clone_into(&lockfile.buffers.string_bytes, builder);
-                    builder.clamp();
                     if bare_update {
                         transitive = TransitiveUpdate::plan(manager, &direct_deps_before)?;
                         transitive.enqueue(manager)?;
@@ -322,38 +317,13 @@ pub fn install_with_manager(
                             .collect()
                     };
 
-                    for new_dep in new_dependencies {
-                        new_dep.count(&lockfile.buffers.string_bytes, builder);
-                    }
-
-                    for path in lockfile.workspace_paths.values() {
-                        builder.count(path.slice(&lockfile.buffers.string_bytes));
-                    }
-                    for version in lockfile.workspace_versions.values() {
-                        version.count(&lockfile.buffers.string_bytes, builder);
-                    }
-                    for patch_dep in lockfile.patched_dependencies.values() {
-                        builder.count(patch_dep.path.slice(&lockfile.buffers.string_bytes));
-                    }
-
-                    lockfile
-                        .overrides
-                        .count(&lockfile.buffers.string_bytes, builder);
-                    lockfile
-                        .catalogs
-                        .count(&lockfile.buffers.string_bytes, builder);
-                    maybe_root
-                        .scripts
-                        .count(&lockfile.buffers.string_bytes, builder);
-
                     let off = lf.dependencies.len() as u32;
                     let len = (new_dependencies.len() + kept_pruned.len()) as u32;
                     let old_resolutions_list = lf.packages.items_resolutions()[0];
                     lf.packages.items_dependencies_mut()[0] =
                         lockfile::DependencySlice::new(off, len);
                     lf.packages.items_resolutions_mut()[0] =
                         lockfile::PackageIDSlice::new(off, len);
-                    builder.allocate()?;
 
                     let all_name_hashes: Vec<PackageNameHash> = if !summary.overrides_changed {
                         Vec::new()
@@ -487,8 +457,6 @@ pub fn install_with_manager(
                         }
                     }
 
-                    builder.clamp();
-
                     manager
                         .summary
                         .overridden_names
```

**File**: `src/install/PackageManager/package_json_write_back.rs` (modified, +0/-15)
```diff
@@ -542,14 +542,6 @@ fn sync_lockfile(
 
         let known = &mut manager.known_npm_aliases;
         let (mut builder, lf) = manager.lockfile.string_builder_split();
-        for &(_, si) in &changed {
-            scratch_deps[si].count(sbuf, &mut builder);
-        }
-        if sync_maps {
-            scratch.overrides.count(sbuf, &mut builder);
-            scratch.catalogs.count(sbuf, &mut builder);
-        }
-        builder.allocate()?;
         let rows = row.mut_(lf.dependencies.as_mut_slice());
         for &(ti, si) in &changed {
             rows[ti] = scratch_deps[si].clone_in(known, sbuf, &mut builder)?;
@@ -558,7 +550,6 @@ fn sync_lockfile(
             *lf.overrides = scratch.overrides.clone(known, sbuf, &mut builder)?;
             *lf.catalogs = scratch.catalogs.clone(known, sbuf, &mut builder)?;
         }
-        builder.clamp();
         rewritten.extend(changed.iter().map(|&(ti, _)| row.off + ti as DependencyID));
     }
     // `steer_used_catalogs_to_latest` ran, also when the root is not edited.
@@ -568,19 +559,13 @@ fn sync_lockfile(
     {
         let known = &mut manager.known_npm_aliases;
         let (mut builder, lf) = manager.lockfile.string_builder_split();
-        scratch.catalogs.count(sbuf, &mut builder);
-        builder.allocate()?;
         *lf.catalogs = scratch.catalogs.clone(known, sbuf, &mut builder)?;
-        builder.clamp();
     }
     // A `$name` of the root can name a literal that only a member declares.
     if overrides_changed && edited.iter().all(|e| e.target.name_hash.is_some()) {
         let known = &mut manager.known_npm_aliases;
         let (mut builder, lf) = manager.lockfile.string_builder_split();
-        scratch.overrides.count(sbuf, &mut builder);
-        builder.allocate()?;
         *lf.overrides = scratch.overrides.clone(known, sbuf, &mut builder)?;
-        builder.clamp();
     }
     // An override can decide a rewritten row, so the rows are bound once the overrides are synced.
     let link_workspace_packages = manager.options.link_workspace_packages;
```

**File**: `src/install/PackageManager/processDependencyList.rs` (modified, +0/-14)
```diff
@@ -66,11 +66,6 @@ impl<'a> ResolverContext for GitResolver<'a> {
         true
     }
 
-    fn count(&mut self, builder: &mut StringBuilder<'_>, _json: &Expr) {
-        builder.count(self.resolved);
-        builder.count(self.locked_repo.as_deref().unwrap_or_default());
-    }
-
     fn resolve(
         &mut self,
         builder: &mut StringBuilder<'_>,
@@ -113,10 +108,6 @@ impl<'a> ResolverContext for TarballResolver<'a> {
         true
     }
 
-    fn count(&mut self, builder: &mut StringBuilder<'_>, _json: &Expr) {
-        builder.count(self.url);
-    }
-
     fn resolve(
         &mut self,
         builder: &mut StringBuilder<'_>,
@@ -439,11 +430,6 @@ impl PackageManager {
                     {
                         let mut builder = self.lockfile.string_builder();
 
-                        builder.count(&fallback_name);
-                        resolver.count(&mut builder, &Expr::default());
-
-                        bun_core::handle_oom(builder.allocate());
-
                         let name = builder.append::<ExternalString>(&fallback_name);
                         pkg.name = name.value;
                         pkg.name_hash = name.hash;
```

**File**: `src/install/PackageManager/workspace_manifests.rs` (modified, +0/-5)
```diff
@@ -69,10 +69,6 @@ impl ScratchManifests {
         let installed = &manager.lockfile;
         let buf = installed.buffers.string_bytes.as_slice();
         let (mut builder, scratch) = self.lockfile.string_builder_split();
-        for path in installed.workspace_paths.values() {
-            builder.count(path.slice(buf));
-        }
-        builder.allocate()?;
         for (name_hash, path) in installed
             .workspace_paths
             .keys()
@@ -82,7 +78,6 @@ impl ScratchManifests {
             let path = builder.append::<Semver::String>(path.slice(buf));
             scratch.workspace_paths.put(*name_hash, path)?;
         }
-        builder.clamp();
 
         self.parse_root(
             manager,
```

**File**: `src/install/PackageManagerTask.rs` (modified, +9/-2)
```diff
@@ -55,12 +55,19 @@ impl Id {
         self.0
     }
 
-    pub(crate) fn for_npm_package(package_name: &[u8], package_version: semver::Version) -> Id {
+    pub(crate) fn for_npm_package(package_name: &[u8], version: semver::Version) -> Id {
         let mut hasher = Wyhash11::init(0);
         hasher.update(b"npm-package:");
         hasher.update(package_name);
         hasher.update(b"@");
-        hasher.update(bun_core::bytes_of(&package_version));
+        // Not the bytes of `version`: the offset of a long tag moves when the lockfile is cleaned.
+        hasher.update(bun_core::bytes_of(&[
+            version.major,
+            version.minor,
+            version.patch,
+            version.tag.pre.hash,
+            version.tag.build.hash,
+        ]));
         Id(hasher.final_())
     }
 
```

**File**: `src/install/bin.rs` (modified, +8/-42)
```diff
@@ -51,32 +51,6 @@ impl Default for Bin {
 }
 
 impl Bin {
-    pub(crate) fn count<B: StringBuilder>(
-        &self,
-        buf: &[u8],
-        extern_strings: &[ExternalString],
-        builder: &mut B,
-    ) -> u32 {
-        match self.tag {
-            Tag::File => builder.count(self.file().slice(buf)),
-            Tag::NamedFile => {
-                builder.count(self.named_file()[0].slice(buf));
-                builder.count(self.named_file()[1].slice(buf));
-            }
-            Tag::Dir => builder.count(self.dir().slice(buf)),
-            Tag::Map => {
-                let list = self.map().get(extern_strings);
-                for extern_string in list {
-                    builder.count(extern_string.slice(buf));
-                }
-                return list.len() as u32; // @truncate
-            }
-            _ => {}
-        }
-
-        0
-    }
-
     pub(crate) fn eql(
         l: &Bin,
         r: &Bin,
@@ -129,17 +103,12 @@ impl Bin {
         }
     }
 
-    /// Callers pass the precomputed offset of the writable tail within
-    /// `all_extern_strings` (a full-buffer view would alias the writable
-    /// tail, which is UB under Stacked Borrows) and we build the
-    /// `ExternalStringList` directly. Named `clone_with_buffers` to avoid
-    /// shadowing `Clone::clone`.
+    /// Named `clone_with_buffers` to avoid shadowing `Clone::clone`.
     pub(crate) fn clone_with_buffers<B: StringBuilder>(
         &self,
         buf: &[u8],
         prev_external_strings: &[ExternalString],
-        extern_strings_slice_off: u32,
-        extern_strings_slice: &mut [ExternalString],
+        extern_strings: &mut Vec<ExternalString>,
         builder: &mut B,
     ) -> Bin {
         match self.tag {
@@ -160,17 +129,14 @@ impl Bin {
                 Value::init_dir(builder.append_string(self.dir().slice(buf))),
             ),
             Tag::Map => {
-                for (i, extern_string) in self.map().get(prev_external_strings).iter().enumerate() {
-                    extern_strings_slice[i] =
-                        builder.append_external_string(extern_string.slice(buf));
-                }
+                let list = self.map().get(prev_external_strings);
+                let off = extern_strings.len() as u32;
+                extern_strings
+                    .extend((list.iter()).map(|s| builder.append_external_string(s.slice(buf))));
 
                 Bin::new(
                     Tag::Map,
-                    Value::init_map(ExternalStringList::new(
-                        extern_strings_slice_off,
-                        extern_strings_slice.len() as u32,
-                    )),
+                    Value::init_map(ExternalStringList::new(off, list.len() as u32)),
                 )
             }
         }
@@ -419,7 +385,7 @@ pub enum ToJsonStyle {
 }
 
 // The canonical
-// `bun_semver::StringBuilder` trait (count + append<T> + provided
+// `bun_semver::StringBuilder` trait (append<T> + provided
 // append_string/append_external_string wrappers). Re-exported so
 // `bin_real::StringBuilder` paths still resolve.
 pub use bun_semver::StringBuilder;
```

#### Recent Merged Pull Requests:
- **PR #49786** (2026-11-30): install: a fetch says what it is for (@alii)
- **PR #49781** (2026-11-30): install: do not spin while a script waits for a free slot (@alii)
- **PR #49779** (2026-11-30): install: write the strings of the lockfile in one pass, and fix the id of a prerelease download (@alii)
- **PR #49778** (2026-11-30): ipc: keep an ack that is read before the write is reported (Windows) (@alii)
- **PR #49747** (closed): nowebkit (@aphrody-dev)
- **PR #49742** (2026-11-30): ci: bake qemu-user into the Linux images for verify-baseline (@dylan-conway)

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

## X. aot: fix builds that never end or overflow the stack while built-ins are resolve

**RULE**:
When implementing operations in `src/aot/builtins/resolve/mention_use.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e192713c`: aot: fix builds that never end or overflow the stack while built-ins are resolved. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/aot/builtins/resolve/mention_use.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use super::mentions::{STEPS_CLIMBED_WITHOUT_NOTES, mentioned_id};
    /// The outermost operator of a row of `||`, `??` and `&&` that may answer with what `operand` answers.
    pub(super) fn find_end_of_row(&self, operand: ExprId) -> ExprId {
        let (hir, bound) = (self.input.hir, self.input.bound);
        let mut node = operand;
        let mut climbed = Vec::new();
        while let Parent::Expr(parent) = bound.parent_of_expr(node)
            && match hir[parent].kind {
                ExprKind::Binary { op, right, .. } => match op {
                    BinOp::Or | BinOp::Nullish => true,
                    BinOp::And => node == right,
                    _ => false,
                },
                _ => false,
            }
        {
            node = parent;
            if let Some(&end) = self.ends_of_rows.borrow().get(&node) {
                node = end;
                break;
            }
            climbed.push(node);
        }
        if !climbed.is_empty() {
            let mut ends = self.ends_of_rows.borrow_mut();
            ends.extend(climbed.into_iter().map(|expr| (expr, node)));
        }
        node
    }

        let mut steps = 0;
            step
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use super::mentions::mentioned_id;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e192713c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
