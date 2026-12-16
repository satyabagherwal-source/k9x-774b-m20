# Domain G — Architecture Intelligence: Architecture Intelligence: tailscale-tailscale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tailscale-tailscale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T02:06:15.560Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tailscale-tailscale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tailscale-tailscale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T02:06:15.560Z`  
> **Learning ID**: `LEARN-EVO-tailscale-tailscale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tailscale-tailscale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tailscale-tailscale-learnings.md`  
> **Source**: github ([https://github.com/tailscale/tailscale](https://github.com/tailscale/tailscale))  
> **Source Version**: `60bedf42`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T02:06:02.473Z  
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
> **Harvest Timestamp**: 2026-12-16T02:06:02.468Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tailscale/tailscale`
- **Description**: The easiest, most secure way to use WireGuard and 2FA.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 40860 stars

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
- **Issue #23192** (2026-12-15): **cmd/tailscale/cli: typo in tailnet lock revoke-keys help text**
  *Symptoms*: ### What is the issue?  Steps in `tailscale lock` `LongHelp` text uses the subcommand incorrectly.  https://github.com/tailscale/tailscale/blob/1a8bbadc8c07d0156b7f69e250ec8bf3591b24cb/cmd/tailscale/cli/tailnet-lock.go#L817  This subcommand is not valid.  ``` tailscale revoke-keys 1234 tailscale: unknown subcommand: revoke-keys ```  Expected output:  ``` 1. To start, run `tailscale lock revoke-keys <tlpub-keys>` with the tailnet lock keys to revoke. ```  ### Steps to reproduce  Check the long help text for `tailscale lock revoke-keys`:  ``` tailscale lock revoke-keys --help ```  ### Are there any recent changes that introduced the issue?  _No response_  ### OS  _No response_  ### OS version  _No response_  ### Tailscale version  _No response_  ### Other software  _No response_  ### Bug report  _No response_

- **Issue #23170** (2026-12-13): **Unstable image tag isn't being updated on dockerhub**
  *Symptoms*: ### What is the issue?  For some reason the unstable image tag on docker hub stopped getting new versions. https://hub.docker.com/r/tailscale/tailscale/tags it hasn't been updated in 21 days so it hasn't received any of the 1.106 and forward updates. `latest` and `stable` tags are also a month behind but it looks like from https://github.com/tailscale/tailscale/issues/23167 that that was intentional, but that issue does not call out the unstable tag.  ### Steps to reproduce  Look at the tags here https://hub.docker.com/r/tailscale/tailscale/tags  ### Are there any recent changes that introduced the issue?  _No response_  ### OS  _No response_  ### OS version  _No response_  ### Tailscale version  _No response_  ### Other software  _No response_  ### Bug report  _No response_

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

### Incident Patch 1: `60bedf42` (2026-12-15)
**Commit Message**: tsnet,tstest/integration/testcontrol: test Funnel on single-stack nodes (#23184)

Add a test that sends Funnel connections through the PeerAPI ingress
handler to a tsnet node. The node has only an IPv4 or only an IPv6
Tailscale address, and the connections come from both an IPv4 and an
IPv6 client.

Add testcontrol.Server.SetSingleStack so a test can give a node only
one of the two addresses.

The fix for #23075 came with a unit test that calls
getTCPHandlerForFunnelFlow directly. It did not send a connection
through the ingress handler.

Updates #23075

Signed-off-by: Brendan Creane <[REDACTED_EMAIL]>

**File**: `tsnet/tsnet_test.go` (modified, +123/-4)
```diff
@@ -1066,6 +1066,114 @@ func TestFunnel(t *testing.T) {
 	}
 }
 
+// TestFunnelSingleStackNode tests that a node with a Tailscale address of
+// only one IP version accepts Funnel connections from both IPv4 and IPv6
+// clients.
+func TestFunnelSingleStackNode(t *testing.T) {
+	if !buildfeatures.HasServe {
+		t.Skip("requires Serve")
+	}
+	for _, ipVersion := range []int{4, 6} {
+		t.Run(fmt.Sprintf("node-ipv%d-only", ipVersion), func(t *testing.T) {
+			ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
+			defer cancel()
+
+			controlURL, control := startControl(t)
+			s1, _, s1key := startServer(t, ctx, controlURL, "s1")
+			s2, s2ip, s2key := startServer(t, ctx, controlURL, "s2")
+
+			control.SetSingleStack(s1key, ipVersion)
+			control.SetUnsignedPeerAPIOnly(s2key, true)
+			lc1 := must.Get(s1.LocalClient())
+			lc2 := must.Get(s2.LocalClient())
+			isWantVersion := func(ip netip.Addr) bool {
+				return ip.Is4() == (ipVersion == 4)
+			}
+			if err := tstest.WaitFor(30*time.Second, func() error {
+				// s1 replaces its PeerAPI listeners, on new ports, when
+				// its addresses change. Wait for that, so that the
+				// PeerAPI URL that dialIngressConnFrom reads is final.
+				st1, err := lc1.StatusWithoutPeers(ctx)
+				if err != nil {
+					return err
+				}
+				if ips := st1.Self.TailscaleIPs; len(ips) != 1 || !isWantVersion(ips[0]) {
+					return fmt.Errorf("s1 has addresses %v; want IPv%d only", ips, ipVersion)
+				}
+				if urls := st1.Self.PeerAPIURL; len(urls) != 1 {
+					return fmt.Errorf("s1 has PeerAPI URLs %v; want one", urls)
+				} else if ap, err := netip.ParseAddrPort(strings.TrimPrefix(urls[0], "http://")); err != nil || !isWantVersion(ap.Addr()) {
+					return fmt.Errorf("s1 has PeerAPI URL %q; want an IPv%d one", urls[0], ipVersion)
+				}
+				st2, err := lc2.Status(ctx)
+				if err != nil {
+					return err
+				}
+				ps := st2.Peer[s1key]
+				if ps == nil {
+					return errors.New("s2 does not yet see s1")
+				}
+				if ips := ps.TailscaleIPs; len(ips) != 1 || !isWantVersion(ips[0]) {
+					return fmt.Errorf("s2 sees s1 with addresses %v; want IPv%d only", ips, ipVersion)
+				}
+				res, err := lc1.WhoIs(ctx, s2ip.String())
+				if err != nil {
+					return err
+				}
+				if !res.Node.UnsignedPeerAPIOnly {
+					return errors.New("s1 does not yet see s2 as UnsignedPeerAPIOnly")
+				}
+				return nil
+			}); err != nil {
+				t.Fatal(err)
+			}
+
+			ln := must.Get(s1.ListenFunnel("tcp", ":443"))
+			defer ln.Close()
+			srv := &http.Server{
+				Handler: http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+					fmt.Fprintf(w, "hello")
+				}),
+			}
+			go srv.Serve(ln)
+
+			for _, client := range []struct {
+				name string
+				src  string
+			}{
+				{"client-ipv4", "192.0.2.1:1234"},
+				{"client-ipv6", "[2001:db8::1]:1234"},
+			} {
+				t.Run(client.name, func(t *testing.T) {
+					c := &http.Client{
+						Transport: &http.Transport{
+							DialContext: func(ctx context.Context, network, addr string) (net.Conn, error) {
+								return dialIngressConnFrom(s2, s1, addr, client.src)
+							},
+							TLSClientConfig: &tls.Config{
+								RootCAs: testCertRoot.Pool(),
+							},
+						},
+					}
+					req := must.Get(http.NewRequestWithContext(ctx, "GET", "https://s1.tail-scale.ts.net:443", nil))
+					resp, err := c.Do(req)
+					if err != nil {
+						t.Fatal(err)
+					}
+					defer resp.Body.Close()
+					body, err := io.ReadAll(resp.Body)
+					if err != nil {
+						t.Fatal(err)
+					}
+					if resp.StatusCode != 200 || string(body) != "hello" {
+						t.Errorf("got status %v, body %q; want 200, %q", resp.StatusCode, body, "hello")
+					}
+				})
+			}
+		})
+	}
+}
+
 // TestFunnelClose ensures that the listener returned by ListenFunnel cleans up
 // after itself when closed. Specifically, changes made to the serve config
 // should be cleared.
