# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: skyhook-io-radar-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "skyhook-io-radar-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T08:19:04.047Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-skyhook-io-radar-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [skyhook-io-radar-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T08:19:04.047Z`  
> **Learning ID**: `LEARN-EVO-skyhook-io-radar-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence), B (Product Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from skyhook-io-radar-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/skyhook-io-radar-learnings.md`  
> **Source**: github ([https://github.com/skyhook-io/radar](https://github.com/skyhook-io/radar))  
> **Source Version**: `8d21bfec`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T08:18:26.823Z  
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
> **Harvest Timestamp**: 2026-12-28T08:18:11.585Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `skyhook-io/radar`
- **Description**: The missing open-source Kubernetes UI with a built-in MCP server for AI agents. See what's broken, why, and what changed. Issues, Topology, event timeline, Helm, GitOps, live service traffic, and cluster audits - all in one Go binary.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: package.json, go.mod, README.md, Dockerfile
- **Stars / Engagement**: 4569 stars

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
	"github.com/skyhook-io/radar/pkg/k8score"
	radarlogs "github.com/skyhook-io/radar/pkg/logs"
	"github.com/skyhook-io/radar/pkg/redaction"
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
			parts = append(parts, truncateHookText(redaction.RedactSecrets(cond.Message), 220))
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
		Message:   truncateHookText(redaction.RedactSecrets(pod.Status.Message), 220),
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
				out.Message = truncateHookText(redaction.RedactSecrets(status.State.Waiting.Message), 220)
			} else if status.State.Terminated != nil && status.State.Terminated.ExitCode != 0 {
				out.Reason = status.State.Terminated.Reason
				out.Message = truncateHookText(redaction.RedactSecrets(status.State.Terminated.Message), 220)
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
			Message:      truncateHookText(redaction.RedactSecrets(event.Message), 260),
			Count:        event.Count,
			LastSeen:     formatHookTime(hookEventTime(event)),
		})
	}
	return out, ""
}

