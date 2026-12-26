# Domain G — Architecture Intelligence: Architecture Intelligence: easegress-io-easegress-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "easegress-io-easegress-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T19:52:26.033Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-easegress-io-easegress-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [easegress-io-easegress-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T19:52:26.033Z`  
> **Learning ID**: `LEARN-EVO-easegress-io-easegress-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 90%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from easegress-io-easegress-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/easegress-io-easegress-learnings.md`  
> **Source**: github ([https://github.com/easegress-io/easegress](https://github.com/easegress-io/easegress))  
> **Source Version**: `67da733d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T19:51:34.963Z  
> **Learning ID**: `learn-github-easegress-io-easegress`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): easegress-io/easegress

> **Canonical Artifact**: `07_PROJECT_LEARNING/easegress-io-easegress-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/easegress-io/easegress](https://github.com/easegress-io/easegress))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T19:51:34.959Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `easegress-io/easegress`
- **Description**: A Cloud Native traffic orchestration system. (CNCF Project)
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 5867 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/client/command/utils.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

// Package command provides the commands.
package command

import (
	"bytes"
	"fmt"
	"io"
	"net/http"
	"strings"

	"github.com/megaease/easegress/v2/cmd/client/general"
	"github.com/megaease/easegress/v2/pkg/util/codectool"
	"github.com/spf13/cobra"
)

func handleRequest(httpMethod string, path string, yamlBody []byte, cmd *cobra.Command) {
	body, err := handleRequestV1(httpMethod, path, yamlBody, cmd)
	if err != nil {
		general.ExitWithError(err)
	}

	if len(body) != 0 {
		general.PrintBody(body)
	}
}

func handleRequestV1(httpMethod string, path string, yamlBody []byte, cmd *cobra.Command) (body []byte, err error) {
	var jsonBody []byte
	if yamlBody != nil {
		var err error
		jsonBody, err = codectool.YAMLToJSON(yamlBody)
		if err != nil {
			return nil, fmt.Errorf("yaml %s to json failed: %v", yamlBody, err)
		}
	}

	url, err := general.MakeURL(path)
	if err != nil {
		return nil, err
	}
	client, err := general.GetHTTPClient()
	if err != nil {
		return nil, err
	}
	resp, body := doRequestV1(httpMethod, url, jsonBody, client, cmd)

	msg := string(body)
	if strings.HasPrefix(url, general.HTTPProtocol) && resp.StatusCode == http.StatusBadRequest && strings.Contains(strings.ToUpper(msg), "HTTPS") {
		resp, body = doRequestV1(httpMethod, general.HTTPSProtocol+strings.TrimPrefix(url, general.HTTPProtocol), jsonBody, client, cmd)
	}

	if !general.SuccessfulStatusCode(resp.StatusCode) {
		apiErr := &general.APIErr{}
		err := codectool.Unmarshal(body, apiErr)
		if err == nil {
			msg = apiErr.Message
		}
		return nil, fmt.Errorf("%d: %s", apiErr.Code, msg)
	}
	return body, nil
}

func doRequestV1(httpMethod string, url string, jsonBody []byte, client *http.Client, cmd *cobra.Command) (*http.Response, []byte) {
	req, err := http.NewRequest(httpMethod, url, bytes.NewReader(jsonBody))
	if err != nil {
		general.ExitWithError(err)
	}
	resp, err := client.Do(req)
	if err != nil {
		general.ExitWithErrorf("%s failed: %v", cmd.Short, err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		general.ExitWithErrorf("%s failed: %v", cmd.Short, err)
	}
	return resp, body
}

```

### Core Architecture Module: `cmd/client/commandv2/convert/nginx/utils.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package nginx

import (
	"fmt"
	"strings"
)

func directiveInfo(d *Directive) string {
	return fmt.Sprintf("directive <%s %s> of %s:%d", d.Directive, strings.Join(d.Args, " "), d.File, d.Line)
}

```

### Core Architecture Module: `pkg/common/utils.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

// Package common provides several common utilities for other packages.
package common

import (
	"fmt"
	"io"
	"os"
	"path/filepath"
	"regexp"
	"runtime"
)

// URLFriendlyCharactersRegex - safe characters for friendly url, rfc3986 section 2.3
var URLFriendlyCharactersRegex = regexp.MustCompile(`^[A-Za-z0-9\-_\.~]{1,253}$`)

// ValidateName validates the name.
func ValidateName(name string) error {
	if !URLFriendlyCharactersRegex.Match([]byte(name)) {
		return fmt.Errorf("invalid constant: %s", name)
	}

	return nil
}

// IsDirEmpty returns true if a directory is empty.
func IsDirEmpty(name string) bool {
	f, err := os.Open(name)
	if err != nil {
		return os.IsNotExist(err)
	}
	defer f.Close()

	_, err = f.Readdirnames(1)
	return err == io.EOF
}

// ExpandDir cleans the dir, and returns itself if it's absolute,
// otherwise prefix with the current/working directory.
func ExpandDir(dir string) string {
	wd := filepath.Dir(os.Args[0])
	if filepath.IsAbs(dir) {
		return filepath.Clean(dir)
	}
	return filepath.Clean(filepath.Join(wd, dir))
}

// MkdirAll wraps os.MakeAll with fixed perm.
func MkdirAll(path string) error {
	return os.MkdirAll(ExpandDir(path), 0o700)
}

// RemoveAll wraps os.RemoveAll.
func RemoveAll(path string) error {
	return os.RemoveAll(ExpandDir(path))
}

// BackupAndCleanDir cleans old stuff in both dir and backupDir,
// and backups dir to backupDir.
// The backupDir generated by appending postfix `_bak` for dir.
// It does nothing if dir does not exist.
func BackupAndCleanDir(dir string) error {
	if _, err := os.Stat(dir); os.IsNotExist(err) {
		return nil
	}

	dir = ExpandDir(dir)
	backupDir := dir + "_bak"

	err := os.RemoveAll(backupDir)
	if err != nil {
		return err
	}

	err = os.Rename(dir, backupDir)
	if err != nil {
		return err
	}

	return MkdirAll(dir)
}

// NormalizeZapLogPath is a workaround for https://github.com/uber-go/zap/issues/621
// the workaround is from https://github.com/ipfs/go-log/issues/73
func NormalizeZapLogPath(path string) string {
	if runtime.GOOS == "windows" {
		return "file:////%3F/" + filepath.ToSlash(path)
	}

	return path
}

```

### Core Architecture Module: `pkg/object/function/worker/api.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package worker

import (
	"fmt"
	"io"
	"net/http"

	"github.com/go-chi/chi/v5"

	"github.com/megaease/easegress/v2/pkg/api"
	"github.com/megaease/easegress/v2/pkg/logger"
	"github.com/megaease/easegress/v2/pkg/object/function/spec"
	"github.com/megaease/easegress/v2/pkg/object/function/storage"
	"github.com/megaease/easegress/v2/pkg/util/codectool"
	"github.com/megaease/easegress/v2/pkg/v"
)

var (
	errFunctionNotFound     = fmt.Errorf("can't find function")
	errFunctionAlreadyExist = fmt.Errorf("function already exist")
	startMsg                = []byte("function has been started, please wait for system turning it into active status")
)

func (worker *Worker) faasAPIPrefix() string {
	return fmt.Sprintf("/faas/%s", worker.name)
}

const APIGroupName = "faas_admin"

func (worker *Worker) registerAPIs() {
	group := &api.Group{
		Group: APIGroupName,
		Entries: []*api.Entry{
			{Path: worker.faasAPIPrefix(), Method: "POST", Handler: worker.Create},
			{Path: worker.faasAPIPrefix(), Method: "GET", Handler: worker.List},
			{Path: worker.faasAPIPrefix() + "/{name}", Method: "GET", Handler: worker.Get},
			{Path: worker.faasAPIPrefix() + "/{name}/start", Method: "PUT", Handler: worker.Start},
			{Path: worker.faasAPIPrefix() + "/{name}/stop", Method: "PUT", Handler: worker.Stop},
			{Path: worker.faasAPIPrefix() + "/{name}", Method: "DELETE", Handler: worker.Delete},
			{Path: worker.faasAPIPrefix() + "/{name}", Method: "PUT", Handler: worker.Update},
		},
	}

	api.RegisterAPIs(group)
}

func (worker *Worker) unregisterAPIs() {
	api.UnregisterAPIs(APIGroupName)
}

func (worker *Worker) readFunctionName(w http.ResponseWriter, r *http.Request) (string, error) {
	serviceName := chi.URLParam(r, "name")
	if serviceName == "" {
		return "", fmt.Errorf("empty service name")
	}

	return serviceName, nil
}

// Create deals with HTTP POST method
func (worker *Worker) Create(w http.ResponseWriter, r *http.Request) {
	spec := &spec.Spec{}
	err := worker.readAPISpec(w, r, spec)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		logger.Errorf("create function with bad request: %v", err)
		return
	}
	worker.store.Lock()
	defer worker.store.Unlock()

	_, err = worker.getFunctionSpec(spec.Name)
	if err != nil && err != errFunctionNotFound {
		logger.Errorf("create function: %s by getting faas spec failed: %v", spec.Name, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	// already created
	if err == nil {
		api.HandleAPIError(w, r, http.StatusConflict, errFunctionAlreadyExist)
		return
	}

	if err = worker.provider.Create(spec); err != nil {
		logger.Errorf("create function: %s by calling faas provider failed: %v", spec.Name, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	if err := worker.put(spec); err != nil {
		logger.Errorf("create function: %s by setting store failed: %v", spec.Name, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	if err = worker.ingress.Put(spec); err != nil {
		logger.Errorf("[BUG] create function: %s by add ingress failed: %v", spec.Name, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	w.Header().Set("Location", r.URL.Path+"/"+spec.Name)
	w.WriteHeader(http.StatusCreated)
}

func (worker *Worker) readAPISpec(w http.ResponseWriter, r *http.Request, spec interface{}) error {
	body, err := io.ReadAll(r.Body)
	if err != nil {
		return fmt.Errorf("read body failed: %v", err)
	}
	err = codectool.Unmarshal(body, spec)
	if err != nil {
		return fmt.Errorf("unmarshal to json failed: %v", err)
	}

	vr := v.Validate(spec)
	if !vr.Valid() {
		return fmt.Errorf("validate failed: \n%s", vr.Error())
	}

	return nil
}

func (worker *Worker) updateState(w http.ResponseWriter, r *http.Request, event spec.Event) (name string, err error) {
	name, err = worker.readFunctionName(w, r)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}

	function, err := worker.get(name)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	stateUpdated := false
	if stateUpdated, err = function.Next(event); err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}
	// not need to update function's status.
	if !stateUpdated {
		return
	}
	err = worker.store.Lock()
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	defer worker.store.Unlock()
	err = worker.updateFunctionStatus(function.Status)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	return
}

// Stop is a stop API which deals with HTTP PUT method
func (worker *Worker) Stop(w http.ResponseWriter, r *http.Request) {
	name, err := worker.updateState(w, r, spec.StopEvent)
	if err != nil {
		logger.Errorf("worker stop function failed, %v", err)
		return
	}
	worker.ingress.Stop(name)
}

// Start is a start API which deals with HTTP PUT method
func (worker *Worker) Start(w http.ResponseWriter, r *http.Request) {
	name, err := worker.updateState(w, r, spec.StartEvent)
	if err != nil {
		return
	}

	worker.starFunctions.Store(name, struct{}{})
	w.Header().Set("Content-Type", "text/html; charset=UTF-8")
	w.Write(startMsg)
}

// Delete deals with HTTP DELETE
func (worker *Worker) Delete(w http.ResponseWriter, r *http.Request) {
	name, err := worker.readFunctionName(w, r)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}
	function, err := worker.get(name)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	if _, err = function.Next(spec.DeleteEvent); err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}
	err = worker.Lock()
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	defer worker.Unlock()

	// delete function in FaaS Provider
	if err = worker.provider.Delete(name); err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	// remove route in Ingress
	worker.ingress.Delete(name)
	if err = worker.store.Delete(storage.GetFunctionSpecPrefix(worker.name, name)); err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	if err = worker.store.Delete(storage.GetFunctionStatusPrefix(worker.name, name)); err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
}

// List deals with HTTP GET method
func (worker *Worker) List(w http.ResponseWriter, r *http.Request) {
	functions, err := worker.listFunctions()
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	buff, err := codectool.MarshalJSON(functions)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("marshal %#v to json failed: %v", functions, err))
		return
	}

	w.Header().Set("Content-Type", "application/json")
	w.Write(buff)
}

// Update deals with HTTP PUT method
func (worker *Worker) Update(w http.ResponseWriter, r *http.Request) {
	funcSpec := &spec.Spec{}
	err := worker.readAPISpec(w, r, funcSpec)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		logger.Errorf("update function with bad request: %v")
		return
	}
	name, err := worker.readFunctionName(w, r)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		logger.Errorf("update function with bad request: %v")
		return
	}
	if name != funcSpec.Name {
		api.HandleAPIError(w, r, http.StatusBadRequest,
			fmt.Errorf("update URL name %s, specname :%s, mismatch", name, funcSpec.Name))
		return
	}

	function, err := worker.get(funcSpec.Name)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	stateUpdated := false
	if stateUpdated, err = function.Next(spec.UpdateEvent); err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}

	worker.Lock()
	defer worker.Unlock()
	// update the FaaS provider related filed
	if err := worker.provider.Update(funcSpec); err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		logger.Errorf("update function: %s failed: %v", funcSpec.Name, err)
		return
	}

	if err = worker.updateFunctionSpec(funcSpec); err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	if stateUpdated {
		if err = worker.updateFunctionStatus(function.Status); err != nil {
			api.HandleAPIError(w, r, http.StatusInternalServerError, err)
			return
		}
	}
}

