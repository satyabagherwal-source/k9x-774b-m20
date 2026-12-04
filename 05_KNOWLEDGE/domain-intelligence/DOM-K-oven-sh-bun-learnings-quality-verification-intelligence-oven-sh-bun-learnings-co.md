# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: oven-sh-bun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh-bun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T19:41:24.006Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oven-sh-bun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh-bun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T19:41:24.006Z`  
> **Learning ID**: `LEARN-EVO-oven-sh-bun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oven-sh-bun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oven-sh-bun-learnings.md`  
> **Source**: github ([https://github.com/oven-sh/bun](https://github.com/oven-sh/bun))  
> **Source Version**: `05c7ade8`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T19:41:05.078Z  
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
> **Harvest Timestamp**: 2026-12-04T19:41:05.072Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oven-sh/bun`
- **Description**: Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 97230 stars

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
- **Issue #50030** (2026-12-04): **Bun.build: onResolve plugin hook makes resolved modules ignore tsconfig jsxImportSource**
  *Symptoms*: ### What version of Bun is running?  1.4.5  ### What platform is your computer?  Darwin arm64 (macOS)  ### What steps can reproduce the bug?  If a `Bun.build` plugin registers an `onResolve` hook, Bun ignores `jsxImportSource` from `tsconfig.json` for every module that hook resolves, even when the hook returns `undefined`. Entry points still use the tsconfig setting, because they aren't resolved through the hook.  `tsconfig.json` ```json { "compilerOptions": { "jsx": "react-jsx", "jsxImportSource": "my-jsx" } } ```  `src/entry.js` ```js import Comp from "./Comp.jsx"; export default Comp; ```  `src/Comp.jsx` ```jsx export default () => <div />; ```  `build.js` ```js const noopResolve = {   name: "noop-resolve",   setup(build) {     build.onResolve({ filter: /.*/ }, () => undefined);   }, }; for (const plugins of [[], [noopResolve]]) {   const result = await Bun.build({ entrypoints: ["./src/entry.js"], packages: "external", plugins });   const runtime = (await result.outputs[0].text()).match(/from "([^"]*jsx[^"]*)"/)?.[1];   console.log(plugins.length ? "with onResolve plugin:" : "without plugin:      ", runtime); } ```  Run `bun build.js`.  ### What is the expected behavior?  ``` without plugin:        my-jsx/jsx-dev-runtime with onResolve plugin: my-jsx/jsx-dev-runtime ```  ### What do you see instead?  ``` without plugin:        my-jsx/jsx-dev-runtime with onResolve plugin: react/jsx-dev-runtime ```  ### Additional information  - An `onLoad({ filter: /.*/ })` hook that retur

- **Issue #50018** (2026-12-04): **bun install: body stall after headers is reported as IntegrityCheckFailed and not retried**
  *Symptoms*: ### What version of Bun is running?  1.4.0 (34cbb9a40)  ### What platform is your computer?  Linux x86_64 (also seen on GitHub-hosted ubuntu-24.04 runners)  ### What steps can reproduce the bug?  A tarball response whose headers arrive and whose body then stalls is reported as `IntegrityCheckFailed` once the HTTP idle timeout fires, and it is not retried.  Local registry that sends headers plus the first 1000 bytes of a valid tarball, then stalls (save as `stall.py`, pass any real `.tgz` and an empty work dir):  ```python import http.server, threading, json, pathlib, subprocess, os, hashlib, base64, time, sys data = pathlib.Path(sys.argv[1]).read_bytes(); work = pathlib.Path(sys.argv[2]) class H(http.server.BaseHTTPRequestHandler):     def do_GET(self):         port = self.server.server_port         if self.path == '/pkg':             body = json.dumps({'name':'pkg','dist-tags':{'latest':'1.0.0'},'versions':{'1.0.0':{'name':'pkg','version':'1.0.0','dist':{'tarball':f'http://127.0.0.1:{port}/pkg.tgz','integrity':'sha512-'+base64.b64encode(hashlib.sha512(data).digest()).decode()}}}}).encode()             self.send_response(200); self.send_header('Content-Length', str(len(body))); self.end_headers(); self.wfile.write(body); return         self.server.hits += 1         self.send_response(200); self.send_header('Content-Length', str(len(data))); self.end_headers()         self.wfile.write(data[:1000]); self.wfile.flush(); time.sleep(30)     def log_message(self, *a): pass s = http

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

### Incident Patch 1: `370dc8a5` (2026-12-04)
**Commit Message**: Remove the nested event loop from plugins, preloads and inspector (#49973)

### What does this PR do?

Four places ran the event loop while a callback or task was still in
progress. Three now continue from a promise, and one blocks. Macros are
the only ones left.

Tests that used these calls to run the event loop inside a callback are
deleted. The guards they covered stay until macros stop needing them.

### Behavior changes

**`Bun.build()`** with an async `setup()` or `onStart()`. No change if
you `await` it.

```js
const promise = Bun.build(config); // setup fails: threw here, now promise rejects
config.outdir = "./other";         // was ignored, now used
```

**`Bun.serve({ app })`** with an async `setup()`. Requests wait for it.

```js
Bun.serve({ app }); // setup fails: threw here, now prints the error and answers "Plugin Error"
```

**`inspector.waitForDebugger()`** and `inspector.open(port, host, true)`

```js
setInterval(work, 100);
inspector.waitForDebugger(); // work() kept running, now nothing runs until a client resumes, like Node
```

**Preloads** are now `import(first).then(second).then(main)`. Top-level
`await` and the `--hot` retry work as before.

The difference i

**File**: `src/js/builtins/BundlerPlugin.ts` (modified, +7/-1)
```diff
@@ -94,6 +94,7 @@ export function loadAndResolvePluginsForServe(
         onstart_promises_array,
         i === plugins.length - 1,
         false,
+        runSetupFn,
       ] satisfies Parameters<typeof runSetupFunction>);
     }
     if (onstart_promises_array !== undefined) {
@@ -151,15 +152,20 @@ export function runOnEndCallbacks(
  *
  * Any `onStart()` callbacks are invoked here and their promises appended to the `promises` array parameter.
  * The `promises` parameter remains undefined if no `onStart()` callbacks are defined.
+ * It is a promise if the plugin before has not finished: then `setup` runs once it has.
  */
 export function runSetupFunction(
   this: $Node.BundlerPlugin,
   setup: $Node.BundlerPlugin.Setup,
   config: $Node.BundlerPlugin.Config,
-  promises: Promise<unknown>[] | undefined,
+  promises: Promise<Promise<unknown>[] | undefined> | Promise<unknown>[] | undefined,
   is_last: boolean,
   isBake: boolean,
+  runSetupFn: AnyFunction,
 ): Promise<Promise<unknown>[] | undefined> | Promise<unknown>[] | undefined {
+  if ($isPromise<Promise<unknown>[] | undefined>(promises)) {
+    return promises.$then(promises => runSetupFn.$call(this, setup, config, promises, is_last, isBake, runSetupFn));
+  }
   type OnLoadCallback = $Node.BundlerPlugin.OnLoadCallback;
   type OnResolveCallback = $Node.BundlerPlugin.OnResolveCallback;
   this.promises = promises;
```

**File**: `src/js/node/inspector.ts` (modified, +2/-2)
```diff
@@ -66,10 +66,10 @@ function open(port?: number, host?: string, wait?: boolean) {
   };
 
   // Created here, so that importing this module is not starting the debugger.
-  const openNodeInspector = $newCppFunction("BunDebugger.cpp", "jsFunction_openNodeInspector", 2);
+  const openNodeInspector = $newCppFunction("BunDebugger.cpp", "jsFunction_openNodeInspector", 1);
   let resolvedUrl: string | null | undefined | EvalError;
   try {
-    resolvedUrl = openNodeInspector(requestedUrl, !!wait);
+    resolvedUrl = openNodeInspector(requestedUrl);
   } catch (e) {
     // Node prints one diagnostic line and returns instead of throwing when the
     // socket cannot be bound, so a caller can retry with a different port.
```

**File**: `src/jsc/Debugger.rs` (modified, +3/-46)
```diff
@@ -449,7 +449,7 @@ impl Debugger {
 /// `BUN_INSPECT`, or a previous `inspector.open()`), when called off the main
 /// thread, or when the debugger thread could not be started.
 // HOST_EXPORT(Debugger__startNodeInspectorServer, c)
-pub fn start_node_inspector_server(url: &mut BunString, wait_for_connection: bool) -> bool {
+pub fn start_node_inspector_server(url: &mut BunString) -> bool {
     let this: &VirtualMachine = VirtualMachine::get();
     if !this.is_main_thread.get() {
         return false;
@@ -463,11 +463,6 @@ pub fn start_node_inspector_server(url: &mut BunString, wait_for_connection: boo
     let url_bytes: &'static [u8] = Box::leak(url.to_owned_slice().into_boxed_slice());
     let dbg: &'static Debugger = Box::leak(Box::new(Debugger {
         path_or_port: Some(url_bytes),
-        wait_for_connection: Cell::new(if wait_for_connection {
-            Wait::Forever
-        } else {
-            Wait::Off
-        }),
         protocol: Protocol::NodeInspector,
         ..Default::default()
     }));
@@ -493,51 +488,13 @@ pub fn start_node_inspector_server(url: &mut BunString, wait_for_connection: boo
     }
 
     // Install Bun's controller before any yield can let a client
-    // connectFrontend() to JSC's default one; the waiting path's later call
-    // from wait_for_debugger_if_necessary is then a bunControllerInstalled
-    // no-op that only handles the block.
+    // connectFrontend() to JSC's default one.
     Bun__ensureDebugger(dbg.script_execution_context_id.get(), false);
+    bun_analytics::features::debugger.fetch_add(1, Ordering::Relaxed);
 
     true
 }
 
-/// `inspector.open(port, host, true)` / `inspector.waitForDebugger()` — block,
-/// ticking the event loop, until a frontend connects to the inspector.
-// HOST_EXPORT(Debugger__waitForNodeInspectorConnection, c)
-pub fn wait_for_node_inspector_connection() {
-    // Node blocks on every waitForDebugger() call for a fresh
-    // Runtime.runIfWaitingForDebugger, even if a frontend already resolved a
-    // previous wait — see test-inspector-wait-for-connection.js.
-    let this = VirtualMachine::get();
-    {
-        let Some(dbg) = this.debugger.get() else {
-            return;
-        };
-        if dbg.wait_for_connection.get() == Wait::Off {
-            // Mirror `create()`: the ref pairs with the unref in `did_connect`.
-            dbg.wait_for_connection.set(Wait::Forever);
-            dbg.poll_ref.ref_(js_vm_ctx());
-        }
-        dbg.must_block_until_connected.set(true);
-    }
-    Debugger::wait_for_debugger_if_necessary(this);
-}
-
-/// The debugger thread reported that `Bun.serve` failed (e.g. EADDRINUSE) —
-/// undo `create()`'s `poll_ref.ref_()` so the process can exit. Without this
-/// the ref leaks and the event loop never drains.
-// HOST_EXPORT(Debugger__abandonNodeInspectorWait, c)
-pub fn abandon_node_inspector_wait() {
-    let Some(dbg) = VirtualMachine::get().debugger.get() else {
-        return;
-    };
-    if dbg.wait_for_connection.get() != Wait::Off {
-        dbg.wait_for_connection.set(Wait::Off);
-        dbg.must_block_until_connected.set(false);
-        dbg.poll_ref.unref(js_vm_ctx());
-    }
-}
-
 // HOST_EXPORT(Debugger__didConnect, c)
 pub fn did_connect() {
     let this = VirtualMachine::get();
```

**File**: `src/jsc/JSArrayIterator.rs` (modified, +11/-0)
```diff
@@ -38,6 +38,17 @@ impl<'a> JSArrayIterator<'a> {
         })
     }
 
+    /// Goes on from the `i` and `len` of an earlier iterator of `array`.
+    pub fn resume(array: JSValue, global: &'a JSGlobalObject, i: u32, len: u32) -> Self {
+        JSArrayIterator {
+            i,
+            len,
+            array,
+            global,
+            fast: None,
+        }
+    }
+
     pub fn next(&mut self) -> JsResult<Option<JSValue>> {
         if !(self.i < self.len) {
             return Ok(None);
```

**File**: `src/jsc/JSGlobalObject.rs` (modified, +1/-1)
```diff
@@ -587,7 +587,7 @@ impl JSGlobalObject {
     /// where `<actual>` is the JS `typeof` (or `"array"` for arrays).
     #[cold]
     #[inline(never)]
-    pub(crate) fn throw_invalid_property_type(
+    pub fn throw_invalid_property_type(
         &self,
         name: impl AsRef<[u8]>,
         expected_type: &str,
```

**File**: `src/jsc/JSPromise.rs` (modified, +5/-0)
```diff
@@ -218,6 +218,11 @@ impl JSPromise {
         crate::cpp::JSC__JSPromise__setHandled(self)
     }
 
+    /// Settles like `from`, without looking up its `then`.
+    pub fn pipe_from(&self, global: &JSGlobalObject, from: &JSPromise) {
+        crate::cpp::JSC__JSPromise__pipeFrom(self, global, from)
+    }
+
     /// Create a new resolved promise resolving to a given value.
     ///
     /// Note: If you want the result as a `JSValue`, use `resolved_promise_value` instead.
```

**File**: `src/jsc/VirtualMachine.rs` (modified, +119/-95)
```diff
@@ -789,7 +789,7 @@ impl ExitHandler {
 
     #[unsafe(no_mangle)]
     pub(crate) extern "C" fn Bun__VM__noteEntryEvaluationStarted(vm: &VirtualMachine) {
-        vm.entry_evaluation_started.set(true);
+        vm.entry_evaluation_started.set(!vm.is_in_preload.get());
     }
 
     /// Only a worker's start waits on this (`wait_for_worker_entry_evaluation`);
@@ -2557,17 +2557,29 @@ pub enum CancelHotRunTimers {
     All,
 }
 
+/// What to load once the preloads have loaded.
+#[derive(Clone, Copy)]
+pub enum AfterPreloads {
+    Main,
+    TestFile,
+    Nothing,
+}
+
+impl AfterPreloads {
+    /// In the order of the discriminants.
+    pub const ALL: [Self; 3] = [Self::Main, Self::TestFile, Self::Nothing];
+}
+
 pub struct RuntimeHooks {
     /// `bun.api.Timer.All.init()` + `Body.Value.HiveAllocator.init()` +
     /// `configureDebugger()` — everything `init()` does that names a
     /// `bun_runtime` type. Called once, before the global object exists.
     pub init_runtime_state: fn(vm: &VirtualMachine, opts: &InitOptions) -> RuntimeState,
     /// Frees what `init_runtime_state` returned and clears the high tier's thread-local.
     pub deinit_runtime_state: unsafe fn(state: RuntimeState),
-    /// `loadPreloads()` — runs `--preload` scripts. Returns the first rejected
-    /// preload promise if any. Errors propagate
-    /// (resolver failures / `ModuleNotFound`).
-    pub load_preloads: fn(vm: &VirtualMachine) -> crate::CrateResult<Option<&JSInternalPromise>>,
+    /// Starts the `--preload` scripts. The promise covers them and `then`.
+    pub load_preloads:
+        fn(vm: &VirtualMachine, then: AfterPreloads) -> crate::CrateResult<&JSInternalPromise>,
     /// `ensureDebugger(block_until_connected)` — no-op when no debugger.
     pub ensure_debugger: fn(vm: &VirtualMachine, block_until_connected: bool),
     /// `eventLoop().autoTick()` — needs `Timer::All` for the timeout calc.
@@ -3252,74 +3264,84 @@ impl VirtualMachine {
                 .map_err(|_| crate::CrateError::ServerEntryPointGenerate)?;
         }
 
-        if !self.transpiler.get().options.disable_transpilation {
-            if !self.preload.get().is_empty() {
-                if let Some(hooks) = hooks {
-                    if let Some(p) = (hooks.load_preloads)(self)? {
-                        self.set_pending_internal_promise(Some(p));
-                        return Ok(p);
-                    }
-                }
+        if !self.transpiler.get().options.disable_transpilation && !self.preload.get().is_empty() {
+            if let Some(hooks) = hooks {
+                return (hooks.load_preloads)(self, AfterPreloads::Main);
+            }
+        }
+        self.load_main()
+    }
 
-                // Check if Module.runMain was patched.
-                if self.has_patched_run_main.get()
-                    && matches!(
-                        self.main_entry_point.get(),
-                        MainEntryPoint::File
-                            | MainEntryPoint::Compiled
-                            | MainEntryPoint::OutsideExecutable
-                    )
-                {
-                    bun_core::hint::cold();
-                    self.set_pending_internal_promise(None);
-                    let global_ref = self.global();
-                    let run_main_path = match (self.main_entry_point.get(), self.main()) {
-                        (MainEntryPoint::File, _) | (_, None) => MAIN_FILE_NAME,
-                        (_, Some(main)) => main,
-                    };
-                    let argv1 = bun_string_jsc::create_utf8_for_js(global_ref, run_main_path)?;
-                    let promise: &JSInternalPromise =
-                        match jsc::from_js_host_call_generic(global_ref, || {
-                            NodeModuleModule__callOverriddenRunMain(global_ref, argv1)
-                        }) {
-                            Ok(ret) => {
-                                // If the override stored a promise itself, use that; otherwise
-                                // wrap its return value.
-                                if let Some(stored) = self.pending_internal_promise() {
-                                    return Ok(stored);
-                                }
-                                // `Promise.resolve(ret)` reads `ret.constructor` / `ret.then`,
-                                // which may throw.
-                                jsc::call_check_slow(global_ref, || {
-                                    JSC__JSInternalPromise__resolvedPromise(global_ref, ret)
-                                })?
-                                .ok_or(crate::CrateError::JSError)?
-                            }
-                            Err(err) => {
-                                let rejected =
-                                    crate::JSPromise::rejected_promise_with_caught_exception(
-                                        global_ref, err,
-                                    )?;
-  
```

**File**: `src/jsc/bindings/BunDebugger.cpp` (modified, +70/-32)
```diff
@@ -122,7 +122,10 @@ class BunInspectorConnection : public ThreadSafeRefCounted<BunInspectorConnectio
 
     void doConnect(WebCore::ScriptExecutionContext& context)
     {
-        this->status = ConnectionStatus::Connected;
+        // The debugger thread may have asked to disconnect since the caller looked.
+        auto pending = ConnectionStatus::Pending;
+        if (!this->status.compare_exchange_strong(pending, ConnectionStatus::Connected))
+            return;
         auto* globalObject = context.jsGlobalObject();
         this->keepAlive.setActive(this->shouldRefEventLoop);
         globalObject->setInspectable(true);
@@ -198,27 +201,30 @@ class BunInspectorConnection : public ThreadSafeRefCounted<BunInspectorConnectio
         }
 
         ScriptExecutionContext::ensureOnContextThread(scriptExecutionContextIdentifier, [connection = Ref { *this }](ScriptExecutionContext& context) {
-            if (connection->status == ConnectionStatus::Disconnected)
-                return;
+            connection->doDisconnect();
+        });
+    }
 
-            connection->status = ConnectionStatus::Disconnected;
+    void doDisconnect()
+    {
+        if (this->status == ConnectionStatus::Disconnected)
+            return;
 
-            // Do not call .disconnect() if we never actually connected.
-            if (connection->hasEverConnected) {
-                connection->inspector().disconnect(connection.get());
-            }
+        this->status = ConnectionStatus::Disconnected;
 
-            connection->keepAlive.setActive(false);
+        // Do not call .disconnect() if we never actually connected.
+        if (this->hasEverConnected) {
+            this->inspector().disconnect(*this);
+        }
 
-            {
-                Locker<Lock> locker(inspectorConnectionsLock);
-                if (inspectorConnections) {
-                    auto it = inspectorConnections->find(connection->scriptExecutionContextIdentifier);
-                    if (it != inspectorConnections->end())
-                        it->value.removeFirstMatching([&](auto& c) { return c.get() == connection.ptr(); });
-                }
-            }
-        });
+        this->keepAlive.setActive(false);
+
+        Locker<Lock> locker(inspectorConnectionsLock);
+        if (inspectorConnections) {
+            auto it = inspectorConnections->find(scriptExecutionContextIdentifier);
+            if (it != inspectorConnections->end())
+                it->value.removeFirstMatching([&](auto& c) { return c.get() == this; });
+        }
     }
 
     JSC::JSGlobalObjectDebuggable& inspector()
@@ -292,6 +298,39 @@ class BunInspectorConnection : public ThreadSafeRefCounted<BunInspectorConnectio
         }
     }
 
+    // Blocks until a client says to run. As in Node, only inspector messages are handled meanwhile.
+    static void waitForDebugger(Zig::GlobalObject* global)
+    {
+        auto& context = *global->scriptExecutionContext();
+        auto currentConnections = [&] {
+            Locker<Lock> locker(inspectorConnectionsLock);
+            return inspectorConnections->get(context.identifier());
+        };
+
+        // A client can evaluate waitForDebugger() during this.
+        if (std::exchange(waitingForConnection, true))
+            return;
+
+        while (true) {
+            auto connections = currentConnections();
+            for (auto& connection : connections) {
+                // Read first: a client can send its last messages and close.
+                bool isDisconnecting = connection->status == ConnectionStatus::Disconnecting;
+                connection->receiveMessagesOnInspectorThread(context, global, true);
+                if (isDisconnecting)
+                    connection->doDisconnect();
+            }
+
+            if (!waitingForConnection)
+                return;
+
+            auto& wait = pausedWait();
+            Locker<Lock> waitLocker(wait.lock);
+            if (connections == currentConnections() && !anyConnectionHasPendingWork(connections, 0))
+                wait.condition.wait(wait.lock);
+        }
+    }
+
     static bool anyConnectionHasPendingWork(const Vector<RefPtr<BunInspectorConnection>, 8>& connections, size_t previousClosedCount)
     {
         size_t closedCount = 0;
@@ -597,7 +636,7 @@ extern "C" void Bun__ensureDebugger(ScriptExecutionContextIdentifier scriptId, b
     // wait-for-debugger). Once installed, never recreate: destroying a
     // controller that ever had a frontend attached — even a since-disconnected
     // one — trips the CheckedPtr ordering bug (see the exit-path comment
-    // below). node:inspector re-enters this from waitForDebugger() at runtime.
+    // below).
     if (!bunControllerInstalled) {
         bunControllerInstalled = true;
         globalObject->m_inspectorController = makeUnique<Inspector::JSGlobalObjectInspectorController>(*globalObject, Bun::BunInjectedScriptHost::create());
@@ -735,9 +774,7 @@ JSC_DEFINE_HOST_FUNCTION(j
```

---

### Incident Patch 2: `af788ac0` (2026-12-03)
**Commit Message**: test: fix races in bake, watch, heap snapshot, stream and timing tests (#49933)

### What does this PR do?

Fixes races in tests. No runtime change.

| test | race | before → after |
|---|---|---|
| `snapshots-between-collections…` | counted on a collection to free
every scope that was let go, see below | debug 24/24 → 0 |
| `bake.test.ts` | `Bun.write()` writes and then truncates, and a
restart read half of each | macOS 11/600 → 0/600 |
| `bake.test.ts` | saved while the server was busy with its start |
debug 16/16 → 0/16 |
| `watch.test.ts` | both of the above | 13/30 → 0/30, truncate delayed |
| three `test-fastutf8stream-*` | a write on the thread pool against
close, read and `flushSync()` | fail → pass, write delayed |
| `websocket-server` | took 8 MB to be more than the kernel accepts | |
| `serve-http2-lifecycle` | late frames had 300 ms | |
| `shell/leak`, `glob/leak` | descriptors that the pool was still
closing, the quarantine of ASAN | |
| `format`, `lint/rules` | one time near the tick of the clock, now
several with the same bound | |
| `decorators` | compared two different programs, now the whole with its
parts | quadratic splice: 2.9 against a bound of 2 on debug |

T

**File**: `test/aot/parallel/heap-snapshots-walked-from-the-loader-and-from-functions/snapshots-between-collections-leave-no-scope-behind.mjs` (modified, +2/-1)
```diff
@@ -38,7 +38,8 @@ for (const count of [2000, 10, 5000, 0, 300]) {
   const before = scopesInHeap();
   const found = functionsWithScope();
   collect();
-  console.log(count, "functions held:", found, "lead to a scope with the variable; scopes left behind the snapshot:", scopesInHeap() - before);
+  // Fewer than before is none left: no collection promises to free every scope that the loop above let go, so the first count can include one.
+  console.log(count, "functions held:", found, "lead to a scope with the variable; scopes left behind the snapshot:", Math.max(0, scopesInHeap() - before));
 }
 console.log(typeof Bun.generateHeapSnapshot("v8"), typeof Bun.generateHeapSnapshot(), sum);
 collect();
```

**File**: `test/bundler/transpiler/decorators.test.ts` (modified, +14/-16)
```diff
@@ -1,6 +1,6 @@
 // @ts-nocheck
 import { describe, expect, test } from "bun:test";
-import { bunEnv, bunExe, isASAN, isWindows, normalizeBunSnapshot } from "harness";
+import { bunEnv, bunExe, isASAN, isDebug, normalizeBunSnapshot } from "harness";
 import { join } from "node:path";
 import DecoratedClass from "./decorator-export-default-class-fixture";
 import DecoratedAnonClass from "./decorator-export-default-class-fixture-anon";
@@ -1099,15 +1099,14 @@ test("removes decorated declare and abstract fields from a class expression", as
 });
 
 test("lowering many decorated instance fields into a large constructor body stays linear", async () => {
-  // Hold N fixed; compare M=100 vs M=50000. If the splice-after-super() were O(M*N)
-  // instead of O(M+N), tLarge/tSmall would be ~5x (debug) / ~90x (release) here, not ~2x.
+  // M fields and N statements together cost what each costs alone, 1x to 1.3x the sum. If the splice-after-super()
+  // were O(M*N) instead of O(M+N), it would be ~3x (debug) / over 100x (release).
   await using proc = Bun.spawn({
     cmd: [
       bunExe(),
       "-e",
       `
-        const N = 500000;
-        function gen(M) {
+        function gen(M, N) {
           let src = "function d(t,k){}\\nclass Base {}\\nclass Foo extends Base {\\n";
           for (let i = 0; i < M; i++) src += "@d f" + i + " = " + i + ";\\n";
           src += "constructor() {\\nsuper();\\n";
@@ -1127,14 +1126,14 @@ test("lowering many decorated instance fields into a large constructor body stay
             throw new Error("instance-field initializers missing from lowered constructor at M=" + M);
           return (user + system) / 1000;
         }
-        // The least of several runs, in turns and in time of the processor: what else the machine does can only add.
-        const [small, large] = [gen(100), gen(50000)];
-        let [tSmall, tLarge] = [Infinity, Infinity];
-        for (let i = 0; i < 7; i++) {
-          tSmall = Math.min(tSmall, time(100, small));
-          tLarge = Math.min(tLarge, time(50000, large));
+        // In time of the processor, and added up: Windows counts it in ticks of 15.6 ms.
+        const [fields, statements, both] = [gen(50000, 100), gen(100, 500000), gen(50000, 500000)];
+        let [apart, together] = [0, 0];
+        for (let i = 0; i < ${isDebug ? 1 : 7}; i++) {
+          apart += time(50000, fields) + time(100, statements);
+          together += time(50000, both);
         }
-        console.log(JSON.stringify({ tSmall, tLarge, ratio: tLarge / tSmall }));
+        console.log(JSON.stringify({ apart, together }));
       `,
     ],
     env: bunEnv,
@@ -1145,12 +1144,11 @@ test("lowering many decorated instance fields into a large constructor body stay
   });
   const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
   expect({ stdout, stderr, exitCode }).toMatchObject({
-    stdout: expect.stringMatching(/^\{"tSmall":[\d.]+,"tLarge":[\d.]+,"ratio":[\d.]+\}\n$/),
+    stdout: expect.stringMatching(/^\{"apart":[\d.]+,"together":[\d.]+\}\n$/),
     exitCode: 0,
   });
-  const { tSmall, tLarge } = JSON.parse(stdout);
-  // Windows counts the time of the processor in ticks, so the least of several runs is up to one short.
-  expect(tLarge).toBeLessThan((tSmall + (isWindows ? 15.625 : 0)) * 3);
+  const { apart, together } = JSON.parse(stdout);
+  expect(together / apart).toBeLessThan(2);
 }, 90_000);
 
 test.skipIf(!isASAN)("the metadata of a dotted type does not leak", async () => {
```

**File**: `test/cli/bake/bake.test.ts` (modified, +36/-27)
```diff
@@ -1,7 +1,7 @@
 import type { Subprocess } from "bun";
 import { expect, test } from "bun:test";
 import { bunEnv, bunExe, isWindows, tempDir } from "harness";
-import { rmSync, symlinkSync } from "node:fs";
+import { rmSync, statSync, symlinkSync, writeFileSync } from "node:fs";
 import { join } from "node:path";
 
 const env = { ...bunEnv, BUN_FEATURE_FLAG_EXPERIMENTAL_BAKE: "1", NO_COLOR: "1" };
@@ -28,6 +28,13 @@ async function get(url: string, path: string) {
   return `${res.status} ${await res.text()}`;
 }
 
+/** One write. `Bun.write()` writes and then truncates, and a process that starts again between the two reads half of each. */
+async function save(path: string, contents: string) {
+  const size = statSync(path, { throwIfNoEntry: false })?.size;
+  if (size === undefined) await Bun.write(path, contents);
+  else writeFileSync(path, contents.padEnd(size), { flag: "r+" });
+}
+
 function spawnBake(dir: string, args: string[]) {
   return Bun.spawn({
     cmd: [bunExe(), ...args],
@@ -353,7 +360,7 @@ test.concurrent.each([
       ["app/server.ts", `export default { fetch: () => new Response("fixed") };`],
     ];
     if ("bake.config.ts" in files) fixes.reverse();
-    for (const [file, contents] of fixes) await Bun.write(join(String(dir), file), contents);
+    for (const [file, contents] of fixes) await save(join(String(dir), file), contents);
     await output.waitFor(/url: /);
   } else {
     expect(await proc.exited).toBe(1);
@@ -444,7 +451,7 @@ test.concurrent.each([
   await output.waitFor(/TS2322/);
   expect(output.text).not.toContain("url: ");
 
-  await Bun.write(
+  await save(
     join(String(dir), "app/server.ts"),
     `declare const Response: any;\nconst count: number = 1;\nexport default { fetch: () => new Response(String(count)) };\n`,
   );
@@ -522,7 +529,7 @@ test.concurrent("bun bake serves the new app/server.ts after a change, on the sa
   const [, url] = await output.waitFor(/url: (http:\/\/\S+)/);
   expect(await get(url, "/")).toBe("200 v1");
 
-  await Bun.write(join(String(dir), "app/server.ts"), `export default { fetch: () => new Response("v2") };`);
+  await save(join(String(dir), "app/server.ts"), `export default { fetch: () => new Response("v2") };`);
   // The reload prints the URL again.
   const [, next] = await output.waitFor(/url: http:\/\/\S+[\s\S]*url: (http:\/\/\S+)/);
 
@@ -549,7 +556,7 @@ test.concurrent("bun bake keeps one server across reloads when it started on a l
   const [, url] = await output.waitFor(/url: (http:\/\/\S+)/);
   expect(new URL(url).port).not.toBe(String(blocker.port));
 
-  await Bun.write(join(String(dir), "app/server.ts"), `export default { fetch: () => new Response("v2") };`);
+  await save(join(String(dir), "app/server.ts"), `export default { fetch: () => new Response("v2") };`);
   const [, next] = await output.waitFor(/url: http:\/\/\S+[\s\S]*url: (http:\/\/\S+)/);
 
   // The reload updated the server it started, instead of starting another one.
@@ -620,7 +627,7 @@ test.concurrent("bun bake accepts a frozen export of app/server.ts", async () =>
 test.concurrent.skipIf(isWindows)("bun bake keeps a unix socket from the export of app/server.ts", async () => {
   using dir = tempDir("bake-command-unix", {});
   const socket = join(String(dir), "s.sock");
-  await Bun.write(
+  await save(
     join(String(dir), "app/server.ts"),
     // `host` does not stop the socket: `bun bake` sets no address for it.
     `export default { unix: ${JSON.stringify(socket)}, host: "localhost", fetch: () => new Response("via unix") };`,
@@ -753,7 +760,7 @@ test.concurrent("bun bake starts again when bake.config.ts changes, and only the
   const [, , firstId] = (await get(url, "/missing")).split(" ");
 
   // A change to another file reloads in place, although it evaluates bake.config.ts again.
-  await Bun.write(join(String(dir), "app/server.ts"), server("v2"));
+  await save(join(String(dir), "app/server.ts"), server("v2"));
   let body = await get(url, "/missing");
   while (!body.includes("v2")) body = await get(url, "/missing");
   expect(body).toBe(`200 v2 ${firstId}`);
@@ -762,7 +769,7 @@ test.concurrent("bun bake starts again when bake.config.ts changes, and only the
   // place can print a URL after the write too, so the new process is the URL that answers with
   // another id. The URL of the old process may not answer at all.
   const before = output.text.length;
-  await Bun.write(join(String(dir), "bake.config.ts"), config("second"));
+  await save(join(String(dir), "bake.config.ts"), config("second"));
   let next: string;
   let nextBody: string;
   for (let count = 1; ; count++) {
@@ -788,7 +795,7 @@ test.concurrent("bun bake runs the SIGTERM handlers before it starts again for b
   const output = collectOutput(proc);
   await output.waitFor(/url: /);
 
-  await Bun.write(join(String(dir), "bake.config.ts"), `export default { plugins: [] }; // changed`);
+  await save(join(String(dir), "bake.config.ts"), `export default { plugins: 
```

**File**: `test/cli/format/format.test.ts` (modified, +12/-6)
```diff
@@ -11454,11 +11454,17 @@ describe.concurrent("files that are formatted, or nearly", () => {
         .replace(/function \w+/g, "x = function ")
         .replace(/^}$/gm, "};"),
     };
-    // The first run of an executable takes longer.
-    await format({ "a.js": formatted }, ["-l"]);
-    const start = await format({ "a.js": formatted }, ["-l"]);
-    const [settled, all] = [await format(files, ["-l"]), await format(files, ["-l"], { env: formatsAll })];
-    expect([settled.stdout, all.stdout]).toEqual(["", ""]);
-    expect(all.cpu - start.cpu).toBeGreaterThan(1.5 * (settled.cpu - start.cpu));
+    // What else the machine does only adds to a run, so the least counts.
+    let [start, settled, all] = [Infinity, Infinity, Infinity];
+    for (let i = 0; i < 3; i++) {
+      const runs = [
+        await format({ "a.js": formatted }, ["-l"]),
+        await format(files, ["-l"]),
+        await format(files, ["-l"], { env: formatsAll }),
+      ];
+      expect(runs.map(it => it.stdout)).toEqual(["", "", ""]);
+      [start, settled, all] = [start, settled, all].map((least, i) => Math.min(least, runs[i].cpu));
+    }
+    expect(all - start).toBeGreaterThan(1.5 * (settled - start));
   });
 });
```

**File**: `test/cli/install/bun-install.test.ts` (modified, +1/-1)
```diff
@@ -16608,7 +16608,7 @@ it.skipIf(isWindows)("the progress line of a running script keeps its name while
     for await (const chunk of proc.stderr.pipeThrough(new TextDecoderStream())) {
       stderr += chunk;
       // The line is only drawn while the script runs.
-      if (hasLockfile && stderr.includes("... ")) lineDrawn.resolve();
+      if (hasLockfile && /(one|ano)\.\.\. /.test(stderr)) lineDrawn.resolve();
     }
     return [stderr, await proc.exited] as const;
   }
```

**File**: `test/cli/lint/rules.test.ts` (modified, +13/-4)
```diff
@@ -441,7 +441,7 @@ C.propTypes = {
 // Most of the paths tried while resolving an import don't exist: `./b.tsx`, `./b.d.ts`, `./b/package.json`.
 test("looking up a missing file doesn't get slower as the directory gets larger", async () => {
   const count = 6_000;
-  async function cpu(pathOf: (i: number) => string) {
+  function project(pathOf: (i: number) => string) {
     // oxlint tries `.js` and other extensions before `.ts`.
     const files: Record<string, string> = {
       ".oxlintrc.json": `{ "plugins": ["import"], "categories": { "correctness": "off" }, "rules": { "import/default": "error" } }`,
@@ -450,15 +450,24 @@ test("looking up a missing file doesn't get slower as the directory gets larger"
       const other = relative(dirname(pathOf(i)), pathOf((i * 7 + 3) % count));
       files[`${pathOf(i)}.ts`] = `import a from "./${other.replaceAll("\\", "/")}";\nexport default a;\n`;
     }
-    using dir = tempDir("bun-lint-rules", files);
-    await using proc = spawn({ cmd: [bunExe(), "lint", "."], env, cwd: String(dir), stdout: "pipe", stderr: "pipe" });
+    return tempDir("bun-lint-rules", files);
+  }
+  async function cpu(cwd: string) {
+    await using proc = spawn({ cmd: [bunExe(), "lint", "."], env, cwd, stdout: "pipe", stderr: "pipe" });
     const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
     expect({ output: (stdout + stderr).trim().replace(/ \[.*/, ""), exitCode }).toEqual({
       output: `✓ No problems in ${count} files`,
       exitCode: 0,
     });
     return Number(proc.resourceUsage()!.cpuTime.user);
   }
-  const [together, apart] = [await cpu(i => `module${i}`), await cpu(i => `${i % 50}/module${i}`)];
+  using one = project(i => `module${i}`);
+  using many = project(i => `${i % 50}/module${i}`);
+  // In turns, and added up: Windows counts in ticks of 15.6 ms, and a run takes about five.
+  let [together, apart] = [0, 0];
+  for (let i = 0; i < (isWindows ? 5 : 1); i++) {
+    together += await cpu(String(one));
+    apart += await cpu(String(many));
+  }
   expect(together / apart).toBeLessThan(3);
 });
```

**File**: `test/cli/watch/watch.test.ts` (modified, +29/-24)
```diff
@@ -10,7 +10,9 @@ import {
   realpathSync,
   renameSync,
   rmSync,
+  statSync,
   symlinkSync,
+  writeFileSync,
 } from "node:fs";
 import { basename, join } from "node:path";
 
@@ -33,17 +35,20 @@ function stdoutWaiter(proc: Subprocess<"ignore", "pipe", any>) {
   };
 }
 
+/** One write. `Bun.write()` writes and then truncates, which can be a second restart, or one that reads half of each. */
+function save(path: string, contents: string) {
+  writeFileSync(path, contents.padEnd(statSync(path).size), { flag: "r+" });
+}
+
 for (const dir of ["dir", "©️"]) {
   it(`should watch files${dir === "dir" ? "" : " (non-ascii path)"}`, async () => {
     const cwd = join(tmpdirSync(), dir);
     const path = join(cwd, "watchee.js");
 
-    const updateFile = async (i: number) => {
-      await Bun.write(path, `console.log(${i}, __dirname);`);
-    };
+    const source = (i: number) => `console.log(${i}, __dirname);`;
 
     let i = 0;
-    await updateFile(i);
+    await Bun.write(path, source(i));
     await Bun.sleep(1000);
     watchee = spawn({
       cwd,
@@ -59,7 +64,7 @@ for (const dir of ["dir", "©️"]) {
       var str = new TextDecoder().decode(line);
       expect(str).toContain(`${i} ${cwd}`);
       i++;
-      await updateFile(i);
+      save(path, source(i));
     }
     rmSync(path);
   }, 10000);
@@ -88,7 +93,7 @@ it.skipIf(isWindows)(
 process.on("SIGTERM", () => {
   require("fs").writeFileSync("second-listener-ran.txt", "hello");
 });
-console.log("started");
+setImmediate(() => console.log("started"));
 setInterval(() => {}, 1000);
 `,
     });
@@ -120,7 +125,7 @@ setInterval(() => {}, 1000);
           if (starts === 1 && !touched) {
             touched = true;
             // First boot seen: touch the file to trigger the kill-signal reload.
-            await Bun.write(path, (await Bun.file(path).text()) + "\n// touched");
+            save(path, (await Bun.file(path).text()) + "\n// touched");
           }
         }
       }
@@ -179,7 +184,7 @@ for (;;) spawnThreadsForTesting(1000, fd, 2);
     const reloads = 8;
     await waitForStarts(1);
     for (let i = 1; i <= reloads; i++) {
-      await Bun.write(path, (await Bun.file(path).text()) + `// touch ${i}\n`);
+      save(path, (await Bun.file(path).text()) + `// touch ${i}\n`);
       await waitForStarts(i + 1);
     }
     reader.releaseLock();
@@ -322,7 +327,7 @@ it.skipIf(isWindows)("--watch reports an error when its executable was deleted",
   release();
 
   rmSync(exe);
-  await Bun.write(join(String(dir), "app", "entry.js"), `console.log("iter second");`);
+  save(join(String(dir), "app", "entry.js"), `console.log("iter second");`);
 
   expect(await stderr).toContain(`error: Failed to reload "${exe}`);
   expect(await stderr).toContain(`ENOENT (execve)`);
@@ -353,7 +358,7 @@ it.skipIf(!isWindows)("--watch reports an error when its executable was renamed"
     release();
 
     renameSync(exe, exe + ".renamed");
-    await Bun.write(join(String(dir), "app", "entry.js"), `console.log("iter second");`);
+    save(join(String(dir), "app", "entry.js"), `console.log("iter second");`);
 
     expect((await stderr).replaceAll("\r\n", "\n")).toBe(`error: Failed to start "${exe}": ENOENT (CreateProcessW)\n`);
     expect(await proc.exited).toBe(1);
@@ -380,7 +385,7 @@ for (const [how, statement] of [
             spawnSync("kill", ["-TERM", String(process.pid)]);
             ${statement}
           });
-          console.log("ready");
+          setImmediate(() => console.log("ready"));
           setInterval(() => {}, 1000);
         `,
       });
@@ -395,7 +400,7 @@ for (const [how, statement] of [
       const { waitFor, release, output } = stdoutWaiter(proc);
       await waitFor("ready\n");
       const path = join(String(dir), "script.js");
-      await Bun.write(path, readFileSync(path, "utf8") + "\n");
+      save(path, readFileSync(path, "utf8") + "\n");
       await waitFor("ready\nready\n").catch(() => proc.exited);
       release();
       expect({ output: output(), signalCode: proc.signalCode }).toEqual({ output: "ready\n", signalCode: "SIGTERM" });
@@ -412,7 +417,7 @@ for (const [how, statement] of [
             process.kill(process.pid, "SIGTERM");
             ${statement}
           });
-          console.log("ready");
+          setImmediate(() => console.log("ready"));
           setInterval(() => {}, 1000);
         `,
       });
@@ -427,7 +432,7 @@ for (const [how, statement] of [
       const { waitFor, release } = stdoutWaiter(proc);
       await waitFor("ready\n");
       const path = join(String(dir), "script.js");
-      await Bun.write(path, readFileSync(path, "utf8") + "\n");
+      save(path, readFileSync(path, "utf8") + "\n");
       await waitFor("ready\nready\n");
       release();
     },
@@ -438,7 +443,7 @@ it.skipIf(isWindows)("a SIGTERM whose listener has run does not stop the next re
   using dir = tempDir("watch-sigterm-seen", {
     "script.js": `
       process.on("SIGTERM", () => setImmediat
```

**File**: `test/flaky-tests.txt` (modified, +0/-1)
```diff
@@ -76,7 +76,6 @@ test/js/node/process/process-stdin.test.ts  # 1 of 80 builds; windows
 test/js/node/process/process.test.js  # 3 of 80 builds; mac, alpine
 test/js/node/test/parallel/test-cluster-send-deadlock.js  # 1 of 80 builds; windows; timeout
 test/js/node/test/parallel/test-cluster-shared-leak.js  # 8 of 80 builds; windows; timeout
-test/js/node/test/parallel/test-fastutf8stream-destroy.js  # 2 of 80 builds; alpine, ubuntu
 test/js/node/test/parallel/test-watch-mode-kill-signal-default.mjs  # 4 of 80 builds; timeout
 test/js/node/test/parallel/test-watch-mode-kill-signal-override.mjs  # 2 of 80 builds; timeout
 test/js/node/tls/node-tls-server.test.ts  # 2 of 80 builds; mac
```

---

### Incident Patch 3: `a1dabbfb` (2026-12-03)
**Commit Message**: Add Windows regression tests for a Bun.file() read that is the only pending work (#49962)

Fixes #39787, fixes #41850

This PR adds tests only. #49254 (Replace libuv with Rust on Windows)
removed the code that had the bug. The Windows CI lanes show if the
tests pass on main.

### Problem
- In Bun 1.4.0 to 1.4.3 on Windows, a `Bun.file()` read that is the only
pending work does not run its continuation. The process exits 0 with no
output. #39787 reports the rejecting read (missing file). #41850 reports
`Bun.stdin.text()`.
- The old Windows read path (`ReadFileUV::finalize`) settled the promise
inside a libuv callback with no microtask checkpoint. Main has no test
for this shape, so nothing stops it from coming back.

### Fix
- No source change. #49254 replaced `ReadFileUV` with a `Job` in
`src/runtime/webcore/blob/windows/read_file.rs`. The read runs off the
JS thread and the result arrives through the same path as on POSIX.
- `test/regression/issue/39787.test.ts` adds 8 cases: `.text()`,
`.json()`, `.bytes()`, `.arrayBuffer()` on a missing file, a
`.catch().then()` chain with no `await`, the `beforeExit` and `exit`
order, an existing file, and `Bun.stdin.text()`.
- The tests are `d

**File**: `test/regression/issue/39787.test.ts` (added, +95/-0)
```diff
@@ -0,0 +1,95 @@
+import { describe, expect, test } from "bun:test";
+import { bunEnv, bunExe, isWindows, tempDir } from "harness";
+import { join } from "path";
+
+// https://github.com/oven-sh/bun/issues/39787
+// https://github.com/oven-sh/bun/issues/41850
+// In Bun 1.4.0 on Windows, a Bun.file() read settled its promise inside a libuv
+// callback with no microtask checkpoint. If the read was the only pending
+// work, the process exited 0 before the await continuation ran. Only Windows
+// had that read path, so the tests only run there.
+describe.skipIf(!isWindows)("a Bun.file() read runs its continuation before the process exits", () => {
+  async function run(script: string, stdin?: string) {
+    await using proc = Bun.spawn({
+      cmd: [bunExe(), "-e", script],
+      env: bunEnv,
+      stdin: stdin === undefined ? "ignore" : "pipe",
+      stderr: "pipe",
+    });
+    if (stdin !== undefined) {
+      proc.stdin.write(stdin);
+      await proc.stdin.end();
+    }
+    const [stdout, stderr, exitCode] = await Promise.all([proc.stdout.text(), proc.stderr.text(), proc.exited]);
+    return { stdout, stderr, exitCode };
+  }
+
+  test.concurrent.each(["text", "json", "bytes", "arrayBuffer"])("awaited .%s() on a missing file", async method => {
+    using dir = tempDir("issue-39787", {});
+    const missing = join(String(dir), "definitely-missing-file.txt");
+    const result = await run(`async function main() {
+      try {
+        await Bun.file(${JSON.stringify(missing)}).${method}();
+        console.log("UNEXPECTED RESOLVE");
+      } catch (e) {
+        console.log("CAUGHT " + e.code);
+      }
+      console.log("DONE");
+    }
+    main();`);
+    expect(result).toEqual({ stdout: "CAUGHT ENOENT\nDONE\n", stderr: "", exitCode: 0 });
+  });
+
+  test.concurrent("a .catch().then() chain on a missing file with no await", async () => {
+    using dir = tempDir("issue-39787", {});
+    const missing = join(String(dir), "definitely-missing-file.txt");
+    const result = await run(
+      `Bun.file(${JSON.stringify(missing)}).json().catch(e => console.log("CAUGHT " + e.code)).then(() => console.log("DONE"));`,
+    );
+    expect(result).toEqual({ stdout: "CAUGHT ENOENT\nDONE\n", stderr: "", exitCode: 0 });
+  });
+
+  test.concurrent("beforeExit and exit fire after the continuation", async () => {
+    using dir = tempDir("issue-39787", {});
+    const missing = join(String(dir), "definitely-missing-file.txt");
+    const result = await run(`process.on("beforeExit", c => console.log("BEFOREEXIT " + c));
+    process.on("exit", c => console.log("EXIT " + c));
+    async function main() {
+      try {
+        await Bun.file(${JSON.stringify(missing)}).text();
+      } catch (e) {
+        console.log("CAUGHT " + e.code);
+      }
+      console.log("DONE");
+    }
+    main();`);
+    expect(result).toEqual({ stdout: "CAUGHT ENOENT\nDONE\nBEFOREEXIT 0\nEXIT 0\n", stderr: "", exitCode: 0 });
+  });
+
+  // The success path used to drain only because the async close of the fd kept
+  // the loop alive one more iteration.
+  test.concurrent("awaited .text() on an existing file", async () => {
+    using dir = tempDir("issue-39787", { "exists.txt": "hello" });
+    const existing = join(String(dir), "exists.txt");
+    const result = await run(`async function main() {
+      console.log("READ " + (await Bun.file(${JSON.stringify(existing)}).text()));
+      console.log("DONE");
+    }
+    main();`);
+    expect(result).toEqual({ stdout: "READ hello\nDONE\n", stderr: "", exitCode: 0 });
+  });
+
+  // Bun.stdin is a file-descriptor Blob, so its read takes the same path. With
+  // no fd to close after the read, nothing else kept the loop alive.
+  test.concurrent("awaited Bun.stdin.text()", async () => {
+    const result = await run(
+      `async function main() {
+        console.log("READ " + JSON.stringify(await Bun.stdin.text()));
+        console.log("DONE");
+      }
+      main();`,
+      "hello\n",
+    );
+    expect(result).toEqual({ stdout: 'READ "hello\\n"\nDONE\n', stderr: "", exitCode: 0 });
+  });
+});
```

#### Recent Merged Pull Requests:
- **PR #50008** (2026-12-04): usockets: back off a listener whose accept() keeps failing (@sosukesuzuki)
- **PR #50007** (2026-12-04): fetch, node:tls: less work for each streamed chunk and each handshake (@sosukesuzuki)
- **PR #49997** (closed): ci: probe of Comment Cop on pull_request (not for merge) [no ci] (@robobun)
- **PR #49994** (2026-12-04): docs: rewrite the hardest-to-read package manager sections (@alii)
- **PR #49993** (2026-12-04): docs: rewrite the other bun compile pages in plain language (@alii)
- **PR #49989** (2026-12-04): spawn: join cgroup v1 groups without blocking the parent (@sosukesuzuki)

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

## X. Remove the nested event loop from plugins, preloads and inspector

**RULE**:
When implementing operations in `src/js/builtins/BundlerPlugin.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `370dc8a5`: Remove the nested event loop from plugins, preloads and inspector. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/js/builtins/BundlerPlugin.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        runSetupFn,
 * It is a promise if the plugin before has not finished: then `setup` runs once it has.
  promises: Promise<Promise<unknown>[] | undefined> | Promise<unknown>[] | undefined,
  runSetupFn: AnyFunction,
  if ($isPromise<Promise<unknown>[] | undefined>(promises)) {
    return promises.$then(promises => runSetupFn.$call(this, setup, config, promises, is_last, isBake, runSetupFn));
  }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  promises: Promise<unknown>[] | undefined,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `370dc8a5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
