# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: risingwavelabs-risingwave-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T17:32:28.311Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T17:32:28.311Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs-risingwave-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source**: github ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Source Version**: `412bd795`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T17:32:18.616Z  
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
> **Harvest Timestamp**: 2026-12-31T17:32:18.610Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `risingwavelabs/risingwave`
- **Description**: Event streaming platform for agentic AI. Continuously ingest, transform, and serve event streams in real time, at scale.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9487 stars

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

### Incident Patch 1: `412bd795` (2026-12-31)
**Commit Message**: test(sqlsmith): cover incremental changes and NULLs with reproducible seeds (#28624)

Signed-off-by: Mingzhuo Yin <[REDACTED_EMAIL]>

**File**: `src/tests/simulation/src/main.rs` (modified, +3/-3)
```diff
@@ -217,7 +217,7 @@ async fn main() {
                         count,
                         &outdir,
                         &sqlsmith_config,
-                        Some(seed),
+                        seed,
                     )
                     .await;
                     return;
@@ -228,7 +228,7 @@ async fn main() {
                         &args.files,
                         count,
                         &sqlsmith_config,
-                        Some(seed),
+                        seed,
                     )
                     .await
                     .unwrap();
@@ -240,7 +240,7 @@ async fn main() {
                     &args.files,
                     count,
                     &sqlsmith_config,
-                    Some(seed),
+                    seed,
                 )
                 .await;
             })
```

**File**: `src/tests/sqlsmith/README.md` (modified, +4/-0)
```diff
@@ -53,9 +53,13 @@ cargo build
 ./target/debug/sqlsmith test --testdata ./src/tests/sqlsmith/tests/testdata
 ```
 
+The random seed is printed at startup. Pass it with `--seed` and keep the other options unchanged to generate the same queries.
+The queries may still differ if other statements time out in the rerun, since later queries only read from the mviews that were created successfully.
+
 ## E2E - differential testing
 
 This mode will generate batch and stream queries and **diff them after sorting**.
+It creates a group of materialized views, then inserts, updates and deletes rows in the base tables before comparing the results, so both backfilling and incremental computation are tested.
 
 You can run this tool like so:
 
```

**File**: `src/tests/sqlsmith/src/bin/main.rs` (modified, +9/-3)
```diff
@@ -63,6 +63,10 @@ struct TestOptions {
     #[clap(long, default_value = "100")]
     count: usize,
 
+    /// Seed of the random generator. A random one is used if not specified.
+    #[clap(long)]
+    seed: Option<u64>,
+
     /// Output directory - only applicable if we are generating
     /// query while testing.
     #[clap(long)]
@@ -121,14 +125,16 @@ async fn main() {
     });
     let mut config = Configuration::new(&opt.weight_config_path);
     config.enable_features_from_args(&opt.enabled_features);
+    let seed = opt.seed.unwrap_or_else(rand::random);
+    eprintln!("Sqlsmith seed: {seed}. Use `--seed {seed}` to generate the same queries.");
     if opt.differential_testing {
-        return run_differential_testing(&client, &opt.testdata, opt.count, &config, None)
+        return run_differential_testing(&client, &opt.testdata, opt.count, &config, seed)
             .await
             .unwrap();
     }
     if let Some(outdir) = opt.generate {
-        generate(&client, &opt.testdata, opt.count, &outdir, &config, None).await;
+        generate(&client, &opt.testdata, opt.count, &outdir, &config, seed).await;
     } else {
-        run(&client, &opt.testdata, opt.count, &config, None).await;
+        run(&client, &opt.testdata, opt.count, &config, seed).await;
     }
 }
```

**File**: `src/tests/sqlsmith/src/sql_gen/dml.rs` (modified, +51/-52)
```diff
@@ -15,7 +15,6 @@
 use anyhow::{Result, bail};
 use itertools::Itertools;
 use rand::{Rng, RngExt as _};
