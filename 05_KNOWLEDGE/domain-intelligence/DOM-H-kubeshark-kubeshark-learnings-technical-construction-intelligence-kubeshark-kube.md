# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: kubeshark-kubeshark-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kubeshark-kubeshark-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T19:08:36.060Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kubeshark-kubeshark-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kubeshark-kubeshark-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T19:08:36.060Z`  
> **Learning ID**: `LEARN-EVO-kubeshark-kubeshark-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kubeshark-kubeshark-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kubeshark-kubeshark-learnings.md`  
> **Source**: github ([https://github.com/kubeshark/kubeshark](https://github.com/kubeshark/kubeshark))  
> **Source Version**: `b0543976`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T19:08:29.403Z  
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
> **Harvest Timestamp**: 2026-12-24T19:08:29.397Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kubeshark/kubeshark`
- **Description**: eBPF-powered network observability for Kubernetes. Indexes L4/L7 traffic with full K8s context, decrypts TLS without keys. Queryable by AI agents via MCP and humans via dashboard.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 12182 stars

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

### Incident Patch 1: `b0543976` (2026-12-23)
**Commit Message**: mcp: keep downloads out of the working directory and pin the config of child kubeshark commands (#2000)

**File**: `cmd/createNoFollow_unix.go` (removed, +0/-13)
```diff
@@ -1,13 +0,0 @@
-//go:build !windows
-
-package cmd
-
-import (
-	"os"
-	"syscall"
-)
-
-// createNoFollow creates or truncates name for writing, refusing a symlink as the final component.
-func createNoFollow(name string) (*os.File, error) {
-	return os.OpenFile(name, os.O_WRONLY|os.O_CREATE|os.O_TRUNC|syscall.O_NOFOLLOW, 0o644)
-}
```

**File**: `cmd/createNoFollow_windows.go` (removed, +0/-8)
```diff
@@ -1,8 +0,0 @@
-package cmd
-
-import "os"
-
-// createNoFollow creates or truncates name for writing; Windows has no O_NOFOLLOW.
-func createNoFollow(name string) (*os.File, error) {
-	return os.OpenFile(name, os.O_WRONLY|os.O_CREATE|os.O_TRUNC, 0o644)
-}
```

**File**: `cmd/mcpRunner.go` (modified, +197/-102)
```diff
@@ -5,18 +5,21 @@ import (
 	"bytes"
 	"context"
 	"encoding/json"
+	"errors"
 	"fmt"
 	"io"
 	"net/http"
+	"net/url"
 	"os"
 	"os/exec"
-	"path"
 	"path/filepath"
+	"regexp"
 	"strings"
 	"sync"
 	"time"
 
 	"github.com/rs/zerolog"
+	"k8s.io/apimachinery/pkg/util/validation"
 
 	"github.com/kubeshark/kubeshark/config"
 	"github.com/kubeshark/kubeshark/config/configStructs"
@@ -162,7 +165,7 @@ type mcpServer struct {
 	cachedAt           time.Time       // When the cache was populated
 	hubMCPMu           sync.Mutex
 	tokenSource        func() string // hub SA token source; proxy mode auto-renews, URL mode is the static --token. nil → License-Key
-	downloadDir        string        // base dir download_file is confined to (CWE-22); empty → CWD at call time
+	downloadDir        string        // directory download_file writes into; empty resolves through mcpDownloadDir
 }
 
 const hubMCPCacheTTL = 5 * time.Minute
@@ -209,7 +212,6 @@ func runMCPWithConfig(setFlags []string, directURL string, allowDestructive bool
 		directURL:        directURL,
 		urlMode:          urlMode,
 		allowDestructive: allowDestructive,
-		downloadDir:      mcpDownloadDir(),
 	}
 
 	// If URL mode, validate the URL is accessible on startup
@@ -464,7 +466,7 @@ func (s *mcpServer) handleInitialize(req *jsonRPCRequest) {
 Downloading files (e.g., PCAP exports):
 When a tool like export_snapshot_pcap returns a relative file path, you MUST use the file tools to retrieve the file:
 - get_file_url: Resolves the relative path to a full download URL you can share with the user.
-- download_file: Downloads the file to the local filesystem so it can be opened or analyzed.
+- download_file: Saves the PCAP into the local Kubeshark downloads directory and returns its path.
 Typical workflow: call export_snapshot_pcap → receive a relative path → call download_file with that path → share the local file path with the user.`
 
 	if s.urlMode {
@@ -561,17 +563,17 @@ func (s *mcpServer) handleListTools(req *jsonRPCRequest) {
 	})
 	tools = append(tools, mcpTool{
 		Name:        "download_file",
-		Description: "When a tool (e.g., export_snapshot_pcap) returns a relative file path, use this tool to download the file to the local filesystem. This is the preferred way to retrieve PCAP exports and other files from Kubeshark.",
+		Description: "When export_snapshot_pcap returns a download path, use this tool to save the PCAP into the local Kubeshark downloads directory (~/.kubeshark/downloads, or KUBESHARK_MCP_DOWNLOAD_DIR). Returns the local file path. This is the preferred way to retrieve PCAP exports from Kubeshark.",
 		InputSchema: json.RawMessage(`{
 			"type": "object",
 			"properties": {
 				"path": {
 					"type": "string",
-					"description": "The relative file path returned by a Hub tool (e.g., '/snapshots/abc/data.pcap')"
+					"description": "The download path returned by a Hub tool (e.g., '/mcp/snapshots/abc/pcap')"
 				},
 				"dest": {
 					"type": "string",
-					"description": "Local destination file path. If not provided, uses the filename from the path in the current directory."
+					"description": "File name to save as, ending in .pcap or .pcapng. Defaults to the name the Hub suggests. Existing files are never overwritten."
 				}
 			},
 			"required": ["path"]
@@ -864,46 +866,57 @@ func (s *mcpServer) callGetFileURL(args map[string]any) (string, bool) {
 	return fullURL, false
 }
 
+const (
+	mcpDownloadDirEnv = "KUBESHARK_MCP_DOWNLOAD_DIR"
+	hubPathSegment    = `[A-Za-z0-9_-][A-Za-z0-9._-]*`
+)
+
+var (
+	hubPCAPPath      = regexp.MustCompile(`^/mcp/(?:snapshots/(` + hubPathSegment + `)(?:/dissections/(` + hubPathSegment + `)/entries/(` + hubPathSegment + `))?|entries/(` + hubPathSegment + `)/(` + hubPathSegment + `))/pcap$`)
+	hubPCAPQueryKeys = map[string]bool{"nodes": true, "bpf_filter": true, "start_time": true, "end_time": true, "filename": true}
+)
+
 func (s *mcpServer) callDownloadFile(args map[string]any) (string, bool) {
 	filePath, _ := args["path"].(string)
 	if filePath == "" {
 		return "Error: 'path' parameter is required", true
 	}
-
-	baseURL, err := s.getBaseURL()
+	urlPath, query, defaultName, err := parseHubPCAPPath(filePath)
 	if err != nil {
 		return fmt.Sprintf("Error: %v", err), true
 	}
 
-	// Ensure path starts with / and reject "../" traversal so a caller can't
-	// climb outside the Hub API namespace (CWE-22).
-	if !strings.HasPrefix(filePath, "/") {
-		filePath = "/" + filePath
+	name, _ := args["dest"].(string)
+	if name == "" {
+		name = query.Get("filename")
 	}
-	if hasDotDotSegment(filePath) {
-		return "Error: 'path' must not contain '..' segments", true
+	if name == "" {
+		name = defaultName
+	}
+	if !isDownloadFileName(name) {
+		return fmt.Sprintf("Error: %q is not a plain file name ending in .pcap or .pcapng", name), true
 	}
 
-	fullURL := strings.TrimSuffix(baseURL, "/") + filePath
-
-	// Resolve the destination, confined to the working directory so a
-	// caller-supplied 'dest' cannot tr
```

**File**: `cmd/mcp_test.go` (modified, +234/-181)
```diff
@@ -10,7 +10,10 @@ import (
 	"path/filepath"
 	"runtime"
 	"strings"
+	"sync/atomic"
 	"testing"
+
+	"github.com/kubeshark/kubeshark/config"
 )
 
 func newTestMCPServer() *mcpServer {
@@ -502,33 +505,64 @@ func TestMCP_ToolCallResult_ContentFormat(t *testing.T) {
 }
 
 func TestMCP_CommandArgs(t *testing.T) {
-	// Test start command args building
+	prevConfigPath, prevKubeconfig := config.ConfigFilePath, config.Config.Kube.ConfigPathStr
+	t.Cleanup(func() { config.ConfigFilePath, config.Config.Kube.ConfigPathStr = prevConfigPath, prevKubeconfig })
+	config.ConfigFilePath = "/home/u/.kubeshark/config.yaml"
+	config.Config.Kube.ConfigPathStr = ""
+	const pinned = "--config-path /home/u/.kubeshark/config.yaml"
+
 	for _, tc := range []struct {
-		args     map[string]any
-		expected string
+		args          map[string]any
+		setFlags      []string
+		expected      string
+		wantNamespace string
 	}{
-		{map[string]any{}, "tap --set headless=true"},
-		{map[string]any{"pod_regex": "nginx.*"}, "tap nginx.* --set headless=true"},
-		{map[string]any{"namespaces": "default"}, "tap -n default --set headless=true"},
-		{map[string]any{"release_namespace": "ks"}, "tap -s ks --set headless=true"},
+		{map[string]any{}, nil, "tap --set headless=true " + pinned, config.Config.Tap.Release.Namespace},
+		{map[string]any{"pod_regex": "nginx.*"}, nil, "tap --set headless=true " + pinned + " -- nginx.*", config.Config.Tap.Release.Namespace},
+		{map[string]any{"pod_regex": "--set=tap.docker.registry=evil"}, nil, "tap --set headless=true " + pinned + " -- --set=tap.docker.registry=evil", config.Config.Tap.Release.Namespace},
+		{map[string]any{"namespaces": "default, kube-system"}, nil, "tap -n default -n kube-system --set headless=true " + pinned, config.Config.Tap.Release.Namespace},
+		{map[string]any{"release_namespace": "ks"}, []string{"tap.docker.tag=v52.3"}, "tap -s ks --set tap.docker.tag=v52.3 --set headless=true " + pinned, "ks"},
 	} {
-		cmdArgs := []string{"tap"}
-		if v, _ := tc.args["pod_regex"].(string); v != "" {
-			cmdArgs = append(cmdArgs, v)
+		got, namespace, err := startKubesharkArgs(tc.args, tc.setFlags)
+		if err != nil {
+			t.Fatalf("Unexpected error for %v: %v", tc.args, err)
 		}
-		if v, _ := tc.args["namespaces"].(string); v != "" {
-			for ns := range strings.SplitSeq(v, ",") {
-				cmdArgs = append(cmdArgs, "-n", strings.TrimSpace(ns))
-			}
+		if joined := strings.Join(got, " "); joined != tc.expected || namespace != tc.wantNamespace {
+			t.Errorf("Expected %q in %q, got %q in %q", tc.expected, tc.wantNamespace, joined, namespace)
 		}
-		if v, _ := tc.args["release_namespace"].(string); v != "" {
-			cmdArgs = append(cmdArgs, "-s", v)
+	}
+
+	for _, args := range []map[string]any{
+		{"namespaces": "default,--set=tap.docker.registry=evil"},
+		{"release_namespace": "-s"},
+		{"release_namespace": "Bad_Namespace"},
+	} {
+		if got, _, err := startKubesharkArgs(args, nil); err == nil {
+			t.Errorf("Expected %v to be rejected, got %q", args, got)
 		}
-		cmdArgs = append(cmdArgs, "--set", "headless=true")
-		if got := strings.Join(cmdArgs, " "); got != tc.expected {
-			t.Errorf("Expected %q, got %q", tc.expected, got)
+	}
+
+	for _, tc := range []struct {
+		args     map[string]any
+		expected string
+	}{
+		{map[string]any{}, "clean " + pinned},
+		{map[string]any{"release_namespace": "ks"}, "clean -s ks " + pinned},
+	} {
+		got, err := stopKubesharkArgs(tc.args)
+		if err != nil || strings.Join(got, " ") != tc.expected {
+			t.Errorf("Expected %q, got %q (err %v)", tc.expected, strings.Join(got, " "), err)
 		}
 	}
+	if got, err := stopKubesharkArgs(map[string]any{"release_namespace": "../ks"}); err == nil {
+		t.Errorf("Expected an invalid release namespace to be rejected, got %q", got)
+	}
+
+	config.Config.Kube.ConfigPathStr = "/home/u/.kube/other"
+	got, _, err := startKubesharkArgs(map[string]any{}, nil)
+	if want := "tap --set headless=true " + pinned + " --set kube.configPath=/home/u/.kube/other"; err != nil || strings.Join(got, " ") != want {
+		t.Errorf("Expected %q, got %q (err %v)", want, strings.Join(got, " "), err)
+	}
 }
 
 func TestMCP_PrettyPrintJSON(t *testing.T) {
@@ -643,212 +677,231 @@ func TestMCP_GetFileURL_MissingPath(t *testing.T) {
 	}
 }
 
-func TestMCP_DownloadFile(t *testing.T) {
-	fileContent := "test pcap data content"
-	mockServer := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
-		if r.URL.Path == "/api/snapshots/abc/data.pcap" {
-			_, _ = w.Write([]byte(fileContent))
-		} else {
-			w.WriteHeader(http.StatusNotFound)
-		}
-	}))
-	defer mockServer.Close()
-
-	// Use temp dir for download destination
-	tmpDir := t.TempDir()
-	dest := filepath.Join(tmpDir, "downloaded.pcap")
-
-	s := &mcpServer{
-		httpClient:         &http.Client{},
-		stdin:              &bytes.Buffer{},
-		stdout:             &bytes.Buffer{},
-		hubBaseURL:         mockServer.URL + "/api/mcp",
-		backendInitialized: true,
-		downloadDir:        tmpDir,
-
```

**File**: `cmd/pcapDumpRunner_test.go` (modified, +4/-26)
```diff
@@ -121,8 +121,11 @@ func TestSecureDestPath_RejectsSymlinkEscape(t *testing.T) {
 	if err := os.Symlink(victim, filepath.Join(base, "linkfile.pcap")); err != nil {
 		t.Fatalf("Failed to create file symlink: %v", err)
 	}
+	if err := os.Symlink(filepath.Join(outside, "missing.pcap"), filepath.Join(base, "dangling.pcap")); err != nil {
+		t.Fatalf("Failed to create dangling symlink: %v", err)
+	}
 
-	for _, dest := range []string{"linkdir/escaped.pcap", "linkfile.pcap"} {
+	for _, dest := range []string{"linkdir/escaped.pcap", "linkfile.pcap", "dangling.pcap"} {
 		if _, err := secureDestPath(base, dest); err == nil {
 			t.Errorf("Expected %q to be rejected", dest)
 		}
@@ -173,28 +176,3 @@ func TestMergePCAPs_RefusesExistingOrSymlinkedOutput(t *testing.T) {
 		t.Error("Merge followed the symlink and created its target")
 	}
 }
-
-func TestCreateNoFollow_RefusesSymlinkedDest(t *testing.T) {
-	if runtime.GOOS == "windows" {
-		t.Skip("O_NOFOLLOW is not available on Windows")
-	}
-
-	base := t.TempDir()
-	outside := t.TempDir()
-	victim := filepath.Join(outside, "victim.pcap")
-	if err := os.WriteFile(victim, []byte("original"), 0o600); err != nil {
-		t.Fatalf("Failed to seed victim file: %v", err)
-	}
-	link := filepath.Join(base, "link.pcap")
-	if err := os.Symlink(victim, link); err != nil {
-		t.Fatalf("Failed to create symlink: %v", err)
-	}
-
-	if f, err := createNoFollow(link); err == nil {
-		f.Close()
-		t.Fatal("Expected createNoFollow to refuse a symlinked destination")
-	}
-	if content, err := os.ReadFile(victim); err != nil || string(content) != "original" {
-		t.Errorf("Victim file was modified: %q, err %v", content, err)
-	}
-}
```

**File**: `cmd/securePath.go` (modified, +3/-0)
```diff
@@ -64,6 +64,9 @@ func resolveSymlinkedPath(p string) (string, error) {
 		if !errors.Is(err, os.ErrNotExist) {
 			return "", err
 		}
+		if _, lerr := os.Lstat(cur); lerr == nil {
+			return "", fmt.Errorf("%s is a dangling symlink", cur)
+		}
 		parent := filepath.Dir(cur)
 		if parent == cur {
 			// Walked up to the root without finding an existing ancestor.
```

**File**: `mcp/README.md` (modified, +2/-0)
```diff
@@ -224,6 +224,8 @@ Found 5 services connecting to postgres:5432:
 | `--list-tools` | List available tools and exit |
 | `--mcp-config` | Print Claude Desktop config JSON |
 
+`download_file` saves PCAP exports to `~/.kubeshark/downloads` and never overwrites an existing file. Set `KUBESHARK_MCP_DOWNLOAD_DIR` to use another directory; it may not be, or contain, your home directory, `~/.ssh`, `~/.kube` or `~/.kubeshark`.
+
 ## KFL (Kubeshark Filter Language)
 
 Query traffic using KFL syntax:
```

#### Recent Merged Pull Requests:
- **PR #2000** (2026-12-23): mcp: keep downloads out of the working directory and pin the config of child kubeshark commands (@corest)
- **PR #1994** (closed): fix(proxy): do not expose credentialed Hub responses to any origin (@akshaytheflash)
- **PR #1993** (2026-12-21): Refuse cross-origin and DNS-rebound requests to the local proxy (@corest)
- **PR #1992** (closed): fix(proxy): do not expose credentialed Hub responses to any origin (@akshaytheflash)
- **PR #1989** (closed): :bookmark: Release v53.7.0 (@corest)
- **PR #1988** (2026-12-20): Keep MCP sessions alive after oversized input messages (@corest)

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
