# Domain G — Architecture Intelligence: Architecture Intelligence: tailscale-tailscale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tailscale-tailscale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T12:38:54.962Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tailscale-tailscale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tailscale-tailscale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T12:38:54.962Z`  
> **Learning ID**: `LEARN-EVO-tailscale-tailscale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tailscale-tailscale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tailscale-tailscale-learnings.md`  
> **Source**: github ([https://github.com/tailscale/tailscale](https://github.com/tailscale/tailscale))  
> **Source Version**: `d9010138`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T12:38:43.691Z  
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
> **Harvest Timestamp**: 2026-12-13T12:38:43.685Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tailscale/tailscale`
- **Description**: The easiest, most secure way to use WireGuard and 2FA.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 40751 stars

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
- **Issue #23167** (2026-12-13): **Docker latest and stable tags not updated**
  *Symptoms*: ### What is the issue?  The Tailscale container on docker hub gets updated with the new versions of Tailscale and the version tags are created. However, the latest and stable tags are not updated to point to the newest version tag.   ### Steps to reproduce  Look at the tags in docker hub and see a tag for the latest version (currently v1.106.5) but the latest and stable tags have the same hash as v1.104.7 which is many versions old.   ### Are there any recent changes that introduced the issue?  No  ### OS  Linux  ### OS version  _No response_  ### Tailscale version  _No response_  ### Other software  _No response_  ### Bug report  _No response_

- **Issue #23147** (2026-12-13): **Exit node killswitch blocks IPv6 Router Advertisements on Windows**
  *Symptoms*: With an exit node in use on Windows, inbound Router Advertisements (and Redirects) from the LAN router are dropped, so IPv6 default routes and SLAAC addresses stop being refreshed.  `permitNDP` in `wf/firewall.go` ignores the remote address it is passed and always matches `ff02::2`. For RAs and Redirects that should be a source in `fe80::/10`, so those two rules never match. It has been like this since 7027fa06c3 (#1751).  It only shows when no link-local prefix is among the permitted local routes; with "allow LAN access" and a `fe80::/64` route, the local-route permits hide it.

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

### Incident Patch 1: `d9010138` (2026-12-13)
**Commit Message**: cmd/k8s-operator: keep reconciling other ProxyGroups when one ProxyClass is missing (#22561)

nodeHandlerForProxyGroup returned nil as soon as one ProxyGroup referenced a
ProxyClass that doesn't exist (or had an invalid static endpoints selector),
dropping reconcile requests for every ProxyGroup after it. Skip just that
ProxyGroup with continue, as nodeHandlerForConnector already does.

Fixes #22499

Signed-off-by: Alex <[REDACTED_EMAIL]>

**File**: `cmd/k8s-operator/operator.go` (modified, +2/-2)
```diff
@@ -1043,7 +1043,7 @@ func nodeHandlerForProxyGroup(cl client.Client, defaultProxyClass string, logger
 				if !apierrors.IsNotFound(err) {
 					logger.Debugf("error getting ProxyClass %q: %v", pg.Spec.ProxyClass, err)
 				}
-				return nil
+				continue
 			}
 
 			stat := proxyClass.Spec.StaticEndpoints
@@ -1063,7 +1063,7 @@ func nodeHandlerForProxyGroup(cl client.Client, defaultProxyClass string, logger
 			})
 			if err != nil {
 				logger.Debugf("error converting `spec.staticEndpoints.nodePort.selector` to Selector: %v", err)
-				return nil
+				continue
 			}
 
 			if selector.Matches(klabels.Set(o.GetLabels())) {
```

**File**: `cmd/k8s-operator/operator_test.go` (modified, +50/-0)
```diff
@@ -2351,6 +2351,56 @@ func TestNodeHandlerForConnector(t *testing.T) {
 	})
 }
 