func hookEventTime(event corev1.Event) time.Time {
	if !event.EventTime.Time.IsZero() {
		return event.EventTim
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

	"github.com/skyhook-io/radar/pkg/redaction"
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
		text := redaction.BeforeCut(strings.Join(lines, "\n"), maxCoreDNSRuleChars)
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
- **Issue #3434** (2026-12-25): **v1.24.2 missing all binary release files**
  *Symptoms*: v1.24.2 has no .deb file in the release file list and others are missing, too.
  **Post-Mortem & Fix Analysis**:
  > sorry about this - there was a github issue (surprise...) that failed the release job. will fix
  > Radar 1.25 is out, and we'll see what we can do to avoid the missing dekstop app on GH failures next time.

- **Issue #3235** (2026-12-24): **Port forwards stay "running" after their Pod is gone, then fail and never reconnect**
  *Symptoms*: ## Describe the bug  Colleagues keep port forwards open to MariaDB and OpenBao on one of our clusters, and they report frequent drops. That cluster is reached through the GitLab agent for Kubernetes (KAS). We have not found what drops the connection there. This issue is about what Radar does after a drop. A forward to OpenBao in my own Radar, started the day before, was in `error` with the same message as below (for port 8200).  Reproduced on kind by replacing the Pod behind a forward: - Radar keeps showing the forward as `running`, bound to the deleted Pod. - The next connection through it fails. Only then does the forward turn to `error`, with a message that blames the port. - It never reconnects, although the Service has a ready Pod again. You have to delete it and start a new one.  ## To reproduce  1. Start a forward to Service `podinfo`, port 9898. `curl localhost:<port>/healthz` returns 200. 2. Delete the Pod behind it. The Deployment starts a new one. 3. 20 s after the new Pod is Ready, `GET /api/portforwards` still shows the forward as `running`, with the old Pod's name. 4. `curl localhost:<port>/healthz` fails: `curl: (52) Empty reply from server`. 5. Now the forward is `error`: `Lost connection to pod - port 9898 may not be available`. It stays that way.  ## Expected behavior  - The status changes when the Pod is gone or the connection drops, not at the next request. Radar already watches Pods. - A forward to a Service picks a ready Pod again and reconnects, with ba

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

### Incident Patch 1: `916be9e7` (2026-12-27)
**Commit Message**: feat(logs): harden Log Viewer severity detection, logfmt badge parity, and worker traceback grouping (#3524)

## Summary

Hardens Radar's frontend Log Viewer severity detection, structured
logfmt badge rendering, and Python stack-trace grouping — backed by a
shared 203-vector real-world conformance fixture
(`pkg/ai/context/testdata/log_severity.json`) that both the UI and
upcoming Go backend severity detection will validate against.

Previously, the Log Viewer had three user-visible failure modes on real
cluster logs:
- **Missed real errors & badge mismatches:** Python/OTel numeric+text
logfmt pairs (`level=40 levelname=ERROR`, `severity=17
severityText=ERROR`), duplicate `slog` `level=` keys, unquoted logfmt
fields (`msg=[INFO] level=error`), crash heads followed by uppercase
tokens (`panic: failed to open LOG file`, `ValueError: invalid log
level: INFO`), CRI double-timestamps before `E!`, `npm ERR!`, native
crash signals (`*** SIGSEGV ***`), and fatal runtime messages (`address
already in use`) were misclassified or rendered with conflicting badge
colors and labels.
- **False-positive error noise:** Prometheus zero-valued metrics
(`http_requests_total{status="error"} 0`), zero-c

**File**: `packages/k8s-ui/src/components/logs/StructuredLogLine.test.tsx` (modified, +21/-0)
```diff
@@ -3,6 +3,7 @@ import { act } from 'react'
 import { renderToStaticMarkup } from 'react-dom/server'
 import { createRoot } from 'react-dom/client'
 import { describe, expect, it, vi } from 'vitest'
+import { detectLevel } from '../../utils/log-level'
 import { StructuredLogLine } from './StructuredLogLine'
 
 const render = (content: string) => renderToStaticMarkup(<StructuredLogLine content={content} level="info" wordWrap={false} />)
@@ -44,6 +45,26 @@ describe('StructuredLogLine summary', () => {
     expect(html).toContain('>record<')
     expect(html).not.toContain('unverified nested text')
   })
+
+  it.each([
+    { line: 'level=40 levelname=ERROR msg="startup failed"', wantLevel: 'error', wantBadge: 'ERROR' },
+    { line: 'severity=17 severityText=ERROR msg="cannot open WAL"', wantLevel: 'error', wantBadge: 'ERROR' },
+    { line: 'ts=now severity=error level=info msg="failed"', wantLevel: 'info', wantBadge: 'INFO' },
+    { line: 'level=INFO msg="client log level set" level=error', wantLevel: 'info', wantBadge: 'INFO' },
+    { line: 'ts=now level=error, severity=info msg="failed"', wantLevel: 'error', wantBadge: 'ERROR' },
+    { line: 'ts=now host=svc-error:8080 level=info msg="connected"', wantLevel: 'info', wantBadge: 'INFO' },
+    { line: 'ts=now msg=Error: level=info', wantLevel: 'info', wantBadge: 'INFO' },
+    { line: 'ts=now msg=[log] level=error', wantLevel: 'error', wantBadge: 'ERROR' },
+    { line: 'ts=now msg=[INFO] level=error', wantLevel: 'error', wantBadge: 'ERROR' },
+    { line: 'ts=now msg=java.lang.IllegalStateException: level=info', wantLevel: 'info', wantBadge: 'INFO' },
+    { line: 'ts=now level=info "upstream level=error ok" status=200', wantLevel: 'info', wantBadge: 'INFO' },
+  ])('matches detectLevel severity and rendered badge on mixed logfmt: $line', ({ line, wantLevel, wantBadge }) => {
+    const detected = detectLevel(line)
+    expect(detected.level).toBe(wantLevel)
+    expect(detected.source).toBe('structured')
+    const html = renderToStaticMarkup(<StructuredLogLine content={line} level={detected.level} isLogfmt wordWrap={false} />)
+    expect(html).toContain(`>${wantBadge}<`)
+  })
 })
 
 it.each([false, true])('keeps annotations intact with word wrapping, expanded=%s', (expanded) => {
```

**File**: `packages/k8s-ui/src/utils/log-format.test.ts` (modified, +28/-1)
```diff
@@ -1,5 +1,5 @@
 import { describe, expect, it } from 'vitest'
-import { formatLogTimestamp, highlightJson, tokenizeJson, unescapeJsonStrings, type TimestampFormat } from './log-format'
+import { formatLogTimestamp, highlightJson, parseLogfmt, tokenizeJson, unescapeJsonStrings, type TimestampFormat } from './log-format'
 
 it('uses the default local clock for an unknown format from a JavaScript caller', () => {
   const ts = '2026-11-01T05:30:00Z'
@@ -44,3 +44,30 @@ describe('JSON highlighting', () => {
     expect(highlightJson(text)).toBe(text)
   })
 })
+
+describe('parseLogfmt', () => {
+  it('trims trailing punctuation only on unquoted level fields, keeps first duplicate level, skips quoted spans, and stays linear on long comma runs', () => {
+    expect(parseLogfmt('ts=now level=error, dsn=host=db;port=5;')).toEqual({
+      ts: 'now',
+      level: 'error',
+      dsn: 'host=db;port=5;',
+    })
+    expect(parseLogfmt('level=INFO msg="client log level set" level=error')).toEqual({
+      level: 'INFO',
+      msg: 'client log level set',
+    })
+    expect(parseLogfmt('ts=now level=\' severity=50 msg=ok')).toEqual({
+      ts: 'now',
+      level: '\'',
+      severity: '50',
+      msg: 'ok',
+    })
+    expect(parseLogfmt('ts=now level=info "upstream level=error ok" status=200')).toEqual({
+      ts: 'now',
+      level: 'info',
+      status: '200',
+    })
+    const longCommas = ','.repeat(16_000) + 'x'
+    expect(parseLogfmt(`ts=now level=${longCommas} msg=ok`)?.level).toBe(longCommas)
+  })
+})
```

**File**: `packages/k8s-ui/src/utils/log-format.ts` (modified, +59/-5)
```diff
@@ -454,9 +454,50 @@ export function unescapeJsonStrings(text: string): string {
   return result + text.slice(copied)
 }
 
-// logfmt detection and parsing
+// logfmt detection and parsing — shared with log-level.ts so severity detection
+// and structured logfmt rendering tokenize the exact same pairs.
 
-const LOGFMT_PAIR_RE = /(?:^|\s)([a-zA-Z_][\w.]*)=((?:"(?:[^"\\]|\\.)*")|(?:[^\s]*))/g
+export const LOGFMT_PAIR_RE = /(?:^|\s)([a-zA-Z_][\w.-]*)=((?:"(?:[^"\\]|\\.)*")|(?:'(?:[^'\\]|\\.)*')|(?:[^\s]*))/g
+
+export const LEVEL_FIELD_KEYS = ['level', 'level_name', 'lvl', 'severity', 'levelname', 'severityText', 'log.level'] as const
+export const LOGFMT_LEVEL_KEYS = new Set<string>(LEVEL_FIELD_KEYS)
+
+/**
+ * Replace characters inside balanced double-quoted strings and `='...'`
+ * single-quoted logfmt values with spaces of the same length in a single O(n)
+ * pass so token and header scans ignore text inside quoted values without
+ * shifting offsets or disturbing prose apostrophes.
+ */
+export function maskQuotedSpans(s: string): string {
+  if (!s.includes('"') && !s.includes('\'')) return s
+  const parts: string[] = []
+  let copied = 0
+  for (let i = 0; i < s.length; i++) {
+    const quote = s[i]
+    if (quote !== '"' && !(quote === '\'' && i > 0 && s[i - 1] === '=')) continue
+    let j = i + 1
+    while (j < s.length) {
+      if (s[j] === '\\' && j + 1 < s.length) {
+        j += 2
+        continue
+      }
+      if (s[j] === quote) break
+      j++
+    }
+    if (j >= s.length) {
+      // Unterminated quote: stop scanning immediately to stay O(n).
+      break
+    }
+    if (j > i + 1) {
+      parts.push(s.slice(copied, i + 1), ' '.repeat(j - i - 1))
+      copied = j
+    }
+    i = j
+  }
+  if (copied === 0) return s
+  parts.push(s.slice(copied))
+  return parts.join('')
+}
 
 /**
  * Detect if a log line is in logfmt format (key=value pairs).
@@ -475,20 +516,33 @@ export function isLogfmt(content: string): boolean {
 
 /**
  * Parse a logfmt line into a key-value record.
- * Handles quoted values with escape sequences.
+ * Handles quoted values with escape sequences, skips pairs inside standalone
+ * quoted spans, and keeps the first occurrence of duplicate level keys (matching
+ * Go slog text output where the logger's own level comes first).
  */
 export function parseLogfmt(content: string): Record<string, string> | null {
+  const masked = maskQuotedSpans(content)
   const result: Record<string, string> = {}
   let count = 0
   let match: RegExpExecArray | null
   const re = new RegExp(LOGFMT_PAIR_RE.source, 'g')
   while ((match = re.exec(content)) !== null) {
     const key = match[1]
+    const keyOffset = match[0].startsWith(key) ? match.index : match.index + 1
+    if (masked[keyOffset] !== content[keyOffset]) continue
     let val = match[2]
-    if (val.startsWith('"') && val.endsWith('"')) {
+    if (val.length >= 2 && val.startsWith('"') && val.endsWith('"')) {
       val = val.slice(1, -1).replace(/\\"/g, '"').replace(/\\n/g, '\n').replace(/\\t/g, '\t')
+    } else if (val.length >= 2 && val.startsWith('\'') && val.endsWith('\'')) {
+      val = val.slice(1, -1).replace(/\\'/g, '\'').replace(/\\n/g, '\n').replace(/\\t/g, '\t')
+    } else if (LOGFMT_LEVEL_KEYS.has(key)) {
+      let end = val.length
+      while (end > 0 && (val[end - 1] === ',' || val[end - 1] === ';')) end--
+      if (end < val.length) val = val.slice(0, end)
+    }
+    if (!LOGFMT_LEVEL_KEYS.has(key) || !Object.prototype.hasOwnProperty.call(result, key)) {
+      result[key] = val
     }
-    result[key] = val
     count++
   }
   return count >= 2 ? result : null
```

**File**: `packages/k8s-ui/src/utils/log-level.test.ts` (modified, +177/-1)
```diff
@@ -1,3 +1,5 @@
+import { readFileSync } from 'node:fs'
+import { fileURLToPath } from 'node:url'
 import { describe, expect, it } from 'vitest'
 import {
   associateContinuations,
@@ -11,6 +13,19 @@ import {
 } from './log-level'
 import { applySearchMode } from '../components/logs/useLogSearch'
 
+interface SharedSeverityFixture {
+  cases: Array<{
+    name: string
+    line: string
+    level: LogLevel
+    source: LevelSource
+  }>
+}
+
+const SHARED_SEVERITY_FIXTURE: SharedSeverityFixture = JSON.parse(
+  readFileSync(fileURLToPath(new URL('../../../../pkg/ai/context/testdata/log_severity.json', import.meta.url)), 'utf8'),
+)
+
 // Lines taken from real clusters (lightly shortened), grouped by the library that wrote them.
 const CASES: [string, string, LogLevel, LevelSource][] = [
   // klog — most Kubernetes controllers
@@ -33,7 +48,7 @@ const CASES: [string, string, LogLevel, LevelSource][] = [
   // JSON — zap, controller-runtime, pino, GCP, ECS
   ['zap json', '{"level":"error","ts":"2026-09-29T22:20:12.561715963Z","msg":"Reconciler error","controller":"cluster"}', 'error', 'structured'],
   ['json info with error key', '{"level":"info","ts":"2026-09-29T20:42:20.831Z","message":"RequestCompleted HTTP/1.1 GET / 404","error":null}', 'info', 'structured'],
-  ['pino numeric wins over severity text', '{"severity":"ERROR","level":50,"time":1790720767281,"errmsg":"Authentication failed."}', 'error', 'structured'],
+  ['pino numeric aligns with severity text', '{"severity":"ERROR","level":50,"time":1790720767281,"errmsg":"Authentication failed."}', 'error', 'structured'],
   ['gcp severity', '{"time":"2026-09-29T12:18:58.483192609Z","severity":"INFO","message":"[audit] retention sweep"}', 'info', 'structured'],
   ['logfmt dotted level key', 'time=2026-09-30T10:00:00Z log.level=info msg="retry after error"', 'info', 'structured'],
   ['ecs dotted key', '{"@timestamp":"2026-09-30T10:00:00Z","log.level":"warn","message":"slow"}', 'warn', 'structured'],
@@ -80,6 +95,15 @@ describe('detectLevel', () => {
   })
 })
 
+describe('detectLevel shared Go/TS conformance fixture', () => {
+  it.each(SHARED_SEVERITY_FIXTURE.cases.map(c => [c.name, c.line, c.level, c.source] as const))(
+    '%s',
+    (_name, line, level, source) => {
+      expect(detectLevel(line)).toEqual({ level, source })
+    },
+  )
+})
+
 describe('normalizeLevel', () => {
   it('treats absent values as no level and unrecognized names as unknown', () => {
     expect(normalizeLevel(undefined)).toBeNull()
@@ -168,6 +192,46 @@ describe('isContinuationLine', () => {
     expect(associateContinuations(lines).headOf).toEqual([0, 0, 0, 0])
   })
 
+  it('keeps interleaved multiprocess and PyTorch rank tracebacks grouped per worker prefix', () => {
+    const lines = [
+      entry(0, '(Worker pid=1) Traceback (most recent call last):'),
+      entry(1, '(Worker pid=2) INFO ready'),
+      entry(2, '(Worker pid=1)   File "/app/core.py", line 704, in run'),
+      entry(3, '(Worker pid=1)     self._start()'),
+      entry(4, '(Worker pid=1) RuntimeError: Engine core failed'),
+      entry(5, '(Worker pid=1) INFO shutting down'),
+      entry(6, '[rank0]: Traceback (most recent call last):'),
+      entry(7, '[rank1]: INFO step 10'),
+      entry(8, '[rank0]:   File "/app/train.py", line 42, in step'),
+      entry(9, '[rank0]: RuntimeError: NCCL error'),
+    ]
+    const { headOf, effectiveLevel } = associateContinuations(lines)
+    expect(headOf).toEqual([0, 1, 0, 0, 0, 5, 6, 7, 6, 6])
+    expect(effectiveLevel).toEqual(['error', 'info', 'error', 'error', 'error', 'info', 'error', 'info', 'error', 'error'])
+
+    // ANSI-colored multiprocess prefixes also stay grouped.
+    const colored = [
+      entry(0, '\x1b[36m(Worker pid=1)\x1b[0m Traceback (most recent call last):'),
+      entry(1, '\x1b[36m(Worker pid=1)\x1b[0m   File "/app/core.py", line 12, in run'),
+      entry(2, '\x1b[36m(Worker pid=1)\x1b[0m RuntimeError: colored failure'),
+    ]
+    expect(associateContinuations(colored).headOf).toEqual([0, 0, 0])
+
+    // A stale unprefixed traceback must NOT splice later indented config/JSON
+    // output or lowercase words like "ok" after another record starts.
+    const staleUnprefixed = [
+      entry(0, 'Traceback (most recent call last):'),
+      entry(1, '[worker-2] INFO active config:'),
+      entry(2, '  replicas: 3'),
+      entry(3, '  minReadySeconds: 20'),
+      entry(4, '[worker-2] INFO ready'),
+      entry(5, 'ok'),
+    ]
+    const staleRes = associateContinuations(staleUnprefixed)
+    expect(staleRes.headOf).toEqual([0, 1, 1, 1, 4, 5])
+    expect(staleRes.effectiveLevel).toEqual(['error', 'info', 'info', 'info', 'info', 'unknown'])
+  })
+
   it('keeps a Go panic together as one error record', () => {
     const lines = [
       entry(0, 'panic: runtime error: invalid memory address or nil pointer dereference'),
@@ -177,9 +241,121 @@ describe('isContinuationLine', () => {
     ]
     expect(associateContinuations(
```

**File**: `packages/k8s-ui/src/utils/log-level.ts` (modified, +417/-87)
```diff
@@ -1,4 +1,4 @@
-import { stripAnsi } from './log-format'
+import { LEVEL_FIELD_KEYS, LOGFMT_LEVEL_KEYS, LOGFMT_PAIR_RE, maskQuotedSpans, stripAnsi } from './log-format'
 import type { LogEntry } from '../components/logs/useLogBuffer'
 
 export type LogLevel = 'error' | 'warn' | 'info' | 'debug' | 'unknown'
@@ -21,21 +21,30 @@ const WARN_NAMES = new Set(['warn', 'warning', 'wrn'])
 const INFO_NAMES = new Set(['info', 'inf', 'information', 'notice', 'log'])
 const DEBUG_NAMES = new Set(['debug', 'dbg', 'debg', 'trace', 'trc', 'verbose', 'fine', 'finer', 'finest'])
 
-function levelFromNumber(n: number): LogLevel {
-  // Pino/bunyan: 10 trace, 20 debug, 30 info, 40 warn, 50 error, 60 fatal
+function levelFromNumber(n: number): LogLevel | null {
+  // Ignore syslog/GELF 0..7 (inverted scale), Monolog 100..600 (which ships
+  // level_name alongside level), and non-finite values.
+  // Pino/bunyan: 10 trace, 20 debug, 30 info, 40 warn, 50 error, 60 fatal.
+  if (!Number.isFinite(n) || n < 10 || n >= 100) return null
   if (n >= 50) return 'error'
   if (n >= 40) return 'warn'
   if (n >= 30) return 'info'
   return 'debug'
 }
 
+function isNumericLevelRaw(raw: unknown): boolean {
+  if (typeof raw === 'number') return true
+  if (typeof raw === 'string') return /^\d+$/.test(raw.trim())
+  return false
+}
+
 /**
  * Map a raw level value to a LogLevel. Returns null when the value carries no
  * level at all (missing, empty, non-scalar) so callers can fall through to the
  * next source; a present but unrecognized name is `unknown`.
  */
 export function normalizeLevel(raw: unknown): LogLevel | null {
-  if (typeof raw === 'number') return Number.isFinite(raw) ? levelFromNumber(raw) : null
+  if (typeof raw === 'number') return levelFromNumber(raw)
   if (typeof raw !== 'string') return null
   const v = raw.trim().toLowerCase()
   if (!v) return null
@@ -54,8 +63,6 @@ const POSTGRES_SEVERITIES: Record<string, LogLevel> = {
   DEBUG: 'debug', LOG: 'info', INFO: 'info', NOTICE: 'info', WARNING: 'warn', ERROR: 'error', FATAL: 'error', PANIC: 'error',
 }
 
-const LEVEL_FIELD_KEYS = ['level', 'lvl', 'severity', 'levelname', 'log.level'] as const
-
 export function selectPostgresRecord(obj: Record<string, unknown>): { record: Record<string, unknown>; raw: string; level: LogLevel } | null {
   const record = obj.record
   if (obj.logger !== 'postgres' || obj.msg !== 'record' || !record || typeof record !== 'object' || Array.isArray(record)) return null
@@ -75,44 +82,126 @@ export function selectLevelField(obj: Record<string, unknown>): { raw: unknown;
   // whose own level is usually info; the database's severity is nested.
   const pgRecord = selectPostgresRecord(obj)
   if (pgRecord) return { raw: pgRecord.raw, level: pgRecord.level }
-  for (const key of LEVEL_FIELD_KEYS) {
-    const level = normalizeLevel(obj[key])
-    if (level) return { raw: obj[key], level }
-  }
   const log = obj.log
-  if (log && typeof log === 'object' && !Array.isArray(log)) {
-    const raw = (log as Record<string, unknown>).level
+  const nestedRaw = log && typeof log === 'object' && !Array.isArray(log)
+    ? (log as Record<string, unknown>).level
+    : undefined
+
+  // Prefer an explicit recognized textual severity name over a numeric level
+  // when both exist (e.g. Python `{"level":40,"levelname":"ERROR"}` or
+  // `{"severity":17,"severityText":"ERROR"}`).
+  let fallback: { raw: unknown; level: LogLevel } | null = null
+  for (const key of LEVEL_FIELD_KEYS) {
+    const raw = obj[key]
     const level = normalizeLevel(raw)
-    if (level) return { raw, level }
+    if (!level) continue
+    if (!isNumericLevelRaw(raw) && level !== 'unknown') return { raw, level }
+    if (!fallback) fallback = { raw, level }
   }
-  return null
+  if (nestedRaw !== undefined) {
+    const level = normalizeLevel(nestedRaw)
+    if (level) {
+      if (!isNumericLevelRaw(nestedRaw) && level !== 'unknown') return { raw: nestedRaw, level }
+      if (!fallback) fallback = { raw: nestedRaw, level }
+    }
+  }
+  return fallback
 }
 
-// Same tokenization as parseLogfmt: a quoted value is consumed whole, so a
-// `level=` inside a quoted message is never read as the line's own level.
-const LOGFMT_PAIR_RE = /(?:^|\s)([a-zA-Z_][\w.]*)=((?:"(?:[^"\\]|\\.)*")|(?:[^\s]*))/g
-const LOGFMT_LEVEL_KEYS = new Set(['level', 'lvl', 'severity', 'log.level'])
-const LOGFMT_LEVEL_HINT = /(?:^|\s)(?:level|lvl|severity|log\.level)=/
+// Uses shared LOGFMT_PAIR_RE and LOGFMT_LEVEL_KEYS from log-format.ts so
+// severity detection and structured logfmt rendering tokenize identical pairs.
+const LOGFMT_LEVEL_HINT = /(?:^|\s)(?:level|level_name|lvl|severity|levelname|severityText|log\.level)=/
 
 interface PlacedLevel {
   level: LogLevel
   /** Where in the line the level marker starts */
   at: number
 }
 
-function logfmtLevel(line: string): PlacedLevel | null {
-  if (!LOGFMT_LEVEL_HINT.test(line)) return null
-  const re = LOGFMT_PAIR_RE
-  re.lastIndex = 0
+funct
```

**File**: `pkg/ai/context/testdata/log_severity.json` (added, +207/-0)
```diff
@@ -0,0 +1,207 @@
+{
+  "cases": [
+    {"name": "klog error", "line": "E0929 22:27:48.228549       1 controller.go:157] \"re-queuing item due to error processing\" err=\"secrets \\\"capi-serving-cert-\\\" is forbidden\"", "level": "error", "source": "header", "fatal": false},
+    {"name": "klog info", "line": "I0929 22:27:51.404929       1 reflector.go:376] Caches populated for *v1.Gateway from k8s.io/client-go@v0.32.0/tools/cache/reflector.go:251", "level": "info", "source": "header", "fatal": false},
+    {"name": "klog warning", "line": "W0930 10:00:00.000001       1 warnings.go:70] v1 Endpoints is deprecated in v1.33+", "level": "warn", "source": "header", "fatal": false},
+    {"name": "klog fatal", "line": "F0930 10:00:00.000001       1 main.go:12] cannot start", "level": "error", "source": "header", "fatal": true},
+    {"name": "kubelet RFC3339 prefixed klog fatal", "line": "2026-07-20T10:00:00.123456Z F0720 10:00:00.123456 1 main.go:12] cannot start", "level": "error", "source": "header", "fatal": true},
+    {"name": "kubelet RFC3339 prefixed klog error", "line": "2026-07-20T10:00:00Z E0720 10:00:00.123456 1 controller.go:157] reconcile failed", "level": "error", "source": "header", "fatal": false},
+    {"name": "kubelet RFC3339 prefixed klog info", "line": "2026-07-20T10:00:00Z I0720 10:00:00.123456 1 reflector.go:376] synced after error", "level": "info", "source": "header", "fatal": false},
+    {"name": "logfmt level beats message words", "line": "time=2026-09-30T10:00:00Z level=info msg=\"retrying after error: connection reset\"", "level": "info", "source": "structured", "fatal": false},
+    {"name": "two-pair logfmt", "line": "level=info msg=\"retrying after error\"", "level": "info", "source": "structured", "fatal": false},
+    {"name": "argocd logfmt", "line": "time=\"2026-09-29T22:28:21Z\" level=info msg=\"started call\" grpc.component=server grpc.method=GetGitFiles", "level": "info", "source": "structured", "fatal": false},
+    {"name": "slog uppercase warn", "line": "time=2026-09-12T22:00:43.702Z level=WARN msg=\"can't fetch Kubernetes Cluster Name\"", "level": "warn", "source": "structured", "fatal": false},
+    {"name": "prometheus warning text at INFO", "line": "time=2026-09-25T09:12:00.796Z level=INFO source=warnings.go:107 msg=\"Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice\"", "level": "info", "source": "structured", "fatal": false},
+    {"name": "grafana logfmt", "line": "logger=dashboard-service t=2026-09-29T22:28:31.732506197Z level=info msg=\"No last resource version found, starting from scratch\" orgID=1", "level": "info", "source": "structured", "fatal": false},
+    {"name": "header level before a level= pair in the message", "line": "2026-09-30T10:00:00Z ERROR request failed level=debug", "level": "error", "source": "header", "fatal": false},
+    {"name": "level inside quoted message", "line": "msg=\"upstream said level=error\" level=info", "level": "info", "source": "structured", "fatal": false},
+    {"name": "unrecognized structured level", "line": "level=custom_level msg=\"error happened\"", "level": "unknown", "source": "structured", "fatal": false},
+    {"name": "logfmt empty level falls through", "line": "level= severity=error msg=\"failed\"", "level": "error", "source": "structured", "fatal": false},
+    {"name": "logfmt dotted level key", "line": "time=2026-09-30T10:00:00Z log.level=info msg=\"retry after error\"", "level": "info", "source": "structured", "fatal": false},
+    {"name": "logfmt fatal", "line": "time=2026-09-30T10:00:00Z level=fatal msg=\"cannot bind listener\"", "level": "error", "source": "structured", "fatal": true},
+    {"name": "zap json error", "line": "{\"level\":\"error\",\"ts\":\"2026-09-29T22:20:12.561715963Z\",\"msg\":\"Reconciler error\",\"controller\":\"cluster\"}", "level": "error", "source": "structured", "fatal": false},
+    {"name": "zap json fatal", "line": "{\"level\":\"fatal\",\"ts\":\"2026-09-29T22:20:12.561715963Z\",\"msg\":\"database unreachable\"}", "level": "error", "source": "structured", "fatal": true},
+    {"name": "kubelet RFC3339 prefixed json error", "line": "2026-09-29T22:20:12.561715963Z {\"level\":\"error\",\"msg\":\"Reconciler error\"}", "level": "error", "source": "structured", "fatal": false},
+    {"name": "json info with error key", "line": "{\"level\":\"info\",\"ts\":\"2026-09-29T20:42:20.831Z\",\"message\":\"RequestCompleted HTTP/1.1 GET / 404\",\"error\":null}", "level": "info", "source": "structured", "fatal": false},
+    {"name": "json info with fatal false", "line": "{\"level\":\"info\",\"fatal\":false,\"msg\":\"ok\"}", "level": "info", "source": "structured", "fatal": false},
+    {"name": "pino numeric error aligns with severity text", "line": "{\"severity\":\"ERROR\",\"level\":50,\"time\":1790720767281,\"errmsg\":\"Authentication failed.\"}", "level": "error", "source": "structured", "fatal": false},
+    {"name": "pino numeric fatal", "line": "{\"l
```

---

### Incident Patch 2: `8423d9cf` (2026-12-27)
**Commit Message**: Keep Homebrew and Scoop credentials out of prerelease GoReleaser builds (#3511)

An RC publishes only a container image and a Helm chart. The CLI
workflow still needs GoReleaser to build the binaries, and until now
that process also received credentials that can write to the Homebrew
tap and Scoop bucket. The existing npm hook clears those tokens only for
its child process.

## Scope

GoReleaser receives both package credentials only when the version step
reports `is_prerelease == 'false'`. That same check selects its
publishing command. A prerelease or a missing output gives it empty
values and `release --clean --skip=publish`. The variables stay defined
because the Homebrew and Scoop templates read them.

Stable releases use the same secrets and command as before. The current
version step always writes a result or fails. If that contract breaks,
other publishers can still run independently of the GoReleaser decision.

This narrows what reaches the GoReleaser process. It leaves the job's
GitHub token, runner trust, permissions and all other publishers
unchanged.

## Verification

- Exercised the workflow's actual tag validation and version step with
dummy credentials and GitHub's 

**File**: `.github/workflows/release.yml` (modified, +3/-3)
```diff
@@ -76,12 +76,12 @@ jobs:
         with:
           # Keep in sync with release-image.yml
           version: v2.20.7
-          args: ${{ steps.version.outputs.is_prerelease == 'true' && 'release --clean --skip=publish' || 'release --clean' }}
+          args: ${{ steps.version.outputs.is_prerelease == 'false' && 'release --clean' || 'release --clean --skip=publish' }}
         env:
           GORELEASER_CURRENT_TAG: ${{ github.ref_name }}
           GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
-          HOMEBREW_TAP_TOKEN: ${{ secrets.HOMEBREW_TAP_TOKEN }}
-          SCOOP_BUCKET_TOKEN: ${{ secrets.SCOOP_BUCKET_TOKEN }}
+          HOMEBREW_TAP_TOKEN: ${{ steps.version.outputs.is_prerelease == 'false' && secrets.HOMEBREW_TAP_TOKEN || '' }}
+          SCOOP_BUCKET_TOKEN: ${{ steps.version.outputs.is_prerelease == 'false' && secrets.SCOOP_BUCKET_TOKEN || '' }}
 
       - name: Upload binaries for Docker job
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
```

**File**: `internal/server/workflow_hygiene_test.go` (modified, +33/-1)
```diff
@@ -12,12 +12,17 @@ import (
 )
 
 type workflowStep struct {
+	ID   string
 	Uses string
 	With map[string]any
 	Run  string
 	Env  map[string]string
 }
 
+func (step workflowStep) usesGoReleaser() bool {
+	return strings.HasPrefix(strings.ToLower(step.Uses), "goreleaser/goreleaser-action@")
+}
+
 type workflowJob struct {
 	Uses        string
 	Permissions any
@@ -72,7 +77,7 @@ func TestWorkflowHygiene(t *testing.T) {
 				}
 				checkWorkflowSteps(t, where, job.Steps)
 				for _, step := range job.Steps {
-					if !strings.HasPrefix(strings.ToLower(step.Uses), "goreleaser/goreleaser-action@") {
+					if !step.usesGoReleaser() {
 						continue
 					}
 					v, _ := step.With["version"].(string)
@@ -91,6 +96,33 @@ func TestWorkflowHygiene(t *testing.T) {
 			}
 		}
 	}
+	t.Run("release package credentials", func(t *testing.T) {
+		const stable = "steps.version.outputs.is_prerelease == 'false'"
+		classified, found := false, false
+		for _, step := range workflows["release.yml"].Jobs["release"].Steps {
+			if step.ID == "version" {
+				classified = strings.Contains(step.Run, "is_prerelease=true") && strings.Contains(step.Run, "is_prerelease=false")
+			}
+			if !step.usesGoReleaser() {
+				continue
+			}
+			found = true
+			if !classified {
+				t.Error("release.yml: the version step must set is_prerelease before GoReleaser")
+			}
+			if step.With["args"] != "${{ "+stable+" && 'release --clean' || 'release --clean --skip=publish' }}" {
+				t.Error("release.yml: publish only for an explicitly stable release")
+			}
+			for _, key := range []string{"HOMEBREW_TAP_TOKEN", "SCOOP_BUCKET_TOKEN"} {
+				if step.Env[key] != "${{ "+stable+" && secrets."+key+" || '' }}" {
+					t.Errorf("release.yml: pass %s only for an explicitly stable release", key)
+				}
+			}
+		}
+		if !found {
+			t.Error("release.yml: missing GoReleaser step")
+		}
+	})
 	t.Run("pinned actions", func(t *testing.T) {
 		for _, name := range []string{
 			"release.yml", "release-desktop.yml", "release-image.yml",
```

---

### Incident Patch 3: `fa37e53f` (2026-12-27)
**Commit Message**: fix(cron): stop reading hour ranges and lists as one daily time (#3500)

## Description

The CronJobs list and the CronJob page put a plain-English line under
each schedule. For a schedule with an hour range, list or step, that
line names one time a day that the schedule never runs:

| Schedule | What it does | Shown before | Shown now |
|---|---|---|---|
| `0 9-17 * * *` | every hour from 9:00 to 17:00 | Daily at 9-17:00 | `0
9-17 * * *` |
| `0 8,20 * * *` | at 8:00 and 20:00 | Daily at 8,20:00 | `0 8,20 * * *`
|
| `0 1-23/2 * * *` | every other hour | Daily at 1-23/2:00 | `0 1-23/2 *
* *` |
| `0,30 * * * *` | twice an hour | Every hour at :0,30 | `0,30 * * * *`
|
| `0 9-17 * * 1-5` | hourly, 9 to 17, on weekdays | Weekdays at 9-17:00
| `0 9-17 * * 1-5` |
| `0 9 * 1 1-5` | weekdays in January only | Weekdays at 9:00 | `0 9 * 1
1-5` |

### Why

In `cronToHuman`, three branches ("Daily at H:00", "Every hour at :MM",
"Weekdays at") took any value other than `*` or `*/N` as one time. On
top of that, the weekday branch never looked at day of month or month.
Only the last branch checks for a plain number. Its comment and the
existing `0 1,13 * * 0` test already say a list or a range is 

**File**: `packages/k8s-ui/src/components/resources/ResourcesView.tsx` (modified, +1/-1)
```diff
@@ -10248,7 +10248,7 @@ function CronJobCell({ resource, column }: { resource: any; column: string }) {
       return (
         <div className="flex flex-col">
           <span className="text-sm text-theme-text-secondary font-mono">{cron}</span>
-          <span className="text-xs text-theme-text-tertiary">{readable}</span>
+          {readable !== cron && <span className="text-xs text-theme-text-tertiary">{readable}</span>}
         </div>
       )
     }
```

**File**: `packages/k8s-ui/src/components/resources/cron-to-human.test.ts` (modified, +14/-0)
```diff
@@ -25,6 +25,10 @@ describe('cronToHuman', () => {
     ['0 9 * * 1-5', 'Weekdays at 9:00'],
     ['0 9 * * MON-FRI', 'Weekdays at 9:00'],
     ['30 14 * * 1-5', 'Weekdays at 14:30'],
+    // The Quartz "?" reads as "*" in any field.
+    ['0 9 ? * MON-FRI', 'Weekdays at 9:00'],
+    ['0 9 * ? 1-5', 'Weekdays at 9:00'],
+    ['0 0 ? * *', 'Daily at midnight'],
     // A literal time with minutes, daily or on one weekday.
     ['15 1 * * *', 'Daily at 1:15'],
     ['0 2 * * 0', 'Weekly on Sunday at 2:00'],
@@ -33,6 +37,16 @@ describe('cronToHuman', () => {
     ['0 1,13 * * 0', '0 1,13 * * 0'],
     ['0 2 * * 1,3', '0 2 * * 1,3'],
     ['70 2 * * *', '70 2 * * *'],
+    ['0 9-17 * * *', '0 9-17 * * *'],
+    ['0 8,20 * * *', '0 8,20 * * *'],
+    ['0 1-23/2 * * *', '0 1-23/2 * * *'],
+    ['0 9-17 * * 1-5', '0 9-17 * * 1-5'],
+    ['1-5 9 * * 1-5', '1-5 9 * * 1-5'],
+    ['0,30 * * * *', '0,30 * * * *'],
+    ['15-45 * * * *', '15-45 * * * *'],
+    // Weekdays in only some months, or also on a day of the month, is not every weekday.
+    ['0 9 * 1 1-5', '0 9 * 1 1-5'],
+    ['0 9 15 * 1-5', '0 9 15 * 1-5'],
     // Constrained step-minute must NOT claim an unconstrained interval — these run
     // only in a window, so we fall back to the raw cron rather than mislead.
     ['*/5 9 * * *', '*/5 9 * * *'],
```

**File**: `packages/k8s-ui/src/components/resources/resource-primitives.ts` (modified, +8/-15)
```diff
@@ -211,16 +211,19 @@ export function cronToHuman(cron: string): string {
   if (!cron) return '-'
   const parts = cron.split(' ')
   if (parts.length !== 5) return cron
-  const [minute, hour, dayOfMonth, month, dayOfWeek] = parts
+  // The Quartz "?" means "*" in any field, as in pkg/cronsched.
+  const [minute, hour, dayOfMonth, month, dayOfWeek] = parts.map(p => (p === '?' ? '*' : p))
+  // A literal time is a plain number: a list, range or step ("1,13", "9-17",
+  // "9/2") is several times, so those shapes fall through to the raw cron.
+  const literal = (v: string, max: number) => /^\d{1,2}$/.test(v) && Number(v) <= max
   if (minute === '0' && hour === '0' && dayOfMonth === '*' && month === '*' && dayOfWeek === '*') return 'Daily at midnight'
   if (minute === '0' && hour.startsWith('*/') && dayOfMonth === '*' && month === '*' && dayOfWeek === '*') {
     const interval = hour.slice(2)
     return interval === '1' ? 'Every hour' : `Every ${interval} hours`
   }
-  if (minute === '0' && hour !== '*' && dayOfMonth === '*' && month === '*' && dayOfWeek === '*') return `Daily at ${hour}:00`
   // Exclude step-minute ("*/N") so it falls through to the interval branch
   // ("Every N minutes"); a literal minute like "30" reads "Every hour at :30".
-  if (minute !== '*' && !minute.startsWith('*/') && hour === '*' && dayOfMonth === '*' && month === '*' && dayOfWeek === '*') {
+  if (literal(minute, 59) && hour === '*' && dayOfMonth === '*' && month === '*' && dayOfWeek === '*') {
     return `Every hour at :${minute.padStart(2, '0')}`
   }
   if (minute === '*' && hour === '*' && dayOfMonth === '*' && month === '*' && dayOfWeek === '*') return 'Every minute'
@@ -232,21 +235,11 @@ export function cronToHuman(cron: string): string {
     const interval = minute.slice(2)
     return interval === '1' ? 'Every minute' : `Every ${interval} minutes`
   }
-  // Weekday phrasing needs a literal hour:minute — a wildcard/step in either field
-  // (e.g. "*/5 * * * 1-5") would render "Weekdays at *:*/5", so let it fall to raw.
-  if (
-    (dayOfWeek === '1-5' || dayOfWeek === 'MON-FRI') &&
-    hour !== '*' && !hour.startsWith('*/') &&
-    minute !== '*' && !minute.startsWith('*/')
-  ) {
-    return `Weekdays at ${hour}:${minute.padStart(2, '0')}`
-  }
-  // A literal time on every day, or on one day of the week. Literal means a
-  // plain number: a list or range ("1,13", "9-17") is not one time.
-  const literal = (v: string, max: number) => /^\d{1,2}$/.test(v) && Number(v) <= max
+  // A literal time on every day, on weekdays, or on one day of the week.
   if (literal(minute, 59) && literal(hour, 23) && dayOfMonth === '*' && month === '*') {
     const at = `${hour}:${minute.padStart(2, '0')}`
     if (dayOfWeek === '*') return `Daily at ${at}`
+    if (dayOfWeek === '1-5' || dayOfWeek === 'MON-FRI') return `Weekdays at ${at}`
     const day = CRON_WEEKDAYS[dayOfWeek.toUpperCase()]
     if (day) return `Weekly on ${day} at ${at}`
   }
```

**File**: `packages/k8s-ui/src/components/resources/resource-utils-velero.ts` (modified, +4/-4)
```diff
@@ -384,11 +384,11 @@ export function getScheduleCron(resource: any): string {
 }
 
 // The schedule cell shows the raw cron with its plain-English reading beneath,
-// matching CronJob. Two departures from that cell, both deliberate:
+// matching CronJob. `readable` is empty when cronToHuman gives the expression
+// back unchanged — it recognises a handful of shapes and returns the input for
+// the rest, so rendering unconditionally would print the same string twice.
 //
-// `readable` is empty when cronToHuman gives the expression back unchanged —
-// it recognises a handful of shapes and returns the input for the rest, so
-// rendering unconditionally prints the same string twice (which CronJob does).
+// One departure from that cell, deliberate:
 //
 // `malformed` is a field-count check, the same thing Velero's own parser
 // complains about first ("expected exactly 5 fields"). It is deliberately not
```

#### Recent Merged Pull Requests:
- **PR #3536** (2026-12-28): refactor(pkg): extract pkg/redaction and pkg/logs out of pkg/ai/context (@nadaverell)
- **PR #3535** (2026-12-28): Link objects and Helm releases to the Sveltos profile on another cluster (@nadaverell)
- **PR #3533** (2026-12-28): Split the hardening grants table by who holds each grant (@nadaverell)
- **PR #3532** (2026-12-27): Remove make docker-push and make docker-multiarch (@nadaverell)
- **PR #3531** (2026-12-27): Remove local publishing from make release and pin the Krew image by digest (@nadaverell)
- **PR #3530** (2026-12-27): Avoid copying RayService deployment trees when building serving summaries (@1akashkalita)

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

## X. logs): harden Log Viewer severity detection, logfmt badge parity, and worker tra

**RULE**:
When implementing operations in `packages/k8s-ui/src/components/logs/StructuredLogLine.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in skyhook-io/radar. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `916be9e7`: logs): harden Log Viewer severity detection, logfmt badge parity, and worker traceback grouping. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/k8s-ui/src/components/logs/StructuredLogLine.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
import { detectLevel } from '../../utils/log-level'

  it.each([
    { line: 'level=40 levelname=ERROR msg="startup failed"', wantLevel: 'error', wantBadge: 'ERROR' },
    { line: 'severity=17 severityText=ERROR msg="cannot open WAL"', wantLevel: 'error', wantBadge: 'ERROR' },
    { line: 'ts=now severity=error level=info msg="failed"', wantLevel: 'info', wantBadge: 'INFO' },
    { line: 'level=INFO msg="client log level set" level=error', wantLevel: 'info', wantBadge: 'INFO' },
    { line: 'ts=now level=error, severity=info msg="failed"', wantLevel: 'error', wantBadge: 'ERROR' },
    { line: 'ts=now host=svc-error:8080 level=info msg="connected"', wantLevel: 'info', wantBadge: 'INFO' },
    { line: 'ts=now msg=Error: level=info', wantLevel: 'info', wantBadge: 'INFO' },
    { line: 'ts=now msg=[log] level=error', wantLevel: 'error', wantBadge: 'ERROR' },
    { line: 'ts=now msg=[INFO] level=error', wantLevel: 'error', wantBadge: 'ERROR' },
    { line: 'ts=now msg=java.lang.IllegalStateException: level=info', wantLevel: 'info', wantBadge: 'INFO' },
    { line: 'ts=now level=info "upstream level=error ok" status=200', wantLevel: 'info', wantBadge: 'INFO' },
  ])('matches detectLevel 
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `916be9e7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
