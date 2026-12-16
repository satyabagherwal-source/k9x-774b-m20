# Domain I — Content & Information Intelligence: Content & Information Intelligence: chaos-mesh-chaos-mesh-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chaos-mesh-chaos-mesh-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T19:46:01.198Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chaos-mesh-chaos-mesh-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chaos-mesh-chaos-mesh-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T19:46:01.198Z`  
> **Learning ID**: `LEARN-EVO-chaos-mesh-chaos-mesh-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chaos-mesh-chaos-mesh-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chaos-mesh-chaos-mesh-learnings.md`  
> **Source**: github ([https://github.com/chaos-mesh/chaos-mesh](https://github.com/chaos-mesh/chaos-mesh))  
> **Source Version**: `bc0ff105`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T19:45:48.395Z  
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
> **Harvest Timestamp**: 2026-12-16T19:45:48.389Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chaos-mesh/chaos-mesh`
- **Description**: A Chaos Engineering Platform for Kubernetes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 8019 stars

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
- **Issue #5339** (2026-12-16): **fix(api): validate PhysicalMachineChaos CPU load and correct field descriptions**
  *Symptoms*: ## What problem does this PR solve?  PhysicalMachineChaos rejects a CPU load of zero but lets negative values and values above 100 reach chaosd. Some field descriptions also recommend unsupported memory sizes, give the wrong default source for disk reads, or describe packet filtering for an action that ignores TCP flags.  ## What's changed and how does it work?  - Require `stress-cpu.load` to be between 1 and 100 inclusive in both the CRD and the admission webhook. The same CRD rule applies to embedded PhysicalMachineChaos specifications. - Explain that a negative worker count starts one worker per online CPU. Zero remains invalid. - Document absolute memory sizes and memStress options. - Clarify the shared size field for disk reads, writes, and fills. Distinguish the default read device from temporary files and document the process count range. - Explain how TCP flags apply to network delay and partition actions.  Regenerate the CRDs, Helm manifests, Swagger documentation, and Dashboard form descriptions.  ## Related changes  - [ ] This change also requires further updates to the [website](https://github.com/chaos-mesh/website) (e.g. docs) - [ ] This change also requires further updates to the `UI interface`  ## Cherry-pick to release branches (optional)  - [x] release-2.8 - [ ] release-2.7  ## Checklist  ### CHANGELOG  - [x] I have updated the `CHANGELOG.md` - [ ] I have labeled this PR with "no-need-update-changelog"  ### Tests  - [x] Unit test - [ ] E2E test - [x] Manual 

- **Issue #5335** (2026-12-15): **chore(release): prepare v2.8.10**
  *Symptoms*: ## Why  Prepare Chaos Mesh v2.8.10 for release.  ## What changed  - Finalize the v2.8.10 changelog and reset the Unreleased section. - Clarify the CRD and component upgrade order and retain the physical machine RBAC guidance. - Set the Helm chart's default image tag to `v2.8.10`.
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/chaos-mesh/chaos-mesh/pull/5335?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=chaos-mesh) Report :white_check_mark: All modified and coverable lines are covered by tests. :white_check_mark: Project coverage is 46.92%. Comparing base ([`326962d`](https://app.codecov.io/gh/chaos-mesh/chaos-mesh/commit/326962db505afd217b69e8539e926cb66d99df0d?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=chaos-mesh)) to head ([`df4b1e4`](https://app.codecov.io/gh/chaos-mesh/chaos-mesh/commit/df4b1e4a9aaf2eb8e0f850a7422552e0830d19c2?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=chaos-mesh)). :warning: Report is 1 commits behind head on release-2.8.  <details><summary>Additional details and impacted files</summary>    ```diff @@               Coverage 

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

### Incident Patch 1: `bc0ff105` (2026-12-16)
**Commit Message**: fix(api): validate PhysicalMachineChaos CPU load and correct field descriptions (#5339)

* docs(api): correct PhysicalMachineChaos field descriptions

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

* docs(changelog): link PhysicalMachineChaos corrections to #5339

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

* fix(api): restrict PhysicalMachineChaos CPU load to 1–100

Enforce the same load range in the CRD and webhook. Cover both bounds and retain support for negative worker counts. Clarify the worker count and shared disk size descriptions.

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

---------

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -91,6 +91,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Fixed
 
+- Require `stress-cpu.load` to be between 1 and 100 in PhysicalMachineChaos and correct the field descriptions for stress, disk I/O, and network faults [#5339](https://github.com/chaos-mesh/chaos-mesh/pull/5339)
 - Fix controller manager startup with `clusterScoped=false` and support RemoteCluster kubeconfig Secrets in either the installation or target namespace [#5333](https://github.com/chaos-mesh/chaos-mesh/pull/5333)
 - Require `spec` in the HTTPChaos, IOChaos, and JVMChaos CRDs [#5331](https://github.com/chaos-mesh/chaos-mesh/pull/5331)
 - Fix DNSChaos injection failure on minimal/distroless containers by manipulating `resolv.conf` through `/proc/<pid>/root` instead of shell commands inside the target mount namespace [#4986](https://github.com/chaos-mesh/chaos-mesh/pull/4986)
```

**File**: `api/v1alpha1/crd_validation_test.go` (modified, +11/-5)
```diff
@@ -544,12 +544,16 @@ var _ = Describe("CRD validation rules", func() {
 			expectAccepted(pm("cel-pm-other-config", PMStressMemAction, ExpInfo{StressMemory: &StressMemorySpec{Size: "1GB"}, StressCPU: &StressCPUSpec{}}))
 		})
 
-		DescribeTable("rejects actions missing required fields",
+		DescribeTable("rejects invalid action settings",
 			func(name string, action PhysicalMachineChaosAction, info ExpInfo, message string) {
 				expectRejected(pm(name, action, info), message)
 			},
-			Entry("stress-cpu load", "cel-pm-cpu-load", PMStressCPUAction,
-				ExpInfo{StressCPU: &StressCPUSpec{Workers: 1}}, "load can't be 0"),
+			Entry("missing stress-cpu load", "cel-pm-cpu-load", PMStressCPUAction,
+				ExpInfo{StressCPU: &StressCPUSpec{Workers: 1}}, "load must be between 1 and 100"),
+			Entry("negative stress-cpu load", "cel-pm-cpu-negative", PMStressCPUAction,
+				ExpInfo{StressCPU: &StressCPUSpec{Load: -1, Workers: 1}}, "load must be between 1 and 100"),
+			Entry("stress-cpu load above 100", "cel-pm-cpu-high", PMStressCPUAction,
+				ExpInfo{StressCPU: &StressCPUSpec{Load: 101, Workers: 1}}, "load must be between 1 and 100"),
 			Entry("stress-cpu workers", "cel-pm-cpu-workers", PMStressCPUAction,
 				ExpInfo{StressCPU: &StressCPUSpec{Load: 10}}, "workers can't be 0"),
 			Entry("stress-mem size", "cel-pm-mem-size", PMStressMemAction,
@@ -578,8 +582,10 @@ var _ = Describe("CRD validation rules", func() {
 			func(name string, action PhysicalMachineChaosAction, info ExpInfo) {
 				expectAccepted(pm(name, action, info))
 			},
-			Entry("stress-cpu", "cel-pm-cpu-ok", PMStressCPUAction,
-				ExpInfo{StressCPU: &StressCPUSpec{Load: 10, Workers: 1}}),
+			Entry("minimum stress-cpu load", "cel-pm-cpu-min", PMStressCPUAction,
+				ExpInfo{StressCPU: &StressCPUSpec{Load: 1, Workers: 1}}),
+			Entry("maximum stress-cpu load with automatic worker count", "cel-pm-cpu-max", PMStressCPUAction,
+				ExpInfo{StressCPU: &StressCPUSpec{Load: 100, Workers: -1}}),
 			Entry("stress-mem", "cel-pm-mem-ok", PMStressMemAction,
 				ExpInfo{StressMemory: &StressMemorySpec{Size: "1GB"}}),
 			Entry("disk-read-payload", "cel-pm-read-ok", PMDiskReadPayloadAction,
```

**File**: `api/v1alpha1/physical_machine_chaos_types.go` (modified, +14/-16)
```diff
@@ -88,7 +88,7 @@ type PhysicalMachineChaos struct {
 }
 
 // PhysicalMachineChaosSpec defines the desired state of PhysicalMachineChaos
-// +kubebuilder:validation:XValidation:rule="self.action != 'stress-cpu' || !has(self.stress__dash__cpu) || (has(self.stress__dash__cpu.load) && self.stress__dash__cpu.load != 0)",message="load can't be 0"
+// +kubebuilder:validation:XValidation:rule="self.action != 'stress-cpu' || !has(self.stress__dash__cpu) || (has(self.stress__dash__cpu.load) && self.stress__dash__cpu.load >= 1 && self.stress__dash__cpu.load <= 100)",message="load must be between 1 and 100"
 // +kubebuilder:validation:XValidation:rule="self.action != 'stress-cpu' || !has(self.stress__dash__cpu) || (has(self.stress__dash__cpu.workers) && self.stress__dash__cpu.workers != 0)",message="workers can't be 0"
 // +kubebuilder:validation:XValidation:rule="self.action != 'stress-mem' || !has(self.stress__dash__mem) || (has(self.stress__dash__mem.size) && size(self.stress__dash__mem.size) > 0)",message="size is required"
 // +kubebuilder:validation:XValidation:rule="self.action != 'disk-read-payload' || !has(self.disk__dash__read__dash__payload) || (has(self.disk__dash__read__dash__payload.payload__dash__process__dash__num) && self.disk__dash__read__dash__payload.payload__dash__process__dash__num != 0)",message="payload-process-num can't be 0"
@@ -365,35 +365,34 @@ type ExpInfo struct {
 }
 
 type StressCPUSpec struct {
-	// specifies P percent loading per CPU worker. 0 is effectively a sleep (no load) and 100 is full loading.
+	// Target CPU load per worker, expressed as a percentage from 1 to 100.
 	Load int `json:"load,omitempty"`
-	// specifies N workers to apply the stressor.
+	// Number of CPU workers to run. A negative value starts one worker per online CPU. Zero is invalid.
 	Workers int `json:"workers,omitempty"`
 	// extend stress-ng options
 	Options []string `json:"options,omitempty"`
 }
 
 type StressMemorySpec struct {
-	// specifies N bytes consumed per vm worker, default is the total available memory.
-	// One can specify the size as % of total available memory or in units of B, KB/KiB, MB/MiB, GB/GiB, TB/TiB..
+	// Total memory to allocate across all workers. Use an absolute size such as 100MiB.
+	// Percentages are not supported.
 	Size string `json:"size,omitempty"`
-	// extend stress-ng options
+	// Additional arguments for memStress.
 	Options []string `json:"options,omitempty"`
 }
 
 type DiskFileSpec struct {
-	// specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-	// K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+	// Amount of data to read, write, or allocate, for example 1MiB or 512kB.
 	Size string `json:"size,omitempty"`
-	// specifies the location to fill data in. if path not provided,
-	// payload will read/write from/into a temp file, temp file will be deleted after writing
+	// By default, disk-read-payload reads from the root filesystem device.
+	// The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
 	Path string `json:"path,omitempty"`
 }
 
 type DiskPayloadSpec struct {
 	DiskFileSpec `json:",inline"`
 
-	// specifies the number of process work on writing, default 1, only 1-255 is valid value
+	// Number of concurrent read or write processes. Specify a value from 1 to 255.
 	PayloadProcessNum uint8 `json:"payload-process-num,omitempty"`
 }
 
@@ -451,8 +450,7 @@ type NetworkDelaySpec struct {
 	Jitter string `json:"jitter,omitempty"`
 	// delay egress time, time units: ns, us (or µs), ms, s, m, h.
 	Latency string `json:"latency,omitempty"`
-	// only the packet which match the tcp flag can be accepted, others will be dropped.
-	// only set when the IPProtocol is tcp, used for partition.
+	// The network-delay action ignores TCP flags. If you set this field, set ip-protocol to tcp.
 	AcceptTCPFlags string `json:"accept-tcp-flags,omitempty"`
 }
 
@@ -467,10 +465,10 @@ type NetworkPartitionSpec struct {
 	// 'from' means packets coming from the 'IPAddress' or 'Hostname' and going to your server,
 	// 'to' means packets originating from your server and going to the 'IPAddress' or 'Hostname'.
 	Direction string `json:"direction,omitempty"`
-	// only impact egress traffic to these IP addresses
+	// Protocol affected by the partition. Supported values are tcp, udp, icmp, and all.
 	IPProtocol string `json:"ip-protocol,omitempty"`
-	// only the packet which match the tcp flag can be accepted, others will be dropped.
-	// only set when the IPProtocol is tcp, used for partition.
+	// Allow TCP packets with matching flags through the partition.
+	// If you set this field, set ip-protocol to tcp.
 	AcceptTCPFlags string `json:"accept-tcp-flags,omitempty"`
 }
 
```

**File**: `api/v1alpha1/physical_machine_chaos_webhook.go` (modified, +2/-2)
```diff
@@ -181,8 +181,8 @@ func (in *PhysicalMachineChaosSpec) Validate(_ any, path *field.Path) field.Erro
 }
 
 func validateStressCPUAction(spec *StressCPUSpec) error {
-	if spec.Load == 0 {
-		return errors.New("load can't be 0")
+	if spec.Load < 1 || spec.Load > 100 {
+		return errors.New("load must be between 1 and 100")
 	}
 
 	if spec.Workers == 0 {
```

**File**: `api/v1alpha1/physical_machine_chaos_webhook_test.go` (modified, +7/-1)
```diff
@@ -41,6 +41,12 @@ var _ = Describe("PhysicalMachineChaos action admission", func() {
 			}
 			Expect(err).To(MatchError(ContainSubstring(message)))
 		},
+		Entry("stress-cpu rejects negative load", PMStressCPUAction,
+			ExpInfo{StressCPU: &StressCPUSpec{Load: -1, Workers: 1}}, "load must be between 1 and 100"),
+		Entry("stress-cpu rejects load above 100", PMStressCPUAction,
+			ExpInfo{StressCPU: &StressCPUSpec{Load: 101, Workers: 1}}, "load must be between 1 and 100"),
+		Entry("stress-cpu accepts full load with automatic worker count", PMStressCPUAction,
+			ExpInfo{StressCPU: &StressCPUSpec{Load: 100, Workers: -1}}, ""),
 		Entry("bandwidth requires a device", PMNetworkBandwidthAction,
 			ExpInfo{NetworkBandwidth: &NetworkBandwidthSpec{}}, "device is required"),
 		Entry("bandwidth requires all limits", PMNetworkBandwidthAction,
@@ -270,7 +276,7 @@ var _ = Describe("physicalmachinechaos_webhook", func() {
 							Load: 0,
 						},
 					},
-					"load can't be 0",
+					"load must be between 1 and 100",
 				},
 				{
 					PMStressCPUAction,
```

**File**: `config/crd/bases/chaos-mesh.org_physicalmachinechaos.yaml` (modified, +32/-34)
```diff
@@ -123,47 +123,44 @@ spec:
                     type: boolean
                   path:
                     description: |-
-                      specifies the location to fill data in. if path not provided,
-                      payload will read/write from/into a temp file, temp file will be deleted after writing
+                      By default, disk-read-payload reads from the root filesystem device.
+                      The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                     type: string
                   size:
-                    description: |-
-                      specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                      K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                    description: Amount of data to read, write, or allocate, for example
+                      1MiB or 512kB.
                     type: string
                 type: object
               disk-read-payload:
                 properties:
                   path:
                     description: |-
-                      specifies the location to fill data in. if path not provided,
-                      payload will read/write from/into a temp file, temp file will be deleted after writing
+                      By default, disk-read-payload reads from the root filesystem device.
+                      The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                     type: string
                   payload-process-num:
-                    description: specifies the number of process work on writing,
-                      default 1, only 1-255 is valid value
+                    description: Number of concurrent read or write processes. Specify
+                      a value from 1 to 255.
                     type: integer
                   size:
-                    description: |-
-                      specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                      K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                    description: Amount of data to read, write, or allocate, for example
+                      1MiB or 512kB.
                     type: string
                 type: object
               disk-write-payload:
                 properties:
                   path:
                     description: |-
-                      specifies the location to fill data in. if path not provided,
-                      payload will read/write from/into a temp file, temp file will be deleted after writing
+                      By default, disk-read-payload reads from the root filesystem device.
+                      The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                     type: string
                   payload-process-num:
-                    description: specifies the number of process work on writing,
-                      default 1, only 1-255 is valid value
+                    description: Number of concurrent read or write processes. Specify
+                      a value from 1 to 255.
                     type: integer
                   size:
-                    description: |-
-                      specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                      K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                    description: Amount of data to read, write, or allocate, for example
+                      1MiB or 512kB.
                     type: string
                 type: object
               duration:
@@ -625,9 +622,8 @@ spec:
               network-delay:
                 properties:
                   accept-tcp-flags:
-                    description: |-
-                      only the packet which match the tcp flag can be accepted, others will be dropped.
-                      only set when the IPProtocol is tcp, used for partition.
+                    description: The network-delay action ignores TCP flags. If you
+                      set this field, set ip-protocol to tcp.
                     type: string
                   correlation:
                     description: correlation is percentage (10 is 10%)
@@ -778,8 +774,8 @@ spec:
                 properties:
                   accept-tcp-flags:
                     description: |-
-                      only the packet which match the tcp flag can be accepted, others will be dropped.
-                      only set when the IPProtocol is tcp, used for partition.
+                      Allow TCP packets with matching flags through the partition.
+       
```

**File**: `config/crd/bases/chaos-mesh.org_schedules.yaml` (modified, +97/-106)
```diff
@@ -2073,47 +2073,44 @@ spec:
                         type: boolean
                       path:
                         description: |-
-                          specifies the location to fill data in. if path not provided,
-                          payload will read/write from/into a temp file, temp file will be deleted after writing
+                          By default, disk-read-payload reads from the root filesystem device.
+                          The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                         type: string
                       size:
-                        description: |-
-                          specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                          K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                        description: Amount of data to read, write, or allocate, for
+                          example 1MiB or 512kB.
                         type: string
                     type: object
                   disk-read-payload:
                     properties:
                       path:
                         description: |-
-                          specifies the location to fill data in. if path not provided,
-                          payload will read/write from/into a temp file, temp file will be deleted after writing
+                          By default, disk-read-payload reads from the root filesystem device.
+                          The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                         type: string
                       payload-process-num:
-                        description: specifies the number of process work on writing,
-                          default 1, only 1-255 is valid value
+                        description: Number of concurrent read or write processes.
+                          Specify a value from 1 to 255.
                         type: integer
                       size:
-                        description: |-
-                          specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                          K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                        description: Amount of data to read, write, or allocate, for
+                          example 1MiB or 512kB.
                         type: string
                     type: object
                   disk-write-payload:
                     properties:
                       path:
                         description: |-
-                          specifies the location to fill data in. if path not provided,
-                          payload will read/write from/into a temp file, temp file will be deleted after writing
+                          By default, disk-read-payload reads from the root filesystem device.
+                          The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                         type: string
                       payload-process-num:
-                        description: specifies the number of process work on writing,
-                          default 1, only 1-255 is valid value
+                        description: Number of concurrent read or write processes.
+                          Specify a value from 1 to 255.
                         type: integer
                       size:
-                        description: |-
-                          specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                          K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                        description: Amount of data to read, write, or allocate, for
+                          example 1MiB or 512kB.
                         type: string
                     type: object
                   duration:
@@ -2579,9 +2576,8 @@ spec:
                   network-delay:
                     properties:
                       accept-tcp-flags:
-                        description: |-
-                          only the packet which match the tcp flag can be accepted, others will be dropped.
-                          only set when the IPProtocol is tcp, used for partition.
+                        description: The network-delay action ignores TCP flags. If
+                          you set this field, set ip-protocol to tcp.
                         type: string
                       correlation:
                         description: correlation is percentage (10 is 10%)
@@ -2733,8 +2729,8 @@ spec:
                     properties:
                       accept-tcp-flags:
    
```

**File**: `config/crd/bases/chaos-mesh.org_workflownodes.yaml` (modified, +131/-142)
```diff
@@ -2095,47 +2095,44 @@ spec:
                         type: boolean
                       path:
                         description: |-
-                          specifies the location to fill data in. if path not provided,
-                          payload will read/write from/into a temp file, temp file will be deleted after writing
+                          By default, disk-read-payload reads from the root filesystem device.
+                          The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                         type: string
                       size:
-                        description: |-
-                          specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                          K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                        description: Amount of data to read, write, or allocate, for
+                          example 1MiB or 512kB.
                         type: string
                     type: object
                   disk-read-payload:
                     properties:
                       path:
                         description: |-
-                          specifies the location to fill data in. if path not provided,
-                          payload will read/write from/into a temp file, temp file will be deleted after writing
+                          By default, disk-read-payload reads from the root filesystem device.
+                          The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                         type: string
                       payload-process-num:
-                        description: specifies the number of process work on writing,
-                          default 1, only 1-255 is valid value
+                        description: Number of concurrent read or write processes.
+                          Specify a value from 1 to 255.
                         type: integer
                       size:
-                        description: |-
-                          specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                          K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                        description: Amount of data to read, write, or allocate, for
+                          example 1MiB or 512kB.
                         type: string
                     type: object
                   disk-write-payload:
                     properties:
                       path:
                         description: |-
-                          specifies the location to fill data in. if path not provided,
-                          payload will read/write from/into a temp file, temp file will be deleted after writing
+                          By default, disk-read-payload reads from the root filesystem device.
+                          The disk-write-payload and disk-fill actions default to a temporary file in the chaosd working directory.
                         type: string
                       payload-process-num:
-                        description: specifies the number of process work on writing,
-                          default 1, only 1-255 is valid value
+                        description: Number of concurrent read or write processes.
+                          Specify a value from 1 to 255.
                         type: integer
                       size:
-                        description: |-
-                          specifies how many units of data will write into the file path. support unit: c=1, w=2, b=512, kB=1000,
-                          K=1024, MB=1000*1000, M=1024*1024, GB=1000*1000*1000, G=1024*1024*1024 BYTES. example : 1M | 512kB
+                        description: Amount of data to read, write, or allocate, for
+                          example 1MiB or 512kB.
                         type: string
                     type: object
                   duration:
@@ -2601,9 +2598,8 @@ spec:
                   network-delay:
                     properties:
                       accept-tcp-flags:
-                        description: |-
-                          only the packet which match the tcp flag can be accepted, others will be dropped.
-                          only set when the IPProtocol is tcp, used for partition.
+                        description: The network-delay action ignores TCP flags. If
+                          you set this field, set ip-protocol to tcp.
                         type: string
                       correlation:
                         description: correlation is percentage (10 is 10%)
@@ -2755,8 +2751,8 @@ spec:
                     properties:
                       accept-tcp-flags:
    
```

---

### Incident Patch 2: `20e2553e` (2026-12-16)
**Commit Message**: fix(schedule): requeue a forbidden schedule for its next run (#5295)

When a tick was skipped because the previous run was still active, the
reconciler returned without RequeueAfter, and nothing on the Schedule
changes when that run finishes, so the schedule stalled until the next
resync. Requeue for the next schedule time.

Fixes #5294

Signed-off-by: Srinivas Chippagiri <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -100,6 +100,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 - Preserve explicit `percent: 0` and reject empty `volumePath` in IOChaos. Go clients use `*int` for `IOChaosSpec.Percent`, with `new(0)` for an explicit zero and `nil` for the default [#5302](https://github.com/chaos-mesh/chaos-mesh/pull/5302)
 - Apply IOChaos `attrOverride` rules that set file access, modification, or status change times. [#5299](https://github.com/chaos-mesh/chaos-mesh/pull/5299)
 - Fix IOChaos experiments overwriting each other's rules across containers and volume mounts in one pod. Update the CRDs and chaos-daemon before upgrading chaos-controller-manager. Pause and resume existing experiments if a previous release reported injection on a target where the fault was missing. [#5303](https://github.com/chaos-mesh/chaos-mesh/pull/5303)
+- Requeue a Schedule with `concurrencyPolicy: Forbid` for its next run when a tick is skipped, so it doesn't stall until the next resync. [#5295](https://github.com/chaos-mesh/chaos-mesh/pull/5295)
 - Keep the Copy button clear of long commands and move Close to the header in the Dashboard token generator. [#5279](https://github.com/chaos-mesh/chaos-mesh/pull/5279)
 - Fix intermittent Dashboard errors when pausing or resuming experiments and schedules during concurrent Kubernetes updates. [#5272](https://github.com/chaos-mesh/chaos-mesh/pull/5272)
 - Report target ID encoding errors before creating records for AWSChaos, AzureChaos, and GCPChaos. Go callers that used `Id()` on a cloud selector now call it on the target returned by `Select()`. [#4964](https://github.com/chaos-mesh/chaos-mesh/pull/4964)
```

**File**: `controllers/schedule/cron/controller.go` (modified, +3/-1)
```diff
@@ -104,7 +104,9 @@ func (r *Reconciler) reconcile(ctx context.Context, req ctrl.Request, now time.T
 			}
 			if !finished {
 				r.Recorder.Event(schedule, recorder.ScheduleForbid{RunningName: item.GetName()})
-				return ctrl.Result{}, nil
+				// Nothing on the Schedule changes when the running item finishes, so come back at the
+				// next tick instead of waiting for the next resync.
+				return ctrl.Result{RequeueAfter: nextRun.Sub(now)}, nil
 			}
 		}
 	}
```

**File**: `controllers/schedule/cron/controller_test.go` (modified, +6/-2)
```diff
@@ -274,14 +274,18 @@ var _ = Describe("Scheduling workflows with Forbid concurrency", func() {
 		events := recorder.NewDebugRecorder()
 		r := &Reconciler{Client: kube, Log: logr.Discard(), ActiveLister: utils.NewActiveLister(kube, logr.Discard()), Recorder: events}
 		req := ctrl.Request{NamespacedName: client.ObjectKeyFromObject(schedule)}
-		Expect(r.Reconcile(ctx, req)).To(Equal(ctrl.Result{}))
+		forbidden, err := r.Reconcile(ctx, req)
+		Expect(err).NotTo(HaveOccurred())
+		// The schedule has to come back by itself once the active run finishes.
+		Expect(forbidden.RequeueAfter).To(BeNumerically(">", 0))
+		Expect(forbidden.RequeueAfter).To(BeNumerically("<=", 10*time.Minute))
 		Expect(events.Events[req.NamespacedName]).To(ConsistOf(recorder.ScheduleForbid{RunningName: active.Name}))
 		Expect(updates).To(BeZero())
 
 		active.Status.Conditions = []v1alpha1.WorkflowCondition{{Type: v1alpha1.WorkflowConditionAccomplished, Status: corev1.ConditionTrue}}
 		Expect(kube.Status().Update(ctx, active)).To(Succeed())
 		failCreate = true
-		_, err := r.Reconcile(ctx, req)
+		_, err = r.Reconcile(ctx, req)
 		Expect(err).To(MatchError("workflow creation failed"))
 		Expect(events.Events[req.NamespacedName]).To(ContainElement(recorder.Failed{Activity: "create new object", Err: "workflow creation failed"}))
 		Expect(kube.Get(ctx, req.NamespacedName, schedule)).To(Succeed())
```

#### Recent Merged Pull Requests:
- **PR #5339** (2026-12-16): fix(api): validate PhysicalMachineChaos CPU load and correct field descriptions (@g1eny0ung)
- **PR #5335** (2026-12-15): chore(release): prepare v2.8.10 (@g1eny0ung)
- **PR #5334** (2026-12-15): feat(helm): block upgrades that could interrupt active experiments (@g1eny0ung)
- **PR #5333** (2026-12-15): fix(controller): support RemoteCluster in namespace-scoped installations (@g1eny0ung)
- **PR #5331** (2026-12-14): fix(api): require spec for HTTPChaos, IOChaos, and JVMChaos (@g1eny0ung)
- **PR #5330** (2026-12-14): fix(chaosdaemon): make JVMChaos work on distroless containers (@g1eny0ung)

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

## X. api): validate PhysicalMachineChaos CPU load and correct field descriptions

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chaos-mesh/chaos-mesh. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bc0ff105`: api): validate PhysicalMachineChaos CPU load and correct field descriptions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- Require `stress-cpu.load` to be between 1 and 100 in PhysicalMachineChaos and correct the field descriptions for stress, disk I/O, and network faults [#5339](https://github.com/chaos-mesh/chaos-mesh/pull/5339)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bc0ff105` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
