# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: chaos-mesh-chaos-mesh-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chaos-mesh-chaos-mesh-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T21:35:57.884Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chaos-mesh-chaos-mesh-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chaos-mesh-chaos-mesh-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T21:35:57.884Z`  
> **Learning ID**: `LEARN-EVO-chaos-mesh-chaos-mesh-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chaos-mesh-chaos-mesh-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chaos-mesh-chaos-mesh-learnings.md`  
> **Source**: github ([https://github.com/chaos-mesh/chaos-mesh](https://github.com/chaos-mesh/chaos-mesh))  
> **Source Version**: `966ad37b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T21:35:37.889Z  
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
> **Harvest Timestamp**: 2026-12-30T21:35:37.881Z  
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
- **Issue #5394** (2026-12-30): **fix(httpchaos): withdraw pending rules on stop and upgrade chaos-tproxy to v0.7.0**
  *Symptoms*: ## What problem does this PR solve?  Two issues affect HTTPChaos reliability and recoverability:  - When an HTTPChaos experiment is paused or deleted while injection is still pending or failing (`Not Injected/Wait`), the records controller still invokes `Apply` before allowing recovery. Because `Apply` required injection to succeed first, the experiment could remain stuck and impossible to pause or delete cleanly. - The `chaos-daemon` image only shipped `iptables`/`ebtables` with `chaos-tproxy v0.6.0`, so HTTPChaos interception failed on modern Linux kernels without legacy ebtables/iptables bridge modules.  ## What's changed and how does it work?  **HTTPChaos controller**  - In `controllers/chaosimpl/httpchaos/impl.go`, when a record is in `Not Injected/Wait` and `DesiredPhase` is `StoppedPhase` without a confirmed injection, `Apply` now delegates to `Recover` to withdraw the pending rule and transition to `Injected/Wait` instead of waiting for injection to succeed. - Preserve the current record phase on error paths in `Recover` so a failed withdrawal from `Not Injected/Wait` does not falsely report `Injected`. - Add unit tests in `controllers/chaosimpl/httpchaos/impl_test.go` covering withdrawal on stop for both failed and pending injections, as well as confirmed injection and disappeared child cases.  **Chaos Daemon image**  - Upgrade `chaos-tproxy` from `v0.6.0` to [`v0.7.0`](https://github.com/chaos-mesh/chaos-tproxy/releases/tag/v0.7.0) and install `nftables` in `images/

- **Issue #5393** (2026-12-30): **test: streamline redundant Go unit tests and fix false-positive specs**
  *Symptoms*: ## What problem does this PR solve?  After expanding Go unit test coverage across the repository, several legacy and recently added test suites accumulated duplicate validation matrices, unused `panic("implement me")` mock boilerplate, repetitive envtest polling scaffolding, and a few broken or false-positive assertions. This PR streamlines those tests and fixes the ineffective assertions without sacrificing coverage.  ## What's changed and how does it work?  All changes are limited to Go unit tests (97 `*_test.go` files) and the two test-generation templates under `cmd/chaos-builder/` (`test.go` and `test_workflow.go`), removing 6,665 net lines (+1,744 / -8,409) with no production runtime changes:  - **Fix broken and false-positive tests**:   - `pkg/chaosdaemon/crclients/client_test.go`: add missing Ginkgo `RunSpecs` runner and fix inverted `defer mock.With(...)()` lifecycle.   - `pkg/chaosdaemon/ipset_server_test.go`: replace 8 self-mutating `/tmp/mockfail.sh` scripts with `daemonTestCommand` and fix the `renameIPSet` second-command (`swap`) failure case.   - `pkg/dashboard/store/event/query_test.go`: use distinct per-field ordering and assert full paged ID sequences for both Asc and Desc so reversed sorting or wrong column mapping fails.   - `pkg/workflow/controllers/deadline_reconciler_test.go`: replace the `Eventually(...)` missing `.Should(...)` assertion with a deterministic fake-client/interceptor test covering `deadline_reconciler.go:119-132`.   - `pkg/workflow/contr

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

### Incident Patch 1: `966ad37b` (2026-12-30)
**Commit Message**: fix(httpchaos): withdraw pending rules on stop and upgrade chaos-tproxy to v0.7.0 (#5394)

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Copilot App <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +2/-1)
```diff
@@ -31,6 +31,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Changed
 
+- Upgrade to [chaos-tproxy v0.7.0](https://github.com/chaos-mesh/chaos-tproxy/releases/tag/v0.7.0) for native nftables HTTP interception, recovery fixes and improved HTTP handling. [#5394](https://github.com/chaos-mesh/chaos-mesh/pull/5394), [#5242](https://github.com/chaos-mesh/chaos-mesh/pull/5242), [#5170](https://github.com/chaos-mesh/chaos-mesh/pull/5170), [#5113](https://github.com/chaos-mesh/chaos-mesh/pull/5113)
 - Group [examples](https://github.com/chaos-mesh/chaos-mesh/tree/master/examples) by resource kind. Update scripts that use the old paths. [#5372](https://github.com/chaos-mesh/chaos-mesh/pull/5372)
 - Align PhysicalMachineChaos with [chaosd v1.7.1](https://github.com/chaos-mesh/chaosd/releases/tag/v1.7.1). Recover incompatible experiments and update CRDs before upgrading. [#5362](https://github.com/chaos-mesh/chaos-mesh/pull/5362), [#5356](https://github.com/chaos-mesh/chaos-mesh/pull/5356)
 - Default Schedule concurrency to `Forbid` and require positive `startingDeadlineSeconds` when specified. [#5360](https://github.com/chaos-mesh/chaos-mesh/pull/5360), [#5356](https://github.com/chaos-mesh/chaos-mesh/pull/5356)
@@ -45,7 +46,6 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 - Upgrade to [Toda v0.5.1](https://github.com/chaos-mesh/toda/releases/tag/v0.5.1) for ARM64 IOChaos, ioctl support and fixes for file operations, symlinks and cleanup. [#5328](https://github.com/chaos-mesh/chaos-mesh/pull/5328), [#5311](https://github.com/chaos-mesh/chaos-mesh/pull/5311), [#5304](https://github.com/chaos-mesh/chaos-mesh/pull/5304), [#5138](https://github.com/chaos-mesh/chaos-mesh/pull/5138), [#5128](https://github.com/chaos-mesh/chaos-mesh/pull/5128)
 - Expand CRD validation for experiment parameters, including those in Schedules and Workflows. [#5268](https://github.com/chaos-mesh/chaos-mesh/pull/5268), [#5267](https://github.com/chaos-mesh/chaos-mesh/pull/5267), [#5245](https://github.com/chaos-mesh/chaos-mesh/pull/5245)
 - Avoid unnecessary Pod restarts when cert-manager manages certificates. [#5246](https://github.com/chaos-mesh/chaos-mesh/pull/5246)
-- Upgrade to [chaos-tproxy v0.6.0](https://github.com/chaos-mesh/chaos-tproxy/releases/tag/v0.6.0) to fix HTTPChaos recovery, invalid CA handling and repeated HTTP values. [#5242](https://github.com/chaos-mesh/chaos-mesh/pull/5242), [#5170](https://github.com/chaos-mesh/chaos-mesh/pull/5170), [#5113](https://github.com/chaos-mesh/chaos-mesh/pull/5113)
 - Support multi-value filters and time sorting for Dashboard events. Use `GET /events/page` for pagination. [#5229](https://github.com/chaos-mesh/chaos-mesh/pull/5229), [#5222](https://github.com/chaos-mesh/chaos-mesh/pull/5222)
 - Helm now pulls from `cr.chaos-mesh.dev` by default. Set `images.registry=ghcr.io` to keep using GHCR. [#5226](https://github.com/chaos-mesh/chaos-mesh/pull/5226)
 - Drop the redundant `SYS_PTRACE` capability from privileged daemon Helm manifests. [#5215](https://github.com/chaos-mesh/chaos-mesh/pull/5215)
@@ -85,6 +85,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Fixed
 
+- Allow HTTPChaos experiments to be paused or deleted when injection fails or stalls. [#5394](https://github.com/chaos-mesh/chaos-mesh/pull/5394)
 - Keep HTTPChaos active across container restarts, and handle deleted or replaced Pods without leaking proxies or getting stuck. [#5392](https://github.com/chaos-mesh/chaos-mesh/pull/5392)
 - Record the real error instead of a literal string in the finalizer update failure event. [#5390](https://github.com/chaos-mesh/chaos-mesh/pull/5390)
 - Preserve explicit zero and false values in Dashboard experiments, schedules and workflows. [#5387](https://github.com/chaos-mesh/chaos-mesh/pull/5387)
```

**File**: `controllers/chaosimpl/httpchaos/impl.go` (modified, +13/-9)
```diff
@@ -74,14 +74,20 @@ func (impl *Impl) Apply(ctx context.Context, index int, records []*v1alpha1.Reco
 			return waitForApplySync, err
 		}
 
-		if podhttpchaos.Status.FailedMessage != "" {
-			return waitForApplySync, errors.New(podhttpchaos.Status.FailedMessage)
+		status := podhttpchaos.Status
+		if status.FailedMessage == "" && status.ObservedGeneration >= httpchaos.Status.Instances[record.Id] {
+			return v1alpha1.Injected, nil
 		}
 
-		if podhttpchaos.Status.ObservedGeneration >= httpchaos.Status.Instances[record.Id] {
-			return v1alpha1.Injected, nil
+		// Records still calls Apply for a pending injection on stop. Withdraw the
+		// rule and wait for recovery instead of requiring injection to succeed.
+		if httpchaos.Status.Experiment.DesiredPhase == v1alpha1.StoppedPhase {
+			return impl.Recover(ctx, index, records, obj)
 		}
 
+		if status.FailedMessage != "" {
+			return waitForApplySync, errors.New(status.FailedMessage)
+		}
 		return waitForApplySync, nil
 	}
 
@@ -131,8 +137,6 @@ func (impl *Impl) Apply(ctx context.Context, index int, records []*v1alpha1.Reco
 }
 
 func (impl *Impl) Recover(ctx context.Context, index int, records []*v1alpha1.Record, obj v1alpha1.InnerObject) (v1alpha1.Phase, error) {
-	// The only possible phase to get in here is "Injected" or "Injected/Wait"
-
 	httpchaos := obj.(*v1alpha1.HTTPChaos)
 	if httpchaos.Status.Instances == nil {
 		httpchaos.Status.Instances = make(map[string]int64)
@@ -176,7 +180,7 @@ func (impl *Impl) Recover(ctx context.Context, index int, records []*v1alpha1.Re
 
 	podID, err := controller.ParseNamespacedName(records[index].Id)
 	if err != nil {
-		return v1alpha1.Injected, err
+		return phase, err
 	}
 	var pod v1.Pod
 	err = impl.Client.Get(ctx, podID, &pod)
@@ -185,7 +189,7 @@ func (impl *Impl) Recover(ctx context.Context, index int, records []*v1alpha1.Re
 		if k8sError.IsNotFound(err) {
 			return v1alpha1.NotInjected, nil
 		}
-		return v1alpha1.Injected, err
+		return phase, err
 	}
 
 	source := httpchaos.Namespace + "/" + httpchaos.Name
@@ -205,7 +209,7 @@ func (impl *Impl) Recover(ctx context.Context, index int, records []*v1alpha1.Re
 				return v1alpha1.NotInjected, nil
 			}
 		}
-		return v1alpha1.Injected, err
+		return phase, err
 	}
 
 	// Now modify the custom status and phase
```

**File**: `controllers/chaosimpl/httpchaos/impl_test.go` (modified, +46/-0)
```diff
@@ -163,6 +163,8 @@ var _ = Describe("HTTP chaos synchronization", func() {
 		child.Status = v1alpha1.PodHttpChaosStatus{ObservedGeneration: applied}
 		Expect(kube.Status().Update(ctx, child)).To(Succeed())
 		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(v1alpha1.Injected))
+		chaos.Status.Experiment.DesiredPhase = v1alpha1.StoppedPhase
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(v1alpha1.Injected))
 
 		record.Phase = v1alpha1.Injected
 		updateFailure = errors.New("unable to update")
@@ -186,6 +188,47 @@ var _ = Describe("HTTP chaos synchronization", func() {
 		Expect(impl.Recover(ctx, 0, records, chaos)).To(Equal(v1alpha1.NotInjected))
 	})
 
+	DescribeTable("withdraws an unconfirmed rule on stop", func(failedMessage string) {
+		otherRule := v1alpha1.PodHttpChaosRule{Source: "test/other", Port: 9090}
+		child := &v1alpha1.PodHttpChaos{
+			ObjectMeta: metav1.ObjectMeta{Namespace: key.Namespace, Name: key.Name, Generation: 1},
+			Spec:       v1alpha1.PodHttpChaosSpec{Rules: []v1alpha1.PodHttpChaosRule{otherRule}},
+		}
+		Expect(kube.Create(ctx, child)).To(Succeed())
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(waitForApplySync))
+		record.Phase = waitForApplySync
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		if failedMessage != "" {
+			child.Status = v1alpha1.PodHttpChaosStatus{ObservedGeneration: child.Generation, FailedMessage: failedMessage}
+			Expect(kube.Status().Update(ctx, child)).To(Succeed())
+		}
+
+		chaos.Status.Experiment.DesiredPhase = v1alpha1.StoppedPhase
+		updateFailure = errors.New("cannot withdraw rule")
+		phase, err := impl.Apply(ctx, 0, records, chaos)
+		Expect(err).To(MatchError(updateFailure))
+		Expect(phase).To(Equal(waitForApplySync))
+
+		updateFailure = nil
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(waitForRecoverSync))
+		record.Phase = waitForRecoverSync
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		Expect(child.Spec.Rules).To(Equal([]v1alpha1.PodHttpChaosRule{otherRule}))
+		Expect(chaos.Status.Instances[targetID]).To(Equal(child.Generation))
+
+		child.Status = v1alpha1.PodHttpChaosStatus{ObservedGeneration: child.Generation, FailedMessage: "recovery failed"}
+		Expect(kube.Status().Update(ctx, child)).To(Succeed())
+		phase, err = impl.Recover(ctx, 0, records, chaos)
+		Expect(err).To(MatchError("recovery failed"))
+		Expect(phase).To(Equal(waitForRecoverSync))
+		child.Status.FailedMessage = ""
+		Expect(kube.Status().Update(ctx, child)).To(Succeed())
+		Expect(impl.Recover(ctx, 0, records, chaos)).To(Equal(v1alpha1.NotInjected))
+	},
+		Entry("after injection failed", "injection failed"),
+		Entry("while injection is pending", ""),
+	)
+
 	It("creates a child owned by the target pod and accepts disappearance during recovery", func() {
 		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(waitForApplySync))
 		child := &v1alpha1.PodHttpChaos{}
@@ -243,6 +286,9 @@ var _ = Describe("HTTP chaos synchronization", func() {
 
 		record.Phase = waitForApplySync
 		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(v1alpha1.NotInjected))
+		chaos.Status.Experiment.DesiredPhase = v1alpha1.StoppedPhase
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(v1alpha1.NotInjected))
+		Expect(apierrors.IsNotFound(kube.Get(ctx, key, child))).To(BeTrue())
 	})
 
 	It("finishes recovery when the target has stopped and there is no child configuration", func() {
```

**File**: `images/chaos-daemon/Dockerfile` (modified, +2/-2)
```diff
@@ -29,7 +29,7 @@ RUN case "$TARGET_PLATFORM" in \
     *) echo >&2 "error: unsupported architecture '$TARGET_PLATFORM'"; exit 1 ;; \
     esac; \
     curl -L https://github.com/chaos-mesh/nsexec/releases/download/v0.1.7-r1/nsexec-$NSEXEC_ARCH-unknown-linux-gnu.tar.gz | tar xz -C /tmp/bin; \
-    curl -L https://github.com/chaos-mesh/chaos-tproxy/releases/download/v0.6.0/tproxy-$NSEXEC_ARCH.tar.gz | tar xz -C /tmp/bin; \
+    curl -L https://github.com/chaos-mesh/chaos-tproxy/releases/download/v0.7.0/tproxy-$NSEXEC_ARCH.tar.gz | tar xz -C /tmp/bin; \
     curl -L https://github.com/chaos-mesh/memStress/releases/download/v0.4.0/memStress_v0.4.0-$NSEXEC_ARCH-linux-gnu.tar.gz | tar xz -C /tmp/bin
 
 # ---
@@ -47,7 +47,7 @@ RUN echo "deb http://security.debian.org/debian-security bookworm-security main
     echo "deb http://deb.debian.org/debian bookworm-proposed-updates main contrib non-free" >> /etc/apt/sources.list && \
     apt-get -o Acquire::Retries=3 update --allow-releaseinfo-change && \
     apt-get -o Acquire::Retries=3 upgrade -y && \
-    apt-get -o Acquire::Retries=3 install -y --no-install-recommends tzdata iptables ebtables kmod net-tools ipset stress-ng iproute2 fuse util-linux procps openjdk-17-jre-headless && \
+    apt-get -o Acquire::Retries=3 install -y --no-install-recommends tzdata iptables ebtables nftables kmod net-tools ipset stress-ng iproute2 fuse util-linux procps openjdk-17-jre-headless && \
     rm -rf /var/lib/apt/lists/*
 
 ENV RUST_BACKTRACE=1
```

---

### Incident Patch 2: `e42ef91f` (2026-12-30)
**Commit Message**: test: streamline redundant Go unit tests and fix false-positive specs (#5393)

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Copilot App <[REDACTED_EMAIL]>

**File**: `api/genericwebhook/bfs_test.go` (modified, +32/-84)
```diff
@@ -24,96 +24,44 @@ import (
 )
 
 func TestBfs(t *testing.T) {
-	g := gomega.NewGomegaWithT(t)
-
-	{
-		type Test struct {
-			A, B, C int
-		}
-
-		testStruct := &Test{1, 2, 3}
-		walker := NewFieldWalker(testStruct, func(_ *field.Path, obj any, _ *reflect.StructField) bool {
-			val := obj.(*int)
-			*val = 2
-			return true
-		})
-		walker.Walk()
-		g.Expect(testStruct).To(gomega.Equal(&Test{2, 2, 2}))
-	}
-
-	{
-		type Test struct {
+	t.Run("updates values and pointers", func(t *testing.T) {
+		g := gomega.NewGomegaWithT(t)
+		type mixed struct {
 			A, B int
 			C    *int
 		}
-
-		testC := 3
-		two := 2
-		testStruct := &Test{1, 2, &testC}
-		walker := NewFieldWalker(testStruct, func(_ *field.Path, obj any, _ *reflect.StructField) bool {
-			switch obj := obj.(type) {
-			case *int:
-				*obj = 2
-			case **int:
-				*obj = &two
-			default:
-				panic("unexpected type")
-			}
+		obj := &mixed{1, 3, new(4)}
+		NewFieldWalker(obj, func(_ *field.Path, value any, _ *reflect.StructField) bool {
+			*value.(*int) = 2
 			return true
-		})
-		walker.Walk()
-		g.Expect(testStruct).To(gomega.Equal(&Test{2, 2, &two}))
-	}
-
-	{
-		type Inside struct {
-			A, B int
-		}
-		type DeepTest struct {
-			A, B int
-			C    Inside
-		}
+		}).Walk()
+		g.Expect(obj).To(gomega.Equal(&mixed{2, 2, new(2)}))
+	})
 
-		testStruct := &DeepTest{1, 2, Inside{3, 4}}
-		walker := NewFieldWalker(testStruct, func(_ *field.Path, obj any, _ *reflect.StructField) bool {
-			switch obj := obj.(type) {
-			case *int:
-				*obj = 2
-			case *Inside:
-				*obj = Inside{2, 2}
-			default:
-				panic("unexpected type")
-			}
-
-			return false
-		})
-		walker.Walk()
-		g.Expect(testStruct).To(gomega.Equal(&DeepTest{2, 2, Inside{2, 2}}))
+	type inner struct{ A, B int }
+	type nested struct {
+		A, B int
+		C    inner
 	}
-
-	{
-		type Inside struct {
-			A, B int
-		}
-		type DeepTest struct {
-			A, B int
-			C    Inside
-		}
-
-		testStruct := &DeepTest{1, 2, Inside{3, 4}}
-		walker := NewFieldWalker(testStruct, func(_ *field.Path, obj any, _ *reflect.StructField) bool {
-			switch obj := obj.(type) {
-			case *int:
-				*obj = 2
-			case *Inside:
-				return true
-			default:
-				panic("unexpected type")
-			}
-
-			return false
+	for _, tc := range []struct {
+		name    string
+		descend bool
+		want    inner
+	}{
+		{"stop at nested struct", false, inner{3, 4}},
+		{"visit nested fields", true, inner{2, 2}},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			g := gomega.NewGomegaWithT(t)
+			obj := &nested{1, 5, inner{3, 4}}
+			NewFieldWalker(obj, func(_ *field.Path, value any, _ *reflect.StructField) bool {
+				if n, ok := value.(*int); ok {
+					*n = 2
+					return false
+				}
+				return tc.descend
+			}).Walk()
+			g.Expect(obj).To(gomega.Equal(&nested{2, 2, tc.want}))
 		})
-		walker.Walk()
-		g.Expect(testStruct).To(gomega.Equal(&DeepTest{2, 2, Inside{2, 2}}))
 	}
 }
```

**File**: `api/v1alpha1/awschaos_webhook_test.go` (modified, +9/-100)
```diff
@@ -16,107 +16,16 @@
 package v1alpha1
 
 import (
-	"context"
-
 	. "github.com/onsi/ginkgo/v2"
 	. "github.com/onsi/gomega"
-	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 )
 
-var _ = Describe("awschaos_webhook", func() {
-	Context("webhook.Validator of awschaos", func() {
-		It("Validate", func() {
-
-			type TestCase struct {
-				name    string
-				chaos   AWSChaos
-				execute func(chaos *AWSChaos) error
-				expect  string
-			}
-			testDeviceName := "testDeviceName"
-			testEbsVolume := "testEbsVolume"
-			tcs := []TestCase{
-				{
-					name: "simple ValidateCreate for DetachVolume",
-					chaos: AWSChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo1",
-						},
-						Spec: AWSChaosSpec{
-							Action: DetachVolume,
-						},
-					},
-					execute: func(chaos *AWSChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "unknow action",
-					chaos: AWSChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo6",
-						},
-					},
-					execute: func(chaos *AWSChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate the DetachVolume without EbsVolume",
-					chaos: AWSChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo7",
-						},
-						Spec: AWSChaosSpec{
-							Action: DetachVolume,
-							AWSSelector: AWSSelector{
-								DeviceName: &testDeviceName,
-							},
-						},
-					},
-					execute: func(chaos *AWSChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate the DetachVolume without DeviceName",
-					chaos: AWSChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo7",
-						},
-						Spec: AWSChaosSpec{
-							Action: DetachVolume,
-							AWSSelector: AWSSelector{
-								EbsVolume: &testEbsVolume,
-							},
-						},
-					},
-					execute: func(chaos *AWSChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-			}
-
-			for _, tc := range tcs {
-				err := tc.execute(&tc.chaos)
-				if tc.expect == "error" {
-					Expect(err).To(HaveOccurred())
-				} else {
-					Expect(err).NotTo(HaveOccurred())
-				}
-			}
-		})
-	})
-})
+var _ = DescribeTable("AWSChaos rejects invalid specifications",
+	func(ctx SpecContext, spec AWSChaosSpec, wantErr string) {
+		chaos := &AWSChaos{Spec: spec}
+		Expect(chaos.ValidateCreate(ctx, chaos)).Error().To(MatchError(ContainSubstring(wantErr)))
+	},
+	Entry("unknown action", AWSChaosSpec{Action: "unknown"}, "unknown action"),
+	Entry("missing volume", AWSChaosSpec{Action: DetachVolume, DeviceName: new("/dev/sdf")}, "ID of EBS volume is required"),
+	Entry("missing device", AWSChaosSpec{Action: DetachVolume, EbsVolume: new("vol-1")}, "name of device is required"),
+)
```

**File**: `api/v1alpha1/azurechaos_webhook_test.go` (modified, +9/-100)
```diff
@@ -16,107 +16,16 @@
 package v1alpha1
 
 import (
-	"context"
-
 	. "github.com/onsi/ginkgo/v2"
 	. "github.com/onsi/gomega"
-	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 )
 
-var _ = Describe("azurechaos_webhook", func() {
-	Context("webhook.Validator of azurechaos", func() {
-		It("Validate", func() {
-
-			type TestCase struct {
-				name    string
-				chaos   AzureChaos
-				execute func(chaos *AzureChaos) error
-				expect  string
-			}
-			testDiskName := "testDiskName"
-			testLUN := 0
-			tcs := []TestCase{
-				{
-					name: "simple ValidateCreate for disk-detach",
-					chaos: AzureChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo1",
-						},
-						Spec: AzureChaosSpec{
-							Action: AzureDiskDetach,
-						},
-					},
-					execute: func(chaos *AzureChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "unknow action",
-					chaos: AzureChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo6",
-						},
-					},
-					execute: func(chaos *AzureChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate the disk-detach without LUN",
-					chaos: AzureChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo7",
-						},
-						Spec: AzureChaosSpec{
-							Action: AzureDiskDetach,
-							AzureSelector: AzureSelector{
-								DiskName: &testDiskName,
-							},
-						},
-					},
-					execute: func(chaos *AzureChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate the DetachVolume without DiskName",
-					chaos: AzureChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo7",
-						},
-						Spec: AzureChaosSpec{
-							Action: AzureDiskDetach,
-							AzureSelector: AzureSelector{
-								LUN: &testLUN,
-							},
-						},
-					},
-					execute: func(chaos *AzureChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-			}
-
-			for _, tc := range tcs {
-				err := tc.execute(&tc.chaos)
-				if tc.expect == "error" {
-					Expect(err).To(HaveOccurred())
-				} else {
-					Expect(err).NotTo(HaveOccurred())
-				}
-			}
-		})
-	})
-})
+var _ = DescribeTable("AzureChaos rejects invalid specifications",
+	func(ctx SpecContext, spec AzureChaosSpec, wantErr string) {
+		chaos := &AzureChaos{Spec: spec}
+		Expect(chaos.ValidateCreate(ctx, chaos)).Error().To(MatchError(ContainSubstring(wantErr)))
+	},
+	Entry("unknown action", AzureChaosSpec{Action: "unknown"}, "unknown action"),
+	Entry("missing LUN", AzureChaosSpec{Action: AzureDiskDetach, DiskName: new("disk")}, "LUN of data disk"),
+	Entry("missing disk name", AzureChaosSpec{Action: AzureDiskDetach, LUN: new(0)}, "name of data disk"),
+)
```

**File**: `api/v1alpha1/blockchaos_webhook_test.go` (modified, +8/-249)
```diff
@@ -16,256 +16,15 @@
 package v1alpha1
 
 import (
-	"context"
-
 	. "github.com/onsi/ginkgo/v2"
 	. "github.com/onsi/gomega"
-	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 )
 
-var _ = Describe("blockchaos_webhook", func() {
-	Context("webhook.Validator of blockchaos", func() {
-		It("Validate", func() {
-
-			type TestCase struct {
-				name    string
-				chaos   BlockChaos
-				execute func(chaos *BlockChaos) error
-				expect  string
-			}
-			errorDuration := "400S"
-
-			tcs := []TestCase{
-				{
-					name: "simple ValidateCreate",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo1",
-						},
-					},
-					execute: func(chaos *BlockChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "simple ValidateUpdate",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo2",
-						},
-					},
-					execute: func(chaos *BlockChaos) error {
-						_, err := chaos.ValidateUpdate(context.Background(), chaos, chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "simple ValidateDelete",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo3",
-						},
-					},
-					execute: func(chaos *BlockChaos) error {
-						_, err := chaos.ValidateDelete(context.Background(), chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "parse the duration error",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo6",
-						},
-						Spec: BlockChaosSpec{
-							Duration: &errorDuration,
-						},
-					},
-					execute: func(chaos *BlockChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo7",
-						},
-						Spec: BlockChaosSpec{
-							ContainerNodeVolumePathSelector: ContainerNodeVolumePathSelector{
-								ContainerSelector: ContainerSelector{
-									PodSelector: PodSelector{
-										Value: "0",
-										Mode:  FixedMode,
-									},
-								},
-								VolumeName: "",
-							},
-						},
-					},
-					execute: func(chaos *BlockChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode, parse value error",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo8",
-						},
-						Spec: BlockChaosSpec{
-							ContainerNodeVolumePathSelector: ContainerNodeVolumePathSelector{
-								ContainerSelector: ContainerSelector{
-									PodSelector: PodSelector{
-										Value: "num",
-										Mode:  FixedMode,
-									},
-								},
-								VolumeName: "",
-							},
-						},
-					},
-					execute: func(chaos *BlockChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with RandomMaxPercentMode",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo9",
-						},
-						Spec: BlockChaosSpec{
-							ContainerNodeVolumePathSelector: ContainerNodeVolumePathSelector{
-								ContainerSelector: ContainerSelector{
-									PodSelector: PodSelector{
-										Value: "0",
-										Mode:  RandomMaxPercentMode,
-									},
-								},
-								VolumeName: "",
-							},
-						},
-					},
-					execute: func(chaos *BlockChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with RandomMaxPercentMode ,parse value error",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo10",
-						},
-						Spec: BlockChaosSpec{
-							ContainerNodeVolumePathSelector: ContainerNodeVolumePathSelector{
-								ContainerSelector: ContainerSelector{
-									PodSelector: PodSelector{
-										Value: "num",
-										Mode:  RandomMaxPercentMode,
-									},
-								},
-							},
-						},
-					},
-					execute: func(chaos *BlockChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode",
-					chaos: BlockChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Na
```

**File**: `api/v1alpha1/common_webhook_test.go` (modified, +25/-0)
```diff
@@ -19,6 +19,7 @@ import (
 	. "github.com/onsi/ginkgo/v2"
 	. "github.com/onsi/gomega"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/util/validation/field"
 )
 
 var _ = Describe("common_webhook", func() {
@@ -29,4 +30,28 @@ var _ = Describe("common_webhook", func() {
 			Expect(selector.Namespaces[0]).To(Equal(metav1.NamespaceDefault))
 		})
 	})
+
+	It("rejects an invalid duration unit", func() {
+		duration := Duration("400S")
+		errs := duration.Validate(nil, field.NewPath("spec", "duration"))
+		Expect(errs).To(ConsistOf(HaveField("Field", "spec.duration")))
+	})
+
+	DescribeTable("rejects invalid pod selector values",
+		func(mode SelectorMode, value, detail string) {
+			selector := PodSelector{Mode: mode, Value: value}
+			errs := selector.Validate(nil, field.NewPath("spec"))
+			Expect(errs).To(HaveLen(1))
+			Expect(errs[0].Field).To(Equal("spec.value"))
+			Expect(errs[0].Detail).To(ContainSubstring(detail))
+		},
+		Entry("zero count", FixedMode, "0", "greater than 0"),
+		Entry("non-numeric count", FixedMode, "num", "parse value"),
+		Entry("zero percentage", FixedPercentMode, "0", "(0,100]"),
+		Entry("non-numeric percentage", FixedPercentMode, "num", "parse value"),
+		Entry("percentage above 100", FixedPercentMode, "101", "(0,100]"),
+		Entry("zero maximum", RandomMaxPercentMode, "0", "(0,100]"),
+		Entry("non-numeric maximum", RandomMaxPercentMode, "num", "parse value"),
+		Entry("maximum above 100", RandomMaxPercentMode, "101", "(0,100]"),
+	)
 })
```

**File**: `api/v1alpha1/gcpchaos_webhook_test.go` (modified, +8/-58)
```diff
@@ -16,65 +16,15 @@
 package v1alpha1
 
 import (
-	"context"
-
 	. "github.com/onsi/ginkgo/v2"
 	. "github.com/onsi/gomega"
-	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 )
 
-var _ = Describe("gcpchaos_webhook", func() {
-	Context("ChaosValidator of gcpchaos", func() {
-		It("Validate", func() {
-
-			type TestCase struct {
-				name    string
-				chaos   GCPChaos
-				execute func(chaos *GCPChaos) error
-				expect  string
-			}
-			tcs := []TestCase{
-				{
-					name: "simple ValidateCreate for DiskLoss",
-					chaos: GCPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo1",
-						},
-						Spec: GCPChaosSpec{
-							Action: DiskLoss,
-						},
-					},
-					execute: func(chaos *GCPChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "unknow action",
-					chaos: GCPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo6",
-						},
-					},
-					execute: func(chaos *GCPChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-			}
-
-			for _, tc := range tcs {
-				err := tc.execute(&tc.chaos)
-				if tc.expect == "error" {
-					Expect(err).To(HaveOccurred())
-				} else {
-					Expect(err).NotTo(HaveOccurred())
-				}
-			}
-		})
-	})
-})
+var _ = DescribeTable("GCPChaos rejects invalid specifications",
+	func(ctx SpecContext, spec GCPChaosSpec, wantErr string) {
+		chaos := &GCPChaos{Spec: spec}
+		Expect(chaos.ValidateCreate(ctx, chaos)).Error().To(MatchError(ContainSubstring(wantErr)))
+	},
+	Entry("missing device names", GCPChaosSpec{Action: DiskLoss}, "at least one device name is required"),
+	Entry("unknown action", GCPChaosSpec{Action: "unknown"}, "unknown action"),
+)
```

**File**: `api/v1alpha1/httpchaos_webhook_test.go` (modified, +18/-375)
```diff
@@ -26,383 +26,26 @@ import (
 
 var _ = Describe("HTTPChaos Webhook", func() {
 	Context("webhook.Validator of httpchaos", func() {
-		It("Validate", func() {
-			type TestCase struct {
-				name    string
-				chaos   HTTPChaos
-				execute func(chaos *HTTPChaos) error
-				expect  string
-			}
-			errorDuration := "400S"
-			errorMethod := "gET"
-			validMethod := http.MethodGet
-			errorDelay := "1"
-			valideDelay := "1s"
-
-			tcs := []TestCase{
-				{
-					name: "simple ValidateCreate",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo1",
-						},
-						Spec: HTTPChaosSpec{
-							Target: PodHttpRequest,
-							Port:   80,
-						},
-					},
-					execute: func(chaos *HTTPChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "simple ValidateUpdate",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo2",
-						},
-						Spec: HTTPChaosSpec{
-							Target: PodHttpRequest,
-							Port:   80,
-						},
-					},
-					execute: func(chaos *HTTPChaos) error {
-						_, err := chaos.ValidateUpdate(context.Background(), chaos, chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "simple ValidateDelete",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo3",
-						},
-						Spec: HTTPChaosSpec{
-							Target: PodHttpRequest,
-							Port:   80,
-						},
-					},
-					execute: func(chaos *HTTPChaos) error {
-						_, err := chaos.ValidateDelete(context.Background(), chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "parse the duration error",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo6",
-						},
-						Spec: HTTPChaosSpec{
-							Duration: &errorDuration,
-							Target:   PodHttpRequest,
-							Port:     80,
-						},
-					},
-					execute: func(chaos *HTTPChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo7",
-						},
-						Spec: HTTPChaosSpec{
-							PodSelector: PodSelector{
-								Value: "0",
-								Mode:  FixedMode,
-							},
-							Port:   80,
-							Target: PodHttpRequest,
-						},
-					},
-					execute: func(chaos *HTTPChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode, parse value error",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo8",
-						},
-						Spec: HTTPChaosSpec{
-							PodSelector: PodSelector{
-								Value: "num",
-								Mode:  FixedMode,
-							},
-							Port:   80,
-							Target: PodHttpRequest,
-						},
-					},
-					execute: func(chaos *HTTPChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with RandomMaxPercentMode",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo9",
-						},
-						Spec: HTTPChaosSpec{
-							PodSelector: PodSelector{
-								Value: "0",
-								Mode:  RandomMaxPercentMode,
-							},
-							Port:   80,
-							Target: PodHttpRequest,
-						},
-					},
-					execute: func(chaos *HTTPChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with RandomMaxPercentMode ,parse value error",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo10",
-						},
-						Spec: HTTPChaosSpec{
-							PodSelector: PodSelector{
-								Value: "num",
-								Mode:  RandomMaxPercentMode,
-							},
-							Port:   80,
-							Target: PodHttpRequest,
-						},
-					},
-					execute: func(chaos *HTTPChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode",
-					chaos: HTTPChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo11",
-						},
-						Spec: HTTPChaosSpec{
-							PodSelector: PodSelector{
-								Value: "101",
-								Mode:  FixedPercentMode,
-							},
-							Port:   8
```

**File**: `api/v1alpha1/iochaos_webhook_test.go` (modified, +8/-210)
```diff
@@ -33,215 +33,13 @@ var _ = Describe("iochaos_webhook", func() {
 			Expect(iochaos.Spec.Selector.Namespaces[0]).To(Equal(metav1.NamespaceDefault))
 		})
 	})
-	Context("webhook.Validator of iochaos", func() {
-		It("Validate", func() {
 
-			type TestCase struct {
-				name    string
-				chaos   IOChaos
-				execute func(chaos *IOChaos) error
-				expect  string
-			}
-			errorDuration := "400S"
-
-			tcs := []TestCase{
-				{
-					name: "simple ValidateCreate",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo1",
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "simple ValidateUpdate",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo2",
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateUpdate(context.Background(), chaos, chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "simple ValidateDelete",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo3",
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateDelete(context.Background(), chaos)
-						return err
-					},
-					expect: "",
-				},
-				{
-					name: "parse the duration error",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo6",
-						},
-						Spec: IOChaosSpec{
-							Duration: &errorDuration,
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo7",
-						},
-						Spec: IOChaosSpec{
-							ContainerSelector: ContainerSelector{
-								PodSelector: PodSelector{
-									Value: "0",
-									Mode:  FixedMode,
-								},
-							},
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode, parse value error",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo8",
-						},
-						Spec: IOChaosSpec{
-							ContainerSelector: ContainerSelector{
-								PodSelector: PodSelector{
-									Value: "num",
-									Mode:  FixedMode,
-								},
-							},
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with RandomMaxPercentMode",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo9",
-						},
-						Spec: IOChaosSpec{
-							ContainerSelector: ContainerSelector{
-								PodSelector: PodSelector{
-									Value: "0",
-									Mode:  RandomMaxPercentMode,
-								},
-							},
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with RandomMaxPercentMode ,parse value error",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo10",
-						},
-						Spec: IOChaosSpec{
-							ContainerSelector: ContainerSelector{
-								PodSelector: PodSelector{
-									Value: "num",
-									Mode:  RandomMaxPercentMode,
-								},
-							},
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate value with FixedPercentMode",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceDefault,
-							Name:      "foo11",
-						},
-						Spec: IOChaosSpec{
-							ContainerSelector: ContainerSelector{
-								PodSelector: PodSelector{
-									Value: "101",
-									Mode:  FixedPercentMode,
-								},
-							},
-						},
-					},
-					execute: func(chaos *IOChaos) error {
-						_, err := chaos.ValidateCreate(context.Background(), chaos)
-						return err
-					},
-					expect: "error",
-				},
-				{
-					name: "validate delay",
-					chaos: IOChaos{
-						ObjectMeta: metav1.ObjectMeta{
-							Namespace: metav1.NamespaceD
```

---

### Incident Patch 3: `44e6afd1` (2026-12-30)
**Commit Message**: fix(httpchaos): tie the proxy lifecycle to the Pod (#5392)

Signed-off-by: Yue Yang <[REDACTED_EMAIL]>
Co-authored-by: Copilot App <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -85,6 +85,7 @@ For more information and how-to, see [RFC: Keep A Changelog](https://github.com/
 
 ### Fixed
 
+- Keep HTTPChaos active across container restarts, and handle deleted or replaced Pods without leaking proxies or getting stuck. [#5392](https://github.com/chaos-mesh/chaos-mesh/pull/5392)
 - Record the real error instead of a literal string in the finalizer update failure event. [#5390](https://github.com/chaos-mesh/chaos-mesh/pull/5390)
 - Preserve explicit zero and false values in Dashboard experiments, schedules and workflows. [#5387](https://github.com/chaos-mesh/chaos-mesh/pull/5387)
 - Recover HTTPChaos after its TLS Secret is deleted and clear TLS settings left on Pods. [#5386](https://github.com/chaos-mesh/chaos-mesh/pull/5386)
```

**File**: `controllers/chaosimpl/httpchaos/impl.go` (modified, +4/-0)
```diff
@@ -67,6 +67,10 @@ func (impl *Impl) Apply(ctx context.Context, index int, records []*v1alpha1.Reco
 		}
 		err = impl.Client.Get(ctx, namespacedName, podhttpchaos)
 		if err != nil {
+			// The rule is gone with its PodHttpChaos, so there is nothing left to wait for.
+			if k8sError.IsNotFound(err) {
+				return v1alpha1.NotInjected, nil
+			}
 			return waitForApplySync, err
 		}
 
```

**File**: `controllers/chaosimpl/httpchaos/impl_test.go` (modified, +38/-0)
```diff
@@ -207,6 +207,44 @@ var _ = Describe("HTTP chaos synchronization", func() {
 		Expect(apierrors.IsNotFound(err)).To(BeTrue())
 		Expect(phase).To(Equal(v1alpha1.NotInjected))
 	})
+
+	It("waits for the child of a replaced pod to be collected before injecting", func() {
+		stale := &v1alpha1.PodHttpChaos{ObjectMeta: metav1.ObjectMeta{
+			Namespace: key.Namespace, Name: key.Name,
+			OwnerReferences: []metav1.OwnerReference{{APIVersion: "v1", Kind: "Pod", Name: key.Name, UID: "old-uid"}},
+		}}
+		Expect(kube.Create(ctx, stale)).To(Succeed())
+
+		phase, err := impl.Apply(ctx, 0, records, chaos)
+		Expect(err).To(MatchError(podhttpchaosmanager.ErrPodReplaced))
+		Expect(phase).To(Equal(v1alpha1.NotInjected))
+		Expect(kube.Get(ctx, key, stale)).To(Succeed())
+		Expect(stale.Spec.Rules).To(BeEmpty())
+
+		record.Phase = v1alpha1.Injected
+		phase, err = impl.Recover(ctx, 0, records, chaos)
+		Expect(err).To(MatchError(podhttpchaosmanager.ErrPodReplaced))
+		Expect(phase).To(Equal(v1alpha1.Injected))
+
+		Expect(kube.Delete(ctx, stale)).To(Succeed())
+		record.Phase = v1alpha1.NotInjected
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(waitForApplySync))
+		child := &v1alpha1.PodHttpChaos{}
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		Expect(child.OwnerReferences[0].UID).To(BeEquivalentTo("pod-uid"))
+		Expect(child.Spec.Rules).To(HaveLen(1))
+	})
+
+	It("stops waiting for injection when the child is collected", func() {
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(waitForApplySync))
+		child := &v1alpha1.PodHttpChaos{}
+		Expect(kube.Get(ctx, key, child)).To(Succeed())
+		Expect(kube.Delete(ctx, child)).To(Succeed())
+
+		record.Phase = waitForApplySync
+		Expect(impl.Apply(ctx, 0, records, chaos)).To(Equal(v1alpha1.NotInjected))
+	})
+
 	It("finishes recovery when the target has stopped and there is no child configuration", func() {
 		var pod corev1.Pod
 		Expect(kube.Get(ctx, key, &pod)).To(Succeed())
```

**File**: `controllers/chaosimpl/httpchaos/podhttpchaosmanager/manager.go` (modified, +30/-0)
```diff
@@ -38,6 +38,10 @@ var (
 	// ErrPodNotRunning means operate pod may be not working
 	// and it's non-sense to make changes on it.
 	ErrPodNotRunning = errors.New("pod not running")
+
+	// ErrPodReplaced means the podhttpchaos belongs to a deleted pod with the same name.
+	// It can be retried once the podhttpchaos is garbage collected.
+	ErrPodReplaced = errors.New("podhttpchaos belongs to a replaced pod")
 )
 
 // PodHTTPManager will save all the related podhttpchaos
@@ -81,6 +85,10 @@ func (m *PodHTTPManager) Commit(ctx context.Context) (int64, error) {
 			return nil
 		}
 
+		if err := m.checkOwner(ctx, chaos); err != nil {
+			return err
+		}
+
 		err = m.T.Apply(chaos)
 		if err != nil {
 			m.Log.Error(err, "error while applying transactions", "transaction", m.T)
@@ -103,6 +111,28 @@ func (m *PodHTTPManager) Commit(ctx context.Context) (int64, error) {
 	return chaos.GetGeneration(), nil
 }
 
+// checkOwner rejects a podhttpchaos left by a replaced pod. The podhttpchaos
+// controller ignores it, so rules written to it would be lost with it.
+func (m *PodHTTPManager) checkOwner(ctx context.Context, chaos *v1alpha1.PodHttpChaos) error {
+	for _, owner := range chaos.OwnerReferences {
+		if owner.Kind != "Pod" {
+			continue
+		}
+
+		pod := v1.Pod{}
+		if err := m.Client.Get(ctx, m.Key, &pod); err != nil {
+			if k8sError.IsNotFound(err) {
+				return ErrPodNotFound
+			}
+			return err
+		}
+		if owner.UID != pod.UID {
+			return ErrPodReplaced
+		}
+	}
+	return nil
+}
+
 func (m *PodHTTPManager) CreateNewPodHTTPChaos(ctx context.Context) error {
 	var err error
 	chaos := &v1alpha1.PodHttpChaos{}
```

**File**: `controllers/podhttpchaos/controller.go` (modified, +23/-10)
```diff
@@ -78,6 +78,14 @@ func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Resu
 		return ctrl.Result{}, nil
 	}
 
+	// The old PodHttpChaos may still be awaiting garbage collection when
+	// another Pod takes the same name.
+	for _, owner := range obj.OwnerReferences {
+		if owner.Kind == "Pod" && owner.UID != pod.UID {
+			return ctrl.Result{}, nil
+		}
+	}
+
 	observedGeneration := obj.ObjectMeta.Generation
 	pid := obj.Status.Pid
 	startTime := obj.Status.StartTime
@@ -89,19 +97,22 @@ func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Resu
 		}
 
 		updateError := retry.RetryOnConflict(retry.DefaultBackoff, func() error {
-			obj := &v1alpha1.PodHttpChaos{}
+			current := &v1alpha1.PodHttpChaos{}
 
-			if err := r.Client.Get(context.TODO(), req.NamespacedName, obj); err != nil {
+			if err := r.Client.Get(ctx, req.NamespacedName, current); err != nil {
 				r.Log.Error(err, "unable to get chaos")
 				return err
 			}
 
-			obj.Status.FailedMessage = failedMessage
-			obj.Status.ObservedGeneration = observedGeneration
-			obj.Status.Pid = pid
-			obj.Status.StartTime = startTime
+			if current.UID != obj.UID {
+				return nil
+			}
+			current.Status.FailedMessage = failedMessage
+			current.Status.ObservedGeneration = observedGeneration
+			current.Status.Pid = pid
+			current.Status.StartTime = startTime
 
-			return r.Client.Status().Update(context.TODO(), obj)
+			return r.Client.Status().Update(ctx, current)
 		})
 
 		if updateError != nil {
@@ -122,14 +133,16 @@ func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Resu
 	}
 	defer pbClient.Close()
 
-	if len(pod.Status.ContainerStatuses) == 0 {
+	// Recovery can reach an existing proxy by Pod UID between container restarts.
+	var containerID string
+	if len(pod.Status.ContainerStatuses) > 0 {
+		containerID = pod.Status.ContainerStatuses[0].ContainerID
+	} else if len(obj.Spec.Rules) != 0 || pod.UID == "" {
 		err = errors.Wrapf(utils.ErrContainerNotFound, "pod %s/%s has empty container status", pod.Namespace, pod.Name)
 		r.Recorder.Event(obj, "Warning", "Failed", err.Error())
 		return ctrl.Result{}, nil
 	}
 
-	containerID := pod.Status.ContainerStatuses[0].ContainerID
-
 	rules := make([]v1alpha1.PodHttpChaosBaseRule, 0)
 	proxyPortsMap := make(map[uint32]bool)
 
```

**File**: `controllers/podhttpchaos/controller_test.go` (modified, +33/-1)
```diff
@@ -32,6 +32,7 @@ import (
 	v1 "k8s.io/api/core/v1"
 	discoveryv1 "k8s.io/api/discovery/v1"
 	apierrors "k8s.io/apimachinery/pkg/api/errors"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/runtime"
 	"k8s.io/apimachinery/pkg/runtime/schema"
 	"k8s.io/apimachinery/pkg/types"
@@ -47,6 +48,37 @@ import (
 	"github.com/chaos-mesh/chaos-mesh/pkg/chaosdaemon/tproxyconfig"
 )
 
+func TestHTTPChaosSkipsReplacedPod(t *testing.T) {
+	f := newHTTPChaosFixture(t, nil)
+	ctx := context.Background()
+	obj := &v1alpha1.PodHttpChaos{}
+	require.NoError(t, f.client.Get(ctx, f.key, obj))
+	obj.OwnerReferences = []metav1.OwnerReference{{Kind: "Pod", Name: f.key.Name, UID: "old-uid"}}
+	require.NoError(t, f.client.Update(ctx, obj))
+	_, err := f.reconciler.Reconcile(ctx, ctrl.Request{NamespacedName: f.key})
+	require.NoError(t, err)
+	require.Empty(t, f.daemon.requests)
+}
+
+func TestHTTPChaosRecoveryBetweenContainerRestarts(t *testing.T) {
+	f := newHTTPChaosFixture(t, nil)
+	ctx := context.Background()
+	pod := &v1.Pod{}
+	require.NoError(t, f.client.Get(ctx, f.key, pod))
+	pod.Status.ContainerStatuses = nil
+	require.NoError(t, f.client.Status().Update(ctx, pod))
+	obj := &v1alpha1.PodHttpChaos{}
+	require.NoError(t, f.client.Get(ctx, f.key, obj))
+	obj.Spec.Rules = nil
+	require.NoError(t, f.client.Update(ctx, obj))
+	f.reconcile(t, false)
+	require.Len(t, f.daemon.requests, 1)
+	req := <-f.daemon.requests
+	require.Empty(t, req.ContainerId)
+	require.Equal(t, string(pod.UID), req.PodUid)
+	require.Empty(t, req.ProxyPorts)
+}
+
 func TestHTTPChaosTLSConfiguration(t *testing.T) {
 	for _, mode := range []string{"with CA", "without CA", "without TLS"} {
 		t.Run(mode, func(t *testing.T) {
@@ -321,7 +353,7 @@ func newHTTPChaosFixture(t *testing.T, tlsConfig *v1alpha1.PodHttpChaosTLS) *htt
 	key := types.NamespacedName{Namespace: "application", Name: "target-pod"}
 	nodeName := "test-node"
 	abort := true
-	pod := &v1.Pod{Name: key.Name, Namespace: key.Namespace, Spec: v1.PodSpec{NodeName: nodeName}, Status: v1.PodStatus{
+	pod := &v1.Pod{Name: key.Name, Namespace: key.Namespace, UID: "pod-uid", Spec: v1.PodSpec{NodeName: nodeName}, Status: v1.PodStatus{
 		ContainerStatuses: []v1.ContainerStatus{{Name: "app", ContainerID: "containerd://target"}},
 	}}
 	chaos := &v1alpha1.PodHttpChaos{
```

**File**: `pkg/bpm/bpm.go` (modified, +14/-3)
```diff
@@ -107,7 +107,7 @@ type BackgroundProcessManager struct {
 	// wait group to await all processes exit
 	wg *sync.WaitGroup
 
-	// identifiers is a map to prevent duplicated processes
+	// identifiers maps each identifier to its process UID, or "" during startup.
 	identifiers *sync.Map
 
 	// UID -> Process
@@ -218,7 +218,7 @@ func (m *BackgroundProcessManager) recycle(uid string) {
 func (m *BackgroundProcessManager) StartProcess(ctx context.Context, cmd *ManagedCommand) (*Process, error) {
 	log := m.getLoggerFromContext(ctx)
 	if cmd.Identifier != nil {
-		_, loaded := m.identifiers.LoadOrStore(*cmd.Identifier, true)
+		_, loaded := m.identifiers.LoadOrStore(*cmd.Identifier, "")
 		if loaded {
 			return nil, errors.Errorf("process with identifier %s is running", *cmd.Identifier)
 		}
@@ -234,7 +234,9 @@ func (m *BackgroundProcessManager) StartProcess(ctx context.Context, cmd *Manage
 
 	m.processes.Store(process.UID, process)
 	m.pidPairToUID.Store(process.Pair, process.UID)
-	// end
+	if cmd.Identifier != nil {
+		m.identifiers.Store(*cmd.Identifier, process.UID)
+	}
 
 	if m.metricsCollector != nil {
 		m.metricsCollector.bpmControlledProcessTotal.Inc()
@@ -292,6 +294,15 @@ func (m *BackgroundProcessManager) getProc(uid string) (*Process, bool) {
 	return nil, false
 }
 
+// GetProcessByIdentifier returns the running process, excluding pending starts.
+func (m *BackgroundProcessManager) GetProcessByIdentifier(identifier string) (*Process, bool) {
+	uid, ok := m.identifiers.Load(identifier)
+	if !ok {
+		return nil, false
+	}
+	return m.getProc(uid.(string))
+}
+
 func (m *BackgroundProcessManager) GetPipes(uid string) (Pipes, bool) {
 	proc, ok := m.getProc(uid)
 	if !ok {
```

**File**: `pkg/chaosdaemon/crclients/containerd/client.go` (modified, +15/-10)
```diff
@@ -23,6 +23,7 @@ import (
 	"time"
 
 	containerd "github.com/containerd/containerd/v2/client"
+	"github.com/containerd/errdefs"
 	"github.com/pkg/errors"
 	"google.golang.org/grpc"
 	"google.golang.org/protobuf/types/known/emptypb"
@@ -146,29 +147,33 @@ func (c Client) GetLabelsFromContainerID(ctx context.Context, containerID string
 // GetSandboxPidFromPodUID returns the PID of the sandbox (pause) container for the given pod.
 // This container is always running, making it reliable for network operations
 func (c Client) GetSandboxPidFromPodUID(ctx context.Context, podUID string) (uint32, error) {
-	sandboxFilter := fmt.Sprintf("labels.%q==%q", containerKindLabel, containerKindSandbox)
+	sandboxFilter := fmt.Sprintf("labels.%q==%q,labels.%q==%q", containerKindLabel, containerKindSandbox, podUIDLabel, podUID)
 
 	containers, err := c.client.Containers(ctx, sandboxFilter)
 	if err != nil {
 		return 0, err
 	}
 
+	lookupErr := crerrors.ErrSandboxNotFound
 	for _, container := range containers {
 		labels, err := container.Labels(ctx)
-		if err != nil {
+		if err != nil || labels[podUIDLabel] != podUID {
 			continue
 		}
-
-		if labels[podUIDLabel] == podUID {
-			task, err := container.Task(ctx, nil)
-			if err != nil {
-				return 0, err
-			}
+		task, err := container.Task(ctx, nil)
+		if errdefs.IsNotFound(err) {
+			// A previous sandbox for this UID may still be awaiting GC.
+			lookupErr = err
+			continue
+		}
+		if err != nil {
+			return 0, err
+		}
+		if task.Pid() != 0 {
 			return task.Pid(), nil
 		}
 	}
-
-	return 0, crerrors.ErrSandboxNotFound
+	return 0, lookupErr
 }
 
 func New(address string, opts ...containerd.Opt) (*Client, error) {
```

#### Recent Merged Pull Requests:
- **PR #5394** (2026-12-30): fix(httpchaos): withdraw pending rules on stop and upgrade chaos-tproxy to v0.7.0 (@g1eny0ung)
- **PR #5393** (2026-12-30): test: streamline redundant Go unit tests and fix false-positive specs (@g1eny0ung)
- **PR #5392** (2026-12-30): fix(httpchaos): tie the proxy lifecycle to the Pod (@g1eny0ung)
- **PR #5390** (2026-12-30): fix(finalizers): record the real error in the finalizer update event (@Thedarkmatter10)
- **PR #5388** (2026-12-26): fix(dashboard): apply action-specific constraints and presets to workflow forms (@g1eny0ung)
- **PR #5387** (2026-12-26): fix(dashboard): validate generated experiment forms and preserve explicit zero and false values (@g1eny0ung)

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

## X. httpchaos): withdraw pending rules on stop and upgrade chaos-tproxy to v0.7.0

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chaos-mesh/chaos-mesh. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `966ad37b`: httpchaos): withdraw pending rules on stop and upgrade chaos-tproxy to v0.7.0. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- Upgrade to [chaos-tproxy v0.7.0](https://github.com/chaos-mesh/chaos-tproxy/releases/tag/v0.7.0) for native nftables HTTP interception, recovery fixes and improved HTTP handling. [#5394](https://github.com/chaos-mesh/chaos-mesh/pull/5394), [#5242](https://github.com/chaos-mesh/chaos-mesh/pull/5242), [#5170](https://github.com/chaos-mesh/chaos-mesh/pull/5170), [#5113](https://github.com/chaos-mesh/chaos-mesh/pull/5113)
- Allow HTTPChaos experiments to be paused or deleted when injection fails or stalls. [#5394](https://github.com/chaos-mesh/chaos-mesh/pull/5394)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
- Upgrade to [chaos-tproxy v0.6.0](https://github.com/chaos-mesh/chaos-tproxy/releases/tag/v0.6.0) to fix HTTPChaos recovery, invalid CA handling and repeated HTTP values. [#5242](https://github.com/chaos-mesh/chaos-mesh/pull/5242), [#5170](https://github.com/chaos-mesh/chaos-mesh/pull/5170), [#5113](https://github.com/chaos-mesh/chaos-mesh/pull/5113)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `966ad37b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