// Get deals with HTTP GET method request
func (worker *Worker) Get(w http.ResponseWriter, r *http.Request) {
	name, err := worker.readFunctionName(w, r)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}
	function, err := worker.get(name)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		logger.Errorf("create function with bad request: %v", err)
		return
	}

	// no display
	function.Fsm = nil

	buff, err := codectool.MarshalJSON(function)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("marshal %#v to json failed: %v", function, err))
		return
	}

	w.Header().Set("Content-Type", "application/json")
	w.Write(buff)
}

```

### Core Architecture Module: `pkg/object/function/worker/function.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package worker

import (
	"github.com/megaease/easegress/v2/pkg/logger"
	"github.com/megaease/easegress/v2/pkg/object/function/spec"
	"github.com/megaease/easegress/v2/pkg/object/function/storage"
	"github.com/megaease/easegress/v2/pkg/util/codectool"
)

// put puts a function spec and status into store.
func (worker *Worker) put(funcSpec *spec.Spec) error {
	buf, err := codectool.MarshalJSON(funcSpec)
	if err != nil {
		return err
	}
	key := storage.GetFunctionSpecPrefix(worker.name, funcSpec.Name)
	if err = worker.store.Put(key, string(buf)); err != nil {
		logger.Errorf("put function:%s spec failed: %v", funcSpec.Name, err)
		return err
	}

	status := &spec.Status{
		Name:  funcSpec.Name,
		State: spec.InitState(),
		Event: spec.CreateEvent,
	}
	buf, err = codectool.MarshalJSON(status)
	if err != nil {
		return err
	}
	key = storage.GetFunctionStatusPrefix(worker.name, funcSpec.Name)
	if err = worker.store.Put(key, string(buf)); err != nil {
		logger.Errorf("put function:%s status failed: %v", funcSpec.Name, err)
		return err
	}
	return nil
}

