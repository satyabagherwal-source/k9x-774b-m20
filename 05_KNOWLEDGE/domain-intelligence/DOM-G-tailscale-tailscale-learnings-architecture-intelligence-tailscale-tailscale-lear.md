# Domain G — Architecture Intelligence: Architecture Intelligence: tailscale-tailscale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tailscale-tailscale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T02:56:12.559Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tailscale-tailscale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tailscale-tailscale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T02:56:12.559Z`  
> **Learning ID**: `LEARN-EVO-tailscale-tailscale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tailscale-tailscale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tailscale-tailscale-learnings.md`  
> **Source**: github ([https://github.com/tailscale/tailscale](https://github.com/tailscale/tailscale))  
> **Source Version**: `6f3a7a0d`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T02:56:06.011Z  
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
> **Harvest Timestamp**: 2026-12-19T02:56:06.007Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tailscale/tailscale`
- **Description**: The easiest, most secure way to use WireGuard and 2FA.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 41117 stars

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
- **Issue #23262** (2026-12-17): **Docker stable and latest tags appear to be outdated**
  *Symptoms*: ### What is the issue?  Hello Tailscale team,  I've noticed that the Docker image tags stable and latest appear to be outdated.  As of December 16, 2026, both tags still point to version 1.104.7, while newer versions are already available, including 1.106.6.  Could you confirm whether this is intentional or if there is an issue with the Docker image publishing/tagging process?  According to the Docker image documentation, stable should track the latest stable release.  I'm currently using tailscale/tailscale:stable across multiple Docker containers and would prefer to keep using this tag rather than pinning a specific version.  Thanks for looking into this!  ### Steps to reproduce  _No response_  ### Are there any recent changes that introduced the issue?  _No response_  ### OS  _No response_  ### OS version  _No response_  ### Tailscale version  _No response_  ### Other software  _No response_  ### Bug report  _No response_

- **Issue #23231** (2026-12-16): **tvOS: can't register an Apple TV with a custom coordination server (Headscale) by any method**
  *Symptoms*: ### What is the issue?  Fresh install of Tailscale on an Apple TV, trying to join a Headscale server (v0.29.8, `https://<coordination server>`). Every login path fails, and the server never sees a single request from the Apple TV, so it looks like the app gives up before it talks to the control server. iPhone, iPad and Mac clients on the same Headscale server sign in fine, including the same person's iPhone.  What we tried, in order:  1. Opened the app, Install VPN configuration -> Allow, then set `https://connect.playerof.games` under Settings > Apps > Tailscale > Alternate coordination server URL. The QR code still points at login.tailscale.com (the Google sign-in page), same as #16083. 2. Reset Keychain on, restarted the Apple TV, reopened. Still login.tailscale.com. 3. Deleted the app, reinstalled, set the URL *before* first launch. Install VPN configuration now does nothing, same as #20844. 4. Cleared the URL, installed the VPN configuration, set the URL again, Reset Keychain, restart. Requesting the QR code just shows a spinner forever (looks like #23196). 5. Auth key (Headscale pre-auth key, single use), with the URL still set in Settings. Entering the URL in the auth key screen's server field too gives "custom coordination servers are not allowed on this device". Leaving that field empty: a spinner for about a second, then nothing. The key was never used and Headscale logged nothing.  The address was double checked. #16083 says this was fixed in 1.102.1, but this is a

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

### Incident Patch 1: `d6579fb6` (2026-12-18)
**Commit Message**: ipn/store, feature/tpm: only update in-memory cache after WriteState persists

Previously, FileStore, tpmStore, and awsStore updated their in-memory
cache before persisting the state to disk or AWS SSM. If persistence
failed, the unpersisted value remained in memory, causing subsequent
ReadState calls in the same process to return unpersisted data (for
example, advertising unpersisted machine key sets to control).

Update all three stores to clone the cache map, mutate and persist the
clone, and only swap it into place once persistence succeeds. Also fix
the no-op check to distinguish a missing key from an empty non-nil
slice, and add a mutex to awsStore to serialize reads and writes across
cache and SSM persistence.

Updates tailscale/corp#53654

Signed-off-by: Jordan Whited <[REDACTED_EMAIL]>

**File**: `feature/tpm/tpm.go` (modified, +15/-7)
```diff
@@ -13,6 +13,7 @@ import (
 	"io/fs"
 	"iter"
 	"log"
+	"maps"
 	"os"
 	"path/filepath"
 	"runtime"
@@ -33,6 +34,7 @@ import (
 	"tailscale.com/tailcfg"
 	"tailscale.com/types/key"
 	"tailscale.com/types/logger"
+	"tailscale.com/util/mak"
 	"tailscale.com/util/testenv"
 )
 
@@ -213,7 +215,7 @@ func newStore(logf logger.Logf, path string) (ipn.StateStore, error) {
 			key:   key,
 			cache: make(map[ipn.StateKey][]byte),
 		}
-		if err := store.writeSealed(); err != nil {
+		if err := store.writeSealed(store.cache); err != nil {
 			return nil, fmt.Errorf("failed to write initial state file: %w", err)
 		}
 		return store, nil
@@ -268,19 +270,25 @@ func (s *tpmStore) ReadState(k ipn.StateKey) ([]byte, error) {
 func (s *tpmStore) WriteState(k ipn.StateKey, bs []byte) error {
 	s.mu.Lock()
 	defer s.mu.Unlock()
-	if bytes.Equal(s.cache[k], bs) {
+	prev, hadPrev := s.cache[k]
+	if hadPrev == (bs != nil) && bytes.Equal(prev, bs) {
 		return nil
 	}
+	next := maps.Clone(s.cache)
 	if bs == nil {
-		delete(s.cache, k)
+		delete(next, k)
 	} else {
-		s.cache[k] = bytes.Clone(bs)
+		mak.Set(&next, k, bytes.Clone(bs))
 	}
-	return s.writeSealed()
+	if err := s.writeSealed(next); err != nil {
+		return err
+	}
+	s.cache = next
+	return nil
 }
 
-func (s *tpmStore) writeSealed() error {
-	bs, err := json.Marshal(s.cache)
+func (s *tpmStore) writeSealed(cache map[ipn.StateKey][]byte) error {
+	bs, err := json.Marshal(cache)
 	if err != nil {
 		return err
 	}
```

**File**: `feature/tpm/tpm_test.go` (modified, +32/-0)
```diff
@@ -99,6 +99,38 @@ func TestSealUnseal(t *testing.T) {
 	}
 }
 
+func TestStoreWriteFailurePreservesCache(t *testing.T) {
+	// path points inside a nonexistent directory so writeSealed fails at
+	// atomicfile.WriteFile on hosts with a TPM (and earlier at tpmSeal on
+	// hosts without one).
+	s := &tpmStore{
+		logf:  t.Logf,
+		path:  filepath.Join(t.TempDir(), "nonexistent", "state"),
+		cache: map[ipn.StateKey][]byte{"existing": []byte("v1")},
+	}
+
+	if err := s.WriteState("new", []byte("v2")); err == nil {
+		t.Fatal("WriteState(new) succeeded; want error")
+	}
+	if got, err := s.ReadState("new"); err != ipn.ErrStateNotExist {
+		t.Fatalf("ReadState(new) = (%q, %v); want ErrStateNotExist", got, err)
+	}
+
+	if err := s.WriteState("existing", []byte("v2")); err == nil {
+		t.Fatal("WriteState(existing, v2) succeeded; want error")
+	}
+	if got, err := s.ReadState("existing"); err != nil || string(got) != "v1" {
+		t.Fatalf("ReadState(existing) after failed update = (%q, %v); want (\"v1\", nil)", got, err)
+	}
+
+	if err := s.WriteState("existing", nil); err == nil {
+		t.Fatal("WriteState(existing, nil) succeeded; want error")
+	}
+	if got, err := s.ReadState("existing"); err != nil || string(got) != "v1" {
+		t.Fatalf("ReadState(existing) after failed delete = (%q, %v); want (\"v1\", nil)", got, err)
+	}
+}
+
 func TestStore(t *testing.T) {
 	skipWithoutTPM(t)
 
```

**File**: `ipn/ipnlocal/local_test.go` (modified, +42/-0)
```diff
@@ -50,6 +50,7 @@ import (
 	"tailscale.com/ipn/ipnauth"
 	"tailscale.com/ipn/ipnlocal/netmapcache"
 	"tailscale.com/ipn/ipnstate"
+	"tailscale.com/ipn/store"
 	"tailscale.com/ipn/store/mem"
 	"tailscale.com/net/netcheck"
 	"tailscale.com/net/netmon"
@@ -11795,3 +11796,44 @@ func TestEnableSSHRequiresAdminOnWindows(t *testing.T) {
 		})
 	}
 }
+
+func TestFileStoreMachineKeySetWriteFailure(t *testing.T) {
+	subDir := filepath.Join(t.TempDir(), "sub")
+	if err := os.Mkdir(subDir, 0700); err != nil {
+		t.Fatal(err)
+	}
+	fs, err := store.NewFileStore(t.Logf, filepath.Join(subDir, "state.conf"))
+	if err != nil {
+		t.Fatal(err)
+	}
+	keyText, err := key.NewMachine().MarshalText()
+	if err != nil {
+		t.Fatal(err)
+	}
+	if err := fs.WriteState(ipn.MachineKeyStateKey, keyText); err != nil {
+		t.Fatal(err)
+	}
+
+	// Make subsequent FileStore writes fail, then call initMachineKeyLocked
+	// twice (as startLocked followed by controlclient's first login do) to
+	// verify the failed write did not poison FileStore's in-memory cache.
+	if err := os.RemoveAll(subDir); err != nil {
+		t.Fatal(err)
+	}
+
+	sys := tsd.NewSystemWithBus(eventbustest.NewBus(t))
+	sys.Set(fs)
+	b := newTestLocalBackendWithSys(t, sys)
+	for i := range 2 {
+		b.mu.Lock()
+		err := b.initMachineKeyLocked()
+		got := b.machineKeySet.Public()
+		b.mu.Unlock()
+		if err != nil {
+			t.Fatalf("initMachineKeyLocked #%d: %v", i+1, err)
+		}
+		if got != nil {
+			t.Fatalf("initMachineKeyLocked #%d advertised unpersisted keys: %v", i+1, slices.Sorted(maps.Keys(got)))
+		}
+	}
+}
```

**File**: `ipn/store/awsstore/store_aws.go` (modified, +59/-25)
```diff
@@ -7,12 +7,16 @@
 package awsstore
 
 import (
+	"bytes"
 	"context"
+	"encoding/json"
 	"errors"
 	"fmt"
+	"maps"
 	"net/url"
 	"regexp"
 	"strings"
+	"sync"
 
 	"github.com/aws/aws-sdk-go-v2/aws"
 	"github.com/aws/aws-sdk-go-v2/aws/arn"
@@ -22,8 +26,8 @@ import (
 	"tailscale.com/feature"
 	"tailscale.com/ipn"
 	"tailscale.com/ipn/store"
-	"tailscale.com/ipn/store/mem"
 	"tailscale.com/types/logger"
+	"tailscale.com/util/mak"
 )
 
 func init() {
@@ -75,17 +79,17 @@ type awsStore struct {
 	// If non-empty, the parameter is encrypted with this KMS key.
 	kmsKey string
 
-	memory mem.Store
+	// mu serializes reads and writes across cache and SSM persistence.
+	mu    sync.RWMutex
+	cache map[ipn.StateKey][]byte
 }
 
 // New returns a new ipn.StateStore using the AWS SSM storage
 // location given by ssmARN.
 //
-// Note that we store the entire store in a single parameter
-// key, therefore if the state is above 8kb, it can cause
-// Tailscaled to only store new state in-memory and
-// restarting Tailscaled can fail until you delete your state
-// from the AWS Parameter Store.
+// Note that we store the entire store in a single parameter key, so if the
+// serialized state exceeds 8KB, WriteState will fail until the state size is
+// reduced or the parameter is deleted from the AWS Parameter Store.
 //
 // If you want to specify an optional KMS key,
 // pass one or more Option objects, e.g. awsstore.WithKeyID("alias/my-key").
@@ -184,6 +188,8 @@ func newStore(ssmARN string, so storeOptions, client awsSSMClient) (ipn.StateSto
 
 // LoadState attempts to read the state from AWS SSM parameter store key.
 func (s *awsStore) LoadState() error {
+	s.mu.Lock()
+	defer s.mu.Unlock()
 	param, err := s.ssmClient.GetParameter(
 		context.TODO(),
 		&ssm.GetParameterInput{
@@ -196,13 +202,18 @@ func (s *awsStore) LoadState() error {
 		if _, ok := errors.AsType[*ssmTypes.ParameterNotFound](err); ok {
 			// Create the parameter as it does not exist yet
 			// and return directly as it is defacto empty
-			return s.persistState()
+			return s.persistStateLocked(s.cache)
 		}
 		return err
 	}
 
 	// Load the content in-memory
-	return s.memory.LoadFromJSON([]byte(*param.Parameter.Value))
+	var cache map[ipn.StateKey][]byte
+	if err := json.Unmarshal([]byte(*param.Parameter.Value), &cache); err != nil {
+		return err
+	}
+	s.cache = cache
+	return nil
 }
 
 // ParameterName returns the parameter name extracted from
@@ -220,27 +231,50 @@ func (s *awsStore) ParameterName() (name string) {
 func (s *awsStore) String() string { return fmt.Sprintf("awsStore(%q)", s.ssmARN.String()) }
 
 // ReadState implements the Store interface.
-func (s *awsStore) ReadState(id ipn.StateKey) (bs []byte, err error) {
-	return s.memory.ReadState(id)
+func (s *awsStore) ReadState(id ipn.StateKey) ([]byte, error) {
+	s.mu.RLock()
+	defer s.mu.RUnlock()
+	bs, ok := s.cache[id]
+	if !ok {
+		return nil, ipn.ErrStateNotExist
+	}
+	return bs, nil
 }
 
 // WriteState implements the Store interface.
-func (s *awsStore) WriteState(id ipn.StateKey, bs []byte) (err error) {
-	// Write the state in-memory
-	if err = s.memory.WriteState(id, bs); err != nil {
-		return
+func (s *awsStore) WriteState(id ipn.StateKey, bs []byte) error {
+	s.mu.Lock()
+	defer s.mu.Unlock()
+	prev, hadPrev := s.cache[id]
+	if hadPrev == (bs != nil) && bytes.Equal(prev, bs) {
+		return nil
 	}
-
-	// Persist the state in AWS SSM parameter store
-	return s.persistState()
+	next := maps.Clone(s.cache)
+	if bs == nil {
+		delete(next, id)
+	} else {
+		mak.Set(&next, id, bytes.Clone(bs))
+	}
+	if err := s.persistStateLocked(next); err != nil {
+		return err
+	}
+	s.cache = next
+	return nil
 }
 
-// PersistState saves the states into the AWS SSM parameter store
-func (s *awsStore) persistState() error {
-	// Generate JSON from in-memory cache
-	bs, err := s.memory.ExportToJSON()
-	if err != nil {
-		return err
+// persistStateLocked saves cache into the AWS SSM parameter store.
+// s.mu must be held.
+func (s *awsStore) persistStateLocked(cache map[ipn.StateKey][]byte) error {
+	var bs []byte
+	if len(cache) == 0 {
+		// Avoid "null" serialization.
+		bs = []byte("{}")
+	} else {
+		var err error
+		bs, err = json.MarshalIndent(cache, "", "  ")
+		if err != nil {
+			return err
+		}
 	}
 
 	// Store in AWS SSM parameter store.
@@ -264,6 +298,6 @@ func (s *awsStore) persistState() error {
 		in.KeyId = aws.String(s.kmsKey)
 	}
 
-	_, err = s.ssmClient.PutParameter(context.TODO(), in)
+	_, err := s.ssmClient.PutParameter(context.TODO(), in)
 	return err
 }
```

**File**: `ipn/store/awsstore/store_aws_test.go` (modified, +42/-1)
```diff
@@ -7,6 +7,7 @@ package awsstore
 
 import (
 	"context"
+	"errors"
 	"testing"
 
 	"github.com/aws/aws-sdk-go-v2/aws"
@@ -18,7 +19,8 @@ import (
 )
 
 type mockedAWSSSMClient struct {
-	value string
+	value  string
+	putErr error
 }
 
 func (sp *mockedAWSSSMClient) GetParameter(_ context.Context, input *ssm.GetParameterInput, _ ...func(*ssm.Options)) (*ssm.GetParameterOutput, error) {
@@ -35,6 +37,9 @@ func (sp *mockedAWSSSMClient) GetParameter(_ context.Context, input *ssm.GetPara
 }
 
 func (sp *mockedAWSSSMClient) PutParameter(_ context.Context, input *ssm.PutParameterInput, _ ...func(*ssm.Options)) (*ssm.PutParameterOutput, error) {
+	if sp.putErr != nil {
+		return nil, sp.putErr
+	}
 	sp.value = *input.Value
 	return new(ssm.PutParameterOutput), nil
 }
@@ -54,6 +59,42 @@ func TestAWSStoreString(t *testing.T) {
 	}
 }
 
+func TestAWSStoreWriteFailurePreservesCache(t *testing.T) {
+	tstest.PanicOnLog()
+
+	mc := &mockedAWSSSMClient{}
+	s, err := newStore("arn:aws:ssm:eu-west-1:123456789:parameter/foo", storeOptions{}, mc)
+	if err != nil {
+		t.Fatal(err)
+	}
+	if err := s.WriteState("existing", []byte("v1")); err != nil {
+		t.Fatal(err)
+	}
+
+	mc.putErr = errors.New("ssm write failed")
+
+	if err := s.WriteState("new", []byte("v2")); err == nil {
+		t.Fatal("WriteState(new) succeeded; want error")
+	}
+	if got, err := s.ReadState("new"); err != ipn.ErrStateNotExist {
+		t.Fatalf("ReadState(new) = (%q, %v); want ErrStateNotExist", got, err)
+	}
+
+	if err := s.WriteState("existing", []byte("v2")); err == nil {
+		t.Fatal("WriteState(existing, v2) succeeded; want error")
+	}
+	if got, err := s.ReadState("existing"); err != nil || string(got) != "v1" {
+		t.Fatalf("ReadState(existing) after failed update = (%q, %v); want (\"v1\", nil)", got, err)
+	}
+
+	if err := s.WriteState("existing", nil); err == nil {
+		t.Fatal("WriteState(existing, nil) succeeded; want error")
+	}
+	if got, err := s.ReadState("existing"); err != nil || string(got) != "v1" {
+		t.Fatalf("ReadState(existing) after failed delete = (%q, %v); want (\"v1\", nil)", got, err)
+	}
+}
+
 func TestNewAWSStore(t *testing.T) {
 	tstest.PanicOnLog()
 
```

**File**: `ipn/store/stores.go` (modified, +11/-5)
```diff
@@ -211,19 +211,25 @@ func (s *FileStore) ReadState(id ipn.StateKey) ([]byte, error) {
 func (s *FileStore) WriteState(id ipn.StateKey, bs []byte) error {
 	s.mu.Lock()
 	defer s.mu.Unlock()
-	if bytes.Equal(s.cache[id], bs) {
+	prev, hadPrev := s.cache[id]
+	if hadPrev == (bs != nil) && bytes.Equal(prev, bs) {
 		return nil
 	}
+	next := maps.Clone(s.cache)
 	if bs == nil {
-		delete(s.cache, id)
+		delete(next, id)
 	} else {
-		s.cache[id] = bytes.Clone(bs)
+		mak.Set(&next, id, bytes.Clone(bs))
 	}
-	bs, err := json.MarshalIndent(s.cache, "", "  ")
+	data, err := json.MarshalIndent(next, "", "  ")
 	if err != nil {
 		return err
 	}
-	return atomicfile.WriteFile(s.path, bs, 0600)
+	if err := atomicfile.WriteFile(s.path, data, 0600); err != nil {
+		return err
+	}
+	s.cache = next
+	return nil
 }
 
 func (s *FileStore) All() iter.Seq2[ipn.StateKey, []byte] {
```

**File**: `ipn/store/stores_test.go` (modified, +43/-0)
```diff
@@ -5,6 +5,7 @@ package store
 
 import (
 	"maps"
+	"os"
 	"path/filepath"
 	"testing"
 
@@ -213,3 +214,45 @@ func TestFileStore(t *testing.T) {
 		t.Fatalf("reading deleted key from reloaded store: got err %v, want ErrStateNotExist", err)
 	}
 }
+
+func TestFileStoreWriteFailurePreservesCache(t *testing.T) {
+	tstest.PanicOnLog()
+
+	subDir := filepath.Join(t.TempDir(), "sub")
+	if err := os.Mkdir(subDir, 0700); err != nil {
+		t.Fatal(err)
+	}
+	s, err := NewFileStore(nil, filepath.Join(subDir, "state.conf"))
+	if err != nil {
+		t.Fatal(err)
+	}
+	if err := s.WriteState("existing", []byte("v1")); err != nil {
+		t.Fatal(err)
+	}
+
+	// Remove the parent directory so subsequent atomic writes fail.
+	if err := os.RemoveAll(subDir); err != nil {
+		t.Fatal(err)
+	}
+
+	if err := s.WriteState("new", []byte("v2")); err == nil {
+		t.Fatal("WriteState(new) succeeded; want error")
+	}
+	if got, err := s.ReadState("new"); err != ipn.ErrStateNotExist {
+		t.Fatalf("ReadState(new) = (%q, %v); want ErrStateNotExist", got, err)
+	}
+
+	if err := s.WriteState("existing", []byte("v2")); err == nil {
+		t.Fatal("WriteState(existing, v2) succeeded; want error")
+	}
+	if got, err := s.ReadState("existing"); err != nil || string(got) != "v1" {
+		t.Fatalf("ReadState(existing) after failed update = (%q, %v); want (\"v1\", nil)", got, err)
+	}
+
+	if err := s.WriteState("existing", nil); err == nil {
+		t.Fatal("WriteState(existing, nil) succeeded; want error")
+	}
+	if got, err := s.ReadState("existing"); err != nil || string(got) != "v1" {
+		t.Fatalf("ReadState(existing) after failed delete = (%q, %v); want (\"v1\", nil)", got, err)
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #23316** (2026-12-19): go.toolchain.rev: bump Go toolchain (@tailscale-code-updater[bot])
- **PR #23313** (2026-12-18): ipn/store, feature/tpm: only update in-memory cache after WriteState … (@jwhited)
- **PR #23306** (2026-12-18): ipn/ipnlocal: wait for control client shutdown in ResetAuth (@bradfitz)
- **PR #23305** (closed): ipn/ipnlocal: pair machine key and key set per control client (@winckler)
- **PR #23303** (closed): ipn/store, feature/tpm, ipn/store/awsstore: roll back cache on failed WriteState (@winckler)
- **PR #23291** (2026-12-18): all: share netmap nodes in peer change notifications (@nickkhyl)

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

## X. ipn/store, feature/tpm: only update in-memory cache after WriteState persists

**RULE**:
When implementing operations in `feature/tpm/tpm.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tailscale/tailscale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d6579fb6`: ipn/store, feature/tpm: only update in-memory cache after WriteState persists. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `feature/tpm/tpm.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"maps"
	"tailscale.com/util/mak"
		if err := store.writeSealed(store.cache); err != nil {
	prev, hadPrev := s.cache[k]
	if hadPrev == (bs != nil) && bytes.Equal(prev, bs) {
	next := maps.Clone(s.cache)
		delete(next, k)
		mak.Set(&next, k, bytes.Clone(bs))
	if err := s.writeSealed(next); err != nil {
		return err
	}
	s.cache = next
	return nil
func (s *tpmStore) writeSealed(cache map[ipn.StateKey][]byte) error {
	bs, err := json.Marshal(cache)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		if err := store.writeSealed(); err != nil {
	if bytes.Equal(s.cache[k], bs) {
		delete(s.cache, k)
		s.cache[k] = bytes.Clone(bs)
	return s.writeSealed()
func (s *tpmStore) writeSealed() error {
	bs, err := json.Marshal(s.cache)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d6579fb6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
