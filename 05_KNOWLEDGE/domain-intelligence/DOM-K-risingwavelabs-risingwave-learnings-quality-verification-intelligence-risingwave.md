# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: risingwavelabs-risingwave-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T20:09:58.768Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T20:09:58.768Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs-risingwave-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source**: github ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Source Version**: `412e625e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T20:09:50.536Z  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): risingwavelabs/risingwave

> **Canonical Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T20:09:50.531Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `risingwavelabs/risingwave`
- **Description**: Event streaming platform for agentic AI. Continuously ingest, transform, and serve event streams in real time, at scale.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9436 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `dashboard/components/utils/backPressure.tsx`
```
import { theme } from "@chakra-ui/react"
import { tinycolor } from "@ctrl/tinycolor"

/**
 * The color for the edge with given back pressure value.
 *
 * @param value The back pressure rate, between 0 and 100.
 */
export function backPressureColor(value: number) {
  const colorRange = [
    theme.colors.green["100"],
    theme.colors.green["300"],
    theme.colors.yellow["400"],
    theme.colors.orange["500"],
    theme.colors.red["700"],
  ].map((c) => tinycolor(c))

  value = Math.max(value, 0)
  value = Math.min(value, 1)

  const step = colorRange.length - 1
  const pos = value * step
  const floor = Math.floor(pos)
  const ceil = Math.ceil(pos)

  const color = tinycolor(colorRange[floor])
    .mix(tinycolor(colorRange[ceil]), (pos - floor) * 100)
    .toHexString()

  return color
}

/**
 * The width for the edge with given back pressure value.
 *
 * @param value The back pressure rate, between 0 and 100.
 */
export function backPressureWidth(value: number, scale: number) {
  value = Math.max(value, 0)
  value = Math.min(value, 1)

  return scale * value + 2
}

export function epochToUnixMillis(epoch: number) {
  // UNIX_RISINGWAVE_DATE_SEC
  return 1617235200000 + epoch / 65536
}

export function latencyToColor(latency_ms: number, baseColor: string) {
  const LOWER = 10000 // 10s
  const UPPER = 300000 // 5min

  const colorRange = [
    baseColor,
    theme.colors.yellow["200"],
    theme.colors.orange["300"],
    theme.colors.red["400"],
  ].map((c) => tinycolor(c))

  if (latency_ms <= LOWER) {
    return baseColor
  }

  if (latency_ms >= UPPER) {
    return theme.colors.red["400"]
  }

  // Map log(latency) to [0,1] range between 10s and 5min
  const minLog = Math.log(LOWER)
  const maxLog = Math.log(UPPER)
  const latencyLog = Math.log(latency_ms)
  const normalizedPos = (latencyLog - minLog) / (maxLog - minLog)

  // Map to color range index
  const step = colorRange.length - 1
  const pos = normalizedPos * step
  const floor = Math.floor(pos)
  const ceil = Math.ceil(pos)

  // Interpolate between colors
  const color = tinycolor(colorRange[floor])
    .mix(tinycolor(colorRange[ceil]), (pos - floor) * 100)
    .toHexString()

  return color
}

```

### Core Architecture Module: `dashboard/components/utils/icons.tsx`
```
/*
 * Copyright 2025 RisingWave Labs
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

export function IconServer() {
  return <i className="bi bi-server"></i>
}

export function IconArrowRightCircle() {
  return <i className="bi bi-arrow-right-circle"></i>
}

export function IconArrowRightCircleFill() {
  return <i className="bi bi-arrow-right-circle-fill"></i>
}

export function IconBoxArrowUpRight() {
  return <i className="bi bi-box-arrow-up-right"></i>
}

```

### Core Architecture Module: `dashboard/components/utils/stroke-icons.tsx`
```
/*
 * Copyright 2025 RisingWave Labs
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

/**
 * Shared outline icons for the dashboard UI, following the design
 * language: minimal geometric outline icons on a 24px viewBox with a
 * 1.5px stroke, rendered in currentColor so they inherit the semantic
 * text tier of their parent.
 */

import { ReactNode } from "react"

export type IconProps = { size?: number }

export function StrokeIcon({
  size = 16,
  children,
}: IconProps & { children: ReactNode }) {
  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      strokeWidth={1.5}
      strokeLinecap="round"
      strokeLinejoin="round"
      aria-hidden="true"
    >
      {children}
    </svg>
  )
}

export function IconServer({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <rect width="20" height="8" x="2" y="2" rx="2" ry="2" />
      <rect width="20" height="8" x="2" y="14" rx="2" ry="2" />
      <line x1="6" x2="6.01" y1="6" y2="6" />
      <line x1="6" x2="6.01" y1="18" y2="18" />
    </StrokeIcon>
  )
}

export function IconArrowDownToLine({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M12 17V3" />
      <path d="m6 11 6 6 6-6" />
      <path d="M19 21H5" />
    </StrokeIcon>
  )
}

export function IconTable({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M9 3H5a2 2 0 0 0-2 2v4m6-6h10a2 2 0 0 1 2 2v4M9 3v18m0 0h10a2 2 0 0 0 2-2V9M9 21H5a2 2 0 0 1-2-2V9m0 0h18" />
    </StrokeIcon>
  )
}

export function IconLayers({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="m12.83 2.18a2 2 0 0 0-1.66 0L2.6 6.08a1 1 0 0 0 0 1.83l8.58 3.91a2 2 0 0 0 1.66 0l8.58-3.9a1 1 0 0 0 0-1.83Z" />
      <path d="m22 17.65-9.17 4.16a2 2 0 0 1-1.66 0L2 17.65" />
      <path d="m22 12.65-9.17 4.16a2 2 0 0 1-1.66 0L2 12.65" />
    </StrokeIcon>
  )
}

export function IconListTree({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M21 12h-8" />
      <path d="M21 6H8" />
      <path d="M21 18h-8" />
      <path d="M3 6v4c0 1.1.9 2 2 2h3" />
      <path d="M3 10v6c0 1.1.9 2 2 2h3" />
    </StrokeIcon>
  )
}

export function IconDatabase({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <ellipse cx="12" cy="5" rx="9" ry="3" />
      <path d="M3 5V19A9 3 0 0 0 21 19V5" />
      <path d="M3 12A9 3 0 0 0 21 12" />
    </StrokeIcon>
  )
}

export function IconArrowUpFromLine({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="m18 9-6-6-6 6" />
      <path d="M12 3v14" />
      <path d="M5 21h14" />
    </StrokeIcon>
  )
}

export function IconEye({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0" />
      <circle cx="12" cy="12" r="3" />
    </StrokeIcon>
  )
}

export function IconRss({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M4 11a9 9 0 0 1 9 9" />
      <path d="M4 4a16 16 0 0 1 16 16" />
      <circle cx="5" cy="19" r="1" />
    </StrokeIcon>
  )
}

export function IconSquareFunction({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <rect width="18" height="18" x="3" y="3" rx="2" ry="2" />
      <path d="M9 17c2 0 2.8-1 2.8-2.8V10c0-2 1-3.3 3.2-3" />
      <path d="M9 11.2h5.7" />
    </StrokeIcon>
  )
}

export function IconWorkflow({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <rect width="8" height="8" x="3" y="3" rx="2" />
      <path d="M7 11v4a2 2 0 0 0 2 2h4" />
      <rect width="8" height="8" x="13" y="13" rx="2" />
    </StrokeIcon>
  )
}

export function IconGitBranch({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <line x1="6" x2="6" y1="3" y2="15" />
      <circle cx="18" cy="6" r="3" />
      <circle cx="6" cy="18" r="3" />
      <path d="M18 9a9 9 0 0 1-9 9" />
    </StrokeIcon>
  )
}

export function IconListChecks({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="m3 17 2 2 4-4" />
      <path d="m3 7 2 2 4-4" />
      <path d="M13 6h8" />
      <path d="M13 12h8" />
      <path d="M13 18h8" />
    </StrokeIcon>
  )
}

export function IconNetwork({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <rect x="16" y="16" width="6" height="6" rx="1" />
      <rect x="2" y="16" width="6" height="6" rx="1" />
      <rect x="9" y="2" width="6" height="6" rx="1" />
      <path d="M5 16v-3a1 1 0 0 1 1-1h12a1 1 0 0 1 1 1v3" />
      <path d="M12 12V8" />
    </StrokeIcon>
  )
}

export function IconHourglass({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M5 22h14" />
      <path d="M5 2h14" />
      <path d="M17 22v-4.172a2 2 0 0 0-.586-1.414L12 12l-4.414 4.414A2 2 0 0 0 7 17.828V22" />
      <path d="M7 2v4.172a2 2 0 0 0 .586 1.414L12 12l4.414-4.414A2 2 0 0 0 17 6.172V2" />
    </StrokeIcon>
  )
}

export function IconMemoryStick({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M6 19v-3" />
      <path d="M10 19v-3" />
      <path d="M14 19v-3" />
      <path d="M18 19v-3" />
      <path d="M8 11V9" />
      <path d="M16 11V9" />
      <path d="M12 11V9" />
      <path d="M2 15h20" />
      <path d="M2 7a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v1.1a2 2 0 0 0 0 3.837V17a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2v-5.1a2 2 0 0 0 0-3.837Z" />
    </StrokeIcon>
  )
}

export function IconActivity({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <polyline points="22 12 18 12 15 21 9 3 6 12 2 12" />
    </StrokeIcon>
  )
}

export function IconRoute({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <circle cx="6" cy="19" r="3" />
      <path d="M9 19h8.5a3.5 3.5 0 0 0 0-7h-11a3.5 3.5 0 0 1 0-7H15" />
      <circle cx="18" cy="5" r="3" />
    </StrokeIcon>
  )
}

export function IconSettings({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z" />
      <circle cx="12" cy="12" r="3" />
    </StrokeIcon>
  )
}

export function IconArrowUpRight({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M7 7h10v10" />
      <path d="M7 17 17 7" />
    </StrokeIcon>
  )
}

export function IconBookOpen({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M12 7v14" />
      <path d="M3 18a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h5a4 4 0 0 1 4 4 4 4 0 0 1 4-4h5a1 1 0 0 1 1 1v13a1 1 0 0 1-1 1h-6a3 3 0 0 0-3 3 3 3 0 0 0-3-3z" />
    </StrokeIcon>
  )
}

export function IconRefresh({ size }: IconProps) {
  return (
    <StrokeIcon size={size}>
      <path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8" />
      <path d="M21 3v5h-5" />
      <path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16" />
      <path d="M8 16H3v5" />
    </StrokeIcon>
  )
}

```