func (worker *Worker) listFunctions() ([]*spec.Function, error) {
	functions := []*spec.Function{}
	specs, err := worker.listAllFunctionSpecs()
	if err != nil {
		logger.Errorf("worker list all function specs failed: %v", err)
		return functions, nil
	}

	statuses, err := worker.listAllFunctionStatus()
	if err != nil {
		logger.Errorf("worker list all function status failed: %v", err)
		return functions, nil
	}
	for _, funcSpec := range specs {
		var status *spec.Status
		for _, s := range statuses {
			if funcSpec.Name == s.Name {
				status = s
			}
		}
		if status != nil {
			fsm, err := spec.InitFSM(status.State)
			if err != nil {
				logger.Errorf("List all functions, in function: %s, failed: %v", funcSpec.Name, err)
				continue
			}

			functions = append(functions, &spec.Function{
				Spec:   funcSpec,
				Status: status,
				Fsm:    fsm,
			})
		}
	}
	return functions, nil
}

func (worker *Worker) get(functionName string) (*spec.Function, error) {
	funcSpec, err := worker.getFunctionSpec(functionName)
	if err != nil {
		logger.Errorf("get function: %s's spec failed: %v", functionName, err)
		return nil, err
	}
	status, err := worker.getFunctionStatus(functionName)
	if err != nil {
		logger.Errorf("get function: %s's status failed: %v", functionName, err)
		return nil, err
	}
	fsm, err := spec.InitFSM(status.State)
	if err != nil {
		logger.Errorf("init function: %s's fsm failed: %v ", functionName, err)
		return nil, err
	}

	return &spec.Function{
		Spec:   funcSpec,
		Status: status,
		Fsm:    fsm,
	}, nil
}

func (worker *Worker) updateFunctionStatus(status *spec.Status) error {
	buff, err := codectool.MarshalJSON(status)
	if err != nil {
		logger.Errorf("BUG: marshal %#v to json failed: %v", status, err)
		return err
	}

	key := storage.GetFunctionStatusPrefix(worker.name, status.Name)
	err = worker.store.Put(key, string(buff))
	if err != nil {
		logger.Errorf("update function: %s's status failed: %v", status.Name, err)
		return err
	}
	return nil
}

func (worker *Worker) updateFunctionSpec(funcSpec *spec.Spec) error {
	buff, err := codectool.MarshalJSON(funcSpec)
	if err != nil {
		logger.Errorf("BUG: marshal %#v to json failed: %v", funcSpec, err)
		return err
	}

	key := storage.GetFunctionSpecPrefix(worker.name, funcSpec.Name)
	err = worker.store.Put(key, string(buff))
	if err != nil {
		logger.Errorf("update function: %s's spec failed: %v", funcSpec.Name, err)
		return err
	}
	return nil
}

func (worker *Worker) listAllFunctionStatus() ([]*spec.Status, error) {
	return worker.listFunctionStatus(true, "")
}

func (worker *Worker) getFunctionStatus(functionName string) (*spec.Status, error) {
	status, err := worker.listFunctionStatus(false, functionName)
	if err != nil {
		return nil, err
	}
	if len(status) == 0 {
		return nil, errFunctionNotFound
	}

	return status[0], nil
}

func (worker *Worker) listFunctionStatus(all bool, functionName string) ([]*spec.Status, error) {
	status := []*spec.Status{}
	var prefix string
	if all {
		prefix = storage.GetAllFunctionStatusPrefix(worker.name)
	} else {
		prefix = storage.GetFunctionStatusPrefix(worker.name, functionName)
	}

	kvs, err := worker.store.GetPrefix(prefix)
	if err != nil {
		return status, err
	}

	for _, v := range kvs {
		_status := &spec.Status{}
		if err = codectool.Unmarshal([]byte(v), _status); err != nil {
			logger.Errorf("BUG: unmarshal %s to json failed: %v", v, err)
			continue
		}

		status = append(status, _status)
	}

	return status, nil
}

func (worker *Worker) listAllFunctionSpecs() ([]*spec.Spec, error) {
	return worker.listFunctionSpecs(true, "")
}

func (worker *Worker) getFunctionSpec(functionName string) (*spec.Spec, error) {
	specs, err := worker.listFunctionSpecs(false, functionName)
	if err != nil {
		return nil, err
	}
	if len(specs) == 0 {
		return nil, errFunctionNotFound
	}

	return specs[0], nil
}

func (worker *Worker) listFunctionSpecs(all bool, functionName string) ([]*spec.Spec, error) {
	specs := []*spec.Spec{}
	var prefix string
	if all {
		prefix = storage.GetAllFunctionSpecPrefix(worker.name)
	} else {
		prefix = storage.GetFunctionSpecPrefix(worker.name, functionName)
	}

	kvs, err := worker.store.GetPrefix(prefix)
	if err != nil {
		return specs, err
	}

	for _, v := range kvs {
		_spec := &spec.Spec{}
		if err = codectool.Unmarshal([]byte(v), _spec); err != nil {
			logger.Errorf("BUG: unmarshal %s to json failed: %v", v, err)
			continue
		}

		specs = append(specs, _spec)
	}

	return specs, nil
}

// Lock locks the cluster store.
func (worker *Worker) Lock() error {
	return worker.store.Lock()
}

// Unlock unlocks the cluster store.
func (worker *Worker) Unlock() {
	worker.store.Unlock()
}

```

### Core Architecture Module: `pkg/object/function/worker/ingress.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package worker

import (
	"fmt"
	"sync"

	"github.com/megaease/easegress/v2/pkg/filters/builder"
	proxy "github.com/megaease/easegress/v2/pkg/filters/proxies/httpproxy"
	"github.com/megaease/easegress/v2/pkg/logger"
	"github.com/megaease/easegress/v2/pkg/object/function/spec"
	"github.com/megaease/easegress/v2/pkg/object/httpserver"
	"github.com/megaease/easegress/v2/pkg/object/httpserver/routers"
	"github.com/megaease/easegress/v2/pkg/object/pipeline"
	"github.com/megaease/easegress/v2/pkg/object/trafficcontroller"
	"github.com/megaease/easegress/v2/pkg/supervisor"
	"github.com/megaease/easegress/v2/pkg/util/codectool"
)

const ingressFunctionKey = "X-FaaS-Func-Name"

type (
	// ingressServer manages one/many ingress pipelines and one HTTPServer
	ingressServer struct {
		superSpec *supervisor.Spec

		faasNetworkLayerURL string
		faasHostSuffix      string
		faasNamespace       string

		namespace string
		mutex     sync.RWMutex

		tc             *trafficcontroller.TrafficController
		pipelines      map[string]struct{}
		httpServer     *supervisor.ObjectEntity
		httpServerSpec *supervisor.Spec
	}

	pipelineSpecBuilder struct {
		Kind          string `json:"kind"`
		Name          string `json:"name"`
		pipeline.Spec `json:",inline"`
	}

	httpServerSpecBuilder struct {
		Kind            string `json:"kind"`
		Name            string `json:"name"`
		httpserver.Spec `json:",inline"`
	}
)

// newIngressServer creates an initialized ingress server
func newIngressServer(superSpec *supervisor.Spec, controllerName string) *ingressServer {
	entity, exists := superSpec.Super().GetSystemController(trafficcontroller.Kind)

	if !exists {
		panic(fmt.Errorf("BUG: traffic controller not found"))
	}

	tc, ok := entity.Instance().(*trafficcontroller.TrafficController)
	if !ok {
		panic(fmt.Errorf("BUG: want *TrafficController, got %T", entity.Instance()))
	}
	return &ingressServer{
		pipelines:  make(map[string]struct{}),
		httpServer: nil,
		superSpec:  superSpec,
		mutex:      sync.RWMutex{},
		namespace:  fmt.Sprintf("%s/%s", superSpec.Name(), "ingress"),
		tc:         tc,
	}
}