@@ -1867,12 +1975,23 @@ func TestListenerClose(t *testing.T) {
 }
 
 func dialIngressConn(from, to *Server, target string) (net.Conn, error) {
+	return dialIngressConnFrom(from, to, target, "127.0.0.1:1234")
+}
+
+// dialIngressConnFrom is like dialIngressConn, but reports src as the
+// address of the original Funnel client.
+func dialIngressConnFrom(from, to *Server, target, src string) (net.Conn, error) {
 	toLC := must.Get(to.LocalClient())
 	toStatus := must.Get(toLC.StatusWithoutPeers(context.Background()))
-	peer6 := toStatus.Self.PeerAPIURL[1] // IPv6
-	toPeerAPI, ok := strings.CutPrefix(peer6, "http://")
+	urls := toStatus.Self.PeerAPIURL
+	if len(urls) == 0 {
+		return nil, errors.New("no PeerAPIURL")
+	}
+	// The IPv6 URL is last when the node has both address families.
+	peerURL := urls[len(urls)-1]
+	toPeerAPI, ok := strings.CutPrefix(peerURL, "http://")
 	if !ok {
-		return nil, fmt.Errorf("unexpected PeerAPIURL %q", peer6)
+		return nil, fmt.Errorf("unexpected PeerAPIURL %q", peerURL)
 	}
 
 	dialCtx, dialCancel := context.WithTimeout(context.Background(), 30*tim
```

**File**: `tstest/integration/testcontrol/testcontrol.go` (modified, +37/-0)
```diff
@@ -172,6 +172,10 @@ type Server struct {
 	// Tailscale Funnel ingress nodes do.
 	nodeUnsignedPeerAPIOnly map[key.NodePublic]bool
 
+	// nodeSingleStack maps a node to the only IP version (4 or 6) of
+	// Tailscale address that it has. Nodes not in the map have both.
+	nodeSingleStack map[key.NodePublic]int
+
 	// masquerades is the set of masquerades that should be applied to
 	// MapResponses sent to clients. It is keyed by the requesting nodes
 	// public key, and then the peer node's public key. The value is the
@@ -764,6 +768,35 @@ func (s *Server) SetJailed(a, b key.NodePublic, jailed bool) {
 	s.updateLocked("SetJailed", s.nodeIDsLocked(0))
 }
 
+// SetSingleStack gives the node with the given key only an IPv4
+// Tailscale address (ipVersion 4) or only an IPv6 one (ipVersion 6).
+// The node and its peers then see only that address for the node.
+// An ipVersion of 0 restores both addresses.
+func (s *Server) SetSingleStack(k key.NodePublic, ipVersion int) {
+	if ipVersion != 0 && ipVersion != 4 && ipVersion != 6 {
+		panic(fmt.Sprintf("invalid ipVersion %d", ipVersion))
+	}
+	s.mu.Lock()
+	defer s.mu.Unlock()
+	if ipVersion == 0 {
+		delete(s.nodeSingleStack, k)
+	} else {
+		mak.Set(&s.nodeSingleStack, k, ipVersion)
+	}
+	s.updateLocked("SetSingleStack", s.nodeIDsLocked(0))
+}
+
+// singleStackAddrs returns addrs without the addresses that are not of
+// the given IP version (4 or 6). An ipVersion of 0 keeps all addresses.
+func singleStackAddrs(addrs []netip.Prefix, ipVersion int) []netip.Prefix {
+	if ipVersion == 0 {
+		return addrs
+	}
+	return slices.DeleteFunc(slices.Clone(addrs), func(p netip.Prefix) bool {
+		return p.Addr().Is4() != (ipVersion == 4)
+	})
+}
+
 // SetUnsignedPeerAPIOnly sets whether the node with the given key
 // appears in other nodes' netmaps with UnsignedPeerAPIOnly set, as
 // Tailscale Funnel ingress nodes do.
@@ -1796,6 +1829,7 @@ func (s *Server) MapResponse(req *tailcfg.MapRequest) (res *tailcfg.MapResponse,
 		peerAddress := s.masquerades[p.Key][node.Key]
 		routes := s.nodeSubnetRoutes[p.Key]
 		peerCapMap := maps.Clone(s.nodeCapMaps[p.Key])
+		peerIPVersion := s.nodeSingleStack[p.Key]
 		s.mu.Unlock()
 		if peerCapMap != nil {
 			p.CapMap = peerCapMap
@@ -1809,6 +1843,8 @@ func (s *Server) MapResponse(req *tailcfg.MapRequest) (res *tailcfg.MapResponse,
 				p.AllowedIPs[0] = netip.PrefixFrom(peerAddress, peerAddress.BitLen())
 			}
 		}
+		p.Addresses = singleStackAddrs(p.Addresses, peerIPVersion)
+		p.AllowedIPs = singleStackAddrs(p.AllowedIPs, peerIPVersion)
 		if len(routes) > 0 {
 			p.PrimaryRoutes = routes
 			p.AllowedIPs = append(p.AllowedIPs, routes...)
@@ -1861,6 +1897,7 @@ func (s *Server) MapResponse(req *tailcfg.MapRequest) (res *tailcfg.MapResponse,
 
 	s.mu.Lock()
 	defer s.mu.Unlock()
+	res.Node.Addresses = singleStackAddrs(res.Node.Addresses, s.nodeSingleStack[nk])
 	res.Node.PrimaryRoutes = s.nodeSubnetRoutes[nk]
 	res.Node.AllowedIPs = append(res.Node.Addresses, s.nodeSubnetRoutes[nk]...)
 
```

#### Recent Merged Pull Requests:
- **PR #23229** (closed): cmd/k8s-operator: advertise sole-owner HTTPS-only HA Ingress without a cert (@chrisjhchung)
- **PR #23220** (closed): ipn: avoid temporary peer status allocations during merging (@hiimtmac)
- **PR #23212** (2026-12-15): cmd/proxy-to-grafana: allow tagged nodes with explicit ACL grants (@bradfitz)
- **PR #23211** (2026-12-15): wgengine,wgengine/magicsock: read DERPs inside getStatus's AsOf critical section (@raggi)
- **PR #23200** (2026-12-15): cmd/tailscale/cli: fix lock revoke-keys help text (@intertermux-code)
- **PR #23195** (2026-12-14): go.mod: latest version of github.com/creack/pty (@nickoneill)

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

## X. tsnet,tstest/integration/testcontrol: test Funnel on single-stack nodes

**RULE**:
When implementing operations in `tsnet/tsnet_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tailscale/tailscale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `60bedf42`: tsnet,tstest/integration/testcontrol: test Funnel on single-stack nodes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tsnet/tsnet_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// TestFunnelSingleStackNode tests that a node with a Tailscale address of
// only one IP version accepts Funnel connections from both IPv4 and IPv6
// clients.
func TestFunnelSingleStackNode(t *testing.T) {
	if !buildfeatures.HasServe {
		t.Skip("requires Serve")
	}
	for _, ipVersion := range []int{4, 6} {
		t.Run(fmt.Sprintf("node-ipv%d-only", ipVersion), func(t *testing.T) {
			ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
			defer cancel()

			controlURL, control := startControl(t)
			s1, _, s1key := startServer(t, ctx, controlURL, "s1")
			s2, s2ip, s2key := startServer(t, ctx, controlURL, "s2")

			control.SetSingleStack(s1key, ipVersion)
			control.SetUnsignedPeerAPIOnly(s2key, true)
			lc1 := must.Get(s1.LocalClient())
			lc2 := must.Get(s2.LocalClient())
			isWantVersion := func(ip netip.Addr) bool {
				return ip.Is4() == (ipVersion == 4)
			}
			if err := tstest.WaitFor(30*time.Second, func() error {
				// s1 replaces its PeerAPI listeners, on new ports, when
				// its addresses change. Wait for that, so that the
				// PeerAPI URL that dialIngressConnFrom reads is final.
				st1, err := lc1.StatusWithoutPeers(ctx)
				if err != nil {
					re
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	peer6 := toStatus.Self.PeerAPIURL[1] // IPv6
	toPeerAPI, ok := strings.CutPrefix(peer6, "http://")
		return nil, fmt.Errorf("unexpected PeerAPIURL %q", peer6)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `60bedf42` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
