# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: mirabase-mirabase-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mirabase-mirabase-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T19:37:29.177Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mirabase-mirabase-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mirabase-mirabase-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T19:37:29.177Z`  
> **Learning ID**: `LEARN-EVO-mirabase-mirabase-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mirabase-mirabase-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mirabase-mirabase-learnings.md`  
> **Source**: github ([https://github.com/mirabase/mirabase](https://github.com/mirabase/mirabase))  
> **Source Version**: `81960ffa`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T19:37:03.720Z  
> **Learning ID**: `learn-github-mirabase-mirabase`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): mirabase/mirabase

> **Canonical Artifact**: `07_PROJECT_LEARNING/mirabase-mirabase-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/mirabase/mirabase](https://github.com/mirabase/mirabase))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T19:37:03.550Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `mirabase/mirabase`
- **Description**: Give your agents precise context. Mirabase is an open-source context system for AI agents, the Agentic Dropbox: files in, context out. The Context Compiler turns versioned files, searchable knowledge and long-term memory into one cited, token-budgeted context pack per task. One Space shared by Claude Code, Codex, Cursor and any MCP client.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 1421 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/developer-console/src/graph-layout.worker.ts`
```
/**
 * The layout in a Worker: the simulation of a thousand nodes takes some hundred milliseconds, which would freeze the
 * page on the main thread. One request, one answer, with the request's number: the page takes only the latest.
 */
import { computeLayout, type LayoutRequest } from "./graph-layout.ts"

type Message = LayoutRequest & { readonly seq: number }

// The console's types are the DOM's; in a Worker `self` has the same two members under the same names.
self.onmessage = (event: MessageEvent<Message>) => {
  const { seq, ...request } = event.data
  const result = computeLayout(request)
  const ids = [...result.keys()]
  const xy = new Float32Array(ids.length * 2)
  ids.forEach((id, at) => {
    const point = result.get(id)!
    xy[at * 2] = point.x
    xy[at * 2 + 1] = point.y
  })
  self.postMessage({ seq, ids, xy }, { transfer: [xy.buffer] })
}

```

### Core Architecture Module: `apps/developer-console/src/pages/activity/QueueView.tsx`
```
/**
 * The processing queue of an edition that has one: how many jobs wait and run (`GET /v2/queue`), and how far the files
 * of each Space are (`GET /v2/spaces/{id}/processing`). Read every five seconds while the tab is in sight.
 */
import { useCallback, useEffect, useRef, useState } from "react"

import { ApiError, type AccountQueue, type Space } from "../../api.ts"
import { localeOf, useI18n, useStrings } from "../../i18n.ts"
import { BUCKETS, fromSpaceSummary, waitText, type ProcessingSummary } from "../../processing.ts"
import { useSpaces } from "../../space-store.ts"
import { Skeleton, StateBlock } from "../../ui.tsx"
import { reasonOfError } from "../../x/errors.ts"
import { FilterBar } from "../../x/FilterBar.tsx"
import { onLinkClick } from "../../x/open.ts"
import { PageBar } from "../../x/PageBar.tsx"
import type { PageProps } from "../../x/types.ts"
import { clockText, ViewSwitch } from "./shared.tsx"
import { ACTIVITY_STRINGS } from "./strings.ts"

export const QUEUE_MS = 5_000
/** Spaces whose files are counted: each is a request of its own on every refresh. */
const SPACE_ROWS = 20

export function QueueView({ api, absent = false }: PageProps & {
  /** This edition has no queue: say so (an address of another edition). */
  readonly absent?: boolean
}) {
  const s = useStrings(ACTIVITY_STRINGS)
  return (
    <>
      <PageBar title={s("title")} />
      <FilterBar right={<ViewSwitch view="queue" />} />
      {absent ? <div className="x-list-state"><StateBlock title={s("q.none")} /></div> : <Queue api={api} />}
    </>
  )
}

function Queue({ api }: Pick<PageProps, "api">) {
  const s = useStrings(ACTIVITY_STRINGS)
  const { t, language } = useI18n()
  const { spaces } = useSpaces(api)
  const [queue, setQueue] = useState<{ readonly value: AccountQueue; readonly at: string } | undefined>(undefined)
  const [counts, setCounts] = useState<ReadonlyMap<string, ProcessingSummary | undefined> | undefined>(undefined)
  const [error, setError] = useState<unknown>(undefined)
  const list = useRef<readonly Space[]>([])
  list.current = spaces?.slice(0, SPACE_ROWS) ?? []
  const ids = list.current.map((space) => space.id).join(" ")
  /** A slow answer is waited for, so that reads never pile up; one that was asked for meanwhile follows it. */
  const running = useRef<"no" | "yes" | "again">("no")

  const read = useCallback(async (): Promise<void> => {
    if (running.current !== "no") return
    running.current = "yes"
    await Promise.all([
      api.queue().then((value) => { setQueue({ value, at: new Date().toISOString() }); setError(undefined) }, (caught: unknown) => { setError(caught) }),
      Promise.all(list.current.map(async (space) => [space.id, await api.spaceProcessing(space.id).then((body) => fromSpaceSummary(body), () => undefined)] as const))
        .then((rows) => { if (rows.length > 0) setCounts(new Map(rows)) }),
    ])
    const again = (running.current as "yes" | "again") === "again"
    running.current = "no"
    if (again) await read()
  }, [api])
  useEffect(() => {
    // The Spaces arrived while a read without them is on its way: they are not left for the next tick.
    if (running.current === "no") void read()
    else running.current = "again"
    const timer = setInterval(() => { if (document.visibilityState !== "hidden") void read() }, QUEUE_MS)
    return () => { clearInterval(timer) }
  }, [read, ids])

  const number = (n: number): string => n.toLocaleString(localeOf(language))
  const value = queue?.value
  const reason = error === undefined ? undefined : reasonOfError(error, t, language)
  const figures: readonly (readonly [string, string])[] = value === undefined ? [] : [
    [t("processing.queued"), number(value.queued)], [t("processing.running"), number(value.running)], [t("processing.due"), number(value.due)], [t("processing.delayed"), number(value.delayed)],
    [t("processing.oldest"), waitText(t, value.oldest_queued_seconds)], [t("processing.eta"), waitText(t, value.eta_seconds)], [t("processing.limit"), number(value.limit)],
  ]
  if (value === undefined && error instanceof ApiError && error.status === 404) return <div className="x-list-state"><StateBlock title={s("q.none")} /></div>
  return (
    <div className="x-act-queue">
      {value === undefined && reason !== undefined && (
        <StateBlock tone="error" title={s("q.failed")} action={<button type="button" className="x-button" onClick={() => { void read() }}>{t("common.retry")}</button>}>{reason}</StateBlock>
      )}
      {value === undefined && reason === undefined && <Skeleton height={48} />}
      {value !== undefined && (
        <section aria-label={t("processing.queue")}>
          {value.paused && <p className="x-act-bad">{t("processing.paused")}</p>}
          {!value.paused && value.queued + value.running === 0 && <p>{t("processing.idle")}</p>}
          {reason !== undefined && queue !== undefined && <p className="x-act-bad" role="alert">{s("q.stale", { time: clockText(queue.at, language), reason })}</p>}
          <dl className="x-act-figures">{figures.map(([label, figure]) => <div key={label}><dt>{label}</dt><dd>{figure}</dd></div>)}</dl>
          <p className="x-act-help">{t("processing.waitHelp")}</p>
        </section>
      )}
      <section className="x-act-sec" aria-label={t("processing.files")}>
        <h3><span aria-hidden="true">/ </span>{t("processing.files")}{spaces !== undefined && spaces.length > SPACE_ROWS && <span className="x-act-sec-n"> {s("q.some", { n: SPACE_ROWS, m: number(spaces.length) })}</span>}</h3>
        {spaces === undefined ? <Skeleton height={48} /> : spaces.length === 0 ? <p className="x-act-help">{s("q.noSpaces")}</p> : (
          <div className="x-act-spaces">
            <table>
              <thead><tr><th scope="col">{t("processing.space")}</th>{BUCKETS.map((bucket) => <th key={bucket} scope="col">{t(`processing.col.${bucket}`)}</th>)}</tr></thead>
              <tbody>
                {list.current.map((space) => {
                  const summary = counts?.get(space.id)
                  const failed = summary?.counts.failed ?? 0
                  return (
                    <tr key={space.id}>
                      <th scope="row"><a className="x-row-link" href={`/files?space=${encodeURIComponent(space.id)}&state=failed`} title={t("processing.viewFailed")} onClick={onLinkClick}>{space.name}</a></th>
                      {counts === undefined || !counts.has(space.id) ? <td colSpan={BUCKETS.length}><Skeleton height={10} width="40%" /></td>
                        : summary === undefined ? <td colSpan={BUCKETS.length}>{t("processing.unknown")}</td>
                          : BUCKETS.map((bucket) => <td key={bucket} data-bad={bucket === "failed" && failed > 0 ? "true" : undefined}>{number(summary.counts[bucket])}</td>)}
                    </tr>
                  )
                })}
              </tbody>
            </table>
          </div>
        )}
      </section>
    </div>
  )
}

```

### Core Architecture Module: `apps/developer-console/src/pages/context/compare-queue.ts`
```
/**
 * One question over up to three budgets. The main budget runs first, alone; the others follow one after the other, so
 * the page never has more than one of these requests open (and, with an answer, two). A refusal for too many requests
 * at once waits as long as the server says and tries again. `stop` cancels the open request and the ones not started.
 *
 * Nothing here knows the network: the caller gives `run` and says what a refusal means.
 */

export type QueueState<T> =
  | { readonly budget: number; readonly state: "waiting" | "running" | "stopped" }
  | { readonly budget: number; readonly state: "failed"; readonly error: unknown }
  | ({ readonly budget: number; readonly state: "done" } & T)

/** A request that is refused for concurrency is sent again at most this many times. */
export const RETRIES_MAX = 5

export type QueueOptions<T> = {
  /** The main budget first. */
  readonly budgets: readonly number[]
  readonly run: (budget: number, signal: AbortSignal) => Promise<T>
  /** How long to wait before the same request may be sent again; `undefined` when the failure is final. */
  readonly retryAfter: (error: unknown) => number | undefined
  readonly onChange: (states: readonly QueueState<T>[]) => void
  readonly wait?: (ms: number, signal: AbortSignal) => Promise<void>
}

export type Queue<T> = {
  /** Resolves when nothing runs any more; never rejects. */
  readonly finished: Promise<readonly QueueState<T>[]>
  readonly stop: () => void
}

/** Resolves after `ms`, or at once when the signal is aborted. */
export function waitFor(ms: number, signal: AbortSignal): Promise<void> {
  return new Promise((resolve) => {
    if (signal.aborted) { resolve(); return }
    const done = () => { clearTimeout(timer); signal.removeEventListener("abort", done); resolve() }
    const timer = setTimeout(done, ms)
    signal.addEventListener("abort", done)
  })
}

export function runBudgets<T>({ budgets, run, retryAfter, onChange, wait = waitFor }: QueueOptions<T>): Queue<T> {
  const controller = new AbortController()
  const { signal } = controller
  let states: readonly QueueState<T>[] = budgets.map((budget) => ({ budget, state: "waiting" as const }))
  const put = (index: number, next: QueueState<T>) => {
    states = states.map((state, at) => (at === index ? next : state))
    onChange(states)
  }
  const one = async (index: number, budget: number): Promise<void> => {
    put(index, { budget, state: "running" })
    for (let attempt = 0; ; attempt += 1) {
      try {
        const result = await run(budget, signal)
        put(index, signal.aborted ? { budget, state: "stopped" } : { budget, state: "done", ...result })
        return
      } catch (error) {
        const pause = signal.aborted || attempt >= RETRIES_MAX ? undefined : retryAfter(error)
        if (pause !== undefined) await wait(pause, signal)
        if (signal.aborted) { put(index, { budget, state: "stopped" }); return }
        if (pause === undefined) { put(index, { budget, state: "failed", error }); return }
      }
    }
  }
  const all = async (): Promise<readonly QueueState<T>[]> => {
    for (const [index, budget] of budgets.entries()) {
      // Without the main result there is nothing to compare with: the others are not sent.
      if (signal.aborted || states[0]?.state === "failed") put(index, { budget, state: "stopped" })
      else await one(index, budget)
    }
    return states
  }
  onChange(states)
  return { finished: all(), stop: () => { controller.abort() } }
}

```

### Core Architecture Module: `apps/developer-console/src/pages/knowledge/FactState.tsx`
```
import { useContext } from "react"

import { useI18n } from "../../i18n.ts"
import { undoHeld, type Settled } from "../../shell/held.ts"
import { InRow } from "../../x/row-context.ts"
import { StateMark } from "../../x/StateMark.tsx"
import { cardState, decisionOf, type FactCard } from "./wall-model.ts"

/**
 * What a card, a row and the inspector say of a fact's state: the decision just made here, with its Undo while the
 * call is held, else `To review` or `Replaced`. A fact in effect says nothing.
 */
export function FactState({ fact, settled }: { readonly fact: Pick<FactCard, "id" | "status" | "replaced">; readonly settled: Settled | undefined }) {
  const { t } = useI18n()
  const inRow = useContext(InRow)
  const decided = decisionOf(fact, settled)
  if (decided === undefined) {
    const state = cardState(fact)
    return state === undefined ? null : <StateMark state={state} />
  }
  return (
    <span className="x-kn-decided">
      {decided === "reject" ? <StateMark state="rejected" /> : t("x.status.confirmed")}
      {settled?.state === "held" && (
        <button
          type="button" className="x-link" tabIndex={inRow ? -1 : 0}
          // The button goes with the decision: the row it stood in takes the focus.
          onClick={(event) => { const row = event.currentTarget.closest<HTMLElement>("[data-row]"); undoHeld(fact.id); row?.focus() }}
        >
          {t("x.undo")}
        </button>
      )}
    </span>
  )
}

```

### Core Architecture Module: `apps/developer-console/src/x/StateMark.tsx`
```
import { useStrings } from "../i18n.ts"
import { X_STRINGS } from "./strings.ts"

export type MarkState = "review" | "replaced" | "rejected" | "failed" | "processing"

/**
 * The one mark of a record's state: a 6 px square and the state's name (`To review`), the same on every page, in the
 * palette and in a timeline. `quiet` draws the square alone where a column is too narrow for the word; the word is
 * still there for a screen reader. A record in effect carries no mark.
 */
export function StateMark({ state, quiet = false }: { readonly state: MarkState; readonly quiet?: boolean }) {
  const s = useStrings(X_STRINGS)
  return (
    <span className="x-state" data-state={state}>
      <i aria-hidden="true" />
      <span className={quiet ? "visually-hidden" : undefined}>{s(`state.${state}`)}</span>
    </span>
  )
}

```

### Core Architecture Module: `apps/mirabase-engine/src/access/access-events.ts`
```
import type { Queryable, Transaction } from "@mirabase/database"
import { isTenantLifecycleWriteRejected } from "../db/tenant-lifecycle-fence.js"
import { developerApiEnabled } from "../developer-api/config.js"
import type { Engine } from "../engine.js"
import { EngineError } from "../engine-error.js"
import { newId } from "../ids.js"
import { currentContext } from "../observability/context.js"
import { writeAttributionColumns } from "../observability/provider-calls.js"
import { log } from "../observability/logger.js"
import type { AuthContext } from "./auth/index.js"

/**
 * Access events: every content read writes one row to `access_events`.
 *
 * Read events are best-effort but synchronous. A failed write never fails the read; the error is logged and swallowed.
 * The row is written within the request, not queued, so a process restart cannot lose pending records.
 *
 * `principal_id` is always set. `client_id` and `grant_id` are set only for MCP delegation (`AuthContext.delegation`),
 * and `key_id` only for API key requests.
 *
 * Governance events (ACL, key, delete, forget) are not best-effort: `recordGovernanceEvent` writes in the same
 * transaction as the action, so a failed write rolls the action back. They are written only when
 * `MIRABASE_DEVELOPER_API=on`.
 */

/**
 * Kind of resource accessed. A closed set, not a free string, so the audit table can be aggregated by kind.
 */
export type AccessResourceKind = "entry" | "version" | "recall" | "tenant" | "tool" | "api_key" | "memory" | "principal" | "space" | "branch" | "proposal" | "snapshot" | "webhook" | "job" | "dream" | "developer_account" | "developer_signup" | "invitation" | "plan" | "entity"

/**
 * Anything other than `allowed` is written only for denied or failed attempts. Rows written since migration 0061 follow
 * a successful authorization and default to `allowed`.
 */
export type AccessOutcome = "allowed" | "denied" | "failed"

export type AccessEvent = {
  /**
   * The action performed. REST uses stable action names (`entry.read`, `version.content`, `version.original`,
   * `entry.snapshot`, `entry.classification`, `tenant.export`, `retrieval.recall`, `retrieval.answer`); MCP uses the
   * tool name (`mira.read`, `mira.recall`, …).
   */
  readonly action: string
  readonly resourceKind: AccessResourceKind
  readonly resourceId?: string | undefined
  readonly versionId?: string | undefined
  /**
   * Passed when the caller has it. For an API key reading an entry it is looked up when absent; see
   * `SPACE_OF_KEY_READ`.
   */
  readonly spaceId?: string | undefined
  readonly outcome?: AccessOutcome | undefined
}

/**
 * Governance action names, a closed set. `resourceKind` and `resourceId` name the object acted on: for an ACL change
 * that is the principal being granted, and the Space goes in `spaceId`.
 */
export type GovernanceAction =
  | "acl.set"
  | "acl.remove"
  | "api_key.issue"
  | "api_key.reveal"
  | "api_key.revoke"
  | "billing.adjust"
  | "billing.controls"
  | "billing.key_limit"
  | "branch.abandon"
  | "branch.create"
  | "branch.merge"
  | "branch.rollback"
  | "delegation.revoke"
  | "developer_account.approve"
  | "developer_account.plan"
  | "developer_account.reinstate"
  | "developer_account.reject"
  | "developer_account.suspend"
  | "developer_signup.pause"
  | "developer_signup.resume"
  | "entry.delete"
  | "entry.purge"
  | "entry.restore"
  | "entry.trash"
  | "export.create"
  | "import.create"
  | "job.cancel"
  | "memory.correct"
  | "memory.dream.start"
  | "memory.dream.undo"
  | "memory.create"
  | "memory.exclude"
  | "memory.erase"
  | "memory.forget"
  | "memory.forget_request.undo"
  | "memory.proposal.approve"
  | "memory.proposal.reject"
  | "memory.review"
  | "memory.settings.update"
  | "memory.restore"
  | "memory.undo"
  | "memory.update"
  | "oauth.grant_create"
  | "oauth.grant_update"
  | "oauth.grant_revoke"
  | "oauth.code_replay"
  | "oauth.family_revoke"
  | "oauth.token_revoke"
  | "oauth.settings_update"
  | "principal.create"
  | "principal.update"
  | "proposal.approve"
  | "proposal.create"
  | "proposal.reject"
  | "proposal.withdraw"
  | "queue.job.bump"
  | "queue.job.retry"
  | "queue.plan.pause"
  | "queue.plan.resume"
  | "queue.tenant.bump"
  | "queue.tenant.cancel"
  | "queue.tenant.defer"
  | "queue.tenant.pause"
  | "queue.tenant.resume"
  | "snapshot.create"
  | "snapshot.delete"
  | "space.create"
  | "space.delete"
  | "space.transfer_owner"
  | "space.update"
  | "team.invite"
  | "team.invite_revoke"
  | "team.close"
  | "team.join"
  | "team.leave"
  | "team.member_remove"
  | "team.member_update"
  | "team.transfer_ownership"
  | "team.update"
  | "tree_job.cancel"
  | "webhook.create"
  | "webhook.delete"
  | "webhook.rotate_secret"
  | "webhook.update"

export type GovernanceEvent = Omit<AccessEvent, "action" | "outcome"> & { readonly action: GovernanceAction }

/**
 * Fills in the Space when an API key reads an entry by id, so `GET /v2/audit/events?space_id=` is complete without an
 * extra round trip. Evaluated only for key requests: for OIDC and delegated calls `$12` is NULL and the subquery is
 * never reached.
 */
const SPACE_OF_KEY_READ = `COALESCE($13::text, CASE
  WHEN $12::text IS NOT NULL AND $7::text IN ('entry', 'version') THEN
    (SELECT e.collection_id FROM entries AS e WHERE e.tenant = $2::text AND e.id = $8::text)
END)`

const INSERT_ACCESS_EVENT = `INSERT INTO access_events (
         id, tenant, principal_id, client_id, grant_id,
         action, resource_kind, resource_id, version_id, request_id, trace_id,
         key_id, space_id, outcome, client, client_name, client_version
       ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, ${SPACE_OF_KEY_READ}, $14, $15, $16, $17)`

function accessEventParams(auth: AuthContext, event: AccessEvent): readonly unknown[] {
  const context = currentContext()
  return [
    newId("acc"),
    auth.tenant_id,
    auth.principal_id,
    auth.delegation?.client_id ?? null,
    auth.delegation?.grant_id ?? null,
    event.action,
    event.resourceKind,
    event.resourceId ?? null,
    event.versionId ?? null,
    context?.request_id ?? null,
    context?.trace_id ?? null,
    auth.api_key?.key_id ?? null,
    event.spaceId ?? null,
    event.outcome ?? "allowed",
    // The client of the request (migration 0140). The key comes from the identity above, not from the slot: an audit
    // row names the credential that was authorized.
    ...writeAttributionColumns().slice(1),
  ]
}

/**
 * Writes one access event. Never throws.
 *
 * `request_id` and `trace_id` come from the current async context, as in `ingest/enqueue.ts`; they are NULL when the
 * event has no request to attribute it to.
 */
export async function recordAccessEvent(
  queryable: Queryable,
  auth: AuthContext,
  event: AccessEvent,
): Promise<void> {
  try {
    await queryable.query(INSERT_ACCESS_EVENT, accessEventParams(auth, event))
  } catch (error) {
    // A missing audit row is an acceptable degradation; failing the read is not. The error is swallowed but logged, so
    // an empty audit table can be explained.
    log.error(
      "access_event.write_failed",
      { action: event.action, resource_kind: event.resourceKind },
      error instanceof Error ? error : new TypeError("non-Error access event failure"),
    )
  }
}

/**
 * Writes a read event that must be persisted (`version.content_url`). Fetching bytes through a signed URL leaves no
 * second record, so the row is committed before the URL is signed; a failed write is a 500 and no URL is issued. Do not
 * use it for other read events: failing a read is worse than a missing audit row.
 */
export async function recordRequiredAccessEvent(
  queryable: Queryable,
  auth: AuthContext,
  event: AccessEvent,
): Promise<void> {
  try {
    await queryable.query(INSERT_ACCESS_EVENT, accessEventParams(auth, event))
  } catch (error) {
    log.error(
      "access_event.required_write_failed",
      { action: event.action, resource_kind: event.resourceKind },
      error instanceof Error ? error : new TypeError("non-Error access event failure"),
    )
    throw new EngineError("internal_error", 500, "the access could not be recorded")
  }
}

/**
 * Writes a governance event inside the action's transaction. Errors propagate, so a failed write rolls the transaction
 * back; that is the difference from `recordAccessEvent`. Does nothing when the developer API is off.
 *
 * Call it after the idempotent replay check, on the branch where the action actually happens: a replay is not a new
 * governance action.
 *
 * `access_events` has no lifecycle write fence. The fenced tables changed in the same transaction block writes for a
 * deleted tenant, so no fence is taken here.
 */
export async function recordGovernanceEvent(
  tx: Transaction,
  engine: Pick<Engine, "env">,
  auth: AuthContext,
  event: GovernanceEvent,
): Promise<void> {
  if (!developerApiEnabled(engine.env)) return
  await tx.query(INSERT_ACCESS_EVENT, accessEventParams(auth, event))
}

function attemptOutcome(error: unknown): AccessOutcome | undefined {
  // A deleted tenant has nothing to audit; a row would only be residue after deletion.
  if (isTenantLifecycleWriteRejected(error)) return undefined
  if (!(error instanceof EngineError)) return "failed"
  if (error.status === 403) return "denied"
  // Invalid parameters or a missing target: the action never started and nothing suggests an attempt to exceed
  // authority.
  return error.status >= 500 ? "failed" : undefined
}

/**
 * Records denied or failed governance attempts. The transaction has rolled back, so the row is written outside it,
 * best-effort, and the original error is rethrown. The success row is written by `command` inside the transaction.
 */
export async function auditGovernanceAttempt<T>(
  engine: Pick<Engine, "db" | "env">,
  auth: AuthContext,
  event: Omit<AccessEvent, "outcome">,
  command: () => Promise<T>,
): Promise<T> {
  try {
  
```

### Core Architecture Module: `apps/mirabase-engine/src/access/auth/api-key.ts`
```
import { createHash, randomBytes, timingSafeEqual } from "node:crypto"
import { z } from "zod"

import type { Queryable } from "@mirabase/database"
import { runAcrossAllTenants } from "@mirabase/database"

import { developerAccountApprovalStatusSql, developerAccountBlockedSql, developerAccountSuspendedSql } from "../../developer-api/account-state.js"
import { log } from "../../observability/logger.js"
import { StoredMetadataScopeSchema } from "../../entries/entry-metadata.js"
import { unauthorized } from "./errors.js"
import {
  CapabilitySchema,
  type Capability,
  type IdentityTokenVerifier,
  type TokenVerificationResult,
  type VerifiedApiKey,
} from "./model.js"

/**
 * Each key has a row in `principal_identities` whose `subject` is the key id. The issuer must pass the URL check of
 * `VerifiedExternalIdentitySchema`; `.invalid` never resolves, so it cannot collide with a real IdP.
 */
export const API_KEY_ISSUER = "https://api-keys.mirabase.invalid"
export const API_KEY_TOKEN_PREFIX = "mb_live_"

const API_KEY_ENTROPY_BYTES = 32
// 32 bytes of base64url are always 43 characters. A malformed token is rejected without a database query.
const API_KEY_TOKEN = /^mb_live_[A-Za-z0-9_-]{43}$/

export function generateApiKeyToken(): string {
  return `${API_KEY_TOKEN_PREFIX}${randomBytes(API_KEY_ENTROPY_BYTES).toString("base64url")}`
}

export function hashApiKeyToken(token: string): Buffer {
  return createHash("sha256").update(token, "utf8").digest()
}

type ApiKeyRow = {
  readonly id: string
  readonly tenant: string
  readonly principal_id: string
  readonly secret_hash: Uint8Array
  readonly capabilities: readonly string[]
  readonly allowed_space_ids: readonly string[] | null
  readonly metadata_scope: unknown
  /** Approval status of the team, stored on the owner's row. `NULL` means the tenant has no developer account. */
  readonly approval_status: "pending" | "approved" | "rejected" | null
  /** Not revoked, not expired and the account not suspended. A row that is not live is refused like a missing one. */
  readonly live: boolean
}

/** Resolution of `last_used_at`. Key verification runs on every request and must not write a row each time. */
const LAST_USED_RESOLUTION_MS = 60_000
/**
 * Maximum number of keys this process remembers. When reached the cache is cleared; the worst case is one extra write
 * per key.
 */
const LAST_USED_CACHE_KEYS = 10_000

/**
 * Records that the key was just used (`last_used_at`), with one-minute resolution.
 *
 * - The process skips a key it recorded within the last minute, and the statement only writes when the stored value is
 *   older than a minute, so concurrent replicas write once.
 * - `SKIP LOCKED`: a row held by another transaction (a write transaction reads the key back `FOR SHARE`) is skipped.
 *   Key verification must not wait for a lock to record a timestamp. A skipped attempt is not remembered, so the next
 *   request retries.
 * - A failure is not an error: authentication still succeeds and a log line is written.
 */
export async function touchApiKey(db: Queryable, touched: Map<string, number>, key: { readonly tenant: string; readonly id: string }): Promise<void> {
  const now = performance.now()
  const last = touched.get(key.id)
  if (last !== undefined && now - last < LAST_USED_RESOLUTION_MS) return
  try {
    // `fresh` means another replica wrote within the last minute, as of statement start. `written` means this statement
    // wrote. Neither means the row was locked.
    const result = await runAcrossAllTenants("identity-lookup", () => db.query<{ readonly written: boolean; readonly fresh: boolean | null }>(
      `WITH due AS (
         SELECT tenant, id FROM api_keys
          WHERE tenant = $1 AND id = $2
            AND (last_used_at IS NULL OR last_used_at < clock_timestamp() - interval '1 minute')
            FOR NO KEY UPDATE SKIP LOCKED
       ), written AS (
         UPDATE api_keys SET last_used_at = clock_timestamp()
          WHERE (tenant, id) IN (SELECT tenant, id FROM due)
         RETURNING 1
       )
       SELECT EXISTS (SELECT 1 FROM written) AS written,
              (SELECT last_used_at >= clock_timestamp() - interval '1 minute' FROM api_keys WHERE tenant = $1 AND id = $2) AS fresh`,
      [key.tenant, key.id],
    ))
    const outcome = result.rows[0]
    if (outcome?.written === true || outcome?.fresh === true) {
      if (touched.size >= LAST_USED_CACHE_KEYS) touched.clear()
      touched.set(key.id, now)
    }
  } catch (error) {
    log.warn("api_key.last_used_not_recorded", { key_id: key.id }, error)
  }
}

// A revoked, expired or suspended key comes back as a row that is not `live`, instead of no row: "this hash was never
// issued" is then a separate answer, and the only one the verifier remembers.
export const FIND_API_KEY_SQL = `
SELECT id, tenant, principal_id, secret_hash, capabilities, allowed_space_ids, metadata_scope,
       ${developerAccountApprovalStatusSql("api_keys.tenant")} AS approval_status,
       (revoked_at IS NULL
        AND (expires_at IS NULL OR expires_at > clock_timestamp())
        AND NOT ${developerAccountSuspendedSql("api_keys.tenant")}) AS live
  FROM api_keys
 WHERE secret_hash = $1
`

/**
 * How long a hash with no key row is refused without asking the database again. A request with a bad key is verified
 * twice (tenant scoping, then the route), and a misconfigured client repeats the same bad key; both would otherwise
 * cost a query each time. Only "no such row" is remembered: tokens are generated by the server, so a hash that was
 * never issued does not become valid later, while revocation, expiry and suspension are still read on every request.
 */
const UNKNOWN_KEY_TTL_MS = 30_000
/** Maximum number of hashes remembered in each of the two sets below; when reached the set is cleared. */
const KEY_CACHE_HASHES = 10_000
/**
 * How many lookups for tokens this process has not yet seen verify may run at once. A flood of well-formed random
 * tokens then holds at most this many pooled connections; keys that verified before go straight to the database, so
 * signed-in traffic does not queue behind it. Must stay below the pool size.
 */
const UNPROVEN_LOOKUP_SLOTS = 3

/** Runs at most `slots` tasks at a time, the rest in arrival order. */
function createGate(slots: number): <T>(task: () => Promise<T>) => Promise<T> {
  let free = slots
  const waiting: (() => void)[] = []
  return async (task) => {
    if (free > 0) free -= 1
    else await new Promise<void>((resolve) => { waiting.push(resolve) })
    try {
      return await task()
    } finally {
      // The slot passes directly to the next waiter, so a newcomer cannot overtake the queue.
      const next = waiting.shift()
      if (next === undefined) free += 1
      else next()
    }
  }
}

/**
 * Queries the database on every request for every key that exists, so a revocation takes effect on the next request.
 * Only the absence of a key is remembered for a short time, and lookups for tokens not seen before are limited in
 * number (`UNKNOWN_KEY_TTL_MS`, `UNPROVEN_LOOKUP_SLOTS`): requests without a valid key are not rate limited, and this
 * bounds what they cost.
 *
 * The lookup crosses tenants because its purpose is to find the key's tenant. The lookup key is the hash of a 256-bit
 * random string and cannot be guessed, so locating by the hash index is not a side channel. A match is still compared
 * in constant time so database equality is not the only check.
 *
 * Account approval is checked in the same query, so approving or rejecting takes effect on the next request. Approval
 * is per team and read from the owner's row only; a tenant can have several account rows, and an unfiltered scalar
 * subquery would fail with multiple rows. Pending and rejected accounts are denied regardless of
 * `MIRABASE_DEVELOPER_ACCOUNT_APPROVAL`: the switch only decides whether a new account starts as pending.
 */
export function createApiKeyVerifier(db: Queryable, now: () => number = () => performance.now()): IdentityTokenVerifier {
  const touched = new Map<string, number>()
  /** Hashes with no key row, with the time each stops being trusted. */
  const unknown = new Map<string, number>()
  /** Hashes that verified in this process; their lookups skip the gate. Never a reason to skip the lookup itself. */
  const proven = new Set<string>()
  const unprovenLookup = createGate(UNPROVEN_LOOKUP_SLOTS)
  const isUnknown = (id: string): boolean => {
    const until = unknown.get(id)
    if (until === undefined) return false
    if (now() < until) return true
    unknown.delete(id)
    return false
  }
  return Object.freeze({
    async verifyAccessToken(token: string): Promise<TokenVerificationResult> {
      if (!API_KEY_TOKEN.test(token)) return { ok: false }
      const hash = hashApiKeyToken(token)
      const hashId = hash.toString("base64")
      if (isUnknown(hashId)) return { ok: false }
      // The absence is recorded before the gate's slot is released, so copies of one bad token that queued together
      // are answered from memory and need one query, not one each.
      const lookup = async (): Promise<ApiKeyRow | undefined> => {
        if (isUnknown(hashId)) return undefined
        const result = await runAcrossAllTenants("identity-lookup", () => db.query<ApiKeyRow>(FIND_API_KEY_SQL, [hash]))
        const found = result.rows[0]
        if (found === undefined) {
          if (unknown.size >= KEY_CACHE_HASHES) unknown.clear()
          unknown.set(hashId, now() + UNKNOWN_KEY_TTL_MS)
        }
        return found
      }
      const row = proven.has(hashId) ? await lookup() : await unprovenLookup(lookup)
      if (row === undefined) return { ok: false }
      const stored = Buffer.from(row.secret_hash)
      if (stored.length !== hash.length || !timingSafeEqual(stored, hash)) return { ok: false }
      if (!row.live) {
        proven.delete(hashId)
        return { ok: false }
      }
      if (proven.size >= KEY_CACHE_HASHES) pro
```

### Core Architecture Module: `apps/mirabase-engine/src/access/auth/capabilities.ts`
```
import { forbidden, resourceNotFound } from "./errors.js"
import type { AuthContext, Capability, TenantId } from "./model.js"

export type TenantScopedObject = {
  readonly tenant_id: TenantId
}

export function hasCapability(context: AuthContext, capability: Capability): boolean {
  return context.capabilities.includes(capability)
}

export function requireCapability(context: AuthContext, capability: Capability): void {
  if (!hasCapability(context, capability)) throw forbidden(capability)
}

export function requireAccessibleObject<T extends TenantScopedObject>(
  context: AuthContext,
  value: T | undefined,
  capability: Capability,
): T {
  if (
    value === undefined
    || value.tenant_id !== context.tenant_id
    || !hasCapability(context, capability)
  ) throw resourceNotFound()
  return value
}

export function canReadKnowledge(context: AuthContext): boolean {
  return hasCapability(context, "knowledge:read")
}

export function canAnswerKnowledge(context: AuthContext): boolean {
  return hasCapability(context, "knowledge:answer")
}

export function canWriteKnowledge(context: AuthContext): boolean {
  return hasCapability(context, "knowledge:write")
}

export function canManageKnowledge(context: AuthContext): boolean {
  return hasCapability(context, "knowledge:manage")
}

export function canCreateMemoryCandidate(context: AuthContext): boolean {
  return hasCapability(context, "memory:candidate")
}

export function canConfirmMemory(context: AuthContext): boolean {
  return hasCapability(context, "memory:confirm")
}

```

### Core Architecture Module: `apps/mirabase-engine/src/access/auth/console-principal.ts`
```
import type { AuthContext } from "./index.js"

/** Role of a person in the team. */
export type TeamRole = "owner" | "admin" | "member"

/**
 * Console session, recognized from the hosted console's cookie and placed in the request context. Open code reads only
 * whether the request came in with a session and these fields; sessions are read and written by the hosted modules.
 */
export type ConsoleSession = {
  readonly sessionId: string
  readonly accountId: string
  readonly tenant: string
  readonly termsVersion: string | null
  /** Role of this person in the team. In a tenant with a single account row, that row is `owner`. */
  readonly role: TeamRole
  /**
   * The team is still pending approval, read from the owner's row like the key check. The session gate then allows only
   * `PENDING_SESSION_ROUTES`. A rejected team has no session at all.
   */
  readonly awaitingApproval: boolean
  /**
   * The session identity is the account row's own principal. Roles and capabilities come from the directory; there is
   * no intersection with a key.
   */
  readonly auth: AuthContext
}

```

### Core Architecture Module: `apps/mirabase-engine/src/access/auth/context.ts`
```
import { accountDenied, identityOverride, unauthorized } from "./errors.js"
import {
  AGENT_ROLE,
  DEFAULT_AGENT_CAPABILITIES,
  DirectoryPrincipalSchema,
  type AuthContext,
  type AuthRequestInput,
  type AuthServices,
} from "./model.js"

const MAX_BEARER_TOKEN_LENGTH = 16_384
const SERVER_CONTROLLED_FIELDS = [
  "tenant_id",
  "tenantId",
  "user_id",
  "userId",
  "principal_id",
  "principalId",
  "roles",
  "entitlements",
  "capabilities",
] as const
const NORMALIZED_SERVER_CONTROLLED_FIELDS = new Set(
  SERVER_CONTROLLED_FIELDS.map((field) => field.toLowerCase().replaceAll("_", "")),
)

export type OverrideInputRoot = "request" | "query" | "body" | "header"

function isServerControlledField(field: string): boolean {
  return SERVER_CONTROLLED_FIELDS.some((candidate) => candidate === field)
}

function findOverride(value: unknown, path: string, visited: Set<unknown>): string | undefined {
  if (value === null || typeof value !== "object" || visited.has(value)) return undefined
  visited.add(value)

  if (Array.isArray(value)) {
    for (const [index, item] of value.entries()) {
      const found = findOverride(item, `${path}[${index}]`, visited)
      if (found !== undefined) return found
    }
    return undefined
  }

  for (const [field, nested] of Object.entries(value)) {
    const fieldPath = `${path}.${field}`
    if (isServerControlledField(field)) return fieldPath
    const found = findOverride(nested, fieldPath, visited)
    if (found !== undefined) return found
  }
  return undefined
}

export function assertNoAuthContextOverrides(
  value: unknown,
  root: OverrideInputRoot = "request",
): void {
  const field = findOverride(value, root, new Set<unknown>())
  if (field !== undefined) throw identityOverride(field)
}

/** Public HTTP headers never carry identity coordinates; accept only the verified JWT/directory. */
export function assertNoAuthContextHeaderOverrides(
  headers: Readonly<Record<string, string>>,
): void {
  for (const name of Object.keys(headers)) {
    const normalized = name.toLowerCase().replaceAll("-", "_")
    const unprefixed = normalized.replace(/^x_(?:mirabase_)?/, "")
    if (NORMALIZED_SERVER_CONTROLLED_FIELDS.has(unprefixed.replaceAll("_", ""))) {
      throw identityOverride(`header.${name.toLowerCase()}`)
    }
  }
}

function unique<T>(values: readonly T[]): readonly T[] {
  return Object.freeze([...new Set(values)])
}

export async function resolveAuthContext(
  request: AuthRequestInput,
  services: AuthServices,
): Promise<AuthContext> {
  if (request.query !== undefined) assertNoAuthContextOverrides(request.query, "query")
  if (request.body !== undefined) assertNoAuthContextOverrides(request.body, "body")

  const bearer = request.authorization === undefined
    ? undefined
    : /^Bearer ([^\s,]+)$/i.exec(request.authorization)?.[1]
  if (bearer === undefined || bearer.length > MAX_BEARER_TOKEN_LENGTH) throw unauthorized()

  const verified = await services.verifier.verifyAccessToken(bearer)
  if (!verified.ok) throw verified.account_denied === undefined ? unauthorized() : accountDenied(verified.account_denied)

  const directoryRecord = await services.directory.findPrincipal(verified.identity)
  const parsed = DirectoryPrincipalSchema.safeParse(directoryRecord)
  if (!parsed.success) throw unauthorized()

  const roles = unique(parsed.data.roles)
  const capabilities = parsed.data.capabilities
    ?? (roles.includes(AGENT_ROLE) ? DEFAULT_AGENT_CAPABILITIES : [])
  const apiKey = verified.api_key
  // The identity row and the key row live in two tables; a mismatch means the directory is corrupted. Return 401
  // instead of trusting either side.
  if (apiKey !== undefined
    && (apiKey.principal_id !== parsed.data.principal_id || apiKey.tenant_id !== parsed.data.tenant_id)) {
    throw unauthorized()
  }
  return Object.freeze({
    principal_id: parsed.data.principal_id,
    tenant_id: parsed.data.tenant_id,
    roles,
    entitlements: unique(parsed.data.entitlements),
    capabilities: unique(apiKey === undefined ? capabilities
      : capabilities.filter((capability) => apiKey.capabilities.includes(capability))),
    ...(verified.delegation === undefined ? {} : { delegation: verified.delegation }),
    ...(apiKey === undefined ? {} : { api_key: Object.freeze({
      key_id: apiKey.key_id,
      ...(apiKey.allowed_space_ids === undefined ? {} : { allowed_space_ids: apiKey.allowed_space_ids }),
      ...(apiKey.metadata_scope === undefined ? {} : { metadata_scope: apiKey.metadata_scope }),
      ...(apiKey.oauth === undefined ? {} : { oauth: apiKey.oauth }),
    }) }),
  })
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #526** (2026-12-24): **feat(sdk)!: keep context with its own user message, so the provider's prompt cache stays usable**
  *Symptoms*: ## What and why  The wrappers that add memory to a model call put the context of the newest question into the system prompt. The system prompt comes before the whole conversation, so every new question changed the start of the request. The model provider's prompt cache was then missed for the whole history. Anthropic also documents that its newer models refuse a request (400) when anything before a replayed thinking block has changed.  Now a context block belongs to the user message it was read for. It goes at the end of that message, and every later request sends the same text there again. As long as a conversation only grows at its end, each request is a complete prefix of the next one. There is no option to set.  This covers:  - TypeScript SDK: `wrapOpenAI` (Chat and Responses), `wrapAnthropic`, `autoMemory` - Python SDK: `wrap_openai`, `wrap_anthropic`, `auto_memory`, sync and async - `@mirabase/vercel-ai` and `@mirabase/mastra` - `mirabase-llamaindex`: a new `MirabaseMemory`. A plain `Memory` with our block still puts the context into the system message.  How it behaves:  - The caller's messages are never changed. The wrapper remembers what it sent, by session, Space and budget: the 1,000 conversations used last, up to 16 million characters. Whole conversations are dropped, not single entries. - A turn whose read fails or is turned off adds nothing and still carries the earlier blocks. Tool results in user messages are not a new turn. - In a shortened or edited history, 

- **Issue #524** (2026-12-24): **fix(sdk): keep changes made while the first long poll of a watch is lost**
  *Symptoms*: ## What went wrong  `changes.watch` in the TypeScript and Python SDKs starts from now when it gets no cursor. Its first request was a long poll without a cursor. If the reply to that request was lost, the retry had no cursor either, and the service read that as "from now" again. A change made in between was never delivered, and nothing said so.  ## What happens now  - Without a cursor, the stream first reads the feed once without waiting (`wait=0`). That gives it a position. - Every long poll then continues from that cursor, so a lost reply is asked for again from the same place. - The first read is retried in the same way as the long polls.  ## Good to know  - A stream without a cursor makes one more request when it starts. - The stream starts when the first read succeeds. Earlier changes are not delivered, as before. - A stream that is given a cursor behaves as before. - No change to the API, the engine or the Go SDK. The Go SDK has no `watch` yet; #457 adds one and needs the same first read.  `docs/sdks.md` now describes `changes.watch`, and the comments in both SDKs say how it starts.  ## Tests  Two new tests in each SDK: a change made while the first long poll is lost is delivered, and the first read is retried. Two existing tests now also check the `wait` that is sent. With the old code, both new tests and one of the existing ones fail in each SDK.  - TypeScript SDK: 632 tests pass; type check, lint, generated-code check and build pass. - Python SDK: 429 tests pass on e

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

### Incident Patch 1: `28c6f227` (2026-12-23)
**Commit Message**: build: read PDFs with unpdf 3 and e-mail with postal-mime 4 (#477)

* build: read PDFs with unpdf 3 and e-mail with postal-mime 4

Replaces the Dependabot pull requests #401 and #403. Both change stored text, so they share one parser version (4 to 5)
and users reprocess once.

- unpdf 3 (PDF.js 6.5): a glyph with its own combining mark no longer splits a word (Thai, Hindi, decomposed accents).
- postal-mime 4 needs two repairs in email.ts: text without a declared charset is still recognized as GBK, and a byte
  order mark, a `>From ` line or a line wrapped without indentation in the headers no longer turns the MIME source
  into the stored text.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Signed-off-by: boluobobo <[REDACTED_EMAIL]>

* fix(engine): keep e-mail text whole when headers or charsets are broken

Applies the review of the previous commit, whose header repair covered only messages with Content-Type below the
broken line and could remove body text.

- A broken header line is indented and never removed, with or without a Content-Type before or after it. A body that
  mentions header fields stays as it is, and CR CR LF line ends are read.
- Content-Type and Content-Di

**File**: `CHANGELOG.md` (modified, +18/-0)
```diff
@@ -168,6 +168,24 @@ Template for each release. Keep the headings in this order and leave out the emp
   not show, are no longer part of the text. Existing files keep their old text until their content changes or they are
   reprocessed with `POST /v2/entries/{entry_id}/reprocess`, which can make model calls (see
   [Upgrading](docs/self-hosting.md#upgrading)).
+- Parser version 5 → 6 (`PARSER_VERSION` in `@mirabase/document-parsing`), for PDF and e-mail files. PDFs are read with
+  unpdf 3 (PDF.js 6.5): a glyph that carries its own combining mark, as in Thai, Hindi and Latin text with decomposed
+  accents, no longer puts a space or a line break inside the word. A PDF in which the data of a page is damaged was
+  refused; it is now stored with the text up to the damage, and the downgrade list names the page only when almost no
+  text of it is left. In a malformed PDF whose Chinese, Japanese or Korean font has a predefined encoding and no font
+  descriptor, the text in that font is left out, its Latin letters and digits included, as it already was when the font
+  has a descriptor; before, the Chinese, Japanese and Korean characters came out as wrong letters. E-mail is read with
+  postal-mime 4: recipients keep their order, the first of two `Subject` lines counts, an HTML body that names its
+  charset in a `<meta>` tag is read with it, a header line wrapped without indentation is kept as part of its field, a
+  multipart message without a boundary is read, and so is a message saved as UTF-16. Of a text in the charsets
+  iso-2022-kr, iso-2022-cn and hz-gb-2312, which postal-mime 4 does not decode, only the ASCII characters are readable,
+  and the downgrade list says so. A forwarded message encoded as base64 or quoted-printable is listed as an attachment
+  instead of being quoted in the text, so search no longer finds the text inside it. So is a message forwarded more
+  than 100 times over, or more than 10 times in an e-mail of about 30 MB. For e-mail text that names no charset and is
+  not UTF-8: a base64 or quoted-printable part is read as windows-1252, and when no known encoding fits an unencoded
+  message, it is still read as UTF-8 and the Entry's downgrade list now says so. Existing files keep their old text
+  until their content changes or they are reprocessed with `POST /v2/entries/{entry_id}/reprocess`, which can make
+  model calls (see [Upgrading](docs/self-hosting.md#upgrading)).
 - `mirabase-openai-agents` accepts `openai-agents` up to 0.28 (it was below 0.26).
 - `@mirabase/migrate`: the error for two files that would be written to one path now names both source files.
 - The starter demo without a chat model now prints a compact context pack for the edited launch plan, its citation and
```

**File**: `apps/mirabase-engine/package.json` (modified, +1/-1)
```diff
@@ -40,7 +40,7 @@
     "markdown-it": "15.0.3",
     "pg": "^8.23.0",
     "pino": "^10.3.1",
-    "postal-mime": "^2.7.5",
+    "postal-mime": "^4.2.2",
     "standardwebhooks": "1.1.1",
     "turndown": "^7.2.4",
     "undici": "7.30.5",
```

**File**: `apps/mirabase-engine/src/adapters/email.ts` (modified, +397/-34)
```diff
@@ -22,8 +22,13 @@ const MAX_EMAIL_BYTES = 32 * 1024 * 1024
 // placeholder.
 const EMAIL_BASE_URL = "https://mail.invalid/"
 
+/** A folded header field keeps its line break as a TAB or several spaces; a title or a name is one line. */
+function oneLine(text: string): string {
+  return text.replace(/\s+/gu, " ").trim()
+}
+
 function formatMailbox(mailbox: { readonly name: string; readonly address?: string | undefined }): string {
-  const name = mailbox.name.trim()
+  const name = oneLine(mailbox.name)
   const address = mailbox.address?.trim() ?? ""
   if (name === "") return address
   if (address === "") return name
@@ -52,39 +57,395 @@ function strippedHtml(html: string): string {
 }
 
 const REPLACEMENT_CHARACTER = "\uFFFD"
-// The Content-Type header of a text body part (possibly folded). Used to add a charset only to text/* parts that
-// declare none.
-const TEXT_CONTENT_TYPE_HEADER = /^content-type:[ \t]*text\/[^\r\n]*(?:\r?\n[ \t][^\r\n]*)*/gimu
+const BYTE_ORDER_MARK = "\u00EF\u00BB\u00BF"
+// What postal-mime accepts in a header block: a fold, the `From ` line of a mailbox file, a field.
+const HEADER_LINE = /^(?:[ \t]|From |[!-9;-~]*[ \t]*:)/u
+// Fields that show that the header block goes on. A body line such as "Note: ..." has the form of a field, too.
+const MAIL_FIELD =
+  /^(?:from|to|cc|bcc|reply-to|subject|date|message-id|in-reply-to|references|received|mime-version|content-[a-z-]+)[ \t]*:/iu
+const FIELD_NAME = /^[!-9;-~]+(?=:)/u
+const SPACED_FIELD_NAME = /^([!-9;-~]+)[ \t]+(?=:)/u
+// `name="a: b"` has the form of a field, too; below a line that ends in `;` it is a parameter.
+const PARAMETER = /^[a-z][\w*-]*=/iu
+// Below such a field a line of text is not the start of the body: that is a delimiter, base64 or another header block.
+const STRUCTURED_BODY = /^content-(?:transfer-encoding[ \t]*:[ \t]*base64|type[ \t]*:[ \t]*(?:multipart|message)\/)/iu
+const BASE64_FIELD = /^content-transfer-encoding[ \t]*:[ \t]*base64/iu
+const QUOTED_PRINTABLE_FIELD = /^content-transfer-encoding[ \t]*:[ \t]*quoted-printable/iu
+// A line of base64. One word of a wrapped subject is none: it is short and has no digit and no capital inside.
+const BASE64_LINE = /^(?=.{8})(?=.*(?:[a-z][A-Z]|[0-9+/=])|.{40})(?:[A-Za-z0-9+/]{4})+(?:[A-Za-z0-9+/]{2}==|[A-Za-z0-9+/]{3}=)?\s*$/u
+// The fields whose value is complete unless it ends in `;` or inside quotes.
+const PARAMETER_FIELD = /^content-(?:type|disposition|transfer-encoding)[ \t]*:/iu
+const BOUNDARY = /;\s*boundary\s*=\s*(?:"([^"\\]*(?:\\.[^"\\]*)*)"|([^\s;]+))/iu
+// `boundary*=us-ascii''abc` and `boundary*0=ab; boundary*1=c` (RFC 2231).
+const BOUNDARY_SECTION = /;\s*boundary\*(\d*)\*?\s*=\s*(?:"([^"]*)"|([^\s;]+))/giu
+// A forwarded message with one of these is an attachment, which is not read.
+const ENCODED_OR_ATTACHED = /^content-(?:transfer-encoding:[ \t]*(?:base64|quoted-printable)|disposition:[ \t]*attachment)/iu
+// postal-mime decodes a text in one of these charsets, English words included, to a single U+FFFD.
+const UNREADABLE_CHARSET = "(?:(?:cs)?iso-?2022-?kr|iso-2022-cn(?:-ext)?|hz-gb-2312)(?![\\w-])"
+const UNREADABLE_CHARSET_IN_WORD = new RegExp(`(=\\?)${UNREADABLE_CHARSET}`, "giu")
+// `charset=" iso-2022-kr "` and `charset*=us-ascii'en'iso-2022-kr` (RFC 2231) name it, too.
+const UNREADABLE_CHARSET_IN_TYPE =
+  new RegExp(`(\\bcharset\\s*(?:\\*0?\\*?\\s*)?=[\\s"']*(?:[^\\s"';=]{0,64}'[^\\s"';=]{0,64}')?)${UNREADABLE_CHARSET}`, "giu")
+// `filename*=iso-2022-kr''report.pdf` (RFC 2231).
+const UNREADABLE_CHARSET_OF_PARAMETER = new RegExp(`(\\*\\s*=\\s*"?)${UNREADABLE_CHARSET}(?=')`, "giu")
+// Names of UTF-16 that postal-mime 4 does not know. It reads the text as single bytes with a NUL between the letters.
+const UTF16_NAME = "((?:cs)?unicode|unicodefeff|unicodefffe|iso-10646-ucs-2|ucs-2)"
+const UTF16_IN_TYPE = new RegExp(`(\\bcharset\\s*=[\\s"']*)${UTF16_NAME}(?![\\w-])`, "giu")
+const UTF16_IN_WORD = new RegExp(`(=\\?)${UTF16_NAME}(\\?[bq]\\?)([^?\\s]*)`, "giu")
+const CONTENT_TYPE_FIELD = /^content-type:[^\n]*(?:\n[ \t][^\n]*)*/gimu
+const PARAMETERS_FIELD = /^content-(?:type|disposition):[^\n]*(?:\n[ \t][^\n]*)*/gimu
+const CHARSET_PARAMETER = /charset\s*(?:\*\d*\*?\s*)?=/iu
+const UNREADABLE_CHARSET_IN_META = new RegExp(`<meta\\b[^<>]*\\bcharset\\s*=["'\\s]*${UNREADABLE_CHARSET}`, "iu")
+// postal-mime refuses a message with more header bytes, of which every line counts for 64, more parts or more addresses
+// in forwarded messages. Its own limits (2 MiB, 10,000 and 10,000) are for the whole message, which a list digest of a
+// few hundred kilobytes exceeds; the time and the memory of a parse are bounded by the extraction pool.
+const LIMITS = { maxHeadersSize: MAX_EMAIL_BYTES, maxPartCount: 100_000, maxForwardedAddresses: 500_000 }
+
+/**
+ * Reads a message with LIMITS. A forward inside more than 10 others is an attachment to postal-mime, which is not read,
+ * because each level keeps a copy of what is below it. A small me
```

**File**: `apps/mirabase-engine/src/adapters/parse-inputs-audit.test.ts` (modified, +437/-0)
```diff
@@ -313,6 +313,443 @@ describe("email body", () => {
     expect((parsed.meta?.["downgrades"] as readonly string[]).join("；")).toContain("decoded as gbk")
   })
 
+  test("text without a declared charset is not guessed when it is UTF-8 or names its charset in a <meta> tag", async () => {
+    const mixed = await parseEmailFile({
+      bytes: eml(
+        'From: a@example.com\nSubject: s\nMIME-Version: 1.0\nContent-Type: multipart/mixed; boundary="M"\n\n'
+          + "--M\nContent-Type: text/plain\n\n各位同事：本月报销。\n--M\nContent-Type: text/plain; charset=gb2312\n\n",
+        gbk("请于周五前提交。\r\n--M--\r\n"),
+      ),
+      filename: "m.eml",
+      mime: "message/rfc822",
+    })
+    expect(mixed.content).toContain("各位同事：本月报销。")
+    expect(mixed.content).toContain("请于周五前提交。")
+    expect(mixed.meta?.["downgrades"]).toBeUndefined()
+    const html = await parseEmailFile({
+      bytes: eml(
+        "From: a@example.com\nSubject: s\nMIME-Version: 1.0\nContent-Type: text/html\n\n",
+        gbk("<html><head><meta charset=gb2312></head><body><p>本月报销请于周五前提交。</p></body></html>"),
+      ),
+      filename: "m.eml",
+      mime: "message/rfc822",
+    })
+    expect(html.content).toContain("本月报销请于周五前提交。")
+    expect((html.meta?.["downgrades"] as readonly string[]).join("; ")).not.toContain("sniffed")
+  })
+
+  test.each([
+    ["that names UTF-8", '<meta charset="utf-8">'],
+    ["after the first 1,024 bytes", `<style>${"a{b:c}".repeat(200)}</style><meta charset=gb2312>`],
+  ])("a <meta> tag %s does not keep a GBK body from being recognized", async (_name, head) => {
+    const parsed = await parseEmailFile({
+      bytes: eml(
+        "From: a@example.com\nSubject: s\nMIME-Version: 1.0\nContent-Type: text/html\n\n",
+        gbk(`<html><head>${head}</head><body><p>本月报销请于周五前提交。</p></body></html>`),
+      ),
+      filename: "m.eml",
+      mime: "message/rfc822",
+    })
+    expect(parsed.content).toContain("本月报销请于周五前提交。")
+    expect((parsed.meta?.["downgrades"] as readonly string[]).join("; ")).toContain("decoded as gbk")
+  })
+
+  test("a GBK message without any Content-Type is recognized", async () => {
+    const parsed = await parseEmailFile({
+      bytes: eml("From: a@example.com\nSubject: s\n\n", gbk("各位同事：本月报销请于周五前提交。")),
+      filename: "m.eml",
+      mime: "message/rfc822",
+    })
+    expect(parsed.content).toContain("本月报销请于周五前提交。")
+  })
+
+  test("8-bit bytes of a part that declares its charset cause no guess for an ASCII part without one", async () => {
+    const parsed = await parseEmailFile({
+      bytes: eml(
+        'From: a@example.com\nSubject: s\nMIME-Version: 1.0\nContent-Type: multipart/mixed; boundary="M"\n\n'
+          + "--M\nContent-Type: text/plain\n\nplain words\n--M\nContent-Type: text/plain; charset=iso-8859-1\n\n",
+        Buffer.from("caf\u00E9\r\n--M--\r\n", "latin1"),
+      ),
+      filename: "m.eml",
+      mime: "message/rfc822",
+    })
+    expect(parsed.content).toContain("plain words")
+    expect(parsed.content).toContain("caf\u00E9")
+    expect(parsed.meta?.["downgrades"]).toBeUndefined()
+  })
+
+  test("one damaged byte in UTF-8 text without a declared charset costs one character, and the downgrade is recorded", async () => {
+    const parsed = await parseEmailFile({
+      bytes: eml(
+        "From: a@example.com\nSubject: s\nMIME-Version: 1.0\nContent-Type: text/plain\n\n",
+        Buffer.concat([Buffer.from("各位同事：本月报销。"), Buffer.from([0xff]), Buffer.from("请于周五前提交。")]),
+      ),
+      filename: "m.eml",
+      mime: "message/rfc822",
+    })
+    expect(parsed.content).toContain("各位同事：本月报销。\uFFFD请于周五前提交。")
+    expect((parsed.meta?.["downgrades"] as readonly string[]).join("; ")).toContain("invalid bytes replaced")
+  })
+
+  const MAIL_SOURCE = 'From: a@example.com\nSubject: s\nMIME-Version: 1.0\nContent-Type: multipart/mixed; boundary="M"\n\n'
+    + "--M\nContent-Type: text/plain; charset=utf-8\n\nbody text,\n"
+    + "--M\nContent-Type: application/pdf; name=a.pdf\nContent-Transfer-Encoding: base64\n\nJVBERi0xLjQ=\n--M--\n"
+
+  const WRAPPED_LINE = "References: <a@example.com>\n<b@example.com>\n" + MAIL_SOURCE
+
+  test.each([
+    ["a byte order mark", encoder.encode("\uFEFF" + MAIL_SOURCE)],
+    ["UTF-16 with a byte order mark", Buffer.from("\uFEFF" + MAIL_SOURCE, "utf16le")],
+    ["UTF-16 with the high byte first", Buffer.from("\uFEFF" + MAIL_SOURCE, "utf16le").swap16()],
+    ["the >From line of a mailbox export", encoder.encode(">From a@example.com Mon Jul 27 09:15:00 2026\n" + MAIL_SOURCE)],
+    ["a line wrapped without indentation", encoder.encode(WRAPPED_LINE)],
+    ["the same with CRLF", encoder.encode(WRAPPED_LINE.replaceAll("\n", "\r\n"))],
+    ["the same with CR CR LF", encoder.encode(WRAPPED_LINE.replaceAll("\n", "\r\r\n"))],
+    ["a boundary wrapped without indentation", encoder.encode(MAIL_SOURCE.replace("; boundary", ";\nboundary"))],
+    ["part parameters wrapped without indentation", encoder.encode(MAIL_SOURCE.rep
```

**File**: `docs/self-hosting.md` (modified, +1/-1)
```diff
@@ -921,7 +921,7 @@ A starter installed with `scripts/install.sh` is not a Git clone. Run the instal
 
 **From a release to a build of `main` or of your own changes.** `main` names the published image of the latest release, not the code in your checkout, so `docker compose pull engine` and `up` after a `git pull` keep running that release. To run your build, point `MIRABASE_IMAGE` at the image you built: put `MIRABASE_IMAGE=mirabase-engine:local` in `.env`, replacing any `MIRABASE_IMAGE` line already there (the Docker Hub line of the [README](../README.md) is one), and start with `docker compose up -d --build --wait` (the starter: `docker compose -f compose.quickstart.yml up -d --build --wait`). The build takes 6 to 15 minutes; `pull` has nothing to fetch for a local image. Take the backup first, and read the migrations in the `[Unreleased]` entry of `CHANGELOG.md`: migrations run on start and are not undone by going back to the release, only by restoring the backup. The all-in-one image from a checkout is built on your engine image, not on the release's: `docker build -f apps/mirabase-engine/Dockerfile -t mirabase-engine:local .`, then `docker build -f deploy/all-in-one/Dockerfile --build-arg ENGINE_IMAGE=mirabase-engine:local -t mirabase-all-in-one:local .`, and run `mirabase-all-in-one:local` in place of `mirabase/mirabase:<version>`. A volume that your build has migrated does not go back to a release's image: restore a backup for that.
 
-**Files processed before the upgrade.** An upgrade does not reprocess stored files. When a release changes how a file type is read, files already stored keep the text and chunks they had until their content changes or they are reprocessed. 0.11.5 is one such release: the PDF parser (parser version 3 to 4) folds Kangxi radical and CJK radical supplement code points in a PDF's text layer to the unified ideographs (`⾦额` becomes `金额`) and takes the first line as the title when the metadata title is a file name. Search finds PDFs written before the upgrade by their old text. 0.12.0 is another (parser version 4 to 5): HTML mail, HTML files, saved web pages and e-books keep all their text when a page leaves out `<html>`, `<head>` or `<body>`. A file like this that was stored before the upgrade can be missing all or part of its text, so search may not find it. To redo a file, `POST /v2/entries/{entry_id}/reprocess` (no body, or `{"reason":"reprocess"}`) creates a new version from the stored original and runs normal processing again, with any model calls and their costs; poll `GET /v2/entries/{entry_id}/processing` or `GET /v2/versions/{version_id}/status` for the result. Each release's changelog says which parsers moved, under "Changed".
+**Files processed before the upgrade.** An upgrade does not reprocess stored files. When a release changes how a file type is read, files already stored keep the text and chunks they had until their content changes or they are reprocessed; writing the same bytes with the same media type again creates no new version. 0.11.5 is one such release: the PDF parser (parser version 3 to 4) folds Kangxi radical and CJK radical supplement code points in a PDF's text layer to the unified ideographs (`⾦额` becomes `金额`) and takes the first line as the title when the metadata title is a file name. Search finds PDFs written before the upgrade by their old text. 0.12.0 is another (parser version 4 to 6): HTML mail, HTML files, saved web pages and e-books keep all their text when a page leaves out `<html>`, `<head>` or `<body>`; words in PDFs with Thai, Hindi or decomposed accents no longer get spaces inside them; a PDF with a damaged page, which was refused, is stored with the text up to the damage; and a forwarded message encoded as base64 or quoted-printable is listed as an attachment of the e-mail instead of being part of its text. An HTML page like this that was stored before the upgrade can be missing all or part of its text, so search may not find it. To redo a file, `POST /v2/entries/{entry_id}/reprocess` (no body, or `{"reason":"reprocess"}`) creates a new version from the stored original and runs normal processing again, with any model calls and their costs; poll `GET /v2/entries/{entry_id}/processing` or `GET /v2/versions/{version_id}/status` for the result. Each release's changelog says which parsers moved, under "Changed".
 
 A release whose migrations are all marked compatible can be migrated while the previous version runs. Its changelog says so under "Migrations". Still stop the engine for the backup in step 3; then start the previous version again and run `node dist/migrate-rolling.js` instead of `migrate.js` in step 4.
 
```

**File**: `packages/document-parsing/package.json` (modified, +1/-1)
```diff
@@ -21,7 +21,7 @@
     "lint": "biome lint --error-on-warnings ."
   },
   "dependencies": {
-    "unpdf": "^1.6.2"
+    "unpdf": "^3.0.0"
   },
   "devDependencies": {
     "typescript": "^6.0.3",
```

**File**: `packages/document-parsing/src/adapters/pdf-text.ts` (modified, +2/-2)
```diff
@@ -27,12 +27,12 @@ export function createPdfTextExtractor(): PdfTextExtractor {
  * already extracted.
  */
 async function metadataTitle(
-  getMeta: (data: Uint8Array) => Promise<{ readonly info: Record<string, unknown> }>,
+  getMeta: (data: Uint8Array) => Promise<{ readonly info: { readonly Title?: unknown } }>,
   file: { readonly bytes: Uint8Array | ArrayBuffer },
 ): Promise<string | undefined> {
   try {
     const { info } = await getMeta(new Uint8Array(file.bytes))
-    return typeof info['Title'] === 'string' ? info['Title'] : undefined
+    return typeof info.Title === 'string' ? info.Title : undefined
   } catch {
     return undefined
   }
```

**File**: `packages/document-parsing/src/domain/version.ts` (modified, +5/-1)
```diff
@@ -12,5 +12,9 @@
  * title that is the file name of another format (`q4-review.html`) gives way to the first line.
  *
  * "5": HTML pages (files, mail, saved pages, e-book chapters) that leave out <html>, <head> or <body> keep their text.
+ *
+ * "6": PDFs are read with unpdf 3 (PDF.js 6.5), where a glyph with its own combining mark no longer splits a word and
+ * a damaged page keeps the text above the damage, and e-mail with postal-mime 4, which reads recipients, repeated
+ * fields, encoded forwards and charsets differently.
  */
-export const PARSER_VERSION = "5"
+export const PARSER_VERSION = "6"
```

---

### Incident Patch 2: `2f04ac1b` (2026-12-23)
**Commit Message**: fix(all-in-one): stop PostgreSQL in time when the engine or the model server hangs (#498)

* fix(all-in-one): stop PostgreSQL in time when the engine or the model server hangs

start.sh waited for the engine and then for Ollama without a limit before it
told PostgreSQL to stop. On a machine short of CPU, or with either process
stuck, docker stop reached its 10 seconds first: exit code 137 and crash
recovery at the next start.

The engine now gets its drain time plus 3 seconds, then it is killed. Ollama is
waited for after PostgreSQL, for one second. The first load of the embedding
model runs in the background, so that a stop does not wait for it. The smoke
test freezes the engine and requires a clean PostgreSQL shutdown.

The API and configuration pages said that memory dreaming proposes merges and
corrections; only its model-judged stage does, and that is off by default.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Signed-off-by: boluobobo <[REDACTED_EMAIL]>

* fix(all-in-one): read the drain settings the way the engine does

The limit for stopping the engine misread two values the engine accepts.
With 08, the shell's arithmetic failed and the engine got no limit at all.
Wi

**File**: `CHANGELOG.md` (modified, +8/-0)
```diff
@@ -215,6 +215,14 @@ Template for each release. Keep the headings in this order and leave out the emp
 
 ### Fixed
 
+- All-in-one image: PostgreSQL is told to stop in time when the engine or the model server is slow or stuck. The stop
+  waited for both without a limit, so on an overloaded machine `docker stop` could reach its 10 seconds first (exit
+  code 137, and PostgreSQL crash recovery at the next start). The engine now gets its drain time plus 3 seconds, 5 in
+  this image, and the model server no longer comes before PostgreSQL. A stop while the embedding model is being loaded
+  for the first time no longer waits for that to finish. The smoke test stops a container whose engine is frozen.
+- Documentation: memory dreaming proposes merges and corrections only with its model-judged stage, which is off by
+  default, and never compares memories written with `POST /v2/memories`. The API and configuration pages, the
+  glossary and the AWS template said that dreaming itself proposes them.
 - A text file that was found right after the write no longer disappears from search when indexing it then fails for a
   reason outside the text: the embedding service did not answer, was over its limit or refused the deployment's request,
   the worker stopped (out of memory, for one), or the search index or file store did not answer. The latest version stays
```

**File**: `deploy/all-in-one/embeddings.sh` (modified, +7/-2)
```diff
@@ -38,8 +38,13 @@ start_bundled_embeddings() {
   if ! run_as node env OLLAMA_HOST="$OLLAMA_ADDRESS" ollama show "$EMBED_ALIAS" > /dev/null 2>&1; then
     # shellcheck disable=SC2016 # expanded by the inner shell
     run_as node sh -c 'printf "FROM %s\n" "$1" > "$2"' sh "$DATA/models/$MODEL_FILE" "$DATA/ollama/Modelfile"
-    run_as node env OLLAMA_HOST="$OLLAMA_ADDRESS" HOME="$DATA/ollama" ollama create "$EMBED_ALIAS" -f "$DATA/ollama/Modelfile" > /dev/null 2>&1 \
-      || { log "could not load the embedding model into Ollama (see $DATA/ollama.log)"; exit 1; }
+    # Copies the model file, which can take longer than `docker stop` waits: in the background, like the download.
+    ( exec_as node env OLLAMA_HOST="$OLLAMA_ADDRESS" HOME="$DATA/ollama" ollama create "$EMBED_ALIAS" -f "$DATA/ollama/Modelfile" ) \
+      > /dev/null 2>&1 &
+    # shellcheck disable=SC2034 # read by start.sh, which sources this file
+    fetch_pid=$!
+    wait "$fetch_pid" || { fetch_pid=""; log "could not load the embedding model into Ollama (see $DATA/ollama.log)"; exit 1; }
+    fetch_pid=""
   fi
   export MIRABASE_EMBEDDING=local
   export MIRABASE_EMBED_URL=http://$OLLAMA_ADDRESS/v1
```

**File**: `deploy/all-in-one/smoke.sh` (modified, +21/-0)
```diff
@@ -64,6 +64,27 @@ docker stop -t 10 "$NAME" >/dev/null
 code=$(docker inspect -f '{{.State.ExitCode}}' "$NAME")
 [ "$code" = 0 ] || { echo "serve: docker stop -t 10 ended the container with status $code, expected 0" >&2; docker logs --tail 80 "$NAME" >&2 || true; exit 1; }
 echo "serve: docker stop exits 0 after $(( $(date +%s) - stop_started )) s"
+# The same with an engine that does not react to the stop signal (frozen here; on an overloaded machine it is only slow):
+# start.sh must give up on it early enough for PostgreSQL to shut down cleanly.
+docker start "$NAME" >/dev/null
+started=$(date +%s)
+until curl -fsS "http://127.0.0.1:$PORT/health" >/dev/null 2>&1; do
+  [ "$(( $(date +%s) - started ))" -lt "$LIMIT" ] || { echo "serve: /health did not answer after a restart" >&2; docker logs --tail 80 "$NAME" >&2 || true; exit 1; }
+  sleep 2
+done
+# shellcheck disable=SC2016 # expanded by the shell in the container
+docker exec "$NAME" sh -c 'for p in /proc/[0-9]*; do
+  [ "$(tr "\\0" " " < "$p/cmdline" 2>/dev/null)" = "node /app/dist/starter/main.js serve " ] && kill -STOP "${p#/proc/}" && exit 0
+done; exit 1' || { echo "serve: did not find the engine's process" >&2; exit 1; }
+stop_started=$(date +%s)
+docker stop -t 10 "$NAME" >/dev/null
+code=$(docker inspect -f '{{.State.ExitCode}}' "$NAME")
+last=$(docker cp "$NAME:/var/lib/mirabase/postgres/postgres.log" - | tar -xO | tail -1)
+case "$code $last" in
+  "0 "*"database system is shut down") ;;
+  *) echo "serve: with a frozen engine, docker stop -t 10 ended with status $code and PostgreSQL's log with: $last" >&2; exit 1 ;;
+esac
+echo "serve: with a frozen engine, PostgreSQL still shuts down cleanly; docker stop took $(( $(date +%s) - stop_started )) s"
 cleanup
 
 # mcp-stdio: one `initialize` on standard input; standard input then closes, and the bridge exits after the reply.
```

**File**: `deploy/all-in-one/start.sh` (modified, +35/-7)
```diff
@@ -73,10 +73,36 @@ fi
 # shellcheck disable=SC1091 # written above, on the first start
 . "$STATE/db.env"
 
-# Stops what has started, in order: the engine (and waits for it), the model server, then PostgreSQL. Every step
-# tolerates failure: under `set -e` a nonzero `wait` (143 after TERM) or a `kill` of a process that already exited would
-# otherwise end the script here and skip the clean PostgreSQL shutdown. A nonzero engine status other than the TERM it
-# was just sent is kept in `status`.
+# wait_at_most SECONDS PID: waits for a child and returns its status; kills it when it has not exited by then. Without
+# the limit one slow or frozen child would use up the time `docker stop` gives, and PostgreSQL would be killed.
+wait_at_most() {
+  ( sleep "$1"; kill -KILL "$2" 2> /dev/null ) &
+  killer_pid=$!
+  wait_status=0
+  wait "$2" 2> /dev/null || wait_status=$?
+  kill -TERM "$killer_pid" 2> /dev/null || true
+  return "$wait_status"
+}
+# How long the engine may take after a TERM: its own drain time (the longer of the two settings) and 3 s to close. With
+# the image's 2 s that is 5 s, half of what `docker stop` gives; the rest is PostgreSQL's. Jobs of an engine that was
+# killed run again once their lease expires.
+engine_limit() {
+  limit=0
+  # Unquoted, so that spaces around a value are dropped, as the engine drops them; expr, because $(( )) reads 08 as octal.
+  # shellcheck disable=SC2086
+  for seconds in ${MIRABASE_WORKER_DRAIN_SECONDS:-} ${MIRABASE_HTTP_DRAIN_SECONDS:-}; do
+    case "$seconds" in *[!0-9]*) continue ;; esac
+    [ "$seconds" -le "$limit" ] || limit=$seconds
+  done
+  # shellcheck disable=SC2003
+  expr "$limit" + 3
+}
+
+# Stops what has started, in order: the engine (and waits for it, up to engine_limit), then PostgreSQL. The model server
+# is told to stop just before PostgreSQL and waited for only after it: it holds nothing that a kill could damage. Every
+# step tolerates failure: under `set -e` a nonzero `wait` (143 after TERM) or a `kill` of a process that already exited
+# would otherwise end the script here and skip the clean PostgreSQL shutdown. A nonzero engine status other than the TERM
+# it was just sent is kept in `status`.
 engine_pid=""
 ollama_pid=""
 fetch_pid=""
@@ -91,7 +117,7 @@ stop() {
   if [ -n "$engine_pid" ]; then
     kill -TERM "$engine_pid" 2> /dev/null || true
     engine_status=0
-    wait "$engine_pid" 2> /dev/null || engine_status=$?
+    wait_at_most "$(engine_limit)" "$engine_pid" || engine_status=$?
     engine_pid=""
     # During a TERM or INT the engine's own status says nothing about a failure (Ctrl-C under `docker run -it` also
     # reaches it directly and it may exit 130).
@@ -101,13 +127,15 @@ stop() {
   fi
   if [ -n "$ollama_pid" ]; then
     kill -TERM "$ollama_pid" 2> /dev/null || true
-    wait "$ollama_pid" 2> /dev/null || true
-    ollama_pid=""
   fi
   if [ "$pg_started" = 1 ]; then
     run_as postgres pg_ctl -D "$PGDATA" -m fast -w stop > /dev/null 2>&1 || true
     pg_started=0
   fi
+  if [ -n "$ollama_pid" ]; then
+    wait_at_most 1 "$ollama_pid" || true
+    ollama_pid=""
+  fi
 }
 # A TERM or INT (docker stop, Ctrl-C) stops everything and exits with the status recorded so far, 0 if none. Any other
 # exit (an error under `set -e`, an explicit `exit 1`) still stops PostgreSQL cleanly; `stop` is safe to run twice.
```

**File**: `deploy/aws/mirabase.yaml` (modified, +3/-2)
```diff
@@ -184,8 +184,9 @@ Parameters:
     Default: "on"
     AllowedValues: ["on", "off"]
     Description: >-
-      Memory dreaming: background consolidation that proposes merges and corrections for review. On, as Mirabase Cloud
-      runs it; no model call (its model-judged stage, MIRABASE_MEMORY_DREAM_D4, stays off).
+      Memory dreaming: background consolidation that checks the quotes of extracted memories and reports unused ones. On,
+      as Mirabase Cloud runs it; no model call (its model-judged stage, MIRABASE_MEMORY_DREAM_D4, which proposes merges
+      and corrections, stays off).
   DbInstanceClass:
     Type: String
     Default: db.t4g.medium
```

**File**: `docs/api.md` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@ How to authenticate `/v2` requests, handle errors and retry writes safely. The d
 | Processing | `/v2/versions`, `/v2/jobs`, `.../processing` | Where a version is in parsing, indexing and distillation | Processing, Jobs |
 | Retrieval | `/v2/retrieval/search`, `.../context`, `.../answer`, `.../context/{pack_id}/feedback` | Ranked passages, context packs, cited answers; all three take `as_of` to read as of an earlier time | Retrieval |
 | Memories | `/v2/memories`, `.../{id}/restore`, `.../{id}/undo`, `.../{id}/provenance`, `/v2/forget-requests`; optional: `.../{id}/related` and `/v2/spaces/{id}/memory/graph` (`MIRABASE_MEMORY_LINKING=on`), `/v2/spaces/{id}/profile` (`MIRABASE_MEMORY_PROFILE=on`) | Remember, list, review, correct, forget and restore; where a memory came from; with the switches on, links between memories and a Space's profile | Memories |
-| Memory dreaming (optional) | `/v2/spaces/{id}/memory/settings`, `.../memory/dreams`, `.../memory/proposals`, `/v2/memory/dreams/{id}`, `/v2/memory/proposals/{id}` | Background consolidation that proposes merges and corrections to memories, for review. Served with `MIRABASE_MEMORY_DREAMING=on`. Not to be confused with `/v2/memories` (the memories themselves) or `/v2/proposals` (file changes awaiting review) | Memory dreaming |
+| Memory dreaming (optional) | `/v2/spaces/{id}/memory/settings`, `.../memory/dreams`, `.../memory/proposals`, `/v2/memory/dreams/{id}`, `/v2/memory/proposals/{id}` | Background consolidation of memories extracted from files and conversations: it checks their quotes and reports unused ones. Proposals (merge, replace, conflict) for review come only from its model-judged stage, which is off by default for the deployment and for each Space ([Models](models.md#other-model-calls)); memories written with `POST /v2/memories` are not compared. Served with `MIRABASE_MEMORY_DREAMING=on`. Not to be confused with `/v2/memories` (the memories themselves) or `/v2/proposals` (file changes awaiting review) | Memory dreaming |
 | Entries | `/v2/entries`, `.../{id}/card`, `.../{id}/restore` | Any stored item by id, including texts and conversations without a path; the file card by id. Trash and restore: `DELETE /v2/entries/{entry_id}` moves an item to the trash, `GET /v2/entries?trashed=true` lists the trash, `POST /v2/entries/{entry_id}/restore` brings an item back (a file with its path) | Entries |
 | Knowledge (optional) | `/v2/spaces/{id}/knowledge`, `.../knowledge/items`, `/v2/knowledge/items/{id}` | A map of what a Space holds, knowledge items with their evidence, table aggregates. Served with `MIRABASE_KNOWLEDGE_MAP=on` | Knowledge |
 | Principals and keys | `/v2/principals`, `/v2/api-keys`, `/v2/whoami` | People and agents, and their keys | Principals, API keys, Identity |
```

**File**: `docs/configuration.md` (modified, +1/-1)
```diff
@@ -385,7 +385,7 @@ chat model has passed its check.
 | `MIRABASE_MEMORY_PROFILE` | The profile of a Space, a view of its memories | None | `on` |
 | `MIRABASE_EXPERIENCE` | Task records: the steps an agent took, kept as versioned files | None | `on` |
 | `MIRABASE_MEMORY_EVIDENCE` | Search hits and context items carry the memory extracted from their passage; conversations are distilled window by window | No new kind of call; more calls to the chat model on long conversations | `on` |
-| `MIRABASE_MEMORY_DREAMING` | Memory dreaming: background consolidation that proposes merges and corrections for review | None. Its model-judged stage is a separate switch, `MIRABASE_MEMORY_DREAM_D4`, which stays off ([Models](models.md)) | `on` |
+| `MIRABASE_MEMORY_DREAMING` | Memory dreaming: background consolidation that checks the quotes of extracted memories and reports unused ones | None. Its model-judged stage, the only one that proposes merges and corrections for review, is a separate switch, `MIRABASE_MEMORY_DREAM_D4`, which stays off ([Models](models.md)) | `on` |
 | `MIRABASE_KNOWLEDGE_TOPICS` | Topics in the knowledge map | Yes, one short call per new or changed topic | `on` after `models` has checked a chat model |
 
 Where the defaults are set, and how to change one:
```

**File**: `docs/glossary.md` (modified, +1/-1)
```diff
@@ -23,7 +23,7 @@ The terms used in the API, the SDKs, MCP and these docs. API names are in `code`
 | Dense search | Search that compares embeddings, so it finds passages with similar meaning even when the words differ. |
 | Diff | The difference between two versions of a file, or between a branch and main. |
 | Distillation | The background step that extracts memories from files and conversations. Needs an LLM. |
-| Dreaming | Optional memory consolidation that proposes merges and corrections for review. `MIRABASE_MEMORY_DREAMING`, on in a self-hosted install as on Mirabase Cloud; it makes no model call unless `MIRABASE_MEMORY_DREAM_D4` is also on. |
+| Dreaming | Optional consolidation of memories extracted from files and conversations: it checks their quotes and reports unused ones. `MIRABASE_MEMORY_DREAMING`, on in a self-hosted install as on Mirabase Cloud. Only its model-judged stage (`MIRABASE_MEMORY_DREAM_D4`, off by default) calls a model and proposes merges and corrections for review. |
 | Embedding | A list of numbers that represents the meaning of a passage. Computed by an embedding model. |
 | Entry | The record behind every file, text, URL or conversation you store. It has versions and processing state. A file is an entry with a path. |
 | Erase | Removing a memory's text for good (`DELETE /v2/memories/{memory_id}?mode=erase`). Nothing restores it. |
```

---

### Incident Patch 3: `00016fda` (2026-12-23)
**Commit Message**: fix: a repeated upload completion returns the stored file, and a call's limits reach the whole upload (#494)

* fix(engine): a repeated upload completion returns the first one's result

A client that repeats `POST /v2/uploads/{upload_id}/complete` after a lost
connection or a timeout can arrive while the first request is still writing the
file. Once the first one committed, the second failed on its result: the file no
longer matched `If-Match` or `If-None-Match`, or the upload was closed. It
answered 412, 409 or 500 although the file was stored.

After any failure the ledger now decides again: an upload that is completed by
then returns its version, on the main line and on a branch. An upload that was
aborted meanwhile answers 409 `upload_not_open` instead of 500.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Signed-off-by: boluobobo <[REDACTED_EMAIL]>

* fix(sdk): spread retries, and keep a call's limits through a large upload

A busy service names the same `Retry-After` to every client it refuses, and the
SDKs waited exactly that long, so all of them came back in the same moment and
were refused again. The random backoff now comes on top of `Retry-After` in the
TypeScript, 

**File**: `CHANGELOG.md` (modified, +23/-1)
```diff
@@ -190,6 +190,19 @@ Template for each release. Keep the headings in this order and leave out the emp
   row of its own under the description.
 - API document: `packs` on the billing price sheet is no longer deprecated. It lists the one-time top-ups on sale, and
   is empty on a deployment that sells none.
+- SDKs (TypeScript, Python, Go): the timeout and the number of retries given to one `files.write` (`Files.Write` and
+  `Files.Upload` in Go) now apply to every request of the upload of a file over 16 MiB: the parts, the completion and
+  the cancellation after a failure. Before, only the request that opens the upload used them. The SDKs send four parts of
+  16 MiB at a time, so on a slow connection a short timeout now has to leave time for all four, and for the completion,
+  in which the service reads the whole file. A call with a short timeout or without retries can fail where it succeeded
+  before.
+- TypeScript and Python SDKs: the `onResponse` / `on_response` of one `files.write` is now also called for the service's
+  other answers during the upload of a file over 16 MiB. In Python, the client's `on_response` is no longer called for
+  the object store's answers to the parts, as in TypeScript.
+- SDKs and CLI: after a `Retry-After`, a retried request now waits a random moment longer than the service asked, so
+  clients that were refused together do not all come back in the same moment. Waiting for processing (`wait`, `waitAll`,
+  `wait_all`) still polls after exactly `Retry-After`. In the CLI, the change feed and `git save` now wait out
+  `Retry-After` as well. `git save` returns the error if the service asks for more than 60 s.
 
 ### Fixed
 
@@ -270,8 +283,17 @@ Template for each release. Keep the headings in this order and leave out the emp
   IPv4 forms (`134744072`, `127.1`) as the addresses they are.
 - CLI: `Retry-After` parsing trims whitespace, accepts fractional seconds (`1.5`) and HTTP-date values, ignores
   negative or malformed values, and saturates overflowing durations.
+- Engine: completing an upload again while the first request is still writing the file returns the first one's result as
+  soon as the file is stored. Until then it can answer a retryable 409 `space_busy`, 429 `rate_limited` or 503. Before, it
+  could answer `412 precondition_failed`, `429 quota_exceeded`, `409` or `500` although the file was stored, so a client
+  that repeated the request after a lost connection or a timeout could report a failed upload. A completion whose upload
+  was aborted meanwhile answers `409 upload_not_open`.
+- Engine: `/llms.txt` now says that completing a completed upload again returns the same version. It told agents to start
+  a new upload.
+- Python SDK: when a part of a large upload gets no answer, the error says why, for example that it timed out. It said
+  `Uploading a part failed with 0.`
 - CLI and Go SDK: a `Retry-After` above 60 s is no longer slept through by `pull` (the error is returned, as in the
-  SDKs) or by the upload queue (it tries again after 60 s); JSON reads wait out `Retry-After`; numeric loopback
+  SDKs) or by the upload queue (it tries again after 60 to 90 s); JSON reads wait out `Retry-After`; numeric loopback
   shorthand such as `http://127.1` is sent to `127.0.0.1`, which the cgo-free release builds can reach.
 - CLI: tree, directory and branch listings (sync, mount, `ls`, `pull`, `branch`, `git`) stop with
   `pagination_cursor_repeated` when the server repeats a `next_cursor`, instead of looping forever.
```

**File**: `apps/mirabase-engine/src/cloud-api/file-upload.ts` (modified, +68/-46)
```diff
@@ -13,7 +13,7 @@ import type { ParsedPath } from "../paths/normalize.js"
 import { readWriteRoot } from "../paths/store.js"
 import { assertPathInWriteRoot } from "../paths/write-root.js"
 import { log } from "../observability/logger.js"
-import type { AuthContext } from "../access/auth/index.js"
+import { AuthBoundaryError, type AuthContext } from "../access/auth/index.js"
 import { withSpaceWriteSlot, type DeveloperLimiter } from "./developer-limits.js"
 import { branchOccurredAt, EntryAttributeFields, type EntryAttributes } from "./entry-attributes.js"
 import {
@@ -316,24 +316,60 @@ export type CompleteUploadCommand = {
   readonly attributes?: EntryAttributes | undefined
 }
 
+/** Errors that tell the caller why a completion was refused. Any other error is a fault that an operator needs to see. */
+function isRefusal(error: unknown): boolean {
+  return error instanceof EngineError || error instanceof AuthBoundaryError || error instanceof UploadNoLongerPendingError
+}
+
 /**
  * Completes an upload. Replay is decided by the upload id, not `Idempotency-Key`: the ledger row identifies the
  * completion, and a completed upload returns the same version.
  *
+ * A retry can arrive while the first request is still writing. Once the first request commits, the retry fails because
+ * of what the first one stored: the file no longer matches `If-Match`, the room for it is used up, or the ledger row is
+ * closed. So after any failure the ledger is read again:
+ * - A completed upload answers like a plain repeat. A fault is logged first, because the answer no longer shows it.
+ * - A closed upload answers `upload_not_open`.
+ * - If the ledger cannot be read, the first error stands: the file may be stored, so the caller must not be told to
+ *   start a new upload.
+ */
+export async function completeUpload(
+  engine: Engine,
+  auth: AuthContext,
+  objectStore: ObjectStore,
+  context: { readonly limiter: DeveloperLimiter; readonly limits: DeveloperApiLimits },
+  command: CompleteUploadCommand,
+): Promise<FileCommit | BranchFileWrite> {
+  const record = await readOwnUpload(engine, auth, command.uploadId)
+  if (record.status === "completed") return replayCompletion(engine, auth, record)
+  try {
+    return await completePendingUpload(engine, auth, objectStore, context, command, record)
+  } catch (error) {
+    const current = await readUpload(scopeEngine(engine, auth).db, record).catch(() => { throw error })
+    if (current?.status === "completed") {
+      if (!isRefusal(error)) log.warn("upload.completed_despite_error", { upload_id: record.uploadId }, error)
+      return replayCompletion(engine, auth, current)
+    }
+    if (current?.status === "aborted") throw uploadNotOpen("upload is already aborted")
+    if (error instanceof UploadNoLongerPendingError) throw uploadNotOpen("upload is no longer pending")
+    throw error
+  }
+}
+
+/**
  * Order: checks (no writes), complete the multipart upload, verify the bytes by streaming, then write the version and
  * claim the ledger in one transaction. A failure after the parts are assembled leaves the ledger pending; on retry the
  * provider recognizes the assembled object (see `completeMultipartUpload`), so the caller can fix `If-Match` and try
  * again.
  */
-export async function completeUpload(
+async function completePendingUpload(
   engine: Engine,
   auth: AuthContext,
   objectStore: ObjectStore,
   context: { readonly limiter: DeveloperLimiter; readonly limits: DeveloperApiLimits },
   command: CompleteUploadCommand,
+  record: UploadLedgerRecord & { readonly targetPath: string },
 ): Promise<FileCommit | BranchFileWrite> {
-  const record = await readOwnUpload(engine, auth, command.uploadId)
-  if (record.status === "completed") return replayCompletion(engine, auth, record)
   const session = openSession(record)
   const scoped = scopeEngine(engine, auth)
   if (record.targetBranchId !== undefined) {
@@ -364,27 +400,20 @@ export async function completeUpload(
       parts: command.parts.map((part) => ({ partNumber: part.part_number, eTag: part.etag })),
       expectedMediaType: record.mediaType, expectedContentLength: record.contentLength,
     }))
-    try {
-      return await commitUploadedFile(engine, auth, context.limits, {
-        ...target,
-        capture: {
-          kind: "object", objectRef: session.objectRef, fileName: record.fileName, mediaType: record.mediaType,
-          contentLength: record.contentLength, checksumSha256: record.checksumSha256,
-        },
-        sha256: Buffer.from(record.checksumSha256, "base64").toString("hex"),
-        onCommit: async (tx, written) => {
-          await completeUploadWithEntry(tx, {
-            tenant: auth.tenant_id, principalId: auth.principal_id, uploadId: record.uploadId, objectRef: session.objectRef,
-            completionIdempotencyKey: `upload:${record.uploadId}`, ...written, anyRootStage: true,
-          })
-        },
-      })
-    } catch (error) {
-      if (!(error
```

**File**: `apps/mirabase-engine/src/cloud-api/resources/developer-discovery-routes.ts` (modified, +3/-1)
```diff
@@ -866,7 +866,9 @@ response. Parts already received are left out and come back under \`received\` w
 that lost its own record can call it again and resume. Then \`POST
 /v2/uploads/{id}/complete\` with \`{parts: [{part_number, etag}]}\`. The path is resolved at that moment and
 the rest is the same as \`PUT\`, including \`If-Match\` and \`If-None-Match: *\`. \`.../abort\` drops the parts.
-Once an upload is completed or aborted, \`parts\`, \`complete\` and \`abort\` answer 409 \`upload_not_open\`: start a new one.
+Completing a completed upload again returns the same version, so repeat \`complete\` when its answer was lost.
+Otherwise a completed or aborted upload is closed: \`parts\` answers 409 \`upload_not_open\`, and so do \`abort\`
+after a completion and \`complete\` after an abort. Start a new upload then.
 
 A file over this deployment's size limit is 413. A file too large to process is still stored and
 readable, and its \`knowledge.state\` ends at \`failed\`.
```

**File**: `apps/mirabase-engine/src/cloud-api/resources/upload-ingest.ts` (modified, +7/-2)
```diff
@@ -19,6 +19,7 @@ import { authWriteIdentity } from "../../authority/write-authority.js"
 import type { AuthContext } from "../../access/auth/index.js"
 import { scopeEngine, scopedIdempotencyKey } from "../../access/tenant-scope.js"
 import { entryNotFound } from "../../entries/entry-store.js"
+import { retryWhileRowBusy, spaceWriteTransaction } from "../space-write-transaction.js"
 import {
   completeUploadWithEntry,
   readUpload,
@@ -101,12 +102,16 @@ async function receiptSpace(tx: Transaction, tenantId: string, entryId: string):
 /**
  * A completed receipt is authorized against the current binding of the result; the old pending target no longer
  * constrains a legitimate move or tombstone.
+ *
+ * Some replays, such as those of a key limited to Spaces, lock the Space and the Entry for this. They take the locks as
+ * a write does: wait briefly for a worker that holds the Entry, then answer a retryable `space_busy`. The file is
+ * already stored, so a busy row must not end in a final error.
  */
 export async function authorizeUploadReceipt(
   engine: Engine, auth: AuthContext, record: UploadLedgerRecord,
 ): Promise<UploadLedgerReceipt> {
   const scoped = scopeEngine(engine, auth)
-  const authorize = (refreshLedger: boolean) => scoped.db.transaction(async (tx) => {
+  const authorize = (refreshLedger: boolean) => retryWhileRowBusy(() => spaceWriteTransaction(scoped, async (tx) => {
     const policy = await beginEntryWriteAuthority(tx, scoped, uploadActor(auth), "write")
     const current = refreshLedger ? await readUpload(tx, record) : record
     if (current === undefined) throw new EngineError("not_found", 404, "upload not found", "upload_id")
@@ -136,7 +141,7 @@ export async function authorizeUploadReceipt(
       }
     }
     return receipt
-  })
+  }))
   try {
     return await authorize(false)
   } catch (error) {
```

**File**: `apps/mirabase-engine/src/developer-api/entry-commands.concurrency.test.ts` (modified, +221/-33)
```diff
@@ -1,6 +1,6 @@
 import { createHash } from "node:crypto"
 
-import { afterEach, beforeEach, expect, test } from "vitest"
+import { afterEach, beforeEach, expect, test, vi } from "vitest"
 
 import type { Db } from "@mirabase/database"
 import { createMemoryObjectStore, type MemoryObjectStore } from "../object-store/index.js"
@@ -9,7 +9,8 @@ import { spaceWriteTransaction } from "../cloud-api/space-write-transaction.js"
 import { withEngineTenant } from "../engine.js"
 import { preparePurge } from "../lifecycle/purge-candidates.js"
 import { completeRelationalPurge } from "../lifecycle/purge-relational.js"
-import { backendPidOf, lockWaitingPids, openSharedSchema, trackSettled, waitUntil, type SharedSchema } from "../testing/concurrency.js"
+import { captureLogs } from "../observability/logger.js"
+import { afterQuery, backendPidOf, lockWaitingPids, openSharedSchema, trackSettled, waitUntil, type SharedSchema } from "../testing/concurrency.js"
 import { createApiKeyFixture, keyHeaders, type ApiKeyFixture, type SeededApiKey } from "./api-key-test-support.js"
 import { errorOf, FILE_ENV, fileClient, type FileClient, type FileWriteBody } from "./file-test-support.js"
 import { TREE_SPACE, TREE_TENANT } from "./tree-test-support.js"
@@ -28,12 +29,16 @@ let left: FileClient
 let right: FileClient
 let leftPid: number
 let rightPid: number
+/** The handle that every request on `second` uses, for `afterQuery`. */
+let rightDb: Db
 
 beforeEach(async () => {
   schema = await openSharedSchema()
   objectStore = createMemoryObjectStore()
   first = await createApiKeyFixture({ objectStore, engineEnv: FILE_ENV, dataDir: schema.dataDir })
-  second = await createApiKeyFixture({ objectStore, engineEnv: FILE_ENV, dataDir: schema.dataDir, provision: false })
+  second = await createApiKeyFixture({
+    objectStore, engineEnv: FILE_ENV, dataDir: schema.dataDir, provision: false, onEngine: (engine) => { rightDb = engine.db },
+  })
   admin = await first.seedKey({ principalId: "principal-alice" })
   holder = await schema.openUnscoped()
   poller = await schema.open()
@@ -44,25 +49,94 @@ beforeEach(async () => {
 })
 
 afterEach(async () => {
+  vi.restoreAllMocks()
   await Promise.allSettled([first.close(), second.close()])
   await schema.dispose()
 })
 
-function post(fixture: ApiKeyFixture, path: string, body?: unknown): Promise<Response> {
+function post(fixture: ApiKeyFixture, path: string, body?: unknown, headers: Readonly<Record<string, string>> = {}): Promise<Response> {
   return Promise.resolve(fixture.appWithEnv(FILE_ENV).request(path, {
-    method: "POST", headers: keyHeaders(admin.token), ...(body === undefined ? {} : { body: JSON.stringify(body) }),
+    method: "POST", headers: keyHeaders(admin.token, headers), ...(body === undefined ? {} : { body: JSON.stringify(body) }),
   }))
 }
 
+type ReceivedUpload = {
+  readonly id: string
+  readonly path: string
+  readonly size: number
+  readonly parts: readonly { readonly part_number: number; readonly etag: string }[]
+}
+
+/** An upload whose parts have all arrived. `path` is its address. */
+async function receivedUpload(filePath: string, query = ""): Promise<ReceivedUpload> {
+  const size = MULTIPART_THRESHOLD_BYTES + 10
+  const bytes = Buffer.alloc(size, 3)
+  const created = await post(first, `/v2/spaces/${TREE_SPACE}/uploads${query}`, {
+    path: filePath, size, media_type: "application/pdf", checksum_sha256: createHash("sha256").update(bytes).digest("base64"),
+  })
+  expect(created.status, await created.clone().text()).toBe(201)
+  const upload = await created.json() as { readonly id: string; readonly part_size: number }
+  const session = (await poller.query<{ multipart_upload_id: string }>("SELECT multipart_upload_id FROM upload_ledger WHERE id = $1", [upload.id])).rows[0]
+  const parts = []
+  for (let index = 0; index * upload.part_size < size; index += 1) {
+    const slice = bytes.subarray(index * upload.part_size, (index + 1) * upload.part_size)
+    const { eTag } = await objectStore.putMultipartPart({ multipartUploadId: session?.multipart_upload_id ?? "", partNumber: index + 1, bytes: slice })
+    parts.push({ part_number: index + 1, etag: eTag })
+  }
+  return { id: upload.id, path: `/v2/uploads/${upload.id}`, size, parts }
+}
+
+function complete(fixture: ApiKeyFixture, upload: ReceivedUpload, headers: Readonly<Record<string, string>> = {}): Promise<Response> {
+  return post(fixture, `${upload.path}/complete`, { parts: upload.parts }, headers)
+}
+
+/** The receipt of a completion that must succeed. */
+async function receiptOf(response: Response): Promise<FileWriteBody> {
+  expect(response.status, await response.clone().text()).toBe(200)
+  return await response.json() as FileWriteBody
+}
+
+/** Two completions of one upload that have both read it as pending before either of them writes. */
+async function completeTwice(upload: ReceivedUpload, headers: Readonly<Record<string, string>> = {}): Promise<readonly Response[]> {
+  await
```

**File**: `apps/mirabase-engine/src/developer-api/proposals.concurrency.test.ts` (modified, +21/-3)
```diff
@@ -1,10 +1,10 @@
 import { afterEach, beforeEach, expect, test } from "vitest"
 
 import type { Db } from "@mirabase/database"
-import { backendPidOf, lockWaitingPids, openSharedSchema, trackSettled, waitUntil, type SharedSchema } from "../testing/concurrency.js"
+import { afterQuery, backendPidOf, lockWaitingPids, openSharedSchema, trackSettled, waitUntil, type SharedSchema } from "../testing/concurrency.js"
 import { createApiKeyFixture, keyHeaders, type ApiKeyFixture } from "./api-key-test-support.js"
 import { errorOf, FILE_ENV, fileClient, type FileClient, type FileWriteBody, type Json } from "./file-test-support.js"
-import { openProposalWorld, propose, proposalUrl, type ProposalWorld, type Receipt } from "./proposal-test-support.js"
+import { ok, openProposalWorld, PREFER, propose, proposalUrl, uploadBig, type ProposalWorld, type Receipt } from "./proposal-test-support.js"
 import { TREE_SPACE, TREE_TENANT } from "./tree-test-support.js"
 
 // Proposal races. Lock order: Space, then Entry, then proposal row. A third connection holds the Space lock and pins
@@ -16,6 +16,8 @@ let schema: SharedSchema
 let world: ProposalWorld
 let second: ApiKeyFixture
 let secondFiles: FileClient
+/** The handle that every request on `second` uses, for `afterQuery`. */
+let secondDb: Db
 let holder: Db
 let poller: Db
 let theirs: FileWriteBody
@@ -24,7 +26,10 @@ let receipt: Receipt
 beforeEach(async () => {
   schema = await openSharedSchema()
   world = await openProposalWorld(schema.dataDir)
-  second = await createApiKeyFixture({ engineEnv: FILE_ENV, dataDir: schema.dataDir, provision: false })
+  second = await createApiKeyFixture({
+    objectStore: world.objectStore, engineEnv: FILE_ENV, dataDir: schema.dataDir, provision: false,
+    onEngine: (engine) => { secondDb = engine.db },
+  })
   secondFiles = fileClient(second.appWithEnv(FILE_ENV), () => world.owner.token)
   theirs = await world.files.write("/theirs.md", "human text")
   receipt = await propose(world, "/theirs.md", "agent text")
@@ -122,3 +127,16 @@ test("approve and withdraw concurrently: the first to lock wins, the other retur
     expect(await text()).toBe("human text")
   }
 })
+
+test("an upload that becomes a proposal is completed twice: the repeat had read it as pending and gets the receipt of the one proposal", async () => {
+  await world.files.write("/big.pdf", "placeholder", { "content-type": "application/pdf" })
+  const upload = await uploadBig(world, "/big.pdf", world.author.token)
+  const complete = (fixture: ApiKeyFixture) => Promise.resolve(fixture.appWithEnv(FILE_ENV).request(`/v2/uploads/${upload.id}/complete`, {
+    method: "POST", headers: keyHeaders(world.author.token, PREFER), body: JSON.stringify({ parts: upload.parts }),
+  }))
+  let submitted: Receipt | undefined
+  afterQuery(secondDb, "FROM upload_ledger", async () => { submitted = await ok<Receipt>(await complete(world.fixture), 202) })
+  expect(await ok<Receipt>(await complete(second), 202)).toEqual(submitted)
+  const proposals = await poller.query("SELECT 1 FROM change_proposals WHERE entry_id = $1", [submitted?.entry_id])
+  expect(proposals.rows).toHaveLength(1)
+})
```

**File**: `apps/mirabase-engine/src/object-store/local.test.ts` (modified, +66/-1)
```diff
@@ -1,5 +1,5 @@
 import { createHash } from "node:crypto"
-import { mkdtemp, readdir, rm } from "node:fs/promises"
+import { mkdtemp, readdir, readFile, rm } from "node:fs/promises"
 import { tmpdir } from "node:os"
 import { join } from "node:path"
 
@@ -12,6 +12,13 @@ import { createLocalObjectStore, LocalObjectStore } from "./local.js"
 import { registerLocalObjectRoutes } from "../cloud-api/object-store/local-routes.js"
 import { MULTIPART_PART_SIZE_BYTES, MULTIPART_THRESHOLD_BYTES } from "./validation.js"
 
+// Lets a test run one completion at an exact point between two file operations of another.
+vi.mock("node:fs/promises", async (importOriginal) => {
+  const actual = await importOriginal<typeof import("node:fs/promises")>()
+  return { ...actual, readFile: vi.fn(actual.readFile), rm: vi.fn(actual.rm) }
+})
+const disk = await vi.importActual<typeof import("node:fs/promises")>("node:fs/promises")
+
 const TENANT = TenantIdSchema.parse("tenant-acme")
 const OTHER_TENANT = TenantIdSchema.parse("tenant-other")
 const PRINCIPAL = PrincipalIdSchema.parse("principal-alice")
@@ -217,6 +224,64 @@ test("multipart: parts arrive through signed URLs, resign reports received parts
   expect(await text(tail.body)).toBe("tail!")
 })
 
+/** A session whose parts have all arrived. */
+async function receivedSession() {
+  const contentLength = MULTIPART_THRESHOLD_BYTES + 5
+  const { objectRef, multipartUploadId, parts, requiredHeaders } = await store.initiateMultipartUpload({
+    tenantId: TENANT, principalId: PRINCIPAL, uploadId: "upl_big", fileName: "big.bin", mediaType: "application/pdf", contentLength,
+  })
+  const received: { readonly partNumber: number; readonly eTag: string }[] = []
+  for (const [index, body] of [Buffer.alloc(MULTIPART_PART_SIZE_BYTES, 0x61), Buffer.from("tail!")].entries()) {
+    const response = await app.request(path(parts[index]?.uploadUrl ?? ""), { method: "PUT", headers: requiredHeaders, body })
+    received.push({ partNumber: index + 1, eTag: response.headers.get("etag") ?? "" })
+  }
+  return {
+    merged: { objectRef, mediaType: "application/pdf", contentLength },
+    complete: () => store.completeMultipartUpload({
+      tenantId: TENANT, principalId: PRINCIPAL, objectRef, multipartUploadId, parts: received,
+      expectedMediaType: "application/pdf", expectedContentLength: contentLength,
+    }),
+    abort: () => store.abortMultipartUpload({ tenantId: TENANT, objectRef, multipartUploadId }),
+  }
+}
+
+/** Runs `work` once, when the next completion has read its session and has not looked at a part yet. */
+function afterSessionRead(work: () => Promise<unknown>): void {
+  vi.mocked(readFile).mockImplementationOnce(async (file) => {
+    const session = await disk.readFile(file as string)
+    await work()
+    return session
+  })
+}
+
+test("a completion that another one overtakes gets the merged object, and one whose session is aborted finds nothing", async () => {
+  const merged = await receivedSession()
+  afterSessionRead(merged.complete)
+  expect(await merged.complete()).toMatchObject(merged.merged)
+  const aborted = await receivedSession()
+  afterSessionRead(aborted.abort)
+  await expect(aborted.complete()).rejects.toMatchObject({ code: "upload_not_found" })
+})
+
+test("a completion that meets a session folder in the middle of its removal gets the merged object", async () => {
+  const { complete, merged } = await receivedSession()
+  const second = vi.fn(complete)
+  vi.mocked(rm).mockImplementation(async (target, options) => {
+    if (options?.recursive === true) {
+      vi.mocked(rm).mockReset()
+      // A recursive removal deletes the files in no fixed order: here the parts are gone first.
+      for (const name of await readdir(target as string)) {
+        if (name !== "session.json") await rm(join(target as string, name))
+      }
+      expect(await second()).toMatchObject(merged)
+    }
+    await disk.rm(target, options)
+  })
+  expect(await complete()).toMatchObject(merged)
+  expect(second).toHaveBeenCalledOnce()
+  expect(await store.openMultipartSessionCount()).toBe(0)
+})
+
 test("an aborted multipart session takes no more parts", async () => {
   const input = { tenantId: TENANT, principalId: PRINCIPAL, uploadId: "upl_big", fileName: "big.bin", mediaType: "application/pdf", contentLength: MULTIPART_THRESHOLD_BYTES + 5 }
   const session = await store.initiateMultipartUpload(input)
```

**File**: `apps/mirabase-engine/src/object-store/local.ts` (modified, +29/-12)
```diff
@@ -61,6 +61,7 @@ import {
   multipartSigningExpiry,
   normalizeMediaType,
   type ObjectStoreValidationOptions,
+  type ValidatedUpload,
   requiredUploadHeaders,
   uploadByteLimit,
   validateCleanupLimit,
@@ -337,21 +338,17 @@ export class LocalObjectStore implements ObjectStore {
     const expected = validateCompleteInput(input.expectedMediaType, input.expectedContentLength, undefined, this.validation)
     if (input.parts.length === 0) throw invalidUpload("multipart completion requires at least one part", "parts")
     const session = await this.readSession(input.multipartUploadId)
-    if (session === undefined) {
-      // The session is gone: an earlier merge succeeded but its response, or the database write after it, was lost.
-      // An object of the declared length and type is that merge's result.
-      const meta = await this.readMeta(objectRef)
-      if (meta.contentLength === expected.contentLength && meta.mediaType === expected.mediaType) {
-        return { objectRef, mediaType: expected.mediaType, contentLength: expected.contentLength, checksumSha256: undefined }
-      }
-      throw uploadNotFound(objectRef)
-    }
+    if (session === undefined) return this.mergedObject(objectRef, expected)
     if (session.objectRef !== objectRef) throw uploadNotFound(objectRef)
     const sorted = [...input.parts].sort((left, right) => left.partNumber - right.partNumber)
     const dir = this.sessionDir(input.multipartUploadId)
     for (const part of sorted) {
       const stored = await this.readPartETag(input.multipartUploadId, part.partNumber)
-      if (stored === undefined) throw invalidUpload(`part ${part.partNumber} was never uploaded`, "parts")
+      if (stored === undefined) {
+        // Another completion may have merged and removed the parts since the session was read.
+        if (await this.readSession(input.multipartUploadId) === undefined) return this.mergedObject(objectRef, expected)
+        throw invalidUpload(`part ${part.partNumber} was never uploaded`, "parts")
+      }
       if (unquoteETag(part.eTag) !== stored) throw uploadIntegrityMismatch()
     }
     const contentLength = await this.io(async () => {
@@ -382,15 +379,15 @@ export class LocalObjectStore implements ObjectStore {
         await rm(staged, { force: true })
       }
     })
-    await this.io(() => rm(dir, { recursive: true, force: true }))
+    await this.removeSession(input.multipartUploadId)
     return { objectRef, mediaType: expected.mediaType, contentLength, checksumSha256: undefined }
   }
 
   async abortMultipartUpload(input: ObjectStoreAbortMultipartUploadInput): Promise<void> {
     if (input.signal?.aborted) throw input.signal.reason ?? new Error("multipart abort interrupted")
     this.ownedRef(input.tenantId, input.objectRef)
     if (!SESSION_ID_PATTERN.test(input.multipartUploadId)) return
-    await this.io(() => rm(this.sessionDir(input.multipartUploadId), { recursive: true, force: true }))
+    await this.removeSession(input.multipartUploadId)
   }
 
   async openServerObjectWriter(input: ObjectStoreServerObjectInput): Promise<ObjectStoreServerObjectWriter> {
@@ -628,6 +625,26 @@ export class LocalObjectStore implements ObjectStore {
     }
   }
 
+  /** Removes `session.json` before the parts, so a part missing from an open session was never uploaded. */
+  private async removeSession(multipartUploadId: string): Promise<void> {
+    const dir = this.sessionDir(multipartUploadId)
+    await this.io(async () => {
+      await rm(join(dir, "session.json"), { force: true })
+      await rm(dir, { recursive: true, force: true })
+    })
+  }
+
+  /**
+   * The answer to a completion whose session is gone: a merge succeeded, but its response or the database write after
+   * it was lost, or another completion has just merged the parts. An object of the declared length and type is that
+   * merge's result.
+   */
+  private async mergedObject(objectRef: string, expected: ValidatedUpload): Promise<ObjectStoreCompletedUpload> {
+    const meta = await this.readMeta(objectRef)
+    if (meta.contentLength !== expected.contentLength || meta.mediaType !== expected.mediaType) throw uploadNotFound(objectRef)
+    return { objectRef, mediaType: expected.mediaType, contentLength: expected.contentLength, checksumSha256: undefined }
+  }
+
   private async readPartETag(multipartUploadId: string, partNumber: number): Promise<string | undefined> {
     if (!Number.isSafeInteger(partNumber) || partNumber < 1) return undefined
     try {
```

#### Recent Merged Pull Requests:
- **PR #526** (2026-12-24): feat(sdk)!: keep context with its own user message, so the provider's prompt cache stays usable (@wanikua)
- **PR #524** (2026-12-24): fix(sdk): keep changes made while the first long poll of a watch is lost (@wanikua)
- **PR #522** (2026-12-24): chore: keep the repository root to 25 files (@wanikua)
- **PR #521** (2026-12-24): fix(console): count a key's days left right across a clock change (@wanikua)
- **PR #520** (2026-12-24): test: tests that pass on any day (@wanikua)
- **PR #515** (2026-12-23): test(sdk): do not fail the run when a request is cut off (@wanikua)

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

## X. build: read PDFs with unpdf 3 and e-mail with postal-mime 4

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mirabase/mirabase. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `28c6f227`: build: read PDFs with unpdf 3 and e-mail with postal-mime 4. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- Parser version 5 → 6 (`PARSER_VERSION` in `@mirabase/document-parsing`), for PDF and e-mail files. PDFs are read with
  unpdf 3 (PDF.js 6.5): a glyph that carries its own combining mark, as in Thai, Hindi and Latin text with decomposed
  accents, no longer puts a space or a line break inside the word. A PDF in which the data of a page is damaged was
  refused; it is now stored with the text up to the damage, and the downgrade list names the page only when almost no
  text of it is left. In a malformed PDF whose Chinese, Japanese or Korean font has a predefined encoding and no font
  descriptor, the text in that font is left out, its Latin letters and digits included, as it already was when the font
  has a descriptor; before, the Chinese, Japanese and Korean characters came out as wrong letters. E-mail is read with
  postal-mime 4: recipients keep their order, the first of two `Subject` lines counts, an HTML body that names its
  charset in a `<meta>` tag is read with it, a header line wrapped without indentation is kept as part of its field, a
  multipart message without a boundary is read, and so is a message saved as UTF-16. Of a text in the charsets
  iso-2022-kr, iso-2022-cn
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `28c6f227` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
