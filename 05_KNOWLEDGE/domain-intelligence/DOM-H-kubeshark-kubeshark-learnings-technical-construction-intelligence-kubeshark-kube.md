# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: kubeshark-kubeshark-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kubeshark-kubeshark-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T05:12:42.893Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kubeshark-kubeshark-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kubeshark-kubeshark-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T05:12:42.893Z`  
> **Learning ID**: `LEARN-EVO-kubeshark-kubeshark-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kubeshark-kubeshark-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kubeshark-kubeshark-learnings.md`  
> **Source**: github ([https://github.com/kubeshark/kubeshark](https://github.com/kubeshark/kubeshark))  
> **Source Version**: `23df2c85`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T05:12:29.329Z  
> **Learning ID**: `learn-github-kubeshark-kubeshark`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): kubeshark/kubeshark

> **Canonical Artifact**: `07_PROJECT_LEARNING/kubeshark-kubeshark-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kubeshark/kubeshark](https://github.com/kubeshark/kubeshark))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T05:12:29.322Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kubeshark/kubeshark`
- **Description**: eBPF-powered network observability for Kubernetes. Indexes L4/L7 traffic with full K8s context, decrypts TLS without keys. Queryable by AI agents via MCP and humans via dashboard.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 12178 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `misc/fsUtils/dirUtils.go`
```
package fsUtils

import (
	"fmt"
	"os"
)

func EnsureDir(dirName string) error {
	err := os.Mkdir(dirName, 0700)
	if err == nil {
		return nil
	}
	if os.IsExist(err) {
		// check that the existing path is a directory
		info, err := os.Stat(dirName)
		if err != nil {
			return err
		}
		if !info.IsDir() {
			return fmt.Errorf("path exists but is not a directory: %s", dirName)
		}
		return nil
	}
	return err
}

```

### Core Architecture Module: `misc/fsUtils/globUtils.go`
```
package fsUtils

import (
	"fmt"
	"os"
	"path/filepath"
)

func RemoveFilesByExtension(dirPath string, ext string) error {
	files, err := filepath.Glob(filepath.Join(dirPath, fmt.Sprintf("/*.%s", ext)))
	if err != nil {
		return err
	}

	for _, f := range files {
		if err := os.Remove(f); err != nil {
			return err
		}
	}

	return nil
}

```

### Core Architecture Module: `misc/fsUtils/kubesharkLogsUtils.go`
```
package fsUtils

import (
	"archive/zip"
	"context"
	"fmt"
	"os"
	"regexp"

	"github.com/rs/zerolog/log"

	"github.com/kubeshark/kubeshark/config"
	"github.com/kubeshark/kubeshark/kubernetes"
	"github.com/kubeshark/kubeshark/misc"
)

func DumpLogs(ctx context.Context, provider *kubernetes.Provider, filePath string, grep string) error {
	podExactRegex := regexp.MustCompile("^" + kubernetes.SELF_RESOURCES_PREFIX)
	pods, err := provider.ListAllPodsMatchingRegex(ctx, podExactRegex, []string{config.Config.Tap.Release.Namespace})
	if err != nil {
		return err
	}

	if len(pods) == 0 {
		return fmt.Errorf("no %s pods found in namespace %s", misc.Software, config.Config.Tap.Release.Namespace)
	}

	newZipFile, err := os.Create(filePath)
	if err != nil {
		return err
	}
	defer newZipFile.Close()
	zipWriter := zip.NewWriter(newZipFile)
	defer zipWriter.Close()

	for _, pod := range pods {
		for _, container := range pod.Spec.Containers {
			logs, err := provider.GetPodLogs(ctx, pod.Namespace, pod.Name, container.Name, grep)
			if err != nil {
				log.Error().Err(err).Msg("Failed to get logs!")
				continue
			} else {
				log.Debug().
					Int("length", len(logs)).
					Str("namespace", pod.Namespace).
					Str("pod", pod.Name).
					Str("container", container.Name).
					Msg("Successfully read log length.")
			}

			if err := AddStrToZip(zipWriter, logs, fmt.Sprintf("%s.%s.%s.log", pod.Namespace, pod.Name, container.Name)); err != nil {
				log.Error().Err(err).Msg("Failed write logs!")
			} else {
				log.Debug().
					Int("length", len(logs)).
					Str("namespace", pod.Namespace).
					Str("pod", pod.Name).
					Str("container", container.Name).
					Msg("Successfully added log length.")
			}
		}
	}

	events, err := provider.GetNamespaceEvents(ctx, config.Config.Tap.Release.Namespace)
	if err != nil {
		log.Error().Err(err).Msg("Failed to get k8b events!")
	} else {
		log.Debug().Str("namespace", config.Config.Tap.Release.Namespace).Msg("Successfully read events.")
	}

	if err := AddStrToZip(zipWriter, events, fmt.Sprintf("%s_events.log", config.Config.Tap.Release.Namespace)); err != nil {
		log.Error().Err(err).Msg("Failed write logs!")
	} else {
		log.Debug().Str("namespace", config.Config.Tap.Release.Namespace).Msg("Successfully added events.")
	}

	if err := AddFileToZip(zipWriter, config.ConfigFilePath); err != nil {
		log.Error().Err(err).Msg("Failed write file!")
	} else {
		log.Debug().Str("file-path", config.ConfigFilePath).Msg("Successfully added file.")
	}

	log.Info().Str("path", filePath).Msg("You can find the ZIP file with all logs at:")
	return nil
}

```

### Core Architecture Module: `misc/fsUtils/zipUtils.go`
```
package fsUtils

import (
	"archive/zip"
	"fmt"
	"io"
	"os"
	"path/filepath"
	"strings"

	"github.com/rs/zerolog/log"
)

func AddFileToZip(zipWriter *zip.Writer, filename string) error {

	fileToZip, err := os.Open(filename)
	if err != nil {
		return fmt.Errorf("failed to open file %s, %w", filename, err)
	}
	defer fileToZip.Close()

	// Get the file information
	info, err := fileToZip.Stat()
	if err != nil {
		return fmt.Errorf("failed to get file information %s, %w", filename, err)
	}

	header, err := zip.FileInfoHeader(info)
	if err != nil {
		return err
	}

	// Using FileInfoHeader() above only uses the basename of the file. If we want
	// to preserve the folder structure we can overwrite this with the full path.
	header.Name = filepath.Base(filename)

	// Change to deflate to gain better compression
	// see http://golang.org/pkg/archive/zip/#pkg-constants
	header.Method = zip.Deflate

	writer, err := zipWriter.CreateHeader(header)
	if err != nil {
		return fmt.Errorf("failed to create header in zip for %s, %w", filename, err)
	}
	_, err = io.Copy(writer, fileToZip)
	return err
}

func AddStrToZip(writer *zip.Writer, logs string, fileName string) error {
	if zipFile, err := writer.Create(fileName); err != nil {
		return fmt.Errorf("couldn't create a log file inside zip for %s, %w", fileName, err)
	} else {
		if _, err = zipFile.Write([]byte(logs)); err != nil {
			return fmt.Errorf("couldn't write logs to zip file: %s, %w", fileName, err)
		}
	}
	return nil
}

func Unzip(reader *zip.Reader, dest string) error {
	dest, _ = filepath.Abs(dest)
	_ = os.MkdirAll(dest, os.ModePerm)

	// Closure to address file descriptors issue with all the deferred .Close() methods
	extractAndWriteFile := func(f *zip.File) error {
		rc, err := f.Open()
		if err != nil {
			return err
		}
		defer func() {
			if err := rc.Close(); err != nil {
				panic(err)
			}
		}()

		path := filepath.Join(dest, f.Name)

		// Check for ZipSlip (Directory traversal)
		if !strings.HasPrefix(path, filepath.Clean(dest)+string(os.PathSeparator)) {
			return fmt.Errorf("illegal file path: %s", path)
		}

		if f.FileInfo().IsDir() {
			_ = os.MkdirAll(path, f.Mode())
		} else {
			_ = os.MkdirAll(filepath.Dir(path), f.Mode())
			log.Info().Str("path", path).Msg("Writing HAR file...")
			f, err := os.OpenFile(path, os.O_WRONLY|os.O_CREATE|os.O_TRUNC, f.Mode())
			if err != nil {
				return err
			}
			defer func() {
				if err := f.Close(); err != nil {
					panic(err)
				}
				log.Info().Str("path", path).Msg("HAR file at:")
			}()

			_, err = io.Copy(f, rc)
			if err != nil {
				return err
			}
		}
		return nil
	}

	for _, f := range reader.File {
		err := extractAndWriteFile(f)
		if err != nil {
			return err
		}
	}

	return nil
}

```

### Core Architecture Module: `utils/browser.go`
```
package utils

import (
	"fmt"
	"os/exec"
	"runtime"

	"github.com/rs/zerolog/log"
)

func OpenBrowser(url string) {
	var err error

	switch runtime.GOOS {
	case "linux":
		err = exec.Command("xdg-open", url).Start()
	case "windows":
		err = exec.Command("rundll32", "url.dll,FileProtocolHandler", url).Start()
	case "darwin":
		err = exec.Command("open", url).Start()
	default:
		err = fmt.Errorf("unsupported platform")
	}

	if err != nil {
		log.Error().Err(err).Msg("While trying to open a browser")
	}
}

```

### Core Architecture Module: `utils/colors.go`
```
package utils

const (
	Black   = "\033[1;30m%s\033[0m"
	Red     = "\033[1;31m%s\033[0m"
	Green   = "\033[1;32m%s\033[0m"
	Yellow  = "\033[1;33m%s\033[0m"
	Blue    = "\033[1;34m%s\033[0m"
	Magenta = "\033[1;35m%s\033[0m"
	Cyan    = "\033[1;36m%s\033[0m"
	White   = "\033[1;37m%s\033[0m"
)

```

### Core Architecture Module: `utils/http.go`
```
package utils

import (
	"bytes"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"strings"
	"time"
)

const (
	X_KUBESHARK_CAPTURE_HEADER_KEY          = "X-Kubeshark-Capture"
	X_KUBESHARK_CAPTURE_HEADER_IGNORE_VALUE = "ignore"
	LICENSE_KEY_HEADER                      = "License-Key"
	// CLI_AUTH_HEADER carries a ServiceAccount bearer token to the Hub.
	// A custom (non-Authorization) header so it survives the kube
	// API-server service proxy, which consumes Authorization.
	CLI_AUTH_HEADER = "X-Kubeshark-Authorization"
)

// ErrHubAuthRequired indicates the Hub rejected the request because auth is
// enabled but no valid credential was presented (missing/expired license).
var ErrHubAuthRequired = errors.New("hub requires authentication: set a valid license (config 'license') or credentials")

// ErrRedirectOutsideHub is returned when a redirect leaves the Hub origin.
var ErrRedirectOutsideHub = errors.New("refusing redirect outside the Hub origin")

// hubAuthRoundTripper attaches the CLI's Hub credential to every request so any
// client built with it authenticates to a gated Hub. It prefers a scoped
// ServiceAccount token (CLI_AUTH_HEADER) when present, falling back to the
// License-Key (admin/transitional). Both are custom headers so they survive
// the kube API-server service proxy, unlike an Authorization bearer.
//
// The SA token is sourced via saTokenFunc on every request rather than captured
// once, so a caller with cluster access (proxy mode) can hand in a renewing
// source and long-lived clients keep working past the token's ~1h expiry.
type hubAuthRoundTripper struct {
	saTokenFunc func() string
	licenseKey  string
	base        http.RoundTripper
}

func (rt *hubAuthRoundTripper) RoundTrip(req *http.Request) (*http.Response, error) {
	base := rt.base
	if base == nil {
		base = http.DefaultTransport
	}
	saToken := ""
	if rt.saTokenFunc != nil {
		saToken = rt.saTokenFunc()
	}
	switch {
	case saToken != "":
		if req.Header.Get(CLI_AUTH_HEADER) == "" {
			req = req.Clone(req.Context())
			req.Header.Set(CLI_AUTH_HEADER, saToken)
		}
	case rt.licenseKey != "":
		if req.Header.Get(LICENSE_KEY_HEADER) == "" {
			req = req.Clone(req.Context())
			req.Header.Set(LICENSE_KEY_HEADER, rt.licenseKey)
		}
	}
	return base.RoundTrip(req)
}

// staticToken adapts a fixed token string to the saTokenFunc source, returning
// nil for an empty token so the round-tripper falls back to the License-Key.
func staticToken(saToken string) func() string {
	if saToken == "" {
		return nil
	}
	return func() string { return saToken }
}

// CheckHubRedirect returns SSO responses and rejects redirects outside the Hub origin.
func CheckHubRedirect(req *http.Request, via []*http.Request) error {
	if req.Response != nil {
		switch req.Response.StatusCode {
		case http.StatusFound, http.StatusSeeOther:
			return http.ErrUseLastResponse
		}
	}
	if len(via) == 0 || !allowedRedirect(via[len(via)-1].URL, req.URL) {
		return ErrRedirectOutsideHub
	}
	return nil
}

func allowedRedirect(from, to *url.URL) bool {
	if !strings.EqualFold(from.Hostname(), to.Hostname()) {
		return false
	}
	if strings.EqualFold(from.Scheme, to.Scheme) {
		return originPort(from) == originPort(to)
	}
	return strings.EqualFold(from.Scheme, "http") && strings.EqualFold(to.Scheme, "https") &&
		originPort(from) == "80" && originPort(to) == "443"
}

func originPort(u *url.URL) string {
	if port := u.Port(); port != "" {
		return port
	}
	if strings.EqualFold(u.Scheme, "https") {
		return "443"
	}
	if strings.EqualFold(u.Scheme, "http") {
		return "80"
	}
	return ""
}

// NewHubHTTPClient returns an *http.Client that authenticates to the Hub with
// the License-Key header.
func NewHubHTTPClient(timeout time.Duration, licenseKey string) *http.Client {
	return &http.Client{
		Timeout:       timeout,
		CheckRedirect: CheckHubRedirect,
		Transport:     &hubAuthRoundTripper{licenseKey: licenseKey},
	}
}

// NewHubHTTPClientWithToken returns an *http.Client that authenticates to the
// Hub with a fixed ServiceAccount token when saToken is set, otherwise the
// License-Key.
func NewHubHTTPClientWithToken(timeout time.Duration, saToken, licenseKey string) *http.Client {
	return &http.Client{
		Timeout:       timeout,
		CheckRedirect: CheckHubRedirect,
		Transport:     &hubAuthRoundTripper{saTokenFunc: staticToken(saToken), licenseKey: licenseKey},
	}
}

// NewHubHTTPClientWithTokenSource is NewHubHTTPClientWithToken with a token
// source consulted per request, so a renewing source keeps the client
// authenticated past the token's expiry. A nil source falls back to the
// License-Key.
func NewHubHTTPClientWithTokenSource(timeout time.Duration, saTokenFunc func() string, licenseKey string) *http.Client {
	return &http.Client{
		Timeout:       timeout,
		CheckRedirect: CheckHubRedirect,
		Transport:     &hubAuthRoundTripper{saTokenFunc: saTokenFunc, licenseKey: licenseKey},
	}
}

// HubAuthTransport wraps base so requests carry the License-Key header. Use
// when a client needs custom transport settings (e.g. streaming downloads)
// but must still authenticate to the Hub.
func HubAuthTransport(licenseKey string, base http.RoundTripper) http.RoundTripper {
	return &hubAuthRoundTripper{licenseKey: licenseKey, base: base}
}

// HubAuthTransportWithToken is HubAuthTransport with a fixed ServiceAccount
// token (preferred over the License-Key when set).
func HubAuthTransportWithToken(saToken, licenseKey string, base http.RoundTripper) http.RoundTripper {
	return &hubAuthRoundTripper{saTokenFunc: staticToken(saToken), licenseKey: licenseKey, base: base}
}

// HubAuthTransportWithTokenSource is HubAuthTransportWithToken with a token
// source consulted per request (see NewHubHTTPClientWithTokenSource).
func HubAuthTransportWithTokenSource(saTokenFunc func() string, licenseKey string, base http.RoundTripper) http.RoundTripper {
	return &hubAuthRoundTripper{saTokenFunc: saTokenFunc, licenseKey: licenseKey, base: base}
}

// IsAuthRequired reports whether the response indicates the Hub demanded
// authentication — a 401, or a 302/303 redirect to an SSO login page (the
// hub clients are configured not to follow those; see CheckHubRedirect).
func IsAuthRequired(resp *http.Response) bool {
	return resp != nil && (resp.StatusCode == http.StatusUnauthorized ||
		resp.StatusCode == http.StatusFound || resp.StatusCode == http.StatusSeeOther)
}

// Get - When err is nil, resp always contains a non-nil resp.Body.
// Caller should close resp.Body when done reading from it.
func Get(url string, client *http.Client) (*http.Response, error) {
	req, err := http.NewRequest(http.MethodGet, url, nil)
	if err != nil {
		return nil, err
	}
	AddIgnoreCaptureHeader(req)

	return checkError(client.Do(req))
}

// Do - When err is nil, resp always contains a non-nil resp.Body.
// Caller should close resp.Body when done reading from it.
func Do(req *http.Request, client *http.Client) (*http.Response, error) {
	return checkError(client.Do(req))
}

func checkError(response *http.Response, errInOperation error) (*http.Response, error) {
	if errInOperation != nil {
		return response, errInOperation
		// Check only if status != 200 (and not status >= 300). Hub return only 200 on success.
	} else if response.StatusCode != http.StatusOK {
		body, err := io.ReadAll(response.Body)
		response.Body.Close()
		response.Body = io.NopCloser(bytes.NewBuffer(body)) // rewind
		if err != nil {
			return response, err
		}

		errorMsg := strings.ReplaceAll(string(body), "\n", ";")
		return response, fmt.Errorf("got response with status code: %d, body: %s", response.StatusCode, errorMsg)
	}

	return response, nil
}

func AddIgnoreCaptureHeader(req *http.Request) {
	req.Header.Set(X_KUBESHARK_CAPTURE_HEADER_KEY, X_KUBESHARK_CAPTURE_HEADER_IGNORE_VALUE)
}

```

### Core Architecture Module: `utils/json.go`
```
package utils

import (
	"strconv"
	"strings"

	"github.com/rs/zerolog/log"
)

func UnescapeUnicodeCharacters(raw string) string {
	str, err := strconv.Unquote(strings.ReplaceAll(strconv.Quote(raw), `\\u`, `\u`))
	if err != nil {
		log.Error().Err(err).Send()
		return raw
	}
	return str
}

```

### Core Architecture Module: `utils/pretty.go`
```
package utils

import (
	"bytes"

	"github.com/goccy/go-yaml"
)

func PrettyYaml(data interface{}) (result string, err error) {
	buffer := new(bytes.Buffer)
	encoder := yaml.NewEncoder(buffer, yaml.Indent(2))

	err = encoder.Encode(data)
	if err != nil {
		return
	}
	result = buffer.String()
	return
}

```

### Core Architecture Module: `utils/slice.go`
```
package utils

func Contains(slice []string, containsValue string) bool {
	for _, sliceValue := range slice {
		if sliceValue == containsValue {
			return true
		}
	}

	return false
}

func Unique(slice []string) []string {
	keys := make(map[string]bool)
	var list []string

	for _, entry := range slice {
		if _, value := keys[entry]; !value {
			keys[entry] = true
			list = append(list, entry)
		}
	}

	return list
}

func EqualStringSlices(slice1 []string, slice2 []string) bool {
	if len(slice1) != len(slice2) {
		return false
	}

	for _, v := range slice1 {
		if !Contains(slice2, v) {
			return false
		}
	}

	return true
}

// Diff returns the elements in `a` that aren't in `b`.
func Diff(a, b []string) []string {
	mb := make(map[string]struct{}, len(b))
	for _, x := range b {
		mb[x] = struct{}{}
	}
	var diff []string
	for _, x := range a {
		if _, found := mb[x]; !found {
			diff = append(diff, x)
		}
	}
	return diff
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1959** (2026-08-20): **Kubeshark shows an empty dashboard when started without a license**
  *Symptoms*: ### Description  When Kubeshark is started **without a license**, the dashboard never populates. The API Stream stays stuck on the "Preparing" spinner and shows **0 displayed items**, even though traffic is being captured across the targeted pods. With a valid license the same environment is expected to display up to ~3,000–6,000 entries.  In short: **no license → empty dashboard**. The unlicensed/free tier should still stream a bounded number of entries (the documented free-tier cap), not zero.  **Regression:** This is a regression. It does **not** reproduce on **v53.3.0** (unlicensed dashboard populates normally) and **does** reproduce on **v53.4.0**. The breaking change is somewhere in the v53.3.0 → v53.4.0 range.  ### Steps to Reproduce  1. Deploy Kubeshark **without applying a license** (free tier). 2. Confirm targeting is active (e.g. "Targeting 79 pods in 6 namespaces across 3 nodes"). 3. Open the dashboard → **API STREAM** tab with the stream **Live**. 4. Observe: the stream shows "Preparing" indefinitely and **Displayed items: 0**. License indicator reads **NOT DETECTED**.  ### Expected Behavior  Without a license, Kubeshark should still start and stream traffic up to the free-tier entry cap (~3,000–6,000 entries). The dashboard should populate with entries rather than remaining empty.  ### Workaround / Remedy  Until this is fixed, either of the following restores a populated dashboard:  1. **Use a license** — sign up / log in so the session gains the required `snaps

- **Issue #1900** (2026-04-10): **EFS persistent storage: workers crash with PebbleDB lock conflict**
  *Symptoms*: ## Description  When using AWS EFS as persistent storage (`persistentStorage: true` + `persistentStorageStatic: true`), all worker DaemonSet pods share the same PVC and write PebbleDB to the same path `/app/data/captureDB`, causing file lock conflicts.  ## Error  ``` {"level":"fatal","error":"failed to create pebble db: resource temporarily unavailable","backend":"pebble","message":"Failed to initialize common storage for extensions"} ```  All workers except one enter CrashLoopBackOff with this error.  ## Root Cause  The init container `cleanup-data-dir` correctly creates per-node directories (`/app/data/$NODE_NAME`) using `spec.nodeName`, but the `sniffer` and `tracer` containers mount `/app/data` directly without `subPathExpr`. This means all workers on all nodes write to the same `captureDB` path on the shared EFS volume.  With `emptyDir` this is not an issue because each pod gets its own isolated volume. But with a shared PVC (EFS ReadWriteMany), all pods see the same filesystem.  ## Proposed Fix  Add `NODE_NAME` env var (from `spec.nodeName`) and `subPathExpr: $(NODE_NAME)` to the `sniffer` and `tracer` volume mounts in `helm-chart/templates/09-worker-daemon-set.yaml`, only when `persistentStorage` is enabled.  ## Environment  - Kubeshark chart version: 53.1.0 - Kubernetes: EKS 1.34 - Storage: AWS EFS with aws-efs-csi-driver v2.1.15 - Region: eu-central-1 - Static PV with `volumeHandle` pointing to EFS filesystem ID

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

### Incident Patch 1: `23df2c85` (2026-12-21)
**Commit Message**: Refuse cross-origin and DNS-rebound requests to the local proxy (#1993)

* fix(proxy): do not expose credentialed Hub responses to any origin

The local Hub proxy answers with the operator's kubeconfig credentials, but
getRerouteHttpHandlerSelfAPI set Access-Control-Allow-Origin: * together with
Access-Control-Allow-Credentials: true on every response. Any page the operator
visits could therefore read Hub API responses fetched with cluster credentials.

Only echo an origin the proxy is willing to answer, and refuse other
cross-origin requests instead of forwarding them. Requests without an Origin
header (curl, the CLI, the Hub's own same-origin calls) are unchanged.

Fixes #1991

* Restrict proxy hosts to loopback, IP literals and the bind host

* Confine every proxy route to the Hub service path and the origin check

* Let identity provider form posts reach the SAML and Dex callbacks through the local proxy

* Pass the browser's host to the Hub through the local proxy

---------

Co-authored-by: akshaytheflash <[REDACTED_EMAIL]>
Co-authored-by: Alon Girmonsky <[REDACTED_EMAIL]>

**File**: `kubernetes/proxy.go` (modified, +64/-26)
```diff
@@ -31,28 +31,21 @@ func StartProxy(kubernetesProvider *Provider, proxyHost string, srcPort uint16,
 		Int("src-port", int(srcPort)).
 		Msg("Starting proxy...")
 
-	filter := &proxy.FilterServer{
-		AcceptPaths:   proxy.MakeRegexpArrayOrDie(proxy.DefaultPathAcceptRE),
-		RejectPaths:   proxy.MakeRegexpArrayOrDie(proxy.DefaultPathRejectRE),
-		AcceptHosts:   proxy.MakeRegexpArrayOrDie("^.*"),
-		RejectMethods: proxy.MakeRegexpArrayOrDie(proxy.DefaultMethodRejectRE),
-	}
+	proxiedPath := getSelfHubProxiedHostAndPath(selfNamespace, selfServiceName)
+	filter := newProxyFilter(proxyHost, proxiedPath)
 
 	proxyHandler, err := proxy.NewProxyHandler(k8sProxyApiPrefix, filter, &kubernetesProvider.clientConfig, time.Second*2, false)
 	if err != nil {
 		return nil, err
 	}
-	mux := http.NewServeMux()
-	mux.Handle(k8sProxyApiPrefix, getRerouteHttpHandlerSelfAPI(proxyHandler, selfNamespace, selfServiceName))
-	mux.Handle("/static/", getRerouteHttpHandlerSelfStatic(proxyHandler, selfNamespace, selfServiceName))
 
 	l, err := net.Listen("tcp", fmt.Sprintf("%s:%d", proxyHost, int(srcPort)))
 	if err != nil {
 		return nil, err
 	}
 
 	server := &http.Server{
-		Handler: mux,
+		Handler: getRerouteHttpHandlerSelfAPI(proxyHandler, proxiedPath),
 	}
 
 	go func() {
@@ -77,31 +70,76 @@ func GetHubUrl() string {
 	return fmt.Sprintf("%s/api", GetProxyOnPort(config.Config.Tap.Proxy.Front.Port))
 }
 
-func getRerouteHttpHandlerSelfAPI(proxyHandler http.Handler, selfNamespace string, selfServiceName string) http.Handler {
+// Only loopback names, IP literals and the bind host are accepted, so a DNS-rebound name cannot reach the proxy.
+func newProxyFilter(proxyHost string, proxiedPath string) *proxy.FilterServer {
+	return &proxy.FilterServer{
+		AcceptPaths: []*regexp.Regexp{regexp.MustCompile("^" + regexp.QuoteMeta(proxiedPath) + "(/|$)")},
+		RejectPaths: proxy.MakeRegexpArrayOrDie(proxy.DefaultPathRejectRE),
+		AcceptHosts: []*regexp.Regexp{
+			regexp.MustCompile(`^localhost$`),
+			regexp.MustCompile(`^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$`),
+			regexp.MustCompile(`^\[?[0-9a-fA-F]*:[0-9a-fA-F:.]*\]?$`),
+			regexp.MustCompile("^" + regexp.QuoteMeta(proxyHost) + "$"),
+		},
+		RejectMethods: proxy.MakeRegexpArrayOrDie(proxy.DefaultMethodRejectRE),
+	}
+}
+
+// Identity providers deliver their response as a form POST from their own origin.
+var identityProviderCallbackPaths = map[string]bool{
+	"/saml/acs":     true,
+	"/dex/callback": true,
+}
+
+func isSameOrigin(origin string, host string) bool {
+	u, err := url.Parse(origin)
+	return err == nil && strings.EqualFold(u.Host, host)
+}
+
+func hasDotSegment(path string) bool {
+	for _, segment := range strings.Split(path, "/") {
+		if segment == "." || segment == ".." {
+			return true
+		}
+	}
+	return false
+}
+
+func getRerouteHttpHandlerSelfAPI(proxyHandler http.Handler, proxiedPath string) http.Handler {
 	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
-		w.Header().Set("Access-Control-Allow-Origin", "*")
-		w.Header().Set("Access-Control-Allow-Credentials", "true")
-		w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Content-Length, Accept-Encoding, X-CSRF-Token, Authorization, accept, origin, Cache-Control, X-Requested-With, x-session-token")
-		w.Header().Set("Access-Control-Allow-Methods", "POST, OPTIONS, GET, PUT, DELETE")
+		if origin := r.Header.Get("Origin"); origin != "" {
+			if isSameOrigin(origin, r.Host) {
+				w.Header().Set("Access-Control-Allow-Origin", origin)
+				w.Header().Set("Access-Control-Allow-Credentials", "true")
+				w.Header().Add("Vary", "Origin")
+				w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Content-Length, Accept-Encoding, X-CSRF-Token, Authorization, accept, origin, Cache-Control, X-Requested-With, x-session-token")
+				w.Header().Set("Access-Control-Allow-Methods", "POST, OPTIONS, GET, PUT, DELETE")
+			} else if r.Method != http.MethodPost || !identityProviderCallbackPaths[r.URL.Path] {
+				http.Error(w, "cross-origin requests are not allowed", http.StatusForbidden)
+				return
+			}
+		}
 
 		if r.Method == "OPTIONS" {
 			w.WriteHeader(http.StatusNoContent)
 			return
 		}
 
-		proxiedPath := getSelfHubProxiedHostAndPath(selfNamespace, selfServiceName)
-
-		//avoid redirecting several times
-		if !strings.Contains(r.URL.Path, proxiedPath) {
-			r.URL.Path = fmt.Sprintf("%s%s", getSelfHubProxiedHostAndPath(selfNamespace, selfServiceName), r.URL.Path)
+		if hasDotSegment(r.URL.Path) {
+			http.Error(w, "dot segments are not allowed in the path", http.StatusBadRequest)
+			return
 		}
-		proxyHandler.ServeHTTP(w, r)
-	})
-}
 
-func getRerouteHttpHandlerSelfStatic(proxyHandler http.Handler, selfNamespace string, selfServiceName string) http.Handler {
-	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
-		r.URL.Path = strings.Replace(r.URL.Path, "/static/", fmt.Sprintf("%s/static/", getSelfHubProxiedHostAndPath(selfNamespace, selfServiceName)), 1)
+		// The API ser
```

**File**: `kubernetes/proxy_test.go` (added, +224/-0)
```diff
@@ -0,0 +1,224 @@
+package kubernetes
+
+import (
+	"net/http"
+	"net/http/httptest"
+	"testing"
+)
+
+var testProxiedPath = getSelfHubProxiedHostAndPath("ns", "svc")
+
+func TestRerouteSelfAPIRejectsForeignOrigin(t *testing.T) {
+	for _, path := range []string{"/api/mcp", "/static/js/main.js", "/static/..%2Fapi/mcp"} {
+		t.Run(path, func(t *testing.T) {
+			upstreamCalled := false
+			upstream := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+				upstreamCalled = true
+				w.WriteHeader(http.StatusOK)
+			})
+
+			req := httptest.NewRequest(http.MethodGet, "http://127.0.0.1:8899"+path, nil)
+			req.Header.Set("Origin", "http://evil.example")
+			rec := httptest.NewRecorder()
+
+			getRerouteHttpHandlerSelfAPI(upstream, testProxiedPath).ServeHTTP(rec, req)
+
+			if rec.Code != http.StatusForbidden {
+				t.Fatalf("expected the foreign origin to be refused with 403, got %d", rec.Code)
+			}
+			if got := rec.Header().Get("Access-Control-Allow-Origin"); got != "" {
+				t.Fatalf("a foreign origin was allowed to read the response: Access-Control-Allow-Origin = %q", got)
+			}
+			if got := rec.Header().Get("Access-Control-Allow-Credentials"); got != "" {
+				t.Fatalf("credentials were allowed for a foreign origin: %q", got)
+			}
+			if upstreamCalled {
+				t.Fatalf("the request was forwarded upstream")
+			}
+		})
+	}
+}
+
+func TestRerouteSelfAPIAcceptsIdentityProviderFormPost(t *testing.T) {
+	tests := []struct {
+		name      string
+		method    string
+		path      string
+		origin    string
+		forwarded bool
+	}{
+		{name: "saml acs", method: http.MethodPost, path: "/saml/acs", origin: "https://idp.example", forwarded: true},
+		{name: "saml acs opaque origin", method: http.MethodPost, path: "/saml/acs", origin: "null", forwarded: true},
+		{name: "dex callback", method: http.MethodPost, path: "/dex/callback", origin: "https://idp.example", forwarded: true},
+		{name: "saml acs read", method: http.MethodGet, path: "/saml/acs", origin: "https://idp.example", forwarded: false},
+		{name: "saml acs preflight", method: http.MethodOptions, path: "/saml/acs", origin: "https://idp.example", forwarded: false},
+		{name: "below saml acs", method: http.MethodPost, path: "/saml/acs/x", origin: "https://idp.example", forwarded: false},
+		{name: "hub api", method: http.MethodPost, path: "/api/mcp", origin: "https://idp.example", forwarded: false},
+	}
+
+	for _, tc := range tests {
+		t.Run(tc.name, func(t *testing.T) {
+			upstreamCalled := false
+			upstream := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+				upstreamCalled = true
+				w.WriteHeader(http.StatusOK)
+			})
+
+			req := httptest.NewRequest(tc.method, "http://127.0.0.1:8899"+tc.path, nil)
+			req.Header.Set("Origin", tc.origin)
+			rec := httptest.NewRecorder()
+
+			getRerouteHttpHandlerSelfAPI(upstream, testProxiedPath).ServeHTTP(rec, req)
+
+			if upstreamCalled != tc.forwarded {
+				t.Fatalf("%s %s from %q: forwarded = %v, want %v (status %d)", tc.method, tc.path, tc.origin, upstreamCalled, tc.forwarded, rec.Code)
+			}
+			if got := rec.Header().Get("Access-Control-Allow-Origin"); got != "" {
+				t.Fatalf("a foreign origin was allowed to read the response: Access-Control-Allow-Origin = %q", got)
+			}
+		})
+	}
+}
+
+func TestRerouteSelfAPIAllowsSameOrigin(t *testing.T) {
+	upstream := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		w.WriteHeader(http.StatusOK)
+	})
+
+	req := httptest.NewRequest(http.MethodGet, "http://127.0.0.1:8899/api/mcp", nil)
+	req.Header.Set("Origin", "http://127.0.0.1:8899")
+	rec := httptest.NewRecorder()
+
+	getRerouteHttpHandlerSelfAPI(upstream, testProxiedPath).ServeHTTP(rec, req)
+
+	if rec.Code != http.StatusOK {
+		t.Fatalf("expected the same origin to work, got %d", rec.Code)
+	}
+	if got := rec.Header().Get("Access-Control-Allow-Origin"); got != "http://127.0.0.1:8899" {
+		t.Fatalf("expected the request origin to be echoed, got %q", got)
+	}
+	if got := rec.Header().Get("Access-Control-Allow-Credentials"); got != "true" {
+		t.Fatalf("expected credentials to stay allowed for the same origin, got %q", got)
+	}
+}
+
+func TestRerouteSelfAPIForwardsBrowserHost(t *testing.T) {
+	forwardedHost := ""
+	upstream := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		forwardedHost = r.Header.Get("X-Forwarded-Host")
+	})
+
+	req := httptest.NewRequest(http.MethodGet, "http://127.0.0.1:8899/api/ws", nil)
+	req.Header.Set("Origin", "http://127.0.0.1:8899")
+	req.Header.Set("X-Forwarded-Host", "evil.example")
+	rec := httptest.NewRecorder()
+
+	getRerouteHttpHandlerSelfAPI(upstream, testProxiedPath).ServeHTTP(rec, req)
+
+	if forwardedHost != "127.0.0.1:8899" {
+		t.Fatalf("X-Forwarded-Host = %q, want the host the browser connected to", forwardedHost)
+	}
+}
+
+func TestRerouteSelfAPIConfinesPathToHubService(t *testing.T) {
+	tests := []struct {
+		name     string
+		target   string
+		wantPath string
+	}{
+		{name: "hub api", target: "/api/mcp", wa
```

---

### Incident Patch 2: `f3a32429` (2026-12-21)
**Commit Message**: Prevent Hub credentials from following cross-origin redirects (#1987)

* Prevent Hub credentials from following cross-origin redirects

* Allow same-host HTTPS upgrades in the Hub redirect check

---------

Co-authored-by: Alon Girmonsky <[REDACTED_EMAIL]>

**File**: `cmd/mcpRunner.go` (modified, +1/-1)
```diff
@@ -903,7 +903,7 @@ func (s *mcpServer) callDownloadFile(args map[string]any) (string, bool) {
 	// The default s.httpClient has a 30s total timeout which would fail for large files (up to 10GB).
 	// This client sets only connection-level timeouts and lets the body stream without a deadline.
 	downloadClient := &http.Client{
-		CheckRedirect: utils.StopOnSSORedirect,
+		CheckRedirect: utils.CheckHubRedirect,
 		Transport: utils.HubAuthTransportWithTokenSource(s.tokenSource, config.Config.License, &http.Transport{
 			TLSHandshakeTimeout:   10 * time.Second,
 			ResponseHeaderTimeout: 30 * time.Second,
```

**File**: `internal/connect/hub.go` (modified, +0/-98)
```diff
@@ -1,20 +1,13 @@
 package connect
 
 import (
-	"bytes"
-	"encoding/json"
 	"fmt"
-	"io"
 	"net/http"
-	"net/url"
-	"os"
 	"time"
 
-	"github.com/kubeshark/kubeshark/config"
 	"github.com/kubeshark/kubeshark/utils"
 
 	"github.com/rs/zerolog/log"
-	v1 "k8s.io/api/core/v1"
 )
 
 type Connector struct {
@@ -64,94 +57,3 @@ func (connector *Connector) isReachable(path string) (bool, error) {
 		return true, nil
 	}
 }
-
-func (connector *Connector) PostWorkerPodToHub(pod *v1.Pod) {
-	postWorkerUrl := fmt.Sprintf("%s/pods/worker", connector.url)
-
-	if podMarshalled, err := json.Marshal(pod); err != nil {
-		log.Error().Err(err).Msg("Failed to marshal the Worker pod:")
-	} else {
-		ok := false
-		for !ok {
-			var resp *http.Response
-			if resp, err = utils.Post(postWorkerUrl, "application/json", bytes.NewBuffer(podMarshalled), connector.client, config.Config.License); err != nil || resp.StatusCode != http.StatusOK {
-				if _, ok := err.(*url.Error); ok {
-					break
-				}
-				log.Warn().Err(err).Msg("Failed sending the Worker pod to Hub. Retrying...")
-			} else {
-				log.Debug().Interface("worker-pod", pod).Msg("Reported worker pod to Hub:")
-				return
-			}
-			time.Sleep(DefaultSleep)
-		}
-	}
-}
-
-type postLicenseRequest struct {
-	License string `json:"license"`
-}
-
-func (connector *Connector) PostLicense(license string) {
-	postLicenseUrl := fmt.Sprintf("%s/license", connector.url)
-
-	payload := postLicenseRequest{
-		License: license,
-	}
-
-	if payloadMarshalled, err := json.Marshal(payload); err != nil {
-		log.Error().Err(err).Msg("Failed to marshal the payload:")
-	} else {
-		ok := false
-		for !ok {
-			var resp *http.Response
-			if resp, err = utils.Post(postLicenseUrl, "application/json", bytes.NewBuffer(payloadMarshalled), connector.client, config.Config.License); err != nil || resp.StatusCode != http.StatusOK {
-				if _, ok := err.(*url.Error); ok {
-					break
-				}
-				log.Warn().Err(err).Msg("Failed sending the license to Hub. Retrying...")
-			} else {
-				log.Debug().Str("license", license).Msg("Reported license to Hub:")
-				return
-			}
-			time.Sleep(DefaultSleep)
-		}
-	}
-}
-
-func (connector *Connector) PostPcapsMerge(out *os.File) {
-	postEnvUrl := fmt.Sprintf("%s/pcaps/merge", connector.url)
-
-	if envMarshalled, err := json.Marshal(map[string]string{"query": ""}); err != nil {
-		log.Error().Err(err).Msg("Failed to marshal the env:")
-	} else {
-		ok := false
-		for !ok {
-			var resp *http.Response
-			if resp, err = utils.Post(postEnvUrl, "application/json", bytes.NewBuffer(envMarshalled), connector.client, config.Config.License); err != nil || resp.StatusCode != http.StatusOK {
-				if _, ok := err.(*url.Error); ok {
-					break
-				}
-				log.Warn().Err(err).Msg("Failed exported PCAP download. Retrying...")
-			} else {
-				defer resp.Body.Close()
-
-				// Check server response
-				if resp.StatusCode != http.StatusOK {
-					log.Error().Str("status", resp.Status).Err(err).Msg("Failed exported PCAP download.")
-					return
-				}
-
-				// Writer the body to file
-				_, err = io.Copy(out, resp.Body)
-				if err != nil {
-					log.Error().Err(err).Msg("Failed writing PCAP export:")
-					return
-				}
-				log.Info().Str("path", out.Name()).Msg("Downloaded exported PCAP:")
-				return
-			}
-			time.Sleep(DefaultSleep)
-		}
-	}
-}
```

**File**: `mcp/README.md` (modified, +7/-0)
```diff
@@ -112,6 +112,13 @@ expires the server reports a clear `401 ... token expired/invalid` message — r
 and restart. Proxy mode (default, with kube access) mints the `kubeshark-cli`
 token automatically and **auto-renews** it, so long-running sessions don't expire.
 
+Hub requests follow redirects only within the original origin (scheme, hostname,
+and effective port), plus an upgrade from `http` on port 80 to `https` on port 443
+of the same hostname. Other cross-origin redirects, including HTTPS-to-HTTP
+downgrades, fail before sending Hub credentials or tool-call bodies to the destination.
+Use the final Hub URL with `--url` rather than an address that redirects to another
+origin. SSO redirects (302/303) still return an authentication-required response.
+
 #### With Destructive Operations
 
 ```json
```

**File**: `utils/http.go` (modified, +37/-24)
```diff
@@ -6,6 +6,7 @@ import (
 	"fmt"
 	"io"
 	"net/http"
+	"net/url"
 	"strings"
 	"time"
 )
@@ -24,6 +25,9 @@ const (
 // enabled but no valid credential was presented (missing/expired license).
 var ErrHubAuthRequired = errors.New("hub requires authentication: set a valid license (config 'license') or credentials")
 
+// ErrRedirectOutsideHub is returned when a redirect leaves the Hub origin.
+var ErrRedirectOutsideHub = errors.New("refusing redirect outside the Hub origin")
+
 // hubAuthRoundTripper attaches the CLI's Hub credential to every request so any
 // client built with it authenticates to a gated Hub. It prefers a scoped
 // ServiceAccount token (CLI_AUTH_HEADER) when present, falling back to the
@@ -72,27 +76,50 @@ func staticToken(saToken string) func() string {
 	return func() string { return saToken }
 }
 
-// StopOnSSORedirect is an *http.Client CheckRedirect that does NOT follow
-// SSO-style auth redirects (302 Found / 303 See Other) — it returns the
-// redirect response so callers can detect auth-required via IsAuthRequired
-// instead of silently following it to an HTML login page (and, for downloads,
-// writing that page to disk). Other redirects (301/307/308) are still followed.
-func StopOnSSORedirect(req *http.Request, _ []*http.Request) error {
+// CheckHubRedirect returns SSO responses and rejects redirects outside the Hub origin.
+func CheckHubRedirect(req *http.Request, via []*http.Request) error {
 	if req.Response != nil {
 		switch req.Response.StatusCode {
 		case http.StatusFound, http.StatusSeeOther:
 			return http.ErrUseLastResponse
 		}
 	}
+	if len(via) == 0 || !allowedRedirect(via[len(via)-1].URL, req.URL) {
+		return ErrRedirectOutsideHub
+	}
 	return nil
 }
 
+func allowedRedirect(from, to *url.URL) bool {
+	if !strings.EqualFold(from.Hostname(), to.Hostname()) {
+		return false
+	}
+	if strings.EqualFold(from.Scheme, to.Scheme) {
+		return originPort(from) == originPort(to)
+	}
+	return strings.EqualFold(from.Scheme, "http") && strings.EqualFold(to.Scheme, "https") &&
+		originPort(from) == "80" && originPort(to) == "443"
+}
+
+func originPort(u *url.URL) string {
+	if port := u.Port(); port != "" {
+		return port
+	}
+	if strings.EqualFold(u.Scheme, "https") {
+		return "443"
+	}
+	if strings.EqualFold(u.Scheme, "http") {
+		return "80"
+	}
+	return ""
+}
+
 // NewHubHTTPClient returns an *http.Client that authenticates to the Hub with
 // the License-Key header.
 func NewHubHTTPClient(timeout time.Duration, licenseKey string) *http.Client {
 	return &http.Client{
 		Timeout:       timeout,
-		CheckRedirect: StopOnSSORedirect,
+		CheckRedirect: CheckHubRedirect,
 		Transport:     &hubAuthRoundTripper{licenseKey: licenseKey},
 	}
 }
@@ -103,7 +130,7 @@ func NewHubHTTPClient(timeout time.Duration, licenseKey string) *http.Client {
 func NewHubHTTPClientWithToken(timeout time.Duration, saToken, licenseKey string) *http.Client {
 	return &http.Client{
 		Timeout:       timeout,
-		CheckRedirect: StopOnSSORedirect,
+		CheckRedirect: CheckHubRedirect,
 		Transport:     &hubAuthRoundTripper{saTokenFunc: staticToken(saToken), licenseKey: licenseKey},
 	}
 }
@@ -115,7 +142,7 @@ func NewHubHTTPClientWithToken(timeout time.Duration, saToken, licenseKey string
 func NewHubHTTPClientWithTokenSource(timeout time.Duration, saTokenFunc func() string, licenseKey string) *http.Client {
 	return &http.Client{
 		Timeout:       timeout,
-		CheckRedirect: StopOnSSORedirect,
+		CheckRedirect: CheckHubRedirect,
 		Transport:     &hubAuthRoundTripper{saTokenFunc: saTokenFunc, licenseKey: licenseKey},
 	}
 }
@@ -141,7 +168,7 @@ func HubAuthTransportWithTokenSource(saTokenFunc func() string, licenseKey strin
 
 // IsAuthRequired reports whether the response indicates the Hub demanded
 // authentication — a 401, or a 302/303 redirect to an SSO login page (the
-// hub clients are configured not to follow those; see StopOnSSORedirect).
+// hub clients are configured not to follow those; see CheckHubRedirect).
 func IsAuthRequired(resp *http.Response) bool {
 	return resp != nil && (resp.StatusCode == http.StatusUnauthorized ||
 		resp.StatusCode == http.StatusFound || resp.StatusCode == http.StatusSeeOther)
@@ -159,20 +186,6 @@ func Get(url string, client *http.Client) (*http.Response, error) {
 	return checkError(client.Do(req))
 }
 
-// Post - When err is nil, resp always contains a non-nil resp.Body.
-// Caller should close resp.Body when done reading from it.
-func Post(url, contentType string, body io.Reader, client *http.Client, licenseKey string) (*http.Response, error) {
-	req, err := http.NewRequest(http.MethodPost, url, body)
-	if err != nil {
-		return nil, err
-	}
-	AddIgnoreCaptureHeader(req)
-	req.Header.Set("Content-Type", "application/json")
-	req.Header.Set("License-Key", licenseKey)
-
-	return checkError(client.Do(req))
-}
-
 // Do - When err is nil, resp always contains a non-nil resp.Body.
 // Caller should close resp.Body when done reading from it.
 func Do(req *http.Reques
```

**File**: `utils/http_test.go` (added, +221/-0)
```diff
@@ -0,0 +1,221 @@
+package utils
+
+import (
+	"errors"
+	"io"
+	"net/http"
+	"net/http/httptest"
+	"strings"
+	"sync/atomic"
+	"testing"
+	"time"
+)
+
+func TestHubHTTPClientRedirects(t *testing.T) {
+	factories := []struct {
+		name      string
+		token     string
+		newClient func() *http.Client
+	}{
+		{"license", "", func() *http.Client { return NewHubHTTPClient(time.Second, "test-license") }},
+		{"fixed token", "test-token", func() *http.Client {
+			return NewHubHTTPClientWithToken(time.Second, "test-token", "test-license")
+		}},
+		{"fixed token fallback", "", func() *http.Client {
+			return NewHubHTTPClientWithToken(time.Second, "", "test-license")
+		}},
+		{"token source", "test-token", func() *http.Client {
+			return NewHubHTTPClientWithTokenSource(time.Second, func() string { return "test-token" }, "test-license")
+		}},
+		{"token source fallback", "", func() *http.Client {
+			return NewHubHTTPClientWithTokenSource(time.Second, func() string { return "" }, "test-license")
+		}},
+		{"download token", "test-token", func() *http.Client {
+			return &http.Client{
+				CheckRedirect: CheckHubRedirect,
+				Transport:     HubAuthTransportWithTokenSource(func() string { return "test-token" }, "test-license", http.DefaultTransport),
+			}
+		}},
+		{"download fallback", "", func() *http.Client {
+			return &http.Client{
+				CheckRedirect: CheckHubRedirect,
+				Transport:     HubAuthTransportWithTokenSource(nil, "test-license", http.DefaultTransport),
+			}
+		}},
+	}
+	type redirectCase struct {
+		name        string
+		status      int
+		crossOrigin bool
+	}
+	var cases []redirectCase
+	for _, status := range []int{http.StatusMovedPermanently, http.StatusTemporaryRedirect, http.StatusPermanentRedirect} {
+		cases = append(cases,
+			redirectCase{http.StatusText(status) + "/same origin", status, false},
+			redirectCase{http.StatusText(status) + "/different port", status, true},
+		)
+	}
+	for _, factory := range factories {
+		for _, rc := range cases {
+			t.Run(factory.name+"/"+rc.name, func(t *testing.T) {
+				var destinationRequests atomic.Int32
+				destination := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+					destinationRequests.Add(1)
+					if got := r.Header.Get(CLI_AUTH_HEADER); got != factory.token {
+						t.Errorf("token = %q, want %q", got, factory.token)
+					}
+					wantLicense := ""
+					if factory.token == "" {
+						wantLicense = "test-license"
+					}
+					if got := r.Header.Get(LICENSE_KEY_HEADER); got != wantLicense {
+						t.Errorf("license = %q, want %q", got, wantLicense)
+					}
+					if rc.status == http.StatusTemporaryRedirect || rc.status == http.StatusPermanentRedirect {
+						body, err := io.ReadAll(r.Body)
+						if err != nil || r.Method != http.MethodPost || string(body) != "tool-call" {
+							t.Errorf("redirected tool call: method=%s body=%q err=%v", r.Method, body, err)
+						}
+					}
+					w.WriteHeader(http.StatusNoContent)
+				})
+				target := httptest.NewServer(destination)
+				defer target.Close()
+				hub := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+					if r.URL.Path == "/done" {
+						destination.ServeHTTP(w, r)
+						return
+					}
+					location := "/done"
+					if rc.crossOrigin {
+						location = target.URL + "/done"
+					}
+					http.Redirect(w, r, location, rc.status)
+				}))
+				defer hub.Close()
+
+				resp, err := factory.newClient().Post(hub.URL+"/redirect", "application/json", strings.NewReader("tool-call"))
+				if resp != nil {
+					defer resp.Body.Close()
+				}
+				if rc.crossOrigin {
+					if !errors.Is(err, ErrRedirectOutsideHub) {
+						t.Fatalf("cross-origin request error = %v", err)
+					}
+					if got := destinationRequests.Load(); got != 0 {
+						t.Fatalf("cross-origin destination received %d requests", got)
+					}
+					return
+				}
+				if err != nil {
+					t.Fatal(err)
+				}
+				if resp.StatusCode != http.StatusNoContent || destinationRequests.Load() != 1 {
+					t.Fatalf("same-origin redirect: status=%d destination requests=%d", resp.StatusCode, destinationRequests.Load())
+				}
+			})
+		}
+	}
+}
+
+func TestHubHTTPClientFollowsHTTPSUpgrade(t *testing.T) {
+	var got http.Header
+	client := NewHubHTTPClientWithToken(time.Second, "test-token", "test-license")
+	client.Transport.(*hubAuthRoundTripper).base = roundTripFunc(func(r *http.Request) *http.Response {
+		if r.URL.Scheme == "http" {
+			return redirectResponse(r, http.StatusPermanentRedirect, "https://hub.example/done")
+		}
+		got = r.Header.Clone()
+		return &http.Response{StatusCode: http.StatusNoContent, Body: http.NoBody, Request: r}
+	})
+
+	resp, err := client.Post("http://hub.example/api", "application/json", strings.NewReader("tool-call"))
+	if err != nil {
+		t.Fatal(err)
+	}
+	resp.Body.Close()
+	if resp.StatusCode != http.StatusNoContent || got.Get(CLI_AUTH_HEADER) != "test-token" {
+		t.Fatalf("upgrade: status=%d token=%q", resp.StatusCode, got.Get(CLI_AUTH_HEA
```

#### Recent Merged Pull Requests:
- **PR #1994** (closed): fix(proxy): do not expose credentialed Hub responses to any origin (@akshaytheflash)
- **PR #1993** (2026-12-21): Refuse cross-origin and DNS-rebound requests to the local proxy (@corest)
- **PR #1992** (closed): fix(proxy): do not expose credentialed Hub responses to any origin (@akshaytheflash)
- **PR #1989** (closed): :bookmark: Release v53.7.0 (@corest)
- **PR #1988** (2026-12-20): Keep MCP sessions alive after oversized input messages (@corest)
- **PR #1987** (2026-12-21): Prevent Hub credentials from following cross-origin redirects (@corest)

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

## X. Refuse cross-origin and DNS-rebound requests to the local proxy

**RULE**:
When implementing operations in `kubernetes/proxy.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kubeshark/kubeshark. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `23df2c85`: Refuse cross-origin and DNS-rebound requests to the local proxy. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `kubernetes/proxy.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	proxiedPath := getSelfHubProxiedHostAndPath(selfNamespace, selfServiceName)
	filter := newProxyFilter(proxyHost, proxiedPath)
		Handler: getRerouteHttpHandlerSelfAPI(proxyHandler, proxiedPath),
// Only loopback names, IP literals and the bind host are accepted, so a DNS-rebound name cannot reach the proxy.
func newProxyFilter(proxyHost string, proxiedPath string) *proxy.FilterServer {
	return &proxy.FilterServer{
		AcceptPaths: []*regexp.Regexp{regexp.MustCompile("^" + regexp.QuoteMeta(proxiedPath) + "(/|$)")},
		RejectPaths: proxy.MakeRegexpArrayOrDie(proxy.DefaultPathRejectRE),
		AcceptHosts: []*regexp.Regexp{
			regexp.MustCompile(`^localhost$`),
			regexp.MustCompile(`^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$`),
			regexp.MustCompile(`^\[?[0-9a-fA-F]*:[0-9a-fA-F:.]*\]?$`),
			regexp.MustCompile("^" + regexp.QuoteMeta(proxyHost) + "$"),
		},
		RejectMethods: proxy.MakeRegexpArrayOrDie(proxy.DefaultMethodRejectRE),
	}
}

// Identity providers deliver their response as a form POST from their own origin.
var identityProviderCallbackPaths = map[string]bool{
	"/saml/acs":     true,
	"/dex/callback": true,
}

func isSameOrigin(origin string, host string) bool {
	u, err := url.Parse(origin)
	r
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	filter := &proxy.FilterServer{
		AcceptPaths:   proxy.MakeRegexpArrayOrDie(proxy.DefaultPathAcceptRE),
		RejectPaths:   proxy.MakeRegexpArrayOrDie(proxy.DefaultPathRejectRE),
		AcceptHosts:   proxy.MakeRegexpArrayOrDie("^.*"),
		RejectMethods: proxy.MakeRegexpArrayOrDie(proxy.DefaultMethodRejectRE),
	}
	mux := http.NewServeMux()
	mux.Handle(k8sProxyApiPrefix, getRerouteHttpHandlerSelfAPI(proxyHandler, selfNamespace, selfServiceName))
	mux.Handle("/static/", getRerouteHttpHandlerSelfStatic(proxyHandler, selfNamespace, selfServiceName))
		Handler: mux,
func getRerouteHttpHandlerSelfAPI(proxyHandler http.Handler, selfNamespace string, selfServiceName string) http.Handler {
		w.Header().Set("Access-Control-Allow-Origin", "*")
		w.Header().Set("Access-Control-Allow-Credentials", "true")
		w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Content-Length, Accept-Encoding, X-CSRF-Token, Authorization, accept, origin, Cache-Control, X-Requested-With, x-session-token")
		w.Header().Set("Access-Control-Allow-Methods", "POST, OPTIONS, GET, PUT, DELETE")
		proxiedPath := getSelfHubProxiedHostAndPath(selfNamespace, selfServiceName)

		//avoid redirecting several times
		if !strings.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `23df2c85` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
