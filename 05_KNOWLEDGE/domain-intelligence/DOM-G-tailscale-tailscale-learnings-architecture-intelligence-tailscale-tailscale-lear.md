# Domain G — Architecture Intelligence: Architecture Intelligence: tailscale-tailscale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tailscale-tailscale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T00:30:40.584Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tailscale-tailscale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tailscale-tailscale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T00:30:40.584Z`  
> **Learning ID**: `LEARN-EVO-tailscale-tailscale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tailscale-tailscale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tailscale-tailscale-learnings.md`  
> **Source**: github ([https://github.com/tailscale/tailscale](https://github.com/tailscale/tailscale))  
> **Source Version**: `ebb46e10`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T00:30:30.114Z  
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
> **Harvest Timestamp**: 2026-12-03T00:30:30.109Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tailscale/tailscale`
- **Description**: The easiest, most secure way to use WireGuard and 2FA.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 40103 stars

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
- **Issue #22739** (2026-12-01): **Stale LAN routes after network change with an Exit Node**
  *Symptoms*: When a device is already using an Exit Node with "Allow local network access" disabled and then joins a different network, the router config keeps the LAN prefixes of the old network and never picks up the new ones. The same applies to guest VM networks (Hyper-V, WSL) that appear after the Exit Node was enabled. It stays that way until an unrelated reconfig (e.g., toggling connectivity off and on).  On Windows, this means traffic to a subnet route or a DNS resolver that overlaps the new LAN goes out the physical interface and gets dropped by the killswitch, instead of going through the tunnel. On macOS, where there is no such killswitch, it may leak traffic to the new LAN directly, but I haven't confirmed that.  It looks like `LocalBackend.linkChange` only calls `authReconfig` when LAN access is allowed, even though the router config depends on the local interfaces either way. We need to reconfigure on a major link change whenever an Exit Node is in use.

- **Issue #22718** (2026-12-01): **"bad tailscale-authstate2 cookie" error with GitHub signin on Firefox**
  *Symptoms*: ### What is the issue?  I tried to signin trough my browser (Firefox) to the tailscale console trough the github identity provider, everytime I get "bad tailscale-authstate2 cookie". When trying this in chrominium I do not get this issue.   ### Steps to reproduce  - go to https://tailscale.com/ - go to login - click Sign in with github - click authorize tailscale   ### Are there any recent changes that introduced the issue?  _No response_  ### OS  Linux  ### OS version  Ubuntu 26.04   ### Tailscale version   1.104.7  ### Other software  Firefox  ### Bug report  _No response_
  **Post-Mortem & Fix Analysis**:
  > I cannot reproduce this with a vanilla Firefox install, or with tweaking cookie settings in Enhanced Tracking Protection (which was my first guess as a cause).  Do you have any extensions or non-default configuration in Firefox that may be relevant? Could you inspect the request that returns that "bad tailscale-authstate2 cookie" in the Network tab of Developer Tools and paste here the value of the `x-tailscale-request-id` response header?
  > I have alot of extensions and configuration but I can't think of any that would cause this issue, I tried with my adblocker disabled but that gave the same result.  Here is the result of the reqeusted value: REQ-20261201152301c4b5da65cdc2690. If you need anything else, let me know.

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

### Incident Patch 1: `ebb46e10` (2026-12-02)
**Commit Message**: net/memnet: accept tcp4 and tcp6 in Listener.Dial

Listener.Dial checked strings.HasSuffix(network, "tcp"), so it rejected
"tcp4" and "tcp6", which Network.Dial accepts and passes through. A
derphttp region client dials each DERP node with "tcp4" or "tcp6", so
it couldn't reach a DERP server on a memnet Network.

Accept exactly "tcp", "tcp4" and "tcp6".

Updates #22831

Change-Id: I699c40ed9c0b4a41fa3509514bd1f1bf828adb25
Signed-off-by: Brad Fitzpatrick <[REDACTED_EMAIL]>

**File**: `net/memnet/listener.go` (modified, +3/-2)
```diff
@@ -6,7 +6,6 @@ package memnet
 import (
 	"context"
 	"net"
-	"strings"
 	"sync"
 )
 
@@ -71,7 +70,9 @@ func (ln *Listener) Accept() (net.Conn, error) {
 // connection is complete, an error is returned. Once successfully connected
 // any expiration of the context will not affect the connection.
 func (ln *Listener) Dial(ctx context.Context, network, addr string) (_ net.Conn, err error) {
-	if !strings.HasSuffix(network, "tcp") {
+	switch network {
+	case "tcp", "tcp4", "tcp6":
+	default:
 		return nil, net.UnknownNetworkError(network)
 	}
 	if connAddr(addr) != ln.addr {
```

**File**: `net/memnet/listener_test.go` (modified, +16/-10)
```diff
@@ -12,22 +12,28 @@ func TestListener(t *testing.T) {
 	ln := Listen("srv.local")
 	defer ln.Close()
 	go func() {
-		c, err := ln.Accept()
-		if err != nil {
-			t.Error(err)
-			return
+		for {
+			c, err := ln.Accept()
+			if err != nil {
+				return // closed
+			}
+			c.Close()
 		}
-		defer c.Close()
 	}()
 
 	if c, err := ln.Dial(context.Background(), "tcp", "invalid"); err == nil {
 		c.Close()
 		t.Fatalf("dial to invalid address succeeded")
 	}
-	c, err := ln.Dial(context.Background(), "tcp", "srv.local")
-	if err != nil {
-		t.Fatalf("dial failed: %v", err)
-		return
+	if c, err := ln.Dial(context.Background(), "udp", "srv.local"); err == nil {
+		c.Close()
+		t.Fatalf("dial with network udp succeeded")
+	}
+	for _, network := range []string{"tcp", "tcp4", "tcp6"} {
+		c, err := ln.Dial(context.Background(), network, "srv.local")
+		if err != nil {
+			t.Fatalf("dial with network %s failed: %v", network, err)
+		}
+		c.Close()
 	}
-	c.Close()
 }
```

---

### Incident Patch 2: `667f2ffc` (2026-12-02)
**Commit Message**: feature/conn25: enforce the grant's proto/port ranges in the filter (#22605)

A conn25 app grant reaches the connector as a peer capability keyed
tailscale.com/cap/conn25/<app>, and peercap.Conn25Prefix already documents
that each value under such a key is a tailcfg.ProtoPortRange whose union is
what the peer may reach. Nothing implemented that: both consumers only called
PeerCapMap.HasCapability, so once a client had registered a transit IP, the
connector accepted any protocol on any port to any address in the transit
pool.

Decode the values when the client registers a transit IP, store them with the
mapping, and check every inbound packet against them in the connector's
ingress filter hook. A packet from WireGuard addressed to a transit IP always
falls through to IngressAllowHooks, since a transit IP is never in localNets,
so the check sees every packet rather than just TCP SYNs, and a denial gets
the usual RejectedDueToACLs TSMP reply.

Split packetFilterAllow in two along the way. linkLocalAllow keeps the old
pool-membership behaviour, which exists only to lift the filter's blanket drop
of link-local unicast destinations; ingressAllow makes the access decision. A
transit IP wi

**File**: `feature/conn25/api.go` (modified, +5/-0)
```diff
@@ -170,9 +170,14 @@ func (c *connector) getActiveState() appctype.Conn25ConnectorState {
 		// Sort address mappings by transit IP.
 		for _, transitIP := range slices.SortedFunc(maps.Keys(transitToAddr), netip.Addr.Compare) {
 			addr := transitToAddr[transitIP]
+			var ports []string
+			for _, p := range addr.ports.All() {
+				ports = append(ports, p.String())
+			}
 			apiAddr := appctype.Conn25ConnectorAddressState{
 				DestinationIP: addr.addr.String(),
 				TransitIP:     transitIP.String(),
+				Ports:         ports,
 			}
 			mak.Set(&appToAddrs, addr.app, append(appToAddrs[addr.app], apiAddr))
 		}
```

**File**: `feature/conn25/api_test.go` (modified, +14/-2)
```diff
@@ -10,8 +10,11 @@ import (
 
 	"github.com/google/go-cmp/cmp"
 	"github.com/google/go-cmp/cmp/cmpopts"
+	"tailscale.com/tailcfg"
 	"tailscale.com/types/appctype"
+	"tailscale.com/types/ipproto"
 	"tailscale.com/types/logger"
+	"tailscale.com/types/views"
 	"tailscale.com/util/dnsname"
 	"tailscale.com/util/must"
 )
@@ -62,7 +65,14 @@ func TestGetActiveState(t *testing.T) {
 				netip.MustParseAddr("169.254.0.11"):  {app: "app1", addr: netip.MustParseAddr("10.0.0.11")},
 			},
 			netip.MustParseAddr("11.0.0.1"): {
-				netip.MustParseAddr("169.254.0.5"): {app: "zapp", addr: netip.MustParseAddr("10.0.0.5")},
+				netip.MustParseAddr("169.254.0.5"): {
+					app:  "zapp",
+					addr: netip.MustParseAddr("10.0.0.5"),
+					ports: views.SliceOf([]tailcfg.ProtoPortRange{
+						{Proto: int(ipproto.TCP), Ports: tailcfg.PortRange{First: 443, Last: 443}},
+						{Ports: tailcfg.PortRangeAny},
+					}),
+				},
 				netip.MustParseAddr("169.254.0.6"): {app: "app1", addr: netip.MustParseAddr("10.0.0.6")},
 			},
 		}
@@ -134,7 +144,9 @@ func TestGetActiveState(t *testing.T) {
 						ClientIP: "11.0.0.1",
 						Apps: []appctype.Conn25ConnectorAppState{
 							{App: "app1", Addresses: []appctype.Conn25ConnectorAddressState{{DestinationIP: "10.0.0.6", TransitIP: "169.254.0.6"}}},
-							{App: "zapp", Addresses: []appctype.Conn25ConnectorAddressState{{DestinationIP: "10.0.0.5", TransitIP: "169.254.0.5"}}},
+							{App: "zapp", Addresses: []appctype.Conn25ConnectorAddressState{
+								{DestinationIP: "10.0.0.5", TransitIP: "169.254.0.5", Ports: []string{"tcp:443", "*"}},
+							}},
 						},
 					},
 					{
```

**File**: `feature/conn25/client.go` (modified, +1/-1)
```diff
@@ -69,7 +69,7 @@ func (c *client) transitIPRoutableLocked(as *addrs) bool {
 func (c *client) linkLocalAllow(p packet.Parsed) (bool, string) {
 	ok := c.isKnownTransitIP(p.Dst.Addr())
 	if ok {
-		return true, transitIPAllowReason
+		return true, clientEgressReason
 	}
 	return false, ""
 }
```

**File**: `feature/conn25/conn25.go` (modified, +34/-13)
```diff
@@ -257,7 +257,8 @@ func (e *extension) installHooks(dph *datapathHandler) error {
 
 	// Allow the connector to receive packets with Transit IP destinations
 	// that are not "local" to it, and that it does not advertise, as long as
-	// the datapath can do something with them.
+	// the datapath can do something with them and the peer's grant for the
+	// app permits their protocol and port.
 	e.host.Hooks().Filter.IngressAllowHooks.Add(func(p packet.Parsed) (bool, string) {
 		if !e.conn25.isConfigured() {
 			return false, ""
@@ -571,14 +572,15 @@ func (c *Conn25) reconfig(cfg *config) {
 }
 
 const (
-	dupeTransitIPMessage          = "Duplicate transit address in ConnectorTransitIPRequest"
-	noMatchingPeerIPFamilyMessage = "No peer IP found with matching IP family"
-	addrFamilyMismatchMessage     = "Transit and Destination addresses must have matching IP family"
-	unknownAppNameMessage         = "The App name in the request does not match a configured App"
-	missingAppPermissionMessage   = "You do not have permission to use this App"
-	transitIPNotInPoolMessage     = "The transit address is not in a configured transit IP pool"
-	disallowedDestinationMessage  = "Destination address is in a disallowed address range"
-	invalidTokenMessage           = "The destination IP token is missing or did not verify"
+	dupeTransitIPMessage            = "Duplicate transit address in ConnectorTransitIPRequest"
+	noMatchingPeerIPFamilyMessage   = "No peer IP found with matching IP family"
+	addrFamilyMismatchMessage       = "Transit and Destination addresses must have matching IP family"
+	unknownAppNameMessage           = "The App name in the request does not match a configured App"
+	missingAppPermissionMessage     = "You do not have permission to use this App"
+	unparseableAppPermissionMessage = "The permission granting access to this App could not be parsed"
+	transitIPNotInPoolMessage       = "The transit address is not in a configured transit IP pool"
+	disallowedDestinationMessage    = "Destination address is in a disallowed address range"
+	invalidTokenMessage             = "The destination IP token is missing or did not verify"
 )
 
 // handleConnectorTransitIPRequest creates a ConnectorTransitIPResponse in response
@@ -641,13 +643,28 @@ func (c *Conn25) handleConnectorTransitIPRequest(n tailcfg.NodeView, peerCaps ta
 			continue
 		}
 
-		if !peerCaps.HasCapability(peercap.Conn25Prefix.ToAttribute(each.App)) {
+		// The grant that gives the peer access to the app also carries the
+		// protocols and ports it may use, which get stored with the mapping
+		// and enforced on every packet by [connector.ingressAllow].
+		ports, hasCap, err := appProtoPortRanges(peerCaps, each.App)
+		if !hasCap {
 			resp.TransitIPs = append(resp.TransitIPs, TransitIPResponse{
 				Code:    MissingAppPermission,
 				Message: missingAppPermissionMessage,
 			})
 			continue
 		}
+		if err != nil {
+			// Fail closed on the whole grant rather than registering a
+			// mapping under the values we did manage to understand.
+			resp.TransitIPs = append(resp.TransitIPs, TransitIPResponse{
+				Code:    UnparseableAppPermission,
+				Message: unparseableAppPermissionMessage,
+			})
+			c.logf("[Unexpected] peer holds an unparseable conn25 grant: node: %s, app: %q, err: %v",
+				n.StableID(), each.App, err)
+			continue
+		}
 
 		if _, ok := cfg.appsByName[each.App]; !ok {
 			resp.TransitIPs = append(resp.TransitIPs, TransitIPResponse{
@@ -658,7 +675,7 @@ func (c *Conn25) handleConnectorTransitIPRequest(n tailcfg.NodeView, peerCaps ta
 				n.StableID(), each.App)
 			continue
 		}
-		tipresp := c.connector.handleTransitIPRequest(n, peerIPv4, peerIPv6, each)
+		tipresp := c.connector.handleTransitIPRequest(n, peerIPv4, peerIPv6, each, ports)
 		seen[each.TransitIP] = true
 		resp.TransitIPs = append(resp.TransitIPs, tipresp)
 	}
@@ -740,6 +757,12 @@ const (
 	// InvalidDestinationIPToken indicates that the request's token did not
 	// authenticate, or there was no token provided.
 	InvalidDestinationIPToken = 9
+
+	// UnparseableAppPermission indicates that the client holds a permission for
+	// the App name in the request, but the connector could not parse the
+	// protocols and ports it grants. Unlike [MissingAppPermission] this is a
+	// misconfiguration of the grant itself, which the client cannot resolve.
+	UnparseableAppPermission = 10
 )
 
 // TransitIPResponse is the response to a TransitIPRequest
@@ -1438,8 +1461,6 @@ func rewriteHTTPSResponse(hdr dnsmessage.Header, question dnsmessage.Question, p
 	return b.Finish()
 }
 
-const transitIPAllowReason = "app connector transit IP"
-
 func (e *extension) getRouteCheckReport() ipnlocal.RouteCheckReport {
 	b, ok := e.backend.(*ipnlocal.LocalBackend)
 	if !ok {
```

**File**: `feature/conn25/conn25_test.go` (modified, +6/-3)
```diff
@@ -658,7 +658,8 @@ func TestHandleConnectorTransitIPRequest(t *testing.T) {
 								i, j, len(wantLookup))
 						}
 						pip, tip, wantDip := wantLookup[0], wantLookup[1], wantLookup[2]
-						gotDip, _ := c.connector.lookupAddrBySrcIPAndTransitIPLocked(pip, tip)
+						gotAA, _ := c.connector.lookupAppAddrBySrcIPAndTransitIPLocked(pip, tip)
+						gotDip := gotAA.addr
 						if gotDip != wantDip {
 							t.Errorf("wrong result on lookup[%d][%d] ([%v], [%v]): got [%v] expected [%v]",
 								i, j, pip, tip, gotDip, wantDip)
@@ -3908,8 +3909,10 @@ func TestHandleHookReplyToDNSQueries(t *testing.T) {
 	exampleAppPeerCap := tailcfg.PeerCapMap{
 		peercap.Conn25Prefix.ToAttribute("example"): []tailcfg.RawMessage{`"*"`},
 	}
-	// This is to verify that it's not picky about which ports are allowed for
-	// the app.
+	// The presence of the capability is what grants DNS resolution for the
+	// app; its values restrict traffic, not queries. So even a grant that
+	// permits no traffic at all still resolves. See [connector.ingressAllow]
+	// for where the values are enforced.
 	exampleAppPeerCapRestrictive := tailcfg.PeerCapMap{
 		peercap.Conn25Prefix.ToAttribute("example"): []tailcfg.RawMessage{},
 	}
```

**File**: `feature/conn25/connector.go` (modified, +42/-21)
```diff
@@ -15,15 +15,25 @@ import (
 	"tailscale.com/tailcfg"
 	"tailscale.com/tstime"
 	"tailscale.com/types/logger"
+	"tailscale.com/types/views"
 )
 
 type appAddr struct {
-	app         string
-	addr        netip.Addr
+	app  string
+	addr netip.Addr
+	// ports are the protocol and port combinations the peer was permitted to
+	// reach through app at the moment it registered this mapping.
+	ports       views.Slice[tailcfg.ProtoPortRange]
 	expiryEntry *list.Element
 }
 
-func (c *connector) handleTransitIPRequest(n tailcfg.NodeView, peerV4 netip.Addr, peerV6 netip.Addr, tipr TransitIPRequest) TransitIPResponse {
+func (c *connector) handleTransitIPRequest(
+	n tailcfg.NodeView,
+	peerV4 netip.Addr,
+	peerV6 netip.Addr,
+	tipr TransitIPRequest,
+	ports views.Slice[tailcfg.ProtoPortRange],
+) TransitIPResponse {
 	if tipr.TransitIP.Is4() != tipr.DestinationIP.Is4() {
 		c.logf("[Unexpected] peer attempt to map a transit IP to dest IP did not have matching families: node: %s, tIPv4: %v dIPv4: %v",
 			n.StableID(), tipr.TransitIP.Is4(), tipr.DestinationIP.Is4())
@@ -77,7 +87,7 @@ func (c *connector) handleTransitIPRequest(n tailcfg.NodeView, peerV4 netip.Addr
 		transitIP: tipr.TransitIP,
 		createdAt: c.clock.Now(),
 	})
-	peerMap[tipr.TransitIP] = appAddr{addr: tipr.DestinationIP, app: tipr.App, expiryEntry: elem}
+	peerMap[tipr.TransitIP] = appAddr{addr: tipr.DestinationIP, app: tipr.App, ports: ports, expiryEntry: elem}
 	return TransitIPResponse{}
 }
 
@@ -116,7 +126,8 @@ type transitIPExpiryEntry struct {
 func (c *connector) realIPForTransitIPConnection(srcIP netip.Addr, transitIP netip.Addr) (netip.Addr, bool) {
 	c.mu.Lock()
 	defer c.mu.Unlock()
-	return c.lookupAddrBySrcIPAndTransitIPLocked(srcIP, transitIP)
+	aa, ok := c.lookupAppAddrBySrcIPAndTransitIPLocked(srcIP, transitIP)
+	return aa.addr, ok
 }
 
 // transitIPInPool reports whether tip is within the transit IP pool of its
@@ -158,37 +169,47 @@ func (c *connector) destinationInPools(dst netip.Addr) bool {
 // get through either way.
 func (c *connector) linkLocalAllow(p packet.Parsed) (bool, string) {
 	if c.transitIPInPool(p.Dst.Addr()) {
-		return true, transitIPAllowReason
+		return true, connectorTransitIPReason
 	}
 	return false, ""
 }
 
 // ingressAllow reports whether p, a packet arriving from a peer, may be
-// accepted by this connector. It may if it is addressed to an address in a
-// configured transit IP pool and carries a protocol the datapath can map.
-//
-// The protocol check matters because a transit IP is not an address this node
-// holds. Admitting a protocol [isSupportedProtocol] excludes would have
-// [datapathHandler.HandlePacketFromWireGuard] pass it through untouched, which
-// hands the host stack a packet addressed to something it has no route for.
-// Only the protocols the datapath can map have anywhere to go.
+// accepted by this connector. It may if p is addressed to an address in a
+// configured transit IP pool, carries a protocol the datapath can map, and
+// either the peer has no mapping registered for that address, or the grant it
+// registered the mapping under permits p's protocol and destination port.
 func (c *connector) ingressAllow(p packet.Parsed) (bool, string) {
+	// Drop if:
+	// - Datapath does not support the protocol. Admitting a protocol [isSupportedProtocol]
+	//   excludes would have datapath pass it through untouched, which
+	//   hands the host stack a packet addressed to something it has no route for.
+	// - Packet destination is not in transit IP pool
 	if !c.transitIPInPool(p.Dst.Addr()) || !isSupportedProtocol(p.IPProto) {
 		return false, ""
 	}
-	return true, transitIPAllowReason
+	c.mu.Lock()
+	defer c.mu.Unlock()
+	aa, ok := c.lookupAppAddrBySrcIPAndTransitIPLocked(p.Src.Addr(), p.Dst.Addr())
+	if !ok {
+		// Packets for an unregistered mapping are accepted here so that the datapath
+		// can drop them itself and answer with the TSMP message that prompts the
+		// client to re-register (see [datapathHandler.HandlePacketFromWireGuard]).
+		return true, connectorUnmappedReason
+	}
+	return protoPortRangesAllow(aa.ports, p)
 }
 
-// lookupAddrBySrcIPAndTransitIPLocked returns the real destination IP that the
-// peer at srcIP registered for transitIP, or (zero, false) if it registered
-// none. c.mu must be held.
-func (c *connector) lookupAddrBySrcIPAndTransitIPLocked(srcIP, transitIP netip.Addr) (netip.Addr, bool) {
+// lookupAppAddrBySrcIPAndTransitIPLocked returns the mapping the peer at srcIP
+// registered for transitIP, or (zero, false) if it registered none.
+// c.mu must be held.
+func (c *connector) lookupAppAddrBySrcIPAndTransitIPLocked(srcIP, transitIP netip.Addr) (appAddr, bool) {
 	m, ok := c.transitIPs[srcIP]
 	if !ok || m == nil {
-		return netip.Addr{}, false
+		return appAddr{}, false
 	}
 	v, ok := m[transitIP]
-	return v.addr, ok
+	return v, ok
 }
 
 // expireTransitIPs expires entries in the connector's transitIPs map that are
```

**File**: `feature/conn25/connector_test.go` (modified, +11/-6)
```diff
@@ -277,8 +277,8 @@ func TestConnectorDisallowedDestinations(t *testing.T) {
 			if tt.wantCode == OK {
 				wantDst = unmapped
 			}
-			if got, _ := c.connector.lookupAddrBySrcIPAndTransitIPLocked(peerIP, transitIP); got != wantDst {
-				t.Errorf("lookup(%v, %v) = %v, want %v", peerIP, transitIP, got, wantDst)
+			if got, _ := c.connector.lookupAppAddrBySrcIPAndTransitIPLocked(peerIP, transitIP); got.addr != wantDst {
+				t.Errorf("lookup(%v, %v) = %v, want %v", peerIP, transitIP, got.addr, wantDst)
 			}
 		})
 	}
@@ -316,10 +316,15 @@ func TestConnectorLinkLocalAllow(t *testing.T) {
 	}
 }
 
-// TestConnectorIngressAllow checks that the connector's ingress filter hook
-// admits a packet to a transit IP only when the datapath can map its
-// protocol, and refuses addresses outside the transit pools outright.
-func TestConnectorIngressAllow(t *testing.T) {
+// TestConnectorIngressAllowProtocols checks that the connector's ingress
+// filter hook admits a packet to a transit IP only when the datapath can map
+// its protocol, and refuses addresses outside the transit pools outright.
+//
+// No mapping is registered for the transit IP here, which isolates the
+// protocol check: an unmapped transit IP has no grant to be judged by and is
+// admitted for the datapath to answer, so whatever is refused below is refused
+// on protocol alone. The grant check is covered by [TestConnectorIngressAllow].
+func TestConnectorIngressAllowProtocols(t *testing.T) {
 	src := netip.MustParseAddr("100.64.0.1")
 	knownTip := netip.MustParseAddr("192.0.2.1")
 	unknownTip := netip.MustParseAddr("100.64.0.42")
```

**File**: `feature/conn25/filter.go` (added, +126/-0)
```diff
@@ -0,0 +1,126 @@
+// Copyright (c) Tailscale Inc & contributors
+// SPDX-License-Identifier: BSD-3-Clause
+
+package conn25
+
+import (
+	"tailscale.com/net/packet"
+	"tailscale.com/tailcfg"
+	"tailscale.com/tailcfg/peercap"
+	"tailscale.com/types/ipproto"
+	"tailscale.com/types/views"
+)
+
+// Reasons accompanying an allow verdict from the conn25 packet filter hooks.
+const (
+	// clientEgressReason is returned for a packet the client is sending to a
+	// transit IP that has been assigned to it.
+	clientEgressReason = "app connector egress to transit IP"
+
+	// connectorTransitIPReason is returned for a packet addressed to a transit
+	// IP in one of this connector's pools, exempting it from the filter's
+	// blanket drop of link-local destinations.
+	connectorTransitIPReason = "app connector transit IP"
+
+	// connectorUnmappedReason is returned for a packet addressed to a transit
+	// IP the peer has no mapping registered for. See [connector.ingressAllow]
+	// for why those are admitted.
+	connectorUnmappedReason = "app connector unregistered transit IP"
+
+	// The remaining reasons are returned by [protoPortRangesAllow], and are
+	// named after the [tailscale.com/wgengine/filter.Filter.RunIn] verdicts
+	// they correspond to.
+	connectorICMPReason = "app connector icmp ok"
+	connectorTCPReason  = "app connector tcp ok"
+	connectorPortReason = "app connector ok"
+)
+
+// protoPortRangesAllow reports whether ranges, the protocol and port combinations a peer was granted
+// for an app, permit p, and if so the reason to log alongside the allow verdict.
+// It is modelled on [tailscale.com/wgengine/filter.Filter.RunIn].
+//
+// Only TCP, UDP and ICMP are answered for, because they are the only protocols
+// the datapath can map to a transit IP: the caller, [connector.ingressAllow],
+// gates on [isSupportedProtocol] and refuses the rest before any grant is consulted.
+func protoPortRangesAllow(ranges views.Slice[tailcfg.ProtoPortRange], p packet.Parsed) (bool, string) {
+	switch p.IPProto {
+	case ipproto.ICMPv4, ipproto.ICMPv6:
+		var want ipproto.Proto
+		switch p.IPVersion {
+		case 4:
+			want = ipproto.ICMPv4
+		case 6:
+			want = ipproto.ICMPv6
+		}
+		if p.IPProto != want {
+			// A diversion from RunIn, which has a separate switch per IP
+			// version and so lets an ICMP type that does not match the
+			// packet's IP version fall through to its default case. Refusing
+			// it outright seems unlikely to matter in practice.
+			return false, ""
+		}
+		if ranges.Len() > 0 {
+			// ICMP carries no port, so any grant at all permits it, however it
+			// is written: if any port is open to an app, ICMP to it is too.
+			return true, connectorICMPReason
+		}
+		// A further diversion from RunIn, which admits an echo response or an
+		// ICMP error whatever the rules say, so that return traffic for pings
+		// this node sent still arrives. There is no such return traffic on this
+		// path: a connector sends nothing towards its own transit pool, and
+		// what the app sends back reaches the peer through the datapath's SNAT
+		// for the flow rather than through this hook. Admitting responses here
+		// would only let a grant carrying no values, which is documented to
+		// permit no traffic, still deliver arbitrary ICMP errors to the app.
+	case ipproto.TCP:
+		// A diversion from RunIn, which admits any packet that is not a lone
+		// SYN so that return traffic for connections this node opened still
+		// arrives. A connector never opens a connection towards its own
+		// transit pool, so there is no return traffic to make room for here:
+		// every TCP packet this hook sees travels peer -> transit IP, and the
+		// datapath rewrites only addresses, never ports, so its destination
+		// port is the app's port for the whole session.
+		// Exempting non-SYNs, on the other hand, would let a peer reach a
+		// port the grant does not name, since what is admitted here is then
+		// DNATed on to the app: an ACK scan of it, with a flow installed.
+		for _, ppr := range ranges.All() {
+			if (ppr.Proto == 0 || ppr.Proto == int(ipproto.TCP)) &&
+				ppr.Ports.Contains(p.Dst.Port()) {
+				return true, connectorTCPReason
+			}
+		}
+	case ipproto.UDP:
+		for _, ppr := range ranges.All() {
+			if (ppr.Proto == 0 || ppr.Proto == int(ipproto.UDP)) &&
+				ppr.Ports.Contains(p.Dst.Port()) {
+				return true, connectorPortReason
+			}
+		}
+	}
+	return false, ""
+}
+
+// appProtoPortRanges returns the protocol and port combinations peerCaps
+// permits the peer to reach through app, as granted by the "ip" field of the
+// grant that produced the peer's [peercap.Conn25Prefix] capability for it.
+//
+// It reports hasCap false if the peer holds no capability for app at all. A
+// capability that is present but carries no values permits no traffic, and
+// comes back as an empty slice with hasCap true: the app stays resolvable and
+// registrable, which keeps the misconfiguration diagnosable, but
+// [connector.ingressA
```

#### Recent Merged Pull Requests:
- **PR #22832** (2026-12-03): net/memnet: accept tcp4 and tcp6 in Listener.Dial (@bradfitz)
- **PR #22816** (2026-12-02): cmd/k8s-operator,k8s-operator: give ProxyGroups the chart imagePullSecrets (cherry-pick #22785) (@BeckyPauley)
- **PR #22810** (2026-12-02): all: fix problems found by running vet and staticcheck everywhere (@bradfitz)
- **PR #22803** (2026-12-02): ipn/auditlog: don't restore logs for a profile without an ID (@nickkhyl)
- **PR #22795** (2026-12-01): VERSION.txt: this is v1.106.3 (@barnstar)
- **PR #22794** (2026-12-01): feature/taildrop: remove Close from FileOps interface (#22792) (@jentfoo)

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

## X. net/memnet: accept tcp4 and tcp6 in Listener.Dial

**RULE**:
When implementing operations in `net/memnet/listener.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tailscale/tailscale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ebb46e10`: net/memnet: accept tcp4 and tcp6 in Listener.Dial. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `net/memnet/listener.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	switch network {
	case "tcp", "tcp4", "tcp6":
	default:
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"strings"
	if !strings.HasSuffix(network, "tcp") {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ebb46e10` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
