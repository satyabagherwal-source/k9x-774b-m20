# Domain I — Content & Information Intelligence: Content & Information Intelligence: risingwavelabs-risingwave-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T10:56:38.792Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T10:56:38.792Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs-risingwave-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source**: github ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Source Version**: `056dde65`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T10:56:29.421Z  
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
> **Harvest Timestamp**: 2026-11-30T10:56:29.414Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `risingwavelabs/risingwave`
- **Description**: Event streaming platform for agentic AI. Continuously ingest, transform, and serve event streams in real time, at scale.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9435 stars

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

### Incident Patch 1: `056dde65` (2026-11-30)
**Commit Message**: fix(cdc): report schema change outcomes in logs (#28027)

**File**: `proto/ddl_service.proto` (modified, +17/-1)
```diff
@@ -684,7 +684,23 @@ message AutoSchemaChangeRequest {
   SchemaChangeEnvelope schema_change = 1;
 }
 
-message AutoSchemaChangeResponse {}
+message AutoSchemaChangeResult {
+  enum Outcome {
+    UNSPECIFIED = 0;
+    NOOP = 1;
+    APPLIED = 2;
+    FAILED = 3;
+  }
+
+  string cdc_table_id = 1;
+  // Absent when no catalog table matches the upstream CDC table.
+  optional uint32 table_id = 2;
+  Outcome outcome = 3;
+}
+
+message AutoSchemaChangeResponse {
+  repeated AutoSchemaChangeResult results = 1;
+}
 
 message AlterDatabaseParamRequest {
   uint32 database_id = 1;
```

**File**: `src/meta/service/src/ddl_service.rs` (modified, +33/-2)
```diff
@@ -41,6 +41,7 @@ use risingwave_pb::catalog::table::{CdcTableType as PbCdcTableType, OptionalAsso
 use risingwave_pb::catalog::{Comment, Connection, PbCreateType, Secret, Table};
 use risingwave_pb::common::WorkerType;
 use risingwave_pb::common::worker_node::State;
+use risingwave_pb::ddl_service::auto_schema_change_result::Outcome as SchemaChangeOutcome;
 use risingwave_pb::ddl_service::create_iceberg_table_request::{PbSinkJobInfo, PbTableJobInfo};
 use risingwave_pb::ddl_service::ddl_service_server::DdlService;
 use risingwave_pb::ddl_service::drop_table_request::PbSourceId;
@@ -1357,6 +1358,7 @@ impl DdlService for DdlServiceImpl {
             ));
         };
 
+        let mut results = Vec::new();
         for table_change in schema_change.table_changes {
             for c in &table_change.columns {
                 let c = ColumnCatalog::from(c.clone());
@@ -1388,6 +1390,14 @@ impl DdlService for DdlServiceImpl {
                 .get_table_catalog_by_cdc_table_id(&table_change.cdc_table_id)
                 .await?;
 
+            if tables.is_empty() {
+                results.push(AutoSchemaChangeResult {
+                    cdc_table_id: table_change.cdc_table_id.clone(),
+                    table_id: None,
+                    outcome: SchemaChangeOutcome::Noop as _,
+                });
+            }
+
             for table in tables {
                 // Since we only support `ADD` and `DROP` column, we check whether the new columns and the original columns
                 // is a subset of the other.
@@ -1503,16 +1513,24 @@ impl DdlService for DdlServiceImpl {
                 }
                 // skip the schema change if there is no change to original columns
                 if original_columns == new_columns {
-                    tracing::warn!(target: "auto_schema_change",
+                    tracing::debug!(target: "auto_schema_change",
                                    table_id = %table.id,
                                    cdc_table_id = table.cdc_table_id,
                                    upstraem_ddl = table_change.upstream_ddl,
                                     original_columns = ?original_columns,
                                     new_columns = ?new_columns,
                                    "No change to columns, skipping the schema change");
+                    results.push(AutoSchemaChangeResult {
+                        cdc_table_id: table_change.cdc_table_id.clone(),
+                        table_id: Some(table.id),
+                        outcome: SchemaChangeOutcome::Noop as _,
+                    });
                     continue;
                 }
 
+                // Planning/replacement failures are logged below without failing the whole RPC.
+                // Only a completed replacement can be reported as applied.
+                let mut outcome = SchemaChangeOutcome::Failed;
                 let latency_timer = self
                     .meta_metrics
                     .auto_schema_change_latency
@@ -1549,6 +1567,7 @@ impl DdlService for DdlServiceImpl {
 
                             match replace_res {
                                 Ok(_) => {
+                                    outcome = SchemaChangeOutcome::Applied;
                                     tracing::info!(
                                         target: "auto_schema_change",
                                         table_id = %table.id,
@@ -1583,6 +1602,13 @@ impl DdlService for DdlServiceImpl {
                                     );
                                 }
                             };
+                        } else {
+                            tracing::error!(
+                                target: "auto_schema_change",
+                                table_id = %table.id,
+                                cdc_table_id = table_change.cdc_table_id,
+                                "frontend returned no replacement plan",
+                            );
                         }
                     }
                     Err(e) => {
@@ -1606,10 +1632,15 @@ impl DdlService for DdlServiceImpl {
                         );
                     }
                 };
+                results.push(AutoSchemaChangeResult {
+                    cdc_table_id: table_change.cdc_table_id.clone(),
+                    table_id: Some(table.id),
+                    outcome: outcome as _,
+                });
             }
         }
 
-        Ok(Response::new(AutoSchemaChangeResponse {}))
+        Ok(Response::new(AutoSchemaChangeResponse { results }))
     }
 
     async fn wait_iceberg_pk_index_sink_epoch(
```

**File**: `src/prost/build.rs` (modified, +3/-0)
```diff
@@ -260,6 +260,9 @@ for_all_wrapped_id_fields! (
             src_object_id: ObjectId,
             dst_object_id: ObjectId,
         }
+        AutoSchemaChangeResult {
+            table_id: TableId,
+        }
         CompactIcebergTableRequest {
             sink_id: SinkId,
         }
```

**File**: `src/rpc_client/src/meta_client.rs` (modified, +5/-3)
```diff
@@ -828,12 +828,14 @@ impl MetaClient {
             .ok_or_else(|| anyhow!("wait version not set"))?)
     }
 
-    pub async fn auto_schema_change(&self, schema_change: SchemaChangeEnvelope) -> Result<()> {
+    pub async fn auto_schema_change(
+        &self,
+        schema_change: SchemaChangeEnvelope,
+    ) -> Result<AutoSchemaChangeResponse> {
         let request = AutoSchemaChangeRequest {
             schema_change: Some(schema_change),
         };
-        let _ = self.inner.auto_schema_change(request).await?;
-        Ok(())
+        self.inner.auto_schema_change(request).await
     }
 
     /// Block until the pk-index sink `sink_id`'s database has committed through `epoch`, returning
```

**File**: `src/stream/src/executor/source/reader_stream.rs` (modified, +27/-8)
```diff
@@ -27,6 +27,7 @@ use risingwave_connector::source::{
     CreateSplitReaderResult, SourceContext, SourceCtrlOpts, SourceReaderEvent, SplitId, SplitImpl,
     SplitMetaData, StreamChunkWithState,
 };
+use risingwave_pb::ddl_service::auto_schema_change_result::Outcome as SchemaChangeOutcome;
 use thiserror_ext::AsReport;
 use tokio::sync::{mpsc, oneshot};
 
@@ -108,25 +109,43 @@ impl StreamReaderBuilder {
             // spawn a task to handle schema change event from source parser
             let _join_handle = tokio::task::spawn(async move {
                 while let Some((schema_change, finish_tx)) = schema_change_rx.recv().await {
-                    let table_ids = schema_change.table_ids();
-                    tracing::info!(
-                        target: "auto_schema_change",
-                        "recv a schema change event for tables: {:?}", table_ids);
                     // TODO: retry on rpc error
                     if let Some(ref meta_client) = meta_client {
                         match meta_client
                             .auto_schema_change(schema_change.to_protobuf())
                             .await
                         {
-                            Ok(_) => {
-                                tracing::info!(
-                                    target: "auto_schema_change",
-                                    "schema change success for tables: {:?}", table_ids);
+                            Ok(response) => {
+                                for result in response.results {
+                                    match result.outcome() {
+                                        SchemaChangeOutcome::Noop => tracing::debug!(
+                                            target: "auto_schema_change",
+                                            cdc_table_id = result.cdc_table_id,
+                                            table_id = ?result.table_id,
+                                            "schema change skipped: no catalog change"),
+                                        SchemaChangeOutcome::Applied => tracing::info!(
+                                            target: "auto_schema_change",
+                                            cdc_table_id = result.cdc_table_id,
+                                            table_id = ?result.table_id,
+                                            "schema change success"),
+                                        SchemaChangeOutcome::Failed => tracing::error!(
+                                            target: "auto_schema_change",
+                                            cdc_table_id = result.cdc_table_id,
+                                            table_id = ?result.table_id,
+                                            "schema change failed; see Meta logs for details"),
+                                        SchemaChangeOutcome::Unspecified => tracing::warn!(
+                                            target: "auto_schema_change",
+                                            cdc_table_id = result.cdc_table_id,
+                                            table_id = ?result.table_id,
+                                            "schema change outcome is unknown"),
+                                    }
+                                }
                                 let _ = finish_tx.send(());
                             }
                             Err(e) => {
                                 tracing::error!(
                                     target: "auto_schema_change",
+                                    cdc_table_ids = ?schema_change.table_ids(),
                                     error = %e.as_report(), "schema change error");
 
                                 let _ = finish_tx.send(());
```

**File**: `src/tests/simulation/tests/integration_tests/cdc_schema_change.rs` (added, +152/-0)
```diff
@@ -0,0 +1,152 @@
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
+use std::sync::Arc;
+
+use anyhow::Result;
+use risingwave_common::catalog::{ColumnCatalog, ColumnDesc, ColumnId};
+use risingwave_common::config::RwConfig;
+use risingwave_common::types::DataType;
+use risingwave_common::util::addr::HostAddr;
+use risingwave_common::util::meta_addr::MetaAddressStrategy;
+use risingwave_meta_model::table;
+use risingwave_pb::common::WorkerType;
+use risingwave_pb::common::worker_node::Property;
+use risingwave_pb::ddl_service::auto_schema_change_result::Outcome;
+use risingwave_pb::ddl_service::table_schema_change::TableChangeType;
+use risingwave_pb::ddl_service::{SchemaChangeEnvelope, TableSchemaChange};
+use risingwave_rpc_client::MetaClient;
+use risingwave_simulation::cluster::{Cluster, Configuration};
+use sea_orm::sea_query::Expr;
+use sea_orm::{ColumnTrait, Database, EntityTrait, QueryFilter};
+
+#[tokio::test]
+async fn test_cdc_schema_change_outcomes() -> Result<()> {
+    let mut cluster = Cluster::start(Configuration::default()).await?;
+    let names = ["cdc_noop", "cdc_applied", "cdc_failed"];
+    for name in names {
+        cluster
+            .run(format!(
+                "CREATE TABLE {name} (id INT PRIMARY KEY, payload VARCHAR)"
+            ))
+            .await?;
+    }
+
+    // Associate ordinary test tables with CDC IDs to exercise the Meta/Frontend RPC path
+    // without running an external CDC connector, which is unavailable in madsim.
+    let db = Database::connect(format!(
+        "sqlite://{}?mode=rw",
+        cluster.meta_sqlite_path().display()
+    ))
+    .await?;
+    let mut table_ids = Vec::new();
+    for name in names {
+        let table = table::Entity::find()
+            .filter(table::Column::Name.eq(name))
+            .one(&db)
+            .await?
+            .unwrap();
+        table_ids.push(table.table_id);
+        let updated = table::Entity::update_many()
+            .col_expr(
+                table::Column::CdcTableId,
+                Expr::value(format!("1.public.{name}")),
+            )
+            .filter(table::Column::TableId.eq(table.table_id))
+            .exec(&db)
+            .await?;
+        assert_eq!(updated.rows_affected, 1);
+    }
+    db.close().await?;
+
+    cluster
+        .run_on_client(async move {
+            let (meta_client, _) = MetaClient::register_new(
+                "http://meta-1:5690".parse::<MetaAddressStrategy>()?,
+                WorkerType::RiseCtl,
+                &"cdc-outcomes-test:0".parse::<HostAddr>()?,
+                Property::default(),
+                Arc::new(RwConfig::default().meta),
+            )
+            .await;
+            let column = |name, data_type| {
+                ColumnCatalog::visible(ColumnDesc::named(name, ColumnId::placeholder(), data_type))
+                    .to_protobuf()
+            };
+            let change = |name, columns| TableSchemaChange {
+                change_type: TableChangeType::Alter as _,
+                cdc_table_id: format!("1.public.{name}"),
+                columns,
+                upstream_ddl: "UNKNOWN_DDL".to_owned(),
+            };
+            let columns = vec![
+                column("id", DataType::Int32),
+                column("payload", DataType::Varchar),
+            ];
+            let mut added_columns = columns.clone();
+            added_columns.push(column("added", DataType::Int32));
+            let response = meta_client
+                .auto_schema_change(SchemaChangeEnvelope {
+                    table_changes: vec![
+                        change("cdc_noop", columns.clone()),
+                        change("cdc_applied", added_columns),
+                        // Dropping the primary key passes the subset check but fails planning.
+                        change("cdc_failed", vec![column("payload", DataType::Varchar)]),
+                        change("cdc_missing", columns.clone()),
+                    ],
+                })
+                .await?;
+            let outcomes: Vec<_> = response
+                .results
+                .iter()
+                .map(|result| {
+                    (
+                        result.cdc_table_id.as_str(),
+                        result.table_id,
+                        result.outcome(),
+                    )
+                })
+                .collect();
+            assert_eq!(
+                outc
```

**File**: `src/tests/simulation/tests/integration_tests/main.rs` (modified, +1/-0)
```diff
@@ -22,6 +22,7 @@
 
 mod backfill_tests;
 mod batch;
+mod cdc_schema_change;
 mod compaction;
 mod default_parallelism;
 mod license_cpu_limit;
```

---

### Incident Patch 2: `efe40c2a` (2026-11-30)
**Commit Message**: fix(optimizer): restrict group key simplification to batch plans (#27888)

Signed-off-by: StandingMan <[REDACTED_EMAIL]>

**File**: `e2e_test/streaming/except.slt` (modified, +38/-0)
```diff
@@ -47,3 +47,41 @@ drop table t1;
 
 statement ok
 drop table t2;
+
+statement ok
+create table inventory (sku int primary key, stock int);
+
+statement ok
+insert into inventory values (42, 314), (99, 2718);
+
+statement ok
+create materialized view regional_stock as
+select sku, stock from inventory
+except
+select sku, stock from inventory where sku = 99;
+
+query II
+select * from regional_stock;
+----
+42 314
+
+statement ok
+insert into inventory values (42, null);
+
+query II
+select * from regional_stock;
+----
+42 NULL
+
+query II
+select sku, stock from inventory
+except
+select sku, stock from inventory where sku = 99;
+----
+42 NULL
+
+statement ok
+drop materialized view regional_stock;
+
+statement ok
+drop table inventory;
```

**File**: `src/frontend/planner_test/tests/testdata/output/agg.yaml` (modified, +16/-16)
```diff
@@ -1478,14 +1478,14 @@
             └─BatchSortAgg { group_key: [lineitem.l_orderkey], aggs: [internal_last_seen_value(lineitem.l_commitdate)] }
               └─BatchScan { table: lineitem, columns: [lineitem.l_orderkey, lineitem.l_commitdate], distribution: UpstreamHashShard(lineitem.l_orderkey) }
   stream_plan: |-
-    StreamMaterialize { columns: [col_0, internal_last_seen_value(lineitem.l_commitdate)(hidden)], stream_key: [internal_last_seen_value(lineitem.l_commitdate)], pk_columns: [internal_last_seen_value(lineitem.l_commitdate)], pk_conflict: NoCheck }
-    └─StreamProject { exprs: [max(max(internal_last_seen_value(lineitem.l_commitdate))), internal_last_seen_value(lineitem.l_commitdate)] }
-      └─StreamHashAgg { group_key: [internal_last_seen_value(lineitem.l_commitdate)], aggs: [max(max(internal_last_seen_value(lineitem.l_commitdate))), count] }
-        └─StreamExchange { dist: HashShard(internal_last_seen_value(lineitem.l_commitdate)) }
-          └─StreamHashAgg { group_key: [internal_last_seen_value(lineitem.l_commitdate), _vnode], aggs: [max(internal_last_seen_value(lineitem.l_commitdate)), count] }
-            └─StreamProject { exprs: [lineitem.l_orderkey, internal_last_seen_value(lineitem.l_commitdate), Vnode(lineitem.l_orderkey) as _vnode] }
-              └─StreamHashAgg { group_key: [lineitem.l_orderkey], aggs: [internal_last_seen_value(lineitem.l_commitdate), count] }
-                └─StreamTableScan { table: lineitem, columns: [lineitem.l_orderkey, lineitem.l_commitdate], stream_scan_type: SnapshotBackfill, stream_key: [lineitem.l_orderkey], pk: [l_orderkey], dist: UpstreamHashShard(lineitem.l_orderkey) }
+    StreamMaterialize { columns: [col_0, lineitem.l_commitdate(hidden)], stream_key: [lineitem.l_commitdate], pk_columns: [lineitem.l_commitdate], pk_conflict: NoCheck }
+    └─StreamProject { exprs: [max(max(lineitem.l_commitdate)), lineitem.l_commitdate] }
+      └─StreamHashAgg { group_key: [lineitem.l_commitdate], aggs: [max(max(lineitem.l_commitdate)), count] }
+        └─StreamExchange { dist: HashShard(lineitem.l_commitdate) }
+          └─StreamHashAgg { group_key: [lineitem.l_commitdate, _vnode], aggs: [max(lineitem.l_commitdate), count] }
+            └─StreamProject { exprs: [lineitem.l_orderkey, lineitem.l_tax, lineitem.l_commitdate, lineitem.l_shipinstruct, Vnode(lineitem.l_orderkey) as _vnode], noop_update_hint: true }
+              └─StreamHashAgg { group_key: [lineitem.l_orderkey, lineitem.l_tax, lineitem.l_commitdate, lineitem.l_shipinstruct], aggs: [count] }
+                └─StreamTableScan { table: lineitem, columns: [lineitem.l_orderkey, lineitem.l_tax, lineitem.l_commitdate, lineitem.l_shipinstruct], stream_scan_type: SnapshotBackfill, stream_key: [lineitem.l_orderkey], pk: [l_orderkey], dist: UpstreamHashShard(lineitem.l_orderkey) }
 - name: two phase agg on hop window input should use two phase agg
   sql: |
     SET QUERY_MODE TO DISTRIBUTED;
@@ -1836,10 +1836,10 @@
       └─BatchSortAgg { group_key: [t.id], aggs: [count] }
         └─BatchScan { table: t, columns: [t.id], distribution: UpstreamHashShard(t.id) }
   stream_plan: |-
-    StreamMaterialize { columns: [count, t.id(hidden)], stream_key: [t.id], pk_columns: [t.id], pk_conflict: NoCheck }
-    └─StreamProject { exprs: [count, t.id] }
-      └─StreamHashAgg { group_key: [t.id], aggs: [count] }
-        └─StreamTableScan { table: t, columns: [t.id], stream_scan_type: SnapshotBackfill, stream_key: [t.id], pk: [id], dist: UpstreamHashShard(t.id) }
+    StreamMaterialize { columns: [count, t.id(hidden), t.a(hidden), t.b(hidden)], stream_key: [t.id, t.a, t.b], pk_columns: [t.id, t.a, t.b], pk_conflict: NoCheck }
+    └─StreamProject { exprs: [count, t.id, t.a, t.b] }
+      └─StreamHashAgg { group_key: [t.id, t.a, t.b], aggs: [count] }
+        └─StreamTableScan { table: t, columns: [t.id, t.a, t.b], stream_scan_type: SnapshotBackfill, stream_key: [t.id], pk: [id], dist: UpstreamHashShard(t.id) }
 - sql: |
     CREATE TABLE t (a int, b int);
     SELECT a, sum((sum(b))) OVER (PARTITION BY a ORDER BY a) FROM t GROUP BY a;
@@ -2367,7 +2367,7 @@
     LogicalAgg { group_key: [m7.a], aggs: [internal_last_seen_value(m7.b), count] }
     └─LogicalScan { table: m7, columns: [m7.a, m7.b], predicate: (m7.a > 0:Int32), cardinality: 1..=1 }
   optimized_logical_plan_for_stream: |-
-    LogicalAgg { group_key: [m7.a], aggs: [internal_last_seen_value(m7.b), count] }
+    LogicalAgg { group_key: [m7.a, m7.b], aggs: [count] }
     └─LogicalScan { table: m7, columns: [m7.a, m7.b], predicate: (m7.a > 0:Int32), cardinality: 1..=1 }
   batch_plan: |-
     BatchExchange { order: [], dist: Single }
@@ -2376,8 +2376,8 @@
         └─BatchFilter { predicate: (m7.a > 0:Int32) }
           └─BatchScan { table: m7, columns: [m7.a, m7.b], distribution: Single }
   stream_plan: |-
-    StreamMaterialize { columns: [a, b, count], stream_key: [a], pk_columns: [a], pk_conflict: NoCheck }
-    └─StreamHashAgg { group_key: [m7.a]
```

**File**: `src/frontend/planner_test/tests/testdata/output/except.yaml` (modified, +24/-29)
```diff
@@ -123,47 +123,42 @@
         └─BatchExchange { order: [], dist: UpstreamHashShard(t1.a) }
           └─BatchScan { table: t1, columns: [t1.a, t1.b, t1.c], distribution: UpstreamHashShard(t1.a) }
   stream_plan: |-
-    StreamMaterialize { columns: [a, b, c], stream_key: [a], pk_columns: [a], pk_conflict: NoCheck }
-    └─StreamProject { exprs: [t1.a, internal_last_seen_value(t1.b), internal_last_seen_value(t1.c)] }
-      └─StreamHashAgg { group_key: [t1.a], aggs: [internal_last_seen_value(t1.b), internal_last_seen_value(t1.c), count] }
-        └─StreamExchange { dist: HashShard(t1.a) }
-          └─StreamHashJoin { type: LeftAnti, predicate: t1.a IS NOT DISTINCT FROM t2.a AND t1.b IS NOT DISTINCT FROM t2.b AND t1.c IS NOT DISTINCT FROM t2.c, output: all }
-            ├─StreamExchange { dist: HashShard(t1.a, t1.b, t1.c) }
-            │ └─StreamTableScan { table: t1, columns: [t1.a, t1.b, t1.c], stream_scan_type: SnapshotBackfill, stream_key: [t1.a], pk: [a], dist: UpstreamHashShard(t1.a) }
-            └─StreamExchange { dist: HashShard(t2.a, t2.b, t2.c) }
-              └─StreamTableScan { table: t2, columns: [t2.a, t2.b, t2.c], stream_scan_type: SnapshotBackfill, stream_key: [t2.a], pk: [a], dist: UpstreamHashShard(t2.a) }
+    StreamMaterialize { columns: [a, b, c], stream_key: [a, b, c], pk_columns: [a, b, c], pk_conflict: NoCheck }
+    └─StreamProject { exprs: [t1.a, t1.b, t1.c], noop_update_hint: true }
+      └─StreamHashAgg { group_key: [t1.a, t1.b, t1.c], aggs: [count] }
+        └─StreamHashJoin { type: LeftAnti, predicate: t1.a IS NOT DISTINCT FROM t2.a AND t1.b IS NOT DISTINCT FROM t2.b AND t1.c IS NOT DISTINCT FROM t2.c, output: all }
+          ├─StreamExchange { dist: HashShard(t1.a, t1.b, t1.c) }
+          │ └─StreamTableScan { table: t1, columns: [t1.a, t1.b, t1.c], stream_scan_type: SnapshotBackfill, stream_key: [t1.a], pk: [a], dist: UpstreamHashShard(t1.a) }
+          └─StreamExchange { dist: HashShard(t2.a, t2.b, t2.c) }
+            └─StreamTableScan { table: t2, columns: [t2.a, t2.b, t2.c], stream_scan_type: SnapshotBackfill, stream_key: [t2.a], pk: [a], dist: UpstreamHashShard(t2.a) }
   stream_dist_plan: |+
     Fragment 0
-    StreamMaterialize { columns: [a, b, c], stream_key: [a], pk_columns: [a], pk_conflict: NoCheck }
-    └── StreamProject { exprs: [t1.a, internal_last_seen_value(t1.b), internal_last_seen_value(t1.c)] }
-        └── StreamHashAgg { group_key: [t1.a], aggs: [internal_last_seen_value(t1.b), internal_last_seen_value(t1.c), count] }
-            ├── tables: [ HashAggState: 0 ]
-            └── StreamExchange Hash([0]) from 1
+    StreamMaterialize { columns: [a, b, c], stream_key: [a, b, c], pk_columns: [a, b, c], pk_conflict: NoCheck }
+    └── StreamProject { exprs: [t1.a, t1.b, t1.c], noop_update_hint: true }
+        └── StreamHashAgg { group_key: [t1.a, t1.b, t1.c], aggs: [count] } { tables: [ HashAggState: 0 ] }
+            └── StreamHashJoin { type: LeftAnti, predicate: t1.a IS NOT DISTINCT FROM t2.a AND t1.b IS NOT DISTINCT FROM t2.b AND t1.c IS NOT DISTINCT FROM t2.c, output: all }
+                ├── tables: [ HashJoinLeft: 1, HashJoinDegreeLeft: 2, HashJoinRight: 3, HashJoinDegreeRight: 4 ]
+                ├── StreamExchange Hash([0, 1, 2]) from 1
+                └── StreamExchange Hash([0, 1, 2]) from 2
 
     Fragment 1
-    StreamHashJoin { type: LeftAnti, predicate: t1.a IS NOT DISTINCT FROM t2.a AND t1.b IS NOT DISTINCT FROM t2.b AND t1.c IS NOT DISTINCT FROM t2.c, output: all }
-    ├── tables: [ HashJoinLeft: 1, HashJoinDegreeLeft: 2, HashJoinRight: 3, HashJoinDegreeRight: 4 ]
-    ├── StreamExchange Hash([0, 1, 2]) from 2
-    └── StreamExchange Hash([0, 1, 2]) from 3
-
-    Fragment 2
     StreamTableScan { table: t1, columns: [t1.a, t1.b, t1.c], stream_scan_type: SnapshotBackfill, stream_key: [t1.a], pk: [a], dist: UpstreamHashShard(t1.a) }
     ├── tables: [ StreamScan: 5 ]
     ├── Upstream
     └── BatchPlanNode
 
-    Fragment 3
+    Fragment 2
     StreamTableScan { table: t2, columns: [t2.a, t2.b, t2.c], stream_scan_type: SnapshotBackfill, stream_key: [t2.a], pk: [a], dist: UpstreamHashShard(t2.a) }
     ├── tables: [ StreamScan: 6 ]
     ├── Upstream
     └── BatchPlanNode
 
     Table 0
-    ├── columns: [ t1_a, internal_last_seen_value(t1_b), internal_last_seen_value(t1_c), count, _rw_timestamp ]
-    ├── primary key: [ $0 ASC ]
-    ├── value indices: [ 1, 2, 3 ]
-    ├── distribution key: [ 0 ]
-    └── read pk prefix len hint: 1
+    ├── columns: [ t1_a, t1_b, t1_c, count, _rw_timestamp ]
+    ├── primary key: [ $0 ASC, $1 ASC, $2 ASC ]
+    ├── value indices: [ 3 ]
+    ├── distribution key: [ 0, 1, 2 ]
+    └── read pk prefix len hint: 3
 
     Table 1
     ├── columns: [ t1_a, t1_b, t1_c, _rw_timestamp ]
@@ -211,10 +206,10 @@
 
     Table 4294967294
     ├── columns: [ a, b, c, _rw_timestamp ]
-    ├── primary key: [ $0 ASC ]
+    ├── primary key: [ $0 ASC, $1 ASC, $2 ASC ]
     ├── value indices: [ 0, 1, 2 ]
-    ├─
```

**File**: `src/frontend/planner_test/tests/testdata/output/intersect.yaml` (modified, +24/-29)
```diff
@@ -123,47 +123,42 @@
         └─BatchExchange { order: [], dist: UpstreamHashShard(t1.a) }
           └─BatchScan { table: t1, columns: [t1.a, t1.b, t1.c], distribution: UpstreamHashShard(t1.a) }
   stream_plan: |-
-    StreamMaterialize { columns: [a, b, c], stream_key: [a], pk_columns: [a], pk_conflict: NoCheck }
-    └─StreamProject { exprs: [t1.a, internal_last_seen_value(t1.b), internal_last_seen_value(t1.c)] }
-      └─StreamHashAgg { group_key: [t1.a], aggs: [internal_last_seen_value(t1.b), internal_last_seen_value(t1.c), count] }
-        └─StreamExchange { dist: HashShard(t1.a) }
-          └─StreamHashJoin { type: LeftSemi, predicate: t1.a IS NOT DISTINCT FROM t2.a AND t1.b IS NOT DISTINCT FROM t2.b AND t1.c IS NOT DISTINCT FROM t2.c, output: all }
-            ├─StreamExchange { dist: HashShard(t1.a, t1.b, t1.c) }
-            │ └─StreamTableScan { table: t1, columns: [t1.a, t1.b, t1.c], stream_scan_type: SnapshotBackfill, stream_key: [t1.a], pk: [a], dist: UpstreamHashShard(t1.a) }
-            └─StreamExchange { dist: HashShard(t2.a, t2.b, t2.c) }
-              └─StreamTableScan { table: t2, columns: [t2.a, t2.b, t2.c], stream_scan_type: SnapshotBackfill, stream_key: [t2.a], pk: [a], dist: UpstreamHashShard(t2.a) }
+    StreamMaterialize { columns: [a, b, c], stream_key: [a, b, c], pk_columns: [a, b, c], pk_conflict: NoCheck }
+    └─StreamProject { exprs: [t1.a, t1.b, t1.c], noop_update_hint: true }
+      └─StreamHashAgg { group_key: [t1.a, t1.b, t1.c], aggs: [count] }
+        └─StreamHashJoin { type: LeftSemi, predicate: t1.a IS NOT DISTINCT FROM t2.a AND t1.b IS NOT DISTINCT FROM t2.b AND t1.c IS NOT DISTINCT FROM t2.c, output: all }
+          ├─StreamExchange { dist: HashShard(t1.a, t1.b, t1.c) }
+          │ └─StreamTableScan { table: t1, columns: [t1.a, t1.b, t1.c], stream_scan_type: SnapshotBackfill, stream_key: [t1.a], pk: [a], dist: UpstreamHashShard(t1.a) }
+          └─StreamExchange { dist: HashShard(t2.a, t2.b, t2.c) }
+            └─StreamTableScan { table: t2, columns: [t2.a, t2.b, t2.c], stream_scan_type: SnapshotBackfill, stream_key: [t2.a], pk: [a], dist: UpstreamHashShard(t2.a) }
   stream_dist_plan: |+
     Fragment 0
-    StreamMaterialize { columns: [a, b, c], stream_key: [a], pk_columns: [a], pk_conflict: NoCheck }
-    └── StreamProject { exprs: [t1.a, internal_last_seen_value(t1.b), internal_last_seen_value(t1.c)] }
-        └── StreamHashAgg { group_key: [t1.a], aggs: [internal_last_seen_value(t1.b), internal_last_seen_value(t1.c), count] }
-            ├── tables: [ HashAggState: 0 ]
-            └── StreamExchange Hash([0]) from 1
+    StreamMaterialize { columns: [a, b, c], stream_key: [a, b, c], pk_columns: [a, b, c], pk_conflict: NoCheck }
+    └── StreamProject { exprs: [t1.a, t1.b, t1.c], noop_update_hint: true }
+        └── StreamHashAgg { group_key: [t1.a, t1.b, t1.c], aggs: [count] } { tables: [ HashAggState: 0 ] }
+            └── StreamHashJoin { type: LeftSemi, predicate: t1.a IS NOT DISTINCT FROM t2.a AND t1.b IS NOT DISTINCT FROM t2.b AND t1.c IS NOT DISTINCT FROM t2.c, output: all }
+                ├── tables: [ HashJoinLeft: 1, HashJoinDegreeLeft: 2, HashJoinRight: 3, HashJoinDegreeRight: 4 ]
+                ├── StreamExchange Hash([0, 1, 2]) from 1
+                └── StreamExchange Hash([0, 1, 2]) from 2
 
     Fragment 1
-    StreamHashJoin { type: LeftSemi, predicate: t1.a IS NOT DISTINCT FROM t2.a AND t1.b IS NOT DISTINCT FROM t2.b AND t1.c IS NOT DISTINCT FROM t2.c, output: all }
-    ├── tables: [ HashJoinLeft: 1, HashJoinDegreeLeft: 2, HashJoinRight: 3, HashJoinDegreeRight: 4 ]
-    ├── StreamExchange Hash([0, 1, 2]) from 2
-    └── StreamExchange Hash([0, 1, 2]) from 3
-
-    Fragment 2
     StreamTableScan { table: t1, columns: [t1.a, t1.b, t1.c], stream_scan_type: SnapshotBackfill, stream_key: [t1.a], pk: [a], dist: UpstreamHashShard(t1.a) }
     ├── tables: [ StreamScan: 5 ]
     ├── Upstream
     └── BatchPlanNode
 
-    Fragment 3
+    Fragment 2
     StreamTableScan { table: t2, columns: [t2.a, t2.b, t2.c], stream_scan_type: SnapshotBackfill, stream_key: [t2.a], pk: [a], dist: UpstreamHashShard(t2.a) }
     ├── tables: [ StreamScan: 6 ]
     ├── Upstream
     └── BatchPlanNode
 
     Table 0
-    ├── columns: [ t1_a, internal_last_seen_value(t1_b), internal_last_seen_value(t1_c), count, _rw_timestamp ]
-    ├── primary key: [ $0 ASC ]
-    ├── value indices: [ 1, 2, 3 ]
-    ├── distribution key: [ 0 ]
-    └── read pk prefix len hint: 1
+    ├── columns: [ t1_a, t1_b, t1_c, count, _rw_timestamp ]
+    ├── primary key: [ $0 ASC, $1 ASC, $2 ASC ]
+    ├── value indices: [ 3 ]
+    ├── distribution key: [ 0, 1, 2 ]
+    └── read pk prefix len hint: 3
 
     Table 1
     ├── columns: [ t1_a, t1_b, t1_c, _rw_timestamp ]
@@ -211,10 +206,10 @@
 
     Table 4294967294
     ├── columns: [ a, b, c, _rw_timestamp ]
-    ├── primary key: [ $0 ASC ]
+    ├── primary key: [ $0 ASC, $1 ASC, $2 ASC ]
     ├── value indices: [ 0, 1, 2 ]
-    ├─
```

**File**: `src/frontend/planner_test/tests/testdata/output/lateral_subquery.yaml` (modified, +25/-27)
```diff
@@ -513,7 +513,7 @@
         └─StreamProject { exprs: [t1.price_at, t1.qid, t2.ex_date, t2.factor] }
           └─StreamGroupTopN { order: [t2.ex_date ASC], limit: 1, offset: 0, group_key: [t1.price_at, t1.qid] }
             └─StreamExchange { dist: HashShard(t1.price_at, t1.qid) }
-              └─StreamHashJoin { type: LeftSemi, predicate: t1.price_at = max(t3.price_at) AND t2.ex_date IS NOT DISTINCT FROM t2.ex_date AND t2.qid IS NOT DISTINCT FROM t2.qid AND t1.price_at IS NOT DISTINCT FROM t1.price_at AND t1.qid IS NOT DISTINCT FROM internal_last_seen_value(t1.qid), output: [t1.price_at, t1.qid, t2.ex_date, t2.factor, t2._row_id, t2.qid] }
+              └─StreamHashJoin { type: LeftSemi, predicate: t1.price_at = max(t3.price_at) AND t2.ex_date IS NOT DISTINCT FROM t2.ex_date AND t2.qid IS NOT DISTINCT FROM t2.qid AND t1.price_at IS NOT DISTINCT FROM t1.price_at AND t1.qid IS NOT DISTINCT FROM t1.qid, output: [t1.price_at, t1.qid, t2.ex_date, t2.factor, t2._row_id, t2.qid] }
                 ├─StreamExchange { dist: HashShard(t2.qid) }
                 │ └─StreamHashJoin { type: Inner, predicate: t1.qid = t2.qid, output: all }
                 │   ├─StreamExchange { dist: HashShard(t1.qid) }
@@ -523,36 +523,34 @@
                 │   │       └─StreamTableScan { table: t1, columns: [t1.price_at, t1.qid, t1._row_id], stream_scan_type: SnapshotBackfill, stream_key: [t1._row_id], pk: [_row_id], dist: UpstreamHashShard(t1._row_id) }
                 │   └─StreamExchange { dist: HashShard(t2.qid) }
                 │     └─StreamTableScan { table: t2, columns: [t2.ex_date, t2.qid, t2.factor, t2._row_id], stream_scan_type: SnapshotBackfill, stream_key: [t2._row_id], pk: [_row_id], dist: UpstreamHashShard(t2._row_id) }
-                └─StreamProject { exprs: [t1.price_at, internal_last_seen_value(t1.qid), t2.ex_date, t2.qid, max(t3.price_at)] }
-                  └─StreamHashAgg { group_key: [t1.price_at, internal_last_seen_value(t1.qid), t2.ex_date, t2.qid], aggs: [max(t3.price_at), count] }
-                    └─StreamHashJoin { type: LeftOuter, predicate: t2.ex_date IS NOT DISTINCT FROM t2.ex_date AND t2.qid IS NOT DISTINCT FROM t2.qid AND t1.price_at IS NOT DISTINCT FROM t1.price_at AND internal_last_seen_value(t1.qid) IS NOT DISTINCT FROM internal_last_seen_value(t1.qid), output: [t1.price_at, internal_last_seen_value(t1.qid), t2.ex_date, t2.qid, t3.price_at, t1.price_at, t2.ex_date, t2.qid, t3._row_id] }
+                └─StreamProject { exprs: [t1.price_at, t1.qid, t2.ex_date, t2.qid, max(t3.price_at)] }
+                  └─StreamHashAgg { group_key: [t1.price_at, t1.qid, t2.ex_date, t2.qid], aggs: [max(t3.price_at), count] }
+                    └─StreamHashJoin { type: LeftOuter, predicate: t2.ex_date IS NOT DISTINCT FROM t2.ex_date AND t2.qid IS NOT DISTINCT FROM t2.qid AND t1.price_at IS NOT DISTINCT FROM t1.price_at AND t1.qid IS NOT DISTINCT FROM t1.qid, output: [t1.price_at, t1.qid, t2.ex_date, t2.qid, t3.price_at, t1.price_at, t1.qid, t2.ex_date, t2.qid, t3._row_id] }
                       ├─StreamExchange { dist: HashShard(t2.qid) }
-                      │ └─StreamProject { exprs: [t1.price_at, t2.ex_date, t2.qid, internal_last_seen_value(t1.qid)] }
-                      │   └─StreamHashAgg { group_key: [t1.price_at, t2.ex_date, t2.qid], aggs: [internal_last_seen_value(t1.qid), count] }
-                      │     └─StreamExchange { dist: HashShard(t1.price_at, t2.ex_date, t2.qid) }
-                      │       └─StreamHashJoin { type: Inner, predicate: t1.qid = t2.qid, output: all }
-                      │         ├─StreamExchange { dist: HashShard(t1.qid) }
-                      │         │ └─StreamProject { exprs: [t1.price_at, t1.qid], noop_update_hint: true }
-                      │         │   └─StreamHashAgg { group_key: [t1.price_at, t1.qid], aggs: [count] }
-                      │         │     └─StreamExchange { dist: HashShard(t1.price_at, t1.qid) }
-                      │         │       └─StreamTableScan { table: t1, columns: [t1.price_at, t1.qid, t1._row_id], stream_scan_type: SnapshotBackfill, stream_key: [t1._row_id], pk: [_row_id], dist: UpstreamHashShard(t1._row_id) }
-                      │         └─StreamExchange { dist: HashShard(t2.qid) }
-                      │           └─StreamTableScan { table: t2, columns: [t2.ex_date, t2.qid, t2._row_id], stream_scan_type: SnapshotBackfill, stream_key: [t2._row_id], pk: [_row_id], dist: UpstreamHashShard(t2._row_id) }
-                      └─StreamProject { exprs: [t1.price_at, internal_last_seen_value(t1.qid), t2.ex_date, t2.qid, t3.price_at, t3._row_id] }
+                      │ └─StreamProject { exprs: [t1.price_at, t1.qid, t2.ex_date, t2.qid], noop_update_hint: true }
+                      │   └─StreamHashAgg { group_key: [t1.price_at, t1.qid, t2.ex_date, t2.qid], aggs: [count] }
+                      │     └─StreamHashJoin { type: Inner, predicate: t1.qid = t2.qid, output: all }
+                      │    
```

**File**: `src/frontend/planner_test/tests/testdata/output/nexmark.yaml` (modified, +52/-66)
```diff
@@ -769,12 +769,12 @@
             └─BatchProject { exprs: [auction.date_time, auction.seller, TumbleStart(auction.date_time, '00:00:10':Interval) as $expr3] }
               └─BatchScan { table: auction, columns: [auction.date_time, auction.seller], distribution: SomeShard }
   stream_plan: |-
-    StreamMaterialize { columns: [id, name, starttime, $expr2(hidden), auction.seller(hidden), $expr3(hidden), $expr4(hidden)], stream_key: [id, starttime, $expr2], pk_columns: [id, starttime, $expr2], pk_conflict: NoCheck }
-    └─StreamExchange { dist: HashShard(person.id, $expr1, $expr2) }
-      └─StreamHashJoin { type: Inner, predicate: person.id = auction.seller AND $expr1 = $expr3 AND $expr2 = $expr4, output: [person.id, internal_last_seen_value(person.name), $expr1, $expr2, auction.seller, $expr3, $expr4] }
+    StreamMaterialize { columns: [id, name, starttime, $expr2(hidden), auction.seller(hidden), $expr3(hidden), $expr4(hidden)], stream_key: [id, name, starttime, $expr2], pk_columns: [id, name, starttime, $expr2], pk_conflict: NoCheck }
+    └─StreamExchange { dist: HashShard(person.id, person.name, $expr1, $expr2) }
+      └─StreamHashJoin { type: Inner, predicate: person.id = auction.seller AND $expr1 = $expr3 AND $expr2 = $expr4, output: all }
         ├─StreamExchange { dist: HashShard(person.id, $expr1, $expr2) }
-        │ └─StreamProject { exprs: [person.id, $expr1, $expr2, internal_last_seen_value(person.name)] }
-        │   └─StreamHashAgg { group_key: [person.id, $expr1, $expr2], aggs: [internal_last_seen_value(person.name), count] }
+        │ └─StreamProject { exprs: [person.id, person.name, $expr1, $expr2], noop_update_hint: true }
+        │   └─StreamHashAgg { group_key: [person.id, person.name, $expr1, $expr2], aggs: [count] }
         │     └─StreamProject { exprs: [person.id, person.name, $expr1, ($expr1 + '00:00:10':Interval) as $expr2] }
         │       └─StreamProject { exprs: [person.id, person.name, person.date_time, TumbleStart(person.date_time, '00:00:10':Interval) as $expr1] }
         │         └─StreamTableScan { table: person, columns: [person.id, person.name, person.date_time], stream_scan_type: SnapshotBackfill, stream_key: [person.id], pk: [id], dist: UpstreamHashShard(person.id) }
@@ -786,20 +786,19 @@
                   └─StreamTableScan { table: auction, columns: [auction.date_time, auction.seller, auction.id], stream_scan_type: SnapshotBackfill, stream_key: [auction.id], pk: [id], dist: UpstreamHashShard(auction.id) }
   stream_dist_plan: |+
     Fragment 0
-    StreamMaterialize { columns: [id, name, starttime, $expr2(hidden), auction.seller(hidden), $expr3(hidden), $expr4(hidden)], stream_key: [id, starttime, $expr2], pk_columns: [id, starttime, $expr2], pk_conflict: NoCheck }
-    └── StreamExchange Hash([0, 2, 3]) from 1
+    StreamMaterialize { columns: [id, name, starttime, $expr2(hidden), auction.seller(hidden), $expr3(hidden), $expr4(hidden)], stream_key: [id, name, starttime, $expr2], pk_columns: [id, name, starttime, $expr2], pk_conflict: NoCheck }
+    └── StreamExchange Hash([0, 1, 2, 3]) from 1
 
     Fragment 1
-    StreamHashJoin { type: Inner, predicate: person.id = auction.seller AND $expr1 = $expr3 AND $expr2 = $expr4, output: [person.id, internal_last_seen_value(person.name), $expr1, $expr2, auction.seller, $expr3, $expr4] }
-    ├── tables: [ HashJoinLeft: 0, HashJoinDegreeLeft: 1, HashJoinRight: 2, HashJoinDegreeRight: 3 ]
-    ├── StreamExchange Hash([0, 1, 2]) from 2
+    StreamHashJoin { type: Inner, predicate: person.id = auction.seller AND $expr1 = $expr3 AND $expr2 = $expr4, output: all } { tables: [ HashJoinLeft: 0, HashJoinDegreeLeft: 1, HashJoinRight: 2, HashJoinDegreeRight: 3 ] }
+    ├── StreamExchange Hash([0, 2, 3]) from 2
     └── StreamProject { exprs: [auction.seller, $expr3, $expr4], noop_update_hint: true }
         └── StreamHashAgg { group_key: [auction.seller, $expr3, $expr4], aggs: [count] } { tables: [ HashAggState: 6 ] }
             └── StreamExchange Hash([0, 1, 2]) from 3
 
     Fragment 2
-    StreamProject { exprs: [person.id, $expr1, $expr2, internal_last_seen_value(person.name)] }
-    └── StreamHashAgg { group_key: [person.id, $expr1, $expr2], aggs: [internal_last_seen_value(person.name), count] } { tables: [ HashAggState: 4 ] }
+    StreamProject { exprs: [person.id, person.name, $expr1, $expr2], noop_update_hint: true }
+    └── StreamHashAgg { group_key: [person.id, person.name, $expr1, $expr2], aggs: [count] } { tables: [ HashAggState: 4 ] }
         └── StreamProject { exprs: [person.id, person.name, $expr1, ($expr1 + '00:00:10':Interval) as $expr2] }
             └── StreamProject { exprs: [person.id, person.name, person.date_time, TumbleStart(person.date_time, '00:00:10':Interval) as $expr1] }
                 └── StreamTableScan { table: person, columns: [person.id, person.name, person.date_time], stream_scan_type: SnapshotBackfill, stream_key: [person.id], pk: [id], dist: UpstreamHashShard(person.id) }
@@ 
```

**File**: `src/frontend/planner_test/tests/testdata/output/subquery.yaml` (modified, +7/-7)
```diff
@@ -554,16 +554,16 @@
               │ └─LogicalScan { table: t, columns: [t.x, t.k], predicate: (t.k = 1:Int32) }
               └─LogicalValues { rows: [[]], schema: Schema { fields: [] } }
   optimized_logical_plan_for_stream: |-
-    LogicalJoin { type: LeftOuter, on: IsNotDistinctFrom(t.x, internal_last_seen_value(t.x)) AND IsNotDistinctFrom(t.k, t.k), output: [t.x, t.y, t.k, sum(Unnest($0))] }
+    LogicalJoin { type: LeftOuter, on: IsNotDistinctFrom(t.x, t.x) AND IsNotDistinctFrom(t.k, t.k), output: [t.x, t.y, t.k, sum(Unnest($0))] }
     ├─LogicalScan { table: t, columns: [t.x, t.y, t.k] }
-    └─LogicalAgg { group_key: [internal_last_seen_value(t.x), t.k], aggs: [sum(Unnest($0))] }
-      └─LogicalJoin { type: LeftOuter, on: IsNotDistinctFrom(internal_last_seen_value(t.x), internal_last_seen_value(t.x)) AND IsNotDistinctFrom(t.k, t.k), output: [internal_last_seen_value(t.x), t.k, Unnest($0)] }
-        ├─LogicalAgg { group_key: [t.k], aggs: [internal_last_seen_value(t.x)] }
+    └─LogicalAgg { group_key: [t.x, t.k], aggs: [sum(Unnest($0))] }
+      └─LogicalJoin { type: LeftOuter, on: IsNotDistinctFrom(t.x, t.x) AND IsNotDistinctFrom(t.k, t.k), output: [t.x, t.k, Unnest($0)] }
+        ├─LogicalAgg { group_key: [t.x, t.k], aggs: [] }
         │ └─LogicalScan { table: t, columns: [t.x, t.k] }
-        └─LogicalProject { exprs: [internal_last_seen_value(t.x), t.k, Unnest($0)] }
+        └─LogicalProject { exprs: [t.x, t.k, Unnest($0)] }
           └─LogicalProjectSet { select_list: [$0, $1, Unnest($0)] }
-            └─LogicalJoin { type: Inner, on: true, output: [internal_last_seen_value(t.x), t.k] }
-              ├─LogicalAgg { group_key: [t.k], aggs: [internal_last_seen_value(t.x)] }
+            └─LogicalJoin { type: Inner, on: true, output: all }
+              ├─LogicalAgg { group_key: [t.x, t.k], aggs: [] }
               │ └─LogicalScan { table: t, columns: [t.x, t.k], predicate: (t.k = 1:Int32) }
               └─LogicalValues { rows: [[]], schema: Schema { fields: [] } }
 - name: CorrelatedInputRef in ProjectSet and apply on condition refers to table function.
```

**File**: `src/frontend/src/optimizer/logical_optimization.rs` (modified, +9/-1)
```diff
@@ -369,11 +369,18 @@ static CONVERT_DISTINCT_AGG_FOR_BATCH: LazyLock<OptimizationStage> = LazyLock::n
     )
 });
 
+static SIMPLIFY_AGG_GROUP_BY: LazyLock<OptimizationStage> = LazyLock::new(|| {
+    OptimizationStage::new(
+        "Simplify Aggregation Group Keys",
+        vec![AggGroupBySimplifyRule::create()],
+        ApplyOrder::TopDown,
+    )
+});
+
 static SIMPLIFY_AGG: LazyLock<OptimizationStage> = LazyLock::new(|| {
     OptimizationStage::new(
         "Simplify Aggregation",
         vec![
-            AggGroupBySimplifyRule::create(),
             AggCallMergeRule::create(),
             UnifyFirstLastValueRule::create(),
         ],
@@ -935,6 +942,7 @@ impl LogicalOptimizer {
         // Convert distinct aggregates.
         plan = plan.optimize_by_rules(&CONVERT_DISTINCT_AGG_FOR_BATCH)?;
 
+        plan = plan.optimize_by_rules(&SIMPLIFY_AGG_GROUP_BY)?;
         plan = plan.optimize_by_rules(&SIMPLIFY_AGG)?;
 
         plan = plan.optimize_by_rules(&JOIN_COMMUTE)?;
```

---

### Incident Patch 3: `f90b6eae` (2026-11-30)
**Commit Message**: fix(cdc): preserve defaults for missing columns in buffered events (#28028)

**File**: `src/connector/src/parser/chunk_builder.rs` (modified, +7/-2)
```diff
@@ -228,7 +228,8 @@ impl SourceStreamChunkBuilder {
 /// providing a closure that produces one or two [`Datum`]s by corresponding [`SourceColumnDesc`].
 /// Specifically,
 /// - only columns with [`SourceColumnType::Normal`] need to be handled;
-/// - errors for non-primary key columns will be ignored and filled with default value instead;
+/// - missing non-primary key columns are filled with their default value, or `NULL` if none is set;
+/// - other access errors for non-primary key columns are ignored and filled with `NULL`;
 /// - other errors will be propagated.
 pub struct SourceStreamChunkRowWriter<'a> {
     builder: &'a mut SourceStreamChunkBuilder,
@@ -283,9 +284,13 @@ impl SourceStreamChunkRowWriter<'_> {
 
                 // Throw error for failed access to primary key columns.
                 Err(e) if desc.is_pk => Err(e),
+                // Buffered CDC events may predate ADD COLUMN. Fill missing fields with the
+                // same default used when reading older rows from storage.
+                Err(AccessError::Undefined { .. }) if desc.default_value.is_some() => {
+                    Ok(A::output_for(desc.default_value.clone()))
+                }
                 // Ignore error for other columns and fill in `NULL` instead.
                 Err(error) => {
-                    // TODO: figure out a way to fill in not-null default value if user specifies one
                     // TODO: decide whether the error should not be ignored (e.g., even not a valid Debezium message)
                     // TODO: not using tracing span to provide `split_id` and `offset` due to performance concern,
                     //       see #13105
```

**File**: `src/connector/src/parser/debezium/simd_json_parser.rs` (modified, +81/-5)
```diff
@@ -140,7 +140,7 @@ impl AccessBuilder for DebeziumMongoJsonAccessBuilder {
 mod tests {
     use chrono::{NaiveDate, NaiveTime};
     use risingwave_common::array::{Op, StructValue};
-    use risingwave_common::catalog::ColumnId;
+    use risingwave_common::catalog::{ColumnDesc, ColumnId};
     use risingwave_common::row::{OwnedRow, Row};
     use risingwave_common::types::{DataType, Date, Interval, Scalar, ScalarImpl, Time, Timestamp};
     use serde_json::Value;
@@ -208,6 +208,78 @@ mod tests {
             .collect::<Vec<_>>()
     }
 
+    #[tokio::test]
+    async fn test_debezium_missing_column_default() {
+        let columns = vec![
+            SourceColumnDesc::simple("id", DataType::Int32, 0.into()),
+            SourceColumnDesc::from(&ColumnDesc::named_with_default_value(
+                "c1",
+                1.into(),
+                DataType::Int32,
+                Some(11.into()),
+            )),
+            SourceColumnDesc::simple("no_default", DataType::Int32, 2.into()),
+        ];
+
+        for op in ["r", "c", "u", "d"] {
+            for (row, expected_default) in [
+                // An event buffered before ADD COLUMN must use the new column's default.
+                (serde_json::json!({"id": 2}), Some(11.into())),
+                (serde_json::json!({"id": 3, "c1": 22}), Some(22.into())),
+                // An explicit NULL or a malformed value must not use the default.
+                (serde_json::json!({"id": 4, "c1": null}), None),
+                (serde_json::json!({"id": 5, "c1": "invalid"}), None),
+            ] {
+                let payload = serde_json::json!({
+                    "op": op,
+                    "before": if op == "d" || op == "u" { Some(&row) } else { None },
+                    "after": if op == "d" { None } else { Some(&row) },
+                });
+                let parser = build_parser(columns.clone()).await;
+                let result = parse_one(
+                    parser,
+                    columns.clone(),
+                    serde_json::to_vec(&payload).unwrap(),
+                )
+                .await;
+                let expected_op = if op == "d" { Op::Delete } else { Op::Insert };
+                let id = row["id"].as_i64().unwrap() as i32;
+                assert_eq!(
+                    result,
+                    vec![(
+                        expected_op,
+                        OwnedRow::new(vec![Some(id.into()), expected_default, None]),
+                    )],
+                    "payload: {payload}"
+                );
+            }
+        }
+    }
+
+    #[tokio::test]
+    async fn test_debezium_missing_primary_key_with_default() {
+        let mut id = SourceColumnDesc::from(&ColumnDesc::named_with_default_value(
+            "id",
+            0.into(),
+            DataType::Int32,
+            Some(1.into()),
+        ));
+        id.is_pk = true;
+        let columns = vec![id];
+        let mut parser = build_parser(columns.clone()).await;
+        let mut builder = SourceStreamChunkBuilder::new(columns, SourceCtrlOpts::for_test());
+        let result = parser
+            .parse_inner(
+                None,
+                Some(br#"{"op":"c","after":{}}"#.to_vec()),
+                builder.row_writer(),
+            )
+            .await;
+        assert!(result.is_err());
+        builder.finish_current_chunk();
+        assert_eq!(builder.consume_ready_chunks().len(), 0);
+    }
+
     mod test1_basic {
         use super::*;
 
@@ -535,9 +607,7 @@ mod tests {
             assert_json_eq(&row[12], "{\"k1\": \"v1_updated\", \"k2\": 33}");
         }
 
-        #[cfg(not(madsim))] // Traced test does not work with madsim
         #[tokio::test]
-        #[tracing_test::traced_test]
         async fn test2_debezium_json_parser_overflow() {
             let columns = vec![
                 SourceColumnDesc::simple("O_KEY", DataType::Int64, ColumnId::from(0)),
@@ -575,9 +645,14 @@ mod tests {
                     .await;
                 if i < 5 {
                     // For other overflow, the parsing succeeds but the type conversion fails
-                    // The errors are ignored and logged.
+                    // and the column is padded with NULL. Check the value instead of the
+                    // globally rate-limited log, which other parser tests may suppress.
                     res.unwrap();
-                    assert!(logs_contain("expected type"), "{i}");
+                    dummy_builder.finish_current_chunk();
+                    let chunk = dummy_builder.consume_ready_chunks().next().unwrap();
+                    assert_eq!(chunk.cardinality(), 1);
+                    let (_, row) = chunk.rows().next().unwrap();
+                    assert!(row.datum_at(i).is_none(), "{i}");
                 } else {
                     // For f64 overflow, the parsing fails
                     let e = res.unwrap_err();
@@ -652,6 +727,7 @@ mod tests {
                     
```

**File**: `src/connector/src/parser/json_parser.rs` (modified, +1/-0)
```diff
@@ -498,6 +498,7 @@ mod tests {
             column_type: SourceColumnType::Normal,
             is_pk: true,
             is_hidden_addition_col: false,
+            default_value: None,
             additional_column: AdditionalColumn {
                 column_type: Some(AdditionalColumnType::Key(AdditionalColumnKey {})),
             },
```

**File**: `src/connector/src/source/manager.rs` (modified, +17/-2)
```diff
@@ -18,7 +18,8 @@ use risingwave_common::catalog::{
     CDC_OFFSET_COLUMN_NAME, CDC_TABLE_NAME_COLUMN_NAME, ColumnDesc, ColumnId,
     KAFKA_TIMESTAMP_COLUMN_NAME, ROW_ID_COLUMN_ID, ROW_ID_COLUMN_NAME,
 };
-use risingwave_common::types::DataType;
+use risingwave_common::types::{DataType, Datum};
+use risingwave_common::util::value_encoding::DatumFromProtoExt;
 use risingwave_pb::plan_common::column_desc::GeneratedOrDefaultColumn;
 use risingwave_pb::plan_common::{AdditionalColumn, ColumnDescVersion};
 
@@ -43,6 +44,8 @@ pub struct SourceColumnDesc {
     pub is_pk: bool,
     /// `is_hidden_addition_col` is used to indicate whether the column is a hidden addition column.
     pub is_hidden_addition_col: bool,
+    /// Default evaluated when the column was created or added, used for missing fields.
+    pub default_value: Datum,
 }
 
 /// `SourceColumnType` is used to indicate the type of a column emitted by the Source.
@@ -89,6 +92,7 @@ impl SourceColumnDesc {
             column_type: SourceColumnType::Normal,
             is_pk: false,
             is_hidden_addition_col: false,
+            default_value: None,
             additional_column: AdditionalColumn { column_type: None },
         }
     }
@@ -125,8 +129,8 @@ impl From<&ColumnDesc> for SourceColumnDesc {
             column_id,
             name,
             additional_column,
-            // ignored fields below
             generated_or_default_column,
+            // ignored fields below
             description: _,
             version: _,
             system_column: _,
@@ -141,6 +145,15 @@ impl From<&ColumnDesc> for SourceColumnDesc {
             )
         }
 
+        let default_value = match generated_or_default_column {
+            Some(GeneratedOrDefaultColumn::DefaultColumn(default)) => {
+                default.snapshot_value.as_ref().and_then(|value| {
+                    Datum::from_protobuf(value, data_type).expect("invalid default value")
+                })
+            }
+            _ => None,
+        };
+
         let column_type = SourceColumnType::from_name(name);
         if column_type == SourceColumnType::RowId {
             debug_assert_eq!(name, ROW_ID_COLUMN_NAME);
@@ -156,6 +169,7 @@ impl From<&ColumnDesc> for SourceColumnDesc {
             column_type,
             is_pk: false,
             is_hidden_addition_col: false,
+            default_value,
         }
     }
 }
@@ -171,6 +185,7 @@ impl From<&SourceColumnDesc> for ColumnDesc {
             column_type: _,
             is_pk: _,
             is_hidden_addition_col: _,
+            default_value: _,
         }: &SourceColumnDesc,
     ) -> Self {
         ColumnDesc {
```

#### Recent Merged Pull Requests:
- **PR #28189** (closed): chore(deps): Bump zstd from 0.13.3 to 0.14.4 (@dependabot[bot])
- **PR #28186** (2026-11-26): chore(deps): Bump simd-json from 0.17.0 to 0.18.1 (#27292) (@risingwave-ci)
- **PR #28185** (2026-11-26): chore(deps): Bump simd-json from 0.17.0 to 0.18.1 (#27292) (@risingwave-ci)
- **PR #28181** (2026-11-26): chore(deps): Bump axum-server from 0.8.0 to 0.9.2 (@dependabot[bot])
- **PR #28178** (2026-11-30): fix(meta): notify worker deletion before refreshing cluster resources (#28174) (@risingwave-ci)
- **PR #28177** (2026-11-30): fix(meta): notify worker deletion before refreshing cluster resources (#28174) (@risingwave-ci)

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

## X. cdc): report schema change outcomes in logs

**RULE**:
When implementing operations in `proto/ddl_service.proto`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `056dde65`: cdc): report schema change outcomes in logs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `proto/ddl_service.proto`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
message AutoSchemaChangeResult {
  enum Outcome {
    UNSPECIFIED = 0;
    NOOP = 1;
    APPLIED = 2;
    FAILED = 3;
  }

  string cdc_table_id = 1;
  // Absent when no catalog table matches the upstream CDC table.
  optional uint32 table_id = 2;
  Outcome outcome = 3;
}

message AutoSchemaChangeResponse {
  repeated AutoSchemaChangeResult results = 1;
}
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
message AutoSchemaChangeResponse {}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `056dde65` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
