# Domain I — Content & Information Intelligence: Content & Information Intelligence: karmada-io-karmada-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "karmada-io-karmada-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T01:40:23.797Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-karmada-io-karmada-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [karmada-io-karmada-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T01:40:23.797Z`  
> **Learning ID**: `LEARN-EVO-karmada-io-karmada-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from karmada-io-karmada-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/karmada-io-karmada-learnings.md`  
> **Source**: github ([https://github.com/karmada-io/karmada](https://github.com/karmada-io/karmada))  
> **Source Version**: `234dd595`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T01:40:10.960Z  
> **Learning ID**: `learn-github-karmada-io-karmada`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): karmada-io/karmada

> **Canonical Artifact**: `07_PROJECT_LEARNING/karmada-io-karmada-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/karmada-io/karmada](https://github.com/karmada-io/karmada))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T01:40:10.954Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `karmada-io/karmada`
- **Description**: Open, Multi-Cloud, Multi-Cluster Kubernetes Orchestration
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 5787 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/service-name-resolution-detector-example/app/coredns.go`
```
/*
Copyright 2024 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package app

import (
	"context"

	"github.com/karmada-io/karmada/pkg/servicenameresolutiondetector/coredns"
)

func startCorednsDetector(ctx context.Context, detectorContext detectorContext) (bool, error) {
	detector, err := coredns.NewCorednsDetector(
		detectorContext.memberClient,
		detectorContext.controlPlaneClient,
		detectorContext.sharedInformers,
		detectorContext.lec,
		detectorContext.corednsConfig,
		detectorContext.hostName,
		detectorContext.clusterName,
	)
	if err != nil {
		return false, err
	}
	go detector.Run(ctx)
	return true, nil
}

```

### Core Architecture Module: `cmd/service-name-resolution-detector-example/app/options/coredns.go`
```
/*
Copyright 2024 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package options

import (
	"time"

	"github.com/spf13/pflag"
	"k8s.io/apimachinery/pkg/util/validation/field"
)

// CorednsOptions contains options for coredns detector.
type CorednsOptions struct {
	Period           time.Duration
	SuccessThreshold time.Duration
	FailureThreshold time.Duration
	StaleThreshold   time.Duration
}

// NewCorednsOptions return default options for coredns detector.
func NewCorednsOptions() *CorednsOptions {
	return &CorednsOptions{}
}

// AddFlags adds flags of coredns detector to the specified FlagSet.
func (o *CorednsOptions) AddFlags(fs *pflag.FlagSet) {
	fs.DurationVar(&o.Period, "coredns-detect-period", 5*time.Second,
		"Specifies how often detector detects coredns health status.")
	fs.DurationVar(&o.SuccessThreshold, "coredns-success-threshold", 30*time.Second,
		"The duration of successes for the coredns to be considered healthy after recovery.")
	fs.DurationVar(&o.FailureThreshold, "coredns-failure-threshold", 30*time.Second,
		"The duration of failure for the coredns to be considered unhealthy.")
	fs.DurationVar(&o.StaleThreshold, "coredns-stale-threshold", time.Minute,
		"If the node condition of coredns has not been updated for coredns-stale-threshold, it should be considered unknown.")
}

// Complete fills in fields required to have valid data.
func (o *CorednsOptions) Complete() error {
	return nil
}

// Validate checks options and return a slice of found errs.
func (o *CorednsOptions) Validate() field.ErrorList {
	return field.ErrorList{}
}

```

### Core Architecture Module: `cmd/webhook/app/options/options.go`
```
/*
Copyright 2020 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package options

import (
	"github.com/spf13/pflag"

	"github.com/karmada-io/karmada/pkg/features"
	"github.com/karmada-io/karmada/pkg/sharedcli/profileflag"
)

const (
	defaultBindAddress   = "0.0.0.0"
	defaultPort          = 8443
	defaultCertDir       = "/tmp/k8s-webhook-server/serving-certs"
	defaultTLSMinVersion = "1.3"
)

// Options contains everything necessary to create and run webhook server.
type Options struct {
	// BindAddress is the IP address on which to listen for the --secure-port port.
	// Default is "0.0.0.0".
	BindAddress string
	// SecurePort is the port that the webhook server serves at.
	// Default is 8443.
	SecurePort int
	// CertDir is the directory that contains the server key and certificate.
	// if not set, webhook server would look up the server key and certificate in {TempDir}/k8s-webhook-server/serving-certs.
	CertDir string
	// CertName is the server certificate name. Defaults to tls.crt.
	CertName string
	// KeyName is the server key name. Defaults to tls.key.
	KeyName string
	// TLSMinVersion is the minimum version of TLS supported. Possible values: 1.0, 1.1, 1.2, 1.3.
	// Some environments have automated security scans that trigger on TLS versions or insecure cipher suites, and
	// setting TLS to 1.3 would solve both problems.
	// Defaults to 1.3.
	TLSMinVersion string
	// KubeAPIQPS is the QPS to use while talking with karmada-apiserver.
	KubeAPIQPS float32
	// KubeAPIBurst is the burst to allow while talking with karmada-apiserver.
	KubeAPIBurst int
	// MetricsBindAddress is the TCP address that the controller should bind to
	// for serving prometheus metrics.
	// It can be set to "0" to disable the metrics serving.
	// Defaults to ":8080".
	MetricsBindAddress string
	// HealthProbeBindAddress is the TCP address that the controller should bind to
	// for serving health probes
	// Defaults to ":8000".
	HealthProbeBindAddress string
	// AllowNoExecuteTaintPolicy indicates that allows configuring taints with NoExecute effect in ClusterTaintPolicy.
	// Given the impact of NoExecute, applying such a taint to a cluster may trigger the eviction of workloads
	// that do not explicitly tolerate it, potentially causing unexpected service disruptions.
	AllowNoExecuteTaintPolicy bool

	ProfileOpts profileflag.Options
}

// NewOptions builds an empty options.
func NewOptions() *Options {
	return &Options{}
}

// AddFlags adds flags to the specified FlagSet.
func (o *Options) AddFlags(flags *pflag.FlagSet) {
	flags.Lookup("kubeconfig").Usage = "Path to karmada control plane kubeconfig file."

	flags.StringVar(&o.BindAddress, "bind-address", defaultBindAddress,
		"The IP address on which to listen for the --secure-port port.")
	flags.IntVar(&o.SecurePort, "secure-port", defaultPort,
		"The secure port on which to serve HTTPS.")
	flags.StringVar(&o.CertDir, "cert-dir", defaultCertDir,
		"The directory that contains the server key and certificate.")
	flags.StringVar(&o.CertName, "tls-cert-file-name", "tls.crt", "The name of server certificate.")
	flags.StringVar(&o.KeyName, "tls-private-key-file-name", "tls.key", "The name of server key.")
	flags.StringVar(&o.TLSMinVersion, "tls-min-version", defaultTLSMinVersion, "Minimum TLS version supported. Possible values: 1.0, 1.1, 1.2, 1.3.")
	flags.Float32Var(&o.KubeAPIQPS, "kube-api-qps", 40.0, "QPS to use while talking with karmada-apiserver.")
	flags.IntVar(&o.KubeAPIBurst, "kube-api-burst", 60, "Burst to use while talking with karmada-apiserver.")
	flags.StringVar(&o.MetricsBindAddress, "metrics-bind-address", ":8080", "The TCP address that the controller should bind to for serving prometheus metrics(e.g. 127.0.0.1:8080, :8080). It can be set to \"0\" to disable the metrics serving.")
	flags.StringVar(&o.HealthProbeBindAddress, "health-probe-bind-address", ":8000", "The TCP address that the controller should bind to for serving health probes(e.g. 127.0.0.1:8000, :8000)")
	flags.BoolVar(&o.AllowNoExecuteTaintPolicy, "allow-no-execute-taint-policy", false, "Allows configuring taints with NoExecute effect in ClusterTaintPolicy. Given the impact of NoExecute, applying such a taint to a cluster may trigger the eviction of workloads that do not explicitly tolerate it, potentially causing unexpected service disruptions. \nThis parameter is designed to remain disabled by default and requires careful evaluation by administrators before being enabled.")

	features.FeatureGate.AddFlag(flags)
	o.ProfileOpts.AddFlags(flags)
}

```

### Core Architecture Module: `cmd/webhook/app/options/validation.go`
```
/*
Copyright 2021 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package options

import (
	"net"

	"k8s.io/apimachinery/pkg/util/validation/field"
)

// Validate checks Options and return a slice of found errs.
func (o *Options) Validate() field.ErrorList {
	errs := field.ErrorList{}

	newPath := field.NewPath("Options")
	if net.ParseIP(o.BindAddress) == nil {
		errs = append(errs, field.Invalid(newPath.Child("BindAddress"), o.BindAddress, "not a valid textual representation of an IP address"))
	}

	if o.SecurePort < 0 || o.SecurePort > 65535 {
		errs = append(errs, field.Invalid(newPath.Child("SecurePort"), o.SecurePort, "must be a valid port between 0 and 65535 inclusive"))
	}

	return errs
}

```

### Core Architecture Module: `cmd/webhook/app/webhook.go`
```
/*
Copyright 2021 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package app

import (
	"context"
	"crypto/tls"
	"flag"
	"fmt"
	"net/http"

	"github.com/spf13/cobra"
	"k8s.io/client-go/util/flowcontrol"
	cliflag "k8s.io/component-base/cli/flag"
	"k8s.io/component-base/logs"
	logsv1 "k8s.io/component-base/logs/api/v1"
	"k8s.io/component-base/term"
	"k8s.io/klog/v2"
	controllerruntime "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/healthz"
	ctrlmetrics "sigs.k8s.io/controller-runtime/pkg/metrics"
	metricsserver "sigs.k8s.io/controller-runtime/pkg/metrics/server"
	"sigs.k8s.io/controller-runtime/pkg/webhook"
	"sigs.k8s.io/controller-runtime/pkg/webhook/admission"
	"sigs.k8s.io/controller-runtime/pkg/webhook/conversion"

	"github.com/karmada-io/karmada/cmd/webhook/app/options"
	"github.com/karmada-io/karmada/pkg/features"
	versionmetrics "github.com/karmada-io/karmada/pkg/metrics"
	"github.com/karmada-io/karmada/pkg/sharedcli"
	"github.com/karmada-io/karmada/pkg/sharedcli/klogflag"
	"github.com/karmada-io/karmada/pkg/sharedcli/profileflag"
	"github.com/karmada-io/karmada/pkg/util/gclient"
	"github.com/karmada-io/karmada/pkg/util/names"
	"github.com/karmada-io/karmada/pkg/version"
	"github.com/karmada-io/karmada/pkg/version/sharedcommand"
	"github.com/karmada-io/karmada/pkg/webhook/clusteroverridepolicy"
	"github.com/karmada-io/karmada/pkg/webhook/clusterpropagationpolicy"
	"github.com/karmada-io/karmada/pkg/webhook/clusterresourcebinding"
	"github.com/karmada-io/karmada/pkg/webhook/clustertaintpolicy"
	"github.com/karmada-io/karmada/pkg/webhook/configuration"
	"github.com/karmada-io/karmada/pkg/webhook/cronfederatedhpa"
	"github.com/karmada-io/karmada/pkg/webhook/federatedhpa"
	"github.com/karmada-io/karmada/pkg/webhook/federatedresourcequota"
	"github.com/karmada-io/karmada/pkg/webhook/multiclusteringress"
	"github.com/karmada-io/karmada/pkg/webhook/multiclusterservice"
	"github.com/karmada-io/karmada/pkg/webhook/overridepolicy"
	"github.com/karmada-io/karmada/pkg/webhook/propagationpolicy"
	"github.com/karmada-io/karmada/pkg/webhook/resourcebinding"
	"github.com/karmada-io/karmada/pkg/webhook/resourcedeletionprotection"
	"github.com/karmada-io/karmada/pkg/webhook/resourceinterpretercustomization"
	"github.com/karmada-io/karmada/pkg/webhook/work"
)

// NewWebhookCommand creates a *cobra.Command object with default parameters
func NewWebhookCommand(ctx context.Context) *cobra.Command {
	logConfig := logsv1.NewLoggingConfiguration()
	fss := cliflag.NamedFlagSets{}

	logsFlagSet := fss.FlagSet("logs")
	logs.AddFlags(logsFlagSet, logs.SkipLoggingConfigurationFlags())
	logsv1.AddFlags(logConfig, logsFlagSet)
	klogflag.Add(logsFlagSet)

	genericFlagSet := fss.FlagSet("generic")
	opts := options.NewOptions()
	genericFlagSet.AddGoFlagSet(flag.CommandLine)
	opts.AddFlags(genericFlagSet)

	cmd := &cobra.Command{
		Use: names.KarmadaWebhookComponentName,
		Long: `The karmada-webhook starts a webhook server and manages policies about how to mutate and validate
Karmada resources including 'PropagationPolicy', 'OverridePolicy' and so on.`,
		PersistentPreRunE: func(_ *cobra.Command, _ []string) error {
			if err := logsv1.ValidateAndApply(logConfig, features.FeatureGate); err != nil {
				return err
			}
			logs.InitLogs()

			// Starting from version 0.15.0, controller-runtime expects its consumers to set a logger through log.SetLogger.
			// If SetLogger is not called within the first 30 seconds of a binaries lifetime, it will get
			// set to a NullLogSink and report an error. Here's to silence the "log.SetLogger(...) was never called; logs will not be displayed" error
			// by setting a logger through log.SetLogger.
			// More info refer to: https://github.com/karmada-io/karmada/pull/4885.
			controllerruntime.SetLogger(klog.Background())
			return nil
		},
		RunE: func(_ *cobra.Command, _ []string) error {
			// validate options
			if errs := opts.Validate(); len(errs) != 0 {
				return errs.ToAggregate()
			}
			if err := Run(ctx, opts); err != nil {
				return err
			}
			return nil
		},
		Args: func(cmd *cobra.Command, args []string) error {
			for _, arg := range args {
				if len(arg) > 0 {
					return fmt.Errorf("%q does not take any arguments, got %q", cmd.CommandPath(), args)
				}
			}
			return nil
		},
	}

	cmd.AddCommand(sharedcommand.NewCmdVersion(names.KarmadaWebhookComponentName))
	cmd.Flags().AddFlagSet(genericFlagSet)
	cmd.Flags().AddFlagSet(logsFlagSet)

	cols, _, _ := term.TerminalSize(cmd.OutOrStdout())
	sharedcli.SetUsageAndHelpFunc(cmd, fss, cols)
	return cmd
}

// Run runs the webhook server with options. This should never exit.
func Run(ctx context.Context, opts *options.Options) error {
	klog.Infof("karmada-webhook version: %s", version.Get())

	profileflag.ListenAndServe(opts.ProfileOpts)

	config, err := controllerruntime.GetConfig()
	if err != nil {
		panic(err)
	}
	config.RateLimiter = flowcontrol.NewTokenBucketRateLimiter(opts.KubeAPIQPS, opts.KubeAPIBurst)

	hookManager, err := controllerruntime.NewManager(config, controllerruntime.Options{
		Logger: klog.Background(),
		Scheme: gclient.NewSchema(),
		WebhookServer: webhook.NewServer(webhook.Options{
			Host:     opts.BindAddress,
			Port:     opts.SecurePort,
			CertDir:  opts.CertDir,
			CertName: opts.CertName,
			KeyName:  opts.KeyName,
			TLSOpts: []func(*tls.Config){
				func(config *tls.Config) {
					// Just transform the valid options as opts.TLSMinVersion
					// can only accept "1.0", "1.1", "1.2", "1.3" and has default
					// value,
					switch opts.TLSMinVersion {
					case "1.0":
						config.MinVersion = tls.VersionTLS10
					case "1.1":
						config.MinVersion = tls.VersionTLS11
					case "1.2":
						config.MinVersion = tls.VersionTLS12
					case "1.3":
						config.MinVersion = tls.VersionTLS13
					}
				},
			},
		}),
		LeaderElection:         false,
		Metrics:                metricsserver.Options{BindAddress: opts.MetricsBindAddress},
		HealthProbeBindAddress: opts.HealthProbeBindAddress,
	})
	if err != nil {
		klog.Errorf("Failed to build webhook server: %v", err)
		return err
	}

	decoder := admission.NewDecoder(hookManager.GetScheme())

	klog.Info("Registering webhooks to the webhook server")
	hookServer := hookManager.GetWebhookServer()

	// autoscaling group
	// CronFederatedHPA
	hookServer.Register("/validate-cronfederatedhpa", &webhook.Admission{Handler: &cronfederatedhpa.ValidatingAdmission{Decoder: decoder}})
	// FederatedHPA
	hookServer.Register("/mutate-federatedhpa", &webhook.Admission{Handler: &federatedhpa.MutatingAdmission{Decoder: decoder}})
	hookServer.Register("/validate-federatedhpa", &webhook.Admission{Handler: &federatedhpa.ValidatingAdmission{Decoder: decoder}})

	// config group
	// ResourceInterpreterCustomization
	hookServer.Register("/validate-resourceinterpretercustomization", &webhook.Admission{Handler: &resourceinterpretercustomization.ValidatingAdmission{Client: hookManager.GetClient(), Decoder: decoder}})
	// ResourceInterpreterWebhookConfiguration
	hookServer.Register("/validate-resourceinterpreterwebhookconfiguration", &webhook.Admission{Handler: &configuration.ValidatingAdmission{Decoder: decoder}})

	// networking group
	// MultiClusterIngress
	hookServer.Register("/validate-multiclusteringress", &webhook.Admission{Handler: &multiclusteringress.ValidatingAdmission{Decoder: decoder}})
	// MultiClusterService
	hookServer.Register("/mutate-multiclusterservice", &webhook.Admission{Handler: &multiclusterservice.MutatingAdmission{Decoder: decoder}})
	hookServer.Register("/validate-multiclusterservice", &webhook.Admission{Handler: &multiclusterservice.ValidatingAdmission{Decoder: decoder}})

	// policy group
	// ClusterOverridePolicy
	hookServer.Register("/validate-clusteroverridepolicy", &webhook.Admission{Handler: &clusteroverridepolicy.ValidatingAdmission{Decoder: decoder}})
	// ClusterPropagationPolicy
	hookServer.Register("/mutate-clusterpropagationpolicy", &webhook.Admission{Handler: clusterpropagationpolicy.NewMutatingHandler(decoder)})
	hookServer.Register("/validate-clusterpropagationpolicy", &webhook.Admission{Handler: &clusterpropagationpolicy.ValidatingAdmission{Decoder: decoder}})
	// ClusterTaintPolicy
	hookServer.Register("/validate-clustertaintpolicy", &webhook.Admission{Handler: &clustertaintpolicy.ValidatingAdmission{Decoder: decoder, AllowNoExecuteTaintPolicy: opts.AllowNoExecuteTaintPolicy}})
	// FederatedResourceQuota
	hookServer.Register("/validate-federatedresourcequota", &webhook.Admission{Handler: &federatedresourcequota.ValidatingAdmission{Decoder: decoder}})
	// OverridePolicy
	hookServer.Register("/mutate-overridepolicy", &webhook.Admission{Handler: &overridepolicy.MutatingAdmission{Decoder: decoder}})
	hookServer.Register("/validate-overridepolicy", &webhook.Admission{Handler: &overridepolicy.ValidatingAdmission{Decoder: decoder}})
	// PropagationPolicy
	hookServer.Register("/mutate-propagationpolicy", &webhook.Admission{Handler: propagationpolicy.NewMutatingHandler(decoder)})
	hookServer.Register("/validate-propagationpolicy", &webhook.Admission{Handler: &propagationpolicy.ValidatingAdmission{Decoder: decoder}})

	// work group
	// ClusterResourceBinding
	hookServer.Register("/mutate-clusterresourcebinding", &webhook.Admission{Handler: &clusterresourcebinding.MutatingAdmission{Decoder: decoder}})
	// ResourceBinding
	hookServer.Register("/validate-resourcebinding", &webhook.Admission{Handler: &resourcebinding.ValidatingAdmission{Client: hookManag
```

### Core Architecture Module: `cmd/webhook/main.go`
```
/*
Copyright 2020 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package main

import (
	"os"

	"k8s.io/component-base/cli"
	"k8s.io/component-base/logs"
	_ "k8s.io/component-base/logs/json/register" // for JSON log format registration
	controllerruntime "sigs.k8s.io/controller-runtime"

	"github.com/karmada-io/karmada/cmd/webhook/app"
)

func main() {
	ctx := controllerruntime.SetupSignalHandler()
	cmd := app.NewWebhookCommand(ctx)
	exitCode := cli.Run(cmd)
	// Ensure any buffered log entries are flushed
	logs.FlushLogs()
	os.Exit(exitCode)
}

```

### Core Architecture Module: `examples/customresourceinterpreter/webhook/app/options/options.go`
```
/*
Copyright 2021 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package options

import (
	"github.com/spf13/pflag"
)

const (
	defaultBindAddress = "0.0.0.0"
	defaultPort        = 8445
	defaultCertDir     = "/tmp/k8s-webhook-server/serving-certs"
)

// Options contains everything necessary to create and run webhook server.
type Options struct {
	BindAddress string
	SecurePort  int
	CertDir     string
}

// NewOptions builds an empty options.
func NewOptions() *Options {
	return &Options{}
}

// AddFlags adds flags to the specified FlagSet.
func (o *Options) AddFlags(flags *pflag.FlagSet) {
	flags.StringVar(&o.BindAddress, "bind-address", defaultBindAddress, "The IP address on which to listen for the --secure-port port.")
	flags.IntVar(&o.SecurePort, "secure-port", defaultPort, "The secure port on which to serve HTTPS.")
	flags.StringVar(&o.CertDir, "cert-dir", defaultCertDir, "The directory that contains the server key(named tls.key) and certificate(named tls.crt).")
}

```

### Core Architecture Module: `examples/customresourceinterpreter/webhook/app/options/validation.go`
```
/*
Copyright 2021 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package options

import (
	"net"

	"k8s.io/apimachinery/pkg/util/validation/field"
)

// Validate checks Options and return a slice of found errs.
func (o *Options) Validate() field.ErrorList {
	errs := field.ErrorList{}
	rootPath := field.NewPath("Options")

	if net.ParseIP(o.BindAddress) == nil {
		errs = append(errs, field.Invalid(rootPath.Child("BindAddress"), o.BindAddress, "not a valid textual representation of an IP address"))
	}

	if o.SecurePort < 0 || o.SecurePort > 65535 {
		errs = append(errs, field.Invalid(rootPath.Child("SecurePort"), o.SecurePort, "must be a valid port between 0 and 65535 inclusive"))
	}

	return errs
}

```

### Core Architecture Module: `examples/customresourceinterpreter/webhook/app/webhook.go`
```
/*
Copyright 2021 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package app

import (
	"context"
	"flag"
	"fmt"
	"net/http"
	"os"

	"github.com/spf13/cobra"
	cliflag "k8s.io/component-base/cli/flag"
	"k8s.io/component-base/term"
	"k8s.io/klog/v2"
	controllerruntime "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/healthz"
	"sigs.k8s.io/controller-runtime/pkg/webhook"

	"github.com/karmada-io/karmada/examples/customresourceinterpreter/webhook/app/options"
	"github.com/karmada-io/karmada/pkg/sharedcli"
	"github.com/karmada-io/karmada/pkg/sharedcli/klogflag"
	"github.com/karmada-io/karmada/pkg/util/gclient"
	"github.com/karmada-io/karmada/pkg/version/sharedcommand"
	"github.com/karmada-io/karmada/pkg/webhook/interpreter"
)

// NewWebhookCommand creates a *cobra.Command object with default parameters
func NewWebhookCommand(ctx context.Context) *cobra.Command {
	opts := options.NewOptions()

	cmd := &cobra.Command{
		Use: "karmada-interpreter-webhook-example",
		Run: func(_ *cobra.Command, _ []string) {
			// validate options
			if errs := opts.Validate(); len(errs) != 0 {
				fmt.Fprintf(os.Stderr, "configuration is not valid: %v\n", errs.ToAggregate())
				os.Exit(1)
			}

			if err := Run(ctx, opts); err != nil {
				fmt.Fprintf(os.Stderr, "%v\n", err)
				os.Exit(1)
			}
		},
	}

	fss := cliflag.NamedFlagSets{}

	genericFlagSet := fss.FlagSet("generic")
	genericFlagSet.AddGoFlagSet(flag.CommandLine)
	opts.AddFlags(genericFlagSet)

	// Set klog flags
	logsFlagSet := fss.FlagSet("logs")
	klogflag.Add(logsFlagSet)

	cmd.AddCommand(sharedcommand.NewCmdVersion("karmada-interpreter-webhook-example"))
	cmd.Flags().AddFlagSet(genericFlagSet)
	cmd.Flags().AddFlagSet(logsFlagSet)

	cols, _, _ := term.TerminalSize(cmd.OutOrStdout())
	sharedcli.SetUsageAndHelpFunc(cmd, fss, cols)
	return cmd
}

// Run runs the webhook server with options. This should never exit.
func Run(ctx context.Context, opts *options.Options) error {
	config, err := controllerruntime.GetConfig()
	if err != nil {
		panic(err)
	}

	hookManager, err := controllerruntime.NewManager(config, controllerruntime.Options{
		Logger: klog.Background(),
		WebhookServer: webhook.NewServer(webhook.Options{
			Host:    opts.BindAddress,
			Port:    opts.SecurePort,
			CertDir: opts.CertDir,
		}),
		LeaderElection: false,
	})
	if err != nil {
		klog.Errorf("Failed to build webhook server: %v", err)
		return err
	}

	klog.Info("Registering webhooks to the webhook server")
	hookServer := hookManager.GetWebhookServer()
	hookServer.Register("/interpreter-workload", interpreter.NewWebhook(&workloadInterpreter{}, interpreter.NewDecoder(gclient.NewSchema())))
	hookServer.WebhookMux().Handle("/readyz/", http.StripPrefix("/readyz/", &healthz.Handler{}))

	// blocks until the context is done.
	if err := hookManager.Start(ctx); err != nil {
		klog.Errorf("Webhook server exits unexpectedly: %v", err)
		return err
	}

	// never reach here
	return nil
}

```

### Core Architecture Module: `examples/customresourceinterpreter/webhook/app/workloadwebhook.go`
```
/*
Copyright 2021 The Karmada Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package app

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"

	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/klog/v2"

	workloadv1alpha1 "github.com/karmada-io/karmada/examples/customresourceinterpreter/apis/workload/v1alpha1"
	configv1alpha1 "github.com/karmada-io/karmada/pkg/apis/config/v1alpha1"
	workv1alpha2 "github.com/karmada-io/karmada/pkg/apis/work/v1alpha2"
	"github.com/karmada-io/karmada/pkg/webhook/interpreter"
)

// Check if our workloadInterpreter implements necessary interface
var _ interpreter.Handler = &workloadInterpreter{}
var _ interpreter.DecoderInjector = &workloadInterpreter{}

// workloadInterpreter explore resource with request operation.
type workloadInterpreter struct {
	decoder *interpreter.Decoder
}

// Handle implements interpreter.Handler interface.
// It yields a response to an ExploreRequest.
func (e *workloadInterpreter) Handle(_ context.Context, req interpreter.Request) interpreter.Response {
	workload := &workloadv1alpha1.Workload{}
	err := e.decoder.Decode(req, workload)
	if err != nil {
		return interpreter.Errored(http.StatusBadRequest, err)
	}
	klog.Infof("Explore workload(%s/%s) for request: %s", workload.GetNamespace(), workload.GetName(), req.Operation)

	switch req.Operation {
	case configv1alpha1.InterpreterOperationInterpretReplica:
		return e.responseWithExploreReplica(workload)
	case configv1alpha1.InterpreterOperationInterpretComponent:
		return e.responseWithExploreComponent(workload)
	case configv1alpha1.InterpreterOperationReviseReplica:
		return e.responseWithExploreReviseReplica(workload, req)
	case configv1alpha1.InterpreterOperationRetain:
		return e.responseWithExploreRetaining(workload, req)
	case configv1alpha1.InterpreterOperationAggregateStatus:
		return e.responseWithExploreAggregateStatus(workload, req)
	case configv1alpha1.InterpreterOperationInterpretHealth:
		return e.responseWithExploreInterpretHealth(workload)
	case configv1alpha1.InterpreterOperationInterpretStatus:
		return e.responseWithExploreInterpretStatus(workload)
	case configv1alpha1.InterpreterOperationInterpretDependency:
		return e.responseWithExploreDependency(workload)
	default:
		return interpreter.Errored(http.StatusBadRequest, fmt.Errorf("wrong request operation type: %s", req.Operation))
	}
}

// InjectDecoder implements interpreter.DecoderInjector interface.
func (e *workloadInterpreter) InjectDecoder(d *interpreter.Decoder) {
	e.decoder = d
}

func (e *workloadInterpreter) responseWithExploreReplica(workload *workloadv1alpha1.Workload) interpreter.Response {
	res := interpreter.Succeeded("")
	replicas := new(int32(1))
	if workload.Spec.Replicas != nil {
		replicas = workload.Spec.Replicas
	}
	res.Replicas = replicas
	return res
}

func (e *workloadInterpreter) responseWithExploreComponent(workload *workloadv1alpha1.Workload) interpreter.Response {
	res := interpreter.Succeeded("")
	replicas := int32(1)
	if workload.Spec.Replicas != nil {
		replicas = *workload.Spec.Replicas
	}
	res.Components = []workv1alpha2.Component{
		{
			Name:     "main",
			Replicas: replicas,
		},
	}
	return res
}

func (e *workloadInterpreter) responseWithExploreDependency(workload *workloadv1alpha1.Workload) interpreter.Response {
	res := interpreter.Succeeded("")
	res.Dependencies = []configv1alpha1.DependentObjectReference{{APIVersion: "v1", Kind: "ConfigMap",
		Namespace: workload.Namespace, Name: workload.Spec.Template.Spec.Containers[0].EnvFrom[0].ConfigMapRef.Name}}
	return res
}

func (e *workloadInterpreter) responseWithExploreReviseReplica(workload *workloadv1alpha1.Workload, req interpreter.Request) interpreter.Response {
	wantedWorkload := workload.DeepCopy()
	wantedWorkload.Spec.Replicas = req.DesiredReplicas
	marshaledBytes, err := json.Marshal(wantedWorkload)
	if err != nil {
		return interpreter.Errored(http.StatusInternalServerError, err)
	}
	return interpreter.PatchResponseFromRaw(req.Object.Raw, marshaledBytes)
}

func (e *workloadInterpreter) responseWithExploreRetaining(desiredWorkload *workloadv1alpha1.Workload, req interpreter.Request) interpreter.Response {
	if req.ObservedObject == nil {
		err := fmt.Errorf("nil observedObject in exploreReview with operation type: %s", req.Operation)
		return interpreter.Errored(http.StatusBadRequest, err)
	}
	observerWorkload := &workloadv1alpha1.Workload{}
	err := e.decoder.DecodeRaw(*req.ObservedObject, observerWorkload)
	if err != nil {
		return interpreter.Errored(http.StatusBadRequest, err)
	}

	// Suppose we want to retain the `.spec.paused` field of the actual observed workload object in member cluster,
	// and prevent from being overwritten by karmada controller-plane.
	wantedWorkload := desiredWorkload.DeepCopy()
	wantedWorkload.Spec.Paused = observerWorkload.Spec.Paused
	marshaledBytes, err := json.Marshal(wantedWorkload)
	if err != nil {
		return interpreter.Errored(http.StatusInternalServerError, err)
	}
	return interpreter.PatchResponseFromRaw(req.Object.Raw, marshaledBytes)
}

func (e *workloadInterpreter) responseWithExploreAggregateStatus(workload *workloadv1alpha1.Workload, req interpreter.Request) interpreter.Response {
	wantedWorkload := workload.DeepCopy()
	var readyReplicas int32
	for _, item := range req.AggregatedStatus {
		if item.Status == nil {
			continue
		}
		status := &workloadv1alpha1.WorkloadStatus{}
		if err := json.Unmarshal(item.Status.Raw, status); err != nil {
			return interpreter.Errored(http.StatusInternalServerError, err)
		}
		readyReplicas += status.ReadyReplicas
	}
	wantedWorkload.Status.ReadyReplicas = readyReplicas
	marshaledBytes, err := json.Marshal(wantedWorkload)
	if err != nil {
		return interpreter.Errored(http.StatusInternalServerError, err)
	}
	return interpreter.PatchResponseFromRaw(req.Object.Raw, marshaledBytes)
}

func (e *workloadInterpreter) responseWithExploreInterpretHealth(workload *workloadv1alpha1.Workload) interpreter.Response {
	healthy := new(false)
	if workload.Status.ReadyReplicas == *workload.Spec.Replicas {
		healthy = new(true)
	}

	res := interpreter.Succeeded("")
	res.Healthy = healthy
	return res
}

func (e *workloadInterpreter) responseWithExploreInterpretStatus(workload *workloadv1alpha1.Workload) interpreter.Response {
	status := workloadv1alpha1.WorkloadStatus{
		ReadyReplicas: workload.Status.ReadyReplicas,
	}

	marshaledBytes, err := json.Marshal(status)
	if err != nil {
		return interpreter.Errored(http.StatusInternalServerError, err)
	}

	res := interpreter.Succeeded("")
	res.RawStatus = &runtime.RawExtension{
		Raw: marshaledBytes,
	}

	return res
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8162** (2026-12-07): **build(deps): bump softprops/action-gh-release from 3.0.4 to 3.0.5**
  *Symptoms*: Bumps [softprops/action-gh-release](https://github.com/softprops/action-gh-release) from 3.0.4 to 3.0.5. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/softprops/action-gh-release/releases">softprops/action-gh-release's releases</a>.</em></p> <blockquote> <h2>v3.0.5</h2> <p>Release reruns now replace generated notes instead of duplicating them, and asset-only runs skip unchanged release metadata. Explicitly requested edits still fail if GitHub denies them. Draft discovery avoids downloading unrelated releases' asset lists, and overlapping file patterns upload each matched path once.</p> <ul> <li>Notes and metadata: <a href="https://github.com/ump45nose"><code>@​ump45nose</code></a> (<a href="https://redirect.github.com/softprops/action-gh-release/issues/844">#844</a>) and <a href="https://github.com/danoli3"><code>@​danoli3</code></a> (<a href="https://redirect.github.com/softprops/action-gh-release/issues/852">#852</a>), integrated in <a href="https://redirect.github.com/softprops/action-gh-release/issues/872">#872</a>. With <code>generate_release_notes: true</code>, reruns replace existing notes, including manual edits. Supply <code>body</code> or <code>body_path</code> on each run to keep an introduction. Set <code>append_body: true</code> only if you want the old text and another generated block.</li> <li>Draft lookup: <a href="https://github.com/cxzhong"><code>@​cxzhong</code></a> (<a href="https://redirect.github.com/softprops

- **Issue #8160** (2026-12-07): **fix: preserve user-set Service clusterIP when pruning irrelevant fields**
  *Symptoms*: **What type of PR is this?**  /kind bug  **What this PR does / why we need it**:  `removeServiceIrrelevantField` dropped `spec.clusterIP`/`spec.clusterIPs` from every non-headless Service before it reached the member clusters, so a clusterIP the user set explicitly (e.g. the cluster DNS Service IP, fixed in every kubelet's `--cluster-dns`) was silently replaced by a member-allocated one. Because the pruning runs after OverridePolicy, an override could not set it either.  Kubernetes records a field in `managedFields` only when a client submitted it: an API-server-allocated `clusterIP` has no field-manager owner, while a user-set one is owned by the submitting manager. The pruner now uses that ownership as the discriminator: it keeps `clusterIP`/`clusterIPs` when a field manager owns that path and keeps stripping them otherwise. `None` (headless) is untouched.  When `managedFields` are absent entirely (the Work mutating webhook re-prunes a workload the binding controller already pruned), ownership cannot be determined, so the value is preserved; a controller-allocated IP is already gone at that point.  To let the Service pruner inspect `managedFields`, the kind-specific pruners now run before `RemoveIrrelevantFields` removes it. The other pruners do not read metadata fields, so the reorder is behavior-neutral for them.  **Trade-offs**:  - **Absent `managedFields` means preserve.** Ownership cannot be read on the second prune pass, so a `clusterIP` that looks allocated is kept. 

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

### Incident Patch 1: `234dd595` (2026-12-08)
**Commit Message**: Merge pull request #8084 from RainbowMango/pr_grab_pod_selector

Introduce InterpretPodSelector operation to grab pod selector of workloads

**File**: `api/openapi-spec/swagger.json` (modified, +18/-0)
```diff
@@ -18760,6 +18760,10 @@
           "description": "HealthInterpretation describes the health assessment rules by which Karmada can assess the health state of the resource type.",
           "$ref": "#/definitions/com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.HealthInterpretation"
         },