### Core Architecture Module: `dashboard/hook/useErrorToast.ts`
```
/*
 * Copyright 2024 RisingWave Labs
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import { AlertStatus, useToast } from "@chakra-ui/react"
import { useCallback } from "react"

export default function useErrorToast() {
  const toast = useToast()

  return useCallback(
    (e: any, status: AlertStatus = "error") => {
      let title: string
      let description: string | undefined

      if (e instanceof Error) {
        title = e.message
        description = e.cause?.toString()
      } else {
        title = e.toString()
      }

      toast({
        title,
        description,
        status,
        duration: 5000,
        isClosable: true,
      })
    },
    [toast]
  )
}

```

### Core Architecture Module: `dashboard/lib/util.js`
```
/*
 * Copyright 2022 RisingWave Labs
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

export function iter(n, step) {
  for (let i = 0; i < n; ++i) {
    step(i)
  }
}

export function newNumberArray(length) {
  let rtn = []
  iter(length, () => {
    rtn.push(0)
  })
  return rtn
}

export function newMatrix(n) {
  let rtn = []
  iter(n, () => {
    rtn.push([])
  })
  return rtn
}

```

### Core Architecture Module: `dashboard/lib/utils/timeUtils.ts`
```
/*
 * Copyright 2025 RisingWave Labs
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

/**
 * Parse a duration string (e.g., "1h", "30m", "2d") and return the duration in seconds
 */
export function parseDuration(durationStr: string): number {
  const match = durationStr.match(/^(\d+)([smhd])$/)
  if (!match) {
    throw new Error(
      'Invalid duration format. Use format like "30s", "5m", "2h", "1d"'
    )
  }

  const value = parseInt(match[1])
  const unit = match[2]

  switch (unit) {
    case "s":
      return value
    case "m":
      return value * 60
    case "h":
      return value * 60 * 60
    case "d":
      return value * 60 * 60 * 24
    default:
      throw new Error("Invalid time unit. Use s, m, h, or d")
  }
}

/**
 * Convert a timestamp and timezone to unix epoch time in seconds
 */
export function parseTimestampToUnixEpoch(
  timestamp: string,
  timezone: string = Intl.DateTimeFormat().resolvedOptions().timeZone
): number {
  try {
    // Create a date object from the timestamp string
    const date = new Date(timestamp)

    if (isNaN(date.getTime())) {
      throw new Error("Invalid timestamp format")
    }

    // Convert to unix epoch time (seconds)
    return Math.floor(date.getTime() / 1000)
  } catch (error) {
    throw new Error("Invalid timestamp format")
  }
}

/**
 * Get current time in system timezone as ISO string
 */
export function getCurrentTimeInSystemTimezone(): string {
  const now = new Date()
  const timeZone = Intl.DateTimeFormat().resolvedOptions().timeZone

  // Format the date in the system timezone
  const formatter = new Intl.DateTimeFormat("en-CA", {
    year: "numeric",
    month: "2-digit",
    day: "2-digit",
    hour: "2-digit",
    minute: "2-digit",
    second: "2-digit",
    timeZone: timeZone,
    hour12: false,
  })

  const formatted = formatter.formatToParts(now)
  const datePart =
    formatted.find((part) => part.type === "year")?.value +
    "-" +
    formatted.find((part) => part.type === "month")?.value +
    "-" +
    formatted.find((part) => part.type === "day")?.value
  const timePart =
    formatted.find((part) => part.type === "hour")?.value +
    ":" +
    formatted.find((part) => part.type === "minute")?.value +
    ":" +
    formatted.find((part) => part.type === "second")?.value

  return `${datePart}T${timePart}`
}

/**
 * Format a unix epoch time to a readable string
 */
export function formatUnixEpoch(unixEpoch: number): string {
  return new Date(unixEpoch * 1000).toISOString()
}

```

