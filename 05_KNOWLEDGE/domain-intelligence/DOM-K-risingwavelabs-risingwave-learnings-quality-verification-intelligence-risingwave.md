# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: risingwavelabs-risingwave-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T17:36:39.059Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T17:36:39.059Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs-risingwave-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source**: github ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Source Version**: `1eab1415`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T17:36:29.567Z  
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
> **Harvest Timestamp**: 2026-12-25T17:36:29.388Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `risingwavelabs/risingwave`
- **Description**: Event streaming platform for agentic AI. Continuously ingest, transform, and serve event streams in real time, at scale.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9477 stars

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

### Incident Patch 1: `1eab1415` (2026-12-25)
**Commit Message**: fix(pg-cdc): preserve unchanged TOASTed UUID, integer, bigint and date arrays (#28437)

**File**: `e2e_test/source_inline/cdc/postgres/postgres_toast.slt` (added, +304/-0)
```diff
@@ -0,0 +1,304 @@
+# Test PostgreSQL TOAST mechanism with CDC inline
+#
+# In Debezium's default behavior with REPLICA IDENTITY DEFAULT, when updating a non-TOAST column,
+# TOAST columns are replaced with placeholders. In RisingWave, when this situation occurs,
+# the materialized operator reads old values from storage to replace the placeholders.
+# This test file verifies this scenario to ensure TOAST columns are not lost after updates.
+
+control substitution on
+
+statement ok
+drop view if exists expected_toast_arrays;
+
+statement ok
+drop materialized view if exists postgres_toast_mv;
+
+statement ok
+drop table if exists test_postgres_toast;
+
+statement ok
+drop source if exists postgres_toast_source;
+
+# Step 1: Create table with TOAST-able columns in PostgreSQL
+system ok retry 10 backoff 1s
+psql -c "
+    SELECT pg_drop_replication_slot(slot_name)
+    FROM pg_replication_slots
+    WHERE slot_name = 'rw_slot_toast_test' AND database = current_database();
+    DROP PUBLICATION IF EXISTS rw_publication_toast_test;
+    DROP TABLE IF EXISTS test_postgres_toast CASCADE;
+    CREATE EXTENSION IF NOT EXISTS pgcrypto;
+    CREATE EXTENSION IF NOT EXISTS vector;
+    CREATE TABLE test_postgres_toast (
+        id int PRIMARY KEY,
+        v1 int,
+        v2 jsonb,
+        v3 varchar,
+        v4 text,
+        v5 bytea,
+        v6 jsonb[],
+        v7 varchar[],
+        v8 text[],
+        v9 bytea[],
+        v10 vector(2000),
+        uuids uuid[],
+        ints int[],
+        bigints bigint[],
+        dates date[],
+        v100 int
+    );
+"
+
+# Step 2: Create RisingWave source from PostgreSQL CDC
+statement ok
+create source postgres_toast_source with (
+  username = '${PGUSER:$USER}',
+  connector = 'postgres-cdc',
+  hostname = '${PGHOST:localhost}',
+  port = '${PGPORT:5432}',
+  password = '${PGPASSWORD:}',
+  database.name = '${PGDATABASE:postgres}',
+  schema.name = 'public',
+  publication.name = 'rw_publication_toast_test',
+  slot.name = 'rw_slot_toast_test'
+);
+
+# Step 3: Create table from source
+statement ok
+create table test_postgres_toast(*) from postgres_toast_source table 'public.test_postgres_toast';
+
+# Step 4: Create materialized view to trigger MaterializeExecutor
+statement ok
+create materialized view postgres_toast_mv as select * from test_postgres_toast;
+
+# Step 5: Insert large TOAST data (id=2) - all columns trigger TOAST
+system ok
+psql -c "
+    INSERT INTO test_postgres_toast (
+        id, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10,
+        uuids, ints, bigints, dates, v100
+    )
+    SELECT
+        2,
+        22,
+        jsonb_build_object(
+            'large_data', (
+                SELECT jsonb_agg(jsonb_build_object(
+                    'id', i,
+                    'random_string', encode(gen_random_bytes(20), 'hex'),
+                    'timestamp', now() + (i || ' seconds')::interval
+                ))
+                FROM generate_series(1, 500) i
+            ),
+            'nested_object', jsonb_build_object(
+                'level1', jsonb_build_object(
+                    'level2', jsonb_build_object('data', encode(gen_random_bytes(100), 'hex'))
+                )
+            )
+        ),
+        (SELECT string_agg(encode(gen_random_bytes(10), 'hex'), '') FROM generate_series(1, 1000)),
+        (SELECT string_agg(encode(gen_random_bytes(15), 'hex'), '') FROM generate_series(1, 1000)),
+        (SELECT string_agg(encode(gen_random_bytes(200), 'hex'), '')::bytea FROM generate_series(1, 5000)),
+        (
+            SELECT array_agg(jsonb_build_object(
+                'array_id', gs.i,
+                'nested_data', jsonb_build_object(
+                    'level1', jsonb_build_object(
+                        'level2', jsonb_build_object(
+                            'random_values', (
+                                SELECT jsonb_agg(encode(gen_random_bytes(10), 'hex'))
+                                FROM generate_series(1, 50)
+                            )
+                        )
+                    )
+                ),
+                'metadata', jsonb_build_object(
+                    'timestamp', now() + (gs.i || ' seconds')::interval,
+                    'random_string', encode(gen_random_bytes(20), 'hex')
+                )
+            ))
+            FROM generate_series(1, 300) gs(i)
+        ),
+        ARRAY[
+            'small_string',
+            (SELECT string_agg(encode(gen_random_bytes(10), 'hex'), '') FROM generate_series(1, 2000))
+        ],
+        (
+            SELECT array_agg((
+                SELECT string_agg(encode(gen_random_bytes(8), 'hex'), '')
+                FROM generate_series(1, 150)
+            ))
+            FROM generate_series(1, 400)
+        ),
+        (
+            SELECT array_agg((
+                SELECT string_agg(encode(gen_random_bytes(50), 'hex'), '')::bytea
+                FROM generate_series(1, 100)
+            ))
+            FROM generate_series(1
```

**File**: `e2e_test/source_legacy/cdc_inline/test_postgres_toast.slt` (removed, +0/-163)
```diff
@@ -1,163 +0,0 @@
-# Test PostgreSQL TOAST mechanism with CDC inline
-#
-# In Debezium's default behavior with REPLICA IDENTITY DEFAULT, when updating a non-TOAST column,
-# TOAST columns are replaced with placeholders. In RisingWave, when this situation occurs,
-# the materialized operator reads old values from storage to replace the placeholders.
-# This test file verifies this scenario to ensure TOAST columns are not lost after updates.
-
-control substitution on
-
-# Step 1: Create table with TOAST-able columns in PostgreSQL
-system ok
-psql -c "DROP TABLE IF EXISTS test CASCADE; CREATE EXTENSION IF NOT EXISTS pgcrypto; CREATE EXTENSION IF NOT EXISTS vector; CREATE TABLE test (id int PRIMARY KEY, v1 int, v2 jsonb, v3 varchar, v4 text, v5 bytea, v6 jsonb[], v7 varchar[], v8 text[], v9 bytea[], v10 vector(2000), v100 int);"
-
-# Step 2: Create RisingWave source from PostgreSQL CDC
-statement ok
-create source s with (
-  username = '${PGUSER:$USER}',
-  connector='postgres-cdc',
-  hostname='${PGHOST:localhost}',
-  port='${PGPORT:8432}',
-  password = '${PGPASSWORD:123456}',
-  database.name = '${PGDATABASE:mydb}',
-  schema.name = 'public',
-  slot.name = 'rw_slot_toast_test'
-);
-
-# Step 3: Create table from source
-statement ok
-create table test(*) from s table 'public.test';
-
-# Step 4: Create materialized view to trigger MaterializeExecutor
-statement ok
-create materialized view test_mv as select * from test;
-
-# Wait for initial setup
-sleep 5s
-
-# Step 5: Insert large TOAST data (id=2) - all columns trigger TOAST
-system ok
-psql -c "INSERT INTO test (id, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10, v100) SELECT 2, 22, jsonb_build_object('large_data', (SELECT jsonb_agg(jsonb_build_object('id', i, 'random_string', encode(gen_random_bytes(20), 'hex'), 'timestamp', now() + (i || ' seconds')::interval)) FROM generate_series(1, 500) i), 'nested_object', jsonb_build_object('level1', jsonb_build_object('level2', jsonb_build_object('data', encode(gen_random_bytes(100), 'hex'))))), (SELECT string_agg(encode(gen_random_bytes(10), 'hex'), '') FROM generate_series(1, 1000)), (SELECT string_agg(encode(gen_random_bytes(15), 'hex'), '') FROM generate_series(1, 1000)), (SELECT string_agg(encode(gen_random_bytes(200), 'hex'), '')::bytea FROM generate_series(1, 5000)), (SELECT array_agg(jsonb_build_object('array_id', gs.i, 'nested_data', jsonb_build_object('level1', jsonb_build_object('level2', jsonb_build_object('random_values', (SELECT jsonb_agg(encode(gen_random_bytes(10), 'hex')) FROM generate_series(1, 50))))), 'metadata', jsonb_build_object('timestamp', now() + (gs.i || ' seconds')::interval, 'random_string', encode(gen_random_bytes(20), 'hex')))) FROM generate_series(1, 300) gs(i)), ARRAY['small_string', (SELECT string_agg(encode(gen_random_bytes(10), 'hex'), '') FROM generate_series(1, 2000))], (SELECT array_agg((SELECT string_agg(encode(gen_random_bytes(8), 'hex'), '') FROM generate_series(1, 150))) FROM generate_series(1, 400)), (SELECT array_agg((SELECT string_agg(encode(gen_random_bytes(50), 'hex'), '')::bytea FROM generate_series(1, 100))) FROM generate_series(1, 200)), array_fill(0.5::real, ARRAY[2000])::vector(2000), 100;"
-
-# Wait for data synchronization
-
-# Step 6: Verify initial TOAST data synchronization
-query TTTTTTTTTTTTT retry 6 backoff 1s
-select
-    id,
-    v1,
-    case when octet_length(v2::text) > 50000 then 'toast-triggered' else 'small' end as v2_size_check,
-    case when octet_length(v3) > 15000 then 'toast-triggered' else 'small' end as v3_size_check,
-    case when octet_length(v4) > 25000 then 'toast-triggered' else 'small' end as v4_size_check,
-    case when octet_length(v5) > 1500000 then 'toast-triggered' else 'small' end as v5_size_check,
-    case when octet_length(v6::text) > 400000 then 'toast-triggered' else 'small' end as v6_size_check,
-    case when octet_length(v7::text) > 30000 then 'toast-triggered' else 'small' end as v7_size_check,
-    case when octet_length(v8::text) > 900000 then 'toast-triggered' else 'small' end as v8_size_check,
-    case when octet_length(v9::text) > 3000000 then 'toast-triggered' else 'small' end as v9_size_check,
-    case when octet_length(v10::text) > 7000 then 'toast-triggered' else 'small' end as v10_size_check,
-    v100
-from test
-where id = 2;
-----
-2 22 toast-triggered toast-triggered toast-triggered toast-triggered toast-triggered toast-triggered toast-triggered toast-triggered toast-triggered 100
-
-# Step 7: Insert small data (id=3) - no TOAST triggered
-system ok
-psql -c "INSERT INTO test (id, v1, v2, v3, v4, v5, v6, v7, v8, v9, v100)
-VALUES (
-  3,
-  33,
-  jsonb_build_object('small','jsonb'),
-  'small_varchar',
-  'small_text',
-  'small_bytea'::bytea,
-  ARRAY[
-    jsonb_build_object('small','jsonb1'),
-    jsonb_build_object('small','jsonb2')
-  ],
-  ARRAY['small_varchar1','small_varchar2'],
-  ARRAY['small_text1','small_text2'],
-  ARRAY['small_bytea1'::bytea,'small_bytea2'::bytea],
-  300
-);"
-
-# Wait fo
```

**File**: `src/common/src/types/mod.rs` (modified, +32/-0)
```diff
@@ -110,6 +110,38 @@ pub type F32 = ordered_float::OrderedFloat<f32>;
 pub type F64 = ordered_float::OrderedFloat<f64>;
 
 pub const DEBEZIUM_UNAVAILABLE_VALUE: &str = "__debezium_unavailable_value";
+pub const DEBEZIUM_UNAVAILABLE_UUID: DatumRef<'static> =
+    Some(ScalarRefImpl::Utf8("b68a35a7-17ad-35b3-af2a-ae46edb4545a"));
+
+const DEBEZIUM_PLACEHOLDER_LEN: usize = DEBEZIUM_UNAVAILABLE_VALUE.len();
+
+pub struct DebeziumUnavailableArrays {
+    pub int32: [DatumRef<'static>; DEBEZIUM_PLACEHOLDER_LEN],
+    pub int64: [DatumRef<'static>; DEBEZIUM_PLACEHOLDER_LEN],
+    pub date: [DatumRef<'static>; DEBEZIUM_PLACEHOLDER_LEN],
+}
+
+pub static DEBEZIUM_UNAVAILABLE_ARRAYS: DebeziumUnavailableArrays = {
+    let bytes = DEBEZIUM_UNAVAILABLE_VALUE.as_bytes();
+    let mut arrays = DebeziumUnavailableArrays {
+        int32: [None; DEBEZIUM_PLACEHOLDER_LEN],
+        int64: [None; DEBEZIUM_PLACEHOLDER_LEN],
+        date: [None; DEBEZIUM_PLACEHOLDER_LEN],
+    };
+
+    let mut index = 0;
+    while index < bytes.len() {
+        let byte = bytes[index];
+        let date = Date(chrono::NaiveDate::from_epoch_days(byte as i32).unwrap());
+
+        arrays.int32[index] = Some(ScalarRefImpl::Int32(byte as i32));
+        arrays.int64[index] = Some(ScalarRefImpl::Int64(byte as i64));
+        arrays.date[index] = Some(ScalarRefImpl::Date(date));
+        index += 1;
+    }
+
+    arrays
+};
 
 // Pre-built JSON value for Debezium unavailable value to avoid rebuilding it every time
 pub static DEBEZIUM_UNAVAILABLE_JSON: std::sync::LazyLock<JsonbVal> =
```

**File**: `src/stream/src/executor/mview/cache.rs` (modified, +30/-24)
```diff
@@ -494,28 +494,27 @@ fn versions_are_newer_or_equal(
 /// upstream did not log, such as PostgreSQL TOAST values and Oracle LOB, XML and extended string
 /// values.
 pub(super) mod placeholder {
-    use risingwave_common::types::{DEBEZIUM_UNAVAILABLE_VALUE, DEBEZIUM_UNAVAILABLE_VECTOR_ELEM};
+    use risingwave_common::types::{
+        DEBEZIUM_UNAVAILABLE_ARRAYS, DEBEZIUM_UNAVAILABLE_UUID, DEBEZIUM_UNAVAILABLE_VALUE,
+        DEBEZIUM_UNAVAILABLE_VECTOR_ELEM, DataType, DatumRef, ListRef, ScalarRefImpl,
+    };
 
     use super::*;
 
-    /// Fast string comparison to check if a string equals `DEBEZIUM_UNAVAILABLE_VALUE`.
-    /// Optimized by checking length first to avoid expensive string comparison.
     fn is_placeholder_str(s: &str) -> bool {
-        s.len() == DEBEZIUM_UNAVAILABLE_VALUE.len() && s == DEBEZIUM_UNAVAILABLE_VALUE
+        s == DEBEZIUM_UNAVAILABLE_VALUE
     }
 
     /// Check if a datum represents Debezium's placeholder.
     /// This function handles both scalar types and one-dimensional arrays.
-    fn is_debezium_placeholder(
-        datum: &Option<risingwave_common::types::ScalarRefImpl<'_>>,
-    ) -> bool {
+    fn is_debezium_placeholder(datum: &DatumRef<'_>) -> bool {
         match datum {
-            Some(risingwave_common::types::ScalarRefImpl::Utf8(val)) => is_placeholder_str(val),
-            Some(risingwave_common::types::ScalarRefImpl::Jsonb(jsonb_ref)) => {
+            Some(ScalarRefImpl::Utf8(val)) => is_placeholder_str(val),
+            Some(ScalarRefImpl::Jsonb(jsonb_ref)) => {
                 // For jsonb type, check if it's a string containing the placeholder
                 jsonb_ref.as_str().map(is_placeholder_str).unwrap_or(false)
             }
-            Some(risingwave_common::types::ScalarRefImpl::Bytea(bytea)) => {
+            Some(ScalarRefImpl::Bytea(bytea)) => {
                 // For bytea type, we need to check if it contains the string bytes of DEBEZIUM_UNAVAILABLE_VALUE
                 // This is because when processing bytea from Debezium, we convert the base64-encoded string
                 // to `DEBEZIUM_UNAVAILABLE_VALUE` in the json.rs parser to maintain consistency
@@ -525,7 +524,7 @@ pub(super) mod placeholder {
                     false
                 }
             }
-            Some(risingwave_common::types::ScalarRefImpl::Vector(vec_ref)) => {
+            Some(ScalarRefImpl::Vector(vec_ref)) => {
                 // pgvector unchanged-TOAST sentinel: the JSON parser materialises an N-d
                 // vector whose every element equals `DEBEZIUM_UNAVAILABLE_VECTOR_ELEM`
                 // (currently `f32::MAX`). N matches the column's declared dimension so the
@@ -538,23 +537,30 @@ pub(super) mod placeholder {
                         .iter()
                         .all(|f| f.0 == DEBEZIUM_UNAVAILABLE_VECTOR_ELEM)
             }
-            // For list type, check if it contains exactly one element with the placeholder.
-            // This is because when any element in an array triggers TOAST, Debezium treats the
-            // entire array as unchanged and sends a placeholder array with only one element.
-            Some(risingwave_common::types::ScalarRefImpl::List(list_ref))
-                if list_ref.len() == 1 =>
-            {
-                if let Some(Some(element)) = list_ref.get(0) {
-                    // Recursively check the array element
-                    is_debezium_placeholder(&Some(element))
-                } else {
-                    false
-                }
-            }
+            Some(ScalarRefImpl::List(list)) => is_debezium_array_placeholder(*list),
             _ => false,
         }
     }
 
+    fn is_debezium_array_placeholder(list: ListRef<'_>) -> bool {
+        if let Ok(element) = list.iter().exactly_one() {
+            return element == DEBEZIUM_UNAVAILABLE_UUID || is_debezium_placeholder(&element);
+        }
+
+        if list.len() != DEBEZIUM_UNAVAILABLE_VALUE.len() {
+            return false;
+        }
+
+        let expected = match list.elem_type() {
+            DataType::Int32 => &DEBEZIUM_UNAVAILABLE_ARRAYS.int32,
+            DataType::Int64 => &DEBEZIUM_UNAVAILABLE_ARRAYS.int64,
+            DataType::Date => &DEBEZIUM_UNAVAILABLE_ARRAYS.date,
+            _ => return false,
+        };
+
+        list.iter().eq(expected.iter())
+    }
+
     /// Whether any row in the chunk carries Debezium's placeholder in one of the given columns.
     pub fn chunk_has_placeholder(
         chunk: &StreamChunk,
```

---

### Incident Patch 2: `cbbe3f28` (2026-12-25)
**Commit Message**: fix(meta): remove stale actor placements after snapshot backfill cancellation (#28570)

**File**: `src/meta/src/barrier/checkpoint/control.rs` (modified, +7/-0)
```diff
@@ -599,6 +599,13 @@ impl CheckpointControl {
                         .remove(&independent_job_id)
                     {
                         Some(independent_job) => {
+                            let mut writer = database
+                                .database_info
+                                .shared_actor_infos
+                                .start_writer(database_id);
+                            writer.remove_job(independent_job_id);
+                            writer.finish();
+
                             database
                                 .pending_independent_job_subscriptions_to_drop
                                 .extend(independent_job.on_partial_graph_reset());
```

**File**: `src/meta/src/barrier/info.rs` (modified, +19/-8)
```diff
@@ -346,16 +346,28 @@ impl SharedActorInfoWriter<'_> {
         }
     }
 
-    pub(super) fn remove(&mut self, info: &InflightFragmentInfo) {
+    pub(super) fn remove_fragment(&mut self, fragment_id: FragmentId) {
         if let Some(database) = self.write_guard.info.get_mut(&self.database_id)
-            && let Some(fragment) = database.remove(&info.fragment_id)
+            && let Some(fragment) = database.remove(&fragment_id)
         {
             self.deleted_fragment_mapping
                 .get_or_insert_default()
                 .push(rebuild_fragment_mapping(&fragment));
         }
     }
 
+    pub(super) fn remove_job(&mut self, job_id: JobId) {
+        let Some(database) = self.write_guard.info.get_mut(&self.database_id) else {
+            return;
+        };
+
+        for (_, fragment) in database.extract_if(|_, fragment| fragment.job_id == job_id) {
+            self.deleted_fragment_mapping
+                .get_or_insert_default()
+                .push(rebuild_fragment_mapping(&fragment));
+        }
+    }
+
     pub(super) fn finish(self) {
         if let Some(mapping) = self.added_fragment_mapping {
             self.notification_manager
@@ -1344,11 +1356,10 @@ impl InflightDatabaseInfo {
                             .remove(&fragment_id)
                             .expect("should exist");
                         let job = self.jobs.get_mut(&job_id).expect("should exist");
-                        let fragment = job
-                            .fragment_infos
+                        job.fragment_infos
                             .remove(&fragment_id)
                             .expect("should exist");
-                        shared_actor_writer.remove(&fragment);
+                        shared_actor_writer.remove_fragment(fragment_id);
                         if job.fragment_infos.is_empty() {
                             self.jobs.remove(&job_id).expect("should exist");
                         }
@@ -1366,11 +1377,11 @@ impl InflightDatabaseInfo {
         let job = self.jobs.remove(&job_id)?;
         let inner = self.shared_actor_infos.clone();
         let mut shared_actor_writer = inner.start_writer(self.database_id);
-        for (fragment_id, fragment) in &job.fragment_infos {
+        for &fragment_id in job.fragment_infos.keys() {
             self.fragment_location
-                .remove(fragment_id)
+                .remove(&fragment_id)
                 .expect("should exist");
-            shared_actor_writer.remove(fragment);
+            shared_actor_writer.remove_fragment(fragment_id);
         }
         shared_actor_writer.finish();
         Some(job)
```

**File**: `src/tests/simulation/tests/integration_tests/recovery/background_ddl.rs` (modified, +27/-24)
```diff
@@ -18,6 +18,7 @@ use std::sync::Arc;
 use std::time::Duration;
 
 use anyhow::{Result, anyhow};
+use itertools::Itertools;
 use risingwave_common::config::RwConfig;
 use risingwave_common::error::AsReport;
 use risingwave_common::util::addr::HostAddr;
@@ -579,7 +580,7 @@ async fn test_ddl_cancel() -> Result<()> {
 }
 
 #[tokio::test]
-async fn test_cancel_snapshot_backfill_unregisters_table_ids() -> Result<()> {
+async fn test_cancel_snapshot_backfill_cleans_up_table_ids_and_actor_placements() -> Result<()> {
     init_logger();
     let mut cluster = Cluster::start(Configuration::for_background_ddl()).await?;
     let mut session = cluster.start_session();
@@ -601,22 +602,12 @@ async fn test_cancel_snapshot_backfill_unregisters_table_ids() -> Result<()> {
 
     let baseline_member_tables = member_table_ids(&mut session).await?;
 
-    let mut create_session = cluster.start_session();
-    let create_handle = tokio::spawn(async move {
-        create_session.run("set streaming_parallelism = 1;").await?;
-        create_session.run("set backfill_rate_limit = 1;").await?;
-        create_session
-            .run("set streaming_use_snapshot_backfill = true;")
-            .await?;
-        create_session.run("set background_ddl = true;").await?;
-        create_session
-            .run("create materialized view mv as select * from t;")
-            .await
-    });
+    session
+        .run("create materialized view mv as select * from t;")
+        .await?;
 
     let running_jobs = wait_jobs_running(&mut session).await?;
     tracing::info!("running jobs before cancel: {running_jobs}");
-    sleep(Duration::from_secs(2)).await;
 
     let member_tables_before_cancel = member_table_ids(&mut session).await?;
     assert!(
@@ -629,28 +620,40 @@ async fn test_cancel_snapshot_backfill_unregisters_table_ids() -> Result<()> {
         .find(|line| !line.trim().is_empty())
         .and_then(|line| line.split_whitespace().next())
         .ok_or_else(|| anyhow!("failed to parse job id from show jobs output: {running_jobs}"))?;
+
+    let fragment_ids = session
+        .run(format!(
+            "select fragment_id from rw_catalog.rw_fragments where table_id = {job_id}"
+        ))
+        .await?;
+    assert!(!fragment_ids.is_empty(), "no fragments for job {job_id}");
+    let fragment_ids = fragment_ids.lines().join(",");
+
+    let actor_query =
+        format!("select * from rw_catalog.rw_actors where fragment_id in ({fragment_ids})");
+    assert!(
+        !session.run(&actor_query).await?.is_empty(),
+        "no actor placements for job {job_id}"
+    );
+
     let cancel_result = session.run(format!("cancel job {job_id};")).await?;
     assert!(
         cancel_result.contains(job_id),
         "unexpected cancel result: {cancel_result}"
     );
 
+    let remaining_actors = session.run(&actor_query).await?;
+    assert!(
+        remaining_actors.is_empty(),
+        "cancelled job {job_id} retained actor placements: {remaining_actors}"
+    );
+
     wait_for_jobs_cleared(&mut session).await?;
     wait_member_table_ids(&mut session, &baseline_member_tables).await?;
 
     let member_tables_after_cancel = member_table_ids(&mut session).await?;
     assert_eq!(member_tables_after_cancel, baseline_member_tables);
 
-    let create_result = create_handle.await.unwrap();
-    if let Err(err) = create_result {
-        assert!(
-            err.to_string().contains("cancel")
-                || err.to_string().contains("drop")
-                || err.to_string().contains("not found"),
-            "unexpected create mv result after cancel: {err}"
-        );
-    }
-
     session.run("drop table t;").await?;
     Ok(())
 }
```

---

### Incident Patch 3: `397d48bd` (2026-12-24)
**Commit Message**: fix(cdc): prevent SQL Server CDC data loss on mid-transaction reader restart (#28483)

Co-authored-by: xiaochong <[REDACTED_EMAIL]>
Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>
Co-authored-by: Xiaochong(Eddy) Wei <[REDACTED_EMAIL]>

**File**: `e2e_test/source_inline/cdc/sql_server/sql_server_mid_tx_recovery.slt.serial` (added, +106/-0)
```diff
@@ -0,0 +1,106 @@
+# Restarting the SQL Server CDC reader partway through one upstream transaction
+# must not skip the rest of that transaction.
+
+control substitution on
+
+# Recreate the database in case a previous run failed before cleanup.
+system ok
+sqlcmd -C -d master -b -Q "
+    IF DB_ID('mid_tx_db') IS NOT NULL
+    BEGIN
+        ALTER DATABASE mid_tx_db SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
+        DROP DATABASE mid_tx_db;
+    END;
+    CREATE DATABASE mid_tx_db;
+"
+
+# Seed 10,000 rows for backfill, then enable CDC to capture subsequent changes.
+system ok
+sqlcmd -C -d mid_tx_db -b -Q "
+    SET NOCOUNT ON;
+    EXEC sys.sp_cdc_enable_db;
+    CREATE TABLE dbo.mid_tx (
+        id INT PRIMARY KEY,
+        ver INT NOT NULL
+    );
+    INSERT INTO dbo.mid_tx (id, ver)
+    SELECT value, 0
+    FROM GENERATE_SERIES(1, 10000);
+    EXEC sys.sp_cdc_enable_table
+        @source_schema = 'dbo',
+        @source_name = 'mid_tx',
+        @role_name = NULL;
+"
+
+# Slow the CDC stream so we can restart the reader mid-update. Backfill has its own limit.
+statement ok
+CREATE SOURCE mssql_mid_tx_source WITH (
+    connector = 'sqlserver-cdc',
+    hostname = '${SQLCMDSERVER:sqlserver-server}',
+    port = '${SQLCMDPORT:1433}',
+    username = '${SQLCMDUSER:SA}',
+    password = '${SQLCMDPASSWORD}',
+    database.name = 'mid_tx_db',
+    source_rate_limit = '100'
+);
+
+# Start backfilling the SQL Server table into RisingWave.
+statement ok
+CREATE TABLE rw_mid_tx (
+    id INT PRIMARY KEY,
+    ver INT
+) FROM mssql_mid_tx_source TABLE 'mid_tx_db.dbo.mid_tx';
+
+# Wait until all 10,000 rows are visible at version 0.
+query II retry 60 backoff 1s
+SELECT COUNT(*), SUM(ver)
+FROM rw_mid_tx;
+----
+10000 0
+
+# Update all rows in a single SQL Server transaction.
+system ok
+sqlcmd -C -d mid_tx_db -b -Q "UPDATE dbo.mid_tx SET ver = 1;"
+
+# Wait until RisingWave has applied some, but not all, of the updates.
+query T retry 60 backoff 1s
+SELECT COUNT(*) BETWEEN 1 AND 9999
+FROM rw_mid_tx
+WHERE ver = 1;
+----
+t
+
+# Removing the rate limit restarts the reader from its saved offset.
+statement ok
+ALTER SOURCE mssql_mid_tx_source SET SOURCE_RATE_LIMIT TO DEFAULT;
+
+# Insert a marker in a later transaction.
+system ok
+sqlcmd -C -d mid_tx_db -b -Q "INSERT INTO dbo.mid_tx VALUES (10001, 2);"
+
+# Wait for the marker to confirm the reader has moved past the update.
+query I retry 60 backoff 1s
+SELECT COUNT(*)
+FROM rw_mid_tx
+WHERE id = 10001;
+----
+1
+
+# Check that the restart didn't skip any updates, even though the marker arrived.
+query II retry 10 backoff 1s
+SELECT
+    COUNT(*) FILTER (WHERE ver = 1),
+    COUNT(*)
+FROM rw_mid_tx;
+----
+10000 10001
+
+# Stop the reader before dropping the upstream database.
+statement ok
+DROP SOURCE mssql_mid_tx_source CASCADE;
+
+system ok
+sqlcmd -C -d master -b -Q "
+    ALTER DATABASE mid_tx_db SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
+    DROP DATABASE mid_tx_db;
+"
```

**File**: `java/debezium` (modified, +1/-1)
```diff
@@ -1 +1 @@
-Subproject commit 86e46c01caa04a299456434767bbd9f5ca573ae6
+Subproject commit 8ba997e31d340644edf1f6771a4623749d5b5976
```

#### Recent Merged Pull Requests:
- **PR #28571** (closed): chore: update version to v3.2.0-rc.2 (@hzxa21)
- **PR #28570** (2026-12-25): fix(meta): remove stale actor placements after snapshot backfill cancellation (@howenyap)
- **PR #28564** (2026-12-24): fix(meta): abort dirty pending epochs of Iceberg pk-index sinks on recovery (#28563) (@risingwave-ci)
- **PR #28563** (2026-12-24): fix(meta): abort dirty pending epochs of Iceberg pk-index sinks on recovery (@silver-ymz)
- **PR #28560** (2026-12-24): chore(deps): bump walkdir from 2.5.0 to 3.1.0 (@dependabot[bot])
- **PR #28549** (2026-12-22): ci: retry the remaining tests when their agent is reclaimed (@yuhao-su)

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

## X. pg-cdc): preserve unchanged TOASTed UUID, integer, bigint and date arrays

**RULE**:
When implementing operations in `e2e_test/source_inline/cdc/postgres/postgres_toast.slt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1eab1415`: pg-cdc): preserve unchanged TOASTed UUID, integer, bigint and date arrays. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `e2e_test/source_inline/cdc/postgres/postgres_toast.slt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# Test PostgreSQL TOAST mechanism with CDC inline
#
# In Debezium's default behavior with REPLICA IDENTITY DEFAULT, when updating a non-TOAST column,
# TOAST columns are replaced with placeholders. In RisingWave, when this situation occurs,
# the materialized operator reads old values from storage to replace the placeholders.
# This test file verifies this scenario to ensure TOAST columns are not lost after updates.

control substitution on

statement ok
drop view if exists expected_toast_arrays;

statement ok
drop materialized view if exists postgres_toast_mv;

statement ok
drop table if exists test_postgres_toast;

statement ok
drop source if exists postgres_toast_source;

# Step 1: Create table with TOAST-able columns in PostgreSQL
system ok retry 10 backoff 1s
psql -c "
    SELECT pg_drop_replication_slot(slot_name)
    FROM pg_replication_slots
    WHERE slot_name = 'rw_slot_toast_test' AND database = current_database();
    DROP PUBLICATION IF EXISTS rw_publication_toast_test;
    DROP TABLE IF EXISTS test_postgres_toast CASCADE;
    CREATE EXTENSION IF NOT EXISTS pgcrypto;
    CREATE EXTENSION IF NOT EXISTS vector;
    CREATE TABLE test_postgres_toast (
        id int PRIMAR
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1eab1415` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
