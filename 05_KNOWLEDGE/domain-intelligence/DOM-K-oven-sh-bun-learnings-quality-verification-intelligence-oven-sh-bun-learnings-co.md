# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T12:19:32.621Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T12:19:32.621Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `eb788fcf`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T12:19:23.776Z  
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
> **Harvest Timestamp**: 2026-12-03T12:19:23.637Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97194 stars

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
- **Issue #49883** (2026-12-02): **bun:test: `expect(p).rejects` fails with the rejection reported as thrown when `p` rejects via a returned async call from a timer, after an earlier test**
  *Symptoms*: ### What version of Bun is running?  1.4.5 (a7733435c); also reproduces on 1.4.4 (38afee6c8)  ### What platform is your computer?  Windows 11 x64  ### What steps can reproduce the bug?  `rejects.test.ts`:  ```ts import { expect, test } from 'bun:test';  // an async function that returns another async function's promise const respondWith = (answer: () => unknown) => async () => {     const respond = async () => ({ data: await answer() });     return respond(); }; // the work starts from a timer const viaTimer = <T>(send: () => Promise<T>) =>     new Promise<T>((resolve, reject) =>         setTimeout(() => send().then(resolve, reject), 1)     );  test('first: succeeds', async () => {     expect(await viaTimer(respondWith(() => 1))).toEqual({ data: 1 }); });  test('second: rejects', async () => {     await expect(         viaTimer(respondWith(() => { throw new Error('boom'); }))     ).rejects.toThrow('boom'); }); ```  ``` bun test rejects.test.ts ```  ### What is the expected behavior?  Both tests pass: the promise in `second` rejects with `boom`, and `expect().rejects.toThrow('boom')` matches it.  ### What do you see instead?  ``` 19 |         viaTimer(respondWith(() => { throw new Error('boom'); })) error: boom (fail) second: rejects  1 pass  1 fail ```  The error is printed as if it were thrown, not as a failed match. `.rejects.toBeInstanceOf(Error)` fails the same way.  ### Additional information  It needs all of these; changing any one makes `second` pass:  | Change | Resul

- **Issue #49808** (2026-12-01): **bun:test: `expect().rejects` / `.resolves` inside a MessagePort `onmessage` continuation permanently stalls the port**
  *Symptoms*: ### What version of Bun is running?  1.4.4+38afee6c8 (also reproduces on 1.4.5)  ### What platform is your computer?  Darwin 27.2.0 arm64  ### What steps can reproduce the bug?  A `MessageChannel` used as a "next task" scheduler (the pattern `@agentclientprotocol/sdk` >= 2.9.0 uses to dispatch every inbound message). From code running in the port's `onmessage` continuation, `await expect(p).rejects` on a promise that needs the port to deliver one more message:  ```ts // nested.test.ts import { expect, test } from "bun:test";  const { port1: receiver, port2: sender } = new MessageChannel(); const waiting: (() => void)[] = []; receiver.onmessage = () => {   waiting.shift()?.(); }; const nextTask = () =>   new Promise<void>((resolve) => {     waiting.push(resolve);     sender.postMessage(undefined);   });  test("expect().rejects inside a MessagePort-dispatched continuation", async () => {   await nextTask(); // the rest of this test now runs in the port's drain   const failing = (async () => {     await nextTask(); // needs the port to deliver one more message     throw new Error("boom");   })();   await expect(failing).rejects.toThrow("boom"); }, 2000);  test("the port still delivers afterwards", async () => {   await nextTask(); }, 2000); ```  `bun test ./nested.test.ts`   ### What is the expected behavior?  Both tests pass, as they do when the matcher is replaced by a plain await:  ```ts expect(await failing.then(() => null, (e: Error) => e.message)).toBe("boom"); ```  ### Wh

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