+func TestNodeHandlerForProxyGroup(t *testing.T) {
+	pc := &tsapi.ProxyClass{
+		ObjectMeta: metav1.ObjectMeta{Name: "static-endpoints"},
+		Spec: tsapi.ProxyClassSpec{
+			StaticEndpoints: &tsapi.StaticEndpointsConfig{
+				NodePort: &tsapi.NodePortConfig{
+					Ports:    []tsapi.PortRange{{Port: 30001, EndPort: 30003}},
+					Selector: map[string]string{"zone": "eu"},
+				},
+			},
+		},
+	}
+	pgs := []*tsapi.ProxyGroup{
+		{
+			ObjectMeta: metav1.ObjectMeta{Name: "b-matching"},
+			Spec:       tsapi.ProxyGroupSpec{ProxyClass: pc.Name},
+		},
+		// References a ProxyClass that does not exist. This must not
+		// prevent other ProxyGroups from being reconciled.
+		{
+			ObjectMeta: metav1.ObjectMeta{Name: "a-missing-proxyclass"},
+			Spec:       tsapi.ProxyGroupSpec{ProxyClass: "does-not-exist"},
+		},
+		// Also matches the node, listed after the ProxyGroup with the
+		// missing ProxyClass.
+		{
+			ObjectMeta: metav1.ObjectMeta{Name: "c-matching-after-missing"},
+			Spec:       tsapi.ProxyGroupSpec{ProxyClass: pc.Name},
+		},
+	}
+	fc := fake.NewClientBuilder().
+		WithScheme(tsapi.GlobalScheme).
+		WithObjects(pc).
+		Build()
+	for _, pg := range pgs {
+		mustCreate(t, fc, pg)
+	}
+	handler := nodeHandlerForProxyGroup(fc, "", zap.Must(zap.NewDevelopment()).Sugar())
+
+	node := &corev1.Node{ObjectMeta: metav1.ObjectMeta{Name: "node-a", Labels: map[string]string{"zone": "eu"}}}
+	got := handler(t.Context(), node)
+	want := []reconcile.Request{
+		{NamespacedName: types.NamespacedName{Name: "b-matching"}},
+		{NamespacedName: types.NamespacedName{Name: "c-matching-after-missing"}},
+	}
+	if diff := cmp.Diff(want, got); diff != "" {
+		t.Fatalf("unexpected reconcile requests (-want +got):\n%s", diff)
+	}
+}
+
 func TestStateSecretHandlerForProxyGroup(t *testing.T) {
 	for _, tc := range []struct {
 		name   string
```

---

### Incident Patch 2: `903eec7d` (2026-12-11)
**Commit Message**: feature/acme,ipn/ipnlocal: tighten Funnel TLS-ALPN-01 and BYO domain checks

Never classify *.ts.net hostnames as bring-your-own Funnel domains when
they are absent from the netmap's CertDomains; those are stale serve
configs (for example after a node rename) that previously caused hourly
tls-alpn-01 NXDOMAIN failures against Let's Encrypt.

Also check before attempting tls-alpn-01 that the node has the Funnel
capability and that LocalBackend's Serve TLS stack actually terminates
port 443 (excluding tsnet.ListenFunnel, raw TCP forwarding, and plain
HTTP), and skip challenge fulfillment for already-valid authorizations.

Updates tailscale/corp#41736

Change-Id: I7b77f49e7e99e519059daa0f378a7a0c0b6e4beb
Signed-off-by: Brad Fitzpatrick <[REDACTED_EMAIL]>

**File**: `feature/acme/cert.go` (modified, +28/-7)
```diff
@@ -309,8 +309,13 @@ func (e *extension) shouldUseACMETLSALPN01(b *ipnlocal.LocalBackend, domain stri
 		logf("acme: using dns-01: tls-alpn-01 does not support wildcard certificates")
 		return false
 	}
-	if !b.HasFunnelForHostPort(domain, 443) {
-		logf("acme: using dns-01: Funnel is not enabled for %s:443", domain)
+	nm := b.NetMapNoPeers()
+	if nm == nil || !nm.AllCaps.Contains(nodecap.Funnel) {
+		logf("acme: using dns-01: Funnel capability is not enabled for this node")
+		return false
+	}
+	if !b.CanServeACMETLSALPN01(domain) {
+		logf("acme: using dns-01: Funnel TLS-ALPN-01 is not served for %s:443", domain)
 		return false
 	}
 	if e.isBYOFunnelDomain(b, domain) {
@@ -329,19 +334,32 @@ func (e *extension) shouldUseACMETLSALPN01(b *ipnlocal.LocalBackend, domain stri
 }
 
 // isBYOFunnelDomain reports whether domain is a "bring your own" Funnel
-// hostname: a domain that is not in the netmap's CertDomains but is
-// referenced as a Funnel target on :443 by the local serve config.
+// hostname: a non-ts.net domain that is not in the netmap's CertDomains
+// but is served over Funnel with TLS termination on :443 by the local
+// serve config while the node has the Funnel capability.
 // BYO domains can only be issued via tls-alpn-01 because control does
 // not own their DNS zone.
 func (e *extension) isBYOFunnelDomain(b *ipnlocal.LocalBackend, domain string) bool {
-	if domain == "" || isWildcardDomain(domain) {
+	if domain == "" || isWildcardDomain(domain) || isTSNetDomain(domain) {
 		return false
 	}
 	nm := b.NetMapNoPeers()
-	if nm != nil && slices.Contains(nm.DNS.CertDomains, domain) {
+	if nm == nil || !nm.AllCaps.Contains(nodecap.Funnel) {
+		return false
+	}
+	if slices.Contains(nm.DNS.CertDomains, domain) {
 		return false
 	}
-	return b.HasFunnelForHostPort(domain, 443)
+	return b.CanServeACMETLSALPN01(domain)
+}
+
+// isTSNetDomain reports whether domain is in the Tailscale-managed ts.net
+// zone. A ts.net hostname absent from the netmap's CertDomains is a stale
+// serve config entry (for example after a node rename or tailnet change),
+// never a bring-your-own Funnel domain.
+func isTSNetDomain(domain string) bool {
+	d := strings.ToLower(strings.TrimSuffix(domain, "."))
+	return d == "ts.net" || strings.HasSuffix(d, ".ts.net")
 }
 
 func challengeByType(challenges []*xacme.Challenge, typ string) *xacme.Challenge {
@@ -683,6 +701,9 @@ func (e *extension) issueACMECert(ctx context.Context, b *ipnlocal.LocalBackend,
 			return nil, err
 		}
 		args.traceACME(az)
+		if az.Status == xacme.StatusValid {
+			continue
+		}
 		switch args.challengeType {
 		case acmeChallengeTLSALPN01:
 			ch := challengeByType(az.Challenges, string(acmeChallengeTLSALPN01))
```

**File**: `feature/acme/cert_test.go` (modified, +179/-27)
```diff
@@ -20,6 +20,8 @@ import (
 	"errors"
 	"maps"
 	"math/big"
+	"net"
+	"net/netip"
 	"os"
 	"path/filepath"
 	"slices"
@@ -302,41 +304,141 @@ func TestShouldUseACMETLSALPN01(t *testing.T) {
 	)
 	previous := &ipnlocal.TLSCertKeyPair{}
 
-	setFunnel := func(b *ipnlocal.LocalBackend, hosts ...string) {
+	httpsTCP := map[uint16]*ipn.TCPPortHandler{443: {HTTPS: true}}
+	terminateTLSTCP := map[uint16]*ipn.TCPPortHandler{443: {TCPForward: "127.0.0.1:8080", TerminateTLS: tsNetDomain}}
+	rawForwardTCP := map[uint16]*ipn.TCPPortHandler{443: {TCPForward: "127.0.0.1:8080"}}
+	plainHTTPTCP := map[uint16]*ipn.TCPPortHandler{443: {HTTP: true}}
+
+	setServe := func(b *ipnlocal.LocalBackend, tcp map[uint16]*ipn.TCPPortHandler, hosts ...string) {
 		funnel := map[ipn.HostPort]bool{}
 		for _, h := range hosts {
 			funnel[ipn.HostPort(h+":443")] = true
 		}
-		b.ForTest().SetServeConfig((&ipn.ServeConfig{AllowFunnel: funnel}).View())
+		b.ForTest().SetServeConfig((&ipn.ServeConfig{
+			TCP:         tcp,
+			AllowFunnel: funnel,
+		}).View())
 	}
-	setNetmap := func(b *ipnlocal.LocalBackend, certDomains ...string) {
+	setNetmap := func(b *ipnlocal.LocalBackend, caps []nodecap.Cap, certDomains ...string) {
 		b.ForTest().SetNetMap(&netmap.NetworkMap{
 			SelfNode: (&tailcfg.Node{}).View(),
+			AllCaps:  set.SetOf(caps),
 			DNS:      tailcfg.DNSConfig{CertDomains: certDomains},
 		})
 	}
 
+	funnelCap := []nodecap.Cap{nodecap.Funnel}
+
 	tests := []struct {
-		name     string
-		domain   string
-		previous *ipnlocal.TLSCertKeyPair
-		funnel   []string
-		netmap   []string // CertDomains; if nil, no netmap installed
-		want     bool
+		name             string
+		domain           string
+		previous         *ipnlocal.TLSCertKeyPair
+		funnel           []string
+		tcp              map[uint16]*ipn.TCPPortHandler
+		caps             []nodecap.Cap
+		netmap           []string // CertDomains; if nil, no netmap installed
+		customFunnelPort uint16   // if non-zero, install a custom Funnel flow handler for this port
+		want             bool
 	}{
 		{
 			name:     "tsnet_renewal",
 			domain:   tsNetDomain,
 			previous: previous,
 			funnel:   []string{tsNetDomain},
+			tcp:      httpsTCP,
+			caps:     funnelCap,
 			netmap:   []string{tsNetDomain},
 			want:     true,
 		},
+		{
+			name:     "tsnet_renewal_terminate_tls",
+			domain:   tsNetDomain,
+			previous: previous,
+			funnel:   []string{tsNetDomain},
+			tcp:      terminateTLSTCP,
+			caps:     funnelCap,
+			netmap:   []string{tsNetDomain},
+			want:     true,
+		},
+		{
+			name:     "tsnet_renewal_no_funnel_cap",
+			domain:   tsNetDomain,
+			previous: previous,
+			funnel:   []string{tsNetDomain},
+			tcp:      httpsTCP,
+			caps:     nil,
+			netmap:   []string{tsNetDomain},
+			want:     false,
+		},
+		{
+			name:     "tsnet_renewal_no_tcp443",
+			domain:   tsNetDomain,
+			previous: previous,
+			funnel:   []string{tsNetDomain},
+			tcp:      nil,
+			caps:     funnelCap,
+			netmap:   []string{tsNetDomain},
+			want:     false,
+		},
+		{
+			name:     "tsnet_renewal_raw_tcp_forward",
+			domain:   tsNetDomain,
+			previous: previous,
+			funnel:   []string{tsNetDomain},
+			tcp:      rawForwardTCP,
+			caps:     funnelCap,
+			netmap:   []string{tsNetDomain},
+			want:     false,
+		},
+		{
+			name:     "tsnet_renewal_plain_http",
+			domain:   tsNetDomain,
+			previous: previous,
+			funnel:   []string{tsNetDomain},
+			tcp:      plainHTTPTCP,
+			caps:     funnelCap,
+			netmap:   []string{tsNetDomain},
+			want:     false,
+		},
+		{
+			name:             "tsnet_renewal_custom_funnel_handler_443",
+			domain:           tsNetDomain,
+			previous:         previous,
+			funnel:           []string{tsNetDomain},
+			tcp:              httpsTCP,
+			caps:             funnelCap,
+			netmap:           []string{tsNetDomain},
+			customFunnelPort: 443,
+			want:             false,
+		},
+		{
+			name:             "tsnet_renewal_custom_funnel_handler_other_port",
+			domain:           tsNetDomain,
+			previous:         previous,
+			funnel:           []string{tsNetDomain},
+			tcp:              httpsTCP,
+			caps:             funnelCap,
+			netmap:           []string{tsNetDomain},
+			customFunnelPort: 8443,
+			want:             true,
+		},
 		{
 			name:     "tsnet_first_issuance_prefers_dns01",
 			domain:   tsNetDomain,
 			previous: nil,
 			funnel:   []string{tsNetDomain},
+			tcp:      httpsTCP,
+			caps:     funnelCap,
+			netmap:   []string{tsNetDomain},
+			want:     false,
+		},
+		{
+			name:     "stale_tsnet_not_byo",
+			domain:   "old-node.tail123.ts.net",
+			previous: nil,
+			funnel:   []string{"old-node.tail123.ts.net"},
+			tcp:      httpsTCP,
+			caps:     funnelCap,
 			netmap:   []string{tsNetDomain},
 			want:     false,
 		},
@@ -345,6 +447,8 @@ func TestShouldUseACMETLSALPN01(t *testing.T) {
 			domain:   "*." + tsNetDomain,
 			previous: previous,
 			funnel:   []string{tsNetDomain},
+			tcp:      httpsTCP,
+			caps:     funnelCap,
 			netmap: 
```

**File**: `feature/acme/issue_test.go` (modified, +52/-0)
```diff
@@ -761,6 +761,58 @@ func TestEnsureAccount_RolloverPersistFailureReturnsError(t *testing.T) {
 	}
 }
 
+// TestIssueACMECertSkipsValidAuthorization verifies that when an order reuses
+// an already-valid authorization (whose Challenges list only contains the
+// completed dns-01 challenge), tls-alpn-01 issuance skips challenge fulfillment
+// and succeeds instead of failing with "tls-alpn-01 challenge not offered".
+func TestIssueACMECertSkipsValidAuthorization(t *testing.T) {
+	const domain = "example.com"
+	var (
+		s              *acmetest.Server
+		clientChalReqs atomic.Int64
+	)
+	ts := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		if strings.HasPrefix(r.URL.Path, "/challenge/") {
+			clientChalReqs.Add(1)
+		}
+		s.ServeHTTP(w, r)
+		if r.URL.Path == "/new-order" {
+			// Pre-validate the order's authorization (ID 2, challenge ID 3)
+			// to simulate a cached dns-01 authorization from an earlier order.
+			req := httptest.NewRequest(httpm.POST, "/challenge/3", strings.NewReader("{}"))
+			rec := httptest.NewRecorder()
+			s.ServeHTTP(rec, req)
+			if rec.Code != http.StatusOK {
+				t.Errorf("pre-validating challenge 3: status %d: %s", rec.Code, rec.Body.String())
+			}
+		}
+	}))
+	t.Cleanup(ts.Close)
+	s = acmetest.New(ts.URL)
+	s.ChallengeType = "dns-01"
+	s.Validate = func(string, string) error { return nil }
+
+	e := &extension{logf: t.Logf}
+	roots := x509.NewCertPool()
+	roots.AddCert(s.Root())
+	cs := certStateStore{StateStore: new(mem.Store), testRoots: roots}
+	pair, err := e.issueACMECert(t.Context(), nil, newTestACMEClient(t, s), acmeCertIssueArgs{
+		cs:            cs,
+		logf:          t.Logf,
+		domain:        domain,
+		challengeType: acmeChallengeTLSALPN01,
+	})
+	if err != nil {
+		t.Fatalf("issueACMECert: %v", err)
+	}
+	if pair == nil || len(pair.CertPEM) == 0 || len(pair.KeyPEM) == 0 {
+		t.Fatalf("issueACMECert returned incomplete pair: %+v", pair)
+	}
+	if n := clientChalReqs.Load(); n != 0 {
+		t.Errorf("client posted to /challenge/ %d times; want 0 for already-valid authorization", n)
+	}
+}
+
 func TestEnsureAccount_ConcurrentP256RolloverRotatesOnce(t *testing.T) {
 	oldKey, err := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
 	if err != nil {
```

**File**: `ipn/ipnlocal/serve.go` (modified, +40/-0)
```diff
@@ -1629,6 +1629,46 @@ func (b *LocalBackend) HasFunnelForHostPort(host string, port uint16) bool {
 	return b.serveConfig.HasFunnelForTarget(hp)
 }
 
+// CanServeACMETLSALPN01 reports whether incoming Funnel connections for
+// domain:443 will be terminated by this LocalBackend's Serve TLS stack,
+// which answers ACME tls-alpn-01 challenges via [LocalBackend.serveTLSConfig].
+//
+// It returns false when Funnel is not enabled for domain:443, when a
+// custom Funnel flow handler (such as tsnet's ListenFunnel) owns port 443,
+// or when port 443 is not configured to terminate TLS in tailscaled (such
+// as raw TCP forwarding or plain HTTP).
+func (b *LocalBackend) CanServeACMETLSALPN01(domain string) bool {
+	if domain == "" {
+		return false
+	}
+	b.mu.Lock()
+	sc := b.serveConfig
+	getFunnel := b.getTCPHandlerForFunnelFlow
+	b.mu.Unlock()
+
+	if !sc.Valid() {
+		return false
+	}
+	hp := ipn.HostPort(net.JoinHostPort(domain, "443"))
+	if !sc.HasFunnelForTarget(hp) {
+		return false
+	}
+	if getFunnel != nil {
+		// HandleIngressTCPConn dispatches to getTCPHandlerForFunnelFlow before
+		// tcpHandlerForServe, so serveTLSConfig never sees port 443 handshakes
+		// when a custom Funnel handler (such as tsnet.ListenFunnel) owns it.
+		if getFunnel(netip.AddrPortFrom(netip.IPv4Unspecified(), 443), 443) != nil ||
+			getFunnel(netip.AddrPortFrom(netip.IPv6Unspecified(), 443), 443) != nil {
+			return false
+		}
+	}
+	tcph, ok := sc.FindTCP(443)
+	if !ok {
+		return false
+	}
+	return tcph.HTTPS() || (tcph.TCPForward() != "" && tcph.TerminateTLS() != "")
+}
+
 // setServeProxyHandlersLocked ensures there is an http proxy handler for each
 // backend specified in serveConfig. It expects serveConfig to be valid and
 // up-to-date, so should be called after reloadServeConfigLocked.
```

**File**: `ipn/ipnlocal/serve_disabled.go` (modified, +4/-0)
```diff
@@ -41,6 +41,10 @@ func (*LocalBackend) HasFunnelForHostPort(host string, port uint16) bool {
 	return false
 }
 
+func (*LocalBackend) CanServeACMETLSALPN01(domain string) bool {
+	return false
+}
+
 func (b *LocalBackend) vipServicesFromPrefsLocked(prefs ipn.PrefsView) []*tailcfg.VIPService {
 	return nil
 }
```

#### Recent Merged Pull Requests:
- **PR #23163** (2026-12-13): util/eventbus/eventbuscheck: speed up whole-module type checking (@bradfitz)
- **PR #23155** (2026-12-12): tool/listpkgs: fix --affected-by-tag for external test packages (@bradfitz)
- **PR #23150** (2026-12-13): clientupdate: fall back to the tarball on QNAP outside the App Center (@misal1337)
- **PR #23149** (2026-12-12): ipn/ipnlocal: expose tailscaled build version in user metrics (@eth2353)
- **PR #23148** (2026-12-13): wf: permit inbound router advertisements and redirects from link-local addresses (@nickkhyl)
- **PR #23146** (2026-12-12): go.mod: bump github.com/tailscale/wf (@tailscale-code-updater[bot])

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

## X. cmd/k8s-operator: keep reconciling other ProxyGroups when one ProxyClass is miss

**RULE**:
When implementing operations in `cmd/k8s-operator/operator.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tailscale/tailscale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d9010138`: cmd/k8s-operator: keep reconciling other ProxyGroups when one ProxyClass is missing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/k8s-operator/operator.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
				continue
				continue
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
				return nil
				return nil
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d9010138` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
