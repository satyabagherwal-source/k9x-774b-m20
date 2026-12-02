# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: risingwavelabs-risingwave-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T16:35:39.225Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T16:35:39.225Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs-risingwave-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source**: github ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Source Version**: `d4ef4ca7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T16:35:32.873Z  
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
> **Harvest Timestamp**: 2026-12-02T16:35:32.868Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `risingwavelabs/risingwave`
- **Description**: Event streaming platform for agentic AI. Continuously ingest, transform, and serve event streams in real time, at scale.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9437 stars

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

### Incident Patch 1: `55d9ead3` (2026-12-02)
**Commit Message**: fix(source): stop reporting successful NATS JetStream acks as failures (#27740)

Co-authored-by: Xiaochong(Eddy) Wei <[REDACTED_EMAIL]>

**File**: `e2e_test/source_inline/nats/operation.py` (modified, +52/-1)
```diff
@@ -2,11 +2,14 @@
 import time
 import json
 import os
+import re
+import urllib.request
 from nats.aio.client import Client as NATS
 from nats.js.api import StreamConfig
 import psycopg2
 
 NATS_SERVER = os.environ.get("NATS_SERVER_URL", os.environ.get("RISEDEV_NATS_SERVER_URL", "nats://nats-server:4222"))
+COMPUTE_METRICS_URL = os.environ.get("RW_COMPUTE_METRICS_URL", "http://127.0.0.1:1222/metrics")
 
 async def create_stream(stream_name: str, subjects: str):
     # Create a NATS client
@@ -114,6 +117,49 @@ async def ensure_all_ack(stream_name: str, consumer_name: str):
         raise Exception(f"Consumer {consumer_name} on stream {stream_name} has {consumer.num_pending} pending messages")
     await nc.close()
 
+
+METRIC_LINE = re.compile(r'^(\w+)\{(.*)\}\s+(\S+)$')
+METRIC_LABEL = re.compile(r'(\w+)="((?:[^"\\]|\\.)*)"')
+
+
+def read_ack_metrics(metrics: str, source_name: str):
+    """Return the NATS JetStream ack success count and failure counts by error type of one source."""
+    success = 0.0
+    failures = {}
+    for line in metrics.splitlines():
+        match = METRIC_LINE.match(line)
+        if not match:
+            continue
+        name, labels, value = match.groups()
+        labels = dict(METRIC_LABEL.findall(labels))
+        if labels.get("source_name") != source_name or labels.get("connector_type") != "nats_jetstream":
+            continue
+        if name == "source_connector_ack_success_count":
+            success += float(value)
+        elif name == "source_connector_ack_failure_count":
+            error_type = labels.get("error_type")
+            failures[error_type] = failures.get(error_type, 0.0) + float(value)
+    return success, failures
+
+
+def validate_ack_metrics(source_name: str, timeout_secs: int = 60):
+    """Check that acks of a source are reported as successes and never as failures."""
+    deadline = time.time() + timeout_secs
+    while True:
+        with urllib.request.urlopen(COMPUTE_METRICS_URL, timeout=5) as response:
+            metrics = response.read().decode()
+        success, failures = read_ack_metrics(metrics, source_name)
+        failures = {error_type: count for error_type, count in failures.items() if count > 0}
+        print(f"Acks of {source_name}: success={success}, failures={failures}")
+        if failures:
+            raise Exception(f"NATS JetStream acks of {source_name} were counted as failures: {failures}")
+        if success > 0:
+            return
+        if time.time() >= deadline:
+            raise Exception(f"No successful NATS JetStream ack of {source_name} within {timeout_secs}s")
+        time.sleep(1)
+
+
 if __name__ == "__main__":
     import sys
     if len(sys.argv) < 2:
@@ -148,7 +194,12 @@ async def ensure_all_ack(stream_name: str, consumer_name: str):
         stream_name = sys.argv[2]
         consumer_name = sys.argv[3]
         asyncio.run(ensure_all_ack(stream_name, consumer_name))
+    elif command == "validate_ack_metrics":
+        if len(sys.argv) != 3:
+            print("Error: Source name is required")
+            sys.exit(1)
+        validate_ack_metrics(sys.argv[2])
     else:
         print(f"Unknown command: {command}")
-        print("Supported commands: create_stream, produce_stream, produce_stream_with_headers, validate_state, ensure_all_ack")
+        print("Supported commands: create_stream, produce_stream, produce_stream_with_headers, validate_state, ensure_all_ack, validate_ack_metrics")
         sys.exit(1)
```

**File**: `e2e_test/source_inline/nats/test.slt.serial` (modified, +32/-0)
```diff
@@ -67,6 +67,38 @@ python3 e2e_test/source_inline/nats/operation.py validate_state "t_nats" 4
 system ok
 python3 e2e_test/source_inline/nats/operation.py ensure_all_ack "teststream" "demo1"
 
+# test begin: explicit ack policy
+# Each message is acked on its own. Successful acks must be counted as successes,
+# not as failures (#27724).
+
+statement ok
+create table t_nats_explicit ( i int ) with (
+  connector = 'nats',
+  server_url='${RISEDEV_NATS_SERVER_URL}',
+  subject='testsubject',
+  connect_mode='plain',
+  consumer.durable_name = 'demo_explicit',
+  consumer.ack_policy = 'explicit',
+  stream='teststream',
+  consumer.max_ack_pending = '100000')
+format plain encode json;
+
+query T retry 3 backoff 5s
+select count(*) >= 100 from t_nats_explicit;
+----
+t
+
+system ok
+python3 e2e_test/source_inline/nats/operation.py validate_ack_metrics "t_nats_explicit"
+
+system ok
+python3 e2e_test/source_inline/nats/operation.py ensure_all_ack "teststream" "demo_explicit"
+
+statement ok
+drop table t_nats_explicit;
+
+# test end
+
 statement ok
 alter table t_nats set PARALLELISM to 6;
 
```

**File**: `src/connector/src/source/mod.rs` (modified, +18/-8)
```diff
@@ -62,7 +62,6 @@ pub mod utils;
 
 mod util;
 use std::collections::HashMap;
-use std::future::IntoFuture;
 use std::time::Duration;
 
 pub use base::{UPSTREAM_SOURCE_KEY, WEBHOOK_CONNECTOR, *};
@@ -321,20 +320,31 @@ impl WaitCheckpointTask {
                 reply_subjects_arrs,
                 ref ack_policy,
             ) => {
-                const ACK_RPC_TIMEOUT: Duration = Duration::from_secs(30);
+                // Same as the JetStream context timeout that the old `context.publish` path used.
+                const ACK_RPC_TIMEOUT: Duration = Duration::from_secs(5);
                 async fn ack(
                     context: &JetStreamContext,
                     reply_subject: String,
                     source_id_label: &str,
                     source_name: &str,
                 ) {
                     let fut = async {
-                        let ack_future = context
-                            .publish(reply_subject.clone(), "+ACK".into())
-                            .await
-                            .map_err(|e| e.to_report_string())?;
-                        ack_future
-                            .into_future()
+                        // Send the ack as a core NATS request, not `jetstream::Context::publish`.
+                        // The server confirms an ack with an empty reply, not a `PubAck`, so
+                        // waiting on a `PublishAckFuture` fails to parse it (see #20447). Any
+                        // reply means the ack was received.
+                        //
+                        // `timeout(None)` turns off the client's own request timeout (10 s by
+                        // default), so `ACK_RPC_TIMEOUT` is the only limit and a stuck ack is
+                        // counted as `Timeout`, not `Error`.
+                        context
+                            .client()
+                            .send_request(
+                                reply_subject.clone(),
+                                async_nats::Request::new()
+                                    .payload("+ACK".into())
+                                    .timeout(None),
+                            )
                             .await
                             .map_err(|e| e.to_report_string())?;
                         Ok::<(), String>(())
```

---

### Incident Patch 2: `d4ef4ca7` (2026-12-02)
**Commit Message**: fix(connector): fill CDC additional columns from source metadata on delete events (#27705)

Co-authored-by: Copilot <[REDACTED_EMAIL]>
Co-authored-by: xiaochong <[REDACTED_EMAIL]>
Co-authored-by: Claude Fable 5.1 <[REDACTED_EMAIL]>
Co-authored-by: Xiaochong(Eddy) Wei <[REDACTED_EMAIL]>

**File**: `e2e_test/source_inline/cdc/mysql/mysql_cdc_table_source_changelog.slt.serial` (modified, +19/-2)
```diff
@@ -42,6 +42,9 @@ sleep 2s
 
 statement ok
 CREATE SOURCE ts_cl (*)
+INCLUDE timestamp AS commit_ts
+INCLUDE database_name AS db_name
+INCLUDE table_name AS tbl_name
 WITH (snapshot = 'false')
 FROM s_cl TABLE 'risedev.t_cl';
 
@@ -74,11 +77,16 @@ statement ok
 CREATE MATERIALIZED VIEW cl_on_cl AS
 SELECT changelog_op, count(*) AS n FROM cl_full GROUP BY changelog_op;
 
+# Keeps the additional columns.
+statement ok
+CREATE MATERIALIZED VIEW cl_include AS
+WITH sub AS CHANGELOG FROM ts_cl SELECT id, commit_ts, db_name, tbl_name, changelog_op FROM sub;
+
 # Every changelog job carries its own singleton CDC scan and CdcFilter.
 query I
 SELECT count(*)
 FROM rw_fragments f JOIN rw_materialized_views m ON f.table_id = m.id
-WHERE m.name IN ('cl_full', 'cl_nopk', 'cl_oponly', 'cl_filtered', 'cl_agg')
+WHERE m.name IN ('cl_full', 'cl_nopk', 'cl_oponly', 'cl_filtered', 'cl_agg', 'cl_include')
   AND ('STREAM_CDC_SCAN' = ANY(f.flags) OR 'CDC_FILTER' = ANY(f.flags))
   AND (f.parallelism <> 1 OR f.distribution_type <> 'SINGLE');
 ----
@@ -133,6 +141,12 @@ SELECT changelog_op, n FROM cl_on_cl;
 1 5
 2 1
 
+# A DELETE still carries the additional columns.
+query ITTT retry 20 backoff 1s
+SELECT id, commit_ts IS NOT NULL, db_name, tbl_name FROM cl_include WHERE changelog_op = 2;
+----
+1 t risedev t_cl
+
 # Rescale every changelog consumer, including down to a single actor.
 statement ok
 ALTER MATERIALIZED VIEW cl_full SET PARALLELISM = 1;
@@ -152,7 +166,7 @@ ALTER MATERIALIZED VIEW cl_agg SET PARALLELISM = ADAPTIVE;
 query I
 SELECT count(*)
 FROM rw_fragments f JOIN rw_materialized_views m ON f.table_id = m.id
-WHERE m.name IN ('cl_full', 'cl_nopk', 'cl_oponly', 'cl_filtered', 'cl_agg')
+WHERE m.name IN ('cl_full', 'cl_nopk', 'cl_oponly', 'cl_filtered', 'cl_agg', 'cl_include')
   AND ('STREAM_CDC_SCAN' = ANY(f.flags) OR 'CDC_FILTER' = ANY(f.flags))
   AND (f.parallelism <> 1 OR f.distribution_type <> 'SINGLE');
 ----
@@ -288,6 +302,9 @@ DROP MATERIALIZED VIEW cl_nopk;
 statement ok
 DROP MATERIALIZED VIEW cl_full;
 
+statement ok
+DROP MATERIALIZED VIEW cl_include;
+
 statement ok
 DROP SOURCE ts_cl;
 
```

**File**: `src/connector/src/parser/debezium/debezium_parser.rs` (modified, +12/-0)
```diff
@@ -456,6 +456,18 @@ mod tests {
             }
             _ => panic!("unexpected parse result: {:?}", res),
         }
+
+        // A key-only delete has no `source` to read from, so additional columns are NULL.
+        let key = r#"{ "payload": { "O_ORDERKEY": 5 } }"#;
+        let res = parser
+            .parse_one_with_txn(Some(key.as_bytes().to_vec()), None, builder.row_writer())
+            .await;
+        assert!(matches!(res, Ok(ParseResult::Rows)));
+        builder.finish_current_chunk();
+        let chunk = builder.consume_ready_chunks().next().unwrap();
+        let (op, row) = chunk.rows().next().unwrap();
+        assert_eq!(op, Op::Delete);
+        assert!(row.datum_at(5).is_none());
     }
 
     #[tokio::test]
```

**File**: `src/connector/src/parser/unified/debezium.rs` (modified, +6/-3)
```diff
@@ -633,7 +633,10 @@ where
 {
     fn access_field(&self, desc: &SourceColumnDesc) -> super::AccessResult<DatumCow<'_>> {
         match self.op()? {
-            ChangeEventOperation::Delete => {
+            ChangeEventOperation::Delete
+                if desc.additional_column.column_type.is_none()
+                    || self.value_accessor.is_none() =>
+            {
                 // For delete events of MongoDB, the "before" and "after" field both are null in the value,
                 // we need to extract the _id field from the key.
                 if self.is_mongodb && desc.name == "_id" {
@@ -655,8 +658,8 @@ where
             }
 
             // value should not be None.
-            ChangeEventOperation::Upsert => {
-                // For upsert operation, if desc is an additional column, access field in the `SOURCE` field.
+            ChangeEventOperation::Upsert | ChangeEventOperation::Delete => {
+                // For upsert and delete operations, if desc is an additional column, access field in the `SOURCE` field.
                 desc.additional_column.column_type.as_ref().map_or_else(
                     || {
                         self.value_accessor
```

---

### Incident Patch 3: `063483dd` (2026-12-02)
**Commit Message**: fix(cdc): accept `transactional` as a user option (#28223)

Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `e2e_test/source_inline/cdc/cdc_option_guards.slt` (modified, +23/-15)
```diff
@@ -1,21 +1,28 @@
-# `transactional` and `cdc.source.needs.offset.commit.on.checkpoint` are set by RisingWave itself,
-# `auto.schema.change` is accepted only by the connectors that can apply the resulting DDL
-# events, and `heartbeat.table.auto.initialize` only by the connectors that can create the
-# heartbeat table. All checks run before the upstream database is contacted.
+# `cdc.source.needs.offset.commit.on.checkpoint` is set by RisingWave itself, `transactional` is
+# accepted only by the connectors that can keep the rows of one upstream transaction together,
+# `auto.schema.change` only by the connectors that can apply the resulting DDL events, and
+# `heartbeat.table.auto.initialize` only by the connectors that can create the heartbeat table.
+# All checks run before the upstream database is contacted.
+
+statement error transactional CDC for connector sqlserver-cdc
+create source sqlserver_transactional with (
+  connector = 'sqlserver-cdc',
+  transactional = 'true'
+) format plain encode json;
 
-statement error 'transactional' cannot be set
-create source mysql_transactional with (
-  connector = 'mysql-cdc',
+statement error transactional CDC for connector oracle-cdc
+create source oracle_transactional with (
+  connector = 'oracle-cdc',
   transactional = 'true'
 ) format plain encode json;
 
-statement error 'transactional' cannot be set
-create source postgres_transactional with (
-  connector = 'postgres-cdc',
-  transactional = 'false'
+statement error invalid value of 'transactional' option
+create source mysql_transactional_invalid with (
+  connector = 'mysql-cdc',
+  transactional = 'yes'
 ) format plain encode json;
 
-statement error 'transactional' cannot be set
+statement error transactional CDC for connector mongodb-cdc
 create table mongodb_transactional (_id jsonb primary key, payload jsonb) with (
   connector = 'mongodb-cdc',
   mongodb.url = 'mongodb://mongodb:27017/?replicaSet=rs0',
@@ -61,16 +68,17 @@ create source postgres_heartbeat_auto_initialize with (
   heartbeat.table.auto.initialize = 'yes'
 ) format plain encode json;
 
-# As a SECRET, the keys RisingWave sets and `auto.schema.change` are rejected outright. The other
-# checked options are checked by their resolved value, which the error does not show.
+# As a SECRET, the key RisingWave sets, `transactional` and `auto.schema.change` are rejected
+# outright. The other checked options are checked by their resolved value, which the error does
+# not show.
 
 statement ok
 create secret cdc_option_guards_secret with (backend = 'meta') as 'true';
 
 statement ok
 create secret cdc_option_guards_zero_secret with (backend = 'meta') as '0';
 
-statement error 'transactional' cannot be set
+statement error 'transactional' cannot be provided as a SECRET
 create source mysql_transactional_secret with (
   connector = 'mysql-cdc',
   transactional = secret cdc_option_guards_secret
```

**File**: `e2e_test/source_inline/cdc/mysql/mysql_transactional_option.slt` (added, +88/-0)
```diff
@@ -0,0 +1,88 @@
+control substitution on
+
+# A shared MySQL CDC source accepts both values of `transactional` and ingests the snapshot and
+# the changes of a multi-statement upstream transaction with either of them.
+
+statement ok
+drop source if exists s_mysql_transactional_off cascade;
+
+statement ok
+drop source if exists s_mysql_transactional_on cascade;
+
+system ok
+mysql -e "
+    CREATE DATABASE IF NOT EXISTS risedev;
+    USE risedev;
+    DROP TABLE IF EXISTS mysql_transactional_option;
+    CREATE TABLE mysql_transactional_option (id INT PRIMARY KEY, v INT);
+    INSERT INTO mysql_transactional_option VALUES (1, 10), (2, 20);
+"
+
+statement ok
+create source s_mysql_transactional_off with (
+  ${RISEDEV_MYSQL_WITH_OPTIONS_COMMON},
+  username = '${RISEDEV_MYSQL_USER}',
+  password = '${MYSQL_PWD}',
+  database.name = 'risedev',
+  transactional = 'false'
+);
+
+statement ok
+create source s_mysql_transactional_on with (
+  ${RISEDEV_MYSQL_WITH_OPTIONS_COMMON},
+  username = '${RISEDEV_MYSQL_USER}',
+  password = '${MYSQL_PWD}',
+  database.name = 'risedev',
+  transactional = 'true'
+);
+
+statement ok
+create table rw_mysql_transactional_off (id int primary key, v int)
+from s_mysql_transactional_off table 'risedev.mysql_transactional_option';
+
+statement ok
+create table rw_mysql_transactional_on (id int primary key, v int)
+from s_mysql_transactional_on table 'risedev.mysql_transactional_option';
+
+query II retry 30 backoff 1s
+select * from rw_mysql_transactional_off order by id;
+----
+1 10
+2 20
+
+query II retry 30 backoff 1s
+select * from rw_mysql_transactional_on order by id;
+----
+1 10
+2 20
+
+system ok
+mysql -e "
+    USE risedev;
+    START TRANSACTION;
+    UPDATE mysql_transactional_option SET v = 11 WHERE id = 1;
+    DELETE FROM mysql_transactional_option WHERE id = 2;
+    INSERT INTO mysql_transactional_option VALUES (3, 30);
+    COMMIT;
+"
+
+query II retry 30 backoff 1s
+select * from rw_mysql_transactional_off order by id;
+----
+1 11
+3 30
+
+query II retry 30 backoff 1s
+select * from rw_mysql_transactional_on order by id;
+----
+1 11
+3 30
+
+statement ok
+drop source s_mysql_transactional_off cascade;
+
+statement ok
+drop source s_mysql_transactional_on cascade;
+
+system ok
+mysql -e "DROP TABLE risedev.mysql_transactional_option;"
```

**File**: `e2e_test/source_inline/cdc/postgres/postgres_transactional_option.slt` (added, +104/-0)
```diff
@@ -0,0 +1,104 @@
+control substitution on
+
+# A shared PostgreSQL CDC source accepts both values of `transactional` and ingests the snapshot
+# and the changes of a multi-statement upstream transaction with either of them.
+
+statement ok
+drop source if exists pg_transactional_off_src cascade;
+
+statement ok
+drop source if exists pg_transactional_on_src cascade;
+
+system ok
+PGDATABASE=${PGDATABASE:-postgres} psql -c "
+    SELECT pg_terminate_backend(active_pid)
+    FROM pg_replication_slots
+    WHERE slot_name IN ('pg_transactional_off_slot', 'pg_transactional_on_slot') AND active_pid IS NOT NULL;
+    SELECT pg_sleep(1);
+    SELECT pg_drop_replication_slot(slot_name)
+    FROM pg_replication_slots
+    WHERE slot_name IN ('pg_transactional_off_slot', 'pg_transactional_on_slot');
+    DROP PUBLICATION IF EXISTS pg_transactional_off_pub;
+    DROP PUBLICATION IF EXISTS pg_transactional_on_pub;
+    DROP TABLE IF EXISTS public.pg_transactional_option CASCADE;
+    CREATE TABLE public.pg_transactional_option (id int PRIMARY KEY, v int);
+    INSERT INTO public.pg_transactional_option VALUES (1, 10), (2, 20);
+    "
+
+statement ok
+create source pg_transactional_off_src with (
+    connector = 'postgres-cdc',
+    hostname = '${PGHOST:localhost}',
+    port = '${PGPORT:5432}',
+    username = '${PGUSER:$USER}',
+    password = '${PGPASSWORD:}',
+    database.name = '${PGDATABASE:postgres}',
+    schema.name = 'public',
+    publication.name = 'pg_transactional_off_pub',
+    slot.name = 'pg_transactional_off_slot',
+    transactional = 'false'
+);
+
+statement ok
+create source pg_transactional_on_src with (
+    connector = 'postgres-cdc',
+    hostname = '${PGHOST:localhost}',
+    port = '${PGPORT:5432}',
+    username = '${PGUSER:$USER}',
+    password = '${PGPASSWORD:}',
+    database.name = '${PGDATABASE:postgres}',
+    schema.name = 'public',
+    publication.name = 'pg_transactional_on_pub',
+    slot.name = 'pg_transactional_on_slot',
+    transactional = 'true'
+);
+
+statement ok
+create table pg_transactional_off_t (id int primary key, v int)
+from pg_transactional_off_src table 'public.pg_transactional_option';
+
+statement ok
+create table pg_transactional_on_t (id int primary key, v int)
+from pg_transactional_on_src table 'public.pg_transactional_option';
+
+query II retry 30 backoff 1s
+select * from pg_transactional_off_t order by id;
+----
+1 10
+2 20
+
+query II retry 30 backoff 1s
+select * from pg_transactional_on_t order by id;
+----
+1 10
+2 20
+
+system ok
+PGDATABASE=${PGDATABASE:-postgres} psql -c "
+    BEGIN;
+    UPDATE public.pg_transactional_option SET v = 11 WHERE id = 1;
+    DELETE FROM public.pg_transactional_option WHERE id = 2;
+    INSERT INTO public.pg_transactional_option VALUES (3, 30);
+    COMMIT;
+    "
+
+query II retry 30 backoff 1s
+select * from pg_transactional_off_t order by id;
+----
+1 11
+3 30
+
+query II retry 30 backoff 1s
+select * from pg_transactional_on_t order by id;
+----
+1 11
+3 30
+
+statement ok
+drop source pg_transactional_off_src cascade;
+
+statement ok
+drop source pg_transactional_on_src cascade;
+
+system ok
+PGDATABASE=${PGDATABASE:-postgres} psql -c "DROP TABLE public.pg_transactional_option CASCADE;"
```

**File**: `src/connector/src/source/cdc/mod.rs` (modified, +5/-2)
```diff
@@ -106,8 +106,11 @@ pub trait CdcSourceRuntimeFlags: CdcSourceTypeTrait {
     const CAN_BACKFILL: bool = false;
     /// When true, the planner may choose parallelized backfill.
     const CAN_BACKFILL_IN_PARALLEL: bool = false;
-    /// When true, a shared source sets Debezium's `provide.transaction.metadata`, so that all rows
-    /// of one upstream transaction go into a single chunk.
+    /// When true, the connector accepts `transactional = true`, which sets Debezium's
+    /// `provide.transaction.metadata`. RisingWave then tries to keep all rows of one upstream
+    /// transaction in a single chunk. This is best effort: a transaction with too many rows, or
+    /// a rate-limited source, is still split across chunks. A shared source of such a connector
+    /// enables it unless the user sets `transactional = false`.
     const CAN_USE_TRANSACTION_METADATA: bool = false;
     /// When true, the connector accepts `auto.schema.change = true`, which makes Debezium emit
     /// schema change events that RisingWave applies to the CDC tables of the source. Set it only
```

**File**: `src/connector/src/with_options.rs` (modified, +1/-1)
```diff
@@ -162,7 +162,7 @@ pub trait WithPropertiesExt: Get + GetKeyIter + Sized {
         dispatch_cdc_source_type!(self.cdc_source_type(), T, T::CAN_BACKFILL, false)
     }
 
-    fn enable_transaction_metadata(&self) -> bool {
+    fn can_use_transaction_metadata(&self) -> bool {
         dispatch_cdc_source_type!(
             self.cdc_source_type(),
             T,
```

**File**: `src/frontend/src/handler/create_source.rs` (modified, +31/-8)
```diff
@@ -818,16 +818,36 @@ pub fn bind_connector_props(
         ))));
     }
     if with_properties.is_cdc_connector() {
-        if with_properties.contains_key(CDC_TRANSACTIONAL_KEY)
-            || with_properties
-                .secret_ref()
-                .contains_key(CDC_TRANSACTIONAL_KEY)
+        if with_properties
+            .secret_ref()
+            .contains_key(CDC_TRANSACTIONAL_KEY)
         {
-            return Err(RwError::from(ErrorCode::InvalidInputSyntax(format!(
-                "'{}' cannot be set: RisingWave enables transaction metadata itself for the connectors that support it",
+            return Err(RwError::from(ErrorCode::InvalidParameterValue(format!(
+                "'{}' cannot be provided as a SECRET; use a plaintext 'true' or 'false'",
                 CDC_TRANSACTIONAL_KEY
             ))));
         }
+        if let Some(value) = with_properties.get(CDC_TRANSACTIONAL_KEY)
+            && value.parse::<bool>().map_err(|_| {
+                ErrorCode::InvalidInputSyntax(format!(
+                    "invalid value of '{}' option",
+                    CDC_TRANSACTIONAL_KEY
+                ))
+            })?
+            && !with_properties.can_use_transaction_metadata()
+        {
+            return Err(ErrorCode::NotSupported(
+                format!(
+                    "transactional CDC for connector {}",
+                    with_properties.get_connector().unwrap()
+                ),
+                format!(
+                    "Remove the '{}' option or set it to false",
+                    CDC_TRANSACTIONAL_KEY
+                ),
+            )
+            .into());
+        }
         if with_properties.contains_key(CDC_NEEDS_OFFSET_COMMIT_ON_CHECKPOINT_KEY)
             || with_properties
                 .secret_ref()
@@ -881,8 +901,11 @@ pub fn bind_connector_props(
         with_properties.insert(CDC_SNAPSHOT_MODE_KEY.into(), CDC_SNAPSHOT_BACKFILL.into());
         // enable cdc sharing mode, which will capture all tables in the given `database.name`
         with_properties.insert(CDC_SHARING_MODE_KEY.into(), "true".into());
-        // enable transactional cdc
-        if with_properties.enable_transaction_metadata() {
+        // enable transactional cdc by default, only for the connectors that support transaction
+        // metadata and only if not already specified by user
+        if with_properties.can_use_transaction_metadata()
+            && !with_properties.contains_key(CDC_TRANSACTIONAL_KEY)
+        {
             with_properties.insert(CDC_TRANSACTIONAL_KEY.into(), "true".into());
         }
         // Only set CDC_WAIT_FOR_STREAMING_START_TIMEOUT if not already specified by user.
```

#### Recent Merged Pull Requests:
- **PR #28225** (2026-12-02): fix(cdc): accept `transactional` as a user option (#28223) (@risingwave-ci)
- **PR #28223** (2026-12-02): fix(cdc): accept `transactional` as a user option (@anlowee)
- **PR #28205** (2026-12-01): fix(dev-tools): make cargo dylint and cargo hakari work again (@silver-ymz)
- **PR #28204** (2026-12-01): chore: bump main branch version to 3.3.0-alpha (@risingwave-ci)
- **PR #28199** (2026-12-01): chore(deps): update jiff from 0.2.35 to 0.2.46 (@dependabot[bot])
- **PR #28189** (closed): chore(deps): Bump zstd from 0.13.3 to 0.14.4 (@dependabot[bot])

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

## X. source): stop reporting successful NATS JetStream acks as failures

**RULE**:
When implementing operations in `e2e_test/source_inline/nats/operation.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `55d9ead3`: source): stop reporting successful NATS JetStream acks as failures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `e2e_test/source_inline/nats/operation.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
import re
import urllib.request
COMPUTE_METRICS_URL = os.environ.get("RW_COMPUTE_METRICS_URL", "http://127.0.0.1:1222/metrics")

METRIC_LINE = re.compile(r'^(\w+)\{(.*)\}\s+(\S+)$')
METRIC_LABEL = re.compile(r'(\w+)="((?:[^"\\]|\\.)*)"')


def read_ack_metrics(metrics: str, source_name: str):
    """Return the NATS JetStream ack success count and failure counts by error type of one source."""
    success = 0.0
    failures = {}
    for line in metrics.splitlines():
        match = METRIC_LINE.match(line)
        if not match:
            continue
        name, labels, value = match.groups()
        labels = dict(METRIC_LABEL.findall(labels))
        if labels.get("source_name") != source_name or labels.get("connector_type") != "nats_jetstream":
            continue
        if name == "source_connector_ack_success_count":
            success += float(value)
        elif name == "source_connector_ack_failure_count":
            error_type = labels.get("error_type")
            failures[error_type] = failures.get(error_type, 0.0) + float(value)
    return success, failures


def validate_ack_metrics(source_name: str, timeout_secs: int = 60):
    """Check that acks of a source are repo
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        print("Supported commands: create_stream, produce_stream, produce_stream_with_headers, validate_state, ensure_all_ack")
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `55d9ead3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
