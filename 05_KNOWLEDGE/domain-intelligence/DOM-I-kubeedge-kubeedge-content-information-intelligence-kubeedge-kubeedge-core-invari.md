# Domain I — Content & Information Intelligence: Content & Information Intelligence: kubeedge/kubeedge Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kubeedge/kubeedge",
  "source_url": "https://github.com/kubeedge/kubeedge",
  "source_version": "116fd32b",
  "license": "Apache-2.0",
  "timestamp": "2026-11-28T20:36:56.509Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kubeedge-kubeedge",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kubeedge/kubeedge](https://github.com/kubeedge/kubeedge) (Revision: `116fd32b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-28T20:36:56.509Z`  
> **Learning ID**: `learn-github-kubeedge-kubeedge`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kubeedge/kubeedge:

# Forensic Learning Record (Deep Inspection): kubeedge/kubeedge

> **Canonical Artifact**: `07_PROJECT_LEARNING/kubeedge-kubeedge-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kubeedge/kubeedge](https://github.com/kubeedge/kubeedge))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-28T20:36:55.143Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kubeedge/kubeedge`
- **Description**: Kubernetes Native Edge Computing Framework (project under CNCF)
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 7646 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cloud/cmd/cloudcore/app/options/options.go`
```
/*
Copyright 2019 The KubeEdge Authors.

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
	"fmt"
	"path"

	"k8s.io/apimachinery/pkg/util/validation/field"
	cliflag "k8s.io/component-base/cli/flag"

	"github.com/kubeedge/api/apis/common/constants"
	config "github.com/kubeedge/api/apis/componentconfig/cloudcore/v1alpha1"
	"github.com/kubeedge/kubeedge/pkg/util/validation"
)

type CloudCoreOptions struct {
	ConfigFile string
}

func NewCloudCoreOptions() *CloudCoreOptions {
	return &CloudCoreOptions{
		ConfigFile: path.Join(constants.DefaultConfigDir, "cloudcore.yaml"),
	}
}

func (o *CloudCoreOptions) Flags() (fss cliflag.NamedFlagSets) {
	fs := fss.FlagSet("global")
	fs.StringVar(&o.ConfigFile, "config", o.ConfigFile, "The path to the configuration file. Flags override values in this file.")
	return
}

func (o *CloudCoreOptions) Validate() []error {
	var errs []error
	if !validation.FileIsExist(o.ConfigFile) {
		errs = append(errs, field.Required(field.NewPath("config"),
			fmt.Sprintf("config file %v not exist. For the configuration file format, please refer to --minconfig and --defaultconfig command", o.ConfigFile)))
	}
	return errs
}

func (o *CloudCoreOptions) Config() (*config.CloudCoreConfig, error) {
	cfg := config.NewDefaultCloudCoreConfig()
	if err := cfg.Parse(o.ConfigFile); err != nil {
		return nil, err
	}
	return cfg, nil
}

```

### Core Architecture Module: `cloud/cmd/cloudcore/app/server.go`
```
/*
Copyright 2019 The KubeEdge Authors.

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
	"errors"
	"fmt"
	"math/rand"
	"time"

	"github.com/spf13/cobra"
	v1 "k8s.io/api/core/v1"
	apierror "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	cliflag "k8s.io/component-base/cli/flag"
	"k8s.io/component-base/cli/globalflag"
	"k8s.io/component-base/term"
	"k8s.io/klog/v2"
	"sigs.k8s.io/yaml"

	"github.com/kubeedge/api/apis/componentconfig/cloudcore/v1alpha1"
	"github.com/kubeedge/api/apis/componentconfig/cloudcore/v1alpha1/validation"
	"github.com/kubeedge/beehive/pkg/core"
	beehiveContext "github.com/kubeedge/beehive/pkg/core/context"
	"github.com/kubeedge/kubeedge/cloud/cmd/cloudcore/app/options"
	"github.com/kubeedge/kubeedge/cloud/pkg/cloudhub"
	"github.com/kubeedge/kubeedge/cloud/pkg/cloudstream"
	"github.com/kubeedge/kubeedge/cloud/pkg/cloudstream/iptables"
	"github.com/kubeedge/kubeedge/cloud/pkg/common/client"
	"github.com/kubeedge/kubeedge/cloud/pkg/common/informers"
	"github.com/kubeedge/kubeedge/cloud/pkg/common/modules"
	"github.com/kubeedge/kubeedge/cloud/pkg/common/monitor"
	"github.com/kubeedge/kubeedge/cloud/pkg/csrapprovercontroller"
	"github.com/kubeedge/kubeedge/cloud/pkg/devicecontroller"
	"github.com/kubeedge/kubeedge/cloud/pkg/dynamiccontroller"
	"github.com/kubeedge/kubeedge/cloud/pkg/edgecontroller"
	"github.com/kubeedge/kubeedge/cloud/pkg/policycontroller"
	"github.com/kubeedge/kubeedge/cloud/pkg/router"
	"github.com/kubeedge/kubeedge/cloud/pkg/synccontroller"
	"github.com/kubeedge/kubeedge/cloud/pkg/taskmanager"
	"github.com/kubeedge/kubeedge/common/constants"
	"github.com/kubeedge/kubeedge/pkg/features"
	"github.com/kubeedge/kubeedge/pkg/util"
	"github.com/kubeedge/kubeedge/pkg/util/flag"
	"github.com/kubeedge/kubeedge/pkg/version"
)

func NewCloudCoreCommand() *cobra.Command {
	opts := options.NewCloudCoreOptions()
	cmd := &cobra.Command{
		Use: "cloudcore",
		Long: `CloudCore is the core cloud part of KubeEdge, which contains three modules: cloudhub,
edgecontroller, and devicecontroller. Cloudhub is a web server responsible for watching changes at the cloud side,
caching and sending messages to EdgeHub. EdgeController is an extended kubernetes controller which manages
edge nodes and pods metadata so that the data can be targeted to a specific edge node. DeviceController is an extended
kubernetes controller which manages devices so that the device metadata/status date can be synced between edge and cloud.`,
		Run: func(cmd *cobra.Command, args []string) {
			flag.PrintMinConfigAndExitIfRequested(v1alpha1.NewMinCloudCoreConfig())
			flag.PrintDefaultConfigAndExitIfRequested(v1alpha1.NewDefaultCloudCoreConfig())
			flag.PrintFlags(cmd.Flags())

			if errs := opts.Validate(); len(errs) > 0 {
				klog.Exit(util.SpliceErrors(errs))
			}

			config, err := opts.Config()
			if err != nil {
				klog.Exit(err)
			}
			if errs := validation.ValidateCloudCoreConfiguration(config); len(errs) > 0 {
				klog.Exit(util.SpliceErrors(errs.ToAggregate().Errors()))
			}

			if err := features.DefaultMutableFeatureGate.SetFromMap(config.FeatureGates); err != nil {
				klog.Exit(err)
			}

			// start monitor server
			go monitor.ServeMonitor(config.CommonConfig.MonitorServer)

			// To help debugging, immediately log version
			klog.Infof("Version: %+v", version.Get())
			enableImpersonation := config.Modules.CloudHub.Authorization != nil &&
				config.Modules.CloudHub.Authorization.Enable &&
				!config.Modules.CloudHub.Authorization.Debug
			client.InitKubeEdgeClient(config.KubeAPIConfig, enableImpersonation)

			// Negotiate TunnelPort for multi cloudcore instances
			waitTime := rand.Int31n(10)
			time.Sleep(time.Duration(waitTime) * time.Second)
			tunnelport, err := NegotiateTunnelPort()
			if err != nil {
				panic(err)
			}

			config.CommonConfig.TunnelPort = *tunnelport

			if changed := v1alpha1.AdjustCloudCoreConfig(config); changed {
				updateCloudCoreConfigMap(config)
			}

			ctx := beehiveContext.GetContext()
			if features.DefaultFeatureGate.Enabled(features.RequireAuthorization) {
				go csrapprovercontroller.NewCSRApprover(client.GetKubeClient(), informers.GetInformersManager().GetKubeInformerFactory().Certificates().V1().CertificateSigningRequests()).
					Run(5, ctx.Done())
			}

			gis := informers.GetInformersManager()

			registerModules(config)

			if config.Modules.IptablesManager == nil || config.Modules.IptablesManager.Enable && config.Modules.IptablesManager.Mode == v1alpha1.InternalMode {
				// By default, IptablesManager manages tunnel port related iptables rules
				// The internal mode will share the host network, forward to the stream port.
				streamPort := int(config.Modules.CloudStream.StreamPort)
				go iptables.NewIptablesManager(config.KubeAPIConfig, streamPort).Run(ctx)
			}

			// Start all modules
			core.StartModules()
			gis.Start(ctx.Done())
			core.GracefulShutdown()
		},
	}
	fs := cmd.Flags()
	namedFs := opts.Flags()
	flag.AddFlags(namedFs.FlagSet("global"))
	globalflag.AddGlobalFlags(namedFs.FlagSet("global"), cmd.Name())
	for _, f := range namedFs.FlagSets {
		fs.AddFlagSet(f)
	}

	usageFmt := "Usage:\n  %s\n"
	cols, _, _ := term.TerminalSize(cmd.OutOrStdout())
	cmd.SetUsageFunc(func(cmd *cobra.Command) error {
		fmt.Fprintf(cmd.OutOrStderr(), usageFmt, cmd.UseLine())
		cliflag.PrintSections(cmd.OutOrStderr(), namedFs, cols)
		return nil
	})
	cmd.SetHelpFunc(func(cmd *cobra.Command, args []string) {
		fmt.Fprintf(cmd.OutOrStdout(), "%s\n\n"+usageFmt, cmd.Long, cmd.UseLine())
		cliflag.PrintSections(cmd.OutOrStdout(), namedFs, cols)
	})

	return cmd
}

// registerModules register all the modules started in cloudcore
func registerModules(c *v1alpha1.CloudCoreConfig) {
	enableAuthorization := c.Modules.CloudHub.Authorization != nil &&
		c.Modules.CloudHub.Authorization.Enable &&
		!c.Modules.CloudHub.Authorization.Debug

	cloudhub.Register(c.Modules.CloudHub)
	edgecontroller.Register(c.Modules.EdgeController)
	devicecontroller.Register(c.Modules.DeviceController)
	taskmanager.Register(c.Modules.TaskManager)
	synccontroller.Register(c.Modules.SyncController)
	cloudstream.Register(c.Modules.CloudStream, c.CommonConfig)
	router.Register(c.Modules.Router)
	dynamiccontroller.Register(c.Modules.DynamicController, enableAuthorization)
	policycontroller.Register(client.CrdConfig)
}

func NegotiateTunnelPort() (*int, error) {
	ctx := context.Background()
	kubeClient := client.GetKubeClient()
	err := client.CreateNamespaceIfNeeded(ctx, constants.SystemNamespace)
	if err != nil {
		return nil, fmt.Errorf("failed to create system namespace: %v", err)
	}

	tunnelPort, err := kubeClient.CoreV1().ConfigMaps(constants.SystemNamespace).
		Get(ctx, modules.TunnelPort, metav1.GetOptions{})

	if err != nil && !apierror.IsNotFound(err) {
		return nil, err
	}

	hostnameOverride := util.GetHostname()
	localIP, _ := util.GetLocalIP(hostnameOverride)

	var record iptables.TunnelPortRecord
	if err == nil {
		recordStr, found := tunnelPort.Annotations[modules.TunnelPortRecordAnnotationKey]
		recordBytes := []byte(recordStr)
		if !found {
			return nil, errors.New("failed to get tunnel port record")
		}

		if err := json.Unmarshal(recordBytes, &record); err != nil {
			return nil, err
		}

		port, found := record.IPTunnelPort[localIP]
		if found {
			return &port, nil
		}

		port = negotiatePort(record.Port)

		record.IPTunnelPort[localIP] = port
		record.Port[port] = true

		recordBytes, err := json.Marshal(record)
		if err != nil {
			return nil, err
		}

		tunnelPort.Annotations[modules.TunnelPortRecordAnnotationKey] = string(recordBytes)

		if _, err := kubeClient.CoreV1().ConfigMaps(constants.SystemNamespace).
			Update(ctx, tunnelPort, metav1.UpdateOptions{}); err != nil {
			return nil, err
		}

		return &port, nil
	}

	if apierror.IsNotFound(err) {
		port := negotiatePort(record.Port)
		record := iptables.TunnelPortRecord{
			IPTunnelPort: map[string]int{
				localIP: port,
			},
			Port: map[int]bool{
				port: true,
			},
		}
		recordBytes, err := json.Marshal(record)
		if err != nil {
			return nil, err
		}

		_, err = kubeClient.CoreV1().ConfigMaps(constants.SystemNamespace).Create(ctx, &v1.ConfigMap{
			ObjectMeta: metav1.ObjectMeta{
				Name:      modules.TunnelPort,
				Namespace: constants.SystemNamespace,
				Annotations: map[string]string{
					modules.TunnelPortRecordAnnotationKey: string(recordBytes),
				},
			},
		}, metav1.CreateOptions{})

		if err != nil {
			return nil, err
		}

		return &port, nil
	}

	return nil, errors.New("failed to negotiate the tunnel port")
}

func negotiatePort(portRecord map[int]bool) int {
	for port := constants.ServerPort; ; {
		port++
		if _, found := portRecord[port]; !found {
			return port
		}
	}
}

func updateCloudCoreConfigMap(c *v1alpha1.CloudCoreConfig) {
	kubeClient := client.GetKubeClient()

	cloudCoreCM, err := kubeClient.CoreV1().ConfigMaps(constants.SystemNamespace).Get(context.TODO(), constants.CloudConfigMapName, metav1.GetOptions{})
	if err != nil {
		klog.Warningf("failed to get CloudCore configMap %s/%s", constants.SystemNamespace, constants.CloudConfigMapName)
		return
	}

	configBytes, err := yaml.Marshal(c)
	if err != nil {
		klog.Errorf("Failed to marshal cloudcore config: %v", err)
		return
	}

	cloudCoreCM.Data["cloudcore.yaml"] = string(configBytes)

	_, err = kubeClient.CoreV1().ConfigMaps(constants.SystemNamespace).Update(context.TODO(), cloudCoreCM, meta
```

### Core Architecture Module: `cloud/cmd/cloudcore/cloudcore.go`
```
/*
Copyright 2019 The KubeEdge Authors.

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

	"k8s.io/component-base/logs"

	"github.com/kubeedge/kubeedge/cloud/cmd/cloudcore/app"
)

func main() {
	command := app.NewCloudCoreCommand()
	logs.InitLogs()
	defer logs.FlushLogs()

	if err := command.Execute(); err != nil {
		os.Exit(1)
	}
}

```

### Core Architecture Module: `cloud/pkg/common/messagelayer/util.go`
```
/*
Copyright 2022 The KubeEdge Authors.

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

package messagelayer

import (
	"errors"
	"fmt"
	"strings"

	"k8s.io/klog/v2"

	"github.com/kubeedge/beehive/pkg/core/model"
	"github.com/kubeedge/kubeedge/common/constants"
	pkgutil "github.com/kubeedge/kubeedge/pkg/util"
)

const (
	ResourceNode = "node"

	ResourceNodeIDIndex       = 1
	ResourceNamespaceIndex    = 2
	ResourceResourceTypeIndex = 3
	ResourceResourceNameIndex = 4

	ResourceDeviceIndex          = 2
	ResourceDeviceNamespaceIndex = 3

	ResourceDevice               = "device"
	ResourceTypeTwinEdgeUpdated  = "twin/edge_updated"
	ResourceTypeMembershipDetail = "membership/detail"
	ResourceDeviceStateUpdated   = "state/update"
)

// BuildResource return a string as "beehive/pkg/core/model".Message.Router.Resource
func BuildResource(nodeID, namespace, resourceType, resourceID string) (resource string, err error) {
	if namespace == "" || resourceType == "" || nodeID == "" {
		err = fmt.Errorf("required parameter are not set (node id, namespace or resource type)")
		return
	}

	resource = fmt.Sprintf("%s%s%s%s%s%s%s", ResourceNode, constants.ResourceSep, nodeID, constants.ResourceSep, namespace, constants.ResourceSep, resourceType)
	if resourceID != "" {
		resource += fmt.Sprintf("%s%s", constants.ResourceSep, resourceID)
	}
	return
}

// getElementByIndex returns a string from "beehive/pkg/core/model".Message.Router.Resource by index
func getElementByIndex(msg model.Message, index int) string {
	sli := strings.Split(msg.GetResource(), constants.ResourceSep)
	if len(sli) <= index {
		return ""
	}
	return sli[index]
}

// GetNodeID from "beehive/pkg/core/model".Message.Router.Resource
func GetNodeID(msg model.Message) (string, error) {
	res := getElementByIndex(msg, ResourceNodeIDIndex)
	if res == "" {
		return "", fmt.Errorf("node id not found")
	}
	klog.V(4).Infof("The node id %s, %d", res, ResourceNodeIDIndex)
	return res, nil
}

// GetNamespace from "beehive/pkg/core/model".Model.Router.Resource
func GetNamespace(msg model.Message) (string, error) {
	res := getElementByIndex(msg, ResourceNamespaceIndex)
	if res == "" {
		return "", fmt.Errorf("namespace not found")
	}
	klog.V(4).Infof("The namespace %s, %d", res, ResourceNamespaceIndex)
	return res, nil
}

// GetResourceType from "beehive/pkg/core/model".Model.Router.Resource
func GetResourceType(msg model.Message) (string, error) {
	res := getElementByIndex(msg, ResourceResourceTypeIndex)
	if res == "" {
		return "", fmt.Errorf("resource type not found")
	}
	klog.V(4).Infof("The resource type is %s, %d", res, ResourceResourceTypeIndex)
	return res, nil
}

// GetResourceName from "beehive/pkg/core/model".Model.Router.Resource
func GetResourceName(msg model.Message) (string, error) {
	res := getElementByIndex(msg, ResourceResourceNameIndex)
	if res == "" {
		return "", fmt.Errorf("resource name not found")
	}
	klog.V(4).Infof("The resource name is %s, %d", res, ResourceResourceNameIndex)
	return res, nil
}

// BuildResourceForRouter return a string as "beehive/pkg/core/model".Message.Router.Resource
func BuildResourceForRouter(resourceType, resourceID string) (string, error) {
	if resourceID == "" || resourceType == "" {
		return "", fmt.Errorf("required parameter are not set (resourceID or resource type)")
	}
	return pkgutil.ConcatStrings(resourceType, constants.ResourceSep, resourceID), nil
}

// BuildResourceForDevice return a string as "beehive/pkg/core/model".Message.Router.Resource
func BuildResourceForDevice(nodeID, resourceType, resourceID string) (resource string, err error) {
	if nodeID == "" || resourceType == "" {
		err = fmt.Errorf("required parameter are not set (node id, namespace or resource type)")
		return
	}
	resource = fmt.Sprintf("%s%s%s%s%s", ResourceNode, constants.ResourceSep, nodeID, constants.ResourceSep, resourceType)
	if resourceID != "" {
		resource += fmt.Sprintf("%s%s", constants.ResourceSep, resourceID)
	}
	return
}

// GetDeviceID returns the ID of the device,resource's format:$hw/events/device/{namespace}/{deviceName}
func GetDeviceID(resource string) (string, error) {
	res := strings.Split(resource, "/")
	if len(res) >= ResourceDeviceNamespaceIndex+2 && res[ResourceDeviceIndex] == ResourceDevice {
		return res[ResourceDeviceNamespaceIndex] + "/" + res[ResourceDeviceNamespaceIndex+1], nil
	}
	return "", errors.New("failed to get device id")
}

// GetResourceTypeForDevice returns the resourceType of message received from edge
func GetResourceTypeForDevice(resource string) (string, error) {
	if strings.Contains(resource, ResourceTypeTwinEdgeUpdated) {
		return ResourceTypeTwinEdgeUpdated, nil
	} else if strings.Contains(resource, ResourceTypeMembershipDetail) {
		return ResourceTypeMembershipDetail, nil
	} else if strings.Contains(resource, ResourceDeviceStateUpdated) {
		return ResourceDeviceStateUpdated, nil
	}
	return "", fmt.Errorf("unknown resource, found: %s", resource)
}

```

### Core Architecture Module: `cloud/pkg/controllermanager/edgeapplication/utils/utils.go`
```
package utils

import (
	"fmt"

	core "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/apimachinery/pkg/util/errors"
	"k8s.io/klog/v2"

	appsv1alpha1 "github.com/kubeedge/api/apis/apps/v1alpha1"
	"github.com/kubeedge/kubeedge/cloud/pkg/controllermanager/edgeapplication/overridemanager"
)

type ResourceInfo struct {
	// Ordinal is the index of the template of this resource in
	// the manifests of EdgeApplication.
	Ordinal   int    `json:"ordinal"`
	Group     string `json:"group"`
	Version   string `json:"version"`
	Kind      string `json:"kind"`
	Namespace string `json:"namespace"`
	Name      string `json:"name"`
}

func (c *ResourceInfo) String() string {
	return fmt.Sprintf("%d, %s/%s, kind=%s, namespace=%s, name=%s", c.Ordinal, c.Group, c.Version, c.Kind, c.Namespace, c.Name)
}

type TemplateInfo struct {
	Ordinal  int
	Template *unstructured.Unstructured
}

func IsNodeSelected(edgeapp appsv1alpha1.EdgeApplication, node core.Node) bool {
	for _, selector := range edgeapp.Spec.WorkloadScope.TargetNodeLabels {
		if selector.LabelSelector.MatchLabels != nil {
			selected := true
			// Check if all labels in the selector are matched by the node's labels
			for key, value := range selector.LabelSelector.MatchLabels {
				if _, ok := node.Labels[key]; !ok {
					selected = false
					break
				}
				if node.Labels[key] != value {
					selected = false
					break
				}
			}
			// If this node is selected by the edgeapplication, no need to check other selectors
			if selected {
				return true
			}
		}
	}
	return false
}

func GetAllOverriders(edgeApp *appsv1alpha1.EdgeApplication) []overridemanager.OverriderInfo {
	infos := make([]overridemanager.OverriderInfo, 0)

	// Handle overriders from TargetNodeGroups
	for index := range edgeApp.Spec.WorkloadScope.TargetNodeGroups {
		copied := edgeApp.Spec.WorkloadScope.TargetNodeGroups[index].Overriders.DeepCopy()
		infos = append(infos, overridemanager.OverriderInfo{
			TargetNodeGroup: edgeApp.Spec.WorkloadScope.TargetNodeGroups[index].Name,
			Overriders:      copied,
		})
	}

	// Handle overriders from TargetNodeLabels
	for index := range edgeApp.Spec.WorkloadScope.TargetNodeLabels {
		labelSelector := edgeApp.Spec.WorkloadScope.TargetNodeLabels[index].LabelSelector
		copied := edgeApp.Spec.WorkloadScope.TargetNodeLabels[index].Overriders.DeepCopy()

		infos = append(infos, overridemanager.OverriderInfo{
			TargetNodeLabelSelector: labelSelector,
			Overriders:              copied,
		})
	}

	return infos
}
func GetContainedResourceInfos(edgeApp *appsv1alpha1.EdgeApplication, yamlSerializer runtime.Serializer) ([]ResourceInfo, error) {
	tmplInfos, err := GetTemplatesInfosOfEdgeApp(edgeApp, yamlSerializer)
	if err != nil {
		return nil, fmt.Errorf("failed to get contained objs, %v", err)
	}
	infos := []ResourceInfo{}
	for _, tmplInfo := range tmplInfos {
		infos = append(infos, GetResourceInfoOfTemplateInfo(tmplInfo))
	}
	return infos, nil
}

func GetResourceInfoOfTemplateInfo(tmplInfo *TemplateInfo) ResourceInfo {
	tmpl := tmplInfo.Template
	gvk := tmpl.GroupVersionKind()
	info := ResourceInfo{
		Ordinal:   tmplInfo.Ordinal,
		Group:     gvk.Group,
		Version:   gvk.Version,
		Kind:      gvk.Kind,
		Namespace: tmpl.GetNamespace(),
		Name:      tmpl.GetName(),
	}
	return info
}

func GetTemplatesInfosOfEdgeApp(edgeApp *appsv1alpha1.EdgeApplication, yamlSerializer runtime.Serializer) ([]*TemplateInfo, error) {
	tmplInfos := []*TemplateInfo{}
	errs := []error{}
	for index, manifest := range edgeApp.Spec.WorkloadTemplate.Manifests {
		obj := &unstructured.Unstructured{}
		_, _, err := yamlSerializer.Decode(manifest.Raw, nil, obj)
		if err != nil {
			klog.Errorf("failed to decode manifest of edgeapp %s/%s, %v, manifest: %s",
				edgeApp.Namespace, edgeApp.Name, err, manifest)
			errs = append(errs, err)
			continue
		}
		tmplInfos = append(tmplInfos, &TemplateInfo{Ordinal: index, Template: obj})
	}
	return tmplInfos, errors.NewAggregate(errs)
}

func IsInitStatus(status *appsv1alpha1.ManifestStatus) bool {
	identifier := status.Identifier
	return identifier.Group == "" &&
		identifier.Version == "" &&
		identifier.Kind == "" &&
		identifier.Resource == "" &&
		identifier.Namespace == "" &&
		identifier.Name == ""
}

func IsIdentifierSameAsResourceInfo(identifier appsv1alpha1.ResourceIdentifier, info ResourceInfo) bool {
	return identifier.Group == info.Group &&
		identifier.Version == info.Version &&
		identifier.Kind == info.Kind &&
		identifier.Namespace == info.Namespace &&
		identifier.Name == info.Name
}

```

### Core Architecture Module: `cloud/pkg/csidriver/utils.go`
```
/*
Copyright 2019 The KubeEdge Authors.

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

package csidriver

import (
	"encoding/json"
	"errors"
	"fmt"
	"net"
	"os"
	"strings"
	"sync"

	"github.com/container-storage-interface/spec/lib/go/csi"
	"github.com/kubernetes-csi/csi-lib-utils/protosanitizer"
	"golang.org/x/net/context"
	"google.golang.org/grpc"
	"k8s.io/klog/v2"

	"github.com/kubeedge/beehive/pkg/core/model"
	"github.com/kubeedge/kubeedge/common/constants"
)

// Constant defines csi related parameters
const (
	GroupResource            = "resource"
	DefaultNamespace         = "default"
	DefaultReceiveModuleName = "cloudhub"
)

// newNonBlockingGRPCServer creates a new nonblocking server
func newNonBlockingGRPCServer() *nonBlockingGRPCServer {
	return &nonBlockingGRPCServer{}
}

// NonBlocking server
type nonBlockingGRPCServer struct {
	wg     sync.WaitGroup
	server *grpc.Server
}

func (s *nonBlockingGRPCServer) Start(endpoint string, ids csi.IdentityServer, cs csi.ControllerServer, ns csi.NodeServer) {
	s.wg.Add(1)
	go func() {
		defer s.wg.Done()
		err := s.serve(endpoint, ids, cs, ns)
		if err != nil {
			panic(err.Error())
		}
	}()
}

func (s *nonBlockingGRPCServer) Wait() {
	s.wg.Wait()
}

func (s *nonBlockingGRPCServer) Stop() {
	s.server.GracefulStop()
}

func (s *nonBlockingGRPCServer) ForceStop() {
	s.server.Stop()
}

func (s *nonBlockingGRPCServer) serve(endpoint string, ids csi.IdentityServer, cs csi.ControllerServer, ns csi.NodeServer) error {
	proto, addr, err := parseEndpoint(endpoint)
	if err != nil {
		klog.Error(err.Error())
		return err
	}

	if proto == "unix" {
		addr = "/" + addr
		if err := os.Remove(addr); err != nil && !os.IsNotExist(err) {
			klog.Warningf("failed to remove %s, error: %s", addr, err.Error())
		}
	}

	listener, err := net.Listen(proto, addr)
	if err != nil {
		klog.Errorf("failed to listen: %v", err)
		return err
	}

	opts := []grpc.ServerOption{
		grpc.UnaryInterceptor(logGRPC),
	}
	server := grpc.NewServer(opts...)
	s.server = server

	if ids != nil {
		csi.RegisterIdentityServer(server, ids)
	}
	if cs != nil {
		csi.RegisterControllerServer(server, cs)
	}
	if ns != nil {
		csi.RegisterNodeServer(server, ns)
	}
	klog.Infof("listening for connections on address: %#v", listener.Addr())
	return server.Serve(listener)
}

func parseEndpoint(ep string) (string, string, error) {
	if strings.HasPrefix(strings.ToLower(ep), "unix://") || strings.HasPrefix(strings.ToLower(ep), "tcp://") {
		s := strings.SplitN(ep, "://", 2)
		if s[1] != "" {
			return s[0], s[1], nil
		}
	}
	return "", "", fmt.Errorf("invalid endpoint: %v", ep)
}

func logGRPC(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (interface{}, error) {
	klog.Infof("grpc call: %s", info.FullMethod)
	klog.Infof("grpc request: %+v", protosanitizer.StripSecrets(req))
	resp, err := handler(ctx, req)
	if err != nil {
		klog.Errorf("grpc error: %v", err)
	} else {
		klog.Infof("grpc response: %+v", protosanitizer.StripSecrets(resp))
	}
	return resp, err
}

// buildResource return a string as "beehive/pkg/core/model".Message.Router.Resource
func buildResource(nodeID, namespace, resourceType, resourceID string) (string, error) {
	if nodeID == "" || namespace == "" || resourceType == "" {
		return "", fmt.Errorf("required parameter are not set (node id, namespace or resource type)")
	}
	resource := fmt.Sprintf("%s%s%s%s%s%s%s", "node", constants.ResourceSep, nodeID, constants.ResourceSep, namespace, constants.ResourceSep, resourceType)
	if resourceID != "" {
		resource += fmt.Sprintf("%s%s", constants.ResourceSep, resourceID)
	}
	return resource, nil
}

// sendToKubeEdge sends messages to KubeEdge
func sendToKubeEdge(context, kubeEdgeEndpoint string) (string, error) {
	us := NewUnixDomainSocket(kubeEdgeEndpoint)
	// connect
	r, err := us.Connect()
	if err != nil {
		return "", err
	}
	// send
	res, err := us.Send(r, context)
	if err != nil {
		return "", err
	}
	return res, nil
}

// extractMessage extracts message
func extractMessage(context string) (*model.Message, error) {
	var msg model.Message
	if context == "" {
		err := errors.New("failed to extract message with empty context")
		klog.Errorf("%v", err)
		return nil, err
	}

	err := json.Unmarshal([]byte(context), &msg)
	if err != nil {
		return nil, err
	}

	return &msg, nil
}

```

### Core Architecture Module: `cloud/pkg/dynamiccontroller/filter/util.go`
```
package filter

import (
	"context"

	v1 "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/api/meta"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime/schema"
	"k8s.io/client-go/informers"
	"k8s.io/klog/v2"

	"github.com/kubeedge/kubeedge/cloud/pkg/common/client"
	commoninformers "github.com/kubeedge/kubeedge/cloud/pkg/common/informers"
	"github.com/kubeedge/kubeedge/cloud/pkg/controllermanager/nodegroup"
)

func IsBelongToSameGroup(targetNodeName string, epNodeName string) bool {
	// Return true if both node names are the same
	if targetNodeName == epNodeName {
		return true
	}

	var getNode func(string) (interface{}, error)

	// Define a function to get the node based on whether the informer is synced
	if !GetDynamicResourceInformer(v1.SchemeGroupVersion.WithResource("nodes")).Informer().HasSynced() {
		klog.Info("nodes informer has not synced yet")
		getNode = func(nodeName string) (interface{}, error) {
			return client.GetDynamicClient().Resource(v1.SchemeGroupVersion.WithResource("nodes")).Get(context.TODO(), nodeName, metav1.GetOptions{})
		}
	} else {
		getNode = func(nodeName string) (interface{}, error) {
			return GetDynamicResourceInformer(v1.SchemeGroupVersion.WithResource("nodes")).Lister().Get(nodeName)
		}
	}

	// Get the target node
	targetNode, err := getNode(targetNodeName)
	if err != nil {
		klog.Errorf("failed to get target node %s: %v", targetNodeName, err)
		return false
	}

	// Get the endpoint node
	epNode, err := getNode(epNodeName)
	if err != nil {
		klog.Errorf("failed to get endpoint node %s: %v", epNodeName, err)
		return false
	}

	targetAccessor, err := meta.Accessor(targetNode)
	if err != nil {
		klog.Error(err)
		return false
	}
	epNodeAccessor, err := meta.Accessor(epNode)
	if err != nil {
		klog.Error(err)
		return false
	}

	// Compare the labels
	return targetAccessor.GetLabels()[nodegroup.LabelBelongingTo] == epNodeAccessor.GetLabels()[nodegroup.LabelBelongingTo]
}
func GetDynamicResourceInformer(gvr schema.GroupVersionResource) informers.GenericInformer {
	return commoninformers.GetInformersManager().GetDynamicInformerFactory().ForResource(gvr)
}

```

### Core Architecture Module: `cloud/pkg/router/messagelayer/util.go`
```
package messagelayer

import (
	"fmt"

	"github.com/kubeedge/kubeedge/common/constants"
)

// BuildResourceForRouter return a string as "beehive/pkg/core/model".Message.Router.Resource
func BuildResourceForRouter(namespace, resourceType, resourceID string) (string, error) {
	if namespace == "" {
		namespace = "default"
	}
	if resourceID == "" || resourceType == "" {
		return "", fmt.Errorf("required parameter are not set (resourceID or resource type)")
	}
	return fmt.Sprintf("node/nodeid/%s%s%s%s%s", namespace, constants.ResourceSep, resourceType, constants.ResourceSep, resourceID), nil
}

```

### Core Architecture Module: `cloud/pkg/router/utils/http/http.go`
```
package http

import (
	"crypto/tls"
	"crypto/x509"
	"fmt"
	"io"
	"net"
	"net/http"
	"time"

	"k8s.io/klog/v2"
)

const (
	defaultConnectTimeout            = 30 * time.Second
	defaultKeepAliveTimeout          = 30 * time.Second
	defaultResponseReadTimeout       = 300 * time.Second
	defaultMaxIdleConnectionsPerHost = 3
)

var (
	connectTimeout            = defaultConnectTimeout
	keepaliveTimeout          = defaultKeepAliveTimeout
	responseReadTimeout       = defaultResponseReadTimeout
	maxIdleConnectionsPerHost = defaultMaxIdleConnectionsPerHost
)

// NewHTTPClient create new client
func NewHTTPClient() *http.Client {
	transport := &http.Transport{
		DialContext: (&net.Dialer{
			Timeout:   connectTimeout,
			KeepAlive: keepaliveTimeout,
		}).DialContext,
		MaxIdleConnsPerHost:   maxIdleConnectionsPerHost,
		ResponseHeaderTimeout: responseReadTimeout,
		TLSClientConfig:       &tls.Config{InsecureSkipVerify: true},
	}
	klog.Infof("tlsConfig InsecureSkipVerify true")
	return &http.Client{Transport: transport}
}

// NewHTTPSClient create https client
func NewHTTPSClient(certFile, keyFile string) (*http.Client, error) {
	pool := x509.NewCertPool()
	cliCrt, err := tls.LoadX509KeyPair(certFile, keyFile)
	if err != nil {
		klog.Errorf("Cannot create https client , Load x509 key pair err: %v", err)
		return nil, err
	}
	tr := &http.Transport{
		TLSClientConfig: &tls.Config{
			RootCAs:      pool,
			Certificates: []tls.Certificate{cliCrt},
			MinVersion:   tls.VersionTLS12,
			CipherSuites: []uint16{
				tls.TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
			},
			InsecureSkipVerify: true}, /*Now we need set it true*/
	}
	client := &http.Client{Transport: tr, Timeout: connectTimeout}
	return client, nil
}