### Core Architecture Module: `java/connector-node/python-client/pyspark-util.py`
```
# Copyright 2023 RisingWave Labs
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

import argparse
import json
from pyspark.sql import SparkSession, Row


def init_iceberg_spark():
    return (
        SparkSession.builder.master("local")
        .config(
            "spark.jars.packages",
            "org.apache.iceberg:iceberg-spark-runtime-3.2_2.12:1.0.0,org.apache.hadoop:hadoop-aws:3.3.2",
        )
        .config("spark.sql.catalog.demo", "org.apache.iceberg.spark.SparkCatalog")
        .config("spark.sql.catalog.demo.type", "hadoop")
        .config("spark.sql.catalog.demo.warehouse", "s3a://bucket/")
        .config(
            "spark.sql.catalog.demo.hadoop.fs.s3a.endpoint", "http://127.0.0.1:9000"
        )
        .config("spark.sql.catalog.demo.hadoop.fs.s3a.access.key", "minioadmin")
        .config("spark.sql.catalog.demo.hadoop.fs.s3a.secret.key", "minioadmin")
        .getOrCreate()
    )


def init_deltalake_spark():
    return (
        SparkSession.builder.master("local")
        .config(
            "spark.jars.packages",
            "io.delta:delta-core_2.12:2.2.0,org.apache.hadoop:hadoop-aws:3.3.2",
        )
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config(
            "spark.sql.catalog.spark_catalog",
            "org.apache.spark.sql.delta.catalog.DeltaCatalog",
        )
        .config("spark.hadoop.fs.s3a.endpoint", "http://127.0.0.1:9000")
        .config("spark.hadoop.fs.s3a.access.key", "minioadmin")
        .config("spark.hadoop.fs.s3a.secret.key", "minioadmin")
        .getOrCreate()
    )


def create_iceberg_table():
    spark = init_iceberg_spark()
    spark.sql(
        "create table demo.demo_db.demo_table(id int, name string) TBLPROPERTIES ('format-version'='2');"
    )
    print("Table demo.demo_db.demo_table(id int, name string) created")


def drop_iceberg_table():
    spark = init_iceberg_spark()
    spark.sql("drop table demo.demo_db.demo_table;")
    print("Table demo.demo_db.demo_table dropped")


def read_iceberg_table():
    spark = init_iceberg_spark()
    spark.sql("select * from demo.demo_db.demo_table;").show()


def test_table(input_file, actual_list):
    actual = []
    for row in actual_list:
        actual.append(row.asDict())
    actual = sorted(actual, key=lambda ele: sorted(ele.items()))

    with open(input_file, "r") as file:
        sink_input = json.load(file)
    expected = []
    for batch in sink_input:
        for row in batch:
            expected.append(row["line"])
    expected = sorted(expected, key=lambda ele: sorted(ele.items()))

    if actual == expected:
        print("Test passed")
    else:
        print("Expected:", expected, "\nActual:", actual)
        raise Exception("Test failed")


def test_iceberg_table(input_file):
    spark = init_iceberg_spark()
    list = spark.sql("select * from demo.demo_db.demo_table;").collect()
    test_table(input_file, list)


def test_upsert_iceberg_table(input_file):
    spark = init_iceberg_spark()
    list = spark.sql("select * from demo.demo_db.demo_table;").collect()
    actual = []
    for row in list:
        actual.append(row.asDict())
    actual = sorted(actual, key=lambda ele: sorted(ele.items()))

    with open(input_file, "r") as file:
        sink_input = json.load(file)

    expected = []
    for batch in sink_input:
        for row in batch:
            match row["op_type"]:
                case 1:
                    expected.append(row["line"])
                case 2:
                    expected.remove(row["line"])
                case 3:
                    expected.append(row["line"])
                case 4:
                    expected.remove(row["line"])
                case _:
                    raise Exception("Unknown op_type")

    expected = sorted(expected, key=lambda ele: sorted(ele.items()))

    if actual == expected:
        print("Test passed")
    else:
        print("Expected:", expected, "\nActual:", actual)
        raise Exception("Test failed")


def read_deltalake_table():
    spark = init_deltalake_spark()
    spark.sql("select * from delta.`s3a://bucket/delta`;").show()


def create_deltalake_table():
    spark = init_deltalake_spark()
    spark.sql(
        "create table IF NOT EXISTS delta.`s3a://bucket/delta`(id int, name string) using delta;"
    )
    print("Table delta.`s3a://bucket/delta`(id int, name string) created")


def delete_deltalake_table_data():
    spark = init_deltalake_spark()
    spark.sql("DELETE FROM delta.`s3a://bucket/delta`")
    print("Table delta.`s3a://bucket/delta` dropped")


def test_deltalake_table(input_file):
    spark = init_deltalake_spark()
    list = spark.sql("select * from delta.`s3a://bucket/delta`;").collect()
    test_table(input_file, list)


if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        formatter_class=argparse.ArgumentDefaultsHelpFormatter
    )
    parser.add_argument(
        "operation", help="operation on table: read, create, drop, test or test_upsert"
    )
    parser.add_argument(
        "--input_file", default="./data/sink_input.json", help="input data to run tests"
    )
    args = parser.parse_args()
    match args.operation:
        case "read_iceberg":
            read_iceberg_table()
        case "create_iceberg":
            create_iceberg_table()
        case "drop_iceberg":
            drop_iceberg_table()
        case "test_iceberg":
            test_iceberg_table(args.input_file)
        case "test_upsert_iceberg":
            test_upsert_iceberg_table(args.input_file)
        case "read_deltalake":
            read_deltalake_table()
        case "create_deltalake":
            create_deltalake_table()
        case "test_deltalake":
            test_deltalake_table(args.input_file)
        case "clean_deltalake":
            delete_deltalake_table_data()
        case _:
            raise Exception("Unknown operation")

```

### Core Architecture Module: `lints/src/utils/format_args_collector.rs`
```
// Copyright 2025 RisingWave Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

//! Copied from `https://github.com/rust-lang/rust-clippy/blob/993d8ae2a7b26ac779fde923b2ce9ce35d7143a8/clippy_lints/src/utils/format_args_collector.rs`

use std::iter::once;
use std::mem;

use clippy_utils::macros::FormatArgsStorage;
use clippy_utils::source::snippet_opt;
use itertools::Itertools;
use rustc_ast::{Crate, Expr, ExprKind, FormatArgs};
use rustc_data_structures::fx::FxHashMap;
use rustc_lexer::{FrontmatterAllowed, TokenKind, tokenize};
use rustc_lint::{EarlyContext, EarlyLintPass};
use rustc_session::impl_lint_pass;
use rustc_span::{Span, hygiene};

/// Populates [`FormatArgsStorage`] with AST [`FormatArgs`] nodes
pub struct FormatArgsCollector {
    format_args: FxHashMap<Span, FormatArgs>,
    storage: FormatArgsStorage,
}

impl FormatArgsCollector {
    pub fn new(storage: FormatArgsStorage) -> Self {
        Self {
            format_args: FxHashMap::default(),
            storage,
        }
    }
}

impl_lint_pass!(FormatArgsCollector => []);

impl EarlyLintPass for FormatArgsCollector {
    fn check_expr(&mut self, cx: &EarlyContext<'_>, expr: &Expr) {
        if let ExprKind::FormatArgs(args) = &expr.kind {
            if has_span_from_proc_macro(cx, args) {
                return;
            }

            self.format_args
                .insert(expr.span.with_parent(None), (**args).clone());
        }
    }