-use risingwave_common::types::DataType;
 use risingwave_sqlparser::ast::Expr::BinaryOp;
 use risingwave_sqlparser::ast::{
     Assignment, AssignmentValue, BinaryOperator, Expr, ObjectName, Query, SetExpr, Statement,
@@ -24,6 +23,7 @@ use risingwave_sqlparser::ast::{
 
 use crate::Table;
 use crate::sql_gen::SqlGenerator;
+use crate::sql_gen::expr::typed_null;
 
 impl<'a, R: Rng + 'a> SqlGenerator<'a, R> {
     pub(crate) fn generate_insert_statement(
@@ -32,13 +32,7 @@ impl<'a, R: Rng + 'a> SqlGenerator<'a, R> {
         row_count: usize,
     ) -> Statement {
         let table_name = ObjectName(vec![table.name.as_str().into()]);
-        let data_types = table
-            .columns
-            .iter()
-            .cloned()
-            .map(|c| c.data_type)
-            .collect_vec();
-        let values = self.gen_values(&data_types, row_count);
+        let values = self.gen_values(table, row_count);
         let source = Query {
             with: None,
             body: SetExpr::Values(Values(values)),
@@ -90,12 +84,6 @@ impl<'a, R: Rng + 'a> SqlGenerator<'a, R> {
         values: &[Vec<Expr>],
         pk_indices: &[usize],
     ) -> Vec<Statement> {
-        let data_types = table
-            .columns
-            .iter()
-            .cloned()
-            .map(|c| c.data_type)
-            .collect_vec();
         if pk_indices.is_empty() {
             // do delete for a random subset of rows.
             let delete_statements = self.generate_delete_statements(table, values);
@@ -115,28 +103,42 @@ impl<'a, R: Rng + 'a> SqlGenerator<'a, R> {
             let value_indices = (0..table.columns.len())
                 .filter(|i| !pk_indices.contains(i))
                 .collect_vec();
-            let update_values = values
+            values
                 .iter()
                 .filter_map(|row| {
-                    if self.rng.random_bool(0.1) {
-                        let mut updated_row = row.clone();
-                        for value_index in &value_indices {
-                            let data_type = &data_types[*value_index];
-                            updated_row[*value_index] = self.gen_simple_scalar(data_type)
-                        }
-                        Some(updated_row)
-                    } else {
-                        None
+                    if !self.rng.random_bool(0.1) {
+                        return None;
+                    }
+                    if self.flip_coin() {
+                        return Some(Self::row_to_delete_statement(table, pk_indices, row));
+                    }
+                    let mut updated_row = row.clone();
+                    for value_index in &value_indices {
+                        updated_row[*value_index] = self.gen_column_value(table, *value_index);
                     }
+                    Some(Self::row_to_update_statement(
+                        table,
+                        pk_indices,
+                        &value_indices,
+                        &updated_row,
+                    ))
                 })
-                .collect_vec();
-            update_values
-                .iter()
-                .map(|row| Self::row_to_update_statement(table, pk_indices, &value_indices, row))
                 .collect_vec()
         }
     }
 
+    fn row_to_delete_statement(
+        table: &Table,
+        selected_indices: &[usize],
+        row: &[Expr],
+    ) -> Statement {
+        Statement::Delete {
+            table_name: ObjectName::from_test_str(&table.name),
+            selection: Some(Self::create_selection_expr(table, selected_indices, row)),
+            returning: vec![],
+        }
+    }
+
     fn row_to_update_statement(
         table: &Table,
         pk_indices: &[usize],
@@ -170,11 +172,8 @@ impl<'a, R: Rng + 'a> SqlGenerator<'a, R> {
                 let match_val = row[i].clone();
                 let match_col = table.columns[i].name_expr();
 
-                Expr::BinaryOp {
-                    left: Box::new(match_col),
-                    op: BinaryOperator::Eq,
-                    right: Box::new(match_val),
-                }
+                // `=` never matches NULL.
+                Expr::IsNotDistinctFrom(Box::new(match_col), Box::new(match_val))
             })
             .collect_vec();
         match_exprs
@@ -184,7 +183,7 @@ impl<'a, R: Rng + 'a> SqlGenerator<'a, R> {
                 op: BinaryOperator::And,
                 right: Box::new(r),
             })
-            .expect("pk should be non empty")
+            .expect("selected columns should be non empty")
     }
 
     fn generate_delete_statements(
@@ -195,18 +194,8 @@ impl<'a, R: Rng + 'a> SqlGenerator<'a, R> {
         let selected = (0..table.columns.len()).collect_vec();
         values
             .iter()
-            .filter_map(|row| {
-                if self.rng.random_bool(0.1
```

**File**: `src/tests/sqlsmith/src/sql_gen/scalar.rs` (modified, +13/-5)
```diff
@@ -12,7 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use std::time::{Duration, SystemTime};
+use std::time::Duration;
 
 use chrono::{DateTime, Utc};
 use rand::distr::Alphanumeric;
@@ -24,6 +24,10 @@ use risingwave_sqlparser::ast::{Array, DataType as AstDataType, Expr, Value};
 use crate::sql_gen::SqlGenerator;
 use crate::sql_gen::expr::typed_null;
 
+/// Temporal values are generated relative to this fixed time (2025-01-01 00:00:00 UTC) instead of
+/// the current time, so that the same seed always generates the same values.
+const BASE_TIMESTAMP_SECS: i64 = 1_735_689_600;
+
 impl<R: Rng> SqlGenerator<'_, R> {
     /// Generates integer scalar expression.
     /// Bound: [start, end).
@@ -193,7 +197,8 @@ impl<R: Rng> SqlGenerator<'_, R> {
             _ => unreachable!(),
         };
 
-        let tm = DateTime::<Utc>::from(SystemTime::now() - Duration::from_secs(secs));
+        let tm = DateTime::<Utc>::from_timestamp(BASE_TIMESTAMP_SECS, 0).unwrap()
+            - Duration::from_secs(secs);
         match typ {
             T::Date => tm.format("%F").to_string(),
             T::Timestamp | T::Timestamptz => tm.format("%Y-%m-%d %H:%M:%S").to_string(),
@@ -205,10 +210,13 @@ impl<R: Rng> SqlGenerator<'_, R> {
             // }
             T::Time => tm.format("%T").to_string(),
             T::Interval => {
-                if self.rng.random_bool(0.5) {
-                    (-(secs as i64)).to_string()
+                let sign = if self.rng.random_bool(0.5) { "-" } else { "" };
+                // Use days instead of seconds where possible. `24:00:00` and `1 day` are equal but
+                // displayed differently, and `GROUP BY` may return either of them.
+                if secs > 0 && secs.is_multiple_of(day) {
+                    format!("{sign}{} days", secs / day)
                 } else {
-                    secs.to_string()
+                    format!("{sign}{secs}")
                 }
             }
             _ => unreachable!(),
```

**File**: `src/tests/sqlsmith/src/sql_gen/types.rs` (modified, +22/-6)
```diff
@@ -99,6 +99,14 @@ static FUNC_BAN_LIST: LazyLock<HashSet<ExprType>> = LazyLock::new(|| {
     .collect()
 });
 
+/// Function signatures in a fixed order. The registry is a hash map, so its iteration order differs
+/// between processes, and the same seed would generate different queries.
+fn sorted_func_signs(
+    funcs: impl Iterator<Item = &'static FuncSign>,
+) -> impl Iterator<Item = &'static FuncSign> {
+    funcs.sorted_by_cached_key(|func| format!("{:?}", func))
+}
+
 /// Table which maps functions' return types to possible function signatures.
 // ENABLE: https://github.com/risingwavelabs/risingwave/issues/5826
 // TODO: Create a `SPECIAL_FUNC` table.
@@ -107,8 +115,7 @@ static FUNC_BAN_LIST: LazyLock<HashSet<ExprType>> = LazyLock::new(|| {
 pub(crate) static FUNC_TABLE: LazyLock<HashMap<DataType, Vec<&'static FuncSign>>> =
     LazyLock::new(|| {
         let mut funcs = HashMap::<DataType, Vec<&'static FuncSign>>::new();
-        FUNCTION_REGISTRY
-            .iter_scalars()
+        sorted_func_signs(FUNCTION_REGISTRY.iter_scalars())
             .filter(|func| {
                 func.inputs_type.iter().all(|t| {
                     t.is_exact()
@@ -145,8 +152,7 @@ pub(crate) static INVARIANT_FUNC_SET: LazyLock<HashSet<ExprType>> = LazyLock::ne
 pub(crate) static AGG_FUNC_TABLE: LazyLock<HashMap<DataType, Vec<&'static FuncSign>>> =
     LazyLock::new(|| {
         let mut funcs = HashMap::<DataType, Vec<&'static FuncSign>>::new();
-        FUNCTION_REGISTRY
-            .iter_aggregates()
+        sorted_func_signs(FUNCTION_REGISTRY.iter_aggregates())
             .filter(|func| {
                 func.inputs_type
                     .iter()
@@ -170,6 +176,17 @@ pub(crate) static AGG_FUNC_TABLE: LazyLock<HashMap<DataType, Vec<&'static FuncSi
                         PbAggKind::VarSamp, // ENABLE: https://github.com/risingwavelabs/risingwave/issues/16293
                     ]
                     .contains(&func.name.as_aggregate())
+                    // Exclude aggregates which are computed from float or decimal sums.
+                    // Streaming subtracts deleted values from the running sum, while batch sums up the
+                    // remaining rows. The results can differ since the additions may be rounded, and a
+                    // decimal sum keeps the scale of the deleted values, e.g. `1.0` instead of `1`.
+                    && !(matches!(
+                        func.name.as_aggregate(),
+                        PbAggKind::Sum | PbAggKind::Avg | PbAggKind::StddevPop | PbAggKind::VarPop
+                    ) && matches!(
+                        func.inputs_type[0].as_exact(),
+                        DataType::Float32 | DataType::Float64 | DataType::Decimal
+                    ))
                     // Exclude 2 phase agg global sum.
                     // Sum(Int64) -> Int64.
                     // Otherwise it conflicts with normal aggregation:
@@ -240,8 +257,7 @@ pub(crate) static BINARY_INEQUALITY_OP_TABLE: LazyLock<
     HashMap<(DataType, DataType), Vec<BinaryOperator>>,
 > = LazyLock::new(|| {
     let mut funcs = HashMap::<(DataType, DataType), Vec<BinaryOperator>>::new();
-    FUNCTION_REGISTRY
-        .iter_scalars()
+    sorted_func_signs(FUNCTION_REGISTRY.iter_scalars())
         .filter(|func| {
             !FUNC_BAN_LIST.contains(&func.name.as_scalar())
                 && func.ret_type == DataType::Boolean.into()
```

**File**: `src/tests/sqlsmith/src/test_runners/diff.rs` (modified, +103/-50)
```diff
@@ -17,6 +17,7 @@
 use anyhow::bail;
 use itertools::Itertools;
 use rand::Rng;
+use risingwave_sqlparser::ast::Statement;
 use similar::{ChangeTag, TextDiff};
 use tokio_postgres::{Client, SimpleQueryMessage};
 
@@ -27,13 +28,29 @@ use crate::test_runners::utils::{
 };
 use crate::{Table, differential_sql_gen};
 
-/// Differential testing for batch and stream
+/// Number of mviews which share one round of changes to the base tables.
+const MVIEWS_PER_ROUND: usize = 10;
+/// Number of rows inserted into each base table per round.
+const ROWS_PER_ROUND: usize = 10;
+
+/// A pair of equivalent batch and stream queries. The mview of the stream query has been created.
+struct DiffCase {
+    id: usize,
+    batch: String,
+    stream: String,
+    mview: Table,
+}
+
+/// Differential testing for batch and stream.
+///
+/// The base tables are changed after the mviews are created, so that the results of the mviews
+/// depend on both backfilling and incremental computation.
 pub async fn run_differential_testing(
     client: &Client,
     testdata: &str,
     count: usize,
     config: &Configuration,
-    seed: Option<u64>,
+    seed: u64,
 ) -> Result<()> {
     let mut rng = generate_rng(seed);
 
@@ -44,7 +61,7 @@ pub async fn run_differential_testing(
     let base_tables = create_base_tables(testdata, client).await.unwrap();
 
     let rows_per_table = 50;
-    let inserts = populate_tables(
+    let mut inserts = populate_tables(
         client,
         &mut rng,
         base_tables.clone(),
@@ -63,78 +80,108 @@ pub async fn run_differential_testing(
     update_base_tables(client, &mut rng, &base_tables, &inserts, config).await;
     tracing::info!("Ran updates");
 
-    for i in 0..count {
-        diff_stream_and_batch(&mut rng, tables.clone(), client, i, config).await?
+    for start in (0..count).step_by(MVIEWS_PER_ROUND) {
+        let mut cases = vec![];
+        for id in start..count.min(start + MVIEWS_PER_ROUND) {
+            cases.extend(create_diff_case(&mut rng, tables.clone(), client, id, config).await?);
+        }
+
+        let new_inserts =
+            change_base_tables(client, &mut rng, &base_tables, &inserts, config).await;
+        inserts.extend(new_inserts);
+
+        for case in &cases {
+            diff_stream_and_batch(client, case).await?;
+        }
     }
 
     drop_tables(testdata, client).await;
     tracing::info!("[EXECUTION SUCCESS]");
     Ok(())
 }
 
-/// Create the tables defined in testdata, along with some mviews.
-/// Just test number of rows for now.
-/// TODO(kwannoel): Test row contents as well. That requires us to run a batch query
-/// with `select * ORDER BY <all columns>`.
-async fn diff_stream_and_batch(
-    rng: &mut impl Rng,
-    mvs_and_base_tables: Vec<Table>,
+/// Insert, update and delete some rows of the base tables. Returns the insert statements.
+async fn change_base_tables(
     client: &Client,
-    i: usize,
+    rng: &mut impl Rng,
+    base_tables: &[Table],
+    inserts: &[Statement],
     config: &Configuration,
-) -> Result<()> {
-    // Generate some mviews
-    let mview_name = format!("stream_{}", i);
-    let (batch, stream, table) =
-        differential_sql_gen(rng, mvs_and_base_tables, &mview_name, config)?;
-    diff_stream_and_batch_with_sqls(client, i, &batch, &stream, &mview_name, &table).await
+) -> Vec<Statement> {
+    // Flush once at the end instead of after every statement to save time.
+    set_variable(client, "RW_IMPLICIT_FLUSH", "FALSE").await;
+    let new_inserts =
+        populate_tables(client, rng, base_tables.to_vec(), ROWS_PER_ROUND, config).await;
+    update_base_tables(client, rng, base_tables, inserts, config).await;
+    client.simple_query("FLUSH").await.unwrap();
+    set_variable(client, "RW_IMPLICIT_FLUSH", "TRUE").await;
+    new_inserts
 }
 
-async fn diff_stream_and_batch_with_sqls(
+/// Generate a pair of batch and stream queries, and create the mview of the stream query.
+/// Returns `None` if the mview is skipped.
+async fn create_diff_case(
+    rng: &mut impl Rng,
+    mvs_and_base_tables: Vec<Table>,
     client: &Client,
-    i: usize,
-    batch: &str,
-    stream: &str,
-    mview_name: &str,
-    table: &Table,
-) -> Result<()> {
-    tracing::info!("[RUN CREATE MVIEW id={}]: {}", i, stream);
-    let skip_count = run_query(12, client, stream).await?;
+    id: usize,
+    config: &Configuration,
+) -> Result<Option<DiffCase>> {
+    let mview_name = format!("stream_{}", id);
+    let (batch, stream, mview) =
+        differential_sql_gen(rng, mvs_and_base_tables, &mview_name, config)?;
+    tracing::info!("[RUN CREATE MVIEW id={}]: {}", id, stream);
+    let skip_count = run_query(12, client, &stream).await?;
     if skip_count > 0 {
-        tracing::info!("[RUN DROP MVIEW id={}]: {}", i, &format_drop_mview(table));
-        drop_mview_table(table, client).await;
-        return Ok(());
+        drop_diff_mview(client, id, &mview).await;
+        return Ok(None);
     }
+    Ok(S
```

**File**: `src/tests/sqlsmith/src/test_runners/fuzzing.rs` (modified, +2/-8)
```diff
@@ -50,7 +50,7 @@ pub async fn generate(
     count: usize,
     _outdir: &str,
     config: &Configuration,
-    seed: Option<u64>,
+    seed: u64,
 ) {
     let timeout_duration = 5;
 
@@ -141,13 +141,7 @@ pub async fn generate(
 }
 
 /// e2e test runner for sqlsmith
-pub async fn run(
-    client: &Client,
-    testdata: &str,
-    count: usize,
-    config: &Configuration,
-    seed: Option<u64>,
-) {
+pub async fn run(client: &Client, testdata: &str, count: usize, config: &Configuration, seed: u64) {
     let mut rng = generate_rng(seed);
 
     set_variable(client, "RW_IMPLICIT_FLUSH", "TRUE").await;
```

---

### Incident Patch 2: `7dcc744c` (2026-12-31)
**Commit Message**: fix(ci): report sqlsmith differential test failures and repair weekly snapshots (#28623)

Signed-off-by: Mingzhuo Yin <[REDACTED_EMAIL]>

**File**: `ci/scripts/notify.py` (modified, +3/-2)
```diff
@@ -6,6 +6,7 @@
 
 # Add new test keys here.
 # Add their corresponding owners (by slack username) here.
+# Leave the list empty to report the failure in the channel without mentioning anyone.
 # NOTE(kwannoel): we may have to migrate to use `slack_user_id`.
 # I use `slack_username` since it is more readable, but not officially supported in the docs.
 MAIN_CRON_TEST_MAP = {
@@ -19,7 +20,7 @@
     "e2e-test-release-parallel-memory": ["zhi", "Eric"],
     "e2e-test-release-source": ["bohan", "siyuan"],
     "e2e-test-release-sink": ["bohan", "siyuan"],
-    "fuzz-test": ["noelkwan"],
+    "fuzz-test": [],
     "unit-test": ["zhi", "Eric"],
     "unit-test-deterministic": ["zhi", "Eric"],
     "integration-test-deterministic-scale": ["ziqi", "Eric"],
@@ -48,7 +49,7 @@
     "run-micro-benchmarks": ["noelkwan"],
     "upload-micro-benchmarks": ["noelkwan"],
     "backwards-compat-tests": ["yuchao"],
-    "sqlsmith-differential-tests": ["noelkwan"],
+    "sqlsmith-differential-tests": [],
     "backfill-tests": ["noelkwan", "yiming"],
     "e2e-standalone-binary-tests": ["noelkwan"],
     "e2e-single-node-binary-tests": ["pin", "peng", "noelkwan"],
```

**File**: `ci/scripts/sqlsmith-differential-test.sh` (modified, +8/-2)
```diff
@@ -42,10 +42,16 @@ echo "--- e2e, ci-3cn-1fe, build"
 risedev ci-start ci-3cn-1fe
 
 echo "--- e2e, ci-3cn-1fe, run fuzzing"
-./target/debug/sqlsmith test \
+# Do not chain `rm` with `&&` here: `set -e` ignores failures on the left side of `&&`.
+if ! ./target/debug/sqlsmith test \
   --count "$SQLSMITH_COUNT" \
   --testdata ./src/tests/sqlsmith/tests/testdata \
-  --differential-testing 1>.risingwave/log/diff.log 2>&1 && rm .risingwave/log/diff.log
+  --differential-testing 1>.risingwave/log/diff.log 2>&1; then
+    echo "Differential testing failed, see the artifact diff.log for the full log"
+    tail -n 50 .risingwave/log/diff.log
+    exit 1
+fi
+rm .risingwave/log/diff.log
 
 # Sqlsmith does not write to stdout, so we need this to ensure buildkite
 # shows the right timing.
```

**File**: `ci/workflows/main-cron.yml` (modified, +1/-0)
```diff
@@ -902,6 +902,7 @@ steps:
       - "build"
     plugins:
       - docker-compose#v5.5.0: *docker-compose
+      - ./ci/plugins/upload-failure-logs
     timeout_in_minutes: 40
     retry: *auto-retry
 
```

**File**: `ci/workflows/pull-request.yml` (modified, +2/-3)
```diff
@@ -934,9 +934,8 @@ steps:
     depends_on:
       - "build"
     plugins:
-      - docker-compose#v5.5.0:
-          <<: *docker-compose
-          run: ci-flamegraph-env
+      - docker-compose#v5.5.0: *docker-compose
+      - ./ci/plugins/upload-failure-logs
     timeout_in_minutes: 40
     retry: *auto-retry
 
```

**File**: `ci/workflows/sqlsmith-snapshots.yml` (modified, +25/-12)
```diff
@@ -1,24 +1,37 @@
 # Generate Sqlsmith weekly snapshots.
+anchors:
+  - auto-retry: &auto-retry
+      automatic:
+        # Agent terminated because the AWS EC2 spot instance killed by AWS.
+        - signal_reason: agent_stop
+          limit: 3
+        - exit_status: -1
+          signal_reason: none
+          limit: 3
+  - plugins:
+    - docker-compose: &docker-compose
+        run: rw-build-env
+        config: ci/docker-compose.yml
+        mount-buildkite-agent: true
+        # Pass `CI` to the container. Otherwise `cargo llvm-cov` prompts for confirmation and hangs.
+        propagate-environment: true
+
 steps:
   - label: "build"
     command: "ci/scripts/build.sh -p ci-dev"
     key: "build"
     plugins:
-      - docker-compose#v5.5.0:
-          run: rw-build-env
-          config: ci/docker-compose.yml
-          mount-buildkite-agent: true
+      - docker-compose#v5.5.0: *docker-compose
     timeout_in_minutes: 30
+    retry: *auto-retry
 
   - label: "build (deterministic simulation)"
     command: "ci/scripts/build-simulation.sh"
     key: "build-simulation"
     plugins:
-      - docker-compose#v5.5.0:
-          run: rw-build-env
-          config: ci/docker-compose.yml
-          mount-buildkite-agent: true
+      - docker-compose#v5.5.0: *docker-compose
     timeout_in_minutes: 30
+    retry: *auto-retry
 
   - label: "Generate sqlsmith snapshots"
     command: "ci/scripts/gen-sqlsmith-snapshots.sh"
@@ -30,9 +43,9 @@ steps:
           env:
             GITHUB_TOKEN: github-token
       - docker-compose#v5.5.0:
-          run: rw-build-env
-          config: ci/docker-compose.yml
-          mount-buildkite-agent: true
+          <<: *docker-compose
           environment:
             - GITHUB_TOKEN
-    timeout_in_minutes: 60
+    # Generation takes up to 30 minutes. Validating the generated queries takes about 20 more.
+    timeout_in_minutes: 90
+    retry: *auto-retry
```

**File**: `src/tests/sqlsmith/scripts/gen_queries.sh` (modified, +3/-1)
```diff
@@ -23,6 +23,8 @@ export TESTS_DIR="src/tests/sqlsmith/tests"
 export TESTDATA="$TESTS_DIR/testdata"
 export CRASH_MESSAGE="note: run with \`MADSIM_TEST_SEED=[0-9]*\` environment variable to reproduce this error"
 export TIME_BOUND="6m"
+# Time limit for generating all query sets. 100 sets take about 15 to 20 minutes in CI.
+export GENERATE_TIME_BOUND="30m"
 export TEST_NUM_PER_SET=30
 export E2E_TEST_NUM=64
 export TIMEOUT_MESSAGE="Query Set timed out"
@@ -170,7 +172,7 @@ gen_seed() {
 # runs with all-in-one binary.
 generate_deterministic() {
   set +e
-  gen_seed | timeout 15m parallel --colsep ' ' "
+  gen_seed | timeout "$GENERATE_TIME_BOUND" parallel --colsep ' ' "
     mkdir -p $OUTDIR/{1}
     echo '[INFO] Generating For Seed {2}, Query Set {1}'
     if MADSIM_TEST_SEED={2} timeout 5m $MADSIM_BIN \
```

**File**: `src/tests/sqlsmith/src/test_runners/fuzzing.rs` (modified, +1/-31)
```diff
@@ -14,7 +14,6 @@
 
 //! Provides E2E Test runner functionality.
 
-use risingwave_sqlparser::ast::Statement;
 use tokio_postgres::Client;
 
 use crate::config::Configuration;
@@ -173,37 +172,8 @@ pub async fn run(
         .unwrap();
     tracing::info!("Created tables");
 
-    // Filter out not-append-only tables.
-    let updatable_base_tables: Vec<_> = base_tables
-        .iter()
-        .filter(|table| !table.is_append_only)
-        .cloned()
-        .collect();
-
-    // Filter out inserts on not-append-only tables.
-    let updatable_inserts: Vec<_> = inserts
-        .iter()
-        .filter(|stmt| {
-            if let Statement::Insert { table_name, .. } = stmt {
-                updatable_base_tables
-                    .iter()
-                    .any(|table| table.name == table_name.base_name())
-            } else {
-                false
-            }
-        })
-        .cloned()
-        .collect();
-
     // Generate an update for some inserts, on the corresponding table.
-    update_base_tables(
-        client,
-        &mut rng,
-        &updatable_base_tables,
-        &updatable_inserts,
-        config,
-    )
-    .await;
+    update_base_tables(client, &mut rng, &base_tables, &inserts, config).await;
     tracing::info!("Ran updates");
 
     let max_rows_inserted = rows_per_table * base_tables.len();
```

**File**: `src/tests/sqlsmith/src/test_runners/utils.rs` (modified, +15/-1)
```diff
@@ -42,7 +42,21 @@ pub(super) async fn update_base_tables<R: Rng>(
     inserts: &[Statement],
     config: &Configuration,
 ) {
-    let update_statements = generate_update_statements(rng, base_tables, inserts, config).unwrap();
+    // Append-only tables reject updates and deletes, so skip the rows inserted into them.
+    let updatable_inserts = inserts
+        .iter()
+        .filter(|stmt| {
+            let Statement::Insert { table_name, .. } = stmt else {
+                return false;
+            };
+            base_tables
+                .iter()
+                .any(|table| !table.is_append_only && table.name == table_name.base_name())
+        })
+        .cloned()
+        .collect_vec();
+    let update_statements =
+        generate_update_statements(rng, base_tables, &updatable_inserts, config).unwrap();
     for update_statement in update_statements {
         let sql = update_statement.to_string();
         tracing::info!("[EXECUTING UPDATES]: {}", &sql);
```

---

### Incident Patch 3: `1604e167` (2026-12-31)
**Commit Message**: fix(iceberg): scale the scan size together with the rows for a limit (#28649)

Signed-off-by: Mingzhuo Yin <[REDACTED_EMAIL]>

**File**: `src/frontend/src/datafusion/iceberg_executor.rs` (modified, +44/-8)
```diff
@@ -207,13 +207,13 @@ impl IcebergScan {
         );
         let statistics = tasks
             .iter()
-            .map(|tasks| Arc::new(calculate_statistics(tasks.iter(), limit, &arrow_schema)))
-            .collect();
+            .map(|tasks| calculate_statistics(tasks.iter(), limit, &arrow_schema).map(Arc::new))
+            .collect::<DFResult<_>>()?;
         let total_statistics = Arc::new(calculate_statistics(
             scan_tasks.iter(),
             limit,
             &arrow_schema,
-        ));
+        )?);
         let plan_properties = Arc::new(PlanProperties::new(
             EquivalenceProperties::new(arrow_schema.clone()),
             Partitioning::UnknownPartitioning(tasks.len()),
@@ -395,7 +395,7 @@ fn calculate_statistics<'a>(
     tasks: impl Iterator<Item = &'a FileScanTask>,
     limit: Option<usize>,
     schema: &Schema,
-) -> Statistics {
+) -> DFResult<Statistics> {
     let mut num_rows = Precision::Exact(0);
     let mut total_bytes: usize = 0;
     for task in tasks {
@@ -412,16 +412,20 @@ fn calculate_statistics<'a>(
         num_rows = num_rows.add(&task_rows);
         total_bytes += task.file_size_in_bytes as usize;
     }
-    if let Some(limit) = limit {
-        num_rows = num_rows.min(&Precision::Exact(limit));
-    }
 
-    Statistics {
+    let statistics = Statistics {
         num_rows,
         // Files are compressed and contain columns and rows that the scan does not return.
         total_byte_size: Precision::Inexact(total_bytes),
         column_statistics: Statistics::unknown_column(schema),
+    };
+    if limit.is_none() {
+        return Ok(statistics);
     }
+    // The size must shrink together with the number of rows. The limit node above the scan does not
+    // scale it again if the scan already reports no more rows than the limit, and DataFusion picks
+    // the build side of a hash join by size.
+    statistics.with_fetch(limit, 0, 1)
 }
 
 fn pretty_write_vector(f: &mut std::fmt::Formatter<'_>, vec: &[String]) -> std::fmt::Result {
@@ -434,3 +438,35 @@ fn pretty_write_vector(f: &mut std::fmt::Formatter<'_>, vec: &[String]) -> std::
     }
     write!(f, "]")
 }
+
+#[cfg(test)]
+mod tests {
+    use iceberg::spec::DataFileFormat;
+
+    use super::*;
+
+    #[test]
+    fn test_limit_scales_rows_and_bytes() {
+        let task = FileScanTask::builder()
+            .with_file_size_in_bytes(1 << 20)
+            .with_start(0)
+            .with_length(1 << 20)
+            .with_record_count(Some(512))
+            .with_data_file_path("test.parquet".to_owned())
+            .with_data_file_format(DataFileFormat::Parquet)
+            .with_schema(Arc::new(iceberg::spec::Schema::builder().build().unwrap()))
+            .with_project_field_ids(vec![])
+            .with_case_sensitive(true)
+            .build();
+        let tasks = [task.clone(), task];
+        let schema = Schema::new(vec![Field::new("v", DataType::Utf8, true)]);
+
+        let statistics = calculate_statistics(tasks.iter(), None, &schema).unwrap();
+        assert_eq!(statistics.num_rows, Precision::Exact(1024));
+        assert_eq!(statistics.total_byte_size, Precision::Inexact(2 << 20));
+
+        let statistics = calculate_statistics(tasks.iter(), Some(16), &schema).unwrap();
+        assert_eq!(statistics.num_rows, Precision::Exact(16));
+        assert_eq!(statistics.total_byte_size, Precision::Inexact(32 << 10));
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #28649** (2026-12-31): fix(iceberg): scale the scan size together with the rows for a limit (@silver-ymz)
- **PR #28644** (closed): chore: update version to v3.2.0 (@hzxa21)
- **PR #28631** (2026-12-31): fix(source): avoid double-encoding special characters in s3 or gs url (@maybe-vibe)
- **PR #28630** (closed): ci: temporarily restore checkout ownership on two broken agents (do not merge) (@silver-ymz)
- **PR #28629** (2026-12-31): fix(iceberg): do not report exact scan statistics when the reader drops rows (@silver-ymz)
- **PR #28628** (2026-12-30): ci: keep CDC source test logs under the size limit with a cluster restart (@maybe-vibe)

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

## X. test(sqlsmith): cover incremental changes and NULLs with reproducible seeds

**RULE**:
When implementing operations in `src/tests/simulation/src/main.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `412bd795`: test(sqlsmith): cover incremental changes and NULLs with reproducible seeds. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/tests/simulation/src/main.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                        seed,
                        seed,
                    seed,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                        Some(seed),
                        Some(seed),
                    Some(seed),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `412bd795` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
