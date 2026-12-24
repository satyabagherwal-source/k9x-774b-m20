# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: materializeinc-materialize-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "materializeinc-materialize-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T06:18:24.708Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-materializeinc-materialize-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [materializeinc-materialize-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T06:18:24.708Z`  
> **Learning ID**: `LEARN-EVO-materializeinc-materialize-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), C (Market & Business Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from materializeinc-materialize-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/materializeinc-materialize-learnings.md`  
> **Source**: github ([https://github.com/MaterializeInc/materialize](https://github.com/MaterializeInc/materialize))  
> **Source Version**: `aab9bc53`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T06:18:13.695Z  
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
> **Harvest Timestamp**: 2026-12-24T06:18:13.688Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `MaterializeInc/materialize`
- **Description**: The live data layer for apps and AI agents. Create up-to-the-second views into your business, just using SQL
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 6426 stars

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
- **Issue #41805** (2026-12-24): **release: mark v26.56 as released**
  *Symptoms*: Opened and merged by the Complete release workflow in MaterializeInc/release, which marks shipped releases as released in the user-facing docs.

- **Issue #41797** (2026-12-22): **doc: Make disaster recovery docs cover every deployment**
  *Symptoms*: The disaster recovery docs sat under Materialize Cloud, although most of the content applies to every deployment. This moves them to Production readiness, with sections for what differs between Cloud and self-managed. The old URLs redirect.  - Adds self-managed guidance on platform recovery, recovery characteristics, and replica spread across availability zones. The zone spread behavior comes from reading the operator and orchestrator code, not from testing a running cluster. - Fixes the zone spread limit in `ALTER CLUSTER` and `CREATE CLUSTER`. Replicas are spread for sizes up to and including `3200cc`.  Pages to review:  - https://preview.materialize.com/materialize/41797/production-readiness/disaster-recovery/ - https://preview.materialize.com/materialize/41797/production-readiness/disaster-recovery/recovery-characteristics/ - https://preview.materialize.com/materialize/41797/sql/alter-cluster/#availability-guarantees  🤖 Generated with [Claude Code](https://claude.com/claude-code) 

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

### Incident Patch 1: `f625b954` (2026-12-23)
**Commit Message**: persist: fix persistcli force-compaction panics (PER-13) (#41684)

# Problem

`persistcli admin force-compaction` panicked with a TODO on every shard.
The CLI can't
name a shard's key and value types, so it compacted with `TodoSchema`, a
placeholder
whose methods all panic.

There is a second bug: `force_compaction` built a new `IsolatedRuntime`
per
compaction request, and the second one panicked registering the same
gauges
(`AlreadyReg`)
Note: Neither panic is reachable from environmentd or clusterd. Their
forced compaction goes
through `dangerous_force_compaction_and_break_pushdown`, which uses real
schemas.

# Solution

A shard records the arrow type of every schema it registers. So the CLI
can:
- compact with `ArrowTypeSchema`, a schema that only knows an arrow
type, built from
    the shard's latest registered schema
- tag output runs with that schema's id, since regular compaction can't
pick a schema
    for runs without one
- turn stats off and log a warning, because stats need decoded values
(trades off filter push down accuracy...);
- return an error if the shard has no registered schema or if it can't
be converted without the real types.

Additionally, the runtime is now 

**File**: `src/persist-client/src/cli/admin.rs` (modified, +456/-17)
```diff
@@ -11,6 +11,7 @@
 
 use std::any::Any;
 use std::fmt::Debug;
+use std::pin::pin;
 use std::str::FromStr;
 use std::sync::Arc;
 use std::time::{Duration, Instant};
@@ -23,8 +24,8 @@ use mz_dyncfg::{Config, ConfigSet, ParameterScope};
 use mz_ore::metrics::MetricsRegistry;
 use mz_ore::now::SYSTEM_TIME;
 use mz_ore::url::SensitiveUrl;
+use mz_persist::indexed::encoding::{BatchColumnarFormat, BlobTraceUpdates};
 use mz_persist::location::{Blob, Consensus, ExternalError};
-use mz_persist_types::codec_impls::TodoSchema;
 use mz_persist_types::{Codec, Codec64};
 use prometheus::proto::{MetricFamily, MetricType};
 use semver::Version;
@@ -35,13 +36,16 @@ use crate::async_runtime::IsolatedRuntime;
 use crate::cache::StateCache;
 use crate::cfg::{COMPACTION_MEMORY_BOUND_BYTES, all_dyncfgs};
 use crate::cli::args::{StateArgs, StoreArgs, make_blob, make_consensus};
+use crate::cli::inspect::ArrowTypeSchema;
 use crate::critical::Opaque;
 use crate::internal::compact::{CompactConfig, CompactReq, Compactor};
 use crate::internal::encoding::Schemas;
 use crate::internal::gc::{GarbageCollector, GcReq};
 use crate::internal::machine::Machine;
+use crate::internal::state::{BatchPart, EncodedSchemas};
 use crate::internal::trace::FueledMergeRes;
 use crate::rpc::{NoopPubSubSender, PubSubSender};
+use crate::stats::STATS_COLLECTION_ENABLED;
 use crate::write::{WriteHandle, WriterId};
 use crate::{
     BUILD_INFO, Diagnostics, Metrics, PersistClient, PersistConfig, ShardId, StateVersions,
@@ -142,14 +146,19 @@ pub async fn run(command: AdminArgs) -> Result<(), anyhow::Error> {
                 .as_ref()
                 .map(|v| Version::parse(v))
                 .transpose()?;
-            let () = force_compaction::<crate::cli::inspect::K, crate::cli::inspect::V, u64, i64>(
+            // Stats are computed from decoded values, which persistcli cannot produce.
+            cfg.set_config(&STATS_COLLECTION_ENABLED, false);
+            warn!(
+                "compacted parts will have no stats, so filter pushdown over them is degraded until regular compaction rewrites them"
+            );
+            let () = force_compaction_with(
                 cfg,
                 &metrics_registry,
                 shard_id,
                 &args.state.consensus_uri,
                 &args.state.blob_uri,
-                Arc::new(TodoSchema::default()),
-                Arc::new(TodoSchema::default()),
+                registered_schemas,
+                true,
                 command.commit,
                 expected_version,
             )
@@ -253,8 +262,8 @@ pub async fn run(command: AdminArgs) -> Result<(), anyhow::Error> {
                 > = persist_client
                     .open_writer(
                         shard_id,
-                        Arc::new(TodoSchema::<crate::cli::inspect::K>::default()),
-                        Arc::new(TodoSchema::<crate::cli::inspect::V>::default()),
+                        Arc::new(ArrowTypeSchema::<crate::cli::inspect::K>::default()),
+                        Arc::new(ArrowTypeSchema::<crate::cli::inspect::V>::default()),
                         diagnostics,
                     )
                     .await?;
@@ -401,6 +410,108 @@ pub async fn force_compaction<K, V, T, D>(
     commit: bool,
     expected_version: Option<Version>,
 ) -> Result<(), anyhow::Error>
+where
+    K: Debug + Codec,
+    V: Debug + Codec,
+    T: Timestamp + Lattice + Codec64 + Sync,
+    D: Monoid + Ord + Codec64 + Send + Sync,
+{
+    let schemas = Schemas {
+        id: None,
+        key: key_schema,
+        val: val_schema,
+    };
+    force_compaction_with::<K, V, T, D>(
+        cfg,
+        metrics_registry,
+        shard_id,
+        consensus_uri,
+        blob_uri,
+        |_, _| Ok(schemas.clone()),
+        false,
+        commit,
+        expected_version,
+    )
+    .await
+}
+
+/// Picks the schema to compact `req` with: the newest one its input runs were
+/// written with, or the shard's latest if no run records a schema id.
+fn registered_schemas(
+    machine: &Machine<crate::cli::inspect::K, crate::cli::inspect::V, u64, i64>,
+    req: &CompactReq<u64>,
+) -> Result<Schemas<crate::cli::inspect::K, crate::cli::inspect::V>, anyhow::Error> {
+    // An older schema than an input's would drop that input's newer columns.
+    let input_id = req
+        .inputs
+        .iter()
+        .flat_map(|x| &x.batch.run_meta)
+        .filter_map(|x| x.schema)
+        .max();
+    machine.applier.schemas(|_seqno, schemas| {
+        let (id, schema) = match input_id {
+            Some(id) => schemas
+                .get_key_value(&id)
+                .ok_or_else(|| anyhow!("inputs use schema {id:?}, which is not registered"))?,
+            None => schemas
+                .last_key_value()
+                .ok_or_else(|| anyhow!("shard has no registered schema to compact with"))?,
+        };
+        let key = EncodedSchemas::decode_data_type(&schema.key_data_type);
+        let 
```

**File**: `src/persist-client/src/cli/inspect.rs` (modified, +82/-8)
```diff
@@ -11,11 +11,15 @@
 
 use std::collections::btree_map::Entry;
 use std::collections::{BTreeMap, BTreeSet};
+use std::fmt::Debug;
+use std::marker::PhantomData;
 use std::pin::pin;
 use std::str::FromStr;
 use std::sync::{Arc, Mutex};
 
-use anyhow::anyhow;
+use anyhow::{anyhow, bail};
+use arrow::array::{ArrayRef, new_empty_array};
+use arrow::datatypes::DataType;
 use bytes::{BufMut, Bytes};
 use differential_dataflow::lattice::Lattice;
 use differential_dataflow::trace::Description;
@@ -26,7 +30,9 @@ use mz_ore::now::SYSTEM_TIME;
 use mz_ore::url::SensitiveUrl;
 use mz_persist::indexed::encoding::BlobTraceBatchPart;
 use mz_persist::location::VersionedData;
-use mz_persist_types::codec_impls::TodoSchema;
+use mz_persist_types::codec_impls::TodoColumnarDecoder;
+use mz_persist_types::columnar::{ColumnEncoder, Schema};
+use mz_persist_types::stats::NoneStats;
 use mz_persist_types::{Codec, Codec64};
 use mz_proto::RustType;
 use prost::Message;
@@ -997,7 +1003,7 @@ pub(crate) static KVTD_CODECS: Mutex<(String, String, String, String, Option<Cod
 
 impl Codec for K {
     type Storage = ();
-    type Schema = TodoSchema<K>;
+    type Schema = ArrowTypeSchema<K>;
 
     fn codec_name() -> String {
         KVTD_CODECS.lock().expect("lockable").0.clone()
@@ -1009,7 +1015,7 @@ impl Codec for K {
     {
     }
 
-    fn decode(_buf: &[u8], _schema: &TodoSchema<K>) -> Result<Self, String> {
+    fn decode(_buf: &[u8], _schema: &ArrowTypeSchema<K>) -> Result<Self, String> {
         Ok(Self)
     }
 
@@ -1019,13 +1025,13 @@ impl Codec for K {
 
     fn decode_schema(buf: &Bytes) -> Self::Schema {
         assert_eq!(*buf, Bytes::new());
-        TodoSchema::default()
+        ArrowTypeSchema::default()
     }
 }
 
 impl Codec for V {
     type Storage = ();
-    type Schema = TodoSchema<V>;
+    type Schema = ArrowTypeSchema<V>;
 
     fn codec_name() -> String {
         KVTD_CODECS.lock().expect("lockable").1.clone()
@@ -1037,7 +1043,7 @@ impl Codec for V {
     {
     }
 
-    fn decode(_buf: &[u8], _schema: &TodoSchema<V>) -> Result<Self, String> {
+    fn decode(_buf: &[u8], _schema: &ArrowTypeSchema<V>) -> Result<Self, String> {
         Ok(Self)
     }
 
@@ -1047,7 +1053,68 @@ impl Codec for V {
 
     fn decode_schema(buf: &Bytes) -> Self::Schema {
         assert_eq!(*buf, Bytes::new());
-        TodoSchema::default()
+        ArrowTypeSchema::default()
+    }
+}
+
+/// A schema that knows only its column's arrow type. Compacting structured
+/// parts sorts and migrates arrow columns directly and never converts them
+/// to or from `T` values, so decoding errors and encoding values panics.
+#[derive(Debug, PartialEq)]
+pub(crate) struct ArrowTypeSchema<T>(Option<DataType>, PhantomData<T>);
+
+impl<T> ArrowTypeSchema<T> {
+    pub(crate) fn new(data_type: DataType) -> Self {
+        ArrowTypeSchema(Some(data_type), PhantomData)
+    }
+}
+
+// The type is unknown outside compaction, where `data_type` then errs.
+impl<T> Default for ArrowTypeSchema<T> {
+    fn default() -> Self {
+        ArrowTypeSchema(None, PhantomData)
+    }
+}
+
+impl<T: Debug + Send + Sync> Schema<T> for ArrowTypeSchema<T> {
+    type ArrowColumn = ArrayRef;
+    type Statistics = NoneStats;
+    type Decoder = TodoColumnarDecoder<T>;
+    type Encoder = ArrowTypeEncoder<T>;
+
+    fn decoder(&self, _col: Self::ArrowColumn) -> Result<Self::Decoder, anyhow::Error> {
+        bail!("persistcli cannot decode values of a shard's key or value type")
+    }
+
+    fn encoder(&self) -> Result<Self::Encoder, anyhow::Error> {
+        match &self.0 {
+            Some(data_type) => Ok(ArrowTypeEncoder(data_type.clone(), PhantomData)),
+            None => bail!("persistcli does not know the arrow type of this schema"),
+        }
+    }
+}
+
+#[derive(Debug)]
+pub(crate) struct ArrowTypeEncoder<T>(DataType, PhantomData<T>);
+
+impl<T> ColumnEncoder<T> for ArrowTypeEncoder<T> {
+    type FinishedColumn = ArrayRef;
+
+    fn goodbytes(&self) -> usize {
+        0
+    }
+
+    fn append(&mut self, _val: &T) {
+        unimplemented!("persistcli cannot encode values of a shard's key or value type")
+    }
+
+    fn append_null(&mut self) {
+        unimplemented!("persistcli cannot encode values of a shard's key or value type")
+    }
+
+    // The type of a schema is read off the empty column its encoder finishes into.
+    fn finish(self) -> Self::FinishedColumn {
+        new_empty_array(&self.0)
     }
 }
 
@@ -1232,4 +1299,11 @@ mod tests {
                 .is_none()
         );
     }
+
+    #[mz_ore::test]
+    fn arrow_type_schema_data_type() {
+        let schema = ArrowTypeSchema::<K>::new(DataType::Utf8);
+        let data_type = mz_persist_types::columnar::data_type::<K>(&schema).unwrap();
+        assert_eq!(data_type, DataType::Utf8);
+    }
 }
```

**File**: `src/persist-client/src/schema.rs` (modified, +5/-5)
```diff
@@ -426,7 +426,7 @@ impl<K: Codec, V: Codec> PartMigration<K, V> {
 }
 
 #[cfg(test)]
-mod tests {
+pub(crate) mod tests {
     use arrow::array::{
         Array, ArrayBuilder, StringArray, StringBuilder, StructArray, as_string_array,
     };
@@ -465,7 +465,7 @@ mod tests {
     }
 
     #[derive(Debug, Default, PartialEq, Eq, PartialOrd, Ord)]
-    struct Strings(Vec<String>);
+    pub(crate) struct Strings(pub(crate) Vec<String>);
 
     impl Codec for Strings {
         type Schema = StringsSchema;
@@ -515,7 +515,7 @@ mod tests {
     }
 
     #[derive(Debug, Clone, Default, PartialEq)]
-    struct StringsSchema(Vec<bool>);
+    pub(crate) struct StringsSchema(pub(crate) Vec<bool>);
 
     impl Schema<Strings> for StringsSchema {
         type ArrowColumn = StructArray;
@@ -542,7 +542,7 @@ mod tests {
     }
 
     #[derive(Debug)]
-    struct StringsDecoder(Vec<StringArray>);
+    pub(crate) struct StringsDecoder(Vec<StringArray>);
     impl ColumnDecoder<Strings> for StringsDecoder {
         fn decode(&self, idx: usize, val: &mut Strings) {
             val.0.clear();
@@ -572,7 +572,7 @@ mod tests {
     }
 
     #[derive(Debug)]
-    struct StringsEncoder {
+    pub(crate) struct StringsEncoder {
         fields: Vec<Field>,
         arrays: Vec<StringBuilder>,
     }
```

---

### Incident Patch 2: `9b8afa3d` (2026-12-23)
**Commit Message**: build: Optimize proptest and regex-syntax in the dev profile (#41787)

mz-expr and mz-repr-unit tests run in 9s instead of 57s. Compiling both
takes about 13 CPU-seconds longer.

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `Cargo.toml` (modified, +3/-0)
```diff
@@ -643,6 +643,9 @@ mz-transform = { opt-level = 3 }
 insta = { opt-level = 3 }
 similar = { opt-level = 3 }
 
+proptest = { opt-level = 3 }
+regex-syntax = { opt-level = 3 }
+
 [profile.release]
 # Compile time seems similar to "lto = false", runtime ~10% faster
 lto = "thin"
```

---

### Incident Patch 3: `689d58ad` (2026-12-22)
**Commit Message**: doc: Add guidance on scaling up to recover faster (#41795)

Recovery time often depends on hydration or snapshotting, but the
disaster recovery docs only mentioned scaling up in passing. This adds a
section on scaling up with burst hydration or manually, sizing source
clusters when a definite error requires recreating a source, and testing
the upstream load ahead of time. Related pages link to it.

Also recommends that self-managed users stay on recent releases, so that
they get bug fixes.

-
https://preview.materialize.com/materialize/41795/materialize-cloud/disaster-recovery/#scale-up-to-recover-faster
-
https://preview.materialize.com/materialize/41795/materialize-cloud/disaster-recovery/recovery-characteristics/#source-errors
-
https://preview.materialize.com/materialize/41795/self-managed-deployments/upgrading/#stay-on-a-recent-release

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `doc/user/content/headless/mysql-failure-states.md` (modified, +4/-0)
```diff
@@ -63,6 +63,10 @@ is `NULL`:
 SELECT status, error FROM mz_internal.mz_source_statuses WHERE name = 'mz_source';
 ```
 
+To size your clusters for a faster recovery without overloading the upstream
+database, see [Recover from a definite source
+error](/materialize-cloud/disaster-recovery/#recover-from-a-definite-source-error).
+
 #### Binlog files removed before the resume point
 
 MySQL expires binlog files on a retention schedule, and `PURGE BINARY LOGS`
```

**File**: `doc/user/content/headless/postgres-failure-states.md` (modified, +4/-0)
```diff
@@ -76,6 +76,10 @@ views, materialized views, indexes, and sinks. Capture their definitions before
 you run it, and re-create them once the new source has finished snapshotting.
 {{< /warning >}}
 
+To size your clusters for a faster recovery without overloading the upstream
+database, see [Recover from a definite source
+error](/materialize-cloud/disaster-recovery/#recover-from-a-definite-source-error).
+
 #### Point-in-time restore
 
 Restoring the source database from a backup, including restoring to a different
```

**File**: `doc/user/content/headless/sql-server-failure-states.md` (modified, +3/-0)
```diff
@@ -65,6 +65,9 @@ CREATE SOURCE mz_source
 CREATE TABLE table_1 FROM SOURCE mz_source (REFERENCE dbo.table_1);
 ```
 
+To plan for a faster recovery, see [Recover from a definite source
+error](/materialize-cloud/disaster-recovery/#recover-from-a-definite-source-error).
+
 #### Point-in-time restore
 
 Restoring the source database from a backup — including restoring to a different
```

**File**: `doc/user/content/materialize-cloud/disaster-recovery/_index.md` (modified, +160/-1)
```diff
@@ -32,7 +32,8 @@ cluster's rehydration time**.
 
 When running with the basic configuration, we recommend that you track
 your rehydration time to ensure that it is within an acceptable range for your
-business' risk tolerance.
+business' risk tolerance. To shorten it, see [Scale up to recover
+faster](#scale-up-to-recover-faster).
 {{</ annotation >}}
 
 ## Level 2:  Multi-replica clusters (High availability across AZs)
@@ -125,6 +126,164 @@ have:
 
 - Downtime equal to hydration time during intra-region failover.
 
+## Scale up to recover faster
+
+When recovery requires rebuilding state, a larger cluster can shorten it. What
+to scale, and what limits you, depends on the failure:
+
+| Failure | What takes time | What to scale |
+|---------|-----------------|---------------|
+| Replica, machine, or AZ failure | [Hydration](/fundamentals/concepts/hydration/) | The affected cluster, automatically with a burst replica or manually |
+| Definite source error | [Snapshotting](/fundamentals/concepts/snapshotting/), then hydration of dependent objects | The source cluster manually, then the clusters that host dependent objects |
+
+### Recover from a replica, machine, or AZ failure
+
+After this type of failure, the replacement replica must hydrate its objects
+before it can serve results. Hydration reads from Materialize's durable storage,
+so scaling up a compute or serving cluster adds no load to your upstream
+systems.
+
+#### With burst hydration
+
+If the cluster has an [autoscaling strategy](/clusters/autoscaling/),
+Materialize automatically provisions a larger burst replica when the cluster has
+un-hydrated objects, and removes it once a steady-size replica catches up.
+Configure the strategy ahead of time so that recovery doesn't wait on an
+operator:
+
+```mzsql
+ALTER CLUSTER serving SET (
+    AUTO SCALING STRATEGY = (
+        ON HYDRATION (HYDRATION SIZE = '800cc')
+    )
+);
+```
+
+Choose a `HYDRATION SIZE` that hydrates the cluster within your recovery time
+objective (RTO).
+
+#### Without burst hydration
+
+If the cluster has no autoscaling strategy, scale it up manually:
+
+```mzsql
+ALTER CLUSTER serving SET (SIZE = '800cc');
+```
+
+Materialize provisions the larger replica alongside the existing one and retires
+the existing one after the larger replica catches up. Once the cluster has
+recovered, set `SIZE` back to its original value. See [Resizing
+process](/sql/alter-cluster/#resizing-process).
+
+#### When the burst replica isn't fast enough
+
+If you need to recover faster than your burst replica allows, manually resize
+the cluster to a size larger than its `HYDRATION SIZE`. The burst replica keeps
+running during the resize.
+
+The larger replica starts hydrating from the beginning, so resize early in the
+recovery. If the burst replica is already close to finished, resizing might not
+save time.
+
+### Recover from a definite source error
+
+A [definite error](/serve-results/source-stalls/#stalls-and-errors) means that a
+source or table can't resume and must be recreated. For example, restoring a
+PostgreSQL database to a point in time puts the entire source into this state.
+Recreating the source takes a new snapshot of the upstream data, so the snapshot
+becomes part of your recovery time.
+
+Restarts and brief network interruptions don't normally require a new snapshot.
+Some definite errors affect only individual tables. In that case, recreate only
+those tables to limit the snapshot to their data.
+
+#### Scale the source cluster for the snapshot
+
+Set the size of the source cluster before you recreate the source. Burst
+hydration doesn't speed up PostgreSQL, MySQL, or SQL Server snapshots.
+
+A larger cluster has more workers. How that affects the snapshot depends on the
+source:
+
+| Source | Effect of a larger cluster | Upstream connections during the snapshot |
+|--------|----------------------------|------------------------------------------|
+| PostgreSQL | More workers read in parallel | About one per worker, plus a small number for coordination |
+| MySQL | More workers read in parallel | Up to two per worker plus one during setup, then about one per worker |
+| SQL Server | No added parallelism. A single worker reads all tables | Doesn't grow with cluster size |
+
+For PostgreSQL and MySQL, more connections can pull data faster, but they also
+put more load on the upstream database at once. The best size is the largest one
+your upstream database can comfortably support, which might not be the largest
+one available. An upstream database that is itself recovering from an incident
+might have less capacity than usual.
+
+For which tables can be split across workers, see [Snapshot
+parallelism](/fundamentals/concepts/snapshotting/#parallelism).
+
+#### Go directly to a size you have tested
+
+Resizing the source cluster or running out of memory restarts the snapshot from
+the beginning. Increasing the size one step at a time can therefore take longer
+than the snapsh
```

**File**: `doc/user/content/materialize-cloud/disaster-recovery/recovery-characteristics.md` (modified, +12/-0)
```diff
@@ -71,6 +71,18 @@ Factor)
 
 {{</ annotation >}}
 
+## Source errors
+
+Some upstream changes cause a [definite
+error](/serve-results/source-stalls/#stalls-and-errors), which requires you to
+recreate the affected source or tables.
+
+{{< yaml-table data="disaster_recovery/source" >}}
+<span class="caption">
+RPO (Recovery Point Objective) • RTO (Recovery Time Objective) • RF (Replication
+Factor)
+</span>
+
 ## Materialize data corruption/operations error
 
 {{< yaml-table data="disaster_recovery/mz_operations" >}}
```

**File**: `doc/user/content/production-readiness/self-managed-operations.md` (modified, +2/-1)
```diff
@@ -132,7 +132,8 @@ Small configuration mistakes and untested upgrades can cause problems.
 - **Stay on a supported version.** Check the
   [self-managed release versions](/self-managed-deployments/release-versions/)
   and plan to upgrade regularly, so fixes reach you and you don't have to jump
-  many versions at once.
+  many versions at once. See [Stay on a recent
+  release](/self-managed-deployments/upgrading/#stay-on-a-recent-release).
 - **Read the release notes before every upgrade**, and follow the supported
   paths in the [upgrade guide](/self-managed-deployments/upgrading/).
 - **Upgrade staging first.** Run each new version in a staging deployment that
```

**File**: `doc/user/content/self-managed-deployments/upgrading/_index.md` (modified, +15/-1)
```diff
@@ -10,7 +10,21 @@ menu:
     identifier: "upgrading"
 ---
 
-Materialize releases new Self-Managed versions per the schedule outlined in [Release schedule](/releases/schedule/#self-managed-release-schedule).
+## Stay on a recent release
+
+Materialize generally releases a new Self-Managed version every week, with bug
+fixes, performance improvements, and new features. On Self-Managed, those fixes
+reach you only when you upgrade, so an older version can leave you exposed to
+problems that have already been solved.
+
+Upgrade on a regular cadence instead of waiting until you need a specific fix.
+Frequent upgrades keep each change small, and mean you're less likely to need an
+upgrade in the middle of an incident.
+
+You don't have to take every release. Choose a cadence your team can sustain, and
+test each version in a staging environment first. To plan your upgrades, see the
+[release schedule](/releases/schedule/#self-managed-release-schedule) and the
+[release notes](/releases/).
 
 ## General rules for upgrading
 
```

**File**: `doc/user/content/serve-results/source-stalls.md` (modified, +3/-1)
```diff
@@ -55,7 +55,9 @@ write frontier. While a source ingests, both frontiers keep advancing.
 - **After a definite error**, the error is written into the collection, and the
   collection closes. Every read of it at or after the error's timestamp
   returns the error, at every isolation level. None of the patterns in this
-  guide apply. Recreate the affected objects instead.
+  guide apply. Recreate the affected objects instead. To shorten the recovery,
+  see [Recover from a definite source
+  error](/materialize-cloud/disaster-recovery/#recover-from-a-definite-source-error).
 
 The rest of this guide is about stalls.
 
```

#### Recent Merged Pull Requests:
- **PR #41805** (2026-12-24): release: mark v26.56 as released (@materialize-bot)
- **PR #41797** (2026-12-22): doc: Make disaster recovery docs cover every deployment (@sjwiesman)
- **PR #41795** (2026-12-22): doc: Add guidance on scaling up to recover faster (@sjwiesman)
- **PR #41788** (2026-12-22): doc: note the /kratos callback prefix in single-domain mode and the Okta email_verified case (@bobbyiliev)
- **PR #41787** (2026-12-23): build: Optimize proptest and regex-syntax in the dev profile (@def-)
- **PR #41786** (2026-12-21): console: make Sign out a full page load (@nisarhassan12)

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

## X. persist: fix persistcli force-compaction panics (PER-13)

**RULE**:
When implementing operations in `src/persist-client/src/cli/admin.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MaterializeInc/materialize. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f625b954`: persist: fix persistcli force-compaction panics (PER-13). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/persist-client/src/cli/admin.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::pin::pin;
use mz_persist::indexed::encoding::{BatchColumnarFormat, BlobTraceUpdates};
use crate::cli::inspect::ArrowTypeSchema;
use crate::internal::state::{BatchPart, EncodedSchemas};
use crate::stats::STATS_COLLECTION_ENABLED;
            // Stats are computed from decoded values, which persistcli cannot produce.
            cfg.set_config(&STATS_COLLECTION_ENABLED, false);
            warn!(
                "compacted parts will have no stats, so filter pushdown over them is degraded until regular compaction rewrites them"
            );
            let () = force_compaction_with(
                registered_schemas,
                true,
                        Arc::new(ArrowTypeSchema::<crate::cli::inspect::K>::default()),
                        Arc::new(ArrowTypeSchema::<crate::cli::inspect::V>::default()),
where
    K: Debug + Codec,
    V: Debug + Codec,
    T: Timestamp + Lattice + Codec64 + Sync,
    D: Monoid + Ord + Codec64 + Send + Sync,
{
    let schemas = Schemas {
        id: None,
        key: key_schema,
        val: val_schema,
    };
    force_compaction_with::<K, V, T, D>(
        cfg,
        metrics_registry,
        shard_id,
        consensus_uri,

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use mz_persist_types::codec_impls::TodoSchema;
            let () = force_compaction::<crate::cli::inspect::K, crate::cli::inspect::V, u64, i64>(
                Arc::new(TodoSchema::default()),
                Arc::new(TodoSchema::default()),
                        Arc::new(TodoSchema::<crate::cli::inspect::K>::default()),
                        Arc::new(TodoSchema::<crate::cli::inspect::V>::default()),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f625b954` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