    fn check_crate_post(&mut self, _: &EarlyContext<'_>, _: &Crate) {
        self.storage.set(mem::take(&mut self.format_args));
    }
}

/// Detects if the format string or an argument has its span set by a proc macro to something inside
/// a macro callsite, e.g.
///
/// ```ignore
/// println!(some_proc_macro!("input {}"), a);
/// ```
///
/// Where `some_proc_macro` expands to
///
/// ```ignore
/// println!("output {}", a);
/// ```
///
/// But with the span of `"output {}"` set to the macro input
///
/// ```ignore
/// println!(some_proc_macro!("input {}"), a);
/// //                        ^^^^^^^^^^
/// ```
fn has_span_from_proc_macro(cx: &EarlyContext<'_>, args: &FormatArgs) -> bool {
    let ctxt = args.span.ctxt();

    // `format!("{} {} {c}", "one", "two", c = "three")`
    //                       ^^^^^  ^^^^^      ^^^^^^^
    let argument_span = args
        .arguments
        .explicit_args()
        .iter()
        .map(|argument| hygiene::walk_chain(argument.expr.span, ctxt));

    // `format!("{} {} {c}", "one", "two", c = "three")`
    //                     ^^     ^^     ^^^^^^
    let between_spans = once(args.span)
        .chain(argument_span)
        .tuple_windows()
        .map(|(start, end)| start.between(end));

    for between_span in between_spans {
        let mut seen_comma = false;

        let Some(snippet) = snippet_opt(cx, between_span) else {
            return true;
        };
        for token in tokenize(&snippet, FrontmatterAllowed::No) {
            match token.kind {
                TokenKind::LineComment { .. }
                | TokenKind::BlockComment { .. }
                | TokenKind::Whitespace => {}
                TokenKind::Comma if !seen_comma => seen_comma = true,
                // named arguments, `start_val, name = end_val`
                //                            ^^^^^^^^^ between_span
                TokenKind::Ident | TokenKind::Eq if seen_comma => {}
                // An unexpected token usually indicates that we crossed a macro boundary
                //
                // `println!(some_proc_macro!("input {}"), a)`
                //                                      ^^^ between_span
                // `println!("{}", val!(x))`
                //               ^^^^^^^ between_span
                _ => return true,
            }
        }

        if !seen_comma {
            return true;
        }
    }

    false
}

```

### Core Architecture Module: `lints/src/utils/mod.rs`
```
// Copyright 2025 RisingWave Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

pub mod format_args_collector;
pub mod path;

```

### Core Architecture Module: `lints/src/utils/path.rs`
```
// Copyright 2025 RisingWave Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use clippy_utils::paths::{PathLookup, PathNS};
use rustc_span::Symbol;

pub(crate) fn path(ns: PathNS, path: &str) -> PathLookup {
    let paths = path.split("::").map(Symbol::intern).collect::<Vec<_>>();
    let paths = Box::leak(paths.into_boxed_slice());
    PathLookup::new(ns, paths)
}

