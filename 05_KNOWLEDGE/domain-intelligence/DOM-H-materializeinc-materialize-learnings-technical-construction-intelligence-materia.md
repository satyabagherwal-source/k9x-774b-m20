# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: materializeinc-materialize-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "materializeinc-materialize-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T06:56:33.656Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-materializeinc-materialize-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [materializeinc-materialize-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T06:56:33.656Z`  
> **Learning ID**: `LEARN-EVO-materializeinc-materialize-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), C (Market & Business Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from materializeinc-materialize-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/materializeinc-materialize-learnings.md`  
> **Source**: github ([https://github.com/MaterializeInc/materialize](https://github.com/MaterializeInc/materialize))  
> **Source Version**: `65d0a67a`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T06:56:24.784Z  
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
> **Harvest Timestamp**: 2026-12-01T06:56:24.776Z  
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
- **Issue #41275** (2026-12-01): **Treat MZ_EAT_MY_DATA=0 as off in environmentd and clusterd images**
  *Symptoms*: The environmentd and clusterd entrypoints enabled libeatmydata whenever `MZ_EAT_MY_DATA` was non-empty. So `MZ_EAT_MY_DATA=0`, `no` or `false`, the values someone would write to make sure it is off, actually disabled fsync. The `materialized` entrypoint already treats those values as off through `is_truthy`. This change gives both distroless entrypoints the same falsy set (`0`, `no`, `false`, empty, unset).  This matters beyond CI because the production base image (`misc/images/distroless-prod-base`) ships `libeatmydata.so`, and these entrypoints decide whether it is preloaded. Nothing in orchestratord sets the variable today, so no deployment is affected.  Verified on the `clusterd` and `environmentd` images of a recent main commit by mounting the patched entrypoint and running with `LD_DEBUG=libs`. The loader initializes `libeatmydata.so` as follows:  | `MZ_EAT_MY_DATA` | unset | `""` | `0` | `no` | `false` | `1` | `true` | `yes` | |---|---|---|---|---|---|---|---|---| | before | off | off | **on** | **on** | **on** | on | on | on | | after | off | off | off | off | off | on | on | on |  mzcompose sets `MZ_EAT_MY_DATA=1`, so CI behaviour is unchanged.  🤖 Generated with [Claude Code](https://claude.com/claude-code)  https://claude.ai/code/session_01Ca97tpUyv4ixdwkHJBrzTw 

- **Issue #41260** (2026-11-30): **ci: Nightly fixes (2026-11-30)**
  *Symptoms*: See individual commits. dbt-materialize was caused by me bumping the version without running the dbt nightly, addressing in https://github.com/MaterializeInc/materialize/pull/41259  Test run: https://buildkite.com/materialize/nightly/builds/18894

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

### Incident Patch 1: `32c833c9` (2026-11-30)
**Commit Message**: persist: halt, not panic, when a raw read finds its lease lost (#40865)

Problem:

fetch_leased_part which backs Listen/Subscribe and snapshot_and_stream,
panicked on any missing blob. But if a reader misses heartbeats and gets
expired out of state, GC is free to delete its blobs, and the next fetch
panics.

Separately, StorageCollections::snapshot_and_stream dropped its
ReadHandle as soon as it returned the stream. That expires the reader,
so GC could delete parts the stream hadn't fetched yet

Solution:

MissingBlobDiagnosis::exit to decide how the process ends, and both
fetch_leased_part and shard_source use it.

A lost lease halts with READER_LEASE_EXPIRED_EXIT_CODE (168) and bumps
expired_live_read, while a tombstoned shard halts. A live lease or a
state we can't diagnose still panics, since that points at a GC or lease
bug.

StorageCollections::snapshot_and_stream now moves the read handle into
the stream, the same way SnapshotCursor does, so the reader lives as
long as the stream.

Testing:
two txn-wal tests run a TxnsCache in a child process.

- First expires the cache's reader with a test only hook to expire the
lease. We expect a specific error code 168.
- Second keeps th

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -9389,6 +9389,7 @@ dependencies = [
  "prost-build",
  "rand 0.10.4",
  "serde",
+ "tempfile",
  "timely",
  "tokio",
  "tracing",
```

**File**: `src/persist-client/src/fetch.rs` (modified, +44/-6)
```diff
@@ -24,6 +24,9 @@ use itertools::EitherOrBoth;
 use mz_dyncfg::{Config, ConfigSet, ConfigValHandle, ParameterScope};
 use mz_ore::bytes::SegmentedBytes;
 use mz_ore::cast::CastFrom;
+use mz_ore::halt;
+use mz_ore::metrics::IntCounter;
+use mz_ore::process::halt_with_code;
 use mz_ore::{soft_assert_or_log, soft_panic_no_log, soft_panic_or_log};
 use mz_persist::indexed::columnar::arrow::{realloc_any, realloc_array};
 use mz_persist::indexed::columnar::parquet::BlobTraceBatchPartReader;
@@ -55,7 +58,7 @@ use crate::internal::paths::BlobKey;
 use crate::internal::state::{
     BatchPart, HollowBatchPart, ProtoHollowBatchPart, ProtoInlineBatchPart,
 };
-use crate::read::LeasedReaderId;
+use crate::read::{LeasedReaderId, READER_LEASE_EXPIRED_EXIT_CODE};
 use crate::schema::{PartMigration, SchemaCache};
 
 pub(crate) const FETCH_SEMAPHORE_COST_ADJUSTMENT: Config<f64> = Config::new(
@@ -354,6 +357,36 @@ pub enum MissingBlobDiagnosis {
     },
 }
 
+/// How a fetch that found its part's blob missing should fail.
+#[derive(Debug)]
+pub(crate) enum MissingBlobExit {
+    /// Halt with [READER_LEASE_EXPIRED_EXIT_CODE].
+    LeaseExpired,
+    /// Halt: the shard was tombstoned.
+    Halt,
+    /// Panic: a GC or lease bug, so it reaches Sentry.
+    Panic,
+}
+
+impl MissingBlobDiagnosis {
+    /// Classifies this diagnosis. Counts a lost lease in `expired_live_read`.
+    pub(crate) fn exit(&self, expired_live_read: &IntCounter) -> MissingBlobExit {
+        match self {
+            MissingBlobDiagnosis::LeaseExpired { .. } => {
+                expired_live_read.inc();
+                MissingBlobExit::LeaseExpired
+            }
+            MissingBlobDiagnosis::ShardTombstoned { .. } => MissingBlobExit::Halt,
+            // `Unknown` means the state refresh timed out, for example because this
+            // process is partitioned from consensus. That can also cost the lease,
+            // but we can't confirm it here, so it is classed as a bug.
+            MissingBlobDiagnosis::LeasePresent { .. } | MissingBlobDiagnosis::Unknown { .. } => {
+                MissingBlobExit::Panic
+            }
+        }
+    }
+}
+
 impl fmt::Display for MissingBlobDiagnosis {
     fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
         match self {
@@ -537,12 +570,17 @@ where
             // from being deleted by garbage collection, and all blob implementations are
             // linearizable so there should be no possibility of stale reads.
             //
-            // If we do have a bug and a reader does encounter a missing blob, the state
-            // cannot be recovered, and our best option is to panic and retry the whole
-            // process.
-            let diagnostics =
+            // So a missing blob means a lost lease or a bug. Callers have no error channel, so exit.
+            let diagnosis =
                 missing_blob_diagnostics(schema_cache.applier(), reader_id.clone()).await;
-            panic!("could not fetch batch part {}: {}", blob_key, diagnostics)
+            let message = format_args!("could not fetch batch part {blob_key}: {diagnosis}");
+            match diagnosis.exit(&metrics.lease.expired_live_read) {
+                MissingBlobExit::LeaseExpired => {
+                    halt_with_code(READER_LEASE_EXPIRED_EXIT_CODE, message)
+                }
+                MissingBlobExit::Halt => halt!("{message}"),
+                MissingBlobExit::Panic => panic!("{message}"),
+            }
         }
     };
     let part_cfg = BatchFetcherConfig::new(cfg);
```

**File**: `src/persist-client/src/internal/metrics.rs` (modified, +2/-2)
```diff
@@ -1096,8 +1096,8 @@ impl GcMetrics {
 #[derive(Debug)]
 pub struct LeaseMetrics {
     pub(crate) timeout_read: IntCounter,
-    /// Counted where `shard_source` reports a lost lease. Only observable where
-    /// the error handler survives it (storage); compute halts right after.
+    /// Counted by `MissingBlobDiagnosis::exit` on a lost lease. Every reader but
+    /// storage's `shard_source` halts right after, so only storage exports it.
     pub(crate) expired_live_read: IntCounter,
     pub(crate) dropped_part: IntCounter,
 }
```

**File**: `src/persist-client/src/operators/shard_source.rs` (modified, +8/-7)
```diff
@@ -53,7 +53,9 @@ use crate::cfg::{
     RetryParameters, SOURCE_FETCH_CONCURRENCY, SOURCE_HYDRATION_FRONTIER_COALESCE_BYTES,
     USE_CRITICAL_SINCE_SOURCE,
 };
-use crate::fetch::{ExchangeableBatchPart, FetchedBlob, Lease, MissingBlobDiagnosis};
+use crate::fetch::{
+    ExchangeableBatchPart, FetchedBlob, Lease, MissingBlobDiagnosis, MissingBlobExit,
+};
 use crate::internal::state::BatchPart;
 use crate::read::READER_LEASE_EXPIRED_EXIT_CODE;
 use crate::stats::{STATS_AUDIT_PERCENT, STATS_FILTER_ENABLED};
@@ -161,12 +163,11 @@ fn missing_blob_error(
         "batch fetcher could not fetch batch part {}: {}",
         blob_key, diagnosis
     );
-    match diagnosis {
-        MissingBlobDiagnosis::LeaseExpired { .. } => {
-            expired_live_read.inc();
-            anyhow::Error::new(ReaderLeaseExpired(message))
-        }
-        _ => anyhow!(message),
+    // The `ErrorHandler` decides what the error does to the process, so only
+    // a lost lease is tagged here. `Halt` and `Panic` are reported untagged.
+    match diagnosis.exit(expired_live_read) {
+        MissingBlobExit::LeaseExpired => anyhow::Error::new(ReaderLeaseExpired(message)),
+        MissingBlobExit::Halt | MissingBlobExit::Panic => anyhow!(message),
     }
 }
 
```

**File**: `src/persist-client/src/read.rs` (modified, +8/-0)
```diff
@@ -199,6 +199,14 @@ where
     pub async fn fetch_batch_part(&mut self, part: LeasedBatchPart<T>) -> FetchedPart<K, V, T, D> {
         self.listen.fetch_batch_part(part).await
     }
+
+    /// Expires this subscribe's reader out of state but keeps the handle, as a
+    /// missed heartbeat would. Tests only: GC no longer protects its parts.
+    #[doc(hidden)]
+    pub async fn expire_lease_for_tests(&self) {
+        let handle = &self.listen.handle;
+        let _ = handle.machine.expire_leased_reader(&handle.reader_id).await;
+    }
 }
 
 impl<K, V, T, D> Subscribe<K, V, T, D>
```

**File**: `src/storage-client/src/storage_collections.rs` (modified, +92/-3)
```diff
@@ -1100,8 +1100,6 @@ impl StorageCollectionsImpl {
         as_of: Timestamp,
         txns_read: &TxnsRead<Timestamp>,
     ) -> BoxFuture<'static, Result<SourceDataStream, StorageError>> {
-        use futures::stream::StreamExt;
-
         let metadata = match self.collection_metadata(id) {
             Ok(metadata) => metadata.clone(),
             Err(e) => return async { Err(e.into()) }.boxed(),
@@ -1111,6 +1109,18 @@ impl StorageCollectionsImpl {
             txns_read.clone()
         });
         let persist = Arc::clone(&self.persist);
+        Self::snapshot_and_stream_inner(persist, metadata, id, as_of, txns_read)
+    }
+
+    /// [Self::snapshot_and_stream] without `self`, so tests can call it.
+    fn snapshot_and_stream_inner(
+        persist: Arc<PersistClientCache>,
+        metadata: CollectionMetadata,
+        id: GlobalId,
+        as_of: Timestamp,
+        txns_read: Option<TxnsRead<Timestamp>>,
+    ) -> BoxFuture<'static, Result<SourceDataStream, StorageError>> {
+        use futures::stream::StreamExt;
 
         async move {
             let mut read_handle = Self::read_handle_for_snapshot(persist, &metadata, id).await?;
@@ -1135,7 +1145,19 @@ impl StorageCollectionsImpl {
             };
 
             // Map our stream, unwrapping Persist internal errors.
-            let stream = stream.map(|((data, _v), t, d)| (data, t, d)).boxed();
+            //
+            // The stream fetches parts lazily, after this function returns, so it
+            // must own `read_handle`. Dropping the handle expires the reader, which
+            // releases its seqno hold, and GC can then delete parts the stream has
+            // yet to fetch. That fetch finds the reader gone and halts as a lost
+            // lease. The closure only references `read_handle` to move it into the
+            // stream: don't remove it as unused.
+            let stream = stream
+                .map(move |((data, _v), t, d)| {
+                    let _read_handle = &read_handle;
+                    (data, t, d)
+                })
+                .boxed();
             Ok(stream)
         }
         .boxed()
@@ -3535,6 +3557,73 @@ mod tests {
         drop(background_task);
     }
 
+    // The snapshot's reader must outlive the call, or GC can delete parts the
+    // stream has yet to read.
+    #[mz_ore::test(tokio::test)]
+    #[cfg_attr(miri, ignore)] // unsupported operation: integer-to-pointer casts and `ptr::from_exposed_addr`
+    async fn test_snapshot_and_stream_keeps_reader() {
+        let persist_clients = Arc::new(PersistClientCache::new_no_metrics());
+        let location = PersistLocation::new_in_mem();
+        let persist = persist_clients.open(location.clone()).await.unwrap();
+        let metadata = CollectionMetadata {
+            persist_location: location,
+            data_shard: ShardId::new(),
+            relation_desc: RelationDesc::empty(),
+            txns_shard: None,
+        };
+
+        let mut write_handle = persist
+            .open_writer::<SourceData, (), mz_repr::Timestamp, StorageDiff>(
+                metadata.data_shard,
+                Arc::new(metadata.relation_desc.clone()),
+                Arc::new(UnitSchema),
+                Diagnostics::for_tests(),
+            )
+            .await
+            .unwrap();
+        let data = ((SourceData(Ok(Row::default())), ()), Timestamp::MIN, 1i64);
+        let () = write_handle
+            .compare_and_append(
+                &[data],
+                Antichain::from_elem(0.into()),
+                Antichain::from_elem(1.into()),
+            )
+            .await
+            .unwrap()
+            .unwrap();
+
+        let readers = || async {
+            let state = persist
+                .inspect_shard::<mz_repr::Timestamp>(&metadata.data_shard)
+                .await
+                .unwrap();
+            let state = serde_json::to_value(state).unwrap();
+            state["leased_readers"].as_object().unwrap().len()
+        };
+
+        let stream = StorageCollectionsImpl::snapshot_and_stream_inner(
+            Arc::clone(&persist_clients),
+            metadata.clone(),
+            GlobalId::User(1),
+            0.into(),
+            None,
+        )
+        .await
+        .unwrap();
+        // A dropped handle's reader would be gone by now.
+        tokio::time::sleep(Duration::from_secs(1)).await;
+        assert_eq!(readers().await, 1);
+
+        assert_eq!(stream.collect::<Vec<_>>().await.len(), 1);
+        tokio::time::timeout(Duration::from_secs(30), async {
+            while readers().await > 0 {
+                tokio::time::sleep(Duration::from_millis(100)).await;
+            }
+        })
+        .await
+        .expect("reader expires with the stream");
+    }
+
     async fn snapshot_stats(
         cmds_tx: &mpsc::UnboundedSender<BackgroundCmd>,
         id: GlobalId,
```

**File**: `src/txn-wal/Cargo.toml` (modified, +1/-0)
```diff
@@ -30,6 +30,7 @@ uuid = { workspace = true, features = ["v4"] }
 [dev-dependencies]
 crossbeam-channel.workspace = true
 rand.workspace = true
+tempfile.workspace = true
 
 [build-dependencies]
 mz-build-tools = { path = "../build-tools", default-features = false, features = ["protobuf-src"] }
```

**File**: `src/txn-wal/src/txn_cache.rs` (modified, +101/-1)
```diff
@@ -1124,8 +1124,11 @@ pub(crate) enum Unapplied<'a> {
 #[cfg(test)]
 mod tests {
     use DataListenNext::*;
+    use mz_dyncfg::{ConfigUpdates, ConfigVal};
     use mz_ore::assert_err;
-    use mz_persist_client::PersistClient;
+    use mz_persist_client::cache::PersistClientCache;
+    use mz_persist_client::read::READER_LEASE_EXPIRED_EXIT_CODE;
+    use mz_persist_client::{PersistClient, PersistLocation};
     use mz_persist_types::codec_impls::{ShardIdSchema, VecU8Schema};
 
     use crate::operator::DataSubscribe;
@@ -1504,4 +1507,101 @@ mod tests {
             }
         );
     }
+
+    /// The child's blob directory. Set only in the re-executed child.
+    const LEASE_CHILD_BLOB_DIR: &str = "MZ_TXN_WAL_TEST_LEASE_CHILD_BLOB_DIR";
+
+    /// Re-runs `test_name` in a child, which runs `lose_txns_part`, and returns
+    /// the child's exit code and output. Only a parent can observe a `halt!`.
+    fn run_lease_child(test_name: &str, expire_lease: bool) -> (Option<i32>, String) {
+        if let Some(dir) = std::env::var_os(LEASE_CHILD_BLOB_DIR) {
+            let rt = tokio::runtime::Runtime::new().expect("runtime");
+            rt.block_on(lose_txns_part(dir.as_ref(), expire_lease));
+        }
+        let blob_dir = tempfile::tempdir().expect("tempdir");
+        let test_path = format!("txn_cache::tests::{test_name}");
+        let output = std::process::Command::new(std::env::current_exe().expect("current exe"))
+            .args(["--exact", &test_path, "--nocapture"])
+            .env(LEASE_CHILD_BLOB_DIR, blob_dir.path())
+            .output()
+            .expect("spawn child");
+        let log = format!(
+            "{}{}",
+            String::from_utf8_lossy(&output.stdout),
+            String::from_utf8_lossy(&output.stderr)
+        );
+        (output.status.code(), log)
+    }
+
+    /// PER-68: a `TxnsCache` fetches a txns part whose blob is gone, after
+    /// losing its lease if `expire_lease`. Never returns normally.
+    async fn lose_txns_part(blob_dir: &std::path::Path, expire_lease: bool) {
+        let mut clients = PersistClientCache::new_no_metrics();
+        // Compaction could rewrite the parts we delete into new blobs.
+        clients.cfg.compaction_enabled = false;
+        let mut updates = ConfigUpdates::default();
+        // Inline parts have no blob to delete.
+        updates.add_dynamic(
+            "persist_inline_writes_single_max_bytes",
+            ConfigVal::Usize(0),
+        );
+        // A cached blob would still be served after its file is deleted.
+        updates.add_dynamic("persist_blob_cache_mem_limit_bytes", ConfigVal::Usize(0));
+        updates.apply(clients.cfg());
+        let location = PersistLocation {
+            blob_uri: format!("file://{}", blob_dir.display())
+                .parse()
+                .expect("valid uri"),
+            consensus_uri: "mem://".parse().expect("valid uri"),
+        };
+        let client = clients.open(location).await.expect("valid location");
+
+        let mut txns = TxnsHandle::expect_open(client.clone()).await;
+        let log = txns.new_log();
+        let d0 = txns.expect_register(1).await;
+        txns.expect_commit_at(2, d0, &["a"], &log).await;
+        let mut cache = TxnsCache::expect_open(2, &txns).await;
+        // Parts past the cache's frontier, for its subscribe to fetch.
+        for ts in 3..6 {
+            txns.expect_commit_at(ts, d0, &["b"], &log).await;
+        }
+
+        if expire_lease {
+            cache.txns_subscribe.expire_lease_for_tests().await;
+        }
+        for entry in std::fs::read_dir(blob_dir).expect("read blob dir") {
+            let path = entry.expect("dir entry").path();
+            let name = path.file_name().expect("file name").to_string_lossy();
+            // Batch part keys end in a `p<uuid>` part id, rollups in `r<uuid>`.
+            let last = name
+                .rsplit(|c: char| !c.is_ascii_alphanumeric() && c != '-')
+                .next()
+                .expect("non-empty");
+            if last.starts_with('p') {
+                std::fs::remove_file(&path).expect("delete part");
+            }
+        }
+
+        let _ = cache.update_gt(&5).await;
+        panic!("fetched every txns part despite deleting their blobs");
+    }
+
+    #[mz_ore::test]
+    #[cfg_attr(miri, ignore)] // spawns a process
+    fn txns_cache_lost_lease_halts() {
+        let (code, log) = run_lease_child("txns_cache_lost_lease_halts", true);
+        assert_eq!(code, Some(READER_LEASE_EXPIRED_EXIT_CODE), "{log}");
+        assert!(log.contains("could not fetch batch part"), "{log}");
+        assert!(log.contains("expired out of state"), "{log}");
+    }
+
+    #[mz_ore::test]
+    #[cfg_attr(miri, ignore)] // spawns a process
+    fn txns_cache_missing_blob_with_live_lease_panics() {
+        let (code, log) = run_lease_child("txns_cache_missing_blob_with_live_lease_panics", false);
+        // libtest exits 101 when a test panics.
+    
```

---

### Incident Patch 2: `3be8c8f6` (2026-11-30)
**Commit Message**: ci: Nightly fixes (2026-11-30) (#41260)

See individual commits. dbt-materialize was caused by me bumping the
version without running the dbt nightly, addressing in
https://github.com/MaterializeInc/materialize/pull/41259

Test run: https://buildkite.com/materialize/nightly/builds/18894

---------

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `misc/dbt-materialize/CHANGELOG.md` (modified, +4/-0)
```diff
@@ -2,6 +2,10 @@
 
 ## Unreleased
 
+* Fix `deploy_init` for a cluster whose query policy name contains a double
+  quote when dbt-adapters 1.24.6 or later is installed. The quote was escaped
+  twice, so creating the deployment cluster failed with `unknown query policy`.
+
 ## 1.9.14 - 2026-11-17
 
 * Fix installing with pip 26.3 or later, which failed with `Distributions
```

**File**: `misc/dbt-materialize/dbt/adapters/materialize/impl.py` (modified, +5/-0)
```diff
@@ -135,6 +135,11 @@ class MaterializeAdapter(PostgresAdapter, SQLAdapter):
     def is_cancelable(cls) -> bool:
         return True
 
+    @classmethod
+    def quote(cls, identifier: str) -> str:
+        # Workaround for dbt-adapters < 1.24.6, which doesn't double embedded quotes.
+        return '"{}"'.format(str(identifier).replace('"', '""'))
+
     def _link_cached_relations(self, manifest):
         # NOTE(benesch): this *should* reimplement the parent class's method
         # for Materialize, but presently none of our tests care if we just
```

**File**: `misc/dbt-materialize/dbt/include/materialize/macros/ci/create_cluster.sql` (modified, +1/-1)
```diff
@@ -73,7 +73,7 @@ This macro creates a cluster with the specified properties.
             CREATE CLUSTER {{ adapter.quote(deploy_cluster) }} (
                 SIZE = {{ dbt.string_literal(size) }}
                 {% if query_policy is not none %}
-                    , QUERY POLICY = {{ adapter.quote(query_policy | replace('"', '""')) }}
+                    , QUERY POLICY = {{ adapter.quote(query_policy) }}
                 {% endif %}
                 {% if replication_factor is not none and ( schedule_type == 'manual' or schedule_type is none ) %}
                     , REPLICATION FACTOR = {{ replication_factor }}
```

**File**: `misc/dbt-materialize/dbt/include/materialize/macros/ci/create_unmanaged_cluster.sql` (modified, +1/-1)
```diff
@@ -97,7 +97,7 @@ cloned and produce a compiler error.
                     {{ replica_clauses | join(",\n                    ") }}
                 )
                 {% if query_policy is not none %}
-                    , QUERY POLICY = {{ adapter.quote(query_policy | replace('"', '""')) }}
+                    , QUERY POLICY = {{ adapter.quote(query_policy) }}
                 {% endif %}
             {% endset %}
             {{ run_query(create_cluster_ddl) }}
```

**File**: `src/environmentd/tests/server.rs` (modified, +1/-1)
```diff
@@ -4219,7 +4219,7 @@ fn webhook_concurrency_limit() {
         .execute(
             "CREATE SOURCE webhook_text IN CLUSTER webhook_cluster FROM WEBHOOK \
              BODY FORMAT TEXT \
-             CHECK ( WITH(BODY) body IS NOT NULL AND mz_unsafe.mz_sleep(5) IS NULL )",
+             CHECK ( WITH(BODY) mz_unsafe.mz_sleep(length(body) * 5) IS NULL )",
             &[],
         )
         .expect("failed to create source");
```

#### Recent Merged Pull Requests:
- **PR #41275** (2026-12-01): Treat MZ_EAT_MY_DATA=0 as off in environmentd and clusterd images (@def-)
- **PR #41260** (2026-11-30): ci: Nightly fixes (2026-11-30) (@def-)
- **PR #41258** (closed): test/antithesis: Lengthen the fault windows (@def-)
- **PR #41257** (2026-11-30): chore(deps): update nginx/nginx-unprivileged:alpine docker digest to 2f67b75 (@renovate[bot])
- **PR #41252** (2026-11-30): chore(deps): update dependency @codemirror/view to v6.44.2 (@renovate[bot])
- **PR #41251** (2026-11-30): chore(deps): update dependency tar to v7.5.24 (@renovate[bot])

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

## X. persist: halt, not panic, when a raw read finds its lease lost

**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MaterializeInc/materialize. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `32c833c9`: persist: halt, not panic, when a raw read finds its lease lost. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "tempfile",
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `32c833c9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
