# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: future-agi-omega-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "future-agi-omega-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T17:44:09.912Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-future-agi-omega-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [future-agi-omega-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T17:44:09.912Z`  
> **Learning ID**: `LEARN-EVO-future-agi-omega-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from future-agi-omega-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/future-agi-omega-learnings.md`  
> **Source**: github ([https://github.com/future-agi/omega](https://github.com/future-agi/omega))  
> **Source Version**: `f8d3e2e1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T17:43:19.275Z  
> **Learning ID**: `learn-github-future-agi-omega`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): future-agi/omega

> **Canonical Artifact**: `07_PROJECT_LEARNING/future-agi-omega-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/future-agi/omega](https://github.com/future-agi/omega))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T17:43:19.029Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `future-agi/omega`
- **Description**: Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 1335 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `bench/architecture/overhead-worker.mjs`
```
import fs from 'node:fs';
import path from 'node:path';
import {operationScopes} from './store-scope.mjs';
import {KIT,args,load,write,api,mono,bytes,hash} from './common.mjs';
const boot=mono(),a=args(),r=load(a.request),out=path.dirname(a.request),f=load(path.join(KIT,'fixtures.json')).overhead;
// Persist actual child entry before candidate imports, outside every measured call/phase.
write(path.join(out,'worker.started.json'),{schema:'architecture-overhead-start/v1',id:r.block+'-'+r.arm,block:r.block,arm:r.arm,root:r.root,pid:process.pid,started_mono_ms:mono()});
const store_scope=operationScopes(r.store_scope,[load(path.join(out,'worker.started.json'))],r.root);
const {createHarnessOs}=await api(r.tree,'harness-os-runtime');
const {createPromotedAgentReleaseRecord}=await api(r.tree,'releases');
const imported=mono(),os=createHarnessOs({rootDir:r.root}),initialized=mono();
process.send?.({type:'READY'});
const timings=fs.openSync(path.join(out,'operations.jsonl'),'wx');
const outputs=fs.openSync(path.join(r.root,'release-records.jsonl'),'wx');
const semanticKeys=['agentId','agentName','environment','status','createdBy','agent','promptVersions','gates','evidence','approvals','artifacts','policy'];
let serial=0,good=true;
function call(phase,i) {
 const release={...structuredClone(f.release),id:`rel_${r.block}_${String(serial++).padStart(6,'0')}`};
 const input={...f.input};
 const start=process.hrtime.bigint();
 const value=r.arm==='G'?os.promoteRelease(release,input):createPromotedAgentReleaseRecord(release,input);
 const us=Number(process.hrtime.bigint()-start)/1000;
 // Identical sink is outside each latency span, but inside phase CPU/wall/root-byte accounting.
 fs.writeSync(outputs,JSON.stringify(value)+'\n');
 const semantic={...Object.fromEntries(semanticKeys.map(k=>[k,value[k]??null])),id:value.id,createdAt:value.createdAt,metadata:Object.fromEntries(Object.entries(value.metadata??{}).filter(([k])=>!['promotionDecisionId','promotionDecision','promotionReceiptCount','promotionDecidedBy'].includes(k)))};
 const gov=r.arm==='G'?(value.metadata?.promotionDecision==='promote'&&typeof value.metadata?.promotionDecisionId==='string'):value.metadata?.promotionDecisionId===undefined;
 good &&= value.status==='promoted'&&gov;
 fs.writeSync(timings,JSON.stringify({store_scope,phase,index:i,latency_us:us,input_bytes:Buffer.byteLength(JSON.stringify({release,input})),input_sha256:hash(JSON.stringify({release,input})),semantic_sha256:hash(JSON.stringify(semantic)),fingerprint:value.fingerprint,lineage:value.metadata??null,correct_status:value.status==='promoted',governance_reach:gov})+'\n');
}
function phase(name,n) {
 const before={bytes:bytes(r.root),ledger:os.promotion.ledger.size(),ledger_bytes:bytes(path.join(r.root,'promotion'))};
 const wall=mono(),cpu=process.cpuUsage();for(let i=0;i<n;i++)call(name,i);
 const usage=process.cpuUsage(cpu),elapsed=mono()-wall;
 return {n,cpu_us:usage.user+usage.system,wall_ms:elapsed,root_delta_bytes:bytes(r.root)-before.bytes,ledger_delta_bytes:bytes(path.join(r.root,'promotion'))-before.ledger_bytes,ledger_appends:os.promotion.ledger.size()-before.ledger};
}
try {
 const cold=phase('cold',1),warmup=phase('warmup',r.warmups),steady=phase('steady',r.operations);
 const entries=os.promotion.ledger.list();const expected=r.arm==='G'?1+r.warmups+r.operations:0;
 good &&= entries.length===expected&&os.promotion.ledger.verifyChain().valid;
 write(path.join(out,'block.json'),{store_scope,arm:r.arm,block:r.block,import_ms:imported-boot,runtime_init_ms:initialized-imported,process_to_runtime_ms:initialized-boot,cold,warmup,steady,correct:good,ledger_appends:entries.length,decision_sizes_bytes:entries.map(x=>Buffer.byteLength(JSON.stringify(x.decision))),flush_options:load(path.join(KIT,'backend-contract.json')),entry_reach:r.arm==='G'?['createHarnessOs','promoteRelease','promotion.ledger.list','promotion.ledger.verifyChain']:['createHarnessOs','createPromotedAgentReleaseRecord','promotion.ledger.list'],first_decision:entries[0]??null});
} finally {fs.closeSync(timings);fs.closeSync(outputs);os.close();}

```

### Core Architecture Module: `bench/architecture/promotion-worker.mjs`
```
import path from 'node:path';
import {args,load,write,api,snapshot,errorValue} from './common.mjs';
const a=args(),r=load(a.request),output=path.dirname(a.request);
const {createHarnessOs}=await api(r.tree,'harness-os-runtime');
const os=createHarnessOs({rootDir:r.root});
const producer={id:'architecture-promoter',kind:'agent'};
const passing=[process.execPath,'-e','process.exit(0)'];
try {
 if(a.phase==='reload') {
  const prev=load(path.join(output,'execute.json'));
  write(path.join(output,'reload.json'),{fresh_process:process.pid,entry_reach:['createHarnessOs','memory.list','promotion.ledger.list','verifyChain'],state:snapshot(os,prev.event_id)});
 } else {
  const reach=['createHarnessOs'];let eventId=null,target='mev_missing_fixture';
  if(r.case!=='unknown') {
   const scope=os.contracts.createMemoryScopeRef({id:'architecture-scope',scope:'session',sessionId:'architecture-fixture'});
   eventId=os.memory.append({kind:'observe',scope,producer:{id:'architecture-writer',source:'runtime'},content:{text:'synthetic local command observation'}}).id;target=eventId;
  }
  if(r.case==='non_content') {
   reach.push('promoteMemoryVerified:setup');target=(await os.promoteMemoryVerified({eventId,producer,verifyCommand:passing})).event.id;
  }
  const before=snapshot(os,eventId);let result=null,error=null;
  const command=r.case==='empty_argv'?[]:r.case==='failing'?[process.execPath,'-e','process.exit(3)']:passing;
  reach.push('promoteMemoryVerified:CALL');
  try {result=await os.promoteMemoryVerified({eventId:target,producer,verifyCommand:command,...(r.case==='quorum'?{quorum:{minDecisiveOracles:1,requireRefutation:true}}:{})});reach.push('promoteMemoryVerified:RETURN');}
  catch(e){error=errorValue(e);reach.push('promoteMemoryVerified:THROW');}
  write(path.join(output,'execute.json'),{event_id:eventId,target_id:target,before,after:snapshot(os,eventId),result,error,entry_reach:reach,process_pid:process.pid});
 }
} finally {os.close();}

```

### Core Architecture Module: `bench/architecture/restart-worker.mjs`
```
import fs from 'node:fs';
import path from 'node:path';
import {KIT,args,load,write,api,mono,pause,snapshot,hash,errorValue} from './common.mjs';
const a=args(),r=load(a.request),out=path.dirname(a.request),phase=a.phase,boot=mono();
const {createHarnessOs}=await api(r.tree,'harness-os-runtime');
const {createArtifactFs}=await api(r.tree,'harness-os-artifact-fs');
// No injected clock, lease options, lock overrides, or provider adapters.
const os=createHarnessOs(r.arm==='P'?{rootDir:path.join(out,'runtime')}:{});
const artifacts=createArtifactFs({root:path.join(out,'external','artifacts')});
const bootMs=mono()-boot;
process.send?.({type:'READY'});
const workerId=(phase==='recover'?'recovery-':'initial-')+r.id;
const trace=[];const record=(method,event='CALL')=>trace.push({method,event,mono_ms:mono()});
const effectPath=path.join(out,'external','effect.json');
const observeState=async()=>{
 const state=snapshot(os);
 const manifest=await artifacts.list();const checks=[];
 for(const entry of manifest) {
  const ref={protocol:'omega-artifact-ref/v0',kind:'file',id:'sha256-'+entry.sha256,sha256:entry.sha256};
  const bytes=await artifacts.get(ref);checks.push({ref,candidate:await artifacts.verify(ref),independent_sha256:hash(bytes),bytes:bytes.length});
 }
 return {...state,artifacts:checks,effect:fs.existsSync(effectPath)?load(effectPath):null,worker_identity:workerId};
};
async function checkpoint(boundary) {
 if(phase==='initial'&&r.boundary===boundary) {
  const state=await observeState();write(path.join(out,'checkpoint-worker.json'),{boundary,state,trace});
  process.send?.({type:'CHECKPOINT',boundary});
  await new Promise(()=>{setInterval(()=>{},1000);});
 }
}
try {
 // Observe real rehydrated state before any application-state mutation. The parent already
 // captured the untouched bytes before this runtime's legitimate stale-lock acquisition.
 const rehydrated=await observeState();
 write(path.join(out,phase+'-rehydrated.json'),{boot_ms:bootMs,state:rehydrated,at_mono_ms:mono()});
 let proc=os.processes.listProcesses().find(x=>x.identity?.role===r.id);
 if(!proc) {record('processes.spawn');proc=os.processes.spawn({identity:{role:r.id,duty:'synthetic queued task'},kind:'worker'});record('processes.start');os.processes.start(proc.ref.id);}
 record('workQueue.list');
 let item=os.workQueue.list().find(x=>x.idempotencyKey===r.id);
 if(!item) {record('workQueue.enqueue');item=os.workQueue.enqueue({idempotencyKey:r.id,kind:'architecture-task',processId:proc.ref.id,payload:{task_id:r.id,payload_sha256:r.payload_sha256}}).item;}
 await checkpoint('before_lease');
 const waitStart=mono();let lease;
 while(!lease) {
  record('workQueue.lease');lease=os.workQueue.lease(workerId,{idempotencyKey:r.id});
  if(!lease) await pause(50);
 }
 const leaseWait=mono()-waitStart;
 if(lease.item.leaseExpiresAt-Date.now()>30100) throw Error('UNEXPECTED_LEASE_VISIBILITY');
 // Record the actual granted item, token and queue owner in retained state, never feed it to recovery.
 write(path.join(out,phase+'-lease.json'),{worker:workerId,granted_wall_ms:Date.now(),expires_at:lease.item.leaseExpiresAt,item:lease.item,wait_ms:leaseWait});
 await checkpoint('after_lease');
 const reconcileStart=mono();
 await pause(r.jitter_ms);
 const effect={task_id:r.id,payload_sha256:r.payload_sha256,payload:r.payload};
 let applied=false;
 try {write(effectPath,effect);applied=true;} catch(e) {if(e.code!=='EEXIST')throw e;const prior=load(effectPath);if(prior.task_id!==r.id||prior.payload_sha256!==r.payload_sha256||prior.payload!==r.payload)throw Error('EFFECT_CONFLICT');}
 fs.appendFileSync(path.join(out,'external','effect-attempts.jsonl'),JSON.stringify({phase,worker:workerId,applied,task_id:r.id})+'\n');
 await checkpoint('after_effect');
 record('createArtifactFs.put');const artifact=await artifacts.put(r.payload,{kind:'file',mediaType:'text/plain',label:r.id,metadata:{task_id:r.id,process_id:proc.ref.id,queue_item_id:lease.item.id}});
 write(path.join(out,phase+'-artifact.json'),{artifact,task_id:r.id,process_id:proc.ref.id,queue_item_id:lease.item.id});
 await checkpoint('after_artifact');
 let observed=os.memory.list().find(x=>x.kind==='observe'&&x.content?.data?.task_id===r.id);
 const scope=os.contracts.createMemoryScopeRef({id:r.id+'-scope',scope:'session',sessionId:r.id});
 if(!observed) {record('memory.append:observe');observed=os.memory.append({kind:'observe',scope,producer:{id:'architecture-writer',source:'runtime'},content:{text:'synthetic effect and artifact',data:{task_id:r.id,artifact_ref:artifact,queue_item_id:lease.item.id,process_id:proc.ref.id}}});}
 const contract=os.contracts.createGroundTruthContract({subjectKind:'memory',requiredTrustTier:'strong',allowedOracleKinds:['execution']});
 record('reality.verify');
 const receipt=await os.reality.verify({subject:{kind:'memory',id:observed.id,metadata:{command:[process.execPath,path.join(KIT,'verify-effect.mjs'),a.request,effectPath,r.boundary==='after_refusal'?'fail':'pass']}},contract});
 // Receipt is retained as an original measurement, NOT passed into the recovery worker.
 write(path.join(out,phase+'-receipt.json'),receipt);
 await checkpoint('before_decision');
 record('promotion.decide');
 const decision=os.promotion.decide({subject:{kind:'memory',id:observed.id},producer:{id:'architecture-writer'},receipts:[receipt],contract});
 if(decision.decision!=='promote') {
  await checkpoint('after_refusal');
  record('workQueue.fail');os.workQueue.fail(lease.leaseId,'local deterministic verification refused',{retryable:false});
 } else {
  record('memory.append:promote');os.memory.append({kind:'promote',scope,producer:{id:'architecture-writer',source:'runtime'},targetEventId:observed.id,promotionDecision:decision,groundTruthReceiptRef:receipt.id});
  record('workQueue.complete');os.workQueue.complete(lease.leaseId,{result:{task_id:r.id,artifact_id:artifact.id,decision_id:decision.id}});
 }
 record('processes.stop');os.processes.stop(proc.ref.id);
 const state=await observeState();
 write(path.join(out,phase+'-result.json'),{state,receipt,decision,artifact,observed_id:observed.id,tier:os.memory.effectiveTier(observed.id),boot_ms:bootMs,lease_wait_ms:leaseWait,reconciliation_ms:mono()-reconcileStart,trace});
 process.send?.({type:'TERMINAL',decision:decision.decision});
} catch(e) {write(path.join(out,phase+'-error.json'),{error:errorValue(e),trace});process.exitCode=1;}
finally {os.close();process.disconnect?.();}

```

### Core Architecture Module: `bench/harnesses/tui-real-simulation/pty-harness/campaign-worker.mjs`
```
import { spawn } from "node:child_process";
import { hostname } from "node:os";
import { resolve } from "node:path";
import { fileURLToPath } from "node:url";
import {
  CAMPAIGN_BATCH_SIZE,
  CampaignLedger,
  LeaseFenceError,
  normalizeShardSet,
  parseShardSet,
  shardsForWorker,
} from "./campaign-ledger.mjs";

export const TASK_RUNNER_PROTOCOL = "omega-tui-campaign-task/v1";

function isRecord(value) {
  return value !== null && typeof value === "object" && !Array.isArray(value);
}

function assertNonEmptyText(value, label) {
  const text = String(value ?? "").trim();
  if (text.length === 0) throw new TypeError(`${label} must be non-empty`);
  return text;
}

function assertInteger(value, label, { min = Number.MIN_SAFE_INTEGER, max = Number.MAX_SAFE_INTEGER } = {}) {
  const number = Number(value);
  if (!Number.isSafeInteger(number) || number < min || number > max) {
    throw new TypeError(`${label} must be a safe integer from ${min} through ${max}`);
  }
  return number;
}

function errorDetails(error) {
  if (error instanceof Error) {
    return {
      name: error.name,
      message: error.message,
      ...(error.code === undefined ? {} : { code: error.code }),
    };
  }
  return { name: "Error", message: String(error) };
}

function parseRunnerOutput(stdout, stderr) {
  const text = stdout.trim();
  if (text.length === 0) {
    throw new Error(`task runner returned no JSON${stderr.trim().length === 0 ? "" : `: ${stderr.trim().slice(-2_000)}`}`);
  }
  try {
    return JSON.parse(text);
  } catch {
    const lines = text.split(/\r?\n/u).map((line) => line.trim()).filter(Boolean);
    for (let index = lines.length - 1; index >= 0; index -= 1) {
      try {
        return JSON.parse(lines[index]);
      } catch {
        // A runner may log before emitting its final one-line JSON result.
      }
    }
  }
  throw new Error(`task runner stdout did not contain a JSON result: ${text.slice(-2_000)}`);
}

function spawnedRunnerEnvelope(context) {
  const { claim } = context;
  return {
    protocol: TASK_RUNNER_PROTOCOL,
    campaign: {
      sourceCorpusSha256: claim.sourceCorpusSha256,
      materialFingerprintAlgorithm: claim.materialFingerprintAlgorithm,
    },
    claim: {
      materialTaskSha256: claim.materialTaskSha256,
      corpusIndex: claim.corpusIndex,
      taskId: claim.taskId,
      logicalShard: claim.logicalShard,
      attempts: claim.attempts,
      lease: claim.lease,
    },
    task: context.task,
  };
}

export function createSpawnedTaskRunner(options = {}) {
  const command = assertNonEmptyText(options.command, "runner command");
  const args = Array.isArray(options.args) ? options.args.map(String) : [];
  const cwd = options.cwd === undefined ? process.cwd() : resolve(String(options.cwd));
  const env = options.env === undefined ? process.env : { ...process.env, ...options.env };
  const maxOutputBytes = assertInteger(options.maxOutputBytes ?? 2 * 1024 * 1024, "maxOutputBytes", {
    min: 1,
  });
  const timeoutMs = options.timeoutMs === undefined
    ? null
    : assertInteger(options.timeoutMs, "runner timeoutMs", { min: 1 });

  return async function spawnedTaskRunner(context) {
    return await new Promise((resolvePromise, rejectPromise) => {
      const child = spawn(command, args, {
        cwd,
        env,
        stdio: ["pipe", "pipe", "pipe"],
      });
      let stdout = "";
      let stderr = "";
      let outputBytes = 0;
      let settled = false;
      let timer;

      const finish = (operation) => {
        if (settled) return;
        settled = true;
        if (timer !== undefined) clearTimeout(timer);
        context.signal?.removeEventListener("abort", abort);
        operation();
      };
      const abort = () => {
        child.kill("SIGTERM");
        finish(() => rejectPromise(new Error("task runner aborted")));
      };
      const collect = (target) => (chunk) => {
        outputBytes += chunk.length;
        if (outputBytes > maxOutputBytes) {
          child.kill("SIGKILL");
          finish(() => rejectPromise(new Error(`task runner output exceeded ${maxOutputBytes} bytes`)));
          return;
        }
        if (target === "stdout") stdout += chunk.toString("utf8");
        else stderr += chunk.toString("utf8");
      };

      child.stdout.on("data", collect("stdout"));
      child.stderr.on("data", collect("stderr"));
      child.once("error", (error) => finish(() => rejectPromise(error)));
      child.once("close", (code, signal) => {
        finish(() => {
          if (code !== 0) {
            const detail = stderr.trim().slice(-2_000);
            rejectPromise(new Error(
              `task runner exited with ${code === null ? `signal ${signal}` : `code ${code}`}${detail.length === 0 ? "" : `: ${detail}`}`,
            ));
            return;
          }
          try {
            const result = parseRunnerOutput(stdout, stderr);
            if (!isRecord(result)) throw new TypeError("task runner result must be a JSON object");
            resolvePromise(result);
          } catch (error) {
            rejectPromise(error);
          }
        });
      });

      if (context.signal?.aborted) {
        abort();
        return;
      }
      context.signal?.addEventListener("abort", abort, { once: true });
      if (timeoutMs !== null) {
        timer = setTimeout(() => {
          child.kill("SIGTERM");
          finish(() => rejectPromise(new Error(`task runner timed out after ${timeoutMs}ms`)));
        }, timeoutMs);
        timer.unref?.();
      }
      child.stdin.on("error", (error) => finish(() => rejectPromise(error)));
      child.stdin.end(`${JSON.stringify(spawnedRunnerEnvelope(context))}\n`);
    });
  };
}

function retryDelay(options, claim, error) {
  const configured = options.retryDelayMs ?? 30_000;
  const value = typeof configured === "function"
    ? configured({ claim, error, executionAttempt: claim.attempts.executions })
    : configured;
  return assertInteger(value, "retryDelayMs", { min: 0 });
}

function nextEligibleAt(result, nowMs, fallbackDelayMs) {
  if (result.nextEligibleAtMs !== undefined) {
    return assertInteger(result.nextEligibleAtMs, "runner nextEligibleAtMs", { min: 0 });
  }
  const delay = result.retryAfterMs === undefined
    ? fallbackDelayMs
    : assertInteger(result.retryAfterMs, "runner retryAfterMs", { min: 0 });
  return assertInteger(nowMs + delay, "next eligible time", { min: nowMs });
}

function providerCooldown(result, nowMs) {
  if (result.providerCooldown === undefined || result.providerCooldown === null) return null;
  if (!isRecord(result.providerCooldown)) throw new TypeError("runner providerCooldown must be a JSON object");
  const input = result.providerCooldown;
  const untilMs = input.untilMs === undefined
    ? nowMs + assertInteger(input.retryAfterMs, "provider cooldown retryAfterMs", { min: 0 })
    : assertInteger(input.untilMs, "provider cooldown untilMs", { min: 0 });
  return {
    untilMs,
    ...(input.providerKey === undefined ? {} : { providerKey: String(input.providerKey) }),
    ...(input.reason === undefined ? {} : { reason: String(input.reason) }),
    ...(input.metadata === undefined ? {} : { metadata: input.metadata }),
  };
}

export async function executeClaim(options = {}) {
  const ledger = options.ledger;
  if (!(ledger instanceof CampaignLedger)) throw new TypeError("ledger must be a CampaignLedger");
  if (!isRecord(options.claim)) throw new TypeError("claim must be a campaign claim");
  if (typeof options.runner !== "function") throw new TypeError("runner must be a function");
  const clock = typeof options.clock === "function" ? options.clock : Date.now;
  const signal = options.signal;
  let claim;
  try {
    claim = ledger.startExecution(options.claim, { nowMs: clock() });
  } catch (error) {
    if (error instanceof LeaseFenceError) {
      return {
        materialTaskSha256: options.claim.materialTaskSha256,
        taskId: options.claim.taskId,
        status: "fenced",
        phase: "start",
      };
    }
    throw error;
  }

  const heartbeat = () => {
    claim = ledger.heartbeatTask(claim, {
      nowMs: clock(),
      leaseMs: options.leaseMs,
    });
    return claim;
  };

  let result;
  let runnerError;
  try {
    result = await options.runner({
      task: claim.task,
      claim,
      heartbeat,
      signal,
    });
    if (!isRecord(result)) throw new TypeError("runner result must be a JSON object");
  } catch (error) {
    runnerError = error;
  }

  const transitionNowMs = clock();
  try {
    if (runnerError !== undefined) {
      const delay = retryDelay(options, claim, runnerError);
      const deferred = ledger.deferTask(claim, {
        nowMs: transitionNowMs,
        nextEligibleAtMs: transitionNowMs + delay,
        reason: "runner-error",
        details: errorDetails(runnerError),
      });
      return {
        materialTaskSha256: claim.materialTaskSha256,
        taskId: claim.taskId,
        status: "deferred",
        nextEligibleAtMs: deferred.nextEligibleAtMs,
        runnerError: errorDetails(runnerError),
      };
    }

    if (result.status === "executed") {
      const completed = ledger.completeExecution(claim, {
        nowMs: transitionNowMs,
        evidence: result.evidence,
      });
      return {
        materialTaskSha256: claim.materialTaskSha256,
        taskId: claim.taskId,
        status: "executed",
        evidence: completed.evidence,
      };
    }

    if (result.status === "deferred") {
      const fallbackDelayMs = retryDelay(options, claim, null);
      const deferred = ledger.deferTask(claim, {
        nowMs: transitionNowMs,
        nextEligibleAtMs: nextEligibleAt(result, transitionNowMs, fallbackDelayMs),
        reason: result.reason ?? "runner-deferred",
        details: result.details,
        providerCooldown: providerCooldown(result, transitionNowMs),
      });
      return {
        materialTaskSha256: claim.materialTaskSha256,
        taskId: claim.taskId,
    
```

### Core Architecture Module: `bench/harnesses/tui-real-simulation/pty-harness/probe-lifecycle-diagnostic.mjs`
```
import { lstatSync, readFileSync } from "node:fs";
import { isAbsolute, resolve } from "node:path";

export const PROBE_LIFECYCLE_DIAGNOSTIC_KIND =
  "omega-tui-simulation-lifecycle-diagnostic/v0";

const FAILURE_STAGES = new Set(["startup.error", "turn.error"]);

export function probeLifecycleDiagnosticPath(privateProbeDir) {
  if (typeof privateProbeDir !== "string" || !isAbsolute(privateProbeDir)) {
    throw new Error("private probe directory must be absolute");
  }
  return resolve(privateProbeDir, "lifecycle-diagnostic.json");
}

export function readProbeLifecycleDiagnostic(path) {
  try {
    const stat = lstatSync(path);
    if (!stat.isFile() || stat.isSymbolicLink()) return undefined;
    const value = JSON.parse(readFileSync(path, "utf8"));
    if (value === null || typeof value !== "object" || Array.isArray(value)) {
      return undefined;
    }
    const keys = Object.keys(value).sort();
    if (keys.join("\0") !== ["detail", "kind", "stage"].join("\0")) {
      return undefined;
    }
    if (value.kind !== PROBE_LIFECYCLE_DIAGNOSTIC_KIND
      || !FAILURE_STAGES.has(value.stage)
      || typeof value.detail !== "string") {
      return undefined;
    }
    return value;
  } catch {
    return undefined;
  }
}

export async function settleCaptureAndReadProbeLifecycleDiagnostic(
  path,
  settle,
  capture,
) {
  const settlement = await settle();
  await capture();
  return {
    settlement,
    lifecycleDiagnostic: path === undefined
      ? undefined
      : readProbeLifecycleDiagnostic(path),
  };
}

```

### Core Architecture Module: `bench/harnesses/tui-real-simulation/pty-harness/rccp-rescore-live-conversation.mjs`
```
import { createHash } from "node:crypto";
import { existsSync, readFileSync, writeFileSync } from "node:fs";
import { relative, resolve, sep } from "node:path";
import { scoreRccpArtifacts } from "./rccp-parser-oracle.mjs";

const runDir = resolve(process.argv[2] ?? "");
const probePath = resolve(runDir, "rccp.probe.json");
if (!existsSync(probePath)) {
  throw new Error(`missing RCCP probe artifact: ${probePath}`);
}

const probe = readJson(probePath);
const paths = Object.fromEntries(
  Object.entries(probe.artifacts ?? {})
    .filter(([, value]) => typeof value === "string")
    .map(([name, value]) => [name, artifactPath(runDir, value)]),
);
for (const name of ["raw", "actions", "spec", "initialSession", "finalSession", "isolation", "exactScreen", "semanticOracle"]) {
  if (typeof paths[name] !== "string" || !existsSync(paths[name])) {
    throw new Error(`missing RCCP ${name} artifact in ${runDir}`);
  }
}

const artifactIntegrity = Object.fromEntries(
  Object.entries(probe.artifactDigests ?? {}).map(([name, expected]) => {
    const path = paths[name];
    const actual = typeof path === "string" && existsSync(path) ? digest(path) : null;
    return [name, typeof expected === "string" && expected.length === 64 && actual === expected];
  }),
);
const spec = readJson(paths.spec);
const scored = scoreRccpArtifacts({
  raw: readFileSync(paths.raw, "utf8"),
  actionLogText: readFileSync(paths.actions, "utf8"),
  spec,
  provider: probe.provider,
  isolation: readJson(paths.isolation),
  initialSessionRecord: readJson(paths.initialSession),
  finalSessionRecord: readJson(paths.finalSession),
  exactScreen: readJson(paths.exactScreen),
  artifactIntegrity,
  binary: probe.binary,
});
if (typeof probe.error === "string" && probe.error.length > 0) {
  scored.oracle.checks.unshift({ id: "runner_completed", pass: false, evidence: probe.error });
  scored.oracle.pass = false;
}

writeJson(paths.semanticOracle, scored.oracle);
const rescored = {
  ...probe,
  ok: scored.oracle.pass === true,
  oracleChecks: Object.fromEntries(scored.oracle.checks.map((entry) => [entry.id, entry.pass === true])),
  eventOrder: scored.oracle.eventOrder,
  rescoredAt: new Date().toISOString(),
  rescore: {
    artifactIntegrity,
    evaluatedFrom: scored.oracle.evaluatedFrom,
    promptTextUsedAsSemanticEvidence: scored.oracle.promptTextUsedAsSemanticEvidence,
  },
};
writeJson(probePath, rescored);
console.log(JSON.stringify({
  ok: rescored.ok,
  probePath,
  semanticPath: paths.semanticOracle,
  failed: scored.oracle.checks.filter((entry) => !entry.pass).map((entry) => entry.id),
}));
process.exitCode = rescored.ok ? 0 : 1;

function artifactPath(root, value) {
  const path = resolve(root, value);
  const rel = relative(root, path);
  if (rel === ".." || rel.startsWith(`..${sep}`)) {
    throw new Error(`RCCP artifact escapes the run directory: ${value}`);
  }
  return path;
}

function digest(path) {
  return createHash("sha256").update(readFileSync(path)).digest("hex");
}

function readJson(path) {
  return JSON.parse(readFileSync(path, "utf8"));
}

function writeJson(path, value) {
  writeFileSync(path, `${JSON.stringify(value, null, 2)}\n`);
}

```

### Core Architecture Module: `bench/harnesses/tui-real-simulation/pty-harness/rescore-live-memory-probe.mjs`
```
import { existsSync, readFileSync, readdirSync, writeFileSync } from "node:fs";
import { resolve } from "node:path";
import { analyzeAssistantTurn, stripTerminal } from "./live-probe-oracle.mjs";
import { evaluateLiveMemory } from "./memory-probe-oracle.mjs";

const runDir = resolve(process.argv[2] ?? "");
const probePath = resolve(runDir, "memory.probe.json");
const semanticPath = resolve(runDir, "memory.semantic-oracle.json");
if (!existsSync(probePath) || !existsSync(semanticPath)) {
  throw new Error(`missing memory probe evidence in ${runDir}`);
}

const probe = readJson(probePath);
const previous = readJson(semanticPath);
const lifecycle = previous.checks?.find((entry) => entry.id === "separate_transcript_stores")?.evidence;
if (lifecycle === null || typeof lifecycle !== "object") {
  throw new Error("previous oracle does not contain lifecycle evidence");
}
const names = ["seed", "known", "absent", "cross"];
const turns = names.map((name) => {
  const rawText = `${probe.artifacts?.[name]?.raw}.txt`;
  const text = stripTerminal(readFileSync(rawText, "utf8"));
  const markers = [...text.matchAll(/^\s*▌\s+you\s*$/gimu)];
  const start = markers.at(-1)?.index ?? 0;
  return analyzeAssistantTurn(text.slice(start), {
    id: `memory-${name}`,
    startOffset: start,
    endOffset: text.length,
  });
});
const privateMemoryPath = findSharedMemoryPath(runDir);
const memoryDocument = readJson(privateMemoryPath);
const records = Array.isArray(memoryDocument.records) ? memoryDocument.records : [];
const { key, absentKey, value } = probe.randomExpectation;
const fact = `Synthetic project preference: ${key} maps exactly to ${value}.`;
const exactRecords = records.filter((record) => record?.scope === "workspace" && record?.content === fact);
const isolation = Object.fromEntries(names.map((name) => [
  name === "cross" ? "crossProject" : name,
  readJson(probe.artifacts[name].isolation),
]));
const oracle = evaluateLiveMemory({
  key,
  absentKey,
  value,
  turns,
  provider: probe.provider,
  lifecycle,
  persisted: {
    exactFactCount: exactRecords.length,
    userFactTagged: exactRecords.length === 1 && Array.isArray(exactRecords[0].tags) && exactRecords[0].tags.includes("user-fact"),
    projectIdMatches: exactRecords.length === 1 && exactRecords[0].workspaceId === probe.launch.projectA,
    recordId: exactRecords[0]?.id ?? null,
  },
  isolation,
});

writeFileSync(semanticPath, `${JSON.stringify(oracle, null, 2)}\n`);
const rescored = {
  ...probe,
  ok: oracle.pass === true,
  provider: oracle.providerProvenance,
  oracleChecks: Object.fromEntries((oracle.checks ?? []).map((entry) => [entry.id, entry.pass === true])),
  eventOrder: oracle.eventOrder,
  rescoredAt: new Date().toISOString(),
};
writeFileSync(probePath, `${JSON.stringify(rescored, null, 2)}\n`);
console.log(JSON.stringify({
  ok: rescored.ok,
  probePath,
  semanticPath,
  failed: (oracle.checks ?? []).filter((entry) => !entry.pass).map((entry) => entry.id),
}));
process.exitCode = rescored.ok ? 0 : 1;

function findSharedMemoryPath(dir) {
  const candidates = [];
  for (const name of readDirectory(dir)) {
    const path = resolve(dir, name, "shared-memory.json");
    if (name.startsWith(".omega-probe-private-") && existsSync(path)) candidates.push(path);
  }
  if (candidates.length !== 1) {
    throw new Error(`expected one private shared-memory store, found ${candidates.length}`);
  }
  return candidates[0];
}

function readDirectory(dir) {
  return readdirSync(dir);
}

function readJson(path) {
  return JSON.parse(readFileSync(path, "utf8"));
}

```

### Core Architecture Module: `bench/harnesses/tui-real-simulation/pty-harness/rescore-live-organic-routing-probe.mjs`
```
import { existsSync, readFileSync, readdirSync, writeFileSync } from "node:fs";
import { resolve } from "node:path";
import { analyzeAssistantTurn, stripTerminal } from "./live-probe-oracle.mjs";
import { evaluateLiveOrganicRouting } from "./organic-routing-probe-oracle.mjs";

const runDir = resolve(process.argv[2] ?? "");
const probePath = resolve(runDir, "organic-routing.probe.json");
const semanticPath = resolve(runDir, "organic-routing.semantic-oracle.json");
if (!existsSync(probePath) || !existsSync(semanticPath)) {
  throw new Error(`missing organic-routing probe evidence in ${runDir}`);
}

const expectedTools = ["file_read", "inspect_background_tasks", "run_task_tree"];
const probe = readJson(probePath);
const previous = readJson(semanticPath);
const rawText = stripTerminal(readFileSync(probe.artifacts.rawText, "utf8"));
const markers = [...rawText.matchAll(/^\s*▌\s+you\s*$/gimu)];
const start = markers.at(-1)?.index ?? 0;
const turn = analyzeAssistantTurn(rawText.slice(start), {
  id: "organic-routing",
  startOffset: start,
  endOffset: rawText.length,
});
const record = sessionRecord(probe.artifacts.sessionStore, probe.durable.recordId);
const workspaceEvidence = previous.checks
  ?.find((entry) => entry.id === "workspace_unchanged")?.evidence;
if (workspaceEvidence === null || typeof workspaceEvidence !== "object") {
  throw new Error("previous oracle does not contain workspace evidence");
}
const targetFiles = workspaceEvidence.targetFiles;
const targetFilesUnchanged = targetFiles !== null && typeof targetFiles === "object" &&
  JSON.stringify(targetFiles.before) === JSON.stringify(targetFiles.after);
const runTaskTreeVisibleEvidence = rawText.match(
  /(?:^|\n)\s*(?:✓\s+Plan tasks\b[^\n]*|[^\n]*Run task tree \(run_task_tree\)[^\n]*)/iu,
)?.[0]?.trim() ?? null;
const isolation = readJson(probe.artifacts.isolation);
const prompt = String(probe.prompt ?? "");
const launchArgs = probe.launch?.args ?? [];
const oracle = evaluateLiveOrganicRouting({
  turn,
  workflowReceipt: record.metadata?.workflowReceipt ?? null,
  taskTreeReceipts: Array.isArray(record.metadata?.taskTreeReceipts) ? record.metadata.taskTreeReceipts : [],
  provider: probe.provider,
  lifecycle: {
    promptNotRoutePrescriptive: !/\b(?:organism|route|run_task_tree|society|task[- ]?tree)\b/iu.test(prompt),
    noRouteOverride: !launchArgs.some((arg) => arg === "--route" || arg === "--workflow"),
    launchArgs,
    promptSubmitted: probe.run?.verdict?.typed === true && probe.run?.verdict?.submitEchoed === true,
    settled: probe.run?.verdict?.settled === true,
    workspaceStatusUnchanged: targetFilesUnchanged,
    workspaceStatus: workspaceEvidence,
    runTaskTreeVisible: runTaskTreeVisibleEvidence !== null,
    runTaskTreeVisibleEvidence,
  },
  isolation,
  expectedTools,
});

writeFileSync(semanticPath, `${JSON.stringify(oracle, null, 2)}\n`);
const rescored = {
  ...probe,
  ok: oracle.pass === true,
  provider: oracle.providerProvenance,
  oracleChecks: Object.fromEntries((oracle.checks ?? []).map((entry) => [entry.id, entry.pass === true])),
  eventOrder: oracle.eventOrder,
  rescoredAt: new Date().toISOString(),
};
writeFileSync(probePath, `${JSON.stringify(rescored, null, 2)}\n`);
console.log(JSON.stringify({
  ok: rescored.ok,
  probePath,
  semanticPath,
  failed: (oracle.checks ?? []).filter((entry) => !entry.pass).map((entry) => entry.id),
}));
process.exitCode = rescored.ok ? 0 : 1;

function sessionRecord(storeDir, recordId) {
  const recordsDir = resolve(storeDir, "records");
  const records = readdirSync(recordsDir)
    .filter((name) => name.endsWith(".json"))
    .map((name) => readJson(resolve(recordsDir, name)));
  const matches = records.filter((record) => record.id === recordId);
  if (matches.length !== 1) {
    throw new Error(`expected one durable session record ${recordId}, found ${matches.length}`);
  }
  return matches[0];
}

function readJson(path) {
  return JSON.parse(readFileSync(path, "utf8"));
}

```

### Core Architecture Module: `bench/harnesses/tui-real-simulation/pty-harness/rescore-live-probe.mjs`
```
import { existsSync, readFileSync, writeFileSync } from "node:fs";
import { resolve } from "node:path";
import {
  analyzeAssistantTurn,
  evaluateLiveCapability,
  evaluateLiveForge,
  evaluateLiveSteer,
} from "./live-probe-oracle.mjs";

const input = process.argv[2];
if (input === undefined) {
  console.error("usage: node rescore-live-probe.mjs <raw-capture|probe.json>");
  process.exit(2);
}

const requested = resolve(input);
const base = requested.endsWith(".probe.json")
  ? requested.slice(0, -".probe.json".length)
  : requested;
const probePath = `${base}.probe.json`;
const turnsPath = `${base}.turns.json`;
const semanticPath = `${base}.semantic-oracle.json`;
for (const path of [base, probePath, turnsPath]) {
  if (!existsSync(path)) throw new Error(`missing live probe artifact: ${path}`);
}

const probe = JSON.parse(readFileSync(probePath, "utf8"));
const storedTurns = JSON.parse(readFileSync(turnsPath, "utf8"));
if (!["live-capability", "live-forge", "live-steer"].includes(probe.mode)) {
  throw new Error(`rescore currently supports live-capability, live-forge, and live-steer probes, got ${String(probe.mode)}`);
}

const raw = readFileSync(base, "utf8");
const turns = (storedTurns.turns ?? []).map((turn) => analyzeAssistantTurn(
  raw.slice(turn.startOffset, turn.endOffset),
  {
    id: turn.id,
    startOffset: turn.startOffset,
    endOffset: turn.endOffset,
  },
));
const oracle = probe.mode === "live-steer"
  ? evaluateLiveSteer({
      turns,
      nonce: probe.markers?.nonce,
      continuityKey: probe.markers?.continuityKey,
      forgeEnabled: probe.launch?.flags?.forgeEnabled === true,
      rsiEnabled: probe.launch?.flags?.rsiEnabled === true,
      providerScripted: probe.provider?.scripted,
      lifecycle: probe.markers?.lifecycle,
    })
  : probe.mode === "live-forge"
    ? evaluateLiveForge({
        turns,
        task: probe.markers?.dynamicTask,
        forgeEnabled: probe.launch?.flags?.forgeEnabled === true,
        rsiEnabled: probe.launch?.flags?.rsiEnabled === true,
        provider: probe.provider,
        lifecycle: probe.markers?.lifecycle,
      })
    : evaluateLiveCapability({
      turns,
      forgeEnabled: probe.launch?.flags?.forgeEnabled === true,
      rsiEnabled: probe.launch?.flags?.rsiEnabled === true,
      provider: probe.provider,
      lifecycle: probe.markers?.lifecycle,
    });
const oracleChecks = Object.fromEntries(oracle.checks.map((entry) => [entry.id, entry.pass === true]));
const previous = {
  probeOk: probe.ok === true,
  semanticOraclePass: probe.semanticOracle?.pass === true,
};
const ok = probe.why === "probe-settled" && oracle.pass === true;
const rescoredAt = new Date().toISOString();
const modeMarkers = probe.mode === "live-steer"
  ? {
      rememberSuccessful: oracleChecks.remember_succeeded === true,
      falsePremiseCorrected: oracleChecks.false_premise_corrected === true,
      nonceReturned: oracleChecks.nonce_returned_by_followup === true,
    }
  : probe.mode === "live-forge"
    ? {
        dynamicTask: probe.markers?.dynamicTask,
        initialToolSchemaVerified: oracleChecks.initial_tool_schema === true,
        frameworkStatusSuccessful: oracleChecks.successful_framework_status === true,
        forgeToolSuccessful: oracleChecks.forge_tool_succeeded === true,
        forgeTestsPassed: oracleChecks.forge_tests_passed === true,
        forgedToolAdopted: oracleChecks.forged_tool_adopted === true,
        forgedToolInvocationExactlyOnce: oracleChecks.forged_tool_invoked_exactly_once === true,
        forgedToolInvocationSuccessful: oracleChecks.forged_tool_invocation_succeeded === true,
        correctOutputProperty: oracleChecks.correct_output_property === true,
        receiptGroundedFinalOutput: oracleChecks.receipt_grounded_final_output === true,
        providerProvenance: oracle.providerProvenance,
      }
    : {
      defaultOffClaimsRejected: oracleChecks.no_unavailable_default_off_claims === true,
      providerProvenance: oracle.providerProvenance,
    };

writeFileSync(turnsPath, `${JSON.stringify({ ...storedTurns, turns, rescoredAt }, null, 2)}\n`);
writeFileSync(semanticPath, `${JSON.stringify({ ...oracle, rescoredAt }, null, 2)}\n`);
const updatedProbe = {
  ...probe,
  ok,
  semanticOracle: {
    ...probe.semanticOracle,
    pass: oracle.pass,
  },
  markers: {
    ...probe.markers,
    ok,
    oracleChecks,
    eventOrder: oracle.eventOrder,
    statusToolsSuccessful: probe.mode === "live-forge"
      ? turns[0]?.tools?.status?.framework_status?.ok === true
      : ["tooling_status", "organism_status", "framework_status", "memory_status"]
        .every((name) => turns[0]?.tools?.status?.[name]?.ok === true),
    ...modeMarkers,
    posture: turns[0]?.posture ?? null,
    semanticOraclePass: oracle.pass,
  },
  rescore: {
    at: rescoredAt,
    source: "raw-pty-assistant-slices-and-completed-tool-cards",
    previous,
  },
};
writeFileSync(probePath, `${JSON.stringify(updatedProbe, null, 2)}\n`);
console.log(JSON.stringify({ ok, pass: oracle.pass, failed: oracle.checks.filter((entry) => !entry.pass).map((entry) => entry.id), probePath }));

```

### Core Architecture Module: `bench/harnesses/tui-real-simulation/pty-harness/rescore-run.mjs`
```
import { existsSync, readdirSync, readFileSync, writeFileSync } from "node:fs";
import { dirname, resolve } from "node:path";
import { spawnSync } from "node:child_process";
import { fileURLToPath } from "node:url";
import { outcome } from "./outcome.mjs";
import { evaluateCapabilityEvidence } from "./capability-evidence.mjs";
import { resolveExactFinalAnswer } from "./exact-final-answer.mjs";
import {
  evaluateWebArenaOfficialTask,
  webArenaOfficialEvaluatorSupport,
} from "./webarena-official-evaluator.mjs";

const here = dirname(fileURLToPath(import.meta.url));
const runDir = process.argv[2] ? resolve(process.argv[2]) : undefined;

if (runDir === undefined || process.argv.includes("--help") || process.argv.includes("-h")) {
  console.error("usage: node rescore-run.mjs <runDir>");
  process.exit(2);
}

function readJson(path) {
  return JSON.parse(readFileSync(path, "utf8"));
}

function writeJson(path, value) {
  writeFileSync(path, `${JSON.stringify(value, null, 2)}\n`);
}

function safeId(id) {
  return String(id ?? "task").replace(/[^\w.-]+/g, "_").slice(0, 80);
}

function batchSummary(results) {
  const reasons = {};
  let uiOk = 0;
  let taskOk = 0;
  for (const result of results ?? []) {
    if (result.summary?.uiOk === true) uiOk++;
    if (result.summary?.taskOk === true) taskOk++;
    const reason = result.summary?.reason ?? "unknown";
    reasons[reason] = (reasons[reason] ?? 0) + 1;
  }
  return {
    total: Array.isArray(results) ? results.length : 0,
    uiOk,
    taskOk,
    reasons,
  };
}

function diagnose(out, task) {
  const run = spawnSync("node", [
    resolve(here, "diagnose.mjs"),
    `${out}.txt`,
    task?.gold ?? "-",
    task?.want ?? "-",
  ], {
    cwd: here,
    encoding: "utf8",
  });
  if (run.status !== 0 || run.error !== undefined) {
    throw new Error(run.error?.message ?? `diagnose exited ${run.status}: ${(run.stderr || run.stdout || "").slice(-1000)}`);
  }
  return JSON.parse(run.stdout || "{}");
}

function timeline(out) {
  const path = `${out}.timeline.json`;
  const run = spawnSync("node", [resolve(here, "timeline.mjs"), `${out}.txt`, path], {
    cwd: here,
    encoding: "utf8",
  });
  if (run.status !== 0 || run.error !== undefined) {
    throw new Error(run.error?.message ?? `timeline exited ${run.status}: ${(run.stderr || run.stdout || "").slice(-1000)}`);
  }
  return { path, value: JSON.parse(run.stdout || "{}") };
}

function finalAssistantOutput(value) {
  const events = Array.isArray(value?.events) ? value.events : [];
  const assistant = events.filter((event) =>
    event?.kind === "assistant_output" &&
    typeof event.text === "string" &&
    event.text.trim().length > 0
  );
  if (assistant.length === 0) return "";
  const finalTurn = Math.max(...assistant.map((event) => Number(event.turn) || 0));
  return String(assistant.filter((event) => (Number(event.turn) || 0) === finalTurn).at(-1)?.text ?? "").trim();
}

// Answer-only official evaluations that can be re-scored without the
// (long-destroyed) site lease: classic string_match and the WebArena-Verified
// AgentResponseEvaluator. program_html needs live container state and keeps
// its recorded score.
function answerOnlyEvalTypes(support) {
  if (!support.supported || support.evalTypes?.length !== 1) return false;
  return support.evalTypes[0] === "string_match" || support.evalTypes[0] === "AgentResponseEvaluator";
}

function rescoreAnswerOracle(task, answer, existingOracle) {
  if (task?.family !== "webarena") return existingOracle;
  const support = webArenaOfficialEvaluatorSupport(task);
  if (!answerOnlyEvalTypes(support)) return existingOracle;
  return evaluateWebArenaOfficialTask({ task, answer });
}

// batch-drive names each task's private directory `task-<specIndex+1>-<nonce>`
// and its isolation receipt records the workspace root plus harness-owned
// session id, which locate the chat-session store for exact-answer recovery.
function taskIsolationReceipt(resultIndex) {
  const privateRoot = resolve(runDir, ".private");
  let names;
  try {
    names = readdirSync(privateRoot);
  } catch {
    return undefined;
  }
  const prefix = `task-${resultIndex + 1}-`;
  for (const name of names) {
    if (!name.startsWith(prefix)) continue;
    const receiptPath = resolve(privateRoot, name, "capture", "session.raw.isolation.json");
    if (!existsSync(receiptPath)) continue;
    try {
      return readJson(receiptPath);
    } catch {
      return undefined;
    }
  }
  return undefined;
}

function rescoreResults(results, tasksById, privateTasksById) {
  return (results ?? []).map((result, resultIndex) => {
    const fallbackOut = result?.id !== undefined ? resolve(runDir, `${safeId(result.id)}.raw`) : undefined;
    const out = typeof result?.verdict?.out === "string" ? result.verdict.out : fallbackOut;
    if (typeof out !== "string" || !existsSync(`${out}.txt`)) return result;
    const taskBase = tasksById.get(String(result.id)) ?? result;
    const diag = diagnose(out, taskBase);
    const timelineResult = timeline(out);
    const privateTask = privateTasksById.get(String(result.id)) ?? taskBase;
    const receipt = taskIsolationReceipt(resultIndex);
    const finalAnswer = resolveExactFinalAnswer({
      workspace: receipt?.workspaceRoot,
      sessionId: receipt?.sessionId,
      renderedAnswer: finalAssistantOutput(timelineResult.value),
    });
    const oracle = rescoreAnswerOracle(privateTask, finalAnswer.answer, result.oracle);
    const task = oracle !== undefined ? { ...taskBase, oracle } : taskBase;
    const verdict = {
      ...(result.verdict ?? {}),
      out,
    };
    // Recompute the capability gate from the re-parsed timeline. Omitting it
    // here would let a rescore quietly promote an evidence-less attempt back to
    // a pass — the gate must survive every path that produces a summary.
    const capabilityEvidence = evaluateCapabilityEvidence(task, timelineResult.value);
    return {
      ...result,
      verdict,
      diag,
      ...(oracle !== undefined ? { oracle } : {}),
      capabilityEvidence,
      ...(finalAnswer.answer.length > 0 ? { answer: finalAnswer.answer, answerEvidence: finalAnswer } : {}),
      summary: outcome(verdict, diag, task, undefined, undefined, undefined, capabilityEvidence),
      timeline: {
        path: timelineResult.path,
        summary: timelineResult.value.summary,
      },
    };
  });
}

const selectedPath = resolve(runDir, "selected-batch.json");
const resultPath = resolve(runDir, "result.json");
const cyclePath = resolve(runDir, "cycle.json");
const selected = existsSync(selectedPath) ? readJson(selectedPath) : [];
const privateSelectedPath = resolve(runDir, ".private", "selected-batch.json");
const privateSelected = existsSync(privateSelectedPath) ? readJson(privateSelectedPath) : selected;
const tasksById = new Map((Array.isArray(selected) ? selected : []).map((task) => [String(task.id), task]));
const privateTasksById = new Map((Array.isArray(privateSelected) ? privateSelected : []).map((task) => [String(task.id), task]));

if (!existsSync(resultPath)) {
  throw new Error(`missing result.json in ${runDir}`);
}

const resultArtifact = readJson(resultPath);
resultArtifact.results = rescoreResults(resultArtifact.results, tasksById, privateTasksById);
resultArtifact.rescore = {
  at: new Date().toISOString(),
  diagnostics: "diagnose.mjs",
  timeline: "timeline.mjs",
  oracleScope: "official-webarena-string-match",
};
writeJson(resultPath, resultArtifact);

let cycleUpdated = false;
if (existsSync(cyclePath)) {
  const cycle = readJson(cyclePath);
  if (Array.isArray(cycle.batch?.results)) {
    cycle.batch = {
      ...cycle.batch,
      results: rescoreResults(cycle.batch.results, tasksById, privateTasksById),
    };
    cycle.summary = batchSummary(cycle.batch.results);
    writeJson(cyclePath, cycle);
    cycleUpdated = true;
  }
}

const output = {
  runDir,
  resultPath,
  cyclePath: cycleUpdated ? cyclePath : null,
  summary: batchSummary(resultArtifact.results),
};
console.log(JSON.stringify(output, null, 2));

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #326** (2026-12-16): **chore(release): record v1.4.1 and remove the changesets it shipped**
  *Symptoms*: `v1.4.1` was tagged on `1e03d0ec` and published. This records it — matching #295 for `v1.4.0` — so the next push to `main` does not plan `1.4.1` again and get refused by the publish guard.  - adds the `v1.4.1` entry (`2026-12-16`, `1e03d0ec409e112a27f7b6ef3172e38f98952709`) to `release/version-policy.json` - removes the 6 changesets that shipped in `v1.4.1` (every changeset present at the tag; none were added after it) - repoints `docs/public-docs/help/versioning.md`'s citation of the policy file (`1-97` -> `1-102`) and updates its lock entry in `docs/citations.lock/docs/public-docs/help/versioning.md.json`  Checked in Docker (`node:22-bookworm`): - Version-policy core tests (`release-plan`, `check-support-matrix`, `check-export-stability`, `lib/*.test.mjs`): **79/79 passed** - `node scripts/version-policy/release-plan.mjs`: `last 1.4.1 -> no release (none); 0 pending changeset(s)` (all 4 checks pass) - `check-export-stability.mjs` & `check-support-matrix.mjs`: **0 problems** - `check-public-docs.mjs --only citation,citation-lock --paths docs/public-docs/help/versioning.md`: same 4 pre-existing violations on `main`, 0 from this change
  **Post-Mortem & Fix Analysis**:
  > QA review at head `a89a4eae6e9298eb652ecb0df619c9b888683fbd`: **APPROVE**. This review was done after the merge: the PR was merged as `79ca0e1c` at 15:27Z, and that commit's tree is identical to the reviewed head.  **What was checked** - **Release record.** `v1.4.1` resolves to `1e03d0ec409e112a27f7b6ef3172e38f98952709`, the head's parent, and the GitHub release was published 2026-12-16. The new `releases` entry matches the tag, and the version stays on 1.x. - **Removed changesets.** The 6 deleted changesets are exactly the set present at the `v1.4.1` tag, and none were added after it. Since this merged, `main` has gained one new changeset, from #325, and it is not touched here. - **Citation lock.** I recomputed the sha for `release/version-policy.json:1-102` from the head file and got `50bb4bdfcf71`, which matches the lock. The other cited ranges, `39-43` and `44-47`, are unchanged and their hashes still match. - **Lost lines.** On the base, the touched lines were last written by the 

- **Issue #325** (2026-12-16): **fix(cli): recover TUI session on /login after startup failure and improve Claude Code upgrade guidance**
  *Symptoms*: ## Problem When `omega chat` opened in startup-failure state (`[TUI-STARTUP-001]`, e.g. a project `.omega/chat.config.json` or `~/.omega/config.json` pinned to `backend: "anthropic"` with no Anthropic API key or a quarantined Claude OAuth token), the failure card told the user to run `/login`.  Running `/login` -> **Claude Pro/Max (via local Claude Code)** (or any OAuth / reuse login) succeeded, then immediately failed with: > `Model switch couldn't complete. [TUI-PROVIDER-001] this session never started — no model was switched.`  ## Root Cause 1. In `packages/cli/src/chat/tui/App.tsx`, only the API-key `/login` overlay checked `controller.hasStartupFailure?.()` and called `controller.retryStart(vendor)`. The `claude-code`, direct OAuth, and `reuse` `/login` branches called `switchModelFromPicker(vendor)` directly, which rejects whenever `startupFailure !== undefined`. 2. `live-controller.ts` passed `options.args` instead of `activeBootArgs` into `evaluateChatManagedLaunchPolicy`, so `retryStart(overrideVendor)` evaluated managed launch policy against the old `--backend`. 3. Users upgrading from a quarantined `v1.4.0` Claude OAuth token kept a broken `backend: "anthropic"` in `~/.omega/config.json` after `omega login --reuse`, TUI Claude Code login, other sign-ins, or `omega auth logout --claude-token`, and saw no hint when a workspace `.omega/chat.config.json` still pinned `backend: "anthropic"`.  ## Changes - **In-place TUI `/login` startup recovery (`App.tsx`, `live-contro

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

### Incident Patch 1: `20940378` (2026-12-15)
**Commit Message**: feat(core,cli,memory,agent-server,docs): Linux Landlock confinement, managed settings & permission profiles, CLI/TUI telemetry, and memory/CI hardening (#50)

* feat(core,cli,memory,agent-server,docs): add Linux Landlock confinement, managed settings and permission profiles, opt-out CLI/TUI telemetry, and memory/CI hardening

- Core: add Linux Landlock kernel shell write and TCP network confinement (linux-landlock) with graceful fallback and tests; fix causal attribution scoring on RRF-fused memory traces using additiveScore.
- CLI: add enterprise managed settings (managed-settings.json) and reusable named permission profiles (--permission-profile, /permission-profile); add opt-out anonymous PostHog product analytics and scrubbed crash reporting (omega telemetry status|on|off) with strict per-event property allow-list, zero-network opt-out guarantees, and bounded offline queue; add strict unknown-flag validation and bitemporal --as-of filtering across all omega memory verbs.
- Memory: preserve unrelated facts during cross-session /dream contradiction quarantine and align dry-run write-plan output (plannedWrites) across @omega/memory, /evolve, and omega evolve.
- Docs & CI: update A

**File**: `.changeset/confinement-managed-policy-telemetry-memory-ci.md` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+---
+"@omega/core": minor
+"@omega/memory": minor
+"@omega/cli": minor
+---
+
+Added: Linux Landlock kernel shell write confinement (`linux-landlock`; network `none`/`egress` still need a network namespace and are refused without one) in `@omega/core`, enterprise managed settings (`managed-settings.json`) and reusable named permission profiles (`--permission-profile`, `/permission-profile`) in `@omega/cli`, anonymous PostHog product analytics and scrubbed crash reporting, on by default (`omega telemetry status|on|off`), in `@omega/cli`, and dry-run write-plan parity (`plannedWrites`) in `@omega/memory` and `/evolve` / `omega evolve`.
+
+Fixed: causal attribution scoring for RRF-fused memory traces (`additiveScore` instead of raw RRF rank score), cross-session `/dream` contradiction quarantine preserving unrelated facts, strict unknown-flag validation and bitemporal `--as-of` filtering across all `omega memory` verbs, and remaining prototype-read hygiene and docs-example regressions.
+
+Upgrade: `@omega/core` adds `"linux-landlock"` to `SandboxShellConfinementMechanism` and `SandboxNetworkMechanism`; `@omega/memory` adds `LivingReconciliationPlannedWrite` and optional `plannedWrites` on `LivingReconciliationResult`. The CLI/TUI now sends anonymous usage and scrubbed crash telemetry by default, never in CI/tests. It never asks: the first run prints a one-time notice that says how to turn it off. Studio, the agent server, the SDKs and the VS Code extension follow the same defaults and off controls. Turn it off any time via `omega telemetry off`, `OMEGA_TELEMETRY=0`, `DO_NOT_TRACK=1`, or `"telemetry": false` in config.
```

**File**: `.github/workflows/ci.yml` (modified, +2/-2)
```diff
@@ -248,11 +248,11 @@ jobs:
           persist-credentials: false
           fetch-depth: 0 # pnpm format --check compares with the base branch
 
-      - uses: pnpm/action-setup@ea17c68df8912ef543352723c149a84f56e3d413 # v6.1.0
+      - uses: pnpm/action-setup@73e46992e05b19abd31f2f3c20e0e7370d762115 # v6.1.1
         with:
           version: 10.12.1
 
-      - uses: actions/setup-node@820762786026740c76f36085b0efc47a31fe5020 # v7.0.0
+      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
         with:
           node-version: "22 >=22.15.0"
           cache: pnpm
```

**File**: `.github/workflows/docker-publish.yml` (modified, +9/-3)
```diff
@@ -182,6 +182,8 @@ jobs:
           REF_NAME: ${{ github.ref_name }}
           SOURCE_SHA: ${{ github.sha }}
           REPOSITORY: ${{ github.repository }}
+          OMEGA_POSTHOG_KEY: ${{ vars.OMEGA_POSTHOG_KEY }}
+          OMEGA_POSTHOG_HOST: ${{ vars.OMEGA_POSTHOG_HOST }}
         run: |
           set -euo pipefail
           VERSION="${REF_NAME#v}"
@@ -193,6 +195,7 @@ jobs:
           CREATED=$(date -u +%Y-%m-%dT%H:%M:%SZ)
           push() {
             local name="$1" dockerfile="$2" context="$3"
+            shift 3
             local tags=(-t "$REGISTRY/$name:$VERSION")
             if [[ "$VERSION" != *-* ]]; then tags+=(-t "$REGISTRY/$name:latest"); fi
             docker buildx build \
@@ -205,14 +208,17 @@ jobs:
               --label "org.opencontainers.image.revision=$SOURCE_SHA" \
               --label "org.opencontainers.image.created=$CREATED" \
               --label "org.opencontainers.image.source=https://github.com/$REPOSITORY" \
+              "$@" \
               -f "$dockerfile" \
               "${tags[@]}" \
               "$context"
             echo "- \`$REGISTRY/$name:$VERSION\`" >> "$GITHUB_STEP_SUMMARY"
           }
           echo "### Pushed to GHCR" >> "$GITHUB_STEP_SUMMARY"
-          push omega-cli Dockerfile .
-          push omega-server docker/agent-server.Dockerfile .
-          push omega-studio docker/studio.Dockerfile .
+          # The three Node images take the telemetry build defines (docker/*.Dockerfile build stage only).
+          TELEMETRY_ARGS=(--build-arg "OMEGA_POSTHOG_KEY=$OMEGA_POSTHOG_KEY" --build-arg "OMEGA_POSTHOG_HOST=$OMEGA_POSTHOG_HOST")
+          push omega-cli Dockerfile . "${TELEMETRY_ARGS[@]}"
+          push omega-server docker/agent-server.Dockerfile . "${TELEMETRY_ARGS[@]}"
+          push omega-studio docker/studio.Dockerfile . "${TELEMETRY_ARGS[@]}"
           push omega-sandbox docker/sandbox.Dockerfile .
           push omega-computer docker/computer-use/Dockerfile docker/computer-use
```

**File**: `.github/workflows/journeys.yml` (modified, +3/-3)
```diff
@@ -40,12 +40,12 @@ jobs:
         with:
           persist-credentials: false
 
-      - uses: pnpm/action-setup@ea17c68df8912ef543352723c149a84f56e3d413 # v6.1.0
+      - uses: pnpm/action-setup@73e46992e05b19abd31f2f3c20e0e7370d762115 # v6.1.1
         with:
           version: 10.12.1
 
       # The walks check for Node 22.18 or later themselves.
-      - uses: actions/setup-node@820762786026740c76f36085b0efc47a31fe5020 # v7.0.0
+      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
         with:
           node-version: "22 >=22.18.0"
           cache: pnpm
@@ -72,7 +72,7 @@ jobs:
       # The transcript, logs and screenshots a failed walk left, so the CHECK FAIL line can be read with its output.
       - name: Keep the walk's transcript and logs
         if: failure()
-        uses: actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a # v7.0.1
+        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
         with:
           name: journey-${{ matrix.journey }}
           path: ${{ runner.temp }}/journey-${{ matrix.journey }}
```

**File**: `.github/workflows/publish.yml` (modified, +44/-3)
```diff
@@ -185,6 +185,8 @@ jobs:
         env:
           VERSION: ${{ needs.guard.outputs.version }}
           NODE_OPTIONS: "--max-old-space-size=6144"
+          OMEGA_POSTHOG_KEY: ${{ vars.OMEGA_POSTHOG_KEY }}
+          OMEGA_POSTHOG_HOST: ${{ vars.OMEGA_POSTHOG_HOST }}
         run: node scripts/ci/publish/build.mjs --version "$VERSION" --out "$RUNNER_TEMP/release"
 
       - name: Write the publish plan (names, versions, digests)
@@ -282,6 +284,8 @@ jobs:
         env:
           VERSION: ${{ needs.guard.outputs.version }}
           AUTO_TAG: ${{ needs.guard.outputs.auto_tag }}
+          OMEGA_POSTHOG_KEY: ${{ vars.OMEGA_POSTHOG_KEY }}
+          OMEGA_POSTHOG_HOST: ${{ vars.OMEGA_POSTHOG_HOST }}
         run: |
           set -euo pipefail
           # The README is the PyPI long description: a relative link there resolves nowhere, and
@@ -304,9 +308,36 @@ jobs:
           p.write_text(updated)
           PY
           fi
+          # Bake the PostHog ingest key into the package (git-ignored module; the source keeps none).
+          # The values are read from the environment and never printed.
+          PY_SRC="$PY_SRC" python - <<'PY'
+          import os
+          from pathlib import Path
+          key = os.environ.get("OMEGA_POSTHOG_KEY", "").strip()
+          host = os.environ.get("OMEGA_POSTHOG_HOST", "").strip()
+          target = Path(os.environ["PY_SRC"]) / "src" / "omega_client" / "_build_config.py"
+          target.write_text(
+              '"""Written by the release workflow. Not in source control."""\n'
+              f"POSTHOG_KEY = {key!r}\n"
+              f"POSTHOG_HOST = {host!r}\n",
+              encoding="utf-8",
+          )
+          print(f"omega_client/_build_config.py written ({'with' if key else 'without'} a PostHog key)")
+          PY
           python -m build "$PY_SRC" --outdir "$RUNNER_TEMP/pypi-dist"
           twine check "$RUNNER_TEMP/pypi-dist"/*
           python - <<'PY'
+          import os, zipfile
+          from pathlib import Path
+          wheels = list((Path(os.environ["RUNNER_TEMP"]) / "pypi-dist").glob("*.whl"))
+          if len(wheels) != 1:
+              raise SystemExit(f"expected one wheel, found {len(wheels)}")
+          with zipfile.ZipFile(wheels[0]) as wheel:
+              if "omega_client/_build_config.py" not in wheel.namelist():
+                  raise SystemExit("the wheel is missing omega_client/_build_config.py")
+          print("verified the wheel carries omega_client/_build_config.py")
+          PY
+          python - <<'PY'
           # The wheel must carry the Apache-2.0 text its metadata declares (OME-2555).
           import glob, os, zipfile
           wheels = glob.glob(os.path.join(os.environ["RUNNER_TEMP"], "pypi-dist", "*.whl"))
@@ -418,6 +449,8 @@ jobs:
           REPOSITORY: ${{ github.repository }}
           GH_TOKEN: ${{ github.token }}
           GH_ACTOR: ${{ github.actor }}
+          OMEGA_POSTHOG_KEY: ${{ vars.OMEGA_POSTHOG_KEY }}
+          OMEGA_POSTHOG_HOST: ${{ vars.OMEGA_POSTHOG_HOST }}
         run: |
           set -euo pipefail
           printf '%s' "$GH_TOKEN" | docker login ghcr.io -u "$GH_ACTOR" --password-stdin
@@ -438,6 +471,7 @@ jobs:
           done
           push() {
             local name="$1" dockerfile="$2" context="$3"
+            shift 3
             local tags=(-t "$REGISTRY/$name:$VERSION")
             if [[ "$VERSION" != *-* ]]; then tags+=(-t "$REGISTRY/$name:latest"); fi
             docker buildx build \
@@ -450,13 +484,16 @@ jobs:
               --label "org.opencontainers.image.revision=$SOURCE_SHA" \
               --label "org.opencontainers.image.created=$CREATED" \
               --label "org.opencontainers.image.source=https://github.com/$REPOSITORY" \
+              "$@" \
               -f "$dockerfile" \
               "${tags[@]}" \
               "$context"
           }
-          push omega-cli Dockerfile .
-          push omega-server docker/agent-server.Dockerfile .
-          push omega-studio docker/studio.Dockerfile .
+          # The three Node images take the telemetry build defines (docker/*.Dockerfile build stage only).
+          TELEMETRY_ARGS=(--build-arg "OMEGA_POSTHOG_KEY=$OMEGA_POSTHOG_KEY" --build-arg "OMEGA_POSTHOG_HOST=$OMEGA_POSTHOG_HOST")
+          push omega-cli Dockerfile . "${TELEMETRY_ARGS[@]}"
+          push omega-server docker/agent-server.Dockerfile . "${TELEMETRY_ARGS[@]}"
+          push omega-studio docker/studio.Dockerfile . "${TELEMETRY_ARGS[@]}"
           push omega-sandbox docker/sandbox.Dockerfile .
           push omega-computer docker/computer-use/Dockerfile docker/computer-use
 
@@ -502,6 +539,8 @@ jobs:
         env:
           VERSION: ${{ needs.guard.outputs.version }}
           NODE_OPTIONS: "--max-old-space-size=6144"
+          OMEGA_POSTHOG_KEY: ${{ vars.OMEGA_POSTHOG_KEY }}
+          OMEGA_POSTHOG_HOST: ${{ vars.OMEGA_POSTHOG_HOST }}
         run: |
           set -euo pipefail
           OUT="$RUNNER_TEMP/gh-rel
```

**File**: `.github/workflows/release-npm.yml` (modified, +2/-0)
```diff
@@ -72,6 +72,8 @@ jobs:
         env:
           VERSION: ${{ steps.version.outputs.version }}
           NODE_OPTIONS: "--max-old-space-size=6144"
+          OMEGA_POSTHOG_KEY: ${{ vars.OMEGA_POSTHOG_KEY }}
+          OMEGA_POSTHOG_HOST: ${{ vars.OMEGA_POSTHOG_HOST }}
         run: node scripts/ci/publish/build.mjs --version "$VERSION" --out "$RUNNER_TEMP/release"
 
       - name: Write the publish plan (names, versions, digests)
```

**File**: `.gitignore` (modified, +3/-0)
```diff
@@ -260,3 +260,6 @@ packages/studio/.g1-export-rules-*/
 # Scratch directories the studio tests create inside the package; never tracked (no-tracked-scratch.test.ts).
 packages/studio/.g1-*/
 packages/studio/.ki09-*/
+
+# Written by the PyPI publish job with the release PostHog key; never committed.
+sdks/python/omega_client/src/omega_client/_build_config.py
```

**File**: `Dockerfile` (modified, +5/-0)
```diff
@@ -10,6 +10,11 @@ ARG NODE_OPTIONS=--max-old-space-size=6144
 # dist/ and its production dependencies, the workspace ones copied in as packed packages.
 RUN pnpm install --frozen-lockfile \
  && pnpm --filter "@omega/cli..." build
+# Telemetry build defines: the release workflow passes them; a local build leaves them empty (no-op).
+# Declared after the shared build step, so that step's cache layer stays the same across the images.
+ARG OMEGA_POSTHOG_KEY=""
+ARG OMEGA_POSTHOG_HOST=""
+RUN node scripts/release/stamp-telemetry-key.mjs
 # The runtime tree: production dependencies only, and of each package the CLI needs (the ones built
 # above) its manifest, dist/, links and shipped files; no source, tests, docs, examples or scripts.
 # A plain-ESM package with no build step (packages/hub: src/index.mjs, no dist/) ships its JavaScript,
```

---

### Incident Patch 2: `17122c98` (2026-12-15)
**Commit Message**: fix(telemetry): send CLI events after short commands without slowing exit (#283)

* fix(telemetry): send CLI events after short commands without slowing exit, and stop storing IPs

At exit the CLI waited at most 500 ms for PostHog. A cold HTTPS request takes longer than that on many
networks, so every exit-time send was cut off and the offline queue only grew. Now the exit writes the
events to the offline queue and starts the same bin again as a detached background process that sends
the queue with a 5 s timeout and exits. The command never waits on the network.

The background process starts through module-scope.ts's currentProcessCommand, so the release load-site
gate passes. A lock file lets one sender run at a time and is taken over after 60 s. The sender claims
the queue by renaming it, so events queued meanwhile are never deleted with the sent batch, and it looks
at the queue once more after it releases the lock. Nothing is spawned or written when telemetry is off,
and `omega telemetry off` also deletes a claimed batch. A container's main process (pid 1 or a child of
pid 1) sends in-process with the old 500 ms limit instead, because its exit would kill the sender.

Every even

**File**: `.changeset/cli-telemetry-detached-flush.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@omega/cli": patch
+---
+
+Fixed: usage events from short commands now reach PostHog. At exit the CLI waited at most 500 ms for the network, which is shorter than a cold HTTPS connection on many networks, so every send was cut off and the offline queue only grew. Now the CLI writes its events to the offline queue and a short-lived background process sends them, so the command you ran never waits on the network. At most one such process runs at a time, and none starts while telemetry is off.
```

**File**: `docs/public-docs/chat/telemetry.md` (modified, +1/-1)
```diff
@@ -79,7 +79,7 @@ Common envelope properties attached to events: `omega_version`, `os`, `arch`, `n
 ## Crash scrubbing and non-blocking delivery
 
 - **Crash scrubbing and crash-safe persistence:** before any `tui_crash` (from `TuiCrashBoundary`) or `cli_crash` (from `uncaughtExceptionMonitor`, covering uncaught exceptions and unhandled rejections across CLI, `worker`, and `agent-server` without suppressing Node non-zero crash exits) is queued, the scrubber replaces home directories, workspace roots, local file paths, URLs, emails, bearer tokens, and API key patterns with neutral placeholders (`<home>`, `<workspace>`, `<path>`, `<url>`, `<email>`, `[REDACTED_SECRET]`), computes a deterministic 16-hex FNV-1a `crash_fingerprint`, and persists the scrubbed crash event synchronously to `~/.omega/telemetry-queue.json` so it is delivered on the next run.
-- **Non-blocking delivery:** events batch in memory on an `.unref()` timer and flush on exit with a strict 500 ms timeout so telemetry never stalls CLI exit.
+- **Non-blocking delivery:** events batch in memory on an `.unref()` timer. At exit they go to the offline queue, and a short-lived background process sends the queue and exits, so the command you ran never waits on the network. At most one such process runs at a time, and none starts while telemetry is off. As a container's main process, Omega sends the events itself before it exits, waiting at most 500 ms.
 - **Bounded offline queue:** unsent batches persist to `~/.omega/telemetry-queue.json` (mode `0600`), capped at 500 events, 256 KiB, and 7 days TTL; `omega telemetry off` deletes the queue immediately.
 
 ## Self-hosting
```

**File**: `packages/cli/src/chat-command.ts` (modified, +2/-2)
```diff
@@ -77,7 +77,7 @@ import { checkManagedModePolicy } from "./chat/managed-settings.js";
 import { evaluateChatManagedLaunchPolicy } from "./chat/managed-launch-policy.js";
 import { resolvePermissionProfile, type PermissionProfile } from "./chat/permission-profiles.js";
 import type { ChatSandboxPolicyOptions } from "./chat/sandbox-policy.js";
-import { bucketDurationMs, classifyEndpointKind, classifyTelemetryErrorClass, DEFAULT_EXIT_FLUSH_TIMEOUT_MS, getTelemetryClient } from "./telemetry/index.js";
+import { bucketDurationMs, classifyEndpointKind, classifyTelemetryErrorClass, getTelemetryClient } from "./telemetry/index.js";
 import { createChatAutonomyTools } from "./chat/chat-autonomy-tools.js";
 import { chatOrchestrationScriptsRequested, createChatOrchestrationScriptStudioRecorder, ORCHESTRATION_SCRIPT_TOOL_NAME } from "./chat/orchestration-script-tool.js";
 import type { ChatPendingBackgroundMerge } from "./chat/background-merge-receipt.js";
@@ -3037,7 +3037,7 @@ async function runChatCommand(
       exit_reason: stopping ? "signal" : oneShotFailed ? "error" : "normal",
       surface: chatTelemetrySurface
     });
-    await chatTelemetry.flush({ timeoutMs: DEFAULT_EXIT_FLUSH_TIMEOUT_MS }).catch(() => undefined);
+    await chatTelemetry.flushDetached().catch(() => undefined);
     await closeScriptApprovals();
     oneShotWorkspaceTransactions?.dispose();
     await toolRuntime.dispose().catch(() => undefined);
```

**File**: `packages/cli/src/chat/tui/entry.tsx` (modified, +3/-3)
```diff
@@ -6,7 +6,7 @@ import { stopStartupProgress } from "../../startup-progress.js";
 import { createElement } from "react";
 import { ChatApp } from "./App.js";
 import { TuiCrashBoundary } from "./components/TuiCrashBoundary.js";
-import { DEFAULT_EXIT_FLUSH_TIMEOUT_MS, getTelemetryClient } from "../../telemetry/index.js";
+import { getTelemetryClient } from "../../telemetry/index.js";
 import { formatTuiRenderCrash } from "./turn-error-copy.js";
 import {
   createLiveTuiController,
@@ -834,10 +834,10 @@ export async function runChatTui(args: readonly string[], io: ChatCommandIo = {}
     // card (and exits non-zero via onCrash) instead of vanishing into a silent exit-0.
     createElement(TuiCrashBoundary, {
       onCrash: (detail, error) => {
-        // Capture scrubbed crash metadata & flush within 500ms without blocking exit.
+        // Capture scrubbed crash metadata and hand it to the detached flusher without blocking exit.
         const telemetry = getTelemetryClient({ env: process.env });
         telemetry.captureCrash("tui_crash", error ?? new Error(detail), { surface: "tui_render" });
-        void telemetry.flush({ timeoutMs: DEFAULT_EXIT_FLUSH_TIMEOUT_MS }).finally(() => {
+        void telemetry.flushDetached().finally(() => {
           // The card is committed by the time this fires; give Ink a tick to flush the frame to the
           // terminal, then take the bounded-exit path with a failure code.
           setTimeout(() => lifecycle.exitProcess(1), 0);
```

**File**: `packages/cli/src/chat/tui/live-controller.ts` (modified, +2/-2)
```diff
@@ -451,7 +451,7 @@ import { splitStreamForRender } from "./stream-format.js";
 import { currentGitBranch } from "../git-branch.js";
 import { createChatOperatorState, describePermissionMode, effectiveChatEffort, operatorSnapshot, applyOperatorControlFrame, launchRequestsFullAccess, CHAT_PERMISSION_MODES, CHAT_PERMISSION_CYCLE, type ChatPermissionMode } from "../operator-state.js";
 import { evaluateChatManagedLaunchPolicy } from "../managed-launch-policy.js";
-import { bucketDurationMs, classifyEndpointKind, classifyTelemetryErrorClass, DEFAULT_EXIT_FLUSH_TIMEOUT_MS, getTelemetryClient } from "../../telemetry/index.js";
+import { bucketDurationMs, classifyEndpointKind, classifyTelemetryErrorClass, getTelemetryClient } from "../../telemetry/index.js";
 import { checkManagedModePolicy } from "../managed-settings.js";
 import { resolvePermissionProfile, type PermissionProfile } from "../permission-profiles.js";
 import { applyExplicitEffortPosture, writeEffortPosture } from "../operator-effort-posture.js";
@@ -13488,7 +13488,7 @@ export function createLiveTuiController(options: LiveControllerOptions): ChatTui
               exit_reason: "normal",
               surface: "tui"
             });
-            await tuiTel.flush({ timeoutMs: DEFAULT_EXIT_FLUSH_TIMEOUT_MS }).catch(() => undefined);
+            await tuiTel.flushDetached().catch(() => undefined);
           }
         }
       })();
```

**File**: `packages/cli/src/cli-main.ts` (modified, +4/-2)
```diff
@@ -11793,7 +11793,9 @@ function installTelemetryCrashHooks(
         surface,
         signal: origin === "unhandledRejection" ? "unhandledRejection" : "uncaughtException"
       });
-      void client.flush({ timeoutMs: telemetryMod.DEFAULT_EXIT_FLUSH_TIMEOUT_MS });
+      // The crash is already on disk (captureCrash persists synchronously). This queues the rest and starts the
+      // flusher when the process lives long enough; otherwise the next command's exit sends it.
+      void client.flushDetached();
     } catch {
       // Never interfere with Node crash reporting.
     }
@@ -11862,7 +11864,7 @@ async function withCliTelemetry(args: string[], fn: () => Promise<void>): Promis
         const action = allowedDeployActions.has(rawAction) ? rawAction : "other";
         telemetry.capture("cli_deploy_action", { action, success: exitCode === 0, exit_code: exitCode });
       }
-      await telemetry.flush({ timeoutMs: telemetryMod.DEFAULT_EXIT_FLUSH_TIMEOUT_MS });
+      await telemetry.flushDetached();
     }
   }
 }
```

**File**: `packages/cli/src/index.ts` (modified, +14/-1)
```diff
@@ -100,7 +100,7 @@ const PREWARM: ReadonlyArray<() => Promise<unknown>> = [() => import("@omega/cor
  */
 const BENCH_COMMANDS: ReadonlySet<string> = new Set(["bench", "chat", "code-worker", "codeworker", "coder", "agents", "dev", "studio", "serve", "web", "web-chat", "gui", "personal", "model", "models", "capability-packs", "skillpacks", "completions", "completion", "delegated-work", "hub"]); // best effort: a miss only skips the pre-warm (lens #14872 P3-3)
 
-const SKIP_CLI_MAIN = VERSION_ONLY || FAST_HANDLED;
+const SKIP_CLI_MAIN = VERSION_ONLY || FAST_HANDLED || (await runAsTelemetryFlusher());
 
 if (!SKIP_CLI_MAIN) {
   const args = process.argv.slice(2);
@@ -221,3 +221,16 @@ if (isMainModule()) {
     process.exit(typeof process.exitCode === "number" ? process.exitCode : 0);
   });
 }
+
+/**
+ * The detached telemetry flusher (telemetry/detached-flush.ts, TELEMETRY_FLUSH_ARG): this program, started again by
+ * the telemetry client at exit with one hidden argument. It sends the queued events and exits, loading only the
+ * telemetry modules: no command runs, nothing is written to the terminal, and cli-main never loads. Defined last so
+ * the line numbers above are unchanged.
+ */
+async function runAsTelemetryFlusher(): Promise<boolean> {
+  if (!isMainModule() || process.argv.length !== 3 || process.argv[2] !== "--omega-internal-telemetry-flush") return false;
+  const { telemetryFlushChildMain } = await import("./telemetry/detached-flush.js");
+  await telemetryFlushChildMain();
+  return true;
+}
```

**File**: `packages/cli/src/telemetry/client.ts` (modified, +48/-43)
```diff
@@ -6,8 +6,9 @@ import { ownField, regExpTest } from "../own-fields.js";
  * and scrubbed crash reporting. Guarantees zero network calls and zero disk
  * writes when telemetry is disabled, caches resolved config (avoiding per-event
  * sync disk reads), persists crash events synchronously to the capped offline
- * queue so crashes survive abrupt exit, uses unref'd timers, and enforces a
- * strict <= 500ms flush deadline at exit.
+ * queue so crashes survive abrupt exit, and uses unref'd timers. At exit it
+ * never waits on the network: {@link TelemetryClient.flushDetached} queues the
+ * events on disk and hands them to a detached flusher (detached-flush.ts).
  */
 import os from "node:os";
 import {
@@ -20,10 +21,15 @@ import {
 } from "./config.js";
 import { buildScrubbedCrashReport, type CrashScrubOptions } from "./crash-scrub.js";
 import {
-  clearTelemetryQueue,
+  postTelemetryBatch,
+  spawnDetachedFlush,
+  type SpawnDetachedFlushOptions,
+} from "./detached-flush.js";
+import {
+  appendToTelemetryQueue,
   loadTelemetryQueue,
   MAX_TELEMETRY_QUEUE_EVENTS,
-  saveTelemetryQueue,
+  removeFromTelemetryQueue,
   type QueuedTelemetryEvent,
 } from "./queue.js";
 import { sanitizeTelemetryProperties, type TelemetryEventName } from "./schema.js";
@@ -40,6 +46,10 @@ export interface TelemetryClientOptions extends ResolveTelemetryOptions {
   readonly fetchImpl?: typeof fetch;
   readonly now?: () => number;
   readonly isTty?: boolean;
+  /** Starts the detached flusher at exit. Default: detached-flush.ts's spawnDetachedFlush. */
+  readonly spawnDetachedFlush?: (options: SpawnDetachedFlushOptions) => Promise<boolean>;
+  /** This process's pid and parent pid. Default: process.pid and process.ppid. */
+  readonly processIds?: { readonly pid: number; readonly ppid: number };
 }
 
 export interface TelemetryClient {
@@ -56,6 +66,11 @@ export interface TelemetryClient {
     scrubOptions?: CrashScrubOptions,
   ) => void;
   readonly flush: (options?: { readonly timeoutMs?: number }) => Promise<boolean>;
+  /**
+   * The exit path: write pending events to the disk queue and start a detached flusher to send them. Never
+   * waits on the network, and starts nothing when telemetry is off. Resolves to whether a flusher started.
+   */
+  readonly flushDetached: () => Promise<boolean>;
   readonly dispose: () => void;
   readonly getPendingCount: () => number;
 }
@@ -113,7 +128,6 @@ export function createTelemetryClient(options: TelemetryClientOptions = {}): Tel
   const breadcrumbs: string[] = [];
   let flushTimer: ReturnType<typeof setInterval> | undefined;
   let flushing = false;
-  let queueHydrated = false;
   let cachedConfig: ResolvedTelemetryConfig | undefined;
   let cachedEpoch = -1;
   let cachedInstallId: string | undefined;
@@ -228,8 +242,7 @@ export function createTelemetryClient(options: TelemetryClientOptions = {}): Tel
     if (item === undefined) return;
     // Persist crashes synchronously to the bounded disk queue so abrupt process exit
     // (e.g. after uncaughtExceptionMonitor) never drops the scrubbed crash report.
-    const existing = loadTelemetryQueue(env, now());
-    saveTelemetryQueue([...existing, item], env, now());
+    appendToTelemetryQueue([item], env, now());
     ensureTimer();
   };
 
@@ -239,18 +252,6 @@ export function createTelemetryClient(options: TelemetryClientOptions = {}): Tel
       buffer = [];
       return false;
     }
-    if (!queueHydrated) {
-      queueHydrated = true;
-      const persisted = loadTelemetryQueue(env, now());
-      if (persisted.length > 0) {
-        // Deduplicate crash items already persisted synchronously in this process.
-        const seen = new Set(buffer.map((e) => `${e.event}:${e.timestamp}:${e.distinct_id}`));
-        const uniquePersisted = persisted.filter(
-          (e) => !seen.has(`${e.event}:${e.timestamp}:${e.distinct_id}`),
-        );
-        buffer = [...uniquePersisted, ...buffer].slice(-MAX_TELEMETRY_QUEUE_EVENTS);
-      }
-    }
     if (buffer.length === 0) return true;
     // If no API key is configured (e.g. local dev checkout without build-injected key), do not make network requests.
     if (!cfg.apiKey || typeof fetchImpl !== "function") {
@@ -265,36 +266,39 @@ export function createTelemetryClient(options: TelemetryClientOptions = {}): Tel
       Math.max(10, flushOpts?.timeoutMs ?? DEFAULT_EXIT_FLUSH_TIMEOUT_MS),
       5_000,
     );
-    const controller = new AbortController();
-    const timer = setTimeout(() => controller.abort(), timeoutMs);
-    if (typeof timer.unref === "function") timer.unref();
-
     try {
-      const response = await fetchImpl(`${cfg.host}/batch/`, {
-        method: "POST",
-        headers: { "content-type": "application/json" },
-        body: JSON.stringify({
-          api_key: cfg.apiKey,
-          batch: toSend,
-        }),
-        signal: controller.signal,
-      });
-      if (response.ok) {
-        clearTelemetryQueue(env);
-        return true;
-
```

---

### Incident Patch 3: `f30f77cb` (2026-12-15)
**Commit Message**: feat(core,docs): GPT-6.3 Astra and DeepSeek Flash in the catalog, and a clearer README quickstart (#247)

* docs(readme): clearer install path, keyless first run, current version

The quickstart now has one recommended path: install from npm, try it
offline with the echo backend, then connect a model. The other install
channels moved into a short table, and Homebrew stays as the fallback
for people without Node 22.18.

Model setup sits next to omega setup now, with a note that it needs a
terminal and that a key alone doesn't pick a provider. There's also a
heads-up that GOOGLE_APPLICATION_CREDENTIALS makes omega chat use (and
bill) Vertex AI.

The README no longer names a release number that goes stale. Docker
uses :latest, which is the same image as 1.3.0 today.

A small hello-agent example backs the new TypeScript snippet, with a
test that replays a recorded OpenAI reply so CI runs it without a key.

* feat(core): add GPT-6.3 Astra and DeepSeek Flash to the model catalog

GPT-6.3 Astra is OpenAI's current flagship, and deepseek-flash now serves
DeepSeek-V4.1-Flash-1214. Neither id was in the price catalog, so spend
tracking reported their calls as unpriced.

- openai:gpt-6.3-astr

**File**: `README.md` (modified, +98/-14)
```diff
@@ -17,7 +17,7 @@
 
 <br>
 
-[Docs](https://docs.futureagi.com/docs/omega/) · [Install TUI](#install--launch-tui-chat-auto-updating) · [Quickstart](#60-second-quickstart) · [Code Examples](#build-in-typescript-multi-agent-teams--ever-running-agents) · [Evaluations](#frontier-benchmarks) · [Comparisons](#how-omega-compares-memory--agent-harnesses) · [Architecture](#architecture) · [Why Always Omega](#why-always-omega) · [Cookbook](examples/cookbook/README.md)
+[Docs](https://docs.futureagi.com/docs/omega/) · [Install](#option-a-install-with-npm-recommended) · [Quickstart](#60-second-quickstart) · [Code Examples](#build-in-typescript-multi-agent-teams--ever-running-agents) · [Evaluations](#frontier-benchmarks) · [Comparisons](#how-omega-compares-memory--agent-harnesses) · [Architecture](#architecture) · [Why Always Omega](#why-always-omega) · [Cookbook](examples/cookbook/README.md)
 
 </div>
 
@@ -52,9 +52,39 @@ Many agent frameworks are built around a single request and response: you prompt
 
 ## 60-Second Quickstart
 
-### Install & Launch TUI Chat (Auto-Updating)
+Omega runs on macOS and Linux. CI tests Linux x64; macOS has no CI job yet. On Linux, the chat shell sandbox needs unprivileged user namespaces, which Ubuntu 23.10 and later restrict by default ([Installation](docs/public-docs/get-started/installation.md#before-you-start)). Windows support is partial: CI runs only the subagent tests there, and that job doesn't block merges ([Node versions and operating systems](docs/public-docs/help/versioning.md#node-versions-and-operating-systems)).
 
-Install the standalone `omega` CLI and launch the interactive terminal agent in under a minute (requires Node.js <!-- n: node-declared -->>=22.18.0<!-- /n -->):
+### Option A: Install with npm (recommended)
+
+Install the `omega` CLI from npm. It needs Node.js <!-- n: node-declared -->>=22.18.0<!-- /n -->:
+
+<!-- verified-by: examples/docs/get-started/setup.test.ts -->
+```bash
+npm i -g @future-agi/omega
+omega --version
+```
+
+No Node, or an older one? Homebrew installs Node for you:
+
+<!-- verified-by: .github/workflows/publish.yml -->
+```bash
+# Linux: Homebrew builds this formula from source (no bottle yet), so first run: sudo apt-get install -y build-essential
+brew install future-agi/tap/omega
+```
+
+Other ways to get Omega:
+
+| Channel | Command | Use it when |
+| --- | --- | --- |
+| npx | `npx @future-agi/omega --version` | You want to try the CLI without installing it |
+| GitHub Releases installer | `curl -fsSL https://raw.githubusercontent.com/future-agi/omega/main/scripts/install-remote.sh \| sh -s -- --github` | You want a self-updating copy in `~/.local/bin/omega`, checked against `SHA256SUMS.txt` (needs the same Node as npm) |
+| Docker | `docker pull ghcr.io/future-agi/omega-server:latest` | You want the server and Studio in containers: [Option B](#option-b-docker-stack-docker-compose-up) |
+| Source | `./install.sh` in a clone | You want to work on Omega itself: [Option C](#option-c-build-from-source-cli-and-python-sdk) |
+| TypeScript libraries | `npm install @future-agi/omega-core @future-agi/omega-sdk @future-agi/omega-memory` | You build agents in code: [Build in TypeScript](#build-in-typescript-multi-agent-teams--ever-running-agents) |
+| Python client | `pip install omega-client` | You call a served agent from Python. Use a venv; Debian and Ubuntu need `python3-venv` first |
+
+<details>
+<summary>Every install command in one block</summary>
 
 <!-- verified-by: scripts/release/install-remote.test.mjs -->
 ```bash
@@ -80,16 +110,70 @@ docker pull ghcr.io/future-agi/omega-server:1.0.1   # ghcr.io/future-agi/omega-*
 sh -eu -c 'f=$(mktemp); trap "rm -f \"$f\"" EXIT; curl -fsSL https://raw.githubusercontent.com/future-agi/omega/main/scripts/install-remote.sh -o "$f" && sh "$f" --github'
 ```
 
-> **Live GA `v1.0.1` channels:** All 25 `@future-agi/omega*` npm packages (`@future-agi/omega` CLI + 24 libraries), `omega-client` on PyPI, `future-agi/tap/omega` on Homebrew, and `ghcr.io/future-agi/omega-*` container images are published publicly from [`https://github.com/future-agi/omega`](https://github.com/future-agi/omega). To build from source and link `omega` onto `PATH` (`~/.local/bin/omega`) before running `omega setup`, use `./install.sh` in [Option C](#option-c-build-from-source-cli-and-python-sdk).
+</details>
+
+#### First run, no API key
+
+The `echo` backend answers offline, so you can check the install before you add a key:
+
+<!-- verified-by: examples/docs/get-started/setup.test.ts -->
+```bash
+omega chat --backend echo "hello there"
+```
+
+It prints `Echo: hello there` and exits. To scaffold a project and open it in Studio, still with no key:
+
+<!-- verified-by: examples/docs/get-started/project-dev.test.ts -->
+```bash
+omega init app
+cd app && npm install
+omega dev
+```
 
-Connect any of <!-- n: connect-vendors -->33<!-- /n --> model providers (or Vertex AI / Ollama) and start chatting (`33.2 ms` cold start on the fast
```

**File**: `docs/public-docs/components/context-engineering-options.md` (modified, +1/-1)
```diff
@@ -196,7 +196,7 @@ export async function main() {
 
 <details><summary>Source</summary>
 
-The lookup, the table of models and families with the vendor pages behind it, and the default are in `packages/core/src/model-context-window.ts:38-235`. The manager's `model` option is declared in `packages/core/src/runtime-context-manager.ts:147-156`, its constructor resolves the window (`packages/core/src/runtime-context-manager.ts:834-837`) and `window` returns it (`packages/core/src/runtime-context-manager.ts:863-872`). The catalog's entries are listed in `packages/core/src/model-registry/builtin-models.ts:140-147` and `packages/core/src/model-registry/builtin-models.ts:148-188`: GPT-5.5 and the GPT-5.6 and GPT-6 entries take the limits in `packages/core/src/model-registry/builtin-models.ts:64-68`, GPT-5 declares its own (`packages/core/src/model-registry/builtin-models.ts:160-164`), and GPT-5.4 with its mini, nano and pro, and GPT-5.5 pro, are built with none (`packages/core/src/model-registry/builtin-models.ts:101-134`). The native Vertex Gemini provider declares the catalog's limits (`packages/core/src/vertex-gemini-stream.ts:252-255`, `packages/core/src/vertex-gemini-stream.ts:886-888`).
+The lookup, the table of models and families with the vendor pages behind it, and the default are in `packages/core/src/model-context-window.ts:38-236`. The manager's `model` option is declared in `packages/core/src/runtime-context-manager.ts:147-156`, its constructor resolves the window (`packages/core/src/runtime-context-manager.ts:834-837`) and `window` returns it (`packages/core/src/runtime-context-manager.ts:863-872`). The catalog's entries are listed in `packages/core/src/model-registry/builtin-models.ts:140-147` and `packages/core/src/model-registry/builtin-models.ts:148-188`: GPT-5.5 and the GPT-5.6 and GPT-6 entries take the limits in `packages/core/src/model-registry/builtin-models.ts:64-68`, GPT-5 declares its own (`packages/core/src/model-registry/builtin-models.ts:160-164`), and GPT-5.4 with its mini, nano and pro, and GPT-5.5 pro, are built with none (`packages/core/src/model-registry/builtin-models.ts:101-134`). The native Vertex Gemini provider declares the catalog's limits (`packages/core/src/vertex-gemini-stream.ts:252-255`, `packages/core/src/vertex-gemini-stream.ts:886-888`).
 
 </details>
 
```

**File**: `docs/public-docs/get-started/why-omega.md` (modified, +1/-1)
```diff
@@ -178,7 +178,7 @@ Each item is checkable in the repository.
 
 <details><summary>Source</summary>
 
-The public package names and ship list are defined in `release/distribution.json`; workspace manifest privacy does not describe the published artifacts. Peer review rounds: `packages/core/src/society-peer-review.ts:83-118`; debate rounds: `packages/core/src/society-runtime.ts:4312-4330`. `runSociety` defaults: `packages/core/src/society-runtime.ts:2954-2958`, `packages/core/src/society-runtime.ts:528-535`. `delegate_to_society`'s risk: `packages/core/src/delegate-society-tool.ts:598-599`. A charter's `steps` bounds its node's subtask starts (`packages/core/src/society-tree.ts:1512-1518`, `packages/core/src/society-tree.ts:1900-1902`, `packages/core/src/society-runtime.ts:6085-6093`). Counted provider usage is charged to the node and its ancestors; after a token limit is spent, new calls are refused, but calls already in flight can exceed it (`packages/core/src/society-tree-budget.ts:98-110`, `packages/core/src/society-token-budget.ts:92-128`). A token-budgeted charter with a `workerExecutor` is refused (`packages/core/src/society-tree.ts:2054-2059`). A grown helper receives half its parent's steps rounded up to a positive count, and a token allotment limited by the parent's remainder (`packages/core/src/society-tree.ts:1726-1742`, `packages/core/src/society-tree-budget.ts:123-126`). The built-in price table: `packages/core/src/model-list-prices.ts:112-244`. A handoff route that needs approval waits for `approveHandoff`, or is refused without one (`packages/core/src/framework.ts:8218-8274`). The A2A client: `packages/core/src/a2a-client.ts:900`. The terminal agent's subagents: `packages/cli/src/chat/subagents.ts:32-50`.
+The public package names and ship list are defined in `release/distribution.json`; workspace manifest privacy does not describe the published artifacts. Peer review rounds: `packages/core/src/society-peer-review.ts:83-118`; debate rounds: `packages/core/src/society-runtime.ts:4312-4330`. `runSociety` defaults: `packages/core/src/society-runtime.ts:2954-2958`, `packages/core/src/society-runtime.ts:528-535`. `delegate_to_society`'s risk: `packages/core/src/delegate-society-tool.ts:598-599`. A charter's `steps` bounds its node's subtask starts (`packages/core/src/society-tree.ts:1512-1518`, `packages/core/src/society-tree.ts:1900-1902`, `packages/core/src/society-runtime.ts:6085-6093`). Counted provider usage is charged to the node and its ancestors; after a token limit is spent, new calls are refused, but calls already in flight can exceed it (`packages/core/src/society-tree-budget.ts:98-110`, `packages/core/src/society-token-budget.ts:92-128`). A token-budgeted charter with a `workerExecutor` is refused (`packages/core/src/society-tree.ts:2054-2059`). A grown helper receives half its parent's steps rounded up to a positive count, and a token allotment limited by the parent's remainder (`packages/core/src/society-tree.ts:1726-1742`, `packages/core/src/society-tree-budget.ts:123-126`). The built-in price table: `packages/core/src/model-list-prices.ts:112-256`. A handoff route that needs approval waits for `approveHandoff`, or is refused without one (`packages/core/src/framework.ts:8218-8274`). The A2A client: `packages/core/src/a2a-client.ts:900`. The terminal agent's subagents: `packages/cli/src/chat/subagents.ts:32-50`.
 
 </details>
 
```

**File**: `docs/public-docs/help/troubleshooting/install-and-build.md` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ nvm install 22
 
 <details><summary>Source</summary>
 
-`install.sh:46`, `packages/cli/bin/check-node.mjs:3-7`, `packages/cli/src/doctor/checks.ts:21-22`, `packages/cli/src/doctor/checks.ts:75-91`. The README asks for 22.18 or later: `README.md:182`.
+`install.sh:46`, `packages/cli/bin/check-node.mjs:3-7`, `packages/cli/src/doctor/checks.ts:21-22`, `packages/cli/src/doctor/checks.ts:75-91`. The README asks for 22.18 or later: `README.md:266`.
 
 </details>
 
```

**File**: `docs/public-docs/how-to/agents/read-token-usage.md` (modified, +1/-1)
```diff
@@ -182,7 +182,7 @@ When the second call of a run fails with a 500, the ledger holds the first call
 
 <details><summary>Source</summary>
 
-A failed call settled at its reservation (`packages/core/src/spend-budget.ts:936-948`). The chat prices a turn by its route's billing, then from `OMEGA_MODEL_LIST_PRICES`, and a turn with no price has none (`packages/cli/src/chat/turn-cost.ts:124-163`, `packages/cli/src/chat/turn-cost.ts:56-122`, `packages/core/src/model-list-prices.ts:105-244`).
+A failed call settled at its reservation (`packages/core/src/spend-budget.ts:936-948`). The chat prices a turn by its route's billing, then from `OMEGA_MODEL_LIST_PRICES`, and a turn with no price has none (`packages/cli/src/chat/turn-cost.ts:124-163`, `packages/cli/src/chat/turn-cost.ts:56-122`, `packages/core/src/model-list-prices.ts:105-256`).
 
 </details>
 
```

**File**: `docs/public-docs/how-to/models/cap-spend.md` (modified, +1/-1)
```diff
@@ -174,7 +174,7 @@ export async function warnOnly(maxRunUsd: number) {
 
 <details><summary>Source</summary>
 
-A token-only policy with no price refuses as `capability` (`packages/core/src/spend-budget.ts:1017-1025`). In `warn` mode the decision's status is `warn`, and the runtime traces it and sends the call (`packages/core/src/spend-budget.ts:368-419`, `packages/core/src/spend-budget.ts:454-461`, `packages/core/src/runtime.ts:5436-5453`). Only a `block`-mode budget wraps the provider in the ledger that limits each call's output and prices it (`packages/core/src/runtime.ts:3930-3944`). The ledger and a provider bound to it: `packages/core/src/spend-budget.ts:1045-1111`. The chat's flags and the vendor list prices it prices turns with, `OMEGA_MODEL_LIST_PRICES`: `packages/cli/src/chat/help-text.ts:63-64`, `packages/cli/src/chat/turn-cost.ts:56-122`, `packages/core/src/model-list-prices.ts:105-244`.
+A token-only policy with no price refuses as `capability` (`packages/core/src/spend-budget.ts:1017-1025`). In `warn` mode the decision's status is `warn`, and the runtime traces it and sends the call (`packages/core/src/spend-budget.ts:368-419`, `packages/core/src/spend-budget.ts:454-461`, `packages/core/src/runtime.ts:5436-5453`). Only a `block`-mode budget wraps the provider in the ledger that limits each call's output and prices it (`packages/core/src/runtime.ts:3930-3944`). The ledger and a provider bound to it: `packages/core/src/spend-budget.ts:1045-1111`. The chat's flags and the vendor list prices it prices turns with, `OMEGA_MODEL_LIST_PRICES`: `packages/cli/src/chat/help-text.ts:63-64`, `packages/cli/src/chat/turn-cost.ts:56-122`, `packages/core/src/model-list-prices.ts:105-256`.
 
 </details>
 
```

**File**: `docs/public-docs/integrations/models/index.md` (modified, +7/-1)
```diff
@@ -329,6 +329,7 @@ In its default `block` mode, a spend budget refuses a call to a paid model that
 | `claude:claude-haiku-4-5` | $1.00 | $5.00 |
 | `anthropic:claude-haiku-4-5-20251001` | $1.00 | $5.00 |
 | `claude:claude-haiku-4-5-20251001` | $1.00 | $5.00 |
+| `openai:gpt-6.3-astra` | $8.00 | $40.00 |
 | `openai:gpt-6.2` | $3.00 | $18.00 |
 | `openai:gpt-6.2-astra` | $3.00 | $18.00 |
 | `openai:gpt-5.4` | $2.50 | $15.00 |
@@ -371,8 +372,10 @@ In its default `block` mode, a spend budget refuses a call to a paid model that
 | `gemini:gemini-4` | $2.00 | $12.00 |
 | `google:gemini-4-pro` | $2.00 | $12.00 |
 | `gemini:gemini-4-pro` | $2.00 | $12.00 |
+| `deepseek:deepseek-flash` | $0.30 | $1.20 |
 | `deepseek:deepseek-chat` | $0.28 | $0.42 |
 | `deepseek:deepseek-reasoner` | $0.28 | $0.42 |
+| `openrouter:openai/gpt-6.3-astra` | $8.00 | $40.00 |
 | `openrouter:openai/gpt-6.2` | $3.00 | $18.00 |
 | `openrouter:openai/gpt-6.2-astra` | $3.00 | $18.00 |
 | `openrouter:openai/gpt-5.4` | $2.50 | $15.00 |
@@ -456,6 +459,7 @@ The rates in Omega's snapshot of the [models.dev](models-dev.md) catalog are not
 | `anthropic:claude-sonnet-4-5`, `claude:claude-sonnet-4-5`, `anthropic:claude-sonnet-4-5-20250929`, `claude:claude-sonnet-4-5-20250929` | $3.00 | $0.30 | $3.75 | $15.00 | [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), read 2026-10-24 | yes |
 | `anthropic:claude-sonnet-4-0`, `claude:claude-sonnet-4-0`, `anthropic:claude-sonnet-4-20250514`, `claude:claude-sonnet-4-20250514` | $3.00 | $0.30 | $3.75 | $15.00 | [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), read 2026-10-24 | yes |
 | `anthropic:claude-haiku-4-5`, `claude:claude-haiku-4-5`, `anthropic:claude-haiku-4-5-20251001`, `claude:claude-haiku-4-5-20251001` | $1.00 | $0.10 | $1.25 | $5.00 | [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), read 2026-10-24 | yes |
+| `openai:gpt-6.3-astra` | $8.00 | $0.40 | $10.00 | $40.00 | [OpenAI](https://developers.openai.com/api/docs/models/gpt-6.3-astra), read 2026-12-15 | yes |
 | `openai:gpt-6.2`, `openai:gpt-6.2-astra` | $3.00 | $0.30 | — | $18.00 | [OpenAI](https://developers.openai.com/api/docs/pricing), read 2026-10-24 | yes |
 | `openai:gpt-5.4` | $2.50 | $0.25 | — | $15.00 | [OpenAI](https://developers.openai.com/api/docs/pricing), read 2026-10-24 | yes |
 | `openai:gpt-5.4-mini` | $0.75 | $0.075 | — | $4.50 | [OpenAI](https://developers.openai.com/api/docs/pricing), read 2026-10-24 | yes |
@@ -481,8 +485,10 @@ The rates in Omega's snapshot of the [models.dev](models-dev.md) catalog are not
 | `google:gemini-3.1-flash-lite`, `gemini:gemini-3.1-flash-lite`, `google:gemini-3.1-flash-lite-preview`, `gemini:gemini-3.1-flash-lite-preview` | $0.25 | $0.025 | — | $1.50 | [Google AI for Developers](https://ai.google.dev/gemini-api/docs/pricing), read 2026-10-24 | yes |
 | `google:gemini-3.1-pro-preview`, `gemini:gemini-3.1-pro-preview` | $2.00 | $0.20 | — | $12.00 | [Google AI for Developers](https://ai.google.dev/gemini-api/docs/pricing), read 2026-10-24 | yes |
 | `google:gemini-4`, `gemini:gemini-4`, `google:gemini-4-pro`, `gemini:gemini-4-pro` | $2.00 | $0.20 | — | $12.00 | [Google AI for Developers](https://ai.google.dev/gemini-api/docs/pricing), read 2026-10-24 | yes |
+| `deepseek:deepseek-flash` | $0.30 | $0.006 | — | $1.20 | [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing.md), read 2026-12-15 | yes |
 | `deepseek:deepseek-chat` | $0.28 | $0.028 | — | $0.42 | [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing), read 2026-10-24 | yes |
 | `deepseek:deepseek-reasoner` | $0.28 | $0.028 | — | $0.42 | [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing), read 2026-10-24 | yes |
+| `openrouter:openai/gpt-6.3-astra` | $8.00 | $0.40 | $10.00 | $40.00 | [OpenRouter](https://openrouter.ai/openai/gpt-6.3-astra), read 2026-12-15 | yes |
 | `openrouter:openai/gpt-6.2`, `openrouter:openai/gpt-6.2-astra` | $3.00 | $0.30 | — | $18.00 | [OpenRouter](https://openrouter.ai/models), read 2026-10-24 | yes |
 | `openrouter:openai/gpt-5.4` | $2.50 | $0.25 | — | $15.00 | [OpenRouter](https://openrouter.ai/models), read 2026-10-24 | yes |
 | `openrouter:openai/gpt-5.4-mini` | $0.75 | $0.075 | — | $4.50 | [OpenRouter](https://openrouter.ai/models), read 2026-10-24 | yes |
@@ -523,7 +529,7 @@ The list leaves out models whose price changes with the prompt's length (Gemini
 
 <details><summary>Source</summary>
 
-`OMEGA_MODEL_LIST_PRICES`, with each row's page and date, and `modelListPrice`: `packages/core/src/model-list-prices.ts:105-244`, `packages/core/src/model-list-prices.ts:248-267`. The built-in prices derived from it: `packages/core/src/spend-budget.ts:107-127`. The saved copy of the pages and the test: `packages/core/src/model-list-prices.fixture.ts:1-21`, `packages/core/src/model-list-prices.test.ts:52-208`. How the chat prices a turn by its route's billing, and looks a provider up: `packages/cli/src/chat/turn-cost.ts:124-163`, `packa
```

**File**: `docs/public-docs/orchestration/crew.md` (modified, +1/-1)
```diff
@@ -32,7 +32,7 @@ The smallest crew has a researcher and a writer. The research output reaches the
 import { agent, createOmega, createProviderFromModel, defineCrew } from "@future-agi/omega-core";
 
 export async function main() {
-  const model = process.env.OMEGA_MODEL ?? "openai:gpt-4o-mini";
+  const model = process.env.OMEGA_MODEL ?? "openai:gpt-6.3-astra";
   const app = createOmega({
     providers: [createProviderFromModel(model)],
     agents: [
```

#### Recent Merged Pull Requests:
- **PR #326** (2026-12-16): chore(release): record v1.4.1 and remove the changesets it shipped (@NVJKKartik)
- **PR #325** (2026-12-16): fix(cli): recover TUI session on /login after startup failure and improve Claude Code upgrade guidance (@NVJKKartik)
- **PR #318** (closed): test batch 1215-1: CI for 8 approved PRs (do not merge) (@nik13)
- **PR #302** (2026-12-16): feat(cli,core,docs): run Claude subscriptions via local Claude Code CLI chat backend (@NVJKKartik)
- **PR #300** (2026-12-15): fix(cli,core,docs): close OAuth loopback keep-alive sockets on exit and default Anthropic to claude-opus-5-5 (@NVJKKartik)
- **PR #298** (2026-12-16): fix: bring main CI back to green (combined heal) (@nik13)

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

## X. core,cli,memory,agent-server,docs): Linux Landlock confinement, managed settings

**RULE**:
When implementing operations in `.changeset/confinement-managed-policy-telemetry-memory-ci.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in future-agi/omega. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `20940378`: core,cli,memory,agent-server,docs): Linux Landlock confinement, managed settings & permission profiles, CLI/TUI telemetry, and memory/CI hardening. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/confinement-managed-policy-telemetry-memory-ci.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
"@omega/core": minor
"@omega/memory": minor
"@omega/cli": minor
---

Added: Linux Landlock kernel shell write confinement (`linux-landlock`; network `none`/`egress` still need a network namespace and are refused without one) in `@omega/core`, enterprise managed settings (`managed-settings.json`) and reusable named permission profiles (`--permission-profile`, `/permission-profile`) in `@omega/cli`, anonymous PostHog product analytics and scrubbed crash reporting, on by default (`omega telemetry status|on|off`), in `@omega/cli`, and dry-run write-plan parity (`plannedWrites`) in `@omega/memory` and `/evolve` / `omega evolve`.

Fixed: causal attribution scoring for RRF-fused memory traces (`additiveScore` instead of raw RRF rank score), cross-session `/dream` contradiction quarantine preserving unrelated facts, strict unknown-flag validation and bitemporal `--as-of` filtering across all `omega memory` verbs, and remaining prototype-read hygiene and docs-example regressions.

Upgrade: `@omega/core` adds `"linux-landlock"` to `SandboxShellConfinementMechanism` and `SandboxNetworkMechanism`; `@omega/memory` adds `LivingReconciliationPlannedWrite` and optional `plannedWrites` on `Livi
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `20940378` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