// NewHTTPClientWithCA create client without certificate
func NewHTTPClientWithCA(capem []byte, certificate tls.Certificate) (*http.Client, error) {
	pool := x509.NewCertPool()
	if ok := pool.AppendCertsFromPEM(capem); !ok {
		return nil, fmt.Errorf("cannot parse the certificates")
	}
	tr := &http.Transport{
		TLSClientConfig: &tls.Config{
			RootCAs:            pool,
			InsecureSkipVerify: false,
			Certificates:       []tls.Certificate{certificate},
		},
	}
	client := &http.Client{Transport: tr, Timeout: connectTimeout}
	return client, nil
}

// SendRequest sends a http request and return the resp info
func SendRequest(req *http.Request, client *http.Client) (*http.Response, error) {
	resp, err := client.Do(req)
	if err != nil {
		return nil, err
	}
	return resp, nil
}

// BuildRequest Creates a HTTP request.
func BuildRequest(method string, urlStr string, body io.Reader, token string, nodeName string) (*http.Request, error) {
	req, err := http.NewRequest(method, urlStr, body)
	if err != nil {
		return nil, err
	}
	if token != "" {
		bearerToken := "Bearer " + token
		req.Header.Add("Authorization", bearerToken)
	}
	if nodeName != "" {
		req.Header.Add("NodeName", nodeName)
	}
	return req, nil
}