### Incident Patch 1: `70bfc9b9` (2026-12-03)
**Commit Message**: test: fix races in worker, terminal, retry, WebSocket and database tests (#49905)

### What does this PR do?

Fixes flaky tests. Only tests and the test containers change.

| Test | Cause | Before → after |
| --- | --- | --- |
| `postgres-copy` | `open()` fails with EINTR while overlayfs copies a
baked data file up | mechanism reproduced; files are copied up at start
|
| `websocket-buffered-amount` | Windows takes the whole queue once the
socket is writable | 40/40 → 0/40 |
| `terminal` | fds are closed on another thread | 60/200 → 0/200 |
| `retry-flag` | the last attempt has the time limit too | 36/480 →
0/520 |
| `worker_threads` | the worker ends before `terminate()` | 60/60 → 0/60
|
| `fetch-keepalive` | the upload can finish | 44/300 → 0/300 |
| `node-sqlite`, `ssl-ctx-cache` | GC timing | 43/100, 113/200 → 0 |
| `module-graph-isolation` | a queued step runs late | 5/25 → 0/25 |
| napi `vm` timeout | fires before the addon is reached | 2/300 → 0/1200
|
| `setInterval`, `websocket`, abort timeout, waiter thread | wall-clock
bounds | order or a wider bound |

Not reproduced, fixed from the CI output: `worker_destruction` (Server
2019, arm64), `napi-value-ffi` (built every addon

**File**: `test/cli/test/retry-flag.test.ts` (modified, +30/-23)
```diff
@@ -315,10 +315,26 @@ retry = 3
   expect(exitCode).toBe(0);
 });
 
+// The time limit that ends the first attempt is the one of the last attempt too, which a busy machine can run past.
+async function runWithTimeLimit(cwd: string, args: string[]) {
+  for (let limit = 250; ; limit *= 4) {
+    await using proc = Bun.spawn({
+      cmd: [bunExe(), "test", ...args],
+      env: { ...bunEnv, LIMIT: String(limit) },
+      cwd,
+      stdout: "pipe",
+      stderr: "pipe",
+    });
+    const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
+    if (!stderr.includes("timed out") || limit === 4000) return { stdout, stderr, exitCode };
+  }
+}
+
 test("leftover work from an earlier attempt doesn't end or fail the retry", async () => {
   using dir = tempDir("retry-stale", {
     "stale.test.ts": `
       import { test, expect } from "bun:test";
+      const timeout = Number(process.env.LIMIT);
       const turn = () => new Promise(resolve => setImmediate(resolve));
       const turns = async () => { for (let i = 0; i < 5; i++) await turn(); };
       const attempts = {};
@@ -337,15 +353,15 @@ test("leftover work from an earlier attempt doesn't end or fail the retry", asyn
         if (!secondAttempt("fulfilled late")) return fulfilledLate.promise;
         fulfilledLate.resolve();
         await failAtTheEnd("fulfilled late");
-      }, { retry: 1, timeout: 500 });
+      }, { retry: 1, timeout });
 
       const rejectedLate = Promise.withResolvers();
       test("times out, then its promise is rejected", async () => {
         if (!secondAttempt("rejected late")) return rejectedLate.promise;
         rejectedLate.reject(new Error("rejected late: the first attempt"));
         await turns();
         console.log("rejected late: the second attempt ran to its end");
-      }, { retry: 1, timeout: 500 });
+      }, { retry: 1, timeout });
 
       test("done(error), then throws", async done => {
         if (!secondAttempt("done")) {
@@ -361,7 +377,7 @@ test("leftover work from an earlier attempt doesn't end or fail the retry", asyn
         if (!secondAttempt("late done")) return void (lateDone = done);
         lateDone();
         failAtTheEnd("late done").catch(done);
-      }, { retry: 1, timeout: 500 });
+      }, { retry: 1, timeout });
 
       test("a rejection nobody handles, and the end of the test", async () => {
         if (!secondAttempt("floating")) return void Promise.reject(new Error("floating: the first attempt"));
@@ -372,15 +388,7 @@ test("leftover work from an earlier attempt doesn't end or fail the retry", asyn
     `,
   });
 
-  await using proc = Bun.spawn({
-    cmd: [bunExe(), "test", "stale.test.ts"],
-    env: bunEnv,
-    cwd: String(dir),
-    stdout: "pipe",
-    stderr: "pipe",
-  });
-
-  const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
+  const { stdout, stderr, exitCode } = await runWithTimeLimit(String(dir), ["stale.test.ts"]);
 
   expect(stdout.split("\n").filter(line => line.includes("ran to its end"))).toEqual([
     "fulfilled late: the second attempt ran to its end",
@@ -410,31 +418,30 @@ test("a first attempt that throws after its time limit doesn't fail the run", as
   using dir = tempDir("retry-throws-after-timeout", {
     "late.test.ts": `
       import { afterEach, beforeEach, test } from "bun:test";
+      const timeout = Number(process.env.LIMIT);
       const turn = () => new Promise(resolve => setImmediate(resolve));
       const late = { test: Promise.withResolvers(), hook: Promise.withResolvers() };
       let attempt = 0;
+      let calls = 0;
 
       beforeEach(async () => {
         if (++attempt === 1) await late.hook.promise;
-      }, 250);
+      }, timeout);
 
       test("retried", async () => {
-        if (attempt === 2) await late.test.promise;
+        if (++calls === 1) await late.test.promise;
         late.hook.reject(new Error("thrown late by the hook"));
         late.test.reject(new Error("thrown late by the test"));
         for (let i = 0; i < 5; i++) await turn();
         console.log("attempt", attempt, "ran to its end");
-      }, { retry: 2, timeout: 250 });
+      }, { retry: 2, timeout });
     `,
   });
-  await using proc = Bun.spawn({
-    cmd: [bunExe(), "test", "late.test.ts", "--reporter=junit", "--reporter-outfile=junit.xml"],
-    env: bunEnv,
-    cwd: String(dir),
-    stdout: "pipe",
-    stderr: "pipe",
-  });
-  const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
+  const { stdout, stderr, exitCode } = await runWithTimeLimit(String(dir), [
+    "late.test.ts",
+    "--reporter=junit",
+    "--reporter-outfile=junit.xml",
+  ]);
   expect(stderr).not.toContain("thrown late");
   expect(stderr).toContain("(pass) retried (attempt 3)");
   expect(stdout).toContain("attempt 3 ran to its end\n");
```

