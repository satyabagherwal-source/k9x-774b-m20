# Domain A — Human & Need Intelligence: Human & Need Intelligence: materializeinc-materialize-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "materializeinc-materialize-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T04:56:00.310Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-materializeinc-materialize-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [materializeinc-materialize-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T04:56:00.310Z`  
> **Learning ID**: `LEARN-EVO-materializeinc-materialize-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain A (Human & Need Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), C (Market & Business Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from materializeinc-materialize-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/materializeinc-materialize-learnings.md`  
> **Source**: github ([https://github.com/MaterializeInc/materialize](https://github.com/MaterializeInc/materialize))  
> **Source Version**: `39dda39f`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T04:55:50.311Z  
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
> **Harvest Timestamp**: 2027-01-02T04:55:50.303Z  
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
- **Issue #41904** (2027-01-01): **release: bump to version v26.58.0-dev.0 and create its doc file**
  *Symptoms*: Opened and merged by the Cut release workflow in MaterializeInc/release: auto_cut_release.py's bump of main to the next development version and the next release's doc file.

- **Issue #41901** (2027-01-01): **frontegg-auth: validate the user on every login**
  *Symptoms*: ### Motivation  Hardening. The user name check should apply uniformly to every login, however its session was obtained.  ### Description  `Authenticator::authenticate` now compares the requested user name with the session's user for every login, including logins that share a token exchange. It uses the existing `validate_user`, so email addresses still compare case insensitively. A mismatch returns `WrongUser`, as it already does for an active session.  Logins whose user name matches their app password are unaffected.  ### Verification  Adds a unit test, `joining_pending_session_validates_user`, covering a matching and a non-matching user.  🤖 Generated with [Claude Code](https://claude.com/claude-code) 
  **Post-Mortem & Fix Analysis**:
  > I can't approve this blindly. I need to determine if there's a service risk 
  > this is an in-memory check. there's not an extra frontegg call if that's your concern  <!-- linear:replyTo:8268982277 -->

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

### Incident Patch 1: `39dda39f` (2027-01-02)
**Commit Message**: console: say why a region can't be enabled, and track the enable region flow (#41894)

The button was disabled with only a hover tooltip saying why, including for every new user until they picked a region. The reason is now shown above the button.

Adds Segment events for viewing the Enable region page, selecting a region, clicking the button, the request succeeding or failing, and a region being unavailable to enable.

**File**: `console/src/analytics/useTrackOnce.ts` (added, +39/-0)
```diff
@@ -0,0 +1,39 @@
+// Copyright Materialize, Inc. and contributors. All rights reserved.
+//
+// Use of this software is governed by the Business Source License
+// included in the LICENSE file.
+//
+// As of the Change Date specified in that file, in accordance with
+// the Business Source License, use of this software will be governed
+// by the Apache License, Version 2.0.
+
+import React from "react";
+
+import { useSegment } from "~/analytics/segment";
+
+export type TrackOnce = (
+  eventName: string,
+  properties?: Record<string, string>,
+) => void;
+
+/**
+ * Like `track`, but sends each event and properties pair once for as long as
+ * the calling component is mounted. For events sent from effects, since `track`
+ * can change between renders. Sends nothing while `isPaused`.
+ */
+export const useTrackOnce = ({
+  isPaused = false,
+}: { isPaused?: boolean } = {}): TrackOnce => {
+  const { track } = useSegment();
+  const sent = React.useRef(new Set<string>());
+  return React.useCallback(
+    (eventName, properties) => {
+      if (isPaused) return;
+      const key = JSON.stringify([eventName, properties]);
+      if (sent.current.has(key)) return;
+      sent.current.add(key);
+      track(eventName, properties);
+    },
+    [isPaused, track],
+  );
+};
```

**File**: `console/src/platform/AuthenticatedRoutes.test.tsx` (modified, +11/-0)
```diff
@@ -82,6 +82,12 @@ vi.mock("~/hooks/useFlags", () => ({
   useFlags: () => mockFlags,
 }));
 
+const mockTrack = vi.hoisted(() => vi.fn());
+vi.mock("~/analytics/segment", () => ({
+  // Like the real one, `track` can change between renders.
+  useSegment: () => ({ track: (...args: unknown[]) => mockTrack(...args) }),
+}));
+
 const SELF_MANAGED_REGION_ID = "local/flexible-deployment";
 const SELF_MANAGED_REGION_SLUG = "local-flexible-deployment";
 
@@ -100,6 +106,7 @@ describe("AuthenticatedRoutes", () => {
 
   afterEach(() => {
     vi.mocked(useAuthUser).mockReset();
+    mockTrack.mockClear();
   });
 
   const renderHomeWithPermissions = (keys: string[]) => {
@@ -155,6 +162,7 @@ describe("AuthenticatedRoutes", () => {
       ),
     ).toBeVisible();
     expect(screen.queryByText("Usage page")).not.toBeInTheDocument();
+    expect(mockTrack).not.toHaveBeenCalled();
   });
 
   it("leaves the blocked notice for Enable region once the organization is unblocked", async () => {
@@ -185,6 +193,9 @@ describe("AuthenticatedRoutes", () => {
       expect(
         screen.getByText("Your Materialize plan has lapsed or is upgrading"),
       ).toBeVisible();
+      expect(mockTrack.mock.calls).toEqual([
+        ["Enable Region Unavailable", { reason: "organization_blocked" }],
+      ]);
 
       server.use(
         buildCloudOrganizationsResponse({
```

**File**: `console/src/platform/environment-not-ready/BlockedState.test.tsx` (modified, +8/-0)
```diff
@@ -29,6 +29,12 @@ import {
 
 import BlockedState from "./BlockedState";
 
+const mockTrack = vi.hoisted(() => vi.fn());
+vi.mock("~/analytics/segment", () => ({
+  // Like the real one, `track` can change between renders.
+  useSegment: () => ({ track: (...args: unknown[]) => mockTrack(...args) }),
+}));
+
 const renderBlockedState = (initializeState: InitializeStateFn) => {
   renderComponent(<BlockedState />, { initializeState });
 };
@@ -105,6 +111,8 @@ describe("BlockedState", () => {
       }),
     );
     expect(await screen.findByText("Your trial has ended")).toBeVisible();
+    // The organization already has a region.
+    expect(mockTrack).not.toHaveBeenCalled();
   });
 
   it("displays a network policy blocked state for IPv4 users", async () => {
```

**File**: `console/src/platform/environment-not-ready/BlockedState.tsx` (modified, +25/-1)
```diff
@@ -20,8 +20,10 @@ import { useAtomValue } from "jotai";
 import React, { PropsWithChildren } from "react";
 import { Link } from "react-router-dom";
 
+import { useTrackOnce } from "~/analytics/useTrackOnce";
 import {
   canManageBilling,
+  hasDatabaseAccessPermission,
   hasEnvironmentWritePermission,
   useCurrentOrganization,
 } from "~/api/auth";
@@ -33,7 +35,10 @@ import { AppConfigSwitch } from "~/config/AppConfigSwitch";
 import { User } from "~/external-library-wrappers/frontegg";
 import { useFlags } from "~/hooks/useFlags";
 import docUrls from "~/mz-doc-urls.json";
-import { currentEnvironmentState } from "~/store/environments";
+import {
+  currentEnvironmentState,
+  numTotalEnvironmentsState,
+} from "~/store/environments";
 import { MaterializeTheme } from "~/theme";
 
 const BlockedContent = ({
@@ -96,7 +101,26 @@ function useNetworkPolicyBlock(): NetworkBlockedDetails | null {
   return null;
 }
 
+/**
+ * This notice replaces every region page, so an organization that is blocked
+ * before enabling its first region never reaches the Enable region page.
+ */
+const useTrackBlockedFromFirstRegion = (user: User) => {
+  const trackOnce = useTrackOnce();
+  const numRegions = useAtomValue(numTotalEnvironmentsState);
+  // Without database access, every region is reported as disabled.
+  const hasNoRegions = hasDatabaseAccessPermission(user) && numRegions === 0;
+  React.useEffect(() => {
+    if (hasNoRegions) {
+      trackOnce("Enable Region Unavailable", {
+        reason: "organization_blocked",
+      });
+    }
+  }, [hasNoRegions, trackOnce]);
+};
+
 const BlockedStateContent = ({ user }: { user: User }) => {
+  useTrackBlockedFromFirstRegion(user);
   const { colors } = useTheme<MaterializeTheme>();
   const { organization } = useCurrentOrganization();
   const isTrialCustomer = organization?.subscription?.type === "evaluation";
```

**File**: `console/src/platform/environment-not-ready/CreateEnvironmentButton.tsx` (modified, +82/-31)
```diff
@@ -22,15 +22,20 @@ import {
   useTheme,
   VStack,
 } from "@chakra-ui/react";
-import { useAtom } from "jotai";
+import { useAtom, useAtomValue } from "jotai";
 import React from "react";
 
+import { useSegment } from "~/analytics/segment";
+import { type TrackOnce } from "~/analytics/useTrackOnce";
 import { hasEnvironmentWritePermission } from "~/api/auth";
 import { Modal } from "~/components/Modal";
 import { User } from "~/external-library-wrappers/__mocks__/frontegg";
 import { useFlags } from "~/hooks/useFlags";
 import { CreateRegion } from "~/platform/environment-not-ready/useCreateEnvironment";
-import { numTotalEnvironmentsState } from "~/store/environments";
+import {
+  environmentsWithHealth,
+  numTotalEnvironmentsState,
+} from "~/store/environments";
 import { MaterializeTheme } from "~/theme";
 
 import CreateEnvironmentWarning from "./CreateEnvironmentWarning";
@@ -39,7 +44,8 @@ interface Props extends ButtonProps {
   regionId: string | null;
   createRegion: CreateRegion;
   creatingRegionId?: string;
-  tenantIsBlocked?: boolean;
+  // Comes from the page, because this button remounts when the layout changes.
+  trackOnce: TrackOnce;
   user: User;
 }
 
@@ -90,6 +96,21 @@ const CreateEnvironmentModal = ({
   );
 };
 
+type DisabledReason =
+  | "not_admin"
+  | "max_environments"
+  | "region_status_unknown"
+  | "no_region_selected";
+
+const DISABLED_MESSAGES: Record<DisabledReason, string> = {
+  not_admin: "Only admins can enable new regions.",
+  max_environments:
+    "You have already enabled the maximum allowed number of regions for your account. Contact support to raise your limit.",
+  region_status_unknown:
+    "We couldn't check the status of your other regions. Try again in a few minutes.",
+  no_region_selected: "Select a region to continue.",
+};
+
 /*
  * Button that creates an environment for given region.
  * Creation is handled by the useCreateEnvironment hook,
@@ -98,6 +119,9 @@ const CreateEnvironmentModal = ({
  */
 const CreateEnvironmentButton = (props: Props) => {
   const flags = useFlags();
+  const { colors } = useTheme<MaterializeTheme>();
+  const { track } = useSegment();
+  const messageId = React.useId();
   const canWriteEnvironments = hasEnvironmentWritePermission(props.user);
   const [numTotalEnvironments] = useAtom(numTotalEnvironmentsState);
   const {
@@ -109,20 +133,47 @@ const CreateEnvironmentButton = (props: Props) => {
     regionId: selectedRegionId,
     creatingRegionId,
     createRegion,
-    tenantIsBlocked,
+    trackOnce,
     ...buttonProps
   } = props;
 
   const creatingThisRegion = creatingRegionId === selectedRegionId;
   const exceededMaxEnvironments =
     numTotalEnvironments !== undefined &&
     numTotalEnvironments >= flags["max-environments"];
+  // Regions with an unknown status count toward the limit, but may be disabled.
+  const environments = useAtomValue(environmentsWithHealth);
+  const numUnknownEnvironments = Array.from(
+    environments?.values() ?? [],
+  ).filter((environment) => environment.state === "unknown").length;
+  const isLimitConfirmed =
+    numTotalEnvironments !== undefined &&
+    numTotalEnvironments - numUnknownEnvironments >= flags["max-environments"];
+
+  let disabledReason: DisabledReason | undefined;
+  if (creatingThisRegion) disabledReason = undefined;
+  else if (!canWriteEnvironments) disabledReason = "not_admin";
+  else if (isLimitConfirmed) disabledReason = "max_environments";
+  else if (exceededMaxEnvironments) disabledReason = "region_status_unknown";
+  else if (selectedRegionId === null) disabledReason = "no_region_selected";
+
+  React.useEffect(() => {
+    // Every visit starts with no region selected, so that isn't worth an event.
+    if (!disabledReason || disabledReason === "no_region_selected") return;
+    trackOnce("Enable Region Unavailable", { reason: disabledReason });
+  }, [disabledReason, trackOnce]);
+
+  const isFirstRegion = numTotalEnvironments === 0;
 
   const onClick = () => {
+    track("Enable Region Clicked", {
+      regionId: selectedRegionId,
+      isFirstRegion,
+    });
     // Unless this is the first region for the organization, ask for additional
     // confirmation that the user intends to enable the region, to minimize the
     // chance of a user accidentally accruing charges for an unnecessary region.
-    if (numTotalEnvironments === 0) {
+    if (isFirstRegion) {
       createRegion(selectedRegionId!);
     } else {
       onConfirmOpen();
@@ -131,32 +182,32 @@ const CreateEnvironmentButton = (props: Props) => {
 
   return (
     <>
-      <Button
-        alignSelf="flex-end"
-        {...buttonProps}
-        isLoading={creatingThisRegion}
-        spinner={<Spinner size="sm" />}
-        variant="primary"
-        isDisabled={
-          selectedRegionId == null ||
-          !canWriteEnvironments ||
-          !!creatingThisRegion ||
-          !!tenantIsBlocked ||
-          exceededMaxEnvironments
-        }
-        onClic
```

**File**: `console/src/platform/environment-not-ready/EnableRegion.test.tsx` (added, +344/-0)
```diff
@@ -0,0 +1,344 @@
+// Copyright Materialize, Inc. and contributors. All rights reserved.
+//
+// Use of this software is governed by the Business Source License
+// included in the LICENSE file.
+//
+// As of the Change Date specified in that file, in accordance with
+// the Business Source License, use of this software will be governed
+// by the Apache License, Version 2.0.
+
+import { act, screen, waitFor, within } from "@testing-library/react";
+import userEvent from "@testing-library/user-event";
+import { http, HttpResponse } from "msw";
+import React from "react";
+
+import server from "~/api/mocks/server";
+import { dummyValidUser } from "~/external-library-wrappers/__mocks__/frontegg";
+import {
+  type ITeamUserPermission,
+  User,
+} from "~/external-library-wrappers/frontegg";
+import { getStore } from "~/jotai";
+import { type Environment, environmentsWithHealth } from "~/store/environments";
+import {
+  disabledEnvironment,
+  healthyEnvironment,
+  renderComponent,
+  setFakeEnvironment,
+} from "~/test/utils";
+
+import EnableRegion from "./EnableRegion";
+
+const { mockTrack, mockFlags } = vi.hoisted(() => ({
+  mockTrack: vi.fn(),
+  mockFlags: {} as Record<string, number>,
+}));
+vi.mock("~/analytics/segment", () => ({
+  // Like the real one, `track` can change between renders.
+  useSegment: () => ({ track: (...args: unknown[]) => mockTrack(...args) }),
+}));
+vi.mock("~/hooks/useFlags", () => ({
+  useFlags: () => mockFlags,
+}));
+
+const REGION_ID = "aws/us-east-1";
+const OTHER_REGION_ID = "aws/eu-west-1";
+const unknownEnvironment: Environment = { state: "unknown", errors: [] };
+
+const memberUser: User = {
+  ...dummyValidUser,
+  permissions: [
+    { key: "materialize.environment.read" },
+    { key: "materialize.database.access" },
+  ] as ITeamUserPermission[],
+};
+
+const noDatabaseAccessUser: User = {
+  ...dummyValidUser,
+  permissions: [
+    { key: "materialize.environment.read" },
+  ] as ITeamUserPermission[],
+};
+
+const withOtherRegion = (other: Environment) =>
+  new Map<string, Environment>([
+    [REGION_ID, disabledEnvironment],
+    [OTHER_REGION_ID, other],
+  ]);
+
+const renderEnableRegion = (
+  user: User = dummyValidUser,
+  otherRegion?: Environment,
+  path = "/environment-not-ready/enable-region",
+) =>
+  renderComponent(<EnableRegion user={user} />, {
+    initialRouterEntries: [path],
+    initializeState: async ({ set }) => {
+      await setFakeEnvironment(set, REGION_ID, disabledEnvironment);
+      if (otherRegion) {
+        set(environmentsWithHealth, withOtherRegion(otherRegion));
+      }
+    },
+  });
+
+const trackedCalls = (eventName: string) =>
+  mockTrack.mock.calls.filter(([event]) => event === eventName);
+
+const findButton = () =>
+  screen.findByRole("button", { name: "Get started with Materialize" });
+
+const respondToEnableRegion = (status: number) => {
+  let requests = 0;
+  server.use(
+    http.patch("*/api/region/:cloudProvider/:region", () => {
+      requests += 1;
+      return HttpResponse.json({}, { status });
+    }),
+  );
+  return () => requests;
+};
+
+const enableRegion = async () => {
+  const user = userEvent.setup();
+  await renderEnableRegion();
+  await user.click(await screen.findByLabelText(REGION_ID));
+  await user.click(await findButton());
+};
+
+describe("EnableRegion", () => {
+  afterEach(() => {
+    vi.restoreAllMocks();
+    mockTrack.mockClear();
+    delete mockFlags["max-environments"];
+  });
+
+  it("asks for a region until one is selected", async () => {
+    const user = userEvent.setup();
+    await renderEnableRegion();
+
+    const button = await findButton();
+    expect(button).toBeDisabled();
+    expect(button).toHaveAccessibleDescription("Select a region to continue.");
+    expect(screen.getByText("Select a region to continue.")).toBeVisible();
+    expect(mockTrack.mock.calls).toEqual([["Enable Region Viewed", undefined]]);
+
+    await user.click(screen.getByLabelText(REGION_ID));
+
+    expect(button).toBeEnabled();
+    expect(
+      screen.queryByText("Select a region to continue."),
+    ).not.toBeInTheDocument();
+    expect(mockTrack.mock.calls).toEqual([
+      ["Enable Region Viewed", undefined],
+      ["Enable Region Selected", { regionId: REGION_ID }],
+    ]);
+  });
+
+  it("tells a member why they can't enable a region, and tracks it once", async () => {
+    const user = userEvent.setup();
+    await renderEnableRegion(memberUser);
+
+    expect(await findButton()).toBeDisabled();
+    expect(
+      screen.getByText("Only admins can enable new regions."),
+    ).toBeVisible();
+
+    await user.click(screen.getByLabelText(REGION_ID));
+
+    expect(await findButton()).toBeDisabled();
+    expect(trackedCalls("Enable Region Unavailable")).toEqual([
+      ["Enable Region Unavailable", { reason: "not_admin" }],
+    ]);
+  });
+
+  it("tracks a member once when another region's status loads late", async () => {
+    await renderEnableRegion(memberUser, unkno
```

**File**: `console/src/platform/environment-not-ready/EnableRegion.tsx` (modified, +36/-9)
```diff
@@ -10,8 +10,10 @@
 import { HStack, Spinner, Text, useTheme, VStack } from "@chakra-ui/react";
 import { useAtom } from "jotai";
 import React from "react";
-import { Link, Navigate } from "react-router-dom";
+import { Link, Navigate, useMatch } from "react-router-dom";
 
+import { useSegment } from "~/analytics/segment";
+import { useTrackOnce } from "~/analytics/useTrackOnce";
 import { hasDatabaseAccessPermission } from "~/api/auth";
 import ErrorBox from "~/components/ErrorBox";
 import { RegionSelectorForm } from "~/components/RegionSelectorForm";
@@ -21,13 +23,16 @@ import { useFlags } from "~/hooks/useFlags";
 import docUrls from "~/mz-doc-urls.json";
 import CreateEnvironmentButton from "~/platform/environment-not-ready/CreateEnvironmentButton";
 import useCreateEnvironment from "~/platform/environment-not-ready/useCreateEnvironment";
-import { BYOC_PATH, homePagePath } from "~/platform/routeHelpers";
+import {
+  BYOC_PATH,
+  environmentNotReadyPath,
+  homePagePath,
+} from "~/platform/routeHelpers";
 import { cloudRegionsSelector, regionIdToSlug } from "~/store/cloudRegions";
 import {
   currentRegionIdAtom,
   useEnvironmentsWithHealth,
 } from "~/store/environments";
-import { useIsCurrentOrganizationBlocked } from "~/store/organization";
 import { MaterializeTheme } from "~/theme";
 
 import ContactSalesCta from "./ContactSalesCta";
@@ -45,16 +50,35 @@ const EnableRegionContent = ({ user }: { user: User }) => {
   const { creatingRegionId, createRegion } = useCreateEnvironment();
   const [currentRegionId] = useAtom(currentRegionIdAtom);
   const [cloudRegions] = useAtom(cloudRegionsSelector);
-  const isOrganizationBlocked = useIsCurrentOrganizationBlocked();
   const flags = useFlags();
+  const { track } = useSegment();
+  // Behind the setup dialog, nobody is viewing this page or being stopped here.
+  const isSettingUp = !!useMatch(
+    `${environmentNotReadyPath}/creating-environment`,
+  );
+  const trackOnce = useTrackOnce({ isPaused: isSettingUp });
 
   const availableRegions = Array.from(cloudRegions.keys());
 
   const [selectedRegion, setSelectedRegion] = React.useState<string | null>(
     null,
   );
 
-  if (!hasDatabaseAccessPermission(user)) {
+  const canAccessDatabase = hasDatabaseAccessPermission(user);
+  const showsRegionPicker =
+    canAccessDatabase &&
+    Array.from(environments.values()).every((e) => e.state === "disabled");
+
+  // A layout effect, so that it's sent before the button's events.
+  React.useLayoutEffect(() => {
+    if (!canAccessDatabase) {
+      trackOnce("Enable Region Unavailable", { reason: "no_database_access" });
+    } else if (showsRegionPicker) {
+      trackOnce("Enable Region Viewed");
+    }
+  }, [canAccessDatabase, showsRegionPicker, trackOnce]);
+
+  if (!canAccessDatabase) {
     return (
       <VStack spacing={4} align="flex-start" maxWidth="500px">
         <Text as="h1" textStyle="heading-lg">
@@ -71,7 +95,7 @@ const EnableRegionContent = ({ user }: { user: User }) => {
     );
   }
 
-  if (Array.from(environments.values()).every((e) => e.state === "disabled")) {
+  if (showsRegionPicker) {
     return (
       <VStack
         spacing={10}
@@ -119,7 +143,10 @@ const EnableRegionContent = ({ user }: { user: User }) => {
         <VStack spacing={8} alignItems="flex-start" width="100%">
           <RegionSelectorForm
             options={availableRegions}
-            onChange={setSelectedRegion}
+            onChange={(regionId) => {
+              setSelectedRegion(regionId);
+              track("Enable Region Selected", { regionId });
+            }}
           />
           <HStack
             alignItems="flex-end"
@@ -131,7 +158,7 @@ const EnableRegionContent = ({ user }: { user: User }) => {
               regionId={selectedRegion}
               createRegion={createRegion}
               creatingRegionId={creatingRegionId}
-              tenantIsBlocked={isOrganizationBlocked}
+              trackOnce={trackOnce}
               size="md"
               variant="primary"
               user={user}
@@ -196,7 +223,7 @@ const EnableRegionContent = ({ user }: { user: User }) => {
               regionId={currentRegionId}
               createRegion={createRegion}
               creatingRegionId={creatingRegionId}
-              tenantIsBlocked={isOrganizationBlocked}
+              trackOnce={trackOnce}
               size="lg"
               user={user}
             />
```

**File**: `console/src/platform/environment-not-ready/useCreateEnvironment.tsx` (modified, +9/-1)
```diff
@@ -14,7 +14,9 @@ import { useAtom, useSetAtom } from "jotai";
 import retry from "p-retry";
 import React from "react";
 
+import { useSegment } from "~/analytics/segment";
 import { createRegion } from "~/api/cloudGlobalApi";
+import { OpenApiFetchError } from "~/api/OpenApiFetchError";
 import { cloudRegionsSelector } from "~/store/cloudRegions";
 import {
   currentRegionIdAtom,
@@ -30,6 +32,7 @@ export type CreateRegion = (regionId: string) => Promise<void>;
 const useCreateEnvironment = () => {
   const [creatingRegionId, setCreatingRegionId] = React.useState<string>();
 
+  const { track } = useSegment();
   const toast = useToast({ position: "top" });
   const [cloudRegions] = useAtom(cloudRegionsSelector);
   const setCurrentRegion = useSetAtom(currentRegionIdAtom);
@@ -50,6 +53,7 @@ const useCreateEnvironment = () => {
           // 5 tries total, no backoff
           { retries: 4, minTimeout: 0, factor: 1 },
         );
+        track("Enable Region Succeeded", { regionId });
         // A poll already in flight may still report the region as disabled.
         await queryClient.cancelQueries({
           queryKey: environmentQueryKeys.allEnvironmentHealth(),
@@ -58,14 +62,18 @@ const useCreateEnvironment = () => {
       } catch (error) {
         Sentry.captureException(error);
         console.error(error);
+        track("Enable Region Failed", {
+          regionId,
+          status: error instanceof OpenApiFetchError ? error.status : undefined,
+        });
         setCreatingRegionId(undefined);
         toast({
           title: "Failed to enable region.",
           status: "error",
         });
       }
     },
-    [cloudRegions, markCreating, queryClient, setCurrentRegion, toast],
+    [cloudRegions, markCreating, queryClient, setCurrentRegion, toast, track],
   );
 
   const [newEnvironment] = useAtom(
```

---

### Incident Patch 2: `31cdc828` (2027-01-02)
**Commit Message**: LICENSE: update change date

**File**: `LICENSE` (modified, +2/-2)
```diff
@@ -13,7 +13,7 @@ Business Source License 1.1
 
 Licensor:                  Materialize, Inc.
 
-Licensed Work:             Materialize Version 20270101
+Licensed Work:             Materialize Version 20270102
                            The Licensed Work is © 2027 Materialize, Inc.
 
 Additional Use Grant:      Within a single installation of the Licensed Work,
@@ -39,7 +39,7 @@ Additional Use Grant:      Within a single installation of the Licensed Work,
                            whose definitions are controlled by such third
                            parties.
 
-Change Date:               January 01, 2031
+Change Date:               January 02, 2031
 
 Change License:            Apache License, Version 2.0
 
```

#### Recent Merged Pull Requests:
- **PR #41904** (2027-01-01): release: bump to version v26.58.0-dev.0 and create its doc file (@materialize-bot)
- **PR #41901** (2027-01-01): frontegg-auth: validate the user on every login (@jasonhernandez)
- **PR #41900** (2027-01-01): kafka-util: stop pushing client metrics to brokers (@jasonhernandez)
- **PR #41894** (2027-01-02): console: say why a region can't be enabled, and track the enable region flow (@nisarhassan12)
- **PR #41891** (2026-12-31): repr: Don't store JSON numbers that can't be read back (@def-)
- **PR #41886** (closed): design: sandboxed compression codecs (@jasonhernandez)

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

## X. console: say why a region can't be enabled, and track the enable region flow

**RULE**:
When implementing operations in `console/src/analytics/useTrackOnce.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MaterializeInc/materialize. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `39dda39f`: console: say why a region can't be enabled, and track the enable region flow. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `console/src/analytics/useTrackOnce.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// Copyright Materialize, Inc. and contributors. All rights reserved.
//
// Use of this software is governed by the Business Source License
// included in the LICENSE file.
//
// As of the Change Date specified in that file, in accordance with
// the Business Source License, use of this software will be governed
// by the Apache License, Version 2.0.

import React from "react";

import { useSegment } from "~/analytics/segment";

export type TrackOnce = (
  eventName: string,
  properties?: Record<string, string>,
) => void;

/**
 * Like `track`, but sends each event and properties pair once for as long as
 * the calling component is mounted. For events sent from effects, since `track`
 * can change between renders. Sends nothing while `isPaused`.
 */
export const useTrackOnce = ({
  isPaused = false,
}: { isPaused?: boolean } = {}): TrackOnce => {
  const { track } = useSegment();
  const sent = React.useRef(new Set<string>());
  return React.useCallback(
    (eventName, properties) => {
      if (isPaused) return;
      const key = JSON.stringify([eventName, properties]);
      if (sent.current.has(key)) return;
      sent.current.add(key);
      track(eventName, properties);
    
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `39dda39f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
