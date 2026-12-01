# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: risingwavelabs-risingwave-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T06:26:18.537Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T06:26:18.537Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs-risingwave-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source**: github ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Source Version**: `32611bb1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T06:26:11.504Z  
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
> **Harvest Timestamp**: 2026-12-01T06:26:11.499Z  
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

### Incident Patch 1: `2eb7dc3c` (2026-11-30)
**Commit Message**: fix(pgwire): reject malformed frontend requests without panicking (#28032)

**File**: `src/utils/pgwire/src/pg_message.rs` (modified, +374/-45)
```diff
@@ -28,6 +28,9 @@ use crate::pg_field_descriptor::PgFieldDescriptor;
 use crate::pg_response::StatementType;
 use crate::types::{Format, Row};
 
+// Maximum startup packet size excluding the length word, matching PostgreSQL.
+const MAX_STARTUP_PACKET_LENGTH: i32 = 10000;
+
 /// Messages that can be sent from pg client to server. Implement `read`.
 #[derive(Debug)]
 pub enum FeMessage {
@@ -151,7 +154,7 @@ pub struct FeCancelMessage {
 
 impl FeCancelMessage {
     pub fn parse(mut buf: Bytes) -> Result<FeMessage> {
-        if buf.remaining() < 8 {
+        if buf.remaining() != 8 {
             return Err(Error::new(
                 ErrorKind::InvalidInput,
                 format!(
@@ -171,8 +174,9 @@ impl FeCancelMessage {
 
 impl FeDescribeMessage {
     pub fn parse(mut buf: Bytes) -> Result<FeMessage> {
-        let kind = buf.get_u8();
+        let kind = buf.try_get_u8()?;
         let name = read_null_terminated(&mut buf)?;
+        ensure_empty(&buf)?;
 
         Ok(FeMessage::Describe(FeDescribeMessage { kind, name }))
     }
@@ -200,24 +204,38 @@ impl FeBindMessage {
         let portal_name = read_null_terminated(&mut buf)?;
         let statement_name = read_null_terminated(&mut buf)?;
 
-        let len = buf.get_i16();
-        let param_format_codes = (0..len).map(|_| buf.get_i16()).collect();
+        let len = read_count(&mut buf, 2)?;
+        let param_format_codes = (0..len)
+            .map(|_| buf.try_get_i16())
+            .collect::<std::result::Result<Vec<_>, _>>()?;
 
         // Read Params
-        let len = buf.get_i16();
+        let len = read_count(&mut buf, 4)?;
         let params = (0..len)
             .map(|_| {
-                let val_len = buf.get_i32();
+                let val_len = buf.try_get_i32()?;
                 if val_len == -1 {
-                    None
+                    Ok(None)
                 } else {
-                    Some(buf.copy_to_bytes(val_len as usize))
+                    let val_len = usize::try_from(val_len).map_err(|_| {
+                        Error::new(ErrorKind::InvalidInput, "invalid parameter length")
+                    })?;
+                    if val_len > buf.remaining() {
+                        return Err(Error::new(
+                            ErrorKind::InvalidInput,
+                            "parameter length exceeds remaining payload",
+                        ));
+                    }
+                    Ok(Some(buf.copy_to_bytes(val_len)))
                 }
             })
-            .collect();
+            .collect::<Result<Vec<_>>>()?;
 
-        let len = buf.get_i16();
-        let result_format_codes = (0..len).map(|_| buf.get_i16()).collect();
+        let len = read_count(&mut buf, 2)?;
+        let result_format_codes = (0..len)
+            .map(|_| buf.try_get_i16())
+            .collect::<std::result::Result<Vec<_>, _>>()?;
+        ensure_empty(&buf)?;
 
         Ok(FeMessage::Bind(FeBindMessage {
             param_format_codes,
@@ -232,7 +250,8 @@ impl FeBindMessage {
 impl FeExecuteMessage {
     pub fn parse(mut buf: Bytes) -> Result<FeMessage> {
         let portal_name = read_null_terminated(&mut buf)?;
-        let max_rows = buf.get_i32();
+        let max_rows = buf.try_get_i32()?;
+        ensure_empty(&buf)?;
 
         Ok(FeMessage::Execute(FeExecuteMessage {
             portal_name,
@@ -245,9 +264,12 @@ impl FeParseMessage {
     pub fn parse(mut buf: Bytes) -> Result<FeMessage> {
         let statement_name = read_null_terminated(&mut buf)?;
         let sql_bytes = read_null_terminated(&mut buf)?;
-        let nparams = buf.get_i16();
+        let nparams = read_count(&mut buf, 4)?;
 
-        let type_ids: Vec<i32> = (0..nparams).map(|_| buf.get_i32()).collect();
+        let type_ids = (0..nparams)
+            .map(|_| buf.try_get_i32())
+            .collect::<std::result::Result<Vec<_>, _>>()?;
+        ensure_empty(&buf)?;
 
         Ok(FeMessage::Parse(FeParseMessage {
             statement_name,
@@ -260,6 +282,7 @@ impl FeParseMessage {
 impl FePasswordMessage {
     pub fn parse(mut buf: Bytes) -> Result<FeMessage> {
         let password = read_null_terminated(&mut buf)?;
+        ensure_empty(&buf)?;
 
         Ok(FeMessage::Password(FePasswordMessage { password }))
     }
@@ -294,16 +317,17 @@ fn get_sql_from_bytes(sql_bytes: &[u8]) -> Result<&str> {
 
 impl FeCloseMessage {
     pub fn parse(mut buf: Bytes) -> Result<FeMessage> {
-        let kind = buf.get_u8();
+        let kind = buf.try_get_u8()?;
         let name = read_null_terminated(&mut buf)?;
+        ensure_empty(&buf)?;
         Ok(FeMessage::Close(FeCloseMessage { kind, name }))
     }
 }
 
 #[derive(Clone)]
 pub struct FeMessageHeader {
     pub tag: u8,
-    pub payload_len: i32,
+    pub payload_len: usize,
 }
 
 impl FeMessage {
@@ -312,7 +336,13 @@ impl FeMessage {
         let tag = stream.read_u8().await?;
         let len = stream.read_i32().await?;
 
-        let payload_len = len - 4
```

**File**: `src/utils/pgwire/src/pg_protocol.rs` (modified, +195/-18)
```diff
@@ -17,7 +17,6 @@ use std::collections::HashMap;
 use std::io::ErrorKind;
 use std::panic::AssertUnwindSafe;
 use std::pin::Pin;
-use std::str::Utf8Error;
 use std::sync::{Arc, LazyLock, Weak};
 use std::time::{Duration, Instant};
 use std::{io, str};
@@ -198,13 +197,18 @@ struct PortalData<P> {
 /// Truncate 0 from C string in Bytes and stringify it (returns slice, no allocations).
 ///
 /// PG protocol strings are always C strings.
-pub fn cstr_to_str(b: &Bytes) -> Result<&str, Utf8Error> {
+pub fn cstr_to_str(b: &Bytes) -> PsqlResult<&str> {
     let without_null = if b.last() == Some(&0) {
         &b[..b.len() - 1]
     } else {
         &b[..]
     };
-    std::str::from_utf8(without_null)
+    std::str::from_utf8(without_null).map_err(|err| {
+        PsqlError::protocol_error(format!(
+            "invalid UTF-8 in protocol string: {}",
+            err.as_report()
+        ))
+    })
 }
 
 fn get_redacted_and_truncated_sql(
@@ -681,7 +685,7 @@ where
             PgProtocolState::Authentication | PgProtocolState::Regular => {
                 self.stream.read_header().await?;
                 let guard = if let Some(ref header) = self.stream.read_header {
-                    let payload_len = std::cmp::max(header.payload_len, 0) as u64;
+                    let payload_len = header.payload_len as u64;
                     let (reason, guard) = self.message_memory_manager.add(payload_len);
                     if let Some(reason) = reason {
                         // Release the memory ASAP.
@@ -716,6 +720,9 @@ where
     }
 
     async fn process_ssl_msg(&mut self) -> PsqlResult<()> {
+        if self.stream.is_ssl_connection().await {
+            return Err(PsqlError::protocol_error("SSL is already established"));
+        }
         if let Some(context) = self.tls_context.as_ref() {
             // If got and ssl context, say yes for ssl connection.
             // Construct ssl stream and replace with current one.
@@ -1002,9 +1009,9 @@ where
     }
 
     async fn process_parse_msg(&mut self, mut msg: FeParseMessage) -> PsqlResult<()> {
-        let sql = Arc::from(cstr_to_str(&msg.sql_bytes).unwrap());
+        let sql = Arc::from(cstr_to_str(&msg.sql_bytes)?);
         let session = self.session.clone().unwrap();
-        let statement_name = cstr_to_str(&msg.statement_name).unwrap().to_owned();
+        let statement_name = cstr_to_str(&msg.statement_name)?.to_owned();
         let type_ids = std::mem::take(&mut msg.type_ids);
         // The inner_process_parse_msg can be slow. Release potential large FeParseMessage early.
         drop(msg);
@@ -1083,8 +1090,8 @@ where
     }
 
     fn process_bind_msg(&mut self, msg: FeBindMessage) -> PsqlResult<()> {
-        let statement_name = cstr_to_str(&msg.statement_name).unwrap().to_owned();
-        let portal_name = cstr_to_str(&msg.portal_name).unwrap().to_owned();
+        let statement_name = cstr_to_str(&msg.statement_name)?.to_owned();
+        let portal_name = cstr_to_str(&msg.portal_name)?.to_owned();
         let session = self.session.clone().unwrap();
 
         if self.portal_store.contains_key(&portal_name) {
@@ -1138,7 +1145,7 @@ where
     }
 
     async fn process_execute_msg(&mut self, msg: FeExecuteMessage) -> PsqlResult<()> {
-        let portal_name = cstr_to_str(&msg.portal_name).unwrap().to_owned();
+        let portal_name = cstr_to_str(&msg.portal_name)?.to_owned();
         let row_max = msg.max_rows as usize;
         drop(msg);
         let session = self.session.clone().unwrap();
@@ -1180,12 +1187,14 @@ where
     }
 
     fn process_describe_msg(&mut self, msg: FeDescribeMessage) -> PsqlResult<()> {
-        let name = cstr_to_str(&msg.name).unwrap().to_owned();
+        let name = cstr_to_str(&msg.name)?.to_owned();
         let session = self.session.clone().unwrap();
         //  b'S' => Statement
         //  b'P' => Portal
 
-        assert!(msg.kind == b'S' || msg.kind == b'P');
+        if !matches!(msg.kind, b'S' | b'P') {
+            return Err(PsqlError::protocol_error("invalid Describe message kind"));
+        }
         if msg.kind == b'S' {
             let prepare_statement = self.get_statement(&name)?;
 
@@ -1227,8 +1236,10 @@ where
     }
 
     fn process_close_msg(&mut self, msg: FeCloseMessage) -> PsqlResult<()> {
-        let name = cstr_to_str(&msg.name).unwrap().to_owned();
-        assert!(msg.kind == b'S' || msg.kind == b'P');
+        let name = cstr_to_str(&msg.name)?.to_owned();
+        if !matches!(msg.kind, b'S' | b'P') {
+            return Err(PsqlError::protocol_error("invalid Close message kind"));
+        }
         if msg.kind == b'S' {
             if name.is_empty() {
                 self.unnamed_prepare_statement = None;
@@ -1504,11 +1515,14 @@ where
     async fn upgrade_to_ssl(&mut self, ssl_ctx: &SslContextRef) -> PsqlResult<()> {
         let mut stream = self.stream.lock().await;
 
+        if matches!(&*stream, PgStreamInner::Ssl(_)) {
+            return Err(PsqlErr
```

**File**: `src/utils/pgwire/src/pg_server.rs` (modified, +87/-5)
```diff
@@ -438,33 +438,36 @@ pub async fn handle_connection<S, SM>(
         .await;
 }
 #[cfg(test)]
-mod tests {
+pub(crate) mod tests {
     use std::sync::{Arc, Mutex};
     use std::time::{Duration, Instant};
 
-    use bytes::Bytes;
+    use bytes::{BufMut, Bytes, BytesMut};
     use futures::StreamExt;
     use futures::stream::BoxStream;
     use risingwave_common::id::DatabaseId;
     use risingwave_common::types::DataType;
     use risingwave_common::util::tokio_util::sync::CancellationToken;
     use risingwave_sqlparser::ast::Statement;
+    use tokio::io::{AsyncReadExt, AsyncWriteExt};
+    use tokio::net::{TcpListener, TcpStream};
     use tokio_postgres::NoTls;
 
     use crate::error::PsqlResult;
     use crate::memory_manager::MessageMemoryManager;
+    use crate::net::Address;
     use crate::pg_field_descriptor::PgFieldDescriptor;
     use crate::pg_message::TransactionStatus;
     use crate::pg_protocol::ConnectionContext;
     use crate::pg_response::{PgResponse, RowSetResult, StatementType};
     use crate::pg_server::{
         BoxedError, ExecContext, ExecContextGuard, Session, SessionId, SessionManager,
-        UserAuthenticator, pg_serve,
+        UserAuthenticator, handle_connection, pg_serve,
     };
     use crate::types;
     use crate::types::Row;
 
-    struct MockSessionManager {
+    pub(crate) struct MockSessionManager {
         authenticator: UserAuthenticator,
         session_id: SessionId,
         cancelled: Arc<Mutex<Vec<SessionId>>>,
@@ -480,7 +483,7 @@ mod tests {
         }
     }
 
-    struct MockSession {
+    pub(crate) struct MockSession {
         authenticator: UserAuthenticator,
         id: SessionId,
     }
@@ -770,6 +773,85 @@ mod tests {
         do_test_query("127.0.0.1:10000", "host=localhost port=10000").await;
     }
 
+    #[tokio::test]
+    async fn test_malformed_startup_requests_keep_server_accepting_connections() {
+        tokio::time::timeout(Duration::from_secs(10), async {
+            let mut packets = Vec::new();
+            for len in [8, 12, 17] {
+                let mut packet = BytesMut::new();
+                packet.put_i32(len);
+                packet.put_i32(80877102);
+                packet.resize(len as usize, 0);
+                packets.push(packet.freeze());
+            }
+            for len in [i32::MIN, -1, 0, 7, i32::MAX] {
+                packets.push(Bytes::copy_from_slice(&len.to_be_bytes()));
+            }
+            for code in [80877103, 80877104, 0] {
+                let mut packet = BytesMut::new();
+                packet.put_i32(9);
+                packet.put_i32(code);
+                packet.put_u8(0);
+                packets.push(packet.freeze());
+            }
+            let connections = packets.len() + 1;
+            let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
+            let addr = listener.local_addr().unwrap();
+            let server = tokio::spawn(async move {
+                let session_mgr = Arc::new(MockSessionManager::default());
+                // Handle malformed requests followed by a normal query connection.
+                for _ in 0..connections {
+                    let (stream, peer_addr) = listener.accept().await.unwrap();
+                    handle_connection(
+                        stream,
+                        session_mgr.clone(),
+                        Arc::new(Address::Tcp(peer_addr)),
+                        ConnectionContext {
+                            tls_config: None,
+                            sql_option_redaction: None,
+                            message_memory_manager: MessageMemoryManager::new(
+                                u64::MAX,
+                                u64::MAX,
+                                u64::MAX,
+                            )
+                            .into(),
+                            stream_flush_threshold_bytes: 64 * 1024,
+                        },
+                    )
+                    .await;
+                }
+            });
+
+            for packet in packets {
+                let mut stream = TcpStream::connect(addr).await.unwrap();
+                stream.write_all(&packet).await.unwrap();
+                stream.flush().await.unwrap();
+                // The complete malformed frame must be rejected while the client stays open.
+                match stream.read(&mut [0]).await {
+                    Ok(0) => {}
+                    // Rejecting a header before reading its body can reset the connection.
+                    Err(err) if err.kind() == std::io::ErrorKind::ConnectionReset => {}
+                    result => panic!("expected connection closure, got {result:?}"),
+                }
+            }
+
+            let (client, connection) = tokio_postgres::connect(
+                &format!("host=127.0.0.1 port={} user=mock", addr.port()),
+                NoTls,
+            )
+            .await
+            .unwrap();
+            let connection = tokio::spa
```

---

### Incident Patch 2: `55b97ed5` (2026-12-01)
**Commit Message**: feat(meta): remove manual subscription requirement for cross-database MVs (#27195)

**File**: `e2e_test/backfill/cross_db/cross_db_mv.slt` (modified, +0/-24)
```diff
@@ -28,18 +28,6 @@ select distinct on (k) k, v
 from t_order
 order by k, ts desc, id desc;
 
-statement ok
-set database to d2;
-
-statement ok
-set database to d1;
-
-statement ok
-create subscription sub from t1 with(retention = '1D');
-
-statement ok
-create subscription sub_order from mv_order_src with(retention = '1D');
-
 statement ok
 insert into t_order values (2, 1, 20, '2026-01-02 00:00:00');
 
@@ -104,9 +92,6 @@ set database to d1;
 statement ok
 create table t_rate_limit(v1 int);
 
-statement ok
-create subscription sub_rate_limit from t_rate_limit with(retention = '1D');
-
 statement ok
 set database to d2;
 
@@ -164,15 +149,6 @@ drop materialized view mv_order_dst;
 statement ok
 set database to d1;
 
-statement ok
-drop subscription sub_order;
-
-statement ok
-drop subscription sub_rate_limit;
-
-statement ok
-drop subscription sub;
-
 statement ok
 drop materialized view mv_order_src;
 
```

**File**: `e2e_test/streaming/cross_db_mv.slt` (modified, +7/-26)
```diff
@@ -19,21 +19,8 @@ insert into t1 select * from generate_series(1, 10000);
 statement ok
 set database to d2;
 
-# requires log store to support cross-db mv
-statement error
-create materialized view mv1 as select * from d1.public.t1;
-
-statement ok
-set database to d1;
-
-statement ok
-create subscription sub from t1 with(retention = '1D');
-
 statement ok
-create subscription sub2 from t1 with(retention = '1D');
-
-statement ok
-set database to d2;
+create schema s2;
 
 query ok
 select count(*) from d1.public.t1;
@@ -49,16 +36,17 @@ select count(*) from mv1;
 10000
 
 statement ok
-create table t2(v2 int);
+create table s2.t2(v2 int);
 
 statement ok
-insert into t2 select * from generate_series(1, 100);
+insert into s2.t2 select * from generate_series(1, 100);
 
 statement ok
-create materialized view mv2 as select t2.v2 from d1.public.t1 join t2 on t1.v1 = t2.v2;
+create materialized view s2.mv2 as
+select t2.v2 from d1.public.t1 join s2.t2 on t1.v1 = t2.v2;
 
 query ok
-select count(*) from mv2;
+select count(*) from s2.mv2;
 ----
 100
 
@@ -69,21 +57,14 @@ set database to d1;
 statement error
 drop table t1 cascade;
 
-statement ok
-drop subscription sub2;
-
-# requires at least one active subscription to maintain log store.
-statement error
-drop subscription sub;
-
 statement ok
 set database to d2;
 
 statement ok
 drop materialized view mv1;
 
 statement ok
-drop materialized view mv2;
+drop schema s2 cascade;
 
 statement ok
 set database to d1;
```

**File**: `proto/catalog.proto` (modified, +5/-1)
```diff
@@ -248,7 +248,7 @@ message Subscription {
   uint32 id = 1;
   string name = 2;
   string definition = 3;
-  uint64 retention_seconds = 6;
+  optional uint64 retention_seconds = 6;
   uint32 database_id = 8;
   uint32 schema_id = 9;
   uint32 dependent_table_id = 10;
@@ -259,6 +259,10 @@ message Subscription {
   optional string created_at_cluster_version = 16;
 
   SubscriptionState subscription_state = 19;
+
+  // Set only for the internal subscription that keeps an upstream cross-database
+  // materialized view's change log alive for a downstream streaming job.
+  optional uint32 cross_db_downstream_job_id = 20;
 }
 
 message ConnectionParams {
```

**File**: `src/frontend/src/catalog/subscription_catalog.rs` (modified, +7/-14)
```diff
@@ -14,15 +14,12 @@
 
 use risingwave_common::catalog::{TableId, UserId};
 pub use risingwave_common::id::SubscriptionId;
-use risingwave_common::id::{DatabaseId, SchemaId};
+use risingwave_common::id::{DatabaseId, JobId, SchemaId};
 use risingwave_common::util::epoch::Epoch;
 use risingwave_pb::catalog::PbSubscription;
 use risingwave_pb::catalog::subscription::PbSubscriptionState;
 
 use super::OwnedByUserCatalog;
-use crate::WithOptions;
-use crate::error::{ErrorCode, Result};
-use crate::handler::util::convert_interval_to_u64_seconds;
 
 #[derive(Clone, Debug, PartialEq, Eq, Hash)]
 #[cfg_attr(test, derive(Default))]
@@ -37,7 +34,10 @@ pub struct SubscriptionCatalog {
     pub definition: String,
 
     /// The retention seconds of the subscription.
-    pub retention_seconds: u64,
+    pub retention_seconds: Option<u64>,
+
+    /// The downstream job owning an internal cross-database subscription.
+    pub cross_db_downstream_job_id: Option<JobId>,
 
     /// The database id
     pub database_id: DatabaseId,
@@ -68,15 +68,6 @@ pub enum SubscriptionState {
 }
 
 impl SubscriptionCatalog {
-    pub fn set_retention_seconds(&mut self, properties: &WithOptions) -> Result<()> {
-        let retention_seconds_str = properties.get("retention").ok_or_else(|| {
-            ErrorCode::InternalError("Subscription retention time not set.".to_owned())
-        })?;
-        let retention_seconds = convert_interval_to_u64_seconds(retention_seconds_str)?;
-        self.retention_seconds = retention_seconds;
-        Ok(())
-    }
-
     pub fn create_sql(&self) -> String {
         self.definition.clone()
     }
@@ -99,6 +90,7 @@ impl SubscriptionCatalog {
                 SubscriptionState::Init => PbSubscriptionState::Init.into(),
                 SubscriptionState::Created => PbSubscriptionState::Created.into(),
             },
+            cross_db_downstream_job_id: self.cross_db_downstream_job_id,
         }
     }
 }
@@ -110,6 +102,7 @@ impl From<&PbSubscription> for SubscriptionCatalog {
             name: prost.name.clone(),
             definition: prost.definition.clone(),
             retention_seconds: prost.retention_seconds,
+            cross_db_downstream_job_id: prost.cross_db_downstream_job_id,
             database_id: prost.database_id,
             schema_id: prost.schema_id,
             dependent_table_id: prost.dependent_table_id,
```

**File**: `src/frontend/src/catalog/system_catalog/rw_catalog/rw_subscriptions.rs` (modified, +3/-2)
```diff
@@ -28,7 +28,7 @@ struct RwSubscription {
     schema_name: String,
     owner: UserId,
     definition: String,
-    retention_seconds: i64,
+    retention_seconds: Option<i64>,
     acl: Vec<String>,
     initialized_at: Option<Timestamptz>,
     created_at: Option<Timestamptz>,
@@ -51,14 +51,15 @@ fn read_rw_subscriptions_info(reader: &SysCatalogReaderImpl) -> Result<Vec<RwSub
         .flat_map(|schema| {
             schema
                 .iter_subscription_with_acl(current_user)
+                .filter(|subscription| subscription.cross_db_downstream_job_id.is_none())
                 .map(|subscription| RwSubscription {
                     id: subscription.id,
                     name: subscription.name.clone(),
                     schema_id: schema.id(),
                     schema_name: schema.name(),
                     owner: subscription.owner,
                     definition: subscription.definition.clone(),
-                    retention_seconds: subscription.retention_seconds as i64,
+                    retention_seconds: subscription.retention_seconds.map(|v| v as i64),
                     acl: get_acl_items(subscription.id, false, &users, username_map),
                     initialized_at: subscription
                         .initialized_at_epoch
```

**File**: `src/frontend/src/handler/create_subscription.rs` (modified, +9/-6)
```diff
@@ -22,8 +22,8 @@ use super::{HandlerArgs, RwPgResponse};
 use crate::catalog::subscription_catalog::{
     SubscriptionCatalog, SubscriptionId, SubscriptionState,
 };
-use crate::error::Result;
-use crate::handler::util::reject_internal_table_dependency;
+use crate::error::{ErrorCode, Result};
+use crate::handler::util::{convert_interval_to_u64_seconds, reject_internal_table_dependency};
 use crate::scheduler::streaming_manager::CreatingStreamingJobInfo;
 use crate::session::SessionImpl;
 use crate::{Binder, OptimizerContext, OptimizerContextRef};
@@ -50,12 +50,17 @@ pub fn create_subscription_catalog(
     )?;
     reject_internal_table_dependency(dependent_table.as_ref(), "CREATE SUBSCRIPTION")?;
     let dependent_table_id = dependent_table.id;
+    let retention = context.with_options().get("retention").ok_or_else(|| {
+        ErrorCode::InternalError("Subscription retention time not set.".to_owned())
+    })?;
+    let retention_seconds = convert_interval_to_u64_seconds(retention)?;
 
-    let mut subscription_catalog = SubscriptionCatalog {
+    let subscription_catalog = SubscriptionCatalog {
         id: SubscriptionId::placeholder(),
         name: subscription_name,
         definition,
-        retention_seconds: 0,
+        retention_seconds: Some(retention_seconds),
+        cross_db_downstream_job_id: None,
         database_id: subscription_database_id,
         schema_id: subscription_schema_id,
         dependent_table_id,
@@ -67,8 +72,6 @@ pub fn create_subscription_catalog(
         subscription_state: SubscriptionState::Init,
     };
 
-    subscription_catalog.set_retention_seconds(context.with_options())?;
-
     Ok(subscription_catalog)
 }
 
```

**File**: `src/frontend/src/handler/declare_cursor.rs` (modified, +25/-4)
```diff
@@ -66,30 +66,51 @@ pub async fn handle_declare_subscription_cursor(
             Binder::resolve_schema_qualified_name(db_name, &sub_name)?;
         session.get_subscription_by_name(sub_schema_name, &sub_name)?
     };
+    let retention_seconds = match (
+        subscription.cross_db_downstream_job_id,
+        subscription.retention_seconds,
+    ) {
+        (Some(_), _) => {
+            return Err(ErrorCode::InvalidInputSyntax(
+                "internal cross-database subscriptions cannot be used by cursors".to_owned(),
+            )
+            .into());
+        }
+        (None, Some(retention_seconds)) => retention_seconds,
+        (None, None) => {
+            return Err(ErrorCode::InternalError(
+                "user subscription has no retention time".to_owned(),
+            )
+            .into());
+        }
+    };
     // Start the first query of cursor, which includes querying the table and querying the subscription's logstore
     let start_rw_timestamp = match rw_timestamp {
         risingwave_sqlparser::ast::Since::TimestampMsNum(start_rw_timestamp) => {
-            check_cursor_unix_millis(start_rw_timestamp, subscription.retention_seconds)?;
+            check_cursor_unix_millis(start_rw_timestamp, retention_seconds)?;
             Some(convert_unix_millis_to_logstore_u64(start_rw_timestamp))
         }
         risingwave_sqlparser::ast::Since::ProcessTime => Some(Epoch::now().0),
         risingwave_sqlparser::ast::Since::Begin => {
-            let min_unix_millis =
-                Epoch::now().as_unix_millis() - subscription.retention_seconds * 1000;
+            let min_unix_millis = Epoch::now().as_unix_millis() - retention_seconds * 1000;
             let subscription_build_millis = subscription.created_at_epoch.unwrap().as_unix_millis();
             let min_unix_millis = std::cmp::max(min_unix_millis, subscription_build_millis);
             Some(convert_unix_millis_to_logstore_u64(min_unix_millis))
         }
         risingwave_sqlparser::ast::Since::Full => None,
     };
+    let subscription_schema_id = subscription.schema_id;
+    let subscription_name = subscription.name.clone();
     // Create cursor based on the response
     if let Err(e) = session
         .get_cursor_manager()
         .add_subscription_cursor(
             cursor_name.real_value(),
             start_rw_timestamp,
             subscription.dependent_table_id,
-            subscription,
+            retention_seconds,
+            subscription_schema_id,
+            subscription_name,
             &handler_args,
         )
         .await
```

**File**: `src/frontend/src/handler/show.rs` (modified, +2/-2)
```diff
@@ -442,7 +442,7 @@ struct ShowCreateObjectRow {
 #[fields(style = "Title Case")]
 struct ShowSubscriptionRow {
     name: ObjectNameField,
-    retention_seconds: i64,
+    retention_seconds: Option<i64>,
 }
 
 #[derive(Fields)]
@@ -619,7 +619,7 @@ pub async fn handle_show_object(
                     .iter_subscription_with_acl(&current_user)
                     .map(|t| ShowSubscriptionRow {
                         name: with_schema_name(&schema.name, &t.name),
-                        retention_seconds: t.retention_seconds as i64,
+                        retention_seconds: t.retention_seconds.map(|v| v as i64),
                     })
                     .collect()
             });
```

---

### Incident Patch 3: `f17dbbbb` (2026-11-30)
**Commit Message**: fix(frontend): preserve snapshot scan keys through predicate pull-up (#28068)

**File**: `ci/scripts/run-backfill-tests.sh` (modified, +2/-0)
```diff
@@ -335,6 +335,8 @@ test_snapshot_backfill() {
 
   sqllogictest -p 4566 -d dev 'e2e_test/backfill/snapshot_backfill/distinct_on_join_double_insert.slt'
 
+  sqllogictest -p 4566 -d dev 'e2e_test/backfill/snapshot_backfill/filtered_union.slt'
+
   kill_cluster
 }
 
```

**File**: `e2e_test/backfill/snapshot_backfill/filtered_union.slt` (added, +162/-0)
```diff
@@ -0,0 +1,162 @@
+# Preserve the physical scan key through predicate pull-up under UNION ALL.
+statement ok
+SET RW_IMPLICIT_FLUSH = true;
+
+statement ok
+SET streaming_parallelism = 2;
+
+statement ok
+SET streaming_use_snapshot_backfill = true;
+
+statement ok
+CREATE TABLE union_input (id int PRIMARY KEY, k int, v int);
+
+statement ok
+INSERT INTO union_input VALUES (1, 1, 10), (2, -1, 20), (3, 2, -30);
+
+# Storage PK is (v, id), while the logical stream key is id.
+statement ok
+CREATE MATERIALIZED VIEW union_ordered AS SELECT * FROM union_input ORDER BY v;
+
+statement ok
+CREATE MATERIALIZED VIEW union_plain AS SELECT * FROM union_input;
+
+statement ok
+SET streaming_use_snapshot_backfill = false;
+
+statement ok
+CREATE MATERIALIZED VIEW union_arrangement AS
+SELECT id, k FROM union_ordered WHERE k > 0
+UNION ALL
+SELECT id, k FROM union_plain;
+
+statement ok
+SET streaming_use_snapshot_backfill = true;
+
+statement ok
+SET BACKGROUND_DDL = true;
+
+# k is not a PK column, so this exercises the residual predicate path.
+# v is hidden in the union output but must remain part of the scan key.
+statement ok
+CREATE MATERIALIZED VIEW union_snapshot WITH (backfill_rate_limit = 0) AS
+SELECT id, k FROM union_ordered WHERE k > 0
+UNION ALL
+SELECT id, k FROM union_plain;
+
+query T retry 4 backoff 1s
+SELECT backfill_type FROM rw_catalog.rw_ddl_progress;
+----
+SNAPSHOT_BACKFILL
+
+# Change both predicate membership and the physical row identity during backfill.
+statement ok
+UPDATE union_input SET k = -1, v = 40 WHERE id = 1;
+
+statement ok
+UPDATE union_input SET k = 2, v = -50 WHERE id = 2;
+
+statement ok
+DELETE FROM union_input WHERE id = 3;
+
+statement ok
+INSERT INTO union_input VALUES (4, 3, 60);
+
+statement ok
+ALTER MATERIALIZED VIEW union_snapshot SET backfill_rate_limit = default;
+
+statement ok
+wait;
+
+query II rowsort
+SELECT * FROM union_snapshot;
+----
+1 -1
+2 2
+2 2
+4 3
+4 3
+
+query II rowsort
+SELECT * FROM union_arrangement;
+----
+1 -1
+2 2
+2 2
+4 3
+4 3
+
+# The leading physical PK predicate exercises the direct scan-range path.
+statement ok
+CREATE MATERIALIZED VIEW union_range WITH (backfill_rate_limit = 0) AS
+SELECT id, k FROM union_ordered WHERE v > 0
+UNION ALL
+SELECT id, k FROM union_plain;
+
+query T retry 4 backoff 1s
+SELECT backfill_type FROM rw_catalog.rw_ddl_progress;
+----
+SNAPSHOT_BACKFILL
+
+statement ok
+UPDATE union_input SET v = -40 WHERE id = 1;
+
+statement ok
+UPDATE union_input SET v = 50 WHERE id = 2;
+
+statement ok
+ALTER MATERIALIZED VIEW union_range SET backfill_rate_limit = default;
+
+statement ok
+wait;
+
+query II rowsort
+SELECT * FROM union_range;
+----
+1 -1
+2 2
+2 2
+4 3
+4 3
+
+# Verify subsequent streaming updates still use the right row identity.
+statement ok
+UPDATE union_input SET k = 5, v = 80 WHERE id = 1;
+
+query II rowsort
+SELECT * FROM union_snapshot;
+----
+1 5
+1 5
+2 2
+2 2
+4 3
+4 3
+
+query II rowsort
+SELECT * FROM union_range;
+----
+1 5
+1 5
+2 2
+2 2
+4 3
+4 3
+
+statement ok
+DROP MATERIALIZED VIEW union_range;
+
+statement ok
+DROP MATERIALIZED VIEW union_snapshot;
+
+statement ok
+DROP MATERIALIZED VIEW union_arrangement;
+
+statement ok
+DROP MATERIALIZED VIEW union_plain;
+
+statement ok
+DROP MATERIALIZED VIEW union_ordered;
+
+statement ok
+DROP TABLE union_input;
```

**File**: `src/frontend/planner_test/tests/testdata/input/snapshot_scan_key.yaml` (added, +52/-0)
```diff
@@ -0,0 +1,52 @@
+# ORDER BY v puts v before the logical stream key id in the storage primary key.
+- id: setup
+  sql: |
+    create table t (id int primary key, k int, v int);
+    create materialized view ordered_mv as select * from t order by v;
+    create materialized view plain_mv as select * from t;
+  expected_outputs: []
+
+- name: snapshot backfill preserves expanded key when pulling up a residual predicate
+  before:
+    - setup
+  sql: |
+    set streaming_use_snapshot_backfill = true;
+    explain (verbose) create materialized view downstream as
+    select id from ordered_mv where k > 0
+    union all
+    select id from plain_mv;
+  expected_outputs:
+    - explain_output
+
+- name: snapshot backfill preserves expanded key when pushing down a scan range
+  before:
+    - setup
+  sql: |
+    set streaming_use_snapshot_backfill = true;
+    select id, k from ordered_mv where v > 0
+    union all
+    select id, k from plain_mv;
+  expected_outputs:
+    - stream_plan
+
+- name: arrangement backfill keeps the logical key when pulling up a residual predicate
+  before:
+    - setup
+  sql: |
+    set streaming_use_snapshot_backfill = false;
+    select id, k from ordered_mv where k > 0
+    union all
+    select id, k from plain_mv;
+  expected_outputs:
+    - stream_plan
+
+- name: arrangement backfill keeps the logical key when pulling up a primary key predicate
+  before:
+    - setup
+  sql: |
+    set streaming_use_snapshot_backfill = false;
+    select id, k from ordered_mv where v > 0
+    union all
+    select id, k from plain_mv;
+  expected_outputs:
+    - stream_plan
```

**File**: `src/frontend/planner_test/tests/testdata/input/vector_search.yaml` (modified, +7/-0)
```diff
@@ -62,6 +62,13 @@
     create table items (id int primary key, unindexed timestamptz, name string, embedding vector(3)) append only;
     create index vector_index on items using flat (embedding) include (name) with (distance_type = 'inner_product');
   expected_outputs: []
+- before:
+    - create_table_and_index
+  name: a vector index cannot be consumed by an ordinary streaming scan
+  sql: |
+    SELECT * FROM vector_index;
+  expected_outputs:
+    - stream_error
 - before:
     - create_table_and_index
   sql: |
```

**File**: `src/frontend/planner_test/tests/testdata/output/snapshot_scan_key.yaml` (added, +79/-0)
```diff
@@ -0,0 +1,79 @@
+# This file is automatically generated. See `src/frontend/planner_test/README.md` for more information.
+- id: setup
+  sql: |
+    create table t (id int primary key, k int, v int);
+    create materialized view ordered_mv as select * from t order by v;
+    create materialized view plain_mv as select * from t;
+- name: snapshot backfill preserves expanded key when pulling up a residual predicate
+  before:
+  - setup
+  sql: |
+    set streaming_use_snapshot_backfill = true;
+    explain (verbose) create materialized view downstream as
+    select id from ordered_mv where k > 0
+    union all
+    select id from plain_mv;
+  explain_output: |
+    StreamMaterialize { columns: [id, ordered_mv.id(hidden), ordered_mv.v(hidden), $src(hidden)], stream_key: [ordered_mv.id, ordered_mv.v, $src], pk_columns: [ordered_mv.id, ordered_mv.v, $src], pk_conflict: NoCheck }
+    └─StreamUnion { all: true }
+      ├─StreamExchange { dist: HashShard(ordered_mv.id, ordered_mv.v, 0:Int32) }
+      │ └─StreamProject { exprs: [ordered_mv.id, ordered_mv.id, ordered_mv.v, 0:Int32] }
+      │   └─StreamFilter { predicate: (ordered_mv.k > 0:Int32) }
+      │     └─StreamTableScan { table: ordered_mv, columns: [ordered_mv.id, ordered_mv.v, ordered_mv.k], stream_scan_type: SnapshotBackfill, stream_key: [ordered_mv.id, ordered_mv.v], pk: [v, id], dist: UpstreamHashShard(ordered_mv.id) }
+      └─StreamExchange { dist: HashShard(plain_mv.id, null:Int32, 1:Int32) }
+        └─StreamProject { exprs: [plain_mv.id, plain_mv.id, null:Int32, 1:Int32] }
+          └─StreamTableScan { table: plain_mv, columns: [plain_mv.id], stream_scan_type: SnapshotBackfill, stream_key: [plain_mv.id], pk: [id], dist: UpstreamHashShard(plain_mv.id) }
+- name: snapshot backfill preserves expanded key when pushing down a scan range
+  before:
+  - setup
+  sql: |
+    set streaming_use_snapshot_backfill = true;
+    select id, k from ordered_mv where v > 0
+    union all
+    select id, k from plain_mv;
+  stream_plan: |-
+    StreamMaterialize { columns: [id, k, ordered_mv.id(hidden), ordered_mv.v(hidden), $src(hidden)], stream_key: [ordered_mv.id, ordered_mv.v, $src], pk_columns: [ordered_mv.id, ordered_mv.v, $src], pk_conflict: NoCheck }
+    └─StreamUnion { all: true }
+      ├─StreamExchange { dist: HashShard(ordered_mv.id, ordered_mv.v, 0:Int32) }
+      │ └─StreamProject { exprs: [ordered_mv.id, ordered_mv.k, ordered_mv.id, ordered_mv.v, 0:Int32] }
+      │   └─StreamFilter { predicate: (ordered_mv.v > 0:Int32) }
+      │     └─StreamTableScan { table: ordered_mv, columns: [ordered_mv.id, ordered_mv.k, ordered_mv.v], pk_scan_range: v > Some(Int32(0)), stream_scan_type: SnapshotBackfill, stream_key: [ordered_mv.id, ordered_mv.v], pk: [v, id], dist: UpstreamHashShard(ordered_mv.id) }
+      └─StreamExchange { dist: HashShard(plain_mv.id, null:Int32, 1:Int32) }
+        └─StreamProject { exprs: [plain_mv.id, plain_mv.k, plain_mv.id, null:Int32, 1:Int32] }
+          └─StreamTableScan { table: plain_mv, columns: [plain_mv.id, plain_mv.k], stream_scan_type: SnapshotBackfill, stream_key: [plain_mv.id], pk: [id], dist: UpstreamHashShard(plain_mv.id) }
+- name: arrangement backfill keeps the logical key when pulling up a residual predicate
+  before:
+  - setup
+  sql: |
+    set streaming_use_snapshot_backfill = false;
+    select id, k from ordered_mv where k > 0
+    union all
+    select id, k from plain_mv;
+  stream_plan: |-
+    StreamMaterialize { columns: [id, k, $src(hidden)], stream_key: [id, $src], pk_columns: [id, $src], pk_conflict: NoCheck }
+    └─StreamUnion { all: true }
+      ├─StreamExchange { dist: HashShard(ordered_mv.id, 0:Int32) }
+      │ └─StreamProject { exprs: [ordered_mv.id, ordered_mv.k, 0:Int32] }
+      │   └─StreamFilter { predicate: (ordered_mv.k > 0:Int32) }
+      │     └─StreamTableScan { table: ordered_mv, columns: [ordered_mv.id, ordered_mv.k, ordered_mv.v], stream_scan_type: ArrangementBackfill, stream_key: [ordered_mv.id], pk: [v, id], dist: UpstreamHashShard(ordered_mv.id) }
+      └─StreamExchange { dist: HashShard(plain_mv.id, 1:Int32) }
+        └─StreamProject { exprs: [plain_mv.id, plain_mv.k, 1:Int32] }
+          └─StreamTableScan { table: plain_mv, columns: [plain_mv.id, plain_mv.k], stream_scan_type: ArrangementBackfill, stream_key: [plain_mv.id], pk: [id], dist: UpstreamHashShard(plain_mv.id) }
+- name: arrangement backfill keeps the logical key when pulling up a primary key predicate
+  before:
+  - setup
+  sql: |
+    set streaming_use_snapshot_backfill = false;
+    select id, k from ordered_mv where v > 0
+    union all
+    select id, k from plain_mv;
+  stream_plan: |-
+    StreamMaterialize { columns: [id, k, $src(hidden)], stream_key: [id, $src], pk_columns: [id, $src], pk_conflict: NoCheck }
+    └─StreamUnion { all: true }
+      ├─StreamExchange { dist: HashShard(ordered_mv.id, 0:Int32) }
+      │ └─StreamProject { exprs: [ordered_mv.id, ordered_mv.k, 0:Int32] }
+      │   └─Stre
```

**File**: `src/frontend/planner_test/tests/testdata/output/vector_search.yaml` (modified, +8/-0)
```diff
@@ -142,6 +142,14 @@
   sql: |
     create table items (id int primary key, unindexed timestamptz, name string, embedding vector(3)) append only;
     create index vector_index on items using flat (embedding) include (name) with (distance_type = 'inner_product');
+- name: a vector index cannot be consumed by an ordinary streaming scan
+  before:
+  - create_table_and_index
+  sql: |
+    SELECT * FROM vector_index;
+  stream_error: |-
+    Not supported: table "vector_index" cannot be read by a streaming scan
+    HINT: Read from the upstream table or materialized view instead.
 - before:
   - create_table_and_index
   sql: |
```

**File**: `src/frontend/src/catalog/table_catalog.rs` (modified, +10/-0)
```diff
@@ -388,6 +388,16 @@ impl TableCatalog {
         self.table_type == TableType::Internal
     }
 
+    /// Whether an ordinary streaming table scan can consume this relation.
+    /// Executor state tables are not exposed as upstream streaming relations, and
+    /// vector indexes use specialized storage and search operators instead of table scans.
+    pub fn supports_streaming_scan(&self) -> bool {
+        matches!(
+            self.table_type,
+            TableType::Table | TableType::MaterializedView | TableType::Index
+        )
+    }
+
     pub fn is_mview(&self) -> bool {
         self.table_type == TableType::MaterializedView
     }
```

**File**: `src/frontend/src/optimizer/plan_node/generic/table_scan.rs` (modified, +70/-8)
```diff
@@ -27,7 +27,6 @@ use super::GenericPlanNode;
 use crate::TableCatalog;
 use crate::catalog::ColumnId;
 use crate::catalog::index_catalog::{TableIndex, VectorIndex};
-use crate::catalog::table_catalog::TableType;
 use crate::expr::{Expr, ExprImpl, ExprRewriter, ExprVisitor, FunctionCall, InputRef};
 use crate::optimizer::optimizer_context::OptimizerContextRef;
 use crate::optimizer::property::{FunctionalDependencySet, Order, WatermarkColumns};
@@ -52,6 +51,7 @@ pub struct TableScan {
     pub table_indexes: Vec<Arc<TableIndex>>,
     pub vector_indexes: Vec<Arc<VectorIndex>>,
     /// Table column indices used as the stream key of this scan operator.
+    /// `None` means no known key; `Some(vec![])` means at most one row.
     table_scan_stream_key: Option<Vec<usize>>,
     /// The pushed down predicates. It refers to column indexes of the table.
     pub predicate: Condition,
@@ -282,6 +282,7 @@ impl TableScan {
         };
 
         let new_predicate = self.predicate.clone().rewrite_expr(&mut rewriter);
+        let table_scan_stream_key = Some(index_table_catalog.stream_key());
 
         Self::new(
             new_output_col_idx,
@@ -291,23 +292,29 @@ impl TableScan {
             self.ctx.clone(),
             new_predicate,
             self.as_of.clone(),
+            table_scan_stream_key,
         )
     }
 
-    /// Create a `LogicalScan` node. Used internally by optimizer.
+    /// Create a fresh batch scan, retaining keys for logical uniqueness inference.
+    /// Do not use this to rebuild a scan after stream rewriting; preserve its key instead.
     #[allow(clippy::too_many_arguments)]
-    pub(crate) fn new(
-        output_col_idx: Vec<usize>, // the column index in the table
+    pub(crate) fn new_for_batch(
+        output_col_idx: Vec<usize>,
         table_catalog: Arc<TableCatalog>,
         table_indexes: Vec<Arc<TableIndex>>,
         vector_indexes: Vec<Arc<VectorIndex>>,
         ctx: OptimizerContextRef,
-        predicate: Condition, // refers to column indexes of the table
+        predicate: Condition,
         as_of: Option<AsOf>,
     ) -> Self {
-        let table_scan_stream_key = (!matches!(table_catalog.table_type, TableType::Internal))
+        // Internal catalogs do not declare a logical row key: an empty catalog key
+        // or the distribution columns alone must not imply uniqueness. Vector
+        // indexes likewise do not expose rows through an ordinary streaming scan.
+        let table_scan_stream_key = table_catalog
+            .supports_streaming_scan()
             .then(|| table_catalog.stream_key());
-        Self::new_inner(
+        Self::new(
             output_col_idx,
             table_catalog,
             table_indexes,
@@ -319,7 +326,11 @@ impl TableScan {
         )
     }
 
-    pub(crate) fn new_inner(
+    /// Create a scan with an explicit stream key in table-column coordinates.
+    /// Pass `None` for internal-table scans without a known logical stream key.
+    /// When rebuilding a scan of the same table, preserve its existing key.
+    #[allow(clippy::too_many_arguments)]
+    pub(crate) fn new(
         output_col_idx: Vec<usize>, // the column index in the table
         table_catalog: Arc<TableCatalog>,
         table_indexes: Vec<Arc<TableIndex>>,
@@ -452,3 +463,54 @@ impl TableScan {
         ColumnDesc::get_id_to_op_idx_mapping(&table_catalog.columns, Some(output_col_idx))
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use risingwave_common::types::DataType;
+
+    use super::*;
+    use crate::catalog::table_catalog::TableType;
+    use crate::optimizer::optimizer_context::OptimizerContext;
+    use crate::optimizer::plan_node::utils::TableCatalogBuilder;
+
+    #[tokio::test]
+    async fn test_batch_scan_key_functional_dependency() {
+        let mut builder = TableCatalogBuilder::default();
+        builder.add_column(&Field::with_name(DataType::Int32, "v"));
+        builder.add_column(&Field::with_name(DataType::Int32, "w"));
+        let mut table = builder.build(vec![], 0);
+
+        for (table_type, distribution_key, expected_key) in [
+            (TableType::Internal, vec![], None),
+            (TableType::Internal, vec![0], None),
+            (TableType::MaterializedView, vec![], Some(vec![])),
+            (TableType::Table, vec![0], Some(vec![0])),
+            (TableType::Index, vec![0], Some(vec![0])),
+            (TableType::VectorIndex, vec![0], None),
+        ] {
+            table.table_type = table_type;
+            table.distribution_key = distribution_key;
+            let scan = TableScan::new_for_batch(
+                vec![0, 1],
+                Arc::new(table.clone()),
+                vec![],
+                vec![],
+                OptimizerContext::mock(),
+                Condition::true_cond(),
+                None,
+            );
+
+            assert_eq!(scan.stream_key(), expected_key);
+            // Only an explicit empty key (e.g. a global aggregate MV) implies at most
+        
```

#### Recent Merged Pull Requests:
- **PR #28204** (2026-12-01): chore: bump main branch version to 3.3.0-alpha (@risingwave-ci)
- **PR #28189** (closed): chore(deps): Bump zstd from 0.13.3 to 0.14.4 (@dependabot[bot])
- **PR #28186** (2026-11-26): chore(deps): Bump simd-json from 0.17.0 to 0.18.1 (#27292) (@risingwave-ci)
- **PR #28185** (2026-11-26): chore(deps): Bump simd-json from 0.17.0 to 0.18.1 (#27292) (@risingwave-ci)
- **PR #28181** (2026-11-26): chore(deps): Bump axum-server from 0.8.0 to 0.9.2 (@dependabot[bot])
- **PR #28180** (closed): chore(deps): Bump jiff from 0.2.35 to 0.2.43 (@dependabot[bot])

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

## X. pgwire): reject malformed frontend requests without panicking

**RULE**:
When implementing operations in `src/utils/pgwire/src/pg_message.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2eb7dc3c`: pgwire): reject malformed frontend requests without panicking. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/utils/pgwire/src/pg_message.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// Maximum startup packet size excluding the length word, matching PostgreSQL.
const MAX_STARTUP_PACKET_LENGTH: i32 = 10000;

        if buf.remaining() != 8 {
        let kind = buf.try_get_u8()?;
        ensure_empty(&buf)?;
        let len = read_count(&mut buf, 2)?;
        let param_format_codes = (0..len)
            .map(|_| buf.try_get_i16())
            .collect::<std::result::Result<Vec<_>, _>>()?;
        let len = read_count(&mut buf, 4)?;
                let val_len = buf.try_get_i32()?;
                    Ok(None)
                    let val_len = usize::try_from(val_len).map_err(|_| {
                        Error::new(ErrorKind::InvalidInput, "invalid parameter length")
                    })?;
                    if val_len > buf.remaining() {
                        return Err(Error::new(
                            ErrorKind::InvalidInput,
                            "parameter length exceeds remaining payload",
                        ));
                    }
                    Ok(Some(buf.copy_to_bytes(val_len)))
            .collect::<Result<Vec<_>>>()?;
        let len = read_count(&mut buf, 2)?;
        let result_format_codes = (0..len)
            .map(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        if buf.remaining() < 8 {
        let kind = buf.get_u8();
        let len = buf.get_i16();
        let param_format_codes = (0..len).map(|_| buf.get_i16()).collect();
        let len = buf.get_i16();
                let val_len = buf.get_i32();
                    None
                    Some(buf.copy_to_bytes(val_len as usize))
            .collect();
        let len = buf.get_i16();
        let result_format_codes = (0..len).map(|_| buf.get_i16()).collect();
        let max_rows = buf.get_i32();
        let nparams = buf.get_i16();
        let type_ids: Vec<i32> = (0..nparams).map(|_| buf.get_i32()).collect();
        let kind = buf.get_u8();
    pub payload_len: i32,
        let payload_len = len - 4
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2eb7dc3c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
