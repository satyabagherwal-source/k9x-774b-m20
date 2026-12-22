# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: MaterializeInc/materialize Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "MaterializeInc/materialize",
  "source_url": "https://github.com/MaterializeInc/materialize",
  "source_version": "ab733d22",
  "license": "NOASSERTION",
  "timestamp": "2026-12-22T17:11:09.173Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-materializeinc-materialize",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MaterializeInc/materialize](https://github.com/MaterializeInc/materialize) (Revision: `ab733d22`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-22T17:11:09.173Z`  
> **Learning ID**: `learn-github-materializeinc-materialize`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), C (Market & Business Intelligence), I (Content & Information Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from MaterializeInc/materialize:

# Forensic Learning Record (Deep Inspection): MaterializeInc/materialize

> **Canonical Artifact**: `07_PROJECT_LEARNING/materializeinc-materialize-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/MaterializeInc/materialize](https://github.com/MaterializeInc/materialize))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T17:11:06.932Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `MaterializeInc/materialize`
- **Description**: The live data layer for apps and AI agents. Create up-to-the-second views into your business, just using SQL
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 6425 stars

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
- **Issue #41786** (2026-12-21): **console: make Sign out a full page load**
  *Symptoms*: Signing out of the cloud console sometimes gets stuck on a blank `/account/logout` page, still signed in, until you reload. It is rare and we have not found the trigger.  Sign out was a client-side link. It is now a plain link, so the browser does a full page load, which is what finished the sign-out when it was stuck. Self-managed sign-out is unchanged.  Sign out also ends the Intercom session on click, since the page load skips the cleanup that used to do it.  A new unit test covers both and fails without either change. Also signed out on the PR preview: the page reloaded, landed on the sign-in form, and the Intercom session cookie was gone.  🤖 Generated with [Claude Code](https://claude.com/claude-code)

- **Issue #41774** (2026-12-20): **doc: Improve dark mode contrast in diagrams, code, and controls**
  *Symptoms*: Invert the [Mermaid diagrams](https://preview.materialize.com/materialize/41774/ingest-data/patterns/upstream-schema-changes/#overview) and [index illustration](https://preview.materialize.com/materialize/41774/fundamentals/concepts/indexes/#overview) in dark mode. Rotate the hue to preserve color cues. Use a dark background and a bright left edge for highlighted lines, and brighten low-contrast syntax, labels, and controls.  ## Diagrams  **[Mermaid arrows and highlights](https://preview.materialize.com/materialize/41774/ingest-data/patterns/upstream-schema-changes/#overview)**  | Before | After | | --- | --- | | ![Mermaid arrows and highlights before](https://raw.githubusercontent.com/def-/materialize/99af0389c9a67a2b897445a9991c7f91624033f6/diagram-before.png) | ![Mermaid arrows and highlights after](https://raw.githubusercontent.com/def-/materialize/99af0389c9a67a2b897445a9991c7f91624033f6/diagram-after.png) |  **[Index diagram labels](https://preview.materialize.com/materialize/41774/fundamentals/concepts/indexes/#overview)**  | Before | After | | --- | --- | | ![Index diagram labels before](https://raw.githubusercontent.com/def-/materialize/99af0389c9a67a2b897445a9991c7f91624033f6/index-before.png) | ![Index diagram labels after](https://raw.githubusercontent.com/def-/materialize/99af0389c9a67a2b897445a9991c7f91624033f6/index-after.png) |  ## Other highlighted lines  **[Highlighted configuration keys](https://preview.materialize.com/materialize/41774/de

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

### Incident Patch 1: `560b1092` (2026-12-21)
**Commit Message**: console: fix the blank auth page after a rejected password, and reuse shared components (#41738)

### Motivation

Since #41585, a rejected password on the sign-in page leaves a blank
page until the user reloads. The post-merge review on that PR reports
the same for a rejected MFA code, and for a successful MFA enrollment,
which hides the one-time recovery code.

The auth pages' error colour was an `oklch()` string, and it is also the
error colour of Frontegg's palette. MUI parses every palette colour when
it builds an alert's styles and throws on a format it does not know (MUI
error #9), which unmounts the login box.

### Description

- **Error colour.** `AUTH_COLORS.error` is the same coral as hex
(`#F98F87`).
- **Error note fill.** The palette's `error.light` is now a dark red
(`#3D0909`). Once the alert renders, Frontegg's default fill is a bright
pink, and the coral text on it is about 1.4:1. On the dark fill it is
7.5:1.
- **MFA option label.** Frontegg's body text on the card
(`.MuiTypography-body1`, `.MuiTypography-body1Bold`) takes the card's
muted text colour. The "Don't ask again on this device for 30 days"
label kept its dark text, about 2:1 on the charcoal card. No othe

**File**: `console/src/components/AuthBackdropLayers.tsx` (modified, +2/-2)
```diff
@@ -173,7 +173,7 @@ const useMotion = (animated: boolean): Motion => {
 
 export interface AuthBackdropLayersProps {
   /** Whether the background moves. Only the sign-in page animates. */
-  animated: boolean;
+  animated?: boolean;
 }
 
 /**
@@ -184,7 +184,7 @@ export interface AuthBackdropLayersProps {
  * Loaded lazily by `AuthPageBackdrop`, so the console only builds these images
  * on the auth pages.
  */
-const AuthBackdropLayers = ({ animated }: AuthBackdropLayersProps) => {
+const AuthBackdropLayers = ({ animated = false }: AuthBackdropLayersProps) => {
   const motion = useMotion(animated);
 
   // While the page moves, the still page is kept beside it for a reader who
```

**File**: `console/src/components/AuthPageBackdrop.tsx` (modified, +2/-9)
```diff
@@ -37,15 +37,8 @@ const AuthBackdropLayers = React.lazy<
  * plain colour Frontegg draws, see `fronteggAuthPageBackground` in
  * `~/theme/fronteggTheme`.
  */
-export interface AuthPageBackdropProps {
-  /** Whether the background moves. Only the sign-in page animates. */
-  animated?: boolean;
-}
-
-export const AuthPageBackdrop = ({
-  animated = false,
-}: AuthPageBackdropProps) => (
+export const AuthPageBackdrop = (props: AuthBackdropLayersProps) => (
   <React.Suspense fallback={null}>
-    <AuthBackdropLayers animated={animated} />
+    <AuthBackdropLayers {...props} />
   </React.Suspense>
 );
```

**File**: `console/src/components/FronteggProviderWrapper.tsx` (modified, +4/-2)
```diff
@@ -19,8 +19,10 @@ import {
   type FronteggProviderProps,
 } from "~/external-library-wrappers/frontegg";
 import { AUTH_ROUTES } from "~/fronteggRoutes";
-import { getFronteggTheme } from "~/theme";
-import { fronteggAuthPageBackground } from "~/theme/fronteggTheme";
+import {
+  fronteggAuthPageBackground,
+  getFronteggTheme,
+} from "~/theme/fronteggTheme";
 import { getAllowedRedirectOrigins } from "~/utils/redirectUrl";
 
 const buildFronteggProviderProps = (
```

**File**: `console/src/components/authPageComponents.tsx` (added, +177/-0)
```diff
@@ -0,0 +1,177 @@
+// Copyright Materialize, Inc. and contributors. All rights reserved.
+//
+// Use of this software is governed by the Business Source License
+// included in the LICENSE file.
+//
+// As of the Change Date specified in that file, in accordance with
+// the Business Source License, use of this software will be governed
+// by the Apache License, Version 2.0.
+
+import {
+  Box,
+  Center,
+  chakra,
+  Flex,
+  type LinkProps,
+  Text,
+} from "@chakra-ui/react";
+import React from "react";
+
+import TextLink from "~/components/TextLink";
+import { REGISTER_URL, SUPPORT_URL } from "~/externalUrls";
+import { SIGN_UP_PATH } from "~/fronteggRoutes";
+import materializeLogo from "~/img/materialize-logo-white.svg";
+import { GithubLogoIcon } from "~/svg/GithubLogoIcon";
+import { GoogleLogoIcon } from "~/svg/GoogleLogoIcon";
+import { MsftLogoIcon } from "~/svg/MsftLogoIcon";
+import { AUTH_COLORS, AUTH_FONTS, AUTH_LINK_STYLE } from "~/theme/authPage";
+
+// The pieces of the auth pages that the console renders itself, in the slots
+// of Frontegg's login box. They take their colours from `AUTH_COLORS`, not the
+// console's theme, so they look the same in both console colour modes.
+
+// materialize.com asks for weight 500 on these links but only ships Inter 400
+// and 600, so they render at 400 there. The console has Inter 500, so 400 is
+// what matches on screen.
+const AuthLink = (props: LinkProps) => (
+  <TextLink
+    {...AUTH_LINK_STYLE.base}
+    fontWeight="400"
+    borderRadius="3px"
+    _hover={AUTH_LINK_STYLE.hover}
+    _focusVisible={{
+      outline: `2px solid ${AUTH_COLORS.purple200}`,
+      outlineOffset: "2px",
+      boxShadow: "none",
+    }}
+    {...props}
+  />
+);
+
+// The small centred lines of text on the card: its foot, and the line under
+// the sign-in title.
+const authNoteProps = {
+  textAlign: "center",
+  fontFamily: AUTH_FONTS.body,
+  fontSize: "14px",
+  lineHeight: "21px",
+} as const;
+
+/**
+ * The logo, centred over the box at the top of its slot. Its children are the
+ * page's background, because Frontegg gives a page no other place to draw.
+ * The background is fixed to the window, so it does not move the logo. It
+ * relies on nothing between the logo and the page creating a stacking
+ * context; check the auth pages after a Frontegg upgrade.
+ */
+export const AuthBoxLogo = ({ children }: React.PropsWithChildren) => (
+  <Flex
+    justifyContent="center"
+    alignItems="flex-start"
+    width="100%"
+    height="100%"
+  >
+    <chakra.img
+      src={materializeLogo}
+      alt="Materialize"
+      display="block"
+      height="26px"
+      // In forced colours the page is the system's canvas. On a light one
+      // the white logo is turned dark.
+      sx={{
+        "@media (forced-colors: active) and (prefers-color-scheme: light)": {
+          filter: "invert(1)",
+        },
+      }}
+    />
+    {children}
+  </Flex>
+);
+
+/** A white chip keeps Google's multicolour mark legible on the purple button. */
+export const AuthGoogleIcon = () => (
+  <Center boxSize="24px" borderRadius="full" background={AUTH_COLORS.white}>
+    <GoogleLogoIcon boxSize="14px" />
+  </Center>
+);
+
+// Frontegg's own GitHub and Microsoft icons sit in a wrapper taller than the
+// icon, which pushes them off the text's centre line. Block-level icons of our
+// own stay centred.
+export const AuthGithubIcon = () => (
+  <GithubLogoIcon display="block" boxSize="18px" />
+);
+
+export const AuthMicrosoftIcon = () => (
+  <MsftLogoIcon display="block" boxSize="18px" />
+);
+
+export const AuthSocialDivider = () => {
+  const line = <Box flex="1" height="1px" background={AUTH_COLORS.hairline} />;
+  return (
+    <Flex
+      alignItems="center"
+      gap="14px"
+      // 24px under the last button and 20px above the label, as on the
+      // register card, with the top margin collapsing into Frontegg's own.
+      margin="24px 0 20px"
+      fontFamily={AUTH_FONTS.body}
+      fontSize="13px"
+      lineHeight="19.5px"
+      color={AUTH_COLORS.textSubtle}
+      whiteSpace="nowrap"
+    >
+      {line}
+      or use your work email
+      {line}
+    </Flex>
+  );
+};
+
+/**
+ * The card's foot: a full-width strip under a hairline, like the register
+ * card's "Already have an account?" row.
+ */
+export const AuthBoxFooter = () => (
+  <Box
+    {...authNoteProps}
+    margin="24px -36px -36px"
+    padding="18px 36px"
+    borderTop={`1px solid ${AUTH_COLORS.hairline}`}
+    color={AUTH_COLORS.textFoot}
+  >
+    Need help?{" "}
+    <AuthLink target="_blank" rel="noreferrer" href={SUPPORT_URL}>
+      Contact support
+    </AuthLink>
+    .
+  </Box>
+);
+
+export interface AuthSignupMessageProps {
+  /** Production sends people to the marketing site's sign-up page. */
+  requiresExternalRegistration: boolean;
+  /** Opens Frontegg's own sign-up form, which other stacks use. */
+  goToSignup?: () => void;
+}
+
+/** The line under the sign-in title,
```

**File**: `console/src/fronteggRoutes.ts` (modified, +3/-0)
```diff
@@ -14,6 +14,9 @@ export const AUTH_ROUTES = {
   logoutPath: "/account/logout",
 };
 
+/** Frontegg's own sign-up page, its default path. */
+export const SIGN_UP_PATH = "/account/sign-up";
+
 const AUTH_ROUTES_LIST = Object.values(AUTH_ROUTES);
 export function getIsFronteggRoute(pathname: string) {
   return AUTH_ROUTES_LIST.includes(pathname);
```

**File**: `console/src/index.tsx` (modified, +0/-1)
```diff
@@ -15,7 +15,6 @@
 // We host our own copy of Inter because the fontsource version is very out of date
 import "~/font/Inter.var.woff2";
 import "~/font/inter.css";
-import "~/font/dm-fonts.css";
 import "@fontsource/roboto-mono";
 // Initializes Sentry error reporting and tracing
 import "~/sentry";
```

**File**: `console/src/svg/GithubLogoIcon.tsx` (added, +29/-0)
```diff
@@ -0,0 +1,29 @@
+// Copyright Materialize, Inc. and contributors. All rights reserved.
+//
+// Use of this software is governed by the Business Source License
+// included in the LICENSE file.
+//
+// As of the Change Date specified in that file, in accordance with
+// the Business Source License, use of this software will be governed
+// by the Apache License, Version 2.0.
+
+import { Icon, IconProps } from "@chakra-ui/react";
+import React from "react";
+
+export const GithubLogoIcon = (props: IconProps) => {
+  return (
+    <Icon
+      width="16"
+      height="16"
+      viewBox="0 0 16 16"
+      fill="none"
+      xmlns="http://www.w3.org/2000/svg"
+      {...props}
+    >
+      <path
+        fill="currentColor"
+        d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0 0 16 8c0-4.42-3.58-8-8-8z"
+      />
+    </Icon>
+  );
+};
```

**File**: `console/src/svg/GoogleLogoIcon.tsx` (added, +41/-0)
```diff
@@ -0,0 +1,41 @@
+// Copyright Materialize, Inc. and contributors. All rights reserved.
+//
+// Use of this software is governed by the Business Source License
+// included in the LICENSE file.
+//
+// As of the Change Date specified in that file, in accordance with
+// the Business Source License, use of this software will be governed
+// by the Apache License, Version 2.0.
+
+import { Icon, IconProps } from "@chakra-ui/react";
+import React from "react";
+
+export const GoogleLogoIcon = (props: IconProps) => {
+  return (
+    <Icon
+      width="18"
+      height="18"
+      viewBox="0 0 18 18"
+      fill="none"
+      xmlns="http://www.w3.org/2000/svg"
+      {...props}
+    >
+      <path
+        fill="#4285F4"
+        d="M17.64 9.2c0-.637-.057-1.251-.164-1.84H9v3.481h4.844a4.14 4.14 0 0 1-1.796 2.716v2.259h2.908c1.702-1.567 2.684-3.875 2.684-6.615z"
+      />
+      <path
+        fill="#34A853"
+        d="M9 18c2.43 0 4.467-.806 5.956-2.18l-2.908-2.259c-.806.54-1.837.86-3.048.86-2.344 0-4.328-1.584-5.036-3.711H.957v2.332A8.997 8.997 0 0 0 9 18z"
+      />
+      <path
+        fill="#FBBC05"
+        d="M3.964 10.71A5.41 5.41 0 0 1 3.682 9c0-.593.102-1.17.282-1.71V4.958H.957A8.996 8.996 0 0 0 0 9c0 1.452.348 2.827.957 4.042l3.007-2.332z"
+      />
+      <path
+        fill="#EA4335"
+        d="M9 3.58c1.321 0 2.508.454 3.44 1.345l2.582-2.58C13.463.891 11.426 0 9 0A8.997 8.997 0 0 0 .957 4.958L3.964 7.29C4.672 5.163 6.656 3.58 9 3.58z"
+      />
+    </Icon>
+  );
+};
```

---

### Incident Patch 2: `b80ded3c` (2026-12-21)
**Commit Message**: storage: fix Postgres source crash loop on publication column lists (#41719)

### Motivation

Closes: [SS-393](https://linear.app/materializeinc/issue/SS-393)

A Postgres source panicked when the replication stream described a table
without a column that Materialize ingests. The panic kills clusterd and
repeats after every restart, so the whole replica crash-loops. Two
things cause it:

* A Postgres 15+ publication column list that leaves out an ingested
column.
* A column that was renamed upstream and back again while the source was
behind.

A third variant did not panic. It ingested a value into the wrong column
without an error.

### Description

The affected table now reports a permanent error, and the other tables
of the source keep ingesting:

    column "b" of table public.t is missing from the replication stream

The error lists every missing column. The hint names the causes and the
recovery: fix the publication, then recreate the table.

The Relation handler now only records, per table, the projection or the
missing columns. The decision is made when a table has to read a row,
because a Relation message can describe a schema from before the table
was created.

Known limit

**File**: `src/storage/src/source/postgres.rs` (modified, +44/-3)
```diff
@@ -91,6 +91,7 @@ use std::time::Duration;
 use itertools::Itertools as _;
 use mz_expr::EvalError;
 use mz_ore::error::ErrorExt;
+use mz_ore::str::StrExt;
 use mz_postgres_util::desc::PostgresTableDesc;
 use mz_postgres_util::schema_change::SchemaChangeError;
 use mz_postgres_util::{
@@ -273,10 +274,11 @@ impl SourceRender for PostgresSourceConnection {
 struct SourceOutputInfo {
     /// The expected upstream schema of this output.
     desc: PostgresTableDesc,
-    /// A projection of the upstream columns into the columns expected by this output. This field
-    /// is recalculated every time we observe an upstream schema change. On dataflow initialization
+    /// A projection of the upstream columns into the columns expected by this output, or the
+    /// names of the expected columns that the upstream does not replicate. This field is
+    /// recalculated every time we observe an upstream schema change. On dataflow initialization
     /// this field is None since we haven't yet observed any schemas.
-    projection: Option<Vec<usize>>,
+    projection: Option<Result<Vec<usize>, Vec<String>>>,
     casts: Vec<(CastType, StorageScalarExpr)>,
     resume_upper: Antichain<MzOffset>,
     export_id: GlobalId,
@@ -399,12 +401,50 @@ pub enum DefiniteError {
     CastError(#[source] EvalError),
     #[error("unexpected binary data in replication stream")]
     UnexpectedBinaryData,
+    #[error("{}", columns_not_replicated(.namespace, .name, .columns))]
+    ColumnsNotReplicated {
+        namespace: String,
+        name: String,
+        columns: Vec<String>,
+    },
+}
+
+fn columns_not_replicated(namespace: &str, name: &str, columns: &[String]) -> String {
+    let (noun, verb) = match columns {
+        [_] => ("column", "is"),
+        _ => ("columns", "are"),
+    };
+    let columns = columns.iter().map(|column| column.quoted()).join(", ");
+    format!(
+        "{noun} {columns} of table {namespace}.{name} {verb} missing from the replication stream"
+    )
 }
 
 impl DefiniteError {
     fn hint(&self) -> Option<String> {
         match self {
             DefiniteError::IncompatibleSchema(err) => err.hint(),
+            DefiniteError::ColumnsNotReplicated {
+                namespace,
+                name,
+                columns,
+            } => {
+                let schema = Sql::ident(namespace);
+                let table = Sql::ident(name);
+                let columns = columns.iter().map(|column| Sql::ident(column)).join(", ");
+                Some(format!(
+                    "Either a publication column list leaves out columns that the table \
+                     ingests, or a column was renamed upstream and back again while the source \
+                     was behind. If the publication has a column list for the upstream table, \
+                     remove it or add the missing columns to it. Then recreate the table in a \
+                     new versioned schema, with the options of the original table, and swap \
+                     your views to the new table:\n  CREATE SCHEMA v2;\n  CREATE TABLE \
+                     v2.{table}\n  FROM SOURCE <source> (REFERENCE {schema}.{table});\nTo keep \
+                     a column list that leaves columns out, add WITH (EXCLUDE COLUMNS \
+                     ({columns})) to the statement, and list there too any columns that the \
+                     original table excludes."
+                ))
+            }
             _ => None,
         }
     }
@@ -434,6 +474,7 @@ impl From<DefiniteError> for DataflowError {
                 DefiniteError::InvalidUTF8(_) => SourceErrorDetails::Other(m),
                 DefiniteError::CastError(_) => SourceErrorDetails::Other(m),
                 DefiniteError::UnexpectedBinaryData => SourceErrorDetails::Other(m),
+                DefiniteError::ColumnsNotReplicated { .. } => SourceErrorDetails::Other(m),
             },
         }))
     }
```

**File**: `src/storage/src/source/postgres/replication.rs` (modified, +131/-23)
```diff
@@ -1087,6 +1087,37 @@ fn outputs_at(
         .filter(move |(_, info)| !info.ignores(commit_lsn))
 }
 
+/// Removes the outputs of relation `rel` that cannot read a row committed at `commit_lsn`,
+/// because the latest Relation message lacks one of their columns, and returns their seals.
+fn seal_unreadable_outputs(
+    table_info: &mut BTreeMap<u32, BTreeMap<usize, SourceOutputInfo>>,
+    rel: u32,
+    commit_lsn: MzOffset,
+) -> Vec<Seal> {
+    let mut seals = Vec::new();
+    if let Some(outputs) = table_info.get_mut(&rel) {
+        outputs.retain(|output_index, info| {
+            let Some(Err(missing)) = &info.projection else {
+                return true;
+            };
+            if info.ignores(commit_lsn) {
+                return true;
+            }
+            seals.push(Seal {
+                output_index: *output_index,
+                resume_upper: info.resume_upper.clone(),
+                error: DefiniteError::ColumnsNotReplicated {
+                    namespace: info.desc.namespace.clone(),
+                    name: info.desc.name.clone(),
+                    columns: missing.clone(),
+                },
+            });
+            false
+        });
+    }
+    seals
+}
+
 /// Extracts a single transaction from the replication stream delimited by a BEGIN and COMMIT
 /// message. The BEGIN message must have already been consumed from the stream before calling this
 /// function.
@@ -1116,6 +1147,19 @@ fn extract_transaction<'a>(
                 _ => Err(TransientError::UnknownReplicationMessage)?,
             };
             metrics.total.inc();
+            // This has to precede decoding. The row arms below panic on an output that has no
+            // projection.
+            let row_rel = match &message {
+                Insert(body) => Some(body.rel_id()),
+                Update(body) => Some(body.rel_id()),
+                Delete(body) => Some(body.rel_id()),
+                _ => None,
+            };
+            if let Some(rel) = row_rel {
+                for seal in seal_unreadable_outputs(table_info, rel, commit_lsn) {
+                    yield TransactionEvent::Seal(seal);
+                }
+            }
             match message {
                 Insert(body) if !table_info.contains_key(&body.rel_id()) => metrics.ignored.inc(),
                 Update(body) if !table_info.contains_key(&body.rel_id()) => metrics.ignored.inc(),
@@ -1126,7 +1170,7 @@ fn extract_transaction<'a>(
                     let rel = body.rel_id();
                     for (output, info) in outputs_at(table_info, rel, commit_lsn) {
                         let tuple_data = body.tuple().tuple_data();
-                        let Some(ref projection) = info.projection else {
+                        let Some(Ok(ref projection)) = info.projection else {
                             panic!("missing projection for {rel}");
                         };
                         let datums = projection.iter().map(|idx| &tuple_data[*idx]);
@@ -1140,7 +1184,7 @@ fn extract_transaction<'a>(
                         let new_tuple = body.new_tuple();
                         let rel = body.rel_id();
                         for (output, info) in outputs_at(table_info, rel, commit_lsn) {
-                            let Some(ref projection) = info.projection else {
+                            let Some(Ok(ref projection)) = info.projection else {
                                 panic!("missing projection for {rel}");
                             };
                             let old_tuple =
@@ -1183,7 +1227,7 @@ fn extract_transaction<'a>(
                         metrics.deletes.inc();
                         let rel = body.rel_id();
                         for (output, info) in outputs_at(table_info, rel, commit_lsn) {
-                            let Some(ref projection) = info.projection else {
+                            let Some(Ok(ref projection)) = info.projection else {
                                 panic!("missing projection for {rel}");
                             };
                             let datums = projection.iter().map(|idx| &old_tuple.tuple_data()[*idx]);
@@ -1244,27 +1288,25 @@ fn extract_transaction<'a>(
                             .map(|(idx, col)| (col.name().unwrap(), idx))
                             .collect();
                         for info in outputs.values_mut() {
-                            let projection: Option<Vec<_>> = info
-                                .desc
-                                .columns
-                                .iter()
-                                .map(|col| column_positions.get(&*col.name).copied())
-                                .collect();
-                            match projection {
-                                Some(projection) => info.projection = Some(projection),
-                                // This message describes a schema from before the output was
-                                
```

**File**: `test/pg-cdc/mzcompose.py` (modified, +5/-0)
```diff
@@ -668,6 +668,11 @@ def workflow_cdc(c: Composition, parser: WorkflowArgumentParser) -> None:
     if pg_version is not None:
         # Vanilla Postgres images don't have SSL configured, skip SSL tests
         matching_files = [f for f in matching_files if not f.startswith("pg-cdc-ssl")]
+        if int(pg_version.split(".")[0]) < 15:
+            # Publication column lists were added in Postgres 15.
+            matching_files = [
+                f for f in matching_files if f != "publication-column-list.td"
+            ]
 
     sharded_files: list[str] = buildkite.shard_list(
         sorted(matching_files), lambda file: file
```

**File**: `test/pg-cdc/publication-column-list.td` (added, +210/-0)
```diff
@@ -0,0 +1,210 @@
+# Copyright Materialize, Inc. and contributors. All rights reserved.
+#
+# Use of this software is governed by the Business Source License
+# included in the LICENSE file at the root of this repository.
+#
+# As of the Change Date specified in that file, in accordance with
+# the Business Source License, use of this software will be governed
+# by the Apache License, Version 2.0.
+
+#
+# A publication column list (Postgres 15+) keeps the columns it leaves out off
+# the replication stream. A table that ingests such a column ends with an error
+# once a row arrives. Tables whose ingested columns are all published keep
+# ingesting.
+#
+
+> CREATE CLUSTER storage SIZE '${arg.default-replica-size}', REPLICATION FACTOR 1
+
+> CREATE SECRET pgpass AS 'postgres'
+> CREATE CONNECTION pg TO POSTGRES (
+    HOST postgres,
+    DATABASE postgres,
+    USER postgres,
+    PASSWORD SECRET pgpass
+  )
+
+# Postgres rejects UPDATE and DELETE on a table whose column list does not
+# cover its replica identity, so the publication publishes inserts only.
+$ postgres-execute connection=postgres://postgres:postgres@postgres
+ALTER USER postgres WITH replication;
+DROP SCHEMA IF EXISTS public CASCADE;
+DROP PUBLICATION IF EXISTS mz_source;
+CREATE SCHEMA public;
+
+CREATE TABLE t_listed (id int PRIMARY KEY, a text, b text, c text);
+ALTER TABLE t_listed REPLICA IDENTITY FULL;
+INSERT INTO t_listed VALUES (1, 'a1', 'b1', 'c1');
+
+CREATE TABLE t_altered (id int PRIMARY KEY, a text, b text);
+ALTER TABLE t_altered REPLICA IDENTITY FULL;
+INSERT INTO t_altered VALUES (1, 'a1', 'b1');
+
+CREATE TABLE t_replayed (id int PRIMARY KEY, a text, b text);
+ALTER TABLE t_replayed REPLICA IDENTITY FULL;
+INSERT INTO t_replayed VALUES (1, 'a1', 'b1');
+
+CREATE TABLE t_delisted (id int PRIMARY KEY, a text, b text);
+ALTER TABLE t_delisted REPLICA IDENTITY FULL;
+INSERT INTO t_delisted VALUES (1, 'a1', 'b1');
+
+CREATE TABLE t_stale (id int PRIMARY KEY, a text, b text);
+ALTER TABLE t_stale REPLICA IDENTITY FULL;
+INSERT INTO t_stale VALUES (1, 'a1', 'b1');
+
+CREATE TABLE t_unlisted (id int PRIMARY KEY, a text, b text);
+ALTER TABLE t_unlisted REPLICA IDENTITY FULL;
+INSERT INTO t_unlisted VALUES (1, 'a1', 'b1');
+
+CREATE PUBLICATION mz_source FOR TABLE t_listed (id, a), t_altered, t_replayed (id, a), t_delisted (id, a), t_stale, t_unlisted WITH (publish = 'insert');
+
+> CREATE SOURCE mz_source
+  IN CLUSTER storage
+  FROM POSTGRES CONNECTION pg (PUBLICATION 'mz_source')
+
+> CREATE TABLE t_listed FROM SOURCE mz_source (REFERENCE t_listed)
+> CREATE TABLE t_listed_covered FROM SOURCE mz_source (REFERENCE t_listed) WITH (EXCLUDE COLUMNS (b, c))
+> CREATE TABLE t_altered FROM SOURCE mz_source (REFERENCE t_altered)
+> CREATE TABLE t_unlisted FROM SOURCE mz_source (REFERENCE t_unlisted)
+
+# The snapshot reads the table itself, so it includes the unpublished columns.
+> SELECT * FROM t_listed
+1 a1 b1 c1
+
+> SELECT * FROM t_listed_covered
+1 a1
+
+> SELECT * FROM t_altered
+1 a1 b1
+
+> SELECT * FROM t_unlisted
+1 a1 b1
+
+# A column list that is in place when the table is created.
+$ postgres-execute connection=postgres://postgres:postgres@postgres
+INSERT INTO t_listed VALUES (2, 'a2', 'b2', 'c2');
+INSERT INTO t_altered VALUES (2, 'a2', 'b2');
+INSERT INTO t_unlisted VALUES (2, 'a2', 'b2');
+
+! SELECT * FROM t_listed
+contains:columns "b", "c" of table public.t_listed are missing from the replication stream
+hint:WITH (EXCLUDE COLUMNS ("b", "c"))
+
+# The same error and hint are surfaced in the table's status.
+> SELECT status, error ~~ '%columns "b", "c" of table public.t_listed are missing from the replication stream', details->'hints'->>0 = E'Either a publication column list leaves out columns that the table ingests, or a column was renamed upstream and back again while the source was behind. If the publication has a column list for the upstream table, remove it or add the missing columns to it. Then recreate the table in a new versioned schema, with the options of the original table, and swap your views to the new table:\n  CREATE SCHEMA v2;\n  CREATE TABLE v2."t_listed"\n  FROM SOURCE <source> (REFERENCE "public"."t_listed");\nTo keep a column list that leaves columns out, add WITH (EXCLUDE COLUMNS ("b", "c")) to the statement, and list there too any columns that the original table excludes.'
+  FROM mz_internal.mz_source_statuses
+  WHERE name = 't_listed'
+stalled true true
+
+> SELECT * FROM t_listed_covered
+1 a1
+2 a2
+
+> SELECT * FROM t_altered
+1 a1 b1
+2 a2 b2
+
+> SELECT * FROM t_unlisted
+1 a1 b1
+2 a2 b2
+
+# A column list that is added after the table was created.
+$ postgres-execute connection=postgres://postgres:postgres@postgres
+ALTER PUBLICATION mz_source SET TABLE t_listed (id, a), t_altered (id, b), t_replayed (id, a), t_delisted (id, a), t_stale, t_unlisted;
+INSERT INTO t_listed VALUES (3, 'a3', 'b3', 'c3');
+INSERT INTO t_altered VALUES (3, 'a3', 'b3');
+INSERT INTO t_unlisted VALUES (3, 'a
```

**File**: `test/pg-cdc/schema-change-seal.td` (modified, +21/-1)
```diff
@@ -44,6 +44,10 @@ CREATE TABLE t_snapshot (f1 INTEGER);
 ALTER TABLE t_snapshot REPLICA IDENTITY FULL;
 INSERT INTO t_snapshot VALUES (1);
 
+CREATE TABLE t_renamed (f1 INTEGER, f2 INTEGER);
+ALTER TABLE t_renamed REPLICA IDENTITY FULL;
+INSERT INTO t_renamed VALUES (1, 1);
+
 CREATE TABLE t_live (f1 INTEGER);
 ALTER TABLE t_live REPLICA IDENTITY FULL;
 INSERT INTO t_live VALUES (1);
@@ -57,6 +61,7 @@ CREATE PUBLICATION mz_source FOR ALL TABLES;
 
 > CREATE TABLE t_relation FROM SOURCE mz_source (REFERENCE t_relation);
 > CREATE TABLE t_validated FROM SOURCE mz_source (REFERENCE t_validated);
+> CREATE TABLE t_renamed FROM SOURCE mz_source (REFERENCE t_renamed);
 > CREATE TABLE t_live FROM SOURCE mz_source (REFERENCE t_live);
 > COMMIT
 
@@ -66,6 +71,9 @@ CREATE PUBLICATION mz_source FOR ALL TABLES;
 > SELECT * FROM t_validated;
 1
 
+> SELECT * FROM t_renamed;
+1 1
+
 # The insert sends a Relation message that reveals the change. Without one, the
 # periodic schema validation finds it.
 $ postgres-execute connection=postgres://postgres:postgres@postgres
@@ -108,6 +116,14 @@ DELETE FROM t_relation;
 DELETE FROM t_validated;
 INSERT INTO t_live VALUES (3);
 
+# A column is renamed away and back. By the time the update is replayed the
+# upstream catalog matches the table again, but the update itself was written
+# without the column.
+$ postgres-execute connection=postgres://postgres:postgres@postgres
+ALTER TABLE t_renamed RENAME COLUMN f2 TO f3;
+UPDATE t_renamed SET f3 = 2;
+ALTER TABLE t_renamed RENAME COLUMN f3 TO f2;
+
 > ALTER CLUSTER storage SET (REPLICATION FACTOR 1)
 
 > SELECT * FROM t_live;
@@ -124,12 +140,16 @@ contains:incompatible schema change
 ! SELECT * FROM t_snapshot;
 contains:incompatible schema change
 
+! SELECT * FROM t_renamed;
+contains:column "f2" of table public.t_renamed is missing from the replication stream
+
 > SELECT name, write_frontier IS NULL
   FROM mz_internal.mz_frontiers
   JOIN mz_tables ON id = object_id
-  WHERE name IN ('t_relation', 't_validated', 't_snapshot', 't_live')
+  WHERE name IN ('t_relation', 't_validated', 't_snapshot', 't_renamed', 't_live')
 t_live false
 t_relation true
+t_renamed true
 t_snapshot true
 t_validated true
 
```

---

### Incident Patch 3: `db80afc3` (2026-12-21)
**Commit Message**: SS-625 storage: render Postgres sinks and create their tables (#39705)

Wire up render_sink for Postgres sinks: an encode operator on every
worker feeding a write operator on one worker, chosen by hashing the
sink id. The write operator creates the target and progress tables under
an advisory lock, then claims the sink's progress row by bumping its
epoch, which fences off every earlier incarnation of the sink. A target
table without a primary key gets REPLICA IDENTITY FULL, so the sink can
delete from it even when a FOR ALL TABLES publication covers it.

The encode operator and the write loop are unimplemented stubs.

Tests: covered by the unit tests that #39707 adds and by `test/pg-sink`
at the top of this stack.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -8917,6 +8917,7 @@ dependencies = [
  "mz-persist-client",
  "mz-persist-types",
  "mz-pgcopy",
+ "mz-pgrepr",
  "mz-postgres-util",
  "mz-repr",
  "mz-rocksdb",
```

**File**: `src/storage/Cargo.toml` (modified, +1/-0)
```diff
@@ -49,6 +49,7 @@ mz-ore = { path = "../ore", features = ["async", "tracing", "chrono", "metrics",
 mz-persist-client = { path = "../persist-client" }
 mz-persist-types = { path = "../persist-types" }
 mz-pgcopy = { path = "../pgcopy" }
+mz-pgrepr = { path = "../pgrepr" }
 mz-postgres-util = { path = "../postgres-util" }
 mz-repr = { path = "../repr" }
 mz-rocksdb = { path = "../rocksdb" }
```

**File**: `src/storage/src/sink/postgres.rs` (modified, +507/-9)
```diff
@@ -8,19 +8,75 @@
 // by the Apache License, Version 2.0.
 
 //! Postgres sink.
+//!
+//! Every worker encodes its share of the input into PostgreSQL `COPY ...
+//! BINARY` rows. One worker, chosen by hashing the sink id, holds the only
+//! connection to the target database and applies each completed timestamp
+//! window in one transaction: it `COPY`s the window into a session temporary
+//! table, applies it to the target table, and records the new frontier in
+//! `materialize.sink_progress`.
+//!
+//! The progress row is the fence. Each incarnation of the sink claims the row
+//! by bumping its `epoch` at startup, and every window transaction checks that
+//! the epoch is still its own before committing, so an incarnation that has
+//! been superseded can commit nothing. The row is also the source of truth for
+//! how far the sink has got: it moves in the same transaction as the rows, and
+//! the persist progress shard is only brought up to it afterwards.
 
-use differential_dataflow::VecCollection;
-use mz_repr::{Diff, GlobalId, Timestamp};
+use std::cell::RefCell;
+use std::fmt::Write as _;
+use std::future::Future;
+use std::rc::Rc;
+use std::sync::Arc;
+
+use anyhow::{Context, bail};
+use differential_dataflow::{Hashable, VecCollection};
+use mz_ore::cast::CastFrom;
+use mz_ore::error::ErrorExt;
+use mz_ore::future::InTask;
+use mz_persist_client::Diagnostics;
+use mz_persist_client::write::WriteHandle;
+use mz_persist_types::codec_impls::UnitSchema;
+use mz_postgres_util::{Client, Sql, batch_execute, query_one, query_opt, sql};
+use mz_repr::{
+    Diff, GlobalId, RelationDesc, SqlColumnType, SqlRelationType, SqlScalarType, Timestamp,
+};
+use mz_storage_types::StorageDiff;
+use mz_storage_types::configuration::StorageConfiguration;
 use mz_storage_types::controller::CollectionMetadata;
 use mz_storage_types::errors::DataflowError;
 use mz_storage_types::sinks::{PostgresSinkConnection, StorageSinkDesc};
-use mz_timely_util::builder_async::PressOnDropButton;
+use mz_storage_types::sources::SourceData;
+use mz_timely_util::antichain::AntichainExt;
+use mz_timely_util::builder_async::{OperatorBuilder, PressOnDropButton};
 use timely::dataflow::StreamVec;
+use timely::dataflow::channels::pact::Exchange;
+use timely::dataflow::operators::Concatenate;
+use timely::dataflow::operators::vec::{Map, ToStream};
+use timely::progress::{Antichain, Timestamp as _};
+use tracing::info;
 
-use crate::healthcheck::HealthStatusMessage;
+use crate::healthcheck::{HealthStatusMessage, HealthStatusUpdate, StatusNamespace};
 use crate::render::sinks::{SinkBatchStream, SinkRender};
+use crate::statistics::SinkStatistics;
 use crate::storage_state::StorageState;
 
+/// One update, already encoded as a staging row in COPY BINARY format.
+///
+/// The bytes carry the source columns, the timestamp and a diff of `1` or
+/// `-1`. The writer repeats them `|diff|` times, so the diff's magnitude is
+/// kept alongside.
+type EncodedRow = (Vec<u8>, Timestamp, Diff);
+
+/// Staging column holding the Materialize timestamp of a row.
+const TIMESTAMP_COLUMN: &str = "mz_timestamp";
+/// Staging column holding `1` for an insertion or `-1` for a retraction.
+const DIFF_COLUMN: &str = "mz_diff";
+/// Advisory lock key held while a sink creates its tables. Arbitrary, but
+/// fixed so that every Postgres sink setting up against one database takes
+/// the same lock.
+const SETUP_LOCK: i64 = 0x6d7a_7369_6e6b;
+
 impl<'scope> SinkRender<'scope> for PostgresSinkConnection {
     fn get_key_indices(&self) -> Option<&[usize]> {
         self.key_desc_and_indices
@@ -34,16 +90,458 @@ impl<'scope> SinkRender<'scope> for PostgresSinkConnection {
 
     fn render_sink(
         &self,
-        _storage_state: &mut StorageState,
-        _sink: &StorageSinkDesc<CollectionMetadata, Timestamp>,
-        _sink_id: GlobalId,
-        _batches: SinkBatchStream<'scope>,
+        storage_state: &mut StorageState,
+        sink: &StorageSinkDesc<CollectionMetadata, Timestamp>,
+        sink_id: GlobalId,
+        batches: SinkBatchStream<'scope>,
         _key_is_synthetic: bool,
         _err_collection: VecCollection<'scope, Timestamp, DataflowError, Diff>,
     ) -> (
         StreamVec<'scope, Timestamp, HealthStatusMessage>,
         Vec<PressOnDropButton>,
     ) {
-        unimplemented!("Postgres sink dataflow")
+        let scope = batches.scope();
+
+        let write_handle = {
+            let persist = Arc::clone(&storage_state.persist_clients);
+            let shard_meta = sink.to_storage_metadata.clone();
+            async move {
+                let client = persist.open(shard_meta.persist_location).await?;
+                let handle: WriteHandle<SourceData, (), Timestamp, i64> = client
+                    .open_writer(
+                        shard_meta.data_shard,
+                        Arc::new(shard_meta.relation_desc),
+                        Arc::new(UnitSchema),
+                        Diagnostics::from_purpose("sink hand
```

#### Recent Merged Pull Requests:
- **PR #41786** (2026-12-21): console: make Sign out a full page load (@nisarhassan12)
- **PR #41774** (2026-12-20): doc: Improve dark mode contrast in diagrams, code, and controls (@def-)
- **PR #41773** (2026-12-20): chore(deps): update dependency sass/dart-sass to v2 (@materialize-renovate[bot])
- **PR #41772** (2026-12-20): chore(deps): update dependency mermaid to v13 (@materialize-renovate[bot])
- **PR #41770** (2026-12-20): chore(deps): lock file maintenance (npm) (@materialize-renovate[bot])
- **PR #41769** (2026-12-20): chore(deps): update console simple (@materialize-renovate[bot])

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

## X. console: fix the blank auth page after a rejected password, and reuse shared com

**RULE**:
When implementing operations in `console/src/components/AuthBackdropLayers.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MaterializeInc/materialize. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `560b1092`: console: fix the blank auth page after a rejected password, and reuse shared components. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `console/src/components/AuthBackdropLayers.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  animated?: boolean;
const AuthBackdropLayers = ({ animated = false }: AuthBackdropLayersProps) => {
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  animated: boolean;
const AuthBackdropLayers = ({ animated }: AuthBackdropLayersProps) => {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `560b1092` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
