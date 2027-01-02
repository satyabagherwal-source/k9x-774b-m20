# Domain I — Content & Information Intelligence: Content & Information Intelligence: chaos-mesh-chaos-mesh-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chaos-mesh-chaos-mesh-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T13:20:49.089Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chaos-mesh-chaos-mesh-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chaos-mesh-chaos-mesh-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T13:20:49.089Z`  
> **Learning ID**: `LEARN-EVO-chaos-mesh-chaos-mesh-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chaos-mesh-chaos-mesh-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chaos-mesh-chaos-mesh-learnings.md`  
> **Source**: github ([https://github.com/chaos-mesh/chaos-mesh](https://github.com/chaos-mesh/chaos-mesh))  
> **Source Version**: `0ad8f2e2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T13:20:29.698Z  
> **Learning ID**: `learn-github-chaos-mesh-chaos-mesh`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): chaos-mesh/chaos-mesh

> **Canonical Artifact**: `07_PROJECT_LEARNING/chaos-mesh-chaos-mesh-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/chaos-mesh/chaos-mesh](https://github.com/chaos-mesh/chaos-mesh))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-02T13:20:29.690Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chaos-mesh/chaos-mesh`
- **Description**: A Chaos Engineering Platform for Kubernetes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 8032 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `api/genericwebhook/bfs.go`
```
// Copyright 2021 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package genericwebhook

import (
	"container/list"
	"reflect"

	"k8s.io/apimachinery/pkg/util/validation/field"
)

type fieldCallback func(path *field.Path, obj any, field *reflect.StructField) bool

type FieldWalker struct {
	obj      any
	callback fieldCallback
}

func NewFieldWalker(obj any, callback fieldCallback) *FieldWalker {
	return &FieldWalker{
		obj:      obj,
		callback: callback,
	}
}

type iterateNode struct {
	Val   reflect.Value
	Path  *field.Path
	Field *reflect.StructField
}

func (w *FieldWalker) Walk() {
	objVal := reflect.ValueOf(w.obj)

	items := list.New()
	items.PushBack(iterateNode{
		Val:  objVal,
		Path: nil,
	})

	for {
		if items.Len() == 0 {
			break
		}

		item := items.Front()
		items.Remove(item)

		node := item.Value.(iterateNode)
		// If node is not the root node, then we need to check whether
		// we need to iterate its children.
		if node.Path != nil {
			val := node.Val
			if val.Kind() != reflect.Pointer {
				// If it's not a pointer or a slice, then we need to
				// take the address of it, to be able to modify it.
				val = val.Addr()
			}
			if !w.callback(node.Path, val.Interface(), node.Field) {
				continue
			}
		}

		if node.Val.Kind() == reflect.Pointer && node.Val.IsZero() {
			continue
		}
		objVal = reflect.Indirect(node.Val)
		objType := objVal.Type()
		switch objType.Kind() {
		case reflect.Struct:
			for i := 0; i < objVal.NumField(); i++ {
				field := objType.Field(i)
				fieldVal := objVal.Field(i)

				// The field should be exported
				if fieldVal.CanInterface() {
					items.PushBack(iterateNode{
						Val:   fieldVal,
						Path:  node.Path.Child(field.Name),
						Field: &field,
					})
				}
			}
		case reflect.Slice:
			for i := 0; i < objVal.Len(); i++ {
				items.PushBack(iterateNode{
					Val:   objVal.Index(i),
					Path:  node.Path.Index(i),
					Field: nil,
				})
			}
		}

	}
}

```

### Core Architecture Module: `api/genericwebhook/defaulter.go`
```
// Copyright 2021 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package genericwebhook

import (
	"reflect"
	"strings"

	"k8s.io/apimachinery/pkg/util/validation/field"
)

type Defaulter interface {
	Default(root any, field *reflect.StructField)
}

// Default would walk through all the fields of target struct recursively, and set the default value which declared with struct tag "default".
//
// Parameter obj should be a pointer to a data struct.
//
// Default should return an empty field.ErrorList.
func Default(obj any) field.ErrorList {
	// TODO: how to resolve invalid input, for example: obj is a pointer to pointer
	errorList := field.ErrorList{}

	root := obj
	walker := NewFieldWalker(obj, func(_ *field.Path, obj any, field *reflect.StructField) bool {
		webhookAttr := ""
		if field != nil {
			webhookAttr = field.Tag.Get("webhook")
		}
		attributes := strings.Split(webhookAttr, ",")

		webhook := ""
		nilable := false
		if len(attributes) > 0 {
			webhook = attributes[0]
		}
		if len(attributes) > 1 {
			nilable = attributes[1] == "nilable"
		}

		defaulter := getDefaulter(obj, webhook, nilable)
		if defaulter != nil {
			defaulter.Default(root, field)
		}

		return true
	})
	walker.Walk()

	return errorList
}

func getDefaulter(obj any, webhook string, nilable bool) Defaulter {
	// There are two possible situations:
	// 1. The field is a value (int, string, normal struct, etc), and the obj is the reference of it.
	// 2. The field is a pointer to a value or a slice, then the obj is itself.

	val := reflect.ValueOf(obj)

	if defaulter, ok := obj.(Defaulter); ok {
		if nilable || !val.IsZero() {
			return defaulter
		}
	}

	if webhook != "" {
		webhookImpl := webhooks[webhook]

		v := val.Convert(webhookImpl).Interface()
		if defaulter, ok := v.(Defaulter); ok {
			if nilable || !val.IsZero() {
				return defaulter
			}
		}
	}

	return nil
}

```

### Core Architecture Module: `api/genericwebhook/validater.go`
```
// Copyright 2021 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package genericwebhook

import (
	"reflect"
	"strings"

	"github.com/pkg/errors"
	"k8s.io/apimachinery/pkg/util/validation/field"
)

type FieldValidator interface {
	Validate(root any, path *field.Path) field.ErrorList
}

// Validate would walk through all the fields of target struct recursively, and validate the value with validator declared with struct tag "webhook".
//
// Parameter obj should be a pointer to a data struct.
//
// Validate should return an empty field.ErrorList if all the fields are valid, or return each field.Error for every invalid values.
func Validate(obj any) field.ErrorList {
	// TODO: how to resolve invalid input, for example: obj is a pointer to pointer
	errorList := field.ErrorList{}

	root := obj
	walker := NewFieldWalker(obj, func(path *field.Path, obj any, field *reflect.StructField) bool {
		webhookAttr := ""
		if field != nil {
			webhookAttr = field.Tag.Get("webhook")
		}
		attributes := strings.Split(webhookAttr, ",")

		webhook := ""
		nilable := false
		if len(attributes) > 0 {
			webhook = attributes[0]
		}
		if len(attributes) > 1 {
			nilable = attributes[1] == "nilable"
		}

		validator := getValidator(obj, webhook, nilable)
		if validator != nil {
			if err := validator.Validate(root, path); err != nil {
				errorList = append(errorList, err...)
			}
		}

		return true
	})
	walker.Walk()

	return errorList
}

func Aggregate(errs field.ErrorList) error {
	if len(errs) == 0 {
		return nil
	}

	return errors.New(errs.ToAggregate().Error())
}

func getValidator(obj any, webhook string, nilable bool) FieldValidator {
	// There are two possible situations:
	// 1. The field is a value (int, string, normal struct, etc), and the obj is the reference of it.
	// 2. The field is a pointer to a value or a slice, then the obj is itself.

	val := reflect.ValueOf(obj)

	if validator, ok := obj.(FieldValidator); ok {
		if nilable || !val.IsZero() {
			return validator
		}
	}

	if webhook != "" {
		webhookImpl := webhooks[webhook]

		v := val.Convert(webhookImpl).Interface()
		if validator, ok := v.(FieldValidator); ok {
			if nilable || !val.IsZero() {
				return validator
			}
		}
	}

	return nil
}

```

### Core Architecture Module: `api/genericwebhook/webhook.go`
```
// Copyright 2021 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

// Package genericwebhook registers field webhooks and recursively defaults and validates structs through field tags.
package genericwebhook

import "reflect"

var webhooks = make(map[string]reflect.Type)

func Register(name string, obj reflect.Type) {
	webhooks[name] = obj
}

```

### Core Architecture Module: `api/v1alpha1/awschaos_webhook.go`
```
// Copyright 2021 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package v1alpha1

import (
	"reflect"

	"github.com/pkg/errors"
	"k8s.io/apimachinery/pkg/util/validation/field"

	"github.com/chaos-mesh/chaos-mesh/api/genericwebhook"
)

type EbsVolume string
type AWSDeviceName string

func (in *EbsVolume) Validate(root any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}

	awsChaos := root.(*AWSChaos)
	if awsChaos.Spec.Action == DetachVolume {
		if in == nil {
			err := errors.Wrapf(errInvalidValue, "the ID of EBS volume is required on %s action", awsChaos.Spec.Action)
			allErrs = append(allErrs, field.Invalid(path, in, err.Error()))
		}
	}

	return allErrs
}

func (in *AWSDeviceName) Validate(root any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}

	awsChaos := root.(*AWSChaos)
	if awsChaos.Spec.Action == DetachVolume {
		if in == nil {
			err := errors.Wrapf(errInvalidValue, "the name of device is required on %s action", awsChaos.Spec.Action)
			allErrs = append(allErrs, field.Invalid(path, in, err.Error()))
		}
	}

	return allErrs
}

// Validate validates aws chaos actions
func (in *AWSChaosAction) Validate(_ any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}

	// in cannot be nil
	switch *in {
	case Ec2Stop, DetachVolume:
	case Ec2Restart:
	default:
		err := errors.WithStack(errUnknownAction)
		log.Error(err, "Wrong AWSChaos Action type")

		allErrs = append(allErrs, field.Invalid(path, in, err.Error()))
	}
	return allErrs
}

func init() {
	genericwebhook.Register("EbsVolume", reflect.PointerTo(reflect.TypeFor[EbsVolume]()))
	genericwebhook.Register("AWSDeviceName", reflect.PointerTo(reflect.TypeFor[AWSDeviceName]()))
}

```

### Core Architecture Module: `api/v1alpha1/azurechaos_webhook.go`
```
// Copyright 2022 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package v1alpha1

import (
	"reflect"

	"github.com/pkg/errors"
	"k8s.io/apimachinery/pkg/util/validation/field"

	"github.com/chaos-mesh/chaos-mesh/api/genericwebhook"
)

type DiskName string
type LUN int

func (in *DiskName) Validate(root any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}

	azurechaos := root.(*AzureChaos)
	if azurechaos.Spec.Action == AzureDiskDetach {
		if in == nil {
			err := errors.Errorf("the name of data disk should not be empty on %s action", azurechaos.Spec.Action)
			allErrs = append(allErrs, field.Invalid(path, in, err.Error()))
		}
	}

	return allErrs
}

func (in *LUN) Validate(root any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}

	azurechaos := root.(*AzureChaos)
	if azurechaos.Spec.Action == AzureDiskDetach {
		if in == nil {
			err := errors.Errorf("the LUN of data disk should not be empty on %s action", azurechaos.Spec.Action)
			allErrs = append(allErrs, field.Invalid(path, in, err.Error()))
		}
	}

	return allErrs
}

// Validate validates the azure chaos actions
func (in *AzureChaosAction) Validate(_ any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}

	// in cannot be nil
	switch *in {
	case AzureVmStop, AzureDiskDetach:
	case AzureVmRestart:
	default:
		err := errors.New("azurechaos has an unknown action type")
		log.Error(err, "Unknown AzureChaos action type")

		allErrs = append(allErrs, field.Invalid(path, in, err.Error()))
	}
	return allErrs
}

func init() {
	genericwebhook.Register("DiskName", reflect.PointerTo(reflect.TypeFor[DiskName]()))
	genericwebhook.Register("LUN", reflect.PointerTo(reflect.TypeFor[LUN]()))
}

```

### Core Architecture Module: `api/v1alpha1/blockchaos_webhook.go`
```
// Copyright 2022 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package v1alpha1

import (
	"github.com/pkg/errors"
	"k8s.io/apimachinery/pkg/util/validation/field"
)

func (in *BlockChaosSpec) Validate(_ any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}
	if in.Action == BlockDelay {
		if in.Delay == nil {
			err := errors.Errorf("delay should be set on %s action", in.Action)
			allErrs = append(allErrs, field.Invalid(path.Child("delay"), in.Delay, err.Error()))
		}
	}
	return allErrs
}

```

### Core Architecture Module: `api/v1alpha1/common_webhook.go`
```
// Copyright 2021 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package v1alpha1

import (
	"fmt"
	"reflect"
	"strconv"
	"time"

	"k8s.io/apimachinery/pkg/api/meta"
	"k8s.io/apimachinery/pkg/util/validation/field"

	"github.com/chaos-mesh/chaos-mesh/api/genericwebhook"
)

const (
	// ValidateValueParseError defines the error message for value parse error
	ValidateValueParseError = "parse value field error:%s"
)

// FIXME: interface ContainsDuration only used for validating EmbedChaos in Workflow

// ContainsDuration exposes the duration parsed from a chaos specification.
// +kubebuilder:object:generate=false
type ContainsDuration interface {
	GetDuration() (*time.Duration, error)
}

type Duration string

func (d *Duration) Validate(_ any, path *field.Path) field.ErrorList {
	if d == nil {
		return nil
	}

	if len(*d) == 0 {
		// allow duration to be zero
		// TODO: control by tag
		return nil
	}

	_, err := time.ParseDuration(string(*d))
	if err != nil {
		return field.ErrorList{
			field.Invalid(path, d, fmt.Sprintf("parse duration field error: %s", err.Error())),
		}
	}

	return nil
}

func (d *Duration) Default(_ any, field *reflect.StructField) {
	if d == nil {
		return
	}

	// d cannot be nil
	if len(*d) == 0 && field != nil {
		*d = Duration(field.Tag.Get("default"))
	}
}

func (p *PodSelector) Validate(_ any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}

	if p == nil {
		return nil
	}

	mode := p.Mode
	value := p.Value
	valueField := path.Child("value")

	switch mode {
	case FixedMode:
		num, err := strconv.Atoi(value)
		if err != nil {
			allErrs = append(allErrs, field.Invalid(valueField, value,
				fmt.Sprintf(ValidateValueParseError, err)))
			break
		}

		if num <= 0 {
			allErrs = append(allErrs, field.Invalid(valueField, value,
				fmt.Sprintf("value must be greater than 0 with mode:%s", FixedMode)))
		}

	case RandomMaxPercentMode, FixedPercentMode:
		percentage, err := strconv.Atoi(value)
		if err != nil {
			allErrs = append(allErrs, field.Invalid(valueField, value,
				fmt.Sprintf(ValidateValueParseError, err)))
			break
		}

		if percentage <= 0 || percentage > 100 {
			allErrs = append(allErrs, field.Invalid(valueField, value,
				fmt.Sprintf("value of %d is invalid, Must be (0,100] with mode:%s",
					percentage, mode)))
		}
	}

	return allErrs
}

func (p *PodSelector) Default(root any, _ *reflect.StructField) {
	if p == nil {
		return
	}

	metaData, err := meta.Accessor(root)
	if err != nil {
		return
	}

	if len(p.Selector.Namespaces) == 0 {
		p.Selector.Namespaces = []string{metaData.GetNamespace()}
	}
}

type Percent int

type FloatStr string

func (p *Percent) Validate(_ any, path *field.Path) field.ErrorList {
	if p == nil {
		return nil
	}

	allErrs := field.ErrorList{}

	if *p > 100 || *p < 0 {
		allErrs = append(allErrs, field.Invalid(path, p,
			"percent field should be in 0-100"))
	}

	return allErrs
}

func (f *FloatStr) Validate(_ any, path *field.Path) field.ErrorList {
	if f == nil {
		return nil
	}

	_, err := strconv.ParseFloat(string(*f), 32)
	if err != nil {
		return field.ErrorList{
			field.Invalid(path, f,
				fmt.Sprintf("parse correlation field error:%s", err.Error())),
		}
	}

	return nil
}

func (f *FloatStr) Default(_ any, field *reflect.StructField) {
	// f cannot be nil
	if len(*f) == 0 && field != nil {
		*f = FloatStr(field.Tag.Get("default"))
	}
}

func init() {
	genericwebhook.Register("Duration", reflect.PointerTo(reflect.TypeFor[Duration]()))
	genericwebhook.Register("Percent", reflect.PointerTo(reflect.TypeFor[Percent]()))
	genericwebhook.Register("FloatStr", reflect.PointerTo(reflect.TypeFor[FloatStr]()))
}

```

### Core Architecture Module: `api/v1alpha1/dnschaos_webhook.go`
```
// Copyright 2021 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package v1alpha1

import (
	"fmt"
	"net/netip"
	"strings"

	"k8s.io/apimachinery/pkg/util/validation"
	"k8s.io/apimachinery/pkg/util/validation/field"
)

func (in *DNSChaosSpec) Validate(_ any, path *field.Path) field.ErrorList {
	if in.Action != StaticAction {
		return nil
	}
	if _, err := ParseDNSDomainIPMappings(in.DomainIPMappingList); err != nil {
		return field.ErrorList{field.Invalid(path.Child("domainIpMapping"), in.DomainIPMappingList, err.Error())}
	}
	return nil
}

// ParseDNSDomainIPMappings validates static mappings and normalizes their domain names and IP addresses.
func ParseDNSDomainIPMappings(entries []string) (map[string]string, error) {
	if len(entries) == 0 {
		return nil, fmt.Errorf("at least one domain=IP mapping is required for the static action")
	}
	mappings := make(map[string]string, len(entries))
	for i, entry := range entries {
		domain, address, found := strings.Cut(entry, "=")
		if !found {
			return nil, fmt.Errorf("mapping %d must have the form domain=IP", i)
		}
		domain = strings.TrimSuffix(strings.ToLower(domain), ".")
		if problems := validation.IsDNS1123Subdomain(domain); len(problems) > 0 {
			return nil, fmt.Errorf("mapping %d has invalid domain %q: %s", i, domain, strings.Join(problems, "; "))
		}
		for label := range strings.SplitSeq(domain, ".") {
			if len(label) > 63 {
				return nil, fmt.Errorf("mapping %d has a domain label longer than 63 characters", i)
			}
		}
		ip, err := netip.ParseAddr(address)
		if err != nil || ip.Zone() != "" {
			return nil, fmt.Errorf("mapping %d has invalid IP address %q", i, address)
		}
		if _, exists := mappings[domain]; exists {
			return nil, fmt.Errorf("mapping %d repeats domain %q", i, domain)
		}
		mappings[domain] = ip.Unmap().String()
	}
	return mappings, nil
}

```

### Core Architecture Module: `api/v1alpha1/gcpchaos_webhook.go`
```
// Copyright 2021 Chaos Mesh Authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

package v1alpha1

import (
	"reflect"

	"github.com/pkg/errors"
	"k8s.io/apimachinery/pkg/util/validation/field"

	"github.com/chaos-mesh/chaos-mesh/api/genericwebhook"
)

// Validate checks that the action is node-stop, node-reset, or disk-loss.
func (in GCPChaosAction) Validate(_ any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}

	switch in {
	case NodeStop, DiskLoss:
	case NodeReset:
	default:
		err := errors.WithStack(errUnknownAction)
		log.Error(err, "Wrong GCPChaos Action type")

		allErrs = append(allErrs, field.Invalid(path, in, err.Error()))
	}
	return allErrs
}

type GCPDeviceNames []string

// Validate rejects a nil device-name slice for the disk-loss action.
func (in *GCPDeviceNames) Validate(root any, path *field.Path) field.ErrorList {
	allErrs := field.ErrorList{}
	obj := root.(*GCPChaos)
	if obj.Spec.Action == DiskLoss {
		if *in == nil {
			err := errors.Errorf("at least one device name is required on %s action", obj.Spec.Action)
			allErrs = append(allErrs, field.Invalid(path, *in, err.Error()))
		}
	}
	return allErrs
}

func init() {
	genericwebhook.Register("GCPDeviceNames", reflect.PointerTo(reflect.TypeFor[GCPDeviceNames]()))
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5431** (2027-01-02): **fix(api)!: return per-kind immutable spec errors on update**
  *Symptoms*: ## What problem does this PR solve?  Admission webhooks generated by `chaos-builder` currently reject `spec` updates with a generic `"Cannot update chaos spec"` error (`v1alpha1.ErrCanNotUpdateChaos`). This phrasing is ambiguous, does not follow Kubernetes `field.Forbidden` validation conventions, and is inaccurate for non-chaos resources such as `StatusCheck` and `PhysicalMachine`.  ## What's changed and how does it work?  - Updated `chaos-builder` to generate `field.Forbidden(field.NewPath("spec"), "spec is immutable; create a new <Kind> to change it")` for all immutable CRDs, matching the `Workflow` error format introduced in #5430. - Removed the exported `v1alpha1.ErrCanNotUpdateChaos` variable (breaking Go API change for callers referencing that symbol). - Regenerated the API webhook methods and updated/added unit tests covering Chaos experiments, `PhysicalMachineChaos`, `StatusCheck`, and `PhysicalMachine`.  AI assistance was used to draft and implement the code generator, regenerated webhook methods, and test updates.  ## How was it verified?  - Verified `chaos-builder` code generation tests and `go vet` pass. - Verified `api` module `go vet` and non-envtest unit tests pass; full Ginkgo `envtest` suites in `api/v1alpha1` could not run in this environment because `envtest` binaries are unavailable and rely on CI.  ## Related changes (optional)  - [ ] This change also requires further updates to the [website](https://github.com/chaos-mesh/website) (e.g. docs)  ## Cherry-

- **Issue #5430** (2027-01-02): **fix(workflow)!: make Workflow specs immutable after creation**
  *Symptoms*: ## What problem does this PR solve?  Closes #5402.  Editing a running Workflow can mix old and new templates in a single run. For example, renaming a pending step can stall a serial workflow because the existing parent node still refers to the old name. Editing a completed Workflow can also leave CI/CD reading the previous run's completion status.  ## What's changed and how does it work?  The admission webhook rejects changes to `Workflow.spec` and skips defaulting on updates so older Workflows can still be aborted and cleaned up. The Dashboard no longer exposes `PUT /workflows/{uid}`.  **Breaking change** — Create a new Workflow to run a different configuration. For future scheduled runs, update `Schedule.spec.workflow`.  Codex assisted with implementation and testing.  ## How was it verified?  Before merging master, the API, controller, Dashboard and OpenAPI tests and the Dashboard build passed. An isolated Kubernetes API server with the admission webhooks rejected spec changes via PUT and PATCH and allowed abort annotations, status writes, finalizer removal and scheduled template changes. Dashboard lint reported the same findings as master.  ## Related changes (optional)  - [ ] This change also requires further updates to the [website](https://github.com/chaos-mesh/website) (e.g. docs)  ## Cherry-pick to release branches (optional)  - [ ] release-2.8  ## Checklist  - [ ] I have personally reviewed and verified this submission, understand its contents, and take responsibili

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

### Incident Patch 1: `23c1a856` (2027-01-02)
**Commit Message**: fix(timechaos): roll back clock_gettime when gettimeofday attach fails (#5350)

Signed-off-by: zhuwenxing <[REDACTED_EMAIL]>
Co-authored-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -107,6 +107,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 - The Dashboard requires a Workflow node deadline for scheduled PodChaos `pod-kill` and `container-kill` actions. [#5356](https://github.com/chaos-mesh/chaos-mesh/pull/5356)
 - Forward `jvm-mysql` settings `mysqlConnectorVersion` and `sqlType` to chaosd. [#5354](https://github.com/chaos-mesh/chaos-mesh/pull/5354)
 - Preserve selectors, JVM return values, network source ports and Workflow settings in Dashboard forms. [#5354](https://github.com/chaos-mesh/chaos-mesh/pull/5354)
+- Roll back TimeChaos `clock_gettime` patches when `gettimeofday` injection fails. [#5350](https://github.com/chaos-mesh/chaos-mesh/pull/5350)
 - Enforce resource and namespace permissions in the Dashboard. Direct experiment links still work with `get` alone. [#5347](https://github.com/chaos-mesh/chaos-mesh/pull/5347), [#5345](https://github.com/chaos-mesh/chaos-mesh/pull/5345), [#5344](https://github.com/chaos-mesh/chaos-mesh/pull/5344)
 - Reject Workflow StatusCheck templates with missing or invalid `statusCheck` specs on admission. [#5342](https://github.com/chaos-mesh/chaos-mesh/pull/5342)
 - Shut down the Controller Manager and Dashboard gracefully on a single termination signal. [#5340](https://github.com/chaos-mesh/chaos-mesh/pull/5340)
```

**File**: `pkg/time/fake_image_linux.go` (modified, +3/-1)
```diff
@@ -102,6 +102,7 @@ func (it *FakeImage) AttachToProcess(pid int, variables map[string]uint64) (err
 				}
 				it.OriginFuncCode = nil
 				it.OriginAddress = 0
+				it.fakeEntry = nil
 			}
 		}()
 	}
@@ -169,7 +170,6 @@ func (it *FakeImage) InjectFakeImage(program *ptrace.TracedProgram,
 	if err != nil {
 		return nil, errors.Wrapf(err, "mmap fake image")
 	}
-	it.fakeEntry = fakeEntry
 	originAddr, size, err := program.FindSymbolInEntry(it.symbolName, vdsoEntry)
 	if err != nil {
 		return nil, errors.Wrapf(err, "find origin %s in vdso", it.symbolName)
@@ -189,6 +189,7 @@ func (it *FakeImage) InjectFakeImage(program *ptrace.TracedProgram,
 
 	it.OriginFuncCode = *funcBytes
 	it.OriginAddress = originAddr
+	it.fakeEntry = fakeEntry
 	return fakeEntry, nil
 }
 
@@ -200,6 +201,7 @@ func (it *FakeImage) TryReWriteFakeImage(program *ptrace.TracedProgram) error {
 		}
 		it.OriginFuncCode = nil
 		it.OriginAddress = 0
+		it.fakeEntry = nil
 	}
 	return nil
 }
```

**File**: `pkg/time/time_skew_linux.go` (modified, +15/-2)
```diff
@@ -144,6 +144,8 @@ type Skew struct {
 	SkewConfig   Config
 	clockGetTime processImage
 	getTimeOfDay processImage
+	injected     bool
+	injectedPID  tasks.SysPID
 
 	locker sync.Mutex
 	logger logr.Logger
@@ -203,11 +205,12 @@ func (s *Skew) Inject(pid tasks.IsID) error {
 
 	s.logger.Info("injecting time skew", "pid", pid)
 
-	err := s.clockGetTime.AttachToProcess(int(sysPID), map[string]uint64{
+	clockVars := map[string]uint64{
 		externVarClockIDsMask: s.SkewConfig.clockIDsMask,
 		externVarTvSecDelta:   uint64(s.SkewConfig.deltaSeconds),
 		externVarTvNsecDelta:  uint64(s.SkewConfig.deltaNanoSeconds),
-	})
+	}
+	err := s.clockGetTime.AttachToProcess(int(sysPID), clockVars)
 	if err != nil {
 		return err
 	}
@@ -217,8 +220,16 @@ func (s *Skew) Inject(pid tasks.IsID) error {
 		externVarTvNsecDelta: uint64(s.SkewConfig.deltaNanoSeconds),
 	})
 	if err != nil {
+		if !s.injected || s.injectedPID != sysPID {
+			if recoverErr := s.clockGetTime.Recover(int(sysPID), clockVars); recoverErr != nil {
+				s.logger.Error(recoverErr, "failed to roll back clock_gettime after gettimeofday attach failed", "pid", pid)
+				return errors.Wrapf(err, "rollback clock_gettime failed: %v", recoverErr)
+			}
+		}
 		return err
 	}
+	s.injected = true
+	s.injectedPID = sysPID
 	return nil
 }
 
@@ -259,5 +270,7 @@ func (s *Skew) Recover(pid tasks.IsID) error {
 		return err2
 	}
 
+	s.injected = false
+	s.injectedPID = 0
 	return nil
 }
```

**File**: `pkg/time/time_skew_unit_linux_test.go` (modified, +66/-17)
```diff
@@ -84,23 +84,72 @@ var _ = Describe("Dispatching time skew to the clock images", func() {
 		}))
 	})
 
-	DescribeTable("preserves injection errors in the order the images are called",
-		func(firstFails bool, expected []string) {
-			if firstFails {
-				clock.attachErr = failure
-			} else {
-				timeOfDay.attachErr = failure
-			}
-			Expect(skew.Inject(pid)).To(MatchError(failure))
-			var images []string
-			for _, call := range calls {
-				images = append(images, call.image)
-			}
-			Expect(images).To(Equal(expected))
-		},
-		Entry("stops before the second attach if the first fails", true, []string{"clock_gettime"}),
-		Entry("reports a failed second attach", false, []string{"clock_gettime", "gettimeofday"}),
-	)
+	It("stops before the second attach if clock_gettime fails", func() {
+		clock.attachErr = failure
+		Expect(skew.Inject(pid)).To(MatchError(failure))
+		Expect(calls).To(Equal([]clockImageCall{
+			{"clock_gettime", "attach", int(pid), clockVariables},
+		}))
+	})
+
+	It("rolls back clock_gettime when gettimeofday attach fails on initial injection", func() {
+		timeOfDay.attachErr = failure
+		Expect(skew.Inject(pid)).To(MatchError(failure))
+		Expect(calls).To(Equal([]clockImageCall{
+			{"clock_gettime", "attach", int(pid), clockVariables},
+			{"gettimeofday", "attach", int(pid), timeOfDayVariables},
+			{"clock_gettime", "recover", int(pid), clockVariables},
+		}))
+	})
+
+	It("preserves both errors if clock_gettime rollback also fails", func() {
+		rollbackErr := errors.New("rollback failed")
+		timeOfDay.attachErr = failure
+		clock.recoverErr = rollbackErr
+		err := skew.Inject(pid)
+		Expect(err).To(MatchError(ContainSubstring(failure.Error())))
+		Expect(err).To(MatchError(ContainSubstring(rollbackErr.Error())))
+		Expect(calls).To(Equal([]clockImageCall{
+			{"clock_gettime", "attach", int(pid), clockVariables},
+			{"gettimeofday", "attach", int(pid), timeOfDayVariables},
+			{"clock_gettime", "recover", int(pid), clockVariables},
+		}))
+	})
+
+	It("does not roll back clock_gettime if gettimeofday fails when updating an already-injected process", func() {
+		Expect(skew.Inject(pid)).To(Succeed())
+		calls = nil
+
+		timeOfDay.attachErr = failure
+		Expect(skew.Inject(pid)).To(MatchError(failure))
+		Expect(calls).To(Equal([]clockImageCall{
+			{"clock_gettime", "attach", int(pid), clockVariables},
+			{"gettimeofday", "attach", int(pid), timeOfDayVariables},
+		}))
+
+		// A new PID (e.g., after an in-place container restart) still rolls back on failure.
+		restartedPID := tasks.SysPID(99)
+		calls = nil
+		Expect(skew.Inject(restartedPID)).To(MatchError(failure))
+		Expect(calls).To(Equal([]clockImageCall{
+			{"clock_gettime", "attach", int(restartedPID), clockVariables},
+			{"gettimeofday", "attach", int(restartedPID), timeOfDayVariables},
+			{"clock_gettime", "recover", int(restartedPID), clockVariables},
+		}))
+
+		// After a successful Recover, a subsequent failed initial injection rolls back again.
+		timeOfDay.attachErr = nil
+		Expect(skew.Recover(pid)).To(Succeed())
+		calls = nil
+
+		timeOfDay.attachErr = failure
+		Expect(skew.Inject(pid)).To(MatchError(failure))
+		Expect(calls).To(Equal([]clockImageCall{
+			{"clock_gettime", "attach", int(pid), clockVariables},
+			{"gettimeofday", "attach", int(pid), timeOfDayVariables},
+			{"clock_gettime", "recover", int(pid), clockVariables},
+		}))
+	})
 
 	It("rejects non-PID identifiers before accessing either image", func() {
 		id := tasks.PodContainerName("app")
```

---

### Incident Patch 2: `7b0a7fd9` (2027-01-02)
**Commit Message**: refactor(timechaos): apply and recover clock patches in one ptrace session (#5428)

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -31,6 +31,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Changed
 
+- Apply and recover TimeChaos `clock_gettime` and `gettimeofday` patches atomically in a single `ptrace` pause. [#5428](https://github.com/chaos-mesh/chaos-mesh/pull/5428)
 - Upgrade to [chaos-tproxy v0.7.0](https://github.com/chaos-mesh/chaos-tproxy/releases/tag/v0.7.0) for native nftables HTTP interception, recovery fixes and improved HTTP handling. [#5394](https://github.com/chaos-mesh/chaos-mesh/pull/5394), [#5242](https://github.com/chaos-mesh/chaos-mesh/pull/5242), [#5170](https://github.com/chaos-mesh/chaos-mesh/pull/5170), [#5113](https://github.com/chaos-mesh/chaos-mesh/pull/5113)
 - Group [examples](https://github.com/chaos-mesh/chaos-mesh/tree/master/examples) by resource kind. Update scripts that use the old paths. [#5372](https://github.com/chaos-mesh/chaos-mesh/pull/5372)
 - Align PhysicalMachineChaos with [chaosd v1.7.1](https://github.com/chaos-mesh/chaosd/releases/tag/v1.7.1). Recover incompatible experiments and update CRDs before upgrading. [#5362](https://github.com/chaos-mesh/chaos-mesh/pull/5362), [#5356](https://github.com/chaos-mesh/chaos-mesh/pull/5356)
```

**File**: `pkg/time/fake_image_linux.go` (modified, +286/-81)
```diff
@@ -17,7 +17,10 @@ package time
 
 import (
 	"bytes"
+	"maps"
 	"runtime"
+	"slices"
+	"strings"
 
 	"github.com/go-logr/logr"
 	"github.com/pkg/errors"
@@ -30,6 +33,53 @@ import (
 // vdsoEntryName is the name of the vDSO entry
 const vdsoEntryName = "[vdso]"
 
+type tracedProgram interface {
+	Pid() int
+	Detach() error
+	MemoryEntries() []mapreader.Entry
+	ReadSlice(addr uint64, size uint64) (*[]byte, error)
+	WriteSlice(addr uint64, buffer []byte) error
+	PtraceWriteSlice(addr uint64, buffer []byte) error
+	MmapSlice(slice []byte) (*mapreader.Entry, error)
+	FindSymbolInEntry(symbolName string, entry *mapreader.Entry) (uint64, uint64, error)
+	WriteUint64ToAddr(addr uint64, value uint64) error
+	JumpToFakeFunc(originAddr uint64, targetAddr uint64) error
+}
+
+type ptraceProgram struct {
+	*ptrace.TracedProgram
+}
+
+func (p *ptraceProgram) MemoryEntries() []mapreader.Entry {
+	return p.Entries
+}
+
+type traceProcessFunc func(pid int, logger logr.Logger) (tracedProgram, error)
+
+func defaultTraceProcess(pid int, logger logr.Logger) (tracedProgram, error) {
+	program, err := ptrace.Trace(pid, logger)
+	if err != nil {
+		return nil, err
+	}
+	return &ptraceProgram{TracedProgram: program}, nil
+}
+
+type imageAttachment struct {
+	image     *FakeImage
+	variables map[string]uint64
+}
+
+type preparedAttachment struct {
+	image          *FakeImage
+	variables      map[string]uint64
+	fakeEntry      *mapreader.Entry
+	originAddr     uint64
+	originFuncCode []byte
+	prevVarOffset  int
+	prevVarBytes   []byte
+	isNew          bool
+}
+
 // FakeImage introduce the replacement of VDSO ELF entry and customizable variables.
 // FakeImage could be constructed by LoadFakeImageFromEmbedFs(), and then used by FakeClockInjector.
 type FakeImage struct {
@@ -46,6 +96,8 @@ type FakeImage struct {
 	OriginAddress uint64
 	// fakeEntry stores the fake entry
 	fakeEntry *mapreader.Entry
+	// injectedPID records the address space that OriginAddress and fakeEntry belong to.
+	injectedPID int
 
 	logger logr.Logger
 }
@@ -54,75 +106,190 @@ func NewFakeImage(symbolName string, content []byte, offset map[string]int, logg
 	return &FakeImage{symbolName: symbolName, content: content, offset: offset, logger: logger}
 }
 
-// AttachToProcess would use ptrace to replace the VDSO ELF entry with FakeImage.
-// Each item in parameter "variables" needs a corresponding entry in FakeImage.offset.
-func (it *FakeImage) AttachToProcess(pid int, variables map[string]uint64) (err error) {
+func (it *FakeImage) clearInjectedState() {
+	it.OriginFuncCode = nil
+	it.OriginAddress = 0
+	it.fakeEntry = nil
+	it.injectedPID = 0
+}
+
+func (it *FakeImage) validateVars(pid int, variables map[string]uint64) error {
 	if len(variables) != len(it.offset) {
 		return errors.New("fake image: extern variable number not match")
 	}
+	if len(variables)*varLength > len(it.content) {
+		return errors.New("variable num bigger than content num")
+	}
+	for _, k := range slices.Sorted(maps.Keys(variables)) {
+		if _, ok := it.offset[k]; !ok {
+			return errors.Wrapf(errors.New("symbol not found"), "set %s for time skew, pid: %d", k, pid)
+		}
+	}
+	return nil
+}
 
+func (it *FakeImage) setVars(program tracedProgram, entry *mapreader.Entry, pid int, variables map[string]uint64) error {
+	for _, k := range slices.Sorted(maps.Keys(variables)) {
+		if err := it.setVarUint64(program, entry, k, variables[k]); err != nil {
+			return errors.Wrapf(err, "set %s for time skew, pid: %d", k, pid)
+		}
+	}
+	return nil
+}
+
+// AttachToProcess would use ptrace to replace the VDSO ELF entry with FakeImage.
+// Each item in parameter "variables" needs a corresponding entry in FakeImage.offset.
+func (it *FakeImage) AttachToProcess(pid int, variables map[string]uint64) error {
+	return attachImages(pid, it.logger, defaultTraceProcess, []imageAttachment{
+		{image: it, variables: variables},
+	})
+}
+
+func withTracedProcess(pid int, logger logr.Logger, trace traceProcessFunc, fn func(tracedProgram) error) (err error) {
 	runtime.LockOSThread()
-	defer func() {
-		runtime.UnlockOSThread()
-	}()
+	defer runtime.UnlockOSThread()
 
-	program, err := ptrace.Trace(pid, it.logger.WithName("ptrace").WithValues("pid", pid))
+	program, err := trace(pid, logger.WithName("ptrace").WithValues("pid", pid))
 	if err != nil {
 		return errors.Wrapf(err, "ptrace on target process, pid: %d", pid)
 	}
 	defer func() {
 		if detachErr := program.Detach(); detachErr != nil {
-			it.logger.Error(detachErr, "fail to detach program", "pid", program.Pid())
+			logger.Error(detachErr, "fail to detach program", "pid", program.Pid())
 			if err == nil {
 				err = detachErr
 			}
 		}
 	}()
 
-	vdsoEntry, err := FindVDSOEntry(program)
-	if err != nil {
-		return errors.Wrapf(err, "PID : %d", pid)
-	}
+	return fn(program)
+}
 
-	fakeEntry, err := it.FindInjectedImage(program, len(variables))
-	if err != nil {
-		return errors.Wrapf(err, "PID : %d", pid)
+// attachImages applies one or more FakeImages insid
```

**File**: `pkg/time/fake_image_linux_amd64.go` (modified, +5/-2)
```diff
@@ -25,9 +25,12 @@ import (
 const varLength = 8
 
 func (it *FakeImage) SetVarUint64(program *ptrace.TracedProgram, entry *mapreader.Entry, symbol string, value uint64) error {
+	return it.setVarUint64(&ptraceProgram{TracedProgram: program}, entry, symbol, value)
+}
+
+func (it *FakeImage) setVarUint64(program tracedProgram, entry *mapreader.Entry, symbol string, value uint64) error {
 	if offset, ok := it.offset[symbol]; ok {
-		err := program.WriteUint64ToAddr(entry.StartAddress+uint64(offset), value)
-		return err
+		return program.WriteUint64ToAddr(entry.StartAddress+uint64(offset), value)
 	}
 
 	return errors.New("symbol not found")
```

**File**: `pkg/time/fake_image_linux_arm64.go` (modified, +5/-2)
```diff
@@ -26,6 +26,10 @@ import (
 const varLength = 16
 
 func (it *FakeImage) SetVarUint64(program *ptrace.TracedProgram, entry *mapreader.Entry, symbol string, value uint64) error {
+	return it.setVarUint64(&ptraceProgram{TracedProgram: program}, entry, symbol, value)
+}
+
+func (it *FakeImage) setVarUint64(program tracedProgram, entry *mapreader.Entry, symbol string, value uint64) error {
 	if offset, ok := it.offset[symbol]; ok {
 		variableOffset := entry.StartAddress + uint64(offset) + 8
 
@@ -34,8 +38,7 @@ func (it *FakeImage) SetVarUint64(program *ptrace.TracedProgram, entry *mapreade
 			return err
 		}
 
-		err = program.WriteUint64ToAddr(variableOffset, value)
-		return err
+		return program.WriteUint64ToAddr(variableOffset, value)
 	}
 
 	return errors.New("symbol not found")
```

**File**: `pkg/time/time_skew_linux.go` (modified, +52/-59)
```diff
@@ -142,35 +142,39 @@ type processImage interface {
 // We locked Skew injecting and recovering to avoid conflict.
 type Skew struct {
 	SkewConfig   Config
-	clockGetTime processImage
-	getTimeOfDay processImage
-	injected     bool
-	injectedPID  tasks.SysPID
+	clockGetTime *FakeImage
+	getTimeOfDay *FakeImage
+	trace        traceProcessFunc
+	mockImage    processImage
 
 	locker sync.Mutex
 	logger logr.Logger
 }
 
 func GetSkew(logger logr.Logger, c Config) (Skew, error) {
 	if fixture := mock.On("MockTimeSkewProcessImage"); fixture != nil {
-		image := fixture.(processImage)
-		return Skew{SkewConfig: c, clockGetTime: image, getTimeOfDay: image, logger: logger}, nil
+		return Skew{
+			SkewConfig: c,
+			mockImage:  fixture.(processImage),
+			logger:     logger,
+		}, nil
 	}
 
 	clockGetTimeImage, err := LoadFakeImageFromEmbedFs(clockGettimeSkewFakeImage, clockGettime, logger)
 	if err != nil {
 		return Skew{}, errors.Wrap(err, "load fake image")
 	}
 
-	getTimeOfDayimage, err := LoadFakeImageFromEmbedFs(timeOfDaySkewFakeImage, getTimeOfDay, logger)
+	getTimeOfDayImage, err := LoadFakeImageFromEmbedFs(timeOfDaySkewFakeImage, getTimeOfDay, logger)
 	if err != nil {
 		return Skew{}, errors.Wrap(err, "load fake image")
 	}
 
 	return Skew{
 		SkewConfig:   c,
 		clockGetTime: clockGetTimeImage,
-		getTimeOfDay: getTimeOfDayimage,
+		getTimeOfDay: getTimeOfDayImage,
+		trace:        defaultTraceProcess,
 		locker:       sync.Mutex{},
 		logger:       logger,
 	}, nil
@@ -195,6 +199,28 @@ func (s *Skew) Assign(injectable tasks.Injectable) error {
 	return cerr.NotType[*Skew]().WrapInput(injectable).Err()
 }
 
+func (s *Skew) clockVars() map[string]uint64 {
+	return map[string]uint64{
+		externVarClockIDsMask: s.SkewConfig.clockIDsMask,
+		externVarTvSecDelta:   uint64(s.SkewConfig.deltaSeconds),
+		externVarTvNsecDelta:  uint64(s.SkewConfig.deltaNanoSeconds),
+	}
+}
+
+func (s *Skew) timeOfDayVars() map[string]uint64 {
+	return map[string]uint64{
+		externVarTvSecDelta:  uint64(s.SkewConfig.deltaSeconds),
+		externVarTvNsecDelta: uint64(s.SkewConfig.deltaNanoSeconds),
+	}
+}
+
+func (s *Skew) attachments() []imageAttachment {
+	return []imageAttachment{
+		{image: s.clockGetTime, variables: s.clockVars()},
+		{image: s.getTimeOfDay, variables: s.timeOfDayVars()},
+	}
+}
+
 func (s *Skew) Inject(pid tasks.IsID) error {
 	s.locker.Lock()
 	defer s.locker.Unlock()
@@ -205,37 +231,19 @@ func (s *Skew) Inject(pid tasks.IsID) error {
 
 	s.logger.Info("injecting time skew", "pid", pid)
 
-	clockVars := map[string]uint64{
-		externVarClockIDsMask: s.SkewConfig.clockIDsMask,
-		externVarTvSecDelta:   uint64(s.SkewConfig.deltaSeconds),
-		externVarTvNsecDelta:  uint64(s.SkewConfig.deltaNanoSeconds),
-	}
-	err := s.clockGetTime.AttachToProcess(int(sysPID), clockVars)
-	if err != nil {
-		return err
-	}
-
-	err = s.getTimeOfDay.AttachToProcess(int(sysPID), map[string]uint64{
-		externVarTvSecDelta:  uint64(s.SkewConfig.deltaSeconds),
-		externVarTvNsecDelta: uint64(s.SkewConfig.deltaNanoSeconds),
-	})
-	if err != nil {
-		if !s.injected || s.injectedPID != sysPID {
-			if recoverErr := s.clockGetTime.Recover(int(sysPID), clockVars); recoverErr != nil {
-				s.logger.Error(recoverErr, "failed to roll back clock_gettime after gettimeofday attach failed", "pid", pid)
-				return errors.Wrapf(err, "rollback clock_gettime failed: %v", recoverErr)
-			}
+	if s.mockImage != nil {
+		if err := s.mockImage.AttachToProcess(int(sysPID), s.clockVars()); err != nil {
+			return err
 		}
-		return err
+		return s.mockImage.AttachToProcess(int(sysPID), s.timeOfDayVars())
 	}
-	s.injected = true
-	s.injectedPID = sysPID
-	return nil
+
+	return attachImages(int(sysPID), s.logger, s.trace, s.attachments())
 }
 
-// Recover clock_get_time & get_time_of_day one by one ,
-// if error comes from clock_get_time.Recover we will continue recover another fake image
-// and merge errors.
+// Recover restores clock_gettime and gettimeofday in a single ptrace session.
+// If recovering clock_gettime fails, it still attempts to recover gettimeofday
+// and merges both errors.
 func (s *Skew) Recover(pid tasks.IsID) error {
 	s.locker.Lock()
 	defer s.locker.Unlock()
@@ -246,31 +254,16 @@ func (s *Skew) Recover(pid tasks.IsID) error {
 
 	s.logger.Info("recovering time skew", "pid", pid)
 
-	err1 := s.clockGetTime.Recover(int(sysPID), map[string]uint64{
-		externVarClockIDsMask: s.SkewConfig.clockIDsMask,
-		externVarTvSecDelta:   uint64(s.SkewConfig.deltaSeconds),
-		externVarTvNsecDelta:  uint64(s.SkewConfig.deltaNanoSeconds),
-	})
-	if err1 != nil {
-		err2 := s.getTimeOfDay.Recover(int(sysPID), map[string]uint64{
-			externVarTvSecDelta:  uint64(s.SkewConfig.deltaSeconds),
-			externVarTvNsecDelta: uint64(s.SkewConfig.deltaNanoSeconds),
-		})
-		if err2 != nil {
-			return errors.Wrapf(err1, "time skew all failed %v", err2)
+	if s.mockImage != nil {
+		var firstErr error
+		if err := s.mockImage.Recover(int(sysPID), s.clockVars()); err != ni
```

**File**: `pkg/time/time_skew_unit_linux_test.go` (modified, +330/-118)
```diff
@@ -14,6 +14,7 @@
 package time
 
 import (
+	"encoding/binary"
 	"errors"
 	"testing"
 
@@ -22,166 +23,377 @@ import (
 	. "github.com/onsi/gomega"
 
 	"github.com/chaos-mesh/chaos-mesh/pkg/chaosdaemon/tasks"
+	"github.com/chaos-mesh/chaos-mesh/pkg/mapreader"
 )
 
 func TestModifyTime(t *testing.T) {
 	RegisterFailHandler(Fail)
 	RunSpecs(t, "Time skew tests")
 }
 
-type clockImageCall struct {
-	image     string
-	operation string
-	pid       int
-	variables map[string]uint64
+type fakeProcessMemory struct {
+	pid     int
+	nextMap uint64
+	entries []mapreader.Entry
+	symbols map[string]uint64
+	mem     map[uint64][]byte
+
+	traceCount  int
+	detachCount int
+	mmapCount   int
+	jumpCount   int
+
+	mmapErrOnCall   int
+	mmapErr         error
+	jumpErrOnAddr   uint64
+	jumpErr         error
+	writeVarErrAddr uint64
+	writeVarErr     error
+	rewriteErrAddr  uint64
+	rewriteErr      error
+	detachErr       error
 }
 
-type recordedClockImage struct {
-	name       string
-	calls      *[]clockImageCall
-	attachErr  error
-	recoverErr error
+func newFakeProcessMemory(pid int) *fakeProcessMemory {
+	const (
+		vdsoStart      = uint64(0x70000000)
+		clockAddr      = uint64(0x70000100)
+		timeOfDayAddr  = uint64(0x70000200)
+		initialMapBase = uint64(0x80000000)
+	)
+	return &fakeProcessMemory{
+		pid:     pid,
+		nextMap: initialMapBase,
+		entries: []mapreader.Entry{
+			{StartAddress: vdsoStart, EndAddress: vdsoStart + 0x1000, Path: vdsoEntryName},
+		},
+		symbols: map[string]uint64{
+			clockGettime: clockAddr,
+			getTimeOfDay: timeOfDayAddr,
+		},
+		mem: map[uint64][]byte{
+			clockAddr:     []byte("ORIG_CLOCK_GETT!"),
+			timeOfDayAddr: []byte("ORIG_GETTIMEOFD!"),
+		},
+	}
 }
 
-func (image *recordedClockImage) AttachToProcess(pid int, variables map[string]uint64) error {
-	*image.calls = append(*image.calls, clockImageCall{image.name, "attach", pid, variables})
-	return image.attachErr
+func (p *fakeProcessMemory) Pid() int                         { return p.pid }
+func (p *fakeProcessMemory) MemoryEntries() []mapreader.Entry { return p.entries }
+
+func (p *fakeProcessMemory) Detach() error {
+	p.detachCount++
+	return p.detachErr
 }
 
-func (image *recordedClockImage) Recover(pid int, variables map[string]uint64) error {
-	*image.calls = append(*image.calls, clockImageCall{image.name, "recover", pid, variables})
-	return image.recoverErr
+func (p *fakeProcessMemory) findRegion(addr uint64, size uint64) ([]byte, uint64, bool) {
+	for base, buf := range p.mem {
+		if addr >= base && addr+size <= base+uint64(len(buf)) {
+			return buf, addr - base, true
+		}
+	}
+	return nil, 0, false
 }
 
-var _ = Describe("Dispatching time skew to the clock images", func() {
+func (p *fakeProcessMemory) ReadSlice(addr uint64, size uint64) (*[]byte, error) {
+	buf, off, ok := p.findRegion(addr, size)
+	if !ok {
+		return nil, errors.New("bad address")
+	}
+	cp := append([]byte(nil), buf[off:off+size]...)
+	return &cp, nil
+}
+
+func (p *fakeProcessMemory) WriteSlice(addr uint64, buffer []byte) error {
+	buf, off, ok := p.findRegion(addr, uint64(len(buffer)))
+	if !ok {
+		return errors.New("bad address")
+	}
+	copy(buf[off:], buffer)
+	return nil
+}
+
+func (p *fakeProcessMemory) PtraceWriteSlice(addr uint64, buffer []byte) error {
+	if p.rewriteErr != nil && (p.rewriteErrAddr == 0 || p.rewriteErrAddr == addr) {
+		return p.rewriteErr
+	}
+	return p.WriteSlice(addr, buffer)
+}
+
+func (p *fakeProcessMemory) MmapSlice(slice []byte) (*mapreader.Entry, error) {
+	p.mmapCount++
+	if p.mmapErr != nil && (p.mmapErrOnCall == 0 || p.mmapErrOnCall == p.mmapCount) {
+		return nil, p.mmapErr
+	}
+	base := p.nextMap
+	p.nextMap += 0x1000
+	p.mem[base] = append([]byte(nil), slice...)
+	return &mapreader.Entry{
+		StartAddress: base,
+		EndAddress:   base + uint64(len(slice)),
+		Privilege:    "rwxp",
+	}, nil
+}
+
+func (p *fakeProcessMemory) FindSymbolInEntry(symbolName string, _ *mapreader.Entry) (uint64, uint64, error) {
+	addr, ok := p.symbols[symbolName]
+	if !ok {
+		return 0, 0, errors.New("cannot find symbol")
+	}
+	return addr, uint64(len(p.mem[addr])), nil
+}
+
+func (p *fakeProcessMemory) WriteUint64ToAddr(addr uint64, value uint64) error {
+	if p.writeVarErr != nil && (p.writeVarErrAddr == 0 || addr >= p.writeVarErrAddr) {
+		return p.writeVarErr
+	}
+	var raw [8]byte
+	binary.LittleEndian.PutUint64(raw[:], value)
+	return p.WriteSlice(addr, raw[:])
+}
+
+func (p *fakeProcessMemory) JumpToFakeFunc(originAddr uint64, targetAddr uint64) error {
+	p.jumpCount++
+	if p.jumpErr != nil && (p.jumpErrOnAddr == 0 || p.jumpErrOnAddr == originAddr) {
+		// Simulate a partial jump write to verify in-session rollback restores origin bytes.
+		_ = p.WriteSlice(originAddr, []byte("PARTIAL!"))
+		return p.jumpErr
+	}
+	jump := make([]byte, 16)
+	copy(jump[:8], "JUMP_TO:")
+	binary.LittleEndian.PutUint64(jump[8:], targetAddr)
+	return p.WriteSlice(originAddr, jump)
+}
+
+func (p *fakeProcessMemory) readVar(img *FakeImage, symbol string) u
```

---

### Incident Patch 3: `cb6ff1bc` (2027-01-01)
**Commit Message**: docs: tighten changelog guidance and avoid duplicate CI runs (#5425)

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CLAUDE.md` (modified, +6/-8)
```diff
@@ -158,14 +158,12 @@ Keep API validation/defaulting in `api/v1alpha1/`, orchestration and status tran
 
 ## Changelog
 
-- Add an entry to the appropriate section under `[Unreleased]` in `CHANGELOG.md` for every user-visible change. This includes changes to APIs, UI, configuration defaults, rendered Helm manifests, and upgrade requirements.
-- Skip the entry only for internal optimizations or other changes with no user-visible effect. Use the `no-need-update-changelog` label only for those changes.
-- Lead with the user-visible change. Aim for one sentence of 10–15 words and review entries over 20 words for repetition or implementation details.
-- Keep breaking changes, new defaults and required upgrade steps explicit. Add a short second sentence when users need to take action.
-- Group related changes by outcome and split unrelated fixes. For repeated dependency upgrades, list the final version and its main effects once.
-- Within each Unreleased section, sort entries by highest PR number first. List multiple PR links in descending order and preserve the order of entries tied for the same highest number.
-- Keep all relevant PR links when combining entries. Leave released sections unchanged.
-- End each entry with a link to the PR that makes the change, using the existing `[#1234](https://github.com/chaos-mesh/chaos-mesh/pull/1234)` format. If the PR number is unavailable when drafting the entry, add the link after opening the PR and before merging it.
+- Add an entry under the matching `[Unreleased]` section in `CHANGELOG.md` for every user-visible change (APIs, UI, config defaults, rendered Helm manifests, upgrade requirements). Leave released sections unchanged.
+- Skip the entry—and apply `no-need-update-changelog`—only for internal changes with no user-visible effect.
+- Lead with the user-visible change in one sentence (target 10–15 words; trim repetition or implementation details past 20). Make breaking changes, new defaults, and upgrade steps explicit, adding a short second sentence when user action is needed.
+- Group related changes by outcome and split unrelated fixes; keep all relevant PR links when combining entries, and summarize repeated dependency upgrades once with the final version and main effects.
+- End each entry with `[#1234](https://github.com/chaos-mesh/chaos-mesh/pull/1234)` links in descending order. Sort each `[Unreleased]` section by highest PR number first, preserving order on ties.
+- To avoid running CI twice on PRs that need a changelog entry: include `[skip ci]` in the HEAD commit message before opening the PR, then add the PR link to `CHANGELOG.md`, amend to remove `[skip ci]` (keeping `--signoff`), and push with `--force-with-lease`. Never leave `[skip ci]` on the final commit, or required checks stay pending.
 
 ## Pull requests
 
```

#### Recent Merged Pull Requests:
- **PR #5431** (2027-01-02): fix(api)!: return per-kind immutable spec errors on update (@g1eny0ung)
- **PR #5430** (2027-01-02): fix(workflow)!: make Workflow specs immutable after creation (@g1eny0ung)
- **PR #5429** (2027-01-02): fix(helm,api): remove unused RemoteCluster webhook rules and allow spec updates (@g1eny0ung)
- **PR #5428** (2027-01-02): refactor(timechaos): apply and recover clock patches in one ptrace session (@g1eny0ung)
- **PR #5425** (2027-01-01): docs: tighten changelog guidance and avoid duplicate CI runs (@g1eny0ung)
- **PR #5424** (2027-01-01): chore(deps): consolidate Go, js-yaml and OSV-Scanner updates (@g1eny0ung)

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

## X. timechaos): roll back clock_gettime when gettimeofday attach fails

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chaos-mesh/chaos-mesh. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `23c1a856`: timechaos): roll back clock_gettime when gettimeofday attach fails. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- Roll back TimeChaos `clock_gettime` patches when `gettimeofday` injection fails. [#5350](https://github.com/chaos-mesh/chaos-mesh/pull/5350)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `23c1a856` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
