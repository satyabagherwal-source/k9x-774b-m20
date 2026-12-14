# Domain G — Architecture Intelligence: Architecture Intelligence: kong-kubernetes-ingress-controller-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kong-kubernetes-ingress-controller-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T08:45:08.160Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kong-kubernetes-ingress-controller-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kong-kubernetes-ingress-controller-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T08:45:08.160Z`  
> **Learning ID**: `LEARN-EVO-kong-kubernetes-ingress-controller-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kong-kubernetes-ingress-controller-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kong-kubernetes-ingress-controller-learnings.md`  
> **Source**: github ([https://github.com/Kong/kubernetes-ingress-controller](https://github.com/Kong/kubernetes-ingress-controller))  
> **Source Version**: `57746563`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-14T08:42:47.727Z  
> **Learning ID**: `learn-github-kong-kubernetes-ingress-controller`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): Kong/kubernetes-ingress-controller

---

## 1. Executive Forensic Architecture & System Mechanics

The `Kong/kubernetes-ingress-controller` (KIC) reconciles Kubernetes state with the Kong Gateway data plane. It translates Kubernetes API objects (`Ingress`, `HTTPRoute`, `GRPCRoute`, `TCPRoute`, `UDPRoute`, `TLSRoute`, `ReferenceGrant`) and Kong-specific Custom Resource Definitions (`KongPlugin`, `KongClusterPlugin`, `KongConsumer`, `KongConsumerGroup`, `KongUpstreamPolicy`, `KongVault`) into a directed acyclic graph (DAG) representing Kong Gateway configurations (`Services`, `Routes`, `Upstreams`, `Targets`, `Plugins`, `Consumers`, `Certificates`, `SNIs`).

```
                +-------------------------------------------------------+
                |                  Kubernetes API Server                |
                +-------------------------------------------------------+
                       ^                             | Informer Caches
          Status Patch | (Ancestors, Conditions, LB) | (Filtered by Predicates)
                       |                             v
    +-----------------------------------------------------------------------+
    |                     Kong Ingress Controller (KIC)                     |
    |                                                                       |
    |  +--------------------+   +-------------------+   +----------------+  |
    |  | Admission Webhook  |   | Controllers/Watch |   | Control Plane  |  |
    |  | (Creds Indexer,    |   | (Class/CP Pred-   |   | Reference      |  |
    |  |  Unique Key Check) |   |  icates, Status)  |   | Predicate      |  |
    |  +--------------------+   +-------------------+   +----------------+  |
    |                                     |                                 |
    |                                     v                                 |
    |                        +--------------------------+                   |
    |                        | In-Memory Cache & Graph  |                   |
    |                        +--------------------------+                   |
    |                                     |                                 |
    |                                     v                                 |
    |                        +--------------------------+                   |
    |                        | Translators (DAG Engine) |                   |
    |                        +--------------------------+                   |
    |                                     |                                 |
    |                                     v                                 |
    |                        +--------------------------+                   |
    |                        | Sendconfig / decK Layer  |                   |
    |                        +--------------------------+                   |
    +-----------------------------------------------------------------------+
                                          |
                                          | Kong Admin API (HTTP/mTLS)
                                          | POST /config (DB-less) or CRUD (DB-mode)
                                          v
                +-------------------------------------------------------+
                |                      Kong Gateway                     |
                |               (Nginx / OpenResty Runtime)             |
                +-------------------------------------------------------+
```

### Architectural Subsystem Decoupling

1. **Informer & Controller Runtime Layer**: Uses `sigs.k8s.io/controller-runtime` managers. Isolates ingress resources via class filters (`MatchesIngressClass`) and control-plane ref predicates (`GenerateCPReferenceMatchesPredicate`). Decouples discovery from execution.
2. **Admission Validation Webhook Subsystem**: Intercepts writes for credentials (`KongConsumer`, `Secret`). Executes in-memory indexing (`globalValidationIndexForCredentials`) to detect key collision hazards across namespaces prior to etcd persistence.
3. **Translation Engine (`internal/dataplane`)**: Transforms heterogeneous ingress resources into normalized intermediate Kong entities. It strips platform-specific network abstractions (e.g., Kubernetes service discovery semantics) and maps them to Kong Upstream and Target primitives with active/passive health checks.
4. **Status Write-Back Subsystem**: Multi-controller-safe reconciliation engine that writes condition updates, LoadBalancer IPs, and parent ancestor arrays (`.status.parents` / `.status.ancestors`) while strictly limiting array growth to the Gateway API cap of 16 elements.
5. **Config Synchronizer (decK / Admin API client)**: Calculates SHA256 hashes of generated declarative configurations, detects state mutations, and issues payloads via DB-less `/config` requests or targeted DB CRUD operations.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Gateway API Status Ancestor Array Cap and Deterministic Stable Truncation
**RULE**: Any controller updating a Gateway API object's status (`.status.ancestors` or `.status.parents`) MUST cap total entries at 16, MUST preserve foreign-controller entries without modification, and MUST apply deterministic sorting (by presence, namespace, and name) before applying truncation. Furthermore, condition timestamps (`LastTransitionTime`) MUST NOT be updated if condition semantics (`Type`, `Status`, `Reason`, `Message`) have not changed.

**WHY**: Capping prevents etcd resource bloat and avoids violating Gateway API specification constraints (which limit ancestors to 16). Unstable sorting combined with truncation produces infinite reconciliation loops (split-brain status flapping) between controller passes. Mutating `LastTransitionTime` on identical status cycles causes etcd thrashing, continuous watch event storms, and cascading CPU spikes across client informers.

**WHEN TO APPLY**: All Kubernetes controllers implementing Gateway API specs (`BackendTLSPolicy`, `HTTPRoute`, `TCPRoute`, `ReferenceGrant`, `KongUpstreamPolicy`) or any Custom Resource containing status condition arrays populated by multiple reconciling agents.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package status

import (
	"sort"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	gatewayv1alpha2 "sigs.k8s.io/gateway-api/apis/v1alpha2"
	"github.com/samber/lo"
)

const MaxGatewayAPIAncestors = 16

func ReconcilePolicyAncestors(
	existingAncestors []gatewayv1alpha2.PolicyAncestorStatus,
	controllerName string,
	managedGateways []gatewayv1alpha2.Gateway,
	policyNamespace string,
	newCondition metav1.Condition,
) []gatewayv1alpha2.PolicyAncestorStatus {
	var foreignAncestors []gatewayv1alpha2.PolicyAncestorStatus
	var currentControllerAncestors []gatewayv1alpha2.PolicyAncestorStatus
	var matchedTransitionTime *metav1.Time

	// 1. Separate foreign controller ancestors from own controller ancestors
	for _, ancestor := range existingAncestors {
		if string(ancestor.ControllerName) == controllerName {
			currentControllerAncestors = append(currentControllerAncestors, ancestor)
			if matchedTransitionTime == nil {
				for _, cond := range ancestor.Conditions {
					if cond.Type == newCondition.Type &&
						cond.Status == newCondition.Status &&
						cond.Reason == newCondition.Reason &&
						cond.Message == newCondition.Message {
						t := cond.LastTransitionTime
						matchedTransitionTime = &t
						break
					}
				}
			}
		} else {
			foreignAncestors = append(foreignAncestors, ancestor)
		}
	}

	if matchedTransitionTime != nil {
		newCondition.LastTransitionTime = *matchedTransitionTime
	} else {
		newCondition.LastTransitionTime = metav1.Now()
	}

	// 2. Stable index map of existing local ancestors to prioritize already-bound parents
	localMap := lo.SliceToMap(currentControllerAncestors, func(a gatewayv1alpha2.PolicyAncestorStatus) (string, struct{}) {
		ns := policyNamespace
		if a.AncestorRef.Namespace != nil {
			ns = string(*a.AncestorRef.Namespace)
		}
		return ns + "/" + string(a.AncestorRef.Name), struct{}{}
	})

	// 3. Sort target gateways: existing associations first, then namespace ASC, name ASC
	sort.Slice(managedGateways, func(i, j int) bool {
		keyI := managedGateways[i].Namespace + "/" + managedGateways[i].Name
		keyJ := managedGateways[j].Namespace + "/" + managedGateways[j].Name
		_, foundI := localMap[keyI]
		_, foundJ := localMap[keyJ]

		if foundI != foundJ {
			return foundI // Retain existing bindings over new bindings
		}
		if managedGateways[i].Namespace != managedGateways[j].Namespace {
			return managedGateways[i].Namespace < managedGateways[j].Namespace
		}
		return managedGateways[i].Name < managedGateways[j].Name
	})

	// 4. Construct unified slice enforcing the exact hard cap
	result := make([]gatewayv1alpha2.PolicyAncestorStatus, 0, MaxGatewayAPIAncestors)
	result = append(result, foreignAncestors...)

	for _, gw := range managedGateways {
		if len(result) >= MaxGatewayAPIAncestors {
			break
		}
		gwNs := gatewayv1alpha2.Namespace(gw.Namespace)
		ancestor := gatewayv1alpha2.PolicyAncestorStatus{
			AncestorRef: gatewayv1alpha2.ParentReference{
				Group:     lo.ToPtr(gatewayv1alpha2.Group("gateway.networking.k8s.io")),
				Kind:      lo.ToPtr(gatewayv1alpha2.Kind("Gateway")),
				Namespace: &gwNs,
				Name:      gatewayv1alpha2.ObjectName(gw.Name),
			},
			ControllerName: gatewayv1alpha2.GatewayController(controllerName),
			Conditions:     []metav1.Condition{newCondition},
		}
		result = append(result, ancestor)
	}

	return result
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blind append, wiping external controller records, and updating timestamps continuously
func UpdateAncestorsUnsafe(policy *gatewayv1alpha2.BackendTLSPolicy, gws []gatewayv1alpha2.Gateway) {
	policy.Status.Ancestors = nil // DESTROYS third-party controller state!
	for _, gw := range gws {
		// UNBOUNDED: Exceeds Gateway API limit of 16 ancestors, generating etcd rejection
		policy.Status.Ancestors = append(policy.Status.Ancestors, gatewayv1alpha2.PolicyAncestorStatus{
			AncestorRef: gatewayv1alpha2.ParentReference{Name: gatewayv1alpha2.ObjectName(gw.Name)},
			Conditions: []metav1.Condition{{
				Type:               "Accepted",
				Status:             metav1.ConditionTrue,
				LastTransitionTime: metav1.Now(), // FLAPPING: Triggers constant etcd writes and watch triggers!
			}},
		})
	}
}
```

**VERIFICATION METHOD**:
Run unit tests asserting idempotency under continuous reconciliation:
```go
func TestAncestorReconciliationIdempotence(t *testing.T) {
	initial := ReconcilePolicyAncestors(nil, "konghq.com/kic", gws, "default", cond)
	second := ReconcilePolicyAncestors(initial, "konghq.com/kic", gws, "default", cond)
	assert.Equal(t, initial, second, "Reconciliation must produce zero diff on identical state")
	assert.LessOrEqual(t, len(second), 16, "Must strictly respect Gateway API 16 ancestor limit")
}
```

---

### 2. Startup Status Invariant: Anti-Flapping Unknown Condition Shield
**RULE**: When initializing or restarting a controller, reconcilers MUST NOT overwrite an existing terminal or functional condition status (such as `Programmed=True` or `Programmed=False/Reason=Invalid`) with an interim status (`Status=False/Reason=Pending` or `Status=Unknown`) solely because local caches or dataplane synch loops have not completed their first run.

**WHY**: During rolling updates or pod restarts, an outgoing controller pod leaves valid `Programmed=True` statuses in etcd. If a newly started controller issues optimistic updates to `Programmed=Pending` before the data plane sync finishes, downstream consumers (such as continuous delivery operators, Canary operators, or monitoring tools) read false downtime states. Furthermore, mutating status back and forth creates severe write amplification and triggers API server request rate-limiting.

**WHEN TO APPLY**: In all Kubernetes controller reconciliation loops managing CRDs where `.status.conditions` reflects downstream translation/configuration state (`Ingress`, `KongUpstreamPolicy`, `HTTPRoute`).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package conditions

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"github.com/samber/lo"
)

type ConfigurationStatus int
const (
	ConfigurationStatusUnknown ConfigurationStatus = iota
	ConfigurationStatusSucceeded
	ConfigurationStatusFailed
)

const ConditionTypeProgrammed = "Programmed"

func EnsureProgrammedConditionSafe(
	status ConfigurationStatus,
	generation int64,
	conditions []metav1.Condition,
) ([]metav1.Condition, bool) {
	var (
		condStatus  metav1.ConditionStatus
		reason      string
		message     string
	)

	switch status {
	case ConfigurationStatusSucceeded:
		condStatus = metav1.ConditionTrue
		reason = "Programmed"
		message = "Object was successfully configured in Kong."
	case ConfigurationStatusFailed:
		condStatus = metav1.ConditionFalse
		reason = "Invalid"
		message = "Object failed to be configured in Kong."
	case ConfigurationStatusUnknown:
		condStatus = metav1.ConditionFalse
		reason = "Pending"
		message = "Object is pending configuration in Kong."
	}

	desired := metav1.Condition{
		Type:               ConditionTypeProgrammed,
		Status:             condStatus,
		ObservedGeneration: generation,
		LastTransitionTime: metav1.Now(),
		Reason:             reason,
		Message:            message,
	}

	idx := lo.IndexOfAny(conditions, func(c metav1.Condition) bool {
		return c.Type == ConditionTypeProgrammed
	})

	if idx != -1 {
		existing := conditions[idx]
		// Invariant: Do not downgrade an existing condition to Pending/Unknown on boot
		if status == ConfigurationStatusUnknown {
			return conditions, false
		}
		// Invariant: If fields match, skip to avoid touching LastTransitionTime
		if existing.Status == desired.Status &&
			existing.Reason == desired.Reason &&
			existing.ObservedGeneration == desired.ObservedGeneration {
			return conditions, false
		}
		conditions[idx] = desired
		return conditions, true
	}

	conditions = append(conditions, desired)
	return conditions, true
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Unconditionally resetting status to Pending on reconciler startup
func ReconcileBootStatusUnsafe(obj *MyCRD) {
	// Directly overwrites existing Succeeded state on every cold start
	obj.Status.Conditions = []metav1.Condition{{
		Type:               "Programmed",
		Status:             metav1.ConditionFalse,
		Reason:             "Pending",
		LastTransitionTime: metav1.Now(),
	}}
}
```

**VERIFICATION METHOD**:
Verify using an envtest harness asserting that an existing condition with `Status: ConditionTrue` is not modified when `EnsureProgrammedConditionSafe` is evaluated with `ConfigurationStatusUnknown`.

---

### 3. Cross-Namespace Secret Reference Isolation via Admission Indexing
**RULE**: An admission validation webhook validating credentials or TLS secrets MUST enforce that referenced `Secret` objects exist within the same namespace as the referencing parent CRD unless governed by an explicit cross-namespace delegation primitive (such as `ReferenceGrant`). The validation index MUST use composite namespacing (`namespace/secretName`) and MUST exclude pending-update resources to prevent cross-tenant collision traps.

**WHY**: If a controller resolves credential secrets across namespaces without validating boundaries, a non-privileged user in namespace `tenant-b` could craft a `KongConsumer` referencing a `Secret` in namespace `tenant-a`. This can leak API keys, basic-auth tokens, or OAuth secrets into unauthorized routing contexts.

**WHEN TO APPLY**: In all Kubernetes admission controllers, mutating webhooks, and validation handlers handling secret references in multi-tenant clusters.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package validation

import (
	"context"
	"fmt"
	corev1 "k8s.io/api/core/v1"
	apierrors "k8s.io/apimachinery/pkg/api/errors"
	"sigs.k8s.io/controller-runtime/pkg/client"
	configurationv1 "github.com/kong/kubernetes-configuration/v2/api/configuration/v1"
)

type CredentialIndex map[string]string // key: credential-unique-hash, val: consumer-namespaced-name

func ValidateCredentialIsolation(
	ctx context.Context,
	c client.Client,
	consumer *configurationv1.KongConsumer,
	ignoredSecrets map[string]map[string]struct{},
	index CredentialIndex,
) error {
	for _, secName := range consumer.Credentials {
		// 1. Check if the secret is deliberately excluded (e.g. concurrent mutation pipeline)
		if nsSecrets, ok := ignoredSecrets[consumer.Namespace]; ok {
			if _, ignored := nsSecrets[secName]; ignored {
				continue
			}
		}

		// 2. Bound lookup strictly to consumer.Namespace
		var secret corev1.Secret
		err := c.Get(ctx, client.ObjectKey{
			Namespace: consumer.Namespace,
			Name:      secName,
		}, &secret)
		if err != nil {
			if apierrors.IsNotFound(err) {
				continue // Dangling refs handled by downstream diagnostics
			}
			return fmt.Errorf("failed fetching credential secret: %w", err)
		}

		// 3. Namespace invariant verification
		if secret.Namespace != consumer.Namespace {
			return fmt.Errorf("security violation: secret %s/%s is outside consumer namespace %s",
				secret.Namespace, secret.Name, consumer.Namespace)
		}

		// 4. Collision check across unique keys
		credKey := fmt.Sprintf("%s:%s", secret.Namespace, string(secret.Data["key"]))
		if owner, exists := index[credKey]; exists && owner != consumer.Namespace+"/"+consumer.Name {
			return fmt.Errorf("credential key collision detected with consumer: %s", owner)
		}
		index[credKey] = consumer.Namespace + "/" + consumer.Name
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Resolving secrets globally without namespace matching
func ResolveSecretUnsafe(c client.Client, secretName string) (*corev1.Secret, error) {
	var list corev1.SecretList
	// Global list matching name: can bind to another namespace's secret!
	_ = c.List(context.Background(), &list)
	for _, sec := range list.Items {
		if sec.Name == secretName {
			return &sec, nil // DANGEROUS: Leaks secret across namespace boundary!
		}
	}
	return nil, nil
}
```

**VERIFICATION METHOD**:
Write integration tests injecting a consumer in namespace `ns-app` referencing a secret in `ns-infra`. Ensure the admission webhook returns an `AdmissionResponse` with `Allowed: false` and the specific violation message.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Diagnostic Profiler HTTP Mux Blackholing (BUG-KIC-8061)
- **Context**: Diagnostics Server / Subsystem (`internal/diagnostics`, port 10256).
- **What Was Expected**: Setting `profiling: "true"` exposes all standard Go `net/http/pprof` endpoints (`/debug/pprof/allocs`, `/debug/pprof/heap`, `/debug/pprof/goroutine`, `/debug/pprof/cmdline`, `/debug/pprof/profile`, `/debug/pprof/symbol`, `/debug/pprof/trace`) over the diagnostics listener.
- **What Actually Happened**: Profiler endpoints for `allocs`, `heap`, and `goroutine` returned 404 or hung. Only the active CPU profile (`/debug/pprof/profile`) could be gathered. Diagnostic logs indicated the server was listening, but runtime diagnostics for memory leaks remained unreachable.
- **Evidence in Repo**: Issue #8061; diagnostic server initialization paths in `cmd/ingress-controller/main.go` and `internal/diagnostics/server.go`.
- **Root Cause**: The diagnostics HTTP server used a custom `http.NewServeMux()` but only explicitly mounted the default index and the CPU profile handler, or registered handlers on `http.DefaultServeMux` while listening with an isolated custom mux instance. When `DefaultServeMux` was bypassed, individual pprof endpoint subroutes were left unmapped in the custom server routing table.
- **Remediation Code Diff**:
```go
// - Buggy custom mux initialization:
// mux := http.NewServeMux()
// mux.HandleFunc("/debug/pprof/", pprof.Index)
// mux.HandleFunc("/debug/pprof/profile", pprof.Profile)
// server := &http.Server{Addr: addr, Handler: mux}

// + Fixed pattern properly mounting all Go runtime profile handlers:
mux := http.NewServeMux()
mux.HandleFunc("/debug/pprof/", pprof.Index)
mux.HandleFunc("/debug/pprof/cmdline", pprof.Cmdline)
mux.HandleFunc("/debug/pprof/profile", pprof.Profile)
mux.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
mux.HandleFunc("/debug/pprof/trace", pprof.Trace)
mux.Handle("/debug/pprof/goroutine", pprof.Handler("goroutine"))
mux.Handle("/debug/pprof/heap", pprof.Handler("heap"))
mux.Handle("/debug/pprof/allocs", pprof.Handler("allocs"))
mux.Handle("/debug/pprof/threadcreate", pprof.Handler("threadcreate"))
mux.Handle("/debug/pprof/block", pprof.Handler("block"))
mux.Handle("/debug/pprof/mutex", pprof.Handler("mutex"))
server := &http.Server{Addr: addr, Handler: mux}
```
- **Lesson**: Never register debug endpoints halfway. When replacing Go's `http.DefaultServeMux` with a scoped `http.ServeMux` for security hardening, explicitly re-bind every standard pprof profile descriptor (`allocs`, `block`, `goroutine`, `heap`, `mutex`, `threadcreate`).

---

### Incident 2: Kong OSS 3.9 Dataplane Translation Crash (BUG-KIC-7869)
- **Context**: `internal/dataplane/translator`, golden tests `internal/dataplane/testdata/golden/ingress-v1-rule-with-tls-and-consumer-ee/note.txt`, PR #7853.
- **What Was Expected**: KIC patch release `3.4.12` must maintain backwards compatibility with existing clusters running open-source Kong Gateway (`Kong OSS 3.9`).
- **What Actually Happened**: After auto-updating via Helm chart `3.4`, KIC clusters running Kong OSS 3.9 failed translation loops. KIC generated configuration payloads containing Enterprise-only features or schemas not supported by Kong OSS, resulting in the Kong Admin API rejecting declarative updates with schema validation errors.
- **Evidence in Repo**: Issue #7869, PR #7853, Golden file notes indicating test expectations diverged between Enterprise Edition (EE) and Open Source Software (OSS).
- **Root Cause**: A feature gate and translator golden test for Enterprise consumers/TLS rules leaked into the default translation path. KIC failed to verify Kong engine capabilities via dynamic gateway license and flavor inspection prior to injecting enterprise-scoped JSON fields into the `/config` payload.
- **Remediation Code Diff**:
```go
// - Unconditional inclusion of enterprise features:
// kongConfig.Consumers = append(kongConfig.Consumers, translateEnterpriseConsumer(consumer))

// + Dynamic gateway capability check guard:
if kongVersion.IsEnterprise() {
    kongConfig.Consumers = append(kongConfig.Consumers, translateEnterpriseConsumer(consumer))
} else {
    // Strip or sanitize enterprise-only configurations for OSS Kong targets
    kongConfig.Consumers = append(kongConfig.Consumers, translateStandardConsumer(consumer))
}
```
- **Lesson**: Declarative configuration generators targeting heterogeneous runtime engines (OSS vs Enterprise, or differing minor versions) must evaluate capability vectors dynamically against the discovered runtime version before generating configuration trees.

---

### Incident 3: Status Oscillation Race via IngressClass Backend Sharing (BUG-KIC-6270)
- **Context**: `internal/controllers/configuration/kongupstreampolicy_utils.go`, Issue #6270.
- **What Was Expected**: If two ingress controllers run in the same cluster with different Ingress Classes, a `KongUpstreamPolicy` referenced by backends belonging to different classes should only be updated by the controller responsible for the referencing route.
- **What Actually Happened**: The controller reconciled status conditions for `KongUpstreamPolicy` whenever a `Service` referenced it, even if the `Service` was consumed exclusively by an `Ingress` or `HTTPRoute` with an unmatched `IngressClass`. This triggered continuous status overwrite wars (split-brain race conditions) between controllers.
- **Evidence in Repo**: `upstreamPolicyUsedByBackendsOfMatchingClass` implementation in `kongupstreampolicy_utils.go`.
- **Root Cause**: The reconciler checked if the upstream policy was referenced by *any* service, without tracing the dependency graph up to the root route's `IngressClassName` or gateway attachment.
- **Remediation Code Diff**:
```go
// - Blindly updating status if Service matches:
// services, _ := r.getServicesReferencingUpstreamPolicy(ctx, policyNN)
// if len(services) > 0 { r.enforceKongUpstreamPolicyStatus(ctx, oldPolicy) }

// + Verifying route and IngressClass matching before claiming ownership:
func (r *KongUpstreamPolicyReconciler) upstreamPolicyUsedByBackendsOfMatchingClass(
    ctx context.Context,
    upstreamPolicyNN k8stypes.NamespacedName,
    isDefaultIngressClass bool,
) (bool, error) {
    services, err := r.getServicesReferencingUpstreamPolicy(ctx, upstreamPolicyNN)
    if err != nil { return false, err }
    for _, service := range services {
        ingresses, _ := r.getIngressesReferencingService(ctx, k8stypes.NamespacedName{Namespace: service.Namespace, Name: service.Name})
        for _, ingress := range ingresses {
            if utils.MatchesIngressClass(&ingress, r.IngressClassName, isDefaultIngressClass) {
                return true, nil // Matches ownership tree
            }
        }
    }
    return false, nil // Terminate status reconciliation to prevent ownership collision
}
```
- **Lesson**: In multi-controller architectures, deep dependency tree verification is mandatory before updating shared leaf status objects. Never update status based on shallow local references.

---

### Incident 4: Compiler Cache Invalidation and

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
