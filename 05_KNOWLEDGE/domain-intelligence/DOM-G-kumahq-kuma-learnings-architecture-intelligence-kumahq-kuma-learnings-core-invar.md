# Domain G — Architecture Intelligence: Architecture Intelligence: kumahq-kuma-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kumahq-kuma-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T02:56:14.211Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kumahq-kuma-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kumahq-kuma-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T02:56:14.211Z`  
> **Learning ID**: `LEARN-EVO-kumahq-kuma-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kumahq-kuma-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kumahq-kuma-learnings.md`  
> **Source**: github ([https://github.com/kumahq/kuma](https://github.com/kumahq/kuma))  
> **Source Version**: `25c4fc45`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T02:55:21.020Z  
> **Learning ID**: `learn-github-kumahq-kuma`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): kumahq/kuma

> **Canonical Artifact**: `07_PROJECT_LEARNING/kumahq-kuma-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kumahq/kuma](https://github.com/kumahq/kuma))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-18T02:55:21.015Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kumahq/kuma`
- **Description**: 🐻 The multi-zone service mesh for containers, Kubernetes and VMs. Built with Envoy. CNCF Sandbox Project.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 4026 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `app/cni/pkg/cni/utils_linux.go`
```
package cni

import (
	"bytes"
	"io"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"unicode"

	"github.com/pkg/errors"
)

// PidOf Find process(es) with a specified name (string match)
// copied from https://github.com/kubernetes/kubernetes/blob/v1.24.3/pkg/util/procfs/procfs_linux.go#L99
// with small modifications
// and return their pid(s)
func pidOf(name string) (string, error) {
	pids := getPids(name)

	switch {
	case name == "":
		return "", errors.New("it's not possible to search for PID of process with no name")
	case len(pids) == 0:
		return "", errors.Errorf("couldn't find PID for '%s'", name)
	case len(pids) > 1:
		return "", errors.Errorf("more than one process '%s' running on a node, this should not happen", name)
	default:
		return strconv.Itoa(pids[0]), nil
	}
}

// we don't need regex so this is changed to "string"
func getPids(name string) []int {
	var pids []int

	if name == "" {
		return nil
	}

	dirFD, err := os.Open("/proc")
	if err != nil {
		return nil
	}
	defer dirFD.Close()

	for {
		// Read a small number at a time in case there are many entries, we don't want to
		// allocate a lot here.
		ls, err := dirFD.Readdir(10)
		if err == io.EOF {
			break
		}
		if err != nil {
			return nil
		}

		for _, entry := range ls {
			if !entry.IsDir() {
				continue
			}

			// If the directory is not a number (i.e. not a PID), skip it
			pid, err := strconv.Atoi(entry.Name())
			if err != nil {
				continue
			}

			cmdline, err := os.ReadFile(filepath.Join("/proc", strconv.Itoa(pid), "cmdline")) // #nosec G703 -- pid is validated integer, path is safe
			if err != nil {
				continue
			}

			// The bytes we read have '\0' as a separator for the command line
			parts := bytes.SplitN(cmdline, []byte{0}, 2)
			if len(parts) == 0 {
				continue
			}
			// Split the command line itself we are interested in just the first part
			exe := strings.FieldsFunc(string(parts[0]), func(c rune) bool {
				return unicode.IsSpace(c) || c == ':'
			})
			if len(exe) == 0 {
				continue
			}
			// Check if the name of the executable is what we are looking for
			if name == exe[0] {
				// Grab the PID from the directory path
				pids = append(pids, pid)
			}
		}
	}

	return pids
}

```

### Core Architecture Module: `app/cni/pkg/install/utils.go`
```
package install

import (
	"encoding/json"
	"os"

	"github.com/go-logr/logr"

	"github.com/kumahq/kuma/v3/pkg/core"
	kuma_log "github.com/kumahq/kuma/v3/pkg/log"
)

func parseFileToHashMap(file string) (map[string]any, error) {
	contents, err := os.ReadFile(file)
	if err != nil {
		return nil, err
	}

	return parseBytesToHashMap(contents)
}

func parseBytesToHashMap(bytes []byte) (map[string]any, error) {
	var parsed map[string]any
	err := json.Unmarshal(bytes, &parsed)
	if err != nil {
		return nil, err
	}
	return parsed, nil
}

func CreateNewLogger(name string, logLevel kuma_log.LogLevel) logr.Logger {
	// kubelet expects a specific JSON on stdout, so we're using stderr in CNI
	return core.NewLoggerTo(os.Stderr, logLevel).WithName(name)
}

func SetLogLevel(logger *logr.Logger, level string, name string) error {
	logLevel, err := kuma_log.ParseLogLevel(level)
	if err != nil {
		return err
	}

	*logger = CreateNewLogger(name, logLevel)
	return nil
}

```

### Core Architecture Module: `app/kuma-ui/pkg/resources/data/mockServiceWorker.js`
```
/* eslint-disable */
/* tslint:disable */

/**
 * Mock Service Worker.
 * @see https://github.com/mswjs/msw
 * - Please do NOT modify this file.
 */

const PACKAGE_VERSION = '3.0.1'
const INTEGRITY_CHECKSUM = '5cd5cf8b54c3a90f82960cedcd637772'
const IS_MOCKED_RESPONSE = Symbol('isMockedResponse')

const activeClientIds = new Set()
/**
 * @type {Map<string, Set<Promise<Response>>>}
 */
const pendingRequests = new Map()

addEventListener('install', function () {
  self.skipWaiting()
})

addEventListener('activate', function (event) {
  event.waitUntil(self.clients.claim())
})

addEventListener('message', function (event) {
  const clientId = Reflect.get(event.source || {}, 'id')

  if (!clientId || !self.clients) {
    return
  }

  event.waitUntil(
    (async () => {
      if (event.data === 'CLIENT_CLOSE') {
        const allClients = await self.clients.matchAll({
          type: 'window',
        })

        activeClientIds.delete(clientId)

        // Await any pending requests from the closing client.
        // This makes sure that those requests are handled and not passthrough.
        const pending = pendingRequests.get(clientId)
        if (pending != null && pending.size > 0) {
          await Promise.allSettled(pending)
        }
        pendingRequests.delete(clientId)

        const remainingClients = allClients.filter((client) => {
          return client.id !== clientId
        })

        // Unregister itself when there are no more clients
        if (remainingClients.length === 0) {
          await self.registration.unregister()
        }

        const client = await self.clients.get(clientId)

        if (client != null) {
          await sendToClient(client, {
            type: 'CLIENT_CLOSED',
          })
        }

        return
      }

      /**
       * @note Check for the client AFTER handling "CLIENT_CLOSE".
       * This prevents early return on "!client" in case the page has reloaded
       * and disassociated itself from the worker. This ensures self-unregistration
       * still fires for those pages.
       */
      const client = await self.clients.get(clientId)

      if (!client) {
        return
      }

      switch (event.data) {
        case 'KEEPALIVE_REQUEST': {
          await sendToClient(client, {
            type: 'KEEPALIVE_RESPONSE',
          })
          break
        }

        case 'INTEGRITY_CHECK_REQUEST': {
          await sendToClient(client, {
            type: 'INTEGRITY_CHECK_RESPONSE',
            payload: {
              packageVersion: PACKAGE_VERSION,
              checksum: INTEGRITY_CHECKSUM,
            },
          })
          break
        }

        case 'MOCK_ACTIVATE': {
          activeClientIds.add(clientId)

          await sendToClient(client, {
            type: 'MOCKING_ENABLED',
            payload: {
              client: {
                id: client.id,
                frameType: client.frameType,
              },
            },
          })
          break
        }
      }
    })(),
  )
})

addEventListener('fetch', function (event) {
  // Opening the DevTools triggers the "only-if-cached" request
  // that cannot be handled by the worker. Bypass such requests.
  if (
    event.request.cache === 'only-if-cached' &&
    event.request.mode !== 'same-origin'
  ) {
    return
  }

  // Bypass all requests when there are no active clients.
  // Prevents the self-unregistered worked from handling requests
  // after it's been terminated (still remains active until the next reload).
  if (activeClientIds.size === 0) {
    return
  }

  const requestId = crypto.randomUUID()
  event.respondWith(handleRequest(event, requestId))
})

/**
 * @param {FetchEvent} event
 * @param {string} requestId
 */
async function handleRequest(event, requestId) {
  const client = await resolveMainClient(event)
  const requestCloneForEvents = event.request.clone()

  const responsePromise = getResponse(event, client, requestId)

  if (client != null) {
    let pending = pendingRequests.get(client.id)

    if (pending == null) {
      pendingRequests.set(client.id, (pending = new Set()))
    }

    pending.add(responsePromise)
    responsePromise
      .finally(() => pending.delete(responsePromise))
      .catch(() => {})
  }

  let response

  try {
    response = await responsePromise
  } catch (error) {
    // The request has settled without a response (e.g. a passthrough
    // request failed with a network error). Notify the client so it
    // can release the resources associated with this request.
    if (client && activeClientIds.has(client.id)) {
      sendToClient(client, {
        type: 'REQUEST_ERROR',
        payload: {
          request: {
            id: requestId,
          },
          error: serializeError(error),
        },
      })
    }

    throw error
  }

  // Send back the response clone for the "response:*" life-cycle events.
  // Ensure MSW is active and ready to handle the message, otherwise
  // this message will pend indefinitely.
  if (client && activeClientIds.has(client.id)) {
    const serializedRequest = await serializeRequest(requestCloneForEvents)

    // Omit the body of server-sent event stream responses.
    // Cloning such responses would prevent client-side stream cancelations
    // from reaching the original stream (a teed stream only cancels its
    // source once both of its branches cancel) and would buffer the
    // entire stream into the unconsumed clone indefinitely.
    const isEventStreamResponse = response.headers
      .get('content-type')
      ?.toLowerCase()
      .startsWith('text/event-stream')

    // Clone the response so both the client and the library could consume it.
    const responseClone = isEventStreamResponse ? null : response.clone()

    sendToClient(
      client,
      {
        type: 'RESPONSE',
        payload: {
          isMockedResponse: IS_MOCKED_RESPONSE in response,
          request: {
            id: requestId,
            ...serializedRequest,
          },
          response: {
            type: response.type,
            status: response.status,
            statusText: response.statusText,
            headers: Object.fromEntries(response.headers.entries()),
            body: responseClone ? responseClone.body : null,
          },
        },
      },
      responseClone && responseClone.body
        ? [serializedRequest.body, responseClone.body]
        : [],
    )
  }

  return response
}

/**
 * Resolve the main client for the given event.
 * Client that issues a request doesn't necessarily equal the client
 * that registered the worker. It's with the latter the worker should
 * communicate with during the response resolving phase.
 * @param {FetchEvent} event
 * @returns {Promise<Client | undefined>}
 */
async function resolveMainClient(event) {
  const client = await self.clients.get(event.clientId)

  if (activeClientIds.has(event.clientId)) {
    return client
  }

  if (client?.frameType === 'top-level') {
    return client
  }

  const allClients = await self.clients.matchAll({
    type: 'window',
  })

  return allClients
    .filter((client) => {
      // Get only those clients that are currently visible.
      return client.visibilityState === 'visible'
    })
    .find((client) => {
      // Find the client ID that's recorded in the
      // set of clients that have registered the worker.
      return activeClientIds.has(client.id)
    })
}

/**
 * @param {FetchEvent} event
 * @param {Client | undefined} client
 * @param {string} requestId
 * @returns {Promise<Response>}
 */
async function getResponse(event, client, requestId) {
  // Clone the request because it might've been already used
  // (i.e. its body has been read and sent to the client).
  const requestClone = event.request.clone()

  /**
   * @param {{ request?: { headers?: Array<[string, string]> } }} [data]
   */
  function passthrough(data) {
    const headers = new Headers()
    const requestHeaders = data?.request?.headers

    if (Array.isArray(requestHeaders)) {
      // Apply the request headers provided by the client.
      // Those reflect any modifications made in the request handlers.
      // Use ".append()" to support multiple headers with the same name.
      for (const [name, value] of requestHeaders) {
        headers.append(name, value)
      }
    } else {
      for (const [name, value] of requestClone.headers) {
        headers.append(name, value)
      }
    }

    // Remove the "accept" header value that marked this request as passthrough.
    // This prevents request alteration and also keeps it compliant with the
    // user-defined CORS policies.
    const acceptHeader = headers.get('accept')
    if (acceptHeader) {
      const values = acceptHeader.split(',').map((value) => value.trim())
      const filteredValues = values.filter(
        (value) => value !== 'msw/passthrough',
      )

      if (filteredValues.length > 0) {
        headers.set('accept', filteredValues.join(', '))
      } else {
        headers.delete('accept')
      }
    }

    return fetch(requestClone, { headers })
  }

  // Bypass mocking when the client is not active.
  if (!client) {
    return passthrough()
  }

  // Bypass initial page load requests (i.e. static assets).
  // The absence of the immediate/parent client in the map of the active clients
  // means that MSW hasn't dispatched the "MOCK_ACTIVATE" event yet
  // and is not ready to handle requests.
  if (!activeClientIds.has(client.id)) {
    return passthrough()
  }

  // Notify the client that a request has been intercepted.
  const serializedRequest = await serializeRequest(event.request)
  const clientMessage = await sendToClient(
    client,
    {
      type: 'REQUEST',
      payload: {
        id: requestId,
        ...serializedRequest,
      },
    },
    [serializedRequest.body],
  )

  switch (clientMessage.type) {
    case 'MOCK_RESPONSE': {
      return respondWithMock(clientMessage.data, event)
    }

    case 'PASSTHROUGH': {
  
```

### Core Architecture Module: `app/kumactl/cmd/install/render_files.go`
```
package install

import (
	"bytes"
	"io"
	"text/template"

	"github.com/Masterminds/sprig/v3"
	"github.com/pkg/errors"

	"github.com/kumahq/kuma/v3/pkg/util/data"
)

type templateFilter interface {
	Filter(name string) bool
}

func renderFilesWithFilter(templates []data.File, args any, newRenderer func(data.File) (templateRenderer, error), filter templateFilter) ([]data.File, error) {
	renderedFiles := make([]data.File, len(templates))

	for i, template := range templates {
		if !filter.Filter(template.FullPath) {
			continue
		}
		renderer, err := newRenderer(template)
		if err != nil {
			return nil, err
		}
		var buf bytes.Buffer
		if err := renderer.Execute(&buf, args); err != nil {
			return nil, err
		}
		renderedFiles[i].Data = buf.Bytes()
	}

	return renderedFiles, nil
}

type templateRenderer interface {
	Execute(w io.Writer, data any) error
}

func simpleTemplateRenderer(text data.File) (templateRenderer, error) {
	tmpl, err := template.New("").Funcs(sprig.TxtFuncMap()).Parse(string(text.Data))
	if err != nil {
		return nil, errors.Wrap(err, "Failed to parse k8s resource template")
	}
	return tmpl, nil
}

type NoneFilter struct{}

func (f NoneFilter) Filter(name string) bool {
	return true
}

```

### Core Architecture Module: `app/kumactl/cmd/install/render_helm_files.go`
```
package install

import (
	"bytes"
	"fmt"
	"io"
	"log"
	"reflect"
	"regexp"
	"sort"
	"strings"

	"github.com/pkg/errors"
	chartcommon "helm.sh/helm/v4/pkg/chart/common"
	chartcommonutil "helm.sh/helm/v4/pkg/chart/common/util"
	"helm.sh/helm/v4/pkg/chart/loader/archive"
	chartv2 "helm.sh/helm/v4/pkg/chart/v2"
	"helm.sh/helm/v4/pkg/chart/v2/loader"
	chartv2util "helm.sh/helm/v4/pkg/chart/v2/util"
	"helm.sh/helm/v4/pkg/engine"
	"k8s.io/client-go/rest"

	"github.com/kumahq/kuma/v3/pkg/util/data"
)

func labelRegex(label string) *regexp.Regexp {
	return regexp.MustCompile("(?m)[\r\n]+^.*" + label + ".*$")
}

var stripLabelsRegexps = []*regexp.Regexp{
	labelRegex("app\\.kubernetes\\.io/managed-by"),
	labelRegex("helm\\.sh/chart"),
	labelRegex("app\\.kubernetes\\.io/version"),
}

var kumaSystemNamespace = func(namespace string) string {
	return fmt.Sprintf(`
apiVersion: v1
kind: Namespace
metadata:
  name: %s
  labels:
    kuma.io/sidecar-injection: "false"
`, namespace)
}

type onlyWriteWarnings struct {
	writer io.Writer
}

func (w onlyWriteWarnings) Write(p []byte) (int, error) {
	if bytes.HasPrefix(p, []byte("Warning:")) {
		return w.writer.Write(p)
	}
	return io.Discard.Write(p)
}

func renderHelmFiles(
	templates []data.File,
	namespace string,
	overrideValues chartcommon.Values,
	kubeClientConfig *rest.Config,
	capabilities chartcommon.Capabilities,
) ([]data.File, error) {
	kumaChart, err := loadCharts(templates)
	if err != nil {
		return nil, errors.Errorf("Failed to load charts: %s", err)
	}

	// This is necessary because ProcessDependencies can output warnings as well
	// as trash
	writer := log.Writer()
	log.SetOutput(onlyWriteWarnings{writer: writer})
	if err := chartv2util.ProcessDependencies(kumaChart, overrideValues); err != nil {
		return nil, errors.Errorf("Failed to process dependencies: %s", err)
	}
	log.SetOutput(writer)

	options := generateReleaseOptions(kumaChart.Metadata.Name, namespace)

	valuesToRender, err := chartcommonutil.ToRenderValues(kumaChart, overrideValues, options, &capabilities)
	if err != nil {
		return nil, errors.Errorf("Failed to render values: %s", err)
	}

	var files map[string]string
	if kubeClientConfig == nil {
		files, err = engine.Render(kumaChart, valuesToRender)
	} else {
		files, err = engine.RenderWithClient(kumaChart, valuesToRender, kubeClientConfig)
	}
	if err != nil {
		return nil, errors.Errorf("Failed to render templates: %s", err)
	}
	files["namespace.yaml"] = kumaSystemNamespace(namespace)

	return postRender(kumaChart, files), nil
}

func loadCharts(templates []data.File) (*chartv2.Chart, error) {
	var files []*archive.BufferedFile

	for _, template := range templates {
		files = append(files, &archive.BufferedFile{
			Name: template.FullPath,
			Data: template.Data,
		})
	}

	var fileteredFiles []*archive.BufferedFile
	for _, f := range files {
		if strings.Contains(f.Name, "templates/pre-") || strings.Contains(f.Name, "templates/post-") {
			continue
		}
		fileteredFiles = append(fileteredFiles, f)
	}

	return loader.LoadFiles(fileteredFiles)
}

func generateOverrideValues(args any, helmValuesPrefix string) map[string]any {
	overrideValues := map[string]any{}

	v := reflect.ValueOf(args)
	t := v.Type()
	for field := range t.Fields() {
		name := field.Name
		value := v.FieldByName(name)
		tag := field.Tag.Get("helm")

		splitTag := strings.Split(tag, ",")
		if len(splitTag) == 0 {
			continue
		}

		var omitEmpty bool
		for _, tagSplit := range splitTag[0:] {
			omitEmpty = omitEmpty || tagSplit == "omitempty"
		}

		if omitEmpty && value.IsZero() {
			continue
		}

		valuePath := strings.Split(splitTag[0], ".")
		tagCount := len(valuePath)

		root := overrideValues

		for i := 0; i < tagCount-1; i++ {
			n := valuePath[i]

			if _, ok := root[n]; !ok {
				root[n] = map[string]any{}
			}
			root = root[n].(map[string]any)
		}
		root[valuePath[tagCount-1]] = adjustType(value.Interface())
	}

	if helmValuesPrefix != "" {
		return map[string]any{
			helmValuesPrefix: overrideValues,
		}
	}

	return overrideValues
}

// If the parameter value is map it has to be of a type map[string]interface{} therefore we need to convert it
func adjustType(value any) any {
	if m, ok := value.(map[string]string); ok {
		result := map[string]any{}
		for k, v := range m {
			result[k] = v
		}
		return result
	}
	return value
}

func generateReleaseOptions(name, namespace string) chartcommon.ReleaseOptions {
	return chartcommon.ReleaseOptions{
		Name:      name,
		Namespace: namespace,
		Revision:  1,
		IsInstall: true,
		IsUpgrade: false,
	}
}

func postRender(loadedChart *chartv2.Chart, files map[string]string) []data.File {
	result := []data.File{}

	for _, crd := range loadedChart.CRDObjects() {
		result = append(result, data.File{
			Data: crd.File.Data,
			Name: crd.Name,
		})
	}

	// sorted map of files to ensure consistency of the output
	keys := make([]string, 0, len(files))
	for k := range files {
		keys = append(keys, k)
	}
	sort.Strings(keys)

	for _, k := range keys {
		if strings.HasSuffix(k, "yaml") {
			content := files[k]

			// strip Helm Chart specific labels
			for _, stripRegEx := range stripLabelsRegexps {
				content = stripRegEx.ReplaceAllString(content, "")
			}

			result = append(result, data.File{
				Data: []byte(content),
				Name: k,
			})
		}
	}

	return result
}

```

### Core Architecture Module: `app/kumactl/pkg/cmd/util.go`
```
package cmd

import "github.com/spf13/cobra"

// RunParentPreRunE checks if the parent command has a PersistentPreRunE set and
// executes it. This is for use in PersistentPreRun and is necessary because
// only the first PersistentPreRun* of the command's ancestors is executed by
// cobra.
func RunParentPreRunE(cmd *cobra.Command, args []string) error {
	if p := cmd.Parent(); p != nil && p.PersistentPreRunE != nil {
		if err := p.PersistentPreRunE(p, args); err != nil {
			return err
		}
	}
	return nil
}

```

### Core Architecture Module: `pkg/cmd/util.go`
```
package cmd

import (
	"context"

	"github.com/kumahq/kuma/v3/pkg/core"
)

type RunCmdOpts struct {
	// Stop signals are SIGINT and SIGTERM
	// We can start graceful shutdown when first context is closed and forcefully stop when the second one is closed.
	// Note that the handler closes usr2Received as soon as SIGTERM has been
	// received, exactly one SIGUSR2 is buffered and notifications are
	// non-blocking, so the guarantee is that at least one SIGUSR2 is delivered.
	SetupSignalHandler func() (firstStopSignalReceived context.Context, secondStopSignalReceived context.Context, usr2Received <-chan struct{})
}

var DefaultRunCmdOpts = RunCmdOpts{
	SetupSignalHandler: core.SetupSignalHandler,
}

```

### Core Architecture Module: `pkg/config/core/config.go`
```
package core

import "github.com/pkg/errors"

type EnvironmentType = string

const (
	KubernetesEnvironment EnvironmentType = "kubernetes"
	UniversalEnvironment  EnvironmentType = "universal"
)

// Control Plane mode

type CpMode = string

const (
	Zone   CpMode = "zone"
	Global CpMode = "global"
)

// ValidateCpMode to check modes of kuma-cp
func ValidateCpMode(mode CpMode) error {
	if mode != Zone && mode != Global {
		return errors.Errorf("invalid mode. Available modes: %s, %s", Zone, Global)
	}
	return nil
}

```

### Core Architecture Module: `pkg/config/core/resources/apis/config.go`
```
package apis

import (
	"time"

	config_types "github.com/kumahq/kuma/v3/pkg/config/types"
)

type Config struct {
	// List of enabled core resources
	Enabled []string `json:"enabled" envconfig:"KUMA_CORE_RESOURCES_ENABLED" default:""`
	// Status of core resources
	Status ConfigStatus `json:"status"`
}

type ConfigStatus struct {
	// How often we compute status of MeshMultiZoneService
	MeshMultiZoneServiceInterval config_types.Duration `json:"meshMultiZoneServiceInterval" envconfig:"KUMA_CORE_RESOURCES_STATUS_MESH_MULTI_ZONE_SERVICE_INTERVAL"`
	// How often we compute status of MeshService
	MeshServiceInterval config_types.Duration `json:"meshServiceInterval" envconfig:"KUMA_CORE_RESOURCES_STATUS_MESH_SERVICE_INTERVAL"`
	// How often we compute status of MeshIdentity
	MeshIdentityInterval config_types.Duration `json:"meshIdentityInterval" envconfig:"KUMA_CORE_RESOURCES_STATUS_MESH_IDENTITY_INTERVAL"`
	// How often we compute status of Workload
	WorkloadInterval config_types.Duration `json:"workloadInterval" envconfig:"KUMA_CORE_RESOURCES_STATUS_WORKLOAD_INTERVAL"`
	// How often we compute status of MeshOpenTelemetryBackend
	MeshOpenTelemetryBackendInterval config_types.Duration `json:"meshOpenTelemetryBackendInterval" envconfig:"KUMA_CORE_RESOURCES_STATUS_MESH_OPEN_TELEMETRY_BACKEND_INTERVAL"`
}

func Default() *Config {
	return &Config{
		Enabled: DefaultEnabled,
		Status: ConfigStatus{
			MeshMultiZoneServiceInterval:     config_types.Duration{Duration: 5 * time.Second},
			MeshServiceInterval:              config_types.Duration{Duration: 5 * time.Second},
			MeshIdentityInterval:             config_types.Duration{Duration: 5 * time.Second},
			WorkloadInterval:                 config_types.Duration{Duration: 5 * time.Second},
			MeshOpenTelemetryBackendInterval: config_types.Duration{Duration: 5 * time.Second},
		},
	}
}

func (c *Config) PostProcess() error {
	return nil
}

func (c *Config) Sanitize() {
}

func (c *Config) Validate() error {
	return nil
}

```

### Core Architecture Module: `pkg/config/core/resources/apis/zz_generated.policies.go`
```
// Generated by tools/policy-gen
// Run "make generate" to update this file.

package apis

var DefaultEnabled = []string{
	"hostnamegenerators",
	"meshexternalservices",
	"meshidentities",
	"meshmultizoneservices",
	"meshopentelemetrybackends",
	"meshservices",
	"meshtrusts",
	"meshzoneaddresses",
	"workloads",
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #19604** (2026-12-17): **feat(tls): pin TLS 1.3 and FedRAMP mTLS suites - revert**
  *Symptoms*: Reverts kumahq/kuma#19599

- **Issue #19603** (2026-12-17): **docs(agents): upgrade notes ship to master**
  *Symptoms*: ## Motivation  kuma.io renders the upgrade notes for every docs version from master's `UPGRADE.md`, and the docs workflow copies that file into the site only when the branch is `master`. A note added only on a release branch therefore never reaches the site, so the users of that release cannot see it. The existing rule tells agents where the section goes on the branch they work on, with nothing tying a release-branch note back to master.  Before this change:  - the `UPGRADE.md` rule named only the next minor on the current branch - a note that shipped on a release branch stayed off kuma.io  After this change:  - the rule states that the site reads master's `UPGRADE.md`, so a release-branch note also lands on master under that branch's next patch release  > Changelog: skip  ## Implementation information  One bullet added to the Gotchas list in `AGENTS.md`, next to the existing `UPGRADE.md` sections rule, naming `.github/workflows/update-docs.yaml` as the reason.  ## Supporting documentation  `Fixes #19602`, which records the docs-side gap: the upgrade-notes page embeds `UPGRADE.md` without a version segment. 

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

### Incident Patch 1: `25c4fc45` (2026-12-17)
**Commit Message**: feat(tls): pin TLS 1.3 and FedRAMP mTLS suites - revert (#19604)

**File**: `.claude/rules/testing.md` (modified, +0/-5)
```diff
@@ -26,11 +26,6 @@ Use dot imports for Ginkgo/Gomega:
 
 Update all golden files: `UPDATE_GOLDEN_FILES=true make test`
 
-E2E goldens under `test/e2e_env/**/testdata/` are generated, never hand-written: regenerate them with `make test/e2e-golden-files-universal UPDATE_GOLDEN_FILES=true GINKGO_E2E_TEST_FLAGS="--focus-file=<suite>"`.
-Each one carries a generated `diff` patch next to the xDS content, so a hand edit is lost on the next regeneration.
-An update run that writes a golden before the control plane has seen the `kuma.io/effect: shadow` policy pins the pre-policy state, with `"diff": []`.
-Check that a shadow-policy spec still carries a non-empty `diff` before committing a batch: with an empty one the spec passes while asserting nothing.
-
 ## Table-driven tests
 
 Use `DescribeTable`/`Entry` for parameterized tests:
```

**File**: `AGENTS.md` (modified, +0/-3)
```diff
@@ -146,9 +146,6 @@ Uses `mise` (config: `mise.toml`). Install via `make install`. Includes: buf, gi
 
 ## Gotchas
 
-- **e2e goldens**: regenerate `test/e2e_env/**/testdata/*.golden.json` only with `make test/e2e-golden-files-universal UPDATE_GOLDEN_FILES=true GINKGO_E2E_TEST_FLAGS="--focus-file=<suite>"`, never by hand - the `diff` array is generated.
-- **e2e goldens, shadow policies**: an update run that writes a golden before the control plane has seen the `kuma.io/effect: shadow` policy pins the pre-policy state, with `"diff": []`; check that a shadow-policy spec still carries a non-empty `diff` before committing a batch, because the spec then passes while asserting nothing.
-- **Stale `GOROOT`**: with `GOROOT` exported to an older mise Go, every `make` build dies with `compile: version "goX" does not match go tool version "goY"`; run `env -u GOROOT make ...`.
 - **RBAC gate**: if `deployments/` RBAC manifests change, `UPGRADE.md` must also be updated or `make check` fails
 - **`UPGRADE.md` sections**: never add notes to a released version's section (check `git tag -l 'v*'`). On `master`, use the next minor as `## Upgrade to \`X.Y.x\`` (e.g. `3.1.x` after `3.0.0` ships), creating it above the newest section if missing
 - **`UPGRADE.md` reaches the site from `master` only**: kuma.io renders the upgrade notes for every docs version from master's `UPGRADE.md` (`.github/workflows/update-docs.yaml` copies it into the site only when the branch is `master`), so a note that ships on a release branch also goes on `master`, under that branch's next patch release (e.g. `## Upgrade to \`2.14.8\``), or the users of that release never see it
```

**File**: `UPGRADE.md` (modified, +0/-14)
```diff
@@ -37,20 +37,6 @@ Check your `ContainerPatch` resources and custom probes or hooks, and switch the
 With native sidecars, the injected `preStop` hook now runs `/usr/bin/kuma-dp drain` instead of `killall -USR2 kuma-dp`, so a custom sidecar image must be at least this version.
 `cni.delayStartupSeconds` must be a whole number of seconds, values like `10s` or `1.5` are rejected when rendering the chart.
 
-### FedRAMP cipher suites for mesh mTLS and the control plane
-
-Every mesh mTLS context and every Kuma server now lists the four ECDHE AES-GCM suites, without ChaCha20-Poly1305 and without the `TLS_RSA_*` suites.
-The version range does not change: no minimum moves above `TLSv1_2`, so a peer that has not restarted yet keeps connecting.
-`general.tlsCipherSuites` stays `[]`, so a per-server list keeps applying.
-TLS 1.3 suites cannot be pinned in Envoy or in Go, so ChaCha20-Poly1305 stays negotiable at TLS 1.3 unless the crypto module is a FIPS one.
-
-**Action required**
-
-- A TLS 1.2 client limited to a CBC or `TLS_RSA_*` suite no longer reaches the Kuma servers: set that server's `tlsCipherSuites` back.
-- A Prometheus scraping a meshmetric listener with `tls.mode: ProvidedTLS` at TLS 1.2 has to offer one of the four suites: that listener has no `tlsCipherSuites` to set back.
-- A `MeshTLS` policy that lists only suites outside the list cannot reach a peer whose policy leaves `tlsCiphers` unset: add a FedRAMP suite to that policy.
-- A `general.tlsMinVersion` above a per-server `tlsMaxVersion` stops the control plane at startup instead of leaving a range no handshake can satisfy.
-
 ## Upgrade to `3.0.0`
 
 ### System namespace is labeled on every Helm upgrade
```

**File**: `api/common/v1alpha1/tls/tls.go` (modified, +0/-12)
```diff
@@ -109,15 +109,3 @@ var AllCiphers = []string{
 	string(EcdheRsaAes256GcmSha384),
 	string(EcdheRsaChacha20Poly1305),
 }
-
-// FedRAMPCiphers are the TLS 1.2 cipher suites the FedRAMP cryptography
-// baseline allows: ECDHE key exchange with AES-GCM, no ChaCha20-Poly1305 and
-// no TLS_RSA_* suites. They are the default for every mesh mTLS connection,
-// and a MeshTLS policy can override them. TLS 1.3 negotiates its own suites
-// and is unaffected.
-var FedRAMPCiphers = []TlsCipher{
-	EcdheEcdsaAes128GcmSha256,
-	EcdheRsaAes128GcmSha256,
-	EcdheEcdsaAes256GcmSha384,
-	EcdheRsaAes256GcmSha384,
-}
```

**File**: `api/common/v1alpha1/tls/tls_test.go` (removed, +0/-22)
```diff
@@ -1,22 +0,0 @@
-package tls_test
-
-import (
-	"testing"
-
-	common_tls "github.com/kumahq/kuma/v3/api/common/v1alpha1/tls"
-)
-
-func TestFedRAMPCiphersAreSelectable(t *testing.T) {
-	if len(common_tls.FedRAMPCiphers) != 4 {
-		t.Fatalf("expected 4 FedRAMP cipher suites, got %d", len(common_tls.FedRAMPCiphers))
-	}
-	all := map[string]bool{}
-	for _, cipher := range common_tls.AllCiphers {
-		all[cipher] = true
-	}
-	for _, name := range common_tls.FedRAMPCiphers {
-		if !all[string(name)] {
-			t.Errorf("cipher %q is not part of AllCiphers, a MeshTLS policy could not select it", name)
-		}
-	}
-}
```

**File**: `docs/generated/raw/kuma-cp.yaml` (modified, +6/-40)
```diff
@@ -134,11 +134,7 @@ monitoringAssignmentServer:
   # Maximum TLS version for the MADS server, overridden by general.tlsMaxVersion when non-empty.
   tlsMaxVersion: # ENV: KUMA_MONITORING_ASSIGNMENT_SERVER_TLS_MAX_VERSION
   # TLS cipher suites for the MADS server, overridden by general.tlsCipherSuites when non-empty.
-  tlsCipherSuites: # ENV: KUMA_MONITORING_ASSIGNMENT_SERVER_TLS_CIPHER_SUITES
-    - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
-    - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
-    - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
-    - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
+  tlsCipherSuites: [] # ENV: KUMA_MONITORING_ASSIGNMENT_SERVER_TLS_CIPHER_SUITES
 # Envoy XDS server configuration
 xdsServer:
   # Interval for re-generating configuration for Dataplanes connected to the Control Plane
@@ -184,11 +180,7 @@ apiServer:
     # Maximum TLS version for the HTTPS API server, overridden by general.tlsMaxVersion when non-empty.
     tlsMaxVersion: # ENV: KUMA_API_SERVER_HTTPS_TLS_MAX_VERSION
     # TLS cipher suites for the HTTPS API server, overridden by general.tlsCipherSuites when non-empty.
-    tlsCipherSuites: # ENV: KUMA_API_SERVER_HTTPS_TLS_CIPHER_SUITES
-      - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
-      - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
-      - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
-      - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
+    tlsCipherSuites: [] # ENV: KUMA_API_SERVER_HTTPS_TLS_CIPHER_SUITES
     # If true, then HTTPS connection will require client cert.
     requireClientCert: false # ENV: KUMA_API_SERVER_HTTPS_REQUIRE_CLIENT_CERT
   # Api Server Authentication configuration
@@ -268,16 +260,6 @@ runtime:
       # TLS certificate file must be named `tls.crt`.
       # TLS key file must be named `tls.key`.
       certDir: # ENV: kuma_runtime_kubernetes_admission_server_cert_dir
-      # TlsMinVersion defines the minimum TLS version to be used, overridden by general.tlsMinVersion when non-empty.
-      tlsMinVersion: "TLSv1_2" # ENV: KUMA_RUNTIME_KUBERNETES_ADMISSION_SERVER_TLS_MIN_VERSION
-      # TlsMaxVersion defines the maximum TLS version to be used, overridden by general.tlsMaxVersion when non-empty.
-      tlsMaxVersion: # ENV: KUMA_RUNTIME_KUBERNETES_ADMISSION_SERVER_TLS_MAX_VERSION
-      # TlsCipherSuites defines the list of ciphers to use, overridden by general.tlsCipherSuites when non-empty.
-      tlsCipherSuites: # ENV: KUMA_RUNTIME_KUBERNETES_ADMISSION_SERVER_TLS_CIPHER_SUITES
-        - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
-        - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
-        - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
-        - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
     # Injector defines configuration of a Kuma Sidecar Injector.
     injector:
       # if true runs kuma-cp in CNI compatible mode
@@ -594,11 +576,7 @@ multizone:
       # TlsMaxVersion the maximum version of TLS
       tlsMaxVersion: # ENV: KUMA_MULTIZONE_GLOBAL_KDS_TLS_MAX_VERSION
       # TlsCipherSuites the list of cipher suites
-      tlsCipherSuites: # ENV: KUMA_MULTIZONE_GLOBAL_KDS_TLS_CIPHER_SUITES
-        - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
-        - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
-        - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
-        - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
+      tlsCipherSuites: [] # ENV: KUMA_MULTIZONE_GLOBAL_KDS_TLS_CIPHER_SUITES
       # MaxMsgSize defines a maximum size of the message in bytes that is exchanged using KDS.
       # In practice this means a limit on full list of one resource type.
       maxMsgSize: 10485760 # ENV: KUMA_MULTIZONE_GLOBAL_KDS_MAX_MSG_SIZE
@@ -701,11 +679,7 @@ diagnostics:
   # TlsMaxVersion the maximum version of TLS
   tlsMaxVersion: # ENV: KUMA_DIAGNOSTICS_TLS_MAX_VERSION
   # TlsCipherSuites the list of cipher suites
-  tlsCipherSuites: # ENV: KUMA_DIAGNOSTICS_TLS_CIPHER_SUITES
-    - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
-    - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
-    - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
-    - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
+  tlsCipherSuites: [] # ENV: KUMA_DIAGNOSTICS_TLS_CIPHER_SUITES
 # Dataplane Server configuration that servers API like Bootstrap/XDS for the Dataplane.
 dpServer:
   # Port of the DP Server
@@ -719,11 +693,7 @@ dpServer:
   # TlsMaxVersion the maximum version of TLS
   tlsMaxVersion: # ENV: KUMA_DP_SERVER_TLS_MAX_VERSION
   # TlsCipherSuites the list of cipher suites
-  tlsCipherSuites: # ENV: KUMA_DP_SERVER_TLS_CIPHER_SUITES
-    - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
-    - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
-    - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
-    - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
+  tlsCipherSuites: [] # ENV: KUMA_DP_SERVER_TLS_CIPHER_SUITES
   # ReadHeaderTimeout defines the amount of time DP server will be allowed
   # to read request headers. The connection's read deadline is reset
   # after reading the headers and the Handler can decide what is considered
@@ -809,11 +779,7 @@ interCp:
     # TlsMaxVersion the maximum version
```

**File**: `pkg/config/api-server/config.go` (modified, +1/-4)
```diff
@@ -131,9 +131,6 @@ func (a *ApiServerHTTPSConfig) Validate() error {
 	if _, err := config_types.TLSVersion(a.TlsMaxVersion); err != nil {
 		errs = multierr.Append(errs, errors.New(".TlsMaxVersion"+err.Error()))
 	}
-	if err := config_types.ValidateTLSVersionRange(a.TlsMinVersion, a.TlsMaxVersion); err != nil {
-		errs = multierr.Append(errs, errors.Wrap(err, ".TlsMinVersion and .TlsMaxVersion"))
-	}
 	if _, err := config_types.TLSCiphers(a.TlsCipherSuites); err != nil {
 		errs = multierr.Append(errs, errors.New(".TlsCipherSuites"+err.Error()))
 	}
@@ -252,7 +249,7 @@ func DefaultApiServerConfig() *ApiServerConfig {
 			TlsCertFile:     "", // autoconfigured
 			TlsKeyFile:      "", // autoconfigured
 			TlsMinVersion:   "TLSv1_2",
-			TlsCipherSuites: config_types.FedRAMPCiphers,
+			TlsCipherSuites: []string{},
 		},
 		Authn: ApiServerAuthn{
 			Type:             "tokens",
```

**File**: `pkg/config/app/kuma-cp/config.go` (modified, +0/-3)
```diff
@@ -431,9 +431,6 @@ func (g *GeneralConfig) Validate() error {
 	if _, err := config_types.TLSVersion(g.TlsMaxVersion); err != nil {
 		errs = multierr.Append(errs, errors.New(".TlsMaxVersion"+err.Error()))
 	}
-	if err := config_types.ValidateTLSVersionRange(g.TlsMinVersion, g.TlsMaxVersion); err != nil {
-		errs = multierr.Append(errs, errors.Wrap(err, ".TlsMinVersion and .TlsMaxVersion"))
-	}
 	if _, err := config_types.TLSCiphers(g.TlsCipherSuites); err != nil {
 		errs = multierr.Append(errs, errors.New(".TlsCipherSuites"+err.Error()))
 	}
```

---

### Incident Patch 2: `b1f270e4` (2026-12-17)
**Commit Message**: feat(tls): pin TLS 1.3 and FedRAMP mTLS suites (#19599)

Signed-off-by: slonka <[REDACTED_EMAIL]>

**File**: `.claude/rules/testing.md` (modified, +5/-0)
```diff
@@ -26,6 +26,11 @@ Use dot imports for Ginkgo/Gomega:
 
 Update all golden files: `UPDATE_GOLDEN_FILES=true make test`
 
+E2E goldens under `test/e2e_env/**/testdata/` are generated, never hand-written: regenerate them with `make test/e2e-golden-files-universal UPDATE_GOLDEN_FILES=true GINKGO_E2E_TEST_FLAGS="--focus-file=<suite>"`.
+Each one carries a generated `diff` patch next to the xDS content, so a hand edit is lost on the next regeneration.
+An update run that writes a golden before the control plane has seen the `kuma.io/effect: shadow` policy pins the pre-policy state, with `"diff": []`.
+Check that a shadow-policy spec still carries a non-empty `diff` before committing a batch: with an empty one the spec passes while asserting nothing.
+
 ## Table-driven tests
 
 Use `DescribeTable`/`Entry` for parameterized tests:
```

**File**: `AGENTS.md` (modified, +3/-0)
```diff
@@ -146,6 +146,9 @@ Uses `mise` (config: `mise.toml`). Install via `make install`. Includes: buf, gi
 
 ## Gotchas
 
+- **e2e goldens**: regenerate `test/e2e_env/**/testdata/*.golden.json` only with `make test/e2e-golden-files-universal UPDATE_GOLDEN_FILES=true GINKGO_E2E_TEST_FLAGS="--focus-file=<suite>"`, never by hand - the `diff` array is generated.
+- **e2e goldens, shadow policies**: an update run that writes a golden before the control plane has seen the `kuma.io/effect: shadow` policy pins the pre-policy state, with `"diff": []`; check that a shadow-policy spec still carries a non-empty `diff` before committing a batch, because the spec then passes while asserting nothing.
+- **Stale `GOROOT`**: with `GOROOT` exported to an older mise Go, every `make` build dies with `compile: version "goX" does not match go tool version "goY"`; run `env -u GOROOT make ...`.
 - **RBAC gate**: if `deployments/` RBAC manifests change, `UPGRADE.md` must also be updated or `make check` fails
 - **`UPGRADE.md` sections**: never add notes to a released version's section (check `git tag -l 'v*'`). On `master`, use the next minor as `## Upgrade to \`X.Y.x\`` (e.g. `3.1.x` after `3.0.0` ships), creating it above the newest section if missing
 - **Import aliases required**: `.golangci.yml` enforces `core_mesh`, `mesh_proto`, `core_model`, `common_api`, etc. See `.claude/rules/linting.md`
```

**File**: `UPGRADE.md` (modified, +14/-0)
```diff
@@ -37,6 +37,20 @@ Check your `ContainerPatch` resources and custom probes or hooks, and switch the
 With native sidecars, the injected `preStop` hook now runs `/usr/bin/kuma-dp drain` instead of `killall -USR2 kuma-dp`, so a custom sidecar image must be at least this version.
 `cni.delayStartupSeconds` must be a whole number of seconds, values like `10s` or `1.5` are rejected when rendering the chart.
 
+### FedRAMP cipher suites for mesh mTLS and the control plane
+
+Every mesh mTLS context and every Kuma server now lists the four ECDHE AES-GCM suites, without ChaCha20-Poly1305 and without the `TLS_RSA_*` suites.
+The version range does not change: no minimum moves above `TLSv1_2`, so a peer that has not restarted yet keeps connecting.
+`general.tlsCipherSuites` stays `[]`, so a per-server list keeps applying.
+TLS 1.3 suites cannot be pinned in Envoy or in Go, so ChaCha20-Poly1305 stays negotiable at TLS 1.3 unless the crypto module is a FIPS one.
+
+**Action required**
+
+- A TLS 1.2 client limited to a CBC or `TLS_RSA_*` suite no longer reaches the Kuma servers: set that server's `tlsCipherSuites` back.
+- A Prometheus scraping a meshmetric listener with `tls.mode: ProvidedTLS` at TLS 1.2 has to offer one of the four suites: that listener has no `tlsCipherSuites` to set back.
+- A `MeshTLS` policy that lists only suites outside the list cannot reach a peer whose policy leaves `tlsCiphers` unset: add a FedRAMP suite to that policy.
+- A `general.tlsMinVersion` above a per-server `tlsMaxVersion` stops the control plane at startup instead of leaving a range no handshake can satisfy.
+
 ## Upgrade to `3.0.0`
 
 ### System namespace is labeled on every Helm upgrade
```

**File**: `api/common/v1alpha1/tls/tls.go` (modified, +12/-0)
```diff
@@ -109,3 +109,15 @@ var AllCiphers = []string{
 	string(EcdheRsaAes256GcmSha384),
 	string(EcdheRsaChacha20Poly1305),
 }
+
+// FedRAMPCiphers are the TLS 1.2 cipher suites the FedRAMP cryptography
+// baseline allows: ECDHE key exchange with AES-GCM, no ChaCha20-Poly1305 and
+// no TLS_RSA_* suites. They are the default for every mesh mTLS connection,
+// and a MeshTLS policy can override them. TLS 1.3 negotiates its own suites
+// and is unaffected.
+var FedRAMPCiphers = []TlsCipher{
+	EcdheEcdsaAes128GcmSha256,
+	EcdheRsaAes128GcmSha256,
+	EcdheEcdsaAes256GcmSha384,
+	EcdheRsaAes256GcmSha384,
+}
```

**File**: `api/common/v1alpha1/tls/tls_test.go` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+package tls_test
+
+import (
+	"testing"
+
+	common_tls "github.com/kumahq/kuma/v3/api/common/v1alpha1/tls"
+)
+
+func TestFedRAMPCiphersAreSelectable(t *testing.T) {
+	if len(common_tls.FedRAMPCiphers) != 4 {
+		t.Fatalf("expected 4 FedRAMP cipher suites, got %d", len(common_tls.FedRAMPCiphers))
+	}
+	all := map[string]bool{}
+	for _, cipher := range common_tls.AllCiphers {
+		all[cipher] = true
+	}
+	for _, name := range common_tls.FedRAMPCiphers {
+		if !all[string(name)] {
+			t.Errorf("cipher %q is not part of AllCiphers, a MeshTLS policy could not select it", name)
+		}
+	}
+}
```

**File**: `docs/generated/raw/kuma-cp.yaml` (modified, +40/-6)
```diff
@@ -134,7 +134,11 @@ monitoringAssignmentServer:
   # Maximum TLS version for the MADS server, overridden by general.tlsMaxVersion when non-empty.
   tlsMaxVersion: # ENV: KUMA_MONITORING_ASSIGNMENT_SERVER_TLS_MAX_VERSION
   # TLS cipher suites for the MADS server, overridden by general.tlsCipherSuites when non-empty.
-  tlsCipherSuites: [] # ENV: KUMA_MONITORING_ASSIGNMENT_SERVER_TLS_CIPHER_SUITES
+  tlsCipherSuites: # ENV: KUMA_MONITORING_ASSIGNMENT_SERVER_TLS_CIPHER_SUITES
+    - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
+    - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
+    - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
+    - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
 # Envoy XDS server configuration
 xdsServer:
   # Interval for re-generating configuration for Dataplanes connected to the Control Plane
@@ -180,7 +184,11 @@ apiServer:
     # Maximum TLS version for the HTTPS API server, overridden by general.tlsMaxVersion when non-empty.
     tlsMaxVersion: # ENV: KUMA_API_SERVER_HTTPS_TLS_MAX_VERSION
     # TLS cipher suites for the HTTPS API server, overridden by general.tlsCipherSuites when non-empty.
-    tlsCipherSuites: [] # ENV: KUMA_API_SERVER_HTTPS_TLS_CIPHER_SUITES
+    tlsCipherSuites: # ENV: KUMA_API_SERVER_HTTPS_TLS_CIPHER_SUITES
+      - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
+      - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
+      - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
+      - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
     # If true, then HTTPS connection will require client cert.
     requireClientCert: false # ENV: KUMA_API_SERVER_HTTPS_REQUIRE_CLIENT_CERT
   # Api Server Authentication configuration
@@ -260,6 +268,16 @@ runtime:
       # TLS certificate file must be named `tls.crt`.
       # TLS key file must be named `tls.key`.
       certDir: # ENV: kuma_runtime_kubernetes_admission_server_cert_dir
+      # TlsMinVersion defines the minimum TLS version to be used, overridden by general.tlsMinVersion when non-empty.
+      tlsMinVersion: "TLSv1_2" # ENV: KUMA_RUNTIME_KUBERNETES_ADMISSION_SERVER_TLS_MIN_VERSION
+      # TlsMaxVersion defines the maximum TLS version to be used, overridden by general.tlsMaxVersion when non-empty.
+      tlsMaxVersion: # ENV: KUMA_RUNTIME_KUBERNETES_ADMISSION_SERVER_TLS_MAX_VERSION
+      # TlsCipherSuites defines the list of ciphers to use, overridden by general.tlsCipherSuites when non-empty.
+      tlsCipherSuites: # ENV: KUMA_RUNTIME_KUBERNETES_ADMISSION_SERVER_TLS_CIPHER_SUITES
+        - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
+        - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
+        - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
+        - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
     # Injector defines configuration of a Kuma Sidecar Injector.
     injector:
       # if true runs kuma-cp in CNI compatible mode
@@ -576,7 +594,11 @@ multizone:
       # TlsMaxVersion the maximum version of TLS
       tlsMaxVersion: # ENV: KUMA_MULTIZONE_GLOBAL_KDS_TLS_MAX_VERSION
       # TlsCipherSuites the list of cipher suites
-      tlsCipherSuites: [] # ENV: KUMA_MULTIZONE_GLOBAL_KDS_TLS_CIPHER_SUITES
+      tlsCipherSuites: # ENV: KUMA_MULTIZONE_GLOBAL_KDS_TLS_CIPHER_SUITES
+        - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
+        - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
+        - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
+        - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
       # MaxMsgSize defines a maximum size of the message in bytes that is exchanged using KDS.
       # In practice this means a limit on full list of one resource type.
       maxMsgSize: 10485760 # ENV: KUMA_MULTIZONE_GLOBAL_KDS_MAX_MSG_SIZE
@@ -679,7 +701,11 @@ diagnostics:
   # TlsMaxVersion the maximum version of TLS
   tlsMaxVersion: # ENV: KUMA_DIAGNOSTICS_TLS_MAX_VERSION
   # TlsCipherSuites the list of cipher suites
-  tlsCipherSuites: [] # ENV: KUMA_DIAGNOSTICS_TLS_CIPHER_SUITES
+  tlsCipherSuites: # ENV: KUMA_DIAGNOSTICS_TLS_CIPHER_SUITES
+    - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
+    - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
+    - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
+    - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
 # Dataplane Server configuration that servers API like Bootstrap/XDS for the Dataplane.
 dpServer:
   # Port of the DP Server
@@ -693,7 +719,11 @@ dpServer:
   # TlsMaxVersion the maximum version of TLS
   tlsMaxVersion: # ENV: KUMA_DP_SERVER_TLS_MAX_VERSION
   # TlsCipherSuites the list of cipher suites
-  tlsCipherSuites: [] # ENV: KUMA_DP_SERVER_TLS_CIPHER_SUITES
+  tlsCipherSuites: # ENV: KUMA_DP_SERVER_TLS_CIPHER_SUITES
+    - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
+    - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
+    - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
+    - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
   # ReadHeaderTimeout defines the amount of time DP server will be allowed
   # to read request headers. The connection's read deadline is reset
   # after reading the headers and the Handler can decide what is considered
@@ -779,7 +809,11 @@ interCp:
     # TlsMaxVersion the maximum version
```

**File**: `pkg/config/api-server/config.go` (modified, +4/-1)
```diff
@@ -131,6 +131,9 @@ func (a *ApiServerHTTPSConfig) Validate() error {
 	if _, err := config_types.TLSVersion(a.TlsMaxVersion); err != nil {
 		errs = multierr.Append(errs, errors.New(".TlsMaxVersion"+err.Error()))
 	}
+	if err := config_types.ValidateTLSVersionRange(a.TlsMinVersion, a.TlsMaxVersion); err != nil {
+		errs = multierr.Append(errs, errors.Wrap(err, ".TlsMinVersion and .TlsMaxVersion"))
+	}
 	if _, err := config_types.TLSCiphers(a.TlsCipherSuites); err != nil {
 		errs = multierr.Append(errs, errors.New(".TlsCipherSuites"+err.Error()))
 	}
@@ -249,7 +252,7 @@ func DefaultApiServerConfig() *ApiServerConfig {
 			TlsCertFile:     "", // autoconfigured
 			TlsKeyFile:      "", // autoconfigured
 			TlsMinVersion:   "TLSv1_2",
-			TlsCipherSuites: []string{},
+			TlsCipherSuites: config_types.FedRAMPCiphers,
 		},
 		Authn: ApiServerAuthn{
 			Type:             "tokens",
```

**File**: `pkg/config/app/kuma-cp/config.go` (modified, +3/-0)
```diff
@@ -431,6 +431,9 @@ func (g *GeneralConfig) Validate() error {
 	if _, err := config_types.TLSVersion(g.TlsMaxVersion); err != nil {
 		errs = multierr.Append(errs, errors.New(".TlsMaxVersion"+err.Error()))
 	}
+	if err := config_types.ValidateTLSVersionRange(g.TlsMinVersion, g.TlsMaxVersion); err != nil {
+		errs = multierr.Append(errs, errors.Wrap(err, ".TlsMinVersion and .TlsMaxVersion"))
+	}
 	if _, err := config_types.TLSCiphers(g.TlsCipherSuites); err != nil {
 		errs = multierr.Append(errs, errors.New(".TlsCipherSuites"+err.Error()))
 	}
```

#### Recent Merged Pull Requests:
- **PR #19604** (2026-12-17): feat(tls): pin TLS 1.3 and FedRAMP mTLS suites - revert (@slonka)
- **PR #19603** (2026-12-17): docs(agents): upgrade notes ship to master (@slonka)
- **PR #19601** (2026-12-17): chore(mise): drop removed ubi backend (@lukidzi)
- **PR #19600** (2026-12-17): chore(mise): drop removed ubi backend (@lukidzi)
- **PR #19599** (2026-12-17): feat(tls): pin TLS 1.3 and FedRAMP mTLS suites (@slonka)
- **PR #19598** (2026-12-15): fix(kds): nack upstream updates the store rejects (backport of #19597) (@kumahq[bot])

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