func newPipelineSpecBuilder(funcName string) *pipelineSpecBuilder {
	return &pipelineSpecBuilder{
		Kind: pipeline.Kind,
		Name: funcName,
		Spec: pipeline.Spec{},
	}
}

func newHTTPServerSpecBuilder(controllerName string) *httpServerSpecBuilder {
	return &httpServerSpecBuilder{
		Kind: httpserver.Kind,
		Name: controllerName,
		Spec: httpserver.Spec{},
	}
}

func (b *httpServerSpecBuilder) buildWithOutRules(spec *httpserver.Spec) *httpServerSpecBuilder {
	var newSpec httpserver.Spec = *spec
	newSpec.Rules = nil // clear the rule, faasController will management them by itself
	b.Spec = newSpec
	return b
}

func (b *httpServerSpecBuilder) buildWithRules(spec *httpserver.Spec) *httpServerSpecBuilder {
	b.Spec = *spec
	return b
}

func (b *httpServerSpecBuilder) jsonConfig() string {
	buff, err := codectool.MarshalJSON(b)
	if err != nil {
		logger.Errorf("BUG: marshal %#v to json failed: %v", b, err)
	}
	return string(buff)
}

func (b *pipelineSpecBuilder) jsonConfig() string {
	buff, err := codectool.MarshalJSON(b)
	if err != nil {
		logger.Errorf("BUG: marshal %#v to json failed: %v", b, err)
	}
	return string(buff)
}

func (b *pipelineSpecBuilder) appendReqAdaptor(funcSpec *spec.Spec, faasNamespace, faasHostSuffix string) *pipelineSpecBuilder {
	adaptorName := "requestAdaptor"
	b.Flow = append(b.Flow, pipeline.FlowNode{FilterName: adaptorName})

	b.Filters = append(b.Filters, map[string]interface{}{
		"kind":   builder.RequestAdaptorKind,
		"name":   adaptorName,
		"method": funcSpec.RequestAdaptor.Method,
		"path":   funcSpec.RequestAdaptor.Path,
		"header": funcSpec.RequestAdaptor.Header,

		// let faas Provider's gateway recognized this function by Host field
		"host": funcSpec.Name + "." + faasNamespace + "." + faasHostSuffix,
	})

	return b
}

func (b *pipelineSpecBuilder) appendProxy(faasNetworkLayerURL string) *pipelineSpecBuilder {
	mainServers := []*proxy.Server{
		{
			URL:      faasNetworkLayerURL,
			KeepHost: true, // Keep the host of the requests as they route to functions.
		},
	}

	backendName := "faasBackend"

	lb := &proxy.LoadBalanceSpec{}

	b.Flow = append(b.Flow, pipeline.FlowNode{FilterName: backendName})
	b.Filters = append(b.Filters, map[string]interface{}{
		"kind": proxy.Kind,
		"name": backendName,
		"mainPool": &proxy.ServerPoolSpec{
			BaseServerPoolSpec: proxy.BaseServerPoolSpec{
				Servers:     mainServers,
				LoadBalance: lb,
			},
		},
	})

	return b
}

// Init creates a default ingress HTTPServer.
func (ings *ingressServer) Init() error {
	ings.mutex.Lock()
	defer ings.mutex.Unlock()

	if ings.httpServer != nil {
		return nil
	}
	spec := ings.superSpec.ObjectSpec().(*spec.Admin)

	ings.faasNetworkLayerURL = spec.Knative.NetworkLayerURL
	ings.faasHostSuffix = spec.Knative.HostSuffix
	ings.faasNamespace = spec.Knative.Namespace

	builder := newHTTPServerSpecBuilder(ings.superSpec.Name())
	builder.buildWithOutRules(spec.HTTPServer)
	superSpec, err := supervisor.NewSpec(builder.jsonConfig())
	if err != nil {
		logger.Errorf("new spec for %s failed: %v", builder.jsonConfig(), err)
		return err
	}

	ings.httpServerSpec = superSpec
	entity, err := ings.tc.CreateTrafficGateForSpec(ings.namespace, superSpec)
	if err != nil {
		return fmt.Errorf("create http server %s failed: %v", superSpec.Name(), err)
	}
	ings.httpServer = entity
	return nil
}

func (ings *ingressServer) updateHTTPServer(spec *httpserver.Spec) error {
	builder := newHTTPServerSpecBuilder(ings.superSpec.Name())
	builder.buildWithRules(spec)

	var err error
	ings.httpServerSpec, err = supervisor.NewSpec(builder.jsonConfig())
	if err != nil {
		return fmt.Errorf("BUG: new spec: %s failed: %v", builder.jsonConfig(), err)
	}
	_, err = ings.tc.ApplyTrafficGateForSpec(ings.namespace, ings.httpServerSpec)
	if err != nil {
		return fmt.Errorf("apply http server %s failed: %v", ings.httpServerSpec.Name(), err)
	}
	return nil
}

func (ings *ingressServer) find(pipeline string) int {
	spec := ings.httpServerSpec.ObjectSpec().(*httpserver.Spec)
	index := -1
	for idx, v := range spec.Rules {
		for _, p := range v.Paths {
			if p.Backend == pipeline {
				index = idx
				break
			}
		}
	}
	return index
}

func (ings *ingressServer) add(pipeline string) error {
	spec := ings.httpServerSpec.ObjectSpec().(*httpserver.Spec)
	index := ings.find(pipeline)
	// not backend as function's pipeline
	if index == -1 {
		rule := &routers.Rule{
			Paths: []*routers.Path{
				{
					PathPrefix: "/",
					Headers: []*routers.Header{
						{
							Key:    ingressFunctionKey,
							Values: []string{pipeline},
						},
					},
					Backend: pipeline,
				},
			},
		}
		spec.Rules = append(spec.Rules, rule)
		if err := ings.updateHTTPServer(spec); err != nil {
			logger.Errorf("update http server failed: %v ", err)
		}
	}
	return nil
}

func (ings *ingressServer) remove(pipeline string) error {
	spec := ings.httpServerSpec.ObjectSpec().(*httpserver.Spec)
	index := ings.find(pipeline)

	if index != -1 {
		spec.Rules = append(spec.Rules[:index], spec.Rules[index+1:]...)
		return ings.updateHTTPServer(spec)
	}
	return nil
}

// Put puts pipeline named by faas function's name with a requestAdaptor and proxy
func (ings *ingressServer) Put(funcSpec *spec.Spec) error {
	builder := newPipelineSpecBuilder(funcSpec.Name)
	builder.appendReqAdaptor(funcSpec, ings.faasNamespace, ings.faasHostSuffix)
	builder.appendProxy(ings.faasNetworkLayerURL)

	jsonConfig := builder.jsonConfig()
	superSpec, err := supervisor.NewSpec(jsonConfig)
	if err != nil {
		logger.Errorf("new spec for %s failed: %v", jsonConfig, err)
		return err
	}
	if _, err = ings.tc.CreatePipelineForSpec(ings.namespace, superSpec); err != nil {
		return fmt.Errorf("create http pipeline %s failed: %v", superSpec.Name(), err)
	}
	ings.add(funcSpec.Name)
	ings.pipelines[funcSpec.Name] = struct{}{}

	return nil
}

// Delete deletes one ingress pipeline according to the function's name.
func (ings *ingressServer) Delete(functionName string) {
	ings.mutex.Lock()
	_, exist := ings.pipelines[functionName]
	if exist {
		delete(ings.pipelines, functionName)
	}
	ings.mutex.Unlock()
	if exist {
		ings.remove(functionName)
	}
}

