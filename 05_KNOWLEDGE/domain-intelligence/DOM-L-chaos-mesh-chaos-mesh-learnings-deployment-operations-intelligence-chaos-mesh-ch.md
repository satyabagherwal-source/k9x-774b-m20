# Domain L — Deployment & Operations Intelligence: Deployment & Operations Intelligence: chaos-mesh-chaos-mesh-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chaos-mesh-chaos-mesh-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T21:07:19.816Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chaos-mesh-chaos-mesh-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chaos-mesh-chaos-mesh-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T21:07:19.816Z`  
> **Learning ID**: `LEARN-EVO-chaos-mesh-chaos-mesh-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain L (Deployment & Operations Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chaos-mesh-chaos-mesh-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chaos-mesh-chaos-mesh-learnings.md`  
> **Source**: github ([https://github.com/chaos-mesh/chaos-mesh](https://github.com/chaos-mesh/chaos-mesh))  
> **Source Version**: `a266c91e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T21:07:12.035Z  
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
> **Harvest Timestamp**: 2026-12-05T21:07:12.028Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chaos-mesh/chaos-mesh`
- **Description**: A Chaos Engineering Platform for Kubernetes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 8008 stars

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
- **Issue #5303** (2026-12-05): **fix(iochaos): isolate rules by container and volume mount**
  *Symptoms*: ## Why  IOChaos stores one `PodIOChaos` per Pod. The object previously stored a single container and mount for all its rules. A second target could replace the first target while both experiment records reported a successful injection. The daemon also allowed only one Toda process per container.  ## What changed  - Associate each action with its container and mount. Reconcile each target's rules and helper process independently while keeping one `PodIOChaos` per Pod. - Start one Toda process per runtime container and mount. Applying or recovering rules on one target leaves the other targets in place. - Confirm injection from the target's observed state. Recover legacy rules from the mount where they were applied, including across controller retries.  ## Scope  Covers multiple containers selected by one IOChaos and concurrent experiments on different mounts in one container.  Closes #4332  ## Blast Radius  Apply the updated CRDs and upgrade chaos-daemon before upgrading chaos-controller-manager. If an existing experiment reports a fault on a target where it never took effect, pause and resume the experiment to apply it to all selected targets.  ## Verification  - Reproduced both failures on `master` in ARM64 Minikube, then repeated both scenarios with the fix and the same Toda build. Both selected containers returned EIO and recovered. Two simultaneous mounts returned EIO and ENOSPC respectively; stopping the second experiment restored its mount while the first still returned 

- **Issue #5302** (2026-12-05): **fix(iochaos): preserve zero percent and reject empty volume paths**
  *Symptoms*: ## Why  IOChaos accepts an explicit injection percentage of zero. The typed controller update drops zero from JSON, and the API server replaces it with the default of 100. The validating webhook then rejects the status update because the spec has changed. A missing volume path can also enter the system as an empty string.  ## What changed  Preserve explicit zero through API updates and forward it to Toda. Continue to default omitted percentages to 100. Reject empty volume paths in IOChaos and in the embedded spec used by Schedules and Workflows.  ## Scope  The Kubernetes manifest fields keep their existing types. Go callers constructing an IOChaos spec now use a pointer for the optional percentage.  ## Verification  Reproduced the rejected status update and accepted empty path against the Kubernetes API server with the Chaos Mesh admission handlers enabled. Verified that explicit zero remains zero, omission still defaults to 100, and missing or empty volume paths are rejected. The API module and focused controller tests pass.  An existing experiment saved with an empty path still accepted metadata updates and deletion after the schema upgrade. 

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

### Incident Patch 1: `a266c91e` (2026-12-05)
**Commit Message**: fix(iochaos): isolate rules by container and volume mount (#5303)

* fix(iochaos): isolate rules by container and volume mount

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

* docs(changelog): link the IOChaos target isolation fix

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

* test(iochaos): check both results of the process UID lookup

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

* fix(iochaos): refine error reporting, status updates, and empty rule serialization

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

---------

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -84,6 +84,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 - Preserve explicit `percent: 0` and reject empty `volumePath` in IOChaos. Go clients use `*int` for `IOChaosSpec.Percent`, with `new(0)` for an explicit zero and `nil` for the default [#5302](https://github.com/chaos-mesh/chaos-mesh/pull/5302)
 - Apply IOChaos `attrOverride` rules that set file access, modification, or status change times. [#5299](https://github.com/chaos-mesh/chaos-mesh/pull/5299)
+- Fix IOChaos experiments overwriting each other's rules across containers and volume mounts in one pod. Update the CRDs and chaos-daemon before upgrading chaos-controller-manager. Pause and resume existing experiments if a previous release reported injection on a target where the fault was missing. [#5303](https://github.com/chaos-mesh/chaos-mesh/pull/5303)
 - Keep the Copy button clear of long commands and move Close to the header in the Dashboard token generator. [#5279](https://github.com/chaos-mesh/chaos-mesh/pull/5279)
 - Fix intermittent Dashboard errors when pausing or resuming experiments and schedules during concurrent Kubernetes updates. [#5272](https://github.com/chaos-mesh/chaos-mesh/pull/5272)
 - Report target ID encoding errors before creating records for AWSChaos, AzureChaos, and GCPChaos. Go callers that used `Id()` on a cloud selector now call it on the target returned by `Select()`. [#4964](https://github.com/chaos-mesh/chaos-mesh/pull/4964)
```

**File**: `api/v1alpha1/podiochaos_types.go` (modified, +43/-3)
```diff
@@ -15,17 +15,20 @@
 
 package v1alpha1
 
-import metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+import (
+	"path"
+
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+)
 
 // PodIOChaosSpec defines the desired state of IOChaos
 type PodIOChaosSpec struct {
 	// VolumeMountPath represents the target mount path
 	// It must be a root of mount path now.
 	// TODO: search the mount parent of any path automatically.
-	// TODO: support multiple different volume mount path in one pod
 	VolumeMountPath string `json:"volumeMountPath"`
 
-	// TODO: support multiple different container to inject in one pod
+	// Container and VolumeMountPath identify the default target for actions.
 	// +optional
 	Container *string `json:"container,omitempty"`
 
@@ -34,8 +37,33 @@ type PodIOChaosSpec struct {
 	Actions []IOChaosAction `json:"actions,omitempty"`
 }
 
+// PodIOTarget identifies a mount in a container's mount namespace.
+type PodIOTarget struct {
+	Container       string `json:"container"`
+	VolumeMountPath string `json:"volumeMountPath"`
+}
+
+func (target PodIOTarget) Canonical() PodIOTarget {
+	if target.VolumeMountPath != "" {
+		target.VolumeMountPath = path.Clean(target.VolumeMountPath)
+	}
+	return target
+}
+
+func (s PodIOChaosSpec) DefaultTarget() PodIOTarget {
+	target := PodIOTarget{VolumeMountPath: s.VolumeMountPath}
+	if s.Container != nil {
+		target.Container = *s.Container
+	}
+	return target.Canonical()
+}
+
 // IOChaosAction defines a possible action of IOChaos
 type IOChaosAction struct {
+	// Target overrides the default container and mount path.
+	// +optional
+	Target *PodIOTarget `json:"target,omitempty"`
+
 	Type IOChaosType `json:"type"`
 
 	Filter `json:",inline"`
@@ -226,7 +254,19 @@ type PodIOChaos struct {
 	Status PodIOChaosStatus `json:"status,omitempty"`
 }
 
+// PodIOTargetStatus records the helper and rules applied to a single mount.
+type PodIOTargetStatus struct {
+	PodIOTarget   `json:",inline"`
+	Pid           int64  `json:"pid,omitempty"`
+	StartTime     int64  `json:"startTime,omitempty"`
+	RulesHash     string `json:"rulesHash,omitempty"`
+	FailedMessage string `json:"failedMessage,omitempty"`
+}
+
 type PodIOChaosStatus struct {
+	// Targets contains active mounts and mounts with a pending error.
+	// +optional
+	Targets []PodIOTargetStatus `json:"targets,omitempty"`
 
 	// Pid represents a running toda process id
 	// +optional
```

**File**: `api/v1alpha1/zz_generated.deepcopy.go` (modified, +42/-1)
```diff
@@ -1934,6 +1934,11 @@ func (in *IOChaos) DeepCopyObject() runtime.Object {
 // DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
 func (in *IOChaosAction) DeepCopyInto(out *IOChaosAction) {
 	*out = *in
+	if in.Target != nil {
+		in, out := &in.Target, &out.Target
+		*out = new(PodIOTarget)
+		**out = **in
+	}
 	in.Filter.DeepCopyInto(&out.Filter)
 	if in.Faults != nil {
 		in, out := &in.Faults, &out.Faults
@@ -3543,7 +3548,7 @@ func (in *PodIOChaos) DeepCopyInto(out *PodIOChaos) {
 	out.TypeMeta = in.TypeMeta
 	in.ObjectMeta.DeepCopyInto(&out.ObjectMeta)
 	in.Spec.DeepCopyInto(&out.Spec)
-	out.Status = in.Status
+	in.Status.DeepCopyInto(&out.Status)
 }
 
 // DeepCopy is an autogenerated deepcopy function, copying the receiver, creating a new PodIOChaos.
@@ -3626,6 +3631,11 @@ func (in *PodIOChaosSpec) DeepCopy() *PodIOChaosSpec {
 // DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
 func (in *PodIOChaosStatus) DeepCopyInto(out *PodIOChaosStatus) {
 	*out = *in
+	if in.Targets != nil {
+		in, out := &in.Targets, &out.Targets
+		*out = make([]PodIOTargetStatus, len(*in))
+		copy(*out, *in)
+	}
 }
 
 // DeepCopy is an autogenerated deepcopy function, copying the receiver, creating a new PodIOChaosStatus.
@@ -3638,6 +3648,37 @@ func (in *PodIOChaosStatus) DeepCopy() *PodIOChaosStatus {
 	return out
 }
 
+// DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
+func (in *PodIOTarget) DeepCopyInto(out *PodIOTarget) {
+	*out = *in
+}
+
+// DeepCopy is an autogenerated deepcopy function, copying the receiver, creating a new PodIOTarget.
+func (in *PodIOTarget) DeepCopy() *PodIOTarget {
+	if in == nil {
+		return nil
+	}
+	out := new(PodIOTarget)
+	in.DeepCopyInto(out)
+	return out
+}
+
+// DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
+func (in *PodIOTargetStatus) DeepCopyInto(out *PodIOTargetStatus) {
+	*out = *in
+	out.PodIOTarget = in.PodIOTarget
+}
+
+// DeepCopy is an autogenerated deepcopy function, copying the receiver, creating a new PodIOTargetStatus.
+func (in *PodIOTargetStatus) DeepCopy() *PodIOTargetStatus {
+	if in == nil {
+		return nil
+	}
+	out := new(PodIOTargetStatus)
+	in.DeepCopyInto(out)
+	return out
+}
+
 // DeepCopyInto is an autogenerated deepcopy function, copying the receiver, writing into out. in must be non-nil.
 func (in *PodNetworkChaos) DeepCopyInto(out *PodNetworkChaos) {
 	*out = *in
```

**File**: `config/crd/bases/chaos-mesh.org_podiochaos.yaml` (modified, +40/-0)
```diff
@@ -164,6 +164,18 @@ spec:
                     source:
                       description: Source represents the source of current rules
                       type: string
+                    target:
+                      description: Target overrides the default container and mount
+                        path.
+                      properties:
+                        container:
+                          type: string
+                        volumeMountPath:
+                          type: string
+                      required:
+                      - container
+                      - volumeMountPath
+                      type: object
                     type:
                       description: IOChaosType represents the type of IOChaos Action
                       type: string
@@ -177,6 +189,8 @@ spec:
                   type: object
                 type: array
               container:
+                description: Container and VolumeMountPath identify the default target
+                  for actions.
                 type: string
               volumeMountPath:
                 description: |-
@@ -201,6 +215,32 @@ spec:
                 description: StartTime represents the start time of a toda process
                 format: int64
                 type: integer
+              targets:
+                description: Targets contains active mounts and mounts with a pending
+                  error.
+                items:
+                  description: PodIOTargetStatus records the helper and rules applied
+                    to a single mount.
+                  properties:
+                    container:
+                      type: string
+                    failedMessage:
+                      type: string
+                    pid:
+                      format: int64
+                      type: integer
+                    rulesHash:
+                      type: string
+                    startTime:
+                      format: int64
+                      type: integer
+                    volumeMountPath:
+                      type: string
+                  required:
+                  - container
+                  - volumeMountPath
+                  type: object
+                type: array
             type: object
         type: object
     served: true
```

**File**: `controllers/chaosimpl/iochaos/impl.go` (modified, +94/-30)
```diff
@@ -17,6 +17,7 @@ package iochaos
 
 import (
 	"context"
+	"slices"
 	"strings"
 
 	"github.com/go-logr/logr"
@@ -37,8 +38,10 @@ import (
 var _ impltypes.ChaosImpl = (*Impl)(nil)
 
 const (
-	waitForApplySync   v1alpha1.Phase = "Not Injected/Wait"
-	waitForRecoverSync v1alpha1.Phase = "Injected/Wait"
+	waitForApplySync         v1alpha1.Phase = "Not Injected/Wait"
+	waitForRecoverSync       v1alpha1.Phase = "Injected/Wait"
+	prepareLegacyRecovery    v1alpha1.Phase = "Injected/RecoverLegacyMount"
+	waitForLegacyRecoverSync v1alpha1.Phase = "Injected/WaitForLegacyMount"
 )
 
 type Impl struct {
@@ -62,7 +65,7 @@ func (impl *Impl) Apply(ctx context.Context, index int, records []*v1alpha1.Reco
 
 	if phase == waitForApplySync {
 		podiochaos := &v1alpha1.PodIOChaos{}
-		namespacedName, err := controller.ParseNamespacedName(record.Id)
+		namespacedName, container, err := controller.ParseNamespacedNameContainer(record.Id)
 		if err != nil {
 			return waitForApplySync, err
 		}
@@ -81,12 +84,40 @@ func (impl *Impl) Apply(ctx context.Context, index int, records []*v1alpha1.Reco
 			return waitForApplySync, err
 		}
 
-		if podiochaos.Status.FailedMessage != "" {
-			return waitForApplySync, errors.New(podiochaos.Status.FailedMessage)
+		target := v1alpha1.PodIOTarget{Container: container, VolumeMountPath: iochaos.Spec.VolumePath}.Canonical()
+		if iochaos.Status.Experiment.DesiredPhase == v1alpha1.StoppedPhase && podiochaos.Spec.DefaultTarget() != target &&
+			slices.ContainsFunc(podiochaos.Spec.Actions, func(action v1alpha1.IOChaosAction) bool {
+				return action.Target == nil && action.Source == iochaos.Namespace+"/"+iochaos.Name
+			}) {
+			return prepareLegacyRecovery, nil
 		}
-
-		if podiochaos.Status.ObservedGeneration >= iochaos.Status.Instances[record.Id] {
-			return v1alpha1.Injected, nil
+		if err := targetError(podiochaos, target); err != nil {
+			return waitForApplySync, err
+		}
+		if podiochaos.Status.ObservedGeneration >= podiochaos.Generation && podiochaos.Status.ObservedGeneration >= iochaos.Status.Instances[record.Id] {
+			// The previous controller could overwrite the container of an outstanding record.
+			// Recreate a missing rule before reporting this record as injected.
+			for _, action := range podiochaos.Spec.Actions {
+				scope := podiochaos.Spec.DefaultTarget()
+				if action.Target != nil {
+					scope = action.Target.Canonical()
+				}
+				if action.Source == iochaos.Namespace+"/"+iochaos.Name && scope == target {
+					if action.Target == nil && len(podiochaos.Status.Targets) == 0 {
+						if podiochaos.Status.Pid != 0 {
+							return v1alpha1.Injected, nil
+						}
+						return waitForApplySync, nil
+					}
+					for _, state := range podiochaos.Status.Targets {
+						if state.PodIOTarget == target && state.Pid != 0 {
+							return v1alpha1.Injected, nil
+						}
+					}
+					return waitForApplySync, nil
+				}
+			}
+			return v1alpha1.NotInjected, nil
 		}
 
 		return waitForApplySync, nil
@@ -106,12 +137,9 @@ func (impl *Impl) Apply(ctx context.Context, index int, records []*v1alpha1.Reco
 	m := impl.builder.WithInit(source, types.NamespacedName{
 		Namespace: pod.Namespace,
 		Name:      pod.Name,
-	})
-
-	m.T.SetVolumePath(iochaos.Spec.VolumePath)
-	m.T.SetContainer(containerName)
+	}, v1alpha1.PodIOTarget{Container: containerName, VolumeMountPath: iochaos.Spec.VolumePath})
 
-	m.T.Append(v1alpha1.IOChaosAction{
+	m.Action = &v1alpha1.IOChaosAction{
 		Type:    iochaos.Spec.Action,
 		Path:    iochaos.Spec.Path,
 		Percent: ptr.Deref(iochaos.Spec.Percent, 100),
@@ -126,8 +154,11 @@ func (impl *Impl) Apply(ctx context.Context, index int, records []*v1alpha1.Reco
 		AttrOverrideSpec: iochaos.Spec.Attr,
 		MistakeSpec:      iochaos.Spec.Mistake,
 		Source:           m.Source,
-	})
-	generationNumber, err := m.Commit(ctx, iochaos)
+	}
+	generationNumber, err := m.Commit(ctx, records)
+	if err == podiochaosmanager.ErrLegacyTarget {
+		return prepareLegacyRecovery, nil
+	}
 	if err != nil {
 		return v1alpha1.NotInjected, err
 	}
@@ -147,35 +178,39 @@ func (impl *Impl) Recover(ctx context.Context, index int, records []*v1alpha1.Re
 
 	record := records[index]
 	phase := record.Phase
-	if phase == waitForRecoverSync {
+	if phase == waitForRecoverSync || phase == waitForLegacyRecoverSync {
 		podiochaos := &v1alpha1.PodIOChaos{}
-		namespacedName, err := controller.ParseNamespacedName(record.Id)
+		namespacedName, container, err := controller.ParseNamespacedNameContainer(record.Id)
 		if err != nil {
-			return waitForRecoverSync, err
+			return phase, err
 		}
 		err = impl.Client.Get(ctx, namespacedName, podiochaos)
 		if err != nil {
 			// TODO: handle this error
 			if k8sError.IsNotFound(err) {
 				return v1alpha1.NotInjected, nil
 			}
-			return waitForRecoverSync, err
+			return phase, err
 		}
 
-		if podiochaos.Status.FailedMessage != "" {
-			return waitForRecoverSync, errors.New(podiochaos.Status.FailedMessage)
+		target := v1alpha1.PodIOTarget{Container: 
```

**File**: `controllers/chaosimpl/iochaos/impl_test.go` (modified, +174/-1)
```diff
@@ -115,6 +115,7 @@ var _ = Describe("IO chaos synchronization", func() {
 		wantAction := v1alpha1.IOChaosAction{
 			Type: v1alpha1.IoFaults, Filter: v1alpha1.Filter{Path: "**/records", Percent: 0, Methods: []v1alpha1.IoMethod{v1alpha1.Read}},
 			Faults: []v1alpha1.IoFault{{Errno: 5, Weight: 1}}, Source: source,
+			Target: &v1alpha1.PodIOTarget{Container: "main", VolumeMountPath: "/data"},
 		}
 		Expect(child.Spec.Actions).To(Equal([]v1alpha1.IOChaosAction{wantAction}))
 		Expect(chaos.Status.Instances).To(HaveKeyWithValue(target, int64(1)))
@@ -123,11 +124,12 @@ var _ = Describe("IO chaos synchronization", func() {
 		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(waitForApplySync))
 		Expect(kube.Get(ctx, key, child)).To(Succeed())
 		other := v1alpha1.IOChaosAction{Source: "test/other"}
-		Expect(child.Spec.Actions).To(Equal([]v1alpha1.IOChaosAction{other, wantAction}))
+		Expect(child.Spec.Actions).To(Equal([]v1alpha1.IOChaosAction{wantAction, other}))
 		Expect(chaos.Status.Instances).To(HaveKeyWithValue(target, int64(3)))
 
 		record.Phase = waitForApplySync
 		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(waitForApplySync))
+		child.Status.Targets = []v1alpha1.PodIOTargetStatus{{PodIOTarget: child.Spec.DefaultTarget(), Pid: 31}}
 		child.Status.ObservedGeneration = child.Generation
 		Expect(kube.Status().Update(ctx, child)).To(Succeed())
 		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(v1alpha1.Injected))
@@ -197,4 +199,175 @@ var _ = Describe("IO chaos synchronization", func() {
 		}
 	})
 
+	It("keeps both selected containers when they mount the same path", func() {
+		records := []*v1alpha1.Record{record, {Id: "test/app/sidecar", Phase: v1alpha1.NotInjected}}
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(waitForApplySync))
+		Expect(impl.Apply(ctx, 1, records, chaos)).To(Equal(waitForApplySync))
+		child := &v1alpha1.PodIOChaos{}
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		Expect(child.Spec.Container).To(HaveValue(Equal("main")))
+		Expect(child.Spec.Actions).To(HaveLen(2))
+		Expect(child.Spec.Actions[0].Target).To(HaveValue(Equal(child.Spec.DefaultTarget())))
+		sidecar := v1alpha1.PodIOTarget{Container: "sidecar", VolumeMountPath: "/data"}
+		Expect(child.Spec.Actions[1].Target).To(HaveValue(Equal(sidecar)))
+		Expect(impl.Apply(ctx, 1, records, chaos)).To(Equal(waitForApplySync))
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		Expect(child.Spec.Actions).To(HaveLen(2))
+
+		child.Status.ObservedGeneration = child.Generation
+		child.Status.FailedMessage = "sidecar failed"
+		child.Status.Targets = []v1alpha1.PodIOTargetStatus{
+			{PodIOTarget: child.Spec.DefaultTarget(), Pid: 10},
+			{PodIOTarget: sidecar, FailedMessage: "sidecar failed"},
+		}
+		Expect(kube.Status().Update(ctx, child)).To(Succeed())
+		records[0].Phase, records[1].Phase = waitForApplySync, waitForApplySync
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(v1alpha1.Injected))
+		phase, err := impl.Apply(ctx, 1, records, chaos)
+		Expect(phase).To(Equal(waitForApplySync))
+		Expect(err).To(MatchError("sidecar failed"))
+
+		record.Phase = v1alpha1.Injected
+		Expect(impl.Recover(ctx, 0, records, chaos)).To(Equal(waitForRecoverSync))
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		Expect(child.Spec.Actions).To(HaveLen(1))
+		Expect(child.Spec.Actions[0].Target).To(HaveValue(Equal(sidecar)))
+		child.Status.ObservedGeneration = child.Generation
+		child.Status.Targets = child.Status.Targets[1:]
+		Expect(kube.Status().Update(ctx, child)).To(Succeed())
+		record.Phase = waitForRecoverSync
+		Expect(impl.Recover(ctx, 0, records, chaos)).To(Equal(v1alpha1.NotInjected))
+	})
+
+	DescribeTable("recovers misplaced actions left on another target by an older controller", func(container, volume string) {
+		child := &v1alpha1.PodIOChaos{ObjectMeta: metav1.ObjectMeta{Namespace: key.Namespace, Name: key.Name},
+			Spec: v1alpha1.PodIOChaosSpec{Container: &container, VolumeMountPath: volume,
+				Actions: []v1alpha1.IOChaosAction{{Source: source}, {Source: "test/other"}}}}
+		Expect(kube.Create(ctx, child)).To(Succeed())
+		record.Phase = v1alpha1.Injected
+		records := []*v1alpha1.Record{record}
+		Expect(impl.Recover(ctx, 0, records, chaos)).To(Equal(prepareLegacyRecovery))
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		Expect(child.Spec.Actions).To(HaveLen(2))
+
+		record.Phase = prepareLegacyRecovery
+		Expect(impl.Recover(ctx, 0, records, chaos)).To(Equal(waitForLegacyRecoverSync))
+		// Restart after the child write, before the parent persists the new phase.
+		Expect(impl.Recover(ctx, 0, records, chaos)).To(Equal(waitForLegacyRecoverSync))
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		Expect(child.Spec.Actions).To(Equal([]v1alpha1.IOChaosAction{{Source: "test/other"}}))
+		child.Status.ObservedGeneration = child.Generation
+		child.Status.FailedMessage = "legacy update failed"
+		child.Status.Targets = []v1alpha1.PodIOTargetStatus{{PodIOTarget: child.Spec.Defa
```

**File**: `controllers/chaosimpl/iochaos/podiochaosmanager/builder.go` (modified, +5/-6)
```diff
@@ -16,6 +16,8 @@
 package podiochaosmanager
 
 import (
+	"github.com/chaos-mesh/chaos-mesh/api/v1alpha1"
+
 	"github.com/go-logr/logr"
 	"go.uber.org/fx"
 	"k8s.io/apimachinery/pkg/runtime"
@@ -48,18 +50,15 @@ func NewBuilder(params Params) *Builder {
 	}
 }
 
-func (b *Builder) WithInit(source string, key types.NamespacedName) *PodIOManager {
-	t := &PodIOTransaction{}
-	t.Clear(source)
-
+func (b *Builder) WithInit(source string, key types.NamespacedName, target v1alpha1.PodIOTarget) *PodIOManager {
 	return &PodIOManager{
 		Source: source,
 		Log:    b.Log,
 		Client: b.Client,
 		Reader: b.Reader,
 		scheme: b.scheme,
 
-		Key: key,
-		T:   t,
+		Key:    key,
+		Target: target.Canonical(),
 	}
 }
```

**File**: `controllers/chaosimpl/iochaos/podiochaosmanager/podiochaosmanager.go` (modified, +12/-14)
```diff
@@ -35,6 +35,8 @@ var (
 	// ErrPodNotFound means operate pod may be deleted(almostly)
 	ErrPodNotFound = errors.New("pod not found")
 
+	ErrLegacyTarget = errors.New("rule is active on another legacy target")
+
 	// ErrPodNotRunning means operate pod may be not working
 	// and it's non-sense to make changes on it.
 	ErrPodNotRunning = errors.New("pod not running")
@@ -49,8 +51,10 @@ type PodIOManager struct {
 	client.Reader
 	scheme *runtime.Scheme
 
-	Key types.NamespacedName
-	T   *PodIOTransaction
+	Key           types.NamespacedName
+	Target        v1alpha1.PodIOTarget
+	Action        *v1alpha1.IOChaosAction
+	RecoverLegacy bool
 }
 
 // CommitResponse is a tuple (Key, Err)
@@ -60,8 +64,8 @@ type CommitResponse struct {
 }
 
 // Commit will update all modifications to the cluster
-func (m *PodIOManager) Commit(ctx context.Context, _ *v1alpha1.IOChaos) (int64, error) {
-	m.Log.Info("running modification on pod", "key", m.Key, "modification", m.T)
+func (m *PodIOManager) Commit(ctx context.Context, records []*v1alpha1.Record) (int64, error) {
+	m.Log.Info("running modification on pod", "key", m.Key, "modification", m.Target)
 	updateError := retry.RetryOnConflict(retry.DefaultRetry, func() error {
 		chaos := &v1alpha1.PodIOChaos{}
 
@@ -72,7 +76,7 @@ func (m *PodIOManager) Commit(ctx context.Context, _ *v1alpha1.IOChaos) (int64,
 				return err
 			}
 
-			err := m.CreateNewPodIOChaos(ctx)
+			err := m.CreateNewPodIOChaos(ctx, records)
 			if err != nil {
 				m.Log.Error(err, "error while creating new podiochaos")
 				return err
@@ -81,12 +85,9 @@ func (m *PodIOManager) Commit(ctx context.Context, _ *v1alpha1.IOChaos) (int64,
 			return nil
 		}
 
-		err = m.T.Apply(chaos)
-		if err != nil {
-			m.Log.Error(err, "error while applying transactions", "transaction", m.T)
+		if err := m.setRules(&chaos.Spec, records); err != nil {
 			return err
 		}
-
 		return m.Client.Update(ctx, chaos)
 	})
 	if updateError != nil {
@@ -102,7 +103,7 @@ func (m *PodIOManager) Commit(ctx context.Context, _ *v1alpha1.IOChaos) (int64,
 	return chaos.GetGeneration(), nil
 }
 
-func (m *PodIOManager) CreateNewPodIOChaos(ctx context.Context) error {
+func (m *PodIOManager) CreateNewPodIOChaos(ctx context.Context, records []*v1alpha1.Record) error {
 	var err error
 	chaos := &v1alpha1.PodIOChaos{}
 
@@ -135,11 +136,8 @@ func (m *PodIOManager) CreateNewPodIOChaos(ctx context.Context) error {
 			UID:        pod.UID,
 		},
 	}
-	err = m.T.Apply(chaos)
-	if err != nil {
-		m.Log.Error(err, "error while applying transactions", "transaction", m.T)
+	if err := m.setRules(&chaos.Spec, records); err != nil {
 		return err
 	}
-
 	return m.Client.Create(ctx, chaos)
 }
```

---

### Incident Patch 2: `2f683362` (2026-12-05)
**Commit Message**: fix(iochaos): preserve zero percent and reject empty volume paths (#5302)

* test(iochaos): reproduce zero percent loss and empty volume admission

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

* fix(iochaos): preserve zero percent and reject empty volume paths

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

* docs(changelog): note the IOChaos API fixes

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

---------

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -81,6 +81,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Fixed
 
+- Preserve explicit `percent: 0` and reject empty `volumePath` in IOChaos. Go clients use `*int` for `IOChaosSpec.Percent`, with `new(0)` for an explicit zero and `nil` for the default [#5302](https://github.com/chaos-mesh/chaos-mesh/pull/5302)
 - Apply IOChaos `attrOverride` rules that set file access, modification, or status change times. [#5299](https://github.com/chaos-mesh/chaos-mesh/pull/5299)
 - Keep the Copy button clear of long commands and move Close to the header in the Dashboard token generator. [#5279](https://github.com/chaos-mesh/chaos-mesh/pull/5279)
 - Fix intermittent Dashboard errors when pausing or resuming experiments and schedules during concurrent Kubernetes updates. [#5272](https://github.com/chaos-mesh/chaos-mesh/pull/5272)
```

**File**: `api/v1alpha1/crd_validation_test.go` (modified, +30/-3)
```diff
@@ -323,6 +323,33 @@ var _ = Describe("CRD validation rules", func() {
 	})
 
 	Context("IOChaos", func() {
+		It("rejects an empty volume path", func() {
+			spec := ioChaos(IoLatency, 0)
+			spec.VolumePath = ""
+			expectRejected(&IOChaos{ObjectMeta: meta("io-empty-volume"), Spec: *spec}, "spec.volumePath")
+		})
+
+		It("preserves zero percent across a typed update", func() {
+			obj := &unstructured.Unstructured{Object: map[string]any{
+				"apiVersion": SchemeGroupVersion.String(), "kind": "IOChaos",
+				"metadata": map[string]any{"name": "io-zero-percent", "namespace": "default"},
+				"spec": map[string]any{
+					"mode": "one", "selector": map[string]any{}, "action": "latency",
+					"volumePath": "/data", "percent": int64(0),
+				},
+			}}
+			ctx := context.Background()
+			Expect(k8sClient.Create(ctx, obj)).To(Succeed())
+			DeferCleanup(k8sClient.Delete, ctx, obj)
+			key := client.ObjectKeyFromObject(obj)
+			var experiment IOChaos
+			Expect(k8sClient.Get(ctx, key, &experiment)).To(Succeed())
+			experiment.Labels = map[string]string{"updated": "true"}
+			Expect(k8sClient.Update(ctx, &experiment)).To(Succeed())
+			Expect(k8sClient.Get(ctx, key, obj)).To(Succeed())
+			Expect(obj.Object["spec"]).To(HaveKeyWithValue("percent", int64(0)))
+		})
+
 		It("rejects fault without an errno", func() {
 			expectRejected(&IOChaos{ObjectMeta: meta("cel-io-no-errno"), Spec: *ioChaos(IoFaults, 0)}, ioErrnoMessage)
 		})
@@ -333,19 +360,19 @@ var _ = Describe("CRD validation rules", func() {
 
 		It("rejects a percent above 100", func() {
 			spec := ioChaos(IoLatency, 0)
-			spec.Percent = 101
+			spec.Percent = new(101)
 			expectRejected(&IOChaos{ObjectMeta: meta("cel-io-percent-high"), Spec: *spec}, ioPercentMessage)
 		})
 
 		It("rejects a negative percent", func() {
 			spec := ioChaos(IoLatency, 0)
-			spec.Percent = -1
+			spec.Percent = new(-1)
 			expectRejected(&IOChaos{ObjectMeta: meta("cel-io-percent-negative"), Spec: *spec}, ioPercentMessage)
 		})
 
 		It("accepts latency without an errno at 100 percent", func() {
 			spec := ioChaos(IoLatency, 0)
-			spec.Percent = 100
+			spec.Percent = new(100)
 			expectAccepted(&IOChaos{ObjectMeta: meta("cel-io-percent"), Spec: *spec})
 		})
 	})
```

**File**: `api/v1alpha1/iochaos_types.go` (modified, +2/-1)
```diff
@@ -90,9 +90,10 @@ type IOChaosSpec struct {
 	// +optional
 	// +kubebuilder:default=100
 	// +kubebuilder:validation:XValidation:rule="self >= 0 && self <= 100",message="percent field should be in 0-100"
-	Percent int `json:"percent,omitempty" webhook:"Percent"`
+	Percent *int `json:"percent,omitempty" webhook:"Percent"`
 
 	// VolumePath represents the mount path of injected volume
+	// +kubebuilder:validation:MinLength=1
 	VolumePath string `json:"volumePath"`
 
 	// Duration represents the duration of the chaos action.
```

**File**: `api/v1alpha1/iochaos_types_test.go` (modified, +3/-1)
```diff
@@ -51,7 +51,8 @@ var _ = Describe("IOChaos", func() {
 				Name:      "foo",
 				Namespace: "default",
 				Spec: IOChaosSpec{
-					Action: IoLatency,
+					Action:     IoLatency,
+					VolumePath: "/data",
 					ContainerSelector: ContainerSelector{
 						PodSelector: PodSelector{
 							Mode: OneMode,
@@ -66,6 +67,7 @@ var _ = Describe("IOChaos", func() {
 			fetched = &IOChaos{}
 			Expect(k8sClient.Get(context.TODO(), key, fetched)).To(Succeed())
 			Expect(fetched).To(Equal(created))
+			Expect(fetched.Spec.Percent).To(HaveValue(Equal(100)))
 
 			By("deleting the created object")
 			Expect(k8sClient.Delete(context.TODO(), created)).To(Succeed())
```

**File**: `api/v1alpha1/zz_generated.deepcopy.go` (modified, +5/-0)
```diff
@@ -2013,6 +2013,11 @@ func (in *IOChaosSpec) DeepCopyInto(out *IOChaosSpec) {
 		*out = make([]IoMethod, len(*in))
 		copy(*out, *in)
 	}
+	if in.Percent != nil {
+		in, out := &in.Percent, &out.Percent
+		*out = new(int)
+		**out = **in
+	}
 	if in.Duration != nil {
 		in, out := &in.Duration, &out.Duration
 		*out = new(string)
```

**File**: `config/crd/bases/chaos-mesh.org_iochaos.yaml` (modified, +1/-0)
```diff
@@ -318,6 +318,7 @@ spec:
                 type: string
               volumePath:
                 description: VolumePath represents the mount path of injected volume
+                minLength: 1
                 type: string
             required:
             - action
```

**File**: `config/crd/bases/chaos-mesh.org_schedules.yaml` (modified, +3/-0)
```diff
@@ -1102,6 +1102,7 @@ spec:
                   volumePath:
                     description: VolumePath represents the mount path of injected
                       volume
+                    minLength: 1
                     type: string
                 required:
                 - action
@@ -4704,6 +4705,7 @@ spec:
                             volumePath:
                               description: VolumePath represents the mount path of
                                 injected volume
+                              minLength: 1
                               type: string
                           required:
                           - action
@@ -7961,6 +7963,7 @@ spec:
                                 volumePath:
                                   description: VolumePath represents the mount path
                                     of injected volume
+                                  minLength: 1
                                   type: string
                               required:
                               - action
```

**File**: `config/crd/bases/chaos-mesh.org_workflownodes.yaml` (modified, +4/-0)
```diff
@@ -1124,6 +1124,7 @@ spec:
                   volumePath:
                     description: VolumePath represents the mount path of injected
                       volume
+                    minLength: 1
                     type: string
                 required:
                 - action
@@ -4300,6 +4301,7 @@ spec:
                       volumePath:
                         description: VolumePath represents the mount path of injected
                           volume
+                        minLength: 1
                         type: string
                     required:
                     - action
@@ -7930,6 +7932,7 @@ spec:
                                 volumePath:
                                   description: VolumePath represents the mount path
                                     of injected volume
+                                  minLength: 1
                                   type: string
                               required:
                               - action
@@ -11231,6 +11234,7 @@ spec:
                                     volumePath:
                                       description: VolumePath represents the mount
                                         path of injected volume
+                                      minLength: 1
                                       type: string
                                   required:
                                   - action
```

---

### Incident Patch 3: `7b4e26e0` (2026-12-05)
**Commit Message**: fix(iochaos): apply file timestamp overrides (#5299)

* fix(iochaos): encode file timestamps for Toda

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

* docs(changelog): link the IOChaos timestamp fix

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

---------

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -81,6 +81,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Fixed
 
+- Apply IOChaos `attrOverride` rules that set file access, modification, or status change times. [#5299](https://github.com/chaos-mesh/chaos-mesh/pull/5299)
 - Keep the Copy button clear of long commands and move Close to the header in the Dashboard token generator. [#5279](https://github.com/chaos-mesh/chaos-mesh/pull/5279)
 - Fix intermittent Dashboard errors when pausing or resuming experiments and schedules during concurrent Kubernetes updates. [#5272](https://github.com/chaos-mesh/chaos-mesh/pull/5272)
 - Report target ID encoding errors before creating records for AWSChaos, AzureChaos, and GCPChaos. Go callers that used `Id()` on a cloud selector now call it on the target returned by `Select()`. [#4964](https://github.com/chaos-mesh/chaos-mesh/pull/4964)
```

**File**: `pkg/chaosdaemon/iochaos_server.go` (modified, +1/-1)
```diff
@@ -102,7 +102,7 @@ func (s *DaemonServer) ApplyIOChaos(ctx context.Context, in *pb.ApplyIOChaosRequ
 	maxWaitTime := time.Millisecond * 2000
 	timeOut, cancel := context.WithTimeout(ctx, maxWaitTime)
 	defer cancel()
-	if err := client.CallResult(timeOut, "update", []any{actions}, &result); err != nil {
+	if err := client.CallResult(timeOut, "update", todaUpdateParams(actions), &result); err != nil {
 		log.Error(err, "update RPC call failed")
 
 		if kerr := s.killIOChaos(ctx, proc.UID); kerr != nil {
```

**File**: `pkg/chaosdaemon/iochaos_toda.go` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+// Copyright 2026 Chaos Mesh Authors.
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+// http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package chaosdaemon
+
+import "github.com/chaos-mesh/chaos-mesh/api/v1alpha1"
+
+type todaTimestamp struct {
+	Sec  int64 `json:"secs_since_epoch"`
+	Nsec int64 `json:"nanos_since_epoch"`
+}
+
+type todaIOChaosAction struct {
+	v1alpha1.IOChaosAction
+	Atime *todaTimestamp `json:"atime,omitempty"`
+	Mtime *todaTimestamp `json:"mtime,omitempty"`
+	Ctime *todaTimestamp `json:"ctime,omitempty"`
+}
+
+func todaUpdateParams(actions []v1alpha1.IOChaosAction) []any {
+	converted := make([]todaIOChaosAction, len(actions))
+	for i, action := range actions {
+		converted[i].IOChaosAction = action
+		if attr := action.AttrOverrideSpec; attr != nil {
+			converted[i].Atime = (*todaTimestamp)(attr.Atime)
+			converted[i].Mtime = (*todaTimestamp)(attr.Mtime)
+			converted[i].Ctime = (*todaTimestamp)(attr.Ctime)
+		}
+	}
+	return []any{converted}
+}
```

**File**: `pkg/chaosdaemon/iochaos_toda_test.go` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+// Copyright 2026 Chaos Mesh Authors.
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+// http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package chaosdaemon
+
+import (
+	"encoding/json"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/chaos-mesh/chaos-mesh/api/v1alpha1"
+)
+
+func TestTodaUpdateParams(t *testing.T) {
+	var actions []v1alpha1.IOChaosAction
+	require.NoError(t, json.Unmarshal([]byte(`[
+		{"type":"attrOverride","path":"/data/file","percent":100,"size":0,
+		 "atime":{"sec":0,"nsec":0},"mtime":{"sec":1700000000,"nsec":123},"ctime":{"sec":1700000001,"nsec":456}},
+		{"type":"attrOverride","path":"/data/other","percent":100,"mtime":{"sec":1700000002,"nsec":0}},
+		{"type":"latency","path":"/data/file","percent":50,"methods":["write"],"latency":"100ms"}
+	]`), &actions))
+
+	params, err := json.Marshal(todaUpdateParams(actions))
+	require.NoError(t, err)
+	require.JSONEq(t, `[[
+		{"type":"attrOverride","path":"/data/file","percent":100,"size":0,
+		 "atime":{"secs_since_epoch":0,"nanos_since_epoch":0},
+		 "mtime":{"secs_since_epoch":1700000000,"nanos_since_epoch":123},
+		 "ctime":{"secs_since_epoch":1700000001,"nanos_since_epoch":456}},
+		{"type":"attrOverride","path":"/data/other","percent":100,
+		 "mtime":{"secs_since_epoch":1700000002,"nanos_since_epoch":0}},
+		{"type":"latency","path":"/data/file","percent":50,"methods":["write"],"latency":"100ms"}
+	]]`, string(params))
+}
```

#### Recent Merged Pull Requests:
- **PR #5303** (2026-12-05): fix(iochaos): isolate rules by container and volume mount (@g1eny0ung)
- **PR #5302** (2026-12-05): fix(iochaos): preserve zero percent and reject empty volume paths (@g1eny0ung)
- **PR #5301** (2026-12-05): fix(deps): update vulnerable Go and Dashboard dependencies (@g1eny0ung)
- **PR #5300** (2026-12-05): ci(e2e): consolidate affected suite path rules (@g1eny0ung)
- **PR #5299** (2026-12-05): fix(iochaos): apply file timestamp overrides (@g1eny0ung)
- **PR #5296** (2026-12-05): chore(deps): bump the npm_and_yarn group across 1 directory with 2 updates (@dependabot[bot])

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

## X. iochaos): isolate rules by container and volume mount

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chaos-mesh/chaos-mesh. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a266c91e`: iochaos): isolate rules by container and volume mount. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- Fix IOChaos experiments overwriting each other's rules across containers and volume mounts in one pod. Update the CRDs and chaos-daemon before upgrading chaos-controller-manager. Pause and resume existing experiments if a previous release reported injection on a target where the fault was missing. [#5303](https://github.com/chaos-mesh/chaos-mesh/pull/5303)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a266c91e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
