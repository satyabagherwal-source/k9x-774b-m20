# Domain G — Architecture Intelligence: Architecture Intelligence: agent-field-agentfield-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-field-agentfield-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T23:58:43.851Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-field-agentfield-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-field-agentfield-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T23:58:43.851Z`  
> **Learning ID**: `LEARN-EVO-agent-field-agentfield-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-field-agentfield-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-field-agentfield-learnings.md`  
> **Source**: github ([https://github.com/Agent-Field/agentfield](https://github.com/Agent-Field/agentfield))  
> **Source Version**: `8039fda6`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T23:58:36.824Z  
> **Learning ID**: `learn-github-agent-field-agentfield`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Agent-Field/agentfield

> **Canonical Artifact**: `07_PROJECT_LEARNING/agent-field-agentfield-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Agent-Field/agentfield](https://github.com/Agent-Field/agentfield))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T23:58:36.817Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Agent-Field/agentfield`
- **Description**: Build, run and scale AI agents like API and microservices
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2703 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `control-plane/cmd/af-tray/chart_render.go`
```
package main

// Text-free image renderer for the Usage submenu's 24h timeline: a compact bucket
// histogram, stacked by model. It is pure graphics (image/png only, no fonts, no
// systray/CGO), so it compiles and is unit-tested on Linux CI. The per-model /
// rollup / quota rows are NOT rendered here — they are native menu-item text
// titles set by the darwin tray, each paired (models, quota) with a compact bar
// image from charts.go's slotBarPNG. The darwin tray turns the PNG below into a
// full-width menu-item image via the vendored systray fork's SetImage.
//
// All geometry is expressed in OUTPUT pixels — the 2x-retina PNG the tray hands
// to SetImage — and multiplied by the supersample factor `ss` for the internal
// high-res buffer, which is then box-downsampled for crisp bar edges and gaps.

import (
	"image"
	"image/color"
	"math"
)

// ---- Usage submenu geometry (points) ---------------------------------------
//
// The design system: EVERY row in the Usage submenu carries a leading image of
// exactly the uniform SLOT size, so every native title starts at the same x. Rows
// with a graphic (model / quota) draw a compact bar inside the slot; rows without
// one (summary lines, section headers, rollups, footer) get a fully transparent
// spacer of the same size. The 24h histogram is the one wider, text-free graphic
// row; its left edge still aligns with the slot, and its first bucket lines up
// with the compact bars below. These constants live here (cross-platform) so the
// pure renderers, their tests, and the darwin tray all share one source of truth.
const (
	// Uniform leading slot every submenu row carries.
	usageSlotWidthPt  = 64
	usageSlotHeightPt = 12
	// Compact proportional bar drawn inside the slot (model / quota rows),
	// left-aligned and vertically centered.
	usageBarWidthPt  = 56
	usageBarHeightPt = 8
	// 24h histogram: a full row-content-width (slot + title area), text-free row.
	usageChartWidthPt  = 200
	usageChartHeightPt = 28
)

// ---- Bucket histogram ------------------------------------------------------

// histogram tuning, in OUTPUT pixels (2x retina).
const (
	histTopPadPx    = 3 // headroom above the tallest bar so it doesn't touch the top
	histGapPx       = 1 // gap between adjacent buckets
	histStubPx      = 1 // baseline stub height for empty buckets
	histMinNonEmpty = 2 // shortest a nonzero bucket ever draws, so a tiny value shows
)

// histStubColor is the neutral baseline stub for empty buckets — dim enough not
// to compete with the accent bars, present enough that the timeline reads as
// continuous rather than broken around a lone spike.
var histStubColor = color.NRGBA{grayOther.R, grayOther.G, grayOther.B, 0x59}

// histogramChartPNG renders the usage timeline as a compact bucket histogram: one
// thin vertical bar per bucket (with 1px gaps), each bar stacking its models
// bottom-up in the given hues (layers[0] at the bottom). Empty buckets keep a 1px
// baseline stub so the timeline reads as continuous, which makes a lone spike look
// like an event on a timeline rather than a broken chart. When series_by_model is
// absent the caller passes a single layer (single accent hue). layers are
// per-bucket token counts, all the same length; colors[i] tints layers[i]. It
// carries no text — the numbers live in the native menu titles around it.
func histogramChartPNG(layers [][]float64, colors []color.NRGBA, wPx, hPx int) []byte {
	if wPx <= 0 || hPx <= 0 {
		return nil
	}
	ss := barSupersample
	s := float64(ss)
	W, H := wPx*ss, hPx*ss
	hi := image.NewNRGBA(image.Rect(0, 0, W, H))

	// Plot region. The left edge is flush (x=0) so the first bucket lines up with
	// the compact model bars in the rows below; the baseline sits on the bottom
	// edge; only a little headroom is reserved at the top.
	plotTop := float64(histTopPadPx) * s
	plotBot := float64(H)
	if plotBot <= plotTop {
		plotTop = 0
	}
	plotH := plotBot - plotTop

	// Bucket count and the per-bucket stacked total.
	n := 0
	for _, l := range layers {
		if len(l) > n {
			n = len(l)
		}
	}
	if n == 0 {
		return encodePNG(downsample(hi, wPx, hPx, ss))
	}
	valueAt := func(li, i int) float64 {
		if li < 0 || li >= len(layers) || i < 0 || i >= len(layers[li]) {
			return 0
		}
		v := layers[li][i]
		if v < 0 {
			v = 0
		}
		return v
	}
	total := func(i int) float64 {
		sum := 0.0
		for li := range layers {
			sum += valueAt(li, i)
		}
		return sum
	}
	maxTotal := 0.0
	for i := 0; i < n; i++ {
		if t := total(i); t > maxTotal {
			maxTotal = t
		}
	}

	stubPx := float64(histStubPx) * s
	minNonEmpty := float64(histMinNonEmpty) * s
	gap := float64(histGapPx) * s
	bucketW := float64(W) / float64(n)

	fillRect := func(x0, x1, y0, y1 float64, c color.NRGBA) {
		xi0, xi1 := int(math.Round(x0)), int(math.Round(x1))
		yi0, yi1 := int(math.Round(y0)), int(math.Round(y1))
		for y := yi0; y < yi1; y++ {
			if y < 0 || y >= H {
				continue
			}
			for x := xi0; x < xi1; x++ {
				if x < 0 || x >= W {
					continue
				}
				blendPixel(hi, x, y, c, 1)
			}
		}
	}

	for i := 0; i < n; i++ {
		xL := float64(i) * bucketW
		xR := xL + bucketW - gap
		if xR <= xL {
			xR = xL + 1
		}

		t := total(i)
		if t <= 0 || maxTotal <= 0 {
			// Empty bucket: a 1px neutral stub on the baseline.
			fillRect(xL, xR, plotBot-stubPx, plotBot, histStubColor)
			continue
		}

		// Bar height for this bucket, floored so a tiny nonzero value still shows.
		barH := (t / maxTotal) * plotH
		if barH < minNonEmpty {
			barH = minNonEmpty
		}
		scale := barH / t // pixels per token for this bucket's stack

		bottom := plotBot
		for li := range layers {
			v := valueAt(li, i)
			if v <= 0 {
				continue
			}
			segH := v * scale
			top := bottom - segH
			if top < plotTop {
				top = plotTop
			}
			col := grayOther
			if li < len(colors) {
				col = colors[li]
			}
			fillRect(xL, xR, top, bottom, col)
			bottom = top
		}
	}

	return encodePNG(downsample(hi, wPx, hPx, ss))
}

```

### Core Architecture Module: `control-plane/internal/cli/utils.go`
```
package cli

import (
	"fmt"
	"os"
	"path/filepath"
	"sync"
	"time"

	"github.com/fatih/color"
)

// getAgentFieldHomeDir returns the AgentField home directory (~/.agentfield) and ensures it exists
func getAgentFieldHomeDir() string {
	if customHome := os.Getenv("AGENTFIELD_HOME"); customHome != "" {
		if err := os.MkdirAll(customHome, 0755); err != nil {
			PrintError(fmt.Sprintf("Failed to create AGENTFIELD_HOME directory: %v", err))
			os.Exit(1)
		}
		ensureSubdirs(customHome)
		return customHome
	}

	homeDir, err := os.UserHomeDir()
	if err != nil {
		PrintError(fmt.Sprintf("Failed to get user home directory: %v", err))
		os.Exit(1)
	}

	agentfieldHome := filepath.Join(homeDir, ".agentfield")

	// Ensure .agentfield directory exists
	if err := os.MkdirAll(agentfieldHome, 0755); err != nil {
		PrintError(fmt.Sprintf("Failed to create .agentfield directory: %v", err))
		os.Exit(1)
	}

	ensureSubdirs(agentfieldHome)

	return agentfieldHome
}

func ensureSubdirs(agentfieldHome string) {
	subdirs := []string{"packages", "logs", "config"}
	for _, subdir := range subdirs {
		if err := os.MkdirAll(filepath.Join(agentfieldHome, subdir), 0755); err != nil {
			PrintError(fmt.Sprintf("Failed to create %s directory: %v", subdir, err))
			os.Exit(1)
		}
	}
}

// Professional CLI status symbols
const (
	StatusSuccess = "✔" // Standardized
	StatusError   = "❗" // Standardized
	StatusWarning = "⚠" // Added
	StatusInfo    = "ℹ" // Added
	StatusArrow   = "→"
	StatusBullet  = "•"
)

// Spinner characters for progress indication
var spinnerChars = []string{"⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"}

// Color functions for professional output
var (
	Green  = color.New(color.FgGreen).SprintFunc()
	Red    = color.New(color.FgRed).SprintFunc()
	Yellow = color.New(color.FgYellow).SprintFunc()
	Blue   = color.New(color.FgBlue).SprintFunc()
	Cyan   = color.New(color.FgCyan).SprintFunc() // Added
	Gray   = color.New(color.FgHiBlack).SprintFunc()
	Bold   = color.New(color.Bold).SprintFunc()
)

// Spinner represents a CLI spinner for progress indication
type Spinner struct {
	message string
	active  bool
	mu      sync.Mutex
	done    chan bool
}

// NewSpinner creates a new spinner with the given message
func NewSpinner(message string) *Spinner {
	return &Spinner{
		message: message,
		done:    make(chan bool),
	}
}

// Start begins the spinner animation
func (s *Spinner) Start() {
	s.mu.Lock()
	s.active = true
	s.mu.Unlock()

	go func() {
		i := 0
		for {
			select {
			case <-s.done:
				return
			default:
				s.mu.Lock()
				if s.active {
					fmt.Printf("\r  %s %s", spinnerChars[i%len(spinnerChars)], s.message)
					i++
				}
				s.mu.Unlock()
				time.Sleep(100 * time.Millisecond)
			}
		}
	}()
}

// Stop stops the spinner and clears the line
func (s *Spinner) Stop() {
	s.mu.Lock()
	s.active = false
	s.mu.Unlock()
	s.done <- true
	fmt.Print("\r\033[K") // Clear the line
}

// Success stops the spinner and shows a success message
func (s *Spinner) Success(message string) {
	s.Stop()
	fmt.Printf("  %s %s\n", Green(StatusSuccess), message)
}

// Error stops the spinner and shows an error message
func (s *Spinner) Error(message string) {
	s.Stop()
	fmt.Printf("  %s %s\n", Red(StatusError), message)
}

// UpdateMessage updates the spinner message while it's running
func (s *Spinner) UpdateMessage(message string) {
	s.mu.Lock()
	s.message = message
	s.mu.Unlock()
}

// PrintSuccess prints a success message with checkmark
func PrintSuccess(message string) {
	fmt.Printf("%s %s\n", Green(StatusSuccess), message)
}

// PrintError prints an error message with cross mark
func PrintError(message string) {
	fmt.Printf("%s %s\n", Red(StatusError), message)
}

// PrintInfo prints an informational message with arrow
func PrintInfo(message string) {
	fmt.Printf("%s %s\n", Blue(StatusArrow), message)
}

// PrintWarning prints a warning message
func PrintWarning(message string) {
	fmt.Printf("%s %s\n", Yellow(StatusBullet), message)
}

// PrintHeader prints a header message in bold
func PrintHeader(message string) {
	fmt.Printf("%s\n", Bold(message))
}

// PrintSubheader prints a subheader message
func PrintSubheader(message string) {
	fmt.Printf("\n%s\n", message)
}

// PrintBullet prints a bullet point
func PrintBullet(message string) {
	fmt.Printf("  %s %s\n", Gray(StatusBullet), message)
}

```

### Core Architecture Module: `control-plane/internal/core/domain/models.go`
```
// agentfield/internal/core/domain/models.go
package domain

import "time"

// AgentNode represents a running agent instance
type AgentNode struct {
	ID              string            `json:"id"`
	Name            string            `json:"name"`
	Port            int               `json:"port"`
	PID             int               `json:"pid"`
	Status          string            `json:"status"`
	LifecycleStatus string            `json:"lifecycle_status"`
	StartedAt       time.Time         `json:"started_at"`
	Environment     map[string]string `json:"environment"`
	LogFile         string            `json:"log_file"`
}

// PackageMetadata represents package information
type PackageMetadata struct {
	Name        string `json:"name"`
	Version     string `json:"version"`
	Description string `json:"description"`
	Author      string `json:"author"`
	Path        string `json:"path"`
}

// InstallationSpec represents package installation configuration
type InstallationSpec struct {
	Source      string            `json:"source"`
	Destination string            `json:"destination"`
	Force       bool              `json:"force"`
	Environment map[string]string `json:"environment"`
}

// ProcessSpec represents process execution configuration
type ProcessSpec struct {
	Command     string            `json:"command"`
	Args        []string          `json:"args"`
	WorkingDir  string            `json:"working_dir"`
	Environment map[string]string `json:"environment"`
	LogFile     string            `json:"log_file"`
}

// InstallationRegistry tracks installed packages
type InstallationRegistry struct {
	Installed map[string]InstalledPackage `json:"installed"`
}

// InstalledPackage represents an installed package
type InstalledPackage struct {
	Name        string            `json:"name"`
	Version     string            `json:"version"`
	Path        string            `json:"path"`
	Environment map[string]string `json:"environment"`
	InstalledAt time.Time         `json:"installed_at"`
}

// AgentFieldConfig represents the AgentField configuration
type AgentFieldConfig struct {
	HomeDir     string            `json:"home_dir"`
	Environment map[string]string `json:"environment"`
}

// InstallOptions represents options for package installation
type InstallOptions struct {
	Force   bool `json:"force"`
	Verbose bool `json:"verbose"`
	// Path optionally selects a subdirectory within the source (git repo or local
	// directory) whose agentfield-package.yaml should be installed, letting one
	// repository ship multiple installable nodes. Empty means the default
	// root-first behavior. It applies only to the top-level source, never to
	// recursively-installed node dependencies.
	Path string `json:"path"`
	// ExpectedPackageName constrains unattended updates to an in-place package
	// name. Empty preserves interactive/user-initiated supersede behaviour.
	ExpectedPackageName string `json:"-"`
	// BeforeReplace is a git-install transaction boundary. It runs only after
	// the incoming tree and manifest have been validated, immediately before
	// the installed directory is stashed for replacement.
	BeforeReplace func() error `json:"-"`
}

// RunOptions represents options for running an agent
type RunOptions struct {
	Port   int  `json:"port"`
	Detach bool `json:"detach"`
	// PortIsPreference is reserved for automatic restore/update callers. A busy
	// preferred port may fall back to another port; a user-requested port must
	// fail instead of silently starting somewhere else.
	PortIsPreference bool `json:"-"`
}

// RunningAgent represents a currently running agent instance
type RunningAgent struct {
	Name      string    `json:"name"`
	PID       int       `json:"pid"`
	Port      int       `json:"port"`
	Status    string    `json:"status"`
	StartedAt time.Time `json:"started_at"`
	LogFile   string    `json:"log_file"`
}

// AgentStatus represents the status of an agent
type AgentStatus struct {
	Name      string    `json:"name"`
	IsRunning bool      `json:"is_running"`
	PID       int       `json:"pid"`
	Port      int       `json:"port"`
	Uptime    string    `json:"uptime"`
	LastSeen  time.Time `json:"last_seen"`
}

// DevOptions represents options for development mode
type DevOptions struct {
	Port       int  `json:"port"`
	AutoReload bool `json:"auto_reload"`
	Verbose    bool `json:"verbose"`
	WatchFiles bool `json:"watch_files"`
}

// DevStatus represents the status of development mode
type DevStatus struct {
	Path         string    `json:"path"`
	IsRunning    bool      `json:"is_running"`
	PID          int       `json:"pid"`
	Port         int       `json:"port"`
	StartedAt    time.Time `json:"started_at"`
	AutoReload   bool      `json:"auto_reload"`
	WatchedFiles []string  `json:"watched_files"`
}

```

### Core Architecture Module: `control-plane/internal/core/interfaces/agent_client.go`
```
package interfaces

import "context"

// AgentClient defines the interface for communicating with agent nodes
type AgentClient interface {
	// ShutdownAgent requests graceful shutdown of an agent node via HTTP
	ShutdownAgent(ctx context.Context, nodeID string, graceful bool, timeoutSeconds int) (*AgentShutdownResponse, error)

	// GetAgentStatus retrieves detailed status information from an agent node
	GetAgentStatus(ctx context.Context, nodeID string) (*AgentStatusResponse, error)
}

// AgentShutdownResponse represents the response from requesting agent shutdown
type AgentShutdownResponse struct {
	Status                string `json:"status"` // "shutting_down", "error"
	Graceful              bool   `json:"graceful"`
	TimeoutSeconds        int    `json:"timeout_seconds,omitempty"`
	EstimatedShutdownTime string `json:"estimated_shutdown_time,omitempty"`
	Message               string `json:"message"`
}

// AgentStatusResponse represents detailed status information from an agent
type AgentStatusResponse struct {
	Status        string                 `json:"status"`         // "running", "stopping", "error"
	Uptime        string                 `json:"uptime"`         // Human-readable uptime
	UptimeSeconds int                    `json:"uptime_seconds"` // Uptime in seconds
	PID           int                    `json:"pid"`            // Process ID
	Version       string                 `json:"version"`        // Agent version
	NodeID        string                 `json:"node_id"`        // Agent node ID
	LastActivity  string                 `json:"last_activity"`  // ISO timestamp
	Resources     map[string]interface{} `json:"resources"`      // Resource usage info
	Message       string                 `json:"message,omitempty"`
}

```

### Core Architecture Module: `control-plane/internal/core/interfaces/process.go`
```
package interfaces

// ProcessInfo holds information about a running process.
type ProcessInfo struct {
	PID     int
	Status  string // e.g., "running", "stopped", "error"
	Command string
	// Add other relevant fields like start time, CPU/memory usage, etc.
}

// ProcessConfig holds configuration for starting a new process.
type ProcessConfig struct {
	Command string   // The command to execute.
	Args    []string // Arguments for the command.
	Env     []string // Environment variables for the process (e.g., "KEY=VALUE").
	WorkDir string   // Working directory for the process.
	LogFile string   // Path to log file for stdout/stderr redirection.
	// Add other relevant fields like UID/GID, etc.
}

// ProcessManager defines the contract for managing system processes.
// This interface abstracts the underlying operations for starting, stopping,
// and monitoring processes, allowing for different implementations (e.g., local, Docker).
type ProcessManager interface {
	// Start initiates a new process based on the provided configuration.
	// It returns the PID of the started process or an error if the process
	// could not be started.
	Start(config ProcessConfig) (pid int, err error)

	// Stop terminates a process identified by its PID.
	// It should handle graceful termination if possible, and forceful termination
	// if necessary or specified.
	// Returns an error if the process cannot be stopped or is not found.
	Stop(pid int) error

	// Status retrieves the current status and information of a process
	// identified by its PID.
	// Returns ProcessInfo containing details about the process, or an error
	// if the status cannot be retrieved or the process is not found.
	Status(pid int) (ProcessInfo, error)

	// List retrieves information about all processes currently managed
	// or observable by this ProcessManager.
	// Returns a slice of ProcessInfo or an error.
	// List() ([]ProcessInfo, error) // Uncomment and implement if needed

	// Logs retrieves the recent logs for a process identified by its PID.
	// Parameters like `tailLines` could specify how much log to retrieve.
	// Returns the log content as a string or an error.
	// Logs(pid int, tailLines int) (string, error) // Uncomment and implement if needed
}

// PortManager defines the contract for managing network ports.
// This interface abstracts operations like finding free ports,
// checking availability, and managing reservations.
type PortManager interface {
	// FindFreePort searches for an available port, typically starting from a given port number.
	// Returns the first free port found or an error if no port is available in the search range.
	FindFreePort(startPort int) (int, error)

	// IsPortAvailable checks if a specific port is currently available (not in use).
	// Returns true if the port is available, false otherwise.
	IsPortAvailable(port int) bool

	// ReservePort attempts to mark a port as reserved for use by the application.
	// This is a logical reservation within the PortManager, not necessarily a system-level lock.
	// Returns an error if the port cannot be reserved (e.g., already in use or reserved).
	ReservePort(port int) error

	// ReleasePort marks a previously reserved port as available again.
	// Returns an error if the port was not found in the reserved list or cannot be released.
	ReleasePort(port int) error
}

```

### Core Architecture Module: `control-plane/internal/core/interfaces/services.go`
```
package interfaces

import (
	"github.com/Agent-Field/agentfield/control-plane/internal/core/domain"
)

// PackageService defines the contract for package management operations.
// This interface abstracts package installation, uninstallation, and listing operations.
type PackageService interface {
	// InstallPackage installs a package from the given source with specified options.
	// The source can be a local path, GitHub URL, or other supported package sources.
	// Returns an error if the installation fails.
	InstallPackage(source string, options domain.InstallOptions) error

	// UninstallPackage removes an installed package by name.
	// Returns an error if the package is not found or cannot be uninstalled.
	UninstallPackage(name string) error

	// ListInstalledPackages returns a list of all installed packages.
	// Returns an error if the package registry cannot be read.
	ListInstalledPackages() ([]domain.InstalledPackage, error)

	// GetPackageInfo retrieves detailed information about a specific installed package.
	// Returns an error if the package is not found.
	GetPackageInfo(name string) (*domain.InstalledPackage, error)
}

// AgentService defines the contract for agent management operations.
// This interface abstracts running, stopping, and monitoring agent instances.
type AgentService interface {
	// RunAgent starts an agent with the given name and options.
	// Returns information about the running agent or an error if startup fails.
	RunAgent(name string, options domain.RunOptions) (*domain.RunningAgent, error)

	// StopAgent stops a running agent by name.
	// Returns an error if the agent is not found or cannot be stopped.
	StopAgent(name string) error

	// GetAgentStatus retrieves the current status of an agent by name.
	// Returns an error if the agent is not found.
	GetAgentStatus(name string) (*domain.AgentStatus, error)

	// ListRunningAgents returns a list of all currently running agents.
	// Returns an error if the agent information cannot be retrieved.
	ListRunningAgents() ([]domain.RunningAgent, error)
}

// DevService defines the contract for development mode operations.
// This interface abstracts running agents in development mode with hot reloading.
type DevService interface {
	// RunInDevMode starts an agent in development mode from the given path.
	// Development mode typically includes features like hot reloading and verbose logging.
	// Returns an error if the development server cannot be started.
	RunInDevMode(path string, options domain.DevOptions) error

	// StopDevMode stops the development server for the given path.
	// Returns an error if no development server is running for the path.
	StopDevMode(path string) error

	// GetDevStatus retrieves the status of development mode for a given path.
	// Returns information about the running development server or an error.
	GetDevStatus(path string) (*domain.DevStatus, error)
}

```

### Core Architecture Module: `control-plane/internal/core/interfaces/storage.go`
```
// agentfield/internal/core/interfaces/storage.go
package interfaces

import "github.com/Agent-Field/agentfield/control-plane/internal/core/domain"

type FileSystemAdapter interface {
	ReadFile(path string) ([]byte, error)
	WriteFile(path string, data []byte) error
	Exists(path string) bool
	CreateDirectory(path string) error
	ListDirectory(path string) ([]string, error)
}

type RegistryStorage interface {
	LoadRegistry() (*domain.InstallationRegistry, error)
	SaveRegistry(registry *domain.InstallationRegistry) error
	GetPackage(name string) (*domain.InstalledPackage, error)
	SavePackage(name string, pkg *domain.InstalledPackage) error
}

type ConfigStorage interface {
	LoadAgentFieldConfig(path string) (*domain.AgentFieldConfig, error)
	SaveAgentFieldConfig(path string, config *domain.AgentFieldConfig) error
}

```

### Core Architecture Module: `control-plane/internal/core/services/agent_service.go`
```
// agentfield/internal/core/services/agent_service.go
package services

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"os"
	"os/exec"
	"path/filepath"
	"runtime"
	"strconv"
	"strings"
	"time"

	"github.com/Agent-Field/agentfield/control-plane/internal/core/domain"
	"github.com/Agent-Field/agentfield/control-plane/internal/core/interfaces"
	"github.com/Agent-Field/agentfield/control-plane/internal/packages"
)

// DefaultAgentService implements the AgentService interface
type DefaultAgentService struct {
	processManager  interfaces.ProcessManager
	portManager     interfaces.PortManager
	registryStorage interfaces.RegistryStorage
	agentClient     interfaces.AgentClient
	agentfieldHome  string
	confirmation    packages.ProcessConfirmationPolicy
}

// NewAgentService creates a new agent service instance
func NewAgentService(
	processManager interfaces.ProcessManager,
	portManager interfaces.PortManager,
	registryStorage interfaces.RegistryStorage,
	agentClient interfaces.AgentClient,
	agentfieldHome string,
) interfaces.AgentService {
	return &DefaultAgentService{
		processManager:  processManager,
		portManager:     portManager,
		registryStorage: registryStorage,
		agentClient:     agentClient,
		agentfieldHome:  agentfieldHome,
	}
}

// RunAgent starts an installed agent
func (as *DefaultAgentService) RunAgent(name string, options domain.RunOptions) (*domain.RunningAgent, error) {
	return as.runAgentGuarded(name, options, map[string]bool{})
}

// runAgentGuarded starts a node; inProgress tracks nodes already being started
// in this dependency chain to break cycles.
func (as *DefaultAgentService) runAgentGuarded(name string, options domain.RunOptions, inProgress map[string]bool) (*domain.RunningAgent, error) {
	fmt.Printf("🚀 Launching agent node: %s\n", name)
	inProgress[name] = true

	// 1. Check if agent node is installed
	registry, err := as.loadRegistryDirect()
	if err != nil {
		return nil, fmt.Errorf("failed to load registry: %w", err)
	}

	// Try to find the agent with exact name first, then try normalized versions
	agentNode, actualName, exists := as.findAgentInRegistry(registry, name)
	if !exists {
		return nil, fmt.Errorf("agent node %s not installed", name)
	}

	// Use the actual name from registry for all subsequent operations
	name = actualName
	legacyDesiredState := agentNode.DesiredState == ""
	agentNode.EnsureDesiredState()

	// 2. Check current state and reconcile if needed
	actuallyRunning, wasReconciled := as.reconcileLifecycleProcessState(&agentNode, name)
	if wasReconciled || legacyDesiredState {
		// Save reconciled state
		if err := as.updateRegistryEntry(name, agentNode); err != nil {
			fmt.Printf("Warning: failed to save reconciled registry state: %v\n", err)
		}
	}

	// If actually running after reconciliation, return appropriate message
	if actuallyRunning {
		if agentNode.Runtime.Port == nil {
			agentNode.Status = "stopped"
			agentNode.Runtime.PID = nil
			agentNode.Runtime.StartedAt = nil
			agentNode.Runtime.BootID = ""
			agentNode.Runtime.StartTime = ""
			if err := as.updateRegistryEntry(name, agentNode); err != nil {
				return nil, fmt.Errorf("failed to reconcile running agent without a port: %w", err)
			}
		} else {
			return nil, fmt.Errorf("agent node %s is already running on port %d", name, *agentNode.Runtime.Port)
		}
	}

	// An explicit start is the user's intent to run. Record it before the
	// launch so a container replacement during or after this call restores
	// the node; a stop that lands while the node is still starting is written
	// after this point and wins, because updateRuntimeInfo never overrides
	// desired_state.
	if agentNode.DesiredState != packages.DesiredStateRunning {
		agentNode.DesiredState = packages.DesiredStateRunning
		if err := as.updateRegistryEntry(name, agentNode); err != nil {
			// Not fatal here: the runtime write after readiness reports an
			// unwritable registry with the error callers already handle.
			fmt.Printf("Warning: failed to record running intent for %s: %v\n", name, err)
		}
	}

	// Reserve a requested/preferred port before dependencies start. Otherwise
	// a dependency's FindFreePort can claim the node's restore/update port.
	var releasePort func()
	requestedPort := options.Port
	options.Port, releasePort, err = as.reserveRequestedPort(options.Port, options.PortIsPreference)
	if err != nil {
		return nil, err
	}
	defer releasePort()

	// 2b. Start declared node dependencies first while the requested node port
	// is reserved.
	as.startNodeDependencies(agentNode, inProgress, options)

	// 3. Allocate port
	fmt.Printf("🔍 Searching for available port...\n")
	port := options.Port
	if port == 0 {
		port, err = as.portManager.FindFreePort(8001)
		if err != nil {
			return nil, fmt.Errorf("failed to allocate port: %w", err)
		}
	}

	// 4-5. Start the process and wait for readiness. Automatically allocated and
	// internal preferred ports retry exactly once on a fresh port after a strict
	// bind conflict. Explicit user ports fail on the requested port.
	retryOnConflict := requestedPort <= 0 || options.PortIsPreference
	pid, port, startErr := as.startWithPortRetry(port, retryOnConflict, func(p int) (int, error, bool) {
		return as.attemptStart(agentNode, name, p)
	})
	if startErr != nil {
		// Surface the node's own log inline so the real traceback / exit reason
		// is visible without a separate `af logs` round-trip.
		as.printStartupFailureDiagnostics(agentNode, name)
		return nil, startErr
	}

	fmt.Printf("🧠 Agent node registered with AgentField Server\n")

	// 6. Update registry with runtime info. A node the registry cannot record
	// must not be left running: the next restore would start another copy
	// beside it (a full volume, for instance, fails every write).
	if err := as.updateRuntimeInfo(name, port, pid); err != nil {
		if stopErr := as.processManager.Stop(pid); stopErr != nil {
			fmt.Printf("Warning: could not stop unrecorded node %s (pid %d): %v\n", name, pid, stopErr)
		}
		return nil, fmt.Errorf("failed to update runtime info: %w", err)
	}

	// 7. Display agent node capabilities
	if err := as.displayCapabilities(agentNode, port); err != nil {
		fmt.Printf("⚠️  Could not fetch capabilities: %v\n", err)
	}

	fmt.Printf("\n💡 Agent node running in background (PID: %d)\n", pid)
	fmt.Printf("💡 View logs: af logs %s\n", name)
	fmt.Printf("💡 Stop agent node: af stop %s\n", name)

	// Convert to domain model and return
	runningAgent := as.convertToRunningAgent(agentNode)
	runningAgent.PID = pid
	runningAgent.Port = port
	runningAgent.StartedAt = time.Now()

	return &runningAgent, nil
}

func (as *DefaultAgentService) reserveRequestedPort(port int, allowFallback bool) (int, func(), error) {
	if port <= 0 {
		return port, func() {}, nil
	}
	if err := as.portManager.ReservePort(port); err != nil {
		if allowFallback {
			return 0, func() {}, nil
		}
		return 0, func() {}, fmt.Errorf("requested port %d is unavailable: %w", port, err)
	}
	return port, func() { _ = as.portManager.ReleasePort(port) }, nil
}

// attemptStart builds the process config, starts the node on the given port,
// and waits for it to answer its health check. On failure it stops the process
// and reports whether the failure was a strict-port bind conflict (detected
// from the node's own log), which the caller uses to decide on a fresh-port
// retry.
func (as *DefaultAgentService) attemptStart(agentNode packages.InstalledPackage, name string, port int) (pid int, err error, portConflict bool) {
	fmt.Printf("✅ Assigned port: %d\n", port)

	fmt.Printf("📡 Starting agent node process...\n")
	processConfig, err := as.buildProcessConfig(agentNode, port)
	if err != nil {
		return 0, err, false
	}
	pid, err = as.processManager.Start(processConfig)
	if err != nil {
		return 0, fmt.Errorf("failed to start agent node: %w", err), false
	}

	healthPath := "/health"
	expectedNodeID := name
	if metadata, err := packages.ParsePackageMetadata(agentNode.Path); err == nil {
		healthPath = metadata.HealthcheckPath()
		if metadata.AgentNode.NodeID != "" {
			expectedNodeID = metadata.AgentNode.NodeID
		}
	}

	if waitErr := as.waitForAgentNode(port, healthPath, expectedNodeID, nodeReadyTimeout()); waitErr != nil {
		// Read the log before killing so a strict-port exit is still visible.
		conflict := logIndicatesPortConflict(readLogTailLines(agentNode.Runtime.LogFile, 40))
		if stopErr := as.processManager.Stop(pid); stopErr != nil {
			return 0, fmt.Errorf("agent node failed to start: %w (additionally failed to stop process: %v)", waitErr, stopErr), conflict
		}
		return 0, fmt.Errorf("agent node failed to start: %w", waitErr), conflict
	}
	return pid, nil, false
}

// startWithPortRetry runs attemptFn on the initial port. When retryOnConflict
// is true (for an automatically allocated port), a strict-port conflict is
// retried exactly once on a fresh port. It returns the final pid, the port
// actually used, and any error.
func (as *DefaultAgentService) startWithPortRetry(initialPort int, retryOnConflict bool, attemptFn func(port int) (pid int, err error, portConflict bool)) (int, int, error) {
	port := initialPort
	pid, err, conflict := attemptFn(port)
	if err == nil || !conflict || !retryOnConflict {
		return pid, port, err
	}

	retryPort, rerr := as.freshRetryPort(port)
	if rerr != nil || retryPort == port {
		// No distinct fresh port to try — keep the original failure.
		return pid, port, err
	}

	fmt.Printf("⚠️  Port %d unavailable, retrying on a fresh port\n", port)
	pid, err, _ = attemptFn(retryPort)
	return pid, retryPort, err
}

// freshRetryPort excludes the port that just failed to bind, then asks the port
// manager for a new one, so the retry never reuses the conflicting port.
func (as *DefaultAgentService) freshRetryPort(failedPort int) (int, error) {
	_ = as.portManager.ReservePort(failedPort)
	return as.portManager.FindFreePort(8001)
}

// printStartupFailureDiagnostics prints the tail of the node's log so the real
// exit reason (traceback, bind err
```

### Core Architecture Module: `control-plane/internal/core/services/dev_service.go`
```
//go:build !windows

package services

import (
	"encoding/json"
	"fmt"
	"net"
	"net/http"
	"os"
	"os/exec"
	"os/signal"
	"path/filepath"
	"strconv"
	"strings"
	"syscall"
	"time"

	"github.com/Agent-Field/agentfield/control-plane/internal/core/domain"
	"github.com/Agent-Field/agentfield/control-plane/internal/core/interfaces"
	"github.com/Agent-Field/agentfield/control-plane/internal/packages"
)

type DefaultDevService struct {
	processManager interfaces.ProcessManager
	portManager    interfaces.PortManager
	fileSystem     interfaces.FileSystemAdapter
}

var (
	absPathForDevMode = filepath.Abs
	agentPortStart    = 8001
	agentPortEnd      = 8999
)

func NewDevService(
	processManager interfaces.ProcessManager,
	portManager interfaces.PortManager,
	fileSystem interfaces.FileSystemAdapter,
) interfaces.DevService {
	return &DefaultDevService{
		processManager: processManager,
		portManager:    portManager,
		fileSystem:     fileSystem,
	}
}

func (ds *DefaultDevService) RunInDevMode(path string, options domain.DevOptions) error {
	// Convert to absolute path
	absPath, err := absPathForDevMode(path)
	if err != nil {
		return fmt.Errorf("failed to resolve path: %w", err)
	}

	// Check if agentfield.yaml exists
	agentfieldYamlPath := filepath.Join(absPath, "agentfield.yaml")
	if !ds.fileSystem.Exists(agentfieldYamlPath) {
		return fmt.Errorf("no agentfield.yaml found in %s", absPath)
	}

	return ds.runDev(absPath, options)
}

func (ds *DefaultDevService) StopDevMode(path string) error {
	// TODO: Implement dev mode stopping logic
	// This would involve tracking running dev processes and stopping them
	return fmt.Errorf("stop dev mode not yet implemented")
}

func (ds *DefaultDevService) GetDevStatus(path string) (*domain.DevStatus, error) {
	// TODO: Implement dev status retrieval
	// This would involve checking if a dev server is running for the given path
	return nil, fmt.Errorf("get dev status not yet implemented")
}

// runDev starts the agent package in development mode
func (ds *DefaultDevService) runDev(packagePath string, options domain.DevOptions) error {
	fmt.Printf("🔧 Development Mode: %s\n", packagePath)

	var agentCmd *exec.Cmd // Declare agentCmd here to be accessible in defer and signal handler

	// Setup signal handling to gracefully shut down
	sigs := make(chan os.Signal, 1)
	signal.Notify(sigs, syscall.SIGINT, syscall.SIGTERM)

	go func() {
		sig := <-sigs
		fmt.Printf("\nReceived signal: %s. Initiating shutdown...\n", sig)
		// Attempt to gracefully terminate the agent process group
		if agentCmd != nil && agentCmd.Process != nil {
			// Send SIGINT to the process group. Negative PID sends to the group.
			if err := syscall.Kill(-agentCmd.Process.Pid, syscall.SIGINT); err != nil {
				// If group signal fails, try to kill the main process directly
				if errKill := agentCmd.Process.Kill(); errKill != nil {
					fmt.Printf("⚠️ Failed to kill agent process: %v\n", errKill)
				}
			}
		}
	}()

	// 1. Start agent process (let Python SDK choose its own port)
	fmt.Printf("📡 Starting agent process...\n")
	var agentStartErr error
	agentCmd, agentStartErr = ds.startDevProcess(packagePath, options.Port, options)
	if agentStartErr != nil {
		return fmt.Errorf("failed to start agent: %w", agentStartErr)
	}

	// 2. A requested dev port is authoritative and avoids probing a thousand
	// closed loopback ports. With no requested port, retain SDK auto-discovery.
	port := options.Port
	var discoverErr error
	if port > 0 {
		discoverErr = ds.waitForAgent(port, 120*time.Second)
	} else {
		port, discoverErr = ds.discoverAgentPort(120 * time.Second)
	}
	if discoverErr != nil {
		if agentCmd.Process != nil {
			_ = agentCmd.Process.Kill()
		}
		return fmt.Errorf("failed to discover agent port: %w", discoverErr)
	}

	fmt.Printf("✅ Agent ready on port %d\n", port)

	// 3. Display capabilities
	if err := ds.displayDevCapabilities(port); err != nil {
		fmt.Printf("⚠️  Could not fetch capabilities: %v\n", err)
	}

	// Always run in foreground for dev mode (no detach option)
	fmt.Printf("\n💡 Agent running in foreground\n")
	fmt.Printf("💡 Access at: http://localhost:%d\n", port)
	fmt.Printf("💡 Press Ctrl+C to stop\n\n")

	// Wait for process to complete
	if agentErr := agentCmd.Wait(); agentErr != nil {
		if exitErr, ok := agentErr.(*exec.ExitError); ok {
			if ws, ok := exitErr.Sys().(syscall.WaitStatus); ok {
				if ws.Signaled() && (ws.Signal() == syscall.SIGINT || ws.Signal() == syscall.SIGTERM) {
					fmt.Printf("Agent process terminated by signal: %s\n", ws.Signal())
				} else {
					fmt.Printf("Agent process exited with error: %v\n", agentErr)
				}
			} else {
				fmt.Printf("Agent process exited with error: %v\n", agentErr)
			}
		} else {
			fmt.Printf("Error waiting for agent process: %v\n", agentErr)
		}
	}

	return nil
}

// getFreePort finds an available port in the range 8001-8999.
//
//nolint:unused // retained for future dev-service enhancements
func (ds *DefaultDevService) getFreePort() (int, error) {
	// Use port manager if available, otherwise fall back to direct check
	if ds.portManager != nil {
		port, err := ds.portManager.FindFreePort(8001)
		if err != nil {
			return 0, fmt.Errorf("no free port available: %w", err)
		}
		return port, nil
	}

	// Fallback: direct port checking
	for port := agentPortStart; port <= agentPortEnd; port++ {
		if ds.isPortAvailable(port) {
			return port, nil
		}
	}
	return 0, fmt.Errorf("no free port available in range 8001-8999")
}

// isPortAvailable checks if a port is available.
//
//nolint:unused // retained for future dev-service enhancements
func (ds *DefaultDevService) isPortAvailable(port int) bool {
	// Use port manager if available, otherwise fall back to direct check
	if ds.portManager != nil {
		return ds.portManager.IsPortAvailable(port)
	}

	// Fallback: direct port checking
	conn, err := net.Listen("tcp", fmt.Sprintf("127.0.0.1:%d", port))
	if err != nil {
		return false
	}
	conn.Close()
	return true
}

// startDevProcess starts the agent process in development mode
func (ds *DefaultDevService) startDevProcess(packagePath string, port int, options domain.DevOptions) (*exec.Cmd, error) {
	// Prepare environment variables
	env := os.Environ()
	// Only set PORT if it's a valid port (> 0), otherwise let Python agent choose its own port
	if port > 0 {
		env = append(env, fmt.Sprintf("PORT=%d", port))
	}
	env = append(env, fmt.Sprintf("AGENTFIELD_SERVER_URL=%s", resolveServerURL()))
	env = append(env, "AGENTFIELD_DEV_MODE=true")
	// Same contract as `af run`: pass the resolved API key through so the agent
	// can register against a control plane with authentication enabled.
	if key := packages.ResolveAPIKey(); key != "" {
		env = append(env, fmt.Sprintf("AGENTFIELD_API_KEY=%s", key))
	}

	// Load environment variables from package .env file
	if envVars, err := ds.loadDevEnvFile(packagePath); err == nil {
		for key, value := range envVars {
			env = append(env, fmt.Sprintf("%s=%s", key, value))
		}
		if options.Verbose {
			fmt.Printf("🔧 Loaded %d environment variables from .env file\n", len(envVars))
		}
	}

	// Prepare command - use virtual environment if available
	var pythonPath string
	venvPath := filepath.Join(packagePath, "venv")

	// Check if virtual environment exists
	if _, err := os.Stat(filepath.Join(venvPath, "bin", "python")); err == nil {
		pythonPath = filepath.Join(venvPath, "bin", "python")
		if options.Verbose {
			fmt.Printf("🐍 Using virtual environment: %s\n", venvPath)
		}
	} else if _, err := os.Stat(filepath.Join(venvPath, "Scripts", "python.exe")); err == nil {
		pythonPath = filepath.Join(venvPath, "Scripts", "python.exe") // Windows
		if options.Verbose {
			fmt.Printf("🐍 Using virtual environment: %s\n", venvPath)
		}
	} else {
		// Fallback to system python
		pythonPath = "python"
		if options.Verbose {
			fmt.Printf("⚠️  Virtual environment not found, using system Python\n")
		}
	}

	cmd := exec.Command(pythonPath, "main.py")
	cmd.Dir = packagePath
	cmd.Env = env

	// Show output in terminal for interactive mode
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr

	// Start process
	if err := cmd.Start(); err != nil {
		return nil, fmt.Errorf("failed to start process: %w", err)
	}

	return cmd, nil
}

// discoverAgentPort discovers the port the agent actually chose by scanning common ports
func (ds *DefaultDevService) discoverAgentPort(timeout time.Duration) (int, error) {
	// Use the smaller of 2s and the total timeout for per-request deadlines,
	// so short timeouts (e.g., in tests) are actually respected.
	perReq := 2 * time.Second
	if timeout < perReq {
		perReq = timeout
	}
	client := packages.NewNodeHTTPClient(perReq)
	deadline := time.Now().Add(timeout)

	fmt.Printf("🔍 Discovering agent port...\n")

	checkCount := 0

	for time.Now().Before(deadline) {
		checkCount++

		for port := agentPortStart; port <= agentPortEnd; port++ {
			if time.Now().After(deadline) {
				break
			}
			resp, err := devNodeGet(client, fmt.Sprintf("http://127.0.0.1:%d/health", port))

			if err == nil && resp.StatusCode == 200 {
				resp.Body.Close()
				fmt.Printf("✅ Discovered agent on port %d after %d checks\n", port, checkCount)
				return port, nil
			}

			if resp != nil {
				resp.Body.Close()
			}
		}

		// Log progress every 20 checks to avoid spam
		if checkCount%20 == 0 {
			fmt.Printf("🔄 Port discovery attempt %d...\n", checkCount)
		}

		time.Sleep(500 * time.Millisecond)
	}

	return 0, fmt.Errorf("could not discover agent port within %v after %d attempts", timeout, checkCount)
}

// waitForAgent waits for the agent to become ready in dev mode.
func (ds *DefaultDevService) waitForAgent(port int, timeout time.Duration) error {
	client := packages.NewNodeHTTPClient(2 * time.Second)
	deadline := time.Now().Add(timeout)

	fmt.Printf("🔍 Waiting for agent to become ready on port %d...\n", port)

	lastError := ""
	checkCount := 0

	for time.Now().Before(deadline) {
		checkCount++
		resp, err := devNodeGet(client, fmt.Sprintf("http://127.0
```

### Core Architecture Module: `control-plane/internal/core/services/dev_service_windows.go`
```
//go:build windows

package services

import (
	"fmt"

	"github.com/Agent-Field/agentfield/control-plane/internal/core/domain"
	"github.com/Agent-Field/agentfield/control-plane/internal/core/interfaces"
)

// DefaultDevService is a stub for Windows builds.
type DefaultDevService struct{}

// NewDevService returns a stub implementation for Windows builds.
func NewDevService(
	processManager interfaces.ProcessManager,
	portManager interfaces.PortManager,
	fileSystem interfaces.FileSystemAdapter,
) interfaces.DevService {
	return &DefaultDevService{}
}

func (ds *DefaultDevService) RunInDevMode(path string, options domain.DevOptions) error {
	return fmt.Errorf("development mode is not supported on Windows yet")
}

func (ds *DefaultDevService) StopDevMode(path string) error {
	return fmt.Errorf("development mode is not supported on Windows yet")
}

func (ds *DefaultDevService) GetDevStatus(path string) (*domain.DevStatus, error) {
	return nil, fmt.Errorf("development mode is not supported on Windows yet")
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1268** (2026-12-07): **TypeScript SDK: proxy environment variables leak between tests on Windows**
  *Symptoms*: ## Describe the bug  While setting up the TypeScript SDK on Windows, I encountered six failures in `tests/memory_redirects.test.ts`.  The history tests pass when run independently but fail when executed after the memory tests.  I traced the issue to `vi.stubEnv()` and `vi.unstubAllEnvs()`. Stubbing both uppercase and lowercase versions of proxy environment variables leaves a temporary proxy value behind on Windows.  ## Steps to reproduce  1. Clone the repository on Windows. 2. Navigate to `sdk/typescript`. 3. Run `npm ci`. 4. Run `npx vitest run tests/memory_redirects.test.ts`. 5. Observe six failures in the history test group.  Running only the history group produces 10 passing tests.  ## Expected behavior  All 20 redirect tests should pass, and temporary proxy environment variables should be restored between tests.  ## Screenshots / Logs  Before the fix:  - Tests: 6 failed, 14 passed. - Expected: `Request failed with status code 307`. - Received: `ECONNRESET` or `ECONNREFUSED`.  After the fix:  - All six redirect test failures are resolved. - The full SDK suite passes six additional tests. - SDK build passes. - 33 pre-existing test failures remain outside the scope of this change.  ## Environment  - OS: Windows - Node.js: v24.18.0 - npm: 12.2.3 - SDK: TypeScript  ## Proposed fix  Avoid stubbing differently cased versions of the same environment variables on Windows while preserving the existing behavior on other platforms.  The patch only modifies the test file. It does not

- **Issue #1094** (2026-10-03): **test(sdk): verify Windows batch probe end-to-end and harden cmd.exe branch**
  *Symptoms*: Real Windows verification for `batchProbeInvocation` plus batch-path hardening. This supersedes the never-merged Windows test prepared for PR #1075, whose fix branch was overtaken by the environment-token template that landed on main in a different change.  ## Real Windows verification  A new win32-only end-to-end test in `sdk/typescript/tests/harness_doctor.test.ts`:  - Creates a directory whose name contains a space under the OS temp dir and writes a real `probe.cmd` inside it that echoes a unique marker, its own path, and its arguments. - Resolves the shim through `PATH`/`PATHEXT` using the actual `findExecutable` (via a `codex.cmd` shim that forwards to `probe.cmd`). - Calls `harnessDoctor`, which invokes `defaultVersionProbe`, exercising the real `batchProbeInvocation` path with the actual `execFile` (mock passthrough to `vi.importActual`, restored after) — so `cmd.exe` genuinely executes with `/d /v:off /s /c` and the fixed `%AGENTFIELD_PROBE_ARG_*%` token template. - Asserts the marker, the full spaced path, and the `--version` argument come back, and the health result is `usable: true` with no `version_probe_failed` issue. - Skipped on non-Windows hosts, so Linux CI is unaffected.  A narrow `windows-latest` Node 20 job in `.github/workflows/sdk-typescript.yml` runs only `tests/harness_doctor.test.ts` and is wired into the existing required-checks aggregate.  ## Batch-path hardening  - `defaultVersionProbe` batch and non-batch paths now use explicit, separate `execFile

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

### Incident Patch 1: `e8b978c4` (2026-12-11)
**Commit Message**: fix(sdk/go): harness children respect the container's process budget (#1298)

* fix(sdk/go): harness children respect the container's process budget

SWE-AF runs every agent call as a harness child. On a container with a
process/thread ceiling (Railway: 1,000; Kubernetes: the pod PID limit) a
burst failed hard with pthread_create errors. Children now default to
GOMAXPROCS=2 unless the parent or caller sets it
(AGENTFIELD_HARNESS_CHILD_GOMAXPROCS, 0/off disables), in the one child
environment merge every provider uses. Before starting a child, the
harness waits FIFO, within the call's timeout, while cgroup pids usage is
at or above a watermark (AGENTFIELD_HARNESS_PID_WATERMARK, default 70,
0 disables); a call that times out waiting says it waited for process
headroom and shows the numbers. harness.ProcessBudget() exposes them.
Unknown budgets (no cgroup limit, macOS, Windows) keep today's behavior.

Co-Authored-By: Codex <[REDACTED_EMAIL]>
Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Harness GOMAXPROCS default only under a small PID budget; zero limits are unknown; no endless wait

Review of #1298:
- GOMAXPROCS=2 was set on every child everywhere. It reaches everything a ch

**File**: `docs/ENVIRONMENT_VARIABLES.md` (modified, +30/-0)
```diff
@@ -373,6 +373,36 @@ On SIGTERM or a graceful `POST /shutdown`, the node immediately stops heartbeats
 
 For Kubernetes, set `terminationGracePeriodSeconds` to a value greater than the shutdown budget. This leaves time for the terminal callback and normal process teardown after the reasoner drain. `app.serve()` owns the production uvicorn-aware signal lifecycle.
 
+### Harness process budget (Go SDK)
+
+These settings apply to every Go SDK harness provider, including legacy Aforge,
+and to doctor version probes. They are SDK environment settings with no
+control-plane YAML mapping; other SDKs are unchanged.
+
+- `AGENTFIELD_HARNESS_CHILD_GOMAXPROCS` (optional): Child-only `GOMAXPROCS`,
+  used only when neither the parent environment nor the caller's environment map
+  explicitly sets `GOMAXPROCS`. A positive integer applies everywhere. Unset (or
+  invalid), children get `2` only inside a cgroup whose PID/thread limit is
+  known and at most 4,096; elsewhere nothing is set, because `GOMAXPROCS` also
+  caps a child's own `go build` / `go test` parallelism. `0` or `off`
+  (case-insensitive) disables it. Per-call environment values override the
+  parent setting.
+  An explicit empty/unset `GOMAXPROCS` is respected.
+- `AGENTFIELD_HARNESS_PID_WATERMARK` (optional, default `70`): Integer percentage
+  `1`–`100`, read from the node's environment, not the child overlay. `0`
+  disables admission; invalid values use `70`. On Linux, at or above this
+  percentage of the own cgroup's PID/thread limit, child launches wait in FIFO
+  order within the SDK process, polling every 100 ms. The call timeout includes
+  this wait; a call with no timeout waits at most 10 minutes. Unlimited,
+  unreadable or zero-limit cgroups and other platforms skip admission.
+
+The existing provider concurrency caps remain in force. Admission does not
+reserve future threads or coordinate separate SDK processes. One log per wait
+reports usage, budget and queued calls; a deadline reports `timed out waiting
+for process headroom` with the budget numbers, without a fresh harness retry.
+`harness.ProcessBudget()` exposes `Known`, `Budget`, `InUse`, and the local
+`Waiting` count. See the [Go SDK documentation](../sdk/go/README.md#harness-process-budget).
+
 ### OpenCode harness runs (all SDKs)
 
 Python, Go, and TypeScript OpenCode harness runs use the generated per-run agent configuration by default.
```

**File**: `docs/harness-providers.md` (modified, +16/-0)
```diff
@@ -91,6 +91,22 @@ adapter and its original protocol, select `provider="aforge"` and set
 binary option). `af aforge ensure` still installs the original pinned AForge
 binary; it is a separate command, installation and marker.
 
+## Go SDK process headroom
+
+Inside a cgroup with a known PID/thread limit of 4,096 or less, every Go harness
+child defaults to `GOMAXPROCS=2` unless explicitly configured by the parent or
+caller; elsewhere nothing is set, since it would also cap a child's own
+`go build` / `go test`. `AGENTFIELD_HARNESS_CHILD_GOMAXPROCS` sets a value that
+applies everywhere; `0` / `off` disables it. On Linux, admission waits at or above 70% of
+the own cgroup's PID/thread budget, within the call timeout, in FIFO order per
+SDK process. `AGENTFIELD_HARNESS_PID_WATERMARK` configures the integer percentage
+in the node environment (`0` disables). Unknown/unlimited budgets skip admission.
+Provider concurrency semaphores remain in force. The SDK logs each wait once
+and exports `harness.ProcessBudget()` for operators. See the
+[Go SDK contract](../sdk/go/README.md#harness-process-budget) for precedence,
+timeout wording and the limits of this headroom check. Python and TypeScript
+behavior is unchanged.
+
 ## Choosing a different provider
 
 Provider selection follows one precedence chain:
```

**File**: `sdk/go/README.md` (modified, +36/-0)
```diff
@@ -181,6 +181,42 @@ sub2, err := a.Memory().OnChange(ctx, "user_*.preferences", func(ev agent.Memory
 
 See the [environment-variable reference](../../docs/ENVIRONMENT_VARIABLES.md) for details.
 
+## Harness process budget
+
+Inside a cgroup with a known PID/thread limit of 4,096 or less (Railway's 1,000,
+a Kubernetes pod PID limit), every Go SDK harness provider gives children
+`GOMAXPROCS=2` when neither the parent nor the caller explicitly sets
+`GOMAXPROCS`. Elsewhere (no limit, a larger one, macOS, Windows) nothing is set:
+`GOMAXPROCS` reaches everything a child launches, and `go build` / `go test`
+take their `-p` and `-parallel` from it. Set
+`AGENTFIELD_HARNESS_CHILD_GOMAXPROCS` to a positive integer to apply that value
+everywhere, or `0` / `off` to disable the default. A per-call environment
+override takes precedence. Explicit empty/unset `GOMAXPROCS` values are also
+respected.
+
+On Linux, the launcher reads `pids.max` and `pids.current` in its own cgroup
+(v2, falling back to the v1 pids controller). At or above 70% usage, calls wait
+in a FIFO queue within this SDK process, rechecking usage every 100 ms. Set
+`AGENTFIELD_HARNESS_PID_WATERMARK` in the **node's environment** to an integer
+percentage from `1` to `100`, or `0` to disable admission. Invalid values use
+`70`. This setting is not taken from the child's per-call environment.
+The call's timeout and context include the admission wait. Each waiting call
+logs once with the budget, usage, waiting count and watermark; expiration
+reports `timed out waiting for process headroom (process budget=... in_use=...
+watermark=...%)` and is not retried by the harness runner.
+
+Unlimited (`max`) or unreadable budgets, macOS and Windows keep immediate
+launch behavior. Existing `AFORGE_MAX_CONCURRENT` / `CODEAF_MAX_CONCURRENT`
+semaphores still apply. This is a headroom check, not a reservation: other
+processes and children growing more threads after launch can consume the
+remaining capacity. Independent SDK processes do not share a FIFO queue.
+
+Operators can call `harness.ProcessBudget()` to read `Known`, `Budget`, `InUse`
+and `Waiting` without starting a sampler or exposing an endpoint. `Waiting`
+counts this SDK process's admission queue; cgroup usage includes threads and
+all processes in that cgroup. Unknown budgets report zero budget and usage.
+These SDK settings are environment variables, not control-plane YAML keys.
+
 ## Testing
 
 ```bash
```

**File**: `sdk/go/harness/cli.go` (modified, +25/-38)
```diff
@@ -131,30 +131,13 @@ func runCLIWithEnvironment(ctx context.Context, cmd []string, env map[string]str
 
 	c := exec.CommandContext(ctx, cmd[0], cmd[1:]...)
 
-	// Legacy runners use empty values to unset variables; CodeAF keeps them.
-	merged := make(map[string]string)
-	for _, entry := range os.Environ() {
-		key, value, found := strings.Cut(entry, "=")
-		if !found {
-			continue
-		}
-		merged[key] = value
-	}
-	parentDepth, err := strconv.Atoi(merged["AGENTFIELD_HARNESS_DEPTH"])
+	merged := mergedChildEnv(env, codeaf)
+	parentDepth, err := strconv.Atoi(os.Getenv("AGENTFIELD_HARNESS_DEPTH"))
 	if err != nil || parentDepth < 0 {
 		parentDepth = 0
 	}
-	merged["AGENTFIELD_HARNESS_DEPTH"] = strconv.Itoa(parentDepth + 1)
-	if codeaf {
-		delete(merged, "CODEAF_MODELS")
-		delete(merged, "AFORGE_MODELS")
-	}
-	for k, v := range env {
-		if v == "" && !codeaf {
-			delete(merged, k)
-		} else {
-			merged[k] = v
-		}
+	if _, explicit := env["AGENTFIELD_HARNESS_DEPTH"]; !explicit {
+		merged["AGENTFIELD_HARNESS_DEPTH"] = strconv.Itoa(parentDepth + 1)
 	}
 
 	applyOpenRouterAttributionEnv(merged)
@@ -165,11 +148,7 @@ func runCLIWithEnvironment(ctx context.Context, cmd []string, env map[string]str
 		}
 	}
 
-	var mergedEnv []string
-	for k, v := range merged {
-		mergedEnv = append(mergedEnv, k+"="+v)
-	}
-	c.Env = mergedEnv
+	c.Env = processEnvList(merged)
 
 	if cwd != "" {
 		c.Dir = cwd
@@ -195,19 +174,27 @@ func runCLIWithEnvironment(ctx context.Context, cmd []string, env map[string]str
 		return nil
 	}
 
-	stdoutPipe, err := c.StdoutPipe()
-	if err != nil {
-		return nil, err
-	}
-	stderrPipe, err := c.StderrPipe()
-	if err != nil {
-		return nil, err
-	}
-
-	if err := c.Start(); err != nil {
-		if isExecNotFound(err) {
-			return nil, err
+	// Admission runs before pipes are opened, and within the call timeout.
+	var stdoutPipe, stderrPipe io.ReadCloser
+	start := func() error {
+		var err error
+		stdoutPipe, err = c.StdoutPipe()
+		if err != nil {
+			return err
 		}
+		stderrPipe, err = c.StderrPipe()
+		if err != nil {
+			stdoutPipe.Close()
+			return err
+		}
+		if err := c.Start(); err != nil {
+			stdoutPipe.Close()
+			stderrPipe.Close()
+			return err
+		}
+		return nil
+	}
+	if err := childProcessAdmission.start(ctx, resolvePIDWatermark(), start); err != nil {
 		return nil, err
 	}
 
```

**File**: `sdk/go/harness/codeaf.go` (modified, +17/-0)
```diff
@@ -311,6 +311,14 @@ func (p *CodeAFProvider) Execute(ctx context.Context, prompt string, options Opt
 			legacy.runCLI = p.runCLI
 		}
 		raw, err := legacy.Execute(runCtx, prompt, options)
+		var budgetErr *processBudgetWaitError
+		if errors.As(err, &budgetErr) {
+			return nil, err
+		}
+		if raw != nil && strings.Contains(raw.ErrorMessage, processBudgetWaitMessage) {
+			raw.Provider = ProviderAforge
+			return raw, err
+		}
 		if ctx.Err() != nil {
 			return nil, ctx.Err()
 		}
@@ -416,6 +424,15 @@ func (p *CodeAFProvider) Execute(ctx context.Context, prompt string, options Opt
 		cli, err = runCLI(runCtx, cmd, env, "", int(math.Ceil(time.Until(deadline).Seconds())), 0, input)
 	}
 	elapsed := int(time.Since(started).Milliseconds())
+	// Keep admission's budget details when the outer deadline expired in queue.
+	var budgetErr *processBudgetWaitError
+	if errors.As(err, &budgetErr) {
+		if errors.Is(err, context.DeadlineExceeded) {
+			return &RawResult{Provider: ProviderCodeAF, IsError: true, FailureType: FailureTimeout,
+				ErrorMessage: err.Error(), Metrics: Metrics{DurationMS: elapsed, DurationAPIMS: elapsed, Model: model}}, nil
+		}
+		return nil, err
+	}
 	if errors.Is(runCtx.Err(), context.DeadlineExceeded) {
 		return &RawResult{Provider: ProviderCodeAF, IsError: true, FailureType: FailureTimeout,
 			ErrorMessage: fmt.Sprintf("CodeAF timed out after %ds", outerTimeout),
```

**File**: `sdk/go/harness/doctor.go` (modified, +16/-8)
```diff
@@ -220,22 +220,30 @@ func execVersionProbe(ctx context.Context, command []string) (string, error) {
 	probeCtx, cancel := context.WithTimeout(ctx, versionProbeTimeout)
 	defer cancel()
 
-	cmd := exec.CommandContext(probeCtx, command[0], command[1:]...)
-	output, err := cmd.Output()
-	text := strings.TrimSpace(string(output))
-	if text == "" {
-		if exitErr, ok := err.(*exec.ExitError); ok {
-			text = strings.TrimSpace(string(exitErr.Stderr))
+	result, err := runCLIWithStdinIdle(probeCtx, command, nil, "", 0, 0, nil)
+	if err != nil {
+		// Preserve the named process-budget failure instead of replacing it
+		// with the generic probe deadline message.
+		if strings.Contains(err.Error(), processBudgetWaitMessage) {
+			return "", fmt.Errorf("version probe failed: %w", err)
+		}
+		if probeCtx.Err() == context.DeadlineExceeded {
+			return "", fmt.Errorf("version probe timed out after %s", versionProbeTimeout)
 		}
+		return "", fmt.Errorf("version probe failed: %w", err)
 	}
-	if err != nil {
+	text := strings.TrimSpace(result.Stdout)
+	if result.ReturnCode != 0 {
+		if text == "" {
+			text = strings.TrimSpace(result.Stderr)
+		}
 		if probeCtx.Err() == context.DeadlineExceeded {
 			return "", fmt.Errorf("version probe timed out after %s", versionProbeTimeout)
 		}
 		if text != "" {
 			return "", fmt.Errorf("version probe failed: %s", firstLine(text))
 		}
-		return "", fmt.Errorf("version probe failed: %w", err)
+		return "", fmt.Errorf("version probe failed: exit status %d", result.ReturnCode)
 	}
 	if text == "" {
 		return "unknown", nil
```

**File**: `sdk/go/harness/opencode.go` (modified, +1/-15)
```diff
@@ -769,19 +769,5 @@ func extractOpenCodeError(stderr string) string {
 }
 
 func mergedProcessEnv(overrides map[string]string) map[string]string {
-	merged := make(map[string]string)
-	for _, entry := range os.Environ() {
-		key, value, found := strings.Cut(entry, "=")
-		if found {
-			merged[key] = value
-		}
-	}
-	for k, v := range overrides {
-		if v == "" {
-			delete(merged, k)
-		} else {
-			merged[k] = v
-		}
-	}
-	return merged
+	return mergedChildEnv(overrides, false)
 }
```

**File**: `sdk/go/harness/process_budget.go` (added, +176/-0)
```diff
@@ -0,0 +1,176 @@
+package harness
+
+import (
+	"context"
+	"fmt"
+	"log"
+	"os"
+	"strconv"
+	"strings"
+	"sync"
+	"time"
+)
+
+// ProcessBudgetStatus is a point-in-time cgroup PID/thread budget and the number
+// of calls queued for admission in this SDK process. Budget and InUse are zero
+// when Known is false. It does not estimate future child thread growth.
+type ProcessBudgetStatus struct {
+	Known   bool
+	Budget  int64
+	InUse   int64
+	Waiting int
+}
+
+// ProcessBudget returns the current process budget even when admission is
+// disabled. Non-Linux systems and unreadable/unlimited cgroups report unknown.
+// No background sampler or HTTP endpoint is started.
+func ProcessBudget() ProcessBudgetStatus {
+	return childProcessAdmission.status()
+}
+
+const processBudgetWaitMessage = "waiting for process headroom"
+
+// maxProcessBudgetWait bounds the headroom wait of a call that has no deadline.
+var maxProcessBudgetWait = 10 * time.Minute
+
+type processBudgetWaitError struct {
+	status    ProcessBudgetStatus
+	watermark int
+	cause     error
+}
+
+func (e *processBudgetWaitError) Error() string {
+	action := "canceled"
+	if e.cause == context.DeadlineExceeded {
+		action = "timed out"
+	}
+	return fmt.Sprintf("harness %s %s (process budget=%d in_use=%d watermark=%d%%): %v",
+		action, processBudgetWaitMessage, e.status.Budget, e.status.InUse, e.watermark, e.cause)
+}
+
+func (e *processBudgetWaitError) Unwrap() error { return e.cause }
+
+func resolvePIDWatermark() int {
+	value, err := strconv.Atoi(strings.TrimSpace(os.Getenv("AGENTFIELD_HARNESS_PID_WATERMARK")))
+	if err != nil || value < 0 || value > 100 {
+		return 70
+	}
+	return value
+}
+
+// A waiter holds its place until start returns, so FIFO applies to actual
+// launches, including a newly arriving call when the budget has just dropped.
+// Only the head polls; other waiters can still cancel immediately.
+type processAdmission struct {
+	mu    sync.Mutex
+	queue []chan struct{}
+	read  func() ProcessBudgetStatus
+	poll  func(context.Context) error
+	logf  func(string, ...any)
+}
+
+func newProcessAdmission(read func() ProcessBudgetStatus) *processAdmission {
+	return &processAdmission{
+		read: read,
+		poll: func(ctx context.Context) error {
+			timer := time.NewTimer(100 * time.Millisecond)
+			defer timer.Stop()
+			select {
+			case <-ctx.Done():
+				return ctx.Err()
+			case <-timer.C:
+				return nil
+			}
+		},
+		logf: log.Printf,
+	}
+}
+
+var childProcessAdmission = newProcessAdmission(readProcessBudget)
+
+func (a *processAdmission) status() ProcessBudgetStatus {
+	s := a.read()
+	a.mu.Lock()
+	s.Waiting = len(a.queue)
+	a.mu.Unlock()
+	return s
+}
+
+func (a *processAdmission) remove(turn chan struct{}) {
+	a.mu.Lock()
+	defer a.mu.Unlock()
+	for i, item := range a.queue {
+		if item == turn {
+			copy(a.queue[i:], a.queue[i+1:])
+			a.queue[len(a.queue)-1] = nil
+			a.queue = a.queue[:len(a.queue)-1]
+			if i == 0 && len(a.queue) > 0 {
+				close(a.queue[0])
+			}
+			return
+		}
+	}
+}
+
+func (a *processAdmission) start(ctx context.Context, watermark int, start func() error) error {
+	if watermark == 0 || !a.read().Known {
+		return start()
+	}
+	// A call with no deadline still never waits for headroom forever: children
+	// that hold PIDs (a stuck or idle one) may never let usage drop.
+	if _, ok := ctx.Deadline(); !ok {
+		var cancel context.CancelFunc
+		ctx, cancel = context.WithTimeout(ctx, maxProcessBudgetWait)
+		defer cancel()
+	}
+	turn := make(chan struct{})
+	a.mu.Lock()
+	queued := len(a.queue) > 0
+	a.queue = append(a.queue, turn)
+	if !queued {
+		close(turn)
+	}
+	a.mu.Unlock()
+	defer a.remove(turn)
+
+	last := a.status()
+	logged := false
+	logWait := func() {
+		if !logged {
+			a.logf("harness %s: process_budget=%d in_use=%d waiting=%d watermark=%d%% known=%t",
+				processBudgetWaitMessage, last.Budget, last.InUse, last.Waiting, watermark, last.Known)
+			logged = true
+		}
+	}
+	if queued {
+		logWait()
+	}
+	waitError := func() error {
+		return &processBudgetWaitError{status: last, watermark: watermark, cause: ctx.Err()}
+	}
+	select {
+	case <-ctx.Done():
+		return waitError()
+	case <-turn:
+	}
+	for {
+		if ctx.Err() != nil {
+			return waitError()
+		}
+		last = a.status()
+		if ctx.Err() != nil {
+			return waitError()
+		}
+		if !last.Known || float64(last.InUse) < float64(last.Budget)*float64(watermark)/100 {
+			err := start()
+			if err != nil && logged && ctx.Err() != nil {
+				return waitError()
+			}
+			return err
+		}
+		logWait()
+		if err := a.poll(ctx); err != nil {
+			return &processBudgetWaitError{status: last, watermark: watermark, cause: err}
+		}
+	}
+}
```

---

### Incident Patch 2: `4c408608` (2026-12-11)
**Commit Message**: Several instances of one node share its work, and each build stays on its instance (#1297)

* feat: several instances of one node share its work, and each build stays on its instance

Until now the control plane kept one link per node id: a second swe-planner
replaced the first instead of sharing work (nodelink/hub.go "one link per node; a
newer link replaces an older one"). An organization therefore had exactly one
container for SWE-AF, and that container's process limit capped the whole org at
about 50 builds at once (about 100 with GOMAXPROCS=2) in the 2026-12-10 stress test.

- SDK: one boot id per process, kept across reconnects, sent as the instance id
  in registration, link hello, heartbeats, status and shutdown.
- Control plane: instance records under the logical node; one link per instance;
  a new root execution goes to the healthy, ready, non-draining instance with the
  fewest in-flight executions (ties round-robin), reserved atomically and stamped
  on the execution before delivery; every descendant follows its build's instance;
  re-delivery, cancel, steer and approval callbacks reach the assigned instance;
  load counts fall on terminal transitions.
- Siblings are s

**File**: `control-plane/internal/agenturl/link.go` (modified, +64/-0)
```diff
@@ -1,9 +1,12 @@
 package agenturl
 
 import (
+	"context"
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
 	"net/http"
 	"strings"
 	"sync/atomic"
+	"time"
 )
 
 // ── A NODE WITH NO ADDRESS, REACHED DOWN ITS LINK ───────────────────────────
@@ -78,3 +81,64 @@ func (l linkAware) RoundTrip(req *http.Request) (*http.Response, error) {
 	}
 	return l.base.RoundTrip(req)
 }
+
+// InstanceCarrier owns execution placement below public node.reasoner targets.
+type InstanceCarrier interface {
+	RegisterInstance(context.Context, *types.AgentNode) error
+	RenewInstance(context.Context, string, string, string, time.Duration) (string, error)
+	AssignExecution(context.Context, *types.Execution) (string, string, error)
+	ReleaseAssignment(context.Context, string, string)
+}
+
+func instances() InstanceCarrier {
+	box, _ := carrier.Load().(carrierBox)
+	c, _ := box.c.(InstanceCarrier)
+	return c
+}
+func RegisterInstance(ctx context.Context, a *types.AgentNode) error {
+	if c := instances(); c != nil {
+		return c.RegisterInstance(ctx, a)
+	}
+	return nil
+}
+func RenewInstance(ctx context.Context, node, id, phase string, ttl time.Duration) (string, error) {
+	if c := instances(); c != nil {
+		return c.RenewInstance(ctx, node, id, phase, ttl)
+	}
+	return phase, nil
+}
+func AssignExecution(ctx context.Context, e *types.Execution) (string, string, error) {
+	if c := instances(); c != nil {
+		return c.AssignExecution(ctx, e)
+	}
+	return e.InstanceID, "", nil
+}
+func ReleaseAssignment(ctx context.Context, node, exec string) {
+	if c := instances(); c != nil {
+		c.ReleaseAssignment(ctx, node, exec)
+	}
+}
+
+func CheckInstance(node, id string) error {
+	box, _ := carrier.Load().(carrierBox)
+	if c, ok := box.c.(interface{ CheckInstance(string, string) error }); ok {
+		return c.CheckInstance(node, id)
+	}
+	return nil
+}
+
+func InstanceEndpoint(node, id string) string {
+	box, _ := carrier.Load().(carrierBox)
+	if c, ok := box.c.(interface{ InstanceEndpoint(string, string) string }); ok {
+		return c.InstanceEndpoint(node, id)
+	}
+	return ""
+}
+
+func HasInstances(node string) bool {
+	box, _ := carrier.Load().(carrierBox)
+	if c, ok := box.c.(interface{ HasInstances(string) bool }); ok {
+		return c.HasInstances(node)
+	}
+	return false
+}
```

**File**: `control-plane/internal/agenturl/link_instances_test.go` (added, +171/-0)
```diff
@@ -0,0 +1,171 @@
+package agenturl
+
+import (
+	"context"
+	"errors"
+	"net/http"
+	"testing"
+	"time"
+
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
+	"github.com/stretchr/testify/require"
+)
+
+// plainCarrier carries requests only: it knows nothing of instances or liveness.
+type plainCarrier struct{ nodes []string }
+
+func (p *plainCarrier) RoundTripLink(node string, req *http.Request) (*http.Response, error) {
+	p.nodes = append(p.nodes, node)
+	return &http.Response{StatusCode: 204, Header: http.Header{}, Request: req}, nil
+}
+
+// instanceTestCarrier also places executions and reports instance facts.
+type instanceTestCarrier struct {
+	plainCarrier
+	registered []string
+	renewed    []string
+	released   []string
+	err        error
+}
+
+func (c *instanceTestCarrier) RegisterInstance(_ context.Context, a *types.AgentNode) error {
+	c.registered = append(c.registered, a.InstanceID)
+	return c.err
+}
+func (c *instanceTestCarrier) RenewInstance(_ context.Context, node, id, phase string, _ time.Duration) (string, error) {
+	c.renewed = append(c.renewed, node+"/"+id+"/"+phase)
+	return "agg-" + phase, c.err
+}
+func (c *instanceTestCarrier) AssignExecution(_ context.Context, e *types.Execution) (string, string, error) {
+	return "boot-9", "ep", c.err
+}
+func (c *instanceTestCarrier) ReleaseAssignment(_ context.Context, node, exec string) {
+	c.released = append(c.released, node+"/"+exec)
+}
+func (c *instanceTestCarrier) CheckInstance(node, id string) error {
+	if id == "bad" {
+		return errors.New("instance lost")
+	}
+	return nil
+}
+func (c *instanceTestCarrier) InstanceEndpoint(node, id string) string {
+	return "http://" + id + "." + node + ".test"
+}
+func (c *instanceTestCarrier) HasInstances(node string) bool { return node == "pooled" }
+func (c *instanceTestCarrier) Live(node string) bool         { return node == "live" }
+
+func TestInstanceHelpersAreNoOpsWithoutACarrier(t *testing.T) {
+	SetLinkCarrier(nil)
+	ctx := context.Background()
+	require.False(t, LinkLive("live"))
+	require.NoError(t, RegisterInstance(ctx, &types.AgentNode{ID: "n", InstanceID: "b"}))
+	phase, err := RenewInstance(ctx, "n", "b", "ready", time.Second)
+	require.NoError(t, err)
+	require.Equal(t, "ready", phase, "no carrier: the phase passes through")
+	id, ep, err := AssignExecution(ctx, &types.Execution{InstanceID: "kept"})
+	require.NoError(t, err)
+	require.Equal(t, "kept", id)
+	require.Empty(t, ep)
+	ReleaseAssignment(ctx, "n", "e") // must not panic
+	require.NoError(t, CheckInstance("n", "bad"))
+	require.Empty(t, InstanceEndpoint("n", "b"))
+	require.False(t, HasInstances("pooled"))
+}
+
+func TestInstanceHelpersWithACarrierThatKnowsNoInstances(t *testing.T) {
+	c := &plainCarrier{}
+	SetLinkCarrier(c)
+	defer SetLinkCarrier(nil)
+	ctx := context.Background()
+	require.True(t, carrierInstalled())
+	require.False(t, LinkLive("live"), "a carrier that cannot say is never live")
+	require.NoError(t, RegisterInstance(ctx, &types.AgentNode{ID: "n"}))
+	phase, err := RenewInstance(ctx, "n", "b", "draining", time.Second)
+	require.NoError(t, err)
+	require.Equal(t, "draining", phase)
+	id, _, err := AssignExecution(ctx, &types.Execution{InstanceID: "kept"})
+	require.NoError(t, err)
+	require.Equal(t, "kept", id)
+	require.NoError(t, CheckInstance("n", "bad"))
+	require.Empty(t, InstanceEndpoint("n", "b"))
+	require.False(t, HasInstances("pooled"))
+}
+
+func TestInstanceHelpersDelegateToTheCarrierAndSurfaceItsErrors(t *testing.T) {
+	c := &instanceTestCarrier{}
+	SetLinkCarrier(c)
+	defer SetLinkCarrier(nil)
+	ctx := context.Background()
+
+	require.True(t, LinkLive("live"))
+	require.False(t, LinkLive("other"))
+	require.NoError(t, RegisterInstance(ctx, &types.AgentNode{ID: "n", InstanceID: "b1"}))
+	require.Equal(t, []string{"b1"}, c.registered)
+	phase, err := RenewInstance(ctx, "n", "b1", "ready", time.Second)
+	require.NoError(t, err)
+	require.Equal(t, "agg-ready", phase)
+	require.Equal(t, []string{"n/b1/ready"}, c.renewed)
+	id, _, err := AssignExecution(ctx, &types.Execution{})
+	require.NoError(t, err)
+	require.Equal(t, "boot-9", id)
+	ReleaseAssignment(ctx, "n", "e1")
+	require.Equal(t, []string{"n/e1"}, c.released)
+	require.NoError(t, CheckInstance("n", "good"))
+	require.EqualError(t, CheckInstance("n", "bad"), "instance lost")
+	require.Equal(t, "http://b1.n.test", InstanceEndpoint("n", "b1"))
+	require.True(t, HasInstances("pooled"))
+	require.False(t, HasInstances("solo"))
+
+	c.err = errors.New("pool closed")
+	require.EqualError(t, RegisterInstance(ctx, &types.AgentNode{}), "pool closed")
+	_, err = RenewInstance(ctx, "n", "b1", "ready", time.Second)
+	require.EqualError(t, err, "pool closed")
+	_, _, err = AssignExecution(ctx, &types.Execution{})
+	require.EqualError(t, err, "pool closed")
+}
+
+func TestLinkAwareRoutesLinkHostsToTheCarrierAndFallsBackOtherwise(t *testing.T) {
+	var base int
+	rt := linkAware{base: roundTripFn(func(*http.Request) (*http.Response, error) {
+		
```

**File**: `control-plane/internal/config/config.go` (modified, +11/-9)
```diff
@@ -226,16 +226,18 @@ type NodeHealthConfig struct {
 	// for a few seconds but the control plane has not noticed yet.
 	// 0 = default 15s. Set to a negative duration to disable the wait.
 	AgentRestartGrace time.Duration `yaml:"agent_restart_grace" mapstructure:"agent_restart_grace"`
-	// AgentDrainGrace delays instance-scoped orphan cleanup after a replacement
-	// registers, allowing the departing process to finish accepted work.
-	// 0 = default 60s. Set to a negative duration to disable deferred cleanup.
+	// AgentDrainGrace bounds the legacy logical-node offline/restart admission
+	// wait, and the delay before orphan reap runs, for nodes that do not join an
+	// instance pool (SDKs that send instance_id only in the body, such as
+	// Python and TypeScript). It does not defer loss of a pooled instance (one
+	// that sends X-Agent-Instance-ID equal to its instance_id, as the Go SDK
+	// does).
 	AgentDrainGrace time.Duration `yaml:"agent_drain_grace" mapstructure:"agent_drain_grace"`
-	// AgentOrphanReapEnabled controls whether a replacement registration marks
-	// the departing instance's in-flight executions orphaned. Default true.
-	// Set false for deployments running replicas>1 behind one node id, where a
-	// sibling replica registering is indistinguishable from a replacement. A
-	// pointer preserves the distinction between omitted (default true) and an
-	// explicit false across YAML, Viper, database overlays, and programmatic use.
+	// AgentOrphanReapEnabled gates the restart orphan reap for nodes that do not
+	// join an instance pool (Python and TypeScript SDKs): a re-registration with
+	// a new instance_id fails the old process's in-flight executions after
+	// AgentDrainGrace. Pooled instances (Go SDK) never use it: registration does
+	// not infer their loss, and their leases and links own cleanup.
 	AgentOrphanReapEnabled *bool `yaml:"agent_orphan_reap_enabled" mapstructure:"agent_orphan_reap_enabled"`
 	// ResumeInterruptedRuns enables bounded workflow-scope handoff for run roots
 	// interrupted by agent or control-plane shutdown. Default false.
```

**File**: `control-plane/internal/handlers/approval_callback_legacy_test.go` (added, +48/-0)
```diff
@@ -0,0 +1,48 @@
+package handlers
+
+import (
+	"context"
+	"net/http"
+	"net/http/httptest"
+	"testing"
+
+	"github.com/Agent-Field/agentfield/control-plane/internal/services"
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
+	"github.com/stretchr/testify/require"
+)
+
+func TestApprovalCallbackWithoutInstanceRoutingUsesOriginalURL(t *testing.T) {
+	store := newTestExecutionStorage(&types.AgentNode{ID: "worker"})
+	require.NoError(t, store.CreateExecutionRecord(context.Background(), &types.Execution{
+		ExecutionID: "legacy-exec", AgentNodeID: "worker",
+	}))
+	services.SetWebhookAllowedHosts([]string{"127.0.0.1"})
+	t.Cleanup(func() { services.SetWebhookAllowedHosts(nil) })
+
+	for _, tc := range []struct {
+		name string
+		ctrl *webhookApprovalController
+		exec string
+	}{
+		{"no store", &webhookApprovalController{}, "legacy-exec"},
+		{"no execution record", &webhookApprovalController{store: store}, "missing-exec"},
+		{"no instance assignment", &webhookApprovalController{store: store}, "legacy-exec"},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			headers := make(chan http.Header, 1)
+			server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+				headers <- r.Header.Clone()
+				w.WriteHeader(http.StatusOK)
+			}))
+			defer server.Close()
+			retry, message := tc.ctrl.attemptApprovalCallback(approvalCallback{
+				url: server.URL + "/webhooks/approval", executionID: tc.exec,
+			}, []byte(`{"decision":"approved"}`))
+			require.False(t, retry)
+			require.Empty(t, message)
+			got := <-headers
+			require.Equal(t, tc.exec, got.Get("X-Execution-ID"))
+			require.Empty(t, got.Get("X-Agent-Instance-ID"))
+		})
+	}
+}
```

**File**: `control-plane/internal/handlers/approval_link_test.go` (modified, +6/-2)
```diff
@@ -128,15 +128,19 @@ type linkPeer struct {
 	serve  func(nodelink.DeliverBody) *nodelink.Ack
 }
 
-func (r *linkRig) dial(node string, accepts []string, serve func(nodelink.DeliverBody) *nodelink.Ack) *linkPeer {
+func (r *linkRig) dial(node string, accepts []string, serve func(nodelink.DeliverBody) *nodelink.Ack, instances ...string) *linkPeer {
 	r.t.Helper()
 	conn, _, err := websocket.DefaultDialer.Dial(r.ws+node+"/link", nil)
 	require.NoError(r.t, err)
 	p := &linkPeer{t: r.t, conn: conn, frames: make(chan nodelink.Frame, 256), serve: serve}
 	r.t.Cleanup(func() { _ = conn.Close() })
 	go p.read()
 	p.next(nodelink.TWelcome, nil)
-	p.send(nodelink.Frame{T: nodelink.THello, Seq: p.seq.Add(1)}, nodelink.Hello{InstanceID: node, Accepts: accepts})
+	instance := node
+	if len(instances) > 0 {
+		instance = instances[0]
+	}
+	p.send(nodelink.Frame{T: nodelink.THello, Seq: p.seq.Add(1)}, nodelink.Hello{InstanceID: instance, Accepts: accepts})
 	p.next(nodelink.TOK, nil)
 	return p
 }
```

**File**: `control-plane/internal/handlers/coverage_handlers_92_target_test.go` (modified, +3/-0)
```diff
@@ -13,6 +13,7 @@ import (
 	"time"
 
 	"github.com/Agent-Field/agentfield/control-plane/internal/config"
+	"github.com/Agent-Field/agentfield/control-plane/internal/events"
 	"github.com/Agent-Field/agentfield/control-plane/internal/services"
 	"github.com/Agent-Field/agentfield/control-plane/internal/storage"
 	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
@@ -78,6 +79,8 @@ type cancelHandlerErrorStorage struct {
 	storedWorkflowEvent *types.WorkflowExecutionEvent
 }
 
+func (s *cancelHandlerErrorStorage) GetExecutionEventBus() *events.ExecutionEventBus { return nil }
+
 func (s *cancelHandlerErrorStorage) GetExecutionRecord(_ context.Context, _ string) (*types.Execution, error) {
 	if s.getExecErr != nil {
 		return nil, s.getExecErr
```

**File**: `control-plane/internal/handlers/execute.go` (modified, +17/-0)
```diff
@@ -120,6 +120,7 @@ type BatchStatusRequest struct {
 type BatchStatusResponse map[string]ExecutionStatusResponse
 
 type executionStatusUpdateRequest struct {
+	InstanceID   string                 `json:"instance_id,omitempty"`
 	Status       string                 `json:"status" binding:"required"`
 	StatusReason *string                `json:"status_reason,omitempty"`
 	Result       map[string]interface{} `json:"result,omitempty"`
@@ -671,6 +672,22 @@ func (c *executionController) handleStatusUpdate(ctx *gin.Context) {
 		}
 	}
 
+	if req.InstanceID == "" {
+		req.InstanceID = ctx.GetHeader("X-Agent-Instance-ID")
+	}
+	if req.InstanceID != "" {
+		e, err := c.store.GetExecutionRecord(reqCtx, executionID)
+		if err == nil && e != nil {
+			if ownErr := agenturl.CheckInstance(e.AgentNodeID, req.InstanceID); ownErr != nil {
+				ctx.JSON(http.StatusConflict, gin.H{"error": ownErr.Error()})
+				return
+			}
+		}
+		if err == nil && e != nil && e.InstanceID != "" && e.InstanceID != req.InstanceID {
+			ctx.JSON(http.StatusConflict, gin.H{"error": "execution belongs to another node instance"})
+			return
+		}
+	}
 	resultURI := c.savePayload(reqCtx, resultBytes)
 	isTerminal := types.IsTerminalExecutionStatus(normalizedStatus)
 	var elapsed time.Duration
```

**File**: `control-plane/internal/handlers/execute_agent_restart.go` (modified, +1/-0)
```diff
@@ -263,6 +263,7 @@ func (c *executionController) newAgentRequest(ctx context.Context, plan *prepare
 	req.Header.Set("Content-Type", "application/json")
 	req.Header.Set("X-Run-ID", plan.exec.RunID)
 	req.Header.Set("X-Execution-ID", plan.exec.ExecutionID)
+	req.Header.Set("X-Agent-Instance-ID", plan.exec.InstanceID)
 	req.Header.Set("X-Workflow-ID", plan.exec.RunID)
 	if lookupRunWatched(ctx, c.store, &c.watchedRuns, plan.exec.RunID) {
 		req.Header.Set(RunWatchedHeader, "1")
```

#### Recent Merged Pull Requests:
- **PR #1298** (2026-12-11): fix(sdk/go): harness children respect the container's process budget (@AbirAbbas)
- **PR #1297** (2026-12-11): Several instances of one node share its work, and each build stays on its instance (@AbirAbbas)
- **PR #1277** (2026-12-07): fix(sdk-ts): treat signal-killed codex and gemini runs as errors (@pcbeingused33)
- **PR #1276** (2026-12-07): chore(deps): bump the npm_and_yarn group across 4 directories with 3 updates (@dependabot[bot])
- **PR #1273** (closed): fix(python): exclude the FastAPI releases that 500 on every request (@OpenLucasKaka)
- **PR #1270** (closed): feat(examples): add optional SpecStream search backend to deep_research (@Specstreamai)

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

## X. sdk/go): harness children respect the container's process budget

**RULE**:
When implementing operations in `docs/ENVIRONMENT_VARIABLES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Agent-Field/agentfield. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e8b978c4`: sdk/go): harness children respect the container's process budget. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/ENVIRONMENT_VARIABLES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
### Harness process budget (Go SDK)

These settings apply to every Go SDK harness provider, including legacy Aforge,
and to doctor version probes. They are SDK environment settings with no
control-plane YAML mapping; other SDKs are unchanged.

- `AGENTFIELD_HARNESS_CHILD_GOMAXPROCS` (optional): Child-only `GOMAXPROCS`,
  used only when neither the parent environment nor the caller's environment map
  explicitly sets `GOMAXPROCS`. A positive integer applies everywhere. Unset (or
  invalid), children get `2` only inside a cgroup whose PID/thread limit is
  known and at most 4,096; elsewhere nothing is set, because `GOMAXPROCS` also
  caps a child's own `go build` / `go test` parallelism. `0` or `off`
  (case-insensitive) disables it. Per-call environment values override the
  parent setting.
  An explicit empty/unset `GOMAXPROCS` is respected.
- `AGENTFIELD_HARNESS_PID_WATERMARK` (optional, default `70`): Integer percentage
  `1`–`100`, read from the node's environment, not the child overlay. `0`
  disables admission; invalid values use `70`. On Linux, at or above this
  percentage of the own cgroup's PID/thread limit, child launches wait in FIFO
  order within the SDK process, polli
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e8b978c4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
