# Domain L — Deployment & Operations Intelligence: Deployment & Operations Intelligence: loft-sh-vcluster-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "loft-sh-vcluster-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T23:06:25.024Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-loft-sh-vcluster-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [loft-sh-vcluster-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T23:06:25.024Z`  
> **Learning ID**: `LEARN-EVO-loft-sh-vcluster-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain L (Deployment & Operations Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from loft-sh-vcluster-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/loft-sh-vcluster-learnings.md`  
> **Source**: github ([https://github.com/loft-sh/vcluster](https://github.com/loft-sh/vcluster))  
> **Source Version**: `d2308aec`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T23:06:18.369Z  
> **Learning ID**: `learn-github-loft-sh-vcluster`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): loft-sh/vcluster

> **Canonical Artifact**: `07_PROJECT_LEARNING/loft-sh-vcluster-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/loft-sh/vcluster](https://github.com/loft-sh/vcluster))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T23:06:18.364Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `loft-sh/vcluster`
- **Description**: vCluster creates tenant clusters: fully isolated environments delivered as managed Kubernetes, or as the foundation for Slurm, Ray, Run:ai and inference clusters. Each gets its own API server, CRDs and RBAC, and runs on an existing cluster or standalone on bare metal. CNCF Certified Kubernetes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 11431 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/vclusterctl/cmd/platform/list/utils.go`
```
package list

import (
	"encoding/json"

	"github.com/loft-sh/log"
	"github.com/loft-sh/log/table"
	"github.com/sirupsen/logrus"
)

func printJSON(logger log.Logger, value []map[string]string) error {
	bytes, err := json.MarshalIndent(value, "", "    ")
	if err != nil {
		return err
	}
	logger.WriteString(logrus.InfoLevel, string(bytes)+"\n")
	return nil
}

// PrintData is a generic function that prints data in different formats (JSON or table).
// It takes a logger for output, an output type (json/table), a list of headers, a slice of items,
// and a function to extract values from each item.
func PrintData[T any](logger log.Logger, outputType string, headers []string, items []T, getValues func(T) []string) error {
	var err error
	switch outputType {
	case "json":
		// Convert items into a map using headers and value extractor function
		itemsMap := toMap(headers, items, getValues)

		err = printJSON(logger, itemsMap)
	case "table", "default":
		// Convert items into a 2D slice of values
		values := toValues(items, getValues)

		table.PrintTable(logger, headers, values)
	}
	return err
}

func toValues[T any](items []T, getValues func(T) []string) [][]string {
	values := make([][]string, len(items))
	for i, item := range items {
		values[i] = getValues(item)
	}
	return values
}

// toMap converts a slice of items into a slice of maps, where each map represents an item with
// keys from headers and values extracted using the getValues function.
func toMap[T any](headers []string, items []T, getValues func(T) []string) []map[string]string {
	var projectsMap []map[string]string
	for _, item := range items {
		values := getValues(item)
		dataMap := make(map[string]string)
		for i, header := range headers {
			if i < len(values) { // Ensure values exist for the given index
				dataMap[header] = values[i]
			}
		}
		projectsMap = append(projectsMap, dataMap)
	}
	return projectsMap
}

```

### Core Architecture Module: `pkg/cli/util/args.go`
```
package util

import (
	"errors"
	"fmt"
	"strings"

	"github.com/loft-sh/log"
	"github.com/loft-sh/log/survey"
	"github.com/loft-sh/log/terminal"
	"github.com/spf13/cobra"

	agentstoragev1 "github.com/loft-sh/agentapi/v5/pkg/apis/loft/storage/v1"
)

var (
	NamespaceNameOnlyUseLine   string
	NamespaceNameOnlyValidator cobra.PositionalArgs

	VClusterNameOnlyUseLine string

	VClusterNameOnlyValidator cobra.PositionalArgs
)

var (
	ErrNonInteractive   = errors.New("terminal is not interactive")
	ErrTooManyArguments = errors.New("too many arguments specified")

	// prompt responses
	PositiveResponse = "yes"
	NegativeResponse = "no"
)

const (
	InstanceVirtualClusterDBConnectorSynced agentstoragev1.ConditionType = "DBConnectorSynced"

	DBConnectorSecretNotFound string = "DBConnectorSecretNotFound"
)

func init() {
	NamespaceNameOnlyUseLine, NamespaceNameOnlyValidator = NamedPositionalArgsValidator(true, true, "NAMESPACE_NAME")
	VClusterNameOnlyUseLine, VClusterNameOnlyValidator = NamedPositionalArgsValidator(true, true, "VCLUSTER_NAME")
}

// NamedPositionalArgsValidator returns a cobra.PositionalArgs that returns a helpful
// error message if the arg number doesn't match.
// It also returns a string that can be appended to the cobra useline
//
// Example output for extra arguments with :
//
//	$ command arg asdf
//	[fatal]  command ARG_1 [flags]
//	Invalid Args: received 2 arguments, expected 1, extra arguments: "asdf"
//	Run with --help for more details
//
// Example output for missing arguments:
//
//	$ command
//	[fatal]  command ARG_1 [flags]
//	Invalid Args: received 0 arguments, expected 1, please specify missing: "ARG_!"
//	Run with --help for more details on arguments
func NamedPositionalArgsValidator(failMissing, failExtra bool, expectedArgs ...string) (string, cobra.PositionalArgs) {
	return " " + strings.Join(expectedArgs, " "), func(cmd *cobra.Command, args []string) error {
		numExpectedArgs := len(expectedArgs)
		numArgs := len(args)
		numMissing := numExpectedArgs - numArgs

		if numMissing == 0 {
			return nil
		}

		// didn't receive as many arguments as expected
		if numMissing > 0 && failMissing {
			// the last numMissing expectedArgs
			missingKeys := strings.Join(expectedArgs[len(expectedArgs)-(numMissing):], ", ")
			return fmt.Errorf("%s\nInvalid Args: received %d arguments, expected %d, please specify missing: %q\nRun with --help for more details on arguments", cmd.UseLine(), numArgs, numExpectedArgs, missingKeys)
		}

		// received more than expected
		if numMissing < 0 && failExtra {
			// received more than expected
			numExtra := -numMissing
			// the last numExtra args
			extraValues := strings.Join(args[len(args)-numExtra:], ", ")
			return fmt.Errorf("%s\nInvalid Args: received %d arguments, expected %d, extra arguments: %q\nRun with --help for more details on arguments", cmd.UseLine(), numArgs, numExpectedArgs, extraValues)
		}

		return nil
	}
}

// PromptForArgs expects that the terminal is interactive and the number of args, matched the number of argNames, in the
// order they should appear and will prompt one by one for the missing args adding them to the args slice and returning
// a new set for a command to use. It returns the args, rather than a nil slice so they're unaltered in error cases.
func PromptForArgs(l log.Logger, args []string, argNames ...string) ([]string, error) {
	if !terminal.IsTerminalIn {
		return args, ErrNonInteractive
	}
	if len(args) > len(argNames) {
		return args, ErrTooManyArguments
	}

	if len(args) == len(argNames) {
		return args, nil
	}

	for i := range argNames[len(args):] {
		answer, err := l.Question(&survey.QuestionOptions{
			Question: fmt.Sprintf("Please specify %s", argNames[i]),
		})
		if err != nil {
			return args, err
		}
		args = append(args, answer)
	}

	return args, nil
}

```

### Core Architecture Module: `pkg/config/coredns_plugin_validation.go`
```
package config

import (
	"fmt"
	"strings"

	vclusterconfig "github.com/loft-sh/vcluster/config"
)

func validateMappings(resolveDNS []vclusterconfig.ResolveDNS) error {
	for i, mapping := range resolveDNS {
		// parse service format
		options := 0
		if mapping.Service != "" {
			options++
			if strings.Count(mapping.Service, "/") != 1 {
				return fmt.Errorf("error validating networking.resolveDNS[%d].service: expected format namespace/name, but got %s", i, mapping.Service)
			}
		}
		if mapping.Hostname != "" {
			if strings.Count(mapping.Hostname, "*") > 1 {
				return fmt.Errorf("error validating networking.resolveDNS[%d].hostname: can only contain a maximum of one wildcard, but got %s", i, mapping.Hostname)
			} else if strings.Count(mapping.Hostname, "*") == 1 {
				if mapping.Target.Hostname == "" {
					return fmt.Errorf("error validating networking.resolveDNS[%d].hostname: when using wildcard hostname, target.hostname is required", i)
				} else if strings.Count(mapping.Target.Hostname, "*") != 1 {
					return fmt.Errorf("error validating networking.resolveDNS[%d].hostname: when using wildcard hostname, target.hostname needs to contain a single wildcard as well", i)
				}

				if !strings.HasPrefix(mapping.Hostname, "*") && !strings.HasSuffix(mapping.Hostname, "*") {
					return fmt.Errorf("error validating networking.resolveDNS[%d].hostname: when using wildcard hostname, needs to be as a suffix or prefix, but got %s", i, mapping.Hostname)
				}
			}

			options++
		}
		if mapping.Namespace != "" {
			if mapping.Target.HostNamespace == "" {
				return fmt.Errorf("error validating networking.resolveDNS[%d].namespace: when using namespace, target.hostNamespace is required", i)
			}

			options++
		} else if mapping.Target.HostNamespace != "" {
			return fmt.Errorf("error validating networking.resolveDNS[%d]: when using target.hostNamespace, .namespace is required", i)
		}

		if options == 0 {
			return fmt.Errorf("at least one option required for networking.resolveDNS[%d]", i)
		} else if options > 1 {
			return fmt.Errorf("only a single option allowed for networking.resolveDNS[%d]", i)
		}

		// validate targets
		err := validateTarget(mapping.Target)
		if err != nil {
			return fmt.Errorf("error validating networking.resolveDNS[%d].to", i)
		}
	}

	return nil
}

func validateTarget(target vclusterconfig.ResolveDNSTarget) error {
	options := 0
	if target.Hostname != "" {
		options++

		if strings.Count(target.Hostname, "*") > 1 {
			return fmt.Errorf("target can only contain a maximum of one wildcard, but got %s", target.Hostname)
		} else if strings.Count(target.Hostname, "*") == 1 && !strings.HasPrefix(target.Hostname, "*") && !strings.HasSuffix(target.Hostname, "*") {
			return fmt.Errorf("when using wildcard hostname, needs to be as a suffix or prefix, but got %s", target.Hostname)
		}
	}
	if target.IP != "" {
		options++
	}
	if target.HostNamespace != "" {
		options++
	}
	if target.HostService != "" {
		options++

		// check if service is defined with the namespace/name format
		if strings.Count(target.HostService, "/") != 1 {
			return fmt.Errorf("expected namespace/name format for .to.service, but got %s", target.HostService)
		}
	}
	if target.VClusterService != "" {
		options++

		// check if vcluster service is defined with namespace/name format
		if strings.Count(target.VClusterService, "/") != 3 {
			return fmt.Errorf("expected hostNamespace/vClusterName/vClusterNamespace/vClusterService format for .to.vClusterService, but got %s", target.VClusterService)
		}
	}
	if options == 0 {
		return fmt.Errorf("at least one option required for .to")
	} else if options > 1 {
		return fmt.Errorf("only a single option allowed for .to")
	}

	return nil
}

```

### Core Architecture Module: `pkg/constants/coredns.go`
```
package constants

// Please refer to https://github.com/coredns/deployment/blob/master/kubernetes/CoreDNS-k8s_version.md

var CoreDNSVersionMap = map[string]string{
	"1.36": "coredns/coredns:1.14.2",
	"1.35": "coredns/coredns:1.14.1",
	"1.34": "coredns/coredns:1.12.1",
	"1.33": "coredns/coredns:1.12.0",
	"1.32": "coredns/coredns:1.11.3",
	"1.31": "coredns/coredns:1.11.3",
	"1.30": "coredns/coredns:1.11.3",
}

var (
	CoreDNSLabelKey   = "k8s-app"
	CoreDNSLabelValue = "vcluster-kube-dns"
)

```

### Core Architecture Module: `pkg/controllers/coredns/autoscaler.go`
```
package coredns

import (
	"context"
	"fmt"

	"github.com/loft-sh/vcluster/config"
	"github.com/loft-sh/vcluster/pkg/constants"
	"github.com/loft-sh/vcluster/pkg/util/loghelper"
	appsv1 "k8s.io/api/apps/v1"
	corev1 "k8s.io/api/core/v1"
	kerrors "k8s.io/apimachinery/pkg/api/errors"
	"k8s.io/apimachinery/pkg/types"
	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/builder"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/controller"
	"sigs.k8s.io/controller-runtime/pkg/event"
	"sigs.k8s.io/controller-runtime/pkg/handler"
	"sigs.k8s.io/controller-runtime/pkg/predicate"
	"sigs.k8s.io/controller-runtime/pkg/reconcile"
)

const DeploymentName = "coredns"

// AutoscalerReconciler keeps the replica count of the coredns deployment
// proportional to the number of nodes in the cluster.
type AutoscalerReconciler struct {
	client.Client
	Log    loghelper.Logger
	Config config.CoreDNSAutoscaling
}

func (r *AutoscalerReconciler) Reconcile(ctx context.Context, _ ctrl.Request) (ctrl.Result, error) {
	deployment := &appsv1.Deployment{}
	err := r.Get(ctx, types.NamespacedName{Namespace: Namespace, Name: DeploymentName}, deployment)
	if kerrors.IsNotFound(err) {
		// nothing to scale yet, the deployment triggers a reconcile once it is created
		return ctrl.Result{}, nil
	} else if err != nil {
		return ctrl.Result{}, fmt.Errorf("get coredns deployment: %w", err)
	}

	// the nodes are only counted, so skip copying every node out of the cache
	nodes := &corev1.NodeList{}
	if err := r.List(ctx, nodes, client.UnsafeDisableDeepCopy); err != nil {
		return ctrl.Result{}, fmt.Errorf("list nodes: %w", err)
	}

	desired := DesiredReplicas(len(nodes.Items), r.Config)
	if deployment.Spec.Replicas != nil && *deployment.Spec.Replicas == desired {
		return ctrl.Result{}, nil
	}

	beforeChanges := deployment.DeepCopy()
	deployment.Spec.Replicas = &desired
	if err := r.Patch(ctx, deployment, client.MergeFrom(beforeChanges)); err != nil {
		return ctrl.Result{}, fmt.Errorf("scale coredns deployment to %d replicas: %w", desired, err)
	}

	r.Log.Infof("scaled coredns deployment to %d replicas for %d nodes", desired, len(nodes.Items))
	return ctrl.Result{}, nil
}

// DesiredReplicas returns the number of coredns replicas to run for the given
// number of nodes: one replica for every nodesPerReplica nodes, rounded up and
// kept between minReplicas and maxReplicas.
//
// Every node counts, also a cordoned or NotReady one. Its pods keep running and
// keep resolving names, and counting only Ready nodes would scale DNS down at
// the moment many nodes lose their connection to the control plane.
func DesiredReplicas(nodes int, autoscaling config.CoreDNSAutoscaling) int32 {
	// minReplicas keeps DNS running when a node fails. With fewer than two nodes,
	// a second replica would run on the same node and fail with it, so a single
	// replica serves.
	if nodes <= 1 {
		return 1
	}

	// config validation rejects a ratio below 1, this only keeps a zero value from dividing by zero
	nodesPerReplica := max(autoscaling.NodesPerReplica, 1)
	replicas := (nodes + nodesPerReplica - 1) / nodesPerReplica
	replicas = max(replicas, autoscaling.MinReplicas)
	if autoscaling.MaxReplicas > 0 {
		replicas = min(replicas, autoscaling.MaxReplicas)
	}

	return int32(replicas)
}

// SetupWithManager adds the controller to the manager
func (r *AutoscalerReconciler) SetupWithManager(mgr ctrl.Manager) error {
	request := reconcile.Request{NamespacedName: types.NamespacedName{Namespace: Namespace, Name: DeploymentName}}

	// only the coredns deployment is scaled. A status update does not change its replica count,
	// so only react when its spec changed, for example because something else scaled it.
	isCoreDNSDeployment := predicate.NewPredicateFuncs(func(object client.Object) bool {
		return object.GetNamespace() == request.Namespace && object.GetName() == request.Name
	})

	// the number of nodes only changes when a node is created or deleted. Skipping node
	// updates keeps the status heartbeats of a large fleet out of the work queue.
	nodeCountChanged := predicate.Funcs{
		CreateFunc:  func(event.CreateEvent) bool { return true },
		DeleteFunc:  func(event.DeleteEvent) bool { return true },
		UpdateFunc:  func(event.UpdateEvent) bool { return false },
		GenericFunc: func(event.GenericEvent) bool { return false },
	}
	enqueueDeployment := handler.EnqueueRequestsFromMapFunc(func(context.Context, client.Object) []reconcile.Request {
		return []reconcile.Request{request}
	})

	return ctrl.NewControllerManagedBy(mgr).
		WithOptions(controller.Options{
			CacheSyncTimeout: constants.DefaultCacheSyncTimeout,
		}).
		Named("coredns_autoscaler").
		For(&appsv1.Deployment{}, builder.WithPredicates(isCoreDNSDeployment, predicate.GenerationChangedPredicate{})).
		Watches(&corev1.Node{}, enqueueDeployment, builder.WithPredicates(nodeCountChanged)).
		Complete(r)
}

```

### Core Architecture Module: `pkg/controllers/coredns/nodehosts.go`
```
package coredns

import (
	"context"
	"fmt"
	"sort"
	"strings"
	"time"

	"github.com/loft-sh/vcluster/pkg/constants"
	"github.com/loft-sh/vcluster/pkg/util/loghelper"
	corev1 "k8s.io/api/core/v1"
	kerrors "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/types"
	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/builder"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/controller"
	"sigs.k8s.io/controller-runtime/pkg/handler"
	"sigs.k8s.io/controller-runtime/pkg/predicate"
	"sigs.k8s.io/controller-runtime/pkg/reconcile"
)

const (
	Namespace     = "kube-system"
	ConfigMapName = "coredns"
	NodeHostsKey  = "NodeHosts"
)

type NodeHostsReconciler struct {
	client.Client
	Log loghelper.Logger
}

func (r *NodeHostsReconciler) Reconcile(ctx context.Context, _ ctrl.Request) (ctrl.Result, error) {
	// prepare the value of NodeHosts key
	nodehosts, err := r.compileNodeHosts(ctx)
	if err != nil {
		return ctrl.Result{RequeueAfter: time.Second}, err
	}

	// create or patch configmap preserving other data keys (Corefile)
	configmap := &corev1.ConfigMap{ObjectMeta: metav1.ObjectMeta{
		Namespace: Namespace,
		Name:      ConfigMapName,
	}}
	err = r.Client.Get(ctx, client.ObjectKeyFromObject(configmap), configmap)
	if kerrors.IsNotFound(err) {
		r.Log.Debugf("%s/%s Configmap not found, CoreDNS is not fully configured", ConfigMapName, Namespace)
		return ctrl.Result{RequeueAfter: time.Second}, nil
	}

	beforeChanges := configmap.DeepCopy()
	if configmap.Data == nil {
		configmap.Data = map[string]string{}
	}
	if configmap.Data[NodeHostsKey] == nodehosts {
		// no change => no patching is required
		return ctrl.Result{}, nil
	}

	configmap.Data[NodeHostsKey] = nodehosts
	err = r.Client.Patch(ctx, configmap, client.MergeFrom(beforeChanges))
	if err != nil {
		return ctrl.Result{RequeueAfter: time.Second}, err
	}
	return ctrl.Result{}, nil
}

func (r *NodeHostsReconciler) compileNodeHosts(ctx context.Context) (string, error) {
	nodehosts := []string{}
	nodes := &corev1.NodeList{}
	err := r.Client.List(ctx, nodes)
	if err != nil {
		return "", err
	}
	for _, node := range nodes.Items {
		// a dual-stack node reports one InternalIP per IP family; write a hosts
		// line for each so both A and AAAA lookups of the node hostname resolve
		var nodeAddresses []string
		nodeHostname := node.Name
		for _, address := range node.Status.Addresses {
			switch address.Type {
			case corev1.NodeInternalIP:
				if address.Address != "" {
					nodeAddresses = append(nodeAddresses, address.Address)
				}
			case corev1.NodeHostName:
				nodeHostname = address.Address
			default:
				// external IPs and DNS names are not written to NodeHosts
			}
		}
		for _, nodeAddress := range nodeAddresses {
			nodehosts = append(nodehosts, fmt.Sprintf("%s %s", nodeAddress, nodeHostname))
		}
	}
	sort.Strings(nodehosts)
	return strings.Join(nodehosts, "\n"), nil
}

// SetupWithManager adds the controller to the manager
func (r *NodeHostsReconciler) SetupWithManager(mgr ctrl.Manager) error {
	// creating a predicate to receive reconcile requests for coredns ConfigMap only
	p := func(object client.Object) bool {
		return object.GetNamespace() == Namespace && object.GetName() == ConfigMapName
	}
	funcs := predicate.NewPredicateFuncs(p)

	// use modified handler to avoid triggering reconcile for each Node
	eventHandler := handler.EnqueueRequestsFromMapFunc(func(_ context.Context, _ client.Object) []reconcile.Request {
		return []reconcile.Request{{
			NamespacedName: types.NamespacedName{Namespace: Namespace, Name: ConfigMapName},
		}}
	})

	return ctrl.NewControllerManagedBy(mgr).
		WithOptions(controller.Options{
			CacheSyncTimeout: constants.DefaultCacheSyncTimeout,
		}).
		Named("coredns_nodehosts").
		For(&corev1.ConfigMap{}, builder.WithPredicates(funcs, predicate.ResourceVersionChangedPredicate{})).
		Watches(&corev1.Node{}, eventHandler).
		Complete(r)
}

```

### Core Architecture Module: `pkg/coredns/coredns.go`
```
package coredns

import (
	"context"
	"errors"
	"fmt"
	"os"
	"strings"

	"github.com/loft-sh/vcluster/config"
	"github.com/loft-sh/vcluster/pkg/constants"
	"github.com/loft-sh/vcluster/pkg/util/applier"
	appsv1 "k8s.io/api/apps/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/labels"
	"k8s.io/apimachinery/pkg/version"
	"k8s.io/client-go/kubernetes"
	"k8s.io/client-go/rest"
)

const (
	DefaultImage = "coredns/coredns:1.14.2"
	// DefaultImageRegistry is prepended to the CoreDNS image when no custom
	// image registry is configured, so the rendered image is always fully
	// qualified (registry-less names are not reliably resolved on all runtimes).
	DefaultImageRegistry = "docker.io"
	VarImage             = "IMAGE"
	VarHostDNS           = "HOST_CLUSTER_DNS"
	VarRunAsUser         = "RUN_AS_USER"
	VarRunAsNonRoot      = "RUN_AS_NON_ROOT"
	VarRunAsGroup        = "RUN_AS_GROUP"
	VarLogInDebug        = "LOG_IN_DEBUG"
	defaultUID           = int64(1001)
	defaultGID           = int64(1001)

	// VarReplicas is the replica count the coredns deployment is rendered with.
	VarReplicas = "REPLICAS"

	// initialAutoscaledReplicas is the replica count vCluster's own autoscaler
	// starts coredns with. It is what that autoscaler runs for a cluster without
	// nodes.
	initialAutoscaledReplicas = int32(1)
)

var ErrNoCoreDNSManifests = fmt.Errorf("no coredns manifests found")

// manifestOptions is what the caller of ApplyManifest knows about the cluster
// the manifests are applied to.
type manifestOptions struct {
	// liveDeployment is the coredns deployment that currently exists, or nil
	liveDeployment *appsv1.Deployment
}

// ManifestOption tells ApplyManifest about the cluster the manifests are applied to.
type ManifestOption func(options *manifestOptions)

// WithLiveDeployment passes the coredns deployment that currently exists in the
// cluster, or nil if there is none. While autoscaling is enabled, the manifest
// is rendered with the replica count of that deployment instead of
// controlPlane.coredns.deployment.replicas. Applying the manifest then leaves
// the count alone that an autoscaler has set.
func WithLiveDeployment(deployment *appsv1.Deployment) ManifestOption {
	return func(options *manifestOptions) {
		options.liveDeployment = deployment
	}
}

func ApplyManifest(ctx context.Context, config *config.Config, defaultImageRegistry string, inClusterConfig *rest.Config, serverVersion *version.Info, options ...ManifestOption) error {
	if !config.ControlPlane.CoreDNS.Enabled {
		return nil
	}

	// get the manifest variables
	vars := manifestVariables(config, defaultImageRegistry, serverVersion, options...)

	// process the corefile and manifests
	output, err := processManifests(vars, config)
	if err != nil {
		return err
	}

	return applier.ApplyManifest(ctx, inClusterConfig, output)
}

// manifestVariables returns the variables the coredns manifests are rendered with.
func manifestVariables(vConfig *config.Config, defaultImageRegistry string, serverVersion *version.Info, options ...ManifestOption) map[string]any {
	opts := &manifestOptions{}
	for _, option := range options {
		option(opts)
	}

	vars := getManifestVariables(defaultImageRegistry, serverVersion)
	vars[VarReplicas] = deploymentReplicas(vConfig.ControlPlane.CoreDNS, opts.liveDeployment)
	return vars
}

// deploymentReplicas returns the replica count the coredns deployment is rendered with.
//
// Without autoscaling it is controlPlane.coredns.deployment.replicas. With autoscaling it is
// the count of the live deployment, so that applying the manifest does not undo what an
// autoscaler has set. Without a live deployment it is the count the autoscaler takes over from.
func deploymentReplicas(coreDNS config.CoreDNS, liveDeployment *appsv1.Deployment) int32 {
	// Never create coredns without a replica. A count of 0 used to render no count at
	// all, which the API server defaults to 1.
	configured := int32(max(coreDNS.Deployment.Replicas, 1))
	if !coreDNS.Deployment.Autoscaling.Enabled {
		return configured
	}

	if liveDeployment != nil && liveDeployment.Spec.Replicas != nil {
		return *liveDeployment.Spec.Replicas
	}

	// vCluster's own autoscaler takes over from a single replica
	if coreDNS.NodeAutoscalingEnabled() {
		return initialAutoscaledReplicas
	}

	// an external autoscaler takes over from the configured count
	return configured
}

func getManifestVariables(defaultImageRegistry string, serverVersion *version.Info) map[string]any {
	var found bool
	vars := make(map[string]any)
	vars[VarImage], found = constants.CoreDNSVersionMap[fmt.Sprintf("%s.%s", serverVersion.Major, serverVersion.Minor)]
	if !found {
		vars[VarImage] = DefaultImage
	}
	if defaultImageRegistry != "" {
		vars[VarImage] = strings.TrimSuffix(defaultImageRegistry, "/") + "/" + vars[VarImage].(string)
	} else {
		// No custom registry configured: default to docker.io (ENGCP-588).
		vars[VarImage] = DefaultImageRegistry + "/" + vars[VarImage].(string)
	}
	vars[VarRunAsUser] = fmt.Sprintf("%v", GetUserID())
	vars[VarRunAsGroup] = fmt.Sprintf("%v", GetGroupID())
	if os.Getenv("DEBUG") == "true" {
		vars[VarLogInDebug] = "log"
	} else {
		vars[VarLogInDebug] = ""
	}
	vars[VarHostDNS] = getNameserver()
	return vars
}

func getNameserver() string {
	raw, err := os.ReadFile("/etc/resolv.conf")
	if err != nil {
		return "/etc/resolv.conf"
	}

	nameservers := GetNameservers(raw)
	if len(nameservers) == 0 {
		return "/etc/resolv.conf"
	}

	return nameservers[0]
}

// GetGroupID retrieves the current group id and if the current process is running
// as root we fallback to GID 1001
func GetGroupID() int64 {
	gid := os.Getgid()
	if gid == 0 {
		return defaultGID
	}

	return int64(gid)
}

// GetUserID retrieves the current user id and if the current process is running
// as root we fallback to UID 1001
func GetUserID() int64 {
	uid := os.Getuid()
	if uid == 0 {
		return defaultUID
	}

	return int64(uid)
}

func DeleteCoreDNSComponents(ctx context.Context, client *kubernetes.Clientset, namespace string) error {
	labelSelector := labels.FormatLabels(map[string]string{constants.CoreDNSLabelKey: constants.CoreDNSLabelValue})

	var errs []error
	errs = append(errs, client.AppsV1().Deployments(namespace).DeleteCollection(ctx, metav1.DeleteOptions{}, metav1.ListOptions{LabelSelector: labelSelector}))
	errs = append(errs, client.CoreV1().Pods(namespace).DeleteCollection(ctx, metav1.DeleteOptions{}, metav1.ListOptions{LabelSelector: labelSelector}))

	services, err := client.CoreV1().Services(namespace).List(ctx, metav1.ListOptions{LabelSelector: labelSelector})
	if err != nil {
		errs = append(errs, err)
	} else {
		if len(services.Items) != 0 {
			for _, svc := range services.Items {
				errs = append(errs, client.CoreV1().Services(namespace).Delete(ctx, svc.Name, metav1.DeleteOptions{}))
			}
		}
	}

	return errors.Join(errs...)
}

```

### Core Architecture Module: `pkg/coredns/resolv.go`
```
package coredns

import (
	"bytes"
	"regexp"
)

var (
	ipv4NumBlock = `(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)`
	ipv4Address  = `(` + ipv4NumBlock + `\.){3}` + ipv4NumBlock
	// This is not an IPv6 address verifier as it will accept a super-set of IPv6, and also
	// will *not match* IPv4-Embedded IPv6 Addresses (RFC6052), but that and other variants
	// -- e.g. other link-local types -- either won't work in containers or are unnecessary.
	// For readability and sufficiency for Docker purposes this seemed more reasonable than a
	// 1000+ character regexp with exact and complete IPv6 validation
	ipv6Address = `([0-9A-Fa-f]{0,4}:){2,7}([0-9A-Fa-f]{0,4})(%\w+)?`
	nsRegexp    = regexp.MustCompile(`^\s*nameserver\s*((` + ipv4Address + `)|(` + ipv6Address + `))\s*$`)
)

// GetNameservers returns nameservers (if any) listed in /etc/resolv.conf
func GetNameservers(resolvConf []byte) []string {
	nameservers := []string{}
	for _, line := range getLines(resolvConf, []byte("#")) {
		ns := nsRegexp.FindSubmatch(line)
		if len(ns) > 0 {
			nameservers = append(nameservers, string(ns[1]))
		}
	}
	return nameservers
}

// getLines parses input into lines and strips away comments.
func getLines(input []byte, commentMarker []byte) [][]byte {
	lines := bytes.Split(input, []byte("\n"))
	var output [][]byte
	for _, currentLine := range lines {
		var commentIndex = bytes.Index(currentLine, commentMarker)
		if commentIndex == -1 {
			output = append(output, currentLine)
		} else {
			output = append(output, currentLine[:commentIndex])
		}
	}
	return output
}

```

### Core Architecture Module: `pkg/coredns/template.go`
```
package coredns

import (
	"bytes"
	"encoding/json"
	"fmt"
	"strings"
	"text/template"

	"github.com/loft-sh/vcluster/config"
	"sigs.k8s.io/yaml"
)

const corednsCorefile = `{{- if .Values.controlPlane.coredns.overwriteConfig }}
{{ .Values.controlPlane.coredns.overwriteConfig }}
{{- else }}
.:1053 {
    errors
    health
    ready
    {{- if and .Values.controlPlane.coredns.embedded .Values.networking.resolveDNS }}
    vcluster
    {{- end }}
    {{- if .Values.networking.advanced.proxyKubelets.byHostname }}
    rewrite name regex .*\.nodes\.vcluster\.com kubernetes.default.svc.cluster.local
    {{- end }}
    kubernetes{{ if and (.Values.networking.advanced.clusterDomain) (ne .Values.networking.advanced.clusterDomain "cluster.local") }} {{ .Values.networking.advanced.clusterDomain }}{{ end }} cluster.local in-addr.arpa ip6.arpa {
        {{- if .Values.controlPlane.coredns.embedded }}
        kubeconfig /data/vcluster/admin.conf
        {{- end }}
        pods insecure
        {{- if .Values.networking.advanced.fallbackHostCluster }}
        fallthrough cluster.local in-addr.arpa ip6.arpa
        {{- else }}
        fallthrough in-addr.arpa ip6.arpa
        {{- end }}
    }
    hosts /etc/coredns/NodeHosts {
        ttl 60
        reload 15s
        fallthrough
    }
    prometheus :9153
    {{- if .Values.networking.advanced.fallbackHostCluster }}
    forward . {{ .HOST_CLUSTER_DNS }}
    {{- else if .Values.policies.networkPolicy.enabled }}
    forward . /etc/resolv.conf {{ .Values.policies.networkPolicy.fallbackDns }} {
        policy sequential
    }
    {{- else }}
    forward . /etc/resolv.conf
    {{- end }}
    cache 30
    loop
    {{- if not .Values.controlPlane.coredns.embedded }}
    reload
    {{- end }}
    loadbalance
}

import /etc/coredns/custom/*.server
{{- end }}`

const corednsManifests = `{{- if .Values.controlPlane.coredns.overwriteManifests }}
{{ .Values.controlPlane.coredns.overwriteManifests }}
{{- else if .Values.controlPlane.coredns.embedded }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  NodeHosts: ""
---
apiVersion: v1
kind: Service
metadata:
  name: kube-dns
  namespace: kube-system
  annotations:
    prometheus.io/port: "9153"
    prometheus.io/scrape: "true"
    {{- if .Values.controlPlane.coredns.service.annotations }}
{{ toYaml .Values.controlPlane.coredns.service.annotations | indent 4 }}
    {{- end }}
  labels:
    k8s-app: vcluster-kube-dns
    kubernetes.io/cluster-service: "true"
    kubernetes.io/name: "CoreDNS"
    {{- if .Values.controlPlane.coredns.service.labels }}
{{ toYaml .Values.controlPlane.coredns.service.labels | indent 4 }}
    {{- end }}
spec:
{{ toYaml .Values.controlPlane.coredns.service.spec | indent 2 }}
{{- if not .Values.controlPlane.coredns.service.spec.ports }}
  ports:
    - name: dns
      port: 53
      targetPort: 1053
      protocol: UDP
    - name: dns-tcp
      port: 53
      targetPort: 1053
      protocol: TCP
    - name: metrics
      port: 9153
      protocol: TCP
{{- end }}
{{- else }}
apiVersion: v1
kind: ServiceAccount
metadata:
  name: coredns
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: system:coredns
rules:
  - apiGroups:
      - ""
    resources:
      - endpoints
      - services
      - pods
      - namespaces
    verbs:
      - list
      - watch
  - apiGroups:
      - discovery.k8s.io
    resources:
      - endpointslices
    verbs:
      - list
      - watch
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  annotations:
    rbac.authorization.kubernetes.io/autoupdate: "true"
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: system:coredns
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:coredns
subjects:
  - kind: ServiceAccount
    name: coredns
    namespace: kube-system
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |-
{{ .Corefile | indent 4 }}
  NodeHosts: ""
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: coredns
  namespace: kube-system
  {{- if .Values.controlPlane.coredns.deployment.annotations }}
  annotations:
{{ toYaml .Values.controlPlane.coredns.deployment.annotations | indent 4 }}
  {{- end }}
  labels:
    k8s-app: vcluster-kube-dns
    kubernetes.io/name: "CoreDNS"
    {{- if .Values.controlPlane.coredns.deployment.labels }}
{{ toYaml .Values.controlPlane.coredns.deployment.labels | indent 4 }}
    {{- end }}
spec:
  replicas: {{ .REPLICAS }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  selector:
    matchLabels:
      k8s-app: vcluster-kube-dns
  template:
    metadata:
      {{- if .Values.controlPlane.coredns.deployment.pods.annotations }}
      annotations:
{{ toYaml .Values.controlPlane.coredns.deployment.pods.annotations | indent 8 }}
      {{- end }}
      labels:
        k8s-app: vcluster-kube-dns
      {{- if .Values.controlPlane.coredns.deployment.pods.labels }}
{{ toYaml .Values.controlPlane.coredns.deployment.pods.labels | indent 8 }}
      {{- end }}
    spec:
      priorityClassName: "{{ .Values.controlPlane.coredns.priorityClassName }}"
      serviceAccountName: coredns
      nodeSelector:
        kubernetes.io/os: linux
        {{- if .Values.controlPlane.coredns.deployment.nodeSelector }}
{{ toYaml .Values.controlPlane.coredns.deployment.nodeSelector | indent 8 }}
        {{- end }}
      {{- if .Values.controlPlane.coredns.deployment.affinity }}
      affinity:
{{ toYaml .Values.controlPlane.coredns.deployment.affinity | indent 8 }}
      {{- end }}
      {{- if .Values.controlPlane.coredns.deployment.tolerations }}
      tolerations:
{{ toYaml .Values.controlPlane.coredns.deployment.tolerations | indent 8 }}
      {{- end }}
      {{- if .Values.controlPlane.coredns.deployment.topologySpreadConstraints }}
      topologySpreadConstraints:
{{ toYaml .Values.controlPlane.coredns.deployment.topologySpreadConstraints | indent 8 }}
      {{- end }}
      {{- if .Values.controlPlane.coredns.security.podSecurityContext }}
      securityContext:
{{ toYaml .Values.controlPlane.coredns.security.podSecurityContext | indent 8 }}
      {{- else }}
      {{- if .Values.policies.podSecurityStandard }}
      securityContext:
        seccompProfile:
          type: RuntimeDefault
      {{- end }}
      {{- end }}
      containers:
        - name: coredns
          {{- if .Values.controlPlane.coredns.deployment.image }}
          {{- if .Values.controlPlane.advanced.defaultImageRegistry }}
          image: {{ .Values.controlPlane.advanced.defaultImageRegistry }}/{{ .Values.controlPlane.coredns.deployment.image }}
          {{- else }}
          image: {{ .Values.controlPlane.coredns.deployment.image }}
          {{- end }}
          {{- else }}
          image: {{ .IMAGE }}
          {{- end }}
          imagePullPolicy: IfNotPresent
          {{- if .Values.controlPlane.coredns.deployment.resources }}
          resources:
{{ toYaml .Values.controlPlane.coredns.deployment.resources | indent 12 }}
          {{- end }}
          args: [ "-conf", "/etc/coredns/Corefile" ]
          volumeMounts:
            - name: config-volume
              mountPath: /etc/coredns
              readOnly: true
            - name: custom-config-volume
              mountPath: /etc/coredns/custom
              readOnly: true
          {{- if .Values.controlPlane.coredns.security.containerSecurityContext }}
          securityContext:
{{ toYaml .Values.controlPlane.coredns.security.containerSecurityContext | indent 12 }}
          {{- else }}
          securityContext:
            runAsNonRoot: true
            runAsUser: {{ .RUN_AS_USER }}
            runAsGroup: {{ .RUN_AS_GROUP }}
            allowPrivilegeEscalation: false
            capabilities:
              add:
                - NET_BIND_SERVICE
              drop:
                - ALL
            readOnlyRootFilesystem: true
          {{- end }}
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
              scheme: HTTP
            initialDelaySeconds: 60
            periodSeconds: 10
            timeoutSeconds: 1
            successThreshold: 1
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 8181
              scheme: HTTP
            initialDelaySeconds: 0
            periodSeconds: 2
            timeoutSeconds: 1
            successThreshold: 1
            failureThreshold: 3
      dnsPolicy: Default
      volumes:
        - name: config-volume
          configMap:
            name: coredns
            items:
              - key: Corefile
                path: Corefile
              - key: NodeHosts
                path: NodeHosts
        - name: custom-config-volume
          configMap:
            name: coredns-custom
            optional: true
---
apiVersion: v1
kind: Service
metadata:
  name: kube-dns
  namespace: kube-system
  annotations:
    prometheus.io/port: "9153"
    prometheus.io/scrape: "true"
    {{- if .Values.controlPlane.coredns.service.annotations }}
{{ toYaml .Values.controlPlane.coredns.service.annotations | indent 4 }}
    {{- end }}
  labels:
    k8s-app: vcluster-kube-dns
    kubernetes.io/cluster-service: "true"
    kubernetes.io/name: "CoreDNS"
    {{- if .Values.controlPlane.coredns.service.labels }}
{{ toYaml .Values.controlPlane.coredns.service.labels | indent 4 }}
    {{- end }}
spec:
{{ toYaml .Values.controlPlane.coredns.service.spec | indent 2 }}
  {{- if not .Values.controlPlane.coredns.service.spec.selector }}
  selector:
    k8s-app: vcluster-kube-dns
  {{- end }}
  {{- if not .Values.controlPlane.coredns.service.spec.ports }}
  ports:
    - name: dns
      port: 53
      targetPort: 1053
      protocol: UDP
    - name: dns-tcp
      port: 53
      targetPort: 1053
```

### Core Architecture Module: `pkg/etcd/util.go`
```
package etcd

import (
	"context"
	"crypto/tls"
	"fmt"
	"strings"
	"time"

	clientv3 "go.etcd.io/etcd/client/v3"
	"go.uber.org/zap"
	"k8s.io/apimachinery/pkg/util/wait"
	certutil "k8s.io/client-go/util/cert"
	"k8s.io/klog/v2"
)

const (
	waitForClientTimeout = time.Minute * 10
)

type Certificates struct {
	CaCert     string
	ServerCert string
	ServerKey  string
}

func WaitForEtcd(parentCtx context.Context, certificates *Certificates, endpoints ...string) error {
	var err error
	waitErr := wait.PollUntilContextTimeout(parentCtx, time.Second, waitForClientTimeout, true, func(ctx context.Context) (bool, error) {
		var etcdClient *clientv3.Client
		etcdClient, err = GetEtcdClient(ctx, certificates, endpoints...)
		if err == nil {
			defer func() {
				_ = etcdClient.Close()
			}()

			_, err = etcdClient.MemberList(ctx)
			if err == nil {
				return true, nil
			}
		}

		klog.Infof("Couldn't connect to etcd (will retry in a second): %v", err)
		return false, nil
	})
	if waitErr != nil {
		return fmt.Errorf("error waiting for etcd: %w", err)
	}

	return nil
}

// GetEtcdClient returns an etcd client connected to the specified endpoints.
// If no endpoints are provided, endpoints are retrieved from the provided runtime config.
// If the runtime config does not list any endpoints, the default endpoint is used.
// The returned client should be closed when no longer needed, in order to avoid leaking GRPC
// client goroutines.
func GetEtcdClient(ctx context.Context, certificates *Certificates, endpoints ...string) (*clientv3.Client, error) {
	// etcd clients frequently connect before etcd is reachable (reachability
	// probes, restore, startup), so the clientv3 retry interceptor logs
	// misleading "retrying of unary invoker failed" warnings. Silence the client
	// logger unless verbose logging is enabled.
	log := zap.NewNop()
	if klog.V(1).Enabled() {
		log = zap.L().Named("etcd-client")
	}

	cfg, err := getClientConfig(ctx, log, certificates, endpoints...)
	if err != nil {
		return nil, err
	}

	return clientv3.New(*cfg)
}

// getClientConfig generates an etcd client config connected to the specified endpoints.
// If no endpoints are provided, getEndpoints is called to provide defaults.
func getClientConfig(ctx context.Context, log *zap.Logger, certificates *Certificates, endpoints ...string) (*clientv3.Config, error) {
	config := &clientv3.Config{
		Endpoints:   endpoints,
		Context:     ctx,
		DialTimeout: 5 * time.Second,

		Logger: log,
	}

	if len(endpoints) > 0 {
		if strings.HasPrefix(endpoints[0], "https://") && certificates != nil {
			var err error
			if config.TLS, err = toTLSConfig(certificates); err != nil {
				return nil, err
			}
		}
	}

	return config, nil
}

func toTLSConfig(certificates *Certificates) (*tls.Config, error) {
	clientCert, err := tls.LoadX509KeyPair(
		certificates.ServerCert,
		certificates.ServerKey,
	)
	if err != nil {
		return nil, err
	}

	pool, err := certutil.NewPool(certificates.CaCert)
	if err != nil {
		return nil, err
	}

	return &tls.Config{
		RootCAs:      pool,
		Certificates: []tls.Certificate{clientCert},
	}, nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1746** (2024-08-14): **Resource limits forbid running of the syncer**
  *Symptoms*: ### What happened?  - I downloaded my values.yaml from [GitHub](https://github.com/loft-sh/vcluster/blob/a0a6ff0ccbace90be212d4887f15eaf49bfe3fc5/chart/values.yaml) - I enabled quotas at  "policies: > resourceQuota: >  enabled: true" - I created the vCluster with helm as follows ` helm upgrade --install vcluster-r05 vcluster --version 0.20.0-beta.2 --values vcluster.yaml --repo https://charts.loft.sh --namespace vcluster-r05 --create-namespace --repository-config='' --wait --wait-for-jobs` - The syncer is not created. Stateful set has 0/1 pods ready. The events state that: `create Pod vcluster-r05-0 in StatefulSet vcluster-r05 failed error: pods "vcluster-r05-0" is forbidden: failed quota: vc-vcluster-r05: must specify limits.cpu for: syncer`   ### What did you expect to happen?  - The vCluster is created without a problem.  ### How can we reproduce it (as minimally and precisely as possible)?  See above.  ### Anything else we need to know?  It can be a [good idea](https://www.youtube.com/watch?v=rjSWVeAvb24) to set CPU requests and **not set** CPU limits. With vCluster, we do that in the syncer limits (controlPlane: > statefulSet: > resources: > limits:) definition. In the values.yaml there should also be a way to disable cpu limits.   What do you think about making the CPU unlimited by default?   ### Host cluster Kubernetes version  <details>  ```console $ kubectl version Client Version: v1.29.3 Kustomize Version: v5.0.4-0.20230601165947-6ce0b

- **Issue #1745** (2025-02-24): **MountVolume.SetUp failed for volume "podlogs" of a deployment in vCluster**
  *Symptoms*: ### What happened?  I created a new vCluster and deployed a deployment but the pod goes in container creating state with the below error: `  Warning  FailedMount  22s (x11 over 6m34s)   kubelet            MountVolume.SetUp failed for volume "plogs" : hostPath type check failed: /tmp/vcluster/v-cluster-only-ic-sync/testt/log/pods is not a directory`  I tried changing the type of volume to DirectoryOrCreate, the pod came up in running state but in the fluentbit container no logs are visible, following are the error logs of fluentbit-container: `[2024/05/06 12:51:09] [error] [input:tail:tail.0] read error, check permissions: /var/log/pods/dgdr-6868bbb7-hrxlz_fb217ac7-d1ff-47f7-9af7-abb76a8c707f/*.log [2024/05/06 12:51:09] [ warn] [input:tail:tail.0] error scanning path: /var/log/pods/dgdr-6868bbb7-hrxlz_fb217ac7-d1ff-47f7-9af7-abb76a8c707f/*.log`  ### What did you expect to happen?  Ideally the deployment should create the pod and i should see the logs in the fluent bit container, Also i wanted to know how this path is getting created `"/tmp/vcluster/v-cluster-only-ic-sync/testt/log/pods"` in vCluster as in my deployment volume is as below  `volumes:     - name: podlogs      hostPath:       path: /var/log/pods       type: Directory`  ### How can we reproduce it (as minimally and precisely as possible)?  Deploy a K8s Deployment with fluentbit as a side car container which has volumeMounts  `     volumeMounts:           - name: podlogs             mountPath: /var/log/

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

### Incident Patch 1: `007a745d` (2026-12-08)
**Commit Message**: fix(syncer): stop tenant labels from forging helm releases or retargeting endpointslices on the host (#2800)

* fix(syncer): stop tenant labels from forging Helm releases or retargeting EndpointSlices on the host

* fix: addresses PR suggestions

* test(syncer): cover endpointSlice service-name relabel end to end

* fix(syncer): clean up host slices on service delete and unselected eso objects

* fix(syncer): attach tenant endpointslices only after vcluster created the host service

* test(e2e): cover helm configmap import round trip and fit secret import to from-host sync

* fix(syncer): delete stale host endpointslice when its service collides

* fix(syncer): drop helm owner label from cert-manager secret template annotation

* test(e2e): cover tenant endpointslice for an imported host service

* test(e2e): cover eso templatefrom label entries on the host secret

* fix(syncer): keep host endpointslice labels when the service lookup fails

* fix(syncer): require this vcluster's marker label on an owned host service

isOwnHostService only checked that the marker label was present, so a host
service created by another vcluster with matching name and namespace
annotations counted as 

**File**: `e2e/test_core/sync/test_pods.go` (modified, +159/-0)
```diff
@@ -516,6 +516,120 @@ func PodSyncSpec() {
 				})
 			})
 
+			It("should not let a tenant Secret or ConfigMap labelled like a Helm release reach the host as a release record", func(ctx context.Context) {
+				// GHSA-3j6c-xf77-p979: Helm on the host reads Secrets (or ConfigMaps with HELM_DRIVER=configmap)
+				// labelled owner=helm,name=<release> in the vCluster namespace as revisions of that release, so the
+				// owner label must never reach the host copy.
+				suffix := random.String(6)
+				ns := "pod-helm-labels-test-" + suffix
+				createTestNamespace(ctx, ns)
+
+				// the release the tenant targets is the vCluster's own Helm release in its host namespace
+				release := vClusterName
+				helmLabels := map[string]string{translate.HelmOwnerLabel: "helm", "name": release}
+				labelledAtCreate := "helm-labelled-at-create-" + suffix
+				labelledLater := "helm-labelled-later-" + suffix
+				podName := "pod-helm-labels-" + suffix
+				hostNS := vClusterHostNamespace(vClusterName)
+				// the start of a gzipped, base64 encoded release, which is all a record needs for this test
+				const releasePayload = "H4sI"
+
+				By("Creating a helm.sh/release.v1 Secret and a ConfigMap with the Helm labels, and one of each without", func() {
+					for name, objLabels := range map[string]map[string]string{labelledAtCreate: helmLabels, labelledLater: nil} {
+						Eventually(func(g Gomega) {
+							_, err := vClusterClient.CoreV1().Secrets(ns).Create(ctx, &corev1.Secret{
+								ObjectMeta: metav1.ObjectMeta{Name: name, Labels: objLabels},
+								Type:       "helm.sh/release.v1",
+								Data:       map[string][]byte{"release": []byte(releasePayload)},
+							}, metav1.CreateOptions{})
+							if !kerrors.IsAlreadyExists(err) {
+								g.Expect(err).To(Succeed())
+							}
+							_, err = vClusterClient.CoreV1().ConfigMaps(ns).Create(ctx, &corev1.ConfigMap{
+								ObjectMeta: metav1.ObjectMeta{Name: name, Labels: objLabels},
+								Data:       map[string]string{"release": releasePayload},
+							}, metav1.CreateOptions{})
+							if !kerrors.IsAlreadyExists(err) {
+								g.Expect(err).To(Succeed())
+							}
+						}).WithContext(ctx).WithPolling(constants.PollingInterval).WithTimeout(constants.PollingTimeout).Should(Succeed())
+					}
+				})
+
+				By("Creating a pod that references all of them, so they are synced to the host", func() {
+					volumes := []corev1.Volume{}
+					mounts := []corev1.VolumeMount{}
+					for _, name := range []string{labelledAtCreate, labelledLater} {
+						volumes = append(volumes,
+							corev1.Volume{Name: "secret-" + name, VolumeSource: corev1.VolumeSource{Secret: &corev1.SecretVolumeSource{SecretName: name}}},
+							corev1.Volume{Name: "cm-" + name, VolumeSource: corev1.VolumeSource{ConfigMap: &corev1.ConfigMapVolumeSource{LocalObjectReference: corev1.LocalObjectReference{Name: name}}}},
+						)
+						mounts = append(mounts,
+							corev1.VolumeMount{Name: "secret-" + name, MountPath: "/secret-" + name, ReadOnly: true},
+							corev1.VolumeMount{Name: "cm-" + name, MountPath: "/cm-" + name, ReadOnly: true},
+						)
+					}
+					// retried, because the namespace's default service account may not exist yet
+					Eventually(func(g Gomega) {
+						_, err := vClusterClient.CoreV1().Pods(ns).Create(ctx, &corev1.Pod{
+							ObjectMeta: metav1.ObjectMeta{Name: podName},
+							Spec: corev1.PodSpec{
+								Containers: []corev1.Container{{
+									Name:            testingContainerName,
+									Image:           testingContainerImage,
+									ImagePullPolicy: corev1.PullIfNotPresent,
+									SecurityContext: defaultSecurityContext(),
+									VolumeMounts:    mounts,
+								}},
+								Volumes: volumes,
+							},
+						}, metav1.CreateOptions{})
+						if kerrors.IsAlreadyExists(err) {
+							return
+						}
+						g.Expect(err).To(Succeed())
+					}).WithContext(ctx).WithPolling(constants.PollingInterval).WithTimeout(constants.PollingTimeout).Should(Succeed())
+				})
+
+				pLabelledAtCreate := translate.SingleNamespaceHostName(labelledAtCreate, ns, vClusterName)
+				pLabelledLater := translate.SingleNamespaceHostName(labelledLater, ns, vClusterName)
+				for _, kind := range []string{"Secret", "ConfigMap"} {
+					expectHelmLabelsKeptOffHostObject(ctx, hostClient, kind, hostNS, pLabelledAtCreate, release)
+
+					By("Waiting for the unlabelled "+kind+" to be synced to the host", func() {
+						Eventually(func(g Gomega) {
+							_, err := hostObjectLabels(ctx, hostClient, kind, hostNS, pLabelledLater)
+							g.Expect(err).To(Succeed())
+						}).WithContext(ctx).WithPolling(constants.PollingInterval).WithTimeout(constants.PollingTimeoutLong).Should(Succeed())
+					})
+				}
+
+				By("Adding the Helm labels to the synced Secret and ConfigMap", func() {
+					Expect(retry.RetryOnConflict(retry.DefaultRetry, func() error {
+						secret, err := vClusterClient.CoreV1().Secrets(ns).Get(ctx, labelledLater, metav1.GetOptions{})
+						if err != ni
```

**File**: `e2e/test_core/sync/test_servicesync.go` (modified, +215/-0)
```diff
@@ -14,10 +14,12 @@ import (
 	. "github.com/onsi/gomega"
 	appsv1 "k8s.io/api/apps/v1"
 	corev1 "k8s.io/api/core/v1"
+	discoveryv1 "k8s.io/api/discovery/v1"
 	kerrors "k8s.io/apimachinery/pkg/api/errors"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/util/intstr"
 	"k8s.io/client-go/kubernetes"
+	"k8s.io/utils/ptr"
 )
 
 // ServiceSyncSpec registers the spec.
@@ -627,6 +629,202 @@ func ServiceSyncSpec() {
 				})
 			})
 
+			It("keeps the host EndpointSlice service-name label translated when the tenant relabels the slice", func(ctx context.Context) {
+				// GHSA-3j6c-xf77-p979: a tenant must not be able to point its host EndpointSlice at an arbitrary host
+				// Service by changing the service-name label after the slice was created.
+				ns := "default"
+				suffix := random.String(6)
+				firstSvc := "eps-relabel-first-" + suffix
+				secondSvc := "eps-relabel-second-" + suffix
+				missingSvc := "eps-relabel-missing-" + suffix
+				sliceName := "eps-relabel-" + suffix
+				hostSliceName := translate.SingleNamespaceHostName(sliceName, ns, vClusterName)
+
+				for _, name := range []string{firstSvc, secondSvc} {
+					By("creating selectorless Service "+name+" in vcluster", func() {
+						_, err := vClusterClient.CoreV1().Services(ns).Create(ctx, &corev1.Service{
+							ObjectMeta: metav1.ObjectMeta{Name: name, Namespace: ns},
+							Spec: corev1.ServiceSpec{
+								Ports: []corev1.ServicePort{{Name: "http", Port: 80, Protocol: corev1.ProtocolTCP}},
+							},
+						}, metav1.CreateOptions{})
+						Expect(err).To(Succeed())
+					})
+					DeferCleanup(func(ctx context.Context) {
+						err := vClusterClient.CoreV1().Services(ns).Delete(ctx, name, metav1.DeleteOptions{})
+						if kerrors.IsNotFound(err) {
+							return
+						}
+						Expect(err).To(Succeed())
+					})
+				}
+
+				By("creating a tenant EndpointSlice for the first Service", func() {
+					_, err := vClusterClient.DiscoveryV1().EndpointSlices(ns).Create(ctx, &discoveryv1.EndpointSlice{
+						ObjectMeta: metav1.ObjectMeta{
+							Name:      sliceName,
+							Namespace: ns,
+							Labels:    map[string]string{translate.K8sServiceNameLabel: firstSvc},
+						},
+						AddressType: discoveryv1.AddressTypeIPv4,
+						Endpoints:   []discoveryv1.Endpoint{{Addresses: []string{"1.1.1.1"}}},
+						Ports:       []discoveryv1.EndpointPort{{Name: ptr.To("http"), Port: ptr.To(int32(80))}},
+					}, metav1.CreateOptions{})
+					Expect(err).To(Succeed())
+				})
+				DeferCleanup(func(ctx context.Context) {
+					err := vClusterClient.DiscoveryV1().EndpointSlices(ns).Delete(ctx, sliceName, metav1.DeleteOptions{})
+					if kerrors.IsNotFound(err) {
+						return
+					}
+					Expect(err).To(Succeed())
+				})
+
+				expectHostServiceNameLabel(ctx, hostClient, vClusterNamespace, hostSliceName,
+					translate.SingleNamespaceHostName(firstSvc, ns, vClusterName), firstSvc)
+
+				By("relabelling the tenant EndpointSlice to the second Service", func() {
+					Eventually(func(g Gomega) {
+						slice, err := vClusterClient.DiscoveryV1().EndpointSlices(ns).Get(ctx, sliceName, metav1.GetOptions{})
+						g.Expect(err).To(Succeed())
+						slice.Labels[translate.K8sServiceNameLabel] = secondSvc
+						_, err = vClusterClient.DiscoveryV1().EndpointSlices(ns).Update(ctx, slice, metav1.UpdateOptions{})
+						g.Expect(err).To(Succeed())
+					}).WithContext(ctx).WithPolling(constants.PollingInterval).WithTimeout(constants.PollingTimeout).Should(Succeed())
+				})
+
+				expectHostServiceNameLabel(ctx, hostClient, vClusterNamespace, hostSliceName,
+					translate.SingleNamespaceHostName(secondSvc, ns, vClusterName), secondSvc)
+
+				By("relabelling the tenant EndpointSlice to a Service that does not exist", func() {
+					Eventually(func(g Gomega) {
+						slice, err := vClusterClient.DiscoveryV1().EndpointSlices(ns).Get(ctx, sliceName, metav1.GetOptions{})
+						g.Expect(err).To(Succeed())
+						slice.Labels[translate.K8sServiceNameLabel] = missingSvc
+						_, err = vClusterClient.DiscoveryV1().EndpointSlices(ns).Update(ctx, slice, metav1.UpdateOptions{})
+						g.Expect(err).To(Succeed())
+					}).WithContext(ctx).WithPolling(constants.PollingInterval).WithTimeout(constants.PollingTimeout).Should(Succeed())
+				})
+
+				// the slice is no longer synced, so its host copy must not stay attached to the last host Service
+				By("waiting for the host EndpointSlice to be deleted", func() {
+					Eventually(func(g Gomega) {
+						_, err := hostClient.DiscoveryV1().EndpointSlices(vClusterNamespace).Get(ctx, hostSliceName, metav1.GetOptions{})
+						g.Expect(kerrors.IsNotFound(err)).To(BeTrue(), "host EndpointSlice %s should be deleted, err: %v", hostSliceName, err)
+					}).WithContext(ctx).WithPolling(constants.PollingInterval).WithTimeout(constants.PollingTimeoutLong).Should(Succeed())
+				})
+			})
+
+			It("deletes the host EndpointSlice when the tenant deletes the Service it is labelled with", func(ctx context.Con
```

**File**: `pkg/controllers/resources/configmaps/to_host_syncer.go` (modified, +7/-1)
```diff
@@ -78,6 +78,8 @@ func (s *configMapSyncer) SyncToHost(ctx *synccontext.SyncContext, event *syncco
 	}
 
 	pObj := translate.HostMetadata(event.Virtual, s.VirtualToHost(ctx, types.NamespacedName{Name: event.Virtual.Name, Namespace: event.Virtual.Namespace}, event.Virtual))
+	// a host ConfigMap labelled owner=helm would be read by Helm on the host as a release revision
+	pObj.Labels = translate.DropHelmOwnerLabel(pObj.Labels)
 	err := pro.ApplyPatchesHostObject(ctx, nil, pObj, event.Virtual, ctx.Config.Sync.ToHost.ConfigMaps.Patches, false)
 	if err != nil {
 		return ctrl.Result{}, err
@@ -136,7 +138,11 @@ func (s *configMapSyncer) Sync(ctx *synccontext.SyncContext, event *synccontext.
 
 	// bi-directional sync of annotations and labels
 	event.Virtual.Annotations, event.Host.Annotations = translate.AnnotationsBidirectionalUpdate(event)
-	event.Virtual.Labels, event.Host.Labels = translate.LabelsBidirectionalUpdate(event)
+	// the Helm owner label is excluded from the merge and dropped on every sync from host objects vCluster created,
+	// which also cleans up host objects an older version synced with it, without removing it from the virtual object.
+	// Imported host objects keep it, so Helm on the host still finds its own release records.
+	event.Virtual.Labels, event.Host.Labels = translate.LabelsBidirectionalUpdate(event, translate.HelmOwnerLabel)
+	event.Host.Labels = translate.DropHelmOwnerLabelFromManagedHost(event.Host.Labels)
 
 	// bidirectional sync
 	event.Virtual.Data, event.Host.Data, err = patcher.MergeBidirectional(event.VirtualOld.Data, event.Virtual.Data, event.HostOld.Data, event.Host.Data)
```

**File**: `pkg/controllers/resources/configmaps/to_host_syncer_test.go` (modified, +163/-0)
```diff
@@ -1,6 +1,7 @@
 package configmaps
 
 import (
+	"maps"
 	"testing"
 
 	"github.com/loft-sh/vcluster/pkg/constants"
@@ -12,6 +13,7 @@ import (
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/runtime"
 	"k8s.io/apimachinery/pkg/runtime/schema"
+	"sigs.k8s.io/controller-runtime/pkg/client"
 )
 
 func TestSync(t *testing.T) {
@@ -60,6 +62,34 @@ func TestSync(t *testing.T) {
 	syncedRequestLabeledConfigMap.Labels["app"] = "test"
 	// own copy, because Sync in the cases above writes to syncedConfigMap
 	syncedUnlabeledConfigMap := syncedConfigMap.DeepCopy()
+	// a tenant labels its ConfigMap like a Helm release record of the vcluster release
+	helmLabeledConfigMap := baseConfigMap.DeepCopy()
+	helmLabeledConfigMap.Labels = map[string]string{
+		translate.HelmOwnerLabel: "helm",
+		"name":                   "my-vc",
+	}
+	// the host copy keeps the tenant's other labels, but never the owner label
+	syncedHelmLabeledConfigMap := syncedConfigMap.DeepCopy()
+	syncedHelmLabeledConfigMap.Labels["name"] = "my-vc"
+	// a host copy an older version synced with the raw owner label
+	legacyHelmLabeledConfigMap := syncedHelmLabeledConfigMap.DeepCopy()
+	legacyHelmLabeledConfigMap.Labels[translate.HelmOwnerLabel] = "helm"
+	// set explicitly, because the test fixtures leave out the marker label vCluster puts on the host objects it creates
+	legacyHelmLabeledConfigMap.Labels[translate.MarkerLabel] = translate.VClusterName
+	// a Helm release record created on the host, without the marker label, and imported into the virtual cluster
+	importedHelmRecordLabels := map[string]string{
+		translate.HelmOwnerLabel: "helm",
+		"name":                   "host-release",
+		"status":                 "deployed",
+	}
+	importedHelmRecordConfigMap := syncedConfigMap.DeepCopy()
+	importedHelmRecordConfigMap.Labels = maps.Clone(importedHelmRecordLabels)
+	virtualImportedHelmRecordConfigMap := baseConfigMap.DeepCopy()
+	virtualImportedHelmRecordConfigMap.Labels = maps.Clone(importedHelmRecordLabels)
+	markedVirtualImportedHelmRecordConfigMap := virtualImportedHelmRecordConfigMap.DeepCopy()
+	markedVirtualImportedHelmRecordConfigMap.Labels[translate.MarkerLabel] = translate.VClusterName
+	// own copy of the host config map before the tenant added the Helm labels
+	syncedUnlabeledHelmConfigMap := syncedConfigMap.DeepCopy()
 	basePod := &corev1.Pod{
 		ObjectMeta: metav1.ObjectMeta{
 			Name:      "test",
@@ -170,6 +200,129 @@ func TestSync(t *testing.T) {
 				assert.NilError(t, err)
 			},
 		},
+		{
+			Name: "Helm owner label is not copied to a new host config map",
+			InitialVirtualState: []runtime.Object{
+				helmLabeledConfigMap,
+				basePod,
+			},
+			ExpectedPhysicalState: map[schema.GroupVersionKind][]runtime.Object{
+				corev1.SchemeGroupVersion.WithKind("ConfigMap"): {
+					syncedHelmLabeledConfigMap,
+				},
+			},
+			Sync: func(ctx *synccontext.RegisterContext) {
+				syncCtx, syncer := syncertesting.FakeStartSyncer(t, ctx, New)
+				_, err := syncer.(*configMapSyncer).SyncToHost(syncCtx, synccontext.NewSyncToHostEvent(helmLabeledConfigMap.DeepCopy()))
+				assert.NilError(t, err)
+				assertNoHelmReleaseRecords(t, syncCtx, "test", "my-vc")
+			},
+		},
+		{
+			Name: "Helm owner label added later is not copied to the host config map",
+			InitialVirtualState: []runtime.Object{
+				helmLabeledConfigMap,
+				basePod,
+			},
+			InitialPhysicalState: []runtime.Object{
+				syncedUnlabeledHelmConfigMap,
+			},
+			ExpectedPhysicalState: map[schema.GroupVersionKind][]runtime.Object{
+				corev1.SchemeGroupVersion.WithKind("ConfigMap"): {
+					syncedHelmLabeledConfigMap,
+				},
+			},
+			Sync: func(ctx *synccontext.RegisterContext) {
+				syncCtx, syncer := syncertesting.FakeStartSyncer(t, ctx, New)
+				_, err := syncer.(*configMapSyncer).Sync(syncCtx, synccontext.NewSyncEventWithOld(syncedUnlabeledHelmConfigMap.DeepCopy(), syncedUnlabeledHelmConfigMap.DeepCopy(), baseConfigMap.DeepCopy(), helmLabeledConfigMap.DeepCopy()))
+				assert.NilError(t, err)
+				assertNoHelmReleaseRecords(t, syncCtx, "test", "my-vc")
+			},
+		},
+		{
+			Name: "Helm owner label is dropped from a host config map synced by an older version",
+			InitialVirtualState: []runtime.Object{
+				helmLabeledConfigMap,
+				basePod,
+			},
+			InitialPhysicalState: []runtime.Object{
+				legacyHelmLabeledConfigMap,
+			},
+			ExpectedVirtualState: map[schema.GroupVersionKind][]runtime.Object{
+				corev1.SchemeGroupVersion.WithKind("ConfigMap"): {
+					helmLabeledConfigMap,
+				},
+			},
+			ExpectedPhysicalState: map[schema.GroupVersionKind][]runtime.Object{
+				corev1.SchemeGroupVersion.WithKind("ConfigMap"): {
+					syncedHelmLabeledConfigMap,
+				},
+			},
+			Sync: func(ctx *synccontext.RegisterContext) {
+				syncCtx, syncer := syncertesting.FakeStartSyncer(t, ctx, New)
+				// nothing changed since the last sync, as after a restart once the caches are filled
+				_, err := syncer.(*configMapSyncer).Sync(syncCtx, syncc
```

**File**: `pkg/controllers/resources/endpointslices/syncer.go` (modified, +99/-5)
```diff
@@ -1,6 +1,7 @@
 package endpointslices
 
 import (
+	"context"
 	"errors"
 	"fmt"
 
@@ -16,10 +17,14 @@ import (
 	corev1 "k8s.io/api/core/v1"
 	discoveryv1 "k8s.io/api/discovery/v1"
 	kerrors "k8s.io/apimachinery/pkg/api/errors"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/types"
 	"k8s.io/klog/v2"
 	ctrl "sigs.k8s.io/controller-runtime"
+	"sigs.k8s.io/controller-runtime/pkg/builder"
 	"sigs.k8s.io/controller-runtime/pkg/client"
+	"sigs.k8s.io/controller-runtime/pkg/handler"
+	"sigs.k8s.io/controller-runtime/pkg/source"
 )
 
 func New(ctx *synccontext.RegisterContext) (syncertypes.Object, error) {
@@ -57,13 +62,62 @@ func (s *endpointSliceSyncer) Syncer() syncertypes.Sync[client.Object] {
 	return syncer.ToGenericSyncer(s)
 }
 
+var _ syncertypes.ControllerModifier = &endpointSliceSyncer{}
+
+// ModifyController also reconciles the EndpointSlices labelled with the name of a Service when that Service changes:
+//   - a virtual Service: after the tenant deletes it, the host copy of such a slice is removed, so it does not stay
+//     attached to a host Service that is created later under the same name.
+//   - a host Service: the service-name label is set only once vCluster created its copy of the virtual Service, and
+//     removed again when someone else created a host Service under that name, see isOwnHostService.
+func (s *endpointSliceSyncer) ModifyController(ctx *synccontext.RegisterContext, bld *builder.Builder) (*builder.Builder, error) {
+	virtualClient := ctx.VirtualManager.GetClient()
+	syncContext := ctx.ToSyncContext("endpointslice-service-watch")
+	return bld.
+		Watches(&corev1.Service{}, handler.EnqueueRequestsFromMapFunc(func(ctx context.Context, obj client.Object) []ctrl.Request {
+			return endpointSlicesForService(ctx, virtualClient, obj)
+		})).
+		WatchesRawSource(source.Kind(ctx.HostManager.GetCache(), client.Object(&corev1.Service{}), handler.EnqueueRequestsFromMapFunc(func(ctx context.Context, obj client.Object) []ctrl.Request {
+			return endpointSlicesForHostService(ctx, syncContext, virtualClient, obj)
+		}))), nil
+}
+
+// endpointSlicesForHostService returns a request for each virtual EndpointSlice labelled with the name of the virtual
+// Service the host service maps to. In synced namespaces this also maps a host service vCluster did not create.
+func endpointSlicesForHostService(ctx context.Context, syncContext *synccontext.SyncContext, virtualClient client.Reader, hostService client.Object) []ctrl.Request {
+	vName := mappings.HostToVirtual(syncContext, hostService.GetName(), hostService.GetNamespace(), hostService, mappings.Services())
+	if vName.Name == "" {
+		return nil
+	}
+
+	return endpointSlicesForService(ctx, virtualClient, &corev1.Service{ObjectMeta: metav1.ObjectMeta{Name: vName.Name, Namespace: vName.Namespace}})
+}
+
+// endpointSlicesForService returns a request for each virtual EndpointSlice labelled with the name of the service.
+func endpointSlicesForService(ctx context.Context, virtualClient client.Reader, service client.Object) []ctrl.Request {
+	slices := &discoveryv1.EndpointSliceList{}
+	err := virtualClient.List(ctx, slices, client.InNamespace(service.GetNamespace()), client.MatchingLabels{translate.K8sServiceNameLabel: service.GetName()})
+	if err != nil {
+		klog.FromContext(ctx).Error(err, "Error listing the endpointSlices of a service", "service", client.ObjectKeyFromObject(service).String())
+		return nil
+	}
+
+	requests := make([]ctrl.Request, 0, len(slices.Items))
+	for _, slice := range slices.Items {
+		requests = append(requests, ctrl.Request{NamespacedName: types.NamespacedName{Namespace: slice.Namespace, Name: slice.Name}})
+	}
+	return requests
+}
+
 func (s *endpointSliceSyncer) SyncToHost(ctx *synccontext.SyncContext, event *synccontext.SyncToHostEvent[*discoveryv1.EndpointSlice]) (ctrl.Result, error) {
 	if event.HostOld != nil {
 		return patcher.DeleteVirtualObject(ctx, event.Virtual, event.HostOld, "host object was deleted")
 	}
 
-	pObj := s.translate(ctx, event.Virtual)
-	err := pro.ApplyPatchesHostObject(ctx, nil, pObj, event.Virtual, ctx.Config.Sync.ToHost.EndpointSlices.Patches, false)
+	pObj, err := s.translate(ctx, event.Virtual)
+	if err != nil {
+		return ctrl.Result{}, err
+	}
+	err = pro.ApplyPatchesHostObject(ctx, nil, pObj, event.Virtual, ctx.Config.Sync.ToHost.EndpointSlices.Patches, false)
 	if err != nil {
 		return ctrl.Result{}, err
 	}
@@ -101,7 +155,15 @@ func (s *endpointSliceSyncer) Sync(ctx *synccontext.SyncContext, event *synccont
 
 	// bi-directional sync of annotations and labels
 	event.Virtual.Annotations, event.Host.Annotations = translate.AnnotationsBidirectionalUpdate(event, s.excludedAnnotations...)
-	event.Virtual.Labels, event.Host.Labels = translate.LabelsBidirectionalUpdate(event)
+	// the service-name label is excluded from the bi-directional merge and always derived from the virtual
+	// object, otherwise a tenant could point the host EndpointSlice at an arbitrar
```

**File**: `pkg/controllers/resources/endpointslices/syncer_collision_test.go` (modified, +28/-3)
```diff
@@ -84,15 +84,20 @@ func TestReconcileDoesNotDeleteCollidingHostEndpointSlice(t *testing.T) {
 // prod-x-team/web, a service with a selector, and team/web-x-prod, a service without a selector,
 // translate to the same host service name. Reconciling an endpoint slice of team/web-x-prod must
 // neither delete a host endpoint slice nor sync a host endpoint slice that would add endpoints to
-// the host service of prod-x-team/web.
+// the host service of prod-x-team/web. A host copy of the endpoint slice that an older version
+// synced is deleted, since it would stay attached to that host service.
 func TestReconcileDoesNotSyncEndpointSliceOfCollidingService(t *testing.T) {
 	victimService := types.NamespacedName{Namespace: "prod-x-team", Name: "web"}
 	attackerService := types.NamespacedName{Namespace: "team", Name: "web-x-prod"}
 	attacker := types.NamespacedName{Namespace: attackerService.Namespace, Name: "web-x-prod-abcde"}
+	attackerHostName := translate.SingleNamespaceHostName(attacker.Name, attacker.Namespace, translate.VClusterName)
+	victimHostServiceName := translate.SingleNamespaceHostName(victimService.Name, victimService.Namespace, translate.VClusterName)
 
 	testCases := []struct {
 		name          string
 		physicalState []runtime.Object
+		// remaining is the number of host endpoint slices of physicalState the reconcile keeps
+		remaining int
 	}{
 		{
 			name: "host endpoint slice is missing",
@@ -103,12 +108,32 @@ func TestReconcileDoesNotSyncEndpointSliceOfCollidingService(t *testing.T) {
 				&discoveryv1.EndpointSlice{
 					ObjectMeta: metav1.ObjectMeta{
 						Namespace: testingutil.DefaultTestTargetNamespace,
-						Name:      translate.SingleNamespaceHostName(attacker.Name, attacker.Namespace, translate.VClusterName),
+						Name:      attackerHostName,
 						Labels:    map[string]string{translate.K8sServiceNameLabel: "other"},
 					},
 					AddressType: discoveryv1.AddressTypeIPv4,
 				},
 			},
+			remaining: 1,
+		},
+		{
+			// an older version copied the service-name label as is, so the tenant could attach the host copy
+			// to the host service of prod-x-team/web
+			name: "host endpoint slice was synced by an older version",
+			physicalState: []runtime.Object{
+				&discoveryv1.EndpointSlice{
+					ObjectMeta: metav1.ObjectMeta{
+						Namespace: testingutil.DefaultTestTargetNamespace,
+						Name:      attackerHostName,
+						Labels:    map[string]string{translate.K8sServiceNameLabel: victimHostServiceName},
+						Annotations: map[string]string{
+							translate.NameAnnotation:      attacker.Name,
+							translate.NamespaceAnnotation: attacker.Namespace,
+						},
+					},
+					AddressType: discoveryv1.AddressTypeIPv4,
+				},
+			},
 		},
 	}
 
@@ -154,7 +179,7 @@ func TestReconcileDoesNotSyncEndpointSliceOfCollidingService(t *testing.T) {
 
 			pEndpointSlices := &discoveryv1.EndpointSliceList{}
 			assert.NilError(t, pClient.List(t.Context(), pEndpointSlices))
-			assert.Equal(t, len(pEndpointSlices.Items), len(tc.physicalState), "host endpoint slices were deleted or created")
+			assert.Equal(t, len(pEndpointSlices.Items), tc.remaining, "host endpoint slices were deleted or created")
 			for _, pEndpointSlice := range pEndpointSlices.Items {
 				assert.Equal(t, pEndpointSlice.Labels[translate.K8sServiceNameLabel], "other")
 				assert.Equal(t, pEndpointSlice.Annotations[translate.NameAnnotation], "", "host endpoint slice was taken over")
```

**File**: `pkg/controllers/resources/endpointslices/syncer_test.go` (modified, +481/-0)
```diff
@@ -1,12 +1,17 @@
 package endpointslices
 
 import (
+	"context"
+	"errors"
+	"sort"
 	"testing"
 
+	"github.com/loft-sh/vcluster/pkg/scheme"
 	"github.com/loft-sh/vcluster/pkg/specialservices"
 	"github.com/loft-sh/vcluster/pkg/syncer"
 	"github.com/loft-sh/vcluster/pkg/syncer/synccontext"
 	syncertesting "github.com/loft-sh/vcluster/pkg/syncer/testing"
+	testingutil "github.com/loft-sh/vcluster/pkg/util/testing"
 	"github.com/loft-sh/vcluster/pkg/util/translate"
 	"gotest.tools/assert"
 	corev1 "k8s.io/api/core/v1"
@@ -16,8 +21,23 @@ import (
 	"k8s.io/apimachinery/pkg/runtime/schema"
 	"k8s.io/apimachinery/pkg/types"
 	ctrl "sigs.k8s.io/controller-runtime"
+	"sigs.k8s.io/controller-runtime/pkg/client"
 )
 
+var errServiceGet = errors.New("host api unavailable")
+
+// failServiceGetClient fails every Get of a Service, like a host API server that is briefly unavailable.
+type failServiceGetClient struct {
+	client.Client
+}
+
+func (c failServiceGetClient) Get(ctx context.Context, key client.ObjectKey, obj client.Object, opts ...client.GetOption) error {
+	if _, ok := obj.(*corev1.Service); ok {
+		return errServiceGet
+	}
+	return c.Client.Get(ctx, key, obj, opts...)
+}
+
 func newFakeSyncer(t *testing.T, ctx *synccontext.RegisterContext) (*synccontext.SyncContext, *endpointSliceSyncer) {
 	specialservices.Default = specialservices.NewDefaultServiceSyncer()
 
@@ -67,10 +87,22 @@ func TestExistingEndpointSlices(t *testing.T) {
 				translate.HostNameAnnotation:      translate.Default.HostName(nil, vService.Name, vEndpointSlice.Namespace).Name,
 			},
 			Labels: map[string]string{
+				// set explicitly, because the test fixtures leave out the marker label vCluster puts on the host
+				// objects it creates
+				translate.MarkerLabel:    translate.VClusterName,
 				translate.NamespaceLabel: vEndpointSlice.Namespace,
 			},
 		},
 	}
+	// the same host service, but created on the host and imported, so it has no marker label
+	importedPService := pService.DeepCopy()
+	delete(importedPService.Labels, translate.MarkerLabel)
+	// the same host service, but created by another vCluster, so its marker label names that vCluster
+	otherVClusterPService := pService.DeepCopy()
+	otherVClusterPService.Labels[translate.MarkerLabel] = "other-vcluster"
+	// a host service vCluster created, but for another virtual service that maps to the same host name
+	foreignPService := pService.DeepCopy()
+	foreignPService.Annotations[translate.NameAnnotation] = "other-service"
 	expectedEndpointSlice := &discoveryv1.EndpointSlice{
 		ObjectMeta: metav1.ObjectMeta{
 			Name:      translate.Default.HostName(nil, vEndpointSlice.Name, vEndpointSlice.Namespace).Name,
@@ -95,8 +127,102 @@ func TestExistingEndpointSlices(t *testing.T) {
 			},
 		},
 	}
+	// kube-proxy attaches the host EndpointSlice to no host service
+	unattachedEndpointSlice := expectedEndpointSlice.DeepCopy()
+	delete(unattachedEndpointSlice.Labels, translate.K8sServiceNameLabel)
+	reconcile := func(ctx *synccontext.RegisterContext, fakeSyncer *endpointSliceSyncer) {
+		syncController, err := syncer.NewSyncController(ctx, fakeSyncer)
+		assert.NilError(t, err)
+
+		_, err = syncController.Reconcile(ctx, ctrl.Request{NamespacedName: types.NamespacedName{
+			Namespace: vEndpointSlice.Namespace,
+			Name:      vEndpointSlice.Name,
+		}})
+		assert.NilError(t, err)
+	}
 
 	syncertesting.RunTests(t, []*syncertesting.SyncTest{
+		{
+			Name: "Tenant EndpointSlice is not attached to a host service vCluster did not create",
+			InitialVirtualState: []runtime.Object{
+				vEndpointSlice,
+				vService,
+			},
+			InitialPhysicalState: []runtime.Object{
+				importedPService,
+			},
+			ExpectedPhysicalState: map[schema.GroupVersionKind][]runtime.Object{
+				discoveryv1.SchemeGroupVersion.WithKind("EndpointSlice"): {
+					unattachedEndpointSlice,
+				},
+			},
+			Sync: func(ctx *synccontext.RegisterContext) {
+				_, fakeSyncer := newFakeSyncer(t, ctx)
+				reconcile(ctx, fakeSyncer)
+			},
+		},
+		{
+			Name: "Tenant EndpointSlice is not attached to a host service of another vCluster",
+			InitialVirtualState: []runtime.Object{
+				vEndpointSlice,
+				vService,
+			},
+			InitialPhysicalState: []runtime.Object{
+				otherVClusterPService,
+			},
+			ExpectedPhysicalState: map[schema.GroupVersionKind][]runtime.Object{
+				discoveryv1.SchemeGroupVersion.WithKind("EndpointSlice"): {
+					unattachedEndpointSlice,
+				},
+			},
+			Sync: func(ctx *synccontext.RegisterContext) {
+				_, fakeSyncer := newFakeSyncer(t, ctx)
+				reconcile(ctx, fakeSyncer)
+			},
+		},
+		{
+			Name: "Tenant EndpointSlice is not attached to a host service vCluster created for another virtual service",
+			InitialVirtualState: []runtime.Object{
+				vEndpointSlice,
+				vService,
+			},
+			InitialPhysicalState: []runtime.Object{
+				foreignPService,
+			},
+			Sync: func(ctx *synccontext.RegisterContext) {
+				// ReconcileStart already skips the slice in this case, so the label translatio
```

**File**: `pkg/controllers/resources/endpointslices/translate.go` (modified, +72/-12)
```diff
@@ -1,28 +1,92 @@
 package endpointslices
 
 import (
+	"fmt"
+
 	"github.com/loft-sh/vcluster/pkg/mappings"
+	"github.com/loft-sh/vcluster/pkg/specialservices"
 	"github.com/loft-sh/vcluster/pkg/syncer/synccontext"
 	"github.com/loft-sh/vcluster/pkg/util/translate"
+	corev1 "k8s.io/api/core/v1"
 	discoveryv1 "k8s.io/api/discovery/v1"
+	kerrors "k8s.io/apimachinery/pkg/api/errors"
 	"k8s.io/apimachinery/pkg/types"
 	"sigs.k8s.io/controller-runtime/pkg/client"
 )
 
-func (s *endpointSliceSyncer) translate(ctx *synccontext.SyncContext, vObj client.Object) *discoveryv1.EndpointSlice {
+func (s *endpointSliceSyncer) translate(ctx *synccontext.SyncContext, vObj client.Object) (*discoveryv1.EndpointSlice, error) {
 	endpointSlice := translate.HostMetadata(vObj.(*discoveryv1.EndpointSlice),
 		s.VirtualToHost(ctx, types.NamespacedName{Name: vObj.GetName(), Namespace: vObj.GetNamespace()}, vObj),
 		s.excludedAnnotations...)
 
-	virtualSvcName := endpointSlice.GetLabels()[translate.K8sServiceNameLabel]
-	vcName := endpointSlice.GetLabels()[translate.MarkerLabel]
-	namespace := endpointSlice.GetLabels()[translate.NamespaceLabel]
-	hostSvcName := translateSvcName(virtualSvcName, namespace, vcName)
-
 	// in case of selector-less service, we need to add "kubernetes.io/service-name" label manually
-	endpointSlice.Labels[translate.K8sServiceNameLabel] = hostSvcName
+	var err error
+	endpointSlice.Labels, err = s.translateServiceNameLabel(ctx, vObj, endpointSlice.Namespace, endpointSlice.Labels)
+	if err != nil {
+		return nil, err
+	}
 	s.translateSpec(ctx, endpointSlice)
-	return endpointSlice
+	return endpointSlice, nil
+}
+
+// translateServiceNameLabel sets the "kubernetes.io/service-name" label of the host EndpointSlice in hostNamespace to
+// the host name of the virtual service the virtual EndpointSlice belongs to. The value is never copied from the
+// virtual object as is, because kube-proxy attaches every EndpointSlice carrying that label to the named host service.
+// The label is only set when that host service is vCluster's own copy of the virtual service, see isOwnHostService.
+// Until vCluster creates that copy the label is left off, and the host service watch in ModifyController sets it then.
+func (s *endpointSliceSyncer) translateServiceNameLabel(ctx *synccontext.SyncContext, vObj client.Object, hostNamespace string, hostLabels map[string]string) (map[string]string, error) {
+	virtualSvcName := vObj.GetLabels()[translate.K8sServiceNameLabel]
+	if virtualSvcName == "" {
+		delete(hostLabels, translate.K8sServiceNameLabel)
+		return hostLabels, nil
+	}
+
+	// the services mapper maps default/kubernetes to the vCluster's own host service, whose endpoints vCluster manages
+	// itself, so a tenant EndpointSlice must never be attached to it
+	if (types.NamespacedName{Name: virtualSvcName, Namespace: vObj.GetNamespace()}) == specialservices.DefaultKubernetesSvcKey {
+		delete(hostLabels, translate.K8sServiceNameLabel)
+		return hostLabels, nil
+	}
+
+	virtualSvc := types.NamespacedName{Name: virtualSvcName, Namespace: vObj.GetNamespace()}
+	hostSvc := mappings.VirtualToHost(ctx, virtualSvc.Name, virtualSvc.Namespace, mappings.Services())
+	if hostSvc.Name == "" || hostSvc.Namespace != hostNamespace {
+		delete(hostLabels, translate.K8sServiceNameLabel)
+		return hostLabels, nil
+	}
+	own, err := s.isOwnHostService(ctx, hostSvc, virtualSvc)
+	if err != nil {
+		return nil, err
+	} else if !own {
+		delete(hostLabels, translate.K8sServiceNameLabel)
+		return hostLabels, nil
+	}
+
+	if hostLabels == nil {
+		hostLabels = map[string]string{}
+	}
+	hostLabels[translate.K8sServiceNameLabel] = hostSvc.Name
+	return hostLabels, nil
+}
+
+// isOwnHostService reports whether hostSvc is the host service vCluster created for virtualSvc. It must carry this
+// vCluster's marker label, which vCluster puts on every host object it creates and a tenant can't set, and belong to
+// virtualSvc.
+// A host service that does not exist yet is not owned, because anyone may create it under that name first.
+func (s *endpointSliceSyncer) isOwnHostService(ctx *synccontext.SyncContext, hostSvc, virtualSvc types.NamespacedName) (bool, error) {
+	hostService := &corev1.Service{}
+	err := ctx.HostClient.Get(ctx, hostSvc, hostService)
+	if kerrors.IsNotFound(err) {
+		return false, nil
+	} else if err != nil {
+		return false, fmt.Errorf("get host service %s: %w", hostSvc.String(), err)
+	}
+
+	// mappings.IsManaged is not used here, because it also reports every host object that is in the name mapping
+	// store as managed, which includes a host service that was created on the host and imported
+	return hostService.Labels[translate.MarkerLabel] == translate.VClusterName &&
+		hostService.Annotations[translate.NameAnnotation] == virtualSvc.Name &&
+		hostService.Annotations[translate.NamespaceAnnotation] == virtualSvc.Namespace, nil
 }
 
 func (s *endpointSliceSyncer) translateSpec(ctx *synccontext.SyncContext, endpointSlice *discoveryv1.
```

---

### Incident Patch 2: `d2308aec` (2026-12-08)
**Commit Message**: fix(auth): increase auth intercept coverage (#2864)

* fix(auth): increase auth intercept coverage

* fix: expand to all subresources

Monorepo-Commit: 526ccb3bbb0b3577590c1b25e432600cf31563a6

**File**: `pkg/server/server.go` (modified, +6/-1)
```diff
@@ -209,9 +209,14 @@ func (s *Server) ServeOnListenerTLS(ctx *synccontext.ControllerContext) error {
 	redirectAuthResources := []delegatingauthorizer.GroupVersionResourceVerb{
 		{
 			GroupVersionResource: corev1.SchemeGroupVersion.WithResource("services"),
-			Verb:                 "create",
+			Verb:                 "create,update",
 			SubResource:          "",
 		},
+		{
+			GroupVersionResource: corev1.SchemeGroupVersion.WithResource("nodes"),
+			Verb:                 "update,patch",
+			SubResource:          "*",
+		},
 	}
 	redirectAuthNonResources := []delegatingauthorizer.PathVerb{}
 	redirectAuthResources = append(redirectAuthResources, s.redirectResources...)
```

**File**: `pkg/server/server_test.go` (modified, +233/-1)
```diff
@@ -1,6 +1,238 @@
 package server
 
-import "testing"
+import (
+	"context"
+	"crypto/tls"
+	"crypto/x509"
+	"fmt"
+	"net"
+	"net/http"
+	"strings"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/loft-sh/vcluster/pkg/config"
+	"github.com/loft-sh/vcluster/pkg/constants"
+	"github.com/loft-sh/vcluster/pkg/syncer/synccontext"
+	authorizationv1 "k8s.io/api/authorization/v1"
+	corev1 "k8s.io/api/core/v1"
+	"k8s.io/apiserver/pkg/server/dynamiccertificates"
+	certutil "k8s.io/client-go/util/cert"
+	"sigs.k8s.io/controller-runtime/pkg/client"
+	"sigs.k8s.io/controller-runtime/pkg/client/fake"
+	"sigs.k8s.io/controller-runtime/pkg/client/interceptor"
+)
+
+type staticCertSyncer struct {
+	dynamiccertificates.CertKeyContentProvider
+}
+
+func (staticCertSyncer) AddListener(dynamiccertificates.Listener) {}
+
+func (staticCertSyncer) RunOnce(context.Context) error { return nil }
+
+func (staticCertSyncer) Run(ctx context.Context, _ int) { <-ctx.Done() }
+
+func TestServeOnListenerTLSAuthorizesInterceptedRequests(t *testing.T) {
+	// keep delegated authentication off any cluster the test happens to run in
+	t.Setenv("KUBERNETES_SERVICE_HOST", "")
+
+	certPEM, keyPEM, err := certutil.GenerateSelfSignedCertKey("127.0.0.1", nil, nil)
+	if err != nil {
+		t.Fatalf("generate serving cert: %v", err)
+	}
+	servingCert, err := dynamiccertificates.NewStaticCertKeyContent("test", certPEM, keyPEM)
+	if err != nil {
+		t.Fatalf("load serving cert: %v", err)
+	}
+	rootCAs := x509.NewCertPool()
+	if !rootCAs.AppendCertsFromPEM(certPEM) {
+		t.Fatal("add serving cert to the root pool")
+	}
+
+	var reviews atomic.Int32
+	var lastReview atomic.Pointer[authorizationv1.ResourceAttributes]
+	virtualClient := fake.NewClientBuilder().
+		WithIndex(&corev1.Node{}, constants.IndexByHostName, func(client.Object) []string { return nil }).
+		WithInterceptorFuncs(interceptor.Funcs{
+			Create: func(ctx context.Context, c client.WithWatch, obj client.Object, opts ...client.CreateOption) error {
+				sar, ok := obj.(*authorizationv1.SubjectAccessReview)
+				if !ok {
+					return c.Create(ctx, obj, opts...)
+				}
+				reviews.Add(1)
+				lastReview.Store(sar.Spec.ResourceAttributes.DeepCopy())
+				sar.Status.Allowed = false
+				return nil
+			},
+		}).Build()
+
+	// stands in for the filters NewServer installs, which handle these requests with privileged clients
+	var mu sync.Mutex
+	reached := map[string]int{}
+	mux := http.NewServeMux()
+	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
+		mu.Lock()
+		reached[r.Method+" "+r.URL.Path]++
+		mu.Unlock()
+		w.Header().Set("Content-Type", "application/json")
+		_, _ = w.Write([]byte("{}"))
+	})
+	reachedCount := func(key string) int {
+		mu.Lock()
+		defer mu.Unlock()
+		return reached[key]
+	}
+
+	s := &Server{
+		uncachedVirtualClient: virtualClient,
+		cachedVirtualClient:   virtualClient,
+		certSyncer:            staticCertSyncer{CertKeyContentProvider: servingCert},
+		handler:               mux,
+	}
+
+	listener, err := net.Listen("tcp", "127.0.0.1:0")
+	if err != nil {
+		t.Fatalf("find a free port: %v", err)
+	}
+	port := listener.Addr().(*net.TCPAddr).Port
+	_ = listener.Close()
+
+	vConfig := &config.VirtualClusterConfig{}
+	vConfig.ControlPlane.Proxy.BindAddress = "127.0.0.1"
+	vConfig.ControlPlane.Proxy.Port = port
+
+	stop := make(chan struct{})
+	serveErr := make(chan error, 1)
+	go func() {
+		serveErr <- s.ServeOnListenerTLS(&synccontext.ControllerContext{
+			Config:              vConfig,
+			StopChan:            stop,
+			HostNamespaceClient: virtualClient,
+		})
+	}()
+	t.Cleanup(func() {
+		close(stop)
+		select {
+		case <-serveErr:
+		case <-time.After(10 * time.Second):
+			t.Error("server did not stop")
+		}
+	})
+
+	httpClient := &http.Client{
+		Timeout:   5 * time.Second,
+		Transport: &http.Transport{TLSClientConfig: &tls.Config{RootCAs: rootCAs, MinVersion: tls.VersionTLS12}},
+	}
+	baseURL := fmt.Sprintf("https://127.0.0.1:%d", port)
+
+	deadline := time.Now().Add(30 * time.Second)
+	for {
+		resp, err := httpClient.Get(baseURL + "/version")
+		if err == nil {
+			_ = resp.Body.Close()
+			break
+		}
+		select {
+		case err := <-serveErr:
+			serveErr <- err
+			t.Fatalf("server stopped before serving: %v", err)
+		default:
+		}
+		if time.Now().After(deadline) {
+			t.Fatalf("server did not start serving: %v", err)
+		}
+		time.Sleep(100 * time.Millisecond)
+	}
+
+	tests := []struct {
+		name       string
+		method     string
+		path       string
+		wantStatus int
+		wantPassed bool
+		wantReview authorizationv1.ResourceAttributes
+	}{
+		{
+			name: "services create", method: http.MethodPost, path: "/api/v1/namespaces/default/services", wantStatus: http.StatusForbidden,
+			wantReview: authorizationv1.ResourceAttributes{Namespace: "default", Verb: "create", Version: "v1", Resource: "services"},
+		},
+		{
+			name: "services update", method: http.MethodPut, path: "/api/v1/namespaces/default/services/target", wantStatus: http.StatusF
```

#### Recent Merged Pull Requests:
- **PR #4306** (2026-12-04): fix(cli): return `[]` instead of `null` for `vcluster certs check --output json` (@Neerajpathak07)
- **PR #4305** (2026-12-03): fix(cli): return `[]` instead of `null` for `vcluster list --output json` with no clusters (@Neerajpathak07)
- **PR #4300** (2026-11-30): fix(syncer): keep snapshot and restore request labels off host objects (backport v0.35) (@FabianKramm)
- **PR #4299** (2026-11-30): fix(syncer): keep snapshot and restore request labels off host objects (backport v0.36) (@FabianKramm)
- **PR #4291** (2026-11-23): fix(telemetry): send a config summary and an error category from the control plane (backport v0.35 oss) (@loft-bot)
- **PR #4290** (2026-11-23): fix(telemetry): send a config summary and an error category from the control plane (backport v0.36 oss) (@loft-bot)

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

## X. syncer): stop tenant labels from forging helm releases or retargeting endpointsl

**RULE**:
When implementing operations in `e2e/test_core/sync/test_pods.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in loft-sh/vcluster. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `007a745d`: syncer): stop tenant labels from forging helm releases or retargeting endpointslices on the host. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `e2e/test_core/sync/test_pods.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			It("should not let a tenant Secret or ConfigMap labelled like a Helm release reach the host as a release record", func(ctx context.Context) {
				// GHSA-3j6c-xf77-p979: Helm on the host reads Secrets (or ConfigMaps with HELM_DRIVER=configmap)
				// labelled owner=helm,name=<release> in the vCluster namespace as revisions of that release, so the
				// owner label must never reach the host copy.
				suffix := random.String(6)
				ns := "pod-helm-labels-test-" + suffix
				createTestNamespace(ctx, ns)

				// the release the tenant targets is the vCluster's own Helm release in its host namespace
				release := vClusterName
				helmLabels := map[string]string{translate.HelmOwnerLabel: "helm", "name": release}
				labelledAtCreate := "helm-labelled-at-create-" + suffix
				labelledLater := "helm-labelled-later-" + suffix
				podName := "pod-helm-labels-" + suffix
				hostNS := vClusterHostNamespace(vClusterName)
				// the start of a gzipped, base64 encoded release, which is all a record needs for this test
				const releasePayload = "H4sI"

				By("Creating a helm.sh/release.v1 Secret and a ConfigMap with the Helm labels, and one of each without", func() {
					for name, objLabel
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `007a745d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
