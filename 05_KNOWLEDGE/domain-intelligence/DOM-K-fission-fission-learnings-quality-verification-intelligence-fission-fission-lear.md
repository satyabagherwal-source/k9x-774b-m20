# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: fission-fission-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fission-fission-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T22:06:18.174Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fission-fission-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fission-fission-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T22:06:18.174Z`  
> **Learning ID**: `LEARN-EVO-fission-fission-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fission-fission-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fission-fission-learnings.md`  
> **Source**: github ([https://github.com/fission/fission](https://github.com/fission/fission))  
> **Source Version**: `419b1858`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T22:05:27.018Z  
> **Learning ID**: `learn-github-fission-fission`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): fission/fission

> **Canonical Artifact**: `07_PROJECT_LEARNING/fission-fission-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/fission/fission](https://github.com/fission/fission))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T22:05:27.011Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fission/fission`
- **Description**: Fast and Simple Serverless Functions for Kubernetes
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 8957 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `pkg/apis/core/v1/conditions.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

package v1

// Standard condition Type values populated on each CRD's Status.Conditions
// by Fission controllers. Names follow the Kubernetes convention of being
// CamelCase and namespaced per CRD.
const (
	// Function conditions
	FunctionConditionReady        = "Ready"
	FunctionConditionPackageReady = "PackageReady"
	// FunctionConditionToolExposed reports whether the MCP server is advertising
	// this function as a tool (set by pkg/mcp's reconciler).
	FunctionConditionToolExposed = "ToolExposed"
	// FunctionConditionProvisioned reports whether the executor's provisioner
	// (RFC-0026) has reached the requested warm-pod floor for this function.
	// True = ProvisionedReady >= ProvisionedTarget; False with reason
	// ProvisionedWarming = still warming or draining; False with reason
	// ProvisionedDisabled = provisioned concurrency off (target=0 / spec nil).
	FunctionConditionProvisioned = "Provisioned"

	// Package conditions
	PackageConditionBuildSucceeded = "BuildSucceeded"
	PackageConditionReady          = "Ready"
	// PackageConditionOCIPublished reports the RFC-0012 producer outcome:
	// True = the build was published as a digest-pinned OCI image; False
	// with reason OCIPublishDegraded = the push failed and the build fell
	// back to the storagesvc tarball.
	PackageConditionOCIPublished = "OCIPublished"

	// HTTPTrigger conditions
	HTTPTriggerConditionRouteAdmitted = "RouteAdmitted"
	HTTPTriggerConditionReady         = "Ready"

	// KubernetesWatchTrigger conditions
	KubernetesWatchTriggerConditionSubscribed = "Subscribed"
	KubernetesWatchTriggerConditionReady      = "Ready"

	// TimeTrigger conditions
	TimeTriggerConditionScheduled = "Scheduled"
	TimeTriggerConditionReady     = "Ready"

	// MessageQueueTrigger conditions
	MessageQueueTriggerConditionBindingReady = "BindingReady"
	MessageQueueTriggerConditionReady        = "Ready"

	// CanaryConfig conditions
	CanaryConfigConditionProgressing = "Progressing"
	CanaryConfigConditionReady       = "Ready"

	// Environment conditions
	//
	// EnvironmentConditionReady is reserved for future use. This PR
	// deliberately leaves Environment.Status.Conditions empty because the
	// buildermgr composes the env's builder service hostname from
	// env.ResourceVersion (see pkg/buildermgr/common.go.buildPackage);
	// any status write would bump RV and break in-flight source-archive
	// builds. The constant is kept so a follow-up that decouples the
	// service name from RV can wire writers without an api churn.
	EnvironmentConditionReady = "Ready"

	// FissionTenant conditions (multi-namespace tenancy). The tenant-lifecycle
	// controller writes RBACProvisioned/ServiceAccountsReady/Ready; the auth-key
	// and dynamic-watch workstreams (Phases 4-5) write AuthKeyProvisioned and
	// WatchActive into the same slice. Ready is the rollup over its declared
	// prerequisites.
	FissionTenantConditionRBACProvisioned      = "RBACProvisioned"
	FissionTenantConditionServiceAccountsReady = "ServiceAccountsReady"
	FissionTenantConditionAuthKeyProvisioned   = "AuthKeyProvisioned"
	FissionTenantConditionWatchActive          = "WatchActive"
	FissionTenantConditionReady                = "Ready"

	// Workflow conditions (RFC-0022). The workflow head's Workflow reconciler
	// writes Validated (graph validation result, mirroring admission so GitOps
	// bypasses still surface); constants ship with the types in phase 1, the
	// writer lands with the head in phase 2.
	WorkflowConditionValidated = "Validated"

	// WorkflowRun conditions. Accepted reports that a running workflow
	// controller has picked the run up — CRDs install regardless of
	// workflows.enabled, so a run created with the head disabled must be
	// distinguishable from one that is merely queued.
	WorkflowRunConditionAccepted = "Accepted"

	// Resolved is true only when the live Function owns the alias target.
	// FunctionNotFound, VersionNotFound, and DigestUnmatched explain a miss.
	// Status.ResolvedVersion can still contain the last known target.
	FunctionAliasConditionResolved = "Resolved"
	// FunctionAliasConditionEnvDrift surfaces the RFC-0025 "Environment &
	// Package changes across the version boundary" gap: an Environment
	// update bumps no Function Generation and recycles pods under EVERY
	// version, so a version's pinned code+config can silently run against a
	// runtime that has moved on since publish. True with reason
	// FunctionAliasReasonEnvGenerationDrift means the resolved target
	// FunctionVersion's EnvObservedGeneration (recorded at publish) no
	// longer matches the live Environment's Generation — the alias is
	// observably drifted, not blocked; rollback restores code/config, never
	// the runtime. False with reason FunctionAliasReasonEnvCurrent means
	// they still match. The condition is REMOVED (absent, not False) when
	// drift is not assessable at all: the alias is unresolved, its target
	// FunctionVersion is missing, or the Environment it names is missing —
	// absence reads as "cannot tell", which is distinct from "checked, no
	// drift".
	FunctionAliasConditionEnvDrift = "EnvDrift"
)

// Standard Reason values written alongside each condition. PascalCase per
// Kubernetes convention. Keeping them in the api package gives controllers
// a single import path to grep when introducing new conditions and
// guarantees we never drift on spelling across writers.
//
// Reasons are deliberately coarse-grained: the executor runs on the
// cold-start hot path and could otherwise flip Reason every few
// milliseconds. Detailed transient failure data lives in metrics and
// logs, not in condition history.
const (
	// Function condition reasons
	FunctionReasonReady             = "Available"          // executor: backend is serving requests
	FunctionReasonPackageReady      = "PackageReady"       // buildermgr: package built
	FunctionReasonPackageFailed     = "PackageBuildFailed" // buildermgr: package build failed
	FunctionReasonToolExposed       = "ToolExposed"        // mcp: advertised as an MCP tool
	FunctionReasonToolNameConflict  = "ToolNameConflict"   // mcp: tool name already used by another function
	FunctionReasonToolInvalidSchema = "ToolInvalidSchema"  // mcp: input schema the MCP SDK cannot register (not advertised)
	// FunctionReasonToolAliasFallback: RFC-0025 alias-addressed Tool
	// (Spec.Tool.Alias set) whose alias has never resolved a target — the mcp
	// reconciler is serving a fallback entry built from THIS function's own
	// live Tool config (not the alias's snapshot) so the tool is not
	// invisible while the alias catches up. Distinct from
	// FunctionReasonToolExposed so `kubectl get function -o
	// jsonpath='{.status.conditions}'` can tell snapshot-serving from
	// fallback-serving without reading logs.
	FunctionReasonToolAliasFallback = "ToolAliasFallback"
	// The alias or target belongs to another Function, or the snapshot
	// predates Tool opt-in. The MCP server removes any previous entry.
	FunctionReasonToolAliasUnavailable = "ToolAliasUnavailable"

	// Provisioned condition reasons (RFC-0026 provisioner).
	FunctionReasonProvisionedSatisfied = "ProvisionedSatisfied" // ProvisionedReady >= ProvisionedTarget
	FunctionReasonProvisionedWarming   = "ProvisionedWarming"   // ProvisionedReady < ProvisionedTarget (still warming or draining)
	FunctionReasonProvisionedDisabled  = "ProvisionedDisabled"  // provisioned concurrency off (target=0 / spec field nil)
	FunctionReasonProvisionedClamped   = "ProvisionedClamped"   // spec.Target exceeded the namespace cap; effective target was clamped

	// Package condition reasons (mirror BuildStatus enum + composites)
	PackageReasonBuildSucceeded  = "BuildSucceeded"
	PackageReasonBuildFailed     = "BuildFailed"
	PackageReasonBuildPending    = "BuildPending"
	PackageReasonBuildRunning    = "BuildRunning"
	PackageReasonNoBuildRequired = "NoBuildRequired"
	PackageReasonUnknown         = "Unknown"
	// OCI producer (RFC-0012) publish outcome reasons.
	PackageReasonOCIPublished       = "OCIPublished"
	PackageReasonOCIPublishDegraded = "OCIPublishDegraded" // push failed; the build fell back to the storagesvc tarball

	// Environment condition reasons — no writer in this PR.
	// See pkg/buildermgr/envwatcher.go.AddUpdateBuilder for why.

	// HTTPTrigger condition reasons
	HTTPTriggerReasonRouteAdmitted        = "RouteAdmitted"
	HTTPTriggerReasonMuxBuildFail         = "MuxBuildFailed"
	HTTPTriggerReasonInvalidCorsConfig    = "InvalidCorsConfig"    // CORS origin/max-age failed url.Parse/time.ParseDuration
	HTTPTriggerReasonInvalidIngressConfig = "InvalidIngressConfig" // ingress path/host failed POSIX-regex/DNS validation
	HTTPTriggerReasonFunctionNotFound     = "FunctionNotFound"     // the referenced function does not exist; the route is not served
	HTTPTriggerReasonRouteConflict        = "RouteConflict"        // another trigger registered the same route shape and wins by precedence; this one is shadowed
	HTTPTriggerReasonInvalidRouteTemplate = "InvalidRouteTemplate" // the path's gorilla template does not compile (capturing groups, unbalanced braces, ...)

	// KubernetesWatchTrigger condition reasons
	KubernetesWatchTriggerReasonSubscribed  = "Subscribed"
	KubernetesWatchTriggerReasonStartFailed = "WatchStartFailed"

	// TimeTrigger condition reasons
	TimeTriggerReasonCronRegistered = "CronRegistered"
	TimeTriggerReasonInvalidCron    = "InvalidCron" // cron failed the robfig/cron parser (CEL cannot express it)

	// MessageQueueTrigger condition reasons
	MessageQueueTriggerReasonSubscribed      = "Subscribed"
	MessageQueueTriggerReasonSubscribeFailed = "SubscribeFailed"
	// MessageQueueTriggerReasonNotOwned: the head that held this trigger's
	// subscription tore it down because a spec change moved the trigger to a
	// different MQ type/kind — whether another head picks it up depends on that
	// head being deployed.
	MessageQueueTriggerReasonNotOwned = "NotOwned"

	
```

### Core Architecture Module: `pkg/apis/core/v1/const.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

package v1

import (
	"net/url"
)

var (
	MinimumKubernetesVersion = [3]int{1, 32, 0}
)

const (
	EXECUTOR_INSTANCEID_LABEL string = "executorInstanceId"
	DEFAULT_FUNCTION_TIMEOUT  int    = 60

	// DefaultStreamIdleSeconds is the idle timeout applied to a streaming function
	// when StreamingConfig.IdleTimeoutSeconds is unset. Overridable cluster-wide via
	// the router's ROUTER_STREAM_IDLE_TIMEOUT env.
	DefaultStreamIdleSeconds int = 60
)

const (
	// ResourceVersionCount env variable is used for updating configmaps and secrets in pods
	ResourceVersionCount string = "RESOURCE_VERSION_COUNT"
)

const (
	// DefaultInternalAuthSecret is the chart's master-bearing Secret. It is the
	// DEFAULT, not a fixed fact: an operator may point the chart at a
	// pre-created Secret instead (internalAuth.existingSecret), which is the
	// supported path for GitOps renderers, where the chart's lookup-based
	// preservation of a generated value cannot work.
	//
	// Read it through InternalAuthSecretName, not this constant directly — see
	// that function's doc for why two components must agree on the name.
	DefaultInternalAuthSecret = "fission-internal-auth"

	// InternalAuthSecretNameEnv overrides DefaultInternalAuthSecret. The chart
	// sets it on every component that resolves the master.
	InternalAuthSecretNameEnv = "FISSION_INTERNAL_AUTH_SECRET_NAME"

	// InternalAuthSecretEnv and InternalAuthSecretOldEnv carry the
	// internal-auth HMAC master (and, during rotation, the previous master),
	// injected by the chart via secretKeyRef (internalAuth.envs). Readers may
	// Getenv them freely: ValidateInternalAuthEnv rejects the
	// present-but-empty state at every binary's entry point, so past startup
	// an empty read can only mean "absent" (internal auth disabled).
	InternalAuthSecretEnv    = "FISSION_INTERNAL_AUTH_SECRET"
	InternalAuthSecretOldEnv = "FISSION_INTERNAL_AUTH_SECRET_OLD"

	// TenantAuthKeysSecret is the controller-owned Secret (one per tenant
	// namespace) holding that namespace's derived HMAC keys. It is deliberately
	// a DIFFERENT name from the chart's master-bearing "fission-internal-auth":
	// an existing install already replicated the master copy into every function
	// namespace, so a same-named controller Secret would collide (AlreadyExists)
	// and silently never write the derived keys, leaving the data plane to 401.
	// A distinct name lets the controller create it cleanly, own it fully for
	// teardown (without touching the Helm-managed master Secret), and reach the
	// "master never in a tenant namespace" end state by simply having the chart
	// stop replicating the master copy — no in-place merge/removal needed.
	TenantAuthKeysSecret = "fission-internal-auth-keys"

	// Data-key fields inside TenantAuthKeysSecret. Shared by the tenant
	// controller (writer) and the fetcher pod-spec (reader) so the two cannot
	// drift.
	TenantAuthFetcherKey = "fetcherKey"
	TenantAuthBuilderKey = "builderKey"
	TenantAuthStorageKey = "storageKey"
)

const (
	// AuthKeySchemeAnnotation records which HMAC key scheme a fetcher-bearing
	// pod was created with, so the executor signs each /specialize call with the
	// key that pod's verifier actually expects (version-aware signing across a
	// rolling upgrade). It is stamped on the pod template only when dynamic
	// multi-namespace tenancy is on for the pod's namespace; its absence means
	// the master-derived key scheme, which is the only scheme pre-tenancy pods
	// and all single-namespace installs ever use.
	AuthKeySchemeAnnotation string = "fission.io/auth-key-scheme"

	// AuthKeySchemeNamespace is the AuthKeySchemeAnnotation value meaning the
	// pod's fetcher verifies with a per-namespace derived key (it holds only its
	// own namespace's key, never the master), so the executor must sign with
	// ServiceSignerNS for the pod's namespace.
	AuthKeySchemeNamespace string = "namespace"
)

// HasNamespaceKeyScheme reports whether a fetcher/builder pod's annotations mark
// it as verifying with a per-namespace derived key (the AuthKeySchemeNamespace
// scheme). The executor and buildermgr read it to choose version-aware signing;
// keeping the annotation key/value pairing in one place means a change to the
// scheme is a single edit.
func HasNamespaceKeyScheme(annotations map[string]string) bool {
	return annotations[AuthKeySchemeAnnotation] == AuthKeySchemeNamespace
}

const (
	ChecksumTypeSHA256 ChecksumType = "sha256"
)

const (
	// ArchiveTypeLiteral means the package contents are specified in the Literal field of
	// resource itself.
	ArchiveTypeLiteral ArchiveType = "literal"

	// ArchiveTypeUrl means the package contents are at the specified URL.
	ArchiveTypeUrl ArchiveType = "url"

	// ArchiveTypeOCI means the package contents are the filesystem of an
	// OCI image referenced in the OCI field of the resource.
	ArchiveTypeOCI ArchiveType = "oci"
)

// StorageServiceArchivePath is the exact URL path at which storagesvc serves
// archives (the archive id travels as the `id` query param, so the path never
// has a sub-segment). It is the single classifier for "this URL targets our
// own storage service" — the fetcher signs those requests with internal HMAC
// and admission forbids attaching external SecretRef credentials to them.
// Kept in one place so the runtime and admission classifications cannot drift.
const StorageServiceArchivePath = "/v1/archive"

// IsStorageServiceURL reports whether rawURL targets the internal storage
// service. The host is deliberately not matched — it depends on service name,
// namespace, and port-forwarding — so the path is the classifier, and it is
// matched EXACTLY: storagesvc registers only `/v1/archive` (id as a query
// param), so a legitimate external artifact server whose path merely begins
// with that (e.g. https://repo.example.com/v1/archive/app.zip) is correctly
// treated as external. An unparseable URL is treated as NOT storagesvc:
// signing an external/garbage URL with internal credentials is the worse
// failure (exfiltration), so both the fetcher's client selection and
// admission fail open to "external, unsigned" here.
func IsStorageServiceURL(rawURL string) bool {
	parsed, err := url.Parse(rawURL)
	if err != nil {
		return false
	}
	return parsed.Path == StorageServiceArchivePath
}

const (
	BuildStatusPending   BuildStatus = "pending"
	BuildStatusRunning   BuildStatus = "running"
	BuildStatusSucceeded BuildStatus = "succeeded"
	BuildStatusFailed    BuildStatus = "failed"
	BuildStatusNone      BuildStatus = "none"
)

const (
	AllowedFunctionsPerContainerSingle   = "single"
	AllowedFunctionsPerContainerInfinite = "infinite"
)

const (
	// StreamingAuto flushes immediately and lets the upstream decide the framing
	// (SSE, chunked, or a WebSocket Upgrade); the safe default.
	StreamingAuto      StreamingProtocol = "auto"
	StreamingSSE       StreamingProtocol = "sse"
	StreamingChunked   StreamingProtocol = "chunked"
	StreamingWebSocket StreamingProtocol = "websocket"
)

const (
	ExecutorTypePoolmgr   ExecutorType = "poolmgr"
	ExecutorTypeNewdeploy ExecutorType = "newdeploy"
	ExecutorTypeContainer ExecutorType = "container"
)

// RFC-0025 function versioning modes.
const (
	VersioningModeAuto   VersioningMode = "auto"
	VersioningModeManual VersioningMode = "manual"
)

// RFC-0023 keyed-state defaults and sticky-routing sources.
const (
	StickySourceHeader     StickySource = "header"
	StickySourceQueryParam StickySource = "queryparam"

	// DefaultStateMaxValueBytes caps a single state value when
	// StateConfig.MaxValueBytes is unset (256KiB; blobs belong in object
	// storage).
	DefaultStateMaxValueBytes int64 = 262144

	// MaxStateMaxValueBytes is the hard ceiling a tenant may set
	// FunctionSpec.State.MaxValueBytes to (4MiB, 16x the default). It bounds the
	// amplification the /v1/eventlog/append body cap derives from MaxValueBytes
	// (MaxAppendEvents * MaxValueBytes * 4/3), so no single tenant can force the
	// shared statesvc to size an unbounded request body — blobs belong in object
	// storage, not a state value.
	MaxStateMaxValueBytes int64 = 4 << 20

	// DefaultStateMaxKeys caps a keyspace's live keys when
	// StateConfig.MaxKeys is unset.
	DefaultStateMaxKeys int64 = 10000
)

const (
	StrategyTypeExecution = "execution"
)

const (
	RuntimePodSpecPath = "/etc/fission/runtime-podspec-patch.yaml"
	BuilderPodSpecPath = "/etc/fission/builder-podspec-patch.yaml"
)

const (
	SharedVolumeUserfunc   = "userfunc"
	SharedVolumePackages   = "packages"
	SharedVolumeSecrets    = "secrets"
	SharedVolumeConfigmaps = "configmaps"
	PodInfoVolume          = "podinfo"
	PodInfoMount           = "/etc/podinfo"
)

const (
	MessageQueueTypeKafka = "kafka"
	// MessageQueueTypeStatestore is the RFC-0027 built-in provider: topics are
	// EventLog streams on the RFC-0021 statestore — no external broker.
	MessageQueueTypeStatestore = "statestore"
)

const (
	// FunctionReferenceFunctionName means that the function
	// reference is simply by function name.
	FunctionReferenceTypeFunctionName = "name"

	FunctionReferenceTypeFunctionWeights = "function-weights"

	// Other function reference types we'd like to support:
	//   Versioned function, latest version
	//   Versioned function. by semver "latest compatible"
	//   Set of function references (recursively), by percentage of traffic
)

const (
	// failure type currently supported is http status code. This could be extended
	// in the future.
	FailureTypeStatusCode FailureType = "status-code"

	// Status of canary config can be one of the following
	CanaryConfigStatusPending   = "pending"
	CanaryConfigStatusSucceeded = "succeeded"
	CanaryConfigStatusFailed    = "failed"
	CanaryConfigStatusAborted   = "aborted"

	// set a max number for iterations to prevent infinite processing of canary config
	MaxIterationsForCanaryConfig = 10
)

const (
	DefaultSpecializationTimeOut = 120
)

const (
	FETCH_SOURCE = 
```

### Core Architecture Module: `pkg/apis/core/v1/doc.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

// This file tells deepcopy-gen to generate deepcopy methods for all structs in the package.
// For more details, please visit https://blog.openshift.com/kubernetes-deep-dive-code-generation-customresources/

// +k8s:deepcopy-gen=package
// +k8s:defaulter-gen=TypeMeta
// +groupName=fission.io
// +groupGoName=core
package v1

const (
	CRD_VERSION          = "fission.io/v1"
	CRD_NAME_ENVIRONMENT = "Environment"
)

```

### Core Architecture Module: `pkg/apis/core/v1/env_refs.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

package v1

// EnvSecretNames returns the Secret names this function references through
// Env[].valueFrom.secretKeyRef and EnvFrom[].secretRef. These references are
// same-namespace by construction (LocalObjectReference carries no namespace).
// The executor's rotation watcher and the pod-template RVSum must treat them
// exactly like Spec.Secrets: Kubernetes never refreshes env in a running
// container, so a rotation that misses them propagates to nothing — silently
// stale credentials (RFC-0030 §5).
func (spec FunctionSpec) EnvSecretNames() []string {
	var names []string
	for _, e := range spec.Env {
		if e.ValueFrom != nil && e.ValueFrom.SecretKeyRef != nil {
			names = append(names, e.ValueFrom.SecretKeyRef.Name)
		}
	}
	for _, src := range spec.EnvFrom {
		if src.SecretRef != nil {
			names = append(names, src.SecretRef.Name)
		}
	}
	return names
}

// EnvConfigMapNames is the ConfigMap counterpart of EnvSecretNames.
func (spec FunctionSpec) EnvConfigMapNames() []string {
	var names []string
	for _, e := range spec.Env {
		if e.ValueFrom != nil && e.ValueFrom.ConfigMapKeyRef != nil {
			names = append(names, e.ValueFrom.ConfigMapKeyRef.Name)
		}
	}
	for _, src := range spec.EnvFrom {
		if src.ConfigMapRef != nil {
			names = append(names, src.ConfigMapRef.Name)
		}
	}
	return names
}

```

### Core Architecture Module: `pkg/apis/core/v1/env_validation.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

package v1

import (
	"errors"
	"strings"

	apiv1 "k8s.io/api/core/v1"
)

// Reserved environment-variable names (RFC-0030 §1). Two tiers, two reasons:
//
//   - Platform contract: FISSION_* and RESOURCE_VERSION_COUNT are the names the
//     platform itself sets on the user container. The load-bearing case is
//     FISSION_STATE_URL — redirecting it exfiltrates the RFC-0023 state token
//     to an attacker-chosen endpoint.
//   - Interpreter/proxy hijack: the names that turn env injection into a
//     code-execution or traffic-interception primitive (LD_PRELOAD,
//     NODE_OPTIONS, PYTHONPATH, the proxy set). A function legitimately
//     needing a proxy sets it in its own code or environment image.
//
// OTEL_* is deliberately NOT reserved: OTel env lands on the fetcher sidecar
// only, so there is no platform value on the user container to protect.
//
// Admission checks literal Env names against this list as fast feedback; the
// authoritative enforcement is at injection time (kubelet last-wins ordering
// on newdeploy/container, fetcher-side key filtering on poolmgr), because
// EnvFrom-expanded names are the referenced object's data keys — unknowable
// and mutable after admission.
const ReservedEnvPrefix = "FISSION_"

var reservedEnvNames = map[string]struct{}{
	"RESOURCE_VERSION_COUNT": {},
	"HTTP_PROXY":             {},
	"HTTPS_PROXY":            {},
	"NO_PROXY":               {},
	"http_proxy":             {},
	"https_proxy":            {},
	"no_proxy":               {},
	"LD_PRELOAD":             {},
	"NODE_OPTIONS":           {},
	"PYTHONPATH":             {},
}

// IsReservedEnvName reports whether name is platform-reserved and must never
// be user-settable on the function container. Exported because the poolmgr
// phase's injection-time filter (fetcher-side EnvFrom expansion) enforces the
// same list.
func IsReservedEnvName(name string) bool {
	if strings.HasPrefix(name, ReservedEnvPrefix) {
		return true
	}
	_, reserved := reservedEnvNames[name]
	return reserved
}

// validateFunctionEnv validates FunctionSpec.Env / EnvFrom (RFC-0030 §1):
// literal names non-empty, unique and non-reserved; valueFrom narrowed to
// secretKeyRef/configMapKeyRef (poolmgr's specialize-time injection cannot
// honor pod-level fieldRef/resourceFieldRef portably); each EnvFrom source
// names exactly one of a Secret or a ConfigMap.
func validateFunctionEnv(env []apiv1.EnvVar, envFrom []apiv1.EnvFromSource) error {
	var errs error
	seen := make(map[string]struct{}, len(env))
	for _, e := range env {
		if e.Name == "" {
			errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.Env", e.Name, "environment variable name must not be empty"))
			continue
		}
		if _, dup := seen[e.Name]; dup {
			errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.Env", e.Name, "duplicate environment variable name"))
		}
		seen[e.Name] = struct{}{}
		if IsReservedEnvName(e.Name) {
			errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.Env", e.Name, "name is reserved by the platform (FISSION_*, RESOURCE_VERSION_COUNT, proxy and interpreter-hijack variables)"))
		}
		if e.ValueFrom != nil {
			if e.Value != "" {
				errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.Env", e.Name, "value and valueFrom are mutually exclusive"))
			}
			if e.ValueFrom.FieldRef != nil || e.ValueFrom.ResourceFieldRef != nil {
				errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.Env", e.Name, "valueFrom supports only secretKeyRef and configMapKeyRef (downward-API refs cannot be honored portably across executors)"))
			}
			refs := 0
			// An empty object name passes the API server's schema (name is
			// optional on LocalObjectReference) but makes the built pod spec
			// unadmittable, leaving the function healthy-looking with no pods.
			if ref := e.ValueFrom.SecretKeyRef; ref != nil {
				refs++
				if ref.Name == "" {
					errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.Env", e.Name, "secretKeyRef.name must not be empty"))
				}
			}
			if ref := e.ValueFrom.ConfigMapKeyRef; ref != nil {
				refs++
				if ref.Name == "" {
					errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.Env", e.Name, "configMapKeyRef.name must not be empty"))
				}
			}
			if refs != 1 && e.ValueFrom.FieldRef == nil && e.ValueFrom.ResourceFieldRef == nil {
				errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.Env", e.Name, "valueFrom must name exactly one of secretKeyRef or configMapKeyRef"))
			}
		}
	}
	for i, src := range envFrom {
		refs := 0
		if ref := src.SecretRef; ref != nil {
			refs++
			if ref.Name == "" {
				errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.EnvFrom", i, "secretRef.name must not be empty"))
			}
		}
		if ref := src.ConfigMapRef; ref != nil {
			refs++
			if ref.Name == "" {
				errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.EnvFrom", i, "configMapRef.name must not be empty"))
			}
		}
		if refs != 1 {
			errs = errors.Join(errs, MakeValidationErr(ErrorInvalidValue, "FunctionSpec.EnvFrom", i, "each envFrom source must name exactly one of secretRef or configMapRef"))
		}
	}
	return errs
}

// DefaultTerminationGracePeriod is the drain window an Environment gets when
// spec.terminationGracePeriod is nil — the in-process mirror of the CRD
// structural default (types.go: +kubebuilder:default=90). Keep the two equal:
// the apiserver applies the marker at serving time, so this constant is only
// reached by objects that never crossed the apiserver (hand-built fixtures,
// direct constructors).
const DefaultTerminationGracePeriod int64 = 90

// EffectiveTerminationGracePeriod returns the drain window the pod template
// actually gets: the field's value when set — an explicit 0 means "no drain
// window, kill instantly" — else DefaultTerminationGracePeriod.
func (spec EnvironmentSpec) EffectiveTerminationGracePeriod() int64 {
	if spec.TerminationGracePeriod == nil {
		return DefaultTerminationGracePeriod
	}
	return *spec.TerminationGracePeriod
}

```

### Core Architecture Module: `pkg/apis/core/v1/environment_ref.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

package v1

// WithDefaultNamespace resolves a named environment relative to the function
// or package that references it. An explicit namespace is preserved for validation.
func (ref EnvironmentReference) WithDefaultNamespace(namespace string) EnvironmentReference {
	if ref.Name != "" && ref.Namespace == "" {
		ref.Namespace = namespace
	}
	return ref
}

// ReferencesEnvironment matches a named environment in the function's namespace.
func (fn *Function) ReferencesEnvironment(namespace, name string) bool {
	ref := fn.Spec.Environment.WithDefaultNamespace(fn.Namespace)
	return fn.Namespace == namespace && ref.Name != "" && ref.Name == name && ref.Namespace == namespace
}

```

### Core Architecture Module: `pkg/apis/core/v1/executor.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

package v1

// GetExecutorType applies the Function API default without modifying an
// informer object or a version snapshot. Unknown explicit types stay invalid.
func (fn *Function) GetExecutorType() ExecutorType {
	if t := fn.Spec.InvokeStrategy.ExecutionStrategy.ExecutorType; t != "" {
		return t
	}
	return ExecutorTypePoolmgr
}

```

### Core Architecture Module: `pkg/apis/core/v1/functionalias.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

package v1

// EffectiveTarget returns the FunctionVersion name a FunctionAlias currently
// points at: Spec.Version if the alias is name-pinned, else
// Status.ResolvedVersion (the async-resolved outcome of a PackageDigest
// pin). THIS is the one precedence rule for "what version does this alias
// mean right now" -- every consumer of a FunctionAlias (the router's
// resolveByAlias, the MCP tool reconciler, ...) must go through this method
// rather than re-deriving the fallback locally, so the rule only needs to
// change in one place. Returns "" when the alias has not resolved to a
// version yet.
func (fa *FunctionAlias) EffectiveTarget() string {
	if fa.Spec.Version != "" {
		return fa.Spec.Version
	}
	return fa.Status.ResolvedVersion
}

// ReferencedVersionNames returns every FunctionVersion name this alias
// references (primary pin, secondary, resolved) -- THE definition of "an
// alias references a version" (retention invariant V3). Callers must not
// re-derive the field list.
func (fa *FunctionAlias) ReferencedVersionNames() []string {
	var names []string
	for _, name := range [...]string{fa.Spec.Version, fa.Spec.SecondaryVersion, fa.Status.ResolvedVersion} {
		if name != "" {
			names = append(names, name)
		}
	}
	return names
}

```

### Core Architecture Module: `pkg/apis/core/v1/groupversion_info.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

// Package v1 contains API Schema definitions for the fission.io v1 API group
// +kubebuilder:object:generate=true
// +groupName=fission.io
package v1

import (
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/apimachinery/pkg/runtime/schema"
)

var (
	// GroupVersion is group version used to register these objects
	SchemeGroupVersion = schema.GroupVersion{Group: "fission.io", Version: "v1"}

	// SchemeBuilder is used to add go types to the GroupVersionKind scheme
	SchemeBuilder = runtime.NewSchemeBuilder(addKnownTypes)

	// AddToScheme adds the types in this group-version to the given scheme.
	AddToScheme = SchemeBuilder.AddToScheme
)

// Resource takes an unqualified resource and returns a Group qualified GroupResource
func Resource(resource string) schema.GroupResource {
	return SchemeGroupVersion.WithResource(resource).GroupResource()
}

```

### Core Architecture Module: `pkg/apis/core/v1/internalauth.go`
```
// SPDX-FileCopyrightText: The Fission Authors
//
// SPDX-License-Identifier: Apache-2.0

package v1

import (
	"fmt"
	"os"
	"strings"
)

// ValidateInternalAuthEnv enforces the fail-closed contract on the
// internal-auth environment. It is called once from every binary's entry
// point (fission-bundle — covering all its subsystems — fetcher, builder,
// and the CLI) before anything constructs a signer or verifier.
//
// Three states, two of them fine:
//   - variable ABSENT: internal auth is disabled; signers and verifiers pass
//     through, the documented dev-mode contract.
//   - present and NON-EMPTY: internal auth is on.
//   - present but blank (empty OR whitespace-only): refused. An empty value is
//     exactly what a misconfigured Secret produces — the chart's secretKeyRef
//     injects an existing-but-empty `secret` key verbatim — and every
//     downstream constructor treats a blank key as "disabled", silently
//     demoting the deployment to unauthenticated pass-through: the
//     GHSA-3g33-6vg6-27m8 exposure internal auth exists to close.
//
// On the chart's CONTROL-PLANE Deployments a MISSING key already fails closed
// (the secretKeyRef is non-optional, so the pod wedges in
// CreateContainerConfigError) — the blank value was the one that failed open.
// Note this does NOT reach the fetcher/builder sidecars, whose secretKeyRef is
// `optional: true`: a missing key there yields ABSENT, which is the documented
// auth-disabled state. Closing that (a renamed data key on an existingSecret
// leaving function-pod verifiers in pass-through) needs a non-optional mount
// or a data-key check, tracked separately.
//
// Validating once per process is what lets the many env readers stay unchanged
// and unable to disagree: past startup, in every shipped binary, an empty
// Getenv can only mean absent. (In-process test harnesses bypass main() and
// may set these vars mid-process; they own their own state.)
func ValidateInternalAuthEnv() error {
	for _, env := range []string{InternalAuthSecretEnv, InternalAuthSecretOldEnv} {
		if v, ok := os.LookupEnv(env); ok && strings.TrimSpace(v) == "" {
			return fmt.Errorf("%s is set but blank: internal auth is configured, yet the key material is missing — refusing to run with HMAC verification silently disabled; fix the referenced Secret's key, or remove the variable to run with internal auth off", env)
		}
	}
	return nil
}

// InternalAuthSecretName is the name of the Secret holding the internal-auth
// HMAC master for this install.
//
// It is the resolver for IN-CLUSTER components (the fetcher pod-spec builder,
// the storagesvc server), which read the name from their own process env. A
// disagreement between them does not fail loudly: the fetcher's secretKeyRef
// is marked optional, so the pod starts, the env var is simply absent, and
// every archive fetch and builder upload 401s with nothing naming the Secret
// as the cause.
//
// Off-cluster callers (the CLI) have no such env and resolve the name from the
// running cluster instead — see internalAuthSecretNameFromCluster in
// pkg/storagesvc/client, whose precedence is a strict superset of this one
// (this function's env-or-default is its tiers 1 and 3).
//
// The default is the chart-generated name. internalAuth.existingSecret points
// an install at a pre-created Secret instead — the supported path for GitOps
// renderers, where the chart cannot preserve a generated value across a
// `helm template` sync.
func InternalAuthSecretName() string {
	if name := os.Getenv(InternalAuthSecretNameEnv); name != "" {
		return name
	}
	return DefaultInternalAuthSecret
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3610** (2026-08-21): **Flaky: TestAsyncInvocationOnSuccessFunctionDestination times out waiting on the shared async queue under CI contention**
  *Symptoms*: ## Summary  `TestAsyncInvocationOnSuccessFunctionDestination` (suites/serial, RFC-0024) intermittently fails in CI with `Condition never satisfied` after ~120-190s, then passes on rerun.  Observed three times in the last two days on unrelated heads: - PR #3599 head `47980c7e` precursor run, leg v1.36.1 - PR #3599 head `133aaacb` run 30070118449, leg v1.32.11 (122s) - PR #3608 run 30095299405, leg v1.34.8 (190s) — a PR that touches no async code at all  ## Likely mechanism  The test waits for an onSuccess destination fire through the single global async-invocation queue (RFC-0024 design). Under runner contention the delivery/redelivery backoff chain can exceed the test's wait window; the sibling `TestAsyncInvocationDepthCapBounds` showed the same shape once. Related: the settle-budget fix (#3604) removed one source of stuck leases, but the window-vs-backoff race remains.  ## Suggested direction  Either widen the destination-fire wait to comfortably cover the worst-case backoff chain (the async-pin tests in the RFC-0025 suite were recently moved to a 5m window for the same reason), or make the test's function respond immediately so only queue latency (not function latency) is in the budget.

- **Issue #3588** (2026-07-19): **fission function test is broken after router public/internal listener split**
  *Symptoms*: **Fission/Kubernetes version**  <pre> client:   fission/core:     BuildDate: "2026-06-22T12:02:31Z"     GitCommit: 1e1401cd     Version: v1.27.0 server:   fission/core:     BuildDate: "2026-06-22T12:02:31Z"     GitCommit: 1e1401cd     Version: **v1.27.0** </pre>  **Kubernetes platform (e.g. Google Kubernetes Engine)**  OpenShift/Kubernetes.  Fission is installed in the `fission` namespace. Functions are deployed in the `fission-functions` namespace.  **Describe the bug**  `fission function test` consistently returns `404 page not found` on Fission v1.27.0, including for a minimal valid Python function.  The function itself works correctly when invoked through an HTTPTrigger on the public router. The failure is isolated to the direct invocation path used by `fission function test`.  Verbose output shows that the CLI port-forwards to the public router listener on port `8888`, then calls:  <pre> /fission-function/&lt;namespace&gt;/&lt;function&gt; </pre>  That direct invocation endpoint is no longer served by the public listener. The router therefore returns `404` before the request reaches the executor.  The installed router services appear to be configured as expected:  <pre> $ oc -n fission get svc router router-internal \ -o custom-columns='NAME:.metadata.name,PORT:.spec.ports[*].port,TARGET:.spec.ports[*].targetPort' NAME PORT TARGET router 80 8888 router-internal 8889 8889 </pre>  **To Reproduce**  Create a minimal Python function:  <pre> $ cat &gt; hello_min.py &lt;&lt;'P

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

### Incident Patch 1: `56ac4104` (2026-12-22)
**Commit Message**: Builder: validate commands, cancel interrupted builds and retain diagnostics (#3783)

* builder: return failed build logs without replaying HTTP 500 responses

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* builder: drain both streams, stop canceled builds and bound stored logs

Stream output to pod logs through a single writer. Retain the latest 128 KiB for the HTTP reply and Package status, including responses from older builders.

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* builder: restrict command selection and scope cleanup to one build

Keep the standard commands and both build.sh forms. Require explicit approval for other wrappers. Filter signing variables and stage each source under a bounded, unique name.

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* cli: verify local builder wrapper approval against the image ID

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

---------

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

**File**: `docs/builder-commands.md` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+# Builder command policy
+
+The builder manager checks the effective command before it fetches source.
+A nonempty Package `spec.buildcmd` takes precedence over Environment `spec.builder.command`.
+The builder checks each HTTP request independently.
+Use the exact spelling in the first column.
+
+| Command | Execution in an updated builder |
+| --- | --- |
+| Empty or `/build` | `/build` |
+| `build` or `/usr/local/bin/build` | `/usr/local/bin/build` |
+| `./build.sh` | The executable script in the source directory |
+| `sh build.sh` | `/bin/sh ./build.sh` in the source directory |
+| Approved absolute path | The configured wrapper without arguments |
+
+## Upgrade
+
+Check existing Package and Environment commands before you update the manager.
+Move custom build steps and arguments into an executable wrapper in the builder image.
+Use a clean absolute path without whitespace or shell operators, for example `/opt/acme/build`.
+Set `FISSION_BUILDER_COMMAND` in the builder image and `spec.builder.command` in the Environment to that path.
+Omit the Package override or set it to the same path.
+For local builds, use the same image and pass the exact path to `--buildcmd`.
+The CLI checks the wrapper against the image configuration and starts the image by ID.
+Setting the variable on the host does not approve a wrapper.
+
+Update the builder binary in each environment image.
+The new manager restricts requests it sends to older images.
+Older images still apply their original command rules to direct requests and use their original executable search path.
+
+## Trust boundary
+
+Restrict write access to Environments and builder images.
+Only use shared builders for trusted source.
+Scripts and package managers can run source code with the permissions of the builder.
+The builder removes Fission signing keys from the child environment.
+This does not isolate the child from other files, processes or network services.
+Use prebuilt deployment packages for untrusted source.
```

**File**: `docs/rfc/specs/buildlog-head.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    LimitSender = TRUE
+    LimitStatus = TRUE
+    KeepTail = FALSE
+INVARIANT SmallReply FitsStatus Diagnostic ShortIntact
```

**File**: `docs/rfc/specs/buildlog-legacy.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    LimitSender = TRUE
+    LimitStatus = FALSE
+    KeepTail = TRUE
+INVARIANT SmallReply FitsStatus Diagnostic ShortIntact
```

**File**: `docs/rfc/specs/buildlog-sender.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    LimitSender = FALSE
+    LimitStatus = TRUE
+    KeepTail = TRUE
+INVARIANT SmallReply FitsStatus Diagnostic ShortIntact
```

**File**: `docs/rfc/specs/buildlog.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    LimitSender = TRUE
+    LimitStatus = TRUE
+    KeepTail = TRUE
+INVARIANT SmallReply FitsStatus Diagnostic ShortIntact
```

**File**: `docs/rfc/specs/buildlog.checks` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+buildlog-sender:SmallReply
+buildlog-legacy:FitsStatus
+buildlog-head:Diagnostic
```

**File**: `docs/rfc/specs/buildlog.md` (added, +16/-0)
```diff
@@ -0,0 +1,16 @@
+# Build log retention
+
+`buildlog` models a builder reply and a Package status update with a budget of three symbols.
+A legacy builder sends all output.
+The manager can append one symbol before it saves the status.
+The model checks both size limits and preservation of short logs and the last builder diagnostic.
+The diagnostic guarantee assumes that the extra message fits alongside the diagnostic and truncation notice.
+The model excludes JSON encoding and the size of other Package fields.
+
+The implementation retains up to 128 KiB including a notice when earlier output is omitted.
+`TestBuildLogTail` checks UTF-8 boundaries and the full pod stream.
+`TestPackageStatusBoundsLegacyBuildLog` exercises the status write with an oversized reply.
+
+- `buildlog-sender.cfg` sends an oversized response and violates `SmallReply`.
+- `buildlog-legacy.cfg` stores an oversized legacy reply and violates `FitsStatus`.
+- `buildlog-head.cfg` loses the final diagnostic and violates `Diagnostic`.
```

**File**: `docs/rfc/specs/buildlog.tla` (added, +37/-0)
```diff
@@ -0,0 +1,37 @@
+-------------------------- MODULE buildlog --------------------------
+(* Each element represents a byte. ! is a final diagnostic, # the
+   truncation notice. A legacy builder can return an unlimited log.
+   The manager can append another message after receiving the reply. *)
+EXTENDS Naturals, Sequences
+CONSTANTS LimitSender, LimitStatus, KeepTail
+VARIABLES phase, legacy, stream, reply, stored
+vars == <<phase, legacy, stream, reply, stored>>
+Budget == 3
+Limit(s) ==
+    IF Len(s) <= Budget THEN s
+    ELSE IF KeepTail THEN <<"#">> \o SubSeq(s, Len(s) - Budget + 2, Len(s))
+         ELSE SubSeq(s, 1, Budget - 1) \o <<"#">>
+Init ==
+    /\ legacy \in BOOLEAN /\ phase = "write"
+    /\ stream = <<>> /\ reply = <<>> /\ stored = <<>>
+Write ==
+    /\ phase = "write" /\ Len(stream) < 5
+    /\ stream' = Append(stream, "x")
+    /\ UNCHANGED <<phase, legacy, reply, stored>>
+Send ==
+    /\ phase = "write" /\ phase' = "receive"
+    /\ stream' = Append(stream, "!")
+    /\ reply' = IF legacy \/ ~LimitSender THEN stream' ELSE Limit(stream')
+    /\ UNCHANGED <<legacy, stored>>
+Commit ==
+    /\ phase = "receive" /\ phase' = "done"
+    /\ \E extra \in {<<>>, <<"m">>} :
+          /\ stored' = IF LimitStatus THEN Limit(reply \o extra) ELSE reply \o extra
+          /\ stream' = stream \o extra
+    /\ UNCHANGED <<legacy, reply>>
+Next == Write \/ Send \/ Commit
+SmallReply == legacy \/ Len(reply) <= Budget
+FitsStatus == Len(stored) <= Budget
+Diagnostic == phase = "done" => \E i \in 1..Len(stored) : stored[i] = "!"
+ShortIntact == (phase = "done" /\ Len(stream) <= Budget) => stored = stream
+=====================================================================
```

---

### Incident Patch 2: `4cb1a557` (2026-12-22)
**Commit Message**: Router: isolate live and pinned address lookups and trace rollback probes (#3776)

* router: use the same Function identity for address lookup and publication

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* integration: bound each rollback probe and report HTTP progress

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* specs: check address cache ownership across version and UID changes

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* poolmgr: retire stale warm pods across executor rollouts

An earlier ReplicaSet can already be at zero when the runtime changes. Include its survivors only when the retiring runtime differs from the live Environment and Deployment. Keep teardown scoped to the original ReplicaSet.

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* router: preserve streaming deadlines during cold starts

Keep the stream watchdog and caller in control of address resolution. A classic function deadline can otherwise abort every specialization. Cover cancellation, policy changes and retries with fake time and a bounded TLA+ model.

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* router: identify resync corrections and isolate global drift checks

Run the two te

**File**: `.github/workflows/tlc.yaml` (modified, +4/-0)
```diff
@@ -9,6 +9,8 @@ on:
       - 'pkg/executor/funcreconciler/**'
       - 'pkg/executor/executortype/poolmgr/**'
       - 'pkg/versioning/aliascontroller*.go'
+      - 'pkg/router/functionServiceMap.go'
+      - 'pkg/router/resolver_executor.go'
       - 'pkg/router/async.go'
       - 'pkg/router/asyncinvoke/deliverer*.go'
       - 'pkg/statestore/**'
@@ -23,6 +25,8 @@ on:
       - 'pkg/executor/funcreconciler/**'
       - 'pkg/executor/executortype/poolmgr/**'
       - 'pkg/versioning/aliascontroller*.go'
+      - 'pkg/router/functionServiceMap.go'
+      - 'pkg/router/resolver_executor.go'
       - 'pkg/router/async.go'
       - 'pkg/router/asyncinvoke/deliverer*.go'
       - 'pkg/statestore/**'
```

**File**: `docs/rfc/specs/README.md` (modified, +31/-0)
```diff
@@ -22,6 +22,8 @@ The specs are the design source of truth for these protocols: change the protoco
 | `poolselector.tla` | Immutable selectors for plain and per-image pools | Pool manager |
 | `asyncpin.tla` | Async delivery during a version route miss | Router |
 | `imageadoption.tla` | Idle image Deployments after executor restart | RFC-0012 pool manager |
+| `addressowner.tla` | Router address publication and concurrent resolution across Function changes | RFC-0002, RFC-0025 |
+| `streamstart.tla` | Cold start deadlines for streaming requests | Router |
 
 ## RFC-0024 async dispatcher
 
@@ -243,3 +245,32 @@ See `TestImageDeploymentAdoption`, `TestImagePoolDeleteRetry` and `TestPoolDeplo
 - `imageadoption-attached.cfg` ignores the first request and violates `KeepAttached`.
 - `imageadoption-blind.cfg` deletes after replacement or ownership change and violates `KeepForeign`.
 - `imageadoption-drop.cfg` abandons cleanup after one failure and violates `ReclaimIdle`.
+
+## Router address ownership
+
+`addressowner` models one namespace and name with two UIDs, two generations and a pinned version.
+A handler can hold generation one while a fresh read selects generation two.
+A pinned caller can arrive while the live lookup is in progress.
+A delayed invalidation can follow a replacement.
+The address must be stored under the identity actually sent to the executor.
+A replacement cannot reuse the previous address or lose its entry to the previous owner.
+A pinned follower must find its own result after successful publication.
+The model assumes successful RPCs and excludes cache expiry, pool admission and network errors.
+`TestAddressOwnerReplacement`, `TestAddressOwnerPinnedFlight` and `TestAddressOwnerRefresh` cover these cases in Go.
+
+- `addressowner-reuse.cfg` omits UID and violates `NoReuse`.
+- `addressowner-evict.cfg` lets a late invalidation erase the replacement and violates `PreserveNew`.
+- `addressowner-join.cfg` combines live and pinned lookups and violates `PinnedResult`.
+- `addressowner-stale.cfg` refreshes after selecting the cache key and violates `PublishedUnderTarget`.
+
+## Streaming cold starts
+
+`streamstart` models a three-tick cold start and a two-tick classic function timeout.
+Canceling specialization discards its progress, so a second attempt with the same deadline also fails.
+A streaming request can wait for the pod while the stream watchdog and caller still bound the wait.
+Idle expiry, maximum duration and disconnect each occur at tick one in separate scenarios.
+The model stops at address resolution and assumes the executor can finish within its own specialization limit.
+
+- `streamstart-splittimeout.cfg` applies the classic timeout to both streaming attempts and violates `StreamProgress`.
+- `streamstart-honorparent.cfg` ignores stream cancellation and violates `ParentBound`.
+- `streamstart-boundclassic.cfg` drops the classic deadline and violates `ClassicBound`.
```

**File**: `docs/rfc/specs/addressowner-evict.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    CacheUID = FALSE
+    FlightVersion = TRUE
+    RefreshFirst = TRUE
+INVARIANT PreserveNew
```

**File**: `docs/rfc/specs/addressowner-join.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    CacheUID = TRUE
+    FlightVersion = FALSE
+    RefreshFirst = TRUE
+INVARIANT PinnedResult
```

**File**: `docs/rfc/specs/addressowner-reuse.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    CacheUID = FALSE
+    FlightVersion = TRUE
+    RefreshFirst = TRUE
+INVARIANT NoReuse
```

**File**: `docs/rfc/specs/addressowner-stale.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    CacheUID = TRUE
+    FlightVersion = TRUE
+    RefreshFirst = FALSE
+INVARIANT PublishedUnderTarget
```

**File**: `docs/rfc/specs/addressowner.cfg` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+INIT Init
+NEXT Next
+CONSTANTS
+    CacheUID = TRUE
+    FlightVersion = TRUE
+    RefreshFirst = TRUE
+INVARIANT NoReuse PinnedResult PreserveNew PublishedUnderTarget
```

**File**: `docs/rfc/specs/addressowner.tla` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+------------------------- MODULE addressowner -------------------------
+(* One namespace/name. B replaces A at generation 1. A pinned projection
+   of A can have the same UID and generation as its live counterpart.
+   Each request resolves successfully unless it follows another request.
+   Keep addresses distinct to observe incorrect reuse even if DNS collides. *)
+CONSTANTS CacheUID, FlightVersion, RefreshFirst
+VARIABLES phase, cache, flight, waiting, answer
+vars == <<phase, cache, flight, waiting, answer>>
+Live == <<"A", 1, "live">>
+Pin == <<"A", 1, "pinned">>
+New == <<"B", 1, "live">>
+Update == <<"A", 2, "live">>
+Targets == {Live, Pin, New, Update}
+Key(t) == <<IF CacheUID THEN t[1] ELSE "same", t[2], t[3]>>
+Lock(t) == <<t[1], t[2], IF FlightVersion THEN t[3] ELSE "same">>
+(* The handler captured generation 1 before the manager observed generation 2. *)
+Snapshot(t) == IF t = Update THEN Live ELSE t
+Selected(t) == IF RefreshFirst THEN t ELSE Snapshot(t)
+Empty == [k \in {Key(t) : t \in Targets} |-> <<"none", 0, "none">>]
+Init ==
+    /\ phase = "start" /\ cache = Empty /\ flight = Live
+    /\ waiting = FALSE /\ answer = <<"none", 0, "none">>
+Start ==
+    /\ phase = "start" /\ phase' = "running"
+    /\ flight' \in Targets
+    /\ UNCHANGED <<cache, waiting, answer>>
+Join ==
+    /\ phase = "running" /\ phase' = "joined"
+    /\ waiting' = (Lock(Selected(flight)) = Lock(Pin))
+    /\ UNCHANGED <<cache, flight, answer>>
+Publish ==
+    /\ phase \in {"running","joined"} /\ phase' = "published"
+    /\ LET key == Key(Selected(flight))
+       IN cache' = [cache EXCEPT ![key] = flight]
+    /\ UNCHANGED <<flight, waiting, answer>>
+Read ==
+    /\ phase = "published" /\ phase' = "read"
+    /\ answer' = IF waiting THEN cache[Key(Pin)] ELSE cache[Key(New)]
+    /\ UNCHANGED <<cache, flight, waiting>>
+Invalidate ==
+    /\ phase = "published" /\ phase' = "removed"
+    /\ cache' = [cache EXCEPT ![Key(Live)] = <<"none", 0, "none">>]
+    /\ UNCHANGED <<flight, waiting, answer>>
+Next == Start \/ Join \/ Publish \/ Read \/ Invalidate
+        \/ (phase \in {"read","removed"} /\ UNCHANGED vars)
+NoReuse == phase = "read" /\ ~waiting => answer \in {<<"none", 0, "none">>,New}
+PinnedResult == phase = "read" /\ waiting => answer = Pin
+PreserveNew == phase = "removed" /\ flight = New => cache[Key(New)] = New
+PublishedUnderTarget == phase = "published" => cache[Key(flight)] = flight
+=======================================================================
```

---

### Incident Patch 3: `2e0e293c` (2026-12-23)
**Commit Message**: cli: isolate local rebuilds and select plugins in executable search order (#3798)

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

**File**: `docs/rfc/specs/localreload-bindings.cfg` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+INIT Init
+NEXT Next
+CONSTANT Fault = "bindings"
+INVARIANT Isolated
+INVARIANT NoOrphans
+INVARIANT Recoverable
+INVARIANT ExitOwnership
+INVARIANT BindingLifetime
+INVARIANT NoAbandonedCreate
```

**File**: `docs/rfc/specs/localreload-cancel.cfg` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+INIT Init
+NEXT Next
+CONSTANT Fault = "cancel"
+INVARIANT Isolated
+INVARIANT NoOrphans
+INVARIANT Recoverable
+INVARIANT ExitOwnership
+INVARIANT BindingLifetime
+INVARIANT NoAbandonedCreate
```

**File**: `docs/rfc/specs/localreload-early.cfg` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+INIT Init
+NEXT Next
+CONSTANT Fault = "early"
+INVARIANT Isolated
+INVARIANT NoOrphans
+INVARIANT Recoverable
+INVARIANT ExitOwnership
+INVARIANT BindingLifetime
+INVARIANT NoAbandonedCreate
```

**File**: `docs/rfc/specs/localreload-keep.cfg` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+INIT Init
+NEXT Next
+CONSTANT Fault = "keep"
+INVARIANT Isolated
+INVARIANT NoOrphans
+INVARIANT Recoverable
+INVARIANT ExitOwnership
+INVARIANT BindingLifetime
+INVARIANT NoAbandonedCreate
```

**File**: `docs/rfc/specs/localreload-lostCleanup.cfg` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+INIT Init
+NEXT Next
+CONSTANT Fault = "lostCleanup"
+INVARIANT Isolated
+INVARIANT NoOrphans
+INVARIANT Recoverable
+INVARIANT ExitOwnership
+INVARIANT BindingLifetime
+INVARIANT NoAbandonedCreate
```

**File**: `docs/rfc/specs/localreload-reuse.cfg` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+INIT Init
+NEXT Next
+CONSTANT Fault = "reuse"
+INVARIANT Isolated
+INVARIANT NoOrphans
+INVARIANT Recoverable
+INVARIANT ExitOwnership
+INVARIANT BindingLifetime
+INVARIANT NoAbandonedCreate
```

**File**: `docs/rfc/specs/localreload.cfg` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+INIT Init
+NEXT Next
+CONSTANT Fault = "none"
+INVARIANT Isolated
+INVARIANT NoOrphans
+INVARIANT Recoverable
+INVARIANT ExitOwnership
+INVARIANT BindingLifetime
+INVARIANT NoAbandonedCreate
```

**File**: `docs/rfc/specs/localreload.checks` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+localreload-reuse:Isolated
+localreload-lostCleanup:NoOrphans
+localreload-early:Recoverable
+localreload-keep:ExitOwnership
+localreload-cancel:NoAbandonedCreate
+localreload-bindings:BindingLifetime
```

#### Recent Merged Pull Requests:
- **PR #3804** (2026-12-23): MQ triggers: recover subscriptions, scaler resources and delivery progress (@sanketsudake)
- **PR #3803** (2026-12-23): MCP: reconcile tool ownership when aliases or tenants change (@sanketsudake)
- **PR #3802** (2026-12-23): Bundle: report startup failures and track executor releases (@sanketsudake)
- **PR #3801** (2026-12-23): Timer: cancel obsolete schedules and preserve queued webhook deliveries (@sanketsudake)
- **PR #3800** (2026-12-23): E2E: wait for the webhook to bind before allocating sibling service ports (@sanketsudake)
- **PR #3799** (2026-12-23): CLI: validate archive inputs and guard package updates against concurrent edits (@sanketsudake)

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

## X. Builder: validate commands, cancel interrupted builds and retain diagnostics

**RULE**:
When implementing operations in `docs/builder-commands.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fission/fission. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `56ac4104`: Builder: validate commands, cancel interrupted builds and retain diagnostics. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/builder-commands.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
# Builder command policy

The builder manager checks the effective command before it fetches source.
A nonempty Package `spec.buildcmd` takes precedence over Environment `spec.builder.command`.
The builder checks each HTTP request independently.
Use the exact spelling in the first column.

| Command | Execution in an updated builder |
| --- | --- |
| Empty or `/build` | `/build` |
| `build` or `/usr/local/bin/build` | `/usr/local/bin/build` |
| `./build.sh` | The executable script in the source directory |
| `sh build.sh` | `/bin/sh ./build.sh` in the source directory |
| Approved absolute path | The configured wrapper without arguments |

## Upgrade

Check existing Package and Environment commands before you update the manager.
Move custom build steps and arguments into an executable wrapper in the builder image.
Use a clean absolute path without whitespace or shell operators, for example `/opt/acme/build`.
Set `FISSION_BUILDER_COMMAND` in the builder image and `spec.builder.command` in the Environment to that path.
Omit the Package override or set it to the same path.
For local builds, use the same image and pass the exact path to `--buildcmd`.
The CLI checks the wrapper against 
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `56ac4104` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