**File**: `test/docker/docker-compose.yml` (modified, +12/-0)
```diff
@@ -8,12 +8,22 @@ services:
   # `init: true` and no shell in the health check: as PID 1 the postmaster adopts
   # the pg_isready that a timed-out CMD-SHELL check orphans and takes its exit
   # status 2 for a crashed backend (all sessions die, recovery).
+  #
+  # The entrypoint copies the files to the CoW layer before the server starts.
+  # Otherwise the first open() of a file does, and on overlayfs another one that
+  # waits for it fails with EINTR at a signal, which fails the query.
   postgres_plain:
     build:
       context: .
       dockerfile: Dockerfile.postgres-plain
     image: bun-postgres-plain:local
     init: true
+    entrypoint: &postgres-entrypoint
+      - sh
+      - -c
+      - find "$$PGDATA" -type f ! -path "*/pg_wal/*" -print0 | xargs -0 -P 8 -n 64 truncate -s +0 && exec docker-entrypoint.sh "$$@"
+      - sh
+    command: postgres
     ports:
       - target: 5432
         published: 0
@@ -32,6 +42,7 @@ services:
       dockerfile: Dockerfile
     image: bun-postgres-tls:local
     init: true
+    entrypoint: *postgres-entrypoint
     ports:
       - target: 5432
         published: 0
@@ -58,6 +69,7 @@ services:
       dockerfile: Dockerfile.postgres-auth
     image: bun-postgres-auth:local
     init: true
+    entrypoint: *postgres-entrypoint
     ports:
       - target: 5432
         published: 0
```

**File**: `test/js/bun/module-graph/module-graph-isolation.test.ts` (modified, +4/-3)
```diff
@@ -66,10 +66,11 @@ const dir = String(
       graph.dispose();
       // What the graph had already queued runs once; nothing that starts settles, so the loop takes
       // no step after that.
-      await hostTurnsPass(50);
       const before = state.ticks;
-      await hostTurnsPass(50);
-      const quiet = state.ticks === before;
+      await hostTurnsPass(100);
+      // The next step of a loop that went on would take about as long as that one.
+      if (state.ticks === before + 1) await hostTurnsPass(2 * hostTurns);
+      const quiet = state.ticks <= before + 1;
       writeSync(1, quiet ? "stops\\n" : "keeps running\\n");
       process.exit(0);
     `,
