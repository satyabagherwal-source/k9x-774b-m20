# Domain I — Content & Information Intelligence: Content & Information Intelligence: chaos-mesh-chaos-mesh-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chaos-mesh-chaos-mesh-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T17:05:20.787Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chaos-mesh-chaos-mesh-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chaos-mesh-chaos-mesh-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T17:05:20.787Z`  
> **Learning ID**: `LEARN-EVO-chaos-mesh-chaos-mesh-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chaos-mesh-chaos-mesh-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chaos-mesh-chaos-mesh-learnings.md`  
> **Source**: github ([https://github.com/chaos-mesh/chaos-mesh](https://github.com/chaos-mesh/chaos-mesh))  
> **Source Version**: `e5f93cc6`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T17:05:11.175Z  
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
> **Harvest Timestamp**: 2026-12-26T17:05:11.170Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chaos-mesh/chaos-mesh`
- **Description**: A Chaos Engineering Platform for Kubernetes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 8028 stars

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
- **Issue #5388** (2026-12-26): **fix(dashboard): apply action-specific constraints and presets to workflow forms**
  *Symptoms*: ## What problem does this PR solve?  After #5387, some Workflow fields still accept values that admission rejects. For example, a physical machine network partition shows a blank text box for direction even though only `to`, `from` and `both` are valid. New disk-fill nodes also lack the experiment wizard's `fill-by-fallocate` preset.  ## What's changed and how does it work?  - Generate choices, required fields, integer bounds and action-specific visibility from UI annotations on the Go fields. - Prefill network direction with `to` and disk allocation with `true` on new nodes. Preserve explicit values when editing or importing a node. - Match the webhook's handling of whitespace in physical machine choices.  The CRDs, API defaults and admission behavior are unchanged. Codex assisted with implementation and verification.  ## How was it verified?  API tests, all 21 generator tests and the Dashboard build passed. Regenerating the CRDs and Helm copies produced identical files. Swagger changes are confined to UI annotations in field descriptions.  Browser checks with a mock API covered direction choices, I/O ranges and reopening nodes with `false` and `0`. Lint and TypeScript checks still report the existing errors. No live fault injection was run.  ## Related changes (optional)  - [ ] This change also requires further updates to the [website](https://github.com/chaos-mesh/website) (e.g. docs)  ## Cherry-pick to release branches (optional)  - [ ] release-2.8  ## Checklist  - [ ] I 

- **Issue #5387** (2026-12-26): **fix(dashboard): validate generated experiment forms and preserve explicit zero and false values**
  *Symptoms*: ## What problem does this PR solve?  The Dashboard dropped explicit zero and false values during submission. For example, an IOChaos experiment with `percent: 0` could be submitted without `percent`, causing Kubernetes to apply the default of 100. Generated Workflow forms also missed constraints that the Dashboard client types do not carry.  ## What's changed and how does it work?  The form generator reads the matching CRD schema alongside the Orval types, using the workspace's existing `js-yaml` dependency. Workflow forms use these constraints for choices and validation. Server defaults appear as hints, and a new `+ui:form:default` marker can prefill new forms.  Blank controls remain unset. Explicit zero and false values survive submission in experiments, schedules and workflows. API defaults are unchanged.  Codex assisted with implementation and verification.  ## How was it verified?  All 17 generator tests and the production build passed. Regenerating from Swagger produced identical form data. Browser checks against a mock API confirmed nested validation and preserved `percent: 0` and `abort: false` in Workflow YAML. Local round-trip checks also covered experiments and schedules.  Dashboard lint and TypeScript checks still report existing errors, with no new diagnostics compared with master. No live cluster was used.  ## Related changes (optional)  - [ ] This change also requires further updates to the [website](https://github.com/chaos-mesh/website) (e.g. docs)  ## Cherry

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

### Incident Patch 1: `774cf437` (2026-12-25)
**Commit Message**: fix(workflow): validate Task container and guard against nil panic (#5379)

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -83,6 +83,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Fixed
 
+- Reject Workflow Task templates without a container and prevent controller panics. [#5379](https://github.com/chaos-mesh/chaos-mesh/pull/5379)
 - Fix the JVMChaos return value and missing RemoteCluster chart version in the examples. [#5372](https://github.com/chaos-mesh/chaos-mesh/pull/5372)
 - Count HTTP StatusCheck response body read failures as failed checks instead of discarding them. [#5366](https://github.com/chaos-mesh/chaos-mesh/pull/5366)
 - Restore raw StressChaos arguments with Dashboard support. Check Schedules and Workflows before upgrading because nonblank `stressngStressors` override `stressors`. [#5364](https://github.com/chaos-mesh/chaos-mesh/pull/5364)
```

**File**: `api/v1alpha1/workflow_admission_test.go` (modified, +6/-0)
```diff
@@ -116,6 +116,12 @@ var _ = Describe("Workflow admission", func() {
 			Name: "experiment", Type: TypePodChaos,
 			EmbedChaos: &EmbedChaos{PodChaos: &PodChaosSpec{Action: ContainerKillAction}},
 		}, "containerNames"),
+		Entry("task without a task spec", Template{
+			Name: "task", Type: TypeTask,
+		}, "spec.templates[0].task: Required value: task is required"),
+		Entry("task without a container", Template{
+			Name: "task", Type: TypeTask, Task: &Task{},
+		}, "spec.templates[0].task.container: Required value: container is required"),
 	)
 
 	It("reports status check errors under the template's statusCheck path", func() {
```

**File**: `api/v1alpha1/workflow_webhook.go` (modified, +5/-0)
```diff
@@ -176,6 +176,11 @@ func validateTemplate(path *field.Path, template Template, allTemplates []Templa
 		result = append(result, shouldBeNoConditionalBranches(path, template)...)
 		result = append(result, shouldBeNoEmbedChaos(path, template)...)
 	case templateType == TypeTask:
+		if template.Task == nil {
+			result = append(result, field.Required(path.Child("task"), "task is required"))
+		} else if template.Task.Container == nil {
+			result = append(result, field.Required(path.Child("task").Child("container"), "container is required"))
+		}
 		result = append(result, shouldBeNoChildren(path, template)...)
 		result = append(result, shouldBeNoEmbedChaos(path, template)...)
 		result = append(result, shouldBeNoSchedule(path, template)...)
```

**File**: `pkg/workflow/controllers/task_reconciler.go` (modified, +6/-0)
```diff
@@ -139,6 +139,9 @@ func (it *TaskReconciler) Reconcile(ctx context.Context, request reconcile.Reque
 				}
 
 				// TODO: update related condition
+				if nodeNeedUpdate.Spec.Task == nil || nodeNeedUpdate.Spec.Task.Container == nil {
+					return errors.Errorf("node %s/%s does not contain task container spec", nodeNeedUpdate.Namespace, nodeNeedUpdate.Name)
+				}
 				defaultCollector := collector.DefaultCollector(it.kubeClient, it.restConfig, pods[0].Namespace, pods[0].Name, nodeNeedUpdate.Spec.Task.Container.Name)
 				env, err := defaultCollector.CollectContext(ctx)
 				if err != nil {
@@ -396,6 +399,9 @@ func (it *TaskReconciler) SpawnTaskPod(ctx context.Context, node *v1alpha1.Workf
 	if node.Spec.Task == nil {
 		return nil, errors.Errorf("node %s/%s does not contains spec of Target", node.Namespace, node.Name)
 	}
+	if node.Spec.Task.Container == nil {
+		return nil, errors.Errorf("node %s/%s does not contain task container spec", node.Namespace, node.Name)
+	}
 	podSpec, err := task.SpawnPodForTask(*node.Spec.Task)
 	if err != nil {
 		return nil, err
```

**File**: `pkg/workflow/controllers/task_reconciler_test.go` (modified, +39/-0)
```diff
@@ -267,3 +267,42 @@ func TestTaskReconcileKeepsChildrenFromPartialCreation(t *testing.T) {
 	g.Expect(node.Status.FinishedChildren).To(Equal([]corev1.LocalObjectReference{{Name: first.Name}}))
 	g.Expect(node.Status.ActiveChildren).To(HaveLen(1))
 }
+
+func TestTaskReconcileRejectsNilContainerWithoutPanicking(t *testing.T) {
+	ctx := t.Context()
+	for _, tc := range []struct {
+		name      string
+		completed bool
+		wantErr   bool
+		wantEvent recorder.ChaosEvent
+	}{
+		{name: "during pod spawn", wantErr: true, wantEvent: recorder.TaskPodSpawnFailed{}},
+		{name: "after pod completion", completed: true, wantEvent: recorder.TaskPodPodCompleted{PodName: "completed"}},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			g := NewWithT(t)
+			workflow, node := taskWorkflow()
+			node.Spec.Task = &v1alpha1.Task{}
+			objs := []client.Object{workflow, node}
+			if tc.completed {
+				objs = append(objs, &corev1.Pod{
+					ObjectMeta: metav1.ObjectMeta{Namespace: node.Namespace, Name: "completed", Labels: map[string]string{v1alpha1.LabelControlledBy: node.Name}},
+					Status:     corev1.PodStatus{Phase: corev1.PodSucceeded},
+				})
+			}
+			kube := workflowUnitClient(t, objs...)
+			events := recorder.NewDebugRecorder()
+			key := client.ObjectKeyFromObject(node)
+
+			_, err := NewTaskReconciler(kube, nil, events, logr.Discard()).Reconcile(ctx, reconcile.Request{NamespacedName: key})
+			if tc.wantErr {
+				g.Expect(err).To(MatchError(ContainSubstring("task container spec")))
+			} else {
+				g.Expect(err).NotTo(HaveOccurred())
+				g.Expect(kube.Get(ctx, key, node)).To(Succeed())
+				g.Expect(node.Status.ConditionalBranchesStatus).To(BeNil())
+			}
+			g.Expect(events.Events[key]).To(ConsistOf(tc.wantEvent))
+		})
+	}
+}
```

**File**: `pkg/workflow/task/pod.go` (modified, +4/-0)
```diff
@@ -16,6 +16,7 @@
 package task
 
 import (
+	"github.com/pkg/errors"
 	corev1 "k8s.io/api/core/v1"
 
 	"github.com/chaos-mesh/chaos-mesh/api/v1alpha1"
@@ -28,6 +29,9 @@ const (
 )
 
 func SpawnPodForTask(task v1alpha1.Task) (corev1.PodSpec, error) {
+	if task.Container == nil {
+		return corev1.PodSpec{}, errors.New("task container is required")
+	}
 	deepCopiedContainer := task.Container.DeepCopy()
 	if len(deepCopiedContainer.Resources.Limits) == 0 {
 		deepCopiedContainer.Resources.Limits.Cpu().SetMilli(1000)
```

**File**: `pkg/workflow/task/task_test.go` (modified, +5/-0)
```diff
@@ -65,6 +65,11 @@ var _ = Describe("Workflow tasks", func() {
 		Expect(template.Tolerations[0].Value).To(Equal("workflow"))
 	})
 
+	It("returns an error when the task container is missing", func() {
+		_, err := SpawnPodForTask(v1alpha1.Task{})
+		Expect(err).To(MatchError(ContainSubstring("task container is required")))
+	})
+
 	It("distinguishes false branch expressions from unevaluable ones", func() {
 		evaluator := NewEvaluator(logr.Discard(), nil)
 		branches := []v1alpha1.ConditionalBranch{
```

---

### Incident Patch 2: `e5f93cc6` (2026-12-26)
**Commit Message**: fix(dashboard): apply action-specific constraints and presets to workflow forms (#5388)

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -10,6 +10,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Added
 
+- Apply action-specific constraints, presets and multiline inputs to Dashboard workflow forms. [#5388](https://github.com/chaos-mesh/chaos-mesh/pull/5388)
 - Validate generated Workflow experiment fields against Kubernetes constraints in the Dashboard. [#5387](https://github.com/chaos-mesh/chaos-mesh/pull/5387)
 - Reuse daemon mTLS Secrets on Helm upgrades, support external Secrets and reload renewed certificates automatically. The first upgrade may restart `chaos-daemon`. [#5336](https://github.com/chaos-mesh/chaos-mesh/pull/5336)
 - Block Helm upgrades during active experiments, workflows, pending recoveries or enabled schedules. Emergency overrides apply per revision. [#5334](https://github.com/chaos-mesh/chaos-mesh/pull/5334)
```

**File**: `api/v1alpha1/awschaos_types.go` (modified, +2/-0)
```diff
@@ -97,12 +97,14 @@ type AWSSelector struct {
 	// Needed in detach-volume.
 	// +ui:form:when=action=='detach-volume'
 	// +optional
+	// +ui:form:required
 	EbsVolume *string `json:"volumeID,omitempty" webhook:"EbsVolume,nilable"`
 
 	// DeviceName indicates the name of the device.
 	// Needed in detach-volume.
 	// +ui:form:when=action=='detach-volume'
 	// +optional
+	// +ui:form:required
 	DeviceName *string `json:"deviceName,omitempty" webhook:"AWSDeviceName,nilable"`
 }
 
```

**File**: `api/v1alpha1/azurechaos_types.go` (modified, +4/-0)
```diff
@@ -83,11 +83,15 @@ type AzureSelector struct {
 	// DiskName indicates the name of the disk.
 	// Needed in disk-detach.
 	// +optional
+	// +ui:form:when=action=='disk-detach'
+	// +ui:form:required
 	DiskName *string `json:"diskName,omitempty" webhook:"DiskName,nilable"`
 
 	// LUN indicates the Logical Unit Number of the data disk.
 	// Needed in disk-detach.
 	// +optional
+	// +ui:form:when=action=='disk-detach'
+	// +ui:form:required
 	LUN *int `json:"lun,omitempty" webhook:"LUN,nilable"`
 
 	// SecretName defines the name of kubernetes secret. It is used for Azure credentials.
```

**File**: `api/v1alpha1/dnschaos_type.go` (modified, +2/-0)
```diff
@@ -92,6 +92,8 @@ type DNSChaosSpec struct {
 	// Names are case-insensitive and may end with a dot. Each name must be unique.
 	// Patterns also filter static responses. Unmapped names use normal DNS resolution.
 	// +optional
+	// +ui:form:when=action=='static'
+	// +ui:form:required
 	DomainIPMappingList []string `json:"domainIpMapping,omitempty"`
 }
 
```

**File**: `api/v1alpha1/gcpchaos_types.go` (modified, +1/-0)
```diff
@@ -87,6 +87,7 @@ type GCPSelector struct {
 	// Needed in disk-loss.
 	// +ui:form:when=action=='disk-loss'
 	// +optional
+	// +ui:form:required
 	DeviceNames []string `json:"deviceNames,omitempty" webhook:"GCPDeviceNames,nilable"`
 }
 
```

**File**: `api/v1alpha1/httpchaos_types.go` (modified, +4/-0)
```diff
@@ -49,10 +49,14 @@ type HTTPChaosSpec struct {
 	PodHttpChaosActions `json:",inline"`
 
 	// Port represents the target port to be proxy of.
+	// +ui:form:required
+	// +ui:form:minimum=1
+	// +ui:form:default=80
 	Port int32 `json:"port,omitempty" webhook:"Port"`
 
 	// Path is a rule to select target by uri path in http request.
 	// +optional
+	// +ui:form:default=*
 	Path *string `json:"path,omitempty"`
 
 	// Method is a rule to select target by http method in request.
```

**File**: `api/v1alpha1/iochaos_types.go` (modified, +6/-0)
```diff
@@ -64,6 +64,9 @@ type IOChaosSpec struct {
 	// refer to: https://www-numi.fnal.gov/offline_software/srt_public_context/WebDocs/Errors/unix_system_errors.html
 	// +ui:form:when=action=='fault'
 	// +optional
+	// +ui:form:required
+	// +ui:form:minimum=1
+	// +ui:form:maximum=4294967295
 	Errno uint32 `json:"errno,omitempty" webhook:"IOErrno"`
 
 	// Attr defines the overridden attribution
@@ -90,6 +93,9 @@ type IOChaosSpec struct {
 	// +optional
 	// +kubebuilder:default=100
 	// +kubebuilder:validation:XValidation:rule="self >= 0 && self <= 100",message="percent field should be in 0-100"
+	// +ui:form:minimum=0
+	// +ui:form:maximum=100
+	// +ui:form:default=100
 	Percent *int `json:"percent,omitempty" webhook:"Percent"`
 
 	// VolumePath represents the mount path of injected volume
```

**File**: `api/v1alpha1/jvmchaos_types.go` (modified, +21/-0)
```diff
@@ -96,27 +96,35 @@ type JVMParameter struct {
 
 	// the return value for action 'return'
 	// +optional
+	// +ui:form:when=action=='return'
+	// +ui:form:required
 	ReturnValue string `json:"returnValue"`
 
 	// the exception which needs to throw for action `exception`
 	// or the exception message needs to throw in action `mysql`
 	// +optional
+	// +ui:form:when=action=='exception'||action=='mysql'
 	ThrowException string `json:"exception"`
 
 	// the latency duration for action 'latency', unit ms
 	// or the latency duration in action `mysql`
 	// +optional
+	// +ui:form:when=action=='latency'||action=='mysql'
 	LatencyDuration int `json:"latency"`
 
 	// the byteman rule's data for action 'ruleData'
 	// +optional
+	// +ui:form:when=action=='ruleData'
+	// +ui:form:required
+	// +ui:form:multiline
 	RuleData string `json:"ruleData"`
 }
 
 // JVMCommonSpec is the common specification for JVMChaos
 type JVMCommonSpec struct {
 	// the port of agent server, default 9277
 	// +optional
+	// +ui:form:default=9277
 	Port int32 `json:"port,omitempty"`
 
 	// the pid of Java process which needs to attach
@@ -127,21 +135,28 @@ type JVMCommonSpec struct {
 type JVMClassMethodSpec struct {
 	// Target class. Required for exception, latency and return.
 	// +kubebuilder:validation:Optional
+	// +ui:form:when=action=='latency'||action=='return'||action=='exception'||action=='jvm-latency'||action=='jvm-return'||action=='jvm-exception'
+	// +ui:form:required
 	Class string `json:"class,omitempty"`
 
 	// Target method. Required for exception, latency and return.
 	// +kubebuilder:validation:Optional
+	// +ui:form:when=action=='latency'||action=='return'||action=='exception'||action=='jvm-latency'||action=='jvm-return'||action=='jvm-exception'
+	// +ui:form:required
 	Method string `json:"method,omitempty"`
 }
 
 // JVMStressCfgSpec configures CPU or memory stress in the JVM.
 type JVMStressCfgSpec struct {
 	// the CPU core number needs to use, only set it when action is stress
 	// +optional
+	// +ui:form:when=action=='stress'
 	CPUCount int `json:"cpuCount,omitempty"`
 
 	// the memory type needs to locate, only set it when action is stress, the value can be 'stack' or 'heap'
 	// +optional
+	// +ui:form:when=action=='stress'
+	// +ui:form:enum=stack;heap
 	MemoryType string `json:"memType,omitempty"`
 }
 
@@ -153,19 +168,25 @@ type JVMStressCfgSpec struct {
 //	only when ((Database == "test" || Database == "") && (Table == "t1" || Table == "") && (SQLType == "select" || SQLType == "")) is true, JVMChaos will inject fault
 type JVMMySQLSpec struct {
 	// the version of mysql-connector-java, only support 5.X.X(set to "5") and 8.X.X(set to "8") now
+	// +ui:form:when=action=='mysql'||action=='jvm-mysql'
+	// +ui:form:required
+	// +ui:form:enum=5;8
 	MySQLConnectorVersion string `json:"mysqlConnectorVersion,omitempty"`
 
 	// the match database
 	// default value is "", means match all database
+	// +ui:form:when=action=='mysql'||action=='jvm-mysql'
 	Database string `json:"database,omitempty"`
 
 	// the match table
 	// default value is "", means match all table
+	// +ui:form:when=action=='mysql'||action=='jvm-mysql'
 	Table string `json:"table,omitempty"`
 
 	// the match sql type
 	// default value is "", means match all SQL type.
 	// The value can be 'select', 'insert', 'update', 'delete', 'replace'.
+	// +ui:form:when=action=='mysql'||action=='jvm-mysql'
 	SQLType string `json:"sqlType,omitempty"`
 }
 
```

---

### Incident Patch 3: `a2fc2fec` (2026-12-26)
**Commit Message**: fix(dashboard): validate generated experiment forms and preserve explicit zero and false values (#5387)

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +2/-0)
```diff
@@ -10,6 +10,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Added
 
+- Validate generated Workflow experiment fields against Kubernetes constraints in the Dashboard. [#5387](https://github.com/chaos-mesh/chaos-mesh/pull/5387)
 - Reuse daemon mTLS Secrets on Helm upgrades, support external Secrets and reload renewed certificates automatically. The first upgrade may restart `chaos-daemon`. [#5336](https://github.com/chaos-mesh/chaos-mesh/pull/5336)
 - Block Helm upgrades during active experiments, workflows, pending recoveries or enabled schedules. Emergency overrides apply per revision. [#5334](https://github.com/chaos-mesh/chaos-mesh/pull/5334)
 - Make the IOChaos startup timeout configurable via `chaosDaemon.todaStartupTimeout` and raise its default from 2s to 10s. [#5327](https://github.com/chaos-mesh/chaos-mesh/pull/5327)
@@ -83,6 +84,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Fixed
 
+- Preserve explicit zero and false values in Dashboard experiments, schedules and workflows. [#5387](https://github.com/chaos-mesh/chaos-mesh/pull/5387)
 - Stop StatusCheck worker goroutines when `chaos-controller-manager` loses leadership or shuts down. [#5382](https://github.com/chaos-mesh/chaos-mesh/pull/5382)
 - Reject invalid HTTPChaos patch body, header and query configurations during admission. [#5381](https://github.com/chaos-mesh/chaos-mesh/pull/5381)
 - Match annotation selectors directly without rejecting valid non-label annotation values. [#5380](https://github.com/chaos-mesh/chaos-mesh/pull/5380)
```

**File**: `ui/app/src/components/AutoForm/index.tsx` (modified, +53/-57)
```diff
@@ -44,7 +44,7 @@ import {
   scopeInitialValues,
   workflowNodeInfoInitialValues,
 } from './data'
-import { chooseSchemaByBelong, isInstant } from './validation'
+import { chooseSchemaByBelong, formFieldName, isInstant, validateFields } from './validation'
 
 export interface AutoFormProps {
   belong?: Belong
@@ -57,19 +57,23 @@ export interface AutoFormProps {
 export interface AtomFormData {
   field: 'text' | 'number' | 'select' | 'label' | 'numbers' | 'text-text' | 'text-label' | 'ref'
   label: string
-  value: string
+  value?: string | number | boolean | unknown[] | Record<string, unknown>
+  required?: boolean
+  minimum?: number
+  maximum?: number
+  minLength?: number
+  maxLength?: number
+  pattern?: string
+  format?: string
+  serverDefault?: string | number | boolean
   items?: any[]
   children?: AtomFormData[]
   multiple?: boolean
+  freeSolo?: boolean
   helperText?: string
   when?: string
 }
 
-// Both the workflow template and the Byteman rule use "name" in YAML.
-function formFieldName(kind: string, label: string) {
-  return kind === 'JVMChaos' && label === 'name' ? 'ruleName' : label
-}
-
 const AutoForm: ReactFCWithChildren<AutoFormProps> = ({
   belong = Belong.Experiment,
   id,
@@ -109,9 +113,7 @@ const AutoForm: ReactFCWithChildren<AutoFormProps> = ({
         if (d.field === 'ref') {
           acc[d.label] = d.multiple ? [formToRecords(d.children!)] : formToRecords(d.children!)
         } else {
-          const unset =
-            kind === 'PhysicalMachineChaos' && ((d.field === 'number' && !d.value) || d.label === 'flushConfig')
-          acc[formFieldName(kind, d.label)] = unset ? '' : d.value
+          acc[formFieldName(kind, d.label)] = d.value
         }
 
         return acc
@@ -165,58 +167,39 @@ const AutoForm: ReactFCWithChildren<AutoFormProps> = ({
     props: FormikProps<FormikValues>,
     parent?: string,
     index?: number,
-  ): any[] => {
-    const { values, errors, touched, setFieldValue } = props
-
-    return form.map(({ field, label, value, items, helperText, children, multiple }) => {
-      let _label = formFieldName(kind, label)
-      const error = getIn(errors, _label)
-      const touch = getIn(touched, _label)
-      const errorAndTouch = error && touch
+  ): React.ReactNode[] => {
+    const { values, errors, touched, setFieldValue, submitCount } = props
 
-      if (parent) {
-        if (index !== undefined) {
-          _label = `${parent}[${index}].${label}`
-        } else {
-          _label = `${parent}.${label}`
-        }
+    return form.map(({ field, label, items, helperText, children, multiple, serverDefault, freeSolo }) => {
+      const prefix = index === undefined ? parent : `${parent}[${index}]`
+      const _label = prefix ? `${prefix}.${label}` : formFieldName(kind, label)
+      const error = (submitCount || getIn(touched, _label)) && getIn(errors, _label)
+      const value = getIn(values, _label)
+      const fieldProps = {
+        name: _label,
+        label,
+        error: !!error,
+        helperText: error || helperText,
       }
 
       switch (field) {
         case 'text':
-          return (
-            <TextField
-              key={_label}
-              name={_label}
-              label={label}
-              helperText={errorAndTouch ? error : helperText}
-              error={errorAndTouch}
-            />
-          )
         case 'number':
           return (
             <TextField
-              type="number"
               key={_label}
-              name={_label}
-              label={label}
-              helperText={errorAndTouch ? error : helperText}
-              error={errorAndTouch}
+              {...fieldProps}
+              type={field}
+              value={value ?? ''}
+              placeholder={serverDefault !== undefined ? `Default (${serverDefault})` : undefined}
             />
           )
         case 'select': {
-          const defaultSave = kind === 'PhysicalMachineChaos' && label === 'flushConfig'
+          const fallback =
+            serverDefault ?? (kind === 'PhysicalMachineChaos' && label === 'flushConfig' ? true : undefined)
           return (
-            <SelectField
-              key={_label}
-              name={_label}
-              label={label}
-              {...(defaultSave ? { value: getIn(values, _label) ?? '' } : { defaultValue: value })}
-              displayEmpty={defaultSave}
-              helperText={errorAndTouch ? error : helperText}
-              error={errorAndTouch}
-            >
-              {defaultSave && <MenuItem value="">Default (true)</MenuItem>}
+            <SelectField key={_label} {...fieldProps} value={value ?? ''} displayEmpty>
+              <MenuItem value="">{fallback === undefined ? 'Unset' : `Default (${fallback})`}</MenuItem>
               {items!.map((option) => (
                 <MenuItem key={option.toString()} value={option}>
                   {option.toString()}
@@ -228,14 +211,27 @@ const AutoForm: Reac
```

**File**: `ui/app/src/components/AutoForm/validation.ts` (modified, +64/-0)
```diff
@@ -14,11 +14,75 @@
  * limitations under the License.
  *
  */
+import { type FormikValues, getIn, setIn } from 'formik'
 import { array, object, string } from 'yup'
 
 import { schema as scheduleSchema } from '@/components/Schedule/types'
 
+import { isDeepEmpty } from '@/lib/utils'
+
 import { Belong } from './data'
+import type { AtomFormData } from './index'
+
+// Both the workflow template and the Byteman rule use "name" in YAML.
+export function formFieldName(kind: string, label: string) {
+  return kind === 'JVMChaos' && label === 'name' ? 'ruleName' : label
+}
+
+function fieldError(field: AtomFormData, value: unknown, explicitEmpty: boolean) {
+  if (!explicitEmpty && isDeepEmpty(value)) return field.required ? 'This field is required.' : undefined
+
+  const options = field.items
+  if (options && !field.freeSolo && (Array.isArray(value) ? value : [value]).some((v) => !options.includes(v))) {
+    return 'Select a listed value.'
+  }
+  if (field.field === 'numbers' && (!Array.isArray(value) || !value.every(Number.isSafeInteger))) {
+    return 'Enter whole numbers separated by commas.'
+  }
+  if (field.field === 'number') {
+    if (typeof value !== 'number' || !Number.isSafeInteger(value)) return 'Enter a safe integer.'
+    if (field.minimum !== undefined && value < field.minimum) return `Enter at least ${field.minimum}.`
+    if (field.maximum !== undefined && value > field.maximum) return `Enter at most ${field.maximum}.`
+  }
+
+  if (typeof value !== 'string') return
+  if (field.minLength !== undefined && [...value].length < field.minLength)
+    return `Enter at least ${field.minLength} characters.`
+  if (field.maxLength !== undefined && [...value].length > field.maxLength)
+    return `Enter at most ${field.maxLength} characters.`
+  if (field.pattern && !new RegExp(field.pattern).test(value)) return `Expected format: ${field.pattern}`
+  if (field.format === 'byte' && !/^(?:[A-Za-z0-9+/]{4})*(?:[A-Za-z0-9+/]{2}==|[A-Za-z0-9+/]{3}=)?$/.test(value)) {
+    return 'Enter a base64-encoded string.'
+  }
+}
+
+export function validateFields(form: AtomFormData[], values: FormikValues, kind: string, original?: FormikValues) {
+  let errors = {}
+  function visit(fields: AtomFormData[], parent = '') {
+    for (const field of fields) {
+      const path = parent ? `${parent}.${field.label}` : formFieldName(kind, field.label)
+      const value = getIn(values, path)
+      if (field.field === 'ref') {
+        // A selected action has an active parameter group. Other optional
+        // objects (such as HTTP TLS) only exist once a value is supplied.
+        if (!field.required && path !== values.action && isDeepEmpty(value)) continue
+        if (field.multiple && Array.isArray(value)) {
+          value.forEach((_, i) => visit(field.children!, `${path}[${i}]`))
+        } else {
+          visit(field.children!, path)
+        }
+        continue
+      }
+
+      // physicalMachineParams preserves empty strings from imported YAML.
+      const explicitEmpty = kind === 'PhysicalMachineChaos' && value === '' && getIn(original, path) === ''
+      const message = fieldError(field, value, explicitEmpty)
+      if (message) errors = setIn(errors, path, message)
+    }
+  }
+  visit(form)
+  return errors
+}
 
 const scopeInitialValuesSchema = {
   selector: object({
```

**File**: `ui/app/src/components/NewExperimentNext/data/types.ts` (modified, +27/-20)
```diff
@@ -472,8 +472,8 @@ const data: Record<Kind, Definition> = {
           errno: {
             field: 'number',
             label: 'Errno',
-            value: 0,
-            helperText: 'The error code returned by I/O operators. By default, it returns a random error code',
+            value: '',
+            helperText: 'The error code returned by I/O operators',
           },
           ...ioCommon,
         },
@@ -603,8 +603,8 @@ const data: Record<Kind, Definition> = {
         callchain: [],
         failtype: 0,
         headers: [],
-        probability: 0,
-        times: 0,
+        probability: '',
+        times: '',
       },
     } as any,
   },
@@ -719,25 +719,25 @@ const data: Record<Kind, Definition> = {
           limit: {
             field: 'number',
             label: 'Limit',
-            value: 0,
+            value: '',
             helperText: 'The number of bytes that can be queued waiting for tokens to become available',
           },
           buffer: {
             field: 'number',
             label: 'Buffer',
-            value: 0,
+            value: '',
             helperText: 'The maximum amount of bytes that tokens can be available instantaneously',
           },
           minburst: {
             field: 'number',
             label: 'Min burst',
-            value: 0,
+            value: '',
             helperText: 'The size of the peakrate bucket',
           },
           peakrate: {
             field: 'number',
             label: 'Peak rate',
-            value: 0,
+            value: '',
             helperText: 'The maximum depletion rate of the bucket',
           },
           ...networkCommon,
@@ -763,7 +763,7 @@ const data: Record<Kind, Definition> = {
           gracePeriod: {
             field: 'number',
             label: 'Grace period',
-            value: 0,
+            value: '',
             helperText: 'Optional. Grace period represents the duration in seconds before the pod should be deleted',
           },
         },
@@ -786,12 +786,12 @@ const data: Record<Kind, Definition> = {
     spec: {
       stressors: {
         cpu: {
-          workers: 0,
-          load: 0,
+          workers: '',
+          load: '',
           options: [],
         },
         memory: {
-          workers: 0,
+          workers: '',
           size: '',
           options: [],
         },
@@ -1231,25 +1231,25 @@ export const dataPhysic: Record<KindPhysic, Definition> = {
           limit: {
             field: 'number',
             label: 'Limit',
-            value: 0,
+            value: '',
             helperText: hostFieldHelp('network-bandwidth', 'limit'),
           },
           buffer: {
             field: 'number',
             label: 'Buffer',
-            value: 0,
+            value: '',
             helperText: hostFieldHelp('network-bandwidth', 'buffer'),
           },
           minburst: {
             field: 'number',
             label: 'Min burst',
-            value: 0,
+            value: '',
             helperText: hostFieldHelp('network-bandwidth', 'minburst'),
           },
           peakrate: {
             field: 'number',
             label: 'Peak rate',
-            value: 0,
+            value: '',
             helperText: hostFieldHelp('network-bandwidth', 'peakrate'),
           },
           device: {
@@ -1332,13 +1332,13 @@ export const dataPhysic: Record<KindPhysic, Definition> = {
           workers: {
             field: 'number',
             label: 'Workers',
-            value: 0,
+            value: '',
             helperText: hostFieldHelp('stress-cpu', 'workers'),
           },
           load: {
             field: 'number',
             label: 'Load',
-            value: 0,
+            value: '',
             helperText: hostFieldHelp('stress-cpu', 'load'),
           },
         },
@@ -1444,7 +1444,11 @@ export const schema: Partial<Record<Kind, Record<string, Yup.ObjectSchema>>> = {
       delay: Yup.string().required('The delay is required'),
     }),
     fault: Yup.object({
-      errno: Yup.number().min(0).required('The errno is required'),
+      errno: Yup.number()
+        .transform((value, raw) => (raw === '' ? undefined : value))
+        .integer()
+        .min(1)
+        .required('The errno is required'),
     }),
     attrOverride: Yup.object({
       attr: Yup.array().of(Yup.string()).required('The attr is required'),
@@ -1515,7 +1519,10 @@ export const schema: Partial<Record<Kind, Record<string, Yup.ObjectSchema>>> = {
   },
   PodChaos: {
     'pod-kill': Yup.object({
-      gracePeriod: Yup.number().min(0, 'Grace period must be non-negative integer'),
+      gracePeriod: Yup.number()
+        .transform((value, raw) => (raw === '' ? undefined : value))
+        .integer('Grace period must be non-negative integer')
+        .min(0, 'Grace period must be non-negative integer'),
     }),
     'container-kill': Yup.object({
       containerNames: Yup.array().of(Yup.string()).required('At least
```

**File**: `ui/app/src/components/NewExperimentNext/form/TargetGenerated.tsx` (modified, +1/-1)
```diff
@@ -61,7 +61,7 @@ const TargetGenerated: ReactFCWithChildren<TargetGeneratedProps> = ({
   let initialValues = Object.entries(data).reduce(
     (acc, [k, v]) => {
       if (v instanceof Object && v.field) {
-        acc = setIn(acc, k, env === 'physic' && v.value === 0 ? '' : v.value)
+        acc = setIn(acc, k, v.value)
       } else {
         acc[k] = v
       }
```

**File**: `ui/app/src/formik/AWSChaos.ts` (modified, +2/-0)
```diff
@@ -10,6 +10,7 @@ export const actions = ['ec2-stop', 'ec2-restart', 'detach-volume'],
       label: 'awsRegion',
       value: '',
       helperText: 'AWSRegion defines the region of aws.',
+      required: true,
     },
     {
       field: 'text',
@@ -23,6 +24,7 @@ export const actions = ['ec2-stop', 'ec2-restart', 'detach-volume'],
       label: 'ec2Instance',
       value: '',
       helperText: 'Ec2Instance indicates the ID of the ec2 instance.',
+      required: true,
     },
     {
       field: 'text',
```

**File**: `ui/app/src/formik/GCPChaos.ts` (modified, +3/-0)
```diff
@@ -17,12 +17,14 @@ export const actions = ['node-stop', 'node-reset', 'disk-loss'],
       label: 'instance',
       value: '',
       helperText: 'Instance defines the name of the instance',
+      required: true,
     },
     {
       field: 'text',
       label: 'project',
       value: '',
       helperText: 'Project defines the ID of gcp project.',
+      required: true,
     },
     {
       field: 'text',
@@ -41,5 +43,6 @@ export const actions = ['node-stop', 'node-reset', 'disk-loss'],
       label: 'zone',
       value: '',
       helperText: 'Zone defines the zone of gcp project.',
+      required: true,
     },
   ]
```

**File**: `ui/app/src/formik/HTTPChaos.ts` (modified, +19/-7)
```diff
@@ -8,15 +8,16 @@ export const actions = [],
     {
       field: 'select',
       label: 'abort',
-      value: false,
+      value: '',
       items: [true, false],
       helperText: 'Optional. Abort is a rule to abort a http session.',
     },
     {
       field: 'number',
       label: 'code',
-      value: 0,
+      value: '',
       helperText: 'Optional. Code is a rule to select target by http status code in response.',
+      format: 'int32',
     },
     {
       field: 'text',
@@ -40,17 +41,20 @@ export const actions = [],
           label: 'body',
           children: [
             {
-              field: 'text',
+              field: 'select',
               label: 'type',
               value: '',
+              items: ['JSON'],
               helperText:
                 'Type represents the patch type, only support `JSON` as [merge patch json](https://tools.ietf.org/html/rfc7396) currently.',
+              required: true,
             },
             {
               field: 'text',
               label: 'value',
               value: '',
               helperText: 'Value is the patch contents.',
+              required: true,
             },
           ],
         },
@@ -79,8 +83,9 @@ export const actions = [],
     {
       field: 'number',
       label: 'port',
-      value: 0,
+      value: '',
       helperText: 'Port represents the target port to be proxy of.',
+      format: 'int32',
     },
     {
       field: 'text',
@@ -93,16 +98,18 @@ export const actions = [],
       label: 'replace',
       children: [
         {
-          field: 'numbers',
+          field: 'text',
           label: 'body',
-          value: [],
+          value: '',
           helperText: 'Optional. Body is a rule to replace http message body in target.',
+          format: 'byte',
         },
         {
           field: 'number',
           label: 'code',
-          value: 0,
+          value: '',
           helperText: 'Optional. Code is a rule to replace http status code in response.',
+          format: 'int32',
         },
         {
           field: 'text-text',
@@ -152,6 +159,7 @@ export const actions = [],
       value: '',
       items: ['Request', 'Response'],
       helperText: 'Target is the object to be selected and injected.',
+      required: true,
     },
     {
       field: 'ref',
@@ -168,24 +176,28 @@ export const actions = [],
           label: 'certName',
           value: '',
           helperText: 'CertName represents the data name of cert file in secret, `tls.crt` for example',
+          required: true,
         },
         {
           field: 'text',
           label: 'keyName',
           value: '',
           helperText: 'KeyName represents the data name of key file in secret, `tls.key` for example',
+          required: true,
         },
         {
           field: 'text',
           label: 'secretName',
           value: '',
           helperText: 'SecretName represents the name of required secret resource',
+          required: true,
         },
         {
           field: 'text',
           label: 'secretNamespace',
           value: '',
           helperText: 'SecretNamespace represents the namespace of required secret resource',
+          required: true,
         },
       ],
     },
```

#### Recent Merged Pull Requests:
- **PR #5388** (2026-12-26): fix(dashboard): apply action-specific constraints and presets to workflow forms (@g1eny0ung)
- **PR #5387** (2026-12-26): fix(dashboard): validate generated experiment forms and preserve explicit zero and false values (@g1eny0ung)
- **PR #5383** (2026-12-25): fix(test): wait for controller manager election and cache sync in envtest (@g1eny0ung)
- **PR #5382** (2026-12-25): fix(statuscheck): shut down manager workers on leadership loss or exit (@g1eny0ung)
- **PR #5381** (2026-12-25): fix(api): validate HTTPChaos patch fields in webhook and CRD schema (@g1eny0ung)
- **PR #5380** (2026-12-25): fix(selector): match annotations directly without label value parsing (@g1eny0ung)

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

## X. workflow): validate Task container and guard against nil panic

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chaos-mesh/chaos-mesh. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `774cf437`: workflow): validate Task container and guard against nil panic. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- Reject Workflow Task templates without a container and prevent controller panics. [#5379](https://github.com/chaos-mesh/chaos-mesh/pull/5379)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `774cf437` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