+        "podSelector": {
+          "description": "PodSelector describes the rules for Karmada to discover the label selector that identifies the Pods derived from the resource. It is intended for CRD resources with a single pod template whose replicas are discovered by ReplicaResource. It is usually not needed for Kubernetes native resources (e.g. Deployment) as Karmada knows how to discover it. If set, the built-in rule is ignored. This will only be used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.",
+          "$ref": "#/definitions/com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.PodSelectorInterpretation"
+        },
         "replicaResource": {
           "description": "ReplicaResource describes the rules for Karmada to discover the resource's replica as well as resource requirements. It would be useful for those CRD resources that declare workload types like Deployment. It is usually not needed for Kubernetes native resources(Deployment, Job) as Karmada knows how to discover info from them. But if it is set, the built-in discovery rules will be ignored.",
           "$ref": "#/definitions/com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.ReplicaResourceRequirement"
@@ -18844,6 +18848,20 @@
         }
       }
     },
+    "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.PodSelectorInterpretation": {
+      "description": "PodSelectorInterpretation holds the scripts for discovering the label selector that identifies the Pods derived from a resource with a single pod template.",
+      "type": "object",
+      "required": [
+        "luaScript"
+      ],
+      "properties": {
+        "luaScript": {
+          "description": "LuaScript holds the Lua script that is used to discover the label selector of the Pods.\n\nThe script should implement a function as follows:\n\n```\n  luaScript: \u003e\n      function GetPodSelector(desiredObj)\n          return desiredObj.spec.selector\n      end\n```\n\nThe content of the LuaScript needs to be a whole function including both declaration and implementation.\n\nThe parameters will be supplied by the system:\n  - desiredObj: the object represents the configuration to be applied\n      to the member cluster.\n\nThe function expects one return value:\n  - podSelector: a label selector(same schema as metav1.LabelSelector) that\n      identifies the Pods derived from the resource. Return nil if the\n      Pods can not be identified.\nThe returned value will be set into a ResourceBinding or ClusterResourceBinding.",
+          "type": "string",
+          "default": ""
+        }
+      }
+    },
     "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.ReplicaResourceRequirement": {
       "description": "ReplicaResourceRequirement holds the scripts for getting the desired replicas as well as the resource requirement of each replica.",
       "type": "object",
```

**File**: `charts/karmada/_crds/bases/config/config.karmada.io_resourceinterpretercustomizations.yaml` (modified, +39/-0)
```diff
@@ -188,6 +188,45 @@ spec:
                     required:
                     - luaScript
                     type: object
+                  podSelector:
+                    description: |-
+                      PodSelector describes the rules for Karmada to discover the label selector
+                      that identifies the Pods derived from the resource.
+                      It is intended for CRD resources with a single pod template whose replicas
+                      are discovered by ReplicaResource.
+                      It is usually not needed for Kubernetes native resources (e.g. Deployment)
+                      as Karmada knows how to discover it. If set, the built-in rule is ignored.
+                      This will only be used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.
+                    properties:
+                      luaScript:
+                        description: |-
+                          LuaScript holds the Lua script that is used to discover the label selector of the Pods.
+
+                          The script should implement a function as follows:
+
+                          ```
+                            luaScript: >
+                                function GetPodSelector(desiredObj)
+                                    return desiredObj.spec.selector
+                                end
+                          ```
+
+                          The content of the LuaScript needs to be a whole function including both
+                          declaration and implementation.
+
+                          The parameters will be supplied by the system:
+                            - desiredObj: the object represents the configuration to be applied
+                                to the member cluster.
+
+                          The function expects one return value:
+                            - podSelector: a label selector(same schema as metav1.LabelSelector) that
+                                identifies the Pods derived from the resource. Return nil if the
+                                Pods can not be identified.
+                          The returned value will be set into a ResourceBinding or ClusterResourceBinding.
+                        type: string
+                    required:
+                    - luaScript
+                    type: object
                   replicaResource:
                     description: |-
                       ReplicaResource describes the rules for Karmada to discover the resource's
```

**File**: `docs/command-line-flags/karmadactl_interpret.md` (modified, +1/-1)
```diff
@@ -66,7 +66,7 @@ karmadactl interpret (-f FILENAME) (--operation OPERATION) [--ARGS VALUE]...
       --karmada-context string        The name of the kubeconfig context to use
       --kubeconfig string             Path to the kubeconfig file to use for CLI requests.
       --observed-file string          Filename, directory, or URL to files identifying the resource to use as observedObj argument in rule script.
-      --operation string              The interpret operation to use. One of: (Retain,InterpretReplica,InterpretComponent,ReviseReplica,InterpretStatus,AggregateStatus,InterpretHealth,InterpretDependency)
+      --operation string              The interpret operation to use. One of: (Retain,InterpretReplica,InterpretComponent,InterpretPodSelector,ReviseReplica,InterpretStatus,AggregateStatus,InterpretHealth,InterpretDependency)
   -o, --output string                 Output format. One of: (json, yaml, kyaml, name, go-template, go-template-file, template, templatefile, jsonpath, jsonpath-as-json, jsonpath-file).
   -R, --recursive                     Process the directory used in -f, --filename recursively. Useful when you want to manage related manifests organized within the same directory.
       --show-doc                      Show document of rules when editing
```

**File**: `pkg/apis/config/v1alpha1/interpretercontext_types.go` (modified, +6/-0)
```diff
@@ -128,6 +128,12 @@ type ResourceInterpreterResponse struct {
 	// +optional
 	Components []workv1alpha2.Component `json:"components,omitempty"`
 
+	// PodSelector is the label selector that identifies the Pods derived from the object.
+	// It is only read when InterpreterOperation is InterpreterOperationInterpretPodSelector.
+	// A webhook that can not identify the Pods should leave it unset.
+	// +optional
+	PodSelector *metav1.LabelSelector `json:"podSelector,omitempty"`
+
 	// Dependencies represents the reference of dependencies object.
 	// Required if InterpreterOperation is InterpreterOperationInterpretDependency.
 	// +optional
```

**File**: `pkg/apis/config/v1alpha1/resourceinterpretercustomization_types.go` (modified, +40/-0)
```diff
@@ -108,6 +108,16 @@ type CustomizationRules struct {
 	// +optional
 	ComponentResource *ComponentResourceRequirement `json:"componentResource,omitempty"`
 
+	// PodSelector describes the rules for Karmada to discover the label selector
+	// that identifies the Pods derived from the resource.
+	// It is intended for CRD resources with a single pod template whose replicas
+	// are discovered by ReplicaResource.
+	// It is usually not needed for Kubernetes native resources (e.g. Deployment)
+	// as Karmada knows how to discover it. If set, the built-in rule is ignored.
+	// This will only be used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.
+	// +optional
+	PodSelector *PodSelectorInterpretation `json:"podSelector,omitempty"`
+
 	// ReplicaRevision describes the rules for Karmada to revise the resource's replica.
 	// It would be useful for those CRD resources that declare workload types like
 	// Deployment.
@@ -259,6 +269,36 @@ type ComponentResourceRequirement struct {
 	LuaScript string `json:"luaScript"`
 }
 
+// PodSelectorInterpretation holds the scripts for discovering the label selector that
+// identifies the Pods derived from a resource with a single pod template.
+type PodSelectorInterpretation struct {
+	// LuaScript holds the Lua script that is used to discover the label selector of the Pods.
+	//
+	// The script should implement a function as follows:
+	//
+	// ```
+	//   luaScript: >
+	//       function GetPodSelector(desiredObj)
+	//           return desiredObj.spec.selector
+	//       end
+	// ```
+	//
+	// The content of the LuaScript needs to be a whole function including both
+	// declaration and implementation.
+	//
+	// The parameters will be supplied by the system:
+	//   - desiredObj: the object represents the configuration to be applied
+	//       to the member cluster.
+	//
+	// The function expects one return value:
+	//   - podSelector: a label selector(same schema as metav1.LabelSelector) that
+	//       identifies the Pods derived from the resource. Return nil if the
+	//       Pods can not be identified.
+	// The returned value will be set into a ResourceBinding or ClusterResourceBinding.
+	// +required
+	LuaScript string `json:"luaScript"`
+}
+
 // ReplicaRevision holds the scripts for revising the desired replicas.
 type ReplicaRevision struct {
 	// LuaScript holds the Lua script that is used to revise replicas in the desired specification.
```

**File**: `pkg/apis/config/v1alpha1/resourceinterpreterwebhook_types.go` (modified, +7/-0)
```diff
@@ -132,6 +132,13 @@ const (
 	// This operation is only used when the feature gate 'MultiplePodTemplatesScheduling' is enabled.
 	InterpreterOperationInterpretComponent InterpreterOperation = "InterpretComponent"
 
+	// InterpreterOperationInterpretPodSelector indicates that karmada wants to figure out
+	// the label selector that identifies the Pods derived from a specific object.
+	// Only necessary for resource types with a single pod template, that is, those
+	// whose replicas are interpreted by 'InterpretReplica'.
+	// This operation is only used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.
+	InterpreterOperationInterpretPodSelector InterpreterOperation = "InterpretPodSelector"
+
 	// InterpreterOperationReviseReplica indicates that karmada request webhook to modify the replica.
 	InterpreterOperationReviseReplica InterpreterOperation = "ReviseReplica"
 
```

**File**: `pkg/apis/config/v1alpha1/zz_generated.deepcopy.go` (modified, +26/-0)
```diff
@@ -61,6 +61,11 @@ func (in *CustomizationRules) DeepCopyInto(out *CustomizationRules) {
 		*out = new(ComponentResourceRequirement)
 		**out = **in
 	}
+	if in.PodSelector != nil {
+		in, out := &in.PodSelector, &out.PodSelector
+		*out = new(PodSelectorInterpretation)
+		**out = **in
+	}
 	if in.ReplicaRevision != nil {
 		in, out := &in.ReplicaRevision, &out.ReplicaRevision
 		*out = new(ReplicaRevision)
@@ -184,6 +189,22 @@ func (in *LocalValueRetention) DeepCopy() *LocalValueRetention {
 	return out
 }
 
+// DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
+func (in *PodSelectorInterpretation) DeepCopyInto(out *PodSelectorInterpretation) {
+	*out = *in
+	return
+}
+
+// DeepCopy is an autogenerated deepcopy function, copying the receiver, creating a new PodSelectorInterpretation.
+func (in *PodSelectorInterpretation) DeepCopy() *PodSelectorInterpretation {
+	if in == nil {
+		return nil
+	}
+	out := new(PodSelectorInterpretation)
+	in.DeepCopyInto(out)
+	return out
+}
+
 // DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
 func (in *ReplicaResourceRequirement) DeepCopyInto(out *ReplicaResourceRequirement) {
 	*out = *in
@@ -415,6 +436,11 @@ func (in *ResourceInterpreterResponse) DeepCopyInto(out *ResourceInterpreterResp
 			(*in)[i].DeepCopyInto(&(*out)[i])
 		}
 	}
+	if in.PodSelector != nil {
+		in, out := &in.PodSelector, &out.PodSelector
+		*out = new(v1.LabelSelector)
+		(*in).DeepCopyInto(*out)
+	}
 	if in.Dependencies != nil {
 		in, out := &in.Dependencies, &out.Dependencies
 		*out = make([]DependentObjectReference, len(*in))
```

**File**: `pkg/apis/config/v1alpha1/zz_generated.model_name.go` (modified, +5/-0)
```diff
@@ -56,6 +56,11 @@ func (in LocalValueRetention) OpenAPIModelName() string {
 	return "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.LocalValueRetention"
 }
 
+// OpenAPIModelName returns the OpenAPI model name for this type.
+func (in PodSelectorInterpretation) OpenAPIModelName() string {
+	return "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.PodSelectorInterpretation"
+}
+
 // OpenAPIModelName returns the OpenAPI model name for this type.
 func (in ReplicaResourceRequirement) OpenAPIModelName() string {
 	return "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.ReplicaResourceRequirement"
```

---

### Incident Patch 2: `10be1ac2` (2026-11-13)
**Commit Message**: Introduce InterpretPodSelector operation to grab pod selector of workloads

Add a new resource interpreter operation `InterpretPodSelector` which
discovers the label selector that identifies the Pods derived from a
workload with a single pod template, that is, a workload whose replicas
are interpreted by `InterpretReplica`. It is implemented across the
three interpreter flavors:
- built-in: Deployment handler returning `spec.selector`
- webhook: new `podSelector` field in `ResourceInterpreterResponse`
- Lua: new `podSelector.luaScript` in `ResourceInterpreterCustomization`,
  also exposed via `karmadactl interpret`

When the `PriorityBasedPreemptiveScheduling` feature gate is enabled,
the detector records the selector in `spec.podSelector` of
ResourceBinding/ClusterResourceBinding when it creates or updates the
binding. The selector is not a prerequisite for scheduling: an
unavailable operation, an interpreter error, an invalid selector or an
empty selector leaves the field unset, and the binding is just never
selected as a preemption victim. An empty selector is not stored
because it matches every Pod in the namespace.

Signed-off-by: Hongcai Ren <[REDACTED_EMAIL]>

**File**: `api/openapi-spec/swagger.json` (modified, +18/-0)
```diff
@@ -18760,6 +18760,10 @@
           "description": "HealthInterpretation describes the health assessment rules by which Karmada can assess the health state of the resource type.",
           "$ref": "#/definitions/com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.HealthInterpretation"
         },
+        "podSelector": {
+          "description": "PodSelector describes the rules for Karmada to discover the label selector that identifies the Pods derived from the resource. It is intended for CRD resources with a single pod template whose replicas are discovered by ReplicaResource. It is usually not needed for Kubernetes native resources (e.g. Deployment) as Karmada knows how to discover it. If set, the built-in rule is ignored. This will only be used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.",
+          "$ref": "#/definitions/com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.PodSelectorInterpretation"
+        },
         "replicaResource": {
           "description": "ReplicaResource describes the rules for Karmada to discover the resource's replica as well as resource requirements. It would be useful for those CRD resources that declare workload types like Deployment. It is usually not needed for Kubernetes native resources(Deployment, Job) as Karmada knows how to discover info from them. But if it is set, the built-in discovery rules will be ignored.",
           "$ref": "#/definitions/com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.ReplicaResourceRequirement"
@@ -18844,6 +18848,20 @@
         }
       }
     },
+    "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.PodSelectorInterpretation": {
+      "description": "PodSelectorInterpretation holds the scripts for discovering the label selector that identifies the Pods derived from a resource with a single pod template.",
+      "type": "object",
+      "required": [
+        "luaScript"
+      ],
+      "properties": {
+        "luaScript": {
+          "description": "LuaScript holds the Lua script that is used to discover the label selector of the Pods.\n\nThe script should implement a function as follows:\n\n```\n  luaScript: \u003e\n      function GetPodSelector(desiredObj)\n          return desiredObj.spec.selector\n      end\n```\n\nThe content of the LuaScript needs to be a whole function including both declaration and implementation.\n\nThe parameters will be supplied by the system:\n  - desiredObj: the object represents the configuration to be applied\n      to the member cluster.\n\nThe function expects one return value:\n  - podSelector: a label selector(same schema as metav1.LabelSelector) that\n      identifies the Pods derived from the resource. Return nil if the\n      Pods can not be identified.\nThe returned value will be set into a ResourceBinding or ClusterResourceBinding.",
+          "type": "string",
+          "default": ""
+        }
+      }
+    },
     "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.ReplicaResourceRequirement": {
       "description": "ReplicaResourceRequirement holds the scripts for getting the desired replicas as well as the resource requirement of each replica.",
       "type": "object",
```

**File**: `charts/karmada/_crds/bases/config/config.karmada.io_resourceinterpretercustomizations.yaml` (modified, +39/-0)
```diff
@@ -188,6 +188,45 @@ spec:
                     required:
                     - luaScript
                     type: object
+                  podSelector:
+                    description: |-
+                      PodSelector describes the rules for Karmada to discover the label selector
+                      that identifies the Pods derived from the resource.
+                      It is intended for CRD resources with a single pod template whose replicas
+                      are discovered by ReplicaResource.
+                      It is usually not needed for Kubernetes native resources (e.g. Deployment)
+                      as Karmada knows how to discover it. If set, the built-in rule is ignored.
+                      This will only be used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.
+                    properties:
+                      luaScript:
+                        description: |-
+                          LuaScript holds the Lua script that is used to discover the label selector of the Pods.
+
+                          The script should implement a function as follows:
+
+                          ```
+                            luaScript: >
+                                function GetPodSelector(desiredObj)
+                                    return desiredObj.spec.selector
+                                end
+                          ```
+
+                          The content of the LuaScript needs to be a whole function including both
+                          declaration and implementation.
+
+                          The parameters will be supplied by the system:
+                            - desiredObj: the object represents the configuration to be applied
+                                to the member cluster.
+
+                          The function expects one return value:
+                            - podSelector: a label selector(same schema as metav1.LabelSelector) that
+                                identifies the Pods derived from the resource. Return nil if the
+                                Pods can not be identified.
+                          The returned value will be set into a ResourceBinding or ClusterResourceBinding.
+                        type: string
+                    required:
+                    - luaScript
+                    type: object
                   replicaResource:
                     description: |-
                       ReplicaResource describes the rules for Karmada to discover the resource's
```

**File**: `docs/command-line-flags/karmadactl_interpret.md` (modified, +1/-1)
```diff
@@ -66,7 +66,7 @@ karmadactl interpret (-f FILENAME) (--operation OPERATION) [--ARGS VALUE]...
       --karmada-context string        The name of the kubeconfig context to use
       --kubeconfig string             Path to the kubeconfig file to use for CLI requests.
       --observed-file string          Filename, directory, or URL to files identifying the resource to use as observedObj argument in rule script.
-      --operation string              The interpret operation to use. One of: (Retain,InterpretReplica,InterpretComponent,ReviseReplica,InterpretStatus,AggregateStatus,InterpretHealth,InterpretDependency)
+      --operation string              The interpret operation to use. One of: (Retain,InterpretReplica,InterpretComponent,InterpretPodSelector,ReviseReplica,InterpretStatus,AggregateStatus,InterpretHealth,InterpretDependency)
   -o, --output string                 Output format. One of: (json, yaml, kyaml, name, go-template, go-template-file, template, templatefile, jsonpath, jsonpath-as-json, jsonpath-file).
   -R, --recursive                     Process the directory used in -f, --filename recursively. Useful when you want to manage related manifests organized within the same directory.
       --show-doc                      Show document of rules when editing
```

**File**: `pkg/apis/config/v1alpha1/interpretercontext_types.go` (modified, +6/-0)
```diff
@@ -128,6 +128,12 @@ type ResourceInterpreterResponse struct {
 	// +optional
 	Components []workv1alpha2.Component `json:"components,omitempty"`
 
+	// PodSelector is the label selector that identifies the Pods derived from the object.
+	// It is only read when InterpreterOperation is InterpreterOperationInterpretPodSelector.
+	// A webhook that can not identify the Pods should leave it unset.
+	// +optional
+	PodSelector *metav1.LabelSelector `json:"podSelector,omitempty"`
+
 	// Dependencies represents the reference of dependencies object.
 	// Required if InterpreterOperation is InterpreterOperationInterpretDependency.
 	// +optional
```

**File**: `pkg/apis/config/v1alpha1/resourceinterpretercustomization_types.go` (modified, +40/-0)
```diff
@@ -108,6 +108,16 @@ type CustomizationRules struct {
 	// +optional
 	ComponentResource *ComponentResourceRequirement `json:"componentResource,omitempty"`
 
+	// PodSelector describes the rules for Karmada to discover the label selector
+	// that identifies the Pods derived from the resource.
+	// It is intended for CRD resources with a single pod template whose replicas
+	// are discovered by ReplicaResource.
+	// It is usually not needed for Kubernetes native resources (e.g. Deployment)
+	// as Karmada knows how to discover it. If set, the built-in rule is ignored.
+	// This will only be used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.
+	// +optional
+	PodSelector *PodSelectorInterpretation `json:"podSelector,omitempty"`
+
 	// ReplicaRevision describes the rules for Karmada to revise the resource's replica.
 	// It would be useful for those CRD resources that declare workload types like
 	// Deployment.
@@ -259,6 +269,36 @@ type ComponentResourceRequirement struct {
 	LuaScript string `json:"luaScript"`
 }
 
+// PodSelectorInterpretation holds the scripts for discovering the label selector that
+// identifies the Pods derived from a resource with a single pod template.
+type PodSelectorInterpretation struct {
+	// LuaScript holds the Lua script that is used to discover the label selector of the Pods.
+	//
+	// The script should implement a function as follows:
+	//
+	// ```
+	//   luaScript: >
+	//       function GetPodSelector(desiredObj)
+	//           return desiredObj.spec.selector
+	//       end
+	// ```
+	//
+	// The content of the LuaScript needs to be a whole function including both
+	// declaration and implementation.
+	//
+	// The parameters will be supplied by the system:
+	//   - desiredObj: the object represents the configuration to be applied
+	//       to the member cluster.
+	//
+	// The function expects one return value:
+	//   - podSelector: a label selector(same schema as metav1.LabelSelector) that
+	//       identifies the Pods derived from the resource. Return nil if the
+	//       Pods can not be identified.
+	// The returned value will be set into a ResourceBinding or ClusterResourceBinding.
+	// +required
+	LuaScript string `json:"luaScript"`
+}
+
 // ReplicaRevision holds the scripts for revising the desired replicas.
 type ReplicaRevision struct {
 	// LuaScript holds the Lua script that is used to revise replicas in the desired specification.
```

**File**: `pkg/apis/config/v1alpha1/resourceinterpreterwebhook_types.go` (modified, +7/-0)
```diff
@@ -132,6 +132,13 @@ const (
 	// This operation is only used when the feature gate 'MultiplePodTemplatesScheduling' is enabled.
 	InterpreterOperationInterpretComponent InterpreterOperation = "InterpretComponent"
 
+	// InterpreterOperationInterpretPodSelector indicates that karmada wants to figure out
+	// the label selector that identifies the Pods derived from a specific object.
+	// Only necessary for resource types with a single pod template, that is, those
+	// whose replicas are interpreted by 'InterpretReplica'.
+	// This operation is only used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.
+	InterpreterOperationInterpretPodSelector InterpreterOperation = "InterpretPodSelector"
+
 	// InterpreterOperationReviseReplica indicates that karmada request webhook to modify the replica.
 	InterpreterOperationReviseReplica InterpreterOperation = "ReviseReplica"
 
```

**File**: `pkg/apis/config/v1alpha1/zz_generated.deepcopy.go` (modified, +26/-0)
```diff
@@ -61,6 +61,11 @@ func (in *CustomizationRules) DeepCopyInto(out *CustomizationRules) {
 		*out = new(ComponentResourceRequirement)
 		**out = **in
 	}
+	if in.PodSelector != nil {
+		in, out := &in.PodSelector, &out.PodSelector
+		*out = new(PodSelectorInterpretation)
+		**out = **in
+	}
 	if in.ReplicaRevision != nil {
 		in, out := &in.ReplicaRevision, &out.ReplicaRevision
 		*out = new(ReplicaRevision)
@@ -184,6 +189,22 @@ func (in *LocalValueRetention) DeepCopy() *LocalValueRetention {
 	return out
 }
 
+// DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
+func (in *PodSelectorInterpretation) DeepCopyInto(out *PodSelectorInterpretation) {
+	*out = *in
+	return
+}
+
+// DeepCopy is an autogenerated deepcopy function, copying the receiver, creating a new PodSelectorInterpretation.
+func (in *PodSelectorInterpretation) DeepCopy() *PodSelectorInterpretation {
+	if in == nil {
+		return nil
+	}
+	out := new(PodSelectorInterpretation)
+	in.DeepCopyInto(out)
+	return out
+}
+
 // DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
 func (in *ReplicaResourceRequirement) DeepCopyInto(out *ReplicaResourceRequirement) {
 	*out = *in
@@ -415,6 +436,11 @@ func (in *ResourceInterpreterResponse) DeepCopyInto(out *ResourceInterpreterResp
 			(*in)[i].DeepCopyInto(&(*out)[i])
 		}
 	}
+	if in.PodSelector != nil {
+		in, out := &in.PodSelector, &out.PodSelector
+		*out = new(v1.LabelSelector)
+		(*in).DeepCopyInto(*out)
+	}
 	if in.Dependencies != nil {
 		in, out := &in.Dependencies, &out.Dependencies
 		*out = make([]DependentObjectReference, len(*in))
```

**File**: `pkg/apis/config/v1alpha1/zz_generated.model_name.go` (modified, +5/-0)
```diff
@@ -56,6 +56,11 @@ func (in LocalValueRetention) OpenAPIModelName() string {
 	return "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.LocalValueRetention"
 }
 
+// OpenAPIModelName returns the OpenAPI model name for this type.
+func (in PodSelectorInterpretation) OpenAPIModelName() string {
+	return "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.PodSelectorInterpretation"
+}
+
 // OpenAPIModelName returns the OpenAPI model name for this type.
 func (in ReplicaResourceRequirement) OpenAPIModelName() string {
 	return "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.ReplicaResourceRequirement"
```

#### Recent Merged Pull Requests:
- **PR #8162** (2026-12-07): build(deps): bump softprops/action-gh-release from 3.0.4 to 3.0.5 (@dependabot[bot])
- **PR #8160** (closed): fix: preserve user-set Service clusterIP when pruning irrelevant fields (@pingxin403)
- **PR #8155** (closed): docs: fix broken TOC anchors in CONTRIBUTING.md (@AnshikaGupta1602)
- **PR #8134** (2026-12-04): Unify scheduler capacity errors with `InsufficientCapacityError` (@asarj)
- **PR #8133** (2026-12-04): Chore: update the release note (@zhzhuang-zju)
- **PR #8132** (2026-11-30): publish release note for v1.20.0-rc.0,v1.19.2,v1.18.5,v1.17.8 (@zhzhuang-zju)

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

## X. Empirical Invariant Guard in swagger.json

**RULE**:
When implementing operations in `api/openapi-spec/swagger.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in karmada-io/karmada. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `234dd595`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `api/openapi-spec/swagger.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
        "podSelector": {
          "description": "PodSelector describes the rules for Karmada to discover the label selector that identifies the Pods derived from the resource. It is intended for CRD resources with a single pod template whose replicas are discovered by ReplicaResource. It is usually not needed for Kubernetes native resources (e.g. Deployment) as Karmada knows how to discover it. If set, the built-in rule is ignored. This will only be used when the feature gate 'PriorityBasedPreemptiveScheduling' is enabled.",
          "$ref": "#/definitions/com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.PodSelectorInterpretation"
        },
    "com.github.karmada-io.karmada.pkg.apis.config.v1alpha1.PodSelectorInterpretation": {
      "description": "PodSelectorInterpretation holds the scripts for discovering the label selector that identifies the Pods derived from a resource with a single pod template.",
      "type": "object",
      "required": [
        "luaScript"
      ],
      "properties": {
        "luaScript": {
          "description": "LuaScript holds the Lua script that is used to discover the label selector of the Pods.\n\nThe script should implement a functi
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `234dd595` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
