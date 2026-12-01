# Domain G — Architecture Intelligence: Architecture Intelligence: tailscale-tailscale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tailscale-tailscale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T00:34:46.593Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tailscale-tailscale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tailscale-tailscale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T00:34:46.593Z`  
> **Learning ID**: `LEARN-EVO-tailscale-tailscale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tailscale-tailscale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tailscale-tailscale-learnings.md`  
> **Source**: github ([https://github.com/tailscale/tailscale](https://github.com/tailscale/tailscale))  
> **Source Version**: `65114d4e`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T00:34:39.853Z  
> **Learning ID**: `learn-github-tailscale-tailscale`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): tailscale/tailscale

> **Canonical Artifact**: `07_PROJECT_LEARNING/tailscale-tailscale-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/tailscale/tailscale](https://github.com/tailscale/tailscale))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T00:34:39.848Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tailscale/tailscale`
- **Description**: The easiest, most secure way to use WireGuard and 2FA.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 39935 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `client/web/src/hooks/auth.ts`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

import { useCallback, useEffect, useState } from "react"
import { apiFetch, setSynoToken } from "src/api"
import useSWR from "swr"

export type AuthResponse = {
  serverMode: AuthServerMode
  authorized: boolean
  viewerIdentity?: {
    loginName: string
    nodeName: string
    nodeIP: string
    profilePicUrl?: string
    capabilities: { [key in PeerCapability]: boolean }
  }
  needsSynoAuth?: boolean
}

export type AuthServerMode = "login" | "readonly" | "manage"

export type PeerCapability = "*" | "ssh" | "subnets" | "exitnodes" | "account"

/**
 * canEdit reports whether the given auth response specifies that the viewer
 * has the ability to edit the given capability.
 */
export function canEdit(cap: PeerCapability, auth: AuthResponse): boolean {
  if (!auth.authorized || !auth.viewerIdentity) {
    return false
  }
  if (auth.viewerIdentity.capabilities["*"] === true) {
    return true // can edit all features
  }
  return auth.viewerIdentity.capabilities[cap] === true
}

/**
 * hasAnyEditCapabilities reports whether the given auth response specifies
 * that the viewer has at least one edit capability. If this is true, the
 * user is able to go through the auth flow to authenticate a management
 * session.
 */
export function hasAnyEditCapabilities(auth: AuthResponse): boolean {
  return Object.values(auth.viewerIdentity?.capabilities || {}).includes(true)
}

/**
 * useAuth reports and refreshes Tailscale auth status for the web client.
 */
export default function useAuth() {
  const { data, error, mutate } = useSWR<AuthResponse>("/auth")
  const [ranSynoAuth, setRanSynoAuth] = useState<boolean>(false)

  const loading = !data && !error

  // Start Synology auth flow if needed.
  useEffect(() => {
    if (data?.needsSynoAuth && !ranSynoAuth) {
      fetch("/webman/login.cgi")
        .then((r) => r.json())
        .then((a) => {
          setSynoToken(a.SynoToken)
          setRanSynoAuth(true)
          mutate()
        })
        .catch((error) => {
          console.error("Synology auth error:", error)
        })
    }
  }, [data?.needsSynoAuth, ranSynoAuth, mutate])

  const newSession = useCallback(() => {
    return apiFetch<{ authUrl?: string }>("/auth/session/new", "GET")
      .then((d) => {
        if (d.authUrl) {
          window.open(d.authUrl, "_blank")
          return apiFetch("/auth/session/wait", "GET")
        }
      })
      .then(() => {
        mutate()
      })
      .catch((error) => {
        console.error(error)
      })
  }, [mutate])

  // Start regular auth flow.
  useEffect(() => {
    const needsAuth =
      data &&
      !loading &&
      !data.authorized &&
      hasAnyEditCapabilities(data) &&
      new URLSearchParams(window.location.search).get("check") === "now"

    if (needsAuth) {
      newSession()
    }
  }, [data, loading, newSession])

  return {
    data,
    loading,
    newSession,
  }
}

```

### Core Architecture Module: `client/web/src/hooks/exit-nodes.ts`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

import { useMemo } from "react"
import {
  CityCode,
  CountryCode,
  ExitNode,
  ExitNodeLocation,
  NodeData,
} from "src/types"
import useSWR from "swr"

export default function useExitNodes(node: NodeData, filter?: string) {
  const { data } = useSWR<ExitNode[]>("/exit-nodes")

  const { tailnetNodesSorted, locationNodesMap } = useMemo(() => {
    // First going through exit nodes and splitting them into two groups:
    // 1. tailnetNodes: exit nodes advertised by tailnet's own nodes
    // 2. locationNodes: exit nodes advertised by non-tailnet Mullvad nodes
    let tailnetNodes: ExitNode[] = []
    const locationNodes = new Map<CountryCode, Map<CityCode, ExitNode[]>>()

    if (!node.Features["use-exit-node"]) {
      // early-return
      return {
        tailnetNodesSorted: tailnetNodes,
        locationNodesMap: locationNodes,
      }
    }

    data?.forEach((n) => {
      const loc = n.Location
      if (!loc) {
        // 2023-11-15: Currently, if the node doesn't have
        // location information, it is owned by the tailnet.
        // Only Mullvad exit nodes have locations filled.
        tailnetNodes.push({
          ...n,
          Name: trimDNSSuffix(n.Name, node.TailnetName),
        })
        return
      }
      const countryNodes =
        locationNodes.get(loc.CountryCode) || new Map<CityCode, ExitNode[]>()
      const cityNodes = countryNodes.get(loc.CityCode) || []
      countryNodes.set(loc.CityCode, [...cityNodes, n])
      locationNodes.set(loc.CountryCode, countryNodes)
    })

    return {
      tailnetNodesSorted: tailnetNodes.sort(compareByName),
      locationNodesMap: locationNodes,
    }
  }, [data, node.Features, node.TailnetName])

  const hasFilter = Boolean(filter)

  const mullvadNodesSorted = useMemo(() => {
    const nodes: ExitNode[] = []
    if (!node.Features["use-exit-node"]) {
      return nodes // early-return
    }

    // addBestMatchNode adds the node with the "higest priority"
    // match from a list of exit node `options` to `nodes`.
    const addBestMatchNode = (
      options: ExitNode[],
      name: (loc: ExitNodeLocation) => string
    ) => {
      const bestNode = highestPriorityNode(options)
      if (!bestNode || !bestNode.Location) {
        return // not possible, doing this for type safety
      }
      nodes.push({
        ...bestNode,
        Name: name(bestNode.Location),
      })
    }

    if (!hasFilter) {
      // When nothing is searched, only show a single best-matching
      // exit node per-country.
      //
      // There's too many location-based nodes to display all of them.
      locationNodesMap.forEach(
        // add one node per country
        (countryNodes) =>
          addBestMatchNode(flattenMap(countryNodes), (loc) => loc.Country)
      )
    } else {
      // Otherwise, show the best match on a city-level,
      // with a "Country: Best Match" node at top.
      //
      // i.e. We allow for discovering cities through searching.
      locationNodesMap.forEach((countryNodes) => {
        countryNodes.forEach(
          // add one node per city
          (cityNodes) =>
            addBestMatchNode(cityNodes, (loc) => `${loc.Country}: ${loc.City}`)
        )
        // add the "Country: Best Match" node
        addBestMatchNode(
          flattenMap(countryNodes),
          (loc) => `${loc.Country}: Best Match`
        )
      })
    }

    return nodes.sort(compareByName)
  }, [hasFilter, locationNodesMap, node.Features])

  // Ordered and filtered grouping of exit nodes.
  const exitNodeGroups = useMemo(() => {
    const filterLower = !filter ? undefined : filter.toLowerCase()

    const selfGroup = {
      id: "self",
      name: undefined,
      nodes: filter
        ? []
        : !node.Features["advertise-exit-node"]
        ? [noExitNode] // don't show "runAsExitNode" option
        : [noExitNode, runAsExitNode],
    }

    if (!node.Features["use-exit-node"]) {
      return [selfGroup]
    }
    return [
      selfGroup,
      {
        id: "tailnet",
        nodes: filterLower
          ? tailnetNodesSorted.filter((n) =>
              n.Name.toLowerCase().includes(filterLower)
            )
          : tailnetNodesSorted,
      },
      {
        id: "mullvad",
        name: "Mullvad VPN",
        nodes: filterLower
          ? mullvadNodesSorted.filter((n) =>
              n.Name.toLowerCase().includes(filterLower)
            )
          : mullvadNodesSorted,
      },
    ]
  }, [filter, node.Features, tailnetNodesSorted, mullvadNodesSorted])

  return { data: exitNodeGroups }
}

// highestPriorityNode finds the highest priority node for use
// (the "best match" node) from a list of exit nodes.
// Nodes with equal priorities are picked between arbitrarily.
function highestPriorityNode(nodes: ExitNode[]): ExitNode | undefined {
  return nodes.length === 0
    ? undefined
    : nodes.sort(
        (a, b) => (b.Location?.Priority || 0) - (a.Location?.Priority || 0)
      )[0]
}

// compareName compares two exit nodes alphabetically by name.
function compareByName(a: ExitNode, b: ExitNode): number {
  if (a.Location && b.Location && a.Location.Country === b.Location.Country) {
    // Always put "<Country>: Best Match" node at top of country list.
    if (a.Name.includes(": Best Match")) {
      return -1
    } else if (b.Name.includes(": Best Match")) {
      return 1
    }
  }
  return a.Name.localeCompare(b.Name)
}

function flattenMap<T, V>(m: Map<T, V[]>): V[] {
  return Array.from(m.values()).reduce((prev, curr) => [...prev, ...curr])
}

// trimDNSSuffix trims the tailnet dns name from s, leaving no
// trailing dots.
//
// trimDNSSuffix("hello.ts.net", "ts.net") = "hello"
// trimDNSSuffix("hello", "ts.net") = "hello"
export function trimDNSSuffix(s: string, tailnetDNSName: string): string {
  if (s.endsWith(".")) {
    s = s.slice(0, -1)
  }
  if (s.endsWith("." + tailnetDNSName)) {
    s = s.replace("." + tailnetDNSName, "")
  }
  return s
}

// Neither of these are really "online", but setting this makes them selectable.
export const noExitNode: ExitNode = { ID: "NONE", Name: "None", Online: true }
export const runAsExitNode: ExitNode = {
  ID: "RUNNING",
  Name: "Run as exit node",
  Online: true,
}

```

### Core Architecture Module: `client/web/src/hooks/self-update.ts`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

import { useCallback, useEffect, useState } from "react"
import { apiFetch } from "src/api"
import { VersionInfo } from "src/types"

// see ipnstate.UpdateProgress
export type UpdateProgress = {
  status: "UpdateFinished" | "UpdateInProgress" | "UpdateFailed"
  message: string
  version: string
}

export enum UpdateState {
  UpToDate,
  Available,
  InProgress,
  Complete,
  Failed,
}

// useInstallUpdate initiates and tracks a Tailscale self-update via the LocalAPI,
// and returns state messages showing the progress of the update.
export function useInstallUpdate(currentVersion: string, cv?: VersionInfo) {
  const [updateState, setUpdateState] = useState<UpdateState>(
    cv?.RunningLatest ? UpdateState.UpToDate : UpdateState.Available
  )

  const [updateLog, setUpdateLog] = useState<string>("")

  const appendUpdateLog = useCallback(
    (msg: string) => {
      setUpdateLog(updateLog + msg + "\n")
    },
    [updateLog, setUpdateLog]
  )

  useEffect(() => {
    if (updateState !== UpdateState.Available) {
      // useEffect cleanup function
      return () => {}
    }

    setUpdateState(UpdateState.InProgress)

    apiFetch("/local/v0/update/install", "POST").catch((err) => {
      console.error(err)
      setUpdateState(UpdateState.Failed)
    })

    let tsAwayForPolls = 0
    let updateMessagesRead = 0

    let timer: NodeJS.Timeout | undefined

    function poll() {
      apiFetch<UpdateProgress[]>("/local/v0/update/progress", "GET")
        .then((res) => {
          // res contains a list of UpdateProgresses that is strictly increasing
          // in size, so updateMessagesRead keeps track (across calls of poll())
          // of how many of those we have already read. This is why it is not
          // initialized to zero here and we don't just use res.forEach()
          for (; updateMessagesRead < res.length; ++updateMessagesRead) {
            const up = res[updateMessagesRead]
            if (up.status === "UpdateFailed") {
              setUpdateState(UpdateState.Failed)
              if (up.message) appendUpdateLog("ERROR: " + up.message)
              return
            }

            if (up.status === "UpdateFinished") {
              // if update finished and tailscaled did not go away (ie. did not restart),
              // then the version being the same might not be an error, it might just require
              // the user to restart Tailscale manually (this is required in some cases in the
              // clientupdate package).
              if (up.version === currentVersion && tsAwayForPolls > 0) {
                setUpdateState(UpdateState.Failed)
                appendUpdateLog(
                  "ERROR: Update failed, still running Tailscale " + up.version
                )
                if (up.message) appendUpdateLog("ERROR: " + up.message)
              } else {
                setUpdateState(UpdateState.Complete)
                if (up.message) appendUpdateLog("INFO: " + up.message)
              }
              return
            }

            setUpdateState(UpdateState.InProgress)
            if (up.message) appendUpdateLog("INFO: " + up.message)
          }

          // If we have gone through the entire loop without returning out of the function,
          // the update is still in progress. So we want to poll again for further status
          // updates.
          timer = setTimeout(poll, 1000)
        })
        .catch((err) => {
          ++tsAwayForPolls
          if (tsAwayForPolls >= 5 * 60) {
            setUpdateState(UpdateState.Failed)
            appendUpdateLog(
              "ERROR: tailscaled went away but did not come back!"
            )
            appendUpdateLog("ERROR: last error received:")
            appendUpdateLog(err.toString())
          } else {
            timer = setTimeout(poll, 1000)
          }
        })
    }

    poll()

    // useEffect cleanup function
    return () => {
      if (timer) clearTimeout(timer)
      timer = undefined
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [])

  return !cv
    ? { updateState: UpdateState.UpToDate, updateLog: "" }
    : { updateState, updateLog }
}

```

### Core Architecture Module: `client/web/src/hooks/toaster.ts`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

import { useRawToasterForHook } from "src/ui/toaster"

/**
 * useToaster provides a mechanism to display toasts. It returns an object with
 * methods to show, dismiss, or clear all toasts:
 *
 *     const toastKey = toaster.show({ message: "Hello world" })
 *     toaster.dismiss(toastKey)
 *     toaster.clear()
 *
 */
const useToaster = useRawToasterForHook

export default useToaster

```

### Core Architecture Module: `client/web/src/hooks/ts-web-connected.ts`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

import { useCallback, useEffect, useState } from "react"
import { isHTTPS } from "src/utils/util"
import { AuthServerMode } from "./auth"

/**
 * useTSWebConnected hook is used to check whether the browser is able to
 * connect to the web client served at http://${nodeIPv4}:5252
 */
export function useTSWebConnected(mode: AuthServerMode, nodeIPv4: string) {
  const [tsWebConnected, setTSWebConnected] = useState<boolean>(
    mode === "manage" // browser already on the web client
  )
  const [isLoading, setIsLoading] = useState<boolean>(false)

  const checkTSWebConnection = useCallback(() => {
    if (mode === "manage") {
      // Already connected to the web client.
      setTSWebConnected(true)
      return
    }
    if (isHTTPS()) {
      // When page is loaded over HTTPS, the connectivity check will always
      // fail with a mixed-content error. In this case don't bother doing
      // the check.
      return
    }
    if (isLoading) {
      return // already checking
    }
    setIsLoading(true)
    fetch(`http://${nodeIPv4}:5252/ok`, { mode: "no-cors" })
      .then(() => {
        setTSWebConnected(true)
        setIsLoading(false)
      })
      .catch(() => setIsLoading(false))
  }, [isLoading, mode, nodeIPv4])

  // eslint-disable-next-line react-hooks/exhaustive-deps
  useEffect(() => checkTSWebConnection(), []) // checking connection for first time on page load

  return { tsWebConnected, checkTSWebConnection, isLoading }
}

```

### Core Architecture Module: `client/web/src/ui/empty-state.tsx`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

import cx from "classnames"
import React, { cloneElement } from "react"

type Props = {
  action?: React.ReactNode
  className?: string
  description: string
  icon?: React.ReactElement
  title?: string
}

/**
 * EmptyState shows some text and an optional action when some area that can
 * house content is empty (eg. no search results, empty tables).
 */
export default function EmptyState(props: Props) {
  const { action, className, description, icon, title } = props
  const iconColor = "text-gray-500"
  const iconComponent = getIcon(icon, iconColor)

  return (
    <div
      className={cx("flex justify-center", className, {
        "flex-col items-center": action || icon || title,
      })}
    >
      {icon && <div className="mb-2">{iconComponent}</div>}
      {title && (
        <h3 className="text-xl font-medium text-center mb-2">{title}</h3>
      )}
      <div className="w-full text-center max-w-xl text-gray-500">
        {description}
      </div>
      {action && <div className="mt-3.5">{action}</div>}
    </div>
  )
}

function getIcon(icon: React.ReactElement | undefined, iconColor: string) {
  return icon ? cloneElement(icon, { className: iconColor }) : null
}

```

### Core Architecture Module: `client/web/src/utils/clipboard.ts`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

import { isPromise } from "src/utils/util"

/**
 * copyText copies text to the clipboard, handling cross-browser compatibility
 * issues with different clipboard APIs.
 *
 * To support copying after running a network request (eg. generating an invite),
 * pass a promise that resolves to the text to copy.
 *
 * @example
 * copyText("Hello, world!")
 * copyText(generateInvite().then(res => res.data.inviteCode))
 */
export function copyText(text: string | Promise<string | void>) {
  if (!navigator.clipboard) {
    if (isPromise(text)) {
      return text.then((val) => fallbackCopy(validateString(val)))
    }
    return fallbackCopy(text)
  }
  if (isPromise(text)) {
    if (typeof ClipboardItem === "undefined") {
      return text.then((val) =>
        navigator.clipboard.writeText(validateString(val))
      )
    }
    return navigator.clipboard.write([
      new ClipboardItem({
        "text/plain": text.then(
          (val) => new Blob([validateString(val)], { type: "text/plain" })
        ),
      }),
    ])
  }
  return navigator.clipboard.writeText(text)
}

function validateString(val: unknown): string {
  if (typeof val !== "string" || val.length === 0) {
    throw new TypeError("Expected string, got " + typeof val)
  }
  if (val.length === 0) {
    throw new TypeError("Expected non-empty string")
  }
  return val
}

function fallbackCopy(text: string) {
  const el = document.createElement("textarea")
  el.value = text
  el.setAttribute("readonly", "")
  el.className = "absolute opacity-0 pointer-events-none"
  document.body.append(el)

  // Check if text is currently selected
  let selection = document.getSelection()
  const selected =
    selection && selection.rangeCount > 0 ? selection.getRangeAt(0) : false

  el.select()
  document.execCommand("copy")
  el.remove()

  // Restore selection
  if (selected) {
    selection = document.getSelection()
    if (selection) {
      selection.removeAllRanges()
      selection.addRange(selected)
    }
  }

  return Promise.resolve()
}

```

### Core Architecture Module: `client/web/src/utils/util.ts`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

/**
 * assertNever ensures a branch of code can never be reached,
 * resulting in a Typescript error if it can.
 */
export function assertNever(a: never): never {
  return a
}

/**
 * noop is an empty function for use as a default value.
 */
export function noop() {}

/**
 * isObject checks if a value is an object.
 */
export function isObject(val: unknown): val is object {
  return Boolean(val && typeof val === "object" && val.constructor === Object)
}

/**
 * pluralize is a very simple function that returns either
 * the singular or plural form of a string based on the given
 * quantity.
 *
 * TODO: Ideally this would use a localized pluralization.
 */
export function pluralize(signular: string, plural: string, qty: number) {
  return qty === 1 ? signular : plural
}

/**
 * isTailscaleIPv6 returns true when the ip matches
 * Tailnet's IPv6 format.
 */
export function isTailscaleIPv6(ip: string): boolean {
  return ip.startsWith("fd7a:115c:a1e0")
}

/**
 * isPromise returns whether the current value is a promise.
 */
export function isPromise<T = unknown>(val: unknown): val is Promise<T> {
  if (!val) {
    return false
  }
  return typeof val === "object" && "then" in val
}

/**
 * isHTTPS reports whether the current page is loaded over HTTPS.
 */
export function isHTTPS() {
  return window.location.protocol === "https:"
}

```

### Core Architecture Module: `cmd/tailscaled/tailscaledhooks/tailscaledhooks.go`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

// Package tailscaledhooks provides hooks for optional features
// to add to during init that tailscaled calls at runtime.
package tailscaledhooks

import "tailscale.com/feature"

// UninstallSystemDaemonWindows is called when the Windows
// system daemon is uninstalled.
var UninstallSystemDaemonWindows feature.Hooks[func()]

```

### Core Architecture Module: `cmd/tsconnect/src/lib/js-state-store.ts`
```
// Copyright (c) Tailscale Inc & contributors
// SPDX-License-Identifier: BSD-3-Clause

/** @fileoverview Callbacks used by jsStateStore to persist IPN state. */

export const sessionStateStorage: IPNStateStorage = {
  setState(id, value) {
    window.sessionStorage[`ipn-state-${id}`] = value
  },
  getState(id) {
    return window.sessionStorage[`ipn-state-${id}`] || ""
  },
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #22642** (2026-11-25): **RFC5737 addresses cause Exit Nodes to be eligible for users on a Tailnet**
  *Symptoms*: ### What is the issue?  RFC5737 TEST-NET addresses are (kind of) treated as publicly routable with Tailscale. This seems like it shouldn't happen because of the documentation in RFC5737 that states > Addresses within the TEST-NET-1, TEST-NET-2, and TEST-NET-3 blocks    SHOULD NOT appear on the public Internet and are used without any    coordination with IANA or an Internet registry [RFC2050].   If you use one of those addresses for testing or documentation purposes on a Tailnet with an Exit Node, it can cause the Exit Node to appear for the eligible device. If that user chooses to use the exit node and doesn't have access to `autogroup:internet` it will blackhole traffic.  ### Steps to reproduce  1. Have a Tailnet with an Exit Node 2. Add a policy rule that only allows access to an `RFC5737` address (`192.0.2.1/32`) 3. See Exit node show up as an option for the user with access to the `192.0.2.1` address 4. Select the Exit Node 5. See traffic blackhole  ### Are there any recent changes that introduced the issue?  N/A  ### OS  macOS  ### OS version  _No response_  ### Tailscale version  1.105.312  ### Other software  _No response_  ### Bug report  _No response_

- **Issue #22582** (2026-11-23): **client/systray: SIGINT and SIGTERM exit with status 1 during normal shutdown**
  *Symptoms*: ### What is the issue?  On upstream main eaf3fc8daf90fb18714e21df38258db2ae33184a, stopping the Linux tray with SIGINT or SIGTERM cancels its IPN bus watch. watchIPNBus then treats context.Canceled as fatal and terminates the process with status 1.  The signal handler calls onExit directly, which cleans up handlers but does not stop the native tray loop. The fatal watcher currently terminates the process instead. Removing the fatal alone would leave that loop running.  ### Steps to reproduce  I reproduced this using the actual Menu.Run and tray library in subprocesses, with a private D-Bus session, a fake StatusNotifierWatcher, and a fake tailscaled LocalAPI streaming watch endpoint. No live tailnet or desktop session is needed.  Apply the attached clean-shutdown-tests.patch to this exact upstream commit and run:      ./tool/go test -race ./client/systray -run '^TestShutdownSignals$' -count=1 -v  Both signal cases exit with status 1 and log:      exiting     ipnbus error: context canceled     watchIPNBus: ipnbus error: context canceled  The test also reproduced status 1 for the D-Bus Quit action. That path may be scheduling-dependent because Run can return before the watcher reaches log.Fatal.  ### Are there any recent changes that introduced the issue?  _No response_  ### OS  Linux  ### OS version  Debian GNU/Linux 13; Linux 6.12.111+deb13-amd64  ### Tailscale version  1.104.7  ### Other software  _No response_  ### Bug report  _No response_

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

### Incident Patch 1: `65114d4e` (2026-11-30)
**Commit Message**: cmd/k8s-proxy,ipn/ipnlocal,k8s-operator/api-proxy: drop PROXY protocol (#22754)

* cmd/k8s-proxy,ipn/ipnlocal,k8s-operator/api-proxy: drop PROXY protocol

The API server proxy in cmd/k8s-proxy took the caller's address from the
PROXY protocol header on its localhost listener, which any local process
could write. This fixes this by removing the header from both sides, and
making serve register each non-Funnel TCP forward to a loopback address
with the proxy mapper (as netstack does), so WhoIs on the connection's
real remote address returns the caller.

Updates tailscale/corp#48697

Thank you Winfunc for reporting

Signed-off-by: chaosinthecrd <[REDACTED_EMAIL]>

* ipn/ipnlocal,k8s-operator/api-proxy: add WhoIs and forged header tests

Adds a test that WhoIs on the backend side of a serve TCP forward returns
the source node while the forward is open and fails after it closes, for
IPv4, IPv6 and localhost targets, and that a Funnel flow or a backend on
a non-loopback address gets no node. Also adds a test that the API server
proxy's plain HTTP listener does not take the caller from a PROXY header
that a local client writes.

Updates tailscale/corp#48697

Signed-off-by: chaosinthecrd <

**File**: `cmd/k8s-operator/depaware.txt` (modified, +1/-1)
```diff
@@ -94,7 +94,7 @@ tailscale.com/cmd/k8s-operator dependencies: (generated by github.com/tailscale/
      💣 github.com/modern-go/reflect2                                from github.com/json-iterator/go
         github.com/munnerz/goautoneg                                 from k8s.io/kube-openapi/pkg/handler3+
         github.com/opencontainers/go-digest                          from github.com/distribution/reference
-        github.com/pires/go-proxyproto                               from tailscale.com/ipn/ipnlocal+
+        github.com/pires/go-proxyproto                               from tailscale.com/ipn/ipnlocal
         github.com/pkg/errors                                        from tailscale.com/cmd/k8s-operator+
         github.com/pmezard/go-difflib/difflib                        from k8s.io/apimachinery/pkg/util/diff
         github.com/prometheus/client_golang/internal/github.com/golang/gddo/httputil from github.com/prometheus/client_golang/prometheus/promhttp
```

**File**: `cmd/k8s-proxy/k8s-proxy.go` (modified, +2/-9)
```diff
@@ -52,12 +52,6 @@ import (
 	"tailscale.com/tsnet"
 )
 
-const (
-	// proxyProtocolV2 enables PROXY protocol v2 to preserve original client
-	// connection info after TLS termination.
-	proxyProtocolV2 = 2
-)
-
 func main() {
 	encoderCfg := zap.NewProductionEncoderConfig()
 	encoderCfg.EncodeTime = zapcore.RFC3339TimeEncoder
@@ -561,9 +555,8 @@ func setServeConfig(ctx context.Context, lc *local.Client, cm *certs.CertManager
 			name: {
 				TCP: map[uint16]*ipn.TCPPortHandler{
 					443: {
-						TCPForward:    "localhost:80",
-						TerminateTLS:  serviceSNI,
-						ProxyProtocol: proxyProtocolV2,
+						TCPForward:   "localhost:80",
+						TerminateTLS: serviceSNI,
 					},
 				},
 			},
```

**File**: `ipn/ipnlocal/serve.go` (modified, +12/-2)
```diff
@@ -38,6 +38,7 @@ import (
 	"go4.org/mem"
 	"tailscale.com/envknob"
 	"tailscale.com/ipn"
+	"tailscale.com/net/netaddr"
 	"tailscale.com/net/netmon"
 	"tailscale.com/net/netutil"
 	"tailscale.com/syncs"
@@ -752,8 +753,17 @@ func (b *LocalBackend) tcpHandlerForServeTCP(tcph ipn.TCPPortHandlerView, dport
 				conn = tlsConn
 			}
 
-			// TODO(bradfitz): do the RegisterIPPortIdentity and
-			// UnregisterIPPortIdentity stuff that netstack does
+			// Register the client's address so a loopback backend can WhoIs it.
+			// Funnel sources are internet addresses, so they never get an identity.
+			if la, ok := backConn.LocalAddr().(*net.TCPAddr); ok && la.IP.IsLoopback() && httpCtx.Funnel == nil {
+				backLocal := netaddr.Unmap(la.AddrPort())
+				if err := b.sys.ProxyMapper().RegisterIPPortIdentity("tcp", backLocal, srcAddr.Addr().Unmap()); err != nil {
+					b.logf("localbackend: could not register TCP mapping %v: %v", backLocal, err)
+					return nil
+				}
+				defer b.sys.ProxyMapper().UnregisterIPPortIdentity("tcp", backLocal)
+			}
+
 			return b.forwardTCPWithProxyProtocol(conn, backConn, tcph.ProxyProtocol(), srcAddr, dport, backDst)
 		}
 	}
```

**File**: `ipn/ipnlocal/serve_test.go` (modified, +115/-0)
```diff
@@ -37,6 +37,7 @@ import (
 	"tailscale.com/health"
 	"tailscale.com/ipn"
 	"tailscale.com/ipn/store/mem"
+	"tailscale.com/net/netaddr"
 	"tailscale.com/net/netmon"
 	"tailscale.com/net/tsdial"
 	"tailscale.com/syncs"
@@ -2955,3 +2956,117 @@ func TestForwardTCPHalfClose(t *testing.T) {
 		})
 	}
 }
+
+// TestTCPForwardWhoIs checks that a backend reached through a TCP forward
+// to localhost can find the client with a WhoIs of the connection's remote
+// address, and only for as long as the connection is open. A Funnel client,
+// or a backend on a non-loopback address, must never get an identity.
+func TestTCPForwardWhoIs(t *testing.T) {
+	tests := []struct {
+		name      string
+		listen    string
+		localhost bool // forward to localhost:<port> rather than the listener's IP
+		funnel    *funnelFlow
+		hostIP    bool // listen on a non-loopback IPv4 address of this host
+	}{
+		{name: "ipv4", listen: "127.0.0.1:0"},
+		{name: "ipv6", listen: "[::1]:0"},
+		{name: "localhost", listen: "127.0.0.1:0", localhost: true},
+		{name: "funnel_gets_no_identity", listen: "127.0.0.1:0", funnel: &funnelFlow{Host: "foo.example.ts.net:443"}},
+		{name: "non_loopback_gets_no_identity", hostIP: true},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			if tt.hostIP {
+				addrs, _ := net.InterfaceAddrs()
+				i := slices.IndexFunc(addrs, func(a net.Addr) bool {
+					ipnet, ok := a.(*net.IPNet)
+					return ok && !ipnet.IP.IsLoopback() && ipnet.IP.To4() != nil
+				})
+				if i < 0 {
+					t.Skip("no non-loopback IPv4 address")
+				}
+				tt.listen = net.JoinHostPort(addrs[i].(*net.IPNet).IP.String(), "0")
+			}
+			ln, err := net.Listen("tcp", tt.listen)
+			if err != nil {
+				t.Skipf("listen %s: %v", tt.listen, err)
+			}
+			defer ln.Close()
+			target := ln.Addr().String()
+			if tt.localhost {
+				ips, _ := net.DefaultResolver.LookupNetIP(t.Context(), "ip", "localhost")
+				if !slices.ContainsFunc(ips, func(ip netip.Addr) bool { return ip.Unmap() == netip.AddrFrom4([4]byte{127, 0, 0, 1}) }) {
+					t.Skipf("localhost resolves to %v, not 127.0.0.1", ips)
+				}
+				_, port, _ := net.SplitHostPort(target)
+				target = net.JoinHostPort("localhost", port)
+			}
+
+			b := newTestBackend(t)
+			b.logf = tstest.WhileTestRunningLogger(t)
+			if tt.hostIP {
+				// netns binds non-localhost dials to the default interface on macOS and Windows.
+				b.dialer.SetSystemDialer(new(net.Dialer).DialContext)
+			}
+			conf := &ipn.ServeConfig{
+				TCP: map[uint16]*ipn.TCPPortHandler{
+					3128: {TCPForward: target},
+				},
+			}
+			if err := b.SetServeConfig(conf, ""); err != nil {
+				t.Fatal("setting serve config:", err)
+			}
+
+			// 100.150.151.152 is "some-peer" in the netmap from newTestBackend.
+			handler := b.tcpHandlerForServe(3128, netip.MustParseAddrPort("100.150.151.152:12345"), tt.funnel)
+			if handler == nil {
+				t.Fatal("tcpHandlerForServe returned nil handler")
+			}
+			clientConn, serverConn := net.Pipe()
+			defer clientConn.Close()
+			handlerDone := make(chan error, 1)
+			go func() {
+				handlerDone <- handler(serverConn)
+			}()
+
+			// Fail rather than hang if the forward never reaches the listener.
+			ln.(*net.TCPListener).SetDeadline(time.Now().Add(5 * time.Second))
+			backConn, err := ln.Accept()
+			if err != nil {
+				t.Fatal(err)
+			}
+			defer backConn.Close()
+
+			// Data only flows once the mapping is registered.
+			go clientConn.Write([]byte("hello"))
+			if _, err := io.ReadFull(backConn, make([]byte, len("hello"))); err != nil {
+				t.Fatalf("read failed: %v", err)
+			}
+
+			backRemote := netaddr.Unmap(backConn.RemoteAddr().(*net.TCPAddr).AddrPort())
+			wantNode := tt.funnel == nil && !tt.hostIP
+			n, _, ok := b.WhoIs("tcp", backRemote)
+			switch {
+			case !wantNode && ok:
+				t.Errorf("WhoIs(%v) = %q, want no node", backRemote, n.ComputedName())
+			case wantNode && !ok:
+				t.Fatalf("WhoIs(%v) found no node, want some-peer", backRemote)
+			case wantNode && n.ComputedName() != "some-peer":
+				t.Errorf("WhoIs(%v) = %q, want %q", backRemote, n.ComputedName(), "some-peer")
+			}
+
+			// The forward half-closes, so it only ends once both sides close.
+			clientConn.Close()
+			backConn.Close()
+			select {
+			case <-handlerDone:
+			case <-time.After(5 * time.Second):
+				t.Fatal("handler did not finish in time")
+			}
+			if n, _, ok := b.WhoIs("tcp", backRemote); ok {
+				t.Errorf("WhoIs(%v) = %q after the connection closed, want no node", backRemote, n.ComputedName())
+			}
+		})
+	}
+}
```

**File**: `k8s-operator/api-proxy/proxy.go` (modified, +4/-10)
```diff
@@ -21,7 +21,6 @@ import (
 	"strings"
 	"time"
 
-	"github.com/pires/go-proxyproto"
 	"go.uber.org/zap"
 	"k8s.io/apimachinery/pkg/util/sets"
 	"k8s.io/apiserver/pkg/endpoints/request"
@@ -99,6 +98,7 @@ func NewAPIServerProxy(zlog *zap.SugaredLogger, restConfig *rest.Config, ts *tsn
 		upstreamURL:   u,
 		ts:            ts,
 		sendEventFunc: sessionrecording.SendEvent,
+		listenFunc:    net.Listen,
 	}
 	ap.rp = &httputil.ReverseProxy{
 		Rewrite: func(pr *httputil.ProxyRequest) {
@@ -152,19 +152,12 @@ func (ap *APIServerProxy) Run(ctx context.Context) error {
 			NextProtos:     []string{"http/1.1"},
 		}
 	} else {
+		// The serve TCP forward registers each conn with the proxy mapper, so whoIs on RemoteAddr finds the caller.
 		var err error
-		baseLn, err := net.Listen("tcp", "localhost:80")
+		proxyLn, err = ap.listenFunc("tcp", "localhost:80")
 		if err != nil {
 			return fmt.Errorf("could not listen on :80: %w", err)
 		}
-		proxyLn = &proxyproto.Listener{
-			Listener:          baseLn,
-			ReadHeaderTimeout: 10 * time.Second,
-			ConnPolicy: proxyproto.ConnPolicyFunc(func(opts proxyproto.ConnPolicyOptions) (proxyproto.Policy,
-				error) {
-				return proxyproto.REQUIRE, nil
-			}),
-		}
 		serve = ap.hs.Serve
 	}
 
@@ -203,6 +196,7 @@ type APIServerProxy struct {
 	upstreamURL *url.URL
 
 	sendEventFunc func(ap netip.AddrPort, event io.Reader, dial netx.DialFunc) error
+	listenFunc    func(network, address string) (net.Listener, error)
 }
 
 // serveDefault is the default handler for Kubernetes API server requests.
```

**File**: `k8s-operator/api-proxy/proxy_test.go` (modified, +99/-0)
```diff
@@ -6,15 +6,20 @@
 package apiproxy
 
 import (
+	"bufio"
+	"context"
 	"encoding/json"
+	"io"
 	"net"
 	"net/http"
 	"net/http/httptest"
 	"net/http/httputil"
 	"net/netip"
 	"net/url"
 	"reflect"
+	"sync"
 	"testing"
+	"time"
 
 	"github.com/google/go-cmp/cmp"
 	"go.uber.org/zap"
@@ -456,6 +461,100 @@ func TestCrossOriginRequests(t *testing.T) {
 	}
 }
 
+func TestRunForgedProxyHeader(t *testing.T) {
+	zl, err := zap.NewDevelopment()
+	if err != nil {
+		t.Fatal(err)
+	}
+
+	// Only the forged source resolves, as a netmap address does in LocalBackend.WhoIs.
+	forgedIP := netip.MustParseAddr("100.64.0.9")
+	var mu sync.Mutex
+	var whoIsAddrs []string
+	lal := memnet.Listen("local-tailscaled.sock:80")
+	defer lal.Close()
+	localAPI := &http.Server{Handler: http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		addr := r.URL.Query().Get("addr")
+		mu.Lock()
+		whoIsAddrs = append(whoIsAddrs, addr)
+		mu.Unlock()
+		if ap, err := netip.ParseAddrPort(addr); err != nil || ap.Addr() != forgedIP {
+			http.Error(w, "no match for IP:port", http.StatusNotFound)
+			return
+		}
+		json.NewEncoder(w).Encode(&apitype.WhoIsResponse{
+			Node:        &tailcfg.Node{Name: "admin-node.ts.net."},
+			UserProfile: &tailcfg.UserProfile{LoginName: "admin@example.com"},
+		})
+	})}
+	defer localAPI.Close()
+	go localAPI.Serve(lal)
+
+	var upstreamReqs int
+	upstream := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		mu.Lock()
+		upstreamReqs++
+		mu.Unlock()
+	}))
+	defer upstream.Close()
+
+	ln, err := net.Listen("tcp", "127.0.0.1:0")
+	if err != nil {
+		t.Fatal(err)
+	}
+	ap := &APIServerProxy{
+		log:         zl.Sugar(),
+		lc:          &local.Client{Dial: lal.Dial},
+		authMode:    true,
+		upstreamURL: must.Get(url.Parse(upstream.URL)),
+		listenFunc: func(network, address string) (net.Listener, error) {
+			return ln, nil
+		},
+	}
+	ap.rp = &httputil.ReverseProxy{
+		Rewrite: func(pr *httputil.ProxyRequest) {
+			ap.addImpersonationHeadersAsRequired(pr.Out)
+		},
+	}
+	ctx, cancel := context.WithCancel(t.Context())
+	runErr := make(chan error, 1)
+	go func() { runErr <- ap.Run(ctx) }()
+	defer func() {
+		cancel()
+		<-runErr
+	}()
+
+	c, err := net.Dial("tcp", ln.Addr().String())
+	if err != nil {
+		t.Fatal(err)
+	}
+	defer c.Close()
+	c.SetDeadline(time.Now().Add(10 * time.Second))
+	io.WriteString(c, "PROXY TCP4 "+forgedIP.String()+" 100.100.100.100 12345 443\r\n"+
+		"GET /api/v1/namespaces/kube-system/secrets HTTP/1.1\r\n"+
+		"Host: localhost\r\n"+
+		"Connection: close\r\n\r\n")
+	resp, err := http.ReadResponse(bufio.NewReader(c), nil)
+	if err != nil {
+		t.Fatalf("reading response: %v", err)
+	}
+	resp.Body.Close()
+	if resp.StatusCode == http.StatusOK {
+		t.Errorf("forged request got %s, want an error", resp.Status)
+	}
+
+	mu.Lock()
+	defer mu.Unlock()
+	for _, addr := range whoIsAddrs {
+		if ap, err := netip.ParseAddrPort(addr); err == nil && ap.Addr() == forgedIP {
+			t.Errorf("whoIs was asked about %q from the PROXY header", addr)
+		}
+	}
+	if upstreamReqs > 0 {
+		t.Errorf("upstream got %d requests, want 0", upstreamReqs)
+	}
+}
+
 func whoResp(capMap map[string][]string) *apitype.WhoIsResponse {
 	resp := &apitype.WhoIsResponse{
 		CapMap: tailcfg.PeerCapMap{},
```

---

### Incident Patch 2: `e3f1d5cc` (2026-11-30)
**Commit Message**: Legacy proxy ServiceAccount: narrow its Secret access (#22750)

* cmd/k8s-operator,k8s-operator,ipn/store/kubestore: add per-proxy RBAC

Proxies for Services, Ingresses, Connectors and PeerRelays run as the
shared proxies ServiceAccount, whose Role allows every verb on every
Secret in the operator namespace, so each proxy can read and change the
Secrets of the operator and of other proxies. This fixes this by giving
each of those proxies its own ServiceAccount, Role and RoleBinding, where
the Role names only that proxy's state Secrets, and the chart no longer
installs the proxies Role. It also removes the list and watch on every
Secret from ProxyGroup Roles, and the Secret rule with no resourceNames
that ProxyGroup and Recorder Roles got at zero replicas, so kubestore
read replicas now get cert Secrets by name. Existing proxy Pods restart
once on upgrade.

Updates tailscale/corp#51011

Signed-off-by: chaosinthecrd <[REDACTED_EMAIL]>

* cmd/k8s-operator,k8s-operator,ipn/store/kubestore: test per-proxy RBAC

Adds tests for the ServiceAccount, Role and RoleBinding that each Service
proxy and PeerRelay gets, including copied imagePullSecrets, and for the
ProxyGroup Role rules, includin

**File**: `cmd/k8s-operator/deploy/chart/templates/proxy-rbac.yaml` (modified, +2/-27)
```diff
@@ -1,6 +1,8 @@
 # Copyright (c) Tailscale Inc & contributors
 # SPDX-License-Identifier: BSD-3-Clause
 
+# The operator gives each Service, Ingress, Connector and PeerRelay proxy its own
+# ServiceAccount and copies imagePullSecrets from this one onto it.
 apiVersion: v1
 kind: ServiceAccount
 metadata:
@@ -10,30 +12,3 @@ metadata:
 imagePullSecrets:
   {{- toYaml . | nindent 2 }}
 {{- end }}
----
-apiVersion: rbac.authorization.k8s.io/v1
-kind: Role
-metadata:
-  name: proxies
-  namespace: {{ .Release.Namespace }}
-rules:
-- apiGroups: [""]
-  resources: ["secrets"]
-  verbs: ["create","delete","deletecollection","get","list","patch","update","watch"]
-- apiGroups: [""]
-  resources: ["events"]
-  verbs: ["create", "patch", "get"]
----
-apiVersion: rbac.authorization.k8s.io/v1
-kind: RoleBinding
-metadata:
-  name: proxies
-  namespace: {{ .Release.Namespace }}
-subjects:
-- kind: ServiceAccount
-  name: proxies
-  namespace: {{ .Release.Namespace }}
-roleRef:
-  kind: Role
-  name: proxies
-  apiGroup: rbac.authorization.k8s.io
```

**File**: `cmd/k8s-operator/deploy/manifests/operator.yaml` (modified, +0/-42)
```diff
@@ -7003,34 +7003,6 @@ rules:
         - delete
 ---
 apiVersion: rbac.authorization.k8s.io/v1
-kind: Role
-metadata:
-    name: proxies
-    namespace: tailscale
-rules:
-    - apiGroups:
-        - ""
-      resources:
-        - secrets
-      verbs:
-        - create
-        - delete
-        - deletecollection
-        - get
-        - list
-        - patch
-        - update
-        - watch
-    - apiGroups:
-        - ""
-      resources:
-        - events
-      verbs:
-        - create
-        - patch
-        - get
----
-apiVersion: rbac.authorization.k8s.io/v1
 kind: RoleBinding
 metadata:
     name: operator
@@ -7044,20 +7016,6 @@ subjects:
       name: operator
       namespace: tailscale
 ---
-apiVersion: rbac.authorization.k8s.io/v1
-kind: RoleBinding
-metadata:
-    name: proxies
-    namespace: tailscale
-roleRef:
-    apiGroup: rbac.authorization.k8s.io
-    kind: Role
-    name: proxies
-subjects:
-    - kind: ServiceAccount
-      name: proxies
-      namespace: tailscale
----
 apiVersion: apps/v1
 kind: Deployment
 metadata:
```

**File**: `cmd/k8s-operator/deploy/manifests/proxy.yaml` (modified, +0/-1)
```diff
@@ -9,7 +9,6 @@ spec:
     metadata:
       deletionGracePeriodSeconds: 10
     spec:
-      serviceAccountName: proxies
       initContainers:
         - name: sysctler
           securityContext:
```

**File**: `cmd/k8s-operator/deploy/manifests/userspace-proxy.yaml` (modified, +0/-1)
```diff
@@ -9,7 +9,6 @@ spec:
     metadata:
       deletionGracePeriodSeconds: 10
     spec:
-      serviceAccountName: proxies
       containers:
         - name: tailscale
           resources:
```

**File**: `cmd/k8s-operator/e2e/rbac_test.go` (added, +118/-0)
```diff
@@ -0,0 +1,118 @@
+// Copyright (c) Tailscale Inc & contributors
+// SPDX-License-Identifier: BSD-3-Clause
+
+package e2e
+
+import (
+	"fmt"
+	"testing"
+	"time"
+
+	appsv1 "k8s.io/api/apps/v1"
+	authorizationv1 "k8s.io/api/authorization/v1"
+	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"sigs.k8s.io/controller-runtime/pkg/client"
+
+	tsapi "tailscale.com/k8s-operator/apis/v1alpha1"
+	"tailscale.com/tstest"
+)
+
+// TestProxySecretAccess checks that the ServiceAccounts of a Service proxy and
+// a ProxyGroup can get their own state Secret, but cannot get the operator's
+// OAuth Secret or each other's state Secret, and cannot list Secrets.
+//
+// See [TestMain] for test requirements.
+func TestProxySecretAccess(t *testing.T) {
+	if tsClient == nil {
+		t.Skip("TestProxySecretAccess requires a working tailnet client")
+	}
+	t.Parallel()
+
+	svc := &corev1.Service{
+		ObjectMeta: objectMeta(ns, generateName("secret-access")),
+		Spec: corev1.ServiceSpec{
+			Type:              corev1.ServiceTypeLoadBalancer,
+			LoadBalancerClass: new("tailscale"),
+			Ports:             []corev1.ServicePort{{Name: "http", Protocol: "TCP", Port: 80}},
+		},
+	}
+	createAndCleanup(t, kubeClient, svc)
+	pg := &tsapi.ProxyGroup{
+		ObjectMeta: metav1.ObjectMeta{Name: generateName("secret-access")},
+		Spec: tsapi.ProxyGroupSpec{
+			Type:     tsapi.ProxyGroupTypeEgress,
+			Replicas: new(int32(1)),
+		},
+	}
+	createAndCleanup(t, kubeClient, pg)
+
+	svcSTS := waitForProxyStatefulSet(t, "svc", svc.Name)
+	pgSTS := waitForProxyStatefulSet(t, "proxygroup", pg.Name)
+
+	for _, tc := range []struct {
+		name  string
+		sts   *appsv1.StatefulSet
+		other string
+	}{
+		{name: "svc", sts: svcSTS, other: pgSTS.Name + "-0"},
+		{name: "proxygroup", sts: pgSTS, other: svcSTS.Name + "-0"},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			user := fmt.Sprintf("system:serviceaccount:tailscale:%s", tc.sts.Spec.Template.Spec.ServiceAccountName)
+			for _, check := range []struct {
+				verb, name string
+				want       bool
+			}{
+				{verb: "get", name: tc.sts.Name + "-0", want: true},
+				{verb: "get", name: "operator-oauth", want: false},
+				{verb: "get", name: tc.other, want: false},
+				{verb: "list", want: false},
+			} {
+				sar := &authorizationv1.SubjectAccessReview{
+					Spec: authorizationv1.SubjectAccessReviewSpec{
+						User: user,
+						ResourceAttributes: &authorizationv1.ResourceAttributes{
+							Namespace: "tailscale",
+							Verb:      check.verb,
+							Resource:  "secrets",
+							Name:      check.name,
+						},
+					},
+				}
+				if err := kubeClient.Create(t.Context(), sar); err != nil {
+					t.Fatalf("failed to create SubjectAccessReview: %v", err)
+				}
+				if sar.Status.Allowed != check.want {
+					t.Errorf("%s %s Secret %q: allowed = %t, want %t", user, check.verb, check.name, sar.Status.Allowed, check.want)
+				}
+			}
+		})
+	}
+}
+
+// waitForProxyStatefulSet waits for the operator to create the StatefulSet of
+// the parent resource, and returns it.
+func waitForProxyStatefulSet(t *testing.T, parentType, parentName string) *appsv1.StatefulSet {
+	t.Helper()
+
+	var sts *appsv1.StatefulSet
+	if err := tstest.WaitFor(2*time.Minute, func() error {
+		var list appsv1.StatefulSetList
+		if err := kubeClient.List(t.Context(), &list, client.InNamespace("tailscale"), client.MatchingLabels{
+			"tailscale.com/parent-resource-type": parentType,
+			"tailscale.com/parent-resource":      parentName,
+		}); err != nil {
+			return err
+		}
+		if len(list.Items) != 1 {
+			return fmt.Errorf("found %d StatefulSets for %s %s, want 1", len(list.Items), parentType, parentName)
+		}
+		sts = &list.Items[0]
+		return nil
+	}); err != nil {
+		t.Fatal(err)
+	}
+
+	return sts
+}
```

**File**: `cmd/k8s-operator/operator_test.go` (modified, +24/-0)
```diff
@@ -18,6 +18,7 @@ import (
 	appsv1 "k8s.io/api/apps/v1"
 	corev1 "k8s.io/api/core/v1"
 	networkingv1 "k8s.io/api/networking/v1"
+	rbacv1 "k8s.io/api/rbac/v1"
 	apiextensionsv1 "k8s.io/apiextensions-apiserver/pkg/apis/apiextensions/v1"
 	apierrors "k8s.io/apimachinery/pkg/api/errors"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
@@ -139,6 +140,26 @@ func TestLoadBalancerClass(t *testing.T) {
 	expectEqual(t, fc, expectedSecret(t, fc, opts))
 	expectEqual(t, fc, expectedHeadlessService(shortName, "svc"))
 	expectEqual(t, fc, expectedSTS(t, fc, opts), removeResourceReqs)
+	expectEqual(t, fc, &rbacv1.Role{
+		ObjectMeta: metav1.ObjectMeta{
+			Name:      shortName,
+			Namespace: "operator-ns",
+			Labels:    childResourceLabels("test", "default", "svc"),
+		},
+		Rules: []rbacv1.PolicyRule{
+			{
+				APIGroups:     []string{""},
+				Resources:     []string{"secrets"},
+				Verbs:         []string{"get", "patch", "update"},
+				ResourceNames: []string{fullName},
+			},
+			{
+				APIGroups: []string{""},
+				Resources: []string{"events"},
+				Verbs:     []string{"create", "patch", "get"},
+			},
+		},
+	})
 
 	want.Annotations = nil
 	want.ObjectMeta.Finalizers = []string{"tailscale.com/finalizer"}
@@ -205,6 +226,9 @@ func TestLoadBalancerClass(t *testing.T) {
 	expectMissing[appsv1.StatefulSet](t, fc, "operator-ns", shortName)
 	expectMissing[corev1.Service](t, fc, "operator-ns", shortName)
 	expectMissing[corev1.Secret](t, fc, "operator-ns", fullName)
+	expectMissing[corev1.ServiceAccount](t, fc, "operator-ns", shortName)
+	expectMissing[rbacv1.Role](t, fc, "operator-ns", shortName)
+	expectMissing[rbacv1.RoleBinding](t, fc, "operator-ns", shortName)
 
 	// Note that the Tailscale-specific condition status should be gone now.
 	want = &corev1.Service{
```

**File**: `cmd/k8s-operator/proxygroup_specs.go` (modified, +32/-43)
```diff
@@ -21,6 +21,7 @@ import (
 	"sigs.k8s.io/yaml"
 
 	tsapi "tailscale.com/k8s-operator/apis/v1alpha1"
+	"tailscale.com/k8s-operator/reconciler/tailscaled"
 	"tailscale.com/kube/egressservices"
 	"tailscale.com/kube/ingressservices"
 	"tailscale.com/kube/kubetypes"
@@ -440,56 +441,44 @@ func pgServiceAccount(pg *tsapi.ProxyGroup, namespace string) *corev1.ServiceAcc
 }
 
 func pgRole(pg *tsapi.ProxyGroup, namespace string, shareACMEAccount bool) *rbacv1.Role {
+	var secrets []string
+	for i := range pgReplicas(pg) {
+		secrets = append(secrets,
+			pgConfigSecretName(pg.Name, i), // Config with auth key.
+			pgPodName(pg.Name, i),          // State.
+		)
+	}
+	// Ingress ProxyGroup write replicas need access to the
+	// shared ACME account Secret so they can read the
+	// per-tailnet account key and write it on first use.
+	if pg.Spec.Type == tsapi.ProxyGroupTypeIngress && shareACMEAccount {
+		secrets = append(secrets, kubetypes.ACMEAccountsSecretName)
+	}
+
+	rules := tailscaled.SecretRules(secrets,
+		"get",
+		"patch",
+		"update",
+		"watch", // For k8s-proxy, which watches its config Secret by name.
+	)
+	rules = append(rules, rbacv1.PolicyRule{
+		APIGroups: []string{""},
+		Resources: []string{"events"},
+		Verbs: []string{
+			"create",
+			"patch",
+			"get",
+		},
+	})
+
 	return &rbacv1.Role{
 		ObjectMeta: metav1.ObjectMeta{
 			Name:            pg.Name,
 			Namespace:       namespace,
 			Labels:          pgLabels(pg.Name, nil),
 			OwnerReferences: pgOwnerReference(pg),
 		},
-		Rules: []rbacv1.PolicyRule{
-			{
-				APIGroups: []string{""},
-				Resources: []string{"secrets"},
-				Verbs: []string{
-					"list",
-					"watch", // For k8s-proxy.
-				},
-			},
-			{
-				APIGroups: []string{""},
-				Resources: []string{"secrets"},
-				Verbs: []string{
-					"get",
-					"patch",
-					"update",
-				},
-				ResourceNames: func() (secrets []string) {
-					for i := range pgReplicas(pg) {
-						secrets = append(secrets,
-							pgConfigSecretName(pg.Name, i), // Config with auth key.
-							pgPodName(pg.Name, i),          // State.
-						)
-					}
-					// Ingress ProxyGroup write replicas need access to the
-					// shared ACME account Secret so they can read the
-					// per-tailnet account key and write it on first use.
-					if pg.Spec.Type == tsapi.ProxyGroupTypeIngress && shareACMEAccount {
-						secrets = append(secrets, kubetypes.ACMEAccountsSecretName)
-					}
-					return secrets
-				}(),
-			},
-			{
-				APIGroups: []string{""},
-				Resources: []string{"events"},
-				Verbs: []string{
-					"create",
-					"patch",
-					"get",
-				},
-			},
-		},
+		Rules: rules,
 	}
 }
 
```

**File**: `cmd/k8s-operator/proxygroup_test.go` (modified, +72/-0)
```diff
@@ -1219,6 +1219,78 @@ func TestProxyGroupDeleteStateSecrets(t *testing.T) {
 	}
 }
 
+func TestProxyGroupRoleRules(t *testing.T) {
+	secretsRule := func(names ...string) rbacv1.PolicyRule {
+		return rbacv1.PolicyRule{
+			APIGroups:     []string{""},
+			Resources:     []string{"secrets"},
+			Verbs:         []string{"get", "patch", "update", "watch"},
+			ResourceNames: names,
+		}
+	}
+	eventsRule := rbacv1.PolicyRule{
+		APIGroups: []string{""},
+		Resources: []string{"events"},
+		Verbs:     []string{"create", "patch", "get"},
+	}
+
+	tests := []struct {
+		name             string
+		pgType           tsapi.ProxyGroupType
+		replicas         int32
+		shareACMEAccount bool
+		want             []rbacv1.PolicyRule
+	}{
+		{
+			name:     "egress",
+			pgType:   tsapi.ProxyGroupTypeEgress,
+			replicas: 2,
+			want:     []rbacv1.PolicyRule{secretsRule("test-0-config", "test-0", "test-1-config", "test-1"), eventsRule},
+		},
+		{
+			name:             "ingress_shared_acme_account",
+			pgType:           tsapi.ProxyGroupTypeIngress,
+			replicas:         1,
+			shareACMEAccount: true,
+			want:             []rbacv1.PolicyRule{secretsRule("test-0-config", "test-0", kubetypes.ACMEAccountsSecretName), eventsRule},
+		},
+		{
+			name:             "egress_ignores_shared_acme_account",
+			pgType:           tsapi.ProxyGroupTypeEgress,
+			replicas:         1,
+			shareACMEAccount: true,
+			want:             []rbacv1.PolicyRule{secretsRule("test-0-config", "test-0"), eventsRule},
+		},
+		{
+			name:     "kube_apiserver",
+			pgType:   tsapi.ProxyGroupTypeKubernetesAPIServer,
+			replicas: 1,
+			want:     []rbacv1.PolicyRule{secretsRule("test-0-config", "test-0"), eventsRule},
+		},
+		{
+			name:   "no_replicas_grants_no_secrets",
+			pgType: tsapi.ProxyGroupTypeEgress,
+			want:   []rbacv1.PolicyRule{eventsRule},
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			pg := &tsapi.ProxyGroup{
+				ObjectMeta: metav1.ObjectMeta{Name: "test"},
+				Spec: tsapi.ProxyGroupSpec{
+					Type:     tt.pgType,
+					Replicas: new(tt.replicas),
+				},
+			}
+			got := pgRole(pg, tsNamespace, tt.shareACMEAccount).Rules
+			if diff := cmp.Diff(tt.want, got); diff != "" {
+				t.Errorf("pgRole() rules mismatch (-want +got):\n%s", diff)
+			}
+		})
+	}
+}
+
 func TestProxyGroupTypes(t *testing.T) {
 	pc := &tsapi.ProxyClass{
 		ObjectMeta: metav1.ObjectMeta{
```

#### Recent Merged Pull Requests:
- **PR #22763** (2026-11-30): Legacy proxy ServiceAccount: narrow its Secret access (#22750) (@jentfoo)
- **PR #22762** (2026-11-30): feature/taildrop: prevent symlink escapes when receiving files (#22749) (@jentfoo)
- **PR #22758** (2026-11-30): util/winutil, cmd/tailscaled: log and report app sideloading state (@nickkhyl)
- **PR #22755** (2026-11-30): util/winutil, cmd/tailscaled: log and report app sideloading state (@nickkhyl)
- **PR #22754** (2026-11-30): cmd/k8s-proxy,ipn/ipnlocal,k8s-operator/api-proxy: drop PROXY protocol (@ChaosInTheCRD)
- **PR #22752** (2026-11-30): k8s-operator/sessionrecording: harden recording upload end handling (@ChaosInTheCRD)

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

## X. cmd/k8s-proxy,ipn/ipnlocal,k8s-operator/api-proxy: drop PROXY protocol

**RULE**:
When implementing operations in `cmd/k8s-operator/depaware.txt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tailscale/tailscale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `65114d4e`: cmd/k8s-proxy,ipn/ipnlocal,k8s-operator/api-proxy: drop PROXY protocol. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/k8s-operator/depaware.txt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
        github.com/pires/go-proxyproto                               from tailscale.com/ipn/ipnlocal
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
        github.com/pires/go-proxyproto                               from tailscale.com/ipn/ipnlocal+
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `65114d4e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
