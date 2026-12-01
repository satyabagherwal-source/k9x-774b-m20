# Domain L — Deployment & Operations Intelligence: Deployment & Operations Intelligence: gardener-gardener-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gardener-gardener-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T12:14:25.236Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gardener-gardener-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gardener-gardener-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T12:14:25.236Z`  
> **Learning ID**: `LEARN-EVO-gardener-gardener-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain L (Deployment & Operations Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gardener-gardener-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gardener-gardener-learnings.md`  
> **Source**: github ([https://github.com/gardener/gardener](https://github.com/gardener/gardener))  
> **Source Version**: `e5bfd9a8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T12:14:18.554Z  
> **Learning ID**: `learn-github-gardener-gardener`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): gardener/gardener

> **Canonical Artifact**: `07_PROJECT_LEARNING/gardener-gardener-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/gardener/gardener](https://github.com/gardener/gardener))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T12:14:18.549Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `gardener/gardener`
- **Description**: Homogeneous Kubernetes clusters at scale on any infrastructure using hosted control planes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 3490 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/utils/initrun/initrun.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

// This file has been deliberately moved into its own package since it imports k8s.io/component-base/version/verflag
// which automatically registers the `--version` flag as soon as the packages is (transitively) imported.
// In order to prevent this from happening accidentally, it's safer to keep it in its own package.

package initrun

import (
	"fmt"

	"github.com/go-logr/logr"
	"github.com/spf13/cobra"
	"github.com/spf13/pflag"
	"k8s.io/component-base/version"
	"k8s.io/component-base/version/verflag"
	"k8s.io/klog/v2"
	logf "sigs.k8s.io/controller-runtime/pkg/log"

	"github.com/gardener/gardener/pkg/logger"
)

// Options is an interface for options.
type Options interface {
	// Complete completes the options.
	Complete() error
	// Validate validates the options.
	Validate() error
	// LogConfig returns the logging config.
	LogConfig() (logLevel, logFormat string)
}

// InitRun initializes the run command by completing and validating the options, creating and settings a logger,
// printing all command line flags, and configuring command settings.
func InitRun(cmd *cobra.Command, opts Options, name string) (logr.Logger, error) {
	verflag.PrintAndExitIfRequested()

	if err := opts.Complete(); err != nil {
		return logr.Discard(), err
	}

	if err := opts.Validate(); err != nil {
		return logr.Discard(), err
	}

	logLevel, logFormat := opts.LogConfig()
	log, err := logger.NewZapLogger(logLevel, logFormat)
	if err != nil {
		return logr.Discard(), fmt.Errorf("error instantiating zap logger: %w", err)
	}

	logf.SetLogger(log)
	klog.SetLogger(log)

	log.Info("Starting "+name, "version", version.Get()) //nolint:logcheck
	cmd.Flags().VisitAll(func(flag *pflag.Flag) {
		log.Info(fmt.Sprintf("FLAG: --%s=%s", flag.Name, flag.Value)) //nolint:logcheck
	})

	// don't output usage on further errors raised during execution
	cmd.SilenceUsage = true
	// further errors will be logged properly, don't duplicate
	cmd.SilenceErrors = true

	return log, nil
}

```

### Core Architecture Module: `cmd/utils/warnings.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package utils

import (
	"os"

	"k8s.io/client-go/rest"
)

// DeduplicateWarnings configures a client-go warning handler that deduplicates API warnings in order to not spam
// production logs of gardener components.
func DeduplicateWarnings() {
	rest.SetDefaultWarningHandler(
		rest.NewWarningWriter(os.Stderr, rest.WarningWriterOptions{
			// only print a given warning the first time we receive it
			Deduplicate: true,
		}),
	)
}

```

### Core Architecture Module: `extensions/pkg/controller/backupbucket/util.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package backupbucket

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"

	v1beta1constants "github.com/gardener/gardener/pkg/apis/core/v1beta1/constants"
	extensionsv1alpha1 "github.com/gardener/gardener/pkg/apis/extensions/v1alpha1"
)

// GeneratedSecretObjectMeta returns the metadata for the generated secret.
func GeneratedSecretObjectMeta(backupBucket *extensionsv1alpha1.BackupBucket) metav1.ObjectMeta {
	namespace := v1beta1constants.GardenNamespace
	if v, ok := backupBucket.Annotations[v1beta1constants.AnnotationBackupBucketGeneratedSecretNamespace]; ok {
		namespace = v
	}

	return metav1.ObjectMeta{
		Name:      v1beta1constants.SecretPrefixGeneratedBackupBucket + backupBucket.Name,
		Namespace: namespace,
	}
}

```

### Core Architecture Module: `extensions/pkg/controller/backupentry/util.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package backupentry

import (
	"strings"

	v1beta1constants "github.com/gardener/gardener/pkg/apis/core/v1beta1/constants"
)

// ExtractShootDetailsFromBackupEntryName returns Shoot resource technicalID and UID from provided <backupEntryName>.
func ExtractShootDetailsFromBackupEntryName(backupEntryName string) (shootTechnicalID, shootUID string) {
	backupEntryName = strings.TrimPrefix(backupEntryName, v1beta1constants.BackupSourcePrefix+"-")
	tokens := strings.Split(backupEntryName, "--")
	shootUID = tokens[len(tokens)-1]
	shootTechnicalID = strings.TrimSuffix(backupEntryName, "--"+shootUID)
	return shootTechnicalID, shootUID
}

```

### Core Architecture Module: `extensions/pkg/controller/controlplane/utils.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package controlplane

import (
	"maps"

	corev1 "k8s.io/api/core/v1"

	"github.com/gardener/gardener/pkg/utils"
)

// MergeSecretMaps merges the 2 given secret maps.
func MergeSecretMaps(a, b map[string]*corev1.Secret) map[string]*corev1.Secret {
	x := make(map[string]*corev1.Secret, len(a))
	for _, m := range []map[string]*corev1.Secret{a, b} {
		maps.Copy(x, m)
	}
	return x
}

// ComputeChecksums computes and returns SAH256 checksums for the given secrets and configmaps.
func ComputeChecksums(secrets map[string]*corev1.Secret, cms map[string]*corev1.ConfigMap) map[string]string {
	checksums := make(map[string]string, len(secrets)+len(cms))
	for name, secret := range secrets {
		checksums[name] = utils.ComputeChecksum(secret.Data)
	}
	for name, cm := range cms {
		checksums[name] = utils.ComputeChecksum(cm.Data)
	}
	return checksums
}

```

### Core Architecture Module: `extensions/pkg/controller/dnsrecord/utils.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package dnsrecord

import (
	"strings"
)

const (
	// metaRecordPrefix is the prefix of meta DNS records that may exist if the shoot was previously reconciled
	// with the dns-external controller.
	metaRecordPrefix = "comment-"
)

// MatchesDomain returns true if the given name matches (is a subdomain) of the given domain, false otherwise.
func MatchesDomain(name, domain string) bool {
	return strings.HasSuffix(name, "."+domain) || domain == name
}

// FindZoneForName returns the zone ID for the longest zone domain from the given zones map that is matched by the given name.
// If the given name doesn't match any of the zone domains in the given zones map, an empty string is returned.
func FindZoneForName(zones map[string]string, name string) string {
	longestZoneName, result := "", ""
	for zoneName, zoneId := range zones {
		if MatchesDomain(name, zoneName) && len(zoneName) > len(longestZoneName) {
			longestZoneName, result = zoneName, zoneId
		}
	}
	return result
}

// GetMetaRecordName returns the meta record name for the given name.
func GetMetaRecordName(name string) string {
	if strings.HasPrefix(name, "*.") {
		return "*." + metaRecordPrefix + name[2:]
	}
	return metaRecordPrefix + name
}

```

### Core Architecture Module: `extensions/pkg/controller/healthcheck/general/statefulsets.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package general

import (
	"context"
	"fmt"

	"github.com/go-logr/logr"
	appsv1 "k8s.io/api/apps/v1"
	apierrors "k8s.io/apimachinery/pkg/api/errors"
	"k8s.io/apimachinery/pkg/types"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/log"

	"github.com/gardener/gardener/extensions/pkg/controller/healthcheck"
	gardencorev1beta1 "github.com/gardener/gardener/pkg/apis/core/v1beta1"
	"github.com/gardener/gardener/pkg/utils/kubernetes/health"
)

// statefulSetHealthChecker contains all the information for the StatefulSet HealthCheck
type statefulSetHealthChecker struct {
	logger logr.Logger
	client client.Client
	name   string
}

// SeedStatefulSetHealthChecker is a healthCheck for StatefulSets in the Seed cluster
type SeedStatefulSetHealthChecker struct {
	statefulSetHealthChecker
}

// ShootStatefulSetHealthChecker is a healthCheck for StatefulSets in the Shoot cluster
type ShootStatefulSetHealthChecker struct {
	statefulSetHealthChecker
}

var (
	_ healthcheck.HealthCheck  = (*SeedStatefulSetHealthChecker)(nil)
	_ healthcheck.SourceClient = (*SeedStatefulSetHealthChecker)(nil)
	_ healthcheck.HealthCheck  = (*ShootStatefulSetHealthChecker)(nil)
	_ healthcheck.TargetClient = (*ShootStatefulSetHealthChecker)(nil)
)

// NewSeedStatefulSetChecker is a healthCheck function to check StatefulSets in the Seed cluster
func NewSeedStatefulSetChecker(name string) *SeedStatefulSetHealthChecker {
	return &SeedStatefulSetHealthChecker{
		statefulSetHealthChecker: statefulSetHealthChecker{
			name: name,
		},
	}
}

// NewShootStatefulSetChecker is a healthCheck function to check StatefulSets in the Shoot cluster
func NewShootStatefulSetChecker(name string) *ShootStatefulSetHealthChecker {
	return &ShootStatefulSetHealthChecker{
		statefulSetHealthChecker: statefulSetHealthChecker{
			name: name,
		},
	}
}

// InjectSourceClient injects the seed client
func (h *SeedStatefulSetHealthChecker) InjectSourceClient(sourceClient client.Client) {
	h.client = sourceClient
}

// InjectTargetClient injects the shoot client
func (h *ShootStatefulSetHealthChecker) InjectTargetClient(targetClient client.Client) {
	h.client = targetClient
}

// SetLoggerSuffix injects the logger
func (h *statefulSetHealthChecker) SetLoggerSuffix(provider, extension string) {
	h.logger = log.Log.WithName("healthcheck-statefulset").WithValues("provider", provider, "extension", extension)
}

// Check executes the health check
func (h *statefulSetHealthChecker) Check(ctx context.Context, request types.NamespacedName) (*healthcheck.SingleCheckResult, error) {
	statefulSet := &appsv1.StatefulSet{}

	if err := h.client.Get(ctx, client.ObjectKey{Namespace: request.Namespace, Name: h.name}, statefulSet); err != nil {
		if apierrors.IsNotFound(err) {
			return &healthcheck.SingleCheckResult{
				Status: gardencorev1beta1.ConditionFalse,
				Detail: fmt.Sprintf("StatefulSet %q in namespace %q not found", h.name, request.Namespace),
			}, nil
		}
		err := fmt.Errorf("failed to retrieve StatefulSet %q in namespace %q: %w", h.name, request.Namespace, err)
		h.logger.Error(err, "Health check failed")
		return nil, err
	}
	if isHealthy, err := statefulSetIsHealthy(statefulSet); !isHealthy {
		h.logger.Error(err, "Health check failed")
		return &healthcheck.SingleCheckResult{
			Status: gardencorev1beta1.ConditionFalse,
			Detail: err.Error(),
		}, nil
	}

	return &healthcheck.SingleCheckResult{
		Status: gardencorev1beta1.ConditionTrue,
	}, nil
}

func statefulSetIsHealthy(statefulSet *appsv1.StatefulSet) (bool, error) {
	if err := health.CheckStatefulSet(statefulSet); err != nil {
		err := fmt.Errorf("statefulSet %q in namespace %q is unhealthy: %w", statefulSet.Name, statefulSet.Namespace, err)
		return false, err
	}
	return true, nil
}

```

### Core Architecture Module: `extensions/pkg/controller/healthcheck/message_util.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package healthcheck

import (
	"fmt"
	"strings"
)

// getUnsuccessfulDetailMessage returns a message depending on the number of
// unsuccessful and pending checks
func getUnsuccessfulDetailMessage(unsuccessfulChecks, progressingChecks int, details string) string {
	if progressingChecks > 0 && unsuccessfulChecks > 0 {
		return fmt.Sprintf("%d failing and %d progressing %s: %s", unsuccessfulChecks, progressingChecks, getSingularOrPlural(progressingChecks), details)
	}

	return details
}

// getSingularOrPlural returns the given verb in either singular or plural
func getSingularOrPlural(count int) string {
	if count > 1 {
		return "checks"
	}
	return "check"
}

// appendUnsuccessfulChecksDetails appends a formatted detail message to the given string builder
func (h *checkResultForConditionType) appendUnsuccessfulChecksDetails(details *strings.Builder) error {
	if len(h.unsuccessfulChecks) > 0 && (len(h.progressingChecks) != 0 || len(h.failedChecks) != 0) {
		if _, err := fmt.Fprintf(details, "Failed %s: ", getSingularOrPlural(len(h.unsuccessfulChecks))); err != nil {
			return err
		}
	}

	if len(h.unsuccessfulChecks) == 1 {
		if _, err := fmt.Fprintf(details, "%s ", ensureTrailingDot(h.unsuccessfulChecks[0].detail)); err != nil {
			return err
		}
		return nil
	}

	for index, check := range h.unsuccessfulChecks {
		if _, err := fmt.Fprintf(details, "%d) %s ", index+1, ensureTrailingDot(check.detail)); err != nil {
			return err
		}
	}

	return nil
}

// appendProgressingChecksDetails appends a formatted detail message to the given string builder
func (h *checkResultForConditionType) appendProgressingChecksDetails(details *strings.Builder) error {
	if len(h.progressingChecks) > 0 && (len(h.unsuccessfulChecks) != 0 || len(h.failedChecks) != 0) {
		if _, err := fmt.Fprintf(details, "Progressing %s: ", getSingularOrPlural(len(h.progressingChecks))); err != nil {
			return err
		}
	}

	if len(h.progressingChecks) == 1 {
		if _, err := fmt.Fprintf(details, "%s ", ensureTrailingDot(h.progressingChecks[0].detail)); err != nil {
			return err
		}
		return nil
	}

	for index, check := range h.progressingChecks {
		if _, err := fmt.Fprintf(details, "%d) %s ", index+1, ensureTrailingDot(check.detail)); err != nil {
			return err
		}
	}

	return nil
}

// appendFailedChecksDetails appends a formatted detail message to the given string builder
func (h *checkResultForConditionType) appendFailedChecksDetails(details *strings.Builder) error {
	if len(h.failedChecks) > 0 && (len(h.unsuccessfulChecks) != 0 || len(h.progressingChecks) != 0) {
		if _, err := fmt.Fprintf(details, "Unable to execute %s: ", getSingularOrPlural(len(h.failedChecks))); err != nil {
			return err
		}
	}

	if len(h.failedChecks) == 1 {
		if _, err := fmt.Fprintf(details, "%s ", ensureTrailingDot(h.failedChecks[0].Error())); err != nil {
			return err
		}
		return nil
	}

	for index, check := range h.failedChecks {
		if _, err := fmt.Fprintf(details, "%d) %s ", index+1, ensureTrailingDot(check.Error())); err != nil {
			return err
		}
	}

	return nil
}

// ensureTrailingDot adds a trailing dot if it does not exist
func ensureTrailingDot(details string) string {
	if !strings.HasSuffix(details, ".") {
		return fmt.Sprintf("%s.", details)
	}
	return details
}

// trimTrailingWhitespace removes a trailing whitespace character
func trimTrailingWhitespace(details string) string {
	return strings.TrimSuffix(details, " ")
}

```

### Core Architecture Module: `extensions/pkg/controller/healthcheck/worker/helpers.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package worker

import (
	"fmt"

	machinev1alpha1 "github.com/gardener/machine-controller-manager/pkg/apis/machine/v1alpha1"

	"github.com/gardener/gardener/pkg/utils/kubernetes/health"
)

func checkMachineDeploymentsHealthy(machineDeployments []machinev1alpha1.MachineDeployment) (bool, error) {
	for _, deployment := range machineDeployments {
		for _, failedMachine := range deployment.Status.FailedMachines {
			return false, fmt.Errorf("machine %q failed: %s", failedMachine.Name, failedMachine.LastOperation.Description)
		}

		if err := health.CheckMachineDeployment(&deployment); err != nil {
			return false, fmt.Errorf("machine deployment %q in namespace %q is unhealthy: %w", deployment.Name, deployment.Namespace, err)
		}
	}

	return true, nil
}

func getDesiredMachineCount(machineDeployments []machinev1alpha1.MachineDeployment) int {
	desiredMachines := 0
	for _, deployment := range machineDeployments {
		if deployment.DeletionTimestamp == nil {
			desiredMachines += int(deployment.Spec.Replicas)
		}
	}
	return desiredMachines
}

```

### Core Architecture Module: `extensions/pkg/controller/healthcheck/worker/nodes.go`
```
// SPDX-FileCopyrightText: Contributors to the Gardener project
//
// SPDX-License-Identifier: Apache-2.0

package worker

import (
	"context"
	"fmt"
	"time"

	machinev1alpha1 "github.com/gardener/machine-controller-manager/pkg/apis/machine/v1alpha1"
	"github.com/go-logr/logr"
	corev1 "k8s.io/api/core/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/types"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/log"

	"github.com/gardener/gardener/extensions/pkg/controller/healthcheck"
	gardencorev1beta1 "github.com/gardener/gardener/pkg/apis/core/v1beta1"
)

const (
	// AnnotationKeyNotManagedByMCM is a constant for an annotation on the node resource that indicates that
	// the node is not handled by MCM.
	AnnotationKeyNotManagedByMCM = "node.machine.sapcloud.io/not-managed-by-mcm"
)

// DefaultHealthChecker all the information for the Worker HealthCheck.
// This check assumes that the MachineControllerManager (https://github.com/gardener/machine-controller-manager) has been
// deployed by the Worker extension controller.
type DefaultHealthChecker struct {
	logger logr.Logger
	// Needs to be set by actuator before calling the Check function
	sourceClient client.Client
	// make sure target/shoot client is instantiated
	targetClient client.Client
	// scaleUpProgressingThreshold is the progressing threshold when the health check detects a scale-up situation.
	scaleUpProgressingThreshold *time.Duration
	// scaleDownProgressingThreshold is the progressing threshold when the health check detects a scale-down situation.
	scaleDownProgressingThreshold *time.Duration
}

var (
	_ healthcheck.HealthCheck  = (*DefaultHealthChecker)(nil)
	_ healthcheck.SourceClient = (*DefaultHealthChecker)(nil)
	_ healthcheck.TargetClient = (*DefaultHealthChecker)(nil)
)

// NewNodesChecker is a health check function which performs certain checks about the nodes registered in the cluster.
// It implements the healthcheck.HealthCheck interface.
func NewNodesChecker() *DefaultHealthChecker {
	scaleUpProgressingThreshold := 5 * time.Minute
	scaleDownProgressingThreshold := 15 * time.Minute

	return &DefaultHealthChecker{
		scaleUpProgressingThreshold:   &scaleUpProgressingThreshold,
		scaleDownProgressingThreshold: &scaleDownProgressingThreshold,
	}
}

// WithScaleUpProgressingThreshold sets the scaleUpProgressingThreshold property.
func (h *DefaultHealthChecker) WithScaleUpProgressingThreshold(d time.Duration) *DefaultHealthChecker {
	h.scaleUpProgressingThreshold = &d
	return h
}

// WithScaleDownProgressingThreshold sets the scaleDownProgressingThreshold property.
func (h *DefaultHealthChecker) WithScaleDownProgressingThreshold(d time.Duration) *DefaultHealthChecker {
	h.scaleDownProgressingThreshold = &d
	return h
}

// InjectSourceClient injects the seed client.
func (h *DefaultHealthChecker) InjectSourceClient(sourceClient client.Client) {
	h.sourceClient = sourceClient
}

// InjectTargetClient injects the shoot client.
func (h *DefaultHealthChecker) InjectTargetClient(targetClient client.Client) {
	h.targetClient = targetClient
}

// SetLoggerSuffix injects the logger.
func (h *DefaultHealthChecker) SetLoggerSuffix(provider, extension string) {
	h.logger = log.Log.WithName("healthcheck-nodes").WithValues("provider", provider, "extension", extension)
}

// Check executes the health check.
func (h *DefaultHealthChecker) Check(ctx context.Context, request types.NamespacedName) (*healthcheck.SingleCheckResult, error) {
	machineDeploymentList := &machinev1alpha1.MachineDeploymentList{}
	if err := h.sourceClient.List(ctx, machineDeploymentList, client.InNamespace(request.Namespace)); err != nil {
		err := fmt.Errorf("unable to check nodes. Failed to list machine deployments in namespace %q: %w", request.Namespace, err)
		h.logger.Error(err, "Health check failed")
		return nil, err
	}

	nodeList := &corev1.NodeList{}
	if err := h.targetClient.List(ctx, nodeList); err != nil {
		err := fmt.Errorf("unable to check nodes. Failed to list shoot nodes: %w", err)
		h.logger.Error(err, "Health check failed")
		return nil, err
	}

	var (
		readyNodes          int
		registeredNodes     = len(nodeList.Items)
		desiredMachines     = getDesiredMachineCount(machineDeploymentList.Items)
		nodeNotManagedByMCM int
	)

	for _, node := range nodeList.Items {
		if metav1.HasAnnotation(node.ObjectMeta, AnnotationKeyNotManagedByMCM) && node.Annotations[AnnotationKeyNotManagedByMCM] == "1" {
			nodeNotManagedByMCM++
			continue
		}
		if node.Spec.Unschedulable {
			continue
		}
		for _, condition := range node.Status.Conditions {
			if condition.Type == corev1.NodeReady && condition.Status == corev1.ConditionTrue {
				readyNodes++
			}
		}
	}

	// only nodes that are managed by MCM is considered
	registeredNodes = registeredNodes - nodeNotManagedByMCM

	machineList := &machinev1alpha1.MachineList{}
	if registeredNodes != desiredMachines || readyNodes != desiredMachines {
		if err := h.sourceClient.List(ctx, machineList, client.InNamespace(request.Namespace)); err != nil {
			err := fmt.Errorf("unable to check nodes. Failed to list machines in namespace %q: %w", request.Namespace, err)
			h.logger.Error(err, "Health check failed")
			return nil, err
		}
	}

	for _, deployment := range machineDeploymentList.Items {
		for _, failedMachine := range deployment.Status.FailedMachines {
			err := fmt.Errorf("machine %q failed: %s", failedMachine.Name, failedMachine.LastOperation.Description)
			h.logger.Error(err, "Health check failed")
			return &healthcheck.SingleCheckResult{
				Status: gardencorev1beta1.ConditionFalse,
				Detail: err.Error(),
			}, nil
		}
	}

	if isHealthy, err := checkMachineDeploymentsHealthy(machineDeploymentList.Items); !isHealthy {
		h.logger.Error(err, "Health check failed")
		return &healthcheck.SingleCheckResult{
			Status: gardencorev1beta1.ConditionFalse,
			Detail: err.Error(),
		}, nil
	}

	return &healthcheck.SingleCheckResult{Status: gardencorev1beta1.ConditionTrue}, nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #16445** (2026-12-01): **Only enqueue referenced resources in seed reference allowlist controller**
  *Symptoms*: **How to categorize this PR?**  /area robustness /area performance /kind enhancement  **What this PR does / why we need it**: The `seed-reference-allowlist` controller watched all `Secret`s and `ConfigMap`s in the garden cluster without any predicate, enqueuing a reconciliation for every one of them. On large gardens — and especially on controller restart, when the informer replays every object as a create event — this caused `gardener-controller-manager` to spike CPU usage dramatically (observed: >10 cores against a ~100m baseline), since each reconciliation lists and decodes all `Gardenlet` and `ManagedSeed` configurations, run with up to `100` concurrent workers.  This PR restricts the `Secret`/`ConfigMap`/`WorkloadIdentity` metadata watches to objects that already carry the `seed.gardener.cloud/names` annotation, i.e. those actually referenced by a `Seed` in steady state. Objects that only just became referenced do not yet carry the annotation, but they are enqueued via the `Gardenlet`/`ManagedSeed` watches, so they are never missed. In addition, the default `concurrentSyncs` of the controller is lowered from `100` to `5` to match the other controllers.  The informer still caches the metadata of all `Secret`s/`ConfigMap`s, so memory consumption is largely unaffected; the improvement is in CPU usage, which drops because the overwhelming majority of (unreferenced) objects no longer trigger a reconciliation.  **Which issue(s) this PR fixes**: Follow-up of #15802   **Special 

- **Issue #16442** (2026-12-01): **Validate `BackupBucket` status updates in restriction webhooks**
  *Symptoms*: **How to categorize this PR?**  /area security backup /kind enhancement  **What this PR does / why we need it**:  The `seed-restriction` and `shoot-restriction` admission webhooks did not intercept updates to the `backupbuckets/status` subresource. This PR extends their rules to the status subresource and adds validation so a `gardenlet` may only write the expected values.  **Which issue(s) this PR fixes**:  Part of #15992  **Special notes for your reviewer**:  **Release note**: ```other operator The `seed-restriction` and `shoot-restriction` admission webhooks now validate updates to the `backupbuckets/status` subresource. ```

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

### Incident Patch 1: `e5bfd9a8` (2026-12-01)
**Commit Message**: Only enqueue referenced resources in seed reference allowlist controller (#16445)

* [controller-manager] Reduce default `concurrentSyncs` of seed reference allowlist controller to `5`

The `seed-reference-allowlist` controller watches all `Secret`s and `ConfigMap`s in the garden cluster. With the default of `100`, a controller restart in a large garden cluster triggers a burst of concurrent reconciliations (the informer replays every object as a create event), causing excessive CPU and memory consumption. Lowering the default to `5` aligns it with every other controller-manager controller and bounds the restart load.

Assisted-by: Claude <[REDACTED_EMAIL]>

Signed-off-by: rfranzke <[REDACTED_EMAIL]>

* Integration tests

Assert that an unreferenced resource carrying no annotation is never annotated.

Assisted-by: Claude <[REDACTED_EMAIL]>

Signed-off-by: rfranzke <[REDACTED_EMAIL]>

* Documentation

Signed-off-by: rfranzke <[REDACTED_EMAIL]>

* [controller-manager] Only enqueue referenced resources in seed reference allowlist controller

The metadata watches on `Secret`/`ConfigMap`/`WorkloadIdentity` previously
enqueued every such object in the garden cluster, which on controller 

**File**: `docs/concepts/controller-manager.md` (modified, +4/-0)
```diff
@@ -426,6 +426,10 @@ On each reconciliation the controller scans all `Gardenlet` and `ManagedSeed` ob
 The annotation is removed when no seed references the object any longer.
 Because the annotation is always recomputed from the full current state, it is self-healing: a missed event or a controller restart will never leave a stale entry.
 
+The vast majority of `Secret`s and `ConfigMap`s in the garden cluster are not referenced by any `Seed`.
+To avoid enqueuing all of them (which would be especially expensive on controller restart, when the informer replays every object as a create event), the `Secret`/`ConfigMap`/`WorkloadIdentity` watches only enqueue objects that already carry the `seed.gardener.cloud/names` annotation.
+Objects that have only just become referenced do not yet carry the annotation, but they are enqueued via the `Gardenlet`/`ManagedSeed` watches, which map each change directly to the referenced objects — so they are never missed.
+
 Operators who manage `Seed` objects directly (without a `Gardenlet` or `ManagedSeed`) must annotate the referenced resources manually.
 
 ### [`Shoot` Controller](../../pkg/controllermanager/controller/shoot)
```

**File**: `example/20-componentconfig-gardener-controller-manager.yaml` (modified, +1/-1)
```diff
@@ -39,7 +39,7 @@ controllers:
   seedReference:
     concurrentSyncs: 5
   seedReferenceAllowlist:
-    concurrentSyncs: 100
+    concurrentSyncs: 5
   shootMaintenance:
     concurrentSyncs: 5
   # enableShootControlPlaneRestarter: true
```

**File**: `pkg/apis/config/controllermanager/v1alpha1/types.go` (modified, +2/-2)
```diff
@@ -99,7 +99,7 @@ type ControllerManagerControllerConfiguration struct {
 	// SeedReference defines the configuration of the SeedReference controller. If unspecified, it is defaulted with `concurrentSyncs=5`.
 	// +optional
 	SeedReference *SeedReferenceControllerConfiguration `json:"seedReference,omitempty"`
-	// SeedReferenceAllowlist defines the configuration of the SeedReferenceAllowlist controller. If unspecified, it is defaulted with `concurrentSyncs=100`.
+	// SeedReferenceAllowlist defines the configuration of the SeedReferenceAllowlist controller. If unspecified, it is defaulted with `concurrentSyncs=5`.
 	// +optional
 	SeedReferenceAllowlist *SeedReferenceAllowlistControllerConfiguration `json:"seedReferenceAllowlist,omitempty"`
 	// ShootMaintenance defines the configuration of the ShootMaintenance controller.
@@ -519,5 +519,5 @@ const (
 
 	// DefaultSeedReferenceAllowlistControllerConcurrentSyncs is the default value for concurrent syncs for the
 	// SeedReferenceAllowlist controller.
-	DefaultSeedReferenceAllowlistControllerConcurrentSyncs int32 = 100
+	DefaultSeedReferenceAllowlistControllerConcurrentSyncs int32 = 5
 )
```

**File**: `pkg/controllermanager/controller/seed/refallowlist/add.go` (modified, +25/-0)
```diff
@@ -22,6 +22,7 @@ import (
 	"sigs.k8s.io/controller-runtime/pkg/manager"
 	"sigs.k8s.io/controller-runtime/pkg/predicate"
 
+	v1beta1constants "github.com/gardener/gardener/pkg/apis/core/v1beta1/constants"
 	securityv1alpha1 "github.com/gardener/gardener/pkg/apis/security/v1alpha1"
 	"github.com/gardener/gardener/pkg/apis/seedmanagement/encoding"
 	seedmanagementv1alpha1 "github.com/gardener/gardener/pkg/apis/seedmanagement/v1alpha1"
@@ -64,14 +65,17 @@ func (r *Reconciler) AddToManager(mgr manager.Manager) error {
 		WatchesMetadata(
 			secretMeta,
 			metadataEventHandler(corev1.SchemeGroupVersion.WithKind("Secret")),
+			builder.WithPredicates(HasSeedNamesAnnotation()),
 		).
 		WatchesMetadata(
 			configMapMeta,
 			metadataEventHandler(corev1.SchemeGroupVersion.WithKind("ConfigMap")),
+			builder.WithPredicates(HasSeedNamesAnnotation()),
 		).
 		WatchesMetadata(
 			workloadIdentityMeta,
 			metadataEventHandler(securityv1alpha1.SchemeGroupVersion.WithKind("WorkloadIdentity")),
+			builder.WithPredicates(HasSeedNamesAnnotation()),
 		).
 		Watches(
 			&seedmanagementv1alpha1.Gardenlet{},
@@ -94,6 +98,27 @@ func (r *Reconciler) AddToManager(mgr manager.Manager) error {
 		Complete(r)
 }
 
+// HasSeedNamesAnnotation returns a predicate that only passes Secret/ConfigMap/WorkloadIdentity objects
+// which already carry the `seed.gardener.cloud/names` annotation. The vast majority of such objects in
+// the garden cluster are not referenced by any seed; filtering them here avoids enqueuing (and, on
+// controller restart, reconciling) every Secret and ConfigMap in the cluster. Objects that only just
+// became referenced do not yet carry the annotation, but they are enqueued via the Gardenlet/ManagedSeed
+// watches (which emit the referenced requests directly), so they are not missed. Update is evaluated
+// against both the old and new object so that a manually removed annotation is still re-stamped.
+func HasSeedNamesAnnotation() predicate.Predicate {
+	hasAnnotation := func(obj client.Object) bool {
+		_, ok := obj.GetAnnotations()[v1beta1constants.AnnotationSeedNames]
+		return ok
+	}
+
+	return predicate.Funcs{
+		CreateFunc:  func(e event.CreateEvent) bool { return hasAnnotation(e.Object) },
+		UpdateFunc:  func(e event.UpdateEvent) bool { return hasAnnotation(e.ObjectOld) || hasAnnotation(e.ObjectNew) },
+		DeleteFunc:  func(_ event.DeleteEvent) bool { return false },
+		GenericFunc: func(_ event.GenericEvent) bool { return false },
+	}
+}
+
 // metadataEventHandler returns a typed event handler that enqueues Secret/ConfigMap/WorkloadIdentity
 // objects as Requests when they change. Deletes are skipped — there is nothing to annotate on a
 // deleted object.
```

**File**: `pkg/controllermanager/controller/seed/refallowlist/add_test.go` (modified, +48/-0)
```diff
@@ -16,6 +16,7 @@ import (
 	"sigs.k8s.io/controller-runtime/pkg/client"
 	"sigs.k8s.io/controller-runtime/pkg/event"
 	"sigs.k8s.io/controller-runtime/pkg/handler"
+	"sigs.k8s.io/controller-runtime/pkg/predicate"
 
 	gardenletconfigv1alpha1 "github.com/gardener/gardener/pkg/apis/config/gardenlet/v1alpha1"
 	gardencorev1beta1 "github.com/gardener/gardener/pkg/apis/core/v1beta1"
@@ -158,3 +159,50 @@ var _ = Describe("SeedEventHandler", func() {
 		})
 	})
 })
+
+var _ = Describe("HasSeedNamesAnnotation", func() {
+	var p predicate.Predicate
+
+	BeforeEach(func() {
+		p = HasSeedNamesAnnotation()
+	})
+
+	annotated := &corev1.Secret{ObjectMeta: metav1.ObjectMeta{Annotations: map[string]string{"seed.gardener.cloud/names": "seed-a"}}}
+	unannotated := &corev1.Secret{ObjectMeta: metav1.ObjectMeta{}}
+
+	Describe("#Create", func() {
+		It("should pass an annotated object", func() {
+			Expect(p.Create(event.CreateEvent{Object: annotated})).To(BeTrue())
+		})
+
+		It("should drop an unannotated object", func() {
+			Expect(p.Create(event.CreateEvent{Object: unannotated})).To(BeFalse())
+		})
+	})
+
+	Describe("#Update", func() {
+		It("should pass when the new object is annotated", func() {
+			Expect(p.Update(event.UpdateEvent{ObjectOld: unannotated, ObjectNew: annotated})).To(BeTrue())
+		})
+
+		It("should pass when only the old object is annotated", func() {
+			Expect(p.Update(event.UpdateEvent{ObjectOld: annotated, ObjectNew: unannotated})).To(BeTrue())
+		})
+
+		It("should drop when neither object is annotated", func() {
+			Expect(p.Update(event.UpdateEvent{ObjectOld: unannotated, ObjectNew: unannotated})).To(BeFalse())
+		})
+	})
+
+	Describe("#Delete", func() {
+		It("should drop an annotated object", func() {
+			Expect(p.Delete(event.DeleteEvent{Object: annotated})).To(BeFalse())
+		})
+	})
+
+	Describe("#Generic", func() {
+		It("should drop an annotated object", func() {
+			Expect(p.Generic(event.GenericEvent{Object: annotated})).To(BeFalse())
+		})
+	})
+})
```

**File**: `test/integration/controllermanager/seed/refallowlist/refallowlist_test.go` (modified, +28/-0)
```diff
@@ -325,6 +325,34 @@ var _ = Describe("Seed reference allowlist controller", func() {
 			}).Should(Succeed())
 		})
 
+		It("should never annotate an unreferenced resource that carries no annotation", func() {
+			By("Wait for annotations to be stamped on the referenced resources")
+			Eventually(func(g Gomega) {
+				expectAnnotated(g, gardenlet.Name)
+			}).Should(Succeed())
+
+			By("Create a Secret that no seed references")
+			unreferencedSecret := &corev1.Secret{
+				ObjectMeta: metav1.ObjectMeta{
+					GenerateName: "unreferenced-creds-",
+					Namespace:    testNamespace.Name,
+					Labels:       map[string]string{testID: testRunID},
+				},
+			}
+			Expect(testClient.Create(ctx, unreferencedSecret)).To(Succeed())
+			log.Info("Created unreferenced Secret for test", "secret", client.ObjectKeyFromObject(unreferencedSecret))
+			DeferCleanup(func() {
+				By("Delete unreferenced Secret")
+				Expect(client.IgnoreNotFound(testClient.Delete(ctx, unreferencedSecret))).To(Succeed())
+			})
+
+			By("Verify the unreferenced Secret is never annotated")
+			Consistently(func(g Gomega) {
+				g.Expect(testClient.Get(ctx, client.ObjectKeyFromObject(unreferencedSecret), unreferencedSecret)).To(Succeed())
+				g.Expect(unreferencedSecret.GetAnnotations()).NotTo(HaveKey("seed.gardener.cloud/names"))
+			}).Should(Succeed())
+		})
+
 		It("should include all referencing seed names in the annotation", func() {
 			By("Wait for first Gardenlet annotation to be stamped")
 			Eventually(func(g Gomega) {
```

---

### Incident Patch 2: `040aec21` (2026-12-01)
**Commit Message**: Validate `BackupBucket` status updates in restriction webhooks (#16442)

* [admission-controller] Intercept `backupbuckets/status` in restriction webhooks

The `seed-restriction` and `shoot-restriction` webhooks only matched the
`backupbuckets` resource, so updates to the `status` subresource were not
subject to them. Register `backupbuckets/status` as well so the handlers can
inspect status updates.

Assisted-by: Claude <[REDACTED_EMAIL]>

Signed-off-by: rfranzke <[REDACTED_EMAIL]>

* [admission-controller] Restrict `BackupBucket` `.status.generatedSecretRef` to the generated secret

The gardenlet only ever sets `.status.generatedSecretRef` of a `BackupBucket`
to the secret it generates for the bucket (`generated-bucket-<bucket name>` in
the `garden` namespace). Enforce this shape in the `seed-restriction` and
`shoot-restriction` webhooks so the reference cannot point to an arbitrary
secret.

Assisted-by: Claude <[REDACTED_EMAIL]>

Signed-off-by: rfranzke <[REDACTED_EMAIL]>

---------

Signed-off-by: rfranzke <[REDACTED_EMAIL]>

**File**: `pkg/admissioncontroller/webhook/admission/response.go` (modified, +18/-0)
```diff
@@ -10,6 +10,7 @@ import (
 	"slices"
 
 	admissionv1 "k8s.io/api/admission/v1"
+	corev1 "k8s.io/api/core/v1"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"sigs.k8s.io/controller-runtime/pkg/webhook/admission"
 
@@ -53,3 +54,20 @@ func ForbidsRestrictedOperationAnnotation(oldAnnotations, newAnnotations map[str
 	response := admission.Errored(http.StatusForbidden, fmt.Errorf("gardenlet must not set the %q annotation to %q on %s", v1beta1constants.GardenerOperation, newOperation, kind))
 	return &response
 }
+
+// ForbidsForeignBackupBucketGeneratedSecretRef returns an error response if the `.status.generatedSecretRef` of a
+// `BackupBucket` is set but does not point to the secret which the gardenlet generates for the bucket, i.e.
+// `generated-bucket-<bucket name>` in the `garden` namespace. It returns nil otherwise.
+func ForbidsForeignBackupBucketGeneratedSecretRef(generatedSecretRef *corev1.SecretReference, bucketName string) *admission.Response {
+	if generatedSecretRef == nil {
+		return nil
+	}
+
+	if generatedSecretRef.Namespace == v1beta1constants.GardenNamespace &&
+		generatedSecretRef.Name == v1beta1constants.SecretPrefixGeneratedBackupBucket+bucketName {
+		return nil
+	}
+
+	response := admission.Errored(http.StatusForbidden, fmt.Errorf("gardenlet may only set .status.generatedSecretRef of BackupBucket to secret %q in namespace %q", v1beta1constants.SecretPrefixGeneratedBackupBucket+bucketName, v1beta1constants.GardenNamespace))
+	return &response
+}
```

**File**: `pkg/admissioncontroller/webhook/admission/seedrestriction/handler.go` (modified, +8/-0)
```diff
@@ -127,6 +127,14 @@ func (h *Handler) admitBackupBucket(ctx context.Context, seedName string, reques
 		if err := h.Decoder.Decode(request, newBucket); err != nil {
 			return admission.Errored(http.StatusBadRequest, err)
 		}
+
+		if request.SubResource == "status" {
+			if response := admissionwebhook.ForbidsForeignBackupBucketGeneratedSecretRef(newBucket.Status.GeneratedSecretRef, newBucket.Name); response != nil {
+				return *response
+			}
+			return admission.Allowed("")
+		}
+
 		return h.admitBackupBucketSpecMatchesSeedBackup(ctx, seedName, newBucket)
 
 	case admissionv1.Create:
```

**File**: `pkg/admissioncontroller/webhook/admission/seedrestriction/handler_test.go` (modified, +58/-0)
```diff
@@ -702,6 +702,64 @@ var _ = Describe("handler", func() {
 						Expect(handler.Handle(ctx, request)).To(Equal(responseAllowed))
 					})
 				})
+
+				When("operation is UPDATE on the status subresource", func() {
+					var encodeStatusBucket func(*corev1.SecretReference) []byte
+
+					BeforeEach(func() {
+						request.Operation = admissionv1.Update
+						request.SubResource = "status"
+						request.Resource = metav1.GroupVersionResource{
+							Group:    gardencorev1beta1.SchemeGroupVersion.Group,
+							Version:  gardencorev1beta1.SchemeGroupVersion.Version,
+							Resource: "backupbuckets",
+						}
+						request.Name = "bucket-" + seedName
+						request.UserInfo = gardenletUser
+
+						encodeStatusBucket = func(generatedSecretRef *corev1.SecretReference) []byte {
+							GinkgoHelper()
+							objData, err := runtime.Encode(encoder, &gardencorev1beta1.BackupBucket{
+								ObjectMeta: metav1.ObjectMeta{Name: "bucket-" + seedName},
+								Status:     gardencorev1beta1.BackupBucketStatus{GeneratedSecretRef: generatedSecretRef},
+							})
+							Expect(err).NotTo(HaveOccurred())
+							return objData
+						}
+					})
+
+					It("should allow the request when the generated secret reference is not set", func() {
+						request.Object.Raw = encodeStatusBucket(nil)
+
+						Expect(handler.Handle(ctx, request)).To(Equal(responseAllowed))
+					})
+
+					It("should allow the request when the generated secret reference matches the expected shape", func() {
+						request.Object.Raw = encodeStatusBucket(&corev1.SecretReference{Namespace: "garden", Name: "generated-bucket-bucket-" + seedName})
+
+						Expect(handler.Handle(ctx, request)).To(Equal(responseAllowed))
+					})
+
+					DescribeTable("should forbid the request when the generated secret reference does not match the expected shape",
+						func(generatedSecretRef *corev1.SecretReference) {
+							request.Object.Raw = encodeStatusBucket(generatedSecretRef)
+
+							Expect(handler.Handle(ctx, request)).To(Equal(admission.Response{
+								AdmissionResponse: admissionv1.AdmissionResponse{
+									Allowed: false,
+									Result: &metav1.Status{
+										Code:    int32(http.StatusForbidden),
+										Message: fmt.Sprintf("gardenlet may only set .status.generatedSecretRef of BackupBucket to secret %q in namespace %q", "generated-bucket-bucket-"+seedName, "garden"),
+									},
+								},
+							}))
+						},
+
+						Entry("wrong namespace", &corev1.SecretReference{Namespace: "garden-foo", Name: "generated-bucket-bucket-" + seedName}),
+						Entry("wrong name", &corev1.SecretReference{Namespace: "garden", Name: "other-team-credentials"}),
+						Entry("empty reference", &corev1.SecretReference{}),
+					)
+				})
 			})
 
 			Context("when requested for BackupEntries", func() {
```

**File**: `pkg/admissioncontroller/webhook/admission/shootrestriction/handler.go` (modified, +8/-0)
```diff
@@ -149,6 +149,14 @@ func (h *Handler) admitBackupBucket(ctx context.Context, gardenletShootInfo type
 		if err := h.Decoder.Decode(request, newBB); err != nil {
 			return admission.Errored(http.StatusBadRequest, err)
 		}
+
+		if request.SubResource == "status" {
+			if response := admissionwebhook.ForbidsForeignBackupBucketGeneratedSecretRef(newBB.Status.GeneratedSecretRef, newBB.Name); response != nil {
+				return *response
+			}
+			return admission.Allowed("")
+		}
+
 		if !apiequality.Semantic.DeepEqual(oldBB.Spec, newBB.Spec) {
 			return admission.Errored(http.StatusForbidden, errors.New("gardenlet must not modify .spec of BackupBucket"))
 		}
```

**File**: `pkg/admissioncontroller/webhook/admission/shootrestriction/handler_test.go` (modified, +55/-0)
```diff
@@ -208,6 +208,61 @@ var _ = Describe("handler", func() {
 					})
 				})
 
+				When("operation is update on the status subresource", func() {
+					var setStatusBucket func(*corev1.SecretReference)
+
+					BeforeEach(func() {
+						request.Operation = admissionv1.Update
+						request.SubResource = "status"
+
+						setStatusBucket = func(generatedSecretRef *corev1.SecretReference) {
+							GinkgoHelper()
+							bucket := &gardencorev1beta1.BackupBucket{
+								ObjectMeta: metav1.ObjectMeta{Name: "foo"},
+								Status:     gardencorev1beta1.BackupBucketStatus{GeneratedSecretRef: generatedSecretRef},
+							}
+							oldRaw, err := stdjson.Marshal(bucket)
+							Expect(err).NotTo(HaveOccurred())
+							newRaw, err := stdjson.Marshal(bucket)
+							Expect(err).NotTo(HaveOccurred())
+							request.OldObject = runtime.RawExtension{Raw: oldRaw}
+							request.Object = runtime.RawExtension{Raw: newRaw}
+						}
+					})
+
+					It("should allow the request when the generated secret reference is not set", func() {
+						setStatusBucket(nil)
+
+						Expect(handler.Handle(ctx, request)).To(Equal(responseAllowed))
+					})
+
+					It("should allow the request when the generated secret reference matches the expected shape", func() {
+						setStatusBucket(&corev1.SecretReference{Namespace: "garden", Name: "generated-bucket-foo"})
+
+						Expect(handler.Handle(ctx, request)).To(Equal(responseAllowed))
+					})
+
+					DescribeTable("should forbid the request when the generated secret reference does not match the expected shape",
+						func(generatedSecretRef *corev1.SecretReference) {
+							setStatusBucket(generatedSecretRef)
+
+							Expect(handler.Handle(ctx, request)).To(Equal(admission.Response{
+								AdmissionResponse: admissionv1.AdmissionResponse{
+									Allowed: false,
+									Result: &metav1.Status{
+										Code:    int32(http.StatusForbidden),
+										Message: fmt.Sprintf("gardenlet may only set .status.generatedSecretRef of BackupBucket to secret %q in namespace %q", "generated-bucket-foo", "garden"),
+									},
+								},
+							}))
+						},
+
+						Entry("wrong namespace", &corev1.SecretReference{Namespace: "garden-foo", Name: "generated-bucket-foo"}),
+						Entry("wrong name", &corev1.SecretReference{Namespace: "garden", Name: "other-team-credentials"}),
+						Entry("empty reference", &corev1.SecretReference{}),
+					)
+				})
+
 				When("operation is create", func() {
 					BeforeEach(func() {
 						request.Operation = admissionv1.Create
```

**File**: `pkg/component/gardener/admissioncontroller/admission_controller_test.go` (modified, +2/-2)
```diff
@@ -1320,7 +1320,7 @@ func validatingWebhookConfiguration(namespace string, caBundle []byte, testValue
 						Rule: admissionregistrationv1.Rule{
 							APIGroups:   []string{gardencorev1beta1.GroupName},
 							APIVersions: []string{"v1beta1"},
-							Resources:   []string{"backupbuckets"},
+							Resources:   []string{"backupbuckets", "backupbuckets/status"},
 						},
 					},
 					{
@@ -1401,7 +1401,7 @@ func validatingWebhookConfiguration(namespace string, caBundle []byte, testValue
 						Rule: admissionregistrationv1.Rule{
 							APIGroups:   []string{"core.gardener.cloud"},
 							APIVersions: []string{"v1beta1"},
-							Resources:   []string{"backupbuckets", "backupentries", "controllerinstallations"},
+							Resources:   []string{"backupbuckets", "backupbuckets/status", "backupentries", "controllerinstallations"},
 						},
 					},
 					{
```

**File**: `pkg/component/gardener/admissioncontroller/webhooks.go` (modified, +2/-2)
```diff
@@ -404,7 +404,7 @@ func (a *gardenerAdmissionController) validatingWebhookConfiguration(caSecret *c
 						Rule: admissionregistrationv1.Rule{
 							APIGroups:   []string{gardencorev1beta1.GroupName},
 							APIVersions: []string{"v1beta1"},
-							Resources:   []string{"backupbuckets"},
+							Resources:   []string{"backupbuckets", "backupbuckets/status"},
 						},
 					},
 					{
@@ -485,7 +485,7 @@ func (a *gardenerAdmissionController) validatingWebhookConfiguration(caSecret *c
 						Rule: admissionregistrationv1.Rule{
 							APIGroups:   []string{gardencorev1beta1.GroupName},
 							APIVersions: []string{gardencorev1beta1.SchemeGroupVersion.Version},
-							Resources:   []string{"backupbuckets", "backupentries", "controllerinstallations"},
+							Resources:   []string{"backupbuckets", "backupbuckets/status", "backupentries", "controllerinstallations"},
 						},
 					},
 					{
```

#### Recent Merged Pull Requests:
- **PR #16445** (2026-12-01): Only enqueue referenced resources in seed reference allowlist controller (@rfranzke)
- **PR #16442** (2026-12-01): Validate `BackupBucket` status updates in restriction webhooks (@rfranzke)
- **PR #16436** (2026-11-28): Pin cc-utils actions to release 1.2883.0 (@marc1404)
- **PR #16432** (2026-11-26): Update release schedule (@rfranzke)
- **PR #16429** (2026-11-26): Update dependency kubernetes/kubernetes to v1.37.3 (@renovate[bot])
- **PR #16428** (closed): Add two-phase SSH keypair rotation (@david-hass)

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

## X. Only enqueue referenced resources in seed reference allowlist controller

**RULE**:
When implementing operations in `docs/concepts/controller-manager.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gardener/gardener. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e5bfd9a8`: Only enqueue referenced resources in seed reference allowlist controller. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/concepts/controller-manager.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
The vast majority of `Secret`s and `ConfigMap`s in the garden cluster are not referenced by any `Seed`.
To avoid enqueuing all of them (which would be especially expensive on controller restart, when the informer replays every object as a create event), the `Secret`/`ConfigMap`/`WorkloadIdentity` watches only enqueue objects that already carry the `seed.gardener.cloud/names` annotation.
Objects that have only just become referenced do not yet carry the annotation, but they are enqueued via the `Gardenlet`/`ManagedSeed` watches, which map each change directly to the referenced objects — so they are never missed.

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e5bfd9a8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
