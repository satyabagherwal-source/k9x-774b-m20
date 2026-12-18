# Domain G — Architecture Intelligence: Architecture Intelligence: agent-field-agentfield-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-field-agentfield-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T05:53:12.562Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-field-agentfield-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-field-agentfield-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T05:53:12.562Z`  
> **Learning ID**: `LEARN-EVO-agent-field-agentfield-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-field-agentfield-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-field-agentfield-learnings.md`  
> **Source**: github ([https://github.com/Agent-Field/agentfield](https://github.com/Agent-Field/agentfield))  
> **Source Version**: `b71a1d6e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T05:52:57.423Z  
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
> **Harvest Timestamp**: 2026-12-18T05:52:57.419Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Agent-Field/agentfield`
- **Description**: Build, run and scale AI agents like API and microservices
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2717 stars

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

### Incident Patch 1: `b0e5dd61` (2026-12-17)
**Commit Message**: Receipt issuer follow-ups: one index build across replicas, a resumable sweep, legacy duplicates skipped, pending receipts say so (#1327)

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `control-plane/internal/handlers/approval_hold_round2_test.go` (modified, +15/-0)
```diff
@@ -490,6 +490,12 @@ func TestH3_AbandonedReleasingClaim_ReclaimedAndNeverFailedBySweep(t *testing.T)
 	require.Equal(t, types.ExecutionStatusWaiting, cur.Status, "SweepExpired must not fail approved agent's abandoned releasing call")
 
 	// Recover must reclaim the expired releasing claim and run the call exactly once.
+	// Subscribe first: the global completion worker publishes the terminal event
+	// (through the package-level logger) after the status write, so waiting for
+	// the event joins that worker before this test returns and a later test
+	// swaps the logger.
+	eventsCh := events.GlobalExecutionEventBus.Subscribe("h3-abandoned-releasing")
+	defer events.GlobalExecutionEventBus.Unsubscribe("h3-abandoned-releasing")
 	mgr.Recover(ctx)
 	defer mgr.Stop()
 
@@ -498,6 +504,15 @@ func TestH3_AbandonedReleasingClaim_ReclaimedAndNeverFailedBySweep(t *testing.T)
 		return c != nil && c.Status == types.ExecutionStatusSucceeded
 	}, 5*time.Second, 20*time.Millisecond)
 	require.Equal(t, int32(1), agentHits.Load(), "reclaimed call must run exactly once")
+	timeout := time.After(5 * time.Second)
+	for done := false; !done; {
+		select {
+		case ev := <-eventsCh:
+			done = ev.ExecutionID == resp.ExecutionID && ev.Status == string(types.ExecutionStatusSucceeded)
+		case <-timeout:
+			t.Fatalf("terminal event for %s was not published", resp.ExecutionID)
+		}
+	}
 
 	holdRow, err := store.GetPendingApprovalCall(ctx, resp.ExecutionID)
 	require.NoError(t, err)
```

**File**: `control-plane/internal/handlers/did_handlers.go` (modified, +30/-17)
```diff
@@ -431,21 +431,21 @@ func (h *DIDHandlers) CreateExecutionVC(c *gin.Context) {
 			// response matching the SDK shape without persisting the body.
 			if !types.IsTerminalExecutionStatus(execRec.Status) {
 				if _, aware := h.vcService.(interface{ IsExecutionVCEnabled() bool }); !aware {
-					c.JSON(http.StatusOK, gin.H{
-						"vc_id":        "",
-						"execution_id": execRec.ExecutionID,
-						"workflow_id":  execRec.RunID,
-						"session_id":   sessionID,
-						"issuer_did":   "",
-						"target_did":   "",
-						"caller_did":   recordedCaller,
-						"vc_document":  json.RawMessage(`{}`),
-						"signature":    "",
-						"input_hash":   "",
-						"output_hash":  "",
-						"status":       types.NormalizeExecutionStatus(execRec.Status),
-						"created_at":   time.Now().UTC().Format(time.RFC3339),
-					})
+					c.JSON(http.StatusOK, executionVCResponse(&types.ExecutionVC{
+						VCID:        "",
+						ExecutionID: execRec.ExecutionID,
+						WorkflowID:  execRec.RunID,
+						SessionID:   sessionID,
+						IssuerDID:   "",
+						TargetDID:   "",
+						CallerDID:   recordedCaller,
+						VCDocument:  json.RawMessage(`{}`),
+						Signature:   "",
+						Status:      types.NormalizeExecutionStatus(execRec.Status),
+						CreatedAt:   time.Now().UTC(),
+						Pending:     true,
+						IssuedBy:    "control_plane",
+					}))
 					return
 				}
 			}
@@ -505,7 +505,15 @@ func (h *DIDHandlers) CreateExecutionVC(c *gin.Context) {
 	}
 
 	// Return the VC data
-	c.JSON(http.StatusOK, gin.H{
+	c.JSON(http.StatusOK, executionVCResponse(executionVC))
+}
+
+// executionVCResponse is the SDK-facing shape of POST /api/v1/execution/vc.
+// A run that has not ended carries "pending": true and "issued_by":
+// "control_plane" on top of the existing keys; a receipt that was signed and
+// persisted carries neither marker.
+func executionVCResponse(executionVC *types.ExecutionVC) gin.H {
+	resp := gin.H{
 		"vc_id":        executionVC.VCID,
 		"execution_id": executionVC.ExecutionID,
 		"workflow_id":  executionVC.WorkflowID,
@@ -519,7 +527,12 @@ func (h *DIDHandlers) CreateExecutionVC(c *gin.Context) {
 		"output_hash":  executionVC.OutputHash,
 		"status":       executionVC.Status,
 		"created_at":   executionVC.CreatedAt.Format(time.RFC3339),
-	})
+	}
+	if executionVC.Pending {
+		resp["pending"] = true
+		resp["issued_by"] = executionVC.IssuedBy
+	}
+	return resp
 }
 
 // ExportVCs handles VC export requests for external verification.
```

**File**: `control-plane/internal/handlers/execution_receipt_PendingReceipt_response_test.go` (added, +168/-0)
```diff
@@ -0,0 +1,168 @@
+package handlers
+
+import (
+	"bytes"
+	"context"
+	"encoding/json"
+	"net/http"
+	"net/http/httptest"
+	"testing"
+	"time"
+
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/require"
+)
+
+// pendingResponseExistingKeys are the keys the SDK endpoint has always
+// returned for a run that has not ended; the pending markers are additive.
+var pendingResponseExistingKeys = []string{
+	"vc_id", "execution_id", "workflow_id", "session_id", "issuer_did",
+	"target_did", "caller_did", "vc_document", "signature", "input_hash",
+	"output_hash", "status", "created_at",
+}
+
+func postExecutionVC(t *testing.T, h *DIDHandlers, execID, callerDID string, ts time.Time) map[string]any {
+	t.Helper()
+	router := gin.New()
+	router.POST("/api/v1/execution/vc", h.CreateExecutionVC)
+
+	body, err := json.Marshal(map[string]any{
+		"execution_context": map[string]any{
+			"execution_id": execID,
+			"workflow_id":  "wf-pending",
+			"session_id":   "sess-pending",
+			"caller_did":   callerDID,
+			"timestamp":    ts.Format(time.RFC3339),
+		},
+		"input_data":  "eyJpbiI6MX0=",
+		"output_data": "eyJvdXQiOjJ9",
+		"status":      "running",
+		"duration_ms": 0,
+	})
+	require.NoError(t, err)
+
+	req := httptest.NewRequest(http.MethodPost, "/api/v1/execution/vc", bytes.NewReader(body))
+	req.Header.Set("Content-Type", "application/json")
+	rec := httptest.NewRecorder()
+	router.ServeHTTP(rec, req)
+	require.Equal(t, http.StatusOK, rec.Code, rec.Body.String())
+
+	var resp map[string]any
+	require.NoError(t, json.Unmarshal(rec.Body.Bytes(), &resp))
+	return resp
+}
+
+func requirePendingResponse(t *testing.T, resp map[string]any, execID string) {
+	t.Helper()
+	require.Equal(t, true, resp["pending"], "a run that has not ended must be marked pending")
+	require.Equal(t, "control_plane", resp["issued_by"], "the receipt is issued by the control plane")
+	for _, key := range pendingResponseExistingKeys {
+		require.Contains(t, resp, key, "existing response key %q must be kept", key)
+	}
+	require.Equal(t, "", resp["vc_id"], "nothing is signed or persisted while the run is pending")
+	require.Equal(t, execID, resp["execution_id"])
+}
+
+// TestExecutionReceipt_PendingReceipt_FromPlaceholder verifies the response the
+// real VCService builds from the control plane's record for a non-terminal run.
+func TestExecutionReceipt_PendingReceipt_FromPlaceholder(t *testing.T) {
+	gin.SetMode(gin.TestMode)
+	ls, didSvc, vcSvc, _ := setupHandlerReceiptEnv(t)
+	ctx := context.Background()
+
+	reg, err := didSvc.RegisterAgent(&types.DIDRegistrationRequest{
+		AgentNodeID: "node-pending",
+		Reasoners:   []types.ReasonerDefinition{{ID: "work"}},
+	})
+	require.NoError(t, err)
+	require.NoError(t, ls.RegisterAgent(ctx, &types.AgentNode{
+		ID:        "node-pending",
+		BaseURL:   "http://127.0.0.1:9202",
+		Reasoners: []types.ReasonerDefinition{{ID: "work"}},
+	}))
+
+	now := time.Now().UTC()
+	execID := "exec-pending-response"
+	require.NoError(t, ls.CreateExecutionRecord(ctx, &types.Execution{
+		ExecutionID:  execID,
+		RunID:        "wf-pending",
+		AgentNodeID:  "node-pending",
+		ReasonerID:   "work",
+		NodeID:       "node-pending",
+		CallerDID:    reg.IdentityPackage.AgentDID.DID,
+		Status:       types.ExecutionStatusRunning,
+		InputPayload: json.RawMessage(`{"in":1}`),
+		StartedAt:    now,
+	}))
+
+	h := NewDIDHandlers(didSvc, vcSvc)
+	h.SetExecutionStore(ls)
+
+	resp := postExecutionVC(t, h, execID, reg.IdentityPackage.AgentDID.DID, now)
+	requirePendingResponse(t, resp, execID)
+	require.Equal(t, reg.IdentityPackage.AgentDID.DID, resp["caller_did"])
+
+	// Nothing may be persisted for a pending run.
+	vcs, err := ls.ListExecutionVCs(ctx, types.VCFilters{ExecutionID: &execID})
+	require.NoError(t, err)
+	require.Empty(t, vcs)
+}
+
+// thinVCService is a VCService without the control-plane record enforcement
+// (no IsExecutionVCEnabled), so the handler answers from its own placeholder.
+type thinVCService struct{}
+
+func (thinVCService) VerifyVC(json.RawMessage) (*types.VCVerificationResponse, error) {
+	return nil, nil
+}
+func (thinVCService) GetWorkflowVCChain(string) (*types.WorkflowVCChainResponse, error) {
+	return nil, nil
+}
+func (thinVCService) CreateWorkflowVC(string, string, []string) (*types.WorkflowVC, error) {
+	return nil, nil
+}
+func (thinVCService) GenerateExecutionVC(*types.ExecutionContext, []byte, []byte, string, *string, int) (*types.ExecutionVC, error) {
+	return nil, nil
+}
+func (thinVCService) QueryExecutionVCs(*types.VCFilters) ([]types.ExecutionVC, error) {
+	return nil, nil
+}
+func (thinVCService) ListWorkflowVCs() ([]*types.WorkflowVC, error) {
+	return nil, nil
+}
+func (thinVCService) GetExecutionVCByExecutionID(string) (*types.ExecutionVC, error) {
+	return nil, nil
+}
+func (thinVCService) ListAgentTagVCs() ([]*types.AgentTagVCRecord, error) {
+	return nil, nil
+}
+
+// TestExecutionReceipt_PendingReceipt_Th
```

**File**: `control-plane/internal/server/execution_receipt_test.go` (modified, +6/-3)
```diff
@@ -538,14 +538,17 @@ func TestExecutionReceipt_IssuingFailure_CompletesWarnsAndRetries(t *testing.T)
 	require.NoError(t, json.Unmarshal(rec.Body.Bytes(), &resp))
 	require.NotEmpty(t, resp.ExecutionID)
 
-	// Wait for the first issuing failure Warn log.
+	// Wait for the first issuing failure. Attempts before the last one log
+	// at Debug (only giving up logs a Warn), so a failure the retry will
+	// overcome must leave no Warn behind.
 	deadline := time.Now().Add(2 * time.Second)
-	for !strings.Contains(logBuf.String(), `"level":"warn"`) {
+	for !strings.Contains(logBuf.String(), `"gave_up":false`) {
 		if time.Now().After(deadline) {
-			t.Fatalf("expected Warn log on receipt signing failure; logs=%s", logBuf.String())
+			t.Fatalf("expected a failure log on receipt signing failure; logs=%s", logBuf.String())
 		}
 		time.Sleep(15 * time.Millisecond)
 	}
+	require.NotContains(t, logBuf.String(), `"level":"warn"`, "a retryable issuing failure must log at Debug, not Warn")
 
 	// Restore the signing registry so the bounded retry succeeds and issues the receipt.
 	require.NoError(t, srv.didRegistry.StoreRegistry(origReg))
```

**File**: `control-plane/internal/services/execution_receipt_issuer.go` (modified, +172/-20)
```diff
@@ -21,8 +21,28 @@ const (
 	defaultReceiptIssuerSweepInterval  = 5 * time.Minute
 	defaultReceiptIssuerSweepLookback  = 7 * 24 * time.Hour
 	defaultReceiptIssuerSweepBatchSize = 500
+	// defaultReceiptIssuerStopJoinTimeout bounds the final wait for workers to
+	// exit after StopTimeout has already cancelled their context.
+	defaultReceiptIssuerStopJoinTimeout = 2 * time.Second
+	// maxReceiptSweepGivenUpIDs bounds the in-memory negative cache of
+	// execution ids that used up their attempts; the oldest are dropped first.
+	maxReceiptSweepGivenUpIDs = 10000
+	// receiptSweepGivenUpTTL is how long the sweep skips an execution id that
+	// used up its attempts. It is short on purpose: attempts can be used up by
+	// a passing outage (DID or database down for a few minutes), and those
+	// receipts must still be issued without waiting for a restart. A
+	// permanently unissuable id costs one round of attempts per TTL.
+	receiptSweepGivenUpTTL = time.Hour
 )
 
+// receiptGivenUp is one negative-cache entry: an execution id the issuer
+// stopped retrying, and when it did, so later sweeps skip it until
+// receiptSweepGivenUpTTL has passed since then.
+type receiptGivenUp struct {
+	executionID string
+	givenUpAt   time.Time
+}
+
 // executionTerminalHookRegistrar is implemented by storage backends that emit
 // callbacks whenever an execution record commits a transition to terminal status.
 type executionTerminalHookRegistrar interface {
@@ -35,18 +55,26 @@ type executionReceiptSweepStore interface {
 	ListTerminalExecutionsWithoutReceipts(ctx context.Context, since time.Time, limit int) ([]string, error)
 }
 
+// executionReceiptSweepPager is implemented by storage backends whose sweep
+// query can resume after a keyset cursor, so the issuer can page past
+// executions it has given up on instead of re-reading the newest rows.
+type executionReceiptSweepPager interface {
+	ListTerminalExecutionsWithoutReceiptsPage(ctx context.Context, since time.Time, limit int, cursor *storage.ReceiptSweepCursor) ([]string, *storage.ReceiptSweepCursor, error)
+}
+
 // ExecutionReceiptIssuerConfig tunes the asynchronous execution receipt issuer.
 type ExecutionReceiptIssuerConfig struct {
-	Workers        int
-	MaxAttempts    int
-	RetryBaseDelay time.Duration
-	RetryMaxDelay  time.Duration
-	MaxQueueSize   int
-	StopTimeout    time.Duration
-	SweepInterval  time.Duration
-	SweepLookback  time.Duration
-	SweepBatchSize int
-	DisableSweep   bool
+	Workers         int
+	MaxAttempts     int
+	RetryBaseDelay  time.Duration
+	RetryMaxDelay   time.Duration
+	MaxQueueSize    int
+	StopTimeout     time.Duration
+	StopJoinTimeout time.Duration
+	SweepInterval   time.Duration
+	SweepLookback   time.Duration
+	SweepBatchSize  int
+	DisableSweep    bool
 	// IssueFn overrides VCService.IssueExecutionReceipt when non-nil (for tests).
 	IssueFn func(ctx context.Context, executionID string) (*types.ExecutionVC, error)
 }
@@ -69,6 +97,7 @@ type ExecutionReceiptIssuer struct {
 	retryMaxDelay  time.Duration
 	maxQueueSize   int
 	stopTimeout    time.Duration
+	stopJoinWait   time.Duration
 	sweepInterval  time.Duration
 	sweepLookback  time.Duration
 	sweepBatchSize int
@@ -82,6 +111,14 @@ type ExecutionReceiptIssuer struct {
 	queue       []receiptTask
 	pending     map[string]struct{}
 	retryTimers map[string]*time.Timer
+	// givenUp is the bounded negative cache of execution ids that used up
+	// their attempts (oldest first); givenUpAt indexes it by id. Sweeps skip
+	// these ids until receiptSweepGivenUpTTL has passed since they were given up.
+	givenUp   []receiptGivenUp
+	givenUpAt map[string]time.Time
+	// sweepCursor is the keyset position of the last row the previous sweep
+	// page returned; nil means the next sweep starts from the newest row.
+	sweepCursor *storage.ReceiptSweepCursor
 	wakeCh      chan struct{}
 	drainCh     chan struct{}
 	unregister  func()
@@ -119,6 +156,10 @@ func NewExecutionReceiptIssuer(vcService *VCService, store storage.StorageProvid
 	if stopTimeout <= 0 {
 		stopTimeout = defaultReceiptIssuerStopTimeout
 	}
+	stopJoinWait := cfg.StopJoinTimeout
+	if stopJoinWait <= 0 {
+		stopJoinWait = defaultReceiptIssuerStopJoinTimeout
+	}
 	sweepInterval := cfg.SweepInterval
 	if sweepInterval <= 0 {
 		sweepInterval = defaultReceiptIssuerSweepInterval
@@ -145,13 +186,15 @@ func NewExecutionReceiptIssuer(vcService *VCService, store storage.StorageProvid
 		retryMaxDelay:  retryMax,
 		maxQueueSize:   maxQueue,
 		stopTimeout:    stopTimeout,
+		stopJoinWait:   stopJoinWait,
 		sweepInterval:  sweepInterval,
 		sweepLookback:  sweepLookback,
 		sweepBatchSize: sweepBatchSize,
 		disableSweep:   cfg.DisableSweep,
 		issueFn:        issueFn,
 		pending:        make(map[string]struct{}),
 		retryTimers:    make(map[string]*time.Timer),
+		givenUpAt:      make(map[string]time.Time),
 		wakeCh:         make(chan struct{}, 1),
 	}
 }
@@ -260,8 +303,10 @@ func (i *ExecutionReceiptIssuer) enqueue(executionID string) bool {
```

**File**: `control-plane/internal/services/execution_receipt_service_test.go` (modified, +4/-1)
```diff
@@ -306,8 +306,11 @@ func TestExecutionReceipt_Issuer_RetryWarnAndLifecycle(t *testing.T) {
 		}
 
 		require.GreaterOrEqual(t, attempts.Load(), int32(2))
-		require.Contains(t, logBuf.String(), `"level":"warn"`)
+		// Attempts before the last log at Debug (only giving up logs a Warn),
+		// so a transient error that the retry overcomes leaves no Warn behind.
+		require.Contains(t, logBuf.String(), `"level":"debug"`)
 		require.Contains(t, logBuf.String(), "simulated signing error")
+		require.NotContains(t, logBuf.String(), `"level":"warn"`)
 
 		issuer.Stop()
 		issuer.Stop() // idempotent Stop
```

**File**: `control-plane/internal/services/execution_receipt_sweep_test.go` (added, +267/-0)
```diff
@@ -0,0 +1,267 @@
+package services
+
+import (
+	"context"
+	"errors"
+	"fmt"
+	"strings"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/Agent-Field/agentfield/control-plane/internal/logger"
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
+	"github.com/rs/zerolog"
+	"github.com/stretchr/testify/require"
+)
+
+// TestReceiptSweepStarvation covers the review's L2 probe: the newest 500
+// terminal executions belong to an agent whose receipts can never be issued
+// (a quarantined identity makes EnsureAgentDID fail on every attempt), while
+// older executions of a healthy agent sit behind them. Before the cursor and
+// the negative cache every sweep re-enqueued the same newest 500 ids, the
+// healthy ones never got a receipt, and each attempt logged a Warn.
+func TestReceiptSweepStarvation(t *testing.T) {
+	vcService, _, provider, ctx := setupVCTestEnvironment(t)
+
+	const (
+		failingCount  = 600
+		healthyCount  = 5
+		sweepBatch    = 100
+		maxAttempts   = 3
+		sweepInterval = 40 * time.Millisecond
+	)
+	quarantinedAgent := "node-sweep-quarantined"
+	healthyAgent := "node-sweep-healthy"
+	require.NoError(t, provider.RegisterAgent(ctx, &types.AgentNode{
+		ID:        healthyAgent,
+		BaseURL:   "http://127.0.0.1:9413",
+		Reasoners: []types.ReasonerDefinition{{ID: "work"}},
+	}))
+
+	// Newest: failing executions. Oldest: healthy ones the sweep must still reach.
+	now := time.Now().UTC()
+	for n := 0; n < failingCount; n++ {
+		at := now.Add(-time.Duration(n) * time.Millisecond)
+		require.NoError(t, provider.CreateExecutionRecord(ctx, &types.Execution{
+			ExecutionID: fmt.Sprintf("exec-fail-%04d", n),
+			RunID:       "wf-sweep-starve",
+			AgentNodeID: quarantinedAgent,
+			ReasonerID:  "work",
+			NodeID:      quarantinedAgent,
+			Status:      types.ExecutionStatusSucceeded,
+			StartedAt:   at,
+			CompletedAt: &at,
+		}))
+	}
+	for n := 0; n < healthyCount; n++ {
+		at := now.Add(-time.Hour - time.Duration(n)*time.Millisecond)
+		require.NoError(t, provider.CreateExecutionRecord(ctx, &types.Execution{
+			ExecutionID: fmt.Sprintf("exec-healthy-%d", n),
+			RunID:       "wf-sweep-starve",
+			AgentNodeID: healthyAgent,
+			ReasonerID:  "work",
+			NodeID:      healthyAgent,
+			Status:      types.ExecutionStatusSucceeded,
+			StartedAt:   at,
+			CompletedAt: &at,
+		}))
+	}
+
+	logBuf := &syncSafeBuffer{}
+	prevLogger := logger.Logger
+	logger.Logger = zerolog.New(logBuf)
+	defer func() { logger.Logger = prevLogger }()
+
+	// The quarantined agent fails every time, as EnsureAgentDID does for a
+	// quarantined identity; the healthy agent issues through the real service.
+	var failingAttempts atomic.Int64
+	var (
+		mu                 sync.Mutex
+		attemptsPerID      = map[string]int{}
+		firstHealthyIssued = make(chan struct{})
+	)
+	var healthyOnce sync.Once
+	issueFn := func(issueCtx context.Context, execID string) (*types.ExecutionVC, error) {
+		mu.Lock()
+		attemptsPerID[execID]++
+		mu.Unlock()
+		if strings.HasPrefix(execID, "exec-fail-") {
+			failingAttempts.Add(1)
+			return nil, errors.New("ensure agent DID: refusing to issue keys for quarantined identity")
+		}
+		vc, err := vcService.IssueExecutionReceipt(issueCtx, execID)
+		if err == nil {
+			healthyOnce.Do(func() { close(firstHealthyIssued) })
+		}
+		return vc, err
+	}
+
+	issuer := NewExecutionReceiptIssuer(vcService, provider, ExecutionReceiptIssuerConfig{
+		Workers:        2,
+		MaxAttempts:    maxAttempts,
+		RetryBaseDelay: 2 * time.Millisecond,
+		RetryMaxDelay:  5 * time.Millisecond,
+		SweepInterval:  sweepInterval,
+		SweepBatchSize: sweepBatch,
+		StopTimeout:    time.Second,
+		IssueFn:        issueFn,
+	})
+	issuer.Start(ctx)
+	defer issuer.Stop()
+
+	// The five healthy executions must receive receipts within a few sweeps.
+	deadline := time.Now().Add(6 * time.Second)
+	for {
+		allPresent := true
+		for n := 0; n < healthyCount; n++ {
+			id := fmt.Sprintf("exec-healthy-%d", n)
+			vcs, err := provider.ListExecutionVCs(ctx, types.VCFilters{ExecutionID: &id})
+			require.NoError(t, err)
+			if len(vcs) == 0 {
+				allPresent = false
+				break
+			}
+		}
+		if allPresent {
+			break
+		}
+		if time.Now().After(deadline) {
+			t.Fatalf("healthy executions starved: receipts missing after %s", time.Since(deadline.Add(-6*time.Second)))
+		}
+		time.Sleep(20 * time.Millisecond)
+	}
+	// Let the sweep wrap several times. Before the negative cache every wrap
+	// re-enqueued the newest failing ids (the cursor comes back to the top),
+	// so attempts kept growing with each sweep.
+	attemptsAtSuccess := failingAttempts.Load()
+	time.Sleep(1500 * time.Millisecond)
+	issuer.Stop()
+
+	// Every failing id is attempted at most maxAttempts times in total, so
+	// the count stays flat once the cursor wraps and nothing is re-attempted
+	// after it was given up.
+	total := failingAttempts.Load()
+	require.Equal(t, attemptsAtSuccess, total, "failing executions were re-attempted by later sweeps after exha
```

**File**: `control-plane/internal/services/legacy_duplicate_receipt_lookup_test.go` (added, +151/-0)
```diff
@@ -0,0 +1,151 @@
+package services
+
+import (
+	"context"
+	"database/sql"
+	"path/filepath"
+	"testing"
+	"time"
+
+	"github.com/Agent-Field/agentfield/control-plane/internal/config"
+	"github.com/Agent-Field/agentfield/control-plane/internal/storage"
+	"github.com/Agent-Field/agentfield/control-plane/pkg/types"
+
+	"github.com/stretchr/testify/require"
+)
+
+// TestLegacyDuplicateReceiptLookupReturnsIndexedRow covers .review/LOWS.md L4:
+// the existing-receipt lookup behind GenerateExecutionVC's existing-receipt
+// fast path and IssueExecutionReceipt must return the row that holds the
+// unique index slot (legacy_duplicate = FALSE), never a legacy_duplicate = TRUE
+// row, even when the legacy duplicate is the newer row.
+func TestLegacyDuplicateReceiptLookupReturnsIndexedRow(t *testing.T) {
+	stateDir := t.TempDir()
+	dbPath := filepath.Join(stateDir, "agentfield.db")
+	provider := openLegacyDuplicateLookupStorage(t, stateDir)
+	t.Cleanup(func() { _ = provider.Close(context.Background()) })
+
+	ctx := context.Background()
+	didService := openLegacyDuplicateLookupDIDService(t, provider, stateDir)
+	vcService := NewVCService(didService.config, didService, provider)
+
+	nodeID := "legacy-dup-node"
+	register(t, didService, nodeID, []string{"reason"}, nil)
+
+	execID := "exec-legacy-dup-1"
+	completedAt := time.Now().UTC()
+	require.NoError(t, provider.CreateExecutionRecord(ctx, &types.Execution{
+		ExecutionID:   execID,
+		AgentNodeID:   nodeID,
+		ReasonerID:    "reason",
+		Status:        types.ExecutionStatusSucceeded,
+		InputPayload:  []byte(`{"a":1}`),
+		ResultPayload: []byte(`{"b":2}`),
+		CompletedAt:   &completedAt,
+	}))
+
+	// Normal receipt: issued by the control plane, holds the unique index slot.
+	normal, err := vcService.IssueExecutionReceipt(ctx, execID)
+	require.NoError(t, err)
+	require.NotNil(t, normal)
+	require.NotEmpty(t, normal.VCID)
+
+	// A later legacy duplicate for the same execution. The partial unique index
+	// (execution_id, kind) WHERE legacy_duplicate = FALSE lets it exist, and
+	// its later created_at makes it the first row under ORDER BY created_at DESC.
+	insertLegacyDuplicateReceiptRow(t, dbPath, normal, completedAt.Add(time.Hour))
+
+	// Direct lookup.
+	got, err := vcService.vcStorage.GetExecutionReceiptByExecutionID(execID)
+	require.NoError(t, err)
+	require.NotNil(t, got, "expected the normal receipt to be found")
+	require.Equal(t, normal.VCID, got.VCID, "lookup must return the indexed row, not the legacy duplicate")
+
+	// IssueExecutionReceipt must reuse the indexed row rather than re-issue.
+	again, err := vcService.IssueExecutionReceipt(ctx, execID)
+	require.NoError(t, err)
+	require.NotNil(t, again)
+	require.Equal(t, normal.VCID, again.VCID, "IssueExecutionReceipt must return the indexed row, not the legacy duplicate")
+
+	// GenerateExecutionVC's existing-receipt fast path must surface the same row.
+	regenerated, err := vcService.GenerateExecutionVC(&types.ExecutionContext{
+		ExecutionID:  execID,
+		WorkflowID:   normal.WorkflowID,
+		SessionID:    normal.SessionID,
+		AgentNodeDID: nodeID,
+	}, []byte(`{"a":1}`), []byte(`{"b":2}`), types.ExecutionStatusSucceeded, nil, 45)
+	require.NoError(t, err)
+	require.NotNil(t, regenerated)
+	require.Equal(t, normal.VCID, regenerated.VCID, "GenerateExecutionVC fast path must return the indexed row, not the legacy duplicate")
+
+	// The duplicate is still listed by the unfiltered list: only the receipt
+	// lookup skips it.
+	vcs, err := vcService.QueryExecutionVCs(&types.VCFilters{ExecutionID: &execID})
+	require.NoError(t, err)
+	require.Len(t, vcs, 2, "ListExecutionVCs must still list every row")
+}
+
+func openLegacyDuplicateLookupStorage(t *testing.T, dir string) storage.StorageProvider {
+	t.Helper()
+	cfg := storage.StorageConfig{
+		Mode: "local",
+		Local: storage.LocalStorageConfig{
+			DatabasePath: filepath.Join(dir, "agentfield.db"),
+			KVStorePath:  filepath.Join(dir, "agentfield.bolt"),
+		},
+	}
+	provider := storage.NewLocalStorage(storage.LocalStorageConfig{})
+	if err := provider.Initialize(context.Background(), cfg); err != nil {
+		t.Fatalf("initialize storage: %v", err)
+	}
+	return provider
+}
+
+func openLegacyDuplicateLookupDIDService(t *testing.T, provider storage.StorageProvider, stateDir string) *DIDService {
+	t.Helper()
+	registry := NewDIDRegistryWithStorage(provider)
+	if err := registry.Initialize(); err != nil {
+		t.Fatalf("initialize registry: %v", err)
+	}
+	keyDir := filepath.Join(stateDir, "keys")
+	ks, err := NewKeystoreService(&config.KeystoreConfig{Path: keyDir, Type: "local"})
+	if err != nil {
+		t.Fatalf("initialize keystore: %v", err)
+	}
+	cfg := &config.DIDConfig{
+		Enabled:  true,
+		Keystore: config.KeystoreConfig{Path: keyDir, Type: "local"},
+		VCRequirements: config.VCRequirements{
+			RequireVCForExecution: true,
+			PersistExecutionVC:    true,
+			HashSensitiveData:     true,
+		},
+	}
+	service := NewDIDService(cfg, ks, registry)
+	if err := servi
```

#### Recent Merged Pull Requests:
- **PR #1338** (2026-12-17): docs: older exports with mixed signers and the server-side check (@AbirAbbas)
- **PR #1337** (2026-12-17): factory rules: test and prove a documentation-only change by checking its claims (@AbirAbbas)
- **PR #1334** (2026-12-17): examples/go_agent_nodes: go test ./... passes on main again (@AbirAbbas)
- **PR #1333** (2026-12-17): The control plane signs every run receipt, and verification reports whether the signer is trusted (@AbirAbbas)
- **PR #1331** (2026-12-17): Factory rules: the testability check is the manager's to pass (@AbirAbbas)
- **PR #1330** (2026-12-17): Webhook events keep their time below the second (@AbirAbbas)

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

## X. Receipt issuer follow-ups: one index build across replicas, a resumable sweep, l

**RULE**:
When implementing operations in `control-plane/internal/handlers/approval_hold_round2_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Agent-Field/agentfield. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b0e5dd61`: Receipt issuer follow-ups: one index build across replicas, a resumable sweep, legacy duplicates skipped, pending receipts say so. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `control-plane/internal/handlers/approval_hold_round2_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	// Subscribe first: the global completion worker publishes the terminal event
	// (through the package-level logger) after the status write, so waiting for
	// the event joins that worker before this test returns and a later test
	// swaps the logger.
	eventsCh := events.GlobalExecutionEventBus.Subscribe("h3-abandoned-releasing")
	defer events.GlobalExecutionEventBus.Unsubscribe("h3-abandoned-releasing")
	timeout := time.After(5 * time.Second)
	for done := false; !done; {
		select {
		case ev := <-eventsCh:
			done = ev.ExecutionID == resp.ExecutionID && ev.Status == string(types.ExecutionStatusSucceeded)
		case <-timeout:
			t.Fatalf("terminal event for %s was not published", resp.ExecutionID)
		}
	}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b0e5dd61` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