// Update updates ingress's all pipeline by all functions map. In Easegress scenario,
// this function can add back all function's pipeline in store.
func (ings *ingressServer) Update(allFunctions map[string]*spec.Function) {
	ings.mutex.Lock()
	defer ings.mutex.Unlock()
	for _, v := range allFunctions {
		index := ings.find(v.Spec.Name)
		_, exist := ings.pipelines[v.Spec.Name]

		if v.Status.State == spec.ActiveState {
			// need to add rule in HTTPServer or create this pipeline
			// especially in reboot scenario.
			if index == -1 || !exist {
				err := ings.Put(v.Spec)
				if err != nil {
					logger.Errorf("ingress add back local pipeline: %s, failed: %v",
						v.Spec.Name, err)
					continue
				}
			}
		} else {
			// Function not ready, then remove it from HTTPServer's route rule
			if index != -1 {
				ings.remove(v.Spec.Name)
			}
		}
	}
}

// Stop stops one ingress pipeline according to the function's name.
func (ings *ingressServer) Stop(functionName string) {
	ings.mutex.Lock()
	defer ings.mutex.Unlock()

	ings.remove(functionName)
}

// Start starts one ingress pipeline according to the fu
```

### Core Architecture Module: `pkg/object/function/worker/worker.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

// Package worker provides the worker for FaaSController.
package worker

import (
	"runtime/debug"
	"sync"
	"time"

	"github.com/megaease/easegress/v2/pkg/logger"
	"github.com/megaease/easegress/v2/pkg/object/function/provider"
	"github.com/megaease/easegress/v2/pkg/object/function/spec"
	"github.com/megaease/easegress/v2/pkg/object/function/storage"
	"github.com/megaease/easegress/v2/pkg/supervisor"
)

type (
	// Worker stores the worker information
	Worker struct {
		mutex     sync.RWMutex
		superSpec *supervisor.Spec

		name string

		ingress  *ingressServer
		store    storage.Storage
		provider provider.FaaSProvider

		// for storing manually starting functions' names
		starFunctions sync.Map

		syncInterval string
		done         chan (struct{})
	}
)

// NewWorker return a worker
func NewWorker(superSpec *supervisor.Spec) *Worker {
	store := storage.NewStorage(superSpec.Name(), superSpec.Super().Cluster())
	faasProvider := provider.NewProvider(superSpec)
	ingress := newIngressServer(superSpec, superSpec.Name())
	adm := superSpec.ObjectSpec().(*spec.Admin)

	w := &Worker{
		superSpec:    superSpec,
		store:        store,
		name:         superSpec.Name(),
		provider:     faasProvider,
		ingress:      ingress,
		syncInterval: adm.SyncInterval,

		done:          make(chan struct{}),
		starFunctions: sync.Map{},
		mutex:         sync.RWMutex{},
	}

	go w.run()
	return w
}

func (worker *Worker) run() {
	syncInterval, err := time.ParseDuration(worker.syncInterval)
	if err != nil {
		logger.Errorf("BUG: parse default sync interval: %s failed: %v",
			syncInterval, err)
		return
	}

	if err = worker.ingress.Init(); err != nil {
		logger.Errorf("worker ingress init failed: %v", err)
		return
	}

	if err = worker.provider.Init(); err != nil {
		logger.Errorf("worker's faas provider init failed: %v", err)
		return
	}

	worker.registerAPIs()

	go worker.syncStatus(syncInterval)
}

// updateStatus rebase functions' status by comparing FaaSProvider's function
// status and local store's function status.
func (worker *Worker) updateStatus() {
	// get all function
	functionList, err := worker.listFunctions()
	if err != nil {
		logger.Errorf("list function failed: %v", err)
		return
	}

	allFunctionMap := map[string]*spec.Function{}
	needUpdateFunction := []*spec.Status{}
	for _, function := range functionList {
		allFunctionMap[function.Spec.Name] = function

		if function.Status.State == spec.InactiveState {
			if _, exist := worker.starFunctions.Load(function.Spec.Name); !exist {
				continue
			}
			// function is inactive and user haven't start it manually
			// ignore event from FaaSProvider
		}

		// get function provision status inside faas provider
		providerStatus, err := worker.provider.GetStatus(function.Spec.Name)
		if err != nil {
			continue
		}

		if stateUpdated, err := function.Next(providerStatus.Event); err != nil {
			// not need to update
		} else {
			if stateUpdated {
				function.Status.ExtData = providerStatus.ExtData
				logger.Debugf("need update function: %s, spec:%#v status:%#v ",
					function.Spec.Name, function.Spec, function.Status)
				needUpdateFunction = append(needUpdateFunction, function.Status)
			}
		}
	}

	// update function status if needed and then
	for _, v := range needUpdateFunction {
		if err := worker.updateFunctionStatus(v); err != nil {
			logger.Errorf("update function: %s status failed: %v", v.Name, err)
			continue
		}
	}

	// check inactive and manually started functions' new state
	// if it is changed successfully, should remove it from worker.startFunctions.
	// not matter its' state is active, initial, or failed.
	for _, v := range allFunctionMap {
		if _, exist := worker.starFunctions.Load(v.Spec.Name); exist {
			if v.Status.State != spec.InactiveState {
				worker.starFunctions.Delete(v.Spec.Name)
			}
		}
	}

	// call ingress server reconciling all function pipeline state
	worker.ingress.Update(allFunctionMap)
}

// syncStatus sync function's status with
func (worker *Worker) syncStatus(syncInterval time.Duration) {
	routine := func() {
		defer func() {
			if err := recover(); err != nil {
				logger.Errorf("%s: recover from: %v, stack trace:\n%s\n",
					worker.superSpec.Name(), err, debug.Stack())
			}
		}()

		worker.updateStatus()
	}
	for {
		select {
		case <-worker.done:
			return
		case <-time.After(syncInterval):
			routine()
		}
	}
}

// Close closes the Egress HTTPServer and Pipelines
func (worker *Worker) Close() {
	worker.mutex.Lock()
	defer worker.mutex.Unlock()

	worker.unregisterAPIs()

	close(worker.done)
	worker.ingress.Close()
}

```

### Core Architecture Module: `pkg/object/meshcontroller/worker/api.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package worker

import (
	"net/http"

	"github.com/megaease/easegress/v2/pkg/object/meshcontroller/spec"
)

const (
	// meshEurekaPrefix is the mesh eureka registry API url prefix.
	meshEurekaPrefix = "/mesh/eureka"

	// meshNacosPrefix is the mesh nacos registry API url prefix.
	meshNacosPrefix = "/nacos/v1"
)

func (worker *Worker) runAPIServer() {
	var apis []*apiEntry
	switch worker.registryType {
	case spec.RegistryTypeConsul:
		apis = worker.consulAPIs()
	case spec.RegistryTypeEureka:
		apis = worker.eurekaAPIs()
	case spec.RegistryTypeNacos:
		apis = worker.nacosAPIs()
	default:
		apis = worker.eurekaAPIs()
	}
	worker.apiServer.registerAPIs(apis)
}

func (worker *Worker) emptyHandler(w http.ResponseWriter, r *http.Request) {
	// EaseMesh does not need to implement some APIS like
	// delete, heartbeat of Eureka/Consul/Nacos.
}

func (worker *Worker) writeJSONBody(w http.ResponseWriter, buff []byte) {
	w.Header().Set("Content-Type", "application/json")
	w.Write(buff)
}

```

### Core Architecture Module: `pkg/object/meshcontroller/worker/api_consul.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package worker

import (
	"fmt"
	"io"
	"net/http"

	"github.com/go-chi/chi/v5"

	"github.com/megaease/easegress/v2/pkg/api"
	"github.com/megaease/easegress/v2/pkg/logger"
	"github.com/megaease/easegress/v2/pkg/object/meshcontroller/registrycenter"
	"github.com/megaease/easegress/v2/pkg/util/codectool"
)

