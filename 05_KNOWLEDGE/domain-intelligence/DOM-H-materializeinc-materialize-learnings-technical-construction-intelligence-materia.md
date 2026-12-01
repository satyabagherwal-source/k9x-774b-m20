# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: materializeinc-materialize-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "materializeinc-materialize-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T20:44:34.324Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-materializeinc-materialize-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [materializeinc-materialize-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T20:44:34.324Z`  
> **Learning ID**: `LEARN-EVO-materializeinc-materialize-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), C (Market & Business Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from materializeinc-materialize-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/materializeinc-materialize-learnings.md`  
> **Source**: github ([https://github.com/MaterializeInc/materialize](https://github.com/MaterializeInc/materialize))  
> **Source Version**: `382220fb`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T20:44:26.129Z  
> **Learning ID**: `learn-github-materializeinc-materialize`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): MaterializeInc/materialize

> **Canonical Artifact**: `07_PROJECT_LEARNING/materializeinc-materialize-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/MaterializeInc/materialize](https://github.com/MaterializeInc/materialize))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T20:44:26.122Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `MaterializeInc/materialize`
- **Description**: The live data layer for apps and AI agents. Create up-to-the-second views into your business, just using SQL
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 6417 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `ci/deploy/deploy_util.py`
```
# Copyright Materialize, Inc. and contributors. All rights reserved.
#
# Use of this software is governed by the Business Source License
# included in the LICENSE file at the root of this repository.
#
# As of the Change Date specified in that file, in accordance with
# the Business Source License, use of this software will be governed
# by the Apache License, Version 2.0.

from materialize import MZ_ROOT, cargo


def rust_version() -> str:
    rust_version = cargo.Workspace(MZ_ROOT).rust_version
    assert rust_version is not None, "workspace missing rust version configuration"
    return rust_version

```

### Core Architecture Module: `ci/deploy_mz-debug/deploy_util.py`
```
# Copyright Materialize, Inc. and contributors. All rights reserved.
#
# Use of this software is governed by the Business Source License
# included in the LICENSE file at the root of this repository.
#
# As of the Change Date specified in that file, in accordance with
# the Business Source License, use of this software will be governed
# by the Apache License, Version 2.0.

import os

from materialize.mz_version import MzDebugVersion

TAG = os.environ["BUILDKITE_TAG"]
MZ_DEBUG_VERSION = MzDebugVersion.parse(TAG)
MZ_DEBUG_VERSION_STR = f"v{MZ_DEBUG_VERSION.str_without_prefix()}"

```

### Core Architecture Module: `ci/deploy_mz-deploy/deploy_util.py`
```
# Copyright Materialize, Inc. and contributors. All rights reserved.
#
# Use of this software is governed by the Business Source License
# included in the LICENSE file at the root of this repository.
#
# As of the Change Date specified in that file, in accordance with
# the Business Source License, use of this software will be governed
# by the Apache License, Version 2.0.

import os

from materialize.mz_version import MzDeployVersion

TAG = os.environ["BUILDKITE_TAG"]
MZ_DEPLOY_VERSION = MzDeployVersion.parse(TAG)
MZ_DEPLOY_VERSION_STR = f"v{MZ_DEPLOY_VERSION.str_without_prefix()}"

```

### Core Architecture Module: `ci/deploy_mz/deploy_util.py`
```
# Copyright Materialize, Inc. and contributors. All rights reserved.
#
# Use of this software is governed by the Business Source License
# included in the LICENSE file at the root of this repository.
#
# As of the Change Date specified in that file, in accordance with
# the Business Source License, use of this software will be governed
# by the Apache License, Version 2.0.

import os

from materialize.mz_version import MzCliVersion

APT_BUCKET = "materialize-apt"
TAG = os.environ["BUILDKITE_TAG"]
MZ_CLI_VERSION = MzCliVersion.parse(TAG)

```

### Core Architecture Module: `console/src/api/materialize/cluster/createClusterReplicaStatement.ts`
```
// Copyright Materialize, Inc. and contributors. All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

import { sql } from "kysely";

import { escapedLiteral as lit } from "~/api/materialize";

export default function createClusterReplicaStatement(values: {
  clusterName: string;
  name: string;
  size: string;
}) {
  return sql`CREATE CLUSTER REPLICA ${sql.id(values.clusterName)}.${sql.id(
    values.name,
  )} SIZE = ${lit(values.size)}
`;
}

```

### Core Architecture Module: `console/src/api/materialize/cluster/replicaUtilization.ts`
```
// Copyright Materialize, Inc. and contributors. All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

import { QueryKey } from "@tanstack/react-query";
import { InferResult, sql } from "kysely";

import { executeSqlV2, queryBuilder } from "~/api/materialize";

/**
 * The most recent utilization sample per replica, from the same `_3h` view the
 * cluster detail charts read, so both surfaces show the same number.
 *
 * NOTE: fractions, not percentages. The hour bound leaves a replica with no
 * recent sample blank rather than hours stale.
 */
export function buildReplicaUtilizationQuery({
  includeSwap = false,
}: {
  /**
   * Select `swapPercent`, swap's share of the heap limit as the cluster page's
   * memory chart stacks it, or null for a size whose heap limit is only its
   * RAM. Its columns need mz >= 26.44.
   */
  includeSwap?: boolean;
} = {}) {
  return queryBuilder
    .selectFrom("mz_console_cluster_utilization_overview_3h")
    .distinctOn("replica_id")
    .where(sql<boolean>`mz_now() <= occurred_at + INTERVAL '1 hour'`)
    .select([
      "replica_id as replicaId",
      "cpu_percent as cpuPercent",
      "memory_percent as memoryPercent",
      "disk_percent as diskPercent",
      "heap_percent as heapPercent",
    ])
    .$if(includeSwap, (qb) =>
      qb.select(
        sql<number | null>`CASE WHEN heap_limit_percent > 1
          THEN swap_of_ram_percent / heap_limit_percent END`.as("swapPercent"),
      ),
    )
    .orderBy("replica_id")
    .orderBy("occurred_at", "desc");
}

export type ReplicaUtilization = InferResult<
  ReturnType<typeof buildReplicaUtilizationQuery>
>[0];

/** Fetches the latest utilization sample for every replica in the environment. */
export async function fetchReplicaUtilization({
  params,
  queryKey,
  requestOptions,
}: {
  params: Parameters<typeof buildReplicaUtilizationQuery>[0];
  queryKey: QueryKey;
  requestOptions?: RequestInit;
}) {
  const compiledQuery = buildReplicaUtilizationQuery(params).compile();
  return executeSqlV2({ queries: compiledQuery, queryKey, requestOptions });
}

```

### Core Architecture Module: `console/src/api/materialize/cluster/replicaUtilizationBinning.ts`
```
// Copyright Materialize, Inc. and contributors. All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

import * as Sentry from "@sentry/react";
import { flatGroup, greatest } from "d3";

import {
  DataPoint,
  OfflineEvent as ChartOfflineEvent,
  ReplicaData,
} from "~/platform/clusters/ClusterOverview/types";

export type OfflineEvent = {
  replicaId: string;
  occurredAt: string;
  status: string;
  reason: string | null;
};

/**
 * A replica's worst-process swap and heap limit, as fractions of one process's
 * RAM, taken from the bucket's max-heap sample.
 */
export type MemoryBreakdown = {
  swapOfRamPercent: number | null;
  /** Where RAM plus swap runs out. 1.0 means the size has no swap. */
  heapLimitPercent: number | null;
};

export type Bucket = {
  size: string | null;
  bucketStart: Date;
  replicaId: string;
  bucketEnd: Date;
  name: string;
  // The cluster ID of the replica's current blue-green deployment
  currentDeploymentClusterId: string;
  // The cluster ID of the replica. If the cluster was dropped,
  // this will be different from currentDeploymentClusterId
  clusterId: string;
  maxMemory: {
    percent: number | null;
    occurredAt: Date;
  };
  maxDisk: {
    percent: number | null;
    occurredAt: Date;
  };
  maxCpu: {
    percent: number | null;
    occurredAt: Date;
  };
  maxHeap: {
    percent: number | null;
    occurredAt: Date;
  };
  maxMemoryAndDisk: {
    memoryPercent: number | null;
    diskPercent: number | null;
    percent: number | null;
    occurredAt: Date;
  };
  /** Absent unless the query selected the swap columns. */
  memoryBreakdown?: MemoryBreakdown;

  offlineEvents: OfflineEvent[] | null;
};

export interface UtilizationSample {
  replicaId: string;
  clusterId: string | null;
  size: string | null;
  name: string | null;
  occurredAt: Date;
  cpuPercent: number | null;
  memoryPercent: number | null;
  diskPercent: number | null;
  heapPercent: number | null;
  memoryAndDiskPercent: number | null;
  swapOfRamPercent?: number | null;
  heapLimitPercent?: number | null;
}

/** A (replica, bucket) rollup, matching the binned `_overview*` views' output. */
export interface UtilizationBucketRow {
  bucketStart: Date;
  bucketEnd: Date;
  replicaId: string;
  clusterId: string | null;
  size: string | null;
  name: string | null;
  maxMemoryPercent: number | null;
  maxMemoryAt: Date;
  maxDiskPercent: number | null;
  maxDiskAt: Date;
  maxCpuPercent: number | null;
  maxCpuAt: Date;
  maxHeapPercent: number | null;
  maxHeapAt: Date;
  maxMemoryAndDiskPercent: number | null;
  maxMemoryAndDiskMemoryPercent: number | null;
  maxMemoryAndDiskDiskPercent: number | null;
  maxMemoryAndDiskAt: Date;
  offlineEvents: OfflineEvent[] | null;
  swapOfRamPercent?: number | null;
  heapLimitPercent?: number | null;
}

/**
 * Raw row from the binned 24h SUBSCRIBE, where the date columns arrive as ISO
 * strings rather than `Date`s.
 */
export type BinnedSubscribeRow = Omit<
  UtilizationBucketRow,
  | "bucketStart"
  | "bucketEnd"
  | "maxMemoryAt"
  | "maxDiskAt"
  | "maxCpuAt"
  | "maxHeapAt"
  | "maxMemoryAndDiskAt"
> & {
  bucketStart: string;
  bucketEnd: string;
  maxMemoryAt: string;
  maxDiskAt: string;
  maxCpuAt: string;
  maxHeapAt: string;
  maxMemoryAndDiskAt: string;
};

/** Parse a binned 24h SUBSCRIBE row's string dates into a `UtilizationBucketRow`. */
export function parseBinnedSubscribeRow(
  raw: BinnedSubscribeRow,
): UtilizationBucketRow {
  return {
    ...raw,
    bucketStart: new Date(raw.bucketStart),
    bucketEnd: new Date(raw.bucketEnd),
    maxMemoryAt: new Date(raw.maxMemoryAt),
    maxDiskAt: new Date(raw.maxDiskAt),
    maxCpuAt: new Date(raw.maxCpuAt),
    maxHeapAt: new Date(raw.maxHeapAt),
    maxMemoryAndDiskAt: new Date(raw.maxMemoryAndDiskAt),
  };
}

/** argmax over samples by a metric, treating null as the lowest value. */
export function maxByMetric(
  samples: UtilizationSample[],
  metric: (s: UtilizationSample) => number | null,
): UtilizationSample {
  return (
    greatest(samples, (s) => metric(s) ?? Number.NEGATIVE_INFINITY) ??
    samples[0]
  );
}

/**
 * Bins raw samples into per-(replica, bucket) maxima, client-side. Buckets are
 * epoch-aligned to match the SQL `date_bin` 1970 origin. Offline events aren't in
 * the un-binned base, so they are null here.
 */
export function rebucketUtilizationSamples(
  samples: UtilizationSample[],
  bucketSizeMs: number,
  startDateMs: number,
): UtilizationBucketRow[] {
  const bucketStartOf = (s: UtilizationSample) =>
    Math.floor(s.occurredAt.getTime() / bucketSizeMs) * bucketSizeMs;

  // The 3h base covers more than shorter windows (e.g. "Last hour"); clip to the
  // requested window so the chart doesn't show extra history.
  const inWindow = samples.filter((s) => s.occurredAt.getTime() >= startDateMs);

  const rows = flatGroup(inWindow, (s) => s.replicaId, bucketStartOf).map(
    ([replicaId, bucketStartMs, group]): UtilizationBucketRow => {
      const first = group[0];
      const cpu = maxByMetric(group, (s) => s.cpuPercent);
      const memory = maxByMetric(group, (s) => s.memoryPercent);
      const disk = maxByMetric(group, (s) => s.diskPercent);
      const heap = maxByMetric(group, (s) => s.heapPercent);
      const memoryAndDisk = maxByMetric(group, (s) => s.memoryAndDiskPercent);
      return {
        bucketStart: new Date(bucketStartMs),
        bucketEnd: new Date(bucketStartMs + bucketSizeMs),
        replicaId,
        clusterId: first.clusterId,
        size: first.size,
        name: first.name,
        maxMemoryPercent: memory.memoryPercent,
        maxMemoryAt: memory.occurredAt,
        maxDiskPercent: disk.diskPercent,
        maxDiskAt: disk.occurredAt,
        maxCpuPercent: cpu.cpuPercent,
        maxCpuAt: cpu.occurredAt,
        maxHeapPercent: heap.heapPercent,
        maxHeapAt: heap.occurredAt,
        maxMemoryAndDiskPercent: memoryAndDisk.memoryAndDiskPercent,
        maxMemoryAndDiskMemoryPercent: memoryAndDisk.memoryPercent,
        maxMemoryAndDiskDiskPercent: memoryAndDisk.diskPercent,
        maxMemoryAndDiskAt: memoryAndDisk.occurredAt,
        offlineEvents: null,
        // Take swap from the max-heap sample, as the binned views do.
        swapOfRamPercent: heap.swapOfRamPercent,
        heapLimitPercent: heap.heapLimitPercent,
      };
    },
  );

  rows.sort((a, b) => a.bucketStart.getTime() - b.bucketStart.getTime());
  return rows;
}

/**
 * Attach offline events to their (replica, bucket) rows. The un-binned 3h base
 * carries no status columns, so the <=3h tier fetches events separately and
 * merges them here. Events with no matching bucket are dropped, like the
 * binned views' LEFT JOIN from the metrics-derived buckets.
 */
export function attachOfflineEvents(
  rows: UtilizationBucketRow[],
  events: OfflineEvent[],
  bucketSizeMs: number,
): UtilizationBucketRow[] {
  if (events.length === 0) return rows;
  const eventsByBucket = new Map<string, OfflineEvent[]>();
  for (const event of events) {
    const bucketStartMs =
      Math.floor(new Date(event.occurredAt).getTime() / bucketSizeMs) *
      bucketSizeMs;
    const key = `${event.replicaId} ${bucketStartMs}`;
    const bucketEvents = eventsByBucket.get(key) ?? [];
    bucketEvents.push(event);
    eventsByBucket.set(key, bucketEvents);
  }
  return rows.map((row) => {
    const bucketEvents = eventsByBucket.get(
      `${row.replicaId} ${row.bucketStart.getTime()}`,
    );
    return bucketEvents ? { ...row, offlineEvents: bucketEvents } : row;
  });
}

/**
 * Group per-(replica, bucket) rows into `Bucket[]` by replica, tracking the
 * overall min/max bounds. `resolveCurrentDeployment` maps a past cluster id to its
 * current blue-green deployment; omitted, it defaults to the row's own `clusterId`.
 */
export function bucketRowsToBucketsByReplicaId(
  rows: UtilizationBucketRow[],
  resolveCurrentDeployment?: (clusterId: string) => string | undefined,
): {
  bucketsByReplicaId: Record<string, Bucket[]>;
  minBucketStartMs: number;
  maxBucketEndMs: number;
} {
  const bucketsByReplicaId: Record<string, Bucket[]> = {};

  let minBucketStartMs = Number.POSITIVE_INFINITY;
  let maxBucketEndMs = Number.NEGATIVE_INFINITY;

  for (const row of rows) {
    minBucketStartMs = Math.min(minBucketStartMs, row.bucketStart.getTime());
    maxBucketEndMs = Math.max(maxBucketEndMs, row.bucketEnd.getTime());

    const {
      replicaId,
      size,
      bucketStart,
      bucketEnd,
      name,
      clusterId,
      offlineEvents,
    } = row;

    const buckets = bucketsByReplicaId[replicaId];

    if (name === null || clusterId === null) {
      const err = new Error(
        `Expected name: ${name} and clusterId: ${clusterId} to be defined`,
      );

      Sentry.captureException(err);
      throw err;
    }

    const currentDeploymentClusterId =
      resolveCurrentDeployment?.(clusterId) ?? clusterId;

    const newBucket: Bucket = {
      size,
      bucketStart,
      bucketEnd,
      offlineEvents,
      name,
      currentDeploymentClusterId,
      clusterId,
      replicaId,
      maxMemory: {
        percent: row.maxMemoryPercent,
        occurredAt: row.maxMemoryAt,
      },
      maxDisk: {
        percent: row.maxDiskPercent,
        occurredAt: row.maxDiskAt,
      },
      maxCpu: {
        percent: row.maxCpuPercent,
        occurredAt: row.maxCpuAt,
      },
      maxHeap: {
        percent: row.maxHeapPercent ?? null,
        occurredAt: row.maxHeapAt ?? new Date(),
      },
      maxMemoryAndDisk: {
        percent: row.maxMemoryAndDiskPercent,
        memoryPercent: row.maxMemoryAndDiskMemoryPercent,
        diskPercent: row.maxMemoryAndDiskDiskPercent,
        occurredAt: row.maxMemoryAndDiskAt,
      },

```

### Core Architecture Module: `console/src/api/materialize/cluster/replicaUtilizationHistory.ts`
```
// Copyright Materialize, Inc. and contributors. All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

import { QueryKey } from "@tanstack/react-query";
import { sql } from "kysely";

import { executeSqlV2, queryBuilder } from "~/api/materialize";
import { buildSubscribeQuery } from "~/api/materialize/buildSubscribeQuery";

import {
  expandClusterLineage,
  fetchClusterDeploymentLineage,
} from "./clusterDeploymentLineage";
import {
  bucketRowsToBucketsByReplicaId,
  UtilizationBucketRow,
} from "./replicaUtilizationBinning";

// Re-exported for existing importers of these data types.
export type { Bucket, OfflineEvent } from "./replicaUtilizationBinning";

export type ReplicaUtilizationHistoryParameters = {
  // Filter per cluster
  clusterIds?: string[];
  // Filter per replica
  replicaId?: string;
  // Start date of the history. The history will start from the earliest bucket.
  startDate: string;
  // End date of the history. The history will end at the latest bucket.
  endDate?: string;
  // Size of the time buckets in milliseconds
  bucketSizeMs: number;

  // Whether to use the console cluster utilization overview view (14d/1h).
  shouldUseConsoleClusterUtilizationOverviewView?: boolean;
  // Select the swap columns, which need mz >= 26.44.
  includeMemoryBreakdown?: boolean;
};
// We have an equivalent query in `builtin.rs` in MaterializeInc/materialize.
// This query should be kept in sync with `mz_console_cluster_utilization_overview`.
export function buildReplicaUtilizationHistoryQuery({
  clusterIds,
  replicaId,
  startDate,
  endDate,
  bucketSizeMs,
  includeMemoryBreakdown = false,
}: ReplicaUtilizationHistoryParameters) {
  const bucketSizeMsSqlStr = sql.raw(`${bucketSizeMs}`);
  const startDateLit = sql.lit(startDate);
  const endDateLit = sql.lit(startDate);

  const dateBinOrigin = sql.lit("1970-01-01");

  let query = queryBuilder
    .with("replica_history", (qb) => {
      let history = qb
        .selectFrom("mz_cluster_replica_history")
        .select(["replica_id", "cluster_id", "size"]);
      // We need to union the current set of cluster replicas since mz_cluster_replica_history doesn't account for system clusters
      let current = qb
        .selectFrom("mz_cluster_replicas")
        .select(["id as replica_id", "cluster_id", "size"]);
      // Push the cluster filter into both UNION branches up front. Otherwise it
      // only enters at the final join and the optimizer can't push it into the
      // shared `replica_utilization_history_binned` CTE, so the metrics
      // aggregate and all five Top-1 passes run over the whole fleet and only
      // the last step discards other clusters. Filtering here scopes the heavy
      // work to the requested cluster(s).
      if (clusterIds !== undefined && clusterIds.length > 0) {
        history = history.where("cluster_id", "in", clusterIds);
        current = current.where("cluster_id", "in", clusterIds);
      }
      return history.union(current);
    })
    .with("replica_name_history", (qb) =>
      qb
        .selectFrom("mz_cluster_replica_name_history")
        .select((eb) => [
          "id",
          "new_name as name",
          sql<Date>`COALESCE(${eb.ref("occurred_at")}, TIMESTAMP ${dateBinOrigin})`.as(
            "occurred_at",
          ),
        ]),
    )
    // NOTE(SangJunBak): We do not have ideal handling for
    // multiprocess clusters (i.e., 6400cc+ clusters at the time of writing) in
    // the Console. Specifically, we merge metrics across processes as if they were on a single machine.
    // Ideally it would return data for each process in
    // the replica separately, but the downstream consumers (e.g., the replica
    // graphs) are not yet equipped to handle that.
    // A better fix should be handled here (https://github.com/MaterializeInc/console/issues/1041)
    .with("replica_metrics_history", (qb) =>
      qb
        .selectFrom("replica_history as r")
        .innerJoin("mz_cluster_replica_sizes as s", "r.size", "s.size")
        .innerJoin(
          "mz_cluster_replica_metrics_history as m",
          "m.replica_id",
          "r.replica_id",
        )
        .select([
          "m.occurred_at",
          "m.replica_id",
          "r.size",
          sql<
            number | null
          >`(SUM(m.cpu_nano_cores::float8) / (NULLIF(s.cpu_nano_cores, 0) * s.processes))`.as(
            "cpu_percent",
          ),
          sql<
            number | null
          >`(SUM(m.memory_bytes::float8) / (NULLIF(s.memory_bytes, 0) * s.processes))`.as(
            "memory_percent",
          ),
          sql<
            number | null
          >`(SUM(m.disk_bytes::float8) / (NULLIF(s.disk_bytes, 0) * s.processes))`.as(
            "disk_percent",
          ),
          sql<number | null>`SUM(m.disk_bytes::float8)`.as("disk_bytes"),
          sql<number | null>`SUM(m.memory_bytes::float8)`.as("memory_bytes"),
          sql<number | null>`s.disk_bytes * s.processes`.as("total_disk_bytes"),
          sql<number>`s.memory_bytes * s.processes`.as("total_memory_bytes"),
          sql<number | null>`MAX(m.heap_bytes::float8)`.as("heap_bytes"),
          sql<number | null>`MAX(m.heap_limit)`.as("heap_limit"),
          // heap_limit is NULL when clusterd isn't launched with --heap-limit
          // (e.g. the emulator's process orchestrator). Fall back to the
          // size-based memory percent so the chart still renders.
          sql<number | null>`COALESCE(
            MAX(m.heap_bytes::float8 / NULLIF(m.heap_limit, 0)),
            SUM(m.memory_bytes::float8) / (NULLIF(s.memory_bytes, 0) * s.processes)
          )`.as("heap_percent"),
        ])
        // Mirrors `CONSOLE_MEMORY_SHARES_SQL` in the builtin views.
        .$if(includeMemoryBreakdown, (metrics) =>
          metrics.select([
            sql<
              number | null
            >`MAX(m.swap_bytes::float8) / NULLIF(s.memory_bytes, 0)`.as(
              "swap_of_ram_percent",
            ),
            sql<
              number | null
            >`MAX(m.heap_limit::float8) / NULLIF(s.memory_bytes, 0)`.as(
              "heap_limit_percent",
            ),
          ]),
        )
        .groupBy([
          "m.occurred_at",
          "m.replica_id",
          "r.size",
          "s.cpu_nano_cores",
          "s.memory_bytes",
          "s.disk_bytes",
          "s.processes",
        ]),
    )
    .with("replica_utilization_history_binned", (qb) => {
      // Read the per-sample rollup directly. replica_metrics_history is already
      // derived from replica_history, so joining replica_history here would be
      // redundant and could fan out if a replica ever had two sizes.
      let cte = qb
        .selectFrom("replica_metrics_history as m")
        .select([
          "m.occurred_at",
          "m.replica_id",
          "m.cpu_percent",
          "m.memory_percent",
          "m.memory_bytes",
          "m.disk_percent",
          "m.disk_bytes",
          "m.total_disk_bytes",
          "m.total_memory_bytes",
          "m.heap_bytes",
          "m.heap_percent",
          "m.size",
          sql<Date>`date_bin(
              '${bucketSizeMsSqlStr} MILLISECONDS',
              occurred_at,
              TIMESTAMP ${dateBinOrigin}
            )`.as("bucket_start"),
        ])
        .$if(includeMemoryBreakdown, (binned) =>
          binned.select(["m.swap_of_ram_percent", "m.heap_limit_percent"]),
        )
        .where(
          "occurred_at",
          ">=",
          sql<Date>`
            date_bin(
              '${bucketSizeMsSqlStr} MILLISECONDS',
              TIMESTAMP ${startDateLit},
              TIMESTAMP ${dateBinOrigin}
            )`,
        );
      if (endDate) {
        cte = cte.where(
          (eb) =>
            sql<Date>`${eb.ref("occurred_at")} + INTERVAL '${bucketSizeMsSqlStr} MILLISECONDS'`,
          "<=",
          sql<Date>`
            date_bin(
              '${bucketSizeMsSqlStr} MILLISECONDS',
              TIMESTAMP ${endDateLit},
              TIMESTAMP ${dateBinOrigin}
            )`,
        );
      }
      return cte;
    })
    // For each (replica, bucket), take the (replica, bucket) with the highest memory
    .with("max_memory", (qb) =>
      /**
       * This is a TOP k=1 optimization using DISTINCT ON https://materialize.com/docs/transform-data/patterns/top-k/.
       */
      qb
        .selectFrom("replica_utilization_history_binned")
        .distinctOn(["bucket_start", "replica_id"])
        .select(["bucket_start", "replica_id", "memory_percent", "occurred_at"])
        .orderBy("bucket_start")
        .orderBy("replica_id")
        .orderBy((oeb) => sql`COALESCE(${oeb.ref("memory_bytes")}, 0)`, "desc"),
    )
    // For each (replica, bucket), take the (replica, bucket) with the highest disk
    .with("max_disk", (qb) =>
      qb
        .selectFrom("replica_utilization_history_binned")
        .distinctOn(["bucket_start", "replica_id"])
        .select(["bucket_start", "replica_id", "disk_percent", "occurred_at"])
        .orderBy("bucket_start")
        .orderBy("replica_id")
        .orderBy((oeb) => sql`COALESCE(${oeb.ref("disk_bytes")}, 0)`, "desc"),
    )
    // For each (replica, bucket), take the (replica, bucket) with the highest cpu
    .with("max_cpu", (qb) =>
      qb
        .selectFrom("replica_utilization_history_binned")
        .distinctOn(["bucket_start", "replica_id"])
        .select(["bucket_start", "replica_id", "cpu_percent", "occurred_at"])
        .orderBy("bucket_start")
        .orderBy("replica_id")
        .orderBy((oeb) => sql`COALESCE(${oeb.ref("cpu_percent")}, 0)`, "desc"),
    )
    // For each (replica, bucket), take the (replica, bucket) with the highest heap
    .with("max_heap", (qb) =>
```

### Core Architecture Module: `console/src/api/materialize/cluster/replicasWithUtilization.ts`
```
// Copyright Materialize, Inc. and contributors. All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

import { QueryKey } from "@tanstack/react-query";
import { InferResult, sql } from "kysely";

import { extractEnvironmentVersion } from "~/api/buildQueryKeySchema";
import { executeSqlV2, queryBuilder } from "~/api/materialize";
import {
  buildLatestClusterReplicaUtilizationTable,
  getOwners,
} from "~/api/materialize/expressionBuilders";

export function buildClusterReplicasWithUtilizationQuery(
  clusterId: string,
  environmentVersion?: string,
) {
  return queryBuilder
    .selectFrom("mz_cluster_replicas as cr")
    .innerJoin(getOwners().as("owners"), "owners.id", "cr.owner_id")
    .innerJoin("mz_clusters as c", "c.id", "cr.cluster_id")
    .innerJoin("mz_cluster_replica_sizes as crs", "crs.size", "cr.size")
    .innerJoin(
      buildLatestClusterReplicaUtilizationTable(
        clusterId,
        environmentVersion,
      ).as("cru"),
      "cr.id",
      "cru.replica_id",
    )
    .select([
      "cr.id",
      "cr.name",
      "c.name as clusterName",
      "cr.size",
      "cr.disk",
      "cru.cpu_percent as cpuPercent",
      "cru.disk_percent as diskPercent",
      "cru.heap_percent as memoryUtilizationPercent",
      "c.managed",
      "owners.isOwner",
      sql<string>`(crs.disk_bytes * crs.processes)::text`.as("diskBytes"),
    ])
    .where("c.id", "=", clusterId)
    .orderBy("cr.id");
}

export type ClusterReplicaWithUtilizaton = InferResult<
  ReturnType<typeof buildClusterReplicasWithUtilizationQuery>
>[0];

export type ClusterReplicasWithUtilizationParams = {
  clusterId: string;
};

/**
 * Fetches replicas with utilization for a given cluster.
 */
export async function fetchClusterReplicasWithUtilization(
  params: ClusterReplicasWithUtilizationParams,
  queryKey: QueryKey,
  requestOptions?: RequestInit,
) {
  const compiledQuery = buildClusterReplicasWithUtilizationQuery(
    params.clusterId,
    extractEnvironmentVersion(queryKey),
  ).compile();
  return executeSqlV2({
    queries: compiledQuery,
    queryKey: queryKey,
    requestOptions,
  });
}

```

### Core Architecture Module: `console/src/api/materialize/cluster/workerCpu.ts`
```
// Copyright Materialize, Inc. and contributors. All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

import { RawBuilder, sql } from "kysely";

import { queryBuilder } from "~/api/materialize";
import { buildSubscribeQuery } from "~/api/materialize/buildSubscribeQuery";

// These read a replica's introspection relations, so they must run in
// a session pinned to that replica (`cluster` and `cluster_replica`). They then
// run on that cluster, not on `mz_catalog_server`.
//
// A dataflow's root operator (an address of length one) accounts for all the
// time spent in the regions and operators it contains, so summing roots counts
// each nanosecond once. Summing every operator would count it once per level
// of nesting.

/** The unit the subscribes round elapsed time down to, in nanoseconds. */
export const ELAPSED_UNIT_NS = 10_000_000;

// Every dataflow's counter grows each second, idle or not, so unrounded these
// send an update per dataflow and worker each second. In 10 ms units an idle
// dataflow's value stops changing and the subscribe sends nothing for it:
// measured 22 rows/s unrounded against 1.2 on an idle 11-dataflow, 2-worker
// replica. A difference of two values is then off by under 10 ms per
// dataflow, 0.02% of a core over the minute a measurement spans at least, and
// a dataflow that runs under 10 ms in all reads as idle. 100 ms would be 2% of
// what two workers 5% busy spend in a minute.
const roundedElapsedNs = (elapsedNs: RawBuilder<unknown>) =>
  sql<
    number | null
  >`(floor(${elapsedNs} / ${sql.lit(ELAPSED_UNIT_NS)}) * ${sql.lit(ELAPSED_UNIT_NS)})::float8`;

const dataflowIdOfRoot = sql`${sql.ref("a.address")}[1]`;
const isRootOperator = sql<boolean>`list_length(${sql.ref("a.address")}) = 1`;

/** One dataflow's cumulative time on one worker. */
export interface DataflowWorkerCpuRow {
  dataflowId: string;
  workerId: number;
  elapsedNs: number;
}

/** An object a dataflow maintains. */
export interface DataflowExportRow {
  objectId: string;
  dataflowId: string;
  /** The connection id of a subscribe's session, or null for other exports. */
  connectionId: number | null;
  /** The dataflow's name, for a transient (`t`) export. */
  dataflowName: string | null;
}

/** A row of `buildWorkerCpuSubscribe`. */
export type WorkerCpuRow =
  | ({ kind: "elapsed" } & DataflowWorkerCpuRow & {
        objectId: null;
        connectionId: null;
        dataflowName: null;
      })
  | ({ kind: "export" } & DataflowExportRow & {
        workerId: null;
        elapsedNs: null;
      });

/** Each dataflow's cumulative time on each worker, in 10 ms units. */
export function buildDataflowElapsedQuery() {
  // NOTE: roots are filtered before counting, joined on the full key of both
  // relations' indexes. Counting through `mz_scheduling_elapsed_per_worker`
  // keeps a count per operator and worker in the subscribe's dataflow:
  // measured 94 against 13 ms/s of CPU per worker, and 92 against 0.7 MB, on
  // 500 dataflows over 8 workers.
  return queryBuilder
    .selectFrom("mz_scheduling_elapsed_raw as r")
    .innerJoin("mz_dataflow_addresses_per_worker as a", (join) =>
      join.onRef("a.id", "=", "r.id").onRef("a.worker_id", "=", "r.worker_id"),
    )
    .where(isRootOperator)
    .groupBy([dataflowIdOfRoot, "r.worker_id"])
    .select([
      sql<WorkerCpuRow["kind"]>`'elapsed'`.as("kind"),
      sql<string>`${dataflowIdOfRoot}::text`.as("dataflowId"),
      sql<number | null>`${sql.ref("r.worker_id")}::int4`.as("workerId"),
      roundedElapsedNs(sql`count(*)`).as("elapsedNs"),
      sql<string | null>`NULL::text`.as("objectId"),
      sql<number | null>`NULL::uint4`.as("connectionId"),
      sql<string | null>`NULL::text`.as("dataflowName"),
    ]);
}

/**
 * What each dataflow maintains: user objects (`u` ids) and transient
 * dataflows (`t` ids), named so a caller can tell a session's queries and
 * subscribes from the coordinator's own. System dataflows still count toward
 * each worker's total, but have nothing to name.
 */
export function buildDataflowExportsQuery() {
  // NOTE: names are joined per worker, on the full key of the operators'
  // index. Through `mz_dataflows`, which keeps worker 0, the subscribe
  // arranges every operator's name.
  const transientNames = queryBuilder
    .selectFrom("mz_compute_exports_per_worker as xw")
    .innerJoin("mz_dataflow_addresses_per_worker as a", (join) =>
      join
        .onRef("a.worker_id", "=", "xw.worker_id")
        .on(sql<boolean>`${dataflowIdOfRoot} = ${sql.ref("xw.dataflow_id")}`)
        .on(isRootOperator),
    )
    .innerJoin("mz_dataflow_operators_per_worker as o", (join) =>
      join.onRef("o.id", "=", "a.id").onRef("o.worker_id", "=", "a.worker_id"),
    )
    .where("xw.export_id", "like", "t%")
    .select(["xw.export_id as exportId", "o.name"])
    .distinct();
  return queryBuilder
    .selectFrom("mz_compute_exports as x")
    .leftJoin("mz_subscriptions as s", "s.id", "x.export_id")
    .leftJoin("mz_sessions as ss", "ss.id", "s.session_id")
    .leftJoin(transientNames.as("n"), "n.exportId", "x.export_id")
    .where((eb) =>
      eb.or([eb("x.export_id", "like", "u%"), eb("x.export_id", "like", "t%")]),
    )
    .select([
      sql<WorkerCpuRow["kind"]>`'export'`.as("kind"),
      sql<string>`${sql.ref("x.dataflow_id")}::text`.as("dataflowId"),
      sql<number | null>`NULL::int4`.as("workerId"),
      sql<number | null>`NULL::float8`.as("elapsedNs"),
      sql<string | null>`${sql.ref("x.export_id")}`.as("objectId"),
      sql<number | null>`${sql.ref("ss.connection_id")}`.as("connectionId"),
      sql<string | null>`${sql.ref("n.name")}`.as("dataflowName"),
    ]);
}

/**
 * Each dataflow's time on each worker and what each dataflow maintains, in
 * one subscribe that ends on its own once its frontier passes `upToMs`, so a
 * client that stops reading without closing it stops costing the replica.
 */
export function buildWorkerCpuSubscribe(upToMs: number) {
  return buildSubscribeQuery<WorkerCpuRow>(
    buildDataflowElapsedQuery().unionAll(buildDataflowExportsQuery()),
    {
      upsertKey: ["kind", "dataflowId", "workerId", "objectId"],
      upToMs,
    },
  );
}

/** A `buildWorkerCpuSubscribe` row's upsert key. */
export const workerCpuRowKey = (row: WorkerCpuRow) =>
  `${row.kind}|${row.dataflowId}|${row.workerId}|${row.objectId}`;

/** `buildWorkerCpuSubscribe`'s rows, split by kind. */
export function splitWorkerCpuRows(rows: WorkerCpuRow[]) {
  const dataflows: DataflowWorkerCpuRow[] = [];
  const exports: DataflowExportRow[] = [];
  for (const row of rows) {
    if (row.kind === "elapsed") {
      const { dataflowId, workerId, elapsedNs } = row;
      dataflows.push({ dataflowId, workerId, elapsedNs });
    } else {
      const { objectId, dataflowId, connectionId, dataflowName } = row;
      exports.push({ objectId, dataflowId, connectionId, dataflowName });
    }
  }
  return { dataflows, exports };
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #41294** (2026-12-01): **orchestrator: preserve UTF-8 tracing headers on replicas**
  *Symptoms*: ASCII conversion panicked on non-ASCII headers accepted by the CLI. Decode the original UTF-8 bytes when building replica arguments.  Closes: [SQL-384](https://linear.app/materializeinc/issue/SQL-384)  Test run: https://buildkite.com/materialize/nightly/builds/18951

- **Issue #41288** (2026-12-01): **sql: Check for unsafe functions when describing statements**
  *Symptoms*: Describing a statement can evaluate constant expressions, such as EXECUTE parameters and constant LIMITs, so `EXECUTE p(mz_unsafe.mz_panic('x'))` crashed environmentd before planning checked for mz_unsafe functions.  Closes: [SQL-927](https://linear.app/materializeinc/issue/SQL-927)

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

### Incident Patch 1: `382220fb` (2026-12-01)
**Commit Message**: CLO-477: frontegg-auth: reject tokens lacking a required permission (#41084)

Linear:
https://linear.app/materializeinc/issue/CLO-477/reject-frontegg-logins-to-materialize-that-lack

### Problem
environmentd (pgwire, HTTP/WS) and balancerd accept any validly signed
Frontegg token for the tenant, whatever permissions it carries. A
Billing Admin, who has only billing permissions, can still run SQL with
their console JWT or with an app password they created under an earlier
role.

### Solution
`validate_access_token` now rejects any token whose `permissions` claim
lacks `materialize.database.access`
(`mz_frontegg_auth::REQUIRED_PERMISSION`), returning the new
`Error::MissingPermission`. That error counts as a credential rejection,
so balancerd does not record it as a server fault. The check is
unconditional and covers every Frontegg path: pgwire, HTTP Basic/Bearer,
WebSocket, MCP, balancerd, and the periodic session refresh. Admins get
no bypass; they pass because the Admin role carries the permission.

Superuser status now comes from the `materialize.database.superuser`
permission (`SUPERUSER_PERMISSION`) instead of the
`--frontegg-admin-role` role name.
[CLO-478](https://linear.app/

**File**: `src/balancerd/src/bin/balancerd.rs` (modified, +9/-7)
```diff
@@ -75,9 +75,10 @@ pub struct ServiceArgs {
     static_resolver_addr: Option<String>,
     /// Frontegg resolver address template. `{}` is replaced with the user's frontegg tenant id to
     /// get a DNS address. The first IP that address resolves to is the proxy destinations.
-    #[clap(long,
+    #[clap(
+        long,
         value_name = "HOST.{}.NAME:PORT",
-        requires_all = &["frontegg_api_token_url", "frontegg_admin_role"],
+        requires = "frontegg_api_token_url"
     )]
     frontegg_resolver_template: Option<String>,
     /// HTTPS resolver address template. `{}` is replaced with the first subdomain of the HTTPS SNI
@@ -124,13 +125,15 @@ pub struct ServiceArgs {
         requires = "frontegg_resolver_template"
     )]
     frontegg_api_token_url: Option<String>,
-    /// The name of the admin role in Frontegg.
+    /// Ignored. Superuser status comes from `mz_frontegg_auth::SUPERUSER_PERMISSION`.
+    // TODO: remove once cloud stops passing it. Until then, removing it fails startup.
     #[clap(
-        long,
+        long = "frontegg-admin-role",
         env = "FRONTEGG_ADMIN_ROLE",
-        requires = "frontegg_resolver_template"
+        requires = "frontegg_resolver_template",
+        hide = true
     )]
-    frontegg_admin_role: Option<String>,
+    _frontegg_admin_role: Option<String>,
     /// An SDK key for LaunchDarkly.
     ///
     /// Setting this will enable synchronization of LaunchDarkly features.
@@ -252,7 +255,6 @@ pub async fn run(
                     },
                     tenant_id: None,
                     now: mz_ore::now::SYSTEM_TIME.clone(),
-                    admin_role: args.frontegg_admin_role.expect("clap enforced"),
                     refresh_drop_lru_size: DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE,
                     refresh_drop_factor: DEFAULT_REFRESH_DROP_FACTOR,
                 },
```

**File**: `src/balancerd/tests/server.rs` (modified, +1/-2)
```diff
@@ -74,7 +74,7 @@ async fn test_balancer() {
         description: None,
         created_at: Utc::now(),
     }];
-    let roles = Vec::new();
+    let roles = vec!["MaterializePlatform".to_string()];
     let users = BTreeMap::from([(
         email.clone(),
         UserConfig {
@@ -119,7 +119,6 @@ async fn test_balancer() {
             decoding_key: DecodingKey::from_rsa_pem(&ca.pkey.public_key_to_pem().unwrap()).unwrap(),
             tenant_id: Some(tenant_id),
             now: SYSTEM_TIME.clone(),
-            admin_role: "mzadmin".to_string(),
             refresh_drop_lru_size: DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE,
             refresh_drop_factor: DEFAULT_REFRESH_DROP_FACTOR,
         },
```

**File**: `src/environmentd/src/http.rs` (modified, +11/-1)
```diff
@@ -86,7 +86,7 @@ use mz_auth::user::ExternalUserMetadata;
 use mz_authenticator::Authenticator;
 use mz_controller::ReplicaHttpLocator;
 use mz_dyncfg::ConfigSet;
-use mz_frontegg_auth::Error as FronteggError;
+use mz_frontegg_auth::{AuthSessionHandle, Error as FronteggError};
 use mz_http_util::DynamicFilterTarget;
 use mz_ore::cast::u64_to_usize;
 use mz_ore::metrics::MetricsRegistry;
@@ -820,6 +820,7 @@ async fn x_materialize_user_header_auth(mut req: Request, next: Next) -> impl In
             authenticated: Authenticated,
             authenticator_kind: mz_auth::AuthenticatorKind::None,
             groups: None,
+            frontegg_session: None,
         });
     }
     Ok(next.run(req).await)
@@ -874,11 +875,14 @@ pub struct AuthedUser {
     authenticator_kind: mz_auth::AuthenticatorKind,
     /// Groups from JWT claims for OIDC group-to-role sync.
     groups: Option<Vec<String>>,
+    /// The refreshing Frontegg session behind an app-password login.
+    frontegg_session: Option<AuthSessionHandle>,
 }
 
 pub struct AuthedClient {
     pub client: SessionClient,
     pub connection_guard: Option<ConnectionHandle>,
+    pub frontegg_session: Option<AuthSessionHandle>,
 }
 
 impl AuthedClient {
@@ -895,6 +899,7 @@ impl AuthedClient {
     where
         F: FnOnce(&mut AdapterSession),
     {
+        let frontegg_session = user.frontegg_session;
         let conn_id = adapter_client.new_conn_id()?;
         let mut session = adapter_client.new_session(
             AdapterSessionConfig {
@@ -932,6 +937,7 @@ impl AuthedClient {
         Ok(AuthedClient {
             client: adapter_client,
             connection_guard,
+            frontegg_session,
         })
     }
 }
@@ -1517,6 +1523,7 @@ pub(crate) async fn ensure_session_unexpired(
         authenticated: session_data.authenticated,
         authenticator_kind: session_data.authenticator_kind,
         groups: None,
+        frontegg_session: None,
     })
 }
 
@@ -1526,6 +1533,7 @@ async fn auth(
     challenges: &WwwAuthenticateChallenges,
     group_claim: Option<&str>,
 ) -> Result<AuthedUser, AuthError> {
+    let mut frontegg_session = None;
     let (name, external_metadata_rx, authenticated, groups) = match authenticator {
         Authenticator::Frontegg(frontegg) => match creds {
             Some(Credentials::Password { username, password }) => {
@@ -1535,6 +1543,7 @@ async fn auth(
                 let name = auth_session.user().into();
                 let groups = auth_session.groups();
                 let external_metadata_rx = Some(auth_session.external_metadata_rx());
+                frontegg_session = Some(auth_session);
                 (name, external_metadata_rx, authenticated, groups)
             }
             Some(Credentials::Token { token }) => {
@@ -1613,6 +1622,7 @@ async fn auth(
         authenticated,
         authenticator_kind: authenticator.kind(),
         groups,
+        frontegg_session,
     })
 }
 
```

**File**: `src/environmentd/src/http/sql.rs` (modified, +21/-0)
```diff
@@ -34,6 +34,7 @@ use mz_adapter::{
 };
 use mz_auth::password::Password;
 use mz_catalog::memory::objects::{Cluster, ClusterReplica};
+use mz_frontegg_auth::AuthSessionHandle;
 use mz_interchange::encode::TypedDatum;
 use mz_interchange::json::{JsonNumberPolicy, ToJson};
 use mz_ore::cast::CastFrom;
@@ -415,6 +416,19 @@ async fn run_ws(state: WsState, user: Option<ExistingUser>, peer_addr: IpAddr, m
                 let _ = send_ws_response(&mut ws, WebSocketResponse::Error(err.into())).await;
                 return;
             },
+            // A Frontegg session expires when a refresh fails, for example because the user lost
+            // database access. Without this the socket keeps running SQL with the privileges the
+            // last successful refresh granted.
+            _ = frontegg_session_expired(&mut client.frontegg_session) => {
+                client.client.terminate().await;
+                let _ = ws
+                    .send(Message::Close(Some(CloseFrame {
+                        code: CloseCode::Policy.into(),
+                        reason: "authentication expired".into(),
+                    })))
+                    .await;
+                return;
+            },
             message = ws.recv() => message,
         };
 
@@ -480,6 +494,13 @@ async fn run_ws(state: WsState, user: Option<ExistingUser>, peer_addr: IpAddr, m
     }
 }
 
+async fn frontegg_session_expired(session: &mut Option<AuthSessionHandle>) {
+    match session {
+        Some(session) => session.expired().await,
+        None => std::future::pending().await,
+    }
+}
+
 async fn run_ws_request(
     req: Result<SqlRequest, Error>,
     client: &mut AuthedClient,
```

**File**: `src/environmentd/tests/auth.rs` (modified, +225/-35)
```diff
@@ -43,6 +43,7 @@ use mz_environmentd::{WebSocketAuth, WebSocketResponse};
 use mz_frontegg_auth::{
     Authenticator as FronteggAuthentication, AuthenticatorConfig as FronteggConfig, ClaimMetadata,
     ClaimTokenType, Claims, DEFAULT_REFRESH_DROP_FACTOR, DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE,
+    REQUIRED_PERMISSION, SUPERUSER_PERMISSION,
 };
 use mz_frontegg_mock::{
     FronteggMockServer, models::ApiToken, models::TenantApiTokenConfig, models::UserConfig,
@@ -488,7 +489,7 @@ async fn test_auth_expiry() {
         description: None,
         created_at: Utc::now(),
     }];
-    let roles = Vec::new();
+    let roles = vec!["MaterializePlatform".to_string()];
     let users = BTreeMap::from([(
         email.clone(),
         UserConfig {
@@ -531,7 +532,6 @@ async fn test_auth_expiry() {
             decoding_key: DecodingKey::from_rsa_pem(&ca.pkey.public_key_to_pem().unwrap()).unwrap(),
             tenant_id: Some(tenant_id),
             now: SYSTEM_TIME.clone(),
-            admin_role: "mzadmin".to_string(),
             refresh_drop_lru_size: DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE,
             refresh_drop_factor: DEFAULT_REFRESH_DROP_FACTOR,
         },
@@ -559,6 +559,29 @@ async fn test_auth_expiry() {
         .await
         .unwrap();
 
+    let ws_uri = Uri::builder()
+        .scheme("wss")
+        .authority(&*format!(
+            "{}:{}",
+            Ipv4Addr::LOCALHOST,
+            server.http_local_addr().port()
+        ))
+        .path_and_query("/api/experimental/sql")
+        .build()
+        .unwrap();
+    let ws_stream = make_ws_tls(&ws_uri, |b| Ok(b.set_verify(SslVerifyMode::NONE)));
+    let (mut ws, _resp) =
+        tungstenite::client(ClientRequestBuilder::new(ws_uri.clone()), ws_stream).unwrap();
+    let ws_auth = WebSocketAuth::Basic {
+        user: frontegg_user.to_string(),
+        password: Password(frontegg_password.to_string()),
+        options: BTreeMap::new(),
+    };
+    ws.send(Message::Text(
+        serde_json::to_string(&ws_auth).unwrap().into(),
+    ))
+    .unwrap();
+
     assert_eq!(
         pg_client
             .query_one("SELECT current_user", &[])
@@ -591,6 +614,12 @@ async fn test_auth_expiry() {
             .await
             .is_err()
     );
+    let close = loop {
+        if let Message::Close(frame) = ws.read().unwrap() {
+            break frame;
+        }
+    };
+    assert_eq!(close.unwrap().reason, "authentication expired");
 }
 
 #[allow(clippy::unit_arg)]
@@ -635,7 +664,7 @@ async fn test_auth_base_require_tls_frontegg() {
                 password,
                 tenant_id,
                 initial_api_tokens,
-                roles: Vec::new(),
+                roles: vec!["MaterializePlatform".to_string()],
                 auth_provider: None,
                 verified: None,
                 metadata: None,
@@ -649,7 +678,7 @@ async fn test_auth_base_require_tls_frontegg() {
                 password: system_password,
                 tenant_id,
                 initial_api_tokens: system_initial_api_tokens,
-                roles: Vec::new(),
+                roles: vec!["MaterializePlatform".to_string()],
                 auth_provider: None,
                 verified: None,
                 metadata: None,
@@ -666,7 +695,7 @@ async fn test_auth_base_require_tls_frontegg() {
             },
             TenantApiTokenConfig {
                 tenant_id,
-                roles: vec![],
+                roles: vec!["MaterializePlatform".to_string()],
                 metadata: Some(ClaimMetadata {
                     user: Some("svc".into()),
                 }),
@@ -684,7 +713,7 @@ async fn test_auth_base_require_tls_frontegg() {
             },
             TenantApiTokenConfig {
                 tenant_id,
-                roles: vec![],
+                roles: vec!["MaterializePlatform".to_string()],
                 metadata: Some(ClaimMetadata {
                     user: Some("mz_system".into()),
                 }),
@@ -711,7 +740,7 @@ async fn test_auth_base_require_tls_frontegg() {
         user_id: None,
         tenant_id,
         roles: Vec::new(),
-        permissions: Vec::new(),
+        permissions: vec![REQUIRED_PERMISSION.to_string()],
         token_type: ClaimTokenType::UserToken,
         metadata: None,
         unknown_claims: Default::default(),
@@ -818,7 +847,6 @@ async fn test_auth_base_require_tls_frontegg() {
             decoding_key: DecodingKey::from_rsa_pem(&ca.pkey.public_key_to_pem().unwrap()).unwrap(),
             tenant_id: Some(tenant_id),
             now,
-            admin_role: "mzadmin".to_string(),
             refresh_drop_lru_size: DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE,
             refresh_drop_factor: DEFAULT_REFRESH_DROP_FACTOR,
         },
@@ -2713,7 +2741,7 @@ async fn test_auth_admin_non_superuser() {
     let admin_frontegg_user = "admin@_.com";
     let created_at = Utc::now();
 
-    let admin_role = "mzadmin";
+    let admin_role = "MaterializePlatformAdmin";
 
```

**File**: `src/environmentd/tests/server.rs` (modified, +11/-5)
```diff
@@ -2262,8 +2262,16 @@ async fn test_max_connections_limits() {
     let metrics_registry = MetricsRegistry::new();
 
     let tenant_id = Uuid::new_v4();
-    let regular_user = UserConfig::generate(tenant_id.clone(), "user@_.com", Vec::new());
-    let admin_user = UserConfig::generate(tenant_id.clone(), "admin@_.com", vec!["mzadmin".into()]);
+    let regular_user = UserConfig::generate(
+        tenant_id.clone(),
+        "user@_.com",
+        vec!["MaterializePlatform".into()],
+    );
+    let admin_user = UserConfig::generate(
+        tenant_id.clone(),
+        "admin@_.com",
+        vec!["MaterializePlatformAdmin".into()],
+    );
     let users = BTreeMap::from([
         (regular_user.email.clone(), regular_user.clone()),
         (admin_user.email.clone(), admin_user.clone()),
@@ -2296,7 +2304,6 @@ async fn test_max_connections_limits() {
             decoding_key: DecodingKey::from_rsa_pem(&ca.pkey.public_key_to_pem().unwrap()).unwrap(),
             tenant_id: Some(tenant_id),
             now: SYSTEM_TIME.clone(),
-            admin_role: "mzadmin".to_string(),
             refresh_drop_lru_size: DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE,
             refresh_drop_factor: DEFAULT_REFRESH_DROP_FACTOR,
         },
@@ -5576,7 +5583,7 @@ async fn test_cert_reloading() {
         description: None,
         created_at: Utc::now(),
     }];
-    let roles = Vec::new();
+    let roles = vec!["MaterializePlatform".to_string()];
     let users = BTreeMap::from([(
         email.clone(),
         UserConfig {
@@ -5621,7 +5628,6 @@ async fn test_cert_reloading() {
             decoding_key: DecodingKey::from_rsa_pem(&ca.pkey.public_key_to_pem().unwrap()).unwrap(),
             tenant_id: Some(tenant_id),
             now: SYSTEM_TIME.clone(),
-            admin_role: "mzadmin".to_string(),
             refresh_drop_lru_size: DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE,
             refresh_drop_factor: DEFAULT_REFRESH_DROP_FACTOR,
         },
```

**File**: `src/frontegg-auth/src/auth.rs` (modified, +26/-15)
```diff
@@ -42,6 +42,13 @@ pub const DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE: NonZeroUsize =
 /// assumption that a new instance of this session will be started soon.
 pub const DEFAULT_REFRESH_DROP_FACTOR: f64 = 0.05;
 
+/// The Frontegg permission a token must carry to connect to Materialize. Roles without it, like
+/// billing-only roles, are rejected.
+pub const REQUIRED_PERMISSION: &str = "materialize.database.access";
+
+/// The Frontegg permission that makes a user a Materialize superuser.
+pub const SUPERUSER_PERMISSION: &str = "materialize.database.superuser";
+
 /// The maximum length of a user name.
 pub const MAX_USER_NAME_LENGTH: usize = 255;
 
@@ -58,8 +65,6 @@ pub struct AuthenticatorConfig {
     pub tenant_id: Option<Uuid>,
     /// Function to provide system time to validate exp (expires at) field of JWTs.
     pub now: NowFn,
-    /// Name of admin role.
-    pub admin_role: String,
     /// How many [`AppPassword`]s we'll track the last dropped time for.
     ///
     /// TODO(parkmycar): Wire this up to LaunchDarkly.
@@ -114,7 +119,6 @@ impl Authenticator {
                 validation,
                 decoding_key: config.decoding_key,
                 tenant_id: config.tenant_id,
-                admin_role: config.admin_role,
                 now: config.now,
                 active_sessions,
                 dropped_sessions,
@@ -129,15 +133,11 @@ impl Authenticator {
         args: FronteggCliArgs,
         registry: &MetricsRegistry,
     ) -> Result<Option<Self>, Error> {
-        let config = match (
-            args.frontegg_tenant,
-            args.frontegg_api_token_url,
-            args.frontegg_admin_role,
-        ) {
-            (None, None, None) => {
+        let config = match (args.frontegg_tenant, args.frontegg_api_token_url) {
+            (None, None) => {
                 return Ok(None);
             }
-            (Some(tenant_id), Some(admin_api_token_url), Some(admin_role)) => {
+            (Some(tenant_id), Some(admin_api_token_url)) => {
                 let decoding_key = match (args.frontegg_jwk, args.frontegg_jwk_file) {
                     (None, Some(path)) => {
                         let jwk = std::fs::read(&path)
@@ -157,7 +157,6 @@ impl Authenticator {
                     decoding_key,
                     tenant_id: Some(tenant_id),
                     now: mz_ore::now::SYSTEM_TIME.clone(),
-                    admin_role,
                     refresh_drop_lru_size: DEFAULT_REFRESH_DROP_LRU_CACHE_SIZE,
                     refresh_drop_factor: DEFAULT_REFRESH_DROP_FACTOR,
                 }
@@ -319,6 +318,8 @@ impl Authenticator {
     ///
     ///   * The tenant ID in the token matches the `Authentication`'s tenant ID.
     ///
+    ///   * The token carries [`REQUIRED_PERMISSION`].
+    ///
     /// If `expected_user` is provided, the token's user name is additionally
     /// validated to match `expected_user`.
     pub fn validate_access_token(
@@ -415,7 +416,6 @@ struct AuthenticatorInner {
     #[derivative(Debug = "ignore")]
     decoding_key: DecodingKey,
     tenant_id: Option<Uuid>,
-    admin_role: String,
     now: NowFn,
     /// Session tracking.
     active_sessions: Mutex<BTreeMap<AppPassword, AuthSession>>,
@@ -616,6 +616,15 @@ impl AuthenticatorInner {
             }
         }
 
+        if !msg
+            .claims
+            .permissions
+            .iter()
+            .any(|p| p == REQUIRED_PERMISSION)
+        {
+            return Err(Error::MissingPermission);
+        }
+
         let user = msg.claims.user()?;
 
         if let Some(expected_user) = expected_user {
@@ -632,9 +641,11 @@ impl AuthenticatorInner {
             user: user.to_string(),
             user_id: msg.claims.user_id()?,
             tenant_id: msg.claims.tenant_id,
-            // The user is an administrator if they have the admin role that the
-            // `Authenticator` has been configured with.
-            is_admin: msg.claims.roles.contains(&self.admin_role),
+            is_admin: msg
+                .claims
+                .permissions
+                .iter()
+                .any(|p| p == SUPERUSER_PERMISSION),
             groups,
             _private: (),
         })
```

**File**: `src/frontegg-auth/src/error.rs` (modified, +7/-2)
```diff
@@ -40,6 +40,8 @@ pub enum Error {
     InvalidTenantApiTokenUser,
     #[error("tenant access token does not declare a user")]
     MissingTenantApiTokenUser,
+    #[error("access token lacks the permission required to connect")]
+    MissingPermission,
     #[error("request timeout")]
     Timeout(Arc<tokio::time::error::Elapsed>),
     #[error("internal error")]
@@ -48,7 +50,8 @@ pub enum Error {
 
 impl Error {
     /// Whether authentication failed because the client's credentials were rejected: Frontegg
-    /// refused them, or they are malformed or belong to a different user or tenant.
+    /// refused them, they are malformed or belong to a different user or tenant, or the user
+    /// lacks the required permission.
     ///
     /// Every other failure is on the server side. That includes Frontegg throttling (`408`,
     /// `429`) past the client's retries, and a token Frontegg issued for valid credentials that
@@ -64,7 +67,8 @@ impl Error {
             | Error::WrongUser
             | Error::UserNameTooLong
             | Error::InvalidTenantApiTokenUser
-            | Error::MissingTenantApiTokenUser => true,
+            | Error::MissingTenantApiTokenUser
+            | Error::MissingPermission => true,
             Error::InvalidTokenFormat(_)
             | Error::MissingClaims
             | Error::TokenExpired
@@ -160,6 +164,7 @@ mod tests {
         // Checks on what the client sent do not.
         assert!(Error::WrongUser.is_credential_rejection());
         assert!(Error::UserNameTooLong.is_credential_rejection());
+        assert!(Error::MissingPermission.is_credential_rejection());
         // The user a tenant API token declares is set when the client creates it.
         assert!(Error::MissingTenantApiTokenUser.is_credential_rejection());
     }
```

---

### Incident Patch 2: `ff2288fa` (2026-12-01)
**Commit Message**: openssh-static: build AWS-LC from the FIPS 4.x release line (#41280)

### Motivation

The static `ssh` client in `openssh-static` already uses AWS-LC instead
of OpenSSL, but it tracks mainline AWS-LC releases (currently
`v5.15.0`). AWS-LC FIPS 4.0.0 is now certified (CMVP #5596), and that
certificate is the first one with Ed25519 inside the module boundary.
Materialize's SSH tunnel keys are Ed25519. Building from the FIPS 4.x
release line keeps the image on the same code as a future FIPS build, so
turning FIPS mode on later is one cmake flag.

Part of [SEC-236](https://linear.app/materializeinc/issue/SEC-236).

### Description

- Build AWS-LC `v4.2.0`, a tag on the `fips-2025-09-12-lts` branch,
instead of mainline `v5.15.0`.
- Renovate tracks AWS-LC only on `v4.x` tags, since mainline releases
are not FIPS-branch code. Moving to the 5.x FIPS line once it is
certified means changing that pattern.
- FIPS mode stays off. `-DFIPS=1` adds power-on self-tests that cost
about 10 ms on every `ssh` start, against 0.5 ms without them, and every
SSH tunnel connection starts `ssh`. The Dockerfile records this.
- The image build checks that `ssh -V` reports the AWS-LC version it was
built with.

**File**: `misc/images/openssh-static/Dockerfile` (modified, +12/-7)
```diff
@@ -15,9 +15,11 @@
 # OpenSSH natively supports AWS-LC as a crypto backend (no patches needed).
 # See: https://github.com/openssh/openssh-portable/blob/master/INSTALL
 #
-# FIPS support is built separately; see the SEC-236 FIPS draft (it requires a
-# FIPS-branch AWS-LC tag and OpenSSH >= 10.0, and is gated on AWS-LC-FIPS 3.x
-# completing NIST CMVP validation).
+# AWS-LC comes from its FIPS 4.x release line, the line covered by CMVP
+# certificate #5596 (AWS-LC FIPS 4.0.0), but is built without FIPS mode.
+# `-DFIPS=1` adds power-on self-tests that cost about 10ms on every `ssh` start,
+# measured locally against 0.5ms without them, and every SSH tunnel connection
+# starts `ssh`.
 #
 # Usage:
 #   bin/mzimage acquire openssh-static
@@ -28,8 +30,11 @@
 # debian-base fetches apt sources over HTTPS.
 MZFROM debian-base AS builder
 
-# renovate: datasource=github-tags depName=aws/aws-lc extractVersion=^(?<version>v\d+\.\d+\.\d+)$
-ARG AWS_LC_VERSION=v5.15.0
+# The v4.x tags are cut from the `fips-2025-09-12-lts` branch. Mainline AWS-LC
+# releases are tagged v5.x and are not FIPS-branch code, so Renovate is held to
+# v4.x. Move to the next FIPS line once NIST certifies it.
+# renovate: datasource=github-tags depName=aws/aws-lc extractVersion=^(?<version>v4\.\d+\.\d+)$
+ARG AWS_LC_VERSION=v4.2.0
 # OpenSSH >= 10.0 is required: it natively stubs BN_set_flags() for AWS-LC,
 # avoiding any need to hand-define the removed BN_FLG_CONSTTIME flag.
 # renovate: datasource=github-tags depName=openssh/openssh-portable versioning=regex:^V_(?<major>\d+)_(?<minor>\d+)_P(?<patch>\d+)$
@@ -81,9 +86,9 @@ RUN git clone --depth 1 --branch ${OPENSSH_VERSION} https://github.com/openssh/o
     && make -j"$(nproc)" ssh \
     && strip ssh
 
-# Verify the binary is not dynamically linked and is functional.
+# Verify the binary is static and reports the AWS-LC version it was built with.
 RUN ! ldd ssh 2>/dev/null \
-    && ./ssh -V
+    && ./ssh -V 2>&1 | tee /dev/stderr | grep -qF "AWS-LC ${AWS_LC_VERSION#v}"
 
 # Output stage: just the binary.
 FROM scratch
```

**File**: `misc/images/openssh-static/mzbuild.yml` (modified, +1/-1)
```diff
@@ -8,4 +8,4 @@
 # by the Apache License, Version 2.0.
 
 name: openssh-static
-description: Statically-linked OpenSSH ssh client built against AWS-LC (FIPS optional).
+description: Statically-linked OpenSSH ssh client built against AWS-LC from its FIPS release line.
```

---

### Incident Patch 3: `6fa0c0b0` (2026-12-01)
**Commit Message**: transform: Preserve nullability when folding outer CASE arms (#41013)

Preserve the nullability of a CASE expression when folding an outer arm
into a literal lookup. A downstream `IS NULL` filter could otherwise
discard rows that match a NULL-producing arm.

The sqllogictest additions check the inferred result type and the rows
returned for both a new key and a duplicate key whose earlier arm takes
precedence.

Closes: [CPU-147](https://linear.app/materializeinc/issue/CPU-147)

**File**: `src/transform/src/case_literal.rs` (modified, +9/-2)
```diff
@@ -148,7 +148,7 @@ impl CaseLiteralTransform {
         column_types: &[ReprColumnType],
     ) -> Result<(), TransformError> {
         expr.try_visit_mut_post(&mut |node: &mut MirScalarExpr| {
-            try_fold_into_case_literal(node);
+            try_fold_into_case_literal(node, column_types);
             try_create_case_literal(node, column_types);
             Ok(())
         })
@@ -162,7 +162,7 @@ impl CaseLiteralTransform {
 /// Because we traverse bottom-up, the current If is an *earlier* arm than anything
 /// already in the CaseLiteral. For duplicates, the outer/earlier arm wins per SQL
 /// CASE semantics, so we overwrite the existing entry.
-fn try_fold_into_case_literal(expr: &mut MirScalarExpr) {
+fn try_fold_into_case_literal(expr: &mut MirScalarExpr, column_types: &[ReprColumnType]) {
     let MirScalarExpr::If { cond, then, els } = expr else {
         return;
     };
@@ -182,6 +182,13 @@ fn try_fold_into_case_literal(expr: &mut MirScalarExpr) {
         return;
     }
 
+    // Widen `return_type` to the type of the replaced If, else a nullable `then` would leave the
+    // CaseLiteral typed as non-nullable.
+    let return_type = ReprColumnType::from(&cl.return_type)
+        .union(&then.typ(column_types))
+        .expect("incompatible branch types");
+    cl.return_type = SqlColumnType::from_repr(&return_type);
+
     if let Some(existing_idx) = cl.get(literal_row) {
         // Duplicate literal: overwrite with the earlier arm's result (this If).
         exprs[existing_idx] = then.take();
```

**File**: `test/sqllogictest/transform/case_literal.slt` (modified, +31/-0)
```diff
@@ -241,6 +241,37 @@ FROM t WHERE y = 'null'
 ----
 0
 
+# Folding a nullable arm into the lookup must make its result nullable.
+query T multiline
+EXPLAIN OPTIMIZED PLAN WITH(humanized expressions, types) AS VERBOSE TEXT FOR
+SELECT CASE x WHEN 1 THEN NULL WHEN 2 THEN 2 WHEN 3 THEN 3 ELSE 0 END AS r FROM t
+----
+Explained Query:
+  Project (#3) // { types: "(r_int32?)" }
+    Map (case_lookup #0{x} when 1 then null when 2 then 2 when 3 then 3 else 0 end) // { types: "(r_int32?, r_string?, r_int32?, r_int32?)" }
+      ReadStorage materialize.public.t // { types: "(r_int32?, r_string?, r_int32?)" }
+
+Source materialize.public.t
+
+Target cluster: quickstart
+
+EOF
+
+query I
+SELECT x FROM (
+  SELECT x, CASE x WHEN 1 THEN NULL WHEN 2 THEN 2 WHEN 3 THEN 3 ELSE 0 END AS r FROM t
+) sub WHERE r IS NULL
+----
+1
+
+# An earlier arm with the same key takes precedence.
+query I
+SELECT x FROM (
+  SELECT x, CASE WHEN x = 1 THEN NULL WHEN x = 2 THEN 2 WHEN x = 1 THEN 1 ELSE 0 END AS r FROM t
+) sub WHERE r IS NULL
+----
+1
+
 # Verify JSON serialization of a CaseLiteral plan succeeds.
 # The global ID churns across runs, so replace it with a placeholder.
 replace ("User": )\d+  ${1}<ID>
```

#### Recent Merged Pull Requests:
- **PR #41294** (2026-12-01): orchestrator: preserve UTF-8 tracing headers on replicas (@def-)
- **PR #41288** (2026-12-01): sql: Check for unsafe functions when describing statements (@def-)
- **PR #41286** (2026-12-01): test/terraform: unpin EKS cluster_version (@alex-hunt-materialize)
- **PR #41285** (closed): ci: Try 4 vCPUs for four more test steps (on top of #41265) (@def-)
- **PR #41284** (2026-12-01): adapter: speed up repeated catalog consistency checks (@def-)
- **PR #41281** (2026-12-01): ci: Nightly fixes (2026-12-01) (@def-)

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

## X. CLO-477: frontegg-auth: reject tokens lacking a required permission

**RULE**:
When implementing operations in `src/balancerd/src/bin/balancerd.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MaterializeInc/materialize. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `382220fb`: CLO-477: frontegg-auth: reject tokens lacking a required permission. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/balancerd/src/bin/balancerd.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    #[clap(
        long,
        requires = "frontegg_api_token_url"
    /// Ignored. Superuser status comes from `mz_frontegg_auth::SUPERUSER_PERMISSION`.
    // TODO: remove once cloud stops passing it. Until then, removing it fails startup.
        long = "frontegg-admin-role",
        requires = "frontegg_resolver_template",
        hide = true
    _frontegg_admin_role: Option<String>,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    #[clap(long,
        requires_all = &["frontegg_api_token_url", "frontegg_admin_role"],
    /// The name of the admin role in Frontegg.
        long,
        requires = "frontegg_resolver_template"
    frontegg_admin_role: Option<String>,
                    admin_role: args.frontegg_admin_role.expect("clap enforced"),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `382220fb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