/// Define paths that will be used for lookups.
///
/// For debugging, you can print out `path.get(cx)` to see if it's correctly resolved.
macro_rules! def_path_lookup {
    ($name:ident, $ns:ident, $path:literal) => {
        pub static $name: LazyLock<PathLookup> =
            LazyLock::new(|| $crate::utils::path::path(PathNS::$ns, $path));
    };
}
pub(crate) use def_path_lookup;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #26912** (2026-09-02): **fix(frontend): check source privilege for CDC tables**
  *Symptoms*: I hereby agree to the terms of the [RisingWave Labs, Inc. Contributor License Agreement](https://raw.githubusercontent.com/risingwavelabs/risingwave/17af8a747593ebdbfa826691daf75bdab7d14fa0/.github/contributor-license-agreement.txt).  ## What's changed and what's your intention?  `CREATE TABLE ... FROM <cdc_source>` resolved the source catalog without checking whether the current user had `SELECT` privilege on that source. As a result, a user with `CREATE` privilege on the target schema could create and consume a CDC table from a source they were not allowed to read. Table replacement paths used by `ALTER TABLE` had the same gap.  This PR:  - checks `AclMode::Select` on the referenced CDC source before building a new CDC table plan; - applies the same check when rebuilding an existing CDC table for `ALTER TABLE`; - adds a regression test covering rejection without permission, success after `GRANT SELECT`, and rejection of `ALTER TABLE` after `REVOKE SELECT`.  ## Checklist  - [x] I have written necessary rustdoc comments (no new public API). - [x] I have added necessary unit tests and integration tests. - [x] I have added test labels as necessary. - [ ] I have added fuzzing tests or opened an issue to track them. - [ ] My PR contains breaking changes. - [ ] My PR changes performance-critical code, so I will run (micro) benchmarks and present the results. - [ ] I have checked the Release Timeline and Currently Supported Versions to determine which release branches I need to che

- **Issue #25404** (2026-07-04): **bug: BigQuery sink rejects widened numeric destination types for RisingWave NUMERIC columns**
  *Symptoms*: ## Summary  BigQuery sink schema validation rejects a target BigQuery numeric column when the RisingWave source column is `NUMERIC` and the BigQuery side must use higher precision / scale handling.  ## Problem  Users can hit this failure pattern when syncing a RisingWave `NUMERIC` column to BigQuery:  - BigQuery `NUMERIC` supports up to 9 decimal places, so values requiring higher scale cannot fit cleanly. - Switching the BigQuery destination column to a wider numeric type still fails validation with a type mismatch.  Observed error shape:  ```text Data type mismatch for column "...". BigQuery side: "NUMERIC(31, 2)", RisingWave side: "NUMERIC". ```  This makes some BigQuery sink migrations fail even when the destination side is adjusted to a wider compatible numeric representation.  ## Expected Behavior  One of the following should work consistently:  1. RisingWave `NUMERIC` should map cleanly to an appropriate BigQuery numeric type for sink validation. 2. BigQuery sink schema validation should accept compatible destination numeric widening where precision/scale differ but data remains representable. 3. Documentation should clearly state current numeric-type limitations and required workarounds if this behavior is intentional.  ## Impact  - Blocks BigQuery sink migrations for tables with higher-precision numeric columns. - Forces manual schema compromises or prevents using the sink for affected tables.  ## Reproduction  1. Create a RisingWave source relation with a `NUMERIC` 
  **Post-Mortem & Fix Analysis**:
  > This issue has been open for 60 days with no activity.  If you think it is still relevant today, and needs to be done *in the near future*, you can comment to update the status, or just manually remove the `no-issue-activity` label.  You can also confidently close this issue as not planned to keep our backlog clean. Don't worry if you think the issue is still valuable to continue in the future. It's searchable and can be reopened when it's time. 😄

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

### Incident Patch 1: `412e625e` (2026-12-01)
**Commit Message**: fix(cdc): enforce cross-system ordering for CDC keys (#26444)

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -13589,6 +13589,7 @@ dependencies = [
  "moka",
  "mongodb",
  "mysql_async",
+ "mysql_common",
  "nexmark",
  "num-bigint 0.4.6",
  "opendal",
```

**File**: `docs/dev/src/connector/intro.md` (modified, +34/-1)
```diff
@@ -279,4 +279,37 @@ and [#16514](https://github.com/risingwavelabs/risingwave/pull/16514) (Docker ba
 3. Add environment variables you want to use in the `slt` tests in `src/risedevtool/src/risedev_env.rs`.
 4. Write tests according to the style explained in the previous section.
 
-<!-- That's all?? -->
+### CDC primary-key ordering validation
+
+CDC snapshot/stream merging compares primary keys in RisingWave, so upstream snapshot
+ordering must agree with RisingWave ordering. PostgreSQL, MySQL, and SQL Server readers
+reject known incompatible key types or text collations. Unknown types are not rejected
+solely because ordering equivalence has not been established; existing schema and type
+decoding restrictions still apply.
+
+SQL Server alias types are checked using their underlying system type and the column's
+collation. Column names are resolved by SQL Server's catalog collation, so identifier
+case/accent handling agrees with the snapshot query. PostgreSQL matching B-tree indexes
+must provide `ASC NULLS LAST` for every leading primary-key column, either by a forward
+scan of `ASC NULLS LAST` keys or a backward scan of `DESC NULLS FIRST` keys.
+
+For PostgreSQL TEXT/VARCHAR keys, collation identity must match between the query and
+the index, even when different collations have identical sorting behavior. Native libc
+C/POSIX columns keep their collation, so an ordinary primary-key index in a default-C
+database is sufficient. Columns with other locale rules still require explicit C
+ordering and a matching index. Selection is per column, including composite keys;
+existing explicit-C secondary indexes remain usable. The database provider is checked
+before treating its default locale as bytewise (an ICU database's libc locale is not
+its actual ordering).
+
+A CDC table can opt out with `WITH (bypass_pk_order_validation = 'true')` (default:
+`false`). This bypasses primary-key ordering checks, including PostgreSQL's encoding
+and matching-index checks, and logs a warning. PostgreSQL TEXT/VARCHAR snapshot
+expressions still use bytewise ordering: native libc C/POSIX column collations (including
+a database default with those semantics), or explicit `COLLATE pg_catalog."C"` otherwise.
+Connection, schema, and value decoding errors remain errors. The option applies to both serial snapshot readers and
+parallel snapshot split generation/readers.
+
+Bypassing validation does not make incompatible orders equivalent: snapshot/CDC merging
+can produce incorrect results if the upstream key order differs. It also does not make
+previously persisted snapshot positions compatible with a changed ordering contract.
```

**File**: `e2e_test/source_inline/cdc/sql_server/sql_server_cdc.slt.serial` (modified, +5/-1)
```diff
@@ -244,12 +244,16 @@ sleep 5s
 statement ok
 DROP table shared_sqlserver_all_data_types;
 
+# SQL Server uniqueidentifier ordering differs from RisingWave's string ordering.
+# This static UUID fixture tests decoding and snapshot ingestion without concurrent writes;
+# explicitly bypass ordering validation to retain this compatibility coverage.
 statement ok
 CREATE TABLE test_pk_uuid (
     "id" CHARACTER VARYING,
     "NAME" CHARACTER VARYING,
     PRIMARY KEY ("id")
-) from mssql_source table 'mydb.dbo.test_pk_uuid';
+) with (bypass_pk_order_validation = 'true')
+from mssql_source table 'mydb.dbo.test_pk_uuid';
 
 
 statement ok
```

**File**: `e2e_test/source_legacy/cdc/cdc.share_stream.slt` (modified, +61/-0)
```diff
@@ -389,6 +389,20 @@ psql -c "
 CREATE SCHEMA parallelized_cdc;
 CREATE TABLE parallelized_cdc.parallelized_cdc_backfill_test (id INT PRIMARY KEY, name VARCHAR);
 insert into parallelized_cdc.parallelized_cdc_backfill_test values (1,11),(2,22),(3,33),(4,44),(5,55),(6,66),(7,77),(8,88),(9,99),(10,1010),(11,1111),(15,1515);
+CREATE TABLE parallelized_cdc.text_pk_binary_ordering_test (
+    id TEXT COLLATE \"en-x-icu\",
+    seq INT,
+    payload TEXT,
+    PRIMARY KEY (id, seq)
+);
+CREATE INDEX ON parallelized_cdc.text_pk_binary_ordering_test
+    (id COLLATE \"C\", seq);
+INSERT INTO parallelized_cdc.text_pk_binary_ordering_test VALUES
+    ('B', 1, 'uppercase'),
+    ('a', 2, 'lowercase'),
+    ('z', 3, 'ascii'),
+    ('é', 4, 'precomposed'),
+    ('中', 5, 'cjk');
 "
 
 statement ok
@@ -442,6 +456,53 @@ SELECT COUNT(*) FROM pg_parallelized_cdc_backfill_test_table_2
 ----
 23
 
+# A locale-aware PostgreSQL PK order differs from RisingWave's UTF-8 byte order.
+# Serial pagination and parallel split generation/scans must nevertheless use the
+# explicit C/binary contract.
+statement ok
+CREATE TABLE pg_text_pk_binary_ordering_serial (
+    id TEXT,
+    seq INT,
+    payload TEXT,
+    PRIMARY KEY (id, seq)
+)
+WITH (
+    snapshot.batch_size='2'
+)
+FROM pg_source TABLE 'parallelized_cdc.text_pk_binary_ordering_test';
+
+statement ok
+CREATE TABLE pg_text_pk_binary_ordering_parallel (
+    id TEXT,
+    seq INT,
+    payload TEXT,
+    PRIMARY KEY (id, seq)
+)
+WITH (
+    backfill.num_rows_per_split='2',
+    backfill.parallelism='3',
+    backfill.as_even_splits='false'
+)
+FROM pg_source TABLE 'parallelized_cdc.text_pk_binary_ordering_test';
+
+query TIT retry 15 backoff 1s
+SELECT id, seq, payload FROM pg_text_pk_binary_ordering_serial ORDER BY id, seq;
+----
+B 1 uppercase
+a 2 lowercase
+z 3 ascii
+é 4 precomposed
+中 5 cjk
+
+query TIT retry 15 backoff 1s
+SELECT id, seq, payload FROM pg_text_pk_binary_ordering_parallel ORDER BY id, seq;
+----
+B 1 uppercase
+a 2 lowercase
+z 3 ascii
+é 4 precomposed
+中 5 cjk
+
 # test postgres backfill data types
 statement ok
 CREATE TABLE IF NOT EXISTS postgres_all_types(
```

**File**: `src/common/src/util/sort_util.rs` (modified, +30/-1)
```diff
@@ -625,7 +625,36 @@ mod tests {
     use super::*;
     use crate::array::{ListValue, StructValue};
     use crate::row::OwnedRow;
-    use crate::types::{DataType, Datum, ScalarImpl, StructType};
+    use crate::types::{DataType, Datum, ScalarImpl, ScalarRefImpl, StructType};
+
+    #[test]
+    fn test_varchar_comparison_is_utf8_binary() {
+        let values = ["", "A", "a", "aa", "z", "é", "中", "😀"];
+        for pair in values.windows(2) {
+            let lhs = Some(ScalarRefImpl::Utf8(pair[0]));
+            let rhs = Some(ScalarRefImpl::Utf8(pair[1]));
+            assert_eq!(
+                cmp_datum(lhs, rhs, OrderType::ascending()),
+                pair[0].as_bytes().cmp(pair[1].as_bytes())
+            );
+            assert_eq!(
+                cmp_datum(lhs, rhs, OrderType::descending()),
+                pair[0].as_bytes().cmp(pair[1].as_bytes()).reverse()
+            );
+        }
+
+        // Canonically equivalent Unicode strings remain distinct under the C/binary contract.
+        let decomposed = "e\u{301}";
+        let precomposed = "é";
+        assert_eq!(
+            cmp_datum(
+                Some(ScalarRefImpl::Utf8(decomposed)),
+                Some(ScalarRefImpl::Utf8(precomposed)),
+                OrderType::ascending(),
+            ),
+            decomposed.as_bytes().cmp(precomposed.as_bytes())
+        );
+    }
 
     #[test]
     fn test_order_type() {
```

**File**: `src/connector/Cargo.toml` (modified, +1/-0)
```diff
@@ -231,6 +231,7 @@ lance = { workspace = true }
 lance-table = { workspace = true }
 lancedb = { workspace = true }
 mysql_async = { workspace = true, features = ["binlog"] }
+mysql_common = { version = "0.37", default-features = false }
 paste = "1"
 pretty_assertions = "1"
 proc-macro2 = "1.0"
```

**File**: `src/connector/src/source/cdc/external/mod.rs` (modified, +34/-0)
```diff
@@ -310,6 +310,11 @@ pub enum ExternalTableReaderImpl {
 pub struct ExternalTableConfig {
     pub connector: String,
 
+    /// Skip CDC primary-key ordering validation, accepting possible snapshot/CDC inconsistencies.
+    /// This does not change snapshot ordering expressions or relax type decoding.
+    #[serde(default, deserialize_with = "crate::deserialize_bool_from_string")]
+    pub bypass_pk_order_validation: bool,
+
     #[serde(rename = "hostname")]
     pub host: String,
     pub port: String,
@@ -360,6 +365,10 @@ impl ExternalTableConfig {
             LocalSecretManager::global().fill_secrets(connect_properties, secret_refs)?;
         let json_value = serde_json::to_value(options_with_secret)?;
         let config = serde_json::from_value::<ExternalTableConfig>(json_value)?;
+        if config.bypass_pk_order_validation {
+            tracing::warn!(connector = %config.connector, table = %config.table,
+                "CDC primary-key ordering validation is bypassed; snapshot/CDC ordering may be inconsistent");
+        }
         Ok(config)
     }
 
@@ -655,4 +664,29 @@ mod tests {
         assert_eq!(serde_json::to_string(&offset).unwrap(), json);
         assert_eq!(serde_json::from_str::<CdcOffset>(json).unwrap(), offset);
     }
+
+    #[test]
+    fn test_bypass_pk_order_validation_config() {
+        // Connection properties arrive from persisted CDC table descriptors as strings.
+        let mut properties = serde_json::json!({
+            "connector": "postgres-cdc", "hostname": "localhost", "port": "5432",
+            "username": "user", "password": "", "database.name": "db", "table.name": "t"
+        });
+        assert!(
+            !serde_json::from_value::<ExternalTableConfig>(properties.clone())
+                .unwrap()
+                .bypass_pk_order_validation
+        );
+        for (value, expected) in [("true", true), ("false", false), ("TRUE", true)] {
+            properties["bypass_pk_order_validation"] = value.into();
+            assert_eq!(
+                serde_json::from_value::<ExternalTableConfig>(properties.clone())
+                    .unwrap()
+                    .bypass_pk_order_validation,
+                expected
+            );
+        }
+        properties["bypass_pk_order_validation"] = "typo".into();
+        assert!(serde_json::from_value::<ExternalTableConfig>(properties).is_err());
+    }
 }
```

**File**: `src/connector/src/source/cdc/external/mysql.rs` (modified, +301/-23)
```diff
@@ -498,17 +498,17 @@ fn mysql_type_is_unsigned_bigint(col_type: &ColumnType) -> bool {
 }
 
 fn pk_column_comparisons_from_infos(
-    pk_infos: &[(String, ColumnType)],
+    pk_infos: &[MySqlPkInfo],
     pk_names: &[String],
 ) -> ConnectorResult<Vec<CdcKeyComparison>> {
     pk_names
         .iter()
         .map(|pk_name| {
             pk_infos
                 .iter()
-                .find(|(name, _)| name.eq_ignore_ascii_case(pk_name))
-                .map(|(_, col_type)| {
-                    if mysql_type_is_unsigned_bigint(col_type) {
+                .find(|info| info.column_name.eq_ignore_ascii_case(pk_name))
+                .map(|info| {
+                    if mysql_type_is_unsigned_bigint(&info.column_type) {
                         CdcKeyComparison::UnsignedInt64
                     } else {
                         CdcKeyComparison::Native
@@ -624,11 +624,24 @@ pub struct MysqlExternalTableReader {
     pk_indices: Vec<usize>,
     field_names: String,
     pool: mysql_async::Pool,
-    upstream_mysql_pk_infos: Vec<(String, ColumnType)>, // (column_name, column_type)
+    upstream_mysql_pk_infos: Vec<MySqlPkInfo>,
     mysql_version: (u8, u8),
     is_mariadb: bool,
 }
 
+#[derive(Debug)]
+struct MySqlPkInfo {
+    column_name: String,
+    column_type: ColumnType,
+    text_ordering: Option<MySqlTextOrdering>,
+}
+
+#[derive(Debug)]
+struct MySqlTextOrdering {
+    character_set_name: String,
+    collation_name: String,
+}
+
 impl ExternalTableReader for MysqlExternalTableReader {
     async fn current_cdc_offset(&self) -> ConnectorResult<CdcOffset> {
         let mut conn = self.pool.get_conn().await?;
@@ -741,6 +754,9 @@ impl MysqlExternalTableReader {
         Self::validate_upstream_pk_columns(&upstream_mysql_pk_infos, &rw_schema, &pk_indices)?;
         // Get MySQL version
         let (major_version, minor_version, is_mariadb) = Self::get_mysql_version(&pool).await?;
+        if !config.bypass_pk_order_validation {
+            Self::validate_pk_ordering(&upstream_mysql_pk_infos, is_mariadb)?;
+        }
         let mysql_version = (major_version, minor_version);
         tracing::info!(
             "MySQL version detected: {}.{} (is_mariadb={})",
@@ -782,11 +798,11 @@ impl MysqlExternalTableReader {
         pool: &mysql_async::Pool,
         database: &str,
         table: &str,
-    ) -> ConnectorResult<Vec<(String, ColumnType)>> {
+    ) -> ConnectorResult<Vec<MySqlPkInfo>> {
         let mut conn = pool.get_conn().await?;
 
         // Query primary key columns and their data types.
-        let sql = "SELECT s.COLUMN_NAME, c.COLUMN_TYPE
+        let sql = "SELECT s.COLUMN_NAME, c.COLUMN_TYPE, c.CHARACTER_SET_NAME, c.COLLATION_NAME
             FROM INFORMATION_SCHEMA.STATISTICS AS s
             JOIN INFORMATION_SCHEMA.COLUMNS AS c
               ON c.TABLE_SCHEMA = s.TABLE_SCHEMA
@@ -799,22 +815,18 @@ impl MysqlExternalTableReader {
 
         let rs: Vec<mysql_async::Row> = conn.exec(sql, (database, table)).await?;
 
-        let mut column_infos = Vec::new();
-        for row in &rs {
-            let column_name: String = row.get(0).unwrap();
-            let column_type: String = row.get(1).unwrap();
-            let column_type =
-                type_name_to_mysql_type(&column_type).unwrap_or(ColumnType::Unknown(column_type));
-            column_infos.push((column_name, column_type));
-        }
+        let column_infos = rs
+            .into_iter()
+            .map(Self::decode_pk_info)
+            .collect::<ConnectorResult<Vec<_>>>()?;
 
         drop(conn);
 
         Ok(column_infos)
     }
 
     fn validate_upstream_pk_columns(
-        upstream_pk_infos: &[(String, ColumnType)],
+        upstream_pk_infos: &[MySqlPkInfo],
         rw_schema: &Schema,
         pk_indices: &[usize],
     ) -> ConnectorResult<()> {
@@ -824,7 +836,7 @@ impl MysqlExternalTableReader {
             .collect_vec();
         let upstream_pk_names = upstream_pk_infos
             .iter()
-            .map(|(name, _)| name.as_str())
+            .map(|info| info.column_name.as_str())
             .collect_vec();
 
         if upstream_pk_names.is_empty() {
@@ -852,6 +864,119 @@ impl MysqlExternalTableReader {
         Ok(())
     }
 
+    fn decode_pk_info(row: mysql_async::Row) -> ConnectorResult<MySqlPkInfo> {
+        // The catalog returns SQL NULL for charset/collation on non-character keys.
+        // Row::get::<String> panics on SQL NULL; its outer Option only means a missing cell.
+        let (column_name, column_type, character_set_name, collation_name): (
+            String,
+            String,
+            Option<String>,
+            Option<String>,
+        ) = mysql_async::from_row_opt(row)
+            .context("failed to decode MySQL primary-key catalog metadata")?;
+        let column_type =
+            type_name_to_mysql_type(&column_type).unwrap_or(ColumnType::Unknown(column_type));
+        let text_ordering = match (character_set_name, collation_n
```

---

### Incident Patch 2: `a5e11642` (2026-12-01)
**Commit Message**: fix(dev-tools): make cargo dylint and cargo hakari work again (#28205)

**File**: `.config/hakari.toml` (modified, +3/-3)
```diff
@@ -35,11 +35,11 @@ workspace-members = [
 third-party = [
     { name = "opendal" },
     # For some reasons, tikv-jemalloc-sys would be compiled twice if being added into `workspace-hack`
-    { name = "tikv-jemalloc-sys", git = "https://github.com/risingwavelabs/jemallocator.git", rev = "64a2d9" },
-    { name = "tikv-jemallocator", git = "https://github.com/risingwavelabs/jemallocator.git", rev = "64a2d9" },
+    { name = "tikv-jemalloc-sys", git = "https://github.com/risingwavelabs/jemallocator.git", rev = "64a2d988d687a94cd859855e19241cd8b0705466" },
+    { name = "tikv-jemallocator", git = "https://github.com/risingwavelabs/jemallocator.git", rev = "64a2d988d687a94cd859855e19241cd8b0705466" },
     # These are solely dev-dependencies. Unifying them may slow down build.
     { name = "criterion" },
     { name = "console" },
     { name = "similar" },
-    { name = "deltalake", git = "https://github.com/risingwavelabs/delta-rs", rev = "5c2dccd4640490202ffe98adbd13b09cef8e007b" },
+    { name = "deltalake" },
 ]
```

**File**: `lints/Cargo.toml` (modified, +3/-0)
```diff
@@ -4,6 +4,9 @@ version = "0.1.0"
 edition = "2024"
 publish = false
 
+# Keep the lint crate independent, including in worktrees nested in another checkout.
+[workspace]
+
 [package.metadata.rust-analyzer]
 rustc_private = true
 
```

---

### Incident Patch 3: `8573cb8c` (2026-12-01)
**Commit Message**: fix(meta): register heartbeats before publishing compaction assignments (#27745)

**File**: `src/meta/Cargo.toml` (modified, +1/-0)
```diff
@@ -10,6 +10,7 @@ repository = { workspace = true }
 [features]
 test = ["risingwave_hummock_sdk/test"]
 failpoints = ["fail/failpoints"]
+sync_point = ["sync-point/sync_point"]
 
 [dependencies]
 anyhow = "1"
```

**File**: `src/meta/src/hummock/manager/compaction/mod.rs` (modified, +7/-4)
```diff
@@ -618,8 +618,15 @@ impl HummockManager {
                 compact_task_assignment
             )?;
         }
+        // Publish heartbeat tracking before cancellation can observe the committed assignments.
+        // Register only after commit succeeds, using the same lock order as task reporting.
+        for compact_task in &pick_tasks {
+            self.compactor_manager
+                .initiate_task_heartbeat(compact_task.clone());
+        }
         drop(compaction_guard);
         if !pick_tasks.is_empty() {
+            sync_point::sync_point!("COMPACTION_ASSIGNMENT_PUBLISHED");
             self.metrics
                 .compact_task_batch_count
                 .with_label_values(&["batch_get_compact_task"])
@@ -629,10 +636,6 @@ impl HummockManager {
         for compact_task in &mut pick_tasks {
             let compaction_group_id = compact_task.compaction_group_id;
 
-            // Initiate heartbeat for the task to track its progress.
-            self.compactor_manager
-                .initiate_task_heartbeat(compact_task.clone());
-
             // this task has been finished.
             compact_task.task_status = TaskStatus::Pending;
             let compact_task_statistics = statistics_compact_task(compact_task);
```

**File**: `src/meta/src/hummock/manager/tests.rs` (modified, +69/-0)
```diff
@@ -1461,6 +1461,75 @@ async fn test_manual_l0_compaction_rejects_pending_middle_sublevel() {
     }
 }
 
+#[cfg(feature = "sync_point")]
+#[tokio::test]
+async fn test_cancel_compaction_between_assignment_and_heartbeat() {
+    let (_, manager, _, worker_id) = setup_compute_env(80).await;
+    let client = MockHummockMetaClient::new(manager.clone(), worker_id as _);
+    let group_id = StaticCompactionGroupId::StateDefault;
+    register_table_ids_to_compaction_group(&manager, &[1], group_id).await;
+
+    let sst_id = get_sst_ids(&manager, 1).await[0];
+    let epoch = test_epoch(1);
+    let sst = SstableInfoInner {
+        min_epoch: epoch,
+        max_epoch: epoch,
+        ..gen_sstable_info_impl(sst_id, vec![1], epoch)
+    };
+    client
+        .commit_epoch(
+            epoch,
+            SyncResult {
+                uncommitted_ssts: vec![LocalSstableInfo::for_test(sst.into())],
+                ..Default::default()
+            },
+        )
+        .await
+        .unwrap();
+
+    let (pause, reached, resume) = sync_point::Pause::at("COMPACTION_ASSIGNMENT_PUBLISHED");
+    let select = pause.scope(manager.manual_get_compact_task(
+        worker_id,
+        group_id,
+        ManualCompactionOption {
+            level: 0,
+            sst_ids: vec![sst_id.into()],
+            ..Default::default()
+        },
+    ));
+    let cancel = async {
+        reached
+            .await
+            .expect("selection did not publish an assignment");
+        let (_, assignments) = manager.list_compaction_status().await;
+        let [assignment] = assignments.as_slice() else {
+            panic!("expected one published assignment");
+        };
+        let task_id = assignment.compact_task.as_ref().unwrap().task_id;
+        assert!(
+            manager
+                .cancel_compact_task(task_id, TaskStatus::ManualCanceled)
+                .await
+                .unwrap()
+        );
+        resume.send(()).unwrap();
+        task_id
+    };
+
+    let (selected, cancelled_task_id) =
+        Box::pin(tokio::time::timeout(Duration::from_secs(10), async {
+            tokio::join!(select, cancel)
+        }))
+        .await
+        .expect("selection and cancellation did not finish");
+    assert_eq!(selected.unwrap().unwrap().task_id, cancelled_task_id);
+    assert_eq!(manager.get_assigned_compact_task_num().await, 0);
+    assert!(
+        manager.compactor_manager.get_progress().is_empty(),
+        "cancelled task regained a heartbeat"
+    );
+}
+
 #[tokio::test]
 async fn test_trigger_manual_compaction() {
     let (_, hummock_manager, _, worker_id) = setup_compute_env(80).await;
```

**File**: `src/utils/sync-point/src/lib.rs` (modified, +10/-0)
```diff
@@ -19,6 +19,12 @@ use std::time::Duration;
 
 use futures_util::future::{BoxFuture, FutureExt};
 
+#[cfg(feature = "sync_point")]
+mod pause;
+
+#[cfg(feature = "sync_point")]
+pub use pause::Pause;
+
 #[derive(thiserror::Error, Debug)]
 pub enum Error {
     #[error("Wait for signal {0} timeout")]
@@ -108,6 +114,10 @@ pub fn remove_action(sync_point: SyncPoint) {
 
 /// Mark a sync point.
 pub async fn on(sync_point: SyncPoint) {
+    #[cfg(feature = "sync_point")]
+    if pause::on(sync_point).await {
+        return;
+    }
     if let Some(sync_facility) = SYNC_FACILITY.get() {
         sync_facility.on(sync_point).await;
     }
```

**File**: `src/utils/sync-point/src/pause.rs` (added, +134/-0)
```diff
@@ -0,0 +1,134 @@
+// Copyright 2026 RisingWave Labs
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+use std::cell::RefCell;
+use std::future::Future;
+
+use tokio::sync::oneshot;
+
+use crate::SyncPoint;
+
+tokio::task_local! {
+    static PAUSE: RefCell<Option<Pause>>;
+}
+
+/// Pauses a scoped future once at the named sync point.
+pub struct Pause {
+    point: SyncPoint,
+    reached: oneshot::Sender<()>,
+    resume: oneshot::Receiver<()>,
+}
+
+impl Pause {
+    /// Returns the pause and the handles used to wait for its arrival and resume it.
+    /// Dropping the resume sender also releases the pause.
+    pub fn at(point: SyncPoint) -> (Self, oneshot::Receiver<()>, oneshot::Sender<()>) {
+        let (reached, wait_reached) = oneshot::channel();
+        let (release, resume) = oneshot::channel();
+        (
+            Self {
+                point,
+                reached,
+                resume,
+            },
+            wait_reached,
+            release,
+        )
+    }
+
+    /// Uses this pause in place of the global registry while polling the future.
+    /// Independently spawned tasks require their own scope.
+    pub async fn scope<F: Future>(self, future: F) -> F::Output {
+        PAUSE.scope(RefCell::new(Some(self)), future).await
+    }
+}
+
+/// Returns whether the point was reached within a pause scope.
+pub(super) async fn on(point: SyncPoint) -> bool {
+    let Ok(pause) = PAUSE.try_with(|slot| {
+        let mut slot = slot.borrow_mut();
+        if slot.as_ref().is_some_and(|pause| pause.point == point) {
+            slot.take()
+        } else {
+            None
+        }
+    }) else {
+        return false;
+    };
+
+    if let Some(Pause {
+        reached, resume, ..
+    }) = pause
+    {
+        let _ = reached.send(());
+        let _ = resume.await;
+    }
+    true
+}
+
+#[cfg(test)]
+mod tests {
+    use std::sync::Arc;
+    use std::sync::atomic::{AtomicBool, Ordering};
+    use std::time::Duration;
+
+    use tokio::time::timeout;
+
+    use super::Pause;
+
+    #[tokio::test]
+    async fn scoped_pauses_are_isolated_and_release_on_drop() {
+        const POINT: &str = "PAUSE_SCOPE_TEST";
+        let legacy_called = Arc::new(AtomicBool::new(false));
+        crate::reset();
+        crate::hook(POINT, {
+            let legacy_called = legacy_called.clone();
+            move || {
+                assert!(!legacy_called.swap(true, Ordering::Relaxed));
+                async {}
+            }
+        });
+
+        let (first, first_reached, resume_first) = Pause::at(POINT);
+        let (second, second_reached, resume_second) = Pause::at(POINT);
+        let first_task = tokio::spawn(first.scope(async {
+            tokio::spawn(crate::on(POINT)).await.unwrap();
+            let mut other = std::pin::pin!(crate::on("OTHER_POINT"));
+            assert!(
+                futures_util::poll!(other.as_mut()).is_ready(),
+                "paused at a different sync point"
+            );
+            crate::on(POINT).await;
+            crate::on(POINT).await;
+        }));
+        let second_task = tokio::spawn(second.scope(crate::on(POINT)));
+
+        timeout(Duration::from_secs(10), async {
+            first_reached.await.unwrap();
+            second_reached.await.unwrap();
+            assert!(legacy_called.load(Ordering::Relaxed));
+
+            resume_first.send(()).unwrap();
+            first_task.await.unwrap();
+            assert!(!second_task.is_finished());
+
+            drop(resume_second);
+            second_task.await.unwrap();
+        })
+        .await
+        .unwrap();
+
+        crate::remove_action(POINT);
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #28205** (2026-12-01): fix(dev-tools): make cargo dylint and cargo hakari work again (@silver-ymz)
- **PR #28204** (2026-12-01): chore: bump main branch version to 3.3.0-alpha (@risingwave-ci)
- **PR #28199** (2026-12-01): chore(deps): update jiff from 0.2.35 to 0.2.46 (@dependabot[bot])
- **PR #28189** (closed): chore(deps): Bump zstd from 0.13.3 to 0.14.4 (@dependabot[bot])
- **PR #28186** (2026-11-26): chore(deps): Bump simd-json from 0.17.0 to 0.18.1 (#27292) (@risingwave-ci)
- **PR #28185** (2026-11-26): chore(deps): Bump simd-json from 0.17.0 to 0.18.1 (#27292) (@risingwave-ci)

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

## X. cdc): enforce cross-system ordering for CDC keys

**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `412e625e`: cdc): enforce cross-system ordering for CDC keys. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "mysql_common",
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `412e625e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