```

**File**: `test/js/bun/spawn/spawn_waiter_thread-fixture.js` (modified, +9/-0)
```diff
@@ -8,3 +8,12 @@ if (!process.env.WITHOUT_WAITER_THREAD) {
 
 // It ends with this process, which has the other end of its stdin.
 spawn(process.argv0, ["-e", "await Bun.stdin.text()"]);
+
+// Prints the share of the time with a running child that this process spent on a CPU.
+const cpu = process.cpuUsage();
+const start = performance.now();
+setTimeout(() => {
+  const { user, system } = process.cpuUsage(cpu);
+  console.log((user + system) / 1000 / (performance.now() - start));
+  process.exit(0);
+}, 500);
```

**File**: `test/js/bun/spawn/spawn_waiter_thread.test.ts` (modified, +14/-37)
```diff
@@ -1,50 +1,27 @@
 import { spawn } from "bun";
 import { expect, test } from "bun:test";
-import { bunEnv, bunExe, isLinux, isWindows } from "harness";
+import { bunEnv, bunExe, isLinux } from "harness";
 import { join } from "path";
 
-async function run(withWaiterThread: boolean) {
-  const proc = spawn({
-    env: {
-      ...bunEnv,
-      ...(withWaiterThread
-        ? { BUN_GARBAGE_COLLECTOR_LEVEL: "1", BUN_FEATURE_FLAG_FORCE_WAITER_THREAD: "1" }
-        : { WITHOUT_WAITER_THREAD: "1" }),
-    },
+test.concurrent.each([
+  ["without the waiter thread", { WITHOUT_WAITER_THREAD: "1" }],
+  ...(isLinux
+    ? [["with the waiter thread", { BUN_GARBAGE_COLLECTOR_LEVEL: "1", BUN_FEATURE_FLAG_FORCE_WAITER_THREAD: "1" }]]
+    : []),
+] as [string, Record<string, string>][])("issue #9404 %s", async (_, env) => {
+  await using proc = spawn({
+    env: { ...bunEnv, ...env },
     stderr: "inherit",
-    stdout: "inherit",
+    stdout: "pipe",
     stdin: "ignore",
     cmd: [bunExe(), join(__dirname, "spawn_waiter_thread-fixture.js")],
   });
-
-  setTimeout(
-    () => {
-      proc.kill(process.platform !== "win32" ? "SIGKILL" : undefined);
-    },
-    isWindows ? 5000 : 1000,
-  ).unref();
-
-  await proc.exited;
-
-  const resourceUsage = proc.resourceUsage()!;
+  const [stdout, exitCode] = await Promise.all([proc.stdout.text(), proc.exited]);
 
   // Assert we didn't use 100% of CPU time
-  console.log(resourceUsage.cpuTime);
-  expect(resourceUsage?.cpuTime.total).toBeLessThan(750_000n * (isWindows ? 5n : 1n));
-}
-
-test(
-  "issue #9404",
-  async () => {
-    const promises = [run(false)];
-    if (process.platform === "linux") {
-      promises.push(run(true));
-    }
-
-    await Promise.all(promises);
-  },
-  isWindows ? 6_000 : 5_000,
-);
+  expect(JSON.parse(stdout)).toBeLessThan(0.75);
+  expect(exitCode).toBe(0);
+});
 
 // Not everything retries a system call after EINTR: a native addon, bun:ffi, LeakSanitizer when the process exits.
 test.skipIf(!isLinux)("a child that exits does not interrupt a system call of the main thread", async () => {
```

**File**: `test/js/bun/terminal/terminal.test.ts` (modified, +9/-4)
```diff
@@ -849,7 +849,7 @@ describe("Bun.Terminal", () => {
         // Collection runs the finalizer, which hands the remaining pty fds to
         // a close thread; poll both conditions rather than a delay.
         let fdsAfter = openFds();
-        for (let i = 0; i < 50 && (collected < N || fdsAfter > fdsBefore); i++) {
+        for (const end = Date.now() + 3000; Date.now() < end && (collected < N || fdsAfter > fdsBefore); ) {
           churn();
           Bun.gc(true);
           await new Promise(r => setImmediate(r));
@@ -1141,7 +1141,7 @@ describe("Bun.Terminal", () => {
       }
     }
 
-    test("can create many terminals with FD cleanup", () => {
+    test("can create many terminals with FD cleanup", async () => {
       const terminals: Bun.Terminal[] = [];
       const TERMINAL_COUNT = 50;
 
@@ -1166,11 +1166,16 @@ describe("Bun.Terminal", () => {
         expect(terminal.closed).toBe(true);
       }
 
-      // Give time for cleanup
       Bun.gc(true);
 
+      // Another thread closes some of them.
+      let finalFds = countOpenFds();
+      for (const end = Date.now() + 3000; finalFds - baselineFds >= TERMINAL_COUNT * 2 && Date.now() < end;) {
+        await Bun.sleep(1);
+        finalFds = countOpenFds();
+      }
+
       // FD count should return to near baseline (within acceptable delta for GC timing)
-      const finalFds = countOpenFds();
       if (baselineFds >= 0 && finalFds >= 0) {
         const fdDelta = finalFds - baselineFds;
         // Allow some delta for async cleanup, but should be much less than the opened count
```

**File**: `test/js/node/child_process/fixtures/ipc_fixture.js` (modified, +2/-2)
```diff
@@ -16,8 +16,8 @@ if (process.argv[2] === "child") {
     console.log("Parent received:", JSON.stringify(message));
   });
 
-  // Handle child process exit
-  child.on("exit", code => {
+  // 'exit' can come while the channel is still open.
+  child.on("close", code => {
     console.log(`Child process exited with code ${code}`);
     try {
       console.log("send returned", child.send({ msg: "uh oh" }));
```

**File**: `test/js/node/http/node-http-server-close-drain.test.ts` (modified, +2/-2)
```diff
@@ -6,6 +6,7 @@ import { Agent as HttpsAgent, createServer as createHttpsServer, get as httpsGet
 import type { AddressInfo } from "node:net";
 import { connect, createServer as createNetServer } from "node:net";
 import { connect as tlsConnect } from "node:tls";
+import { untilRefused } from "../../../_util/until-refused";
 
 // Node's net.Server#close callback (and the 'close' event) only fires once
 // every accepted connection has ended. A connection that was mid-request
@@ -313,8 +314,7 @@ test.each([
     expect(await closed.promise).toBeUndefined();
     expect(called).toBe(false);
     // The port is free again: no second listener is left behind.
-    const refused = connect((address as AddressInfo).port, "127.0.0.1");
-    expect((await once(refused, "error"))[0].code).toBe("ECONNREFUSED");
+    await untilRefused((address as AddressInfo).port);
   } finally {
     server.close();
   }
```

---

### Incident Patch 2: `c8d0838d` (2026-12-02)
**Commit Message**: test: fix races in spawn, HTTP/2, test runner, watch and socket tests (#49909)

### What does this PR do?

Fixes races in 15 test files. Tests only. Numbers are failures before →
after, with threads or processes stalled at random.

| test | cause | |
|---|---|---|
| `spawn-signal` | fixed waits for the child | 56/60 → 0/60, Windows
21/200 → 0/200 |
| `serve-http2-lifecycle` | slept instead of waiting for the paused read
| 40/40 → 0/40 |
| `parallel` | a sleep had to outlast the other workers | 24/40 → 0/40 |
| `websocket` big messages | own timer | 28/30 → 0/30 |
| `expect-deferred`, `02499` | limits below a slow run | 16/16 → 0/16 |
| `process-stdin` | needed 3 of 8 tries at an order that is one in two
on a busy machine | Windows 53/128 → 0/128 |
| `process-execve` | listened again on a port that another test can get;
now counts sockets | 1 in CI |
| `fs` | 100 ms limit | 7/40 → 0/40 |
| `26142` | killed the server after 3 s | |
| `fake-timers` | 100 ms bound on real time | |
| `hot/watch` | truncate + write can be two reloads | 3 in CI, not
reproduced |
| `filter-workspace` | counted lines over several redraws | 1 on macOS,
not reproduced on Linux |
| `node-net`, `socket`, `webso

**File**: `test/cli/hot/watch.test.ts` (modified, +6/-15)
```diff
@@ -27,21 +27,12 @@ describe("--watch works", async () => {
       expect(done).toBe(false);
       expect(line).toBe("hello #1");
 
-      await writeFile(tmpfile, "console.log('hello #2')");
-      ({ value: line } = await iter.next());
-      expect(line).toBe("hello #2");
-
-      await writeFile(tmpfile, "console.log('hello #3')");
-      ({ value: line } = await iter.next());
-      expect(line).toBe("hello #3");
-
-      await writeFile(tmpfile, "console.log('hello #4')");
-      ({ value: line } = await iter.next());
-      expect(line).toBe("hello #4");
-
-      await writeFile(tmpfile, "console.log('hello #5')");
-      ({ value: line } = await iter.next());
-      expect(line).toBe("hello #5");
+      for (let i = 2; i <= 5; i++) {
+        // One system call. A write that also truncates can cause two reloads, or one that finds the file empty.
+        await writeFile(tmpfile, `console.log('hello #${i}')`, { flag: "r+" });
+        ({ value: line } = await iter.next());
+        expect(line).toBe(`hello #${i}`);
+      }
 
       process.kill("SIGKILL");
       await process.exited;
```

**File**: `test/cli/run/filter-workspace.test.ts` (modified, +1/-1)
```diff
@@ -711,7 +711,7 @@ describe("bun", () => {
   test("respects --elide-lines argument", () => {
     runElideLinesTest({
       elideLines: 15,
-      target_pattern: [/\[5 lines elided\]/, /(?:log_line[\s\S]*?){20}/],
+      target_pattern: [/\[5 lines elided\](?:[^\n]*\n[^\n]*log_line){15}/],
     });
   });
 
```

**File**: `test/cli/test/parallel.test.ts` (modified, +7/-2)
```diff
@@ -1124,8 +1124,13 @@ test("--parallel work-stealing balances an uneven directory split", async () =>
   // worker 3 owns the three fast files and finishes first. It then steals
   // from the back of the largest a-range. Assertions: all 11 complete, and the
   // PID that ran d/ also ran at least one a/ file (the steal).
-  const slow = `import {test,expect} from "bun:test"; import {appendFileSync} from "fs";
-    test("t", async () => { appendFileSync(process.env.LOG, JSON.stringify({pid: process.pid, file: import.meta.path}) + "\\n"); await Bun.sleep(250); expect(1).toBe(1); });`;
+  // An a/ file ends once all four workers are in one.
+  const slow = `import {test} from "bun:test"; import {appendFileSync, mkdirSync, readdirSync} from "fs";
+    test("t", async () => {
+      appendFileSync(process.env.LOG, JSON.stringify({pid: process.pid, file: import.meta.path}) + "\\n");
+      mkdirSync("in-a/" + process.pid, { recursive: true });
+      while (readdirSync("in-a").length < 4) await Bun.sleep(5);
+    }, 30_000);`;
   const fast = `import {test,expect} from "bun:test"; import {appendFileSync} from "fs";
     test("t", () => { appendFileSync(process.env.LOG, JSON.stringify({pid: process.pid, file: import.meta.path}) + "\\n"); expect(1).toBe(1); });`;
   const files: Record<string, string> = {};
```

**File**: `test/js/bun/http/serve-http2-fixture.ts` (modified, +3/-4)
```diff
@@ -231,13 +231,12 @@ async function handler(req: Request, server: Bun.Server<undefined>): Promise<Res
           },
         }),
       );
-    case "/slow-read": {
-      // Consumes the body with a pause after every chunk; ?ms= sets the pause.
-      const ms = Number(url.searchParams.get("ms") ?? "0");
+    case "/paused-read": {
+      // Reads one chunk, and the rest once GET /release-late-read arrives.
       let n = 0;
       for await (const c of req.body!) {
+        if (n === 0) await (lateRead ??= Promise.withResolvers()).promise;
         n += c.length;
-        if (ms) await Bun.sleep(ms);
       }
       return new Response(String(n));
     }
```

**File**: `test/js/bun/http/serve-http2-lifecycle.test.ts` (modified, +5/-17)
```diff
@@ -1,11 +1,9 @@
 import { drainMicrotasks } from "bun:jsc";
 import { describe, expect, test } from "bun:test";
 import { bunEnv, bunExe, tempDir, tls as tlsCert } from "harness";
-import http2 from "node:http2";
 import tls from "node:tls";
 import {
   F,
-  H2Result,
   RawH2,
   T,
   baseHeaders,
@@ -198,23 +196,13 @@ describe.concurrent("Bun.serve http2 lifecycle", () => {
   });
 
   test("a paused (slowly read) request body does not idle out the connection", async () => {
-    // usockets ticks timeouts in 4 s steps, so this needs real seconds.
+    // usockets ticks timeouts in 4 s steps, and with this timeout each tick closes whatever is not paused.
     await using fx = await startFixture({ tls: false, idleTimeout: 2 });
+    const tick = async () => (await RawH2.connect(fx.port, false)).waitForClose();
+    await tick();
     const session = await connectH2(fx.port, false);
-    const res = await new Promise<H2Result>((resolve, reject) => {
-      const r = session.request({ ":path": "/slow-read?ms=700", ":method": "POST" }, { endStream: false });
-      const chunks: Buffer[] = [];
-      let headers: http2.IncomingHttpHeaders = {};
-      r.on("response", h => (headers = h));
-      r.on("data", (c: Buffer) => chunks.push(c));
-      r.on("end", () => resolve({ status: Number(headers[":status"]), headers, body: Buffer.concat(chunks) }));
-      r.on("error", reject);
-      // 12 × 512 KB; at 700 ms per delivered chunk the stream sits paused
-      // (window closed) for well over idleTimeout in total.
-      let i = 0;
-      const next = () => (i++ < 12 ? r.write(Buffer.alloc(512 * 1024), next) : r.end());
-      next();
-    });
+    const response = request(session, { ":path": "/paused-read", ":method": "POST" }, Buffer.alloc(12 * 512 * 1024));
+    const [res] = await Promise.all([response, tick().then(() => request(session, { ":path": "/release-late-read" }))]);
     expect(res.body.toString()).toBe(String(12 * 512 * 1024));
     session.close();
   }, 40000);
```

**File**: `test/js/bun/net/socket.test.ts` (modified, +3/-3)
```diff
@@ -211,7 +211,7 @@ describe.concurrent("socket", () => {
     connect({
       data,
       hostname: "localhost",
-      port: 55555,
+      port: 1,
       socket: {
         connectError(socket, error) {
           expect(socket).toBeDefined();
@@ -261,7 +261,7 @@ describe.concurrent("socket", () => {
       for (let i = 0; i < quantity; i++) {
         promises[i] = connect({
           hostname: "localhost",
-          port: 55555,
+          port: 1,
           socket: {
             connectError(socket, error) {},
             data() {},
@@ -286,7 +286,7 @@ describe.concurrent("socket", () => {
     connect({
       data,
       hostname: "localhost",
-      port: 55555,
+      port: 1,
       socket: {
         connectError(socket, error) {
           expect(socket).toBeDefined();
```

**File**: `test/js/bun/spawn/spawn-signal.test.ts` (modified, +14/-13)
```diff
@@ -4,7 +4,6 @@ import { bunEnv, bunExe } from "harness";
 test("spawn AbortSignal works after spawning", async () => {
   const controller = new AbortController();
   const { signal } = controller;
-  const start = performance.now();
   const subprocess = Bun.spawn({
     cmd: [bunExe(), "--eval", "await Bun.sleep(100000)"],
     env: bunEnv,
@@ -16,8 +15,7 @@ test("spawn AbortSignal works after spawning", async () => {
   await Bun.sleep(1);
   controller.abort();
   expect(await subprocess.exited).not.toBe(0);
-  const end = performance.now();
-  expect(end - start).toBeLessThan(100);
+  expect(subprocess.signalCode).toBe("SIGTERM");
 });
 
 test("spawn AbortSignal throws if already aborted", async () => {
@@ -121,7 +119,6 @@ test("spawn AbortSignal args validation", async () => {
 });
 
 test("spawnSync AbortSignal works as timeout", async () => {
-  const start = performance.now();
   const subprocess = Bun.spawnSync({
     cmd: [bunExe(), "--eval", "await Bun.sleep(100000)"],
     env: bunEnv,
@@ -132,18 +129,22 @@ test("spawnSync AbortSignal works as timeout", async () => {
   });
 
   expect(subprocess.success).toBeFalse();
-  const end = performance.now();
-  expect(end - start).toBeLessThan(100);
+  expect(subprocess.signalCode).toBe("SIGTERM");
 });
 
 test("spawnSync kills the child immediately when AbortSignal.timeout() has already elapsed", () => {
-  const signal = AbortSignal.timeout(1);
-  // The timer is due but cannot fire until the next event loop iteration.
-  Bun.sleepSync(20);
-  const start = performance.now();
-  const { signalCode } = Bun.spawnSync({ cmd: [bunExe(), "--eval", "await Bun.sleep(100000)"], env: bunEnv, signal });
-  expect(signalCode).toBe("SIGTERM");
-  expect(performance.now() - start).toBeLessThan(500);
+  // A busy machine makes a process start and end late, so the fastest counts.
+  let fastest = Infinity;
+  for (let attempt = 0; attempt < 5 && fastest >= 500; attempt++) {
+    const signal = AbortSignal.timeout(1);
+    // The timer is due but cannot fire until the next event loop iteration.
+    Bun.sleepSync(20);
+    const start = performance.now();
+    const { signalCode } = Bun.spawnSync({ cmd: [bunExe(), "--eval", "await Bun.sleep(100000)"], env: bunEnv, signal });
+    fastest = Math.min(fastest, performance.now() - start);
+    expect(signalCode).toBe("SIGTERM");
+  }
+  expect(fastest).toBeLessThan(500);
 });
 
 test("spawn AbortSignal that nothing else references still kills the child after GC", async () => {
```

**File**: `test/js/bun/test/expect-deferred.test.ts` (modified, +1/-1)
```diff
@@ -1099,7 +1099,7 @@ describe.concurrent(".resolves and .rejects", () => {
           }
         }
         console.log((await Promise.all(matchers)).length);
-      });
+      }, 60_000);
     `);
     expect(stdout).toEqual(["300"]);
     expect(exitCode).toBe(0);
```

---

### Incident Patch 3: `eb788fcf` (2026-12-03)
**Commit Message**: Test spreads of views of shared memory that another thread changes (#49872)

### What does this PR do?

Adds two programs to `test/aot/parallel/copies-by-spread`. Each spreads
a view of shared memory while another thread changes that memory:

- `another-thread-grows-shared-memory-under-the-view-that-is-spread.ts`:
the list is as long as the view was when it was asked.
- `another-thread-stores-into-the-view-that-is-spread.ts`: the elements
of the list are numbers.

They test oven-sh/WebKit#1102, which the engine that `main` pins
(`0a291857`) holds. oven-sh/WebKit#1110 changes the same code; they do
not wait for it.

There is no other change. The branch carries older commits whose content
is not part of the diff, so please squash.

### How did you verify your code works?

Debug build of `main` with the pinned engine: `bun-debug
test/aot/run-parallel.ts` on both programs, all four builds of each,
three runs: all pass. With oven-sh/WebKit#1110 on top of the pinned
engine, one run: all pass. On an engine from before oven-sh/WebKit#1102
both programs crashed.

Only Linux x64 was run by hand.

---
_Generated by [Claude Code](https://claude.ai/code)_

---------

Co-authored-by: robobun <[R

**File**: `test/aot/parallel/copies-by-spread/another-thread-grows-shared-memory-under-the-view-that-is-spread.ts` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+// Another thread lengthens the memory that a view follows while the view is spread: what is copied is as long as the view was when it was asked.
+const rounds = 40;
+if (Bun.isMainThread) {
+  const flags = new Int32Array(new SharedArrayBuffer(8));
+  const buffers = Array.from({ length: rounds }, () => new SharedArrayBuffer(3200, { maxByteLength: 1 << 20 }));
+  const worker = new Worker(import.meta.url);
+  worker.postMessage({ flags, buffers });
+  const spread = (view: Int32Array) => [...view];
+  const spreadBehind = (view: Int32Array) => [1, 2, ...view];
+  const spreadNumbers = (view: Float64Array) => [0.5, ...view];
+  let wrong = 0;
+  for (let round = 0; round < rounds; round++) {
+    const integers = new Int32Array(buffers[round]!);
+    const numbers = new Float64Array(buffers[round]!);
+    Atomics.store(flags, 0, round + 1);
+    while (Atomics.load(flags, 1) <= round) {
+      const lists = [spread(integers), spreadBehind(integers), spreadNumbers(numbers)];
+      for (const list of lists) if (list.length < 400 || list.at(-1) !== 0) wrong++;
+    }
+  }
+  console.log(wrong);
+  worker.terminate();
+} else {
+  onmessage = ({ data: { flags, buffers } }: MessageEvent<{ flags: Int32Array; buffers: SharedArrayBuffer[] }>) => {
+    for (let round = 0; round < buffers.length; round++) {
+      while (Atomics.load(flags, 0) <= round);
+      for (let turn = 0; turn < 2000 + round * 37; turn++) Atomics.load(flags, 0);
+      buffers[round]!.grow(1 << 20);
+      Atomics.store(flags, 1, round + 1);
+    }
+  };
+}
```

**File**: `test/aot/parallel/copies-by-spread/another-thread-stores-into-the-view-that-is-spread.ts` (added, +27/-0)
```diff
@@ -0,0 +1,27 @@
+// Another thread stores into shared memory while a view of it is spread: the elements of the list are numbers, whatever its bits were in between.
+if (Bun.isMainThread) {
+  const shared = new SharedArrayBuffer(512);
+  const numbers = new Float64Array(shared);
+  const started = new Int32Array(shared, 0, 1);
+  const worker = new Worker(import.meta.url);
+  worker.postMessage(shared);
+  while (Atomics.load(started, 0) === 0);
+  const spread = (view: Float64Array) => [...view];
+  let others = 0;
+  for (let turn = 0; turn < 300_000; turn++) {
+    const list = spread(numbers);
+    for (let place = 0; place < list.length; place++) if (typeof list[place] !== "number" || !(place in list)) others++;
+  }
+  console.log(others);
+  worker.terminate();
+} else {
+  onmessage = ({ data }: MessageEvent<SharedArrayBuffer>) => {
+    const words = new BigUint64Array(data);
+    const started = new Int32Array(data, 0, 1);
+    for (;;) {
+      words[30] = 0xfffe000000000010n;
+      Atomics.store(started, 0, 1);
+      words[30] = 0x3ff0000000000000n;
+    }
+  };
+}
```

#### Recent Merged Pull Requests:
- **PR #49936** (closed): windows: do not recreate WSL symlinks in fs.cp (@dylan-conway)
- **PR #49923** (closed): windows: do not read WSL symlinks as Windows symlinks (@dylan-conway)
- **PR #49922** (2026-12-03): windows: deliver a queued console key in the first turn in raw mode (@dylan-conway)
- **PR #49921** (2026-12-03): windows: read all queued console input in one turn in raw mode (@dylan-conway)
- **PR #49920** (2026-12-03): pm diff: show a carriage return unless it is known to change nothing (@alii)
- **PR #49919** (closed): fs.Utf8Stream: do not lose writes (@dylan-conway)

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

## X. test: fix races in worker, terminal, retry, WebSocket and database tests

**RULE**:
When implementing operations in `test/cli/test/retry-flag.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `70bfc9b9`: test: fix races in worker, terminal, retry, WebSocket and database tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `test/cli/test/retry-flag.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// The time limit that ends the first attempt is the one of the last attempt too, which a busy machine can run past.
async function runWithTimeLimit(cwd: string, args: string[]) {
  for (let limit = 250; ; limit *= 4) {
    await using proc = Bun.spawn({
      cmd: [bunExe(), "test", ...args],
      env: { ...bunEnv, LIMIT: String(limit) },
      cwd,
      stdout: "pipe",
      stderr: "pipe",
    });
    const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
    if (!stderr.includes("timed out") || limit === 4000) return { stdout, stderr, exitCode };
  }
}

      const timeout = Number(process.env.LIMIT);
      }, { retry: 1, timeout });
      }, { retry: 1, timeout });
      }, { retry: 1, timeout });
  const { stdout, stderr, exitCode } = await runWithTimeLimit(String(dir), ["stale.test.ts"]);
      const timeout = Number(process.env.LIMIT);
      let calls = 0;
      }, timeout);
        if (++calls === 1) await late.test.promise;
      }, { retry: 2, timeout });
  const { stdout, stderr, exitCode } = await runWithTimeLimit(String(dir), [
    "late.test.ts",
    "--reporter=junit",
    "--reporter-outfile=junit.xml",
  ]);
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
      }, { retry: 1, timeout: 500 });
      }, { retry: 1, timeout: 500 });
      }, { retry: 1, timeout: 500 });
  await using proc = Bun.spawn({
    cmd: [bunExe(), "test", "stale.test.ts"],
    env: bunEnv,
    cwd: String(dir),
    stdout: "pipe",
    stderr: "pipe",
  });

  const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
      }, 250);
        if (attempt === 2) await late.test.promise;
      }, { retry: 2, timeout: 250 });
  await using proc = Bun.spawn({
    cmd: [bunExe(), "test", "late.test.ts", "--reporter=junit", "--reporter-outfile=junit.xml"],
    env: bunEnv,
    cwd: String(dir),
    stdout: "pipe",
    stderr: "pipe",
  });
  const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `70bfc9b9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
