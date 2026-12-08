# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: agent-field-agentfield-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-field-agentfield-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T06:08:26.037Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-field-agentfield-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-field-agentfield-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T06:08:26.037Z`  
> **Learning ID**: `LEARN-EVO-agent-field-agentfield-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-field-agentfield-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-field-agentfield-learnings.md`  
> **Source**: github ([https://github.com/Agent-Field/agentfield](https://github.com/Agent-Field/agentfield))  
> **Source Version**: `43ee81c5`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T06:08:19.769Z  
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
> **Harvest Timestamp**: 2026-12-08T06:08:19.763Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Agent-Field/agentfield`
- **Description**: Build, run and scale AI agents like API and microservices
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2694 stars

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

### Incident Patch 1: `6f51ec65` (2026-12-07)
**Commit Message**: fix: control plane and UI fixes (#1171)

* fix(web): send the API key on direct fetches; unwrap replayed playground input

Several UI calls use fetch directly instead of the shared client and never send X-API-Key, so with API key auth on they fail with 401: the Integrations and Triggers pages, the trigger sheet, new-trigger dialog and event replay, step approval actions, the workflow graph's step details, execution retry, and the DID resolution bundle download. Two of them read the key from storage slots the app never writes (localStorage agentfield_api_key, sessionStorage apiKey). They now use one authHeaders() helper backed by the key the app signed in with.

Replaying a run in the Playground pre-filled the stored request body, which is the whole {"input": {...}} envelope; Execute wrapped it again, so the reasoner received input.input and rejected the call with missing required fields. The envelope is now removed when the box is filled from a replay or a recent run, and before execute.

* fix(web): playground View run opens the run, not the execution id

The execute response carries both execution_id and run_id; the Playground preferred execution_id, so View run went to /runs/<ex

**File**: `control-plane/internal/handlers/ui/did.go` (modified, +22/-0)
```diff
@@ -390,9 +390,31 @@ func (h *DIDHandler) GetWorkflowVCChainHandler(c *gin.Context) {
 	}
 
 	handlers.SetVCChainVerifiabilityHeader(c, response)
+	if c.Query("view") == "summary" {
+		c.JSON(http.StatusOK, summarizeWorkflowVCChain(response))
+		return
+	}
 	c.JSON(http.StatusOK, response)
 }
 
+// summarizeWorkflowVCChain drops the per-step credentials, their documents and
+// the DID resolution bundle from a chain, keeping its status, step counts,
+// verifiability and the workflow credential's issuer. A run page shows only
+// those, and the full chain grows by a signed document per step — megabytes
+// for a run of a few thousand steps — so the page asks for this view and the
+// full chain is fetched only when someone downloads or verifies it.
+func summarizeWorkflowVCChain(chain *types.WorkflowVCChainResponse) *types.WorkflowVCChainResponse {
+	if chain == nil {
+		return nil
+	}
+	summary := *chain
+	summary.ComponentVCs = []types.ExecutionVC{}
+	summary.DIDResolutionBundle = nil
+	summary.WorkflowVC.ComponentVCs = []string{}
+	summary.WorkflowVC.VCDocument = nil
+	return &summary
+}
+
 // DownloadVCHandler handles requests to download a VC document.
 // GET /api/ui/v1/vc/:vc_id/download
 func (h *DIDHandler) DownloadVCHandler(c *gin.Context) {
```

**File**: `control-plane/internal/handlers/ui/did_vc_chain_verifiable_test.go` (modified, +45/-0)
```diff
@@ -111,3 +111,48 @@ func TestC1F1HistoricalWorkflowChainRoutes(t *testing.T) {
 		})
 	}
 }