func (worker *Worker) consulAPIs() []*apiEntry {
	APIs := []*apiEntry{
		{
			Path:    "/v1/catalog/register",
			Method:  "PUT",
			Handler: worker.consulRegister,
		},
		{
			Path:    "/v1/agent/service/register",
			Method:  "PUT",
			Handler: worker.consulRegister,
		},
		{
			Path:    "/v1/agent/service/deregister",
			Method:  "DELETE",
			Handler: worker.emptyHandler,
		},
		{
			Path:    "/v1/health/service/{serviceName}",
			Method:  "GET",
			Handler: worker.healthService,
		},
		{
			Path:    "/v1/catalog/deregister",
			Method:  "DELETE",
			Handler: worker.emptyHandler,
		},
		{
			Path:    "/v1/catalog/services",
			Method:  "GET",
			Handler: worker.catalogServices,
		},
		{
			Path:    "/v1/catalog/service/{serviceName}",
			Method:  "GET",
			Handler: worker.catalogService,
		},
	}

	return APIs
}

func (worker *Worker) consulRegister(w http.ResponseWriter, r *http.Request) {
	body, err := io.ReadAll(r.Body)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest,
			fmt.Errorf("read body failed: %v", err))
		return
	}
	contentType := w.Header().Get("Content-Type")

	if err := worker.registryServer.CheckRegistryBody(contentType, body); err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}

	serviceSpec := worker.service.GetServiceSpec(worker.serviceName)
	if serviceSpec == nil {
		err := fmt.Errorf("registry to unknown service: %s", worker.serviceName)
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}

	worker.registryServer.Register(serviceSpec, worker.ingressServer.Ready, worker.egressServer.Ready)
}

func (worker *Worker) healthService(w http.ResponseWriter, r *http.Request) {
	serviceName := chi.URLParam(r, "serviceName")
	if serviceName == "" {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("empty service name"))
		return
	}
	var (
		err         error
		serviceInfo *registrycenter.ServiceRegistryInfo
	)

	if serviceInfo, err = worker.registryServer.DiscoveryService(serviceName); err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	serviceEntry := worker.registryServer.ToConsulHealthService(serviceInfo)

	buff := codectool.MustMarshalJSON(serviceEntry)
	worker.writeJSONBody(w, buff)
}

