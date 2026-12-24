# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: risingwavelabs-risingwave-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T05:29:20.706Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T05:29:20.706Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs-risingwave-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source**: github ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Source Version**: `df693257`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T05:29:12.616Z  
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
> **Harvest Timestamp**: 2026-12-24T05:29:12.612Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `risingwavelabs/risingwave`
- **Description**: Event streaming platform for agentic AI. Continuously ingest, transform, and serve event streams in real time, at scale.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9478 stars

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
use rustc_lint::{EarlyContext, EarlyLintPass, impl_lint_pass};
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

### Incident Patch 1: `63704764` (2026-12-23)
**Commit Message**: fix(meta): keep time travel complete after failed or unsaved commits (#28472)

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `src/meta/src/hummock/manager/commit_epoch.rs` (modified, +26/-11)
```diff
@@ -19,6 +19,7 @@ use itertools::Itertools;
 use risingwave_common::bail;
 use risingwave_common::catalog::TableId;
 use risingwave_common::config::meta::default::compaction_config;
+use risingwave_common::system_param::reader::SystemParamsRead;
 use risingwave_hummock_sdk::change_log::EpochNewChangeLog;
 use risingwave_hummock_sdk::compaction_group::group_split::split_sst_with_table_ids;
 use risingwave_hummock_sdk::sstable_info::SstableInfo;
@@ -49,6 +50,7 @@ use crate::hummock::time_travel::should_mark_next_time_travel_version_snapshot;
 use crate::hummock::{
     CommittedTableChangeLogProgress, HummockManager, commit_multi_var_with_provided_txn,
 };
+use crate::model::VarTransaction;
 
 pub struct NewTableFragmentInfo {
     pub table_ids: HashSet<TableId>,
@@ -244,9 +246,10 @@ impl HummockManager {
             group_id_to_truncate_tables,
         );
 
+        let mut time_travel_snapshot_interval_counter =
+            VarTransaction::new(&mut versioning.time_travel_snapshot_interval_counter);
         if should_mark_next_time_travel_version_snapshot(&time_travel_delta) {
-            // Unable to invoke mark_next_time_travel_version_snapshot because versioning is already mutable borrowed.
-            versioning.time_travel_snapshot_interval_counter = u64::MAX;
+            *time_travel_snapshot_interval_counter = u64::MAX;
         }
 
         // Apply stats changes.
@@ -285,16 +288,23 @@ impl HummockManager {
             );
             table_metrics.inc_write_throughput(stats_value as u64);
         }
+        let saves_time_travel_metadata = self
+            .env
+            .system_params_reader()
+            .await
+            .time_travel_retention_ms()
+            > 0;
         let mut time_travel_version = None;
-        if versioning.time_travel_snapshot_interval_counter
+        if !saves_time_travel_metadata {
+            // Later versions can't be rebuilt from the last snapshot without the delta of this one.
+            *time_travel_snapshot_interval_counter = u64::MAX;
+        } else if *time_travel_snapshot_interval_counter
             >= self.env.opts.hummock_time_travel_snapshot_interval
         {
-            versioning.time_travel_snapshot_interval_counter = 0;
+            *time_travel_snapshot_interval_counter = 0;
             time_travel_version = Some(version.latest_version());
         } else {
-            versioning.time_travel_snapshot_interval_counter = versioning
-                .time_travel_snapshot_interval_counter
-                .saturating_add(1);
+            *time_travel_snapshot_interval_counter += 1;
         }
         let time_travel_tables_to_commit =
             table_compaction_group_mapping
@@ -313,21 +323,26 @@ impl HummockManager {
             .into_iter()
             .collect();
         let mut txn = self.env.meta_store_ref().conn.begin().await?;
-        let version_snapshot_sst_ids = self
-            .write_time_travel_metadata(
+        let version_snapshot_sst_ids = if saves_time_travel_metadata {
+            self.write_time_travel_metadata(
                 &txn,
                 time_travel_version,
                 time_travel_delta,
                 time_travel_table_ids,
                 &versioning.last_time_travel_snapshot_sst_ids,
                 time_travel_tables_to_commit,
             )
-            .await?;
+            .await?
+        } else {
+            None
+        };
         commit_multi_var_with_provided_txn!(
+            self.meta_store_ref(),
             txn,
             version,
             version_stats,
-            compaction_group_manager_txn
+            compaction_group_manager_txn,
+            time_travel_snapshot_interval_counter
         )?;
         if let Some(version_snapshot_sst_ids) = version_snapshot_sst_ids {
             versioning.last_time_travel_snapshot_sst_ids = version_snapshot_sst_ids;
```

**File**: `src/meta/src/hummock/manager/tests.rs` (modified, +86/-0)
```diff
@@ -4299,6 +4299,92 @@ async fn test_schedule_group_split_with_normalize_disabled() {
     assert_eq!(ranges, vec![(64, 80), (65, 81)]);
 }
 
+/// Time travel finds the SSTs of each saved epoch, also after a commit that got an error or was not
+/// saved.
+#[cfg(feature = "failpoints")]
+#[tokio::test]
+async fn test_failpoints_time_travel_after_interrupted_commit() {
+    use risingwave_meta_model::table;
+    use risingwave_pb::catalog::table::PbTableType;
+    use risingwave_pb::catalog::{PbHandleConflictBehavior, PbTable};
+    use sea_orm::ActiveValue::NotSet;
+    use sea_orm::ConnectionTrait;
+
+    // Each commit adds one SST. The commits of epochs 1 and 3, which would save a whole version and a
+    // delta, are interrupted. The numbers are the SSTs that time travel then finds at epochs 1 to 4.
+    for (fail_point, saved_sst_nums) in [
+        // The meta store does not commit the transaction.
+        (Some("commit_failed"), [0, 1, 1, 2]),
+        // The meta store commits the transaction, but the meta node gets an error.
+        (Some("commit_reply_lost"), [1, 2, 3, 4]),
+        // Time travel is disabled during the commit.
+        (None, [0, 2, 2, 4]),
+    ] {
+        let mut opts = MetaOpts::test(false);
+        opts.hummock_time_travel_snapshot_interval = 100;
+        let (env, hummock_manager, _, worker_id) = setup_compute_env_with_meta_opts(80, opts).await;
+        let conn = &env.meta_store_ref().conn;
+        let table_id = TableId::new(1);
+        let mut table = table::ActiveModel::from(PbTable {
+            id: table_id,
+            table_type: PbTableType::MaterializedView as i32,
+            handle_pk_conflict_behavior: PbHandleConflictBehavior::NoCheck as i32,
+            ..Default::default()
+        });
+        table.fragment_id = NotSet;
+        table::Entity::insert(table).exec(conn).await.unwrap();
+        register_table_ids_to_compaction_group(
+            &hummock_manager,
+            &[table_id],
+            StaticCompactionGroupId::StateDefault,
+        )
+        .await;
+        let meta_client = MockHummockMetaClient::new(hummock_manager.clone(), worker_id as _);
+        let commit = async |epoch| {
+            let sst_ids = get_sst_ids(&hummock_manager, 1).await;
+            let ssts = generate_test_sstables_with_table_id(test_epoch(epoch), table_id, sst_ids);
+            let sync_result = SyncResult {
+                uncommitted_ssts: to_local_sstable_info(&ssts),
+                ..Default::default()
+            };
+            meta_client.commit_epoch(epoch, sync_result).await
+        };
+        let set_retention_ms = async |retention_ms: u64| {
+            env.system_params_manager_impl_ref()
+                .set_param("time_travel_retention_ms", Some(retention_ms.to_string()))
+                .await
+                .unwrap();
+        };
+
+        set_retention_ms(600000).await;
+        for epoch in [1, 3] {
+            // A cancelled transaction may have left another delta with the next version id.
+            conn.execute_unprepared(
+                "INSERT INTO hummock_version_delta
+                     SELECT id + 1, id, 0, 0, trivial_move, full_version_delta
+                     FROM hummock_version_delta ORDER BY id DESC LIMIT 1",
+            )
+            .await
+            .unwrap();
+            match fail_point {
+                Some(fail_point) => fail::cfg(fail_point, "1*return").unwrap(),
+                None => set_retention_ms(0).await,
+            }
+            let is_failed = commit(epoch).await.is_err();
+            assert_eq!(is_failed, fail_point == Some("commit_failed"));
+            set_retention_ms(600000).await;
+            commit(epoch + 1).await.unwrap();
+        }
+
+        let mut found_sst_nums = vec![];
+        for epoch in 1..=4 {
+            let version = hummock_manager.epoch_to_version(epoch, table_id).await;
+            found_sst_nums.push(version.map_or(0, |version| version.get_sst_infos().count()));
+        }
+        assert_eq!(found_sst_nums, saved_sst_nums, "{fail_point:?}");
+    }
+}
+
 #[tokio::test]
 async fn test_time_travel_vacuum_with_cross_database_epoch_order() {
     use risingwave_meta_model::{hummock_epoch_to_version, hummock_time_travel_version};
```

**File**: `src/meta/src/hummock/manager/time_travel.rs` (modified, +0/-10)
```diff
@@ -17,7 +17,6 @@ use std::collections::{HashMap, HashSet, VecDeque};
 use anyhow::anyhow;
 use futures::TryStreamExt;
 use risingwave_common::catalog::TableId;
-use risingwave_common::system_param::reader::SystemParamsRead;
 use risingwave_common::util::epoch::Epoch;
 use risingwave_hummock_sdk::compaction_group::StateTableId;
 use risingwave_hummock_sdk::sstable_info::SstableInfo;
@@ -656,15 +655,6 @@ impl HummockManager {
             .metrics
             .time_travel_write_metadata_latency
             .start_timer();
-        if self
-            .env
-            .system_params_reader()
-            .await
-            .time_travel_retention_ms()
-            == 0
-        {
-            return Ok(None);
-        }
         async fn write_sstable_infos(
             mut sst_infos: impl Iterator<Item = &SstableInfo>,
             txn: &DatabaseTransaction,
```

**File**: `src/meta/src/hummock/manager/transaction.rs` (modified, +41/-1)
```diff
@@ -15,6 +15,7 @@
 use std::collections::{BTreeMap, HashMap, HashSet};
 use std::ops::{Deref, DerefMut};
 use std::sync::Arc;
+use std::time::Duration;
 
 use parking_lot::Mutex;
 use risingwave_common::catalog::TableId;
@@ -27,15 +28,18 @@ use risingwave_hummock_sdk::version::{GroupDelta, HummockVersion, HummockVersion
 use risingwave_hummock_sdk::{
     CompactionGroupId, FrontendHummockVersionDelta, HummockSstableId, HummockVersionId,
 };
+use risingwave_meta_model::hummock_version_delta;
 use risingwave_pb::hummock::{
     CompatibilityVersion, GroupConstruct, HummockVersionDeltas, HummockVersionStats,
     StateTableInfoDelta,
 };
 use risingwave_pb::meta::subscribe_response::{Info, Operation};
-use sea_orm::{ConnectionTrait, EntityTrait};
+use sea_orm::{ConnectionTrait, EntityTrait, TransactionTrait};
+use thiserror_ext::AsReport;
 
 use super::TableCommittedEpochNotifiers;
 use super::gc::change_log_retention::RetainedChangeLogBatch;
+use crate::controller::SqlMetaStore;
 use crate::hummock::model::CompactionGroup;
 use crate::hummock::model::ext::to_table_change_log_meta_store_model;
 use crate::manager::{MetaOpts, NotificationManager};
@@ -384,6 +388,42 @@ where
         }
         Ok(())
     }
+
+    /// Retries until the meta store answers, because no other version can be saved before this is known.
+    async fn is_persisted(&self, meta_store: &SqlMetaStore) -> bool {
+        let delta = match &self.pre_applied_version {
+            Some((_, deltas, _)) if !self.disable_apply_to_txn => {
+                deltas.last().expect("should not be empty")
+            }
+            _ => return false,
+        };
+        loop {
+            match is_version_delta_persisted(meta_store, delta).await {
+                Ok(is_persisted) => return is_persisted,
+                Err(err) => {
+                    tracing::warn!(error = %err.as_report(), version_id = %delta.id, "failed to check whether a version has been persisted, will retry");
+                    tokio::time::sleep(Duration::from_secs(1)).await;
+                }
+            }
+        }
+    }
+}
+
+async fn is_version_delta_persisted(
+    meta_store: &SqlMetaStore,
+    delta: &HummockVersionDelta,
+) -> MetadataModelResult<bool> {
+    // The transaction may still be in progress after its connection has been lost. Reading the row would
+    // not wait for the end of the transaction, but writing it does.
+    let mut txn = meta_store.conn.begin().await?;
+    delta.upsert_in_transaction(&mut txn).await?;
+    txn.rollback().await?;
+
+    let persisted = hummock_version_delta::Entity::find_by_id(delta.id)
+        .one(&meta_store.conn)
+        .await?;
+    // Another delta with this id may be left over from a transaction that was cancelled.
+    Ok(persisted.is_some_and(|m| m.full_version_delta.to_protobuf() == delta.to_protobuf()))
 }
 
 pub(super) struct SingleDeltaTransaction<'a, 'b> {
```

**File**: `src/meta/src/hummock/manager/utils.rs` (modified, +29/-13)
```diff
@@ -19,32 +19,35 @@ macro_rules! commit_multi_var {
     ($meta_store:expr, $($val_txn:expr),*) => {
         {
             async {
-                use crate::model::{MetadataModelError, InMemValTransaction, ValTransaction};
+                use crate::model::MetadataModelError;
                 use sea_orm::TransactionTrait;
                 let mut txn = $meta_store.conn.begin().await.map_err(MetadataModelError::from)?;
-                $(
-                    $val_txn.apply_to_txn(&mut txn).await?;
-                )*
-                txn.commit().await.map_err(MetadataModelError::from)?;
-                $(
-                    $val_txn.commit();
-                )*
-                Result::Ok(())
+                crate::hummock::manager::commit_multi_var_with_provided_txn!($meta_store, txn, $($val_txn),*)
             }.await
         }
     };
 }
 
 macro_rules! commit_multi_var_with_provided_txn {
-    ($txn:expr, $($val_txn:expr),*) => {
+    ($meta_store:expr, $txn:expr, $($val_txn:expr),*) => {
         {
             async {
-                use crate::model::{InMemValTransaction, ValTransaction};
-                use crate::model::MetadataModelError;
+                use crate::model::{InMemValTransaction, MetadataModelError, ValTransaction};
+                use thiserror_ext::AsReport;
                 $(
                     $val_txn.apply_to_txn(&mut $txn).await?;
                 )*
-                $txn.commit().await.map_err(MetadataModelError::from)?;
+                if let Err(err) = crate::hummock::manager::utils::commit_txn($txn).await {
+                    // The connection may have been lost after the meta store has committed the transaction.
+                    let mut is_persisted = false;
+                    $(
+                        is_persisted |= ValTransaction::<sea_orm::DatabaseTransaction>::is_persisted(&$val_txn, &$meta_store).await;
+                    )*
+                    tracing::warn!(error = %err.as_report(), is_persisted, "commit to meta store returned an error");
+                    if !is_persisted {
+                        return Err(MetadataModelError::from(err).into());
+                    }
+                }
                 $(
                     $val_txn.commit();
                 )*
@@ -54,9 +57,22 @@ macro_rules! commit_multi_var_with_provided_txn {
     };
 }
 
+pub(super) async fn commit_txn(txn: DatabaseTransaction) -> std::result::Result<(), DbErr> {
+    fail_point!("commit_failed", |_| Err(DbErr::Custom(
+        "commit_failed".to_owned()
+    )));
+    txn.commit().await?;
+    fail_point!("commit_reply_lost", |_| Err(DbErr::Custom(
+        "commit_reply_lost".to_owned()
+    )));
+    Ok(())
+}
+
 pub(crate) use commit_multi_var;
 pub(crate) use commit_multi_var_with_provided_txn;
+use fail::fail_point;
 use risingwave_hummock_sdk::ObjectIdRange;
+use sea_orm::{DatabaseTransaction, DbErr};
 
 use crate::hummock::HummockManager;
 use crate::hummock::error::Result;
```

**File**: `src/meta/src/model/mod.rs` (modified, +23/-1)
```diff
@@ -23,10 +23,12 @@ use std::ops::{Deref, DerefMut};
 use async_trait::async_trait;
 pub use error::*;
 pub use risingwave_common::id::{ActorId, FragmentId, SubscriptionId};
-use sea_orm::ConnectionTrait;
+use sea_orm::{ConnectionTrait, DatabaseTransaction};
 pub use stream::*;
 use uuid::Uuid;
 
+use crate::controller::SqlMetaStore;
+
 /// Should be used together with `ActorId` to uniquely identify a dispatcher
 pub type DispatcherId = FragmentId;
 
@@ -81,6 +83,12 @@ pub trait InMemValTransaction: Sized {
 pub trait ValTransaction<TXN>: InMemValTransaction {
     /// Apply the change (upsert or delete) to `txn`
     async fn apply_to_txn(&self, txn: &mut TXN) -> MetadataModelResult<()>;
+
+    /// Whether `txn` has been committed, although its commit returned an error. `false` if the stored
+    /// data does not tell.
+    async fn is_persisted(&self, _meta_store: &SqlMetaStore) -> bool {
+        false
+    }
 }
 
 /// Transaction wrapper for a variable.
@@ -159,6 +167,13 @@ where
     }
 }
 
+/// For a counter that is only kept in memory, but has to change together with the persisted values.
+impl ValTransaction<DatabaseTransaction> for VarTransaction<'_, u64> {
+    async fn apply_to_txn(&self, _txn: &mut DatabaseTransaction) -> MetadataModelResult<()> {
+        Ok(())
+    }
+}
+
 /// Represent the entry of the `staging` field of a `BTreeMapTransaction`
 enum BTreeMapTransactionStagingEntry<'a, K: Ord, V> {
     /// The entry of a key does not exist in the `staging` field yet.
@@ -529,6 +544,13 @@ impl<T: ValTransaction<TXN>, TXN> ValTransaction<TXN> for Option<T> {
         }
         Ok(())
     }
+
+    async fn is_persisted(&self, meta_store: &SqlMetaStore) -> bool {
+        match self {
+            Some(inner) => inner.is_persisted(meta_store).await,
+            None => false,
+        }
+    }
 }
 
 pub struct DerefMutForward<
```

---

### Incident Patch 2: `df693257` (2026-12-24)
**Commit Message**: fix(meta): abort dirty pending epochs of Iceberg pk-index sinks on recovery (#28563)

Signed-off-by: Mingzhuo Yin <[REDACTED_EMAIL]>

**File**: `src/meta/src/controller/catalog/mod.rs` (modified, +7/-1)
```diff
@@ -1026,6 +1026,8 @@ impl CatalogController {
         })
     }
 
+    /// Return the state tables of the fragment that writes each sink. The committed epoch of these
+    /// tables tells which pending epochs of the sink are dirty.
     pub async fn fetch_sink_with_state_table_ids(
         &self,
         sink_ids: HashSet<SinkId>,
@@ -1038,7 +1040,11 @@ impl CatalogController {
             .filter(
                 fragment::Column::JobId
                     .is_in(sink_ids)
-                    .and(FragmentTypeMask::intersects(FragmentTypeFlag::Sink)),
+                    // The writer of an Iceberg pk-index sink does not have the `Sink` flag.
+                    .and(FragmentTypeMask::intersects_any([
+                        FragmentTypeFlag::Sink,
+                        FragmentTypeFlag::IcebergWithPkIndexWriter,
+                    ])),
             );
 
         let rows: Vec<(JobId, TableIdArray)> = query.into_tuple().all(&inner.db).await?;
```

**File**: `src/meta/src/manager/iceberg_pk_index_sink/coordinator.rs` (modified, +5/-5)
```diff
@@ -717,12 +717,12 @@ async fn recovery(
                 });
             }
             SinkState::Aborted => {
-                // V3 doesn't produce Aborted rows; tolerate them defensively and drop them so they don't
-                // accumulate across restarts.
-                tracing::warn!(
+                // Recovery aborted this epoch because Hummock did not commit it. Drop the row so
+                // that such rows don't accumulate across restarts.
+                tracing::info!(
                     sink_id = %sink_id,
                     epoch,
-                    "unexpected Aborted state in pk-index sink recovery; cleaning up",
+                    "cleaning up an aborted epoch in pk-index sink recovery",
                 );
                 aborted_epochs.push(epoch);
             }
@@ -735,7 +735,7 @@ async fn recovery(
         tracing::warn!(
             error = %e.as_report(),
             sink_id = %sink_id,
-            "failed to clean unexpected Aborted rows during pk-index sink recovery",
+            "failed to clean Aborted rows during pk-index sink recovery",
         );
     }
     Ok((prev_committed_epoch, pending))
```

---

### Incident Patch 3: `8a20adbb` (2026-12-23)
**Commit Message**: fix(rate_limit): coalesce sub-millisecond waits so rate limits are not capped at ~1k/s (#27775)

Co-authored-by: Copilot <[REDACTED_EMAIL]>
Co-authored-by: xiaochong <[REDACTED_EMAIL]>
Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>
Co-authored-by: Xiaochong(Eddy) Wei <[REDACTED_EMAIL]>

**File**: `e2e_test/slow_tests/streaming/rate_limit/arrangement_backfill_rate_limit.slt` (added, +54/-0)
```diff
@@ -0,0 +1,54 @@
+# Check the achieved rate of a rate-limited arrangement backfill.
+#
+# Arrangement backfill waits on the rate limiter for each row. With a rate above 1000 rows/s the
+# wait per row is below 1 ms, which tokio rounds up to 1 ms, so the rate used to be capped at
+# ~1000 rows/s regardless of the configured limit: the 100000 rows below would take ~100 s
+# instead of ~5 s.
+
+statement ok
+set streaming_use_snapshot_backfill = false;
+
+# The rate limit applies per actor.
+statement ok
+set streaming_parallelism = 1;
+
+statement ok
+create table rate_limit_throughput_t (v int);
+
+statement ok
+insert into rate_limit_throughput_t select * from generate_series(1, 100000);
+
+statement ok
+flush;
+
+statement ok
+set backfill_rate_limit = 20000;
+
+statement ok
+create materialized view rate_limit_throughput_mv as select * from rate_limit_throughput_t;
+
+statement ok
+set backfill_rate_limit = default;
+
+query I
+select count(*) from rate_limit_throughput_mv;
+----
+100000
+
+# The backfill should take about 5 s plus the processing time (the timestamps have a 1 s
+# resolution): at least 3 s to check the limit is applied, and at most 30 s (loose, for slow CI
+# machines) to check the achieved rate is not capped at ~1000 rows/s.
+query B
+select created_at - initialized_at between interval '3 s' and interval '30 s'
+from rw_materialized_views where name = 'rate_limit_throughput_mv';
+----
+t
+
+statement ok
+drop table rate_limit_throughput_t cascade;
+
+statement ok
+set streaming_use_snapshot_backfill = default;
+
+statement ok
+set streaming_parallelism = default;
```

**File**: `e2e_test/slow_tests/streaming/rate_limit/per_chunk_rate_limit.slt` (added, +161/-0)
```diff
@@ -0,0 +1,161 @@
+# Check the achieved rate of the executors that wait on the rate limiter once per chunk: snapshot
+# backfill and sink.
+#
+# With 10-row chunks and a rate above 10000 rows/s the wait per chunk is below 1 ms, which tokio
+# rounds up to the next millisecond, so each chunk used to cost about 1 ms regardless of the
+# configured limit.
+#
+# The chunk size of a job can only be set after its creation, and it applies after a recovery.
+# So each job is created in the background with its backfill paused, gets the small chunk size,
+# and is resumed after the recovery. The duration is measured from the resume.
+#
+# Snapshot backfill: the materialized view only counts the rows, so the scan is much faster than
+# the limit and the 600000 rows should take 12 s at 50000 rows/s. At least 8 s to check the limit
+# is applied, and at most 30 s to check the chunks are not delayed.
+#
+# Sink: the scan feeding the sink is not much faster than the limit, so the duration depends on
+# the machine. It is compared with the same sink without a rate limit: at most 2.5 times that, or
+# 2.5 times the 6 s the 600000 rows take at 100000 rows/s if this is longer. The sink is not
+# decoupled, so its backfill cannot finish before the sink has consumed the rows.
+
+statement ok
+set streaming_parallelism = 1;
+
+statement ok
+set streaming_use_snapshot_backfill = true;
+
+statement ok
+set background_ddl = true;
+
+statement ok
+set sink_decouple = false;
+
+statement ok
+create table per_chunk_t (v int);
+
+statement ok
+insert into per_chunk_t select * from generate_series(1, 600000);
+
+statement ok
+flush;
+
+statement ok
+create table per_chunk_resumed (job varchar primary key, resumed_at timestamptz);
+
+statement ok
+create materialized view per_chunk_mv with (backfill_rate_limit = 0) as
+select count(*) as cnt from per_chunk_t;
+
+statement ok
+alter materialized view per_chunk_mv set config (streaming.developer.chunk_size = 10);
+
+statement ok
+recover;
+
+statement ok
+insert into per_chunk_resumed values ('per_chunk_mv', now());
+
+statement ok
+alter materialized view per_chunk_mv set backfill_rate_limit = 50000;
+
+statement ok
+wait;
+
+query I
+select cnt from per_chunk_mv;
+----
+600000
+
+query B
+select created_at - (select resumed_at from per_chunk_resumed where job = 'per_chunk_mv')
+    between interval '8 s' and interval '30 s'
+from rw_materialized_views where name = 'per_chunk_mv';
+----
+t
+
+statement ok
+set backfill_rate_limit = 0;
+
+statement ok
+create sink per_chunk_sink_unlimited as select * from per_chunk_t with (connector = 'blackhole');
+
+statement ok
+alter sink per_chunk_sink_unlimited set config (streaming.developer.chunk_size = 10);
+
+statement ok
+recover;
+
+statement ok
+insert into per_chunk_resumed values ('per_chunk_sink_unlimited', now());
+
+statement ok
+alter sink per_chunk_sink_unlimited set backfill_rate_limit = default;
+
+statement ok
+wait;
+
+statement ok
+set sink_rate_limit = 100000;
+
+statement ok
+create sink per_chunk_sink as select * from per_chunk_t with (connector = 'blackhole');
+
+statement ok
+set sink_rate_limit = default;
+
+statement ok
+set backfill_rate_limit = default;
+
+statement ok
+alter sink per_chunk_sink set config (streaming.developer.chunk_size = 10);
+
+statement ok
+recover;
+
+statement ok
+insert into per_chunk_resumed values ('per_chunk_sink', now());
+
+statement ok
+alter sink per_chunk_sink set backfill_rate_limit = default;
+
+statement ok
+wait;
+
+query B
+select
+    (select created_at from rw_sinks where name = 'per_chunk_sink')
+        - (select resumed_at from per_chunk_resumed where job = 'per_chunk_sink')
+    <= greatest(
+        (select created_at from rw_sinks where name = 'per_chunk_sink_unlimited')
+            - (select resumed_at from per_chunk_resumed where job = 'per_chunk_sink_unlimited'),
+        interval '6 s'
+    ) * 2.5;
+----
+t
+
+statement ok
+drop sink per_chunk_sink;
+
+statement ok
+drop sink per_chunk_sink_unlimited;
+
+statement ok
+drop materialized view per_chunk_mv;
+
+statement ok
+drop table per_chunk_resumed;
+
+statement ok
+drop table per_chunk_t;
+
+statement ok
+set sink_decouple = default;
+
+statement ok
+set background_ddl = default;
+
+statement ok
+set streaming_use_snapshot_backfill = default;
+
+statement ok
+set streaming_parallelism = default;
```

**File**: `src/common/rate_limit/src/lib.rs` (modified, +102/-3)
```diff
@@ -155,6 +155,11 @@ pub trait RateLimiterTrait: Send + Sync + 'static {
     /// On failure, [`Check::Retry`] or [`Check::RetryAfter`] is returned.
     /// The caller is supposed to retry the check after the given duration or retry after receiving the signal.
     fn check(&self, quota: u64) -> Check;
+
+    /// Return whether [`RateLimiterTrait::check`] would allow the request with the given quota at the moment.
+    ///
+    /// The quota is never consumed.
+    fn check_only(&self, quota: u64) -> bool;
 }
 
 /// A rate limiter that supports multiple rate limit policy and online policy switch.
@@ -210,6 +215,13 @@ impl RateLimiter {
         self.inner.load().check(quota)
     }
 
+    /// Return whether [`RateLimiter::check`] would allow the request with the given quota at the moment.
+    ///
+    /// The quota is never consumed.
+    pub fn check_only(&self, quota: u64) -> bool {
+        self.inner.load().check_only(quota)
+    }
+
     pub async fn wait(&self, quota: u64) {
         loop {
             match self.check(quota) {
@@ -245,6 +257,13 @@ impl RateLimiterTrait for RateLimiter {
     fn check(&self, quota: u64) -> Check {
         self.check(quota)
     }
+
+    /// Return whether [`RateLimiterTrait::check`] would allow the request with the given quota at the moment.
+    ///
+    /// The quota is never consumed.
+    fn check_only(&self, quota: u64) -> bool {
+        self.check_only(quota)
+    }
 }
 
 /// A rate limiter that supports multiple rate limit policy, online policy switch and metrics support.
@@ -274,6 +293,10 @@ impl RateLimiterTrait for MonitoredRateLimiter {
         }
         check
     }
+
+    fn check_only(&self, quota: u64) -> bool {
+        self.inner.check_only(quota)
+    }
 }
 
 impl MonitoredRateLimiter {
@@ -300,6 +323,10 @@ impl RateLimiterTrait for InfiniteRatelimiter {
     fn check(&self, _: u64) -> Check {
         Check::Ok
     }
+
+    fn check_only(&self, _: u64) -> bool {
+        true
+    }
 }
 
 #[derive(Debug)]
@@ -333,6 +360,10 @@ impl RateLimiterTrait for PausedRateLimiter {
         self.waiters.lock().push(tx);
         Check::RetryAfter(rx)
     }
+
+    fn check_only(&self, _: u64) -> bool {
+        false
+    }
 }
 
 #[derive(Debug)]
@@ -359,6 +390,10 @@ impl RateLimiterTrait for FixedRateLimiter {
             Err(duration) => Check::Retry(duration),
         }
     }
+
+    fn check_only(&self, quota: u64) -> bool {
+        self.inner.check_only(quota)
+    }
 }
 
 /// A GCRA-like leak bucket visual scheduler that never deny request even whose weight is larger than tau and only count TAT.
@@ -372,6 +407,8 @@ pub struct LeakBucket {
     scale: AtomicU64,
 
     /// Last request's TAT (Theoretical Arrival Time) in nanosecond.
+    ///
+    /// `ltat - now` is the current debt, it may be negative (credit) after an over-sleep.
     ltat: AtomicU64,
 
     /// Zero time instant.
@@ -384,6 +421,21 @@ pub struct LeakBucket {
 }
 
 impl LeakBucket {
+    /// The largest credit (`now - ltat`) kept for the following requests.
+    ///
+    /// A timer fires later than asked, and the over-sleep credits the following requests. The
+    /// credit is capped so an idle limiter cannot accumulate a large burst. The cap must be
+    /// larger than the usual over-sleep of a timer, otherwise the part above it is lost on every
+    /// sleep and the achieved rate stays below the configured one.
+    ///
+    /// Consequently up to `rate * (DEBT_CAP + CREDIT_CAP)` quotas may be allowed in a burst.
+    const CREDIT_CAP: u64 = Duration::from_millis(10).as_nanos() as u64;
+    /// The largest debt (`ltat - now`) a request may leave behind.
+    ///
+    /// A request is allowed as long as the debt after it does not exceed this cap, so that many
+    /// small requests are coalesced into one sleep of at least this duration instead of many
+    /// sub-millisecond sleeps that tokio would each round up to 1 ms.
+    const DEBT_CAP: u64 = Duration::from_millis(5).as_nanos() as u64;
     const NANO: u64 = Duration::from_secs(1).as_nanos() as u64;
 
     /// calculate the weight scale per 1.0 unit quota in nanosecond.
@@ -422,13 +474,13 @@ impl LeakBucket {
         let tat = loop {
             let tat = ltat + weight;
 
-            if tat > tnow {
+            if tat > tnow + Self::DEBT_CAP {
                 self.total_waited_nanos
                     .fetch_add((tat - tnow) as i64, Ordering::Relaxed);
                 return Err(Duration::from_nanos(tat - tnow));
             }
 
-            let ltat_new = std::cmp::max(tat, tnow);
+            let ltat_new = std::cmp::max(tat, tnow.saturating_sub(Self::CREDIT_CAP));
 
             match self
                 .ltat
@@ -442,11 +494,21 @@ impl LeakBucket {
         self.total_allowed_quotas
             .fetch_add(quota, Ordering::Relaxed);
         self.total_waited_nanos
-            .fetch_sub((tnow - tat) as i64, Ordering::Relaxed);
+            .fetch_sub(tnow.saturating_sub(tat) as i64, Ordering::Relax
```

**File**: `src/stream/src/executor/backfill/arrangement_backfill.rs` (modified, +1/-1)
```diff
@@ -374,7 +374,7 @@ where
                     //
                     // If rate limit is set, respect the rate limit, check if we can read,
                     // If we can't, skip it. If no rate limit set, we can read.
-                    let rate_limit_ready = self.rate_limiter.check(1).is_ok();
+                    let rate_limit_ready = self.rate_limiter.check_only(1);
                     if !has_snapshot_read && !paused && rate_limit_ready {
                         debug_assert!(builders.values().all(|b| b.is_empty()));
                         let (_, snapshot) = backfill_stream.into_inner();
```

#### Recent Merged Pull Requests:
- **PR #28563** (2026-12-24): fix(meta): abort dirty pending epochs of Iceberg pk-index sinks on recovery (@silver-ymz)
- **PR #28560** (2026-12-24): chore(deps): bump walkdir from 2.5.0 to 3.1.0 (@dependabot[bot])
- **PR #28549** (2026-12-22): ci: retry the remaining tests when their agent is reclaimed (@yuhao-su)
- **PR #28547** (closed): chore(deps): bump walkdir from 2.5.0 to 3.0.0 (@dependabot[bot])
- **PR #28542** (closed): fix(stream): flush buffered CDC changes before stopping a backfill actor (#28457) (@zwang28)
- **PR #28540** (2026-12-23): perf(batch): evaluate FILTER conditions of aggregates once per chunk (@yuhao-su)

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

## X. meta): keep time travel complete after failed or unsaved commits

**RULE**:
When implementing operations in `src/meta/src/hummock/manager/commit_epoch.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `63704764`: meta): keep time travel complete after failed or unsaved commits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/meta/src/hummock/manager/commit_epoch.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use risingwave_common::system_param::reader::SystemParamsRead;
use crate::model::VarTransaction;
        let mut time_travel_snapshot_interval_counter =
            VarTransaction::new(&mut versioning.time_travel_snapshot_interval_counter);
            *time_travel_snapshot_interval_counter = u64::MAX;
        let saves_time_travel_metadata = self
            .env
            .system_params_reader()
            .await
            .time_travel_retention_ms()
            > 0;
        if !saves_time_travel_metadata {
            // Later versions can't be rebuilt from the last snapshot without the delta of this one.
            *time_travel_snapshot_interval_counter = u64::MAX;
        } else if *time_travel_snapshot_interval_counter
            *time_travel_snapshot_interval_counter = 0;
            *time_travel_snapshot_interval_counter += 1;
        let version_snapshot_sst_ids = if saves_time_travel_metadata {
            self.write_time_travel_metadata(
            .await?
        } else {
            None
        };
            self.meta_store_ref(),
            compaction_group_manager_txn,
            time_travel_snapshot_interval_counter
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            // Unable to invoke mark_next_time_travel_version_snapshot because versioning is already mutable borrowed.
            versioning.time_travel_snapshot_interval_counter = u64::MAX;
        if versioning.time_travel_snapshot_interval_counter
            versioning.time_travel_snapshot_interval_counter = 0;
            versioning.time_travel_snapshot_interval_counter = versioning
                .time_travel_snapshot_interval_counter
                .saturating_add(1);
        let version_snapshot_sst_ids = self
            .write_time_travel_metadata(
            .await?;
            compaction_group_manager_txn
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `63704764` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