+
+// The summary view a run page asks for carries the chain's status and
+// verifiability but none of the per-step credentials; the default view is
+// unchanged.
+func TestUIWorkflowVCChainSummaryViewOmitsPerStepCredentials(t *testing.T) {
+	gin.SetMode(gin.TestMode)
+
+	ls, registry, didService, vcService, didWebService, ctx := setupDIDHandlerServices(t)
+	seedDIDHandlerData(t, ls, registry, vcService, didWebService, ctx)
+
+	handler := NewDIDHandler(ls, didService, vcService, didWebService)
+	router := gin.New()
+	router.GET("/api/ui/v1/workflows/:workflowId/vc-chain", handler.GetWorkflowVCChainHandler)
+
+	full := performJSONRequest(router, http.MethodGet, "/api/ui/v1/workflows/wf-1/vc-chain", nil)
+	require.Equal(t, http.StatusOK, full.Code)
+	var fullChain types.WorkflowVCChainResponse
+	require.NoError(t, json.Unmarshal(full.Body.Bytes(), &fullChain))
+	require.NotEmpty(t, fullChain.ComponentVCs, "fixture should have per-step credentials")
+
+	rec := performJSONRequest(router, http.MethodGet, "/api/ui/v1/workflows/wf-1/vc-chain?view=summary", nil)
+	require.Equal(t, http.StatusOK, rec.Code)
+	require.Equal(t, full.Header().Get(handlers.VCChainVerifiableHeader), rec.Header().Get(handlers.VCChainVerifiableHeader))
+
+	body := decodeJSONResponse[map[string]any](t, rec)
+	require.Equal(t, []any{}, body["component_vcs"])
+	require.NotContains(t, body, "did_resolution_bundle")
+
+	var summary types.WorkflowVCChainResponse
+	require.NoError(t, json.Unmarshal(rec.Body.Bytes(), &summary))
+	require.Equal(t, fullChain.WorkflowID, summary.WorkflowID)
+	require.Equal(t, fullChain.Status, summary.Status)
+	require.Equal(t, fullChain.TotalSteps, summary.TotalSteps)
+	require.Equal(t, fullChain.Verifiable, summary.Verifiable)
+	require.Equal(t, fullChain.UnresolvedDIDs, summary.UnresolvedDIDs)
+	require.Equal(t, fullChain.WorkflowVC.IssuerDID, summary.WorkflowVC.IssuerDID)
+	require.Equal(t, fullChain.WorkflowVC.Status, summary.WorkflowVC.Status)
+	require.Empty(t, summary.WorkflowVC.VCDocument)
+	require.Less(t, rec.Body.Len(), full.Body.Len())
+}
+
+// A chain that was never built has no summary either.
+func TestSummarizeWorkflowVCChainOfNoChainIsNoChain(t *testing.T) {
+	require.Nil(t, summarizeWorkflowVCChain(nil))
+}
```

**File**: `control-plane/internal/storage/execution_records.go` (modified, +249/-23)
```diff
@@ -108,7 +108,10 @@ func (ls *LocalStorage) CreateExecutionRecord(ctx context.Context, exec *types.E
 		exec.ResultURI,
 		exec.SessionID,
 		exec.ActorID,
-		exec.StartedAt,
+		// started_at is stored in UTC: SQLite compares it as stored text,
+		// so a row written in another zone would sort and filter by the
+		// wrong instant.
+		exec.StartedAt.UTC(),
 		exec.CompletedAt,
 		exec.DurationMS,
 		notesJSON,
@@ -311,7 +314,7 @@ func (ls *LocalStorage) UpdateExecutionRecord(ctx context.Context, executionID s
 		updated.ResultURI,
 		updated.SessionID,
 		updated.ActorID,
-		updated.StartedAt,
+		updated.StartedAt.UTC(),
 		updated.CompletedAt,
 		updated.DurationMS,
 		notesJSON,
@@ -595,29 +598,73 @@ func (ls *LocalStorage) QueryRunSummaries(ctx context.Context, filter types.Exec
 	if offset < 0 {
 		offset = 0
 	}
+	// Offset comes from the caller's page number and is not clamped like
+	// limit. A page past the last run holds no rows, and answering it here
+	// keeps the offset out of every allocation below: the activity-index scan
+	// sizes its buffers from offset+limit, so a request for page 400000000
+	// would otherwise ask the allocator for terabytes (a fatal runtime error
+	// that no recover() catches) instead of returning an empty page.
+	if offset >= totalRuns {
+		return []*RunSummaryAggregation{}, totalRuns, nil
+	}
 
 	orderColumn := mapRunSummarySortColumn(filter.SortBy)
 	orderDirection := "DESC"
 	if !filter.SortDescending {
 		orderDirection = "ASC"
 	}
 
+	// Phase one picks the page: the run_ids of the requested slice, in order,
+	// computing only the sort key per run. Phase two aggregates every summary
+	// column for those runs alone. Aggregating all columns for every run and
+	// then keeping one page of them cost the whole table on every list
+	// request, which is most of what a polled Runs page paid for.
+	var pageRunIDs []string
+	var err error
+	// The activity walk stops once it has found offset+limit runs. A page that
+	// asks for more runs than exist (a short list, or its last page) would read
+	// the whole table through the walk's widening windows, so it takes the
+	// grouped query instead, which aggregates in the database and returns only
+	// the few run_ids there are.
+	if runSummaryFilterIsEmpty(filter) && orderColumn == "latest_activity" && orderDirection == "DESC" && offset+limit <= totalRuns {
+		pageRunIDs, err = ls.recentRunIDsByActivity(ctx, offset, limit)
+	} else {
+		pageRunIDs, err = ls.runSummaryPageRunIDs(ctx, whereClause, havingClause, args, orderColumn, orderDirection, limit, offset)
+	}
+	if err != nil {
+		return nil, 0, err
+	}
+	if len(pageRunIDs) == 0 {
+		return []*RunSummaryAggregation{}, totalRuns, nil
+	}
+
+	pagePlaceholders := strings.TrimSuffix(strings.Repeat("?,", len(pageRunIDs)), ",")
+	pageArgs := make([]interface{}, 0, len(pageRunIDs)+len(args))
+	for _, runID := range pageRunIDs {
+		pageArgs = append(pageArgs, runID)
+	}
+	pageArgs = append(pageArgs, args...)
+	pageWhere := " WHERE run_id IN (" + pagePlaceholders + ")"
+	if len(where) > 0 {
+		pageWhere += " AND " + strings.Join(where, " AND ")
+	}
+
 	query := fmt.Sprintf(`
 		SELECT
 			run_id,
-			MIN(started_at) AS earliest_started,
-			MAX(COALESCE(updated_at, started_at)) AS latest_activity,
-			COUNT(*) AS total_executions,
+			%s AS earliest_started,
+			%s AS latest_activity,
+			%s AS total_executions,
 			SUM(CASE WHEN LOWER(status) = 'succeeded' THEN 1 ELSE 0 END) AS succeeded_count,
-			SUM(CASE WHEN LOWER(status) = 'failed' THEN 1 ELSE 0 END) AS failed_count,
+			%s AS failed_count,
 			SUM(CASE WHEN LOWER(status) = 'cancelled' THEN 1 ELSE 0 END) AS cancelled_count,
 			SUM(CASE WHEN LOWER(status) = 'timeout' THEN 1 ELSE 0 END) AS timeout_count,
 			SUM(CASE WHEN LOWER(status) = 'running' THEN 1 ELSE 0 END) AS running_count,
 			SUM(CASE WHEN LOWER(status) = 'paused' THEN 1 ELSE 0 END) AS paused_count,
 			SUM(CASE WHEN LOWER(status) = 'pending' THEN 1 ELSE 0 END) AS pending_count,
 			SUM(CASE WHEN LOWER(status) = 'queued' THEN 1 ELSE 0 END) AS queued_count,
 			SUM(CASE WHEN LOWER(status) = 'waiting' THEN 1 ELSE 0 END) AS waiting_count,
-			SUM(CASE WHEN LOWER(status) IN ('running','pending','queued','waiting') THEN 1 ELSE 0 END) AS active_executions,
+			%s AS active_executions,
 			MAX(CASE WHEN parent_execution_id IS NULL OR parent_execution_id = '' THEN execution_id END) AS root_execution_id,
 			MAX(CASE WHEN parent_execution_id IS NULL OR parent_execution_id = '' THEN status END) AS root_status,
 			MAX(CASE WHEN parent_execution_id IS NULL OR parent_execution_id = '' THEN status_reason END) AS root_error_category,
@@ -626,25 +673,25 @@ func (ls *LocalStorage) QueryRunSummaries(ctx context.Context, filter types.Exec
 			MAX(CASE WHEN parent_execution_id IS NULL OR parent_execution_id = '' THEN reasoner_id END) AS root_reasoner_id,
 			MAX(session_id) AS session_id,
 			MAX(actor_id) AS actor_id,
-			CASE
-				WHEN SUM(CASE WHEN LOWER(status) IN ('failed','canc
```

**File**: `control-plane/internal/storage/execution_records_test.go` (modified, +75/-0)
```diff
@@ -2,6 +2,7 @@ package storage
 
 import (
 	"encoding/json"
+	"fmt"
 	"math"
 	"strings"
 	"testing"
@@ -622,6 +623,80 @@ func TestQueryRunSummariesClampsLimit(t *testing.T) {
 	require.Equal(t, "run-clamp", results[0].RunID)
 }
 
+// Contract: a page past the last run is an empty page with the true total,
+// whatever the offset is, and answering it never sizes an allocation from the
+// offset. The runs API derives offset from an unbounded page number
+// ((page-1)*page_size), and an offset of 80 billion used to be a fatal
+// "runtime: out of memory" in the activity-index page path, which no
+// recover() catches, so one request took the control plane down.
+func TestQueryRunSummariesOffsetPastLastRunIsAnEmptyPage(t *testing.T) {
+	ls, ctx := setupLocalStorage(t)
+
+	base := time.Date(2024, 3, 1, 8, 0, 0, 0, time.UTC)
+	statuses := []types.ExecutionStatus{
+		types.ExecutionStatusSucceeded,
+		types.ExecutionStatusFailed,
+		types.ExecutionStatusRunning,
+	}
+	for i, status := range statuses {
+		at := base.Add(time.Duration(i) * time.Minute)
+		require.NoError(t, ls.CreateExecutionRecord(ctx, &types.Execution{
+			ExecutionID: fmt.Sprintf("exec-past-%d", i),
+			RunID:       fmt.Sprintf("run-past-%d", i),
+			AgentNodeID: "agent-x",
+			ReasonerID:  "review",
+			NodeID:      "node-x",
+			Status:      string(status),
+			StartedAt:   at,
+			CreatedAt:   at,
+			UpdatedAt:   at,
+		}))
+	}
+
+	succeeded := string(types.ExecutionStatusSucceeded)
+	filters := map[string]struct {
+		filter types.ExecutionFilter
+		total  int
+	}{
+		// Unfiltered newest-first: the activity-index path.
+		"newest-first": {types.ExecutionFilter{SortBy: "updated_at", SortDescending: true}, 3},
+		"default":      {types.ExecutionFilter{}, 3},
+		// Other orders and filtered lists take the grouped page query.
+		"oldest-first": {types.ExecutionFilter{SortBy: "updated_at"}, 3},
+		"by-status":    {types.ExecutionFilter{Status: &succeeded}, 1},
+		"active-only":  {types.ExecutionFilter{ActiveOnly: true}, 1},
+	}
+	offsets := []int{3, 4, 1000, math.MaxInt32, 80_000_000_000, math.MaxInt - 100, math.MaxInt}
+
+	for name, tc := range filters {
+		for _, offset := range offsets {
+			f := tc.filter
+			f.Limit = 200
+			f.Offset = offset
+			results, total, err := ls.QueryRunSummaries(ctx, f)
+			require.NoError(t, err, "%s offset %d", name, offset)
+			require.Equal(t, tc.total, total, "%s offset %d", name, offset)
+			require.Empty(t, results, "%s offset %d", name, offset)
+		}
+	}
+
+	// The last run is still reachable at the largest in-range offset, and one
+	// past it is empty.
+	last, total, err := ls.QueryRunSummaries(ctx, types.ExecutionFilter{
+		SortBy: "updated_at", SortDescending: true, Limit: 200, Offset: 2,
+	})
+	require.NoError(t, err)
+	require.Equal(t, 3, total)
+	require.Len(t, last, 1)
+	require.Equal(t, "run-past-0", last[0].RunID)
+
+	// The page scan is safe on its own too, for a caller that skips
+	// QueryRunSummaries' bound.
+	ids, err := ls.recentRunIDsByActivity(ctx, 80_000_000_000, 200)
+	require.NoError(t, err)
+	require.Empty(t, ids)
+}
+
 func pointerTime(t time.Time) *time.Time {
 	return &t
 }
```

**File**: `control-plane/internal/storage/execution_started_at_utc_test.go` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+package storage
+
+import (
+	"testing"
+	"time"
+
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
+	"github.com/stretchr/testify/require"
+)
+
+// SQLite compares started_at as the text the driver wrote, and the driver
+// writes a time in the zone it carries. An execution started in a zone west of
+// UTC therefore sorted, and filtered, as though it started hours earlier than
+// it did: a "since" bound given in UTC dropped it, and it fell behind runs
+// that really started before it. started_at is stored in UTC on insert and on
+// update so every row compares by instant.
+func TestExecutionStartedAtIsStoredInUTC(t *testing.T) {
+	ls, ctx := setupLocalStorage(t)
+
+	west := time.FixedZone("UTC-5", -5*60*60)
+	started := time.Date(2025, 6, 1, 10, 0, 0, 0, west) // 15:00 UTC
+	require.NoError(t, ls.CreateExecutionRecord(ctx, &types.Execution{
+		ExecutionID: "exec-west", RunID: "run-west", AgentNodeID: "agent", NodeID: "agent",
+		ReasonerID: "r", Status: string(types.ExecutionStatusRunning), StartedAt: started,
+	}))
+
+	since := time.Date(2025, 6, 1, 14, 30, 0, 0, time.UTC)
+	runs, total, err := ls.QueryRunSummaries(ctx, types.ExecutionFilter{StartTime: &since})
+	require.NoError(t, err)
+	require.Equal(t, 1, total, "an execution that started after the bound must pass it")
+	require.Len(t, runs, 1)
+	require.True(t, runs[0].EarliestStarted.Equal(started))
+
+	_, err = ls.UpdateExecutionRecord(ctx, "exec-west", func(current *types.Execution) (*types.Execution, error) {
+		current.Status = string(types.ExecutionStatusSucceeded)
+		current.StartedAt = current.StartedAt.In(west)
+		return current, nil
+	})
+	require.NoError(t, err)
+
+	var stored string
+	require.NoError(t, ls.requireSQLDB().QueryRowContext(ctx,
+		"SELECT CAST(started_at AS TEXT) FROM executions WHERE execution_id = ?", "exec-west").Scan(&stored))
+	require.Contains(t, stored, "15:00:00", "started_at should be written as its UTC instant, got %q", stored)
+
+	runs, total, err = ls.QueryRunSummaries(ctx, types.ExecutionFilter{StartTime: &since})
+	require.NoError(t, err)
+	require.Equal(t, 1, total)
+	require.Len(t, runs, 1)
+}
```

**File**: `control-plane/internal/storage/local.go` (modified, +48/-0)
```diff
@@ -608,6 +608,7 @@ func (ls *LocalStorage) createSchema(ctx context.Context) error {
 		if err := ls.ensurePostgresIndexes(ctx); err != nil {
 			return err
 		}
+		ls.ensureRunActivityIndex(ctx)
 		if err := ls.runPostgresMigrations(ctx); err != nil {
 			return fmt.Errorf("failed to run postgres migrations: %w", err)
 		}
@@ -638,6 +639,10 @@ func (ls *LocalStorage) createSchema(ctx context.Context) error {
 		return fmt.Errorf("failed to run migrations: %w", err)
 	}
 
+	if err := ls.normalizeExecutionVCTimestamps(ctx); err != nil {
+		return fmt.Errorf("failed to normalize execution VC timestamps: %w", err)
+	}
+
 	if err := ls.setupWorkflowExecutionFTS(); err != nil {
 		if strings.Contains(err.Error(), "no such module: fts5") {
 			ls.ftsEnabled = false
@@ -652,6 +657,7 @@ func (ls *LocalStorage) createSchema(ctx context.Context) error {
 	if err := ls.ensureSQLiteIndexes(); err != nil {
 		return err
 	}
+	ls.ensureRunActivityIndex(ctx)
 
 	if ls.vectorConfig.isEnabled() {
 		if err := ls.ensureVectorSchema(ctx); err != nil {
@@ -830,6 +836,48 @@ func (ls *LocalStorage) ensurePostgresIndexes(ctx context.Context) error {
 	return nil
 }
 
+// runActivityIndexStatement orders executions by the activity expression the
+// runs list sorts by, so an unfiltered "latest activity" page is read from the
+// newest end of one index instead of grouping the whole table. The expression
+// must stay byte-for-byte the one recentRunIDsByActivity orders by, or the
+// planner will not use it. The doubled parentheses are what PostgreSQL needs
+// for an expression column; SQLite accepts them too.
+const runActivityIndexStatement = "CREATE INDEX IF NOT EXISTS idx_executions_run_activity ON executions ((COALESCE(updated_at, started_at)), run_id)"
+
+// postgresRunActivityIndexStatement builds the same index CONCURRENTLY. An
+// ordinary build holds a lock that blocks every write to executions until it
+// finishes, and the first start after an upgrade builds it over the whole
+// table while other replicas are still recording executions.
+const postgresRunActivityIndexStatement = "CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_executions_run_activity ON executions ((COALESCE(updated_at, started_at)), run_id)"
+
+// postgresInvalidRunActivityIndexQuery finds an index an interrupted
+// concurrent build left behind: IF NOT EXISTS skips it, and the planner never
+// uses an invalid index, so it has to be dropped by hand.
+const postgresInvalidRunActivityIndexQuery = `SELECT EXISTS (
+	SELECT 1 FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid
+	WHERE c.relname = 'idx_executions_run_activity' AND i.indrelid = 'executions'::regclass
+	AND NOT i.indisvalid)`
+
+// ensureRunActivityIndex creates the runs-list activity index. A failure is
+// logged, not fatal: the list returns the same page without it, only slower.
+func (ls *LocalStorage) ensureRunActivityIndex(ctx context.Context) {
+	statement := runActivityIndexStatement
+	if ls.mode == "postgres" {
+		statement = postgresRunActivityIndexStatement
+	}
+	if _, err := ls.db.ExecContext(ctx, statement); err != nil {
+		logger.Logger.Warn().Err(err).Msg("failed to create executions run activity index; the runs list will be slower")
+		return
+	}
+	if ls.mode != "postgres" {
+		return
+	}
+	var invalid bool
+	if err := ls.db.QueryRowContext(ctx, postgresInvalidRunActivityIndexQuery).Scan(&invalid); err == nil && invalid {
+		logger.Logger.Warn().Msg("executions run activity index is invalid (an earlier build was interrupted); run `DROP INDEX CONCURRENTLY idx_executions_run_activity` and restart to rebuild it")
+	}
+}
+
 func (ls *LocalStorage) setupWorkflowExecutionFTS() error {
 	createFTSTable := `
         CREATE VIRTUAL TABLE IF NOT EXISTS workflow_executions_fts USING fts5(
```

**File**: `control-plane/internal/storage/local_vc.go` (modified, +103/-4)
```diff
@@ -8,6 +8,7 @@ import (
 	"strings"
 	"time"
 
+	"github.com/Agent-Field/agentfield/control-plane/internal/logger"
 	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
 )
 
@@ -32,7 +33,7 @@ func (ls *LocalStorage) StoreExecutionVC(ctx context.Context, vcID, executionID,
 			document_size_bytes = excluded.document_size_bytes;`
 
 	_, err := ls.db.ExecContext(ctx, query, vcID, executionID, workflowID, sessionID, issuerDID, targetDID,
-		callerDID, vcDocument, signature, storageURI, documentSizeBytes, inputHash, outputHash, status, time.Now())
+		callerDID, vcDocument, signature, storageURI, documentSizeBytes, inputHash, outputHash, status, time.Now().UTC())
 	if err != nil {
 		return fmt.Errorf("failed to store execution VC: %w", err)
 	}
@@ -54,9 +55,13 @@ func (ls *LocalStorage) StoreExecutionVCRecord(ctx context.Context, vc *types.Ex
 	if kind == "" {
 		kind = types.ExecutionVCKindExecution
 	}
-	created := vc.CreatedAt
-	if created.IsZero() {
-		created = time.Now()
+	// created_at is always written in UTC. SQLite stores it as text and the
+	// created_after/created_before filters and ORDER BY compare that text, so
+	// a value in the host's zone would sort by its wall clock instead of its
+	// instant.
+	created := vc.CreatedAt.UTC()
+	if vc.CreatedAt.IsZero() {
+		created = time.Now().UTC()
 	}
 
 	query := `
@@ -483,3 +488,97 @@ func (ls *LocalStorage) GetFullExecutionVC(vcID string) (json.RawMessage, string
 
 	return json.RawMessage(vcDocument), signature, nil
 }
+
+const executionVCUTCMigration = "execution_vcs_utc_created_at"
+
+// normalizeExecutionVCTimestamps rewrites, once, every execution_vcs.created_at
+// that is not in the UTC text form the driver writes for a UTC time. Older
+// builds wrote created_at with time.Now() in the host's zone, so on a host west
+// of UTC a fresh VC sorted before an older UTC bound and fell out of a
+// created_after filter. The rewrite keeps the instant; only its spelling
+// changes. SQLite only: Postgres columns are timestamptz and compare by instant.
+func (ls *LocalStorage) normalizeExecutionVCTimestamps(ctx context.Context) error {
+	var done int
+	if err := ls.db.QueryRowContext(ctx, "SELECT COUNT(*) FROM schema_migrations WHERE version = ?", executionVCUTCMigration).Scan(&done); err != nil {
+		return fmt.Errorf("check %s: %w", executionVCUTCMigration, err)
+	}
+	if done > 0 {
+		return nil
+	}
+	n, err := ls.rewriteColumnToUTC(ctx, "execution_vcs", "created_at")
+	if err != nil {
+		return err
+	}
+	if _, err := ls.db.ExecContext(ctx, "INSERT INTO schema_migrations (version, description) VALUES (?, ?)",
+		executionVCUTCMigration, "Rewrite execution VC created_at to UTC"); err != nil {
+		return fmt.Errorf("record %s: %w", executionVCUTCMigration, err)
+	}
+	if n > 0 {
+		logger.Logger.Info().Int("rows", n).Msg("Rewrote execution VC created_at to UTC")
+	}
+	return nil
+}
+
+// rewriteColumnToUTC rewrites table.column to UTC for every row whose stored
+// text is not already "YYYY-MM-DD HH:MM:SS[.fff]+00:00", in batches so one
+// transaction never holds the whole table. The batches walk rowid upwards, so
+// the whole rewrite is one pass over the table.
+func (ls *LocalStorage) rewriteColumnToUTC(ctx context.Context, table, column string) (int, error) {
+	sel := fmt.Sprintf(`SELECT rowid, %[1]s FROM %[2]s
+		WHERE rowid > ? AND %[1]s IS NOT NULL AND NOT (%[1]s LIKE '____-__-__ __:__:__%%+00:00')
+		ORDER BY rowid LIMIT 5000`, column, table)
+	upd := fmt.Sprintf("UPDATE %s SET %s = ? WHERE rowid = ?", table, column)
+	type fix struct {
+		id int64
+		at time.Time
+	}
+	total := 0
+	var after int64
+	for {
+		rows, err := ls.db.QueryContext(ctx, sel, after)
+		if err != nil {
+			return total, fmt.Errorf("scan %s.%s: %w", table, column, err)
+		}
+		read := 0
+		var fixes []fix
+		for rows.Next() {
+			var id int64
+			var raw interface{}
+			if err := rows.Scan(&id, &raw); err != nil {
+				rows.Close()
+				return total, err
+			}
+			read++
+			after = id
+			// A value that does not parse is left as it is.
+			if t, err := parseDBTime(raw); err == nil && !t.IsZero() {
+				fixes = append(fixes, fix{id, t.UTC()})
+			}
+		}
+		err = rows.Err()
+		rows.Close()
+		if err != nil {
+			return total, err
+		}
+		if read == 0 {
+			return total, nil
+		}
+		if len(fixes) == 0 {
+			continue
+		}
+		tx, err := ls.db.BeginTx(ctx, nil)
+		if err != nil {
+			return total, err
+		}
+		for _, fx := range fixes {
+			if _, err := tx.ExecContext(ctx, upd, fx.at, fx.id); err != nil {
+				_ = tx.Rollback()
+				return total, fmt.Errorf("rewrite %s.%s: %w", table, column, err)
+			}
+		}
+		if err := tx.Commit(); err != nil {
+			return total, err
+		}
+		total += len(fixes)
+	}
+}
```

**File**: `control-plane/internal/storage/local_vc_utc_test.go` (added, +212/-0)
```diff
@@ -0,0 +1,212 @@
+package storage
+
+import (
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
+	"github.com/stretchr/testify/require"
+)
+
+// withLocalZone runs the test with time.Local set to a zone west of UTC, the
+// case where a timestamp written in the host's zone sorts before a UTC bound
+// of an earlier instant.
+func withLocalZone(t *testing.T) {
+	t.Helper()
+	previous := time.Local
+	time.Local = time.FixedZone("UTC-5", -5*60*60)
+	t.Cleanup(func() { time.Local = previous })
+}
+
+func storedExecutionVCCreatedAt(t *testing.T, ls *LocalStorage, vcID string) string {
+	t.Helper()
+	var raw string
+	require.NoError(t, ls.db.QueryRow(`SELECT CAST(created_at AS TEXT) FROM execution_vcs WHERE vc_id = ?`, vcID).Scan(&raw))
+	return raw
+}
+
+func TestStoreExecutionVCWritesCreatedAtInUTC(t *testing.T) {
+	withLocalZone(t)
+	ls, ctx := setupLocalStorage(t)
+
+	require.NoError(t, ls.StoreExecutionVC(ctx, "vc-scalar", "exec-1", "wf-1", "sess-1",
+		"did:issuer", "did:target", "did:caller", "in", "out", "succeeded",
+		[]byte(`{}`), "sig", "", 2))
+	require.NoError(t, ls.StoreExecutionVCRecord(ctx, &types.ExecutionVC{
+		VCID: "vc-record", ExecutionID: "exec-2", WorkflowID: "wf-1", SessionID: "sess-1",
+		IssuerDID: "did:issuer", TargetDID: "did:target", CallerDID: "did:caller",
+		VCDocument: []byte(`{}`), Signature: "sig", Status: "succeeded",
+		CreatedAt: time.Now(), // in the host's zone, as callers pass it
+	}))
+
+	for _, id := range []string{"vc-scalar", "vc-record"} {
+		require.True(t, strings.HasSuffix(storedExecutionVCCreatedAt(t, ls, id), "+00:00"),
+			"%s created_at stored as %q", id, storedExecutionVCCreatedAt(t, ls, id))
+	}
+
+	// A created_after bound a minute in the past must include both VCs.
+	after := time.Now().Add(-time.Minute)
+	vcs, err := ls.ListExecutionVCs(ctx, types.VCFilters{CreatedAfter: &after})
+	require.NoError(t, err)
+	require.Len(t, vcs, 2)
+
+	count, err := ls.CountExecutionVCs(ctx, types.VCFilters{CreatedAfter: &after})
+	require.NoError(t, err)
+	require.Equal(t, 2, count)
+}
+
+func TestNormalizeExecutionVCTimestampsRewritesHostZoneRows(t *testing.T) {
+	ls, ctx := setupLocalStorage(t)
+
+	// Rows an older build wrote in the host's zone: the later instant is
+	// spelled with the earlier wall clock, so it sorts first as text.
+	older := time.Date(2026, 1, 2, 14, 0, 0, 0, time.UTC)
+	newer := time.Date(2026, 1, 2, 10, 30, 0, 0, time.FixedZone("UTC-5", -5*60*60)) // 15:30 UTC
+	for id, at := range map[string]time.Time{"vc-older": older, "vc-newer": newer} {
+		_, err := ls.db.Exec(`INSERT INTO execution_vcs (vc_id, execution_id, workflow_id, session_id,
+			issuer_did, target_did, caller_did, vc_document, signature, input_hash, output_hash, status, created_at)
+			VALUES (?, ?, 'wf', 'sess', 'i', 't', 'c', '{}', 'sig', 'in', 'out', 'succeeded', ?)`, id, "exec-"+id, at)
+		require.NoError(t, err)
+	}
+	_, err := ls.db.Exec(`DELETE FROM schema_migrations WHERE version = ?`, executionVCUTCMigration)
+	require.NoError(t, err)
+
+	require.NoError(t, ls.normalizeExecutionVCTimestamps(ctx))
+
+	require.True(t, strings.HasSuffix(storedExecutionVCCreatedAt(t, ls, "vc-newer"), "+00:00"))
+	vcs, err := ls.ListExecutionVCs(ctx, types.VCFilters{})
+	require.NoError(t, err)
+	require.Len(t, vcs, 2)
+	require.Equal(t, "vc-newer", vcs[0].VCID, "newest VC must sort first")
+	require.True(t, vcs[0].CreatedAt.Equal(newer), "rewrite must keep the instant, got %s", vcs[0].CreatedAt)
+
+	// The rewrite runs once.
+	var applied int
+	require.NoError(t, ls.db.QueryRow(`SELECT COUNT(*) FROM schema_migrations WHERE version = ?`, executionVCUTCMigration).Scan(&applied))
+	require.Equal(t, 1, applied)
+	require.NoError(t, ls.normalizeExecutionVCTimestamps(ctx))
+}
+
+// The cases below fix what the one-time rewrite does when the database will
+// not cooperate: it reports the failure instead of starting with timestamps it
+// could not fix, and it never marks itself done after a failure.
+
+func insertHostZoneExecutionVC(t *testing.T, ls *LocalStorage, vcID string, createdAt interface{}) {
+	t.Helper()
+	_, err := ls.db.Exec(`INSERT INTO execution_vcs (vc_id, execution_id, workflow_id, session_id,
+		issuer_did, target_did, caller_did, vc_document, signature, input_hash, output_hash, status, created_at)
+		VALUES (?, ?, 'wf', 'sess', 'i', 't', 'c', '{}', 'sig', 'in', 'out', 'succeeded', ?)`, vcID, "exec-"+vcID, createdAt)
+	require.NoError(t, err)
+}
+
+func forgetExecutionVCUTCMigration(t *testing.T, ls *LocalStorage) {
+	t.Helper()
+	_, err := ls.db.Exec(`DELETE FROM schema_migrations WHERE version = ?`, executionVCUTCMigration)
+	require.NoError(t, err)
+}
+
+func executionVCUTCMigrationRecorded(t *testing.T, ls *LocalStorage) bool {
+	t.Helper()
+	var n int
+	require.NoError(t, ls.db.QueryRow(`SELECT COUNT(*) FROM schema_migrations WHERE version = ?`, executionVCUTCMigration).Scan(&n))
+	return n > 0
+}
+
+func TestStoreExecutionVCRecordWit
```

---

### Incident Patch 2: `2c5d156f` (2026-12-07)
**Commit Message**: fix(sdk-typescript): raise on in-band error events in OpenRouter audio stream (#1259)

* fix(sdk-typescript): raise on in-band error events in OpenRouter audio stream

OpenRouter reports mid-stream failures as a data: {"error": ...} event on
an HTTP 200. The SSE parser skipped events without choices, so generateAudio
returned an empty or truncated audio result instead of the provider error.

* test(sdk-typescript): cover OpenRouter audio error detail branches

The patch coverage gate was at 78% on this change. A numeric payload,
a message without a code, a code without a message, and an empty error
object were untested.

* fix(sdk-ts): cancel the audio response body when an in-band error ends the stream

Throwing on an in-band OpenRouter error event left the SSE body locked and
unread until the fetch timeout. Cancel the reader before rethrowing, best
effort, so the connection is released immediately.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Abir Abbas <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `sdk/typescript/src/ai/OpenRouterMediaProvider.ts` (modified, +56/-2)
```diff
@@ -47,6 +47,50 @@ function defaultVoiceForModel(model: string): string {
   return stripPrefix(model) === 'hexgrad/kokoro-82m' ? 'af_alloy' : 'alloy';
 }
 
+/**
+ * OpenRouter reports a mid-stream failure as `{"error": ...}` on HTTP 200.
+ * Those events have no `choices`; skipping them yields empty or partial audio.
+ */
+function throwIfOpenRouterAudioStreamError(
+  chunk: Record<string, unknown>,
+  model: string,
+  endpoint: string
+): void {
+  const err = chunk.error;
+  if (!err) return;
+  let detail: string;
+  if (typeof err === 'string') {
+    detail = err;
+  } else if (typeof err !== 'object') {
+    detail = String(err);
+  } else {
+    const rec = err as Record<string, unknown>;
+    const message = typeof rec.message === 'string' ? rec.message : '';
+    const code = rec.code;
+    const codeText =
+      code === undefined || code === null || code === '' || String(code) === 'null'
+        ? ''
+        : String(code);
+    if (message && codeText) detail = `${message} (code ${codeText})`;
+    else if (message) detail = message;
+    else if (codeText) detail = `code ${codeText}`;
+    else detail = 'unknown error';
+  }
+  throw new MediaProviderError(
+    `OpenRouter audio stream failed: ${detail} [model=${model}]`,
+    { provider: 'openrouter', model, endpoint }
+  );
+}
+
+/** Release an SSE body we stop reading early so the connection is not held open. */
+function cancelReaderQuietly(reader: { cancel?: () => Promise<void> | void }): void {
+  try {
+    void Promise.resolve(reader.cancel?.()).catch(() => undefined);
+  } catch {
+    /* best effort */
+  }
+}
+
 /**
  * Wrap raw little-endian PCM16 mono bytes in a WAV (RIFF) container.
  * OpenRouter's TTS endpoints emit PCM at 24 kHz; default to that.
@@ -585,6 +629,7 @@ export class OpenRouterMediaProvider implements MediaProvider {
         try {
           const chunk = JSON.parse(payload) as Record<string, unknown>;
           consecutiveParseErrors = 0; // reset on success
+          throwIfOpenRouterAudioStreamError(chunk, model, endpoint);
           const choices = chunk.choices as Array<Record<string, unknown>> | undefined;
           if (!choices) continue;
           for (const choice of choices) {
@@ -598,7 +643,11 @@ export class OpenRouterMediaProvider implements MediaProvider {
               audioChunks.push(audioDelta.data as string);
             }
           }
-        } catch {
+        } catch (err) {
+          if (err instanceof MediaProviderError) {
+            cancelReaderQuietly(reader);
+            throw err;
+          }
           consecutiveParseErrors++;
           if (consecutiveParseErrors > MAX_CONSECUTIVE_PARSE_ERRORS) {
             throw new MediaProviderError(
@@ -618,6 +667,7 @@ export class OpenRouterMediaProvider implements MediaProvider {
         if (payload && payload !== '[DONE]') {
           try {
             const chunk = JSON.parse(payload) as Record<string, unknown>;
+            throwIfOpenRouterAudioStreamError(chunk, model, endpoint);
             const choices = chunk.choices as Array<Record<string, unknown>> | undefined;
             if (choices) {
               for (const choice of choices) {
@@ -632,7 +682,11 @@ export class OpenRouterMediaProvider implements MediaProvider {
                 }
               }
             }
-          } catch {
+          } catch (err) {
+            if (err instanceof MediaProviderError) {
+              cancelReaderQuietly(reader);
+              throw err;
+            }
             // final chunk malformed — ignore
           }
         }
```

**File**: `sdk/typescript/tests/openrouter_audio_format.test.ts` (modified, +114/-0)
```diff
@@ -163,3 +163,117 @@ describe('generateAudio SSE body decoding', () => {
     expect(resp.audio!.data).toBe('AAAA');
   });
 });
+
+describe('generateAudio in-band SSE errors', () => {
+  // OpenRouter reports mid-stream failures as data: {"error": ...} on HTTP 200.
+  // The event has no choices. Dropping it returns empty or truncated audio.
+  const errEvent = JSON.stringify({
+    error: { code: 429, message: 'upstream rate limited' },
+  });
+
+  async function audioError(chunks: string[]): Promise<unknown> {
+    mockFetch.mockResolvedValueOnce(streamingResponse(chunks));
+    return chatAudioProvider()
+      .generateAudio({
+        text: 'hello',
+        model: 'openai/gpt-audio-mini',
+        format: 'pcm16',
+      })
+      .then(
+        (resp) => new Error(`expected rejection, got audio=${resp.audio?.data ?? 'none'}`),
+        (e: unknown) => e
+      );
+  }
+
+  it('rejects an error-only stream instead of returning empty audio', async () => {
+    const err = await audioError([`data: ${errEvent}\n\n`, 'data: [DONE]\n\n']);
+    expect(err).toBeInstanceOf(MediaProviderError);
+    const message = (err as Error).message;
+    expect(message).toContain('stream failed');
+    expect(message).toContain('upstream rate limited');
+    expect(message).toContain('429');
+  });
+
+  it('rejects when the error arrives after a partial audio chunk', async () => {
+    const err = await audioError([
+      'data: {"choices":[{"delta":{"audio":{"data":"QUJD"}}}]}\n\n',
+      `data: ${errEvent}\n\n`,
+      'data: [DONE]\n\n',
+    ]);
+    expect(err).toBeInstanceOf(MediaProviderError);
+    expect((err as Error).message).toContain('upstream rate limited');
+  });
+
+  it('rejects an error event that arrives without a trailing newline', async () => {
+    const err = await audioError([`data: ${errEvent}`]);
+    expect(err).toBeInstanceOf(MediaProviderError);
+    expect((err as Error).message).toContain('upstream rate limited');
+  });
+
+  it('rejects a string error payload', async () => {
+    const err = await audioError(['data: {"error":"overloaded"}\n\n', 'data: [DONE]\n\n']);
+    expect(err).toBeInstanceOf(MediaProviderError);
+    expect((err as Error).message).toContain('overloaded');
+    expect((err as Error).message).toContain('stream failed');
+  });
+
+  it('cancels the response body when an error event ends the stream early', async () => {
+    const encoder = new TextEncoder();
+    const cancel = vi.fn(async () => undefined);
+    // The stream stays open after the error event, like a live connection.
+    const reads = [
+      { done: false, value: encoder.encode(`data: ${errEvent}\n\n`) },
+      new Promise<never>(() => undefined),
+    ];
+    let i = 0;
+    const reader = { read: vi.fn(() => Promise.resolve(reads[i++])), cancel };
+    mockFetch.mockResolvedValueOnce({ ok: true, body: { getReader: () => reader } });
+
+    const err = await chatAudioProvider()
+      .generateAudio({ text: 'hello', model: 'openai/gpt-audio-mini', format: 'pcm16' })
+      .then(
+        () => new Error('expected rejection'),
+        (e: unknown) => e
+      );
+
+    expect(err).toBeInstanceOf(MediaProviderError);
+    expect(cancel).toHaveBeenCalledTimes(1);
+    expect(reader.read).toHaveBeenCalledTimes(1);
+  });
+
+  // Remaining detail branches: a JSON number/boolean is neither a string nor an
+  // object; an object may carry only a message, only a code, or neither.
+  it.each([
+    {
+      name: 'a numeric error payload',
+      payload: '{"error":429}',
+      includes: ['429'],
+      excludes: ['(code'],
+    },
+    {
+      name: 'an object error with a message and no code',
+      payload: '{"error":{"message":"upstream busy"}}',
+      includes: ['upstream busy'],
+      excludes: ['(code'],
+    },
+    {
+      name: 'an object error with a code and no message',
+      payload: '{"error":{"code":503}}',
+      includes: ['code 503'],
+      excludes: ['upstream'],
+    },
+    {
+      name: 'an object error with neither message nor code',
+      payload: '{"error":{}}',
+      includes: ['unknown error'],
+      excludes: ['(code'],
+    },
+  ])('rejects $name', async ({ payload, includes, excludes }) => {
+    const err = await audioError([`data: ${payload}\n\n`, 'data: [DONE]\n\n']);
+    expect(err).toBeInstanceOf(MediaProviderError);
+    const message = (err as Error).message;
+    expect(message).toContain('stream failed');
+    for (const part of includes) expect(message).toContain(part);
+    for (const part of excludes) expect(message).not.toContain(part);
+  });
+});
```

---

### Incident Patch 3: `04d54a87` (2026-12-07)
**Commit Message**: fix(control-plane): bound the page parameter on paginated UI endpoints (#1244)

* fix(control-plane): cap the workflow runs page parameter

A page large enough to overflow (page-1)*page_size wrapped to a negative offset, which storage clamps to 0, so the first page came back under the requested page number with has_more set. Clamp page to 1..1,000,000, the same way page_size is already clamped.

* fix(control-plane): bound page for every paginated UI handler

Parse page in one place. A page too large for an int made Atoi fail, so it fell back to the first page, and four other handlers that derive an offset from page had no upper bound at all. parsePage clamps to 1..maxPage, including out-of-range values, and all five handlers use it.

* fix(control-plane): treat a malformed page value as page 1 even if its prefix overflows

strconv.Atoi reports ErrRange as soon as the digits overflow, without looking
at what follows, so "99999999999999999999x" was clamped to the last page
instead of falling back to page 1 like every other malformed value. Confirm
the whole value is an integer before treating ErrRange as a clamp.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

---------

Co-a

**File**: `control-plane/internal/handlers/ui/executions.go` (modified, +3/-3)
```diff
@@ -241,7 +241,7 @@ func (h *ExecutionHandler) ListExecutionsHandler(c *gin.Context) {
 		return
 	}
 
-	page := parsePositiveIntOrDefault(c.Query("page"), 1)
+	page := parsePage(c.Query("page"))
 	pageSize := parseBoundedIntOrDefault(c.Query("pageSize"), 10, 1, 100)
 	status := strings.TrimSpace(c.Query("status"))
 	runID := strings.TrimSpace(c.Query("workflowId"))
@@ -323,7 +323,7 @@ func (h *ExecutionHandler) GetExecutionDetailsHandler(c *gin.Context) {
 // GET /api/ui/v1/executions/summary
 func (h *ExecutionHandler) GetExecutionsSummaryHandler(c *gin.Context) {
 	ctx := c.Request.Context()
-	page := parsePositiveIntOrDefault(c.Query("page"), 1)
+	page := parsePage(c.Query("page"))
 	pageSize := parseBoundedIntOrDefault(c.Query("page_size"), 20, 1, 100)
 	status := strings.TrimSpace(c.Query("status"))
 	runID := strings.TrimSpace(c.Query("workflow_id"))
@@ -472,7 +472,7 @@ func (h *ExecutionHandler) GetExecutionStatsHandler(c *gin.Context) {
 func (h *ExecutionHandler) GetEnhancedExecutionsHandler(c *gin.Context) {
 	ctx := c.Request.Context()
 
-	page := parsePositiveIntOrDefault(c.Query("page"), 1)
+	page := parsePage(c.Query("page"))
 	limit := parseBoundedIntOrDefault(c.Query("limit"), 50, 1, 200)
 	offset := (page - 1) * limit
 
```

**File**: `control-plane/internal/handlers/ui/pagination.go` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+package ui
+
+import (
+	"errors"
+	"strconv"
+	"strings"
+)
+
+// maxPage bounds every page query parameter. Page sizes here are at most 200,
+// so (page-1)*size and page*size stay far from int overflow, which would
+// otherwise wrap into a negative offset that storage serves as the first page.
+const maxPage = 1_000_000
+
+// parsePage reads a 1-based page query parameter. Missing, malformed and
+// non-positive values mean the first page. Larger values are clamped to
+// maxPage, including those too large for an int.
+func parsePage(value string) int {
+	value = strings.TrimSpace(value)
+	page, err := strconv.Atoi(value)
+	if err != nil {
+		// On ErrRange, Atoi returns the int limit matching the value's sign, so
+		// the clamp below handles it like any other out-of-range page. Atoi
+		// reports ErrRange as soon as the digits overflow, without reading what
+		// follows, so confirm the whole value is an integer first.
+		if !errors.Is(err, strconv.ErrRange) || !isInteger(value) {
+			return 1
+		}
+	}
+	return min(max(page, 1), maxPage)
+}
+
+// isInteger reports whether value is an optional sign followed by digits only.
+func isInteger(value string) bool {
+	if value != "" && (value[0] == '+' || value[0] == '-') {
+		value = value[1:]
+	}
+	if value == "" {
+		return false
+	}
+	for i := 0; i < len(value); i++ {
+		if value[i] < '0' || value[i] > '9' {
+			return false
+		}
+	}
+	return true
+}
```

**File**: `control-plane/internal/handlers/ui/pagination_test.go` (added, +145/-0)
```diff
@@ -0,0 +1,145 @@
+package ui
+
+import (
+	"context"
+	"encoding/json"
+	"net/http"
+	"net/http/httptest"
+	"testing"
+
+	"github.com/Agent-Field/agentfield/control-plane/internal/storage"
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/require"
+)
+
+func TestParsePage(t *testing.T) {
+	tests := []struct {
+		value string
+		want  int
+	}{
+		{"", 1},
+		{"abc", 1},
+		{"1.5", 1},
+		{"0", 1},
+		{"-3", 1},
+		{"1", 1},
+		{" 7 ", 7},
+		{"1000000", maxPage},
+		{"1000001", maxPage},
+		{"99999999999999999999", maxPage},
+		{"-99999999999999999999", 1},
+		{"99999999999999999999x", 1},
+		{"99999999999999999999.5", 1},
+		{"99999999999999999999 7", 1},
+		{"+99999999999999999999", maxPage},
+	}
+	for _, tt := range tests {
+		require.Equal(t, tt.want, parsePage(tt.value), "parsePage(%q)", tt.value)
+	}
+}
+
+// pagingProbeStorage records the offset or page each paginated handler hands to storage.
+type pagingProbeStorage struct {
+	storage.StorageProvider
+	offset      int
+	historyPage int
+}
+
+func (s *pagingProbeStorage) QueryRunSummaries(_ context.Context, filter types.ExecutionFilter) ([]*storage.RunSummaryAggregation, int, error) {
+	s.offset = filter.Offset
+	return nil, 5, nil
+}
+
+func (s *pagingProbeStorage) QueryExecutionRecords(_ context.Context, filter types.ExecutionFilter) ([]*types.Execution, error) {
+	s.offset = filter.Offset
+	return nil, nil
+}
+
+func (s *pagingProbeStorage) GetReasonerExecutionHistory(_ context.Context, _ string, page, limit int) (*types.ReasonerExecutionHistory, error) {
+	s.historyPage = page
+	s.offset = (page - 1) * limit // mirrors LocalStorage
+	return &types.ReasonerExecutionHistory{Page: page, Limit: limit}, nil
+}
+
+// Every endpoint that turns ?page= into an offset must bound it. An unbounded
+// page can overflow (page-1)*size into a negative offset, and one too large for
+// int must not fall back to the first page.
+func TestPaginatedHandlersBoundPage(t *testing.T) {
+	gin.SetMode(gin.TestMode)
+
+	endpoints := []struct {
+		name    string
+		route   string
+		url     string // ends ready for "&page=..."
+		size    int
+		handler func(storage.StorageProvider) gin.HandlerFunc
+	}{
+		{
+			"workflow runs", "/runs", "/runs?page_size=200", 200,
+			func(s storage.StorageProvider) gin.HandlerFunc {
+				return NewWorkflowRunHandler(s).ListWorkflowRunsHandler
+			},
+		},
+		{
+			"agent executions", "/agents/:agentId/executions", "/agents/a/executions?pageSize=100", 100,
+			func(s storage.StorageProvider) gin.HandlerFunc {
+				return NewExecutionHandler(s, nil, nil).ListExecutionsHandler
+			},
+		},
+		{
+			"executions summary", "/summary", "/summary?page_size=100", 100,
+			func(s storage.StorageProvider) gin.HandlerFunc {
+				return NewExecutionHandler(s, nil, nil).GetExecutionsSummaryHandler
+			},
+		},
+		{
+			"enhanced executions", "/enhanced", "/enhanced?limit=200", 200,
+			func(s storage.StorageProvider) gin.HandlerFunc {
+				return NewExecutionHandler(s, nil, nil).GetEnhancedExecutionsHandler
+			},
+		},
+		{
+			"reasoner history", "/reasoners/:reasonerId/history", "/reasoners/node.r/history?limit=100", 100,
+			func(s storage.StorageProvider) gin.HandlerFunc {
+				return NewReasonersHandler(s).GetExecutionHistoryHandler
+			},
+		},
+	}
+
+	pages := []struct {
+		name     string
+		value    string
+		wantPage int
+	}{
+		{"ordinary", "3", 3},
+		{"past the cap", "1000001", 1_000_000},
+		{"overflows the offset", "9223372036854775807", 1_000_000},
+		{"too large for int", "99999999999999999999", 1_000_000},
+		{"too small for int", "-99999999999999999999", 1},
+	}
+
+	for _, ep := range endpoints {
+		for _, p := range pages {
+			t.Run(ep.name+"/"+p.name, func(t *testing.T) {
+				store := &pagingProbeStorage{StorageProvider: setupTestStorage(t)}
+				router := gin.New()
+				router.GET(ep.route, ep.handler(store))
+
+				rec := httptest.NewRecorder()
+				router.ServeHTTP(rec, httptest.NewRequest(http.MethodGet, ep.url+"&page="+p.value, nil))
+				require.Equal(t, http.StatusOK, rec.Code, rec.Body.String())
+
+				var body struct {
+					Page    int  `json:"page"`
+					HasMore bool `json:"has_more"`
+					HasNext bool `json:"has_next"`
+				}
+				require.NoError(t, json.Unmarshal(rec.Body.Bytes(), &body))
+				require.Equal(t, (p.wantPage-1)*ep.size, store.offset, "offset sent to storage")
+				require.Equal(t, p.wantPage, body.Page, "page reported to the client")
+				require.False(t, body.HasMore || body.HasNext, "nothing follows an empty result")
+			})
+		}
+	}
+}
```

**File**: `control-plane/internal/handlers/ui/reasoners.go` (modified, +1/-6)
```diff
@@ -358,14 +358,9 @@ func (h *ReasonersHandler) GetExecutionHistoryHandler(c *gin.Context) {
 	}
 
 	// Parse pagination parameters
-	pageStr := c.DefaultQuery("page", "1")
+	page := parsePage(c.Query("page"))
 	limitStr := c.DefaultQuery("limit", "20")
 
-	page, err := strconv.Atoi(pageStr)
-	if err != nil || page < 1 {
-		page = 1
-	}
-
 	limit, err := strconv.Atoi(limitStr)
 	if err != nil || limit < 1 || limit > 100 {
 		limit = 20
```

**File**: `control-plane/internal/handlers/ui/workflow_runs.go` (modified, +1/-1)
```diff
@@ -161,7 +161,7 @@ type apiWorkflowExecution struct {
 func (h *WorkflowRunHandler) ListWorkflowRunsHandler(c *gin.Context) {
 	ctx := c.Request.Context()
 
-	page := parsePositiveInt(c.DefaultQuery("page", "1"), 1)
+	page := parsePage(c.Query("page"))
 	pageSize := parsePositiveIntWithin(c.DefaultQuery("page_size", "20"), 20, 1, 200)
 	offset := (page - 1) * pageSize
 
```

#### Recent Merged Pull Requests:
- **PR #1277** (2026-12-07): fix(sdk-ts): treat signal-killed codex and gemini runs as errors (@pcbeingused33)
- **PR #1276** (2026-12-07): chore(deps): bump the npm_and_yarn group across 4 directories with 3 updates (@dependabot[bot])
- **PR #1273** (closed): fix(python): exclude the FastAPI releases that 500 on every request (@OpenLucasKaka)
- **PR #1270** (closed): feat(examples): add optional SpecStream search backend to deep_research (@Specstreamai)
- **PR #1269** (2026-12-07): fix(sdk-typescript): isolate proxy environment variables on Windows (@Theda7136)
- **PR #1267** (2026-12-03): fix(sdk-ts): send the API key on every DID control-plane request (@gane-cowbell)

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

## X. control plane and UI fixes

**RULE**:
When implementing operations in `control-plane/internal/handlers/ui/did.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Agent-Field/agentfield. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6f51ec65`: control plane and UI fixes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `control-plane/internal/handlers/ui/did.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	if c.Query("view") == "summary" {
		c.JSON(http.StatusOK, summarizeWorkflowVCChain(response))
		return
	}
// summarizeWorkflowVCChain drops the per-step credentials, their documents and
// the DID resolution bundle from a chain, keeping its status, step counts,
// verifiability and the workflow credential's issuer. A run page shows only
// those, and the full chain grows by a signed document per step — megabytes
// for a run of a few thousand steps — so the page asks for this view and the
// full chain is fetched only when someone downloads or verifies it.
func summarizeWorkflowVCChain(chain *types.WorkflowVCChainResponse) *types.WorkflowVCChainResponse {
	if chain == nil {
		return nil
	}
	summary := *chain
	summary.ComponentVCs = []types.ExecutionVC{}
	summary.DIDResolutionBundle = nil
	summary.WorkflowVC.ComponentVCs = []string{}
	summary.WorkflowVC.VCDocument = nil
	return &summary
}

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6f51ec65` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