```

### Core Architecture Module: `cloud/pkg/router/utils/path.go`
```
package utils

import (
	"regexp"
	"strings"

	"k8s.io/klog/v2"
)

const (
	pathRegex = "[-A-Za-z0-9+&@#%?=~_|!:,.;]+"
	tailRegex = "/?"
)

var paramRegex = regexp.MustCompile("{" + pathRegex + "}")

// URLToURLRegex return url regex and replace {} in url,e.g.,/abc/{Aa1} to /abc/[-A-Za-z0-9+&@#%?=~_|!:,.;]+/?
func URLToURLRegex(url string) string {
	params := paramRegex.FindAllString(url, -1)
	for _, param := range params {
		url = strings.Replace(url, param, pathRegex, -1)
	}
	url = url + tailRegex
	return url
}

// IsMatch return true if the path match rule using regex
func IsMatch(reg, path string) bool {
	match, err := regexp.MatchString(URLToURLRegex(reg), path)
	if err != nil {
		klog.Errorf("failed to validate res %s and reqPath %s, err: %v", reg, path, err)
		return false
	}
	return match
}

// RuleContains return true if rule 1 contains rule 2, e.g., path /a contains /a/b
func RuleContains(rulePath, rule2Path string) bool {
	path1 := strings.Split(rulePath, "/")
	path2 := strings.Split(rule2Path, "/")
	if len(path1) == 0 {
		return true
	}

	if len(path2) == 0 {
		return false
	}

	for i := 0; i < len(path1) && i < len(path2); i++ {
		// rule1[i] contains rule2[i] when rule1[i] = {} or rule1[i] == rule2[i]
		if path1[i] != path2[i] && URLToURLRegex(path1[i]) != URLToURLRegex(path2[i]) {
			return false
		}
	}
	return true
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7485** (2026-11-27): **keadm: report a failed device update in ctl edit device**
  *Symptoms*: **What type of PR is this?** /kind bug  **What this PR does / why we need it**: `DeviceRequest.UpdateDevice`, used by `keadm ctl edit device`, sends the edited device with `RESTClient().Put()...Do(ctx)` and returned `&res, nil`. `Request.Do` doesn't return the request error; it keeps it in the `rest.Result`, so it has to be read with `res.Error()`. Without that, an update the server rejected (422 invalid, 409 conflict, 403 forbidden) came back with a nil error: the command logged "Send update message to DeviceTwin", exited 0, and the edit was lost.  This returns the result's error, wrapped with the device name. `edit/device.go` already handles an error from `UpdateDevice` by failing and telling the user where the edited copy was saved, so that path now works. The other ctl commands (`confirm`, `unhold`, `restart pod`) already check `result.Error()`.  The `client` package had no tests; this adds `device_test.go`, with a test server for the PUT: - `TestUpdateDeviceReturnsTheServerError`: the server answers 422, and `UpdateDevice` returns an error with the server's message. It fails without the change. - `TestUpdateDeviceSucceeds`: the server answers 200, and there is no error.  **Which issue(s) this PR fixes**: Fixes #7484  **Special notes for your reviewer**: The tests patch `metaclient.VersionedKubeClient` with gomonkey, like the other ctl tests, so they need the `-gcflags "all=-N -l"` used by `make test`. `go vet` reports nothing for the package. The change is only in `clien

- **Issue #7484** (2026-11-27): **keadm ctl edit device reports success when the update is rejected**
  *Symptoms*: **What happened**:  `keadm ctl edit device` reports success even when the server rejects the edited device. `DeviceRequest.UpdateDevice` in `keadm/cmd/keadm/app/cmd/ctl/client/device.go` does the PUT with `RESTClient()...Do(ctx)` and returns `&res, nil`. `Do` doesn't return the request error; it is kept in the result and has to be read with `res.Error()`, which nobody does. So an update the server answers with 422 (invalid), 409 (conflict) or 403 returns a nil error, the command logs "Send update message to DeviceTwin", and the edit is lost. The other ctl commands (`confirm`, `unhold`, `restart pod`) do check `result.Error()`.  **What you expected to happen**:  The command fails with the server's error, and the edited temp file is kept (the `preservedFile` path in `edit/device.go` already does that when `UpdateDevice` returns an error).  **How to reproduce it (as minimally and precisely as possible)**:  Run `keadm ctl edit device <name>` on an edge node and save an edit that the server rejects, for example an invalid field value. The command exits 0. In a unit test, a server answering the PUT with 422 makes `UpdateDevice` return a nil error.  **Environment**: - KubeEdge version: master 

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

### Incident Patch 1: `3a9e547e` (2026-11-28)
**Commit Message**: Merge pull request #7477 from BahaaMattar/fix/eventbus-mqtt-tls-nil-options

eventbus: fail cleanly when the MQTT TLS files cannot be loaded

**File**: `edge/pkg/eventbus/eventbus.go` (modified, +8/-2)
```diff
@@ -77,8 +77,14 @@ func (eb *eventbus) Start() {
 			Password:    eventconfig.Config.MqttPassword,
 		}
 		mqttBus.MQTTHub = hub
-		hub.InitSubClient()
-		hub.InitPubClient()
+		if err := hub.InitSubClient(); err != nil {
+			klog.Errorf("Init sub client for external mqtt broker %v failed: %v", eventconfig.Config.MqttServerExternal, err)
+			os.Exit(1)
+		}
+		if err := hub.InitPubClient(); err != nil {
+			klog.Errorf("Init pub client for external mqtt broker %v failed: %v", eventconfig.Config.MqttServerExternal, err)
+			os.Exit(1)
+		}
 		klog.Infof("Init Sub And Pub Client for external mqtt broker %v successfully", eventconfig.Config.MqttServerExternal)
 	}
 
```

**File**: `edge/pkg/eventbus/eventbus_test.go` (added, +78/-0)
```diff
@@ -0,0 +1,78 @@
+/*
+Copyright 2026 The KubeEdge Authors.
+
+Licensed under the Apache License, Version 2.0 (the "License");
+you may not use this file except in compliance with the License.
+You may obtain a copy of the License at
+
+   http://www.apache.org/licenses/LICENSE-2.0
+
+Unless required by applicable law or agreed to in writing, software
+distributed under the License is distributed on an "AS IS" BASIS,
+WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+See the License for the specific language governing permissions and
+limitations under the License.
+*/
+
+package eventbus
+
+import (
+	"errors"
+	"os"
+	"reflect"
+	"testing"
+
+	"github.com/agiledragon/gomonkey/v2"
+	"github.com/stretchr/testify/assert"
+
+	"github.com/kubeedge/api/apis/componentconfig/edgecore/v1alpha2"
+	eventconfig "github.com/kubeedge/kubeedge/edge/pkg/eventbus/config"
+	mqttBus "github.com/kubeedge/kubeedge/edge/pkg/eventbus/mqtt"
+)
+
+// exitCode is the value the patched os.Exit panics with.
+type exitCode int
+
+// TestStartExitsWhenExternalMqttClientFails checks that Start exits with status 1
+// when the clients of the external MQTT broker cannot be created, for example
+// because the eventBus TLS files cannot be loaded.
+func TestStartExitsWhenExternalMqttClientFails(t *testing.T) {
+	origMode := eventconfig.Config.MqttMode
+	origHub := mqttBus.MQTTHub
+	defer func() {
+		eventconfig.Config.MqttMode = origMode
+		mqttBus.MQTTHub = origHub
+	}()
+	eventconfig.Config.MqttMode = v1alpha2.MqttModeExternal
+
+	patchRegister := gomonkey.ApplyFunc(mqttBus.RegisterMsgHandler, func() {})
+	defer patchRegister.Reset()
+	patchExit := gomonkey.ApplyFunc(os.Exit, func(code int) { panic(exitCode(code)) })
+	defer patchExit.Reset()
+	// If Start did not exit, it would go on to block in pubCloudMsgToEdge.
+	patchPubCloudMsg := gomonkey.ApplyPrivateMethod(reflect.TypeOf(&eventbus{}), "pubCloudMsgToEdge",
+		func(_ *eventbus) { panic("Start went on after the init error") })
+	defer patchPubCloudMsg.Reset()
+
+	hubType := reflect.TypeOf(&mqttBus.Client{})
+	tests := []struct {
+		name   string
+		subErr error
+		pubErr error
+	}{
+		{name: "sub client fails", subErr: errors.New("sub failed")},
+		{name: "pub client fails", pubErr: errors.New("pub failed")},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			patchSub := gomonkey.ApplyMethod(hubType, "InitSubClient",
+				func(_ *mqttBus.Client) error { return tt.subErr })
+			defer patchSub.Reset()
+			patchPub := gomonkey.ApplyMethod(hubType, "InitPubClient",
+				func(_ *mqttBus.Client) error { return tt.pubErr })
+			defer patchPub.Reset()
+
+			assert.PanicsWithValue(t, exitCode(1), func() { (&eventbus{}).Start() })
+		})
+	}
+}
```

**File**: `edge/pkg/eventbus/mqtt/client.go` (modified, +26/-6)
```diff
@@ -80,12 +80,20 @@ type AccessInfo struct {
 
 func onPubConnectionLost(_ MQTT.Client, err error) {
 	klog.Errorf("onPubConnectionLost with error: %v", err)
-	go MQTTHub.InitPubClient()
+	go func() {
+		if err := MQTTHub.InitPubClient(); err != nil {
+			klog.Errorf("reconnect hub-client pub failed: %v", err)
+		}
+	}()
 }
 
 func onSubConnectionLost(_ MQTT.Client, err error) {
 	klog.Errorf("onSubConnectionLost with error: %v", err)
-	go MQTTHub.InitSubClient()
+	go func() {
+		if err := MQTTHub.InitSubClient(); err != nil {
+			klog.Errorf("reconnect hub-client sub failed: %v", err)
+		}
+	}()
 }
 
 func onSubConnect(client MQTT.Client) {
@@ -123,8 +131,10 @@ func OnSubMessageReceived(_ MQTT.Client, msg MQTT.Message) {
 	NewMessageMux().Dispatch(msg.Topic(), msg.Payload())
 }
 
-// InitSubClient init sub client
-func (mq *Client) InitSubClient() {
+// InitSubClient init sub client.
+// It returns an error if the client options cannot be created, for example
+// when the MQTT TLS files cannot be loaded.
+func (mq *Client) InitSubClient() error {
 	timeStr := strconv.FormatInt(time.Now().UnixNano()/1e6, 10)
 	right := len(timeStr)
 	if right > 10 {
@@ -135,16 +145,22 @@ func (mq *Client) InitSubClient() {
 		mq.SubClientID = fmt.Sprintf("hub-client-sub-%s", timeStr[0:right])
 	}
 	subOpts := util.HubClientInit(mq.MQTTUrl, mq.SubClientID, mq.Username, mq.Password)
+	if subOpts == nil {
+		return fmt.Errorf("failed to create the options of mqtt client %s, check the eventBus TLS config", mq.SubClientID)
+	}
 	subOpts.OnConnect = onSubConnect
 	subOpts.AutoReconnect = false
 	subOpts.OnConnectionLost = onSubConnectionLost
 	mq.SubCli = MQTT.NewClient(subOpts)
 	util.LoopConnect(mq.SubClientID, mq.SubCli)
 	klog.Info("finish hub-client sub")
+	return nil
 }
 
-// InitPubClient init pub client
-func (mq *Client) InitPubClient() {
+// InitPubClient init pub client.
+// It returns an error if the client options cannot be created, for example
+// when the MQTT TLS files cannot be loaded.
+func (mq *Client) InitPubClient() error {
 	timeStr := strconv.FormatInt(time.Now().UnixNano()/1e6, 10)
 	right := len(timeStr)
 	if right > 10 {
@@ -155,9 +171,13 @@ func (mq *Client) InitPubClient() {
 		mq.PubClientID = fmt.Sprintf("hub-client-pub-%s", timeStr[0:right])
 	}
 	pubOpts := util.HubClientInit(mq.MQTTUrl, mq.PubClientID, mq.Username, mq.Password)
+	if pubOpts == nil {
+		return fmt.Errorf("failed to create the options of mqtt client %s, check the eventBus TLS config", mq.PubClientID)
+	}
 	pubOpts.OnConnectionLost = onPubConnectionLost
 	pubOpts.AutoReconnect = false
 	mq.PubCli = MQTT.NewClient(pubOpts)
 	util.LoopConnect(mq.PubClientID, mq.PubCli)
 	klog.Info("finish hub-client pub")
+	return nil
 }
```

**File**: `edge/pkg/eventbus/mqtt/client_test.go` (modified, +125/-5)
```diff
@@ -19,16 +19,23 @@ package mqtt
 import (
 	"errors"
 	"fmt"
+	"os"
+	"path/filepath"
 	"reflect"
+	"strings"
+	"sync"
 	"testing"
 	"time"
 
 	"github.com/agiledragon/gomonkey/v2"
 	MQTT "github.com/eclipse/paho.mqtt.golang"
 	"github.com/stretchr/testify/assert"
+	"k8s.io/klog/v2"
 
+	"github.com/kubeedge/api/apis/componentconfig/edgecore/v1alpha2"
 	beehiveContext "github.com/kubeedge/beehive/pkg/core/context"
 	"github.com/kubeedge/kubeedge/edge/pkg/eventbus/common/util"
+	eventconfig "github.com/kubeedge/kubeedge/edge/pkg/eventbus/config"
 	"github.com/kubeedge/kubeedge/edge/pkg/metamanager/dao/mocks"
 )
 
@@ -142,7 +149,7 @@ func TestInitPubClient(t *testing.T) {
 	})
 	defer patchLoopConnect.Reset()
 
-	client.InitPubClient()
+	assert.NoError(t, client.InitPubClient())
 
 	assert.NotEmpty(t, client.PubClientID)
 	assert.Contains(t, client.PubClientID, "hub-client-pub-")
@@ -178,7 +185,7 @@ func TestInitPubClientWithExistingID(t *testing.T) {
 	})
 	defer patchLoopConnect.Reset()
 
-	client.InitPubClient()
+	assert.NoError(t, client.InitPubClient())
 
 	assert.Equal(t, "existing-pub-id", client.PubClientID)
 	assert.True(t, connectCalled)
@@ -239,7 +246,7 @@ func TestInitSubClient(t *testing.T) {
 		return mockEventBusService
 	}
 
-	client.InitSubClient()
+	assert.NoError(t, client.InitSubClient())
 
 	assert.NotEmpty(t, client.SubClientID)
 	assert.Contains(t, client.SubClientID, "hub-client-sub-")
@@ -254,6 +261,55 @@ func TestInitSubClient(t *testing.T) {
 	}
 }
 
+// TestInitClientWithInvalidTLS checks that the init functions return an error,
+// instead of dereferencing nil client options, when the MQTT TLS files cannot be loaded.
+func TestInitClientWithInvalidTLS(t *testing.T) {
+	origTLS := eventconfig.Config.TLS
+	defer func() { eventconfig.Config.TLS = origTLS }()
+	missingDir := t.TempDir()
+	eventconfig.Config.TLS = &v1alpha2.EventBusTLS{
+		Enable:                true,
+		TLSMqttCAFile:         filepath.Join(missingDir, "ca.crt"),
+		TLSMqttCertFile:       filepath.Join(missingDir, "server.crt"),
+		TLSMqttPrivateKeyFile: filepath.Join(missingDir, "server.key"),
+	}
+
+	var connectCalled bool
+	patchLoopConnect := gomonkey.ApplyFunc(util.LoopConnect, func(clientID string, client MQTT.Client) {
+		connectCalled = true
+	})
+	defer patchLoopConnect.Reset()
+
+	tests := []struct {
+		name string
+		init func(c *Client) error
+		cli  func(c *Client) MQTT.Client
+	}{
+		{
+			name: "sub client",
+			init: func(c *Client) error { return c.InitSubClient() },
+			cli:  func(c *Client) MQTT.Client { return c.SubCli },
+		},
+		{
+			name: "pub client",
+			init: func(c *Client) error { return c.InitPubClient() },
+			cli:  func(c *Client) MQTT.Client { return c.PubCli },
+		},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			client := &Client{MQTTUrl: "tcp://localhost:1883"}
+
+			var err error
+			assert.NotPanics(t, func() { err = tt.init(client) })
+
+			assert.Error(t, err)
+			assert.Nil(t, tt.cli(client), "no client should be created")
+			assert.False(t, connectCalled, "no connection should be attempted")
+		})
+	}
+}
+
 func TestOnSubMessageReceived(t *testing.T) {
 	message := &TestMessage{
 		topic:   "SYS/dis/upload_records",
@@ -298,8 +354,9 @@ func TestOnPubConnectionLost(t *testing.T) {
 	MQTTHub = &Client{}
 
 	patch := gomonkey.ApplyMethod(reflect.TypeOf(MQTTHub), "InitPubClient",
-		func(_ *Client) {
+		func(_ *Client) error {
 			initCalled = true
+			return nil
 		})
 	defer patch.Reset()
 
@@ -318,8 +375,9 @@ func TestOnSubConnectionLost(t *testing.T) {
 	MQTTHub = &Client{}
 
 	patch := gomonkey.ApplyMethod(reflect.TypeOf(MQTTHub), "InitSubClient",
-		func(_ *Client) {
+		func(_ *Client) error {
 			initCalled = true
+			return nil
 		})
 	defer patch.Reset()
 
@@ -330,6 +388,68 @@ func TestOnSubConnectionLost(t *testing.T) {
 	assert.True(t, initCalled, "InitSubClient should be called")
 }
 
+// logBuffer is a goroutine-safe buffer to capture klog output.
+type logBuffer struct {
+	mu  sync.Mutex
+	buf strings.Builder
+}
+
+func (b *logBuffer) Write(p []byte) (int, error) {
+	b.mu.Lock()
+	defer b.mu.Unlock()
+	return b.buf.Write(p)
+}
+
+func (b *logBuffer) String() string {
+	b.mu.Lock()
+	defer b.mu.Unlock()
+	return b.buf.String()
+}
+
+// TestConnectionLostLogsInitError checks that the reconnect callbacks log the
+// error returned by the init functions, for example when the TLS files cannot
+// be loaded any more, instead of panicking.
+func TestConnectionLostLogsInitError(t *testing.T) {
+	origMQTTHub := MQTTHub
+	defer func() { MQTTHub = origMQTTHub }()
+	MQTTHub = &Client{}
+
+	logs := &logBuffer{}
+	klog.LogToStderr(false)
+	klog.SetOutput(logs)
+	defer func() {
+		klog.SetOutput(os.Stderr)
+		klog.LogToStderr(true)
+	}()
+
+	hubType := reflect.TypeOf(MQTTHub)
+	patchPub := gomonkey.ApplyMethod(hubType, "InitPubClient",
+		func(_ *Client) error { return errors.New("pub init failed") })
+	defer patchPub.Reset()
+	patchSub := gomonkey.Appl
```

---

### Incident Patch 2: `116fd32b` (2026-11-28)
**Commit Message**: Merge pull request #7461 from mindo/fix-typemeta-resend

cloud: set TypeMeta on objects resent to the edge from informer caches

**File**: `cloud/pkg/dynamiccontroller/application/listener.go` (modified, +30/-2)
```diff
@@ -8,8 +8,10 @@ import (
 	"k8s.io/apimachinery/pkg/runtime"
 	"k8s.io/apimachinery/pkg/runtime/schema"
 	"k8s.io/apimachinery/pkg/watch"
+	"k8s.io/client-go/kubernetes/scheme"
 	"k8s.io/klog/v2"
 
+	edgescheme "github.com/kubeedge/api/client/clientset/versioned/scheme"
 	"github.com/kubeedge/beehive/pkg/core/model"
 	"github.com/kubeedge/kubeedge/cloud/pkg/common/messagelayer"
 	"github.com/kubeedge/kubeedge/cloud/pkg/common/modules"
@@ -41,6 +43,19 @@ func (l *SelectorListener) sendAllObjects(rets []runtime.Object, handler *Common
 	}
 }
 
+// groupVersionKind returns the GVK of obj from the schemes of CloudCore's typed
+// informers (client-go for built-in types, KubeEdge for its CRDs), like
+// util.SetMetaType does, but without modifying obj. It falls back to the
+// listener's GVR, e.g. for objects of dynamic informers.
+func (l *SelectorListener) groupVersionKind(obj runtime.Object) schema.GroupVersionKind {
+	for _, s := range []*runtime.Scheme{scheme.Scheme, edgescheme.Scheme} {
+		if kinds, _, err := s.ObjectKinds(obj); err == nil && len(kinds) > 0 {
+			return kinds[0]
+		}
+	}
+	return l.gvr.GroupVersion().WithKind(util.UnsafeResourceToKind(l.gvr.Resource))
+}
+
 func (l *SelectorListener) sendObj(event watch.Event, messageLayer messagelayer.MessageLayer) {
 	accessor, err := meta.Accessor(event.Object)
 	if err != nil {
@@ -61,12 +76,25 @@ func (l *SelectorListener) sendObj(event watch.Event, messageLayer messagelayer.
 	}
 	filter.MessageFilter(content, l.nodeName)
 
+	// Objects listed from the informer cache (sendAllObjects) can still have
+	// an empty TypeMeta (the event handler sets it asynchronously, on the
+	// shared object), and the edge cannot decode an object without kind into
+	// unstructured.
+	if content.GetAPIVersion() == "" || content.GetKind() == "" {
+		gvk := l.groupVersionKind(event.Object)
+		if content.GetAPIVersion() == "" {
+			content.SetAPIVersion(gvk.GroupVersion().String())
+		}
+		if content.GetKind() == "" {
+			content.SetKind(gvk.Kind)
+		}
+	}
+
 	namespace := accessor.GetNamespace()
 	if namespace == "" {
 		namespace = models.NullNamespace
 	}
-	kind := util.UnsafeResourceToKind(l.gvr.Resource)
-	resourceType := strings.ToLower(kind)
+	resourceType := strings.ToLower(util.UnsafeResourceToKind(l.gvr.Resource))
 	resource, err := messagelayer.BuildResource(l.nodeName, namespace, resourceType, accessor.GetName())
 	if err != nil {
 		klog.Warningf("built message resource failed with error: %s", err)
```

**File**: `cloud/pkg/dynamiccontroller/application/listener_test.go` (modified, +112/-0)
```diff
@@ -20,13 +20,17 @@ import (
 	"testing"
 
 	"github.com/stretchr/testify/assert"
+	appsv1 "k8s.io/api/apps/v1"
+	corev1 "k8s.io/api/core/v1"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
 	"k8s.io/apimachinery/pkg/fields"
 	"k8s.io/apimachinery/pkg/labels"
 	"k8s.io/apimachinery/pkg/runtime"
 	"k8s.io/apimachinery/pkg/runtime/schema"
 	"k8s.io/apimachinery/pkg/watch"
 
+	devicesv1beta1 "github.com/kubeedge/api/apis/devices/v1beta1"
 	"github.com/kubeedge/beehive/pkg/core/model"
 )
 
@@ -239,3 +243,111 @@ func TestSendAllObjects(t *testing.T) {
 
 	mockML.AssertNumberOfCalls(t, "Send", 2)
 }
+
+type capturingMessageLayer struct {
+	MockMessageLayer
+	messages []model.Message
+}
+
+func (m *capturingMessageLayer) Send(msg model.Message) error {
+	m.messages = append(m.messages, msg)
+	return nil
+}
+
+// TestSendAllObjectsSetsTypeMeta checks that objects listed from the informer
+// cache, which have an empty TypeMeta, are sent with an apiVersion/kind: from
+// the client-go or KubeEdge scheme for typed objects, from the listener's GVR
+// otherwise. It also checks that the cached objects are not modified.
+func TestSendAllObjectsSetsTypeMeta(t *testing.T) {
+	tests := []struct {
+		name           string
+		gvr            schema.GroupVersionResource
+		obj            runtime.Object
+		wantAPIVersion string
+		wantKind       string
+	}{
+		{
+			name: "core endpoints",
+			gvr:  schema.GroupVersionResource{Version: "v1", Resource: "endpoints"},
+			obj: &corev1.Endpoints{
+				ObjectMeta: metav1.ObjectMeta{Name: "websvc", Namespace: "e2e"},
+				Subsets:    []corev1.EndpointSubset{{Addresses: []corev1.EndpointAddress{{IP: "192.0.2.10"}}}},
+			},
+			wantAPIVersion: "v1",
+			wantKind:       "Endpoints",
+		},
+		{
+			name:           "core services",
+			gvr:            schema.GroupVersionResource{Version: "v1", Resource: "services"},
+			obj:            &corev1.Service{ObjectMeta: metav1.ObjectMeta{Name: "websvc", Namespace: "e2e"}},
+			wantAPIVersion: "v1",
+			wantKind:       "Service",
+		},
+		{
+			name:           "core configmaps",
+			gvr:            schema.GroupVersionResource{Version: "v1", Resource: "configmaps"},
+			obj:            &corev1.ConfigMap{ObjectMeta: metav1.ObjectMeta{Name: "cfg", Namespace: "e2e"}},
+			wantAPIVersion: "v1",
+			wantKind:       "ConfigMap",
+		},
+		{
+			name:           "apps daemonsets",
+			gvr:            schema.GroupVersionResource{Group: "apps", Version: "v1", Resource: "daemonsets"},
+			obj:            &appsv1.DaemonSet{ObjectMeta: metav1.ObjectMeta{Name: "ds", Namespace: "e2e"}},
+			wantAPIVersion: "apps/v1",
+			wantKind:       "DaemonSet",
+		},
+		{
+			name:           "KubeEdge devicemodels",
+			gvr:            devicesv1beta1.SchemeGroupVersion.WithResource("devicemodels"),
+			obj:            &devicesv1beta1.DeviceModel{ObjectMeta: metav1.ObjectMeta{Name: "model", Namespace: "e2e"}},
+			wantAPIVersion: "devices.kubeedge.io/v1beta1",
+			wantKind:       "DeviceModel",
+		},
+		{
+			name: "unstructured without TypeMeta falls back to the GVR",
+			gvr:  schema.GroupVersionResource{Group: "example.com", Version: "v1", Resource: "widgets"},
+			obj: &unstructured.Unstructured{Object: map[string]interface{}{
+				"metadata": map[string]interface{}{"name": "w", "namespace": "e2e"},
+			}},
+			wantAPIVersion: "example.com/v1",
+			wantKind:       "Widget",
+		},
+		{
+			name: "existing TypeMeta is kept",
+			gvr:  schema.GroupVersionResource{Group: "discovery.k8s.io", Version: "v1", Resource: "endpointslices"},
+			obj: &corev1.Endpoints{
+				TypeMeta:   metav1.TypeMeta{APIVersion: "v1", Kind: "Endpoints"},
+				ObjectMeta: metav1.ObjectMeta{Name: "websvc", Namespace: "e2e"},
+			},
+			wantAPIVersion: "v1",
+			wantKind:       "Endpoints",
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			listener := NewSelectorListener("test-id", "test-node", tt.gvr, NewSelector("", ""))
+			ml := &capturingMessageLayer{}
+			handler := &CommonResourceEventHandler{messageLayer: ml}
+			cached := tt.obj.DeepCopyObject()
+
+			listener.sendAllObjects([]runtime.Object{tt.obj}, handler)
+
+			if !assert.Len(t, ml.messages, 1) {
+				return
+			}
+			msg := ml.messages[0]
+			assert.Equal(t, model.InsertOperation, msg.GetOperation())
+			content, ok := msg.GetContent().(*unstructured.Unstructured)
+			if !assert.True(t, ok, "content is %T, want *unstructured.Unstructured", msg.GetContent()) {
+				return
+			}
+			assert.Equal(t, tt.wantAPIVersion, content.GetAPIVersion())
+			assert.Equal(t, tt.wantKind, content.GetKind())
+			// The object is shared with the informer cache: the GVK must be
+			// set on the sent copy only, not on it (as util.SetMetaType would).
+			assert.Equal(t, cached, tt.obj, "informer cache object was modified")
+		})
+	}
+}
```

**File**: `cloud/pkg/synccontroller/objectsync.go` (modified, +22/-1)
```diff
@@ -9,6 +9,7 @@ import (
 	"k8s.io/apimachinery/pkg/api/meta"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
+	"k8s.io/apimachinery/pkg/runtime"
 	"k8s.io/apimachinery/pkg/runtime/schema"
 	"k8s.io/apimachinery/pkg/types"
 	"k8s.io/klog/v2"
@@ -97,11 +98,31 @@ func sendEvents(nodeName string, sync *v1alpha1.ObjectSync, resourceType string,
 	if CompareResourceVersion(objectResourceVersion, sync.Status.ObjectResourceVersion) > 0 {
 		// trigger the update event
 		klog.V(4).Infof("The resourceVersion: %s of %s in K8s is greater than in edgenode: %s, send the update event", objectResourceVersion, resourceType, sync.Status.ObjectResourceVersion)
-		msg := buildEdgeControllerMessage(nodeName, sync.Namespace, resourceType, sync.Spec.ObjectName, model.UpdateOperation, obj)
+		msg := buildEdgeControllerMessage(nodeName, sync.Namespace, resourceType, sync.Spec.ObjectName, model.UpdateOperation, withTypeMeta(obj, sync))
 		beehiveContext.Send(commonconst.DefaultContextSendModuleName, *msg)
 	}
 }
 
+// withTypeMeta returns obj with the apiVersion/kind recorded in the ObjectSync.
+// Objects from the informer cache have an empty TypeMeta (client-go clears it
+// when decoding), and the edge cannot decode an object without kind into
+// unstructured, so the update would be dropped by MetaServer. The GVK is set on
+// a copy to leave the shared informer cache untouched.
+func withTypeMeta(obj interface{}, sync *v1alpha1.ObjectSync) interface{} {
+	runtimeObj, ok := obj.(runtime.Object)
+	if !ok || runtimeObj.GetObjectKind().GroupVersionKind().Kind != "" || sync.Spec.ObjectKind == "" {
+		return obj
+	}
+	gv, err := schema.ParseGroupVersion(sync.Spec.ObjectAPIVersion)
+	if err != nil {
+		klog.Warningf("failed to parse apiVersion %q of objectsync %s: %v", sync.Spec.ObjectAPIVersion, sync.Name, err)
+		return obj
+	}
+	ret := runtimeObj.DeepCopyObject()
+	ret.GetObjectKind().SetGroupVersionKind(gv.WithKind(sync.Spec.ObjectKind))
+	return ret
+}
+
 func buildEdgeControllerMessage(nodeName, namespace, resourceType, resourceName, operationType string, obj interface{}) *model.Message {
 	resource, err := messagelayer.BuildResource(nodeName, namespace, resourceType, resourceName)
 	if err != nil {
```

**File**: `cloud/pkg/synccontroller/objectsync_test.go` (modified, +91/-0)
```diff
@@ -175,6 +175,97 @@ func TestSendEvents(t *testing.T) {
 		})
 	}
 }
+
+// TestSendEventsSetsTypeMeta checks that an object from the informer cache,
+// which has an empty TypeMeta, is sent with the apiVersion/kind of its
+// ObjectSync, and that the cached object itself is not modified.
+func TestSendEventsSetsTypeMeta(t *testing.T) {
+	cloudHub := &common.ModuleInfo{
+		ModuleName: modules.CloudHubModuleName,
+		ModuleType: common.MsgCtxTypeChannel,
+	}
+	beehiveContext.InitContext([]string{common.MsgCtxTypeChannel})
+	beehiveContext.AddModule(cloudHub)
+	beehiveContext.AddModuleGroup(modules.CloudHubModuleName, modules.CloudHubModuleGroup)
+
+	cached := &corev1.Endpoints{
+		ObjectMeta: v1.ObjectMeta{
+			Name:            "websvc",
+			Namespace:       tf.TestNamespace,
+			UID:             "ep-uid",
+			ResourceVersion: "2",
+		},
+		Subsets: []corev1.EndpointSubset{{Addresses: []corev1.EndpointAddress{{IP: "192.0.2.10"}}}},
+	}
+	sync := tf.NewObjectSync(cached, "Endpoints")
+	sync.Status.ObjectResourceVersion = "1"
+
+	go sendEvents(tf.TestNodeID, sync, "endpoints", "2", cached)
+	message, err := beehiveContext.Receive(modules.CloudHubModuleName)
+	if err != nil {
+		t.Fatalf("Receive() error = %v", err)
+	}
+	if message.GetOperation() != model.UpdateOperation {
+		t.Errorf("operation = %v, want %v", message.GetOperation(), model.UpdateOperation)
+	}
+	sent, ok := message.GetContent().(*corev1.Endpoints)
+	if !ok {
+		t.Fatalf("message content is %T, want *corev1.Endpoints", message.GetContent())
+	}
+	wantGVK := schema.GroupVersionKind{Version: "v1", Kind: "Endpoints"}
+	if got := sent.GroupVersionKind(); got != wantGVK {
+		t.Errorf("sent GVK = %v, want %v", got, wantGVK)
+	}
+	if !reflect.DeepEqual(sent.Subsets, cached.Subsets) {
+		t.Errorf("sent subsets = %v, want %v", sent.Subsets, cached.Subsets)
+	}
+	if got := cached.GroupVersionKind(); !got.Empty() {
+		t.Errorf("cached object was modified, GVK = %v", got)
+	}
+}
+
+func TestWithTypeMeta(t *testing.T) {
+	sync := &v1alpha1.ObjectSync{
+		Spec: v1alpha1.ObjectSyncSpec{ObjectAPIVersion: "apps/v1", ObjectKind: "Deployment"},
+	}
+	t.Run("empty TypeMeta is filled on a copy", func(t *testing.T) {
+		obj := &unstructured.Unstructured{Object: map[string]interface{}{}}
+		ret := withTypeMeta(obj, sync).(runtime.Object)
+		want := schema.GroupVersionKind{Group: "apps", Version: "v1", Kind: "Deployment"}
+		if got := ret.GetObjectKind().GroupVersionKind(); got != want {
+			t.Errorf("GVK = %v, want %v", got, want)
+		}
+		if obj.GetKind() != "" {
+			t.Errorf("input object was modified: %v", obj.Object)
+		}
+	})
+	t.Run("existing TypeMeta is kept", func(t *testing.T) {
+		obj := newUnstructured("v1", "Pod", "ns", "name")
+		if ret := withTypeMeta(obj, sync); ret != interface{}(obj) {
+			t.Errorf("withTypeMeta() returned a new object for an object that has a kind")
+		}
+	})
+	t.Run("ObjectSync without kind", func(t *testing.T) {
+		obj := &unstructured.Unstructured{Object: map[string]interface{}{}}
+		if ret := withTypeMeta(obj, &v1alpha1.ObjectSync{}); ret != interface{}(obj) {
+			t.Errorf("withTypeMeta() returned a new object for an ObjectSync without kind")
+		}
+	})
+	t.Run("invalid apiVersion", func(t *testing.T) {
+		bad := sync.DeepCopy()
+		bad.Spec.ObjectAPIVersion = "a/b/c"
+		obj := &unstructured.Unstructured{Object: map[string]interface{}{}}
+		if ret := withTypeMeta(obj, bad); ret != interface{}(obj) {
+			t.Errorf("withTypeMeta() returned a new object for an invalid apiVersion")
+		}
+	})
+	t.Run("not a runtime.Object", func(t *testing.T) {
+		if ret := withTypeMeta("foo", sync); ret != "foo" {
+			t.Errorf("withTypeMeta() = %v, want foo", ret)
+		}
+	})
+}
+
 func newUnstructured(apiVersion, kind, namespace, name string) *unstructured.Unstructured {
 	return &unstructured.Unstructured{
 		Object: map[string]interface{}{
```

---

### Incident Patch 3: `847cce21` (2026-11-28)
**Commit Message**: Merge pull request #7474 from BahaaMattar/fix/servicebus-resource-colon

servicebus: forward request targets that contain a colon

**File**: `edge/pkg/servicebus/servicebus.go` (modified, +4/-1)
```diff
@@ -213,7 +213,10 @@ func processMessage(msg *beehiveModel.Message) {
 			c <- struct{}{}
 		}
 	default:
-		r := strings.Split(resource, ":")
+		// The resource is "<service port>:<target>". The target may contain
+		// colons itself, e.g. "/v1/models/resnet:predict" or "?since=10:30",
+		// so only split at the first one.
+		r := strings.SplitN(resource, ":", 2)
 		if len(r) != 2 {
 			m := "the format of resource " + resource + " is incorrect"
 			klog.Warning(m)
```

**File**: `edge/pkg/servicebus/servicebus_process_test.go` (added, +129/-0)
```diff
@@ -0,0 +1,129 @@
+/*
+Copyright 2026 The KubeEdge Authors.
+
+Licensed under the Apache License, Version 2.0 (the "License");
+you may not use this file except in compliance with the License.
+You may obtain a copy of the License at
+
+    http://www.apache.org/licenses/LICENSE-2.0
+
+Unless required by applicable law or agreed to in writing, software
+distributed under the License is distributed on an "AS IS" BASIS,
+WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+See the License for the specific language governing permissions and
+limitations under the License.
+*/
+
+package servicebus
+
+import (
+	"encoding/json"
+	"net"
+	"net/http"
+	"net/http/httptest"
+	"strconv"
+	"testing"
+	"time"
+
+	"github.com/kubeedge/beehive/pkg/common"
+	beehiveContext "github.com/kubeedge/beehive/pkg/core/context"
+	beehiveModel "github.com/kubeedge/beehive/pkg/core/model"
+	commonType "github.com/kubeedge/kubeedge/common/types"
+	"github.com/kubeedge/kubeedge/edge/pkg/common/modules"
+)
+
+// TestProcessMessageTargetWithColon checks that processMessage forwards a
+// request to the local service when the resource is "<port>:<path>" and the
+// path itself contains a colon. Colons are valid in URL paths (for example the
+// custom method in "/v1/models/resnet:predict") and in query values.
+func TestProcessMessageTargetWithColon(t *testing.T) {
+	const hubStub = "servicebus-test-hub"
+
+	beehiveContext.InitContext([]string{common.MsgCtxTypeChannel})
+	beehiveContext.AddModule(&common.ModuleInfo{
+		ModuleName: hubStub,
+		ModuleType: common.MsgCtxTypeChannel,
+	})
+	beehiveContext.AddModuleGroup(hubStub, modules.HubGroup)
+	t.Cleanup(func() { beehiveContext.Cleanup(hubStub) })
+
+	oldClient := uc.Client
+	uc.Client = &http.Client{Timeout: 5 * time.Second}
+	t.Cleanup(func() { uc.Client = oldClient })
+
+	tests := []struct {
+		name      string
+		target    string
+		wantPath  string
+		wantQuery string
+	}{
+		{
+			name:     "path without colon",
+			target:   "/v1/models/resnet",
+			wantPath: "/v1/models/resnet",
+		},
+		{
+			name:     "colon in path",
+			target:   "/v1/models/resnet:predict",
+			wantPath: "/v1/models/resnet:predict",
+		},
+		{
+			name:      "colon in query value",
+			target:    "/events?since=10:30",
+			wantPath:  "/events",
+			wantQuery: "since=10:30",
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			var gotPath, gotQuery string
+			server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+				gotPath, gotQuery = r.URL.Path, r.URL.RawQuery
+				_, _ = w.Write([]byte("served"))
+			}))
+			defer server.Close()
+			port := strconv.Itoa(server.Listener.Addr().(*net.TCPAddr).Port)
+
+			msg := beehiveModel.NewMessage("").
+				BuildRouter(sourceType, modules.UserGroup, port+":"+tt.target, http.MethodGet).
+				FillBody(commonType.HTTPRequest{Method: http.MethodGet})
+
+			processMessage(msg)
+
+			respCh := make(chan beehiveModel.Message, 1)
+			go func() {
+				resp, err := beehiveContext.Receive(hubStub)
+				if err == nil {
+					respCh <- resp
+				}
+			}()
+			var resp beehiveModel.Message
+			select {
+			case resp = <-respCh:
+			case <-time.After(5 * time.Second):
+				t.Fatal("timed out waiting for the response message")
+			}
+
+			content, err := resp.GetContentData()
+			if err != nil {
+				t.Fatalf("failed to get response content: %v", err)
+			}
+			var httpResp commonType.HTTPResponse
+			if err := json.Unmarshal(content, &httpResp); err != nil {
+				t.Fatalf("failed to unmarshal response: %v", err)
+			}
+			if httpResp.StatusCode != http.StatusOK {
+				t.Fatalf("expected status %d, got %d with body %q",
+					http.StatusOK, httpResp.StatusCode, string(httpResp.Body))
+			}
+			if string(httpResp.Body) != "served" {
+				t.Errorf("expected body %q, got %q", "served", string(httpResp.Body))
+			}
+			if gotPath != tt.wantPath || gotQuery != tt.wantQuery {
+				t.Errorf("service got path %q query %q, want path %q query %q",
+					gotPath, gotQuery, tt.wantPath, tt.wantQuery)
+			}
+		})
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #7485** (2026-11-27): keadm: report a failed device update in ctl edit device (@arshil42)
- **PR #7477** (2026-11-28): eventbus: fail cleanly when the MQTT TLS files cannot be loaded (@BahaaMattar)
- **PR #7476** (closed): metamanager: key edge device edits by device name (@codeafridi)
- **PR #7474** (2026-11-28): servicebus: forward request targets that contain a colon (@BahaaMattar)
- **PR #7461** (2026-11-28): cloud: set TypeMeta on objects resent to the edge from informer caches (@mindo)
- **PR #7458** (2026-11-20): nodegroup: add and remove the finalizer with a patch (@mkhon)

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

## X. Empirical Invariant Guard in eventbus.go

**RULE**:
When implementing operations in `edge/pkg/eventbus/eventbus.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kubeedge/kubeedge. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3a9e547e`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `edge/pkg/eventbus/eventbus.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		if err := hub.InitSubClient(); err != nil {
			klog.Errorf("Init sub client for external mqtt broker %v failed: %v", eventconfig.Config.MqttServerExternal, err)
			os.Exit(1)
		}
		if err := hub.InitPubClient(); err != nil {
			klog.Errorf("Init pub client for external mqtt broker %v failed: %v", eventconfig.Config.MqttServerExternal, err)
			os.Exit(1)
		}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		hub.InitSubClient()
		hub.InitPubClient()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3a9e547e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
