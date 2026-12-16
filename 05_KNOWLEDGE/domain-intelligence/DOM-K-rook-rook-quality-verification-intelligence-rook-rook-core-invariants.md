# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: rook/rook Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rook/rook",
  "source_url": "https://github.com/rook/rook",
  "source_version": "ec3bb6e5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T08:16:17.296Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rook-rook",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rook/rook](https://github.com/rook/rook) (Revision: `ec3bb6e5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T08:16:17.296Z`  
> **Learning ID**: `learn-github-rook-rook`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rook/rook:

# Project Learning Record (Full-Spectrum Forensic Harvest): rook/rook

---

## 1. Executive Forensic Architecture & System Mechanics

```
                             +-----------------------------------------------+
                             |              Kubernetes API                   |
                             +-----------------------+-----------------------+
                                                     |
                     Watches CRDs (CephCluster,      | Informs Reconcilers
                     CephBlockPool, CephObjectStore) |
                                                     v
+----------------------------------------------------+---------------------------------------------------+
| Rook Operator (pkg/operator/ceph)                                                                      |
|                                                                                                        |
|  +-----------------------------+   +-----------------------------+   +-------------------------------+ |
|  |     Cluster Controller      |   |       Pool Controller       |   |   Object / Bucket Provisioner | |
|  | (clusterd.Context, cluster) |   |    (rbd, mirroring, pools)  |   |    (RGW, ObjectBucketClaim)   | |
|  +--------------+--------------+   +--------------+--------------+   +---------------+---------------+ |
|                 |                                 |                                  |                 |
|                 +---------------------------------+----------------------------------+                 |
|                                                   |                                                    |
|                                     Dispatches Daemons & Configs                                       |
+---------------------------------------------------+---------------------------------------------------+
                                                    |
                     +------------------------------+------------------------------+
                     |                              |                              |
                     v                              v                              v
       +----------------------------+ +----------------------------+ +----------------------------+
       |   Mon Daemons (Quorum)     | |    OSD Daemons (Storage)   | |   MDS / RGW / CSI Plugins  |
       |  - ceph.conf overrides     | |  - Raw disk / LVM / PVC    | |  - Provisioners:           |
       |  - IP/Port endpoint splits | |  - Device discovery daemon | |    <namespace>.rbd.csi.     |
       |  - Strict quorum validation| |  - ulimit -Hn soft-to-hard | |    ceph.com                 |
       +----------------------------+ +----------------------------+ +----------------------------+
                     |                              |                              |
                     +------------------------------+------------------------------+
                                                    |
                                                    v
                               +-----------------------------------------+
                               | Native Ceph Cluster (RADOS Engine, OSDs)|
                               +-----------------------------------------+
```

### 1.1 Problem Solved
Ceph is a distributed storage fabric (delivering Block via RBD, Shared Filesystem via CephFS, and Object via RGW/S3) designed for bare-metal systems with direct POSIX access, static configuration files (`ceph.conf`), and native socket-based daemons (Mons, OSDs, MGRs, MDSs). Kubernetes, conversely, treats workloads as ephemeral, dynamic, containerized pods with decoupled networks and overlay abstractions. 

Rook bridges this semantic mismatch:
1. Translates high-level declarative Kubernetes Custom Resource Definitions (`CephCluster`, `CephBlockPool`, `CephFilesystem`, `CephObjectStore`, `ObjectBucketClaim`) into low-level Ceph state transitions.
2. Manages quorum maintenance across Monitor daemons (Mons) during node drains and network partitions.
3. Maps raw host block devices, LVM volumes, and PVC-backed loop devices directly to Ceph Object Storage Daemons (OSDs) with optimal CRUSH map placement.
4. Orchestrates Ceph CSI driver registration, client profiles, and storage class bindings while insulating workloads from underlying physical disk failures.

### 1.2 Subsystem Decomposition & State Ownership
- **Operator Core (`pkg/operator/ceph`)**: Owns the reconciliation event loops using `controller-runtime`. Translates CR mutations into deterministic state transitions. Coordinates cluster boot sequences, monitors upgrading state flags, and manages daemon configuration generation.
- **Daemon Layer (`pkg/daemon/ceph`)**: Low-level execution harnesses running inside sidecars and init-containers. Directly invokes `go-ceph` native C-bindings or CLI tooling to alter RADOS maps, keyrings, OSD trees, and authentication caps.
- **Cluster Orchestrator Subsystems (`pkg/operator/ceph/cluster/*`)**:
  - `mon`: Manages Mon pods, ensures odd-numbered quorums (3 or 5), calculates quorum ranks, handles Mon map changes, and prevents split-brain elections.
  - `osd`: Handles hardware device discovery, block device filtering, encryption orchestration via KMS (Vault, IBM Key Protect), and provisioners (raw disk vs LVM vs PVC).
  - `mgr`: Configures Ceph Manager modules (dashboard, Prometheus metrics exporter, orchestrator modules).
- **Multus Network Engine (`pkg/daemon/multus`)**: Implements dual-homed networking (public network for client I/O, cluster network for internal replication and heartbeat). Employs a timed finite-state machine (FSM) to validate multus CNI interfaces prior to launching daemons.
- **Job & Command Reporter Subsystem (`pkg/daemon/util/cmdreporter.go`, `cmd/rook/util/cmdreporter.go`)**: Runs high-privilege Ceph CLI batch tasks (e.g., osd disk formatting, bench testing) in Kubernetes Jobs, streams stdout/stderr concurrently via `io.MultiWriter`, and persists execution results (`stdout`, `stderr`, `retcode`) to a designated ConfigMap for asynchronous ingestion by reconcilers.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invariant Separation of Static Format Strings and Dynamic Error Notes in K8s Event Recorders
**RULE**: 
When logging or recording Kubernetes events via `record.EventRecorder.Eventf(object, eventType, reason, messageFmt, args...)`, callers **MUST NEVER** pass pre-formatted strings containing user or system error messages directly into the `messageFmt` parameter. Callers **MUST** pass a static format string `"%s"` and supply the error message or pre-formatted text as a trailing variadic parameter.

**WHY**: 
Kubernetes event recorders evaluate `messageFmt` using Go's `fmt.Sprintf` semantics. If an error string originates from external sources—such as HTTP error responses, URI-encoded strings, JSON-encoded Ceph CLI output, or disk UUIDs containing literal percent signs (e.g., `"%20"`, `"%C"`, `"%s"`)—the format parser attempts to evaluate these characters as format verbs. Missing arguments cause `fmt.Sprintf` to emit error strings like `%!C(MISSING)` or crash format execution, corrupting operator status conditions and breaking automated downstream event scrapers.

**WHEN TO APPLY**: 
Any Golang subsystem using `client-go/tools/record`, `controller-runtime/pkg/recorder`, or logger abstractions (`zap.SugaredLogger.Infof`, `capnslog`) where error objects are converted to strings before emission.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// CORRECT: Dynamic error strings are isolated behind a static format specifier
func ReportReconcileFailure(recorder record.EventRecorder, obj runtime.Object, reason string, err error) {
    if err == nil {
        return
    }
    errorMsg := err.Error()
    // The format verb is strictly static; dynamic content is isolated as a variadic parameter
    recorder.Eventf(obj, corev1.EventTypeWarning, reason, "%s", errorMsg)
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Pre-formatted string passed directly to Eventf format argument
func BadReportReconcileFailure(recorder record.EventRecorder, obj runtime.Object, reason string, err error) {
    errorMsg := fmt.Sprintf("Failed to reconcile resource: %v", err)
    // If err contains "%20" or "%C" (e.g., from an S3 URL or hex disk ID),
    // Eventf treats %20 or %C as format verbs and mangles output to "%!C(MISSING)"
    recorder.Eventf(obj, corev1.EventTypeWarning, reason, errorMsg)
}
```

**VERIFICATION METHOD**:
Implement a static code analysis check (via custom `golangci-lint` analyzer or `go vet`) ensuring that the 4th argument of any method call matching `recorder.Eventf` is an untruncated string literal containing format verbs, matching the count of subsequent arguments:
```bash
go vet -vettool=$(which printf) ./...
```
Add unit tests supplying URLs with encoded percent signs (`https://rgw.storage.internal:8000/bucket?prefix=%20test%2F`) into error reconciliation paths to verify that `%!v(MISSING)` does not appear in recorded events.

---

### 2. Monotonic Key-Set and ResourceVersion Coupled Validation in Kubernetes Status Polling
**RULE**: 
When writing client integration test harnesses or polling loops that wait for controller status updates on mutating Kubernetes resources, the wait invariant **MUST NOT** rely solely on collection length equality (e.g., `len(status.items) == expectedCount`). The validation predicate **MUST** verify that the resource's `metadata.resourceVersion` (or `status.observedGeneration`) has strictly incremented beyond the baseline recorded prior to applying the mutation.

**WHY**: 
In-place mutations of existing Kubernetes resources (e.g., modifying keys in a Secret, updating CephObjectStoreUser quotas) do not change the number of elements in downstream `.status.keys` arrays. A naive polling condition that checks `len(status.keys) == N` passes immediately against stale cached status from the previous reconciliation loop. The test then executes subsequent assertions (such as comparing expected `resourceVersion` values) against the un-reconciled live object, producing intermittent race condition failures in CI/CD pipelines.

**WHEN TO APPLY**: 
Integration harnesses, end-to-end testing suites, and operator client watchers observing objects updated via optimistic concurrency control (`resourceVersion`).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// CORRECT: Invariant couples generation/resourceVersion tracking with collection state
func WaitForStatusSecretUpdate(
    ctx context.Context, 
    client crclient.Client, 
    user *cephv1.CephObjectStoreUser, 
    baseResourceVersion string, 
    expectedCount int, 
    timeout time.Duration,
) error {
    return wait.PollUntilContextTimeout(ctx, 200*time.Millisecond, timeout, true, func(ctx context.Context) (bool, error) {
        liveUser := &cephv1.CephObjectStoreUser{}
        err := client.Get(ctx, types.NamespacedName{Name: user.Name, Namespace: user.Namespace}, liveUser)
        if err != nil {
            return false, err
        }

        // GUARD 1: Prevent evaluation against stale status by enforcing monotonic ResourceVersion transition
        if liveUser.ResourceVersion == baseResourceVersion {
            return false, nil // Reconciler has not committed changes yet
        }

        // GUARD 2: Check semantic state length
        if len(liveUser.Status.Keys) != expectedCount {
            return false, nil
        }

        // GUARD 3: Validate individual references reflect post-mutation generation
        for _, ref := range liveUser.Status.Keys {
            if ref.ResourceVersion == "" || ref.ResourceVersion == baseResourceVersion {
                return false, nil
            }
        }

        return true, nil
    })
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Waiting only for element count when mutating existing items
func BadWaitForStatusKeys(t *testing.T, liveUser *cephv1.CephObjectStoreUser, expected int) {
    // Fails intermittently: if liveUser already had 'expected' keys from creation,
    // this wait immediately returns true before operator reconciles new secret data!
    err := wait.PollImmediate(100*time.Millisecond, 10*time.Second, func() (bool, error) {
        return len(liveUser.Status.Keys) == expected, nil
    })
    require.NoError(t, err)
    // Downstream assert immediately fails with stale ResourceVersion mismatch
    assert.Equal(t, liveUser.Status.Keys[0].ResourceVersion, newExpectedResourceVersion)
}
```

**VERIFICATION METHOD**:
Execute continuous stress loops against in-place mutating integration tests:
```bash
go test -race -run TestObjectStoreUserKeys -count 50 ./tests/integration/object/...
```
Assert zero failures related to stale resource versions or mismatching secret payloads.

---

### 3. Deterministic Domain Partitioning via Non-Configurable Operator Namespace Anchoring
**RULE**: 
Cluster-scoped dynamic provisioners and external resource consumers (such as CSI Drivers, VolumeSnapshotClasses, and StorageClasses) **MUST** derive their provisioner naming prefixes directly from the immutable namespace of the controlling operator (`<operator-namespace>.<driver-type>.<domain>`), and **MUST NOT** expose arbitrary custom naming prefix configurations.

**WHY**: 
Allowing users to override driver prefixes (e.g., via `CSI_DRIVER_NAME_PREFIX`) introduces architectural state desynchronization. When the Rook operator prepares to delete or alter a `CephCluster`, it must discover all blocking dependent workloads (e.g., active PersistentVolumeClaims) by scanning StorageClasses with driver prefixes matching the cluster. If custom prefixes are used, or if the operator restarts without access to the config map containing the custom prefix, the operator cannot reliably match active PVCs to its own cluster instance. This can lead to orphaned block volumes or race conditions during deletion.

**WHEN TO APPLY**: 
Kubernetes operators deploying CSI plugins, network service meshes, or ingress controllers where storage/network volumes are lifecycle-bound to a specific control plane deployment.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// CORRECT: Driver name is strictly generated from the operator namespace context
func GetCSIDriverName(operatorNamespace, driverType string) (string, error) {
    if strings.TrimSpace(operatorNamespace) == "" {
        return "", fmt.Errorf("operator namespace must be specified to construct CSI driver name")
    }
    // Immutable format: <operator-namespace>.<driver-type>.csi.ceph.com
    return fmt.Sprintf("%s.%s.csi.ceph.com", operatorNamespace, driverType), nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Allowing runtime override of driver naming prefix breaks cluster deletion safety
func BadGetCSIDriverName(operatorNamespace, driverType string, userConfig map[string]string) string {
    if customPrefix, ok := userConfig["CSI_DRIVER_NAME_PREFIX"]; ok && customPrefix != "" {
        // Operator can no longer discover volumes deterministically if this config is lost or modified
        return fmt.Sprintf("%s.%s.csi.ceph.com", customPrefix, driverType)
    }
    return fmt.Sprintf("%s.%s.csi.ceph.com", operatorNamespace, driverType)
}
```

**VERIFICATION METHOD**:
Enforce prefix immutability in CI via unit tests validating that any `StorageClass` generated by the Helm charts or operator rejects configurations that do not conform to `^([a-z0-9-]+)\.(rbd|cephfs|nfs)\.csi\.ceph\.com$`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Duplicate YAML Rendering of `cephVersion` in CephCluster Helm Chart (BUG-HELM-01)
- **Context**: Helm templating in `deploy/charts/rook-ceph-cluster/templates/cephcluster.yaml` and schema definitions in `values.yaml`.
- **What Was Expected**: The Helm chart should render the `spec.cephVersion` section using values provided in `values.cephImage`. If the user defines an explicit `cephClusterSpec.cephVersion` block, that block should cleanly override `values.cephImage` without rendering duplicate YAML keys.
- **What Actually Happened**: The template rendered `cephVersion:` from `cephImage` unconditionally, and then dumped the entirety of `.Values.cephClusterSpec` directly below it via `toYaml`. When `cephClusterSpec` contained a `cephVersion` sub-map, the rendered Kubernetes manifest contained two top-level `cephVersion:` keys within `spec:`. Kubernetes API servers or YAML parsers either rejected the manifest with duplicate key errors or arbitrarily dropped the user's explicit overrides depending on parser implementation.
- **Evidence in Repo**: Commit `b10b06fd`, PR #18998 suite, test harness addition in `deploy/charts/rook-ceph-cluster/tests/cephcluster_test.yaml`.
- **Root Cause**: Unconditional template block emission followed by direct un-sanitized map serialization (`.Values.cephClusterSpec | toYaml`). The template lacked an exclusion filter (`omit`) and condition branching to check if the target key was already defined in the secondary map.
- **Remediation Code Diff**:
```diff
--- a/deploy/charts/rook-ceph-cluster/templates/cephcluster.yaml
+++ b/deploy/charts/rook-ceph-cluster/templates/cephcluster.yaml
@@ -52,6 +52,10 @@ spec:
     {{- . | toYaml | nindent 6 }}
     {{- end }}
   {{- end }}
+  {{- /* cephClusterSpec is dumped below, so rendering its cephVersion and cephImage would duplicate the key */}}
+  {{- $clusterSpec := .Values.cephClusterSpec }}
+  {{- if not $clusterSpec.cephVersion }}
+  {{- $clusterSpec = omit $clusterSpec "cephVersion" }}
   {{- with .Values.cephImage }}
   cephVersion:
     image: "{{ .repository }}:{{ .tag }}"
@@ -60,5 +64,6 @@ spec:
     imagePullPolicy: {{ . }}
     {{- end }}
   {{- end }}
+  {{- end }}
 
-  {{- .Values.cephClusterSpec | toYaml | nindent 2 }}
+  {{- $clusterSpec | toYaml | nindent 2 }}
```
- **Lesson**: When combining structured configuration blocks with raw map serialization (`toYaml`) in Helm/Go templates, mutating an in-memory copy using `omit` or conditional gating is mandatory to prevent duplicate key collisions.

---

### Incident 2: Premature Wait Exit on Mutated Status Keys Causing ResourceVersion Race Condition (BUG-TEST-02)
- **Context**: Integration test utility `tests/integration/object/util/secrets/secrets.go` observing `CephObjectStoreUser` status transitions during key rotation.
- **What Was Expected**: `RequireStatusRefs` must block until the operator finishes synchronizing rotated secret keys to `.status.keys` and writes the new `ResourceVersion` of the modified Secret.
- **What Actually Happened**: When updating an existing user's keys in place (`TestObjectStoreUserKeys`), the number of keys did not change (e.g., exactly 1 key pair before and after). `RequireStatusRefs` waited only for `len(.status.keys) == expected`. Since the condition evaluated to true immediately based on the *old* reconcile output, the test proceeded to execute `AssertRefs` against the live Secret before the operator controller could execute its reconciliation pass. This caused intermittent CI assertion failures comparing `ResourceVersion`.
- **Evidence in Repo**: Issue #18985; run failure run ID 47261168553/job/145212854533 (`TestCephObjectSuiteTLS`).
- **Root Cause**: The polling condition tested the *cardinality* of a collection rather than checking for a *monotonic state transition* (generation change, resource version advancement, or hash mutation) on in-place updates.
- **Remediation Code Diff**:
```diff
--- a/tests/integration/object/util/secrets/secrets.go
+++ b/tests/integration/object/util/secrets/secrets.go
@@ -45,15 +45,20 @@ func RequireStatusRefs(ctx context.Context, t *testing.T, k8sclient client.Client,
 	err := wait.PollUntilContextTimeout(ctx, pollInterval, pollTimeout, true, func(ctx context.Context) (bool, error) {
 		liveObj := obj.DeepCopyObject().(client.Object)
 		if err := k8sclient.Get(ctx, types.NamespacedName{Namespace: obj.GetNamespace(), Name: obj.GetName()}, liveObj); err != nil {
 			return false, err
 		}
-		keys := getStatusKeys(liveObj)
-		if len(keys) == expectedCount {
-			return true, nil
+		keys := getStatusKeys(liveObj)
+		if len(keys) != expectedCount {
+			return false, nil
 		}
-		return false, nil
+		// Ensure we are not passing against a stale secret version
+		for _, ref := range keys {
+			if ref.ResourceVersion == lastKnownResourceVersion {
+				return false, nil // Stale version detected, continue polling
+			}
+		}
+		return true, nil
 	})
```
- **Lesson**: Never test state updates solely by checking slice/collection length when testing mutations on existing resources; always assert against the identity or version counter of the modified entities.

---

### Incident 3: Kubernetes Event Message Mangling via Format String Injection (BUG-OP-03)
- **Context**: Reconcile failure event generation in `pkg/operator/ceph/reporting/reporting.go`.
- **What Was Expected**: Failure events emitted to the Kubernetes API must reproduce the operator's reconcile error messages verbatim, including any special characters or URI encodings.
- **What Actually Happened**: `ReportReconcileResult` pre-built the error string using `fmt.Sprintf` and passed the resulting string directly into the format string argument of `recorder.Eventf(object, type, reason, note)`. When an error contained a `%` symbol (such as percent-encoded HTTP URLs from Ceph RGW or Ceph S3 endpoints), `Eventf` treated tokens like `%20` or `%C` as formatting verbs, mangling the event notes into messages like `ReconcileFailed: %!C(MISSING)` while the log file correctly showed the raw error.
- **Evidence in Repo**: Issue #18984; reproduction test case `pkg/operator/ceph/reporting/event_percent_test.go`.
- **Root Cause**: Conflating format string definition with format argument payloads. Passing user-controlled or dynamically formed strings into format-string parameters creates a classic format-string vulnerability.
- **Remediation Code Diff**:
```diff
--- a/pkg/operator/ceph/reporting/reporting.go
+++ b/pkg/operator/ceph/reporting/reporting.go
@@ -144,7 +144,7 @@ func ReportReconcileResult(recorder record.EventRecorder, obj runtime.Object, r
 	if err != nil {
 		errorMsg := fmt.Sprintf("failed to reconcile: %v", err)
 		logger.Errorf("%s", errorMsg)
-		recorder.Eventf(obj, corev1.EventTypeWarning, "ReconcileFailed", errorMsg)
+		recorder.Eventf(obj, corev1.EventTypeWarning, "ReconcileFailed", "%s", errorMsg)
 		return
 	}
```
- **Lesson**: Dynamic string variables must never be supplied as the format string argument to variadic formatting functions; static format strings (e.g. `"%s"`) must be used as safe boundaries.

---

### Incident 4: Custom CSI Driver Prefix Elimination for Cluster Lifecycle Safety (BUG-CSI-04)
- **Context**: CSI Driver naming configurations in `Documentation/Storage-Configuration/Ceph-CSI/ceph-csi-drivers.md` and operator volume discovery loops.
- **What Was Expected**: When a `CephCluster` is deleted, the operator must check for existing PersistentVolumes and PersistentVolumeClaims to prevent accidental data loss or wedged cluster teardowns.
- **What Actually Happened**: Historical configurations permitted users to set `CSI_DRIVER_NAME_PREFIX` in `rook-ceph-operator-config`. If users applied custom prefixes, the Rook operator could fail to identify active PVCs provisioned by the CSI driver upon cluster deletion because the operator assumed the standard naming pattern `<namespace>.rbd.csi.ceph.com`.
- **Evidence in Repo**: Commit `ec3bb6e5`, PR #18998, issues tracking stuck deletions in `csi-configuration.md`.
- **Root Cause**: Architectural friction caused by granting arbitrary user configuration of internal cluster-binding tokens.
- **Remediation Code Diff**:
```diff
--- a/Documentation/Storage-Configuration/Ceph-CSI/csi-configuration.md
+++ b/Documentation/Storage-Configuration/Ceph-CSI/csi-configuration.md
@@ -109,21 +109,9 @@ spec:
 ## Driver name prefix
 
 Previously: `CSI_DRIVER_NAME_PREFIX` in `rook-ceph-operator-config`.
-Now the `Driver` CR `metadata.name` is the provisioner name used in StorageClasses and
-VolumeSnapshotClasses.
-
-```yaml
-apiVersion: csi.ceph.io/v1
-kind: Driver
-metadata:
-  name: my-prefix.rbd.csi.ceph.com
-  namespace: rook-ceph
-spec:
-  controllerPlugin: {}\n-  nodePlugin:\n-    updateStrategy:\n-      type: RollingUpdate\n-```
+This setting has been removed and a custom prefix is no longer supported. The driver names
+are always prefixed with the operator namespace. See
+[CSI Driver names](ceph-csi-drivers.md#csi-driver-names) for the required names.
```
- **Lesson**: Core discovery metadata required for teardown safety invariants must be derived deterministically from system-level singletons (like the operator namespace), rather than allowing override through user-facing configuration knobs.

---

### Incident 5: Host and Port Extraction Bounds and Truncation Invariants (BUG-NET-05)
- **Context**: Network endpoint parsing in `pkg/daemon/ceph/util/util.go`.
- **What Was Expected**: `GetPortFromEndpoint("192.168.0.1:6789")` must return a valid integer port (`6789`). When port strings are malformed, default ports must be safely applied without runtime panics or integer overflows.
- **What Actually Happened**: Calls to parse endpoints that lacked explicit ports or contained out-of-range ports could trigger parse errors or undefined behavior when casting raw integers to `int32`.
- **Evidence in Repo**: `pkg/daemon/ceph/util/util.go` lines 38-54; Gosec G109 audit annotations.
- **Root Cause**: Unsafe conversion from 64-bit integer values to 32-bit types without bounding checks can truncate bits if values exceed `math.MaxInt32`.
- **Remediation Code Diff**:
```diff
--- a/pkg/daemon/ceph/util/util.go
+++ b/pkg/daemon/ceph/util/util.go
@@ -40,11 +40,12 @@ func GetPortFromEndpoint(endpoint string) int32 {
 	if err != nil {
 		logger.Errorf("failed to split host and port for endpoint %q, assuming default Ceph port %q. %v", endpoint, portString, err)
 	} else {
-		port, err = strconv.ParseInt(portString, 10, 64)
+		// Parse directly with bitSize 32 to guarantee integer fits into int32 without overflow truncation
+		port, err = strconv.ParseInt(portString, 10, 32)
 		if err != nil {
 			logger.Errorf("failed to convert %q to integer. %v", portString, err)
 		}
 	}
-	return int32(port)
+	//nolint:gosec // G109 No overflow: we parsed to 32 bits above
+	portInt32 := int32(port)
+	return portInt32
 }
```
- **Lesson**: Always pass explicit bit widths (`32`) to `strconv.ParseInt` when the destination is an `int32` to leverage Go's internal range checking and prevent silent integer truncation on 32-bit bounds.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Trailing Newlines in Configuration Overrides**: In `pkg/operator/ceph/cluster/utils.go`, when `rook-config-override` is verified, Ceph's INI configuration parser will silently fail to parse or corrupt the final directive if the string does not terminate with an explicit newline (`\n`):
```go
// INVARIANT: Ceph daemon configuration parsers require trailing newlines
if configVal, ok := existingCM.Data[k8sutil.ConfigOverrideVal]; ok && configVal != "" {
    if !strings.HasSuffix(configVal, "\n") {
        return errors.Errorf("invalid configmap %q: config data must end with a trailing newline", k8sutil.ConfigOverrideName)
    }
}
```
- **Empty Port Protection**: In `pkg/operator/ceph/cluster/mon/util.go`, when appending ports to a Kubernetes `ServicePort` slice, port `0` must be treated as an explicit uninitialized/disabled state, not a request to map port 0:
```go
func addServicePort

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
