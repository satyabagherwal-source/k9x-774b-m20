# Domain G — Architecture Intelligence: Architecture Intelligence: skyhook-io-radar-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "skyhook-io-radar-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T08:00:06.671Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-skyhook-io-radar-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [skyhook-io-radar-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T08:00:06.671Z`  
> **Learning ID**: `LEARN-EVO-skyhook-io-radar-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), B (Product Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from skyhook-io-radar-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/skyhook-io-radar-learnings.md`  
> **Source**: github ([https://github.com/skyhook-io/radar](https://github.com/skyhook-io/radar))  
> **Source Version**: `eff18210`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T07:59:56.339Z  
> **Learning ID**: `learn-github-skyhook-io-radar`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): skyhook-io/radar

> **Canonical Artifact**: `07_PROJECT_LEARNING/skyhook-io-radar-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/skyhook-io/radar](https://github.com/skyhook-io/radar))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T07:59:56.331Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `skyhook-io/radar`
- **Description**: The missing open-source Kubernetes UI with a built-in MCP server for AI agents. See what's broken, why, and what changed. Issues, Topology, event timeline, Helm, GitOps, live service traffic, and cluster audits - all in one Go binary.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: package.json, go.mod, README.md, Dockerfile
- **Stars / Engagement**: 4551 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.design-sync/previews/EmptyState.tsx`
```
import { EmptyState } from '@skyhook-io/k8s-ui'
import { CircleCheck, Funnel, Plug } from 'lucide-react'
import type { CSSProperties } from 'react'

const panel: CSSProperties = { width: 420, maxWidth: '100%' }
const stack: CSSProperties = { display: 'flex', flexDirection: 'column', gap: 10, width: 460, maxWidth: '100%' }

export function HealthyCard() {
  return (
    <div style={panel}>
      <EmptyState
        tone="healthy"
        icon={CircleCheck}
        headline="All checks passing"
        body="No audit findings across 42 workloads in prod-cluster-us-east1."
      />
    </div>
  )
}

export function FilteredCard() {
  return (
    <div style={panel}>
      <EmptyState
        tone="filtered"
        icon={Funnel}
        headline="No resources match the current filters"
        body="Try widening the namespace scope or clearing the “Warning” severity filter."
      />
    </div>
  )
}

export function NeutralWithAction() {
  return (
    <div style={panel}>
      <EmptyState
        tone="neutral"
        icon={Plug}
        headline="No clusters connected yet"
        body="Connect a kubeconfig context to start exploring your cluster topology."
        action={
          <button type="button" className="btn-brand" style={{ padding: '6px 14px', fontSize: 13, fontWeight: 500 }}>
            Connect cluster
          </button>
        }
      />
    </div>
  )
}

export function InlineVariants() {
  return (
    <div style={stack}>
      <EmptyState variant="inline" tone="healthy" icon={CircleCheck} headline="0 failing pods" body="all Running" />
      <EmptyState variant="inline" tone="filtered" icon={Funnel} headline="No events in the last 15m" />
    </div>
  )
}

```

### Core Architecture Module: `cmd/desktop/state_file.go`
```
package main

import (
	"errors"
	"os"
	"path/filepath"
)

// desktopStatePath is where Desktop keeps a small value of its own between
// launches. Empty when the home folder is unknown.
func desktopStatePath(name string) string {
	home, err := os.UserHomeDir()
	if err != nil {
		return ""
	}
	return filepath.Join(home, ".radar", name)
}

// writeDesktopState replaces the file in one step, so a quit or crash midway
// leaves the previous value.
func writeDesktopState(path, text string) error {
	if path == "" {
		return errors.New("home folder unknown")
	}
	dir := filepath.Dir(path)
	if err := os.MkdirAll(dir, 0o755); err != nil {
		return err
	}
	tmp, err := os.CreateTemp(dir, filepath.Base(path)+".*.tmp")
	if err != nil {
		return err
	}
	defer os.Remove(tmp.Name())
	_, werr := tmp.WriteString(text + "\n")
	cerr := tmp.Close()
	if err := errors.Join(werr, cerr); err != nil {
		return err
	}
	return os.Rename(tmp.Name(), path)
}

```

### Core Architecture Module: `internal/diagnosecli/render.go`
```
package diagnosecli

import (
	"encoding/json"
	"fmt"
	"os"
	"regexp"
	"sort"
	"strings"
	"sync"
	"time"

	"github.com/skyhook-io/radar/internal/ai"
	"github.com/skyhook-io/radar/internal/cliui"
)

const (
	cReset = cliui.Reset
	cDim   = cliui.Dim
	cBold  = cliui.Bold
	cGreen = cliui.Green
	cRed   = cliui.Red
	cAmber = cliui.Amber
	cCyan  = cliui.Cyan

	// clearLine returns the cursor to column 0 and erases the spinner line.
	clearLine = "\r\x1b[K"
)

// renderer writes the live transcript + conclusion to the terminal. In --json mode
// everything human goes to stderr so stdout stays a clean JSON document.
// A single mutex serializes event writes with the spinner goroutine: the model
// goes quiet for long stretches (its own thinking + slow tools), and without a
// live indicator a silent terminal reads as a hang.
type renderer struct {
	w     *os.File
	color bool

	mu          sync.Mutex
	inThinking  bool
	spinnerOn   bool      // spinner line currently drawn (must be erased before real output)
	lastEvent   time.Time // last real output, for the quiet-gap threshold
	activeTool  string    // tool currently running (the spinner speaks its activity verb)
	sawAnything bool      // false until the agent's first output ("starting investigation…")
	watchURL    string
	stopSpin    chan struct{}
	spinStopped bool
}

func newRenderer(jsonMode bool) *renderer {
	w := os.Stdout
	if jsonMode {
		w = os.Stderr
	}
	return &renderer{
		w:         w,
		color:     cliui.ColorEnabled(w),
		lastEvent: time.Now(),
		stopSpin:  make(chan struct{}),
	}
}

var spinnerFrames = []string{"⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"}

// startSpinner shows a live activity line ("⠙ reading logs… 12s") after a
// second of silence — only on a real terminal (it repaints its own line), and
// never mid-thinking-line.
func (r *renderer) startSpinner() {
	if !r.color {
		return
	}
	go func() {
		t := time.NewTicker(120 * time.Millisecond)
		defer t.Stop()
		frame := 0
		for {
			select {
			case <-r.stopSpin:
				return
			case <-t.C:
			}
			r.mu.Lock()
			quiet := time.Since(r.lastEvent)
			if quiet > time.Second && !r.inThinking {
				fmt.Fprintf(r.w, "%s%s%s %s %ds%s",
					clearLine, cAmber+spinnerFrames[frame%len(spinnerFrames)]+cReset,
					cDim, r.activityVerbLocked(), int(quiet.Seconds()), cReset)
				r.spinnerOn = true
				frame++
			}
			r.mu.Unlock()
		}
	}()
}

func (r *renderer) stopSpinner() {
	r.mu.Lock()
	defer r.mu.Unlock()
	if r.spinStopped {
		return
	}
	r.spinStopped = true
	close(r.stopSpin)
	r.clearSpinnerLocked()
}

// clearSpinnerLocked erases the spinner line before real output. Caller holds r.mu.
func (r *renderer) clearSpinnerLocked() {
	if r.spinnerOn {
		fmt.Fprint(r.w, clearLine)
		r.spinnerOn = false
	}
	r.lastEvent = time.Now()
	r.sawAnything = true
}

// activityVerbLocked mirrors the web panel's live status vocabulary: the wait
// names what the agent is actually doing, not a generic "thinking". Caller
// holds r.mu.
func (r *renderer) activityVerbLocked() string {
	if t := strings.ToLower(r.activeTool); t != "" {
		switch {
		case strings.Contains(t, "log"):
			return "reading logs…"
		case strings.Contains(t, "event"):
			return "checking recent events…"
		case strings.Contains(t, "prometheus") || strings.Contains(t, "metric") || strings.Contains(t, "top"):
			return "checking metrics…"
		case strings.Contains(t, "topology") || strings.Contains(t, "neighborhood") || strings.Contains(t, "graph"):
			return "tracing dependencies…"
		case strings.Contains(t, "list") || strings.Contains(t, "search"):
			return "scanning related resources…"
		case strings.Contains(t, "diagnose"):
			return "collecting evidence…"
		case strings.Contains(t, "resource") || strings.Contains(t, "describe"):
			return "inspecting the resource…"
		}
		return prettyTool(r.activeTool) + "…"
	}
	if !r.sawAnything {
		return "starting investigation…"
	}
	return "thinking…"
}

// toolStarted records the running tool so the spinner narrates it.
func (r *renderer) toolStarted(tool string) {
	r.mu.Lock()
	if tool != "" {
		r.activeTool = tool
	}
	r.mu.Unlock()
}

func (r *renderer) header(run runSummary, base string) {
	r.watchURL = fmt.Sprintf("%s/?ai-run=%s", base, run.ID)
	target := run.Kind
	if run.Group != "" {
		target += "." + run.Group
	}
	target += " "
	if run.Namespace != "" {
		target += run.Namespace + "/"
	}
	target += run.Name
	fmt.Fprintf(r.w, "%s %s\n", r.c(cBold, "◉ Investigating"), r.c(cBold, r.c(cCyan, target)))
	fmt.Fprintf(r.w, "%s\n", r.c(cDim, fmt.Sprintf("%s · via %s · watch: %s", run.ID, ai.AgentLabel(run.Agent), r.watchURL)))
	// Radar's read at start — the concrete issue rows the server captured, shown
	// before the agent produces anything (its boot is the longest silent gap).
	if h := run.Health; h != nil {
		for _, line := range h.Issues {
			sev := r.c(cRed, "●")
			if line.Severity != "critical" {
				sev = r.c(cAmber, "●")
			}
			fmt.Fprintf(r.w, "%s %s — %s\n", sev, r.c(cBold, line.Reason), line.Message)
		}
		if extra := h.IssueCount - len(h.Issues); extra > 0 {
			fmt.Fprintf(r.w, "%s\n", r.c(cDim, fmt.Sprintf("  +%d more active issues", extra)))
		}
		for _, f := range h.AuditFindings {
			fmt.Fprintf(r.w, "%s\n", r.c(cDim, fmt.Sprintf("  audit: %s — %s", f.Reason, f.Message)))
		}
	}
	if run.ManagedBy != "" {
		fmt.Fprintf(r.w, "%s\n", r.c(cDim, "  managed by "+run.ManagedBy))
	}
	fmt.Fprintln(r.w)
}

func (r *renderer) c(code, s string) string {
	if !r.color {
		return s
	}
	return code + s + cReset
}

// thinking streams the agent's interleaved reasoning, dimmed.
func (r *renderer) thinking(token string) {
	if token == "" {
		return
	}
	r.mu.Lock()
	defer r.mu.Unlock()
	r.clearSpinnerLocked()
	if r.color {
		fmt.Fprint(r.w, cDim+token+cReset)
	} else {
		fmt.Fprint(r.w, token)
	}
	r.inThinking = !strings.HasSuffix(token, "\n")
}

// breakThinkingLocked ends a partial reasoning line. Caller holds r.mu.
func (r *renderer) breakThinkingLocked() {
	if r.inThinking {
		fmt.Fprintln(r.w)
		r.inThinking = false
	}
}

// step prints one completed tool call: "  ✓ get resource kind=node name=… 44ms".
func (r *renderer) step(s stepInfo) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.clearSpinnerLocked()
	r.breakThinkingLocked()
	if s.Tool == r.activeTool {
		r.activeTool = ""
	}
	line := "  " + r.c(cGreen, "✓") + " " + prettyTool(s.Tool)
	if args := prettyArgs(s.Summary); args != "" {
		line += " " + r.c(cDim, args)
	}
	if s.Ms != nil {
		line += r.c(cDim, fmt.Sprintf("  %dms", *s.Ms))
	}
	fmt.Fprintln(r.w, line)
}

func prettyTool(tool string) string {
	return strings.ReplaceAll(tool, "_", " ")
}

// prettyArgs renders a tool's JSON input as terse k=v pairs — raw braces and
// quotes read as noise at a glance. Identity keys lead (kind, namespace, name),
// the rest follow sorted; anything non-JSON falls back to a compacted string.
func prettyArgs(raw string) string {
	raw = strings.TrimSpace(raw)
	if raw == "" {
		return ""
	}
	var m map[string]any
	if err := json.Unmarshal([]byte(raw), &m); err != nil || len(m) == 0 {
		return compact(raw, 80)
	}
	lead := []string{"kind", "namespace", "name"}
	parts := make([]string, 0, len(m))
	seen := map[string]bool{}
	for _, k := range lead {
		if v, ok := m[k]; ok {
			parts = append(parts, fmt.Sprintf("%s=%v", k, v))
			seen[k] = true
		}
	}
	rest := make([]string, 0, len(m))
	for k := range m {
		if !seen[k] {
			rest = append(rest, k)
		}
	}
	sort.Strings(rest)
	for _, k := range rest {
		parts = append(parts, fmt.Sprintf("%s=%v", k, m[k]))
	}
	return compact(strings.Join(parts, " "), 90)
}

func compact(s string, max int) string {
	s = strings.Join(strings.Fields(s), " ")
	if len(s) > max {
		return s[:max-1] + "…"
	}
	return s
}

func (r *renderer) errorLine(msg string) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.clearSpinnerLocked()
	r.breakThinkingLocked()
	fmt.Fprintf(r.w, "\n%s %s\n", r.c(cRed, "✗"), msg)
}

func (r *renderer) conclusion(d diagnosis) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.clearSpinnerLocked()
	r.breakThinkingLocked()
	fmt.Fprintln(r.w)
	switch {
	case d.Healthy && d.RootCause == "":
		fmt.Fprintf(r.w, "%s\n", r.c(cGreen, r.c(cBold, "✔ No problems found")))
		if d.Report != "" {
			fmt.Fprintln(r.w, r.md(d.Report))
		}
	case d.Inconclusive && d.RootCause == "":
		fmt.Fprintf(r.w, "%s\n", r.c(cAmber, r.c(cBold, "? Couldn't determine")))
		if d.Report != "" {
			fmt.Fprintln(r.w, r.md(d.Report))
		}
	case d.RootCause != "":
		conf := ""
		if d.Confidence != nil {
			label := confidenceLabel(*d.Confidence)
			col := cGreen
			switch label {
			case "medium":
				col = cAmber
			case "low":
				col = cRed
			}
			conf = r.c(cDim, " · confidence ") + r.c(col, label)
		}
		fmt.Fprintf(r.w, "%s%s\n", r.c(cAmber, r.c(cBold, "▲ Root cause")), conf)
		fmt.Fprintln(r.w, r.md(d.RootCause))
		if len(d.Remediation) > 0 {
			fmt.Fprintf(r.w, "\n%s\n", r.c(cBold, "Remediation"))
			for i, step := range d.Remediation {
				marker := fmt.Sprintf("  %s", r.c(cDim, fmt.Sprintf("%d.", i+1)))
				if d.RecommendedIndex != nil && *d.RecommendedIndex == i+1 {
					marker = "  " + r.c(cGreen, fmt.Sprintf("★%d.", i+1))
				}
				fmt.Fprintf(r.w, "%s %s\n", marker, r.md(step))
			}
			if d.RecommendedIndex != nil && d.RecommendedReason != "" {
				fmt.Fprintf(r.w, "  %s\n", r.c(cDim, "★ recommended — "+d.RecommendedReason))
			}
		}
	default:
		// No structured conclusion — show whatever the agent said.
		if d.Report != "" {
			fmt.Fprintln(r.w, r.md(d.Report))
		} else {
			fmt.Fprintln(r.w, "The investigation finished without a clear conclusion.")
		}
	}
	footer := "AI-generated — review before applying. Continue in the Radar UI or your own agent."
	if r.watchURL != "" {
		footer = "AI-generated — review before applying. Continue in Radar: " + r.watchURL + " — or in your own agent."
	}
	fmt.Fprintf(r.w, "\n%s\n", r.c(cDim, footer))
}

func confidenceLabel(c float64) string {
	switch {
	case c >= 0.8:
		return "high"
	case c >= 0.5:
		return "medium"
	}
	return "low"
}

var (
	mdBo
```

### Core Architecture Module: `internal/helm/hook_evidence.go`
```
package helm

import (
	"bytes"
	"context"
	"fmt"
	"io"
	"sort"
	"strings"
	"time"

	"github.com/skyhook-io/radar/internal/podlogs"
	aicontext "github.com/skyhook-io/radar/pkg/ai/context"
	"github.com/skyhook-io/radar/pkg/k8score"
	batchv1 "k8s.io/api/batch/v1"
	corev1 "k8s.io/api/core/v1"
	apierrors "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/labels"
	"k8s.io/client-go/kubernetes"
)

const (
	maxHookEvidencePods       = 2
	maxHookEvidenceEvents     = 6
	maxHookEvidenceContainers = 3
	maxHookEvidenceLogs       = 4
	hookLogTailLines          = 80
	hookLogReadLimitBytes     = 128 * 1024
	hookLogTimeout            = 4 * time.Second
)

type hookObjectRef struct {
	kind string
	name string
}

// EnrichHookDiagnosticsWithClusterEvidence attaches live Job/Pod/Event/log clues
// for failed or running Helm hooks. It uses the caller's Kubernetes client so
// auth-enabled deployments keep Kubernetes RBAC as the source of truth.
func EnrichHookDiagnosticsWithClusterEvidence(ctx context.Context, detail *HelmReleaseDetail, client kubernetes.Interface) {
	if detail == nil || len(detail.HookDiagnostics) == 0 {
		return
	}
	if client == nil {
		for i := range detail.HookDiagnostics {
			diag := &detail.HookDiagnostics[i]
			diag.EvidenceUnavailable = true
			diag.EvidenceUnavailableReason = "Radar could not read live hook evidence because no Kubernetes client was available for this request."
		}
		return
	}

	hooks := make(map[string]HelmHook, len(detail.Hooks)*2)
	for _, hook := range detail.Hooks {
		hooks[hookDiagnosticKey(hook.Namespace, hook.Kind, hook.Name)] = hook
		hooks[hookDiagnosticKey("", hook.Kind, hook.Name)] = hook
	}

	for i := range detail.HookDiagnostics {
		diag := &detail.HookDiagnostics[i]
		namespace := diag.Namespace
		if namespace == "" {
			namespace = detail.Namespace
		}
		hook, ok := hooks[hookDiagnosticKey(namespace, diag.Kind, diag.Name)]
		if !ok {
			hook = hooks[hookDiagnosticKey("", diag.Kind, diag.Name)]
		}
		if hook.Name == "" {
			hook = HelmHook{
				Name:      diag.Name,
				Namespace: namespace,
				Kind:      diag.Kind,
				Events:    diag.Events,
				Status:    diag.Phase,
			}
		}
		if hook.Namespace == "" {
			hook.Namespace = namespace
		}

		evidence := collectHookEvidence(ctx, client, hook)
		if evidence.hasData() {
			diag.Evidence = &evidence
		}
		if evidence.hasLiveEvidence() {
			diag.EvidenceUnavailable = false
			diag.EvidenceUnavailableReason = ""
			continue
		}
		if hasPrimaryHookEvidenceError(evidence.Errors) {
			diag.EvidenceUnavailable = true
			diag.EvidenceUnavailableReason = "Radar could not read live hook evidence with the current Kubernetes identity."
			continue
		}
		if diag.EvidenceUnavailable {
			continue
		}
		diag.EvidenceUnavailable = true
		diag.EvidenceUnavailableReason = "No live Job/Pod evidence found for this hook; it may have been deleted by a hook policy, TTL controller, or garbage collection."
	}
}

func hookDiagnosticKey(namespace, kind, name string) string {
	return namespace + "/" + strings.ToLower(kind) + "/" + name
}

func collectHookEvidence(ctx context.Context, client kubernetes.Interface, hook HelmHook) HookEvidence {
	namespace := hook.Namespace
	evidence := HookEvidence{}
	refs := []hookObjectRef{{kind: hook.Kind, name: hook.Name}}
	var pods []*corev1.Pod

	switch strings.ToLower(hook.Kind) {
	case "job":
		job, err := client.BatchV1().Jobs(namespace).Get(ctx, hook.Name, metav1.GetOptions{})
		if err == nil {
			evidence.Jobs = append(evidence.Jobs, hookJobEvidence(job))
			refs = append(refs, hookObjectRef{kind: "Job", name: job.Name})
		} else if !apierrors.IsNotFound(err) {
			evidence.Errors = append(evidence.Errors, "job: "+compactHookEvidenceError(err))
		}
		jobPods, errs := listHookPodsForJob(ctx, client, namespace, hook.Name)
		pods = append(pods, jobPods...)
		evidence.Errors = append(evidence.Errors, errs...)
	case "pod":
		pod, err := client.CoreV1().Pods(namespace).Get(ctx, hook.Name, metav1.GetOptions{})
		if err == nil {
			pods = append(pods, pod)
		} else if !apierrors.IsNotFound(err) {
			evidence.Errors = append(evidence.Errors, "pod: "+compactHookEvidenceError(err))
		}
	}

	pods = dedupeAndSortPods(pods)
	for _, pod := range pods {
		evidence.Pods = append(evidence.Pods, hookPodEvidence(pod))
		refs = append(refs, hookObjectRef{kind: "Pod", name: pod.Name})
	}

	events, eventErr := listHookEvents(ctx, client, namespace, refs)
	evidence.Events = events
	if eventErr != "" {
		evidence.Errors = append(evidence.Errors, eventErr)
	}

	logs := collectHookLogs(ctx, client, namespace, pods)
	evidence.Logs = append(evidence.Logs, logs...)
	evidence.Errors = compactHookEvidenceErrors(evidence.Errors)
	evidence.Summary = summarizeHookEvidence(evidence)
	return evidence
}

func hookJobEvidence(job *batchv1.Job) HookJobEvidence {
	out := HookJobEvidence{
		Name:      job.Name,
		Namespace: job.Namespace,
		Active:    job.Status.Active,
		Succeeded: job.Status.Succeeded,
		Failed:    job.Status.Failed,
		Status:    "unknown",
	}
	if job.Status.Active > 0 {
		out.Status = "active"
	}
	if job.Status.Succeeded > 0 {
		out.Status = "succeeded"
	}
	if job.Status.Failed > 0 {
		out.Status = "failed"
	}
	for _, cond := range job.Status.Conditions {
		if cond.Type == batchv1.JobComplete && cond.Status == corev1.ConditionTrue {
			out.Status = "succeeded"
		}
		if cond.Type == batchv1.JobFailed && cond.Status == corev1.ConditionTrue {
			out.Status = "failed"
		}
		parts := []string{string(cond.Type) + "=" + string(cond.Status)}
		if cond.Reason != "" {
			parts = append(parts, cond.Reason)
		}
		if cond.Message != "" {
			parts = append(parts, truncateHookText(aicontext.RedactSecrets(cond.Message), 220))
		}
		out.Conditions = append(out.Conditions, strings.Join(parts, ": "))
	}
	return out
}

func hookPodEvidence(pod *corev1.Pod) HookPodEvidence {
	out := HookPodEvidence{
		Name:      pod.Name,
		Namespace: pod.Namespace,
		Phase:     string(pod.Status.Phase),
		Reason:    pod.Status.Reason,
		Message:   truncateHookText(aicontext.RedactSecrets(pod.Status.Message), 220),
	}
	var ready, total int
	consider := func(status corev1.ContainerStatus) {
		total++
		if status.Ready {
			ready++
		}
		out.RestartCount += status.RestartCount
		if out.Reason == "" {
			if status.State.Waiting != nil {
				out.Reason = status.State.Waiting.Reason
				out.Message = truncateHookText(aicontext.RedactSecrets(status.State.Waiting.Message), 220)
			} else if status.State.Terminated != nil && status.State.Terminated.ExitCode != 0 {
				out.Reason = status.State.Terminated.Reason
				out.Message = truncateHookText(aicontext.RedactSecrets(status.State.Terminated.Message), 220)
			}
		}
	}
	for _, status := range pod.Status.InitContainerStatuses {
		consider(status)
	}
	for _, status := range pod.Status.ContainerStatuses {
		consider(status)
	}
	if total > 0 {
		out.Ready = fmt.Sprintf("%d/%d", ready, total)
	}
	return out
}

func listHookPodsForJob(ctx context.Context, client kubernetes.Interface, namespace, jobName string) ([]*corev1.Pod, []string) {
	var pods []*corev1.Pod
	var errs []string
	selectors := []string{
		labels.Set{"job-name": jobName}.String(),
		labels.Set{"batch.kubernetes.io/job-name": jobName}.String(),
	}
	for _, selector := range selectors {
		list, err := client.CoreV1().Pods(namespace).List(ctx, metav1.ListOptions{LabelSelector: selector})
		if err != nil {
			if !apierrors.IsNotFound(err) {
				errs = append(errs, "pods: "+compactHookEvidenceError(err))
			}
			continue
		}
		for i := range list.Items {
			pod := list.Items[i]
			pods = append(pods, &pod)
		}
	}
	return dedupeAndSortPods(pods), compactHookEvidenceErrors(errs)
}

func dedupeAndSortPods(pods []*corev1.Pod) []*corev1.Pod {
	seen := map[string]bool{}
	out := make([]*corev1.Pod, 0, len(pods))
	for _, pod := range pods {
		if pod == nil {
			continue
		}
		key := pod.Namespace + "/" + pod.Name
		if seen[key] {
			continue
		}
		seen[key] = true
		out = append(out, pod)
	}
	sort.Slice(out, func(i, j int) bool {
		return out[i].Namespace+"/"+out[i].Name < out[j].Namespace+"/"+out[j].Name
	})
	if len(out) > maxHookEvidencePods {
		out = out[:maxHookEvidencePods]
	}
	return out
}

func listHookEvents(ctx context.Context, client kubernetes.Interface, namespace string, refs []hookObjectRef) ([]HookEventEvidence, string) {
	if len(refs) == 0 {
		return nil, ""
	}
	want := map[string]bool{}
	for _, ref := range refs {
		if ref.kind != "" && ref.name != "" {
			want[strings.ToLower(ref.kind)+"/"+ref.name] = true
		}
	}
	list, err := client.CoreV1().Events(namespace).List(ctx, metav1.ListOptions{})
	if err != nil {
		if apierrors.IsNotFound(err) {
			return nil, ""
		}
		return nil, "events: " + compactHookEvidenceError(err)
	}
	events := make([]corev1.Event, 0)
	for _, event := range list.Items {
		key := strings.ToLower(event.InvolvedObject.Kind) + "/" + event.InvolvedObject.Name
		if want[key] {
			events = append(events, event)
		}
	}
	sort.SliceStable(events, func(i, j int) bool {
		leftWarning := events[i].Type == corev1.EventTypeWarning
		rightWarning := events[j].Type == corev1.EventTypeWarning
		if leftWarning != rightWarning {
			return leftWarning
		}
		return hookEventTime(events[i]).After(hookEventTime(events[j]))
	})
	if len(events) > maxHookEvidenceEvents {
		events = events[:maxHookEvidenceEvents]
	}
	out := make([]HookEventEvidence, 0, len(events))
	for _, event := range events {
		out = append(out, HookEventEvidence{
			InvolvedKind: event.InvolvedObject.Kind,
			InvolvedName: event.InvolvedObject.Name,
			Type:         event.Type,
			Reason:       event.Reason,
			Message:      truncateHookText(aicontext.RedactSecrets(event.Message), 260),
			Count:        event.Count,
			LastSeen:     formatHookTime(hookEventTime(event)),
		})
	}
	return out, ""
}

func hookEventTime(event corev1.Event) time.Time {
	if !event.EventTime.Time.IsZero() {
		return event.EventTime.Time
	}
	if !event.LastTimestamp.Time
```

### Core Architecture Module: `internal/imageutil/image.go`
```
package imageutil

import (
	"strings"
)

// Untagged references do not imply a version; an explicit tag remains useful
// even when a digest pins the image.
func ImageTag(image string) string {
	if image == "" {
		return ""
	}
	if at := strings.Index(image, "@"); at >= 0 {
		image = image[:at]
	}
	slash := strings.LastIndex(image, "/")
	colon := strings.LastIndex(image, ":")
	if colon > slash {
		return image[colon+1:]
	}
	return ""
}

// Repository is the image reference without its tag or digest: two workloads
// running the same repository at different tags run the same software.
func Repository(image string) string {
	if image == "" {
		return ""
	}
	if at := strings.Index(image, "@"); at >= 0 {
		image = image[:at]
	}
	slash := strings.LastIndex(image, "/")
	colon := strings.LastIndex(image, ":")
	if colon > slash {
		return image[:colon]
	}
	return image
}

```

### Core Architecture Module: `internal/issues/admission_webhook_candidates.go`
```
package issues

import (
	"fmt"
	"regexp"
	"slices"
	"sort"
	"strings"
	"time"

	"github.com/skyhook-io/radar/internal/k8s"
	"github.com/skyhook-io/radar/pkg/issuesapi"
	"github.com/skyhook-io/radar/pkg/timeutil"
	admissionv1 "k8s.io/api/admissionregistration/v1"
	corev1 "k8s.io/api/core/v1"
	networkingv1 "k8s.io/api/networking/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/labels"
	"k8s.io/apimachinery/pkg/runtime"
)

// An admission rejection that names a webhook says which call failed but not
// why; one that only says the create timed out names nothing. This pass adds
// what the configuration and the backend's observed state show: failurePolicy,
// timeoutSeconds, the backend Service's ready pods and, for a call that timed
// out, NetworkPolicies that may keep the API server from reaching it.

const (
	factAdmissionWebhookCandidates = "admission_webhook_candidates"
	maxAdmissionWebhookCandidates  = 5
	// recentWebhookConfiguration is how new a configuration must be for its
	// age to be stated and to rank it ahead of long-standing ones.
	recentWebhookConfiguration = 24 * time.Hour
)

// admissionWebhookCallTimedOut matches a webhook call that waited out its
// deadline rather than failing at once (refused, no endpoints, x509): the
// shape a NetworkPolicy dropping the API server's packets produces.
var admissionWebhookCallTimedOut = regexp.MustCompile(`(?i)context deadline exceeded|i/o timeout|Client\.Timeout|TLS handshake timeout`)

// admissionPodCreators are the kinds whose FailedCreate is a Pod create.
// A CronJob row is a Job's failure folded into its CronJob, unless the
// CronJob controller failed creating the Job itself ("Error creating job:").
var admissionPodCreators = map[string]string{
	"ReplicaSet":  "apps",
	"Deployment":  "apps",
	"StatefulSet": "apps",
	"DaemonSet":   "apps",
	"Job":         "batch",
	"CronJob":     "batch",
}

func isPodCreateAdmissionFailure(i Issue) bool {
	if i.Category != issuesapi.CategoryAdmissionWebhookBlocking || (i.Reason != "WebhookUnavailable" && i.Reason != "CreateTimeout") ||
		i.Namespace == "" || admissionPodCreators[i.Kind] != i.Group {
		return false
	}
	if i.Kind == "CronJob" && strings.Contains(strings.ToLower(i.Message), "error creating job:") {
		return false
	}
	// RelatedIssues composes (and so enriches) before grouping, and a grouped
	// row can keep its representative's context.
	return i.DiagnosticContext == nil || !slices.ContainsFunc(i.DiagnosticContext.Facts, func(f issuesapi.DiagnosticFact) bool {
		return f.Type == factAdmissionWebhookCandidates
	})
}

type admissionWebhookCandidateProvider interface {
	admissionWebhookCandidatesFact(Issue, podTemplateAccess) *issuesapi.DiagnosticFact
}

func enrichAdmissionWebhookCandidates(shaped []Issue, p Provider, access podTemplateAccess) []Issue {
	provider, ok := p.(admissionWebhookCandidateProvider)
	if !ok {
		return shaped
	}
	var out []Issue
	for idx := range shaped {
		i := shaped[idx]
		if !isPodCreateAdmissionFailure(i) {
			continue
		}
		fact := provider.admissionWebhookCandidatesFact(i, access)
		if fact == nil {
			continue
		}
		if out == nil {
			out = append([]Issue(nil), shaped...)
		}
		ctx := issuesapi.DiagnosticContext{Role: issuesapi.DiagnosticRoleCandidate}
		if i.DiagnosticContext != nil {
			ctx = *i.DiagnosticContext
			ctx.Role = issuesapi.DiagnosticRoleCandidate
			ctx.Facts = slices.Clone(ctx.Facts)
		}
		ctx.Facts = append(ctx.Facts, *fact)
		out[idx].DiagnosticContext = &ctx
	}
	if out == nil {
		return shaped
	}
	return out
}

// admissionWebhook is one webhook's Pod CREATE scope and call settings.
type admissionWebhook struct {
	configuration   Ref
	created         time.Time
	name            string
	mutating        bool
	podCreate       bool
	namespace       labels.Selector
	objectSelector  bool
	matchConditions bool
	failurePolicy   string
	timeoutSeconds  int32
	service         *admissionv1.ServiceReference
}

type admissionWebhookSet struct {
	webhooks []admissionWebhook
	// unchecked names the configuration kinds that could not be inspected,
	// with the reason.
	unchecked []string
}

func (p *CacheProvider) admissionWebhooks(access podTemplateAccess) admissionWebhookSet {
	var set admissionWebhookSet
	for _, kind := range []string{"MutatingWebhookConfiguration", "ValidatingWebhookConfiguration"} {
		const group = "admissionregistration.k8s.io"
		if access.cluster != nil && !access.cluster(kind, group) {
			set.unchecked = append(set.unchecked, kind+"s were not checked: the caller cannot list them.")
			continue
		}
		if p.dynamic == nil || p.discovery == nil {
			set.unchecked = append(set.unchecked, kind+"s were not checked: Radar has not cached them.")
			continue
		}
		gvr, ok := p.discovery.GetGVRWithGroup(kind, group)
		if !ok || !p.dynamic.IsClusterWideSynced(gvr) {
			set.unchecked = append(set.unchecked, kind+"s were not checked: Radar has not cached them.")
			continue
		}
		items, err := p.dynamic.ListWatched(gvr)
		if err != nil {
			set.unchecked = append(set.unchecked, kind+"s were not checked: Radar has not cached them.")
			continue
		}
		unreadable := false
		for _, item := range items {
			ref := Ref{Group: group, Kind: kind, Name: item.GetName()}
			if !access.canRead(ref) {
				unreadable = true
				continue
			}
			webhooks := compileAdmissionWebhooks(ref, item.Object)
			for idx := range webhooks {
				webhooks[idx].created = item.GetCreationTimestamp().Time
			}
			set.webhooks = append(set.webhooks, webhooks...)
		}
		if unreadable {
			set.unchecked = append(set.unchecked, "Some "+kind+"s are not readable by the caller and were not checked.")
		}
	}
	return set
}

func compileAdmissionWebhooks(ref Ref, obj map[string]any) []admissionWebhook {
	type webhookSpec struct {
		name              string
		rules             []admissionv1.RuleWithOperations
		namespaceSelector *metav1.LabelSelector
		objectSelector    *metav1.LabelSelector
		matchConditions   int
		failurePolicy     *admissionv1.FailurePolicyType
		timeoutSeconds    *int32
		service           *admissionv1.ServiceReference
	}
	var specs []webhookSpec
	if ref.Kind == "MutatingWebhookConfiguration" {
		var config admissionv1.MutatingWebhookConfiguration
		if runtime.DefaultUnstructuredConverter.FromUnstructured(obj, &config) != nil {
			return nil
		}
		for _, w := range config.Webhooks {
			specs = append(specs, webhookSpec{w.Name, w.Rules, w.NamespaceSelector, w.ObjectSelector, len(w.MatchConditions), w.FailurePolicy, w.TimeoutSeconds, w.ClientConfig.Service})
		}
	} else {
		var config admissionv1.ValidatingWebhookConfiguration
		if runtime.DefaultUnstructuredConverter.FromUnstructured(obj, &config) != nil {
			return nil
		}
		for _, w := range config.Webhooks {
			specs = append(specs, webhookSpec{w.Name, w.Rules, w.NamespaceSelector, w.ObjectSelector, len(w.MatchConditions), w.FailurePolicy, w.TimeoutSeconds, w.ClientConfig.Service})
		}
	}
	out := make([]admissionWebhook, 0, len(specs))
	for _, spec := range specs {
		ns := labels.Everything()
		if spec.namespaceSelector != nil {
			selector, err := metav1.LabelSelectorAsSelector(spec.namespaceSelector)
			if err != nil {
				continue
			}
			ns = selector
		}
		// The API server defaults: failurePolicy Fail, timeoutSeconds 10.
		failurePolicy := string(admissionv1.Fail)
		if spec.failurePolicy != nil {
			failurePolicy = string(*spec.failurePolicy)
		}
		timeout := int32(10)
		if spec.timeoutSeconds != nil {
			timeout = *spec.timeoutSeconds
		}
		create, _ := podRuleOperations(spec.rules)
		out = append(out, admissionWebhook{
			configuration: ref, name: spec.name, mutating: ref.Kind == "MutatingWebhookConfiguration",
			podCreate: create, namespace: ns,
			objectSelector:  spec.objectSelector != nil && (len(spec.objectSelector.MatchLabels) > 0 || len(spec.objectSelector.MatchExpressions) > 0),
			matchConditions: spec.matchConditions > 0,
			failurePolicy:   failurePolicy, timeoutSeconds: timeout, service: spec.service,
		})
	}
	return out
}

func (p *CacheProvider) admissionWebhookCandidatesFact(issue Issue, access podTemplateAccess) *issuesapi.DiagnosticFact {
	if p == nil || p.cache == nil {
		return nil
	}
	if issue.Reason == "WebhookUnavailable" {
		return p.namedWebhookFact(issue, access)
	}
	return p.createTimeoutFact(issue, access)
}

// namedWebhookFact describes the webhook a failed call names. The message
// proves the call was made, so its scope is not re-checked.
func (p *CacheProvider) namedWebhookFact(issue Issue, access podTemplateAccess) *issuesapi.DiagnosticFact {
	blocker, ok := k8s.ParseAdmissionBlocker(issue.Message)
	if !ok || blocker.WebhookName == "" {
		return nil
	}
	timedOut := admissionWebhookCallTimedOut.MatchString(issue.Message)
	var lines []string
	var refs []Ref
	for _, w := range p.admissionWebhooks(access).webhooks {
		if w.name != blocker.WebhookName {
			continue
		}
		line, lineRefs, _ := p.describeAdmissionWebhook(w, timedOut, false, access)
		lines = append(lines, line)
		refs = append(refs, lineRefs...)
	}
	if len(lines) == 0 {
		return nil
	}
	return &issuesapi.DiagnosticFact{
		Type:       factAdmissionWebhookCandidates,
		Message:    namedWebhookMessage(blocker.WebhookName, lines),
		Confidence: issuesapi.ConfidenceHigh,
		Refs:       limitRefs(dedupeRefs(refs), maxDiagnosticRefs),
	}
}

// namedWebhookMessage presents the named webhook. Webhook names are unique
// only within a configuration, so when several declare the name the error
// does not say which one was called.
func namedWebhookMessage(name string, lines []string) string {
	if len(lines) == 1 {
		return "Failing call: " + lines[0] + "."
	}
	return fmt.Sprintf("The error names webhook %s, which %d configurations declare; it does not say which one was called: %s.", name, len(lines), strings.Join(lines, ". "))
}

// createTimeoutFact lists the webhooks that match Pod creation in the
// issue's namespace. The timeout names no webhook, so they are candidates.
func (p *CacheProvider) createTimeoutF
```

### Core Architecture Module: `internal/k8s/connection_state.go`
```
package k8s

import (
	"context"
	"crypto/rand"
	"crypto/x509"
	"errors"
	"io"
	"net"
	"strconv"
	"strings"
	"sync"
	"time"

	apierrors "k8s.io/apimachinery/pkg/api/errors"
)

// ConnectionState represents the current connection status to the cluster
type ConnectionState string

const (
	switchStoppedErrorType                 = "switch-stopped"
	StateConnected         ConnectionState = "connected"
	StateDisconnected      ConnectionState = "disconnected"
	StateConnecting        ConnectionState = "connecting"
)

// ConnectionStatus holds detailed information about the cluster connection
type ConnectionStatus struct {
	State       ConnectionState `json:"state"`
	Context     string          `json:"context"`
	ClusterName string          `json:"clusterName,omitempty"`
	Error       string          `json:"error,omitempty"`
	ErrorType   string          `json:"errorType,omitempty"` // config, auth, auth-rejected, auth-plugin-stuck, rbac, network, timeout, tls, unknown
	ProgressMsg string          `json:"progressMessage,omitempty"`
	// DisconnectedAt is when this context stopped working (RFC 3339, UTC).
	// It survives retries and their changing errors, and clears on connect,
	// so the UI can say how long the cluster has been down. Set by
	// SetConnectionStatus; callers leave it empty.
	DisconnectedAt string `json:"disconnectedAt,omitempty"`

	// ConnectionID names the admitted connection Radar is serving: one
	// admission of one cluster, unique for this process and across restarts.
	// Empty while nothing is serving. Set by the publisher; callers leave it empty.
	ConnectionID string `json:"connectionId,omitempty"`

	// APIUnreachableSince is set while the serving connection's API server has
	// stopped answering (RFC 3339, UTC). The connection stays connected and
	// keeps serving its last known state; the field clears when the server
	// answers again. Absent means no signal: reachable, or an older Radar.
	// Set by the publisher; callers leave it empty.
	APIUnreachableSince string `json:"apiUnreachableSince,omitempty"`
	// AutoRetryStopped: Radar has stopped reconnecting on its own (desktop
	// app, after repeated failures) and waits for the user to retry. Set by
	// the publisher; callers leave it false.
	AutoRetryStopped bool `json:"autoRetryStopped,omitempty"`
}

var (
	bootNonce = rand.Text()[:10]

	// Guarded by connectionStatusMu.
	serving              *Connection
	connectionAdmissions uint64
	admissionsClosed     bool
)

// ServingConnectionID returns the admitted connection Radar is serving, or ""
// while nothing is serving (a switch, rescope or rebuild is between its point
// of no return and its admission).
func ServingConnectionID() string {
	connectionStatusMu.RLock()
	defer connectionStatusMu.RUnlock()
	return servingIDLocked()
}

func servingIDLocked() string {
	if serving == nil {
		return ""
	}
	return serving.id
}

func retireServingLocked() io.Closer {
	if serving == nil {
		return nil
	}
	conn := serving
	serving = nil
	if conn.done != nil {
		close(conn.done)
		conn.done = nil
	}
	if slot := conn.integrations.Swap(nil); slot != nil {
		return slot.set
	}
	return nil
}

// RetireServingConnection is the point of no return: called before any
// destructive teardown, it clears the serving ID so no request can be admitted
// against a half-retired connection. A connected status becomes connecting.
func RetireServingConnection() {
	connectionStatusMu.Lock()
	if serving == nil {
		connectionStatusMu.Unlock()
		return
	}
	set := retireServingLocked()
	status := connectionStatus
	if status.State == StateConnected {
		status.State = StateConnecting
	}
	status.ConnectionID = ""
	status.APIUnreachableSince = ""
	connectionStatus = status
	connectionStatusMu.Unlock()
	if set != nil {
		// A panicking member must not stop the teardown that follows retirement.
		safeReset("integrations", func() { _ = set.Close() })
	}
	notifyConnectionChange(status)
}

// CloseConnectionAdmissions retires the serving connection for good: after it,
// no publication can admit a new one. Shutdown calls it before tearing down.
func CloseConnectionAdmissions() {
	connectionStatusMu.Lock()
	admissionsClosed = true
	connectionStatusMu.Unlock()
	RetireServingConnection()
}

// outageStart carries DisconnectedAt from one status to the next: it starts
// when a context first reports disconnected and holds through retries until
// the context connects or another context takes over.
func outageStart(prev, next ConnectionStatus, now time.Time) string {
	if next.State == StateConnected {
		return ""
	}
	if prev.DisconnectedAt != "" && prev.Context == next.Context {
		return prev.DisconnectedAt
	}
	if next.State == StateDisconnected {
		return now.UTC().Format(time.RFC3339)
	}
	return ""
}

// ConnectionChangeCallback is called when the connection status changes
type ConnectionChangeCallback func(status ConnectionStatus)

var (
	connectionStatus      ConnectionStatus
	connectionStatusMu    sync.RWMutex
	connectionCallbacks   []ConnectionChangeCallback
	connectionCallbacksMu sync.RWMutex
	clusterLivenessProbe  = defaultClusterLivenessProbe
)

// GetConnectionStatus returns the current connection status
func GetConnectionStatus() ConnectionStatus {
	connectionStatusMu.RLock()
	defer connectionStatusMu.RUnlock()
	return connectionStatus
}

// RegisterIntegrationBuilder is called at process setup before any admission
// can run. The builder prepares the integration set without remote probes.
func RegisterIntegrationBuilder(build func(context.Context, *Connection) (io.Closer, func())) {
	buildIntegrations = build
}

type AdmissionReason uint8

const (
	AdmissionStartup AdmissionReason = iota
	AdmissionSwitch
	AdmissionRescope
)

type AdmissionEvent struct {
	Reason   AdmissionReason
	Context  string
	SwitchID string
}

var admissionEffect func(AdmissionEvent)

// RegisterAdmissionEffect is called during process setup. The effect runs under
// the operation gate, so it must not start another synchronous context operation.
func RegisterAdmissionEffect(effect func(AdmissionEvent)) {
	admissionEffect = effect
}

// ReplaceIntegrations publishes a prepared replacement for the serving build.
// Settings writers hold the context operation gate. Retirement also takes
// connectionStatusMu, since shutdown does not wait for that gate.
func ReplaceIntegrations(conn *Connection, before, after io.Closer) bool {
	connectionStatusMu.Lock()
	defer connectionStatusMu.Unlock()
	if admissionsClosed || conn == nil || serving != conn || conn.Integrations() != before {
		return false
	}
	conn.integrations.Store(&integrationSlot{set: after})
	return true
}

var buildIntegrations func(context.Context, *Connection) (io.Closer, func())

// AdmitStartup uses the same gate as a settings commit. The startup build can
// warm its caches while a user is editing offline settings.
func AdmitStartup(operation context.Context, conn *Connection, status ConnectionStatus) bool {
	contextOpMu.Lock()
	defer contextOpMu.Unlock()
	return Admit(operation, conn, status, AdmissionStartup, "")
}

// Admit publishes the exact build initialized for this operation. The caller
// holds the context operation gate through the effect and status notification.
// A rejected candidate is closed.
func Admit(operation context.Context, conn *Connection, status ConnectionStatus, reason AdmissionReason, switchID string) bool {
	return admit(operation, conn, status, reason, switchID, buildIntegrations)
}

func admit(operation context.Context, conn *Connection, status ConnectionStatus, reason AdmissionReason, switchID string, build func(context.Context, *Connection) (io.Closer, func())) bool {
	if conn == nil || operation.Err() != nil {
		conn.Close()
		return false
	}
	var set io.Closer
	var start func()
	if build != nil {
		set, start = build(operation, conn)
	}

	clientMu.RLock()
	connectionStatusMu.Lock()
	if admissionsClosed || serving != nil || Current() != conn || operation.Err() != nil {
		connectionStatusMu.Unlock()
		clientMu.RUnlock()
		if set != nil {
			safeReset("integrations", func() { _ = set.Close() })
		}
		conn.Close()
		return false
	}
	conn.integrations.Store(&integrationSlot{set: set})
	connectionAdmissions++
	conn.id = bootNonce + "-" + strconv.FormatUint(connectionAdmissions, 10)
	conn.done = make(chan struct{})
	conn.apiUnreachableSince = time.Time{}
	serving = conn
	id, done := conn.id, conn.done
	status, changed := updateConnectionStatusLocked(status)
	connectionStatusMu.Unlock()
	clientMu.RUnlock()
	if admissionEffect != nil {
		admissionEffect(AdmissionEvent{Reason: reason, Context: status.Context, SwitchID: switchID})
	}
	if changed {
		connectionStatusChanged(status)
	}
	if start != nil {
		start()
	}
	if settings := reachabilitySettings.Load(); settings != nil {
		go watchReachability(conn, id, done, *settings)
	}
	return true
}

// SetConnectionStatus updates health and progress for the installed build.
func SetConnectionStatus(status ConnectionStatus) {
	SetConnectionStatusIfCurrent(context.Background(), status)
}

// SetConnectionStatusIfCurrent keeps a late bootstrap or liveness probe from
// overwriting a status published after its operation was cancelled.
func SetConnectionStatusIfCurrent(operation context.Context, status ConnectionStatus) bool {
	connectionStatusMu.Lock()
	if operation.Err() != nil || status.State == StateConnected && serving == nil {
		connectionStatusMu.Unlock()
		return false
	}
	status, changed := updateConnectionStatusLocked(status)
	connectionStatusMu.Unlock()
	if changed {
		connectionStatusChanged(status)
	}
	return true
}

func updateConnectionStatusLocked(status ConnectionStatus) (ConnectionStatus, bool) {
	status.DisconnectedAt = outageStart(connectionStatus, status, time.Now())
	status.ConnectionID = servingIDLocked()
	status.APIUnreachableSince = apiUnreachableSinceLocked(status)
	status.AutoRetryStopped = status.State == StateDisconnected && automaticRetriesStopped()
	if connectionStatus == status {
		return status, false
	}
	connectio
```

### Core Architecture Module: `internal/k8s/coredns_rules.go`
```
package k8s

import (
	"sort"
	"strings"
	"unicode"
	"unicode/utf8"

	aicontext "github.com/skyhook-io/radar/pkg/ai/context"
	corev1 "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/labels"
)

const (
	// MaxCoreDNSRuleExcerpts caps how many rules one response carries.
	MaxCoreDNSRuleExcerpts = 5
	// maxCoreDNSRuleChars caps one rule's text, in bytes.
	maxCoreDNSRuleChars = 400
	coreDNSCorefileKey  = "Corefile"
)

// CoreDNSRuleExcerpt is a rewrite or template rule copied from a stored CoreDNS
// Corefile. It is text from a ConfigMap, not a statement about what CoreDNS
// does: Radar does not know whether the rule runs or whether CoreDNS loaded
// this version of the file.
type CoreDNSRuleExcerpt struct {
	Namespace string
	Name      string
	Key       string
	// Line is the 1-based line of the rule's first line within the key.
	Line int
	Text string
	// Truncated is set when Text was cut at the length cap or the rule's block
	// never closed.
	Truncated bool
}

// CoreDNSRuleExcerpts returns the rewrite and template rules stored in
// kube-system CoreDNS ConfigMaps, ordered by ConfigMap name and then file
// order, capped at MaxCoreDNSRuleExcerpts. omitted is how many more exist.
//
// Callers show these only where DNS is already the subject (observed DNS
// symptoms, a recent CoreDNS change) and gate them on the caller's access to
// kube-system ConfigMaps.
func CoreDNSRuleExcerpts(cache *ResourceCache) (excerpts []CoreDNSRuleExcerpt, omitted int) {
	if cache == nil || cache.ConfigMaps() == nil {
		return nil, 0
	}
	cms, err := cache.ConfigMaps().ConfigMaps("kube-system").List(labels.Everything())
	if err != nil {
		logConfigListError("ConfigMap", "kube-system", err)
		return nil, 0
	}
	var coreDNS []*corev1.ConfigMap
	for _, cm := range cms {
		if cm != nil && strings.Contains(strings.ToLower(cm.Name), "coredns") {
			coreDNS = append(coreDNS, cm)
		}
	}
	sort.Slice(coreDNS, func(i, j int) bool { return coreDNS[i].Name < coreDNS[j].Name })
	for _, cm := range coreDNS {
		for _, rule := range corefileRules(cm.Data[coreDNSCorefileKey]) {
			if len(excerpts) == MaxCoreDNSRuleExcerpts {
				omitted++
				continue
			}
			excerpts = append(excerpts, CoreDNSRuleExcerpt{
				Namespace: cm.Namespace,
				Name:      cm.Name,
				Key:       coreDNSCorefileKey,
				Line:      rule.line,
				Text:      rule.text,
				Truncated: rule.truncated,
			})
		}
	}
	return excerpts, omitted
}

type corefileRule struct {
	line      int
	text      string
	truncated bool
}

// corefileRules copies every rewrite and template directive that sits directly
// inside a server block (or snippet), with its block when it has one. Blocks are
// counted the way CoreDNS's parser counts them: every "{" token opens one and
// every "}" token closes one. It reads structure only and never interprets a
// rule.
func corefileRules(corefile string) []corefileRule {
	rawLines := strings.Split(corefile, "\n")
	excerpt := func(first, last int) (string, bool) {
		lines := make([]string, 0, last-first+1)
		for _, l := range rawLines[first-1 : last] {
			lines = append(lines, strings.TrimSpace(l))
		}
		text := aicontext.BeforeCut(strings.Join(lines, "\n"), maxCoreDNSRuleChars)
		if len(text) <= maxCoreDNSRuleChars {
			return text, false
		}
		cut := maxCoreDNSRuleChars
		for cut > 0 && !utf8.RuneStart(text[cut]) {
			cut--
		}
		return text[:cut], true
	}

	var (
		rules []corefileRule
		depth int
		// openLine is the first line of the rule being collected, 0 when none.
		openLine int
	)
	finish := func(lastLine int, truncated bool) {
		text, cut := excerpt(openLine, lastLine)
		rules = append(rules, corefileRule{line: openLine, text: text, truncated: truncated || cut})
		openLine = 0
	}
	tokens := corefileTokens(corefile)
	for i := 0; i < len(tokens); i++ {
		t := tokens[i]
		newLine := i == 0 || tokens[i-1].endLine < t.line
		if depth == 0 && newLine {
			if next := corefileBraceless(tokens, i); next > i {
				// The rest of the file is this server's directives.
				depth, i = 1, next-1
				continue
			}
		}
		// A directive ends at the first line break outside its own block.
		if openLine != 0 && newLine && depth == 1 {
			finish(tokens[i-1].endLine, false)
		}
		// A directive starts on a new line, or straight after the brace that
		// opened the server block.
		atStart := newLine || (i > 0 && tokens[i-1].text == "{")
		if openLine == 0 && atStart && depth == 1 && (t.text == "rewrite" || t.text == "template") {
			openLine = t.line
			continue
		}
		switch t.text {
		case "{":
			depth++
		case "}":
			if depth > 0 {
				depth--
			}
			if openLine != 0 && depth == 0 {
				// The server block closed on the rule's own line.
				finish(t.endLine, false)
			}
		}
	}
	if openLine != 0 {
		// Still inside the rule's block at the end of the file: it never closed.
		finish(tokens[len(tokens)-1].endLine, depth > 1)
	}
	return rules
}

// corefileBraceless handles the one form CoreDNS accepts without braces: a
// server block may list its addresses and then its directives with no "{" at
// all, in which case its directives run to the end of the file. Given the index
// of a top-level line, it returns the index of that server's first directive
// token, or from when the line opens a block the usual way or is an import.
func corefileBraceless(tokens []corefileToken, from int) int {
	if tokens[from].text == "import" || tokens[from].text == "}" {
		return from
	}
	// Addresses run to the end of their line, or on to the next while one ends
	// with a comma.
	i := from
	for i < len(tokens) && tokens[i].text != "{" {
		more := strings.HasSuffix(tokens[i].text, ",")
		i++
		if !more && i < len(tokens) && tokens[i-1].endLine < tokens[i].line {
			break
		}
	}
	if i >= len(tokens) || tokens[i].text == "{" {
		return from
	}
	return i
}

type corefileToken struct {
	text string
	// line is the 1-based line the token starts on; endLine is where it ends,
	// which differs only for quoted text that spans lines.
	line, endLine int
}

// corefileTokens splits a Corefile the way CoreDNS's own lexer does
// (github.com/coredns/caddy, caddyfile/lexer.go):
//   - whitespace separates tokens;
//   - a double quote at the start of a token opens quoted text, which may span
//     lines and ends the token at the closing quote; \" is a literal quote;
//   - "#" outside quotes starts a comment. At the start of a token it runs to
//     the end of the line; inside a token it runs to the next whitespace.
func corefileTokens(corefile string) []corefileToken {
	var (
		tokens                   []corefileToken
		val                      []rune
		line                     = 1
		start                    int
		comment, quoted, escaped bool
		started                  bool
	)
	emit := func() {
		tokens = append(tokens, corefileToken{text: string(val), line: start, endLine: line})
		val, started = val[:0], false
	}
	for _, ch := range corefile {
		if quoted {
			if !escaped {
				if ch == '\\' {
					escaped = true
					continue
				}
				if ch == '"' {
					quoted = false
					emit()
					continue
				}
			}
			if escaped && ch != '"' {
				val = append(val, '\\')
			}
			val = append(val, ch)
			escaped = false
			if ch == '\n' {
				line++
			}
			continue
		}
		if unicode.IsSpace(ch) {
			if ch == '\r' {
				continue
			}
			if started {
				// The lexer forgets a comment when it returns a token, so one
				// that began inside a token ends at the next whitespace.
				emit()
				comment = false
			}
			if ch == '\n' {
				line++
				comment = false
			}
			continue
		}
		if ch == '#' {
			comment = true
		}
		if comment {
			continue
		}
		if !started {
			started, start = true, line
			if ch == '"' {
				quoted = true
				continue
			}
		}
		val = append(val, ch)
	}
	if started {
		emit()
	}
	return tokens
}

```

### Core Architecture Module: `internal/k8s/restart_loop.go`
```
package k8s

import (
	"fmt"
	"strings"
	"time"

	corev1 "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/types"

	"github.com/skyhook-io/radar/pkg/health"
	"github.com/skyhook-io/radar/pkg/issuesapi"
)

// Restart-loop issue continuity. A container stuck restarting cycles through
// states that each look like a different problem on a single poll: Waiting
// (CrashLoopBackOff), Running but not ready (readiness), Unhealthy events
// (liveness), Terminated with exit 0, and Running+Ready between crashes. Read
// tick by tick, the pod row changed category (and therefore issue id) on every
// cycle and dropped out entirely on the healthy-looking ticks, so downstream
// alerting saw thousands of open/resolve generations for one ongoing problem.
//
// This classifier is issue-layer only. It decides that one crashloop row stays
// present, with stable severity, for the whole loop; it does not change the
// pod's health level (pkg/health), which still reports what the pod is doing
// right now.
const (
	// restartLoopWindow is how long after its last termination a restarting
	// container is still treated as looping. It is the hysteresis: the issue
	// clears this long after the last crash. Long enough to bridge kubelet
	// backoff (max 5m) and loops whose Running phase lasts many minutes before
	// the next liveness kill.
	restartLoopWindow = 30 * time.Minute
	// restartLoopStaleGap separates one continuous loop from an old termination
	// followed by a fresh start, e.g. a node that was down for a while. Twice
	// the kubelet's maximum backoff, matching pkg/health's stale-crash guard.
	restartLoopStaleGap = 10 * time.Minute
	// restartLoopMinRestarts is the restart count from which a recent
	// termination reads as a loop rather than a one-off crash. RestartCount is
	// cumulative over the container's life, so this approximates a rate: a
	// container that restarted three times last month and once a minute ago
	// also qualifies, for at most restartLoopWindow.
	restartLoopMinRestarts = 3
	// restartLoopFastRun is the run length below which a loop is "fast": the
	// container spends most of its time down or in backoff. It is the
	// kubelet's own line: a container that runs longer than 10 minutes has its
	// crash backoff reset.
	restartLoopFastRun = 10 * time.Minute
	// restartLoopImpactShare is the share of a workload's pods that must be
	// looping for a fast loop to be critical.
	restartLoopImpactShare = 0.5
	// restartLoopProbeMessageMax caps the probe output copied into evidence;
	// exec probes can print arbitrary amounts.
	restartLoopProbeMessageMax = 300
)

// restartLoop is the evidence behind an active restart loop, taken from one
// container so every field describes the same termination.
type restartLoop struct {
	container string
	sidecar   bool
	init      bool
	// status is the looping container's status, for diagnoses that need it.
	status corev1.ContainerStatus
	// memoryLimit reports whether the container declares a memory limit.
	memoryLimit bool
	// podMemoryLimit reports a pod-level memory limit (spec.resources), which
	// caps the combined use of every container in the pod, including this one.
	podMemoryLimit bool
	restartCount   int32
	lastExitCode   int32
	lastReason     string
	lastFinishedAt time.Time
	// lastRun is how long the terminated run lasted; zero when the container
	// never started (StartError) or the runtime did not record a start.
	lastRun time.Duration
	// lastStartedAt is when the last terminated run started; zero when it
	// never started.
	lastStartedAt time.Time
	// lastMessage is the runtime's message for the last termination; for a
	// start failure it is the actual error (e.g. exec: no such file).
	lastMessage string
	liveness    *probeFailure
	readiness   *probeFailure
	startup     *probeFailure
}

// activeRestartLoop reports the container keeping this pod in a restart loop.
//
// Eligible containers are those the kubelet keeps restarting: regular
// containers whose effective restartPolicy is Always, native sidecars (init
// containers with restartPolicy=Always), and ordinary init containers that
// keep failing while the pod is still Pending (Init:CrashLoopBackOff). Job
// workers (OnFailure/Never) retry by design and are excluded.
//
// The exit code is deliberately ignored for regular containers and sidecars.
// The kubelet backs off restarts after any exit, and a liveness kill with a
// graceful shutdown ends Completed/0, so requiring a non-zero exit misses the
// loops that flap the most. An ordinary init container that exits 0 has done
// its job, so only its failures count. OOMKilled terminations count too; the
// row then classifies as oom_killed through its last termination reason.
//
// When several containers qualify, the one that terminated most recently is
// the one actively failing; a container that looped earlier and has since
// recovered can still qualify for the rest of the window and must not be the
// one named. Ties keep status order (regular containers before sidecars).
func activeRestartLoop(pod *corev1.Pod, probes map[string]probeFailure, now time.Time) (restartLoop, bool) {
	// A pod being deleted stops its containers on purpose: a rollout or
	// drain SIGTERM ends Completed/0 and is not a crash.
	if pod == nil || pod.DeletionTimestamp != nil || (pod.Status.Phase != corev1.PodRunning && pod.Status.Phase != corev1.PodPending) {
		return restartLoop{}, false
	}
	var best restartLoop
	found := false
	consider := func(loop restartLoop, ok bool) {
		if ok && (!found || loop.lastFinishedAt.After(best.lastFinishedAt)) {
			best, found = loop, true
		}
	}
	for i := range pod.Status.ContainerStatuses {
		cs := &pod.Status.ContainerStatuses[i]
		if containerRestartsAlways(pod, cs.Name) {
			consider(containerRestartLoop(cs, now))
		}
	}
	for i := range pod.Status.InitContainerStatuses {
		cs := &pod.Status.InitContainerStatuses[i]
		loop, ok := containerRestartLoop(cs, now)
		if isNativeSidecarName(pod, cs.Name) {
			loop.sidecar = true
		} else {
			// An ordinary init container blocks the pod until it succeeds;
			// it loops only while the pod is still initializing and its
			// latest attempt failed.
			loop.init = true
			ok = ok && pod.Status.Phase == corev1.PodPending && loop.lastExitCode != 0
		}
		consider(loop, ok)
	}
	if !found {
		return restartLoop{}, false
	}
	best.podMemoryLimit = podHasMemoryLimit(pod)
	best.memoryLimit = containerHasMemoryLimit(pod, best.container)
	if best.podMemoryLimit && !containerDeclaresMemoryLimit(pod, best.container) {
		// The kubelet applies the pod limit to a container that sets none and
		// reports it in the container's status, so status can't tell an
		// inherited limit from the container's own here; the spec can.
		best.memoryLimit = false
	}
	return withProbeEvidence(best, pod, probes), true
}

func containerHasMemoryLimit(pod *corev1.Pod, name string) bool {
	// The enacted limit (status) wins: an in-place resize can set one the
	// spec no longer shows.
	for _, list := range [][]corev1.ContainerStatus{pod.Status.ContainerStatuses, pod.Status.InitContainerStatuses} {
		for i := range list {
			if list[i].Name == name && list[i].Resources != nil {
				if _, ok := list[i].Resources.Limits[corev1.ResourceMemory]; ok {
					return true
				}
			}
		}
	}
	for _, list := range [][]corev1.Container{pod.Spec.Containers, pod.Spec.InitContainers} {
		for i := range list {
			if list[i].Name == name {
				_, ok := list[i].Resources.Limits[corev1.ResourceMemory]
				return ok
			}
		}
	}
	return false
}

func containerDeclaresMemoryLimit(pod *corev1.Pod, name string) bool {
	for _, list := range [][]corev1.Container{pod.Spec.Containers, pod.Spec.InitContainers} {
		for i := range list {
			if list[i].Name == name {
				_, positive := explicitMemoryLimit(list[i].Resources.Limits)
				return positive
			}
		}
	}
	return false
}

// podHasMemoryLimit reports a declared pod-level memory limit. Only a pod whose
// spec.resources sets one has it: the kubelet can fill status.resources from
// the containers' values on a pod without one. When declared, the enacted value
// in status wins over the spec, as for containers. A zero limit sets no cap.
func podHasMemoryLimit(pod *corev1.Pod) bool {
	if pod.Spec.Resources == nil {
		return false
	}
	if _, declared := pod.Spec.Resources.Limits[corev1.ResourceMemory]; !declared {
		return false
	}
	if pod.Status.Resources != nil {
		if _, ok := pod.Status.Resources.Limits[corev1.ResourceMemory]; ok {
			_, positive := explicitMemoryLimit(pod.Status.Resources.Limits)
			return positive
		}
	}
	_, positive := explicitMemoryLimit(pod.Spec.Resources.Limits)
	return positive
}

// otherContainerActiveOOM reports an active OOM on any container other than
// the named one. A sibling's OOM owns the pod's row over a different
// container's loop; the loop container's own OOM does not veto its loop.
func otherContainerActiveOOM(pod *corev1.Pod, name string, now time.Time) bool {
	for _, cs := range health.ActiveOOMKilledContainers(pod, now) {
		if cs.Name != name {
			return true
		}
	}
	// Init containers and native sidecars, as health.PodHasActiveOOMKilled
	// judges them: a current OOM, or a last one not yet recovered from.
	for _, cs := range pod.Status.InitContainerStatuses {
		if cs.Name == name {
			continue
		}
		if cs.State.Terminated != nil && cs.State.Terminated.Reason == "OOMKilled" {
			return true
		}
		if t := cs.LastTerminationState.Terminated; t != nil && t.Reason == "OOMKilled" {
			if cs.State.Terminated != nil && cs.State.Terminated.ExitCode == 0 {
				continue
			}
			if r := cs.State.Running; r != nil && !r.StartedAt.IsZero() && now.Sub(r.StartedAt.Time) > 5*time.Minute {
				continue
			}
			return true
		}
	}
	return false
}

// oomStatuses is the container an OOM loop's limit diagnosis should examine:
// the looping regular container, or nil (the pod's active OOMs) otherwise.
func (l restartLoop) oomStatuses() []corev1.ContainerStatus {
	if l.lastReason != "OOMKilled"
```

### Core Architecture Module: `internal/kueuequeues/membership.go`
```
// Package kueuequeues decides which Kueue Workloads belong to a queue, from
// what the Workloads and LocalQueues say now. It reads no cache and checks no
// access: callers hand it the objects the caller could read, and say where
// the LocalQueues were read.
//
// A Workload belongs to a ClusterQueue in two independent ways. Submission:
// its spec.queueName names a LocalQueue in its namespace whose current
// spec.clusterQueue is the ClusterQueue. Reservation: its
// status.admission.clusterQueue names the ClusterQueue. Submission is a join
// through the LocalQueue as it is now, by name; it says nothing about which
// LocalQueue the Workload was submitted through, nor where it pointed then.
// A Workload belongs to a LocalQueue by submission only: its spec.queueName
// names it, in its namespace.
//
// The cases the two ways disagree on are answered as they are reported:
//   - A LocalQueue re-created to point at another ClusterQueue while a
//     Workload still reports its reservation in the old one: the Workload
//     belongs to the old ClusterQueue by reservation and to the new one by
//     submission, and its row in either names both.
//   - A finished Workload still reporting its admission belongs by
//     reservation: the record names the ClusterQueue, though Kueue released
//     the quota and leaves it out of its own counts.
//   - A Workload being deleted keeps its membership until it is gone: Kueue
//     holds its quota until its finalizer runs.
//   - A Workload belonging both ways is one member with both kinds.
package kueuequeues

import (
	"cmp"
	"slices"
	"strings"

	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
)

type Kind string

const (
	Submission  Kind = "submission"
	Reservation Kind = "reservation"
)

type Member struct {
	Workload  *unstructured.Unstructured
	Kinds     []Kind
	QueueName string
	// SubmittedTo is the ClusterQueue the Workload's LocalQueue points at now,
	// when Radar read that LocalQueue, and LocalQueueUID that LocalQueue's
	// UID: a LocalQueue re-created under the same name is another one.
	SubmittedTo   string
	LocalQueueUID string
	// LocalQueueUnread: the Workload names a LocalQueue in a namespace whose
	// LocalQueues Radar didn't read, so whether it was submitted here is
	// unknown.
	LocalQueueUnread bool
	ReservedIn       string
	// Finished members sort after the others (see Key).
	Finished bool
}

func (m Member) Has(kind Kind) bool { return slices.Contains(m.Kinds, kind) }

type LocalQueues interface {
	// Get returns LocalQueue namespace/name, nil when it doesn't exist, and
	// whether Radar read the LocalQueues in namespace at all.
	Get(namespace, name string) (localQueue *unstructured.Unstructured, read bool)
}

func QueueName(w *unstructured.Unstructured) string {
	name, _, _ := unstructured.NestedString(w.Object, "spec", "queueName")
	return name
}

func ReservedIn(w *unstructured.Unstructured) string {
	name, _, _ := unstructured.NestedString(w.Object, "status", "admission", "clusterQueue")
	return name
}

func LocalQueueTarget(lq *unstructured.Unstructured) string {
	name, _, _ := unstructured.NestedString(lq.Object, "spec", "clusterQueue")
	return name
}

// ClusterQueueMembers returns the workloads that belong to clusterQueue,
// each once, in no particular order: set Finished, then Sort. workloads may hold any Workloads, members or not,
// and the same Workload more than once.
func ClusterQueueMembers(clusterQueue string, workloads []*unstructured.Unstructured, localQueues LocalQueues) []Member {
	members := make([]Member, 0, len(workloads))
	seen := make(map[string]bool, len(workloads))
	for _, w := range workloads {
		if w == nil || seen[identity(w)] {
			continue
		}
		seen[identity(w)] = true
		m := Member{Workload: w, QueueName: QueueName(w), ReservedIn: ReservedIn(w)}
		if m.QueueName != "" {
			lq, read := localQueues.Get(w.GetNamespace(), m.QueueName)
			m.LocalQueueUnread = !read
			if lq != nil {
				m.SubmittedTo, m.LocalQueueUID = LocalQueueTarget(lq), string(lq.GetUID())
			}
		}
		if clusterQueue != "" && m.SubmittedTo == clusterQueue {
			m.Kinds = append(m.Kinds, Submission)
		}
		if clusterQueue != "" && m.ReservedIn == clusterQueue {
			m.Kinds = append(m.Kinds, Reservation)
		}
		if len(m.Kinds) > 0 {
			members = append(members, m)
		}
	}
	return members
}

// LocalQueueMembers returns the workloads submitted to localQueue, each
// once, in no particular order: set Finished, then Sort.
func LocalQueueMembers(localQueue *unstructured.Unstructured, workloads []*unstructured.Unstructured) []Member {
	namespace, name := localQueue.GetNamespace(), localQueue.GetName()
	members := make([]Member, 0, len(workloads))
	seen := make(map[string]bool, len(workloads))
	for _, w := range workloads {
		if w == nil || seen[identity(w)] || w.GetNamespace() != namespace || QueueName(w) != name || name == "" {
			continue
		}
		seen[identity(w)] = true
		members = append(members, Member{Workload: w, Kinds: []Kind{Submission}, QueueName: name, SubmittedTo: LocalQueueTarget(localQueue), LocalQueueUID: string(localQueue.GetUID()), ReservedIn: ReservedIn(w)})
	}
	return members
}

// identity tells Workloads apart: by UID, or by name for an object without
// one.
func identity(w *unstructured.Unstructured) string {
	if uid := string(w.GetUID()); uid != "" {
		return uid
	}
	return w.GetNamespace() + "/" + w.GetName()
}

// Key orders members: unfinished before finished, then namespace, name and
// UID. Alphabetical on purpose within each, so that no order of the list is
// mistaken for the order Kueue admits Workloads in; by default Kueue keeps
// finished Workloads until their owner goes, so they would otherwise bury
// the rest.
func Key(m Member) string {
	rank := "0"
	if m.Finished {
		rank = "1"
	}
	return strings.Join([]string{rank, m.Workload.GetNamespace(), m.Workload.GetName(), string(m.Workload.GetUID())}, "\x00")
}

// Sort orders members by Key, after their Finished flags are set. Each key
// is built once.
func Sort(members []Member) {
	type keyed struct {
		key    string
		member Member
	}
	sorted := make([]keyed, len(members))
	for i, m := range members {
		sorted[i] = keyed{Key(m), m}
	}
	slices.SortFunc(sorted, func(a, b keyed) int { return cmp.Compare(a.key, b.key) })
	for i, k := range sorted {
		members[i] = k.member
	}
}

// Counts are the numbers of members, each way. A member that belongs both
// ways counts once in Members and once in each of the others, so Submission
// and Reservation don't add up to Members. States counts members by the
// state stateOf gives them; a member without one isn't counted there.
type Counts struct {
	Members     int            `json:"members"`
	Submission  int            `json:"submission"`
	Reservation int            `json:"reservation"`
	States      map[string]int `json:"states"`
}

func Count(members []Member, stateOf func(Member) string) Counts {
	c := Counts{Members: len(members), States: map[string]int{}}
	for _, m := range members {
		if m.Has(Submission) {
			c.Submission++
		}
		if m.Has(Reservation) {
			c.Reservation++
		}
		if stateOf == nil {
			continue
		}
		if state := stateOf(m); state != "" {
			c.States[state]++
		}
	}
	return c
}

// Filter keeps the members that belong in kind's way ("" for any) and whose
// state stateOf gives is state ("" for any).
func Filter(members []Member, kind Kind, state string, stateOf func(Member) string) []Member {
	if kind == "" && state == "" {
		return members
	}
	out := make([]Member, 0, len(members))
	for _, m := range members {
		if (kind == "" || m.Has(kind)) && (state == "" || stateOf(m) == state) {
			out = append(out, m)
		}
	}
	return out
}

// Page returns up to limit of members (sorted by Key) whose key sorts after
// after ("" for the first page), and whether more follow. Paging by key
// rather than position keeps a member from appearing twice while its key
// stays the same; a member that joins before the key of a page already read
// is missed until the list is read again from the start. A member's key
// changes once, when it finishes: one returned among the unfinished members
// that finishes before the traversal reaches the finished ones is returned
// again there, so readers merge pages by UID, keeping the later row.
func Page(members []Member, after string, limit int) (page []Member, more bool) {
	start := 0
	if after != "" {
		start, _ = slices.BinarySearchFunc(members, after, func(m Member, key string) int {
			if Key(m) <= key {
				return -1
			}
			return 1
		})
	}
	end := min(start+limit, len(members))
	return members[start:end], end < len(members)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3235** (2026-12-24): **Port forwards stay "running" after their Pod is gone, then fail and never reconnect**
  *Symptoms*: ## Describe the bug  Colleagues keep port forwards open to MariaDB and OpenBao on one of our clusters, and they report frequent drops. That cluster is reached through the GitLab agent for Kubernetes (KAS). We have not found what drops the connection there. This issue is about what Radar does after a drop. A forward to OpenBao in my own Radar, started the day before, was in `error` with the same message as below (for port 8200).  Reproduced on kind by replacing the Pod behind a forward: - Radar keeps showing the forward as `running`, bound to the deleted Pod. - The next connection through it fails. Only then does the forward turn to `error`, with a message that blames the port. - It never reconnects, although the Service has a ready Pod again. You have to delete it and start a new one.  ## To reproduce  1. Start a forward to Service `podinfo`, port 9898. `curl localhost:<port>/healthz` returns 200. 2. Delete the Pod behind it. The Deployment starts a new one. 3. 20 s after the new Pod is Ready, `GET /api/portforwards` still shows the forward as `running`, with the old Pod's name. 4. `curl localhost:<port>/healthz` fails: `curl: (52) Empty reply from server`. 5. Now the forward is `error`: `Lost connection to pod - port 9898 may not be available`. It stays that way.  ## Expected behavior  - The status changes when the Pod is gone or the connection drops, not at the next request. Radar already watches Pods. - A forward to a Service picks a ready Pod again and reconnects, with ba

- **Issue #3234** (2026-12-13): **GitOps list: the row menu (⋮) is off-screen in windows up to 1440 px wide**
  *Symptoms*: ## Describe the bug  Each row of the GitOps list has a ⋮ menu (for Flux: Reconcile, Reconcile with source, Suspend / Resume). In windows up to 1440 px wide it is off-screen. The table is at least 1040 px wide. With the sidebar and the Filters panel open, a 1280 px window leaves 816 px for it, and a 1440 px window 976 px. The ⋮ column shows only after you scroll the table sideways. On macOS, where scrollbars stay hidden until you scroll, nothing on screen shows it is there.  We thought the list had no actions, so we opened each object's page to suspend it. That page then runs into #3233.  ## To reproduce  1. Make the window 1440 px wide. 2. Open GitOps in list view, with the sidebar and the Filters panel open. 3. The rows have no ⋮. Scroll the table sideways and it appears.  ## Expected behavior  The row menu can be reached without scrolling sideways, e.g. as a sticky last column, or next to the name.  ## Additional context  <img width="2880" height="1800" alt="1-namespace-picked-list-1440" src="https://github.com/user-attachments/assets/c0fb9453-c6b0-4a7c-ad34-8fbdd4727021" />  <img width="2880" height="1800" alt="2-row-menu-after-side-scroll-1440" src="https://github.com/user-attachments/assets/54c348b4-1f06-435e-bd26-48eb9dfa83de" />  <img width="3024" height="1800" alt="2-row-menu-visible-1512" src="https://github.com/user-attachments/assets/fcb43ae0-3fc6-4505-b13f-9a5118fa0d03" />  - Radar version: v1.23.1 and main 6acffa5, same result - Measured in Chrome: the ⋮ is hidde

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

### Incident Patch 1: `9da0c1b4` (2026-12-24)
**Commit Message**: fix(issues): don't send Pods to nodes a health monitor quarantined (#3449)

Part 3 of 3. Base: #3445, which is based on #3441.

## Description

When a machine is faulty, health monitors such as NVSentinel keep Pods
off it, either with a taint or by cordoning it. Radar didn't know the
difference, so for a blocked Pod it could suggest tolerating that taint
or uncordoning the node. Following that advice puts the Pod on a broken
machine.

Radar now recognises both:

| Situation | Before | After |
|---|---|---|
| Quarantine taint | Add a toleration for the taint, or remove it | Says
what the taint marks and not to tolerate or remove it |
| Node cordoned by NVSentinel | Uncordon or recover a node, or general
advice | "Don't uncordon node X until its fault is fixed: NVSentinel
cordoned it and may cordon it again while the fault lasts." |
| Every candidate node is quarantined | Same advice as above | Says the
Pod waits for healthy capacity |
| The scheduler doesn't name the taint and the person can't list Nodes |
Add a toleration for the blocking taint(s) | Says Radar can't tell which
taint it is, and to ask someone who can see the nodes first |

- If the node's fault has its own Issue, th

**File**: `docs/gpus.md` (modified, +1/-1)
```diff
@@ -71,7 +71,7 @@ Beyond `/gpus` itself, Radar surfaces GPU context on the Node, Pod, Issues, and
 
 - **GPU debug shell commands (Node terminal):** Opening a Node debug shell on an NVIDIA GPU node (matched either by advertised NVIDIA GPU resources — whole, shared, MIG, or vGPU — or by NVIDIA node labels such as GPU present, product, positive GPU count, or GKE NVIDIA accelerator labels, so broken-driver and DRA nodes still qualify) shows a collapsed panel of copyable commands: `nvidia-smi` and `nvidia-smi pmon -c 5` for host-installed (`chroot /host`), NVIDIA GPU Operator (`/run/nvidia/driver`), and GKE (`/home/kubernetes/bin/nvidia/bin/nvidia-smi`) driver paths, plus `dmesg | grep -i xid` for Xid errors. When `--disable-exec` is set, the panel reports that debug is unavailable; CPU and non-NVIDIA nodes show no panel.
 - **GPU health monitor faults & per-device kubelet health:** Node conditions from NVSentinel, the EKS node monitoring agent (`AcceleratedHardwareReady=False`), AKS GPU health monitoring (`GPUMissing`, `XIDErrors`, `NVLinkStatusInactive`), and `node-problem-detector` raise `node_fault` Issues with Node page details, banners on Pods running on the faulted node, and reviewed Cordon/Drain pointers; kubelet `ResourceHealthStatus` (`allocatedResourcesStatus`) raises `device_unhealthy` Issues per Pod for both device-plugin and DRA devices. See [Health monitor faults](nodes.md#health-monitor-faults).
-- **Blocking GPU taint diagnosis:** When a Pod fails to schedule due to an untolerated taint (such as `nvidia.com/gpu=present:NoSchedule`), scheduling Issues and MCP `diagnose` name the blocking taint(s) and compare them against the Pod's tolerations — or name an untolerated permanent taint on a pinned Karpenter NodePool. See [`diagnose` evidence limits](mcp.md#diagnose-evidence-limits).
+- **Blocking GPU taint diagnosis:** When a Pod fails to schedule due to an untolerated taint (such as `nvidia.com/gpu=present:NoSchedule`), scheduling Issues and MCP `diagnose` name the blocking taint(s) and compare them against the Pod's tolerations — or name an untolerated permanent taint on a pinned Karpenter NodePool. A health monitor's quarantine taint is never something to tolerate: the Pod waits for healthy capacity, and a node NVSentinel cordoned is never something to uncordon while its fault lasts ([Health monitor faults](nodes.md#health-monitor-faults)). See [`diagnose` evidence limits](mcp.md#diagnose-evidence-limits).
 - **Applications Overview GPU requests:** `GET /api/applications` and `GET /api/applications/{key}` include unit-honest accelerator request summaries (`accelerators`, `acceleratorRequests`, `acceleratorPodsIncomplete`) reusing Radar's canonical `pkg/accelerators` units so GPUs, MIG slices, TPUs, and AWS Neuron devices are never blended. **Applications** detail Overview renders an accelerator summary row (hidden on CPU-only apps) with links directly to each workload's **Metrics** tab, and flags partial Pod visibility instead of fabricating zeros.
 
 ## API Contract (`FeatureCapabilities.gpuWorkspace`)
```

**File**: `docs/mcp.md` (modified, +1/-1)
```diff
@@ -859,7 +859,7 @@ Warning events in workload `diagnose` exclude events whose `involvedObject.uid`
 
 When a pending Pod's selector or node affinity matches a Ready Karpenter NodePool, `diagnose` aligns `startupBlockers` and `relatedIssues` to the pool's provisioning status and adds `capacityProvisioning` (`targetPools`, per-pool `pools` failure counts and reasons containing only target pools with observed failures in the trailing 30-minute activity window — omitted when zero failures are observed or history is unavailable — with `reasons[]` carrying `{reason, count}` failure-observation counts per pool, up to 8 bounded `recentEvents` with `recentEventsTruncated` when more exist, string enum `historyUnavailable` set to `"timeline_unavailable"` or `"timeline_query_failed"` when timeline history cannot be read, and boolean `historyTruncated` when timeline history is bounded). When a pending Pod explicitly pins an existing Karpenter NodePool that is `NotReady` or requires permanent taint tolerations the Pod lacks, `diagnose` surfaces that causal diagnosis in `startupBlockers` and `relatedIssues` without attaching launch-failure history in `capacityProvisioning`. The scheduler doesn't retry a Pod right away when a node it can't use joins or when a node leaves, so when its verdict includes tainted or cordoned nodes, the pinned-pool diagnosis judges the pool against the nodes the cluster has now, not the count in the verdict: it applies only while no node carries the pool's label and no node is still registering with Karpenter without a pool label. The "0/N nodes available" in the message is the scheduler's count at its last attempt. Pinned-pool diagnoses require permission to list Karpenter `NodePools` (plus `Nodes` when live node inventory is checked to rule out cordoned or tainted target nodes); launch-history evidence additionally requires listing `NodeClaims` and cluster `Events` as applicable. Callers lacking the required reads see degraded blockers without leaking unread pool or launch-failure data.
 
-When the scheduler names an untolerated taint, the blocker's `cause` compares it with the Pod's tolerations, for example "Blocking taint nvidia.com/gpu=present:NoSchedule. This Pod has no toleration for it." Older schedulers name the taint's key and value; newer ones say only "untolerated taint(s)", so the taints come from the cached nodes the Pod targets through its nodeSelector and required node affinity, leaving out node lifecycle taints. The effect comes from those nodes (`NoSchedule` or `NoExecute`; `PreferNoSchedule` never blocks) and is left out when they disagree or none is cached; a taint the scheduler names that only nodes the Pod doesn't target carry is not named. At most three taints are named. Issues carries the same text as its `cause`. When a Karpenter NodePool diagnosis applies instead (the provisioning status above, or a single NodePool the Pod pins that is NotReady or declares a taint the Pod doesn't tolerate), its cause replaces this one. A caller who can't list NodePools then gets the taints the scheduler named for the provisioning status, and no cause for a pinned NodePool. A caller who can't list Nodes gets only the taints the scheduler named, without their effect.
+When the scheduler names an untolerated taint, the blocker's `cause` compares it with the Pod's tolerations, for example "Blocking taint nvidia.com/gpu=present:NoSchedule. This Pod has no toleration for it." Older schedulers name the taint's key and value; newer ones say only "untolerated taint(s)", so the taints come from the cached nodes the Pod targets through its nodeSelector and required node affinity, leaving out node lifecycle taints. The effect comes from those nodes (`NoSchedule` or `NoExecute`; `PreferNoSchedule` never blocks) and is left out when they disagree or none is cached; a taint the scheduler names that only nodes the Pod doesn't target carry is not named. A taint a health monitor put on the node to quarantine it says so instead, and the action then never suggests tolerating or removing it (see [Health monitor faults](nodes.md#health-monitor-faults)). A target node NVSentinel cordoned is named in the `cause` too, and the action advises against uncordoning it until its fault is fixed; a caller who can't list Nodes gets neither. At most three taints are named. Issues carries the same text as its `cause`. When a Karpenter NodePool diagnosis applies instead (the provisioning status above, or a single NodePool the Pod pins that is NotReady or declares a taint the Pod doesn't tolerate), its cause replaces this one. A caller who can't list NodePools then gets the taints the scheduler named for the provisioning status, and no cause for a pinned NodePool. A caller who can't list Nodes gets only the taints the scheduler named, without their effect; when it names none, there is no `cause`, and the action says Radar can't tell which taint blocks the Pod and to ask someone who can see the nodes before adding a tolerat
```

**File**: `docs/nodes.md` (modified, +19/-0)
```diff
@@ -35,6 +35,25 @@ Critical faults point at the reviewed `core/Node/cordon` action (omitted once th
 
 The GPUs Devices list offers the same reviewed Cordon, Uncordon and Drain on every GPU node row, with the safety rules above enforced both in the UI and server-side by the reviewed actions: Drain is disabled and refused while NVSentinel owns evacuation (`drain-failed` and `drain-stopped` allow manual drain), and every entry is disabled and refused on a node being removed (a pending HyperPod replacement keeps them), but Drain is not limited to NVSentinel and EKS faults or to faulted nodes. See [GPUs](gpus.md).
 
+A Pending Pod blocked by a quarantine taint is never advised to tolerate or remove it: the scheduling diagnosis says what the taint marks, names a node whose fault has its own Issue, and says the Pod waits for healthy capacity when every candidate node is quarantined (control-plane nodes are candidates only for a Pod that targets nothing else). Every other taint keeps the usual advice.
+
+The same goes for a node NVSentinel cordoned, which most of its default rulesets do instead of tainting, for callers who can list Nodes: the diagnosis names the node, says NVSentinel cordoned it for a fault, and advises against uncordoning it until the fault is fixed. It uses the Node page's rule for "Cordoned by NVSentinel" and also leaves out a dry run, which never cordons. A node somebody else cordoned keeps the usual advice. Beside a node either kind of quarantine holds, a cordoned or not-ready node is named, so the advice to uncordon or recover covers only that node. A caller who can't list Nodes gets the usual advice, since the scheduler says only "node(s) were unschedulable".
+
+Radar recognises a quarantine taint in two ways:
+
+- **NVSentinel's own record on the node**, for callers who can list Nodes: a taint listed in `quarantineHealthEventAppliedTaints` that the node still carries, whatever its key. The record speaks for its own node only: the same taint on another node is ordinary there, though a Pod that targets both still gets no advice to tolerate it. A dry run, a quarantine that ended and a taint that was there before the quarantine don't count.
+- **Known taints** (`NodeQuarantineTaints` in `pkg/health/node_faults.go`), for everyone when the scheduler's message names the taint. Newer schedulers say only "untolerated taint(s)", so a caller who can't list Nodes is told Radar can't tell which taint blocks the Pod, and to ask someone who can see the nodes before adding a toleration.
+
+| Applied by | Taint | Marks a node |
+| --- | --- | --- |
+| NVSentinel rulesets, with the keys its docs suggest (most default rulesets only cordon) | `nvidia.com/gpu-error`, `nvidia.com/gpu-xid-error`, `nvidia.com/gpu-nvlink-error`, `nvidia.com/syslog-xid-error` | quarantined for a GPU fault |
+| NVSentinel, by default | `nvsentinel.dgxc.nvidia.com/nvcre-cert-failed` | that failed NVIDIA's cluster readiness certification (certification workloads tolerate it on purpose) |
+| NVSentinel janitor | `nvsentinel.dgxc.nvidia.com/external-remediation` | handed over for repair |
+| SageMaker HyperPod | `sagemaker.amazonaws.com/node-health-status=Unschedulable` | held back for a detected fault or a deep health check |
+| Karpenter node repair | `karpenter.sh/rebooting` | being rebooted to repair it |
+
+The EKS node monitoring agent, AKS and node-problem-detector document no fault taint of their own. `karpenter.sh/disrupted` and AKS's `remediator.kubernetes.azure.com/unschedulable` are not listed: consolidation and scheduled VM events add them too. A Karpenter NodePool that declares one of these taints itself keeps the toleration advice while it has no node.
+
 Wherever Radar colors conditions (the Node page, Diagnose evidence), a listed condition in its fault status reads as a fault (critical in red and counted as failing, warning in amber) and in its other boolean status as healthy (`Unknown` reads as unknown, not recovered); `packages/k8s-ui/src/utils/node-faults.ts` mirrors the table and is checked against the same file. Faults do not change the node's status chip. Capacity above allocatable is shown on the Node page as a neutral fact ("2 of 8 not allocatable").
 
 Every Pod on a faulted node shows the fault in a banner on its page, read from the Node's own Issues (`/api/issues/resource/nodes/_/{node}`), so only a caller who can read the Node sees it; for anyone else that read is refused and the page shows nothing. The Pod's own Issues and every Issues list stay as they are.
```

**File**: `internal/k8s/detect_scheduling.go` (modified, +90/-24)
```diff
@@ -29,6 +29,7 @@ import (
 	capacitymodel "github.com/skyhook-io/radar/internal/capacity"
 	pkgauth "github.com/skyhook-io/radar/pkg/auth"
 	"github.com/skyhook-io/radar/pkg/gkedisk"
+	"github.com/skyhook-io/radar/pkg/health"
 	"github.com/skyhook-io/radar/pkg/issuesapi"
 	"github.com/skyhook-io/radar/pkg/k8score"
 	"github.com/skyhook-io/radar/pkg/karpenter"
@@ -116,6 +117,12 @@ type NodeFacts struct {
 	Name   string
 	Labels map[string]string
 	Taints []corev1.Taint
+	// NVSentinelTaints are the Taints NVSentinel applied to quarantine the node.
+	NVSentinelTaints []corev1.Taint
+	// Cordoned: the node is unschedulable. NVSentinelCordoned: NVSentinel did it.
+	Cordoned, NVSentinelCordoned bool
+	// Faulted: a known health monitor reports a fault, which has its own Issue.
+	Faulted bool
 }
 
 // MatchExpr is a node-affinity match expression (key, operator, values).
@@ -416,6 +423,7 @@ func detectSchedulingProblemsInScope(ctx context.Context, cache *ResourceCache,
 			ownerGroup, ownerKind, ownerName := podOwnerKindName(cache, pod)
 			total, reasons := parseSchedulerMessage(cond.Message)
 			vol := volumePlacementFor(cache, pod, pods, ownerKind, ownerName, reasons)
+			nodeReasons := withNVSentinelCordonReason(pod, cond.Message, reasons, nodes)
 			pools := karpenterPools()
 			var karpenterProv *KarpenterPoolProvisioning
 			var karpenterPinned *KarpenterPinnedPoolDiagnosis
@@ -426,14 +434,24 @@ func detectSchedulingProblemsInScope(ctx context.Context, cache *ResourceCache,
 					karpenterPinned, karpenterPinnedCheckedNodes = matchKarpenterPinnedPoolBlocker(pod, total, reasons, allNodes, pools)
 				}
 			}
-			taintCause := taintToleranceCause(pod, reasons, nodes)
+			taintCause := taintToleranceCause(pod, nodeReasons, nodes)
 			podTaintCause := taintToleranceCause(pod, reasons, nil)
+			if cordonCause, pointer := nvsentinelCordonCause(pod, nodeReasons, nodes); cordonCause != "" {
+				if strings.Contains(taintCause, pointer) {
+					pointer = ""
+				}
+				taintCause = strings.TrimSpace(taintCause + " " + cordonCause + pointer)
+			}
 			// The scheduler diagnosis as each caller can be told it. Node labels
 			// and taints, and where a PersistentVolume attaches, come from
 			// cluster-scoped objects the Pod's own verdict doesn't name.
 			schedulerDiagnosis := func(nodeCause, podCause string) *issuesapi.DegradedFinding {
 				form := func(nodes []NodeFacts, vol *volumePlacement, cause string) *issuesapi.DegradedFinding {
-					message, action := diagnoseParsedUnschedulable(pod, cond.Message, total, reasons, nodes, vol)
+					visibleReasons := reasons
+					if nodes != nil {
+						visibleReasons = nodeReasons
+					}
+					message, action := diagnoseParsedUnschedulable(pod, cond.Message, total, visibleReasons, nodes, nodes != nil && nodesLoaded, vol)
 					return &issuesapi.DegradedFinding{Message: message, Cause: cause, Action: action, KeepSubjectOnset: true}
 				}
 				unplaced := vol.withoutPersistentVolume()
@@ -624,21 +642,28 @@ func schedulingSeverity(d time.Duration) string {
 // confidently actionable (Other / unparseable verdict).
 const genericUnschedulableAction = "Use the scheduler message to decide: free or add capacity, or fix the pod's nodeSelector / affinity / tolerations so it matches an available node."
 
+// unknownTaintAction is the advice when the scheduler names no taint and no
+// node says which one it is: it may be a health monitor's quarantine.
+const unknownTaintAction = "Radar can't tell which taint blocks this Pod. Ask someone who can see the nodes what it's for before adding a toleration: some taints mark a faulty node."
+
 // diagnoseUnschedulable parses the scheduler verdict ONCE and returns both the
 // operator-facing message and a targeted next-step action, so the two can't be
 // derived from different parses. Pure over its inputs.
 func diagnoseUnschedulable(pod *corev1.Pod, schedMsg string, nodes []NodeFacts) (message, action string) {
 	total, reasons := parseSchedulerMessage(schedMsg)
-	return diagnoseParsedUnschedulable(pod, schedMsg, total, reasons, nodes, nil)
+	return diagnoseParsedUnschedulable(pod, schedMsg, total, reasons, nodes, true, nil)
 }
 
 // diagnoseParsedUnschedulable renders an already-parsed verdict. vol, when
 // set, names the PersistentVolume pinning the pod ahead of the scheduler
 // summary, and a rollout deadlock replaces the per-class action.
-func diagnoseParsedUnschedulable(pod *corev1.Pod, schedMsg string, total int, reasons []SchedulingReason, nodes []NodeFacts, vol *volumePlacement) (message, action string) {
-	sc := schedulingContext{defaultOrder: usesDefaultScheduler(pod)}
+func diagnoseParsedUnschedulable(pod *corev1.Pod, schedMsg string, total int, reasons []SchedulingReason, nodes []NodeFacts, nodesLoaded bool, vol *volumePlacement) (message, action string) {
+	sc := schedulingContext{defaultOrder: usesDefaultScheduler(pod), noNodes: len(nodes) == 0}
 	message, sc.selectorUnsatisfiable = renderUnschedulableMessage(pod, sch
```

**File**: `internal/k8s/detect_scheduling_cordon_test.go` (added, +200/-0)
```diff
@@ -0,0 +1,200 @@
+package k8s
+
+import (
+	"testing"
+
+	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/types"
+	"k8s.io/client-go/kubernetes/fake"
+
+	"github.com/skyhook-io/radar/pkg/karpenter"
+)
+
+func leaveCordon(node string) string {
+	return "Don't uncordon node " + node + " until its fault is fixed: NVSentinel cordoned it and may cordon it again while the fault lasts."
+}
+
+func TestDetectSchedulingProblems_NVSentinelCordons(t *testing.T) {
+	defer ResetTestState()
+	seedKarpenterNodePoolsForTest(t, testReadyGPUNodePool("gpu-ready"), testReadyEC2NodeClass("playground-al2023"))
+
+	event := map[string]string{"quarantineHealthEvent": `[{"checkName":"GpuMemWatch"}]`, "quarantineHealthEventIsCordoned": "True"}
+	with := func(k, v string) map[string]string {
+		return map[string]string{"quarantineHealthEvent": event["quarantineHealthEvent"], "quarantineHealthEventIsCordoned": "True", k: v}
+	}
+	taint := func(key, value string) corev1.Taint {
+		return corev1.Taint{Key: key, Value: value, Effect: corev1.TaintEffectNoSchedule}
+	}
+	node := func(group, name string, annotations map[string]string, cordoned bool, taints ...corev1.Taint) *corev1.Node {
+		if cordoned {
+			taints = append(taints, taint(corev1.TaintNodeUnschedulable, ""))
+		}
+		return &corev1.Node{
+			ObjectMeta: metav1.ObjectMeta{Name: name, Labels: map[string]string{"group": group}, Annotations: annotations},
+			Spec:       corev1.NodeSpec{Unschedulable: cordoned, Taints: taints},
+		}
+	}
+	faulty := func(n *corev1.Node) *corev1.Node {
+		n.Status.Conditions = []corev1.NodeCondition{{Type: "GpuMemWatch", Status: corev1.ConditionTrue}}
+		return n
+	}
+	quarantine, team, notReady := taint("nvidia.com/gpu-error", "true"), taint("team", "a"), taint(corev1.TaintNodeNotReady, "")
+	pool := node("pool", "pool-1", event, true)
+	pool.Labels[karpenter.NodePoolLabelKey] = "gpu-ready"
+	cs := fake.NewClientset()
+	for _, n := range []*corev1.Node{
+		faulty(node("nvs", "nvs-1", event, true)),
+		node("nvs2", "nvs2-1", event, true), node("nvs2", "nvs2-2", event, true),
+		node("person", "person-1", nil, true),
+		node("before", "before-1", with("quarantineHealthEventCordonPreExisting", "True"), true),
+		node("dry", "dry-1", with("quarantineHealthEventDryRun", "True"), true),
+		node("mixed", "mixed-1", event, true), faulty(node("mixed", "mixed-2", nil, true)),
+		faulty(node("both", "both-1", event, true, quarantine)),
+		faulty(node("tainted", "tainted-1", event, true)), faulty(node("tainted", "tainted-2", nil, false, quarantine)),
+		faulty(node("same", "same-1", event, true, quarantine)), node("same", "same-2", nil, false, quarantine),
+		node("notready", "notready-1", event, true), node("notready", "notready-2", nil, false, notReady),
+		node("ordinary", "ordinary-1", event, true), node("ordinary", "ordinary-2", nil, false, team),
+		node("full", "full-1", event, true), node("full", "full-2", nil, false),
+		pool,
+	} {
+		if _, err := cs.CoreV1().Nodes().Create(t.Context(), n, metav1.CreateOptions{}); err != nil {
+			t.Fatal(err)
+		}
+	}
+
+	const (
+		unavailable = "Candidate nodes are unavailable (cordoned, not-ready, or reserved by a taint) — uncordon/recover a node, or tolerate the reservation taint."
+		more        = " More than one constraint blocks scheduling — the message lists them all."
+		early       = "Some nodes were rejected before the nodeSelector/affinity check. If they're the pod's target nodes, they're cordoned, not ready, or reserved by a taint — uncordon or recover one, or tolerate the reservation taint. Otherwise, no node matches the pod's nodeSelector/affinity — relax it, or label (or add) a matching node."
+		cordonOne   = "0/1 nodes are available: 1 node(s) were unschedulable."
+		noClaims    = " no new claims to deallocate, preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling."
+		cordonTwo   = "0/2 nodes are available: 2 node(s) were unschedulable."
+		cpu         = "Candidate nodes don't have enough cpu — lower the pod's cpu request, free capacity, or add nodes."
+		gpuFault    = "Blocking taint nvidia.com/gpu-error=true:NoSchedule marks a node quarantined for a GPU fault. It isn't a valid target for a regular workload."
+		noTeam      = "Blocking taint team=a:NoSchedule. This Pod has no toleration for it."
+		tolerate    = `Add a toleration for taint "team", or remove it from the target nodes.`
+	)
+	cordoned := func(node string) string { return "Node " + node + " is cordoned by NVSentinel for a fault." }
+	pointer := func(node string) string { return " Node " + node + " has a fault Issue with the details." }
+
+	tests := []struct {
+		name, group, verdict string
+		cause, action        string
+		podCause, podAction  string
+	}{
+		{"nvsentinel", "nvs", cordonOne,
+			cordoned("nvs-1") + pointer("nvs-1"), leaveCordon("nvs-1") + " " + waitsForCapacity, "", unavailable},
+		{"nvsentinel-beside-other-nodes", "nvs", "0/9 nodes are
```

**File**: `internal/k8s/detect_scheduling_node_access_test.go` (modified, +6/-2)
```diff
@@ -183,8 +183,12 @@ func TestDetectSchedulingProblems_VolumePlacementRequiresListPersistentVolumes(t
 			{[]string{"nodes", "persistentvolumes"}, where + tt.summary, tt.nodeCause},
 		} {
 			got := told(p, caller.reads...)
-			if got == nil || got.Message != caller.message || got.Cause != caller.cause || got.Action != p.Action {
-				t.Errorf("%s with %v: got %+v, want message %q cause %q", tt.pod, caller.reads, got, caller.message, caller.cause)
+			wantAction := p.Action
+			if tt.pod == "tainted" && !slices.Contains(caller.reads, "nodes") {
+				wantAction = unknownTaintAction + " More than one constraint blocks scheduling — the message lists them all."
+			}
+			if got == nil || got.Message != caller.message || got.Cause != caller.cause || got.Action != wantAction {
+				t.Errorf("%s with %v: got %+v, want message %q cause %q action %q", tt.pod, caller.reads, got, caller.message, caller.cause, wantAction)
 			}
 		}
 	}
```

**File**: `internal/k8s/detect_scheduling_quarantine_test.go` (added, +361/-0)
```diff
@@ -0,0 +1,361 @@
+package k8s
+
+import (
+	"strings"
+	"testing"
+
+	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
+	"k8s.io/apimachinery/pkg/types"
+	"k8s.io/client-go/kubernetes/fake"
+
+	"github.com/skyhook-io/radar/pkg/karpenter"
+)
+
+const (
+	waitsForCapacity = "Every candidate node is quarantined, so the Pod waits for healthy capacity: a repaired node or a new one."
+	unknownTaint     = "Radar can't tell which taint blocks this Pod. Ask someone who can see the nodes what it's for before adding a toleration: some taints mark a faulty node."
+	unnamedTaints    = "Add a toleration for the blocking taint(s), or remove them from the target nodes."
+)
+
+func leaveTaint(key string) string {
+	return `Don't tolerate or remove quarantine taint "` + key + `" for a regular workload: it keeps Pods off a node that isn't fit to run them.`
+}
+
+func TestDetectSchedulingProblems_QuarantineTaints(t *testing.T) {
+	defer ResetTestState()
+	declared := &unstructured.Unstructured{Object: map[string]any{
+		"apiVersion": karpenter.APIVersionV1, "kind": karpenter.NodePoolKind,
+		"metadata": map[string]any{"name": "reserved", "generation": int64(1)},
+		"spec": map[string]any{"template": map[string]any{"spec": map[string]any{
+			"nodeClassRef": map[string]any{"group": "karpenter.k8s.aws", "kind": "EC2NodeClass", "name": "playground-al2023"},
+			"taints":       []any{map[string]any{"key": "nvidia.com/gpu-error", "value": "true", "effect": "NoSchedule"}},
+		}}},
+		"status": map[string]any{"conditions": []any{map[string]any{"type": "Ready", "status": "True", "observedGeneration": int64(1)}}},
+	}}
+	seedKarpenterNodePoolsForTest(t, declared, testReadyGPUNodePool("gpu-ready"), testReadyEC2NodeClass("playground-al2023"))
+
+	taint := func(key, value string) corev1.Taint {
+		return corev1.Taint{Key: key, Value: value, Effect: corev1.TaintEffectNoSchedule}
+	}
+	applied := func(taints string) map[string]string {
+		return map[string]string{"quarantineHealthEvent": `[{"checkName":"GpuMemWatch"}]`, "quarantineHealthEventAppliedTaints": taints}
+	}
+	node := func(name, group string, annotations map[string]string, taints ...corev1.Taint) *corev1.Node {
+		return &corev1.Node{
+			ObjectMeta: metav1.ObjectMeta{Name: name, Labels: map[string]string{"group": group}, Annotations: annotations},
+			Spec:       corev1.NodeSpec{Taints: taints},
+		}
+	}
+	known, gpu, custom := taint("nvidia.com/gpu-error", "true"), taint("nvidia.com/gpu", "present"), taint("acme.io/bad-node", "true")
+	const customApplied = `[{"key":"acme.io/bad-node","value":"true","effect":"NoSchedule","preExisting":false}]`
+	faulty := node("known-1", "known", nil, known)
+	faulty.Status.Conditions = []corev1.NodeCondition{{Type: "GpuMemWatch", Status: corev1.ConditionTrue}}
+	otherFault := node("shared-2", "shared", nil, custom)
+	otherFault.Status.Conditions = faulty.Status.Conditions
+	dryRun := applied(`[{"key":"acme.io/dry-run","value":"true","effect":"NoSchedule","preExisting":false}]`)
+	dryRun["quarantineHealthEventDryRun"] = "True"
+	nodes := []*corev1.Node{
+		faulty,
+		node("custom-1", "custom", applied(customApplied), custom),
+		node("site-1", "site", nil, custom),
+		node("shared-1", "shared", applied(customApplied), custom),
+		otherFault,
+		node("both-1", "both", nil, known, gpu),
+		node("two-1", "two", nil, known, taint("team", "a"), gpu),
+		node("some-1", "some", nil, known),
+		node("some-2", "some", nil, gpu),
+		node("open-1", "open", nil, known),
+		node("open-2", "open", nil),
+		node("cpu-1", "cpu", nil),
+		node("left-1", "left", applied(`[{"key":"acme.io/gone","value":"true","effect":"NoSchedule","preExisting":false}]`), gpu),
+		node("ended-1", "ended", map[string]string{"quarantineHealthEventAppliedTaints": `[{"key":"acme.io/ended","value":"true","effect":"NoSchedule"}]`}, taint("acme.io/ended", "true")),
+		node("dry-1", "dry", dryRun, taint("acme.io/dry-run", "true")),
+		node("own-1", "own", applied(`[{"key":"acme.io/own","value":"true","effect":"NoSchedule","preExisting":true}]`), taint("acme.io/own", "true")),
+		node("ordinary-1", "ordinary", nil, gpu),
+		node("pool-1", "pool", nil, known),
+	}
+	nodes[len(nodes)-1].Labels[karpenter.NodePoolLabelKey] = "gpu-ready"
+
+	const (
+		unnamed   = "0/1 nodes are available: 1 node(s) had untolerated taint(s)."
+		fault     = "Blocking taint nvidia.com/gpu-error=true:NoSchedule marks a node quarantined for a GPU fault. It isn't a valid target for a regular workload."
+		faultPod  = "Blocking taint nvidia.com/gpu-error=true marks a node quarantined for a GPU fault. It isn't a valid target for a regular workload."
+		tolerate  = `Add a toleration for taint "nvidia.com/gpu", or remove it from the target nodes.`
+		noTol     = "Blocking taint nvidia.com/gpu=present:NoSchedule. This Pod has no toleration for it."
+		selector  = "No node matches the pod's nodeSelector/affinity — relax it, or label (or ad
```

**File**: `internal/k8s/detect_scheduling_taint_karpenter_test.go` (modified, +6/-4)
```diff
@@ -142,12 +142,14 @@ func TestDetectSchedulingProblems_BlockingTaintBesidePinnedNodePool(t *testing.T
 			wantNodesRead: true,
 		},
 		{
-			name: "another filter also rejects nodes and the count differs",
-			pod:  mkPod("other-blocker", tooSmall, corev1.PodSpec{NodeSelector: map[string]string{karpenter.NodePoolLabelKey: "gpu-tainted"}}),
+			name:          "another filter also rejects nodes and the count differs",
+			pod:           mkPod("other-blocker", tooSmall, corev1.PodSpec{NodeSelector: map[string]string{karpenter.NodePoolLabelKey: "gpu-tainted"}}),
+			wantNodesRead: true,
 		},
 		{
-			name: "NodePool is healthy and tolerated and the count differs",
-			pod:  mkPod("healthy-pool", offPool, corev1.PodSpec{NodeSelector: map[string]string{karpenter.NodePoolLabelKey: "gpu-tainted"}, Tolerations: gpuToleration}),
+			name:          "NodePool is healthy and tolerated and the count differs",
+			pod:           mkPod("healthy-pool", offPool, corev1.PodSpec{NodeSelector: map[string]string{karpenter.NodePoolLabelKey: "gpu-tainted"}, Tolerations: gpuToleration}),
+			wantNodesRead: true,
 		},
 	}
 
```

---

### Incident Patch 2: `d08039e5` (2026-12-24)
**Commit Message**: fix(issues,mcp): keep volume placement and node platform from callers who can't list them (#3448)

Part 2 of 2. Base: #3441.

## Description

Two places still showed cluster details to people who aren't allowed to
see them.

**Where a volume can attach.** When a Pod couldn't be scheduled because
of its storage, anyone who could see the Pod was told which
PersistentVolume it uses and which zone or nodes that volume attaches
to. This now needs permission to list PersistentVolumes, separately from
listing Nodes. Without it, the scheduler's own message is shown:

| Before | After, without PersistentVolume access |
|---|---|
| PVC "data": PersistentVolume pv-data only attaches on nodes with
zone=…; 1 node(s) volume node-affinity conflict, … | 1 node(s) volume
node-affinity conflict, … |

The rollout-deadlock diagnosis and its advice stay for everyone; only
the sentence about where the volume attaches is removed.

**Node OS and architecture.** The MCP tool `get_runtime_versions` used
each Node's real platform for callers who can't list Nodes. For them the
platform is now assumed and marked as such, with no fixed-or-not
verdict, the same as when a Node can't be read.

People with both per

**File**: `internal/issues/scheduling_volume_evidence_test.go` (added, +80/-0)
```diff
@@ -0,0 +1,80 @@
+package issues
+
+import (
+	"strings"
+	"testing"
+	"time"
+
+	appsv1 "k8s.io/api/apps/v1"
+	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/runtime"
+	"k8s.io/apimachinery/pkg/types"
+	"k8s.io/client-go/kubernetes/fake"
+
+	"github.com/skyhook-io/radar/internal/k8s"
+)
+
+// A workload row needs every replica's reads but tells only its
+// representative's text, so a caller missing another replica's read must still
+// get all of the representative's text it can read.
+func TestGroupedSchedulingKeepsWhatTheCallerCanRead(t *testing.T) {
+	const (
+		selectorVerdict = "0/1 nodes are available: 1 node(s) didn't match Pod's node affinity/selector."
+		volumeVerdict   = "0/1 nodes are available: 1 node(s) didn't match PersistentVolume's node affinity."
+	)
+	for _, tt := range []struct {
+		name          string
+		first, second string
+		has, denied   string
+	}{
+		{"node text represents, without PersistentVolumes", selectorVerdict, volumeVerdict, "node-label", "persistentvolumes"},
+		{"volume text represents, without Nodes", volumeVerdict, selectorVerdict, "volume-zone", "nodes"},
+	} {
+		t.Run(tt.name, func(t *testing.T) {
+			defer k8s.ResetTestState()
+			objs := []runtime.Object{
+				&appsv1.StatefulSet{ObjectMeta: metav1.ObjectMeta{Name: "db", Namespace: "data", UID: "sts"}},
+				&corev1.Node{ObjectMeta: metav1.ObjectMeta{Name: "n1", Labels: map[string]string{"pool": "node-label"}}},
+				&corev1.PersistentVolume{ObjectMeta: metav1.ObjectMeta{Name: "pv-1"},
+					Spec: corev1.PersistentVolumeSpec{NodeAffinity: &corev1.VolumeNodeAffinity{Required: &corev1.NodeSelector{
+						NodeSelectorTerms: []corev1.NodeSelectorTerm{{MatchExpressions: []corev1.NodeSelectorRequirement{{Key: "zone", Operator: corev1.NodeSelectorOpIn, Values: []string{"volume-zone"}}}}},
+					}}}},
+				&corev1.PersistentVolumeClaim{ObjectMeta: metav1.ObjectMeta{Name: "data", Namespace: "data"},
+					Spec: corev1.PersistentVolumeClaimSpec{VolumeName: "pv-1"}, Status: corev1.PersistentVolumeClaimStatus{Phase: corev1.ClaimBound}},
+			}
+			now := time.Now()
+			for name, verdict := range map[string]string{"db-0": tt.first, "db-1": tt.second} {
+				objs = append(objs, &corev1.Pod{
+					ObjectMeta: metav1.ObjectMeta{Name: name, Namespace: "data", UID: types.UID(name), CreationTimestamp: metav1.NewTime(now.Add(-time.Hour)),
+						OwnerReferences: []metav1.OwnerReference{{APIVersion: "apps/v1", Kind: "StatefulSet", Name: "db", UID: "sts", Controller: new(true)}}},
+					Spec: corev1.PodSpec{NodeSelector: map[string]string{"pool": "absent"},
+						Volumes: []corev1.Volume{{Name: "data", VolumeSource: corev1.VolumeSource{PersistentVolumeClaim: &corev1.PersistentVolumeClaimVolumeSource{ClaimName: "data"}}}}},
+					Status: corev1.PodStatus{Phase: corev1.PodPending, Conditions: []corev1.PodCondition{{
+						Type: corev1.PodScheduled, Status: corev1.ConditionFalse, Reason: corev1.PodReasonUnschedulable, Message: verdict,
+						LastTransitionTime: metav1.NewTime(now.Add(-time.Hour)),
+					}}},
+				})
+			}
+			if err := k8s.InitTestResourceCache(fake.NewClientset(objs...)); err != nil {
+				t.Fatal(err)
+			}
+			var flat []Issue
+			for _, d := range k8s.DetectSchedulingProblems(k8s.GetResourceCache(), "data") {
+				flat = append(flat, fromProblem(d, now, SourceScheduling))
+			}
+			grouped := GroupIssues(flat)
+			if len(flat) != 2 || len(grouped) != 1 || !strings.Contains(grouped[0].Message, tt.has) {
+				t.Fatalf("grouped = %+v, want one row naming %q", grouped, tt.has)
+			}
+			shown, ok := ForEvidence(grouped[0], func(r EvidenceRead) bool { return r.Resource != tt.denied }, false)
+			if !ok || shown.Message != grouped[0].Message {
+				t.Errorf("without %s: message = %q (shown %v), want %q", tt.denied, shown.Message, ok, grouped[0].Message)
+			}
+			shown, ok = ForEvidence(grouped[0], func(EvidenceRead) bool { return false }, false)
+			if !ok || strings.Contains(shown.Message, tt.has) || !strings.Contains(shown.Message, "0/1 nodes available") {
+				t.Errorf("without either: message = %q (shown %v), want only the scheduler's verdict", shown.Message, ok)
+			}
+		})
+	}
+}
```

**File**: `internal/k8s/detect_scheduling.go` (modified, +47/-28)
```diff
@@ -416,8 +416,6 @@ func detectSchedulingProblemsInScope(ctx context.Context, cache *ResourceCache,
 			ownerGroup, ownerKind, ownerName := podOwnerKindName(cache, pod)
 			total, reasons := parseSchedulerMessage(cond.Message)
 			vol := volumePlacementFor(cache, pod, pods, ownerKind, ownerName, reasons)
-			schedMessage, schedAction := diagnoseParsedUnschedulable(pod, cond.Message, total, reasons, nodes, vol)
-			podMessage, podAction := diagnoseParsedUnschedulable(pod, cond.Message, total, reasons, nil, vol)
 			pools := karpenterPools()
 			var karpenterProv *KarpenterPoolProvisioning
 			var karpenterPinned *KarpenterPinnedPoolDiagnosis
@@ -430,15 +428,45 @@ func detectSchedulingProblemsInScope(ctx context.Context, cache *ResourceCache,
 			}
 			taintCause := taintToleranceCause(pod, reasons, nodes)
 			podTaintCause := taintToleranceCause(pod, reasons, nil)
+			// The scheduler diagnosis as each caller can be told it. Node labels
+			// and taints, and where a PersistentVolume attaches, come from
+			// cluster-scoped objects the Pod's own verdict doesn't name.
+			schedulerDiagnosis := func(nodeCause, podCause string) *issuesapi.DegradedFinding {
+				form := func(nodes []NodeFacts, vol *volumePlacement, cause string) *issuesapi.DegradedFinding {
+					message, action := diagnoseParsedUnschedulable(pod, cond.Message, total, reasons, nodes, vol)
+					return &issuesapi.DegradedFinding{Message: message, Cause: cause, Action: action, KeepSubjectOnset: true}
+				}
+				unplaced := vol.withoutPersistentVolume()
+				podOnly, withNodes := form(nil, unplaced, podCause), form(nodes, unplaced, nodeCause)
+				nodeDerived := withNodes.Message != podOnly.Message || withNodes.Action != podOnly.Action || nodeCause != podCause
+				volumeDerived := vol != nil && len(vol.terms) > 0
+				told := podOnly
+				if volumeDerived {
+					withVolume := form(nil, vol, podCause)
+					withVolume.RequiredReads, withVolume.Degraded = listPersistentVolumesRead, told
+					told = withVolume
+				}
+				if nodeDerived {
+					withNodes.RequiredReads, withNodes.Degraded = listNodesRead, told
+					told = withNodes
+				}
+				if nodeDerived && volumeDerived {
+					withBoth := form(nodes, vol, nodeCause)
+					withBoth.RequiredReads, withBoth.Degraded = slices.Concat(listNodesRead, listPersistentVolumesRead), told
+					told = withBoth
+				}
+				return told
+			}
+			told := schedulerDiagnosis(taintCause, podTaintCause)
 			detection := Detection{
 				Kind:                       "Pod",
 				Namespace:                  pod.Namespace,
 				Name:                       pod.Name,
 				Severity:                   schedulingSeverity(dur),
 				Reason:                     "Unschedulable",
-				Action:                     schedAction,
-				Message:                    schedMessage,
-				Cause:                      taintCause,
+				Action:                     told.Action,
+				Message:                    told.Message,
+				Cause:                      told.Cause,
 				Age:                        timeutil.FormatAgeShort(ageDur),
 				AgeSeconds:                 int64(ageDur.Seconds()),
 				ResourceCreatedAt:          pod.CreationTimestamp.Time,
@@ -448,31 +476,19 @@ func detectSchedulingProblemsInScope(ctx context.Context, cache *ResourceCache,
 				CapacityRelevant:           podRequiresKarpenterNodePool(pod),
 				CapacityRelevantCorrelated: podEvaluatedAgainstKarpenterPools(pod, pools),
 			}
-			// Node labels and taints are cluster-scoped: a caller who can't list
-			// Nodes gets only what the Pod's own scheduler verdict names. Degraded
-			// is set even without the read, so a workload row folding pods
-			// with and without node-derived text can still be degraded.
-			detection.Degraded = &issuesapi.DegradedFinding{
-				Message:          podMessage,
-				Cause:            podTaintCause,
-				Action:           podAction,
-				KeepSubjectOnset: true,
-			}
-			nodeDerivedText := schedMessage != podMessage || schedAction != podAction
-			if nodeDerivedText || taintCause != podTaintCause {
-				detection.RequiredReads = listNodesRead
-			}
+			// Degraded starts at this row's own form, and is set even without
+			// reads: a workload row takes every member's reads but only its
+			// representative's forms, so a caller missing just another member's
+			// read must find all of this one there.
+			detection.RequiredReads, detection.Degraded = told.RequiredReads, told
 			// withoutKarpenter is the scheduler diagnosis for a caller who can't
-			// make a Karpenter diagnosis's reads. It has Node reads of its own.
+			// make a Karpenter diagnosis's reads.
 			withoutKarpenter := func(cause string) *issuesapi.DegradedFinding {
-				d := &issuesapi.DegradedFinding{Message: podMessage, Cause: cause, Action: podAction, KeepSubjectOnset: true, ClearRawMessage: true}
-				if !nodeDerivedText {
-					return d
-				}
-				return &issuesapi.DegradedFinding{
-					Message: schedMessage, Cause: cause, Action: schedAction, KeepSubjectOnset: true,
```

**File**: `internal/k8s/detect_scheduling_integration_test.go` (modified, +5/-0)
```diff
@@ -948,6 +948,11 @@ func TestDetectSchedulingProblems_PersistentVolumeRolloutDeadlock(t *testing.T)
 		if strings.Contains(p.Message, "selector") || strings.Contains(p.Action, "nodeSelector") {
 			t.Errorf("volume pin read as a node selector mismatch: %+v", p)
 		}
+		const withoutVolume = `Rollout deadlock: pod db-old-x1 from the previous ReplicaSet db-old still holds ReadWriteOnce PVC "data"; ` +
+			"2 node(s) volume node-affinity conflict, 1 node(s) pod anti-affinity conflict (0/3 nodes available)"
+		if got := told(p, "nodes"); got == nil || got.Message != withoutVolume || got.Action != p.Action {
+			t.Errorf("without PersistentVolumes: %+v, want the deadlock without where the volume attaches", got)
+		}
 	})
 
 	// Recreate never runs old and new pods together, so the same verdict is a
```

**File**: `internal/k8s/detect_scheduling_node_access_test.go` (modified, +77/-6)
```diff
@@ -1,6 +1,7 @@
 package k8s
 
 import (
+	"slices"
 	"strings"
 	"testing"
 	"time"
@@ -102,12 +103,9 @@ func TestDetectSchedulingProblems_NodeFactsRequireListNodes(t *testing.T) {
 			if got := p.KarpenterPoolProvisioning != nil || p.KarpenterPinnedPool != nil; got != tt.karpenter {
 				t.Fatalf("Karpenter diagnosis = %v, want %v", got, tt.karpenter)
 			}
-			message, reads, denied := p.Message, p.RequiredReads, p.Degraded
-			if tt.karpenter {
-				message, reads, denied = p.Degraded.Message, p.Degraded.RequiredReads, p.Degraded.Degraded
-			}
-			if !strings.Contains(message, tt.withNodes) || !requiresNodes(reads) {
-				t.Errorf("with Nodes: message = %q reads = %+v, want %q behind list nodes", message, reads, tt.withNodes)
+			withNodes, denied := told(p, "nodes"), told(p)
+			if withNodes == nil || !strings.Contains(withNodes.Message, tt.withNodes) || !requiresNodes(withNodes.RequiredReads) {
+				t.Errorf("with Nodes: %+v, want message %q behind list nodes", withNodes, tt.withNodes)
 			}
 			if denied == nil {
 				t.Fatal("no form for a caller who can't list Nodes")
@@ -119,6 +117,79 @@ func TestDetectSchedulingProblems_NodeFactsRequireListNodes(t *testing.T) {
 	}
 }
 
+// told is the form of d a caller who can list only the given cluster-scoped
+// resources gets.
+func told(d Detection, resources ...string) *issuesapi.DegradedFinding {
+	form := &issuesapi.DegradedFinding{Message: d.Message, Cause: d.Cause, Action: d.Action, RequiredReads: d.RequiredReads, Degraded: d.Degraded}
+	for form != nil && slices.ContainsFunc(form.RequiredReads, func(r issuesapi.EvidenceRead) bool { return !slices.Contains(resources, r.Resource) }) {
+		form = form.Degraded
+	}
+	return form
+}
+
+func TestDetectSchedulingProblems_VolumePlacementRequiresListPersistentVolumes(t *testing.T) {
+	defer ResetTestState()
+	pv := &corev1.PersistentVolume{
+		ObjectMeta: metav1.ObjectMeta{Name: "pv-1"},
+		Spec: corev1.PersistentVolumeSpec{NodeAffinity: &corev1.VolumeNodeAffinity{Required: &corev1.NodeSelector{
+			NodeSelectorTerms: []corev1.NodeSelectorTerm{{MatchExpressions: []corev1.NodeSelectorRequirement{{Key: "zone", Operator: corev1.NodeSelectorOpIn, Values: []string{"a"}}}}},
+		}}},
+	}
+	pvc := &corev1.PersistentVolumeClaim{
+		ObjectMeta: metav1.ObjectMeta{Name: "data", Namespace: "db"},
+		Spec:       corev1.PersistentVolumeClaimSpec{VolumeName: "pv-1"},
+		Status:     corev1.PersistentVolumeClaimStatus{Phase: corev1.ClaimBound},
+	}
+	node := &corev1.Node{ObjectMeta: metav1.ObjectMeta{Name: "n1"}, Spec: corev1.NodeSpec{Taints: []corev1.Taint{{Key: "dedicated", Value: "gpu", Effect: corev1.TaintEffectNoSchedule}}}}
+	pod := func(name, verdict string) *corev1.Pod {
+		return &corev1.Pod{
+			ObjectMeta: metav1.ObjectMeta{Name: name, Namespace: "db", UID: types.UID(name)},
+			Spec: corev1.PodSpec{Volumes: []corev1.Volume{{Name: "data", VolumeSource: corev1.VolumeSource{
+				PersistentVolumeClaim: &corev1.PersistentVolumeClaimVolumeSource{ClaimName: "data"}}}}},
+			Status: corev1.PodStatus{Phase: corev1.PodPending, Conditions: []corev1.PodCondition{{
+				Type: corev1.PodScheduled, Status: corev1.ConditionFalse, Reason: corev1.PodReasonUnschedulable, Message: verdict,
+			}}},
+		}
+	}
+	if err := InitTestResourceCache(fake.NewClientset(node, pv, pvc,
+		pod("volume", "0/2 nodes are available: 2 node(s) didn't match PersistentVolume's node affinity."),
+		pod("tainted", "0/2 nodes are available: 1 node(s) had untolerated taint(s), 1 node(s) didn't match PersistentVolume's node affinity."),
+	)); err != nil {
+		t.Fatal(err)
+	}
+	problems := DetectSchedulingProblems(GetResourceCache(), "db")
+
+	const (
+		where      = `PVC "data": PersistentVolume pv-1 only attaches on nodes with zone=a; `
+		taintCause = "Blocking taint dedicated=gpu:NoSchedule. This Pod has no toleration for it."
+	)
+	for _, tt := range []struct {
+		pod, summary, nodeCause string
+	}{
+		{"volume", "2 node(s) volume node-affinity conflict (0/2 nodes available)", ""},
+		{"tainted", "1 node(s) untolerated taint, 1 node(s) volume node-affinity conflict (0/2 nodes available)", taintCause},
+	} {
+		p, ok := detectionFor(problems, tt.pod)
+		if !ok {
+			t.Fatalf("no detection for %s", tt.pod)
+		}
+		for _, caller := range []struct {
+			reads          []string
+			message, cause string
+		}{
+			{nil, tt.summary, ""},
+			{[]string{"nodes"}, tt.summary, tt.nodeCause},
+			{[]string{"persistentvolumes"}, where + tt.summary, ""},
+			{[]string{"nodes", "persistentvolumes"}, where + tt.summary, tt.nodeCause},
+		} {
+			got := told(p, caller.reads...)
+			if got == nil || got.Message != caller.message || got.Cause != caller.cause || got.Action != p.Action {
+				t.Errorf("%s with %v: got %+v, want message %q cause %q", tt.pod, caller.reads, got, caller.message, caller.cause)
+			}
+		}
+	}
+}
+
 func TestDetectPostBindProblems_NodeMachineTypeRequiresListNodes(t *testing.T) {
 	defer ResetTestState()
 	now := time.Now()
```

**File**: `internal/k8s/detect_scheduling_taint_karpenter_test.go` (modified, +2/-2)
```diff
@@ -180,8 +180,8 @@ func TestDetectSchedulingProblems_BlockingTaintBesidePinnedNodePool(t *testing.T
 			if tt.wantAction != "" && p.Action != tt.wantAction {
 				t.Errorf("Action\n got  %q\n want %q", p.Action, tt.wantAction)
 			}
-			if p.Degraded == nil || p.Degraded.Cause != tt.wantDegCause {
-				t.Errorf("Degraded = %+v, want cause %q", p.Degraded, tt.wantDegCause)
+			if denied := told(p); p.Degraded == nil || denied == nil || denied.Cause != tt.wantDegCause {
+				t.Errorf("denied form = %+v, want cause %q", denied, tt.wantDegCause)
 			}
 			nodesRead := false
 			for _, r := range p.RequiredReads {
```

**File**: `internal/k8s/detect_scheduling_taint_test.go` (modified, +1/-1)
```diff
@@ -206,7 +206,7 @@ func TestDetectSchedulingProblems_BlockingTaintCause(t *testing.T) {
 			if p.Cause != want {
 				t.Errorf("Cause = %q, want %q", p.Cause, want)
 			}
-			if len(p.RequiredReads) != 1 || p.RequiredReads[0].Resource != "nodes" || p.Degraded == nil || p.Degraded.Cause != "" {
+			if len(p.RequiredReads) != 1 || p.RequiredReads[0].Resource != "nodes" || told(p) == nil || told(p).Cause != "" {
 				t.Errorf("RequiredReads = %+v, Degraded = %+v: a caller without node access must not see the Node's taint", p.RequiredReads, p.Degraded)
 			}
 			return
```

**File**: `internal/k8s/detect_scheduling_volume.go` (modified, +12/-0)
```diff
@@ -238,6 +238,18 @@ func (vp *volumePlacement) lead() string {
 	return msg
 }
 
+// withoutPersistentVolume keeps what the claim and the namespace's workloads
+// show: the rollout deadlock, without where the volume attaches. Nil when the
+// PersistentVolume was the only evidence.
+func (vp *volumePlacement) withoutPersistentVolume() *volumePlacement {
+	if vp == nil || vp.holderPod == "" {
+		return nil
+	}
+	claimOnly := *vp
+	claimOnly.pv, claimOnly.terms = "", nil
+	return &claimOnly
+}
+
 func (vp *volumePlacement) deadlockAction() string {
 	return fmt.Sprintf("Deployment %s uses RollingUpdate, so the old pod keeps the volume until this pod is Ready, and this pod can't be placed where the volume attaches. "+
 		"Set strategy: Recreate (the usual fix for a single-replica %s workload), or scale ReplicaSet %s to 0. "+
```

**File**: `internal/mcp/scheduling_volume_access_test.go` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+package mcp
+
+import (
+	"encoding/json"
+	"fmt"
+	"strings"
+	"testing"
+
+	"github.com/modelcontextprotocol/go-sdk/mcp"
+	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/client-go/kubernetes/fake"
+
+	"github.com/skyhook-io/radar/internal/k8s"
+	pkgauth "github.com/skyhook-io/radar/pkg/auth"
+)
+
+func TestDiagnoseNamesVolumePlacementOnlyToPersistentVolumeReaders(t *testing.T) {
+	const verdict = "0/2 nodes are available: 1 node(s) didn't match Pod's node affinity/selector, 1 node(s) didn't match PersistentVolume's node affinity."
+	if err := k8s.InitTestResourceCache(fake.NewClientset(
+		&corev1.Namespace{ObjectMeta: metav1.ObjectMeta{Name: "db"}},
+		&corev1.Node{ObjectMeta: metav1.ObjectMeta{Name: "n1", Labels: map[string]string{"pool": "node-label"}}},
+		&corev1.PersistentVolume{ObjectMeta: metav1.ObjectMeta{Name: "pv-1"},
+			Spec: corev1.PersistentVolumeSpec{NodeAffinity: &corev1.VolumeNodeAffinity{Required: &corev1.NodeSelector{
+				NodeSelectorTerms: []corev1.NodeSelectorTerm{{MatchExpressions: []corev1.NodeSelectorRequirement{{Key: "zone", Operator: corev1.NodeSelectorOpIn, Values: []string{"volume-zone"}}}}},
+			}}}},
+		&corev1.PersistentVolumeClaim{ObjectMeta: metav1.ObjectMeta{Name: "data", Namespace: "db"},
+			Spec: corev1.PersistentVolumeClaimSpec{VolumeName: "pv-1"}, Status: corev1.PersistentVolumeClaimStatus{Phase: corev1.ClaimBound}},
+		&corev1.Pod{ObjectMeta: metav1.ObjectMeta{Name: "pinned", Namespace: "db", UID: "pinned"},
+			Spec: corev1.PodSpec{SchedulerName: "volcano", NodeSelector: map[string]string{"pool": "absent"},
+				Volumes: []corev1.Volume{{Name: "data", VolumeSource: corev1.VolumeSource{PersistentVolumeClaim: &corev1.PersistentVolumeClaimVolumeSource{ClaimName: "data"}}}}},
+			Status: corev1.PodStatus{Phase: corev1.PodPending, Conditions: []corev1.PodCondition{{
+				Type: corev1.PodScheduled, Status: corev1.ConditionFalse, Reason: corev1.PodReasonUnschedulable, Message: verdict,
+			}}}},
+	)); err != nil {
+		t.Fatal(err)
+	}
+	k8s.PublishTestConnectionStatus(k8s.ConnectionStatus{State: k8s.StateConnected, Context: "fake-test"})
+	t.Cleanup(k8s.ResetTestState)
+	t.Cleanup(invalidateTestPermCache)
+
+	for _, nodes := range []bool{false, true} {
+		for _, volumes := range []bool{false, true} {
+			username := fmt.Sprintf("nodes-%v-volumes-%v", nodes, volumes)
+			t.Run(username, func(t *testing.T) {
+				perms := &pkgauth.UserPermissions{AllowedNamespaces: []string{"db"}}
+				perms.SetCanI("list", "", "nodes", "", nodes)
+				perms.SetCanI("list", "", "persistentvolumes", "", volumes)
+				seedTestPermCache(username, nil, perms)
+				ctx := pkgauth.ContextWithUser(t.Context(), &pkgauth.User{Username: username})
+				res, _, err := handleDiagnose(ctx, &mcp.CallToolRequest{}, testDiagnoseInput("pod", "db", "pinned"))
+				if err != nil {
+					t.Fatal(err)
+				}
+				var out diagnoseResponse
+				if err := json.Unmarshal([]byte(res.Content[0].(*mcp.TextContent).Text), &out); err != nil {
+					t.Fatal(err)
+				}
+				if len(out.StartupBlockers) != 1 || len(out.RelatedIssues) != 1 {
+					t.Fatalf("blockers=%+v related=%+v, want one of each", out.StartupBlockers, out.RelatedIssues)
+				}
+				for surface, message := range map[string]string{"startupBlockers": out.StartupBlockers[0].Message, "relatedIssues": out.RelatedIssues[0].Message} {
+					if !strings.Contains(message, "0/2 nodes available") || strings.Contains(message, "node-label") != nodes || strings.Contains(message, "volume-zone") != volumes {
+						t.Errorf("%s: %q", surface, message)
+					}
+				}
+			})
+		}
+	}
+}
```

---

### Incident Patch 3: `531df632` (2026-12-24)
**Commit Message**: fix(portforward): detect gone pods, reconnect service forwards, and report cause (#3246)

## Description

Port-forward sessions in `internal/server/portforward.go` previously ran
a single `client-go` `ForwardPorts()` attempt with `errOut` discarded to
`io.Discard`. When the backing Pod was deleted or replaced,
`ForwardPorts()` stayed idle until the next client connection failed,
leaving the session reported as `running`, then rewrote `lost
connection` into `"Lost connection to pod - port <N> may not be
available"` and never reconnected.

This change fixes all three issues:

- **Immediate Pod lifecycle detection:** Each tunnel attempt subscribes
to Radar's typed informer observer
(`k8s.ResourceCache.SubscribeObservedChanges`) for its bound
`(namespace, podName)`. When the Pod is deleted, enters termination
(`DeletionTimestamp != nil`), or exits (`Failed`/`Succeeded`), the
current attempt is torn down immediately instead of waiting for the next
client request. Pod-direct forwards transition straight to `error` with
the Pod cause; Service-backed forwards transition to `reconnecting`.
- **Automatic Service reconnection with exponential backoff:** Once a
Service-backed forward (`Service

**File**: `go.mod` (modified, +1/-1)
```diff
@@ -20,6 +20,7 @@ require (
 	github.com/evanphx/json-patch v5.9.11+incompatible
 	github.com/go-chi/chi/v5 v5.5.0
 	github.com/go-chi/cors v1.2.2
+	github.com/go-logr/logr v1.4.4
 	github.com/godbus/dbus/v5 v5.2.4
 	github.com/gofrs/flock v0.13.2
 	github.com/google/cel-go v0.31.0
@@ -117,7 +118,6 @@ require (
 	github.com/go-errors/errors v1.5.1 // indirect
 	github.com/go-gorp/gorp/v3 v3.1.0 // indirect
 	github.com/go-jose/go-jose/v4 v4.1.6 // indirect
-	github.com/go-logr/logr v1.4.4 // indirect
 	github.com/go-ole/go-ole v1.3.0 // indirect
 	github.com/go-openapi/jsonpointer v1.0.2 // indirect
 	github.com/go-openapi/jsonreference v1.0.2 // indirect
```

**File**: `internal/server/portforward.go` (modified, +627/-84)
```diff
@@ -16,12 +16,17 @@ import (
 	"time"
 
 	"github.com/go-chi/chi/v5"
+	"github.com/go-logr/logr"
 	corev1 "k8s.io/api/core/v1"
+	apierrors "k8s.io/apimachinery/pkg/api/errors"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/labels"
+	"k8s.io/apimachinery/pkg/types"
 	"k8s.io/apimachinery/pkg/util/intstr"
+	"k8s.io/apimachinery/pkg/util/wait"
 	"k8s.io/client-go/kubernetes/scheme"
 	"k8s.io/client-go/tools/portforward"
+	"k8s.io/klog/v2"
 
 	"k8s.io/client-go/kubernetes"
 	"k8s.io/client-go/rest"
@@ -44,21 +49,56 @@ type PortForwardSession struct {
 	ServicePort   int       `json:"servicePort,omitempty"` // Original service port the user picked, when service-resolved (PodPort holds the resolved container port)
 	Scheme        string    `json:"scheme,omitempty"`      // "https", "http", "tcp" (known not HTTP), or "" if unknown
 	StartedAt     time.Time `json:"startedAt"`
-	Status        string    `json:"status"` // "running", "stopped", "error"
+	Status        string    `json:"status"` // "starting", "running", "reconnecting", "stopped", "error"
 	Error         string    `json:"error,omitempty"`
 
 	admissionID string
 	cancel      context.CancelFunc
 	stopCh      chan struct{}
 	restConfig  *rest.Config         // impersonated or shared config
 	k8sClient   kubernetes.Interface // impersonated or shared client
+	conn        *k8s.Connection      // the admitted connection, whose cache reports Pod changes
+	podUID      types.UID            // the forwarded Pod's incarnation; a same-name replacement is another Pod
 }
 
+const (
+	defaultPortForwardBackoffInitial = 1 * time.Second
+	defaultPortForwardBackoffMax     = 30 * time.Second
+	portForwardErrBufLimit           = 4096
+	// An API server that is starting up answers forbidden until its
+	// authorizer is ready, so a denial ends a reconnecting forward only once
+	// it repeats.
+	portForwardMaxDenials = 3
+	// A refused connection ends a Service forward once the Pod is ready and its
+	// containers have run this long. Before that the app may still be starting,
+	// and a container without a readiness probe is ready from its first moment.
+	portForwardAppStartGrace = 60 * time.Second
+	// A container that just crashed still reads ready and long-running until the
+	// kubelet reports it, so a refusal is judged only after this wait.
+	defaultPortForwardRefusalWait = 5 * time.Second
+	// The cluster client has no request timeout, so a reconnect lookup through
+	// a proxy that never answers would otherwise stall the forward for good.
+	portForwardLookupTimeout = 15 * time.Second
+	// Neither port-forward upgrade path bounds the wait for the upgrade
+	// response, so an attempt that isn't ready by then is abandoned.
+	defaultPortForwardReadyTimeout = 30 * time.Second
+)
+
+var errPortForwardReadyTimeout = errors.New("timed out waiting for the port-forward connection")
+
+type portForwardRunner func(ctx context.Context, session PortForwardSession, stopCh <-chan struct{}, readyCh chan struct{}, errOut io.Writer) error
+
 // PortForwardManager manages active port forward sessions
 type PortForwardManager struct {
-	sessions map[string]*PortForwardSession
-	mu       sync.RWMutex
-	nextID   int
+	sessions            map[string]*PortForwardSession
+	mu                  sync.RWMutex
+	nextID              int
+	runForward          portForwardRunner
+	subscribePodChanges func(k8s.ResourceObserver) func()
+	backoffInitial      time.Duration
+	backoffMax          time.Duration
+	refusalWait         time.Duration
+	readyTimeout        time.Duration
 }
 
 func newPortForwardManager() *PortForwardManager {
@@ -79,7 +119,7 @@ func (m *PortForwardManager) countForAdmission(admissionID string) int {
 	defer m.mu.RUnlock()
 	count := 0
 	for _, session := range m.sessions {
-		if session.admissionID == admissionID && (session.Status == "starting" || session.Status == "running") {
+		if session.admissionID == admissionID && (session.Status == "starting" || session.Status == "running" || session.Status == "reconnecting") {
 			count++
 		}
 	}
@@ -103,15 +143,15 @@ func (m *PortForwardManager) listForAdmission(admissionID string) []*PortForward
 }
 
 // holdsLocalPort reports whether a live forward owns the local port,
-// including one still starting that has not bound it yet.
+// including one that is starting or reconnecting and has not bound it yet.
 func (m *PortForwardManager) holdsLocalPort(port int) bool {
 	if m == nil {
 		return false
 	}
 	m.mu.RLock()
 	defer m.mu.RUnlock()
 	for _, session := range m.sessions {
-		if session.LocalPort == port && (session.Status == "starting" || session.Status == "running") {
+		if session.LocalPort == port && (session.Status == "starting" || session.Status == "running" || session.Status == "reconnecting") {
 			return true
 		}
 	}
@@ -229,7 +269,10 @@ func (m *PortForwardManager) finishStart(sessionID string) (*PortForwardSession,
 		return nil, errors.New(session.Error)
 	}
 
-	session.Status = "running"
+	
```

**File**: `internal/server/portforward_local_port_test.go` (modified, +11/-5)
```diff
@@ -84,26 +84,32 @@ func TestFindLocalPortFallsBackWhenAnotherLocalAddressHoldsThePort(t *testing.T)
 	}
 }
 
-func TestAutoLocalPortSkipsAPortAStartingForwardHolds(t *testing.T) {
+func TestAutoLocalPortSkipsAPortAnUnboundForwardHolds(t *testing.T) {
+	// Neither has the port bound: one still sets up its Kubernetes connection,
+	// the other has closed its listener and binds the same port again.
+	for _, status := range []string{"starting", "reconnecting"} {
+		t.Run(status, func(t *testing.T) { testAutoLocalPortSkipsAHeldPort(t, status) })
+	}
+}
+
+func testAutoLocalPortSkipsAHeldPort(t *testing.T, status string) {
 	reserved, err := net.Listen("tcp", "127.0.0.1:0")
 	if err != nil {
 		t.Fatalf("reserve a free port: %v", err)
 	}
 	port := reserved.Addr().(*net.TCPAddr).Port
 	_ = reserved.Close()
 
-	// The first forward has chosen port but not bound it yet: its Kubernetes
-	// connection is still being set up.
 	m := &PortForwardManager{sessions: map[string]*PortForwardSession{
-		"pf-1": {ID: "pf-1", LocalPort: port, Status: "starting"},
+		"pf-1": {ID: "pf-1", LocalPort: port, Status: status},
 	}}
 
 	got, err := m.autoLocalPort(port, "127.0.0.1")
 	if err != nil {
 		t.Fatalf("autoLocalPort(%d): %v", port, err)
 	}
 	if got == port {
-		t.Fatalf("autoLocalPort(%d) returned the port a starting forward holds", port)
+		t.Fatalf("autoLocalPort(%d) returned the port a %s forward holds", port, status)
 	}
 
 	m.sessions["pf-1"].Status = "stopped"
```

**File**: `internal/server/portforward_reconnect_test.go` (added, +1467/-0)
```diff
@@ -0,0 +1,1467 @@
+package server
+
+import (
+	"context"
+	"errors"
+	"fmt"
+	"io"
+	"net"
+	"net/http"
+	"net/http/httptest"
+	"strings"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	corev1 "k8s.io/api/core/v1"
+	apierrors "k8s.io/apimachinery/pkg/api/errors"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/runtime"
+	"k8s.io/apimachinery/pkg/runtime/schema"
+	"k8s.io/apimachinery/pkg/util/httpstream"
+	"k8s.io/apimachinery/pkg/util/httpstream/spdy"
+	"k8s.io/apimachinery/pkg/util/intstr"
+	"k8s.io/client-go/kubernetes"
+	"k8s.io/client-go/kubernetes/fake"
+	"k8s.io/client-go/rest"
+	k8stesting "k8s.io/client-go/testing"
+
+	"github.com/skyhook-io/radar/internal/k8s"
+	"github.com/skyhook-io/radar/internal/portforward/forwardtest"
+)
+
+type testPodHub struct {
+	mu          sync.Mutex
+	subscribers map[int]k8s.ResourceObserver
+	nextID      int
+}
+
+func newTestPodHub() *testPodHub {
+	return &testPodHub{subscribers: make(map[int]k8s.ResourceObserver)}
+}
+
+func (h *testPodHub) subscribe(fn k8s.ResourceObserver) func() {
+	h.mu.Lock()
+	id := h.nextID
+	h.nextID++
+	h.subscribers[id] = fn
+	h.mu.Unlock()
+	return func() {
+		h.mu.Lock()
+		delete(h.subscribers, id)
+		h.mu.Unlock()
+	}
+}
+
+func (h *testPodHub) emit(change k8s.ResourceChange, obj any) {
+	h.emitUpdate(change, obj, nil)
+}
+
+func (h *testPodHub) emitUpdate(change k8s.ResourceChange, obj, oldObj any) {
+	h.mu.Lock()
+	subs := make([]k8s.ResourceObserver, 0, len(h.subscribers))
+	for _, fn := range h.subscribers {
+		subs = append(subs, fn)
+	}
+	h.mu.Unlock()
+	for _, fn := range subs {
+		fn(nil, change, obj, oldObj)
+	}
+}
+
+func (h *testPodHub) subscriberCount() int {
+	h.mu.Lock()
+	defer h.mu.Unlock()
+	return len(h.subscribers)
+}
+
+func pfReadyPod(ns, name string, labels map[string]string) *corev1.Pod {
+	return &corev1.Pod{
+		ObjectMeta: metav1.ObjectMeta{Namespace: ns, Name: name, Labels: labels},
+		Status: corev1.PodStatus{
+			Phase: corev1.PodRunning,
+			Conditions: []corev1.PodCondition{
+				{Type: corev1.PodReady, Status: corev1.ConditionTrue},
+			},
+		},
+	}
+}
+
+func podinfoService(ns, name string, port int32) *corev1.Service {
+	return &corev1.Service{
+		ObjectMeta: metav1.ObjectMeta{Namespace: ns, Name: name},
+		Spec: corev1.ServiceSpec{
+			Selector: map[string]string{"app": name},
+			Ports: []corev1.ServicePort{
+				{Name: "http", Port: port, TargetPort: intstr.FromInt32(port)},
+			},
+		},
+	}
+}
+
+func waitForSessionState(t *testing.T, m *PortForwardManager, id string, pred func(*PortForwardSession) bool) *PortForwardSession {
+	t.Helper()
+	deadline := time.Now().Add(3 * time.Second)
+	for {
+		m.mu.RLock()
+		s, ok := m.sessions[id]
+		var snap PortForwardSession
+		if ok {
+			snap = *s
+		}
+		m.mu.RUnlock()
+		if ok && pred(&snap) {
+			return &snap
+		}
+		if time.Now().After(deadline) {
+			t.Fatalf("timed out waiting for session %s; last state: status=%q pod=%q error=%q", id, snap.Status, snap.PodName, snap.Error)
+		}
+		time.Sleep(5 * time.Millisecond)
+	}
+}
+
+func TestPortForwardPodDeletedMarksPodForwardErrorImmediately(t *testing.T) {
+	t.Cleanup(k8s.SnapshotTestConnection())
+	admission := admitTestConnection(t, "cluster-a")
+	hub := newTestPodHub()
+	tunnelStopped := make(chan struct{})
+
+	m := newPortForwardManager()
+	m.subscribePodChanges = hub.subscribe
+	m.runForward = func(_ context.Context, _ PortForwardSession, stopCh <-chan struct{}, readyCh chan struct{}, _ io.Writer) error {
+		close(readyCh)
+		<-stopCh
+		close(tunnelStopped)
+		return nil
+	}
+
+	ctx, cancel := context.WithCancel(context.Background())
+	defer cancel()
+	session := &PortForwardSession{
+		Namespace:     "default",
+		PodName:       "web-1",
+		PodPort:       8080,
+		LocalPort:     58080,
+		ListenAddress: "127.0.0.1",
+		Status:        "starting",
+		cancel:        cancel,
+		stopCh:        make(chan struct{}),
+		k8sClient:     fake.NewSimpleClientset(),
+	}
+	id, ok := m.register(session, admission)
+	if !ok {
+		t.Fatal("register failed")
+	}
+
+	done := make(chan struct{})
+	go func() {
+		defer close(done)
+		m.runSession(ctx, session)
+	}()
+
+	waitForSessionState(t, m, id, func(s *PortForwardSession) bool { return s.Status == "running" })
+
+	hub.emit(k8s.ResourceChange{Kind: "Pod", Namespace: "default", Name: "web-1", Operation: "delete"}, nil)
+
+	select {
+	case <-tunnelStopped:
+	case <-time.After(2 * time.Second):
+		t.Fatal("tunnel stopCh was not closed when pod was deleted")
+	}
+	select {
+	case <-done:
+	case <-time.After(2 * time.Second):
+		t.Fatal("pod-direct session goroutine did not exit after pod deletion")
+	}
+
+	got := waitForSessionState(t, m, id, func(s *PortForwardSession) bool { return s.Status == "error" })
+	if !strings.Contains(got.Error, "web-1") || !strings.Contains(strings.ToLower(got.Error), "deleted") {
+		t.Fatalf("error = %q, want message naming deleted pod web-1", got.Error)
+	}
+	if strings.Contains(got.Error, "may not be available
```

**File**: `internal/server/portforward_scheme_test.go` (modified, +1/-1)
```diff
@@ -65,7 +65,7 @@ func TestFindPodForServiceScheme(t *testing.T) {
 func TestValidatePodPortScheme(t *testing.T) {
 	pod := backendPod("db", true, false)
 	pod.Spec.Containers[0].Ports = []corev1.ContainerPort{{Name: "postgresql", ContainerPort: 5432}}
-	got, err := validatePodPort(context.Background(), fake.NewClientset(pod), "shop", "db", 5432)
+	got, _, err := validatePodPort(context.Background(), fake.NewClientset(pod), "shop", "db", 5432)
 	if err != nil || got != "tcp" {
 		t.Fatalf("got %q, %v, want tcp", got, err)
 	}
```

**File**: `internal/server/portforward_service_test.go` (modified, +2/-2)
```diff
@@ -65,8 +65,8 @@ func TestFindPodForServiceSkipsAPodBeingDeleted(t *testing.T) {
 			if err != nil {
 				t.Fatal(err)
 			}
-			if pod != "c-ready" || port != tc.wantPort {
-				t.Fatalf("got %s:%d, want c-ready:%d", pod, port, tc.wantPort)
+			if pod.Name != "c-ready" || port != tc.wantPort {
+				t.Fatalf("got %s:%d, want c-ready:%d", pod.Name, port, tc.wantPort)
 			}
 		})
 	}
```

**File**: `internal/server/velero_store.go` (modified, +1/-1)
```diff
@@ -209,7 +209,7 @@ func (s *Server) forwardToVeleroStore(ctx context.Context, conn *k8s.Connection,
 		}
 		return nil, failed(err)
 	}
-	forward, err := conn.PortForwards().StartPod(ctx, portforward.OwnerVelero, target.namespace, target.name, pod, port)
+	forward, err := conn.PortForwards().StartPod(ctx, portforward.OwnerVelero, target.namespace, target.name, pod.Name, port)
 	if err != nil {
 		return nil, failed(err)
 	}
```

**File**: `web/src/components/portforward/PortForwardManager.tsx` (modified, +24/-6)
```diff
@@ -26,7 +26,7 @@ import { clsx } from 'clsx'
 // CSS_EASE (the shared spring curve) is intentionally NOT used for this panel —
 // its overshoot makes scale animations on small popovers look bouncy.
 // We use a custom ease-out inline instead.
-import { SEVERITY_BADGE } from '../../utils/badge-colors'
+import { SEVERITY_BADGE, SEVERITY_DOT, SEVERITY_TEXT } from '../../utils/badge-colors'
 import { Tooltip } from '../ui/Tooltip'
 import { useToast } from '../ui/Toast'
 import { openExternal } from '../../utils/navigation'
@@ -50,10 +50,14 @@ interface PortForwardSession {
   /** 'tcp' means known not to be HTTP; absent means the server can't tell. */
   scheme?: 'http' | 'https' | 'tcp'
   startedAt: string
-  status: 'running' | 'stopped' | 'error'
+  status: 'starting' | 'running' | 'reconnecting' | 'stopped' | 'error'
   error?: string
 }
 
+// A Service forward whose Pod went away reconnects on its own; poll quickly
+// while one is in flight so the panel shows it recover.
+const TRANSITIONAL_POLL_MS = 2000
+
 function sessionUrl(session: PortForwardSession): string {
   return `${session.scheme || 'http'}://localhost:${session.localPort}`
 }
@@ -114,7 +118,8 @@ function usePortForwardQuery(enabled: boolean) {
     // 30s fallback poll — user mutations invalidate immediately, but out-of-band
     // session death (pod restart, OOM kill, server-side cleanup) only surfaces on
     // the next tick.
-    refetchInterval: 30000,
+    refetchInterval: (query) =>
+      query.state.data?.some((s) => s.status === 'starting' || s.status === 'reconnecting') ? TRANSITIONAL_POLL_MS : 30000,
   })
 }
 
@@ -357,9 +362,12 @@ export function PortForwardIndicator() {
   if (count === 0) return null
 
   const hasErrors = errorSessions.length > 0
+  const reconnectingCount = activeSessions.filter((s) => s.status === 'reconnecting').length
   const tooltipText = hasErrors
     ? `${pluralize(count, 'port forward')} — ${errorSessions.length} failed`
-    : `${pluralize(count, 'active port forward')}`
+    : reconnectingCount > 0
+      ? `${pluralize(count, 'port forward')} — ${reconnectingCount} reconnecting`
+      : `${pluralize(count, 'active port forward')}`
 
   return (
     <Tooltip content={tooltipText} delay={150} position="bottom" disabled={isPanelOpen}>
@@ -379,7 +387,7 @@ export function PortForwardIndicator() {
         {/* Slightly larger than standard pill icons for visual weight as a status indicator. */}
         <Plug className={clsx(
           'w-5 h-5',
-          hasErrors ? 'text-red-400' : 'text-green-400'
+          hasErrors ? 'text-red-400' : reconnectingCount > 0 ? SEVERITY_TEXT.warning : 'text-green-400'
         )} />
         <span className="font-mono tabular-nums">{count}</span>
         {!isPanelOpen && hasErrors && (
@@ -749,7 +757,9 @@ export function PortForwardPanel() {
                     <span
                       className={clsx(
                         'w-2 h-2 rounded-full shrink-0 mt-[7px]',
-                        session.status === 'running' ? 'bg-green-500' : 'bg-red-500'
+                        session.status === 'running' ? 'bg-green-500'
+                          : session.status === 'starting' || session.status === 'reconnecting' ? SEVERITY_DOT.warning
+                          : 'bg-red-500'
                       )}
                     />
                     <Tooltip content={resourceName} delay={300} position="bottom" disabled={!isPanelOpen} wrapperClassName="min-w-0 flex-1">
@@ -760,6 +770,9 @@ export function PortForwardPanel() {
                     {session.status === 'error' && (
                       <span className={clsx('badge-sm shrink-0', SEVERITY_BADGE.error)}>Failed</span>
                     )}
+                    {session.status === 'reconnecting' && (
+                      <span className={clsx('badge-sm shrink-0', SEVERITY_BADGE.warning)}>Reconnecting</span>
+                    )}
                   </div>
                   <div className="flex items-center gap-0.5 shrink-0">
                     {session.status === 'running' && (
@@ -828,6 +841,11 @@ export function PortForwardPanel() {
                     {session.error}
                   </div>
                 )}
+                {session.status === 'reconnecting' && session.error && (
+                  <div className={clsx('text-xs bg-amber-500/10 px-2 py-1 rounded', SEVERITY_TEXT.warning)}>
+                    {session.error}
+                  </div>
+                )}
 
                 {/* Row 3: URL (+ optional toggle) | copy + open */}
                 {session.status === 'running' && (
```

#### Recent Merged Pull Requests:
- **PR #3463** (2026-12-24): feat(sveltos): resource pages that show delivery status and why it failed (@nadaverell)
- **PR #3461** (2026-12-24): feat(sveltos): read access to Sveltos resources, plus a demo environment (@nadaverell)
- **PR #3459** (2026-12-24): fix(logs): live logs load the range the picker shows (@nadaverell)
- **PR #3458** (2026-12-24): Open the right owner from timeline links (@nadaverell)
- **PR #3456** (2026-12-25): Protect the installation namespace for in-cluster Radar Cloud agents (@hisco)
- **PR #3455** (2026-12-24): refactor(auth): key per-person caches by the full identity (@hisco)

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

## X. issues): don't send Pods to nodes a health monitor quarantined

**RULE**:
When implementing operations in `docs/gpus.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in skyhook-io/radar. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9da0c1b4`: issues): don't send Pods to nodes a health monitor quarantined. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/gpus.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- **Blocking GPU taint diagnosis:** When a Pod fails to schedule due to an untolerated taint (such as `nvidia.com/gpu=present:NoSchedule`), scheduling Issues and MCP `diagnose` name the blocking taint(s) and compare them against the Pod's tolerations — or name an untolerated permanent taint on a pinned Karpenter NodePool. A health monitor's quarantine taint is never something to tolerate: the Pod waits for healthy capacity, and a node NVSentinel cordoned is never something to uncordon while its fault lasts ([Health monitor faults](nodes.md#health-monitor-faults)). See [`diagnose` evidence limits](mcp.md#diagnose-evidence-limits).
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
- **Blocking GPU taint diagnosis:** When a Pod fails to schedule due to an untolerated taint (such as `nvidia.com/gpu=present:NoSchedule`), scheduling Issues and MCP `diagnose` name the blocking taint(s) and compare them against the Pod's tolerations — or name an untolerated permanent taint on a pinned Karpenter NodePool. See [`diagnose` evidence limits](mcp.md#diagnose-evidence-limits).
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9da0c1b4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
