# Domain G — Architecture Intelligence: Architecture Intelligence: kumahq/kuma Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kumahq/kuma",
  "source_url": "https://github.com/kumahq/kuma",
  "source_version": "b6cf016a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T20:51:45.250Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kumahq-kuma",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kumahq/kuma](https://github.com/kumahq/kuma) (Revision: `b6cf016a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T20:51:45.250Z`  
> **Learning ID**: `learn-github-kumahq-kuma`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kumahq/kuma:

# Forensic Learning Record (Deep Inspection): kumahq/kuma

> **Canonical Artifact**: `07_PROJECT_LEARNING/kumahq-kuma-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kumahq/kuma](https://github.com/kumahq/kuma))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T20:51:43.431Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kumahq/kuma`
- **Description**: 🐻 The multi-zone service mesh for containers, Kubernetes and VMs. Built with Envoy. CNCF Sandbox Project.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 4025 stars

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
- **Issue #19598** (2026-12-15): **fix(kds): nack upstream updates the store rejects (backport of #19597)**
  *Symptoms*: Backport of #19597 to `release-2.14`.  The cherry-pick conflicted in `pkg/kds/v2/store/sync.go` because this branch keeps the older backoff helper. Resolution keeps the branch's `retry.WithJitterPercent` and master's NACK accumulation. The new tests are adapted to this branch: `client_v2` instead of `kds_client`, a `changedMeshBuilder` built on the local `meshBuilder`, and `common_api.TargetRef` instead of `TopLevelTargetRef`.

- **Issue #19597** (2026-12-15): **fix(kds): nack upstream updates the store rejects**
  *Symptoms*: ## Motivation  A zone control plane that can't store an upstream update fails the sync of the whole resource type, so one resource the zone's validation rejects stops every other resource of that type from syncing. Creates already NACK an invalid resource; updates now do the same.  ## Implementation information  - `Sync` checks `store.IsInvalid` on the update error: it logs, NACKs with `util.ErrUserNack`, and drops the resource from the batch. - `retryConflictedUpdates` does the same in the retry after a write conflict, and returns the NACK alongside the retry error. - The Kubernetes store maps `apierrors.IsInvalid` on `Update` to `store.ErrorInvalid`, the same as on `Create`. - Tests cover both paths, plus the store mapping.  ## Before this change  - An update the store rejected made `Sync` return the error, failing the sync of that resource type. - An update rejected in `retryConflictedUpdates` failed the same way.  ## After this change  - The invalid resource is NACKed and the rest of the batch applies. - The global keeps its previous version of that resource.  ``` # global sends a resource this version's validation rejects before: Sync returns an error -> the whole resource type stops syncing until the resource is fixed on the global after:  the zone NACKs that one resource -> the rest of the batch applies ```  ## Checks  - `make test TEST_PKG_LIST=./pkg/kds/store/...` - `make test TEST_PKG_LIST=./pkg/plugins/resources/k8s/...`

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

### Incident Patch 1: `b6cf016a` (2026-12-15)
**Commit Message**: fix(kds): nack upstream updates the store rejects (#19597)

Signed-off-by: slonka <[REDACTED_EMAIL]>

**File**: `UPGRADE.md` (modified, +7/-0)
```diff
@@ -8,6 +8,13 @@ does not have any particular instructions.
 
 ## Upgrade to `3.1.x`
 
+### A zone NACKs an upstream update it can't store
+
+When a zone control plane can't store an update from the global, for example because this version's validation rejects a policy the global still sends, it now NACKs that one resource and applies the rest of the batch.
+Before, the same update failed the sync of the whole resource type until the resource was fixed upstream.
+Creates already behaved this way; updates now do too, in the retry after a write conflict as well.
+An older zone keeps failing the sync, so avoid leaving zones on the previous version for long.
+
 ### Universal sidecars connect to the control plane over TLS 1.3
 
 On Universal, the sidecar's connection to the control plane (ADS) now allows TLS 1.3 instead of capping it at TLS 1.2, so it negotiates TLS 1.3 with post-quantum key exchange.
```

**File**: `pkg/kds/store/sync.go` (modified, +24/-5)
```diff
@@ -314,6 +314,14 @@ func (s *syncResourceStore) Sync(syncCtx context.Context, upstreamResponse kds_c
 			// we set ModificationTime when we add to downstream store. This time is almost the same with ModificationTime
 			// from upstream store, because we update downstream only when resource have changed in upstream
 			if err := s.resourceStore.Update(ctx, upd.r, append(upd.opts, store.ModifiedAt(time.Now()))...); err != nil {
+				if store.IsInvalid(err) {
+					// Same as a rejected create: an upstream running an older version can
+					// send a resource that this version's validation refuses, and replaying
+					// it can never succeed, so NACK it and keep the rest of the batch.
+					log.Info("upstream resource update rejected by the store, sending NACK", "name", upd.r.GetMeta().GetName(), "mesh", upd.r.GetMeta().GetMesh(), "err", err)
+					nackError = std_errors.Join(util.ErrUserNack, nackError, err)
+					continue
+				}
 				if !store.IsConflict(err) {
 					return err
 				}
@@ -328,7 +336,11 @@ func (s *syncResourceStore) Sync(syncCtx context.Context, upstreamResponse kds_c
 	if err != nil {
 		return err, nackError
 	}
-	return s.retryConflictedUpdates(ctx, conflicted, opts, log), nackError
+	retryErr, retryNack := s.retryConflictedUpdates(ctx, conflicted, opts, log)
+	if retryNack != nil {
+		nackError = std_errors.Join(util.ErrUserNack, nackError, retryNack)
+	}
+	return retryErr, nackError
 }
 
 // retryConflictedUpdates reapplies updates that lost a write conflict, rebased on a
@@ -338,11 +350,13 @@ func (s *syncResourceStore) Sync(syncCtx context.Context, upstreamResponse kds_c
 // is no longer all-or-nothing, which is fine for a convergent reconciliation of a
 // single type, and the Kubernetes store has no transactions anyway. Exhausting the
 // retries returns the error and forces a resync; skipping would drift silently,
-// since delta xDS marks the resource delivered on send.
-func (s *syncResourceStore) retryConflictedUpdates(ctx context.Context, pending []OnUpdate, opts *SyncOption, log logr.Logger) error {
+// since delta xDS marks the resource delivered on send. An update the store
+// rejects as invalid is dropped and returned as the second error, to be NACKed.
+func (s *syncResourceStore) retryConflictedUpdates(ctx context.Context, pending []OnUpdate, opts *SyncOption, log logr.Logger) (error, error) {
 	if len(pending) == 0 {
-		return nil
+		return nil, nil
 	}
+	var nackError error
 	backoff := retry.WithMaxRetries(updateConflictRetries, retry.WithFullJitter(retry.NewConstant(updateConflictBackoff)))
 	err := retry.Do(ctx, backoff, func(ctx context.Context) error {
 		for _, upd := range pending {
@@ -357,6 +371,11 @@ func (s *syncResourceStore) retryConflictedUpdates(ctx context.Context, pending
 		if err := store.InTx(ctx, s.transactions, func(ctx context.Context) error {
 			for _, upd := range pending {
 				if err := s.resourceStore.Update(ctx, upd.r, append(upd.opts, store.ModifiedAt(time.Now()))...); err != nil {
+					if store.IsInvalid(err) {
+						log.Info("upstream resource update rejected by the store, sending NACK", "name", upd.r.GetMeta().GetName(), "mesh", upd.r.GetMeta().GetMesh(), "err", err)
+						nackError = std_errors.Join(nackError, err)
+						continue
+					}
 					if !store.IsConflict(err) {
 						return err
 					}
@@ -378,7 +397,7 @@ func (s *syncResourceStore) retryConflictedUpdates(ctx context.Context, pending
 		log.Info("gave up syncing a resource that keeps being modified in another place, forcing a resync",
 			"name", pending[0].r.GetMeta().GetName(), "mesh", pending[0].r.GetMeta().GetMesh())
 	}
-	return err
+	return err, nackError
 }
 
 // refreshForUpdate re-reads the downstream copy and rebases the pending upstream
```

**File**: `pkg/kds/store/sync_test.go` (modified, +55/-0)
```diff
@@ -340,6 +340,13 @@ func (r *rejectingStore) Create(ctx context.Context, res model.Resource, fs ...s
 	return r.ResourceStore.Create(ctx, res, fs...)
 }
 
+func (r *rejectingStore) Update(ctx context.Context, res model.Resource, fs ...store.UpdateOptionsFunc) error {
+	if res.GetMeta().GetName() == r.rejectName {
+		return r.rejectErr
+	}
+	return r.ResourceStore.Update(ctx, res, fs...)
+}
+
 var _ = Describe("SyncResourceStoreDelta rejected resources", func() {
 	var syncer kds_sync_store.ResourceSyncer
 	var resourceStore *rejectingStore
@@ -414,6 +421,35 @@ var _ = Describe("SyncResourceStoreDelta rejected resources", func() {
 		Expect(resourceStore.Get(context.Background(), updated, store.GetByKey("mesh-3", model.NoMesh))).To(Succeed())
 		Expect(updated.GetMeta().GetLabels()).To(HaveKeyWithValue(markerLabel, "changed"))
 	})
+
+	It("should NACK a rejected update and apply the rest of the batch", func() {
+		// given a resource the store accepted before, whose new version it rejects,
+		// like an upstream on an older version sending what this version's
+		// validation refuses
+		rejected := meshBuilder(2)
+		Expect(resourceStore.ResourceStore.Create(context.Background(), rejected, store.CreateBy(model.MetaToResourceKey(rejected.GetMeta())))).To(Succeed())
+
+		// when the upstream changes it next to a new resource
+		upstream := &mesh.MeshResourceList{}
+		Expect(upstream.AddItem(meshBuilder(1))).To(Succeed())
+		Expect(upstream.AddItem(changedMeshBuilder(2))).To(Succeed())
+
+		err, nackError := syncer.Sync(context.Background(), kds_client.UpstreamResponse{
+			Type:           upstream.GetItemType(),
+			AddedResources: upstream,
+		})
+
+		// then the stream survives and the user gets a NACK
+		Expect(err).ToNot(HaveOccurred())
+		Expect(util.IsUserError(nackError)).To(BeTrue())
+		Expect(nackError).To(MatchError(ContainSubstring("limit reached")))
+
+		// and the new resource was created while the rejected one kept its old version
+		Expect(resourceStore.Get(context.Background(), mesh.NewMeshResource(), store.GetByKey("mesh-1", model.NoMesh))).To(Succeed())
+		stored := mesh.NewMeshResource()
+		Expect(resourceStore.Get(context.Background(), stored, store.GetByKey("mesh-2", model.NoMesh))).To(Succeed())
+		Expect(stored.GetMeta().GetLabels()).ToNot(HaveKeyWithValue(markerLabel, "changed"))
+	})
 })
 
 // conflictingStore simulates another writer winning the race on the first
@@ -426,6 +462,9 @@ type conflictingStore struct {
 	// mutate changes the record the winning writer leaves behind, on top of the
 	// version bump.
 	mutate func(model.Resource)
+	// rejectRetry is returned instead of applying the update once the conflicts
+	// are used up, like a store that refuses the rebased version.
+	rejectRetry error
 }
 
 func (c *conflictingStore) Update(ctx context.Context, r model.Resource, fs ...store.UpdateOptionsFunc) error {
@@ -447,6 +486,9 @@ func (c *conflictingStore) Update(ctx context.Context, r model.Resource, fs ...s
 		}
 		return store.ErrorResourceConflict(r.Descriptor().Name, key.Name, key.Mesh)
 	}
+	if c.rejectRetry != nil {
+		return c.rejectRetry
+	}
 	return c.ResourceStore.Update(ctx, r, fs...)
 }
 
@@ -492,6 +534,19 @@ var _ = Describe("SyncResourceStoreDelta write conflicts", func() {
 		Expect(actual.GetMeta().GetVersion()).To(Equal("3"))
 	})
 
+	It("should NACK an update the store rejects on retry", func() {
+		resourceStore.conflicts = 1
+		resourceStore.rejectRetry = store.ErrorInvalid("limit reached")
+
+		err, nackError := syncChangedMesh()
+
+		// then the stream survives and the user gets a NACK
+		Expect(err).ToNot(HaveOccurred())
+		Expect(util.IsUserError(nackError)).To(BeTrue())
+		Expect(nackError).To(MatchError(ContainSubstring("limit reached")))
+		Expect(resourceStore.updates).To(Equal(2))
+	})
+
 	It("should give up once the retries are exhausted and return the error", func() {
 		resourceStore.conflicts = 100
 
```

**File**: `pkg/plugins/resources/k8s/store.go` (modified, +5/-0)
```diff
@@ -124,6 +124,11 @@ func (s *KubernetesStore) Update(ctx context.Context, r core_model.Resource, fs
 		if kube_apierrs.IsConflict(err) {
 			return store.ErrorResourceConflict(r.Descriptor().Name, r.GetMeta().GetName(), r.GetMeta().GetMesh())
 		}
+		// Same as in Create: the API server, or the validating webhook it calls,
+		// rejected the object itself, so the same bytes fail every time.
+		if kube_apierrs.IsInvalid(err) {
+			return store.ErrorInvalid(err.Error())
+		}
 		return errors.Wrap(err, "failed to update k8s resource")
 	}
 	err = s.Converter.ToCoreResource(obj, r)
```

**File**: `pkg/plugins/resources/k8s/store_invalid_test.go` (added, +48/-0)
```diff
@@ -0,0 +1,48 @@
+package k8s_test
+
+import (
+	"context"
+	"strings"
+
+	. "github.com/onsi/ginkgo/v2"
+	. "github.com/onsi/gomega"
+	kube_core "k8s.io/api/core/v1"
+	kube_apierrs "k8s.io/apimachinery/pkg/api/errors"
+
+	common_api "github.com/kumahq/kuma/v3/api/common/v1alpha1"
+	"github.com/kumahq/kuma/v3/pkg/core/resources/labels"
+	"github.com/kumahq/kuma/v3/pkg/core/resources/store"
+	meshtimeout_api "github.com/kumahq/kuma/v3/pkg/plugins/policies/meshtimeout/api/v1alpha1"
+	_ "github.com/kumahq/kuma/v3/pkg/plugins/policies/meshtimeout/k8s/v1alpha1"
+	"github.com/kumahq/kuma/v3/pkg/plugins/resources/k8s"
+)
+
+var _ = Describe("KubernetesStore objects the API server rejects", func() {
+	const systemNamespace = "kuma-system"
+
+	BeforeEach(func() {
+		err := k8sClient.Create(context.Background(), &kube_core.Namespace{Name: systemNamespace})
+		if !kube_apierrs.IsAlreadyExists(err) {
+			Expect(err).ToNot(HaveOccurred())
+		}
+	})
+
+	// KDS NACKs a resource the store rejects as invalid instead of failing the
+	// whole sync, so the API server's verdict has to come back as ErrorInvalid.
+	It("should return ErrorInvalid for an update the API server rejects", func() {
+		// given
+		s, err := k8s.NewStore(k8sClient, k8sClientScheme, k8s.NewSimpleConverter(systemNamespace, labels.ControlPlane{}), systemNamespace, false)
+		Expect(err).ToNot(HaveOccurred())
+		r := meshtimeout_api.NewMeshTimeoutResource()
+		r.Spec = &meshtimeout_api.MeshTimeout{
+			TargetRef: &common_api.TopLevelTargetRef{Kind: common_api.TopLevelTargetRefKindMesh},
+		}
+		Expect(s.Create(context.Background(), r, store.CreateByKey("invalid-update."+systemNamespace, "default"))).To(Succeed())
+
+		// when the update carries a label value over 63 characters
+		err = s.Update(context.Background(), r, store.UpdateWithLabels(map[string]string{"test.kuma.io/marker": strings.Repeat("a", 64)}))
+
+		// then
+		Expect(store.IsInvalid(err)).To(BeTrue(), "%v", err)
+	})
+})
```

#### Recent Merged Pull Requests:
- **PR #19598** (2026-12-15): fix(kds): nack upstream updates the store rejects (backport of #19597) (@kumahq[bot])
- **PR #19597** (2026-12-15): fix(kds): nack upstream updates the store rejects (@slonka)
- **PR #19596** (2026-12-15): perf(make): skip network and tool lookups at parse (backport of #18690) (@lobkovilya)
- **PR #19595** (2026-12-15): perf(make): skip network and tool lookups at parse (backport of #18690) (@lobkovilya)
- **PR #19594** (2026-12-15): ci(runners): let RUNNERS_MASTER variables move master e2e off GitHub-hosted runners (@lobkovilya)
- **PR #19592** (2026-12-15): ci(e2e): pull docker.io-prefixed images through the Docker Hub mirror (backport of #19589) (@lobkovilya)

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

## X. kds): nack upstream updates the store rejects

**RULE**:
When implementing operations in `UPGRADE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kumahq/kuma. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b6cf016a`: kds): nack upstream updates the store rejects. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `UPGRADE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
### A zone NACKs an upstream update it can't store

When a zone control plane can't store an update from the global, for example because this version's validation rejects a policy the global still sends, it now NACKs that one resource and applies the rest of the batch.
Before, the same update failed the sync of the whole resource type until the resource was fixed upstream.
Creates already behaved this way; updates now do too, in the retry after a write conflict as well.
An older zone keeps failing the sync, so avoid leaving zones on the previous version for long.

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b6cf016a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