func (worker *Worker) catalogService(w http.ResponseWriter, r *http.Request) {
	serviceName := chi.URLParam(r, "serviceName")
	if serviceName == "" {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("empty service name"))
		return
	}
	var (
		err         error
		serviceInfo *registrycenter.ServiceRegistryInfo
	)

	if serviceInfo, err = worker.registryServer.DiscoveryService(serviceName); err != nil {
		logger.Errorf("discovery service: %s, err: %v ", serviceName, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	catalogService := worker.registryServer.ToConsulCatalogService(serviceInfo)

	buff := codectool.MustMarshalJSON(catalogService)
	worker.writeJSONBody(w, buff)
}

func (worker *Worker) catalogServices(w http.ResponseWriter, r *http.Request) {
	var (
		err          error
		serviceInfos []*registrycenter.ServiceRegistryInfo
	)
	if serviceInfos, err = worker.registryServer.Discovery(); err != nil {
		logger.Errorf("discovery services err: %v ", err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	catalogServices := worker.registryServer.ToConsulServices(serviceInfos)

	buff := codectool.MustMarshalJSON(catalogServices)
	worker.writeJSONBody(w, buff)
}

```

### Core Architecture Module: `pkg/object/meshcontroller/worker/api_eureka.go`
```
/*
 * Copyright (c) 2017, The Easegress Authors
 * All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package worker

import (
	"encoding/xml"
	"fmt"
	"io"
	"net/http"
	"strconv"
	"strings"

	"github.com/ArthurHlt/go-eureka-client/eureka"
	"github.com/go-chi/chi/v5"

	"github.com/megaease/easegress/v2/pkg/api"
	"github.com/megaease/easegress/v2/pkg/logger"
	"github.com/megaease/easegress/v2/pkg/object/meshcontroller/registrycenter"
	"github.com/megaease/easegress/v2/pkg/util/codectool"
)

type (
	eurekaJSONApps struct {
		APPs eurekaAPPs `json:"applications"`
	}

	eurekaAPPs struct {
		VersionDelta string      `json:"versions__delta"`
		AppHashCode  string      `json:"apps__hashcode"`
		Application  []eurekaAPP `json:"application"`
	}

	eurekaJSONAPP struct {
		APP eurekaAPP `json:"application"`
	}

	eurekaAPP struct {
		Name      string                `json:"name"`
		Instances []eureka.InstanceInfo `json:"instance"`
	}
)

func (worker *Worker) eurekaAPIs() []*apiEntry {
	APIs := []*apiEntry{
		{
			Path:    meshEurekaPrefix + "/apps/{serviceName}",
			Method:  "POST",
			Handler: worker.eurekaRegister,
		},
		{
			Path:    meshEurekaPrefix + "/apps/{serviceName}/{instanceID}",
			Method:  "DELETE",
			Handler: worker.emptyHandler,
		},
		{
			Path:    meshEurekaPrefix + "/apps/{serviceName}/{instanceID}",
			Method:  "PUT",
			Handler: worker.emptyHandler,
		},
		{
			Path:    meshEurekaPrefix + "/apps/",
			Method:  "GET",
			Handler: worker.apps,
		},
		{
			Path:    meshEurekaPrefix + "/apps/{serviceName}",
			Method:  "GET",
			Handler: worker.app,
		},
		{
			Path:    meshEurekaPrefix + "/apps/{serviceName}/{instanceID}",
			Method:  "GET",
			Handler: worker.getAppInstance,
		},
		{
			Path:    meshEurekaPrefix + "/apps/instances/{instanceID}",
			Method:  "GET",
			Handler: worker.getInstance,
		},
		{
			Path:    meshEurekaPrefix + "/apps/{serviceName}/{instanceID}/status",
			Method:  "PUT",
			Handler: worker.emptyHandler,
		},
		{
			Path:    meshEurekaPrefix + "/apps/{serviceName}/{instanceID}/status",
			Method:  "DELETE",
			Handler: worker.emptyHandler,
		},
		{
			Path:    meshEurekaPrefix + "/apps/{serviceName}/{instanceID}/metadata",
			Method:  "PUT",
			Handler: worker.emptyHandler,
		},
		{
			Path:    meshEurekaPrefix + "/vips/{vipAddress}",
			Method:  "GET",
			Handler: worker.emptyHandler,
		},
		{
			Path:    meshEurekaPrefix + "/svips/{svipAddress}",
			Method:  "GET",
			Handler: worker.emptyHandler,
		},
	}

	return APIs
}

func (worker *Worker) detectedAccept(accept string) string {
	accepts := strings.Split(accept, ",")

	for _, v := range accepts {
		if v == registrycenter.ContentTypeJSON {
			return registrycenter.ContentTypeJSON
		}
		if v == registrycenter.ContentTypeXML {
			return registrycenter.ContentTypeXML
		}
	}

	return registrycenter.ContentTypeXML
}

func (worker *Worker) eurekaRegister(w http.ResponseWriter, r *http.Request) {
	body, err := io.ReadAll(r.Body)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest,
			fmt.Errorf("read body failed: %v", err))
		return
	}
	contentType := r.Header.Get("Content-Type")
	if err := worker.registryServer.CheckRegistryBody(contentType, body); err != nil {
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}

	serviceSpec := worker.service.GetServiceSpec(worker.serviceName)
	if serviceSpec == nil {
		err := fmt.Errorf("registry to unknown service: %s", worker.serviceName)
		api.HandleAPIError(w, r, http.StatusBadRequest, err)
		return
	}

	worker.registryServer.Register(serviceSpec, worker.ingressServer.Ready, worker.egressServer.Ready)

	// NOTE: According to eureka APIs list:
	// https://github.com/Netflix/eureka/wiki/Eureka-REST-operations
	w.WriteHeader(http.StatusNoContent)
}

func (worker *Worker) apps(w http.ResponseWriter, r *http.Request) {
	var (
		err          error
		serviceInfos []*registrycenter.ServiceRegistryInfo
	)
	if serviceInfos, err = worker.registryServer.Discovery(); err != nil {
		logger.Errorf("discovery services err: %v ", err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	xmlAPPs := worker.registryServer.ToEurekaApps(serviceInfos)
	jsonAPPs := eurekaJSONApps{
		APPs: eurekaAPPs{
			VersionDelta: strconv.Itoa(xmlAPPs.VersionsDelta),
			AppHashCode:  xmlAPPs.AppsHashcode,
		},
	}

	for _, v := range xmlAPPs.Applications {
		jsonAPPs.APPs.Application = append(jsonAPPs.APPs.Application, eurekaAPP{Name: v.Name, Instances: v.Instances})
	}

	accept := worker.detectedAccept(r.Header.Get("Accept"))

	rsp, err := worker.encodeByAcceptType(accept, jsonAPPs, xmlAPPs)
	if err != nil {
		logger.Errorf("encode accept: %s failed: %v", accept, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	w.Header().Set("Content-Type", accept)
	w.Write(rsp)
}

func (worker *Worker) app(w http.ResponseWriter, r *http.Request) {
	serviceName := chi.URLParam(r, "serviceName")
	if serviceName == "" {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("empty service name(app)"))
		return
	}

	// eureka use 'delta' after /apps/, need to handle this
	// special case here.
	if serviceName == "delta" {
		worker.apps(w, r)
		return
	}

	var (
		err         error
		serviceInfo *registrycenter.ServiceRegistryInfo
	)

	if serviceInfo, err = worker.registryServer.DiscoveryService(serviceName); err != nil {
		logger.Errorf("discovery service: %s, err: %v ", serviceName, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	accept := worker.detectedAccept(r.Header.Get("Accept"))
	xmlAPP := worker.registryServer.ToEurekaApp(serviceInfo)

	jsonApp := eurekaJSONAPP{
		APP: eurekaAPP{
			Name:      xmlAPP.Name,
			Instances: xmlAPP.Instances,
		},
	}
	rsp, err := worker.encodeByAcceptType(accept, jsonApp, xmlAPP)
	if err != nil {
		logger.Errorf("encode accept: %s failed: %v", accept, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	w.Header().Set("Content-Type", accept)
	w.Write(rsp)
}

func (worker *Worker) getAppInstance(w http.ResponseWriter, r *http.Request) {
	serviceName := chi.URLParam(r, "serviceName")
	if serviceName == "" {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("empty service name(app)"))
		return
	}
	instanceID := chi.URLParam(r, "instanceID")
	if instanceID == "" {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("empty instanceID"))
		return
	}

	serviceInfo, err := worker.registryServer.DiscoveryService(serviceName)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}

	if serviceInfo.Service.Name == serviceName && instanceID == serviceInfo.Ins.InstanceID {
		ins := worker.registryServer.ToEurekaInstanceInfo(serviceInfo)
		accept := worker.detectedAccept(w.Header().Get("Accept"))

		rsp, err := worker.encodeByAcceptType(accept, ins, ins)
		if err != nil {
			logger.Errorf("encode accept: %s failed: %v", accept, err)
			api.HandleAPIError(w, r, http.StatusInternalServerError, err)
			return
		}
		w.Header().Set("Content-Type", accept)
		w.Write(rsp)
		return
	}

	w.WriteHeader(http.StatusNotFound)
}

func (worker *Worker) getInstance(w http.ResponseWriter, r *http.Request) {
	instanceID := chi.URLParam(r, "instanceID")
	if instanceID == "" {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("empty instanceID"))
		return
	}
	serviceName := registrycenter.GetServiceName(instanceID)
	if len(serviceName) == 0 {
		api.HandleAPIError(w, r, http.StatusBadRequest, fmt.Errorf("unknown instanceID: %s", instanceID))
		return
	}

	serviceInfo, err := worker.registryServer.DiscoveryService(serviceName)
	if err != nil {
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	ins := worker.registryServer.ToEurekaInstanceInfo(serviceInfo)
	accept := worker.detectedAccept(r.Header.Get("Accept"))

	rsp, err := worker.encodeByAcceptType(accept, ins, ins)
	if err != nil {
		logger.Errorf("encode accept: %s failed: %v", accept, err)
		api.HandleAPIError(w, r, http.StatusInternalServerError, err)
		return
	}
	w.Header().Set("Content-Type", accept)
	w.Write(rsp)
}

func (worker *Worker) encodeByAcceptType(accept string, jsonSt interface{}, xmlSt interface{}) ([]byte, error) {
	switch accept {
	case registrycenter.ContentTypeJSON:
		return codectool.MarshalJSON(jsonSt)
	default:
		return xml.Marshal(xmlSt)
	}
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1537** (2026-12-25): **[Bug]: MQTTProxy publish API panics with a nil pointer when a member URL is invalid**
  *Symptoms*: **Describe the bug** Publishing a message through the MQTTProxy HTTP API panics when the URL of another cluster member cannot be parsed.  `Broker.requestTransfer` sets `req.Header` before checking the error from `http.NewRequest`, so `req` is nil when the URL is invalid. The API returns 500, and the message is not delivered to local clients or to any members not yet processed.  This can happen with a valid startup option: `--api-addr` accepts a service name as the port, for example `localhost:radan-http`, but a URL does not.  **To Reproduce** Steps to reproduce the behavior: 1. Start a two-member cluster. Start member `b` with a service name as its API port, for example `--api-addr localhost:radan-http` (8088 in `/etc/services`). 2. Create the MQTTProxy below through member `a`:    `curl -X POST --data-binary @mqtt.yaml http://localhost:2381/apis/v2/objects` 3. Publish a message through member `a`:    `curl -X POST -d '{"topic":"t","qos":1,"payload":"hi"}' http://localhost:2381/apis/v2/mqttproxy/mq/topics/publish` 4. See the 500 response:    `{"code":500,"message":"runtime error: invalid memory address or nil pointer dereference"}`  **Expected behavior** The invalid member is logged and skipped, and the message is still delivered to local clients and the other members.  **Version** main branch, commit 203ad0f4, built with Go 1.27.5  **Configuration** * Easegress Configuration  Two primary members on one machine, each with its own ports and directories. Member `b` uses `--api-

- **Issue #1535** (2026-12-25): **[Bug]: FileServer filter panics with "close of closed channel" on pipeline reload**
  *Symptoms*: **Describe the bug** Updating a Pipeline that contains a FileServer filter panics with `close of closed channel`.  `FileServer.Inherit` closes the previous generation, and then `Pipeline.Inherit` closes it again. The second close panics in `BufferPool.Close`.  The panic is recovered and traffic continues, but `Pipeline.Close` stops early, so other filters in the old pipeline may never be closed.  **To Reproduce** Steps to reproduce the behavior: 1. Start Easegress and save the two configurations below as `pipeline.yaml` and `server.yaml`. 2. Create both objects:    `curl -X POST --data-binary @pipeline.yaml http://localhost:2381/apis/v2/objects`    `curl -X POST --data-binary @server.yaml http://localhost:2381/apis/v2/objects` 3. Change `compress: ""` to `compress: "gzip"` in `pipeline.yaml`. 4. Update the pipeline:    `curl -X PUT --data-binary @pipeline.yaml http://localhost:2381/apis/v2/objects/demo-pipeline` 5. See the error in the server log.  **Expected behavior** The pipeline reloads without a panic, and the previous generation is closed only once.  **Version** main branch, commit 203ad0f4, built with Go 1.27.5  **Configuration** * Easegress Configuration  Single node. Only the name, ports and directories were changed from the defaults.  * HTTP server configuration ```yaml name: demo-server kind: HTTPServer port: 10080 https: false rules: - paths:   - pathPrefix: /     backend: demo-pipeline ```  * Pipeline Configuration ```yaml name: demo-pipeline kind: Pipeline filte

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

### Incident Patch 1: `67da733d` (2026-12-25)
**Commit Message**: fix(fileserver): don't close the previous generation in Inherit (#1536)

Reloading a pipeline with a FileServer filter panicked with "close of
closed channel", because both FileServer.Inherit and Pipeline.Inherit
closed the previous generation.

Leave closing to the pipeline, as the Filter interface requires, and add
tests for the filter and for a pipeline reload.

**File**: `pkg/filters/fileserver/fileserver.go` (modified, +0/-1)
```diff
@@ -161,7 +161,6 @@ func (f *FileServer) Init() {
 
 // Inherit inherits previous generation of FileServer.
 func (f *FileServer) Inherit(previousGeneration filters.Filter) {
-	previousGeneration.Close()
 	f.Init()
 }
 
```

**File**: `pkg/filters/fileserver/fileserver_test.go` (modified, +57/-0)
```diff
@@ -29,7 +29,10 @@ import (
 
 	"github.com/megaease/easegress/v2/pkg/context"
 	"github.com/megaease/easegress/v2/pkg/logger"
+	"github.com/megaease/easegress/v2/pkg/object/pipeline"
+	"github.com/megaease/easegress/v2/pkg/option"
 	"github.com/megaease/easegress/v2/pkg/protocols/httpprot"
+	"github.com/megaease/easegress/v2/pkg/supervisor"
 	"github.com/stretchr/testify/assert"
 )
 
@@ -349,3 +352,57 @@ func toWindowsPath(path string) string {
 	}
 	return newPath
 }
+
+func TestInheritKeepsPreviousGenerationOpen(t *testing.T) {
+	assert := assert.New(t)
+
+	prev := &FileServer{spec: &Spec{Root: t.TempDir()}}
+	prev.Init()
+
+	next := &FileServer{spec: &Spec{Root: t.TempDir()}}
+	next.Inherit(prev)
+	defer next.Close()
+
+	// The caller of Inherit owns the previous generation and closes it.
+	select {
+	case <-prev.pool.done:
+		assert.Fail("Inherit should not close the previous generation")
+	default:
+	}
+	assert.NotPanics(prev.Close)
+}
+
+func TestPipelineReload(t *testing.T) {
+	assert := assert.New(t)
+
+	yamlConfig := fmt.Sprintf(`
+name: pipeline
+kind: Pipeline
+filters:
+- name: fileserver
+  kind: FileServer
+  root: %q
+  index: ["index.html"]
+  hidden: [".git"]
+  tryFiles: ["{path}"]
+  cache:
+    cacheFileExtensionFilters:
+    - pattern: ["*.html"]
+      extension: [".html"]
+`, t.TempDir())
+
+	super := supervisor.NewMock(option.New(), nil, nil, nil, false, nil, nil)
+	prevSpec, err := super.NewSpec(yamlConfig)
+	assert.Nil(err)
+	nextSpec, err := super.NewSpec(yamlConfig)
+	assert.Nil(err)
+
+	prev := &pipeline.Pipeline{}
+	prev.Init(prevSpec, nil)
+
+	next := &pipeline.Pipeline{}
+	assert.NotPanics(func() {
+		next.Inherit(nextSpec, prev, nil)
+	})
+	next.Close()
+}
```

---

### Incident Patch 2: `234f4f0f` (2026-12-25)
**Commit Message**: fix(mqttproxy): check request error before setting headers (#1538)

requestTransfer set the headers before checking the error returned by
http.NewRequest. When a member URL could not be parsed, the request was
nil and publishing a message through the API panicked.

Check the error first, so the invalid member is logged and skipped and
the message still reaches the other members.

**File**: `pkg/object/mqttproxy/broker.go` (modified, +1/-1)
```diff
@@ -577,11 +577,11 @@ func (b *Broker) requestTransfer(span *model.SpanContext, egName, name string, d
 	}
 	for _, url := range urls {
 		req, err := http.NewRequest(http.MethodPost, url, bytes.NewBuffer(jsonData))
-		req.Header = header.Clone()
 		if err != nil {
 			logger.SpanErrorf(span, "make new request failed: %v", err)
 			continue
 		}
+		req.Header = header.Clone()
 		resp, err := http.DefaultClient.Do(req)
 		if err != nil {
 			logger.SpanErrorf(span, "http client send msg failed:%v", err)
```

**File**: `pkg/object/mqttproxy/mqtt_test.go` (modified, +44/-0)
```diff
@@ -27,6 +27,7 @@ import (
 	"math"
 	"net"
 	"net/http"
+	"net/http/httptest"
 	"reflect"
 	"strconv"
 	"sync"
@@ -1789,6 +1790,49 @@ func TestHTTPDeleteSession(t *testing.T) {
 	}
 }
 
+func TestHTTPTransferInvalidMemberURL(t *testing.T) {
+	assert := assert.New(t)
+
+	received := make(chan HTTPJsonData, 1)
+	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		data := HTTPJsonData{}
+		assert.Nil(codectool.DecodeJSON(r.Body, &data))
+		received <- data
+	}))
+	defer srv.Close()
+
+	// A service name is a valid port in the api-addr option, but not in a URL.
+	invalidURL, err := updatePort("http://localhost:2380", "localhost:http-alt")
+	assert.Nil(err)
+
+	broker := newBroker(getDefaultSpec(), newStorage(nil), &mockMuxMapper{}, func(_, _ string) (map[string]string, error) {
+		return map[string]string{
+			"invalid": invalidURL,
+			"valid":   srv.URL,
+		}, nil
+	})
+	defer broker.close()
+
+	jsonData, err := codectool.MarshalJSON(HTTPJsonData{Topic: "client", QoS: 1, Payload: "data"})
+	assert.Nil(err)
+	req := httptest.NewRequest(http.MethodPost, "/mqtt", bytes.NewReader(jsonData))
+	w := httptest.NewRecorder()
+
+	assert.NotPanics(func() {
+		broker.httpTopicsPublishHandler(w, req)
+	})
+	assert.Equal(http.StatusOK, w.Code)
+
+	// The invalid member is skipped, the valid one still gets the message.
+	select {
+	case data := <-received:
+		assert.Equal("client", data.Topic)
+		assert.True(data.Distributed)
+	case <-time.After(5 * time.Second):
+		assert.Fail("message not transferred to the valid member")
+	}
+}
+
 func TestHTTPTransferHeaderCopy(t *testing.T) {
 	done := make(chan bool, 2)
 
```

#### Recent Merged Pull Requests:
- **PR #1538** (2026-12-25): fix(mqttproxy): check request error before setting headers (@Thedarkmatter10)
- **PR #1536** (2026-12-25): fix(fileserver): don't close the previous generation in Inherit (@Thedarkmatter10)
- **PR #1534** (2026-12-22): Stop mergeObject from modifying the objects it merges (@basil-k-aji-dev)
- **PR #1533** (2026-12-22): Accept float arguments in the builder addf, subf, mulf and divf template functions (@basil-k-aji-dev)
- **PR #1532** (2026-12-17): fix: don't panic on an OIDCAdaptor redirectURI that can't be parsed (@bhavishyajain545)
- **PR #1531** (2026-12-10): [Snyk] Security upgrade golang from 1.27.3-alpine to 1.27.5-alpine (@caniszczyk)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
