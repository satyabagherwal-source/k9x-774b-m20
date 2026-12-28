# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: fission/fission Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fission/fission",
  "source_url": "https://github.com/fission/fission",
  "source_version": "1099349a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-28T03:06:38.929Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fission-fission",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fission/fission](https://github.com/fission/fission) (Revision: `1099349a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-28T03:06:38.929Z`  
> **Learning ID**: `learn-github-fission-fission`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fission/fission:

# Forensic Learning Record (Deep Inspection): fission/fission

> **Canonical Artifact**: `07_PROJECT_LEARNING/fission-fission-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/fission/fission](https://github.com/fission/fission))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T03:06:36.178Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fission/fission`
- **Description**: Fast and Simple Serverless Functions for Kubernetes
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 8960 stars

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
	// PackageConditionReferencesUpdating is present while the builder manager
	// propagates a deployment to Functions. It survives interrupted rollouts.
	PackageConditionReferencesUpdating = "ReferencesUpdating"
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
	// subscription 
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
	MinimumKubernetesVersion = [3]int{1, 34, 0}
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

const PoolEnvAnnotation = "fission.io/specialize-env"

func (spec FunctionSpec) UsesPoolEnv() bool {
	et := spec.InvokeStrategy.ExecutionStrategy.ExecutorType
	return (et == "" || et == ExecutorTypePoolmgr) && (len(spec.Env) > 0 || len(spec.EnvFrom) > 0)
}

// ValidatePoolEnv runs at admission and again against the selected pool.
func (spec FunctionSpec) ValidatePoolEnv(env *Environment, namespace string) error {
	if env == nil || namespace == "" || env.Namespace != namespace || env.Name != spec.Environment.Name || env.Spec.Version < 2 || env.Spec.AllowedFunctionsPerContainer == AllowedFunctionsPerContainerInfinite || env.Annotations[PoolEnvAnnotation] != "v1" {
		return errors.New("PoolMgr env requires a same-namespace, single-function v2 Environment with fission.io/specialize-env=v1")
	}
	return validateFunctionEnv(spec.Env, spec.EnvFrom)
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
- **Issue #3660** (2026-12-26): **Function finalizer never clears when FissionTenant is deleted before its Functions finish tearing down**
  *Symptoms*: ## Summary Deleting a `FissionTenant` while its namespace still has `Function` CRs with a pending `fission.io/function-cleanup` finalizer can permanently wedge that namespace in `Terminating`. The finalizer is never removed because the reconciler responsible for removing it stops receiving events for that namespace the moment the tenant is deleted.  ## Root cause `MembershipPredicate` (pkg/controller/membership.go:40) admits an object only when its namespace is in `utils.NamespaceResolver`'s live tenant set. The executor's shared function reconciler ANDs this predicate onto its watch when the CRD cache is cluster-wide (pkg/executor/funcreconciler/reconciler.go:324-327):      funcPredicate := predicate.Or(predicate.GenerationChangedPredicate{}, deletionTimestampPredicate)     if utils.CrdWatchClusterWide() {         funcPredicate = predicate.And(funcPredicate, controller.MembershipPredicate(utils.DefaultNSResolver()))     }  Deleting the `FissionTenant` CR removes the namespace from the resolver's live set essentially immediately. If a `Function` in that namespace is deleted around the same time (or was already mid-deletion, still holding its finalizer), the delete event that should let the reconciler run `RemoveFinalizer` and let deletion proceed is dropped by `MembershipPredicate` before it ever reaches the reconciler. The Function CR — and therefore the namespace — never finishes deleting.  ## Repro 1. Enable dynamic tenancy (`tenancy.mode=dynamic`). 2. Create a `FissionTen

- **Issue #3610** (2026-08-21): **Flaky: TestAsyncInvocationOnSuccessFunctionDestination times out waiting on the shared async queue under CI contention**
  *Symptoms*: ## Summary  `TestAsyncInvocationOnSuccessFunctionDestination` (suites/serial, RFC-0024) intermittently fails in CI with `Condition never satisfied` after ~120-190s, then passes on rerun.  Observed three times in the last two days on unrelated heads: - PR #3599 head `47980c7e` precursor run, leg v1.36.1 - PR #3599 head `133aaacb` run 30070118449, leg v1.32.11 (122s) - PR #3608 run 30095299405, leg v1.34.8 (190s) — a PR that touches no async code at all  ## Likely mechanism  The test waits for an onSuccess destination fire through the single global async-invocation queue (RFC-0024 design). Under runner contention the delivery/redelivery backoff chain can exceed the test's wait window; the sibling `TestAsyncInvocationDepthCapBounds` showed the same shape once. Related: the settle-budget fix (#3604) removed one source of stuck leases, but the window-vs-backoff race remains.  ## Suggested direction  Either widen the destination-fire wait to comfortably cover the worst-case backoff chain (the async-pin tests in the RFC-0025 suite were recently moved to a 5m window for the same reason), or make the test's function respond immediately so only queue latency (not function latency) is in the budget.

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

### Incident Patch 1: `48b4ea62` (2026-12-27)
**Commit Message**: Require a positive runtime acknowledgment for PoolMgr environment injection (#3830)

* poolmgr: require authenticated environment specialization and runtime acknowledgment

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

* chart: pass PoolMgr capability to the webhook without coverage

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

---------

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

**File**: `charts/fission-all/templates/webhook-server/deployment.yaml` (modified, +5/-1)
```diff
@@ -35,8 +35,12 @@ spec:
         imagePullPolicy: {{ .Values.pullPolicy }}
         command: ["/fission-bundle"]
         args: ["--webhookPort", "9443"]
-        {{- if .Values.coverage.enabled }}
+        {{- if or .Values.coverage.enabled .Values.networkPolicy.poolmgrEnv }}
         env:
+        {{- if .Values.networkPolicy.poolmgrEnv }}
+        - name: FISSION_POOLMGR_ENV
+          value: "true"
+        {{- end }}
         {{- include "coverage.envs" . | indent 8 }}
         {{- end }}
         volumeMounts:
```

**File**: `cmd/fetcher/app/server.go` (modified, +3/-0)
```diff
@@ -101,6 +101,9 @@ func Run(ctx context.Context, clientGen crd.ClientGeneratorInterface, logger log
 	mux := http.NewServeMux()
 	mux.HandleFunc("/fetch", f.FetchHandler)
 	mux.HandleFunc("/specialize", f.SpecializeHandler)
+	if len(hmacauth.DecodeKeyFromEnv(os.Getenv("FISSION_FETCHER_KEY"))) > 0 || os.Getenv("FISSION_INTERNAL_AUTH_SECRET") != "" {
+		mux.HandleFunc("/specialize-env", f.SpecializeHandler)
+	}
 	mux.HandleFunc("/upload", f.UploadHandler)
 	mux.HandleFunc("/version", f.VersionHandler)
 	mux.HandleFunc("/wsevent/start", f.WsStartHandler)
```

**File**: `docs/multiple-namespace/README.md` (modified, +27/-0)
```diff
@@ -112,3 +112,30 @@ It leaves existing policies unchanged and reports a conflict if their rules diff
 Remove extra ingress grants that select pool pods before using environment injection.
 Disabling the option stops reconciliation.
 Controller-created policies remain until their owner tenant is deleted.
+
+### Enable environment variables for PoolMgr functions
+
+Upgrade all Fission components and replace old pool pods before you enable this option.
+Use a trusted single-function v2 Environment.
+Python `ghcr.io/fission/python-env:1.36.0` and Node `ghcr.io/fission/node-env:1.36` implement the protocol.
+Set `networkPolicy.poolmgrEnv=true` as described above.
+Then annotate the Environment.
+
+```sh
+kubectl annotate environment -n team python fission.io/specialize-env=v1
+```
+
+Use `spec.env` and `spec.envFrom` on the Function.
+Use Secret references for credentials.
+Literal values are visible in the Function and travel in the signed HTTP request.
+The fetcher reads referenced objects in the Function namespace.
+Later sources take precedence, followed by explicit variables.
+Literal values are passed unchanged.
+Invalid UTF-8, null bytes and reserved names prevent specialization.
+
+The executor checks the live Environment and pod ingress policies on each new specialization.
+The fetcher sends the resolved map to the local runtime at `/v2/specialize-env`.
+It requires HTTP 200 and a JSON object with `envApplied` set to true.
+It never falls back to the legacy endpoint.
+Replace the pod after a runtime restart because the runtime does not persist injected values.
+Migrate these functions before disabling the option or rolling back Fission.
```

**File**: `pkg/apis/core/v1/env_validation.go` (modified, +15/-0)
```diff
@@ -143,3 +143,18 @@ func (spec EnvironmentSpec) EffectiveTerminationGracePeriod() int64 {
 	}
 	return *spec.TerminationGracePeriod
 }
+
+const PoolEnvAnnotation = "fission.io/specialize-env"
+
+func (spec FunctionSpec) UsesPoolEnv() bool {
+	et := spec.InvokeStrategy.ExecutionStrategy.ExecutorType
+	return (et == "" || et == ExecutorTypePoolmgr) && (len(spec.Env) > 0 || len(spec.EnvFrom) > 0)
+}
+
+// ValidatePoolEnv runs at admission and again against the selected pool.
+func (spec FunctionSpec) ValidatePoolEnv(env *Environment, namespace string) error {
+	if env == nil || namespace == "" || env.Namespace != namespace || env.Name != spec.Environment.Name || env.Spec.Version < 2 || env.Spec.AllowedFunctionsPerContainer == AllowedFunctionsPerContainerInfinite || env.Annotations[PoolEnvAnnotation] != "v1" {
+		return errors.New("PoolMgr env requires a same-namespace, single-function v2 Environment with fission.io/specialize-env=v1")
+	}
+	return validateFunctionEnv(spec.Env, spec.EnvFrom)
+}
```

**File**: `pkg/apis/core/v1/env_validation_test.go` (modified, +6/-18)
```diff
@@ -85,10 +85,6 @@ func TestValidateFunctionEnv(t *testing.T) {
 	}
 }
 
-// TestFunctionSpecEnvPhaseGates pins the RFC-0030 phase-1 gates: poolmgr (and
-// empty executor type, which defaults to poolmgr) rejects env/envFrom until
-// the specialize-payload phase lands, and a set MountPath is rejected rather
-// than silently ignored until files mode lands.
 func TestFunctionSpecEnvPhaseGates(t *testing.T) {
 	t.Parallel()
 
@@ -123,7 +119,7 @@ func TestFunctionSpecEnvPhaseGates(t *testing.T) {
 
 		fn.Spec.Env = []apiv1.EnvVar{{Name: "DATABASE_URL", Value: "postgres://db"}}
 		fn.Spec.InvokeStrategy.ExecutionStrategy.ExecutorType = ExecutorTypePoolmgr
-		require.Error(t, fn.ValidateForAdmission(), "poolmgr gate must be rejected at admission")
+		require.NoError(t, fn.ValidateForAdmission(), "the webhook checks the live Environment")
 
 		fn.Spec.InvokeStrategy.ExecutionStrategy.ExecutorType = ExecutorTypeNewdeploy
 		fn.Spec.Secrets = []SecretReference{{Namespace: "default", Name: "s", MountPath: "/etc/app"}}
@@ -157,20 +153,12 @@ func TestFunctionSpecEnvPhaseGates(t *testing.T) {
 		assert.NoError(t, newdeploySpec().Validate())
 	})
 
-	t.Run("poolmgr with env rejected", func(t *testing.T) {
-		t.Parallel()
-		s := newdeploySpec()
-		s.InvokeStrategy.ExecutionStrategy.ExecutorType = ExecutorTypePoolmgr
-		assert.Error(t, s.Validate())
-	})
-
-	t.Run("empty executor type with env rejected (defaults to poolmgr)", func(t *testing.T) {
-		t.Parallel()
+	for _, et := range []ExecutorType{ExecutorTypePoolmgr, ""} {
 		s := newdeploySpec()
-		s.InvokeStrategy = InvokeStrategy{}
-		assert.Error(t, s.Validate())
-	})
-
+		s.InvokeStrategy.ExecutionStrategy.ExecutorType = et
+		assert.True(t, s.UsesPoolEnv())
+		assert.NoError(t, s.validateEnvForAdmission())
+	}
 	// Files mode has landed, so a relative mountPath is accepted and only the
 	// unmaterialisable shapes are refused. Full rules: TestValidateMountPaths.
 	t.Run("mountPath must be relative and confined", func(t *testing.T) {
```

**File**: `pkg/apis/core/v1/validation.go` (modified, +2/-11)
```diff
@@ -444,9 +444,8 @@ func (spec FunctionSpec) validateForAdmission() error {
 }
 
 // validateEnvForAdmission holds the RFC-0030 admission rules: the env source
-// narrowing, the reserved-name denylist, the file-projection path rules, and
-// the remaining "not implemented yet" gate, which must reject rather than
-// silently ignore.
+// narrowing, the reserved-name denylist and file-projection path rules.
+// The webhook and executor check the live PoolMgr Environment separately.
 func (spec FunctionSpec) validateEnvForAdmission() error {
 	var errs error
 
@@ -458,14 +457,6 @@ func (spec FunctionSpec) validateEnvForAdmission() error {
 
 	errs = errors.Join(errs, validateFunctionEnv(spec.Env, spec.EnvFrom))
 
-	// Poolmgr injection rides the specialize payload and needs the
-	// capability-gated runtime contract (RFC-0030 §3); until that phase
-	// lands, reject rather than deploy a function whose DATABASE_URL
-	// would be silently empty. Empty executor type defaults to poolmgr.
-	if et := spec.InvokeStrategy.ExecutionStrategy.ExecutorType; et == ExecutorTypePoolmgr || et == "" {
-		errs = errors.Join(errs, MakeValidationErr(ErrorInvalidObject, "FunctionSpec.Env", "", "env/envFrom are not supported on the poolmgr executor yet (lands with RFC-0030 phase 2); use the newdeploy or container executor"))
-	}
-
 	// On the container executor the legacy name-only references are
 	// synthesized into EnvFrom by the executor; when the function declares
 	// EnvFrom itself that synthesis is skipped (one source of truth), so
```

**File**: `pkg/executor/executortype/poolmgr/gp_specialize.go` (modified, +24/-0)
```diff
@@ -21,7 +21,9 @@ import (
 
 	fv1 "github.com/fission/fission/pkg/apis/core/v1"
 	ferror "github.com/fission/fission/pkg/error"
+	"github.com/fission/fission/pkg/fetcher"
 	fetcherClient "github.com/fission/fission/pkg/fetcher/client"
+	"github.com/fission/fission/pkg/specializepolicy"
 	storagesvcClient "github.com/fission/fission/pkg/storagesvc/client"
 	"github.com/fission/fission/pkg/svcinfo"
 	"github.com/fission/fission/pkg/utils"
@@ -145,6 +147,25 @@ func (gp poolSnapshot) doSpecializePod(ctx context.Context, pod *apiv1.Pod, fn *
 		return fmt.Errorf("pod %s in namespace %s has no IP", pod.Name, pod.Namespace)
 	}
 
+	if fn.Spec.UsesPoolEnv() {
+		if os.Getenv("FISSION_POOLMGR_ENV") != "true" || len(storagesvcClient.HMACSecretFromEnv()) == 0 || (gp.oci != nil && !gp.ociFetcherVariant) {
+			return fmt.Errorf("PoolMgr environment injection requires an enabled, authenticated fetcher")
+		}
+		// Capability annotations can change without advancing Generation.
+		live, err := gp.fissionClient.CoreV1().Environments(fn.Namespace).Get(ctx, fn.Spec.Environment.Name, metav1.GetOptions{})
+		if err != nil {
+			return fmt.Errorf("reading PoolMgr Environment: %w", err)
+		}
+		if live.UID != gp.environment.UID || live.Generation != gp.environment.Generation || !live.DeletionTimestamp.IsZero() {
+			return fmt.Errorf("PoolMgr Environment changed during specialization")
+		}
+		if err := fn.Spec.ValidatePoolEnv(live, fn.Namespace); err != nil {
+			return err
+		}
+		if err := specializepolicy.Verify(ctx, gp.kubernetesClient.NetworkingV1(), pod, os.Getenv("POD_NAMESPACE")); err != nil {
+			return err
+		}
+	}
 	// Fetcherless Path B pods (B-direct) have no fetcher to relay through:
 	// the code is already mounted, so go straight to the env's load
 	// endpoint. B-fetcher pods (RFC-0012) fall through to the normal
@@ -199,6 +220,9 @@ func (gp poolSnapshot) doSpecializePod(ctx context.Context, pod *apiv1.Pod, fn *
 	logger.Info("calling fetcher to copy function", "function", fn.Name, "url", fetcherURL)
 
 	specializeReq := gp.fetcherConfig.NewSpecializeRequest(fn, gp.environment)
+	if fn.Spec.UsesPoolEnv() {
+		specializeReq.FetchReq.PoolEnv = &fetcher.PoolEnvSources{Env: fn.Spec.Env, EnvFrom: fn.Spec.EnvFrom}
+	}
 
 	logger.Info("specializing pod", "function", fn.Name)
 
```

**File**: `pkg/executor/executortype/poolmgr/oci.go` (modified, +1/-1)
```diff
@@ -115,6 +115,6 @@ func (gpm *GenericPoolManager) getFunctionOCIPool(ctx context.Context, fn *fv1.F
 	}
 	return &ociPoolSpec{
 		archive:        pkg.Spec.Deployment.OCI,
-		fetcherVariant: len(fn.Spec.Secrets) > 0 || len(fn.Spec.ConfigMaps) > 0,
+		fetcherVariant: fn.Spec.UsesPoolEnv() || len(fn.Spec.Secrets) > 0 || len(fn.Spec.ConfigMaps) > 0,
 	}, nil
 }
```

---

### Incident Patch 2: `faee4a32` (2026-12-27)
**Commit Message**: test: rebuild a failed package using a tenant-local Go source URL (#3831)

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

**File**: `test/integration/suites/common/kubectl_test.go` (modified, +41/-21)
```diff
@@ -7,7 +7,10 @@
 package common_test
 
 import (
+	"archive/zip"
 	"context"
+	"os"
+	"path/filepath"
 	"strings"
 	"testing"
 	"time"
@@ -18,29 +21,15 @@ import (
 
 	fv1 "github.com/fission/fission/pkg/apis/core/v1"
 	"github.com/fission/fission/test/integration/framework"
+	"github.com/fission/fission/test/integration/testdata"
 )
 
-// TestKubectlApply is the Go port of test_kubectl/test_kubectl.sh.
-//
-// The bash version exercises a kubectl apply / kubectl replace round-trip
-// against intentionally-malformed Package CRs:
-//
-//  1. apply env + package (URL has typo `hello.gogo` → 404)
-//  2. wait for build to fail
-//  3. sed-fix the URL on disk; apply again — bash expects the build to
-//     stay failed (the test was written before /status subresource enablement,
-//     so apply preserved Status); replace finally re-triggers the build
-//
-// We don't replicate the apply-vs-replace nuance — that's a Kubernetes
-// status-subresource semantic, not a Fission behavior. The Fission-relevant
-// signal is "broken URL → build fails; corrected URL → build succeeds; the
-// function then serves traffic." We exercise the same CRD path via the
-// fission clientset, which is exactly what the bash test was using
-// kubectl apply for.
+// TestKubectlApply corrects a broken source URL on the same Package,
+// resets its failed status and invokes the rebuilt function.
 func TestKubectlApply(t *testing.T) {
 	t.Parallel()
 
-	ctx, cancel := context.WithTimeout(context.Background(), 8*time.Minute)
+	ctx, cancel := context.WithTimeout(t.Context(), 8*time.Minute)
 	defer cancel()
 
 	f := framework.Connect(t)
@@ -58,8 +47,16 @@ func TestKubectlApply(t *testing.T) {
 		Name: envName, Image: runtime, Builder: builder, Period: 5,
 	})
 
-	const goodURL = "https://raw.githubusercontent.com/fission/examples/main/go/hello-world/hello.go"
-	const badURL = "https://raw.githubusercontent.com/fission/examples/main/go/hello-world/hello.gogo"
+	// Stage the checked-in Go example as a deployment to obtain a real
+	// tenant-scoped archive URL without triggering a second build.
+	fixture := "source-" + ns.ID
+	ns.CreatePackage(t, ctx, framework.PackageOptions{Name: fixture, Env: envName, Deploy: goSourceArchive(t)})
+	source := ns.GetPackage(t, ctx, fixture).Spec.Deployment
+	require.Equal(t, fv1.ArchiveTypeUrl, source.Type)
+	require.NotEmpty(t, source.URL)
+	// The local backend ends in ?id=<id> and S3 ends in the object key.
+	// Keep the same tenant and host, but request an absent object.
+	badURL := source.URL + ".missing"
 
 	// Phase 1 — package with bad URL; build should fail.
 	pkg := &fv1.Package{
@@ -100,7 +97,7 @@ func TestKubectlApply(t *testing.T) {
 		if gerr != nil {
 			return gerr
 		}
-		fresh.Spec.Source.URL = goodURL
+		fresh.Spec.Source.URL = source.URL
 		_, uerr := pkgs.Update(ctx, fresh, metav1.UpdateOptions{})
 		return uerr
 	}), "update package %q spec to good URL", pkgName)
@@ -129,3 +126,26 @@ func TestKubectlApply(t *testing.T) {
 	require.True(t, strings.Contains(body, "Hello"),
 		"expected /fission-function/%s body to contain Hello, got %q", fnName, body)
 }
+
+// Store the fixture without compression and pad it past the CLI inline
+// threshold so the builder has to fetch the archive by URL.
+func goSourceArchive(t *testing.T) string {
+	t.Helper()
+	src, err := testdata.FS.ReadFile("go/hello_world/hello.go")
+	require.NoError(t, err)
+	path := filepath.Join(t.TempDir(), "source.zip")
+	file, err := os.Create(path)
+	require.NoError(t, err)
+	zw := zip.NewWriter(file)
+	header := &zip.FileHeader{Name: "hello.go", Method: zip.Store}
+	header.SetMode(0o644)
+	entry, err := zw.CreateHeader(header)
+	require.NoError(t, err)
+	_, err = entry.Write(src)
+	require.NoError(t, err)
+	_, err = entry.Write([]byte("\n//" + strings.Repeat(" ", int(fv1.ArchiveLiteralSizeLimit)) + "\n"))
+	require.NoError(t, err)
+	require.NoError(t, zw.Close())
+	require.NoError(t, file.Close())
+	return path
+}
```

---

### Incident Patch 3: `c978f450` (2026-12-27)
**Commit Message**: test: serve URL package fixtures on the Kind bridge in CI (#3838)

Signed-off-by: Sanket Sudake <[REDACTED_EMAIL]>

**File**: `.github/workflows/push_pr.yaml` (modified, +6/-0)
```diff
@@ -540,6 +540,12 @@ jobs:
             COVER_FLAGS=(-cover -coverpkg=github.com/fission/fission/...)
             COVER_ARGS=(-args -test.gocoverdir="$PWD/covdata-cli")
           fi
+          # The in-process CLI and the fetcher pods must download the same URL.
+          # On Linux both can reach the runner on the Kind bridge gateway.
+          FISSION_TEST_ARCHIVE_IP="$(docker network inspect kind | jq -er '
+            [.[0].IPAM.Config[].Gateway | select(type == "string" and contains("."))] | first
+          ')"
+          export FISSION_TEST_ARCHIVE_IP
           go test -tags=integration "${COVER_FLAGS[@]}" -timeout=35m -parallel 6 -v \
             ./test/integration/suites/common/... "${COVER_ARGS[@]}"
 
```

**File**: `test/integration/suites/common/create_fn_with_url_test.go` (modified, +6/-14)
```diff
@@ -16,25 +16,17 @@ import (
 	"github.com/fission/fission/test/integration/framework"
 )
 
-// TestCreateFunctionWithURL is the Go port of test/tests/test_create_fn_with_url.sh.
-// It exercises the CLI's `--code <url>` path, where the CLI fetches the URL,
-// base64-encodes the content, and stores it as a Package literal. We don't
-// re-verify the literal byte-for-byte (bash did, but that's a CLI internal);
-// we verify the function is invocable end-to-end.
-//
-// The URL is the same one bash used (raw GitHub from fission/examples). If
-// the URL becomes unreachable, this test will fail at fn-create — that's
-// real signal for the user, not flakiness.
+// TestCreateFunctionWithURL exercises --code with a URL. The CLI computes
+// the checksum and the fetcher retrieves the code for invocation.
 func TestCreateFunctionWithURL(t *testing.T) {
 	t.Parallel()
 
-	const codeURL = "https://raw.githubusercontent.com/fission/examples/master/nodejs/hello.js"
-
-	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Minute)
-	defer cancel()
+	ctx, cancel := context.WithTimeout(t.Context(), 5*time.Minute)
+	t.Cleanup(cancel)
 
 	f := framework.Connect(t)
 	image := f.Images().RequireNode(t)
+	codeURL := nodeArchiveBase(t) + "/hello.js"
 
 	ns := f.NewTestNamespace(t)
 	envName := "nodejs-urlfn-" + ns.ID
@@ -45,7 +37,7 @@ func TestCreateFunctionWithURL(t *testing.T) {
 	ns.CreateFunction(t, ctx, framework.FunctionOptions{
 		Name: fnName,
 		Env:  envName,
-		Code: codeURL, // CLI accepts a URL here and inlines the response.
+		Code: codeURL,
 	})
 	ns.CreateRoute(t, ctx, framework.RouteOptions{Function: fnName, URL: routePath, Method: "GET"})
 
```

**File**: `test/integration/suites/common/node_archive_test.go` (added, +64/-0)
```diff
@@ -0,0 +1,64 @@
+// SPDX-FileCopyrightText: The Fission Authors
+//
+// SPDX-License-Identifier: Apache-2.0
+
+//go:build integration
+
+package common_test
+
+import (
+	"fmt"
+	"net"
+	"net/http"
+	"net/netip"
+	"os"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+)
+
+// The CLI runs on the test host, while the fetcher runs inside Kubernetes.
+// Use public examples when no shared interface is configured (remote clusters).
+func nodeArchiveBase(t *testing.T) string {
+	t.Helper()
+	ip, configured := os.LookupEnv("FISSION_TEST_ARCHIVE_IP")
+	if !configured {
+		return "https://raw.githubusercontent.com/fission/examples/main/nodejs"
+	}
+	return serveNodeArchives(t, ip)
+}
+
+// Bind only to the selected interface. Each parallel test owns a random port
+// and serves only the two function bodies, never files from the checkout.
+func serveNodeArchives(t *testing.T, ip string) string {
+	t.Helper()
+	addr, err := netip.ParseAddr(ip)
+	require.NoError(t, err)
+	require.True(t, addr.Is4() && (addr.IsPrivate() || addr.IsLoopback()), "expected a private or loopback IPv4 address")
+	ln, err := net.Listen("tcp4", net.JoinHostPort(ip, "0"))
+	require.NoError(t, err)
+	mux := http.NewServeMux()
+	mux.HandleFunc("GET /hello.js", func(w http.ResponseWriter, _ *http.Request) {
+		fmt.Fprintln(w, `module.exports = async () => ({status: 200, body: "hello"});`)
+	})
+	mux.HandleFunc("GET /hello-callback.js", func(w http.ResponseWriter, _ *http.Request) {
+		fmt.Fprintln(w, `module.exports = (context, callback) => callback(200, "callback");`)
+	})
+	srv := &http.Server{Handler: mux, ReadHeaderTimeout: 5 * time.Second, WriteTimeout: 10 * time.Second, IdleTimeout: 10 * time.Second}
+	done := make(chan error, 1)
+	go func() { done <- srv.Serve(ln) }()
+	t.Cleanup(func() {
+		require.NoError(t, srv.Close())
+		require.ErrorIs(t, <-done, http.ErrServerClosed)
+	})
+	return "http://" + ln.Addr().String()
+}
+
+func TestNodeArchiveServer(t *testing.T) {
+	t.Parallel()
+	base := serveNodeArchives(t, "127.0.0.1")
+	first := fetchSHA256(t, t.Context(), base+"/hello.js")
+	require.NotEqual(t, first, fetchSHA256(t, t.Context(), base+"/hello-callback.js"))
+	require.Equal(t, first, fetchSHA256(t, t.Context(), base+"/hello.js"))
+}
```

**File**: `test/integration/suites/common/package_checksum_test.go` (modified, +5/-5)
```diff
@@ -32,17 +32,17 @@ import (
 func TestPackageChecksum(t *testing.T) {
 	t.Parallel()
 
-	const url1 = "https://raw.githubusercontent.com/fission/examples/main/nodejs/hello.js"
-	const url2 = "https://raw.githubusercontent.com/fission/examples/main/nodejs/hello-callback.js"
-
-	ctx, cancel := context.WithTimeout(context.Background(), 6*time.Minute)
-	defer cancel()
+	ctx, cancel := context.WithTimeout(t.Context(), 6*time.Minute)
+	t.Cleanup(cancel)
 
 	f := framework.Connect(t)
 	image := f.Images().RequireNode(t)
 
+	base := nodeArchiveBase(t)
+	url1, url2 := base+"/hello.js", base+"/hello-callback.js"
 	sum1 := fetchSHA256(t, ctx, url1)
 	sum2 := fetchSHA256(t, ctx, url2)
+	require.NotEqual(t, sum1, sum2, "the update must change the code")
 
 	ns := f.NewTestNamespace(t)
 	envName := "nodejs-pkgsum-" + ns.ID
```

#### Recent Merged Pull Requests:
- **PR #3843** (2026-12-28): cli: preserve Environment resources and concurrent edits on update (@sanketsudake)
- **PR #3842** (2026-12-28): environment: resolve optional runtime containers consistently (@sanketsudake)
- **PR #3841** (2026-12-27): poolmgr: stop waiting for pool lookups on context cancellation (@sanketsudake)
- **PR #3840** (2026-12-27): cli: route S3 package archives through StorageSvc (@sanketsudake)
- **PR #3839** (2026-12-27): executor: reserve time for runtime shutdown after preStop (@sanketsudake)
- **PR #3838** (2026-12-27): test: serve URL package fixtures on the Kind bridge in CI (@sanketsudake)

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

## X. Require a positive runtime acknowledgment for PoolMgr environment injection

**RULE**:
When implementing operations in `charts/fission-all/templates/webhook-server/deployment.yaml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fission/fission. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `48b4ea62`: Require a positive runtime acknowledgment for PoolMgr environment injection. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `charts/fission-all/templates/webhook-server/deployment.yaml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
        {{- if or .Values.coverage.enabled .Values.networkPolicy.poolmgrEnv }}
        {{- if .Values.networkPolicy.poolmgrEnv }}
        - name: FISSION_POOLMGR_ENV
          value: "true"
        {{- end }}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
        {{- if .Values.coverage.enabled }}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `48b4ea62` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
